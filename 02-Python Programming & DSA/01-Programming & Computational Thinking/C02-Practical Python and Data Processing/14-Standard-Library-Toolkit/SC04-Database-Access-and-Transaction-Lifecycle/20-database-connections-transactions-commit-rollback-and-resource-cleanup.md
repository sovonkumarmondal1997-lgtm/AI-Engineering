# Database Connections, Transactions, Commit, Rollback and Resource Cleanup

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC04-Database-Access-and-Transaction-Lifecycle  
> **File:** 20-database-connections-transactions-commit-rollback-and-resource-cleanup.md  
> **Sequence:** 46/88 in category; 14/26 in module  
> **Baseline:** Python 3.13; standard library only  
> **Suggested study time:** 5–7 hours plus independent project practice, adjusted to the diagnostic.

## 1. Purpose, prerequisites and learning outcomes

Imagine a local ML data-processing tool that moves 12 pending workload units from an ingestion queue to a validation queue. Its database stores the pending units for each queue and records the move in an audit table. Three writes are necessary: subtract 12 from the source, add 12 to the destination, and record the transfer. If the application stops after the subtraction, the recorded total becomes incorrect. If the audit insert fails after both updates, the balances change without evidence of the transfer. A transaction makes these database changes one logical unit.

In the preceding lesson, `11-sqlite3-embedded-database.md`, you learned how to create constrained tables, use parameterized SQL, manipulate rows, and verify persisted records. You also learned that helpers may execute SQL while the caller owns the transaction. This lesson completes that model: who chooses transaction boundaries, what happens when a failure occurs during work or commit, how resources are released, and how to demonstrate correctness rather than merely assume it.

The focus is the lifecycle of a local SQLite database accessed through Python. We introduce ACID, locking, savepoint awareness and retry reasoning only to the extent necessary for reliable Python programs. Full database internals, isolation-level theory across database products, distributed transactions, advanced concurrency, connection pools, ORMs, production migrations, replication and recovery architecture remain downstream. The lesson's lab is an educational storage component, not a production transaction service.

### Prerequisite diagnostic

| Try independently before beginning | Required knowledge | Revision if blocked |
|---|---|---|
| Write a parameterized `INSERT` with two values and explain the trailing comma in a one-item tuple. | SQL binding and tuples | File 14.11, C01 sequences |
| Create an in-memory table with a primary key and CHECK constraint. | Schema and CRUD | File 14.11 |
| Catch `sqlite3.IntegrityError` without swallowing every exception. | Exception taxonomy | Module 06, File 14.11 |
| Explain how `try/finally` and `with` differ from garbage collection. | Resource lifetime | File 06.05 |
| Construct a temporary database path with `Path` and `TemporaryDirectory`. | Private local paths | Files 14.09 and 14.17 |
| Compute the expected result of moving 3 units from 10 to 4. | Integer arithmetic and invariants | C01 functions and arithmetic |
| Explain why `assert` is not sufficient input validation. | Runtime validation | File 06.08 |

Expected arithmetic: source 7, destination 7, total 14. Explain the other answers in your own words. If you cannot handle the first four tasks, revisit the preceding material before implementing the lab. Reading this file does not establish mastery of its prerequisites.

### Objectives

By the end you should be able to distinguish transaction, connection, cursor and SQL statement lifetimes; choose an explicit `sqlite3` transaction mode; trace commit, rollback and failure; construct correctly ordered closing scopes; preserve business invariants across multiple writes; demonstrate real commit-time failure and rollback; recognize unsafe nested contexts; inspect lock contention and select a recovery policy; and verify final state through a new connection to a temporary database. You should also be able to implement a variant independently, test failure cases and defend the choice of transaction boundaries without relying on AI-generated explanations.

### Environment and safety contract

Use `python --version` and `python -m sqlite3 -v` to inspect the Python and linked SQLite versions. On Windows, substitute `py -3.13` if that is the configured interpreter. These examples use Python 3.12+ transaction configuration and the 3.13 baseline. Some Python builds omit SQLite support; use an authorized Python distribution rather than installing an unknown replacement package.

Work only with synthetic records and private temporary directories or `:memory:` databases. Use no real inventory, user data, credentials, external services, downloaded database files or existing application databases. No administrator access is needed. Keep the scratch scripts outside the curriculum tree, and do not name a script `sqlite3.py`. Do not share live connection objects between threads. Close cursors, then connections, then remove the temporary directory. Use the same Python interpreter for demonstrations and tests. No destructive SQL is run on an existing database.

The examples are independent scripts except for explicitly named lab files. `text` blocks after demonstrations are **expected** outputs, not execution logs. Record what you actually observe. If your version, filesystem or SQLite build differs, investigate before declaring the example wrong. Do not use the guided lock demonstration against a real workload.

## 2. Mental model: four different lifetimes

A **connection** is a handle to a database engine session. In SQLite that session is local to your application; it is not a TCP connection to a remote database server. Each connection has its own transaction state, configuration, and cursors. Opening a file path normally creates the database if it does not exist. Use an authorized path and distinguish creation from opening existing state.

A **cursor** executes SQL and exposes result rows or statement metadata. Multiple cursors can belong to one connection. Cursors are not separate transaction owners: committing on their shared connection affects the pending database changes made through all of them. A cursor may retain an active result statement, and a long-lived cursor or read transaction can affect locks and storage. Closing one cursor does not commit the transaction or close its parent connection.

A **statement** is one SQL command, for instance `UPDATE bins SET units = units - 3 WHERE name = 'A'`. A single statement may change many rows. A **transaction** is an engine-managed scope of database activity whose successful completion makes its changes final under the selected durability configuration. It can include one or more SQL statements. A **logical unit of work** is the application-level intent (for example move units and write an audit record). Your job is to make the database transaction align with that intent.

```text
private directory (owner: application/test)
  database file and engine-managed auxiliary files
  connection lifetime (owner: service operation)
    transaction 1: initialize schema -> commit
      cursor(s): execute, fetch, close
    transaction 2: validate/modify rows -> rollback or commit
      cursor(s): execute, fetch, close
    new empty deferred transaction (autocommit=False)
  close connection
remove temporary directory
```

These scopes are related but not interchangeable. Transaction completion need not release the connection. Cursor closure need not end a multi-statement transaction. Closing the connection is not a request to save pending changes. A Python variable going out of scope is not an explicit resource management policy.

### Worked example: a mathematical invariant

Suppose the stored balances are A=30, B=10, C=0. The move A→B of 7 units is defined only if the source has at least 7, the destination will not exceed its configured limit, and the move has an unused operation ID. Every balance must remain nonnegative. After a successful transfer the state should be A=23, B=17, C=0 plus exactly one audit record. Before and after the sum equals 40. If the final insert fails, expected state is the original 30,10,0 and no new audit record.

| Step | Writer sees A | Writer sees B | Audit count | Intended committed outcome |
|---|---:|---:|---:|---|
| Before the move | 30 | 10 | 0 | original state |
| Debit executed | 23 | 10 | 0 | not yet publishable |
| Credit executed | 23 | 17 | 0 | not yet publishable |
| Audit inserted | 23 | 17 | 1 | pending |
| Successful commit | 23 | 17 | 1 | new state |
| Alternative: rollback of pending unit | 30 | 10 | 0 | original state |

The writer can see its pending work. The intermediate sum 33 does not mean other independent readers normally see 33. Isolation separates connections; it does not prevent application code using the same connection from observing its own intermediate state. A row constraint such as `CHECK(units >= 0)` does not by itself enforce the cross-row invariant that the total is conserved. The program must choose correct updates and verify the result.

## 3. Transactions and ACID awareness

ACID is a vocabulary for reasoning about database guarantees, not a claim that a particular program is correct. **Atomicity** means changes in the transaction are treated as a single committed unit or discarded. **Consistency** means the transition respects defined invariants, including constraints enforced by the engine and business rules enforced by the program. **Isolation** concerns interaction between operations, especially what one connection can observe while another is active. **Durability** concerns survival of committed data under the storage and failure assumptions of the engine and configuration.

A transaction does not check arbitrary business requirements. If a program accidentally subtracts 7 and adds 8, both writes might be legal SQL and commit together. Atomicity does not imply conservation. Similarly, an application may commit a change while the external report has not been written; that report is outside the SQLite transaction. Always state the actual invariant and boundary.

### What happens underneath

SQLite parses a statement, chooses an execution plan, and runs operations on its database structures (commonly B-trees on pages). A pager and operating-system file access layer coordinate page caching and transaction storage. In ordinary rollback-journal operation, original page data is recorded before database pages are overwritten, permitting incomplete changes to be undone. In write-ahead logging (WAL), new page versions are recorded in a log, with a commit boundary and later checkpointing to the main database. Both mechanisms rely on engine protocols and filesystem/storage properties; they are not the same as Python keeping a copy of every row. SQLite may write data to auxiliary files before your logical transaction finishes. Do not infer transaction state by inspecting file sizes or deleting journal files.

```text
Python call -> sqlite3 binding -> SQLite statement -> page/cache changes
                                              |
                          transaction machinery + locks + journal/WAL
                                              |
                 commit: engine finalizes / rollback: engine reverses pending work
```

A successful commit is different from proving survival through a physical power loss. Durability depends on settings such as journal mode and synchronization, the filesystem, storage device and hardware assumptions. Never turn off durability features merely to accelerate an example. This lesson tests logical persistence by reopening a file, not power-loss recovery.

## 4. Explicit transaction control in Python 3.13

The word autocommit can be confusing: Python exposes a policy attribute named `autocommit`, while SQLite internally has an autocommit state. They are not identical. The recommended policy for this curriculum is explicit `autocommit=False`, introduced in Python 3.12. Do not depend on the legacy default.

### Core API reference

| API | Inputs, result and relevant behavior |
|---|---|
| `sqlite3.connect(database, *, timeout=5.0, autocommit=False)` | Illustrates relevant keyword arguments, not the full signature. `database` may be a native path or `':memory:'`; returns a `Connection`. `timeout` is a lock-wait setting in seconds, not an overall query deadline. Open failures may raise `OperationalError`. |
| `con.autocommit` | Transaction policy: `False`, `True` or `sqlite3.LEGACY_TRANSACTION_CONTROL`. Setting it can change transaction state and can fail. |
| `con.in_transaction` | Read-only Boolean reflecting SQLite's low-level state; True indicates autocommit is disabled at engine level. Not a pending-write counter or proof of correctness. |
| `con.commit()` | No arguments; returns `None` on success. May raise a database exception; under False opens a fresh deferred transaction after success. Under True this method does nothing. |
| `con.rollback()` | No arguments; returns `None` on success. Discards pending work; under False opens a fresh deferred transaction. Under True this method does nothing. |
| `con.close()` | Closes connection. Under False pending changes are rolled back; it is not a commit. After closure, operations on the connection are invalid. |
| `con.cursor()` | Returns a cursor belonging to the connection; no independent transaction. |
| `cur.execute(sql, parameters=())` | One statement, with bound values; returns cursor. Raises SQL/constraint/resource errors as appropriate. The parameter name here is explanatory; pass SQL and parameters positionally. |
| `cur.executemany(sql, iterable)` | Repeated parameterized DML; does not create an independent all-or-nothing boundary. |
| `cur.rowcount` | Number of affected rows for applicable DML statements after completion; not a generic SELECT result count. |
| `cur.close()` | Releases cursor; later operations fail. No commit. |
| `contextlib.closing(resource)` | Calls `.close()` during scope exit, including exceptional exit. Does not independently decide to commit. |

### Policy comparison

| Mode | Opening / completing work | Typical use and trap |
|---|---|---|
| `autocommit=False` | Python starts a deferred transaction and starts a new one after successful commit or rollback. | Default choice in this course. Explicit API calls or `with con` complete a unit. Do not issue `BEGIN` again when a transaction is already open. |
| `autocommit=True` | SQLite normally commits individual statements when they finish unless explicit SQL transaction control is used. Python `commit()` and `rollback()` have no effect. | Useful for connection setup outside a transaction, or carefully chosen explicit SQL transaction control. `with con` does not supply rollback in this mode. |
| `autocommit=sqlite3.LEGACY_TRANSACTION_CONTROL` | `isolation_level` decides implicit opening before qualifying DML; `None` disables that implicit opening. | Compatibility with older code; DDL and scripts require special care. Do not assume every statement starts a Python-managed multi-statement unit. |

`isolation_level` in Python's SQLite wrapper is a historical setting for the kind of implicit BEGIN in legacy mode; it is not a portable SQL isolation-level selector. With the recommended False policy it has no effect. Avoid mixing modes inside application work. Assigning `autocommit=True` from False can commit pending changes, so it must not be used as a cleanup shortcut. Assigning False from True normally opens a transaction.

### Demonstration 1 — state is not the same as data changes

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    print(con.in_transaction)
    with closing(con.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")):
        pass
    con.commit()
    print(con.in_transaction)
    with closing(con.execute("INSERT INTO jobs VALUES (?)", (1,))):
        pass
    con.rollback()
    print(con.in_transaction)
    with closing(con.execute("SELECT COUNT(*) FROM jobs")) as cur:
        print(cur.fetchone()[0])
```

```text
True
True
True
0
```

The first commit preserves the schema. The insert belongs to the next transaction, so rollback preserves the schema but discards the row. All three state checks are True: an empty deferred transaction is still a transaction. It may not yet hold a database read or write lock. A True flag alone cannot tell you whether rows were modified.

### Demonstration 2 — autocommit True does not provide a unit of work

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=True)) as con:
    with closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
        try:
            with con:
                cur.execute("INSERT INTO jobs VALUES (?)", (1,))
                raise ValueError("second step failed")
        except ValueError:
            pass
        con.rollback()
        print(cur.execute("SELECT id FROM jobs").fetchall())
        print(con.in_transaction)
```

```text
[(1,)]
False
```

The insert completed as its own statement-level transaction. Neither the connection context nor Python's rollback method undid it. The demonstration intentionally shows the wrong policy for a multi-write application operation. Do not copy it as a transfer implementation.

### Demonstration 3 — explicit SQL transaction policy, for comparison

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=True)) as con:
    with closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
        cur.execute("BEGIN IMMEDIATE")
        print(con.in_transaction)
        cur.execute("INSERT INTO jobs VALUES (1)")
        cur.execute("ROLLBACK")
        print(con.in_transaction)
        print(cur.execute("SELECT COUNT(*) FROM jobs").fetchone()[0])
```

```text
True
False
0
```

The SQL `ROLLBACK` is effective because it directly controls the SQLite transaction. If using this alternative policy, the owner must handle SQL commit/rollback and failure explicitly. Do not replace SQL ROLLBACK with `con.rollback()` here. We use False in subsequent main exercises, not this alternate policy. In SQLite a deferred BEGIN postpones lock acquisition until access, an immediate BEGIN attempts to start a write transaction immediately, and exclusive BEGIN differs from immediate in some journal modes by restricting other reads. Acquiring a write reservation earlier may fail sooner; it is not a universal optimization. The course does not need a custom transaction manager for these modes.

## 5. Connection ownership and context-manager behavior

There are two distinct questions: **did the unit succeed?** and **has the database handle been released?** Assign them separate scopes. With the chosen policy, exiting a connection context normally attempts commit. An escaping body exception leads to rollback; a failed commit also triggers a rollback attempt. The context does not close the connection, and entering it does not independently begin or reset a transaction. On successful completion of commit or rollback with False, the newly opened transaction may still be present until close.

```text
acquire connection
    enter closing scope
        enter connection context
            acquire cursor
            execute and consume statements
            close cursor
        normal body -> commit attempt -> success
        exception or commit failure -> rollback attempt -> propagate failure
    close connection (success or exceptional path)
release outer temporary resources
```

Cleanup can itself fail. Do not promise that every exception path successfully rolls back or closes. If rollback or closure raises, stop using that handle, preserve the exception chain, and investigate the final state from an independent connection when safe. A database operation can report an error after a change has committed, for example if later cleanup or response serialization fails. Never interpret every raised exception as proof of no persisted effect.

### Demonstration 4 — context exit is not connection closure

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con:
        with closing(con.cursor()) as cur:
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
            cur.execute("INSERT INTO jobs VALUES (1)")
    with closing(con.execute("SELECT id FROM jobs")) as cur:
        print(cur.fetchone())
    print(con.in_transaction)
try:
    con.cursor()
except sqlite3.ProgrammingError:
    print("connection closed")
```

```text
(1,)
True
connection closed
```

The cursor can be acquired after the inner context; it cannot be acquired after the outer closing scope. The variable still references a Python object, but the underlying database handle is closed. Prefer nesting with the lifetime owner outside the transaction owner and cursor innermost. A comma-separated `with closing(...) as con, con, closing(con.cursor()) as cur:` has the same entry order and reverse exit order, but nesting is often easier for a beginner to read.

### Demonstration 5 — persistence and close without commit

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "jobs.db"
    with closing(sqlite3.connect(path, autocommit=False)) as con:
        with con, closing(con.cursor()) as cur:
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
            cur.execute("INSERT INTO jobs VALUES (1)")
        with closing(con.execute("INSERT INTO jobs VALUES (2)")):
            pass
        # Row 2 is intentionally pending when the connection closes.
    with closing(sqlite3.connect(path, autocommit=False)) as con:
        with closing(con.execute("SELECT id FROM jobs ORDER BY id")) as cur:
            print(cur.fetchall())
print(path.exists())
```

```text
[(1,)]
False
```

The reopening test distinguishes pending work from committed work. Row 1 survives the old connection's closure. Row 2 does not. TemporaryDirectory removes its own database after both handles have closed. Do not manually delete SQLite journal files; they are engine-managed resources.

### Explicit cleanup and errors

The equivalent basic lifetime pattern is acquiring the connection, placing the entire body inside `try`, and calling `close()` in `finally`. If you use explicit commit and rollback rather than `with con`, place the commit attempt inside the guarded block so that its failure is handled as well. An ordinary `except Exception` does not cover interrupts such as `KeyboardInterrupt`; use a context manager or ensure cleanup even for interruption without suppressing it. Do not call rollback after a successful commit expecting to undo it; that would act on the next transaction. A rollback cannot undo an already committed transaction. Do not unconditionally commit in `finally`.

A connection factory that configures foreign keys or other connection settings owns the connection until it successfully returns the handle. If configuration raises, it must close the handle before propagating the failure. The caller owns the returned handle. A borrowed helper must neither commit nor close its caller's connection unless its interface explicitly transfers that responsibility.

## 6. Statement failure versus transaction failure

A database error has a scope. SQLite's usual constraint behavior with the default ABORT conflict policy reverses the changes of the failing statement but preserves earlier pending statements in the transaction. Certain conflict policies or severe engine errors can behave differently, including transaction rollback. Do not generalize one observed error to every failure type. The safest policy for an all-or-nothing logical unit is to allow failures to leave the transaction scope, causing the owner to roll back, then handle expected exceptions outside it.

### Demonstration 6 — deliberately failed multi-row operation

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "jobs.db"
    with closing(sqlite3.connect(path, autocommit=False)) as con:
        with con, closing(con.cursor()) as cur:
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
            cur.execute("INSERT INTO jobs VALUES (1)")
        try:
            with con, closing(con.cursor()) as cur:
                cur.execute("INSERT INTO jobs VALUES (2)")
                cur.execute("INSERT INTO jobs VALUES (3)")
                raise RuntimeError("deliberate failure")
        except RuntimeError as exc:
            print(str(exc))
    with closing(sqlite3.connect(path, autocommit=False)) as reader:
        with closing(reader.execute("SELECT id FROM jobs ORDER BY id")) as cur:
            print(cur.fetchall())
```

```text
deliberate failure
[(1,)]
```

The deliberately raised application error occurs after two successful insert statements, so verifying the absence of both rows tests more than just SQL constraint rejection. Notice that the exception handler is outside `with con`.

### Demonstration 7 — catching inside the transaction can commit partial work

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con, closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
    with con, closing(con.cursor()) as cur:
        cur.execute("INSERT INTO jobs VALUES (1)")
        try:
            cur.execute("INSERT INTO jobs VALUES (1)")
        except sqlite3.IntegrityError:
            print("caught inside")
    with closing(con.execute("SELECT id FROM jobs")) as cur:
        print(cur.fetchall())
```

```text
caught inside
[(1,)]
```

This is a deliberate negative example. The duplicate insert failed but the first insert remained pending. The handler consumed the error, the context observed normal completion, and the first row committed. A `return` or `break` that exits a context normally can likewise cause commit even when a function reports a business failure. Use a raised domain error to abort an atomic operation; catch it only after the owning boundary has completed. If partial acceptance is a deliberate requirement, use an explicitly designed per-record or savepoint policy, not accidental suppression.

### Demonstration 8 — executemany is not a transaction boundary

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con, closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
    try:
        with con, closing(con.cursor()) as cur:
            cur.executemany("INSERT INTO jobs VALUES (?)", [(1,), (2,), (1,)])
    except sqlite3.IntegrityError:
        print("batch rejected")
    with closing(con.execute("SELECT COUNT(*) FROM jobs")) as cur:
        print(cur.fetchone()[0])
```

```text
batch rejected
0
```

`executemany` repeats the same statement for parameters. The third item fails. The transaction owner reverses the first two inserts. If the mode were True and no explicit SQL transaction had been started, those earlier inserts could already have committed. Keep batches bounded before calling executemany; its iterable could otherwise produce an unbounded stream. Also avoid `executescript` for untrusted data: it has no value-binding interface, and in legacy mode it can commit a pending transaction before the script. Its transaction behavior is not equivalent to executing a sequence of individually parameterized statements in a known owner scope.

## 7. Failure at commit time and recovery policy

Success of all statements in the body is necessary but not sufficient for a successful transaction. Some database constraints are deferred until commit. Locks or I/O failures can also arise during finalization. Your function should return a success receipt only after the commit succeeds. A test that only raises before commit does not cover this failure class.

Foreign-key constraints in SQLite are enabled per connection. If needed, enable and verify the setting **before** starting a multi-statement transaction. Under `autocommit=False`, a transaction is already open, so `PRAGMA foreign_keys=ON` in that state may silently have no effect. Use a connection setup phase with True, check the returned setting, then select False. Fixed PRAGMA text is trusted SQL, not user-provided code.

### Demonstration 9 — real deferred constraint failure during commit

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=True)) as con:
    with closing(con.cursor()) as cur:
        cur.execute("PRAGMA foreign_keys=ON")
        if cur.execute("PRAGMA foreign_keys").fetchone() != (1,):
            raise RuntimeError("foreign keys unavailable")
    con.autocommit = False
    with con, closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE parent(id INTEGER PRIMARY KEY)")
        cur.execute("""CREATE TABLE child(
            id INTEGER PRIMARY KEY,
            parent_id INTEGER NOT NULL REFERENCES parent(id)
                DEFERRABLE INITIALLY DEFERRED)""")
    try:
        with con, closing(con.cursor()) as cur:
            cur.execute("INSERT INTO parent VALUES (1)")
            cur.execute("INSERT INTO child VALUES (1, 999)")
            print("body completed")
    except sqlite3.IntegrityError:
        print("commit rejected")
    with closing(con.cursor()) as cur:
        print(cur.execute("SELECT COUNT(*) FROM parent").fetchone()[0])
        print(cur.execute("SELECT COUNT(*) FROM child").fetchone()[0])
    with con, closing(con.cursor()) as cur:
        cur.execute("INSERT INTO parent VALUES (1)")
        cur.execute("INSERT INTO child VALUES (1, 1)")
    with closing(con.execute("SELECT COUNT(*) FROM child")) as cur:
        print(cur.fetchone()[0])
```

```text
body completed
commit rejected
0
0
1
```

There is no parent 999. The deferred constraint allows the body to complete but the commit fails; the connection context rolls back the pending parent and child. The next valid transaction succeeds, proving recovery in this controlled case. If you use an explicit `con.commit()` rather than a context, this automatic rollback-on-context-failure policy is absent; the caller must address the failure. A failed explicit SQLite COMMIT due to a deferred constraint or busy reader may leave the transaction open. Other errors may have different effects. Do not assume a flag or exception class universally indicates the outcome.

### Error classification

| Situation | Typical signal | Engineering action |
|---|---|---|
| Invalid application input | `ValueError` / domain exception | Reject before database writes when possible; explain safe correction. |
| Duplicate or violated constraint | `sqlite3.IntegrityError` | Abort logical unit; verify conflict; no blind retry. |
| Missing database path, locked database, unsupported operation | Often `sqlite3.OperationalError` | Inspect cause and native error code where available; distinguish temporary contention from permanent configuration failure. |
| Wrong API use or closed handle | `sqlite3.ProgrammingError` | Correct program; don't retry identical code. |
| Disk failure, corruption or resource exhaustion | Database or OS errors depending on operation | Stop writes; preserve evidence; recover through authorized operational procedures. |
| Unexpected exception after commit | Application exception | Do not claim rollback of a completed transaction; reconcile by operation ID. |

Python 3.11+ engine-originated SQLite exceptions may have `sqlite_errorcode` and `sqlite_errorname`. These are diagnostic attributes, not always available for errors raised by Python itself. Handle known errors at the application boundary, keep the original traceback in restricted diagnostics and avoid exposing SQL values, secrets or filesystem details to users. Never silently ignore rollback failures. In this lesson no automated retry is implemented; the caller may initiate a fresh explicitly authorized operation after examining state.

## 8. Isolation, locking, and the limits of retries

SQLite ordinarily permits multiple readers but only one concurrent writer per database. With separate connections and default non-shared-cache configuration, one connection normally does not observe another's uncommitted changes. A reader that started earlier may continue seeing its own snapshot until the transaction ends; requerying from that same transaction is not always a fresh persistence check. A new independent connection avoids this particular observation problem. WAL can allow readers and a writer to proceed concurrently, yet does not eliminate the single-writer rule. Lock availability depends on journal mode, current transactions, filesystem and configuration.

### Demonstration 10 — visibility before and after commit

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "jobs.db"
    with closing(sqlite3.connect(path, autocommit=False)) as writer:
        with writer, closing(writer.cursor()) as cur:
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
            cur.execute("INSERT INTO jobs VALUES (1)")
        with writer, closing(writer.cursor()) as cur:
            cur.execute("INSERT INTO jobs VALUES (2)")
            print(cur.execute("SELECT COUNT(*) FROM jobs").fetchone()[0])
            with closing(sqlite3.connect(path, autocommit=False)) as reader:
                with closing(reader.execute("SELECT COUNT(*) FROM jobs")) as query:
                    print(query.fetchone()[0])
            # Reader closes before writer's commit.
        with closing(sqlite3.connect(path, autocommit=False)) as reader:
            with closing(reader.execute("SELECT COUNT(*) FROM jobs")) as query:
                print(query.fetchone()[0])
```

```text
2
1
2
```

The reader before commit observes only the original row. The reader closes before commit so it does not hold a read lock that prevents the writer from finalizing in rollback-journal mode. The last reader is new and sees the successful change. The example does not test every isolation scenario; shared cache with read-uncommitted settings, unusual storage and alternate journal settings have different considerations.

### Demonstration 11 — real commit lock failure in rollback-journal mode

This example uses only two connections on a fresh local file. It explicitly selects DELETE journal mode and a short lock wait. Do not run it against another application's database. The reader opens a read transaction and holds it while the writer performs an insert. The writer can prepare the change, but it cannot complete the commit while the read transaction prevents the required lock. The context rolls back on commit failure.

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "lock.db"
    with closing(sqlite3.connect(path, autocommit=True)) as setup:
        with closing(setup.cursor()) as cur:
            mode = cur.execute("PRAGMA journal_mode=DELETE").fetchone()[0]
            if mode.lower() != "delete":
                raise RuntimeError("requires DELETE journal mode")
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
    with closing(sqlite3.connect(path, autocommit=False, timeout=0.1)) as reader:
        with closing(sqlite3.connect(path, autocommit=False, timeout=0.1)) as writer:
            with closing(reader.execute("SELECT COUNT(*) FROM jobs")) as cur:
                print(cur.fetchone()[0])
            try:
                with writer, closing(writer.cursor()) as cur:
                    cur.execute("INSERT INTO jobs VALUES (1)")
                    print("write prepared")
            except sqlite3.OperationalError as exc:
                print(exc.sqlite_errorname)
            reader.rollback()  # release the read transaction
            with closing(writer.execute("SELECT COUNT(*) FROM jobs")) as cur:
                print(cur.fetchone()[0])
            writer.rollback()  # end that verification read transaction
            with writer, closing(writer.cursor()) as cur:
                cur.execute("INSERT INTO jobs VALUES (2)")
    with closing(sqlite3.connect(path, autocommit=False)) as reader:
        with closing(reader.execute("SELECT id FROM jobs")) as cur:
            print(cur.fetchall())
```

```text
0
write prepared
SQLITE_BUSY
0
[(2,)]
```

The expected output assumes a supported local filesystem and ordinary SQLite locking. The failure occurs at context exit, not inside the body. If a different failure occurs, capture the actual error and environment. Notice that the successful retry is not an automatic repeat of an unknown operation: the program observes the rollback, releases the lock and starts a distinct new operation. This is a deterministic interleaving in one thread, not a stress test.

### Retry design checklist

A lock timeout is not a universal wall-clock budget. Some lock conflicts fail immediately; some queries run longer than the busy timeout. For an application with retries, first determine whether the outcome is known, classify retryable errors specifically, preserve an idempotency key or unique operation ID, use bounded attempts and an overall monotonic deadline (File 14.05), and release transactions before sleeping. Restart an entire failed unit with a fresh appropriate transaction; do not repeat only the last statement of a partially failed unit. For an explicit SQL COMMIT returning BUSY, SQLite may allow retrying that commit while still in the transaction, but that is a separate carefully controlled policy. In this curriculum use the context rollback policy rather than inventing a custom retry loop. Do not retry disk-full, bad input or unknown corruption as if they were contention.

## 9. Nested scopes, savepoints and external effects

The connection context is not a nested-transaction manager. Entering it twice on the same connection does not create two independent atomic units. A helper that performs `with con` while the caller already owns a transaction may commit all pending work at the inner exit. The outer exception then cannot undo those earlier committed changes.

### Demonstration 12 — unsafe nested connection contexts

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con, closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
    try:
        with con, closing(con.cursor()) as cur:
            cur.execute("INSERT INTO jobs VALUES (1)")
            with con:
                cur.execute("INSERT INTO jobs VALUES (2)")
            raise ValueError("outer failure")
    except ValueError:
        pass
    with closing(con.execute("SELECT id FROM jobs ORDER BY id")) as cur:
        print(cur.fetchall())
```

```text
[(1,), (2,)]
```

This negative example demonstrates why helper ownership matters. The inner scope commits both rows. The outer rollback acts on the next transaction. Do not compose `with con` indiscriminately. Use plain helpers that accept a borrowed cursor/connection when the owner manages the transaction. Reserve a savepoint for intentional partial rollback.

### Demonstration 13 — savepoint awareness

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
    with con, closing(con.cursor()) as cur:
        cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
    with con, closing(con.cursor()) as cur:
        cur.execute("INSERT INTO jobs VALUES (1)")
        cur.execute("SAVEPOINT optional_step")
        try:
            cur.execute("INSERT INTO jobs VALUES (2)")
            cur.execute("INSERT INTO jobs VALUES (1)")
        except sqlite3.IntegrityError:
            cur.execute("ROLLBACK TO optional_step")
        cur.execute("RELEASE optional_step")
        cur.execute("INSERT INTO jobs VALUES (3)")
    with closing(con.execute("SELECT id FROM jobs ORDER BY id")) as cur:
        print(cur.fetchall())
```

```text
[(1,), (3,)]
```

A savepoint marks a point inside a transaction. `ROLLBACK TO` undoes changes back to the mark but leaves the savepoint active; `RELEASE` removes the mark. Releasing an inner savepoint is not a durable commit of its changes independent of the outer transaction. Here partial acceptance is intentional, and the outer owner still commits or rolls back the overall transaction. The savepoint name is fixed SQL; do not interpolate untrusted names. Full nested recovery abstractions and driver-specific APIs are deferred.

### Demonstration 14 — rollback does not undo filesystem effects

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "report.txt"
    with closing(sqlite3.connect(":memory:", autocommit=False)) as con:
        with con, closing(con.cursor()) as cur:
            cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
        try:
            with con, closing(con.cursor()) as cur:
                cur.execute("INSERT INTO jobs VALUES (1)")
                path.write_text("draft\n", encoding="utf-8")
                raise ValueError("database operation failed")
        except ValueError:
            pass
        with closing(con.execute("SELECT COUNT(*) FROM jobs")) as cur:
            print(cur.fetchone()[0])
        print(path.read_text(encoding="utf-8").strip())
```

```text
0
draft
```

This is a deliberately flawed workflow, not a recommended publication pattern. The file is outside SQLite's transaction. A network call, cache update, API charge, queue send or email may similarly survive rollback. Avoid doing slow external work while holding database locks. Where suitable, commit the business state together with a durable local intent/outbox row, then let a separate recovery-aware worker publish the external effect. Such a design still requires idempotency and reconciliation; it does not magically provide exactly-once delivery. A filesystem rename can be atomic as a filesystem operation but cannot join a SQLite transaction merely by placing both operations in the same Python context. Advanced distributed consistency is deferred.

## 10. Performance, resource limits and compatibility

The cost of a logical transaction includes SQL execution, index maintenance, page reads/writes, synchronization, possible lock waiting, and connection/cursor setup. For an indexed lookup, the engine often visits a logarithmic number of B-tree levels; actual cost depends on plan, cache, row sizes and storage. A scan can grow with rows visited. A transfer performs a constant number of statements, but that does not mean constant elapsed time regardless of database size or competing processes. Each successful audit row increases storage. An explicit transaction can amortize fixed commit overhead over multiple writes, at the cost of longer lock retention and more pending work. Do not hold an entire unbounded stream in a transaction. Choose a batch boundary according to business invariants, resource budgets and recovery policy, not just convenience.

### Demonstration 15 — controlled batch experiment

Compare 100 identical inserts on two fresh temporary databases. One commits every row; the other commits the entire batch. The modes, schema and data are the same. Time only the writes and transaction completion, not schema creation or verification. The observation is useful for learning but not a production benchmark. Filesystem caching, storage, journal configuration, scheduling and sample size matter. Do not require one version to be faster in a test.

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
from time import perf_counter_ns

with TemporaryDirectory() as directory:
    for batch_size in (1, 100):
        path = Path(directory) / f"batch-{batch_size}.db"
        with closing(sqlite3.connect(path, autocommit=False)) as con:
            with con, closing(con.cursor()) as cur:
                cur.execute("CREATE TABLE jobs(id INTEGER PRIMARY KEY)")
            start = perf_counter_ns()
            for offset in range(0, 100, batch_size):
                with con, closing(con.cursor()) as cur:
                    cur.executemany("INSERT INTO jobs VALUES (?)",
                                    ((i,) for i in range(offset, offset + batch_size)))
            elapsed_ns = perf_counter_ns() - start
        with closing(sqlite3.connect(path, autocommit=False)) as reader:
            with closing(reader.execute("SELECT COUNT(*) FROM jobs")) as cur:
                print(batch_size, cur.fetchone()[0], elapsed_ns >= 0)
```

```text
1 100 True
100 100 True
```

The Boolean check verifies a basic elapsed-time property, not speed. To measure on your machine, print `elapsed_ns` and repeat with fresh files, noting the linked SQLite version, filesystem and configuration. Compare distributions of observations and verify row contents. The single-transaction version cannot partially commit an intermediate batch if later inserts fail; the per-row version can. That semantic difference is often more important than speed. This demonstration does not simulate a crash or guarantee durable physical storage.

### Compatibility and safety checklist

- Python 3.12 introduced `Connection.autocommit` and the `connect` keyword. Python 3.13 still defaults to legacy transaction control; later defaults may change. Select the policy explicitly. With pre-3.12 Python, use an intentionally designed legacy equivalent, not a copied unsupported keyword; the course examples require the newer baseline.
- Python 3.13 emits a `ResourceWarning` when a connection is deleted without explicit closure. Warning configuration and garbage collection are not lifecycle guarantees. Use deterministic cleanup.
- `sqlite3.sqlite_version` identifies the linked SQLite engine, independently of Python's version. Foreign-key support depends on the engine build. Verify per-connection settings before relying on them. Do not assume optional capabilities.
- Use named optional `connect` arguments. Some positional connection parameters are deprecated in Python 3.13; keyword usage avoids impending compatibility problems. Bind SQL values using placeholders; parameterization does not authorize arbitrary query structure or database paths.
- PEP 249 defines a common DB API vocabulary, but different drivers have different configuration, error behavior and context managers. Do not transplant SQLite-specific semantics to PostgreSQL or another driver without checking documentation and tests.
- Use private trusted native paths. SQLite file locks, permissions and sidecar-file behavior vary by platform and filesystem. Do not move or remove a database or its auxiliary files while active. A `TemporaryDirectory` must outlive every database handle that uses it. Avoid using a network filesystem for this lab.
- Limit rows, lengths and numerical ranges before work; avoid arbitrary SQL, arbitrary extensions, untrusted database files and broad exception suppression. A lock wait limit does not enforce memory, CPU, disk or overall execution quotas. Keep logs free of sensitive records.

## 11. Guided practical lab — Atomic workload-unit transfer

**Level:** Intermediate, after the demonstrations. **Objective:** Implement a small service operation that owns its connection and transaction, and prove that two related updates and an audit insert commit together. **Tools:** Python 3.13, `sqlite3`, `contextlib`, `pathlib`, `tempfile`, `unittest`; no external package or service. The records represent synthetic queue counters, not real jobs, money or GPU allocations. The lab intentionally models a fixed number of bins, not an actual job scheduler. Estimated effort: 90–150 minutes including independent tracing and tests.

### Problem and data contract

The tool maintains three bins A, B, C containing integer workload units and an audit history of moves. Each call submits one operation. The operation is valid only if it has a new ID, different source and destination, sufficient source units and enough destination capacity. Do not return success until the transaction context has exited and the connection is closed.

| Field | Type / allowed values | Reason |
|---|---|---|
| `op_id` | exact Python int, 1–1,000,000 | positive, bounded unique operation identifier; bool rejected |
| `source`, `destination` | exact str, one uppercase ASCII letter A–Z; distinct | bounded data; unknown bins rejected by update policy |
| `amount` | exact Python int, 1–1,000 | positive integral count; bool and float rejected |
| `initial` | exact tuple of three exact ints, each 0–1,000 | A, B, C in order, fixed fixture |
| `bins.name` | text primary key, not null | identity; only initialized A, B, C in application |
| `bins.units` | integer storage class, non-null, 0–1,000 | per-bin invariant |
| `moves.op_id` | integer primary key with 1–1,000,000 bound | duplicate detection |
| `moves.source`, `moves.destination` | not-null foreign keys to bins, distinct | audit references |
| `moves.amount` | integer storage class, non-null, 1–1,000 | audit magnitude |

The application rejects Python types before SQL coercion. SQLite affinity can convert values before storage checks, so database constraints complement rather than replace Python validation. The lab's database is initialized by this module and not modified externally. It does not validate all possible externally edited schemas or files. Paths are trusted, authorized local paths chosen by the caller in a private workspace; the initializer expects a new file, not an arbitrary existing database. Each public operation opens a new connection and closes it. `transfer` never changes a caller-owned transaction. `_apply_transfer` borrows a cursor and never owns commit, rollback or closure. The fixture reader returns ordered tuples of bins and moves, capped at 1,000 moves for educational inspection; it is not an unbounded export facility. The audit table can grow across transactions; a production retention and size policy would be necessary.

**Output:** a successful call returns `(op_id, source, destination, amount)` after normal transaction completion and closure. A failed validation raises `ValueError` before opening the database. An unavailable source or destination, insufficient units or insufficient destination capacity raises `TransferRejected`; a duplicate ID raises SQLite's `IntegrityError` at the audit insert. Do not suppress unexpected SQL or OS errors. Failure of the normal database work or commit in the tested cases rolls back the entire move; an unexpected error after commit is a different outcome and requires reconciliation. No blind retries, no `INSERT OR IGNORE` or `REPLACE`, no manual deletion of database files, no hidden commits.

### Step A — Decompose and trace before coding

1. Define the schema and setup a new database with per-connection foreign-key enforcement.
2. Validate input before opening the transaction.
3. Within one transaction, conditionally subtract from the source, conditionally add to the destination and insert the audit record.
4. Treat an affected-row count other than one as a failed logical step, so the owning context rolls back.
5. Close the cursor before transaction exit, close the connection afterward, and report success only after that.
6. Read persisted state using an independent connection.

The debit predicate includes the available balance in the UPDATE. This is preferable to fetching a balance in one transaction and subtracting in a separate transaction based on that stale value. The credit predicate uses `CAPACITY - amount`, which cannot underflow or overflow with the validated range. The source and destination are different, so each update targets a different row. The audit insert intentionally occurs last: it is possible for a duplicate ID to fail after the two updates have been made. The transaction must undo both.

| Starting state | Request | Expected result |
|---|---|---|
| (30,10,0), empty audit | (1,A,B,7) | (23,17,0), audit ID 1 |
| (23,17,0), audit ID 1 | (1,B,C,2) | duplicate ID; same state and audit |
| (23,17,0), audit ID 1 | (2,A,Z,2) | unknown destination; same state and audit |
| (23,17,0), audit ID 1 | (2,A,B,24) | insufficient source; same state and audit |
| (23,17,0), audit ID 1 | (2,A,C,23) | (0,17,23), audit IDs 1 and 2 |
| (0,1000,0) | (1,B,A,1000) | (1000,0,0), valid boundary |
| (1,1000,0) | (1,A,B,1) | destination full; no changes |

Predict why a duplicate can be detected after debit and credit while no inconsistent committed state remains. If you cannot explain that, reread Sections 5–7.

### Step B — Implement the storage component

Save the following block as `transfer_store.py` in a private scratch directory. Read each function before running the code.

```python
import sqlite3
from contextlib import closing

CAPACITY = 1000
MAX_ID = 1_000_000


class TransferRejected(Exception):
    """The requested move cannot be completed under the bin policy."""


def _integer(value, low, high, label):
    if type(value) is not int or not low <= value <= high:
        raise ValueError(f"invalid {label}")


def _validate_move(op_id, source, destination, amount):
    _integer(op_id, 1, MAX_ID, "operation ID")
    _integer(amount, 1, CAPACITY, "amount")
    for label, value in (("source", source), ("destination", destination)):
        if type(value) is not str or len(value) != 1 or not "A" <= value <= "Z":
            raise ValueError(f"invalid {label}")
    if source == destination:
        raise ValueError("source and destination must differ")


def open_db(path):
    """Acquire a new connection and transfer ownership to the caller."""
    con = sqlite3.connect(path, timeout=0.2, autocommit=True)
    try:
        with closing(con.cursor()) as cur:
            cur.execute("PRAGMA foreign_keys=ON")
            if cur.execute("PRAGMA foreign_keys").fetchone() != (1,):
                raise RuntimeError("foreign keys unavailable")
        con.autocommit = False
        return con
    except BaseException:
        # The caller never acquired ownership on this failure path.
        con.close()
        raise


def initialize(path, initial=(30, 10, 0)):
    """Create the lab schema in a fresh authorized database."""
    if type(initial) is not tuple or len(initial) != 3:
        raise ValueError("initial must contain three balances")
    for units in initial:
        _integer(units, 0, CAPACITY, "initial balance")
    with closing(open_db(path)) as con:
        with con, closing(con.cursor()) as cur:
            cur.execute("""CREATE TABLE bins(
                name TEXT PRIMARY KEY NOT NULL,
                units INTEGER NOT NULL
                    CHECK(typeof(units)='integer' AND units BETWEEN 0 AND 1000)
            )""")
            cur.execute("""CREATE TABLE moves(
                op_id INTEGER PRIMARY KEY CHECK(op_id BETWEEN 1 AND 1000000),
                source TEXT NOT NULL REFERENCES bins(name),
                destination TEXT NOT NULL REFERENCES bins(name),
                amount INTEGER NOT NULL
                    CHECK(typeof(amount)='integer' AND amount BETWEEN 1 AND 1000),
                CHECK(source <> destination)
            )""")
            cur.executemany("INSERT INTO bins VALUES (?, ?)", zip("ABC", initial))


def _apply_transfer(cur, op_id, source, destination, amount):
    """Borrow a cursor; inputs are validated; caller owns the transaction."""
    cur.execute("""UPDATE bins SET units = units - ?
                   WHERE name = ? AND units >= ?""", (amount, source, amount))
    if cur.rowcount != 1:
        raise TransferRejected("source unavailable or insufficient units")
    cur.execute("""UPDATE bins SET units = units + ?
                   WHERE name = ? AND units <= ?""",
                (amount, destination, CAPACITY - amount))
    if cur.rowcount != 1:
        raise TransferRejected("destination unavailable or insufficient capacity")
    cur.execute("INSERT INTO moves VALUES (?, ?, ?, ?)",
                (op_id, source, destination, amount))


def transfer(path, op_id, source, destination, amount):
    """Own one logical transfer and return only after successful cleanup."""
    _validate_move(op_id, source, destination, amount)
    with closing(open_db(path)) as con:
        with con, closing(con.cursor()) as cur:
            _apply_transfer(cur, op_id, source, destination, amount)
    return (op_id, source, destination, amount)


def snapshot(path):
    """Inspect a small lab fixture from an independent connection."""
    with closing(open_db(path)) as con:
        with closing(con.cursor()) as cur:
            bins = cur.execute("SELECT name, units FROM bins ORDER BY name LIMIT 4").fetchall()
            moves = cur.execute("""SELECT op_id, source, destination, amount
                                 FROM moves ORDER BY op_id LIMIT 1001""").fetchall()
            if len(bins) != 3 or len(moves) > 1000:
                raise ValueError("outside the lab snapshot contract")
            return (tuple(bins), tuple(moves))
```

This module intentionally separates the acquisition factory from transaction management. `open_db` briefly uses True only before any application writes. It checks the foreign-key flag, then selects False. Its `except BaseException` performs acquisition cleanup and re-raises, not broad error suppression. If cleanup fails, Python retains the exception context; a real service would also record restricted diagnostic evidence. No success is fabricated. `initialize` creates both tables and seed data as one unit. A failed initialization may leave a database file but should not leave a partially committed schema; the private outer workspace owns the file's eventual removal. Reinitialization is not a migration or overwrite command.

`_apply_transfer` never returns an error code that could accidentally result in normal context exit. It raises before proceeding if a row was not updated. The WHERE clauses are fixed and parameters are bound. No helper calls `commit` or nests a connection context. Using a single cursor makes this example easy to trace. `transfer` owns a fresh connection, so it cannot accidentally commit unrelated caller work. In `snapshot`, both SELECTs run inside the same deferred read transaction. Close releases the read transaction. Ordered queries remove accidental dependency on storage order. `LIMIT` restricts result counts but not every engine resource, and the three-bin design assumes a trusted schema. Use different storage APIs for large audit histories.

### Step C — Execute a smoke workflow

Save as `demo_transfer.py` alongside the module. Run `python demo_transfer.py` from that scratch directory. Predict the output first.

```python
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory
from transfer_store import initialize, snapshot, transfer, TransferRejected

with TemporaryDirectory() as directory:
    path = Path(directory) / "units.db"
    initialize(path)
    print(snapshot(path))
    print(transfer(path, 1, "A", "B", 7))
    after_success = snapshot(path)
    print(after_success)
    try:
        transfer(path, 1, "B", "C", 2)
    except sqlite3.IntegrityError:
        print("duplicate rejected")
    print(snapshot(path) == after_success)
    try:
        transfer(path, 2, "A", "Z", 2)
    except TransferRejected:
        print("destination rejected")
    print(snapshot(path) == after_success)
    print(transfer(path, 2, "A", "C", 23))
    print(snapshot(path))
print(path.exists())
```

```text
((('A', 30), ('B', 10), ('C', 0)), ())
(1, 'A', 'B', 7)
((('A', 23), ('B', 17), ('C', 0)), ((1, 'A', 'B', 7),))
duplicate rejected
True
destination rejected
True
(2, 'A', 'C', 23)
((('A', 0), ('B', 17), ('C', 23)), ((1, 'A', 'B', 7), (2, 'A', 'C', 23)))
False
```

The first success persists across reopened connections. The duplicate is a late failure after two UPDATEs; the nonexistent destination is an intermediate failure after the first UPDATE. Both leave the persisted state unchanged. The last operation drains A exactly to zero and still preserves the total 40. The final False verifies removal of the scratch file, not general crash cleanup. All handles have closed before TemporaryDirectory exits.

### Step D — Automated verification

Save as `test_transfer_store.py` alongside the two previous scripts. Run `python -m unittest -v test_transfer_store` and `python -O -m unittest -v test_transfer_store`. `-O` removes ordinary assert statements; the input policy must still hold. The suite uses real SQLite operations, not a mocked database. The deferred foreign-key test intentionally exercises failure during commit. Expected result is all 16 test methods pass; runner duration is environment-specific.

```python
import sqlite3
import unittest
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

from transfer_store import (initialize, open_db, snapshot, transfer,
                            TransferRejected, _apply_transfer)


class TransferTests(unittest.TestCase):
    def setUp(self):
        workspace = TemporaryDirectory()
        self.addCleanup(workspace.cleanup)
        self.path = Path(workspace.name) / "units.db"
        initialize(self.path)

    def test_initial_state(self):
        self.assertEqual(snapshot(self.path),
                         ((('A', 30), ('B', 10), ('C', 0)), ()))

    def test_success_persisted_and_conserved(self):
        self.assertEqual(transfer(self.path, 1, 'A', 'B', 7), (1, 'A', 'B', 7))
        bins, audit = snapshot(self.path)
        self.assertEqual(bins, (('A', 23), ('B', 17), ('C', 0)))
        self.assertEqual(sum(units for _, units in bins), 40)
        self.assertEqual(audit, ((1, 'A', 'B', 7),))

    def test_exact_source_balance(self):
        transfer(self.path, 1, 'A', 'C', 30)
        self.assertEqual(snapshot(self.path)[0], (('A', 0), ('B', 10), ('C', 30)))

    def test_exact_destination_capacity(self):
        path = self.path.with_name('capacity.db')
        initialize(path, (1000, 999, 0))
        transfer(path, 1, 'A', 'B', 1)
        self.assertEqual(snapshot(path)[0], (('A', 999), ('B', 1000), ('C', 0)))

    def test_maximum_amount_and_id(self):
        path = self.path.with_name('max.db')
        initialize(path, (1000, 0, 0))
        transfer(path, 1_000_000, 'A', 'C', 1000)
        self.assertEqual(snapshot(path),
                         ((('A', 0), ('B', 0), ('C', 1000)),
                          ((1_000_000, 'A', 'C', 1000),)))

    def test_insufficient_source(self):
        before = snapshot(self.path)
        with self.assertRaises(TransferRejected):
            transfer(self.path, 1, 'A', 'B', 31)
        self.assertEqual(snapshot(self.path), before)

    def test_destination_full_undoes_debit(self):
        path = self.path.with_name('full.db')
        initialize(path, (1, 1000, 0))
        before = snapshot(path)
        with self.assertRaises(TransferRejected):
            transfer(path, 1, 'A', 'B', 1)
        self.assertEqual(snapshot(path), before)

    def test_missing_source_and_destination(self):
        before = snapshot(self.path)
        for source, destination in [('Z', 'A'), ('A', 'Z')]:
            with self.subTest(source=source, destination=destination):
                with self.assertRaises(TransferRejected):
                    transfer(self.path, 1, source, destination, 1)
                self.assertEqual(snapshot(self.path), before)

    def test_duplicate_undoes_both_updates(self):
        transfer(self.path, 1, 'A', 'B', 7)
        before = snapshot(self.path)
        with self.assertRaises(sqlite3.IntegrityError):
            transfer(self.path, 1, 'B', 'C', 2)
        self.assertEqual(snapshot(self.path), before)
        transfer(self.path, 2, 'B', 'C', 2)
        self.assertEqual(snapshot(self.path)[1], ((1, 'A', 'B', 7), (2, 'B', 'C', 2)))

    def test_invalid_input_before_opening(self):
        invalid = [(True, 'A', 'B', 1), (0, 'A', 'B', 1),
                   (1_000_001, 'A', 'B', 1), (1, 'A', 'B', True),
                   (1, 'A', 'B', 0), (1, 'A', 'B', 1001),
                   (1, 'A', 'B', 1.0), (1, 'A', 'A', 1),
                   (1, 'a', 'B', 1), (1, 'AA', 'B', 1),
                   (1, 'A', "B'", 1), (1, 'A', None, 1)]
        absent = self.path.with_name('absent.db')
        before = snapshot(self.path)
        for args in invalid:
            with self.subTest(args=args):
                with self.assertRaises(ValueError):
                    transfer(absent, *args)
                self.assertFalse(absent.exists())
                with self.assertRaises(ValueError):
                    transfer(self.path, *args)
                self.assertEqual(snapshot(self.path), before)

    def test_invalid_initial_balances(self):
        for initial in [(1, 2), (True, 0, 0), (0, -1, 0), (0, 0, 1001)]:
            with self.subTest(initial=initial):
                path = self.path.with_name('invalid.db')
                with self.assertRaises(ValueError):
                    initialize(path, initial)
                self.assertFalse(path.exists())

    def test_borrowed_helper_never_commits(self):
        before = snapshot(self.path)
        with closing(open_db(self.path)) as con:
            with self.assertRaises(RuntimeError):
                with con, closing(con.cursor()) as cur:
                    _apply_transfer(cur, 1, 'A', 'B', 1)
                    raise RuntimeError('caller aborts')
        self.assertEqual(snapshot(self.path), before)

    def test_constraint_and_foreign_key_enforcement(self):
        before = snapshot(self.path)
        with closing(open_db(self.path)) as con:
            with self.assertRaises(sqlite3.IntegrityError):
                with con, closing(con.cursor()) as cur:
                    cur.execute("UPDATE bins SET units=-1 WHERE name='A'")
            with self.assertRaises(sqlite3.IntegrityError):
                with con, closing(con.cursor()) as cur:
                    cur.execute("INSERT INTO moves VALUES (1, 'A', 'Z', 1)")
        self.assertEqual(snapshot(self.path), before)

    def test_context_and_cursor_lifetimes(self):
        with closing(open_db(self.path)) as con:
            with con, closing(con.cursor()) as cur:
                cur.execute('SELECT 1')
                self.assertEqual(cur.fetchone(), (1,))
            with self.assertRaises(sqlite3.ProgrammingError):
                cur.execute('SELECT 1')
            with closing(con.execute('SELECT 2')) as cur2:
                self.assertEqual(cur2.fetchone(), (2,))
        with self.assertRaises(sqlite3.ProgrammingError):
            con.cursor()

    def test_real_commit_failure_and_recovery(self):
        path = self.path.with_name('deferred.db')
        with closing(open_db(path)) as con:
            with con, closing(con.cursor()) as cur:
                cur.execute('CREATE TABLE p(id INTEGER PRIMARY KEY)')
                cur.execute('''CREATE TABLE c(id INTEGER PRIMARY KEY,
                    pid INTEGER REFERENCES p(id) DEFERRABLE INITIALLY DEFERRED)''')
            body_completed = False
            with self.assertRaises(sqlite3.IntegrityError):
                with con, closing(con.cursor()) as cur:
                    cur.execute('INSERT INTO p VALUES (1)')
                    cur.execute('INSERT INTO c VALUES (1, 9)')
                    body_completed = True
            self.assertTrue(body_completed)
            with closing(open_db(path)) as reader, closing(reader.cursor()) as cur:
                self.assertEqual(cur.execute('SELECT COUNT(*) FROM p').fetchone(), (0,))
                self.assertEqual(cur.execute('SELECT COUNT(*) FROM c').fetchone(), (0,))
            with con, closing(con.cursor()) as cur:
                cur.execute('INSERT INTO p VALUES (9)')
                cur.execute('INSERT INTO c VALUES (1, 9)')
        with closing(open_db(path)) as reader, closing(reader.cursor()) as cur:
            self.assertEqual(cur.execute('SELECT * FROM c').fetchall(), [(1, 9)])

    def test_audit_and_balance_across_multiple_calls(self):
        transfer(self.path, 2, 'A', 'B', 5)
        transfer(self.path, 1, 'B', 'C', 4)
        self.assertEqual(snapshot(self.path),
                         ((('A', 25), ('B', 11), ('C', 4)),
                          ((1, 'B', 'C', 4), (2, 'A', 'B', 5))))


if __name__ == '__main__':
    unittest.main()
```

### Step E — Debugging and independent guided modifications

Draw the state transition for `test_duplicate_undoes_both_updates`. Before the error, B is 17 and C is 0. The pending updates are B=15, C=2. The duplicate audit insert fails. If the exception escapes the context, rollback should restore B=17 and C=0. Test both balances and the audit rows, not just the count. A test of the exception alone could pass even when the transaction incorrectly commits partial work. A test of only the total could pass even if the wrong destination was credited.

In a disposable copy of the code, try a deliberately wrong implementation that commits inside `_apply_transfer` after the debit. Do not change the tests. Run the duplicate and missing-destination tests; explain why they fail, restore the correct implementation, then rerun all tests. Do not copy this deliberate defect back into the main lab. Repeat with `units > ?` instead of `units >= ?` in the debit predicate. Explain the off-by-one problem and demonstrate that a zero remaining balance is valid. If a mutation is not detected, add a meaningful test rather than weakening a test or claiming success. Keep the correct and mutated runs separate.

For additional practice, create a test that raises a synthetic application error after all three writes and before commit using the borrowed helper. The supplied test already checks the expected persisted state; independently reproduce its logic without reading the test. Then explain why moving the exception handler inside the context changes the outcome. Use a separate file and never execute deliberate defects against an existing database.

### Acceptance, complexity and evidence

The lab is acceptable when both execution modes pass all tests, the smoke output matches the expected state, a genuinely failed commit is observed after the body completed, failed operations preserve both tables, and connection/cursor closure is demonstrated. Capture the version, command, fixture, expected/actual output, test counts, any errors and their corrective actions. The maximum individual update magnitude is 1,000, the fixed number of bins is three, and one call writes at most one audit row. The snapshot cap bounds materialized result rows, not disk growth. Work includes a fixed number of SQL statements per move; primary-key lookups and index insertions depend on tree size and storage. Closing every per-operation connection simplifies ownership at the cost of setup overhead. Reuse/pooling is an architectural option only when transaction state, thread ownership and reset behavior can be guaranteed; not part of this lab. No concurrency or availability guarantee is inferred from a single-process test.

## 12. Independent practical exercises

These are unsolved implementation tasks. Use Python 3.13, `sqlite3`, `closing`, `TemporaryDirectory`, and `unittest` in a private scratch directory. Apply the same explicit `autocommit=False` policy except the controlled setup phase before enabling foreign keys. For each exercise, write a small contract and expected state before code, trace a normal case, then implement tests. Do not use AI to generate your first implementation. All exercises must reject invalid types explicitly, use fixed SQL and bound values, close every resource, and record normal, boundary, invalid and failure results. Only use synthetic fixtures and no untrusted database paths. No existing files are to be overwritten. The examples are acceptance fixtures, not a complete solution.

### Exercise A — Atomic sensor-registration batch (beginner)

**Objective:** Reinforce multi-statement transactions and exception propagation (Sections 4–6). **Prerequisites:** basic loops, tuples, INSERT, CHECK, UNIQUE, resource cleanup. **Problem:** Register between 1 and 20 sensor records as one unit. Each record is a tuple `(id, label)` with exact int ID in 1–100 and exact str label of 1–16 uppercase ASCII letters. The database table has a unique integer ID, unique non-null label, and appropriate range/non-null checks. Validate the batch shape (a list of tuples) and record values before writes. No deduplication or silent conflict skipping. Existing IDs and labels cause failure; the entire batch must be rejected, including rows inserted before the collision.

**Input/output:** Start with `(1,'TEMP')`. Batch `[(2,'CPU'),(3,'GPU')]` succeeds, and the sorted rows become `[(1,'TEMP'),(2,'CPU'),(3,'GPU')]`. A later batch `[(4,'MEM'),(2,'NET')]` fails; row 4 must not appear. Empty or 21-record batch is invalid by contract. Return accepted count only after commit and closure; invalid input raises ValueError, uniqueness failures propagate IntegrityError. Reopen for persistence verification.

**Decompose:** create table separately, validate shape/ranges, then implement one connection owner and one borrowed insertion helper. Trace the late duplicate. **Hints:** (1) place the transaction around the full loop; (2) consider `executemany` once the entire bounded list is valid; (3) catch IntegrityError after context exit. **Tests:** singleton batch; 20 records with distinct valid labels; duplicate within batch and against existing records; bool ID; Unicode/nonconforming label; deliberate exception after the first insert. Compare exact rows and test closure by using a captured handle in an isolated test. Time grows with batch size and SQL/index work; prevalidation is O(n) for a bounded list. Submit implementation, tests, actual logs and a short explanation of why a single-row transaction per record is wrong for this contract. Pass only if no partial rows persist.

### Exercise B — Two-table run completion (intermediate)

**Objective:** Make a cross-table state transition atomic (Sections 2, 6–7). **Problem:** A synthetic run registry stores `runs(id, status)` and `metrics(run_id, count)`. IDs are exact ints 1–100, status is `PENDING` or `DONE`, count is exact int 0–10,000. `run_id` is a unique foreign key. Initialize run 1 and run 2 as PENDING. Completing a run inserts one metric and changes its status from PENDING to DONE. An unknown or already-completed run fails. The only valid state is a DONE run with exactly one metric or a PENDING run with none. Do not use `INSERT OR REPLACE`. Decide statement order and explain it.

**Fixture:** `complete(1, 0)` succeeds; run 1 is DONE with metric 0 and run 2 stays PENDING. `complete(1, 5)` is rejected; metric remains 0. `complete(99, 1)` is rejected. Simulate failure between the two writes in a separate private test implementation. Verify run 2 remains PENDING with no metric. Accept boundary count 10,000; reject 10,001 and booleans. **Guidance:** define a conditional update with status predicate; verify rowcount; use a unique metric key and foreign key configured outside the transaction. Keep status and metric queries ordered by ID. If a cursor raises, let the owner roll back. **Testing:** compare full tables, include an invalid input that never opens a file, test rollback after a late SQL failure, and test repeated open/close. Time includes lookup and index insertion, memory includes result rows; use bounded fixtures. Deliver code, tests and an invariant trace. Do not count a failure as recovered unless the persisted state is verified.

### Exercise C — Commit-time rejection and explicit recovery (intermediate)

**Objective:** Distinguish successful statements from successful commit (Sections 7–8). **Problem:** Create a parent table of dataset IDs 1–100 and a child table of validation record IDs 1–100 referencing a parent, using `DEFERRABLE INITIALLY DEFERRED`. Use only exact ints. Configure foreign keys before False. Implement an owner using explicit `commit`/`rollback` within guarded lifetime management instead of `with con`. The commit itself must be in the guarded scope. After a failure, do not reuse the connection unless its state is known; close and verify with a new connection.

**Fixture:** Insert parent 1 and child 1 referencing parent 2; both statements can succeed, but commit must fail. Expected parent and child counts 0. Then insert parent 2 and child 1 referencing 2 in a new authorized unit; expected rows `(2,)` and `(1,2)`. Boundary: child ID 100; invalid: non-integer IDs and missing foreign key. **Hints:** (1) use a fresh database per scenario; (2) set a flag just before commit to prove the body completed; (3) catch the commit error outside the operation's owning scope, then inspect persisted state. Test failure, normal recovery, cursor closure, connection closure and cleanup. Avoid assuming every `OperationalError` is a lock failure. If you simulate rollback failure using a small fake resource, label the result as a simulation; do not claim it reproduces SQLite I/O failure. Deliver code, tests and a written comparison of explicit and context-managed transaction policies. No blind retry or change of `autocommit` during cleanup.

### Exercise D — Intentional partial recovery using a savepoint (advanced within scope)

**Objective:** Reason about partial acceptance without accidental nested commits (Section 9). **Problem:** Build a batch with a mandatory header `(batch_id)` and optional item IDs. IDs are exact int 1–100. A batch contains 1–10 item IDs; each optional item is unique within that batch. Insert header and process items in input order. Duplicate items are an intentional rejection, not fatal to the batch. Each item consists of an item row and a matching detail row. A rejected item's changes must be removed, while accepted items remain pending until the entire outer batch commits. An unexpected outer failure must remove header and all accepted items. Use a fixed savepoint name, no dynamic SQL names and no inner `with con`. Define details with a non-null foreign key and integer payload 0–100. Establish which error represents the intentionally recoverable duplicate; propagate other errors rather than treating every IntegrityError as optional rejection.

**Fixture:** batch 1, items `[1,2,1,3]` with payload equal to item ID; expected committed header 1, items 1,2,3 and matching detail rows, accepted=3 rejected=1. For a separate batch, force an unexpected failure after accepting item 2; expect no header or items from that batch. Boundary: 10 items; invalid: empty list, 11 items, True, negative ID. **Hints:** begin the savepoint before the two item writes; on a recognized rejection roll back to it, then release it; release is not an independent commit. Test duplicate, a detail failure, outer abort, ordered audit counts and cleanup. Keep the item list bounded and distinguish selected recoverable errors from severe engine failure. Submit a transaction trace diagram and independent tests. Pass only if the outer abort removes everything and the recoverable path matches its contract.

## 13. Integrated mini-project — Local dataset run ledger

**Context:** A local data-engineering utility receives a bounded result batch from a synthetic validation run. It must record the run and its per-category accepted record counts, and mark the run completed only when the entire batch is consistent. This is a small lesson-level project, not the module capstone. It connects the structured records of Module 07, validation and cleanup of Module 06, SQLite schema and CRUD from File 14.11, and transaction management from this lesson. It does not require real ML datasets, network calls or concurrency frameworks.

**Architecture and responsibilities:** a pure validator converts an already parsed bounded Python mapping into a validated immutable representation; a database factory configures and returns a connection; a borrowed storage helper performs parameterized SQL; the application service owns the transaction and lifetime; a separate query/report component inspects committed state; the test suite uses temporary files and independent reference state. Do not have the report component silently commit or close another component's connection. Keep the schema simple and initialization separate from run ingestion. In a private scratch directory you may use `ledger.py`, `demo_ledger.py`, `test_ledger.py` and an evidence note; these are scratch deliverables, not new curriculum-tree files.

### Functional contract and fixtures

The input is a Python dictionary with exactly `run_id` (exact int 1–1,000), `expected_total` (exact int 0–10,000), `counts` (exact list, 1–20 tuples). Each tuple `(category, count)` has category exact str of 1–8 ASCII uppercase letters, count exact int 0–10,000. Categories must be unique within a run and the sum must equal `expected_total`. Validate before opening the database. Require a unique run ID. A completed run has exactly its declared categories and total; no partially stored run is valid. Define `runs(run_id, expected_total, status)` with a constrained status, and `counts(run_id, category, count)` with a composite primary key and foreign key. Insert the pending run, insert all count rows, mark complete with a conditional update, then commit. No `IGNORE` or `REPLACE`; duplicate runs are errors. Return a receipt containing ID and total after successful completion. Do not write a report file inside the transaction. A separate bounded report query returns only committed completed runs, ordered by ID. Limit the report to at most 100 rows and verify the limit. Storage can grow; do not represent this cap as a disk quota.

| Scenario | Input | Expected persisted result |
|---|---|---|
| Success | `{'run_id':1,'expected_total':7,'counts':[('CPU',3),('GPU',4)]}` | run 1 DONE, two counts totaling 7 |
| Zero valid total | `{'run_id':2,'expected_total':0,'counts':[('CPU',0)]}` | run 2 DONE, one count of 0 |
| Duplicate ID | repeat run 1 | IntegrityError; run 1 unchanged |
| Mismatched total | run 3, expected 8, counts 3+4 | validation rejection; no run 3 |
| Invalid field | run ID True, or extra mapping key | ValueError; no file opened by ingestion |
| Mid-unit failure | intentionally fail after first count insert in a private test copy | no new run or counts |
| Commit failure | separate deferred-FK test fixture from Exercise C | body completed, commit rejected, no pending records persist |

**Non-functional requirements:** use trusted absolute temporary paths, fixed SQL templates and bounded data; record errors without dumping input records or secrets; maintain short transactions; no arbitrary queries, network, shell commands, real files or external dependencies. No retries are implemented. If a caller asks whether a prior operation succeeded after an uncertain error, query the unique run ID in committed state instead of blindly re-inserting it. If existing ID matches, reconciliation is separate from acceptance of a new request. Document the difference between duplicate rejection and an idempotent response protocol. Do not claim production durability, concurrency or crash resilience from the lab.

### Implementation milestones

1. Write your invariant and table schema; predict the fixture outcomes. Review the expected error and ownership policy before writing SQL.
2. Implement validation and pure total computation. Test empty, duplicate categories, count boundaries, wrong types and total mismatch. Verify the input mapping is unchanged.
3. Configure database and create schema in one setup transaction. Test foreign-key enforcement and fresh initialization.
4. Implement a borrowed insert helper and owning run service. Verify correct ordering and exact results using a reopened connection. Handle normal completion separately from failure.
5. Add a deliberate mid-operation failure in an isolated test version, and an independent deferred constraint test. Ensure partial records are absent. Demonstrate connection and cursor cleanup on success and failure. Restore the correct version.
6. Implement a bounded report. Independently compute expected totals and rows using plain dictionaries and loops for at least 20 synthetic run configurations, including zeros and limits. Compare actual output, not just row counts.
7. Run the complete suite in normal and optimized mode, document observed results and explain remaining constraints. Perform a code review without AI: identify which statements change database state and which scopes own commit and close.

**Deliverables and acceptance:** readable source files and tests, a short architecture note, schema and input contract, expected versus actual fixtures, version/command records, failure reproduction and restoration logs, and a limitation section. The project passes when every stated scenario is verified, both tables satisfy the invariant after each successful or failed operation, and the database is removed after all connections close. Demonstrate at least one mutation test that catches an unintended commit or incorrect total predicate. No project solution is supplied here. You must implement and defend it independently; passing the guided lab is not evidence of project completion.

## 14. Assessment — explain, trace, implement and defend

Answer without opening the lesson, then consult it to identify mistakes. Record initial and revised answers separately. The questions progress from recall to application; coding questions must be answered with runnable local evidence. The guided outputs are not a solution key to the independent tasks.

1. Define connection, cursor, statement and transaction. Which object owns commit?
2. Explain why `with con` is not equivalent to `with closing(con)`.
3. Define atomicity, consistency, isolation and durability using a two-row transfer.
4. Why can a transaction be atomic yet violate an application invariant?
5. What does `con.in_transaction=True` tell you? What does it not tell you?
6. Why can `in_transaction` remain True immediately after successful commit with False?
7. Compare the three Python 3.13 autocommit policy values.
8. What changed in Python 3.12? Why should you not rely on the default?
9. Why does `con.rollback()` have no effect in True mode?
10. When can assigning `autocommit=True` commit existing work?
11. Explain the relation between `isolation_level` and legacy mode.
12. Trace two inserts, a duplicate constraint violation and an exception caught inside the context. What persists and why?
13. Repeat the trace with the exception caught outside the context.
14. Explain why `executemany()` alone does not guarantee batch atomicity.
15. Why must a commit attempt be inside the guarded scope?
16. Distinguish an immediate constraint violation from a deferred foreign-key violation.
17. Why must foreign keys be enabled before entering a multi-statement transaction? How do you verify the setting?
18. What does a normal return from a `with con` body imply? Why can returning False on failure be dangerous?
19. Trace nested connection contexts; can the outer rollback reverse an inner commit?
20. Distinguish savepoint creation, rollback to savepoint and release. Does inner release persist independently?
21. Explain why a reader can fail to see a newly committed row until its own read transaction ends.
22. Why can a writer's commit fail when a reader holds a lock in rollback-journal mode?
23. Distinguish a busy timeout from an overall execution deadline.
24. Explain why a file write inside a database transaction is not rolled back with the database.
25. Design an error-handling policy for a duplicate ID, invalid input, busy lock and uncertain post-commit failure. Explain why they differ.
26. Given A=8, B=997, capacity 1000, attempt A→B of 4. Trace the failed unit and expected reopened state.
27. Implement a two-row rollback demonstration with an explicit application exception; show success persists in a separate transaction and failure does not.
28. Create a real deferred constraint failure after successful statements, then verify both tables from a new connection and recover with valid work.
29. In an independent temporary implementation, deliberately move a commit into a borrowed helper. Write a test that catches it and restore correct code.
30. Defend a batch size and transaction boundary for an ML data-quality job. Explain resource and recovery trade-offs, external side effects, and why your tests do not establish crash durability or production readiness.

### Assessment scoring and remediation

Award one point per question only when the explanation is correct and required execution evidence is present. A suggested threshold is 24/30 with all safety-critical questions 2, 7, 12–19, 22, 24–29 correct after remediation. A wrong answer to any of these means revisit the relevant section even if total score is high. If you cannot explain commit and close, repeat Demonstrations 1–6 without copying. If you confuse statement and transaction failure, trace Demonstrations 7–9 and compare two variants. If locking is unclear, redraw the writer/reader interleaving from Demonstrations 10–11. If an independent implementation fails, minimize the fixture, preserve the tests, repair the owner or predicate, and run new tests on fresh data. Passing the score alone is insufficient: finish the independent coding tasks and explain your own implementation.

## 15. Systematic debugging, engineering review and AI-assisted coding

Start with the smallest reproducible fixture, not an existing production database. Write down the expected committed state before executing a step. Verify the Python and SQLite versions and transaction policy. Record the point where a failure occurred (validation, acquisition, configuration, statement, commit, rollback, cleanup or response). In a safe live connection inspect `in_transaction` and the exception type/code; never inspect it after closure. Trace the owning function and context boundaries. Determine whether a helper accidentally commits, whether a handler suppresses exceptions, and whether a cursor retains a read result. Use a new connection for persistence checks. Compare exact rows and invariants, not just printed messages or counts. Preserve the original traceback in local diagnostics. After repair, rerun normal and negative tests, optimized-mode tests and resource cleanup checks.

| Symptom | Likely issue | Investigation / corrective action |
|---|---|---|
| First row persists after second row fails | True mode, internal commit, caught exception inside context | Confirm mode and owner; move handler outside; remove helper commit. |
| `in_transaction` still True after commit | Expected False-mode behavior | Check actual persisted rows through another connection. |
| `cannot start a transaction within a transaction` | Explicit BEGIN inside already-open transaction | Choose one transaction policy; do not mix BEGIN with False. |
| `database is locked` | competing reader/writer, long transaction | End owned transaction, inspect native code and bounded wait; no blind retry. |
| Foreign-key violation not raised | setting disabled or set inside transaction | Enable and verify on each connection before False. |
| Body printed success, function raised on exit | commit failure or cleanup failure | Separate body completion from receipt; inspect committed state. |
| Connection appears usable after with | context only completed transaction | Add explicit closing scope. |
| `ProgrammingError` on later fetch | closed cursor or connection | Clarify owner; materialize bounded rows inside lifetime. |
| Duplicate operation results in moved balances | missing rollback, `OR IGNORE`, commit inside helper | Check unchanged balances and audit, not exception alone. |
| Report exists despite rollback | external effect outside database | Separate publication/reconciliation; do not assume rollback undoes files. |

AI coding tools may offer plausible-looking transaction code that fails at the boundary. Common defects include omitting `autocommit=False`, toggling True to “reset” state, moving commit into a helper, swallowing `IntegrityError`, deleting a failure test, mocking the engine so every write appears successful, adding broad retries, and treating a successful body as proof of persistence. Independently inspect every SQL statement and every ownership change. Do not pass private database paths, credentials, records or error dumps to AI tools. Never execute agent-proposed shell or database commands against existing data. Use a private scratch fixture.

First solve an exercise without AI. Then, if you use a tool for review, ask for explanation of specific invariants, not a rewrite of the tests to make failures disappear. Predict a holdout case (e.g., exact source exhaustion plus late duplicate or full destination) before accepting changes. Preserve the independent expected result. Run the unchanged tests on original and mutated code; inspect whether mutation detection tests the intended failure rather than an unrelated syntax error. After restoration rerun tests in both modes. Reproduce the solution from a blank scratch file and explain the transaction ownership without looking at generated code. Distinguish AI claims, your predictions, actual observations and verified results.

For each activity record the command, Python and SQLite versions, fixture identity, expected outcome, actual outcome, test methods and counts, failure details, corrective changes, cleanup evidence, and unresolved limitations. A passing mocked test does not prove real database behavior. A real local test does not prove cross-platform or crash behavior. A completed document does not demonstrate independent competence.

## 16. Engineering applications and decision reference

Local feature caches, dataset registries, experiment metadata, processing checkpoints, queue counters, validation results and command-line storage tools often need several changes to succeed as one logical operation. A transaction is useful where those changes belong to the same database and share an invariant. For example, updating a local processing checkpoint and storing the associated accepted-row count in the same database avoids a checkpoint that points beyond stored data. It does not undo already processed external objects. For API-driven or distributed AI systems, the database is only one consistency boundary; request deduplication, reconciliation, outbox patterns and durable job orchestration are separate architectural concerns.

| Need | Suitable approach in this lesson | Limit / trade-off |
|---|---|---|
| One related group of writes | explicit False mode with one owning `with con` | short unit, exception escape, commit can fail |
| Ensure handle release | outer `closing` or `try/finally` | cleanup itself may fail; does not commit |
| Use several helpers in one unit | borrowed cursor/connection, no hidden commits | explicit contract required |
| Known optional substep | fixed savepoint in caller-owned transaction | not a nested durable commit; explicit error policy |
| Need read/write isolation evidence | separate connection and ordered state inspection | reader snapshots and locks matter |
| Duplicate operation | unique ID and explicit rejection/reconciliation | not a complete idempotent API |
| Large workload | bounded logical batches and measured costs | partial completion semantics change across commits |
| External effects | separate publication/reconciliation after commit | database rollback cannot reverse outside effects |
| Production distributed workloads | defer to downstream Data Engineering and systems design | SQLite lab is not a distributed database architecture |

The central engineering rule is to define the unit before selecting the API. A context manager can implement a policy, but only if its scope matches the application's invariant. Keep setup, transaction work, commit, response, close, and external effects distinct. Choose precise validation, constrained schemas, bounded inputs, and independent tests. Optimize only after correctness and recovery semantics are established.

## 17. Mastery verification and progression boundary

Complete this checklist with actual evidence, not by checking boxes after reading:

- [ ] I can explain transaction state versus connection and cursor lifetime without assistance.
- [ ] I can use explicit False mode and enable required PRAGMAs before it, verifying settings.
- [ ] I can implement the nested `closing` and transaction scopes correctly from memory.
- [ ] I can trace pending and committed states for successful and failed multi-row operations.
- [ ] I can reproduce a native commit-time constraint failure and verify all affected rows from a fresh connection.
- [ ] I can explain the difference between normal statement failure and transaction failure, including exception suppression and `executemany`.
- [ ] I can detect hidden commits in helpers and explain why nested connection contexts are dangerous.
- [ ] I can distinguish rollback from external effects and design a bounded recovery policy without blind retries.
- [ ] I can validate exact input types, bind SQL values, reject duplicates, maintain invariants and verify cleanup.
- [ ] I have completed the guided lab and all four independent exercises with reproducible evidence.
- [ ] I have independently implemented and tested the mini-project, including failure and mutation tests, without depending on generated solutions.
- [ ] I have met the assessment threshold and remediated every safety-critical mistake; I can defend my design without AI assistance.

If any required item is missing, record the specific blocker and repeat the relevant task on fresh synthetic data. Do not mark mastery solely from source review or document generation. This file completes the intended database-access and transaction-lifecycle topic sequence in SC04, subject to the learner's actual mastery and curriculum governance. The next scheduled topic is `SC05-Security-Identifiers-and-Configuration/12-hashlib-hmac-secrets-and-uuid.md`. That topic is not introduced here beyond identifying the learning sequence. Wait for the next instruction before proceeding.
