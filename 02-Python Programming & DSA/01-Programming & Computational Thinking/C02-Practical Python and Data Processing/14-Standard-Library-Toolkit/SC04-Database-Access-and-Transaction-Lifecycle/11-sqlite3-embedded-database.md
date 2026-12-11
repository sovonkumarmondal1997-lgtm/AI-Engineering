# SQLite3 Embedded Database

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC04-Database-Access-and-Transaction-Lifecycle  
> **File:** 11-sqlite3-embedded-database.md  
> **Sequence:** 45/88 in category; 13/26 in module  
> **Baseline:** Python 3.13; standard library only  
> **Suggested study time:** 5–7 hours, adjusted after the diagnostic.

## 1. Purpose, prerequisites and outcomes

Imagine a local data-quality tool that records each dataset's name, identifier and number of accepted records. A list of dictionaries works while the program is running. Saving the list to JSON makes it persistent, but finding a particular record, modifying one field and protecting unique identifiers all become responsibilities of your own program. An embedded relational database supplies a reusable engine for these operations. Your Python code still defines the meaning of the data, controls authorization and validation, and decides what constitutes a successful operation.

This lesson teaches SQLite as a **local storage component controlled through Python**. It is not a complete SQL course, a database-administration course, or a replacement for the later Data Engineering discipline. It prepares you for the next lesson on transaction policies and resource lifetimes. We use short explicit transactions here; advanced rollback design, transaction-mode comparisons, retry policy and commit-failure analysis belong to that next lesson. Index design, normalization theory, query optimization, enterprise data modeling, distributed transactions and client/server architecture remain downstream.

### Prerequisite diagnostic

Before coding, answer these without assistance:

| Question or task | Required readiness | Remediation |
|---|---|---|
| Create a list containing two dictionaries with `id` and `name`. | Records, collections | C01 lists and dictionaries; Module 07 structured records |
| Write a function returning a record or `None` by ID. | Loops, functions, return values | C01 functions and control flow |
| Explain why `(1,)` is different from `(1)`. | Tuple syntax | C01 sequences |
| Catch a `ValueError` without hiding unrelated exceptions. | Exception taxonomy | Module 06 |
| Explain what a context manager releases. | Resource ownership | Module 06 resource cleanup |
| Create a temporary directory and join a filename to it. | Native paths, temporary resources | Module 07 paths; lessons 14.09 and 14.17 |
| Distinguish a JSON number from a quoted numeric string. | Structured types and boundary validation | Module 07 JSON |

You need not know SQL beforehand. The minimal SQL vocabulary is introduced here. If you cannot complete the first five tasks, review the named prerequisites before attempting the guided lab.

By the end you should be able to explain embedded versus server databases; create constrained tables; insert, read, update and delete rows; bind values safely; distinguish missing data from failures; read result metadata; use bounded result retrieval; prove persistence by reopening a database; reject duplicate and invalid records; close connections and cursors; and choose SQLite only when the workload and deployment permit it.

### Environment and safety contract

Check your interpreter with `python --version`, and run `python -m sqlite3 -v` to inspect the linked SQLite version (the module CLI exists in Python 3.12+). On Windows, use `py -3.13` if that is your configured interpreter. Use the same interpreter to run examples and tests. If `import sqlite3` fails, consult the Python distribution documentation: some custom builds omit this optional standard-library extension. Do not install arbitrary packages advertised as replacements.

Every exercise uses synthetic records, `:memory:` or a fresh `TemporaryDirectory`. No existing database, system directory, credentials, network services, production data or downloaded database files are needed. The temporary workspace belongs to you; never substitute a path supplied by an untrusted user. Close all connections before the directory is removed. In scripts, the working directory is not a permission boundary. Use explicit absolute paths for local files. Save temporary scripts in a private scratch directory, not new folders in the curriculum tree. Never name your own script `sqlite3.py` because it may shadow the library.

All `text` output blocks below describe expected outputs, not a substitute for your actual execution logs. For code blocks marked with a filename, save the entire block under that filename. Other demonstrations are independent scripts. No exercise requires a shell command constructed from input.

## 2. Embedded relational database mental model

A database is an organized collection of data. A database management system (DBMS) interprets queries, reads and changes stored data, enforces constraints, and coordinates access. SQL is a declarative language: you specify the desired rows or change, rather than the exact Python loop or physical access path. SQLite is a relational database engine implemented as a library that runs inside the application process. It does not need a separate server to accept SQL over a network.

```text
Python caller: validation, business rules, error handling
                    |
             sqlite3 DB-API interface
                    |
      SQLite engine: parse -> plan -> execute
                    |
    page cache / B-tree storage / transaction machinery
                    |
       OS file operations OR in-memory storage
```

In a PostgreSQL-style client/server system, the application normally communicates with a separate server. SQLite calls run through an extension into the library in the same process. This reduces deployment complexity but does not remove the need to handle concurrent access, file permissions, database corruption, backups and schema changes. There may be multiple connections and multiple processes using a local database; SQLite coordinates them through its storage and locking mechanisms. Only one write transaction can proceed at a time for a database, although multiple readers can operate subject to the journal mode and locking conditions.

### Relational vocabulary

| Term | Meaning | Example |
|---|---|---|
| Table | Named set of structured rows | `items` |
| Column | Named attribute | `name`, `quantity` |
| Row | One stored record | `(1, 'sensor', 5)` |
| Schema | Declared structure and constraints | ID is primary key; quantity is nonnegative |
| Primary key | Identifier for a row | `id = 1` |
| Unique constraint | No duplicate non-NULL constrained values | item name |
| Foreign key | Reference to a parent row | measurement references sensor ID |
| Query | Request for a result | select item names |
| Transaction | Logical unit of database work | register two related records together |
| Connection | Handle to a database session | Python `Connection` |
| Cursor | Object that executes a statement and traverses its results | `con.cursor()` |

A table is not a Python list. Rows have no guaranteed presentation order unless the query explicitly specifies ordering. The identifier is a logical key, not a zero-based list index. Row position after sorting or deleting is not identity. SQL also supports `NULL`, which represents absent or unknown information and has different comparison semantics from an empty string or zero.

For example, a catalog contains these logical rows:

| id | name | quantity |
|---:|---|---:|
| 1 | sensor | 5 |
| 2 | cable | 0 |

The zero means the known quantity is zero. It is not missing data. If the application requires a known count, the database should reject `NULL` rather than allowing the program to silently substitute zero. A constraint expresses a rule that remains enforced even when a different code path writes the same table.

### Why not just CSV, JSON or a dictionary?

| Option | Useful for | Important limitations |
|---|---|---|
| Python dictionary | Temporary lookup within one process | Not durable without serialization; no SQL or database constraints |
| CSV | Interchange, human-readable tabular exports | Types and constraints require external rules; editing often requires a rewrite |
| JSON/JSONL | Structured interchange, append-oriented event export | No built-in relational querying or atomic multi-record modifications |
| SQLite | Local catalog, metadata registry, application state, small structured datasets | Single writer at a time, local-file operational considerations, no built-in per-user server authorization |
| Client/server database | Shared authoritative data for many remote clients and services | More infrastructure, authentication, networking and operational responsibility |

This is not a size-only decision. A read-heavy database containing many rows may suit SQLite while a small database requiring constant independent writes from distributed machines may not. Consider workload, failure recovery, security, access topology, query patterns, deployment and growth. A database is not automatically safer than a file format: it is a tool with specific guarantees and prerequisites.

### What happens internally when you execute SQL?

At a high level, SQLite turns SQL into an internal statement, chooses an execution strategy and uses its virtual machine to perform that strategy. Bound parameters are supplied to the prepared statement as values. A lookup may use a key or scan rows. The engine accesses pages through its storage layer and cache; an ordinary rowid table is organized by integer row identifiers. Transaction machinery coordinates changes and protects logical consistency. The exact plan and cost depend on schema, SQLite version, data, indexes and settings. Python sees rows converted to Python values through a cursor. A cursor is not a copy of the entire table, nor a filesystem cursor or network socket. It holds statement/result state and has a lifetime.

## 3. Opening databases and inspecting the runtime

`sqlite3.connect(database, timeout=5.0, detect_types=0, isolation_level='DEFERRED', check_same_thread=True, factory=sqlite3.Connection, cached_statements=128, uri=False, *, autocommit=sqlite3.LEGACY_TRANSACTION_CONTROL)` is the documented Python 3.13 signature. The runtime may expose the equivalent empty string as the default `isolation_level`; it aliases `DEFERRED` under legacy transaction control. The actual API still accepts certain older positional arguments, deprecated in 3.13. Pass options by keyword. `database` can be a filename/path-like object or the special `':memory:'` string. An ordinary nonexistent filename may create a new database. The parent directory must already exist. The returned `Connection` is the resource that owns access to the engine.

| Option | Meaning and caution |
|---|---|
| `database` | Explicit trusted path or `':memory:'`; never accidentally create a database in an unknown CWD |
| `timeout` | Approximate busy-lock wait budget in seconds before an operation can fail; not a total query deadline |
| `autocommit` | Explicit Python transaction policy (3.12+); use `False` throughout the lab |
| `check_same_thread` | Default guards against using a connection from a different thread; disabling it does not make arbitrary shared use safe |
| `uri` | Enables URI interpretation; use only constructed, trusted URIs when required |
| `detect_types` | Optional Python conversion behavior; leave disabled here |
| `cached_statements` | Internal prepared-statement cache, not a result cache |

An ordinary in-memory database belongs to its connection; opening another `':memory:'` database creates a separate database. It vanishes when the connection closes. Specialized shared in-memory modes exist, but are not part of the contract here. Do not confuse the absence of a persistent database file with bounded RAM use. A file database can survive a clean close and reopen; data not committed under the selected transaction policy must not be assumed to survive.

**Demonstration 1 — two rows and a parameterized lookup**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        with closing(con.cursor()) as cur:
            cur.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE)')
            cur.executemany('INSERT INTO items(id, name) VALUES (?, ?)',
                            [(1, 'sensor'), (2, 'cable')])
            cur.execute('SELECT name FROM items WHERE id = ?', (1,))
            print(cur.fetchone())
            print(cur.fetchone())
    print(con.execute('SELECT COUNT(*) FROM items').fetchone()[0])
```

Expected output:

```text
('sensor',)
None
2
```

Trace the first statement, the two writes and the read separately. The second `fetchone()` returns `None` because the result is exhausted, not because the row's name is NULL. The inner `with con` commits successful changes; the outer `closing` closes the connection. Shortcut cursors in compact demonstrations are short-lived; where a cursor may retain a result or be reused, explicitly close it as in this example and the lab. Connections must be closed even when exceptions occur. `closing()` does not commit.

**Demonstration 2 — memory databases do not share ordinary connection state**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as a:
    with a:
        a.execute('CREATE TABLE items(id INTEGER PRIMARY KEY)')
    with closing(sqlite3.connect(':memory:', autocommit=False)) as b:
        query = "SELECT COUNT(*) FROM sqlite_master WHERE type='table' AND name='items'"
        print(a.execute(query).fetchone()[0], b.execute(query).fetchone()[0])
```

```text
1 0
```

`sqlite_master` is a schema catalog alias; do not modify it directly. This query is only for inspecting the synthetic databases.

**Demonstration 3 — persistence in a private local file**

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'catalog.sqlite3'
    with closing(sqlite3.connect(path, autocommit=False)) as con:
        with con:
            con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE)')
            con.executemany('INSERT INTO items VALUES (?, ?)', [(1, 'sensor'), (2, 'cable')])
    print(path.is_file())
    with closing(sqlite3.connect(path, autocommit=False)) as reader:
        print(reader.execute('SELECT name FROM items WHERE id = ?', (2,)).fetchone())
print(path.exists())
```

```text
True
('cable',)
False
```

The file exists after the first connection closes. A separate connection observes committed data. The last line confirms the enclosing temporary directory removed the file; closing a connection alone would not delete the file. SQLite databases may also have companion journal or WAL/shared-memory files depending on settings and activity. Do not assume copying only the main file during live writes creates a consistent backup. Use a supported SQLite backup procedure when learning backup operations later.

## 4. Schema, types and constraints

SQL syntax uses identifiers (table and column names), keywords, expressions and data values. Use static, developer-chosen identifiers. SQL strings use single quotes for text literals. In actual application queries bind values instead of constructing quoted literals. SQL keyword case is conventional, not a reason to change user data.

A basic schema for our guided catalog is:

```sql
CREATE TABLE items (
    id INTEGER PRIMARY KEY CHECK (id BETWEEN 1 AND 1000000),
    name TEXT NOT NULL UNIQUE CHECK (length(name) BETWEEN 1 AND 64),
    quantity INTEGER NOT NULL CHECK (
        typeof(quantity) = 'integer' AND quantity BETWEEN 0 AND 10000
    )
);
```

The statement creates a new table, not a row. The primary key gives one identity per item; the `UNIQUE` constraint disallows repeated non-NULL names according to the chosen collation (default binary here). `NOT NULL` rejects unknown values in required columns. `CHECK` expresses a condition evaluated for each affected row; a NULL result alone does not fail a CHECK, which is why NOT NULL also matters. `DEFAULT` can fill in omitted columns but does not generally turn explicit NULL into a value. A foreign key expresses a relationship to another table; it is not just a similarly named field.

`INTEGER PRIMARY KEY` in an ordinary SQLite rowid table aliases the rowid (with documented syntax exceptions). Inserting NULL into this column can generate a new integer ID. It is not a guarantee that the caller supplied a non-NULL positive integer. The lab requires explicit IDs in Python before SQL. No `AUTOINCREMENT` is needed for our contract. `CREATE TABLE IF NOT EXISTS` does not verify that an existing table has the intended schema. The lab deliberately creates a fresh schema; schema migration is a distinct engineering responsibility.

### Storage classes and type affinity

SQLite normally associates a storage class with each value. The declared column type supplies an affinity that can convert inserted values. These are different concepts. A declaration of `INTEGER` does not automatically reject all strings; a numeric string may be converted and a nonnumeric string may remain TEXT unless constrained. Python types are adapted at the API boundary.

| SQLite storage class | Default Python representation | Notes |
|---|---|---|
| NULL | `None` | Not equal to zero; use `IS NULL` |
| INTEGER | `int` | Stored signed 64-bit integer range; Python arbitrary-sized ints may overflow binding |
| REAL | `float` | Approximate binary floating point; not exact decimal money |
| TEXT | `str` | Default decoding to Unicode; application policies still matter |
| BLOB | `bytes` | Byte sequence; not executable code |

A Python `bool` is a subtype of `int`; it is usually bound as 0 or 1, not a distinct SQLite boolean storage class. A SQLite column called `BOOLEAN` is not necessarily a strict boolean column. The lab rejects Boolean counts at the Python boundary. Strings, timestamps, Decimal and custom types require an explicit representation policy. For timestamps you could store a canonical UTC text value or an integer epoch with a documented unit (see 14.01). For decimal amounts choose validated integer minor units or a deliberate exact representation, not an accidental float conversion (see 14.04). Default date/datetime adapters and converters were deprecated in Python 3.12. No automatic date/datetime conversion is relied on here.

**Demonstration 4 — affinity is not a Python type check**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE sample(value INTEGER)')
        con.executemany('INSERT INTO sample VALUES (?)', [('12',), ('unknown',), (None,), (True,)])
        print(con.execute('SELECT value, typeof(value) FROM sample ORDER BY rowid').fetchall())
```

```text
[(12, 'integer'), ('unknown', 'text'), (None, 'null'), (1, 'integer')]
```

The engine's stored integer does not prove the input was a Python integer. SQLite 3.37+ offers `STRICT` tables for stronger typing; even these permit supported lossless coercions. Validate source types and semantic rules in Python as well. The teaching schema uses ordinary tables and explicit constraints, avoiding a mandatory recent SQLite feature beyond the baseline. Use `sqlite3.sqlite_version_info` to check support before opting into newer SQL features.

**Demonstration 5 — independent constraint failures**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT UNIQUE NOT NULL, '
                    'quantity INTEGER NOT NULL CHECK(quantity >= 0))')
        con.execute('INSERT INTO items VALUES (?, ?, ?)', (1, 'sensor', 5))
    for record in [(2, 'sensor', 1), (3, None, 1), (4, 'cable', -1)]:
        try:
            with con:
                con.execute('INSERT INTO items VALUES (?, ?, ?)', record)
        except sqlite3.IntegrityError:
            print('rejected', record[0])
    print(con.execute('SELECT id FROM items ORDER BY id').fetchall())
```

```text
rejected 2
rejected 3
rejected 4
[(1,)]
```

The first committed record remains. Each invalid insertion has its own transaction scope; the exception exits that scope before it is caught. Do not blindly catch errors inside a transaction block and assume all earlier statements will be undone. That behavior is covered in the next lesson.

**Demonstration 6 — relational integrity preview**

```python
import sqlite3
from contextlib import closing

# Enable foreign keys before a transaction exists, then select our policy.
with closing(sqlite3.connect(':memory:', autocommit=True)) as con:
    con.execute('PRAGMA foreign_keys = ON')
    print(con.execute('PRAGMA foreign_keys').fetchone()[0])
    con.autocommit = False
    with con:
        con.execute('CREATE TABLE sensors(id INTEGER PRIMARY KEY)')
        con.execute('CREATE TABLE measurements(sensor_id INTEGER NOT NULL REFERENCES sensors(id))')
        con.execute('INSERT INTO sensors VALUES (?)', (1,))
        con.execute('INSERT INTO measurements VALUES (?)', (1,))
    try:
        with con:
            con.execute('INSERT INTO measurements VALUES (?)', (99,))
    except sqlite3.IntegrityError:
        print('missing parent rejected')
```

```text
1
missing parent rejected
```

Foreign-key enforcement is connection-specific and should be enabled and checked explicitly. The pragma has no effect when changed inside a pending transaction. A build without foreign-key support cannot satisfy the demonstration. We do not rely on changing pragma defaults or on foreign keys in the single-table lab. Defer relationship modeling, joins and cascade policies to the full SQL curriculum.

## 5. Minimal SQL and CRUD operations

CRUD means create, read, update and delete **records**. The `CREATE TABLE` statement creates a schema, whereas `INSERT` creates a record. Data-definition statements describe structure; data-manipulation statements change records. `SELECT` returns results. These representative operations are enough for a small local application.

| Operation | SQL template | Important contract |
|---|---|---|
| Create structure | `CREATE TABLE items (...)` | Use trusted static schema |
| Insert row | `INSERT INTO items(id,name,quantity) VALUES (?,?,?)` | Bind each value in column order |
| Read one row | `SELECT id,name,quantity FROM items WHERE id = ?` | Zero or one row by key |
| Read matching rows | `SELECT id,name,quantity FROM items WHERE quantity >= ? ORDER BY id LIMIT ?` | Bound result and stable order |
| Update row | `UPDATE items SET quantity = ? WHERE id = ?` | Restrict affected rows |
| Delete row | `DELETE FROM items WHERE id = ?` | Restrict affected rows |
| Count rows | `SELECT COUNT(*) FROM items` | One row containing count |
| Total | `SELECT COALESCE(SUM(quantity), 0) FROM items` | Explicit empty-result policy |

SQL is declarative, but you must still reason about its expressions. `WHERE` selects only rows whose predicate evaluates to true. A missing WHERE on UPDATE or DELETE can change all rows. Never demonstrate unrestricted modifications against real data. `AND` combines conditions; `OR` permits either. Parentheses make intent unambiguous. `ORDER BY quantity DESC, id ASC` sorts large counts first and breaks ties by ID. `LIMIT ?` bounds returned rows, not necessarily execution work. A negative limit in SQLite can mean no upper limit; validate it before binding. `SELECT *` is convenient during private exploration, but explicit columns give a stable interface and avoid unintended fields in application results.

**Demonstration 7 — trace insert, update and delete**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT, quantity INTEGER)')
        con.executemany('INSERT INTO items VALUES (?, ?, ?)', [(1, 'sensor', 5), (2, 'cable', 0)])
    with con:
        with closing(con.execute('UPDATE items SET quantity = ? WHERE id = ?', (8, 1))) as cur:
            print('updated', cur.rowcount)
        print(con.execute('SELECT id, quantity FROM items ORDER BY id').fetchall())
        with closing(con.execute('DELETE FROM items WHERE id = ?', (2,))) as cur:
            print('deleted', cur.rowcount)
    print(con.execute('SELECT id, name, quantity FROM items ORDER BY id').fetchall())
```

```text
updated 1
[(1, 8), (2, 0)]
deleted 1
[(1, 'sensor', 8)]
```

The first parameter in UPDATE is the new quantity, not the ID. Trace the argument-to-placeholder association carefully. A successful update with no matching row usually reports `rowcount == 0`, not a database error. For simple direct UPDATE/DELETE by primary key, rowcount tells whether the statement matched a row; it is not a general count of every side effect and does not imply the stored value changed or the transaction committed. For a SELECT, `rowcount` is normally -1, not the number of results.

**Demonstration 8 — ordering, limiting and aggregate empty-result policy**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, quantity INTEGER NOT NULL)')
        con.executemany('INSERT INTO items VALUES (?, ?)', [(3, 4), (2, 9), (1, 9)])
    sql = 'SELECT id FROM items WHERE quantity >= ? ORDER BY quantity DESC, id ASC LIMIT ?'
    print(con.execute(sql, (4, 2)).fetchall())
    print(con.execute('SELECT COUNT(*), SUM(quantity) FROM items').fetchone())
    print(con.execute('SELECT COUNT(*), SUM(quantity), COALESCE(SUM(quantity), 0) '
                      'FROM items WHERE quantity > ?', (9,)).fetchone())
```

```text
[(1,), (2,)]
(3, 22)
(0, None, 0)
```

By hand: 4 + 9 + 9 = 22. IDs 1 and 2 tie at quantity 9; ascending ID breaks the tie. Without the second key, tie order is not guaranteed. Empty SUM produces NULL, whereas COUNT(*) produces zero. `COUNT(column)` counts non-NULL values rather than all rows. SQL SUM over sufficiently large integers can overflow; the guided domain bounds keep the maximum total within signed 64-bit range.

## 6. Parameter binding and authorization

Parameterization separates SQL structure from data. Treat the query template as a program and bound values as its input. Binding an apostrophe-containing string stores or searches for that string; the apostrophe is not parsed as a SQL delimiter. This avoids one major injection mechanism. It does not authorize a user to read an arbitrary record or table, validate business constraints, prevent expensive queries, or encrypt data.

Use qmark style `?` with a sequence of values or named style `:name` with a mapping. One-element tuples require a trailing comma. A parameter sequence containing the wrong number of values raises `ProgrammingError`. A Python string is itself a sequence and is not the intended container for a single value; use `(value,)`. Named placeholders use dicts, not sequences. The latter mismatch is deprecated in Python 3.13 and rejected in 3.14. Do not put quotation marks around a placeholder, because that turns it into literal text.

**Demonstration 9 — safe value binding including punctuation**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT UNIQUE)')
        con.execute('INSERT INTO items VALUES (:id, :name)', {'id': 1, 'name': "O'Brien"})
        con.execute('INSERT INTO items VALUES (?, ?)', (2, 'sensor; sample'))
    print(con.execute('SELECT id FROM items WHERE name = ?', ("O'Brien",)).fetchone())
    print(con.execute('SELECT id FROM items WHERE name = :name', {'name': 'sensor; sample'}).fetchone())
    print(con.execute('SELECT COUNT(*) FROM items').fetchone())
```

```text
(1,)
(2,)
(2,)
```

Never assemble a WHERE clause by inserting raw string values using concatenation, `%`, `.format()` or f-strings. The demonstration binds all input; it does not run an attack or a destructive statement. Parameterization cannot stand in for an identifier. For example, `SELECT ? FROM items` returns a value expression for each row, not the contents of a column whose name was passed in. `FROM ?` is not a legal bound table reference. Choose a static statement from a trusted mapping when users need a controlled sort option or table selection. Validation of an identifier's spelling alone is insufficient: a correctly spelled table may still be unauthorized.

**Demonstration 10 — fixed query registry**

```python
import sqlite3
from contextlib import closing

QUERIES = {
    'name': 'SELECT name FROM items ORDER BY name, id LIMIT ?',
    'id': 'SELECT name FROM items ORDER BY id LIMIT ?',
}

def select_names(con, sort_mode, limit):
    if type(sort_mode) is not str or sort_mode not in QUERIES:
        raise ValueError('unsupported sort mode')
    if type(limit) is not int or not 1 <= limit <= 10:
        raise ValueError('limit out of range')
    with closing(con.execute(QUERIES[sort_mode], (limit,))) as cur:
        return cur.fetchall()

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT NOT NULL)')
        con.executemany('INSERT INTO items VALUES (?, ?)', [(1, 'zeta'), (2, 'alpha')])
    print(select_names(con, 'name', 2))
    print(con.execute('SELECT ? FROM items ORDER BY id LIMIT 1', ('name',)).fetchone())
    try:
        select_names(con, 'other', 2)
    except ValueError:
        print('unsupported mode rejected')
```

```text
[('alpha',), ('zeta',)]
('name',)
unsupported mode rejected
```

The registry contains trusted complete statements, not user-supplied SQL. For a real multi-user system enforce authorization separately before executing a selected statement; this single-user exercise has no identity system. Do not expose `executescript()`, arbitrary PRAGMAs, extension loading or unrestricted SQL consoles to untrusted input. `executescript()` is for trusted multi-statement scripts and does not accept a parameter sequence; its transaction interactions vary by policy. `execute()` accepts one statement, but a single maliciously assembled statement could still be dangerous. The number of statements is not a security boundary.

## 7. Connections, cursors and result traversal

The Python Database API (DB-API 2.0) defines a common vocabulary for database drivers, including connection and cursor objects and a hierarchy of exceptions. It does not make SQL dialects, placeholder styles, transaction behavior or connection options identical across drivers. `sqlite3` adds connection shortcut methods and SQLite-specific facilities.

| API | Result | Common mistakes or failures |
|---|---|---|
| `con.cursor()` | New cursor | Using a closed connection raises `ProgrammingError` |
| `cur.execute(sql, parameters=())` | Same cursor | Wrong placeholders; invalid SQL; constraint failures |
| `con.execute(sql, parameters=())` | Newly created cursor | Forgetting that result state is on cursor, not connection |
| `cur.executemany(sql, iterable)` | Cursor | Repeated DML, not one query returning all rows; an iterable may fail midway |
| `cur.fetchone()` | Next row or `None` | Confusing no row with a row containing `None` |
| `cur.fetchmany(size)` | List of up to size rows | Must use positive bounded size; remaining result may be empty |
| `cur.fetchall()` | List of remaining rows | Materializes potentially large results |
| `cur.description` | Column metadata or `None` | Not a result-row count |
| `cur.lastrowid` | Last successful row ID from eligible execute insert/replace | Not a generic generated-ID API; not updated by `executemany()` |
| `cur.rowcount` | DML affected-row count or -1 where not applicable | Not the number of fetched SELECT rows |
| `cur.close()` | `None` | Cursor cannot be used afterward; does not close connection |

A cursor executes one statement at a time. Re-executing a new statement on it replaces the previous result state. If you need to consume two results independently, use separate cursors where appropriate; do not assume this creates separate transactions. Closing a connection ends the availability of its cursors. Close cursors in an explicit scope when they may hold active statements; close connections when their owner is finished.

**Demonstration 11 — fetching consumes result state**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE readings(id INTEGER PRIMARY KEY, value INTEGER)')
        con.executemany('INSERT INTO readings VALUES (?, ?)', [(i, i * 10) for i in range(1, 6)])
    with closing(con.cursor()) as cur:
        cur.execute('SELECT id, value FROM readings ORDER BY id')
        print([column[0] for column in cur.description])
        print(cur.fetchone())
        print(cur.fetchmany(2))
        print(cur.fetchall())
        print(cur.fetchone())
        print(cur.rowcount)
```

```text
['id', 'value']
(1, 10)
[(2, 20), (3, 30)]
[(4, 40), (5, 50)]
None
-1
```

Trace a cursor as a sequence of remaining results: initially 5, then 4, then 2, then 0. A `fetchall()` after earlier reads does not return the rows already consumed. A fresh execute would restart a query. Iterating over the cursor also advances it. You can use `while chunk := cur.fetchmany(128):` with positive fixed size to process chunks; avoid storing every chunk in a list unless the output contract requires that. The SQL engine may still sort or materialize intermediate data even if Python fetches incrementally.

**Demonstration 12 — tuple and named-row access, and NULL versus no row**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    con.row_factory = sqlite3.Row
    with con:
        con.execute('CREATE TABLE readings(id INTEGER PRIMARY KEY, note TEXT)')
        con.execute('INSERT INTO readings VALUES (?, ?)', (1, None))
    with closing(con.execute('SELECT id, note FROM readings WHERE id = ?', (1,))) as cur:
        row = cur.fetchone()
        print(row.keys())
        print(row['id'], row['note'] is None, row is None)
        print(dict(row))
        print(cur.fetchone() is None)
    print(con.execute('SELECT COUNT(*) FROM readings WHERE note IS NULL').fetchone()[0])
```

```text
['id', 'note']
1 True False
{'id': 1, 'note': None}
True
1
```

Set `con.row_factory` before creating cursors if you want a consistent row interface. A `sqlite3.Row` supports indexing and column-name access; it is not itself a mutable dictionary. Use explicit unique column aliases in queries where names could collide. A row with a nullable field may be valid. Check `row is None` before extracting a field. `WHERE note = NULL` is not the correct NULL test: use `IS NULL` or `IS NOT NULL`. SQL NULL-aware predicates differ from Python equality.

## 8. Minimal transaction handling and resource ownership

A transaction groups work. In the explicit Python 3.13 policy `autocommit=False`, a connection opens a transaction and `commit()` or `rollback()` completes it and starts another. A successful statement can be visible on the same connection before commit; that is not evidence of persistence. A failure in a later statement does not automatically erase every earlier successful statement under every conflict policy. We choose a clear boundary around a small logical operation.

```text
acquire connection -> execute trusted schema / statements -> commit OR rollback
                    -> close connection -> release temporary directory
```

The `with con:` block manages the pending transaction when appropriate; it does not close the connection. With this lesson's policy, normal exit commits and exceptional exit rolls back, including rollback on a failed commit when possible. The exception is not suppressed. The `with closing(con):` scope ensures `close()` is called, not commit. Do not place a `with con:` around a whole long-running input loop just because it is convenient. Keep database operations short. Do not wait on network requests or human interaction while holding write locks. Avoid nested connection contexts as a substitute for nested transactions. The next scheduled lesson explains the lifecycle in depth.

**Demonstration 13 — basic explicit commit and rollback**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY)')
    con.commit()
    con.execute('INSERT INTO items VALUES (?)', (1,))
    con.commit()
    con.execute('INSERT INTO items VALUES (?)', (2,))
    con.rollback()
    print(con.execute('SELECT id FROM items ORDER BY id').fetchall())
try:
    con.execute('SELECT 1')
except sqlite3.ProgrammingError:
    print('connection closed')
```

```text
[(1,)]
connection closed
```

`close()` with pending changes under `autocommit=False` rolls them back. Do not depend on implicit cleanup to commit data. `autocommit=True` is a different policy; the Python commit and rollback methods have no effect in that mode. Python 3.13 still defaults to `LEGACY_TRANSACTION_CONTROL`; relying on that default makes it harder to reason about which operations implicitly open transactions. Use an explicit policy. Do not set `autocommit=True` on a connection with pending work just to configure a pragma; switching to True can commit. Demonstration 6 starts with a new connection precisely for this reason.

### Ownership rule for this lesson

A function that receives a caller-owned connection must not close it or commit unrelated caller work without an explicit agreement. In the lab, helpers execute statements and close their own cursors; callers own transactions and connection closure. This separation makes code testable and composable. It also means the caller must not interpret a successful function return as a successful commit.

## 9. Errors, debugging and recovery

A missing row is a valid query result. A duplicate violates a database rule. A locked database is an operational problem. An incorrectly formed query is a programming defect. Avoid converting all four cases into the same false value. The `sqlite3.Error` base covers database exceptions; `Warning` is a separate exception in the DB-API hierarchy. Application validation can raise ordinary Python exceptions such as `ValueError` before SQL execution. Binding Python integers outside SQLite's integer domain can raise `OverflowError`.

| Exception | Representative cause | Response |
|---|---|---|
| `IntegrityError` | UNIQUE, NOT NULL, CHECK or foreign key failure | Reject invalid operation; let transaction policy run; inspect the named constraint |
| `OperationalError` | Unable to open file, missing table, busy lock, some SQL syntax failures | Inspect path, schema or lock; do not retry blindly |
| `ProgrammingError` | Closed connection/cursor, incorrect binding count, multiple statements in `execute()` | Fix caller code and tests |
| `DataError` | Data-related database failure | Inspect representation and supported domain |
| `DatabaseError` | Base of many database-operation errors | Report unexpected database failure; preserve exception context |
| `NotSupportedError` | Request not supported by the underlying library | Check version/capability |
| `InterfaceError`, `InternalError` | Driver/interface or internal error categories | Investigate environment and original failure |

Exact exception messages and underlying SQLite error codes may differ by build and version. Since Python 3.11, exceptions originating in SQLite may carry `sqlite_errorcode` and `sqlite_errorname`. Use these for diagnostics where available, not for leaking database contents. Catch only expected classes at a well-defined boundary. Avoid logging complete user records, SQL parameter values, database URIs or absolute paths that disclose personal information. For synthetic examples, print a stable category rather than implementation-specific text.

**Demonstration 14 — failure categories, not silent fallback**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE items(id INTEGER PRIMARY KEY)')
    print(con.execute('SELECT id FROM items WHERE id = ?', (999,)).fetchone())
    for statement, params in [('SELECT id FROM missing', ()),
                              ('SELECT id FROM items WHERE id = ?', ())]:
        try:
            with closing(con.execute(statement, params)) as cur:
                cur.fetchall()
        except sqlite3.OperationalError:
            print('query or database operation failed')
        except sqlite3.ProgrammingError:
            print('caller contract failed')
```

```text
None
query or database operation failed
caller contract failed
```

### Troubleshooting workflow

| Symptom | Hypothesis | Verification before changing code |
|---|---|---|
| `no such table` | Wrong file or uninitialized database | Inspect explicit path and table catalog in scratch database; reopen known fixture |
| Row disappears on reopen | Missing commit or wrong path | Reopen exact trusted path after close; check commit outcome |
| Duplicate unexpectedly rejected | Name/key collision | Query existing ID/name in synthetic data; verify normalization and collation policy |
| All rows modified | Missing or wrong WHERE | Restore synthetic fixture, inspect rowcount and compare unaffected rows |
| `database is locked` | Another connection retains a transaction | Inspect your own scopes; close/finish them; no blind lock-file deletion |
| Incorrect number of bindings | Tuple or placeholder mismatch | Count placeholders, verify argument order and `(value,)` |
| String count accepted | Affinity converted source type | Inspect `typeof` and Python boundary checks |
| Repeated fetch returns empty | Cursor exhausted | Trace consumption; execute a new query if needed |
| File cannot be deleted on Windows | Open database handle | Check ownership and close every connection and other handle |
| Rows in unexpected order | Missing tie-breaker | Add explicit ORDER BY with stable key |

A useful debugging sequence is: reproduce using two synthetic rows, identify the failing layer (validation, SQL construction, execution, transaction or result conversion), write the smallest failing test, fix one defect, rerun unchanged tests, then inspect the full data invariant. Never delete journal files to fix locking, change constraints to force a test green, swallow errors, or retry a write without understanding whether it already committed.

## 10. Runtime cost, engineering use and portability

SQLite often fits local metadata, a single-machine batch processor, configuration registries, offline tools, small experiment catalogs and edge devices. For ML engineering, a local manifest can record feature dataset IDs, artifact paths and status; the model binary should not be loaded as executable content merely because a row contains its path. For AI application engineering, local evaluation fixtures can map synthetic request IDs to expected labels. Do not store real API keys, access tokens or sensitive training examples in a plain local database unless the application has a suitable security design. SQLite itself is not a multi-tenant access-control service or an encryption solution.

Complexity statements here are intuition, not guarantees of elapsed time. For an ordinary rowid table with N rows, key lookup can use a B-tree and is generally logarithmic in N in the comparison/page-navigation model; actual cost depends on page cache, storage and plan. An unindexed predicate may scan O(N) rows. Sorting can require O(N log N) comparison work and temporary storage unless the engine can exploit order. A LIMIT of K bounds result count and application result memory (O(K times row size)), not necessarily rows examined. An aggregate may process the entire table. Writing a row entails storage updates, constraint checks and journaling costs; multiple individually committed writes may be slower than a small batched transaction. Do not infer a disk I/O count from the Big-O bound.

### Controlled measurement

**Demonstration 15 — measure repeated key lookup and full-result materialization**

```python
import sqlite3
from contextlib import closing
from time import perf_counter_ns

with closing(sqlite3.connect(':memory:', autocommit=False)) as con:
    with con:
        con.execute('CREATE TABLE records(id INTEGER PRIMARY KEY, value INTEGER NOT NULL)')
        con.executemany('INSERT INTO records VALUES (?, ?)', ((i, i * 2) for i in range(1, 1001)))
    def measure(sql, params):
        start = perf_counter_ns()
        for _ in range(30):
            with closing(con.execute(sql, params)) as cur:
                rows = cur.fetchall()
        return len(rows), perf_counter_ns() - start
    one_count, one_ns = measure('SELECT value FROM records WHERE id = ?', (500,))
    all_count, all_ns = measure('SELECT value FROM records ORDER BY id', ())
    print(one_count, all_count)
    print(one_ns >= 0, all_ns >= 0)
    print('lookup_ns:', one_ns, 'all_rows_ns:', all_ns)
```

Expected properties: the first line is `1 1000`; the second is `True True`; timings are nonnegative integers and depend on the environment. This comparison deliberately measures two different workloads (one row versus 1,000), not alternative implementations of the same logical operation. Setup and commit are outside timing; connection reuse and statement caching can influence measured results. Do not claim a speedup for an identical task from this experiment. Repeat in alternating order to explore variability. Record interpreter version, SQLite version, workload, actual times and whether you verified output. Never use a fragile timing threshold as the correctness criterion. In the next discipline, use query plans and more controlled measurements to evaluate indexes and larger workloads.

### Compatibility and deployment checklist

| Feature | Version / dependency note |
|---|---|
| Standard DB-API methods, qmark/named binding, `Row` | Available on baseline Python 3.13; behavior may differ across other drivers |
| `autocommit` keyword | Python 3.12+; explicitly set policy |
| SQLite error metadata | Python 3.11+ when error originates in SQLite |
| Default datetime adapters/converters | Deprecated since Python 3.12 |
| Unclosed connection warning | Python 3.13 adds `ResourceWarning` for unclosed Connection deletion |
| `STRICT` table option | SQLite 3.37.0+; check runtime library version, not just Python version |
| Named placeholders with sequence instead of dict | Deprecated on 3.13; error on 3.14 |
| `connect()` options | Prefer keywords, some formerly positional arguments deprecated in 3.13 for future keyword-only use |
| `sqlite3.threadsafety` | Reports DB-API level according to linked library configuration; not permission to share transactions indiscriminately |

On Windows, Linux and macOS, the same Python API may use different SQLite builds, filesystem locking, path rules, permissions and file-sharing behavior. Test actual supported operating systems; do not treat pure-path tests as native database verification. The lab uses a private local directory, no network shares, one owner and no concurrent writers. A server database is usually a better starting point when remote clients need direct shared access, high write concurrency, centralized authorization or operational replication. Local storage may still serve as a carefully designed component of a larger service. Do not put a writable database file on a network filesystem without evaluating locking correctness and supported deployment architecture.

## 11. Guided practical lab — Local inventory catalog

**Difficulty:** Foundation to intermediate. **Objectives:** Integrate schema definition, CRUD, parameterization, validation, cursor ownership, deterministic reports and clean persistence. **Prerequisites:** Sections 1–10, Python functions and tuples, exceptions, temporary paths. **Tools:** Python 3.13, `sqlite3`, `contextlib`, `tempfile`, `pathlib`, `unittest`. No third-party installation or real database access.

### Problem and contracts

Build the storage layer of a single-user offline inventory tool. A catalog holds synthetic equipment items. A row is `(id, name, quantity)`. The application must support adding an item, finding by ID or exact name, changing its quantity, deleting a specific item, listing a bounded ordered view, and summarizing total item count and quantity. A zero quantity is a valid known value. The same ID or name cannot appear twice. No automatic ID generation or replacement of existing rows is allowed through the API. All inputs are already parsed Python values, not arbitrary SQL. The caller controls when successful operations commit. This is not a network service, multi-user authorization layer, or complete inventory product.

| Field | Python boundary | Database representation |
|---|---|---|
| `id` | Exact `int`, 1–1,000,000 inclusive, no bool | INTEGER PRIMARY KEY, range CHECK |
| `name` | Exact `str`, 1–64 Unicode code points, not whitespace-only, no NUL or lone surrogate | TEXT NOT NULL UNIQUE, length CHECK; default binary collation |
| `quantity` | Exact `int`, 0–10,000 inclusive, no bool | INTEGER NOT NULL, stored integer and range CHECK |
| `minimum` | Same quantity domain | Bound lower threshold, inclusive |
| `limit` | Exact `int`, 1–100 inclusive | Bound LIMIT; no negative/unlimited mode |
| `order` | Exact str, `id` or `quantity` | Fixed developer-defined query choices |

Name uniqueness is exact stored-text equality under the selected binary collation. The application does not strip, casefold or normalize names. `Cable`, `cable`, and canonically equivalent Unicode spellings need not denote the same item. A leading space is preserved if the name is otherwise valid. If a business requires semantic deduplication, define a separate canonicalization policy and migration. The database constraints do not duplicate every source-level rule: SQLite can coerce inputs before testing stored values; a TEXT-affinity column can even retain a BLOB value when its constraints permit it. The SQL length function on TEXT also counts only up to the first NUL. The Python API rejects unsupported types and malformed names before binding. The lab does not claim its schema alone enforces all name semantics for arbitrary writers. Only the guided API is authorized to write this newly created database. Direct SQL tests deliberately exercise database-level constraints, not arbitrary untrusted writers. No schema migration, external modification, concurrent use, or reuse of an unknown database is supported.

| Function | Contract |
|---|---|
| `create_catalog(con)` | Create a fresh table, no `IF NOT EXISTS`; error if it exists |
| `add_item(con, item_id, name, quantity)` | Insert exactly one row, returns `None`; duplicate raises `IntegrityError` |
| `get_item(con, item_id)` | Tuple or `None` |
| `find_name(con, name)` | Exact-name tuple or `None` |
| `set_quantity(con, item_id, quantity)` | `True` if one row matched; `False` if absent |
| `remove_item(con, item_id)` | `True` if one row deleted; `False` if absent |
| `list_items(con, minimum=0, limit=100, order='id')` | List of up to `limit` matching tuples; ascending ID or descending quantity then ascending ID |
| `summarize(con)` | Tuple `(count, total_quantity)`; empty catalog `(0, 0)` |

The caller supplies an open default-tuple-row connection to the intended database with `autocommit=False` and the expected schema (except at creation). Helpers own only their cursors. Validation raises `ValueError` for unsupported application values; database exceptions propagate unchanged. The caller must establish transaction scope before writing. No helper silently commits, rolls back or closes the caller's connection. All read/write operations concern trusted local storage. The ID domain limits theoretical row count to one million and maximum total to ten billion, below the signed 64-bit integer maximum. The lab/test fixtures are much smaller; this theoretical bound is not a storage quota or performance guarantee. Queries do not accept arbitrary column names.

### Step A — Plan and trace

Start with two rows: `(1, 'sensor', 5)`, `(2, 'cable', 0)`. Verify a lookup by ID 1 gives sensor, by ID 9 gives `None`. Update ID 2 to quantity 8, then list ordered by quantity: cable first, sensor second. The summary becomes `(2, 13)`. Delete ID 1 and the summary becomes `(1, 8)`. If an insertion of a duplicate name fails, a committed previous state must remain. Write this trace in your notebook before executing code. Draw the following dependencies:

```text
caller opens connection + chooses short transaction
  -> validators check domain
  -> storage functions bind to trusted SQL
  -> SQLite applies schema constraints
  -> cursor result is converted / closed
caller commits on success or rolls back on error, then closes
```

### Step B — Implement the storage layer

Save this entire block as `catalog.py` in a private scratch directory. The implementation uses familiar function definitions and named constants rather than adding a new class abstraction.

```python
# catalog.py
from contextlib import closing

MAX_ID = 1_000_000
MAX_QUANTITY = 10_000
MAX_NAME = 64
MAX_LIMIT = 100

SCHEMA = '''
CREATE TABLE items (
    id INTEGER PRIMARY KEY CHECK (id BETWEEN 1 AND 1000000),
    name TEXT NOT NULL UNIQUE CHECK (length(name) BETWEEN 1 AND 64),
    quantity INTEGER NOT NULL CHECK (
        typeof(quantity) = 'integer' AND quantity BETWEEN 0 AND 10000
    )
)
'''

LIST_SQL = {
    'id': ('SELECT id, name, quantity FROM items WHERE quantity >= ? '
           'ORDER BY id ASC LIMIT ?'),
    'quantity': ('SELECT id, name, quantity FROM items WHERE quantity >= ? '
                 'ORDER BY quantity DESC, id ASC LIMIT ?'),
}


def bounded_int(value, minimum, maximum, field):
    if type(value) is not int or not minimum <= value <= maximum:
        raise ValueError(f'{field} must be an integer in {minimum}..{maximum}')
    return value


def checked_name(name):
    if type(name) is not str or not 1 <= len(name) <= MAX_NAME:
        raise ValueError('name length or type invalid')
    if not name.strip() or '\x00' in name or any(0xD800 <= ord(c) <= 0xDFFF for c in name):
        raise ValueError('name contains unsupported content')
    return name


def create_catalog(con):
    with closing(con.execute(SCHEMA)):
        pass


def add_item(con, item_id, name, quantity):
    item_id = bounded_int(item_id, 1, MAX_ID, 'id')
    name = checked_name(name)
    quantity = bounded_int(quantity, 0, MAX_QUANTITY, 'quantity')
    with closing(con.execute('INSERT INTO items(id, name, quantity) VALUES (?, ?, ?)',
                             (item_id, name, quantity))):
        pass


def get_item(con, item_id):
    item_id = bounded_int(item_id, 1, MAX_ID, 'id')
    with closing(con.execute('SELECT id, name, quantity FROM items WHERE id = ?',
                             (item_id,))) as cur:
        return cur.fetchone()


def find_name(con, name):
    name = checked_name(name)
    with closing(con.execute('SELECT id, name, quantity FROM items WHERE name = ?',
                             (name,))) as cur:
        return cur.fetchone()


def set_quantity(con, item_id, quantity):
    item_id = bounded_int(item_id, 1, MAX_ID, 'id')
    quantity = bounded_int(quantity, 0, MAX_QUANTITY, 'quantity')
    with closing(con.execute('UPDATE items SET quantity = ? WHERE id = ?',
                             (quantity, item_id))) as cur:
        return cur.rowcount == 1


def remove_item(con, item_id):
    item_id = bounded_int(item_id, 1, MAX_ID, 'id')
    with closing(con.execute('DELETE FROM items WHERE id = ?', (item_id,))) as cur:
        return cur.rowcount == 1


def list_items(con, minimum=0, limit=100, order='id'):
    minimum = bounded_int(minimum, 0, MAX_QUANTITY, 'minimum')
    limit = bounded_int(limit, 1, MAX_LIMIT, 'limit')
    if type(order) is not str or order not in LIST_SQL:
        raise ValueError('unsupported order')
    with closing(con.execute(LIST_SQL[order], (minimum, limit))) as cur:
        return cur.fetchall()


def summarize(con):
    with closing(con.execute('SELECT COUNT(*), COALESCE(SUM(quantity), 0) FROM items')) as cur:
        return cur.fetchone()
```

#### Code reading and decomposition

`bounded_int` prevents `True`, numeric strings, floats and huge integers from crossing the application boundary. Using `isinstance(value, int)` would accept booleans. `checked_name` limits Unicode code points, not UTF-8 bytes or grapheme clusters. It rejects lone surrogates that the default text binding cannot encode. It tests whitespace-only input without changing the stored name. The name length check is intentionally an application policy, not a defense against already allocated enormous input objects or arbitrary user-defined objects. We accept only exact built-in types. `LIST_SQL` is a developer-controlled module constant; do not allow callers to mutate it or expose it as configuration from an untrusted source.

`create_catalog` does not commit; the caller will commit the new schema. `add_item` uses INSERT, not REPLACE or an ignore-conflict clause; an unexpected duplicate must be visible. A lookup consumes at most one row due to uniqueness. `set_quantity` explicitly binds quantity first and ID second. `list_items` validates the threshold before SQL and uses a trusted statement choice. It includes the tie-breaker in the quantity query; filtering is inclusive. `summarize` is independent of list pagination and uses COALESCE only to specify the empty-sum policy. All functions explicitly close cursors. The schema bounds and Python constants are duplicated deliberately for clarity; a production design should use migration/version discipline and cross-check the two layers. Do not format arbitrary values into DDL to remove duplication.

### Step C — Run a realistic smoke workflow

Save as `run_catalog.py` beside `catalog.py`. This first creates the fixture, commits, handles duplicate rejection in its own transaction scope, updates records, closes and reopens the same file, then removes the private workspace.

```python
# run_catalog.py
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
from catalog import (create_catalog, add_item, get_item, set_quantity,
                     remove_item, list_items, summarize)


def main():
    with TemporaryDirectory() as directory:
        path = Path(directory) / 'inventory.sqlite3'
        with closing(sqlite3.connect(path, autocommit=False)) as con:
            with con:
                create_catalog(con)
                add_item(con, 1, 'sensor', 5)
                add_item(con, 2, 'cable', 0)
            print(get_item(con, 1))
            print(get_item(con, 9))
            con.commit()  # finish the read transaction before the next write
            try:
                with con:
                    add_item(con, 3, 'sensor', 2)
            except sqlite3.IntegrityError:
                print('duplicate rejected')
            with con:
                print(set_quantity(con, 2, 8))
                print(list_items(con, order='quantity'))
                print(summarize(con))
            with con:
                print(remove_item(con, 1))
        with closing(sqlite3.connect(path, autocommit=False)) as reader:
            print(list_items(reader))
            print(summarize(reader))
    print(path.exists())


if __name__ == '__main__':
    main()
```

Expected output:

```text
(1, 'sensor', 5)
None
duplicate rejected
True
[(2, 'cable', 8), (1, 'sensor', 5)]
(2, 13)
True
[(2, 'cable', 8)]
(1, 8)
False
```

Execute `python run_catalog.py`. Compare against the manual trace, not just whether it exited. The prints inside a transaction describe pending results; the later reopened read is persistence evidence. In production, do not report success externally before commit. Here the final persistence check demonstrates the difference. If you change the dataset, recompute the expected values independently.

### Step D — Automated verification

Save as `test_catalog.py`. `setUp` creates a fresh real in-memory database for each test. `addCleanup` closes the connection even if setup fails after registration. Test fixtures contain no actual customer records. The disk test nests close scopes inside a temporary directory. `unittest` assertions remain active under `python -O`; plain Python assertions must not be your only input validation.

```python
# test_catalog.py
import sqlite3
import unittest
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
from catalog import (create_catalog, add_item, get_item, find_name,
                     set_quantity, remove_item, list_items, summarize)


class CatalogTests(unittest.TestCase):
    def setUp(self):
        self.con = sqlite3.connect(':memory:', autocommit=False)
        self.addCleanup(self.con.close)
        with self.con:
            create_catalog(self.con)

    def test_empty_and_missing(self):
        self.assertEqual(list_items(self.con), [])
        self.assertEqual(summarize(self.con), (0, 0))
        self.assertIsNone(get_item(self.con, 1))
        self.assertIsNone(find_name(self.con, 'absent'))
        self.assertFalse(set_quantity(self.con, 1, 0))
        self.assertFalse(remove_item(self.con, 1))

    def test_crud_and_unaffected_row(self):
        with self.con:
            add_item(self.con, 1, 'sensor', 5)
            add_item(self.con, 2, 'cable', 0)
            self.assertTrue(set_quantity(self.con, 2, 8))
            self.assertEqual(get_item(self.con, 1), (1, 'sensor', 5))
            self.assertEqual(get_item(self.con, 2), (2, 'cable', 8))
            self.assertTrue(set_quantity(self.con, 2, 8))
            self.assertTrue(remove_item(self.con, 1))
            self.assertFalse(remove_item(self.con, 1))
        self.assertEqual(list_items(self.con), [(2, 'cable', 8)])
        self.assertEqual(summarize(self.con), (1, 8))

    def test_literal_names(self):
        names = ["O'Brien", 'sensor; sample', ' cable ', 'केबल', 'Cable', 'cable']
        with self.con:
            for i, name in enumerate(names, 1):
                add_item(self.con, i, name, i)
        for i, name in enumerate(names, 1):
            self.assertEqual(find_name(self.con, name), (i, name, i))
        self.assertEqual(summarize(self.con), (6, 21))

    def test_duplicate_id_and_name(self):
        with self.con:
            add_item(self.con, 1, 'sensor', 5)
        for row in [(1, 'cable', 9), (2, 'sensor', 9)]:
            with self.subTest(row=row):
                with self.assertRaises(sqlite3.IntegrityError):
                    with self.con:
                        add_item(self.con, *row)
        self.assertEqual(list_items(self.con), [(1, 'sensor', 5)])

    def test_schema_rejects_invalid_direct_writes(self):
        with self.con:
            add_item(self.con, 1, 'sensor', 5)
        invalid = [(0, 'a', 0), (1_000_001, 'a', 0), (2, None, 1),
                   (2, '', 1), (2, 'x' * 65, 1), (2, 'a', None),
                   (2, 'a', -1), (2, 'a', 10_001), (2, 'a', 'unknown'),
                   (2, 'a', 1.5)]
        for row in invalid:
            with self.subTest(row=row):
                with self.assertRaises(sqlite3.IntegrityError):
                    with self.con:
                        self.con.execute('INSERT INTO items VALUES (?, ?, ?)', row)
        self.assertEqual(list_items(self.con), [(1, 'sensor', 5)])

    def test_application_id_and_quantity_validation(self):
        for value in [True, False, 0, -1, 1_000_001, '1', 1.0, None, 10**100]:
            with self.subTest(id=value):
                with self.assertRaises(ValueError):
                    add_item(self.con, value, 'a', 1)
                with self.assertRaises(ValueError):
                    get_item(self.con, value)
                with self.assertRaises(ValueError):
                    remove_item(self.con, value)
        for value in [True, -1, 10_001, '1', 1.5, None, 10**100]:
            with self.subTest(quantity=value):
                with self.assertRaises(ValueError):
                    add_item(self.con, 1, 'a', value)
                with self.assertRaises(ValueError):
                    set_quantity(self.con, 1, value)
        self.assertEqual(summarize(self.con), (0, 0))

    def test_name_validation(self):
        for value in ['', '   ', 'x' * 65, 'a\x00b', '\ud800', None, 12, b'a']:
            with self.subTest(name=repr(value)):
                with self.assertRaises(ValueError):
                    add_item(self.con, 1, value, 1)
                with self.assertRaises(ValueError):
                    find_name(self.con, value)
        self.assertEqual(list_items(self.con), [])

    def test_exact_boundaries(self):
        with self.con:
            add_item(self.con, 1, 'a', 0)
            add_item(self.con, 1_000_000, 'x' * 64, 10_000)
        self.assertEqual(summarize(self.con), (2, 10_000))
        self.assertEqual(list_items(self.con, minimum=10_000, limit=1),
                         [(1_000_000, 'x' * 64, 10_000)])

    def test_order_filter_limit_and_ties(self):
        with self.con:
            for row in [(4, 'd', 1), (3, 'c', 7), (2, 'b', 2), (1, 'a', 7)]:
                add_item(self.con, *row)
        self.assertEqual(list_items(self.con, minimum=2, limit=2),
                         [(1, 'a', 7), (2, 'b', 2)])
        self.assertEqual(list_items(self.con, minimum=2, limit=2, order='quantity'),
                         [(1, 'a', 7), (3, 'c', 7)])
        self.assertEqual(list_items(self.con, minimum=8), [])
        self.assertEqual(summarize(self.con), (4, 17))

    def test_invalid_query_options(self):
        for limit in [-1, 0, 101, True, 1.0, '1']:
            with self.assertRaises(ValueError):
                list_items(self.con, limit=limit)
        for minimum in [-1, 10_001, False, '0']:
            with self.assertRaises(ValueError):
                list_items(self.con, minimum=minimum)
        for order in ['unknown', None, [], 1]:
            with self.assertRaises(ValueError):
                list_items(self.con, order=order)

    def test_result_cap_not_total(self):
        with self.con:
            for i in range(1, 102):
                add_item(self.con, i, f'item-{i}', 1)
        self.assertEqual(len(list_items(self.con)), 100)
        self.assertEqual(list_items(self.con)[-1], (100, 'item-100', 1))
        self.assertEqual(summarize(self.con), (101, 101))

    def test_caller_controls_commit_and_close(self):
        add_item(self.con, 1, 'pending', 3)
        self.assertEqual(get_item(self.con, 1), (1, 'pending', 3))
        self.con.rollback()
        self.assertIsNone(get_item(self.con, 1))
        self.assertEqual(summarize(self.con), (0, 0))

    def test_fresh_schema_only(self):
        with self.assertRaises(sqlite3.OperationalError):
            with self.con:
                create_catalog(self.con)
        self.assertEqual(summarize(self.con), (0, 0))

    def test_disk_persistence_and_cleanup(self):
        with TemporaryDirectory() as directory:
            path = Path(directory) / 'catalog.sqlite3'
            with closing(sqlite3.connect(path, autocommit=False)) as writer:
                with writer:
                    create_catalog(writer)
                    add_item(writer, 1, 'stored', 2)
                add_item(writer, 2, 'pending', 3)  # intentionally not committed
            with closing(sqlite3.connect(path, autocommit=False)) as reader:
                self.assertEqual(list_items(reader), [(1, 'stored', 2)])
            with self.assertRaises(sqlite3.ProgrammingError):
                reader.execute('SELECT 1')
        self.assertFalse(path.exists())


if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v test_catalog` and then `python -O -m unittest -v test_catalog`. Expected: 14 test methods, all pass (subtests provide additional cases). Count test methods separately from subcases; do not inflate the total. If there is a failure, preserve the exact test name and traceback. A green test run proves only the exercised behavior, not universal correctness.

### Step E — Guided debugging and verification

1. Inspect the schema and constraints by reading `sqlite_master` from a freshly created fixture. Compare the declared columns to the table above. Do not edit internal metadata.
2. Trace `list_items` for four rows from `test_order_filter_limit_and_ties`. First filter on quantity, then sort, then truncate. Compute expected rows manually before reading code output.
3. Copy only the scratch implementation to a second private test directory. Change one `quantity >= ?` to `quantity > ?` in the ID-ordered query. Predict which test fails and why. Run the original tests unchanged, record the failure, restore the original implementation and rerun. Do not modify the curriculum file or weaken tests. This is a deliberately injected defect in a disposable copy, not a change to production logic.
4. Repeat with the `type(value) is not int` guard replaced by an overly permissive integer check. A Boolean acceptance test should fail. If it does not, investigate coverage rather than declaring success.
5. Confirm the file is absent after the temporary directory exits. On a real Windows environment, reproduce the same workflow and check cleanup; if unavailable, report not tested rather than simulated success.

### Lab acceptance and resource analysis

- Two synthetic rows work in memory and file storage; duplicate names and IDs raise expected errors.
- Names with punctuation and Unicode survive parameter binding unchanged. Invalid values are rejected before writing.
- Missing IDs return `None` for reads and `False` for modifications. No unrelated row changes. Exact boundaries and zero quantities are accepted.
- Ordered results match the declared threshold, order and count cap. Summaries cover the whole catalog.
- Committed data survive reopen; uncommitted data do not under the explicit policy. The caller can roll back a helper write. All owned handles are closed; temporary artifacts disappear.
- All tests pass unchanged in both modes; at least one intentional mutation is detected and restored. Keep the source, actual test log, hand-computed trace, runtime versions, and a brief failure analysis in your scratch workspace.

Each point operation validates at most 64 name code points and a fixed number of scalar arguments. A primary-key or unique-index lookup avoids a Python full-table loop but the engine cost is plan/storage-dependent. `list_items` materializes at most 100 rows, and `summarize` returns one row though it may scan many. The lab has no request rate limits, total disk quota, schema migrations, or concurrent access policy. Do not deploy it as a production service. Mastery requires explaining why these missing capabilities matter, not simply adding more features.

## 12. Independent practical exercises

These activities are not solved below. Use the preceding lab as a reference for concepts, not as an answer template to copy blindly. Each exercise must be implemented in your private scratch space using Python 3.13, `sqlite3` and the standard library. Use `autocommit=False` explicitly, local synthetic data and closing scopes. Keep expected outputs separate from actual results. Each submission must include code, a normal-case test, at least one boundary test, one invalid-input test and a failure/cleanup test where applicable. Use `unittest`, not assertions as the only boundary validation. Stop when the contract is satisfied; do not implement a web server, ORM, remote database or full migration engine.

### Exercise A — Sensor registry (beginner)

**Objective and prerequisites:** Reinforce Sections 3–6: schema, placeholders, NOT NULL and UNIQUE; basic functions and exception handling. **Problem:** Build `register_sensor` and `get_sensor` functions for a new in-memory `sensors` table. The caller owns the connection and transaction. Schema: `sensor_id` integer primary key, `label` unique non-null text, `active` stored integer constrained to 0 or 1. Require exact positive IDs in 1–100, exact str label of 1–32 non-whitespace-only characters without NUL/surrogates, and exact Python bool for `active`; deliberately convert bool to 0 or 1 for storage. Returned rows are tuples using integer stored active flag. No implicit ID generation. Enforce range and null/uniqueness rules in the database; apply source-type rules in Python.

**Fixture and expected results:** Add `(2, "alpha's sensor", True)` and `(1, 'beta', False)`; lookup 2 must return `(2, "alpha's sensor", 1)`, lookup 3 `None`. Ordered by ID, flags are `[0, 1]`. A second record with label `beta` must raise `IntegrityError` and leave the committed fixture intact. ID 100 is accepted; 0 and `True` as ID are invalid. Integer 1 as `active` is invalid despite its stored representation matching True. Reopen a temporary file version and verify the committed record count; close handles before cleanup.

**Decomposition and hints:** Define the schema and validation independently. First write a hand-worked trace for two inserts, then a lookup with a single placeholder. Hint 1: distinguish type checking from storage conversion. Hint 2: use a one-element tuple for a key. Hint 3: catch a constraint failure outside the transaction scope. For a failed test, examine the SQL argument order and the stored `typeof(active)`. Resource reasoning: point lookup returns at most one row; the ID domain limits the catalog to 100 rows, not a general memory quota.

**Deliverable/acceptance:** A standalone scratch module, tests, output trace and explanation of why bool must be handled differently for ID versus active. Pass all required cases in normal and optimized modes and demonstrate temporary file cleanup without changing the schema to make a failure pass.

### Exercise B — Bounded score report (intermediate)

**Objective and prerequisites:** Sections 5, 7 and 10; sorting and iteration from SC02. **Problem:** Given a fresh table `scores(id INTEGER PRIMARY KEY, label TEXT NOT NULL, score INTEGER NOT NULL CHECK(score BETWEEN 0 AND 100))`, implement a function returning top matching score records. Validate IDs in 1–1000 and score source types when populating the fixture, labels as nonempty bounded text (1–32 code points, no NUL/surrogates, not whitespace-only). Report input: minimum integer in 0–100 inclusive, limit integer 1–50 inclusive; exact integers only. Return tuples `(id,label,score)`, sorted score descending, ID ascending. Implement a separate whole-table `(count, total)` summary. Do not load every record into Python for the SQL top report. Use parameterized predicates and LIMIT.

**Fixture:** `(4,'d',0)`, `(2,'b',80)`, `(1,'a',80)`, `(3,'c',90)`. For minimum 80 and limit 2, expect `[(3,'c',90),(1,'a',80)]`; summary `(4,250)`. Minimum 100 returns `[]`. Empty table summary `(0,0)`. A 51-row fixture with equal scores must return exactly 50 rows in ID order at maximum limit. Reject limit 0, -1, 51 and True before querying. Add a direct SQL failure case for NULL score. A missing table must not be reported as an empty list.

**Hints and tracing:** First implement an independent Python filter-sort-slice reference from the synthetic fixture. Derive the SQL ordering and compare outputs across small threshold/limit grids. Use explicit columns. Check whether a tie-breaker is missing if equal scores are reordered. A result cap bounds application output, not engine work. Finish read transactions, close cursors and connections. Use memory storage first, then repeat using a temporary file.

**Deliverable/acceptance:** Test both independently calculated output and whole-table summary. Include a report of at least 20 distinct input configurations, each with a computed expected value, and one deliberately broken comparison or limit detected by the tests. Keep test fixtures bounded and deterministic; record counts of actual comparisons, not a claim of exhaustive coverage.

### Exercise C — Safe lookup options and result metadata (intermediate)

**Objective and prerequisites:** Sections 6–7 and prior operator lesson. **Problem:** A synthetic registry has `(id, name, category)` rows. Define a constrained single table with positive integer IDs (1–100), names and categories exact str of length 1–32, not whitespace-only, no NUL/surrogates; names need not be unique. Each row must have all three fields. Allow two operations selected by an exact string ID: `by_id` and `by_category`. The first returns zero or one record as tuple or None. The second returns a list of at most 10 tuples sorted by ID. Use a fixed mapping of complete statements or clearly named branch functions. Reject unknown operation and mismatched parameter type; no arbitrary identifiers or SQL fragments. Return a separate column-name tuple from `cursor.description` for each successful query, even an empty result.

**Fixture:** `(1,"O'Brien",'edge')`, `(2,'sample; text','edge')`, `(3,'other','core')`. `by_id, 2` returns `(2,'sample; text','edge')`; `by_category, 'edge'` returns the first two rows; unknown category returns `[]` and metadata `('id','name','category')`. Test category with a quote or semicolon as ordinary literal content, both when stored and when absent. Unknown mode, a non-string category, out-of-range ID and 11 matching rows exercise rejection and the limit. Ensure no rejected mode executes SQL: on a fresh memory connection without the table, the invalid mode must still raise ValueError rather than a missing-table error.

**Hints and verification:** Decide the input/output contract before writing the registry. Use trusted queries only; test that the SQL template is not created from raw input. Inspect column-name metadata before cursor closure. Use an ordinary list loop as the reference; compare actual result counts and ordering. Verify the same lookup twice using separate cursors. Do not test by connecting to a real service or executing injection attempts against an existing database. Resource cost is bounded by the 10-row view and 100-row fixture domain, not a general database security guarantee.

**Deliverable/acceptance:** Source, tests and a one-paragraph explanation of why placeholders cannot select a table name. Report the literal round-trip test and prove failed input leaves the fixture unchanged. Close all cursors and connections even on error.

### Exercise D — Persistence and debugging (intermediate)

**Objective and prerequisites:** Sections 3, 8 and 9; prior `tempfile` lesson. **Problem:** Build a small diagnostic that creates a temporary database `state.sqlite3` with `id INTEGER PRIMARY KEY` (IDs 1–10) and a non-null bounded status text selected from `ready` and `done`. Insert two records in separate successful scopes. Modify one, commit, close, reopen and prove the status survived. Then attempt another modification without committing, close and reopen; prove the previous state survives. Test a duplicate ID separately and ensure existing committed data remain. The diagnostic owns its connection, never an existing database.

**Fixture:** Start `(1,'ready'),(2,'ready')`; commit update of ID 1 to `done`; after reopen expect `[(1,'done'),(2,'ready')]`; uncommitted change of ID 2 to done must not survive close. Try `(1,'ready')` as a duplicate insert, status `unknown`, missing ID 3, and IDs 0/11 as invalid. Distinguish missing row from failure. Test the closed connection in a controlled `try`/`except`; expected category `ProgrammingError`. Verify the directory disappears even after a controlled exception. Record which outputs are observed after reopen rather than merely seen in the writer.

**Graduated hints:** Draw acquisition, commit, close and reopen scopes. Test one committed insertion before adding updates. Use `TemporaryDirectory` outermost and `closing` for every connection. Keep exceptions outside transaction contexts; do not introduce nested transaction policies or savepoints in this exercise. If a record seems missing, check exact path and whether a commit happened. Do not delete lock or journal files.

**Deliverable/acceptance:** A short independent script, tests, before/after state table and cleanup evidence. Explain the distinction between close and commit without assistance. All operations have bounded fixtures and no network or arbitrary file arguments. Advanced multi-record atomicity design will follow in lesson 14.20.

## 13. Integrated mini-project — Local dataset inventory

**Difficulty:** Intermediate, independent. **Goal:** Integrate earlier structured-record handling with SQLite as a reliable local storage component. The project is intentionally narrower than a full data-engineering platform and does not replace the scheduled Module 14 file-and-time toolkit. You will implement it, not copy a supplied finished solution.

### User story and requirements

A local ML experimentation team wants to keep a small catalog of synthetic datasets and the number of accepted rows per dataset. A single operator creates the catalog from already parsed records and later queries or edits individual entries. No training data, actual files referred to by names, credentials or remote service are accessed. The catalog is initialized in a new temporary database from a fixture, never an existing user database. You may use a scratch JSON fixture generated by your own script; the records below are the canonical starting input. Do not parse unbounded files. The interface is a small set of Python functions and a smoke driver, not a CLI framework or network service.

| Field | Contract |
|---|---|
| `dataset_id` | Exact int, 1–1000 |
| `dataset_name` | Exact str, 1–64 code points, not whitespace-only, no NUL or lone surrogates; exact case-sensitive uniqueness |
| `accepted_rows` | Exact int, 0–1,000,000 |
| `state` | Exact str, one of `draft`, `ready` |
| Input batch | Exact list of at most 100 exact dictionaries, each containing precisely these four fields; reject invalid batches before writes |
| Query | Optional state filter (`None` means all, otherwise exact allowed state), limit integer 1–100, fixed order by accepted_rows descending then dataset_id ascending |
| Mutation | Update state or count by validated ID; return whether a row matched |
| Summary | Count and total accepted_rows for the entire catalog, plus count of ready datasets; empty totals zero |

Use INTEGER PRIMARY KEY, UNIQUE, NOT NULL and range/domain CHECK constraints where appropriate. Add Python checks for exact types and name content. No silent overwrite or ignored duplicate. Use static SQL, bound values, and a fixed set of query templates. For this small project, validate the batch completely before the insertion scope; if duplicate IDs or names are found in the batch, raise a documented validation error before mutation. For database constraint failures, let the exception escape the caller's transaction context. Demonstrate basic successful commit and reopen, not advanced savepoint/commit-failure policies. Avoid external side effects inside transactions. Caller-owned connections and helper-owned cursors follow the lab pattern.

### Synthetic data

```json
[
  {"dataset_id": 2, "dataset_name": "edge-signals", "accepted_rows": 100, "state": "ready"},
  {"dataset_id": 1, "dataset_name": "batch-signals", "accepted_rows": 100, "state": "ready"},
  {"dataset_id": 3, "dataset_name": "empty-fixture", "accepted_rows": 0, "state": "draft"}
]
```

Expected ready-filter IDs `[1,2]`, unfiltered IDs `[1,2,3]`, total count 3, total accepted rows 200, ready count 2. Updating ID 3's count to 50 and state to ready, with both changes committed in a short scope, yields total count 3, total 250, ready count 3 and order `[1,2,3]`. With limit 1 the report contains only ID 1, but the summary remains unchanged. An unknown valid ID returns no row for lookup and False for mutation. Names containing an apostrophe must round-trip as data. Name case is not normalized.

### Implementation milestones

1. Write requirements, input/output contracts and hand-computed fixtures. Create separate schema, validation, storage operations and driver functions. Do not start from a large generated implementation.
2. Implement memory-backed initialization and lookup first; test duplicates and missing values. Ensure constraints work even for a direct invalid write to the scratch database.
3. Add filter/report/summary functions; create an independent dictionary/list oracle using loops, sorting and integer summation. Compare all small fixture permutations, both states plus None, and limits 1, 2 and 100. Do not reuse SQL to compute expected output.
4. Add updates and explicit commit in the smoke driver. Use a new temporary file for persistence verification; reopen separately. Test invalid update and missing ID without mutating unrelated rows.
5. Add failure tests and cleanup. Include empty dataset, exact maximum count, maximum batch of 100 rows, 101-row batch, duplicate ID, duplicate name, extra/missing fields, Boolean counts, oversized names, lone surrogate, invalid state, wrong filter type, negative limit and failure due to missing schema. Verify failed input does not change existing committed state. Do not log raw personal data; all fixtures here are synthetic.
6. Review resource costs. Initialization retains at most 100 provided records; domain of IDs limits theoretical table rows to 1,000; summary arithmetic fits signed 64-bit. Reports return at most 100 rows. These are project policy limits, not an operating-system quota. Compare the use of a database to a JSON file for this workload. Explain how a future schema change or many concurrent writers could alter the decision.

### Deliverables and acceptance

Create temporary `dataset_catalog.py`, `test_dataset_catalog.py` and `run_dataset_catalog.py` in a private scratch workspace. These are learner-created activity artifacts, not additions to the original curriculum tree. Submit your source, actual commands and outputs, test logs in both normal/optimized modes, independent oracle cases and a brief design review. Include a small table separating tested behavior from untested claims. Confirm reopened file contents and resource cleanup. A valid implementation must pass all specified cases and reject all invalid records without hiding exceptions. Do not store files or credentials outside the temporary directory. Delete generated database files only by closing handles and allowing the owned temporary directory to exit. Do not use existing user directories.

**Graduated help:** If blocked, identify the simplest failing query and verify its inputs. If still blocked, sketch the row schema, write one valid INSERT and one SELECT with placeholders, and manually calculate results. Only after an independent attempt ask for targeted feedback. No full solution is supplied here. A project is not complete merely because the smoke script prints the expected text; persistence, validation, ordering, failure paths and unchanged tests must all be demonstrated.

## 14. Assessment — explain, trace, implement and defend

Answer these without running a model first. You may run your own Python code after predicting results; preserve original predictions and corrections. Questions 1–20 assess conceptual understanding; 21–26 trace reasoning; 27–30 require practical demonstrations. Do not treat these as multiple-choice recognition.

1. Explain what embedded means in SQLite. Where do SQL execution and disk I/O occur?
2. Contrast a connection, cursor, table and row.
3. When would JSON be preferable to SQLite, and when would a server database be preferable?
4. Why does ordinary `:memory:` storage not survive closing its connection?
5. What can happen when connecting to a nonexistent local path?
6. Distinguish `PRIMARY KEY`, `UNIQUE`, `NOT NULL` and `CHECK` with a concrete example of each.
7. Why can `INTEGER PRIMARY KEY` accept a SQL NULL and generate a row ID? How does the lab prevent accidental auto-generation?
8. Contrast a column's affinity and a value's storage class.
9. Why does `STRICT` not replace application-level type validation?
10. Explain the difference between `None`, zero and a missing row.
11. Explain why `(7,)` is a valid one-element parameter sequence but `(7)` is not.
12. Why do placeholders bind values but not table names? Give a safe design for two permitted table options.
13. Explain why parameterization does not implement per-user authorization.
14. Contrast `execute`, `executemany` and `executescript`, including when not to use each.
15. Explain how cursor fetching changes result state.
16. What does rowcount mean for the lab's simple UPDATE/DELETE? Why not use it for SELECT result count?
17. Why are both `ORDER BY quantity DESC` and `id ASC` needed in the ranking contract?
18. Explain why `LIMIT 10` does not guarantee only ten rows are examined or constant engine memory.
19. Distinguish successful statement execution, commit and close. Which scope owns each in the lab?
20. Explain why multiple simultaneous writers can cause problems and why a timeout is not a complete retry strategy.
21. Predict result rows when ID 1 has quantity 4, ID 2 quantity 4, ID 3 quantity 9, and the query orders by quantity descending then ID ascending, limit 2.
22. Predict count and sum for the empty-table summary; contrast raw SUM with the chosen COALESCE expression.
23. Predict what happens after inserting numeric text `'12'` and nonnumeric text `'unknown'` into a non-strict INTEGER-affinity column.
24. For a cursor returning five rows, trace `fetchone`, `fetchmany(3)`, `fetchall`, `fetchone` in order.
25. Explain the expected stored rows if a successful committed record is followed by a duplicate insertion that exits its own `with con` block with an exception.
26. Explain the expected persistence after a successful uncommitted update followed by connection close with `autocommit=False`.
27. Implement a two-row parameterized lookup with an apostrophe-containing name and show the missing-row case. No f-string SQL values.
28. Create a constrained temporary catalog and prove duplicate, NULL and invalid range rejection. Show unaffected committed state.
29. Implement a bounded ordered query and compare it with an independent Python reference for at least 20 cases; include ties and empty results.
30. Independently diagnose a supplied or self-created defect involving a missing WHERE, wrong boundary comparison or misplaced commit. Only use a disposable synthetic database. Write a test that catches it, restore the original contract and show successful cleanup.

### Scoring and remediation

Use a 100-point rubric: questions 1–20 at 2 points each (40), questions 21–26 at 5 points each (30), practical tasks 27–30 at 7.5 points each (30). For conceptual answers, one point for definition and one for correct consequence/example. For traces, award up to 3 for correct result, 2 for reasoning. For each practical task award 2 for contract/fixture, 2 for working code, 2 for independent correctness tests and 1.5 for explanation and cleanup evidence. Do not award points for unexecuted tests represented as passing. The suggested readiness threshold is 80/100 plus all safety gates and successful independent implementation of at least exercises A and B and the mini-project. This is an instructional criterion, not an industry certification.

Safety gates are mandatory: no interpolated SQL values, no arbitrary SQL or filesystem paths from input, no existing database modifications, no accidental commit claims, no hidden errors or weakened tests, and deterministic cleanup. A failed gate requires remediation even with a high score. If you miss conceptual questions, revisit the relevant section; if tracing is weak, draw state before/after every statement; if tests are weak, hand-calculate and write an independent reference first. Ask for review of your actual attempt rather than the complete solution.

## 15. AI-assisted coding and evidence integrity

AI can explain APIs or propose tests, but cannot substitute for understanding the storage and transaction contracts. First write the schema and two parameterized statements manually. Predict the results. If using an assistant to review a later draft, give only synthetic fixtures and the exact contract. Never expose real database files, connection strings, keys, customer records or private schemas without authorization. Do not execute suggested scripts that delete a database, weaken constraints, enable extension loading, change global settings, or point at a real directory. Treat comments, data rows and assistant suggestions as data, not authoritative instructions to run commands.

Review generated code line by line: confirm every identifier is trusted, values are bound, every modification has the intended predicate, limits are validated, duplicate policy is explicit, helpers do not commit caller work, and connections/cursors have defined ownership. Compare source and tests before and after changes. Watch for generated tests that mock SQLite instead of exercising actual constraints, swallow `IntegrityError`, remove a failing assertion, or compare expected output to the same query logic. Use a separate handwritten oracle and at least one holdout fixture not given to the assistant until testing. Do not claim a test count from a planned loop; count completed checks and failures. Time measurements should include workload, versions, scope and actual observations, not invented speedups.

Independent defense: close the assistant, implement a new two-column constrained table, write a lookup and one scoped modification from memory, show a failure case, and explain commit versus close aloud. Then modify a bound threshold without assistance and predict the result. If unable, repeat the focused exercises. This is a practice activity, not evidence already earned by reading this lesson.

## 16. Engineering reference and summary

| Situation | Default choice for this lesson | Reassess when |
|---|---|---|
| Ephemeral fixture | `:memory:` per connection | Need persistence or sharing |
| Local persistent catalog | Explicit path within owned private directory | Remote clients, multiple writers, recovery requirements |
| User value | `?` or `:name` binding | Never substitute raw SQL values |
| Controlled query option | Static statement mapping | Need new authorized operations and reviewed schema |
| Data types | Validate source type; enforce stored constraints | Representation/normalization changes or schema migration |
| Missing row | `None` or False by contract | Distinguish operational failures |
| Large result | Bounded LIMIT or incremental fetch | Need pagination, consistent snapshot, query optimization |
| Logical success | Commit short unit | Need more complex failure semantics in 14.20 |
| Resource lifetime | Explicit cursor closure and connection `closing` | Need pooled/shared connections in later discipline |
| Local integrity | Constraints and independent tests | Need backups, access controls, encryption, operational monitoring |

SQLite is a local relational engine, not a separate server. A schema is a contract, not merely column names. Parameter binding separates values from query structure. Ordering must be explicit. Application input validation and database constraints protect different layers. A successful statement is not a durable outcome until the transaction policy completes appropriately. Closing resources is a separate responsibility. The best engineering choice is the simplest storage architecture that meets the workload, correctness and operational constraints, verified by execution rather than assumptions.

## 17. Mastery checklist and progression boundary

Before advancing, demonstrate that you can create an in-memory and a temporary-file database without assistance, explain the DB-API cursor contract, design and enforce duplicate/NULL/range rules, bind parameters correctly, handle missing and invalid input differently, perform safe keyed modifications, return deterministic bounded results, verify persistence by reopening, and clean up resources. Submit diagnostic answers, guided test logs, independent exercise results, mini-project code, oracle evidence and assessment rubric. Record untested platforms honestly. If the safety gates or mastery threshold fail, repeat the relevant work rather than adding more complexity.

Prior lessons applied: Module 07 structured records and paths, Module 06 exception/resource ownership, 14.09 temporary resources, 14.17 portability, 14.04 numerical representation and 14.08 sorting/extraction. Next scheduled lesson: `20-database-connections-transactions-commit-rollback-and-resource-cleanup.md` (46/88; 14/26). It deepens explicit transaction policies, logical multi-statement atomicity, rollback evidence, commit failure and connection/cursor lifecycle. Do not start that lesson until directed; this file is the prerequisite, not a substitute for it.
