# Parameterized SQL and Safe Local Database Access

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC02-Unsafe-Data-Files-Commands-and-Database-Access/`  
**Lesson:** 17.09 | Scheduled module file 07/18 | Category file 23/69  
**Instructional baseline:** Python 3.13 | Suggested study: 3–5 hours, including practice.

## 1. Purpose, prerequisites and outcomes

Imagine a local expense-report application. Alice and Bob each have records. A developer writes a search function that receives a name, builds an SQL string and asks a database to return the matching records. It works for ordinary names, but breaks for a perfectly valid name such as `O'Neil`. More importantly, if the application allows externally supplied characters to change the SQL instruction itself, the database may perform an operation the developer did not intend. Even after correcting that problem, a search that does not restrict records to their owner may disclose Bob's records to Alice.

These are different security failures. This lesson teaches you to separate SQL instructions from values, validate domain data, select dynamic query structures from a finite set of trusted statements, enforce the caller's scope, and guarantee that a failed batch does not leave a partially applied update in the exercised transaction. It also teaches how to close database resources deterministically and produce security evidence using a real, local, synthetic database. This is defensive application engineering, not database administration or offensive testing.

### 1.1 Entry readiness

| Prerequisite | Check yourself without AI | Revision route |
|---|---|---|
| Computer Fundamentals, OS and Linux | Explain a file permission, process identity and why local files are not necessarily private. | Review filesystem and process management. |
| M04, M06 | Write a function that raises an explicit exception and explain why a `with` block cleans up resources. | Review function contracts and exception handling. |
| M07 | Distinguish a parsed dictionary from verified application data. | Review structured input. |
| M09 | Write a test for an exact exception and a test that inspects resulting state. | Review pytest, boundary cases and regression tests. |
| M14.11 and M14.20 | Explain a SQLite connection, cursor, primary key, commit and rollback; insert a row in an owned in-memory database. | Review embedded databases and transaction lifecycle. |
| M17.01, .08, .10 | Identify a sensitive sink, trust boundary, permitted action and budget. | Review input validation, threat modelling and bounded processing. |
| M17.03 and .04 | Explain why a trusted file identifier and a fixed operation are safer than arbitrary paths or commands. | Review file and process authority. |

If a check is difficult, revise before running the lab. You do not need a database server, cloud service or knowledge of penetration testing. You do need to understand a function call and basic SQL `CREATE TABLE`, `INSERT` and `SELECT` from M14. A brief revision appears below; the purpose is not to repeat the full SQL curriculum.

### 1.2 Learning objectives

By the end, you should be able to trace an input into SQL execution, distinguish query grammar from bound data, use positional and named placeholders correctly, reason about dynamic identifiers, implement a small authorized database interface, test that invalid requests never reach a connection, verify literal punctuation round-trips, demonstrate rollback by reopening a database, explain why connection scope and transaction scope differ, and defend the remaining risks. Study in order: theory → manual tracing → guided lab → verification → independent exercises → mastery.

## 2. Database fundamentals and security vocabulary

| Term | Meaning |
|---|---|
| Database | A managed collection of data with rules for storing and retrieving it. |
| SQLite | An embedded relational database engine; normally runs in the application process rather than requiring its own server. |
| SQL | A language for expressing operations over relational data. |
| Statement | An executable SQL instruction, such as an insertion or selection. |
| Identifier | A structural name such as a table or column name. |
| Literal / value | Data such as a number, text string or NULL. |
| Placeholder | A marker in a statement where a value is supplied separately. |
| Parameter binding | Associating values with those markers through a database API. |
| Connection | An application handle to a database, with transaction and configuration state. |
| Cursor | An object associated with statement execution and result consumption. |
| Transaction | A unit of database work with a defined completion or cancellation boundary. |
| Constraint | A database-enforced rule, for example uniqueness or a numeric range. |
| Trust boundary | A point where data or authority crosses between differently trusted components. |
| Injection | Untrusted input affects instructions interpreted by another component rather than remaining data. |
| Authentication / authorization | Establishing identity / deciding which action and resource that identity may access. |
| Least privilege | Granting only the authority needed for the task. |

A database is not a spreadsheet with unrestricted cell access. The application issues statements, and the database engine checks grammar, plans work, enforces relevant constraints and executes it. The Python standard-library module `sqlite3` is a DB-API interface to SQLite. A connection to an on-disk database can cause reads, writes and locking in the filesystem. A connection to `:memory:` normally owns a database private to that connection; when it closes, that database is gone. Use it for pure demonstrations, but use a temporary disk database to verify persistence across connections.

### 2.1 Read a statement as a program

Consider `SELECT label, amount FROM records WHERE owner = ? AND record_id = ?`.

- `SELECT`, `FROM`, `WHERE`, `AND` and `=` are elements of the SQL instruction.
- `label`, `amount`, `records`, `owner` and `record_id` are identifiers chosen by the application.
- The two `?` markers represent values. The engine compares the stored owner and ID with the supplied values; the caller must not choose the rest of the instruction.
- The projection (the columns after `SELECT`) determines what data is returned. Returning only required fields reduces disclosure, but does not decide who may access rows.

A primary key identifies a record. A composite primary key `(owner, record_id)` allows Alice and Bob each to have record 1 without ambiguity. In the lab, queries restrict owner before returning records. Row identity is not a password, and knowing an ID is not proof of permission.

### 2.2 Map the trust boundaries

```text
External request / CSV / model-generated tool arguments
     | untrusted values: record_id, label, amount, sort choice
     v
[request adapter: parse and limit input]       [trusted identity provider]
     |                                             | verified principal
     +------------------+--------------------------+
                        v
[application: validate + authorize + choose fixed operation]
                        | typed values + trusted SQL template
                        v
[repository: bind values, own connection and transaction]
                        | read/write through SQLite engine
                        v
[private DB file + journal/associated files]
                        |
                        v
[bounded, authorized result -> output-context protection]
```

This design deliberately separates caller data, identity and database authority. The request cannot choose a file path, SQL text, database URI or connection configuration. The service chooses those from trusted deployment settings. The DB is not reachable by an untrusted caller directly. If an adversary can modify the application's code, identity provider, database file or schema, the lab's assumptions fail. An internal message, a CSV row or a model-generated tool call remains untrusted unless the specific trust contract says otherwise.

## 3. SQL injection and the instruction/data boundary

### 3.1 Why string construction is the wrong abstraction

SQL text is parsed according to a grammar. String formatting takes characters from a Python object and places them into that grammar. It does not understand SQL context or intent. Consider on paper the unsafe pattern `"SELECT label FROM records WHERE label = '" + supplied_label + "'"`. Do not execute it. With `O'Neil`, the quote inside the name is indistinguishable from syntax in the constructed statement. Depending on the resulting grammar, a query can fail, change meaning or access unintended data. The risk exists whether you use concatenation, f-strings, `%` formatting or `.format()`.

A useful review question is: **Who controls the SQL grammar at the point it is passed to the driver?** If the answer includes an external caller, investigate. You do not need to run an attack to prove this design is unsafe. The same idea applies when text stored in the database is later retrieved and inserted into a second statement; previously stored data is not automatically safe SQL source.

Potential consequences include loss of confidentiality, unauthorized changes, corrupted business results, loss of availability and audit ambiguity. Actual impact depends on available database and application authority. Do not infer remote code execution or unrestricted database access from every SQL defect. Never test third-party systems or use real data in this lesson.

### 3.2 What binding changes internally

```text
Developer-owned SQL                      Caller-owned value
SELECT ... WHERE label = ?                O'Neil
             |                                |
             v                                |
        parse / prepare                       |
        statement structure                   |
             |                                v
             +--------------------------> bind value
                                              |
                                              v
                                      execute comparison
                                              |
                                              v
                                        matching rows
```

SQLite compiles SQL into an executable statement representation. Parameters occupy value positions in that representation. Python's driver supplies compatible objects as bound values; the database executes the expression with those values. This diagram is conceptual: drivers may cache prepared statements, and SQLite can recompile or replan a statement in some circumstances. Security comes from the separate value channel, not from a guarantee that compilation happens exactly once. Binding does not stringify data into a new SQL program. The apostrophe remains part of the name, not the end of an SQL string.

This is a mechanism difference, not simply an escaping convenience. Escaping manually requires knowing the exact dialect, lexical context and all transformations. Do not implement your own general-purpose SQL escaping. Parameterize every external value, even if validation accepted it as a number or it came from an internal source.

### 3.3 Positional and named placeholders

The Python `sqlite3` interface supports these common forms (assume an open connection and a compatible schema):

| Pattern (illustrative fragment) | Interpretation |
|---|---|
| `conn.execute("SELECT label FROM records WHERE record_id = ?", (7,))` | One positional parameter; the comma makes a one-element tuple. |
| `conn.execute("SELECT label FROM records WHERE owner = ? AND record_id = ?", ("alice", 7))` | Values matched by position; order matters. |
| `conn.execute("SELECT label FROM records WHERE owner = :owner AND record_id = :rid", {"owner": "alice", "rid": 7})` | Values supplied in a dictionary by name; keys omit the leading colon. |
| `conn.execute("INSERT INTO records VALUES (?, ?, ?, ?)", ("alice", 7, "O'Neil", 100))` | Four data values; lab uses explicit column names instead of relying on table order. |

These fragments teach binding, not public authorization; the ownerless first example must not be used as a multi-user repository operation. Do not quote the marker (`'?'` is SQL text for a literal question mark, not a bound parameter). Pass a tuple/list for qmark style and a mapping for named style. Incorrect parameter count or type of container can cause `ProgrammingError`; a bare string is a sequence, not the desired one-value tuple. Prefer a tuple to make intent explicit. Python 3.14 tightens handling of named placeholders with sequences; use dictionaries now. Driver-specific placeholder conventions differ; do not copy SQLite markers into another driver without checking its API.

Python `None`, `int`, `float`, `str` and `bytes` commonly correspond to SQLite NULL, INTEGER, REAL, TEXT and BLOB. `bool` behaves like an integer in Python and can be stored numerically; if the domain requires an integer count, reject Boolean input explicitly. SQLite integers are signed 64-bit; validate a smaller business range before binding. Binding does not make a NULL comparison with `=` behave like `IS NULL`. SQL has its own NULL logic. These are correctness issues even when injection protection is correct.

`execute` runs a single statement; `executemany` repeats a parameterized modification for several parameter sets. Neither is an authorization mechanism. `executescript` accepts SQL script text, not a collection of bound values; keep it away from requests and use only reviewed static migration scripts with deliberate transaction handling. Even the single-statement restriction on `execute` does not make string interpolation safe.

### 3.4 Values can still have semantics

`WHERE label = ?` tests equality. `WHERE label LIKE ?` interprets wildcard characters in the *value* as pattern syntax: `%` may match zero or more characters; `_` may match one. Binding still prevents a change to SQL grammar, but the application must decide whether pattern matching is intended. For an exact-name interface choose equality, as this lesson does. If a literal substring search is required, specify and implement escaping of pattern characters with an explicit `ESCAPE` clause, bind the resulting value, limit search cost and test exact matching behavior. That is context-specific business semantics, not general SQL sanitization.

Likewise, a bound value containing HTML remains potentially meaningful in an HTML renderer, and a bound value containing a filename is not necessarily a permitted path. Protection must be applied at each downstream interpreter. Do not strip punctuation or transform the stored name just to satisfy an SQL defense. Preserve legitimate input; normalize only according to a documented domain policy.

## 4. Dynamic queries, data contracts and access control

### 4.1 Values are not identifiers

A table name, column name, sort direction, operator or whole clause is part of query structure. `SELECT ? FROM records` selects a bound value for each row; it does not select the column whose name was bound. `ORDER BY ?` similarly orders by a value expression, not by the caller's desired column. `FROM ?` cannot stand for a table identifier. Never try to solve these cases by accepting arbitrary SQL fragments or replacing placeholders in strings yourself.

A finite operation registry is easier to verify:

| External sort choice | Developer-selected order |
|---|---|
| `id` | `ORDER BY record_id` |
| `amount` | `ORDER BY amount, record_id` |
| `label` | `ORDER BY label COLLATE BINARY, record_id` |

Each entry can be a complete fixed statement. An unknown key is rejected before opening a DB connection. The secondary key makes order deterministic when amounts or labels tie. Adding a sort option is a code change and review, not an opportunity for the caller to send a column name. If a table selection is necessary, map a business identifier to a finite trusted table/query choice and separately authorize it. An allowlist of syntactically valid columns is not a list of columns the user may see.

For a list of IDs, a fixed maximum number of values may justify constructing a sequence of `?` markers from the validated count alone. Never use the data values to generate the grammar. Empty lists need explicit semantics, and the number of parameters must be bounded. For this lesson, fixed equality and fixed query variants are sufficient; the independent exercise asks you to design a bounded list interface.

### 4.2 Syntactic and semantic validation

Validation answers whether an input is meaningful under the domain contract. Parameterization answers whether a value remains separate from query grammar. Authorization answers whether the operation is allowed. You need all three. This lesson uses these illustrative policies (not universal production standards):

| Field | Contract |
|---|---|
| record_id | Exact Python `int`, 1–1,000,000 inclusive; no bool, float or automatic coercion. |
| label | Exact `str`, 1–80 Unicode code points, printable and not all whitespace; preserve exact spelling, punctuation and spaces; no Unicode normalization. |
| amount | Exact `int`, 0–1,000,000 inclusive, in smallest currency units; zero is valid. |
| records | Exact nonempty `list` of 1–10 dictionaries, each with exactly `record_id`, `label`, `amount`; no extra fields. |
| sort | Exact `str` of at most 6 code points and one of three allowed choices. |
| limit | Exact `int` in [1,20]; reject negative or unbounded queries. |
| owner / permission | Supplied from trusted identity context, never from a request dictionary. |

Check length and type before scanning or comparing a value. In the lab, inputs are ordinary parsed Python built-in objects, not hostile custom Python classes. Raw request body budgets, duplicate JSON key detection, and parser depth limits belong at the preceding adapter (M17.02 and .10); these functions do not bound parsing that has already happened. A Unicode code point is not necessarily a displayed character or a byte. An 80-code-point label needs at most 320 UTF-8 bytes for valid Unicode scalar values, but Python object overhead and database storage overhead are separate. Printable policy excludes control characters and lone surrogates, but permits legitimate apostrophes and percent signs. Some languages use format characters excluded by this narrow lab policy; a real product must design a suitable text contract, not blindly copy this one.

Integer minor units avoid binary floating-point rounding for this example. A value of 1250 means 12.50 units of a currency with 100 minor units per major unit; other currencies may have different rules. Do not assume this representation solves tax, FX or accounting correctness.

### 4.3 Authorization and least privilege

The lab has three synthetic principals: Alice writer, Alice reader and Bob writer. All may read their own owner's rows. Only writers may insert. A reader may not insert even if every field is valid. Owner is bound from the verified principal for each query and each inserted row. No caller-supplied owner field is accepted. In a real service, a trusted authentication/authorization layer constructs the principal after verifying credentials and current permissions. The enum in this lab models that layer's result; anyone able to invoke Python functions directly in the same process could pass a different enum member. It is not authentication or a sandbox.

| Control | Purpose | Does not establish |
|---|---|---|
| Bind data | Prevent value-to-SQL grammar confusion | Row or column permission |
| Fixed query registry | Limit structural choices | Permission to use every listed operation |
| Owner predicate | Restrict returned rows under the supplied principal | Authenticity of that principal |
| Database constraints | Enforce selected stored-data invariants | Complete domain semantics or authorization |
| Read-only connection | Restrict writes through that connection | Protection from another writable connection or file access |
| OS permissions / service account | Restrict which processes can access storage | Complete business authorization |

SQLite has no built-in server-style user accounts and GRANT/REVOKE privilege system for ordinary table access. Protect its database, directory, journal and associated files with OS identity and permissions. Restrict backup access as well. Use a private directory; do not open arbitrary paths or accept externally supplied URI options. In a client/server database, use separate service accounts/roles with only required operations, and consider server-enforced row policies where appropriate. Database permissions and parameter binding complement each other. No unrestricted SQL tool should be exposed to users or agents.

### 4.4 Mini threat register

| Risk | Asset and boundary | Control / evidence | Remaining limitation |
|---|---|---|---|
| T1: SQL value misinterpreted | query integrity | bind every value; exact punctuation round-trip | later use of returned data must also be protected |
| T2: dynamic SQL structure selected externally | query grammar | complete fixed query registry; reject unknown choices before DB access | future code changes require review |
| T3: wrong-owner reads | confidentiality | owner from principal + predicate; same IDs in two owners tested | identity provider assumed trusted |
| T4: unauthorized writes | integrity | explicit writer policy and read-only reader connections; no connection on rejection | direct file access outside interface bypasses policy |
| T5: malformed or oversized input | availability, integrity | exact fields/types/ranges/length; batch/result bounds | raw parser, total DB size and concurrent admission not bounded here |
| T6: partial update | consistent records | single transaction, real duplicate-key failure, reopen and compare | crash recovery/durability under power loss not tested |
| T7: resource leak or unsafe errors | availability, privacy | close deterministically, fixed public codes; test closed connections | production diagnostic policy and close failure not fully tested |
| T8: wrong file or arbitrary DB authority | storage confidentiality and integrity | trusted path, private temporary directory, mode=rw/ro | hostile filesystem modifications and malicious DB files out of scope |

Prioritize cross-owner disclosure and unauthorized writes even when a query is syntactically safe. Assign ownership: adapter owns parsing and principal creation; repository owns query structure, binding and transaction lifetime; deployment owner owns storage permissions; tests own verification of selected observable requirements. Keep the register updated when operations change.

## 5. Transaction and connection lifecycle

### 5.1 Why grouping operations matters

Suppose a batch inserts two records. If the first succeeds and the second violates a unique key, a partial batch may violate the user's business requirement. A transaction gives a unit of work: either both changes commit, or the pending changes are rolled back under the exercised failure path.

```text
open connection -> transaction open
   validate/execute item 1 -> pending change
   execute item 2 -> success? ---- yes -> commit -> close -> return success
                         |
                         no -> rollback -> close -> return safe failure
```

Atomicity concerns all-or-nothing behavior. Durability concerns whether committed changes survive specified failures. A successful local reopen test demonstrates persistence in that scenario, not power-loss resilience. Isolation concerns interactions between transactions; SQLite permits only one write transaction at a time, although several connections may read. Locking and journaling configuration affect behavior. Consistency also depends on correctly expressed business rules; a transaction cannot repair an omitted authorization predicate.

### 5.2 Explicit policy in Python 3.13

Since Python 3.12, `sqlite3.connect(..., autocommit=False)` selects DB-API-style transaction management: the driver keeps a transaction open, including starting a new one after commit or rollback. The lab sets this explicitly rather than relying on a default. Python 3.13 also supports legacy transaction control (`sqlite3.LEGACY_TRANSACTION_CONTROL`), in which `isolation_level` affects implicit opening behavior. With `autocommit=True`, SQLite's low-level autocommit mode is selected and the Python `commit()`/`rollback()` methods have no effect. Do not mix examples from these modes without understanding their consequences. `conn.in_transaction` reflects SQLite's low-level transaction state, not simply the value of the Python autocommit attribute.

`with conn:` controls transaction completion: normal exit commits, an escaping exception rolls back; if commit fails, the context manager attempts rollback. It does not open a transaction just by entering and does not close the connection. With `autocommit=False`, closing a connection discards pending uncommitted changes. Therefore we use an outer resource scope and an inner transaction scope:

```text
with closing(open_connection()) as conn:
    with conn:
        perform database work
    # transaction completion occurred; connection still exists here
# connection closed here
```

This is pseudocode. The actual implementation uses a reusable context manager below. `closing` comes from `contextlib`; it calls `.close()` when its scope exits, including on exceptions. A connection's shortcut `execute` returns a cursor; consume results within the connection scope, not after close. If you retain cursors or stream results on a long-lived connection, close cursors explicitly when finished. The lab opens short-lived connections and consumes bounded results immediately.

Do not catch and swallow an `IntegrityError` inside `with conn:` and then return normally. Doing so can commit earlier successful statements because the transaction manager observes normal exit. Catch database errors outside the transaction scope, after rollback has had a chance to occur. Some errors may leave a transaction unusable; do not blindly resume writes. No automatic retry is used here. A close or commit failure can complicate outcome certainty; production systems require reconciliation and tested recovery policy (M18).

### 5.3 Error classification and diagnostic boundaries

| Failure | Meaning in this lab | Public result |
|---|---|---|
| Invalid request | Not in contract | `invalid_*` code; no connection |
| Permission denied | Principal cannot perform action | `forbidden`; no connection |
| No matching row in caller scope | Missing or outside permitted scope | `None` or empty list; no cross-owner existence signal from this API |
| `sqlite3.IntegrityError` | Constraint rejected a write | `constraint_violation`; transaction exits with failure |
| `sqlite3.OperationalError` | E.g. database missing, locked or inaccessible | `database_unavailable` |
| Other `sqlite3.Error` | DB-layer problem, potentially programming defect | `database_error`; investigate internally |

Do not return raw SQL, bound names, connection URI, stack trace or database file path to the caller. The lab translates errors to fixed codes and suppresses the displayed exception chain; this does not erase underlying exception objects or make arbitrary logging safe. Production diagnostics should distinguish expected client failures from programming/operational faults, use safe event fields and a correlation identifier, and protect internal logs. Do not dump connection state or trace SQL with sensitive values. No real secrets are used.

### 5.4 Connection modes and limits

A trusted initialization step can create a database. Routine reads use a trusted URI with `mode=ro`, writes use `mode=rw` so a missing file does not silently create a replacement. The URI is built from an operator-controlled absolute path using `Path.as_uri()`; `uri=True` tells SQLite to interpret it as a URI. URI mode is not an OS sandbox and must not be chosen by the caller. A private temporary directory protects the lab from ordinary accidental interactions. A hostile writable directory, unexpected links or untrusted DB schema needs the protections studied in M17.03 and additional review. Do not open downloaded or externally supplied databases for this exercise.

A connection `timeout` limits its configured wait for certain lock/busy conditions; it is not a hard query or request deadline. `LIMIT` bounds returned rows but may still require scanning or sorting many rows. Restrict database size, index suitable predicates, limit workload admission, and consider SQLite runtime limits or progress handlers for tightly scoped production requirements. Never expose raw SQL as a shortcut to flexible queries. Extension loading and arbitrary SQL scripts are outside the design.

## 6. Guided practical lab — tenant-scoped expense record store

### 6.1 Objective and setup

**Difficulty:** intermediate; prerequisites in §1.1. Build a bounded local repository for synthetic expense records. It accepts a trusted principal and parsed values, provides insertion, exact-label lookup, ID lookup and sorted listing, rejects invalid operations before DB access, and rolls back a failed batch. The aim is to apply §§2–5 together with M09 testing, not build a deployed service.

Work in a fresh disposable private directory, not in a real repository or a location containing valuable data. Create only the two temporary learner files shown below. No project-tree changes or extra curriculum files are required. Use Python 3.13 and SQLite 3.37+ (the schema uses `STRICT` tables); check actual SQLite library version separately from Python. Use the reviewed pytest installation from M09. If needed, create a virtual environment with `python -m venv .venv`, activate it using the OS-specific method from M08 and install an approved, pinned pytest version from your trusted source. No additional library is needed for the application. Do not install packages from unknown sources. Record:

```text
python --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -m pytest --version
```

These are terminal commands, not Python file contents. If SQLite is older than 3.37, use a supported Python distribution built against a compatible version; do not silently remove the schema protection. Run as a regular user. The demo creates and removes its own temporary directory. Pytest owns its `tmp_path` fixtures; pytest may retain recent temporary directories for diagnostics, so use only synthetic data.

```text
learner-private-workspace/
  expense_store.py
  test_expense_store.py
```

### 6.2 Interface and acceptance contract

`initialize(path)` is a trusted setup operation, not exposed to external input. The application functions accept an operator-owned `Path`, an enum principal from trusted context and domain values. Successful insert returns the number of committed records; reads return tuples `(record_id, label, amount)` or lists of those tuples; missing ID returns `None`. Public errors are `StoreError` with a stable `.code`. All supplied batch records are validated before opening a connection. SQL writes are grouped, and a constraint conflict fails the entire batch. No application logs or network calls are made. Connection and cursor use stays inside each operation.

| Requirement | Acceptance evidence |
|---|---|
| R1 | Valid values including punctuation, Unicode and zero round-trip exactly; exact equality does not expand wildcards. |
| R2 | Invalid fields, shapes, batch sizes, sort values and limits raise the specified code before a connection is opened. |
| R3 | Every read and write is owner scoped; same ID in different owners works without cross-owner leakage. |
| R4 | Reader insert and unverified principal reject without a connection; real read-only mode refuses a write. |
| R5 | Fixed query choices produce specified order, stable ties and result limits. |
| R6 | A later duplicate key causes a real rollback; reopen a new connection and compare all rows with the pre-operation state. |
| R7 | Connection closed on success and exercised failure; missing DB file is not created by runtime operations. |
| R8 | Database errors mapped to safe fixed codes; no raw data/path in public message. |

### 6.3 Implementation — save as `expense_store.py`

```python
from contextlib import closing, contextmanager
from enum import Enum
from pathlib import Path
import sqlite3
from tempfile import TemporaryDirectory
from types import MappingProxyType


class StoreError(Exception):
    def __init__(self, code: str):
        self.code = code
        super().__init__(code)


class Principal(Enum):
    ALICE_WRITER = ("alice", True)
    ALICE_READER = ("alice", False)
    BOB_WRITER = ("bob", True)


# This registry is trusted source code, not request configuration.
LIST_SQL = MappingProxyType({
    "id": "SELECT record_id, label, amount FROM records "
          "WHERE owner = ? ORDER BY record_id LIMIT ?",
    "amount": "SELECT record_id, label, amount FROM records "
              "WHERE owner = ? ORDER BY amount, record_id LIMIT ?",
    "label": "SELECT record_id, label, amount FROM records "
             "WHERE owner = ? ORDER BY label COLLATE BINARY, record_id LIMIT ?",
})

SCHEMA = """
CREATE TABLE records (
    owner TEXT NOT NULL CHECK (owner IN ('alice', 'bob')),
    record_id INTEGER NOT NULL CHECK (record_id BETWEEN 1 AND 1000000),
    label TEXT NOT NULL CHECK (length(label) BETWEEN 1 AND 80),
    amount INTEGER NOT NULL CHECK (amount BETWEEN 0 AND 1000000),
    PRIMARY KEY (owner, record_id)
) STRICT
"""


def _owner(principal: object, *, write: bool = False) -> str:
    if type(principal) is not Principal:
        raise StoreError("forbidden")
    owner, may_write = principal.value
    if write and not may_write:
        raise StoreError("forbidden")
    return owner


def _integer(value: object, low: int, high: int, code: str) -> int:
    if type(value) is not int or not low <= value <= high:
        raise StoreError(code)
    return value


def _label(value: object) -> str:
    if (type(value) is not str or not 1 <= len(value) <= 80
            or not value.isprintable() or not value.strip()):
        raise StoreError("invalid_label")
    return value


def _batch(owner: str, records: object) -> list[tuple]:
    if type(records) is not list or not 1 <= len(records) <= 10:
        raise StoreError("invalid_batch")
    values = []
    for record in records:
        if (type(record) is not dict or len(record) != 3
                or record.keys() != {"record_id", "label", "amount"}):
            raise StoreError("invalid_record")
        rid = _integer(record["record_id"], 1, 1_000_000, "invalid_id")
        label = _label(record["label"])
        amount = _integer(record["amount"], 0, 1_000_000, "invalid_amount")
        values.append((owner, rid, label, amount))
    return values


def _open_db(path: Path, *, mode: str) -> sqlite3.Connection:
    # path and mode are trusted internal arguments; never expose this helper.
    uri = path.resolve().as_uri() + "?mode=" + mode
    return sqlite3.connect(uri, uri=True, autocommit=False, timeout=1.0)


@contextmanager
def _transaction(path: Path, *, mode: str):
    try:
        with closing(_open_db(path, mode=mode)) as conn:
            with conn:
                yield conn
    except sqlite3.IntegrityError:
        raise StoreError("constraint_violation") from None
    except sqlite3.OperationalError:
        raise StoreError("database_unavailable") from None
    except sqlite3.Error:
        raise StoreError("database_error") from None


def initialize(path: Path) -> None:
    # Only a fresh, trusted lab database; no untrusted file or schema.
    with _transaction(path, mode="rwc") as conn:
        conn.execute(SCHEMA)


def insert_batch(path: Path, principal: Principal, records: object) -> int:
    owner = _owner(principal, write=True)
    values = _batch(owner, records)
    with _transaction(path, mode="rw") as conn:
        conn.executemany(
            "INSERT INTO records(owner, record_id, label, amount) "
            "VALUES (?, ?, ?, ?)", values,
        )
    return len(values)  # Only after transaction completion and closure.


def get_record(path: Path, principal: Principal, record_id: object):
    owner = _owner(principal)
    rid = _integer(record_id, 1, 1_000_000, "invalid_id")
    with _transaction(path, mode="ro") as conn:
        result = conn.execute(
            "SELECT record_id, label, amount FROM records "
            "WHERE owner = ? AND record_id = ?", (owner, rid),
        ).fetchone()
    return result


def find_label(path: Path, principal: Principal, label: object) -> list[tuple]:
    owner = _owner(principal)
    name = _label(label)
    with _transaction(path, mode="ro") as conn:
        result = conn.execute(
            "SELECT record_id, label, amount FROM records "
            "WHERE owner = :owner AND label = :label "
            "ORDER BY record_id LIMIT 20", {"owner": owner, "label": name},
        ).fetchall()
    return result


def list_records(path: Path, principal: Principal, sort: object, limit: object):
    owner = _owner(principal)
    if type(sort) is not str or len(sort) > 6 or sort not in LIST_SQL:
        raise StoreError("invalid_sort")
    count = _integer(limit, 1, 20, "invalid_limit")
    with _transaction(path, mode="ro") as conn:
        result = conn.execute(LIST_SQL[sort], (owner, count)).fetchall()
    return result


def demo() -> None:
    with TemporaryDirectory(prefix="expense-lab-") as folder:
        db = Path(folder) / "records.db"
        initialize(db)
        alice = Principal.ALICE_WRITER
        bob = Principal.BOB_WRITER
        insert_batch(db, alice, [
            {"record_id": 1, "label": "O'Neil", "amount": 1250},
            {"record_id": 2, "label": "100%_complete", "amount": 0},
        ])
        insert_batch(db, bob, [
            {"record_id": 1, "label": "Bob's note", "amount": 900},
        ])
        print(find_label(db, alice, "O'Neil"))
        print(list_records(db, alice, "amount", 2))
        try:
            insert_batch(db, alice, [
                {"record_id": 3, "label": "Pending", "amount": 5},
                {"record_id": 1, "label": "Duplicate", "amount": 9},
            ])
        except StoreError as error:
            print(error.code)
        print(get_record(db, alice, 3))
        print(get_record(db, bob, 1))
        try:
            get_record(db, alice, True)
        except StoreError as error:
            print(error.code)


if __name__ == "__main__":
    demo()
```

### 6.4 Walkthrough and tracing

1. Initialization creates one trusted schema. `STRICT` tables require compatible declared types (SQLite may still perform lossless coercion); `CHECK`, `NOT NULL` and the composite primary key protect selected invariants. They do not enforce Python's exact-type policy, whitespace policy or caller permissions. Do not rely only on the schema or only on Python validation.
2. `insert_batch` checks the principal before processing caller data. `_batch` builds a fresh list of tuples, not a SQL string; every row gets the same trusted owner. It rejects all invalid input before creating a connection. A duplicate ID is not prechecked; the database uniqueness constraint makes the final decision inside the transaction, avoiding a separate check-then-insert race.
3. `_open_db` receives only internal mode constants and the trusted path. `_transaction` owns both scopes. `yield` hands the connection to the operation; an exception in the operation returns into the generator and unwinds the inner and outer scopes before the error is translated. When successful, result materialization precedes transaction exit and connection close. Return occurs outside the scopes.
4. `executemany` applies the fixed insert repeatedly. It does not by itself define an all-or-nothing batch; our transaction scope does. The return count is the validated batch size only after successful completion. The `get_record` positional tuple is `(owner, rid)`; `find_label` demonstrates named parameters; `list_records` chooses a fixed query using an allowlisted key and binds owner and limit.
5. For Alice's batch with new ID 3 followed by existing ID 1, the first statement succeeds provisionally. The second causes a constraint violation. The exception escapes the inner scope, causing rollback. The outer scope closes. The application reports a stable code. A new connection then sees no ID 3. Bob's record 1 is independent and remains accessible only with Bob's principal through this interface.

Expected output (predict first, then run `python expense_store.py`):

```text
[(1, "O'Neil", 1250)]
[(2, '100%_complete', 0), (1, "O'Neil", 1250)]
constraint_violation
None
(1, "Bob's note", 900)
invalid_id
```

Notice the quotes in Python's printed representation are not additional characters in the stored values. A label containing `%` is preserved exactly; no wildcard expansion occurs in the equality query. Try predicting Bob's lookup of ID 2 and Alice reader's insert before reading the tests. Do not replace the safe statement with an executable unsafe version to explore injection; paper reasoning and defensive tests are sufficient.

### 6.5 Automated verification — save as `test_expense_store.py`

```python
from contextlib import closing
import sqlite3

import pytest
import expense_store as app

A = app.Principal.ALICE_WRITER
R = app.Principal.ALICE_READER
B = app.Principal.BOB_WRITER


def row(rid=1, label="Test", amount=0):
    return {"record_id": rid, "label": label, "amount": amount}


@pytest.fixture
def db(tmp_path):
    path = tmp_path / "test.db"
    app.initialize(path)
    return path


def snapshot(path):
    # Independent test oracle, not a production query or public API.
    with closing(sqlite3.connect(path, autocommit=False)) as conn:
        return conn.execute(
            "SELECT owner, record_id, label, amount FROM records "
            "ORDER BY owner, record_id"
        ).fetchall()


def reject(call, code):
    with pytest.raises(app.StoreError) as error:
        call()
    assert type(error.value) is app.StoreError
    assert error.value.code == code
    assert str(error.value) == code


def forbidden_connection(*args, **kwargs):
    pytest.fail("rejected operation opened a database")


@pytest.mark.parametrize("label", ["O'Neil", "100%_complete", "বাংলা", "?", "A" * 80, " A "])
def test_round_trip(db, label):
    assert app.insert_batch(db, A, [row(label=label)]) == 1
    assert app.get_record(db, A, 1) == (1, label, 0)
    assert app.find_label(db, A, label) == [(1, label, 0)]


def test_exact_search_not_pattern(db):
    app.insert_batch(db, A, [row(1, "A%_"), row(2, "ABx")])
    assert app.find_label(db, A, "A%_") == [(1, "A%_", 0)]
    assert app.find_label(db, A, "A") == []


@pytest.mark.parametrize("rid,amount", [(1, 0), (1_000_000, 1_000_000)])
def test_numeric_boundaries(db, rid, amount):
    app.insert_batch(db, A, [row(rid, "Limit", amount)])
    assert app.get_record(db, A, rid) == (rid, "Limit", amount)


def test_full_batch_and_limit(db):
    for start in (1, 11, 21):
        assert app.insert_batch(db, A, [row(i) for i in range(start, start+10)]) == 10
    expected = [(i, "Test", 0) for i in range(1, 21)]
    assert app.list_records(db, A, "id", 20) == expected
    assert app.list_records(db, A, "id", 1) == [(1, "Test", 0)]
    assert app.find_label(db, A, "Test") == expected
    assert len(snapshot(db)) == 30


@pytest.mark.parametrize("rid", [0, -1, 1_000_001, True, 1.0, "1", None])
def test_invalid_id_no_connection(db, monkeypatch, rid):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.get_record(db, A, rid), "invalid_id")
    reject(lambda: app.insert_batch(db, A, [row(rid)]), "invalid_id")


@pytest.mark.parametrize("amount", [-1, 1_000_001, True, 0.5, "0", None])
def test_invalid_amount_no_connection(db, monkeypatch, amount):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.insert_batch(db, A, [row(amount=amount)]), "invalid_amount")


@pytest.mark.parametrize("label", ["", "   ", "A" * 81, "a\nb", "\x00", "\ud800", None, 1])
def test_invalid_label_no_connection(db, monkeypatch, label):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.insert_batch(db, A, [row(label=label)]), "invalid_label")
    reject(lambda: app.find_label(db, A, label), "invalid_label")


@pytest.mark.parametrize("records,code", [
    ([], "invalid_batch"), (None, "invalid_batch"), ((row(),), "invalid_batch"),
    ([row(i) for i in range(1, 12)], "invalid_batch"),
    (["bad"], "invalid_record"), ([{"record_id": 1}], "invalid_record"),
    ([dict(row(), owner="bob")], "invalid_record"),
    ([{"record_id": 1, "label": "X", "other": 0}], "invalid_record"),
    ([row(1), row(2, amount=-1)], "invalid_amount"),
])
def test_invalid_batch_no_connection(db, monkeypatch, records, code):
    before = snapshot(db)
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.insert_batch(db, A, records), code)
    assert snapshot(db) == before


@pytest.mark.parametrize("sort", ["", "ID", "owner", "id desc", None, [], "a" * 7])
def test_invalid_sort_no_connection(db, monkeypatch, sort):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.list_records(db, A, sort, 2), "invalid_sort")


@pytest.mark.parametrize("limit", [0, -1, 21, True, "2", None])
def test_invalid_limit_no_connection(db, monkeypatch, limit):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.list_records(db, A, "id", limit), "invalid_limit")


@pytest.mark.parametrize("sort", ["id", "amount", "label"])
def test_owner_scope(db, sort):
    app.insert_batch(db, A, [row(1, "Shared", 5)])
    app.insert_batch(db, B, [row(1, "Shared", 99), row(2, "Other", 0)])
    assert app.get_record(db, R, 1) == (1, "Shared", 5)
    assert app.get_record(db, B, 1) == (1, "Shared", 99)
    assert app.get_record(db, A, 2) is None
    assert app.find_label(db, A, "Other") == []
    assert app.find_label(db, A, "Shared") == [(1, "Shared", 5)]
    assert app.list_records(db, R, sort, 20) == [(1, "Shared", 5)]
    expected_bob = ([(1, "Shared", 99), (2, "Other", 0)] if sort == "id"
                    else [(2, "Other", 0), (1, "Shared", 99)])
    assert app.list_records(db, B, sort, 20) == expected_bob


@pytest.mark.parametrize("principal", [None, "alice", ("alice", True)])
def test_unverified_principal_no_connection(db, monkeypatch, principal):
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.get_record(db, principal, 1), "forbidden")
    reject(lambda: app.find_label(db, principal, "Test"), "forbidden")
    reject(lambda: app.list_records(db, principal, "id", 1), "forbidden")
    reject(lambda: app.insert_batch(db, principal, [row()]), "forbidden")


def test_read_only_principal_no_write(db, monkeypatch):
    before = snapshot(db)
    monkeypatch.setattr(app, "_open_db", forbidden_connection)
    reject(lambda: app.insert_batch(db, R, [row()]), "forbidden")
    assert snapshot(db) == before


@pytest.mark.parametrize("sort,expected", [
    ("id", [(1, "Z", 3), (2, "A", 7), (3, "A", 3)]),
    ("amount", [(1, "Z", 3), (3, "A", 3), (2, "A", 7)]),
    ("label", [(2, "A", 7), (3, "A", 3), (1, "Z", 3)]),
])
def test_fixed_sort(db, sort, expected):
    app.insert_batch(db, A, [row(3, "A", 3), row(1, "Z", 3), row(2, "A", 7)])
    assert app.list_records(db, A, sort, 3) == expected
    assert app.list_records(db, A, sort, 2) == expected[:2]


def test_duplicate_rolls_back_entire_batch(db):
    app.insert_batch(db, A, [row(1, "Original", 5)])
    app.insert_batch(db, B, [row(1, "Other", 10)])
    before = [("alice", 1, "Original", 5), ("bob", 1, "Other", 10)]
    assert snapshot(db) == before
    reject(lambda: app.insert_batch(db, A, [row(2), row(1, "Duplicate")]),
           "constraint_violation")
    assert snapshot(db) == before  # new connection, persistent state
    assert app.get_record(db, A, 2) is None
    assert app.insert_batch(db, A, [row(2)]) == 1  # recover with valid input


def test_duplicate_within_batch(db):
    reject(lambda: app.insert_batch(db, A, [row(4), row(4)]),
           "constraint_violation")
    assert snapshot(db) == []


def test_read_only_connection(db):
    before = snapshot(db)
    with closing(app._open_db(db, mode="ro")) as conn:
        with pytest.raises(sqlite3.OperationalError):
            conn.execute("INSERT INTO records VALUES (?, ?, ?, ?)", ("alice", 1, "X", 0))
    assert snapshot(db) == before


def test_missing_database_not_created(tmp_path):
    path = tmp_path / "missing.db"
    reject(lambda: app.get_record(path, A, 1), "database_unavailable")
    reject(lambda: app.insert_batch(path, A, [row()]), "database_unavailable")
    assert not path.exists()


def test_connection_modes_and_cleanup(db, monkeypatch):
    original = app._open_db
    opened = []

    def spy(path, *, mode):
        connection = original(path, mode=mode)
        opened.append((mode, connection))
        return connection

    monkeypatch.setattr(app, "_open_db", spy)
    app.insert_batch(db, A, [row()])
    assert app.get_record(db, A, 1) == (1, "Test", 0)
    assert app.find_label(db, A, "Test") == [(1, "Test", 0)]
    assert app.list_records(db, A, "id", 1) == [(1, "Test", 0)]
    reject(lambda: app.insert_batch(db, A, [row(2), row(1)]), "constraint_violation")
    assert [mode for mode, _ in opened] == ["rw", "ro", "ro", "ro", "rw"]
    for _, conn in opened:
        with pytest.raises(sqlite3.ProgrammingError):
            conn.execute("SELECT 1")
    assert snapshot(db) == [("alice", 1, "Test", 0)]


@pytest.mark.parametrize("error,code", [
    (sqlite3.OperationalError("synthetic-private-path"), "database_unavailable"),
    (sqlite3.ProgrammingError("synthetic-private-query"), "database_error"),
])
def test_safe_error_translation(db, monkeypatch, error, code):
    def fail(*args, **kwargs):
        raise error
    monkeypatch.setattr(app, "_open_db", fail)
    reject(lambda: app.get_record(db, A, 1), code)
    assert snapshot(db) == []


def test_database_constraint_independent_of_python_validation(db):
    with closing(sqlite3.connect(db, autocommit=False)) as conn:
        with pytest.raises(sqlite3.IntegrityError):
            with conn:
                conn.execute("INSERT INTO records VALUES (?, ?, ?, ?)",
                             ("alice", 1, "Valid name", -1))
    assert snapshot(db) == []
```

### 6.6 Run and interpret tests

Run these from your disposable workspace:

```text
python -m pytest --collect-only -q
python -m pytest -q
python -O expense_store.py
python -m pytest -q -k duplicate
```

Expect 71 collected tests and all to pass on the specified compatible environment. The `-O` run includes explicit rejection of a Boolean ID, demonstrating that this check does not depend on Python assertions; do not treat running pytest under optimization as a substitute for normal test execution. Assertions in tests are appropriate; runtime security checks must raise explicitly. Count and report actual collected, passed, failed and skipped cases; do not copy expected values into your evidence. Optional `python -m compileall -q expense_store.py test_expense_store.py` checks syntax only, not security. Run lint/type checks only using tools already approved in M08, and record results or mark unexecuted. Security scanner practice belongs to M17.07.

Test design: positive and negative partitions, boundary values, controlled errors and real database integration. `tmp_path` gives each test a unique directory; `monkeypatch` restores the original helper after each test. The fail-on-call guard does not mock the validator itself: an invalid request that reaches the connection will fail the test. `snapshot` reads actual persistent state using an independently written fixed query in a test-only trusted context. It is intentionally not an owner-scoped service operation. The state assertion must inspect more than the function's return code. There is no real identity provider or network in this suite; classify it as unit/interaction and local database integration evidence, not a deployed end-to-end security test.

The duplicate-key test has a deliberate sequence: seed ID 1, try ID 2 then ID 1, inspect a new connection, retry a valid new insert. The expected persistent state is calculated before the call. A test that only inserts a duplicate as the first operation cannot demonstrate rollback of earlier successful work in that batch. The second duplicate case shows empty initial state is restored even when the duplicate is within the same batch. The read-only test uses an ordinary synthetic insert through a read-only local connection to demonstrate that layer's behavior. It does not exercise an injection payload.

### 6.7 Controlled negative control and systematic debugging

First establish a green baseline. Save source and test copies or commit a local baseline. In a disposable source copy only, change the read-scope predicate in `list_records` for the `id` choice from `WHERE owner = ?` to `WHERE owner != ?`. This is a deliberately incorrect business predicate on synthetic rows, not an injection attack. Run `python -m pytest -q -k owner_scope`; expect failure because Alice's listing no longer contains only Alice's row. Record the failure at the intended assertion. Restore the source byte for byte, do not change the test, and rerun the complete suite. If a test unexpectedly passes, investigate the oracle and collection before trusting the test. Do not leave the incorrect implementation in any working service.

For debugging, follow the M09 method:

| Symptom | Hypothesis | Check and correction |
|---|---|---|
| `ProgrammingError` at bind | Wrong parameter count or mapping | In a synthetic reproduction, compare marker count and tuple structure; keep query static. |
| No exact match | Normalization or collation mismatch | Compare stored and requested literal code points using synthetic labels; define normalization policy rather than stripping punctuation. |
| Wrong owner's row | Missing/incorrect scope predicate or wrong principal | Trace trusted principal separately from caller data; inspect all fixed query variants; add regression. |
| First row remains after failed batch | Exception swallowed or wrong transaction mode | Check `autocommit`, scope placement and where error is caught; reopen and compare state. |
| `database_unavailable` | Missing file, read-only filesystem, lock or other operation failure | Verify trusted path, mode and local fixture; inspect sanitized internal exception in a synthetic reproduction. Do not automatically create a new DB or retry writes. |
| Test cannot prove cleanup | Mock replaced actual connection | Wrap a real connection with a spy as above; check use after close fails. |
| SQLite syntax error at `STRICT` | Unsupported engine version | Check `sqlite3.sqlite_version`; use compatible distribution. |

Never debug by printing real database contents, query parameters, connection URIs or credential-bearing configuration. Keep traceback records sanitized and access-controlled. Preserve the minimal failing input, expected output and actual result; fix one cause at a time. A correct exception type is not enough if persistent state changed incorrectly.

## 7. Engineering reasoning, resource costs and limitations

### 7.1 Quantitative reasoning (theoretical, not benchmarks)

Let `b` be batch size (max 10), `L` the maximum label code points (80), `N` the stored row count and `k` the output limit (20). `_batch` visits `b` records and scans at most `L` code points per label, giving O(bL) validation time and O(bL) additional storage as a conservative payload bound; the tuple list retains existing string objects rather than copying every label. With fixed constants this is bounded per call; parsing and original input allocation occurred earlier. Ten maximum-length labels require at most 10 × 80 × 4 = 3,200 UTF-8 payload bytes, excluding IDs, objects, record/DB overhead and driver buffers. Twenty returned maximum-length labels correspond to at most 6,400 UTF-8 payload bytes under the trusted validated schema assumption; this is not an upper bound on the entire process's memory or disk usage.

A composite key supports efficient owner+ID lookup; B-tree lookup is commonly logarithmic in table size under suitable indexing and plan choices. The exact-label and amount/label sorts may need to examine and sort many matching rows if no supporting index exists. A naïve full scan is O(N); a full comparison sort may be O(N log N). SQLite can use different execution strategies, including bounded sorts; these are reasoning models, not measured guarantees for this query. `LIMIT 20` alone does not cap scanned rows, lock duration or CPU. Use `EXPLAIN QUERY PLAN` on owned fixtures when diagnosing performance; indexes cost storage and write work, and plans may change. Formal algorithmic analysis belongs in Stage 2 and performance measurement in M21.

Parameter binding may enable statement reuse, but do not choose it on an unmeasured performance claim; its central purpose here is keeping data separate from instructions. Opening a connection per operation simplifies ownership, but incurs overhead and may not suit high-throughput systems. Keep transactions short; do not hold one open while waiting for unrelated network work. Connection pooling and distributed database design are later topics.

### 7.2 Defensive design trade-offs

| Decision | Benefit | Cost / boundary |
|---|---|---|
| Complete fixed query variants | Easy to audit allowed syntax | More variants as options grow; use reviewed query builders only when needed |
| Strict domain schema and no coercion | Predictable values and errors | Rejects some otherwise acceptable user formats; explicit adapter conversion if needed |
| Preserve valid punctuation | Correct user data and exact search | Must still encode data for later output contexts |
| One transaction per batch | Prevent partial commit in tested scenario | Longer lock hold than single insert; batch size bounded |
| Read-only connections for reads | Extra write restriction | Does not enforce row scope; still needs file access and authz |
| Small result and input limits | Bounded materialized records | Not complete CPU/memory/availability protection |
| Stable public errors | Less accidental data disclosure | Need internal protected diagnostics and incident workflow |
| Embedded DB | Simple offline/local lab | No server roles, single writer, filesystem security responsibilities |

### 7.3 Production boundary and real-world applications

A safe local repository is one component, not a production security certification. Real systems require verified identities, permission changes/revocation, trusted configuration, DB file and backup protection, encryption choices, migration review, concurrency and lock-handling tests, dependency maintenance, monitoring and incident handling. The lab does not verify crash durability, hostile filesystem changes, cross-process isolation, or complete resource limits. It does not implement idempotency: resending a successful batch can produce a uniqueness error rather than a repeatable success. An ambiguous failure after commit must be reconciled; never blindly retry. M18 handles operational behavior. Restrict database access for each role and review raw-query escape hatches even when using an ORM. ORM value binding helps, but raw SQL, unsafe expression construction, excessive privileges and missing authorization remain possible.

| Engineering discipline | Transfer |
|---|---|
| Software/backend engineering | Bind filter values; scope repository methods to authenticated tenants and roles. |
| Data engineering | Validate incoming batches, bind inserts, and define all-or-nothing versus explicit partial-processing semantics. |
| DevOps/SRE | Separate database runtime and migration identities, protect file/backup permissions, investigate lock failures without logging secrets. |
| ML/MLOps | Store model metadata and evaluation records through bounded, typed repository interfaces; do not accept arbitrary query strings from pipeline inputs. |
| Generative AI / RAG | Treat retrieved metadata and model-generated filter values as untrusted; allowlist query operations, enforce access to documents before returning them. |
| Agentic AI | Give an agent narrowly defined tools such as `get_record(id)` rather than unrestricted SQL; validate arguments and use independently verified caller scope. |
| AI infrastructure | Store cost/usage counters with tenant scope, bounded queries and clear transaction contracts; consider server-side policies and reconciliation at production scale. |

For AI tools in particular, schema-valid arguments may still request another tenant's data. A model is not an identity provider, and a natural-language instruction is not authorization. Restrict tool capabilities independently of the model. The same design principle was used for file IDs and subprocess actions in earlier lessons.

## 8. Independent practical exercises (no solutions)

Use separate disposable copies of the two learner files, Python 3.13, SQLite 3.37+ and pytest as in §6.1. Use only synthetic records and private temporary databases. All exercises require a written contract, explicit threat assumptions, independent expected values, normal/boundary/invalid/failure tests, sanitized error codes, and connection cleanup. Use `python -m pytest --collect-only -q` and `python -m pytest -q` for each. Record a focused failing test before correcting a defect, and rerun the suite without changing its oracle. Optional already-approved lint/type checks may be used; no dependency downloads or live systems are required. Review output and close/delete only your own disposable resources when finished. These exercises are learner tasks, not additional project-tree entries.

### Exercise A — Bounded ID selection (intermediate)

**Purpose:** distinguish query structure from bound lists and design a no-effect rejection. **Prerequisites:** §§3–4, guided lab and M09. **Task:** implement `get_many(path, principal, ids)` in a copy of the lab. Accept an exact list of 1–5 distinct integer IDs from the existing range, reject duplicates explicitly and return matching permitted rows ordered by ID. Missing IDs are omitted; empty input rejected. Values are not interpolated. Use only the trusted owner and markers generated from the validated count. No more than five returned rows.

Example: Alice owns IDs 1 and 3, Bob owns 2. Alice requests `[3,2,1]`; output contains only Alice's 1 and 3, ordered. Decide stable error codes before coding. Decompose into validation, marker selection, execution and result handling. **Hints:** (1) count is a structural parameter controlled by your code; (2) every ID and the owner still need a value slot; (3) an empty list is a separate case, not an excuse to remove a filter. **Test requirements:** counts 0/1/5/6, duplicate, bool, wrong type, missing and other-owner IDs; invalid requests must not invoke `_open_db`; test actual persistent state unchanged and closed connection on successful read. If a test fails, minimize IDs and inspect count/order. **Acceptance:** independently justify all expected rows, prove owner scope and no string interpolation of values, demonstrate a failure if owner scope is accidentally omitted in a disposable mutation. Deliver implementation diff, test plan, run output and residual risks. Explain why max five values is a lab policy rather than SQL injection protection by itself.

### Exercise B — Authorized amount update (intermediate)

**Purpose:** apply authorization to writes, affected-row contracts and rollback. **Prerequisites:** §§4–5 and lab. Implement `change_amount(path, principal, record_id, amount)` allowing only writers to change an existing own record. Return `True` if an owned row matched, `False` for missing or outside scope; define success as matching a row, even if amount is unchanged. Reuse validation, bind every value including owner, preserve label, do not create new records. Reject unauthorized requests before connection. Example: Alice ID 1 amount 100, Bob ID 1 amount 700; Alice changes ID 1 to 0, Bob remains 700.

**Hints:** (1) write one fixed scoped UPDATE; (2) investigate the cursor's affected-row information and its documented semantics; (3) don't make an unscoped existence query. **Tests:** both owners, missing ID, zero/max, invalid amount, reader denied, same value, controlled DB failure and preserved state. Inspect all rows with a fresh test connection. Introduce a controlled exception after the update but before the transaction exits using a test-only wrapper; show rollback and closure. Avoid swallowing the exception inside the transaction. **Acceptance:** actual local update and rollback evidence, independent expected state, no existence leak via return contract for missing vs outside scope. Deliver safe error contract and trade-off note on distinguishing “matched” from “changed.”

### Exercise C — Two-operation atomic batch (advanced within scope)

**Purpose:** reason about transaction boundaries across related writes. **Prerequisites:** M14 transactions and §5. Implement an operation that inserts one record and one separate synthetic audit record (only owner, record ID and fixed event code; no raw label). Use a fresh trusted schema with a unique key on the audit row. Design a transaction so both inserts commit or neither does. No nested independent transaction helpers for the two writes. No request-selected event code or path. Limit to one pair per call. Example: first valid pair yields one record and one event; a preexisting conflicting audit key makes the new record insertion roll back. Seed the conflicting state deliberately only in a disposable test fixture, and describe why it is inconsistent with the normal service contract.

**Hints:** (1) decide which layer owns the connection; (2) use a constraint to produce a real second-statement failure; (3) inspect both tables using a new connection. **Tests:** success, unauthorized, malformed input, duplicate record, conflicting audit key after record insert, subsequent valid pair; verify both tables before/after and closure. Do not use a mocked transaction as sole evidence. **Acceptance:** persistent state unchanged on each rejected batch, real success persists both rows, no orphaned row in the exercised workflow, explain how preexisting inconsistent fixture differs from newly created effects. State that durable audit trails and cross-service atomicity need additional architecture. Deliver schema, implementation, test evidence and one short architecture decision on transaction ownership.

### Exercise D — Independent security review of a query adapter (advanced within scope)

**Purpose:** identify missing controls in AI-generated or human-written code without executing unsafe SQL. **Prerequisites:** complete guided lab and A/B. Design a paper interface for a report service accepting a filter value, sort direction, limit and user scope. Review these hypothetical design decisions: user-provided column name is inserted into SQL; values are parameterized; identity comes from a request field; exception caught inside transaction; entire DB path logged on failure; read method uses a writable connection. Do not write or execute an unsafe adapter. Identify at least six risks and map each to a control and a test. Independently implement a safe variant with two fixed sort directions, exact-label equality, max 5 returned rows and trusted principal; reject any unsupported operation before connection.

**Hints:** only consult §4 after attempting your own threat register. **Tests:** each allowed sort, ties, wrong role, other-owner label, punctuation, invalid options/limit, simulated DB failure, connection closure; include a negative-control mutation in a disposable copy of one authorization check (not injection). **Acceptance:** defend why the final SQL grammar is entirely developer controlled, why parameterization cannot authenticate a caller, and how each test detects a plausible defect. Submit reviewed diff, test report, assumptions, remaining risks and safe diagnostic policy. Do not submit AI output without independent explanation.

## 9. Knowledge assessment and mastery

Answer without consulting the implementation first. Then verify against the concepts and your own tests. These questions are not the module-wide practice bank.

1. Draw the data path from an untrusted JSON field to SQLite and mark the sensitive boundary.
2. Why can a legitimate apostrophe reveal a design problem in string-built SQL? Why is removing it the wrong fix?
3. Explain binding in terms of SQL grammar and value slots. Does prepared-statement caching establish security?
4. Write the positional parameter container for exactly one numeric ID. Why is `(id)` not equivalent to `(id,)`?
5. Explain the purpose of a dictionary in named binding. Should the key include `:`?
6. Why does `SELECT ? FROM records` not dynamically select a column?
7. Explain the difference between exact equality and `LIKE` when the bound label contains `%`.
8. Why validate a Boolean amount separately from an integer amount?
9. Explain why application validation and database constraints are not interchangeable.
10. Why must the owner come from verified identity rather than the request? Does a principal enum implement authentication?
11. Compare a read-only DB connection, a row-scoped predicate and OS permissions.
12. For a batch with two valid records where the second conflicts, draw the transaction state and expected persistent result.
13. Why must exception translation occur outside the transaction context?
14. Does `with conn:` close the connection? What does `closing` add?
15. Compare `autocommit=False`, `True` and legacy control at a conceptual level.
16. Why is a lock timeout not an operation deadline? Why does LIMIT not bound every query cost?
17. Explain how you prove that a rejected request never opens a connection and why that is stronger than testing only an exception.
18. Why must rollback be checked using a new connection rather than trusting an error code?
19. What can a passing local read-only test not establish about real production permissions?
20. For a model-generated SQL tool request, design a capability-limited alternative and identify residual risks.

### 9.1 Independent AI-assisted coding verification

Attempt the exercise and write the contract first. If using AI afterward, review every statement's provenance and parameter positions, all owner predicates, every transaction exit, failure mapping and cleanup. Search the diff for newly introduced string-built SQL, broad exception suppression, unbounded fetches, implicit schema changes and direct user-controlled paths. Compare expected results independently; do not let AI generate both the implementation and unquestioned oracle. Verify test collection did not shrink and no negative cases were deleted, xfailed or mocked away. Review changes to fixture setup: a suite with all database calls mocked may never exercise SQLite constraints or actual rollback.

Reproduce a small failure without AI, explain why it occurred, correct the actual cause, rerun the original unchanged test and full suite. Ask a reviewer to provide an unseen synthetic label, role or batch failure; implement the expected behavior independently and explain the trade-off. Do not send database contents or credentials to AI. A source-scanner result, coverage number or AI assurance is not a substitute for real state-based evidence.

### 9.2 Lesson mastery gate

| Evidence | Required demonstration |
|---|---|
| Conceptual | Explain injection, binding, identifiers, authorization, transaction vs connection scope and remaining risks in your own words. |
| Implementation | Recreate a scoped parameterized lookup and atomic batch without copying the guided code. |
| Testing | Show literal punctuation round-trip, invalid-input no-call guard, cross-owner isolation, real rollback on later failure, closure and read-only refusal. |
| Debugging | Show one focused failure, diagnosis, unchanged test oracle, restored green suite. |
| Independent work | Complete A–D or equivalent reviewer-approved variations, including at least one unseen requirement without AI. |
| Reproducibility | Record environment, Python/SQLite/pytest versions, exact commands, actual counts, failures/skips, synthetic fixture and source revision/diff. |
| Security reasoning | Explain trusted identity/path assumptions, parser limits, least privilege, error leakage and what local evidence cannot prove. |

All critical security requirements must be satisfied; a percentage score cannot compensate for a missing owner predicate or unverified rollback. If a tool is unavailable, a test was skipped or the learner cannot explain a mechanism, mark the corresponding item blocked or needs rework, not passed. Suggested evidence note: contract/risk → test case → expected result → observed result → code revision → residual risk → next corrective action. The lesson mastery gate does not replace the module completion gate. Record your own learning outcome; reading this file is not proof of competence.

## 10. Curriculum connections and next step

M06 owns general exception and resource management; M07 owns parsing; M14 owns database API and transaction fundamentals; M09 owns systematic testing. M17.01/.08/.10 established validation, threat modelling and budgets; M17.02/.03/.04 established safe deserialization, files and process boundaries. This lesson transfers the same capability-based design to database queries. M17.05 next introduces secrets, tokens and cryptographic fundamentals, followed by secure configuration, safe HTTP clients and supply-chain defenses. M18 later addresses operational retry and recovery, logging, idempotency and safe writes; M20 later develops test architecture, mutation and property testing. Do not prematurely expand this local lab into enterprise IAM, database administration, distributed transactions or full AI-agent infrastructure.

For the module project `../Projects/01-secure-file-and-command-validation-lab.md`, reuse the principle of allowing business operations rather than interpreter instructions, and the evidence pattern of proving no protected effect on rejection. Stage-level projects such as the risk-review engine, validation library and production Python application should reuse scoped repository interfaces when a database is relevant. No change to their original specifications is implied.

**Next scheduled lesson:** `../SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md`. Revise any unmet prerequisites and record mastery before advancing.
