# Untrusted Input and Injection Risks

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C05-Software Quality, Security and Production Engineering  
> **Module:** 17-Secure-Python-Coding  
> **Subcategory:** SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation  
> **Lesson:** 17.01 · module design position 01/18 · category design position 17/69 (prompt inventory)  
> **Baseline:** Python 3.13 · standard library and pytest for verification  
> **Suggested effort:** 3–4 hours, excluding prerequisite remediation (planning estimate)

## 1. Purpose, learning outcomes and prerequisites

A program may be mathematically correct yet unsafe when its inputs cross a boundary. This lesson establishes the first defensive design habit of Module 17: **define what data is allowed, establish who may act, and ensure data cannot become instructions at a sensitive operation.** It builds on ordinary validation and test design rather than repeating them. It prepares you to design the threat model in lesson 17.08 and resource budgets in 17.10, then to protect file, command, database and network boundaries in later lessons.

By the end you should independently be able to:

- Identify input sources, trust boundaries, assets and sensitive sinks in a small Python program.
- Specify structural, type, length, format, range and business-rule validation; choose a normalization policy deliberately.
- Explain injection in terms of the receiving interpreter, not a list of suspicious characters.
- Distinguish validation, authorization, parameterization, context-specific output encoding and sanitization.
- Implement an allowlisted operation interface, explicit rejection, safe local SQL value binding and HTML text rendering.
- Test allowed data, rejected data, unauthorized requests, literal punctuation and absence of side effects.
- Review AI-generated code and defend a changed requirement without AI assistance.

**Prerequisite checkpoint**

| Curriculum dependency | Required capability | Quick diagnostic |
|---|---|---|
| M06 exceptions, boundary validation | Explicitly raise and catch expected exceptions | Write a function rejecting a negative quantity; explain why `assert` is unsuitable. |
| M07 structured data and CLI | Understand JSON objects, strings, file and CLI input | Identify how a CLI argument becomes a Python string. |
| M09 testing and debugging | AAA, parametrization, exception contracts, test doubles | Write a positive and negative test with independently determined outputs. |
| M14 SQLite preview | Connection, query, row, placeholder | Explain the difference between a query string and its parameter tuple. |
| M02/M05/M11/M15/M16 (as needed) | Types, regex basics, runtime validation, Unicode, layer boundaries | Explain why a type annotation does not enforce a runtime security policy. |

If any diagnostic fails, revise the relevant prerequisite before doing the lab. SQLite and Unicode concepts are introduced briefly here; their full mechanics belong to their existing lessons. The supplied lab does not require a server, GPU, external API or real credentials.

**Study sequence:** concepts → predict examples → guided lab → execute and inspect tests → independent changes → knowledge assessment → evidence and mastery.

## 2. The security mental model

Imagine a reception desk that receives a form. A well-formed form is not proof the visitor can enter a restricted room. A visitor's handwritten note is not an instruction to the guard. Software needs analogous distinctions.

| Term | Meaning in this lesson | Example |
|---|---|---|
| Asset | Something whose confidentiality, integrity or availability matters | Local report records, application availability |
| Threat | A possible harmful event or action | An unauthorized read of a report |
| Vulnerability | A weakness enabling harm | Combining user text with executable query syntax |
| Risk | Potential harm considered with likelihood and context | Disclosure of reports to another account |
| Trust boundary | Point where data or authority crosses between domains with different trust assumptions | Caller to report service; application to database |
| Untrusted input | Data whose contents or authority have not been established for this use | JSON received from a client |
| Trusted input | Input relied on for a defined purpose based on explicit evidence and assumptions | A server-owned operation map controlled by reviewed deployment code |
| Source | Where a value enters the program | CLI, JSON parser, model response |
| Sink | Operation consuming data with a consequential interpretation or effect | SQL engine, subprocess, file open, browser rendering |
| Control | A safeguard with defined behavior | Exact allowlist, parameter binding, authorization |
| Residual risk | What may still go wrong after applying a control | Excessive queries, defective access policy |

Trust is contextual, not a permanent property of a string or a user. Data can be well authenticated yet malformed, valid but unauthorized, or permitted for one operation and unsafe in another. Internal services and databases can carry data supplied earlier by external users. A local program can read attacker-influenced files even with no network server. A value that has passed a name validator is still untrusted as SQL grammar or HTML markup.

### 2.1 Where untrusted input originates

| Source | Typical trust mistake | Defensive decision |
|---|---|---|
| CLI arguments, stdin, GUI or HTTP request | Believing client-side checks cannot be bypassed | Validate at the receiving application boundary |
| CSV, JSON, uploaded documents, archived data | Trusting file extension or successful parsing | Validate format, schema, size and permitted operation |
| Environment and configuration | Assuming all environment values came from an administrator | Validate settings; establish source and permissions separately |
| Database rows, queues, caches, other APIs | Assuming previously stored or internal data is always safe | Validate at new use boundaries; apply the new sink's protection |
| Model output and retrieved documents | Treating fluent text or structured tool arguments as authority | Validate schema; enforce tool and resource permissions outside the model |

A boundary need not be a network connection. A Python string entering an SQL parser crosses an interpretation boundary: the database has its own grammar. An authenticated service calling a more privileged service also crosses an authority boundary.

### 2.2 Draw the input-to-sink flow

Consider a local report CLI (the guided lab implements its service layer and a fixed-data demo, not an interactive CLI):

```text
Untrusted CLI arguments / parsed JSON / model tool arguments
                  |
      [B1: input boundary]
                  v
   Decode under a size budget -> validate -> normalize as specified
                  |                     |
                  |               reject invalid input
                  v
      [B2: authority boundary]
   Authenticated identity from trusted adapter -> authorization check
                  |                     |
                  |               reject forbidden action
                  v
     Choose server-owned operation (never arbitrary command text)
                  |
      [B3: interpreter / data boundary]
     Fixed SQL + bound values -> local database -> result
                  |
      [B4: output interpretation boundary]
     HTML text encoding, if rendering HTML -> output consumer
```

Authentication may run before parsing or validation in a real adapter. What matters is that every required check occurs before the protected effect. No path to the database or command executor should bypass the service's authorization and validation. Each boundary has its own control. Think of these as layers, not one universal filter.

## 3. Specify validation before writing code

Validation evaluates an input against a contract. Parsing turns a representation into a value; parsing successfully is not the same as accepting it. JSON `true` parses successfully but may violate a quantity contract.

### 3.1 Syntactic and semantic checks

| Check | Question | Example |
|---|---|---|
| Structural | Is the container the expected shape? | Object with exact required keys; reject unexpected keys |
| Type | Is the value the expected runtime type? | Exact integer, not string, float or boolean |
| Length | Is its size within policy? | Name 1–64 Unicode code points; raw request byte limit separately |
| Format / syntax | Does it follow the permitted grammar? | Report ID is uppercase ASCII letters and digits |
| Range | Is its numerical value within bounds? | `1 <= limit <= 5` |
| Semantic | Does it make sense for the chosen operation and domain? | Summary requires a limit; count does not accept one |
| Authorization (distinct control) | May this principal do this operation on this resource? | Reader may count; only analyst may see summary |

Structural, type and format checks commonly form syntactic validation; domain relationships and permissible business values form semantic validation. Range checks can be either depending on the contract. A date may be syntactically correct but a start date after an end date violates a semantic rule. Existence checks may need a database lookup; do not leak sensitive resource existence through errors to unauthorized callers.

### 3.2 Strict allowlists versus denylists

An **allowlist** defines what the application intentionally accepts. A **denylist** defines known disallowed patterns but may leave all other possibilities open. Use an exact finite set for operation names, enum values, and controlled resource identifiers. Unknown actions fail closed. For open-ended text, specify length, meaningful Unicode policy and other domain constraints rather than arbitrarily removing punctuation.

```python
# Illustrative Python fragment: operation is already a built-in string.
allowed = {"summary", "count"}
if operation not in allowed:
    raise ValueError("unsupported operation")
```

The type check must precede membership if the input might be a list or dictionary, because such objects are unhashable in a set lookup. The integrated lab performs that check. A `replace` filter that deletes apostrophes changes valid values such as `O'Neil` but does not establish that a string is safe at every sink. A denylist may be useful as an additional detection signal or to exclude a specific forbidden class (e.g. control characters in a one-line display label); it is not a general injection defense. Reject unknown operation names rather than attempting to repair them.

### 3.3 Python-specific pitfalls

- `bool` is a subclass of `int`; `isinstance(True, int)` is true. For JSON-style exact integer fields, `type(value) is int` deliberately rejects booleans and subclasses. For APIs that accept subclasses, document the different contract.
- `int("5")` yields `5`; conversion is not evidence that the original type was valid. Convert text from a CLI only under an explicit grammar and conversion policy. Do not silently coerce JSON strings to integers if the contract forbids them.
- Type annotations aid tools and readers but do not enforce arbitrary runtime input validity.
- `if not value` merges distinct states such as `None`, `0`, `False`, `""` and empty containers. Check the intended condition explicitly.
- `assert` may be removed when Python is run with `-O`. Raise an explicit exception for invalid external input or forbidden access. Test assertions are appropriate for verifying behavior in the normal test runtime.
- A regex substring match is not necessarily a full format check. Prefer a simple bounded grammar and `re.fullmatch` for narrow identifiers; constrain length before matching.

```python
import re


def valid_report_id(value: object) -> bool:
    return (
        type(value) is str
        and 1 <= len(value) <= 12
        and re.fullmatch(r"[A-Z0-9]+", value) is not None
    )


if __name__ == "__main__":
    for candidate in ("R17", "r17", "R 17", "R17\n", True):
        print(valid_report_id(candidate))
```

Expected output: `True`, followed by four `False` values on separate lines. Short-circuiting prevents length or regex operations on a boolean. This identifier policy is specific to fictional report IDs, not human names. For names and multilingual text, an ASCII-only policy would exclude legitimate users.

### 3.4 Normalization: preserve meaning

Normalization chooses a canonical representation for values that the application intends to treat as equivalent. Unicode NFC can compose canonically equivalent sequences, so `"Cafe\u0301"` and `"Café"` may be represented consistently. NFC is not a security filter, does not eliminate all visually similar characters, and does not make text safe for SQL, HTML or commands. Compatibility normalization (NFKC), case-folding and trimming change different equivalences; do not apply them globally. Tokens, signatures and opaque identifiers may require exact bytes, with no normalization.

A practical sequence for one decoded field:

1. Check type and raw length before potentially costly transformations.
2. Normalize only as required by the domain contract.
3. Validate canonical length, allowed structure and semantics; use the canonical value consistently for lookup and equality.
4. Preserve legitimate data, then protect it independently for the next sink.

A Python `str` length counts Unicode code points, not UTF-8 bytes or visual graphemes. For example, `é` in NFC has one code point but occupies two UTF-8 bytes. Enforce transport bytes before reading/decoding the entire request (lesson 17.10). Decode strictly when the contract requires UTF-8; avoid repeated decoding or silent replacement of invalid bytes. For raw JSON, duplicate keys and parser depth need explicit policies; a dictionary validator cannot recover duplicates already discarded during decoding. The lab starts with a decoded, ordinary built-in dictionary, not arbitrary Python objects or raw transport data.

## 4. How injection works

Injection happens when a receiving component interprets untrusted data as part of its instruction language. It is an architectural error in data flow, not an inherent property of an apostrophe, semicolon or angle bracket. Think about the grammar of the next component. A single Python string can be harmless as a name and dangerous if inserted as executable syntax.

```text
Unsafe pattern:  application builds instruction text from input
                -> interpreter parses combined text as grammar

Preferred:      application supplies fixed instruction structure
                + separately bound data or typed arguments
                -> receiver handles data in intended context
```

### 4.1 SQL injection awareness

SQL is a language for querying and changing database state. If user text is interpolated into a statement, data may alter its meaning. Even an ordinary apostrophe in a customer name can break a manually assembled string. Do not execute an unsafe query to demonstrate this. Use a fixed statement and bind values instead:

```python
# Fragment: conn is an existing SQLite connection; name is a validated str.
rows = conn.execute(
    "SELECT amount FROM reports WHERE name = ?",
    (name,),
).fetchall()
```

The `?` denotes a value placeholder; `(name,)` is a one-element tuple. SQLite prepares SQL syntax and binds the value using its database API. The text of the name is not parsed as SQL grammar at that placeholder. Placeholders are not arbitrary table names, column names or SQL keywords. Choose dynamic query structures from fixed reviewed alternatives. Parameterization is not row-level authorization, does not bound every expensive query and cannot repair SQL constructed unsafely elsewhere. See 17.09 for the full database lifecycle.

### 4.2 Command injection awareness

Shells interpret syntax for executing programs and connecting their inputs/outputs. Avoid creating shell instruction strings from external data. Prefer ordinary Python operations; for example, to count the entries of an already validated list use `len(records)`. If a child process is necessary, choose a fixed trusted executable and allowed argument structure with a non-shell interface. The target executable can still interpret options or input as instructions. On Windows, batch files can involve shell parsing even without an explicit shell request. Restrict arguments, environment, permissions and runtime; do not treat `shell=False` as a complete security guarantee. The full bounded subprocess demonstration belongs to 17.04; no external command is launched in this lesson's program.

### 4.3 Path-related risks

A filename may actually encode a path to another resource. Unrestricted path selection can cause the application to open data outside its intended directory, even when there is no SQL or shell interpreter. Path traversal is a related boundary violation rather than necessarily code execution. Prefer an opaque report ID mapped to an application-owned file location. Never treat a syntactically valid path as proof the caller can access it. Platform differences, symlinks and check-then-use races matter; path resolution alone cannot guarantee safe access in a hostile directory. Lesson 17.03 owns the detailed implementation.

### 4.4 HTML and context-sensitive encoding

If a web report must display `A < B & C`, raw angle brackets and ampersands can be interpreted as markup syntax. Python's `html.escape` converts special HTML characters to entity references. For ordinary HTML text content inside a fixed element, the browser displays the intended literal text. In the lab we encode only the dynamic name, not the fixed `<p>` markup.

Different interpreters use different grammars. HTML text escaping does not protect SQL, a shell, JavaScript, CSS or arbitrary URL destinations. Even within HTML, attribute, URL and script contexts have different constraints. Use a framework's context-aware escaping for real templates; do not insert untrusted strings into executable contexts. If a product must allow rich HTML, sanitization by a reviewed HTML sanitizer is a separate, specialized policy. Do not use regular expressions as an HTML sanitizer.

### 4.5 Choose the right control

| Control | Responsibility | Does not establish |
|---|---|---|
| Validation | Reject inputs outside the field/domain contract | Safe interpretation in every sink |
| Normalization | Canonicalize according to explicit domain equivalence | Identity proof or protection from injection |
| Authentication | Establish a principal's identity via trusted mechanism | Permission for every action |
| Authorization | Permit a principal's action on a particular resource | Valid input syntax or safe SQL grammar |
| Parameterization | Keep fixed instruction grammar separate from bound values | Business validity or permission |
| Output encoding / escaping | Represent data correctly in a specific output grammar | Safety in other grammars or contexts |
| Sanitization | Remove/transform content using a policy for a defined context | Universal safety or correct preservation of data |
| Least privilege and isolation | Limit what a compromised or defective component can do | Absence of vulnerabilities |

A design with all these layers can still have implementation flaws. Security depends on the threat model, tested behavior and remaining exposure. Prefer APIs that avoid interpreting text as code, rather than maintaining a universal `sanitize_input()` function.

## 5. Guided exercise — secure local report boundary

**Difficulty:** foundational to intermediate. **Purpose:** implement a small pure validator, a service authorization gate, safe SQLite value binding and HTML text rendering; demonstrate actual positive and negative behavior. **Prerequisites:** section 1. **Tools:** Python 3.13 standard library (`sqlite3`, `unicodedata`, `html`, `contextlib`, `dataclasses`, `collections.abc`), pytest for tests, and a local terminal. No paid services, network requests, real data, files outside your workspace, subprocess creation by the application or unsafe payload execution.

### 5.1 Requirements and design decisions

The service accepts a decoded dictionary. The caller supplies an independently established role, not a role read from that dictionary. For this lab, the trusted caller is the fixture or local demo; it does **not** implement real authentication. All three rows are synthetic and in one shared dataset; real multi-tenant service authorization must include the tenant/resource predicate. A viewer role called `reader` may count; `analyst` may count or view a summary. All other roles are forbidden. A count returns the number of exact name matches; a summary returns up to the requested number of amounts ordered by fixed row ID.

| Field | Policy |
|---|---|
| `operation` | Exact built-in string; only `count` or `summary`; case sensitive |
| `name` | Exact built-in string; raw and normalized length 1–64 code points; NFC; nonblank; no Unicode category beginning `C` (control, format, surrogate, private-use, unassigned) or line/paragraph separators (`Zl`, `Zp`); no automatic trimming |
| `limit` | Required only for summary; exact integer 1–5; forbidden for count |
| Object | Exact built-in dict; exact string keys and expected fields; no caller-supplied role |
| Role | Trusted adapter value; exact string; `reader`/`analyst` policy enforced before lookup |
| Invalid input | `InputError` with fixed non-sensitive code; no lookup |
| Forbidden action | `AccessDenied` with fixed code; no lookup |
| Valid input | Return count integer or list of integer amounts, including empty list or zero for no match |

The restrictive name policy is for a fictional report label, not a universal human-name validator. It permits punctuation and ordinary spaces, and deliberately disallows some otherwise legitimate multilingual format characters for this narrow one-line lab. Real product requirements may differ. Store fixture names in the same NFC form used for querying. Do not echo arbitrary raw input in errors. The input object is not modified. The lab is read-only after fixture creation, and closes its in-memory database after use. No unbounded workload is needed: three fixture records, at most five summary rows and short synthetic test strings.

**Synthetic fixture and independent oracle**

| ID | Name | Amount |
|---:|---|---:|
| 1 | O'Neil & Co. | 12 |
| 2 | O'Neil & Co. | 7 |
| 3 | Café | 4 |

| Request | Role | Expected result |
|---|---|---|
| count, O'Neil & Co. | reader | `2` |
| summary, O'Neil & Co., 1 | analyst | `[12]` |
| summary, O'Neil & Co., 5 | analyst | `[12, 7]` |
| count, Cafe + combining acute | reader | `1` |
| count, Unknown | reader | `0` |
| summary, O'Neil & Co., 1 | reader | `AccessDenied("forbidden")`, no lookup |
| summary, O'Neil & Co., True | analyst | `InputError("invalid_limit")`, no lookup |

Before reading the code, derive every expected value from the table, not from the implementation. Draw B1–B4 and mark which layer owns each check. A pure validator is separated from the repository; this makes it possible to verify rejection without connecting to a database.

### 5.2 Environment and temporary working files

Use the already reviewed isolated environment from Module 08, or create one with `python -m venv .venv` in a new disposable practice folder outside the curriculum tree. Activate using `source .venv/bin/activate` on POSIX shells or `.venv\Scripts\Activate.ps1` on PowerShell if permitted. Alternatively invoke its interpreter directly (`.venv/bin/python` or `.venv\Scripts\python.exe`). Do not alter system-wide execution policies or install unreviewed packages. If pytest is missing, install an approved pinned version via your existing M08 package policy (the lab verification environment uses pytest 9.0.2); otherwise record the installed version. The program needs only standard-library modules. SQLite may be absent in a custom Python build; check before continuing.

```bash
python --version
python -m pip --version
python -m pytest --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
```

Create two temporary practice files in that folder; these are learner-created working files, not additions to the curriculum tree:

```text
boundary-practice/
├── boundary_lab.py
└── test_boundary_lab.py
```

Save the earlier `valid_report_id` example as a separate temporary scratch script if you want to run it. Do not put it in the lab source unless you add a separate contract.

### 5.3 Implementation — `boundary_lab.py`

```python
import html
import sqlite3
import unicodedata
from collections.abc import Callable
from contextlib import closing
from dataclasses import dataclass


class InputError(ValueError):
    """The supplied request violates the input contract."""


class AccessDenied(PermissionError):
    """The trusted caller lacks the requested permission."""


@dataclass(frozen=True)
class ReportRequest:
    operation: str
    name: str
    limit: int | None = None


Result = int | list[int]
Lookup = Callable[[ReportRequest], Result]
ALLOWED = frozenset({"count", "summary"})


def validate(raw: object) -> ReportRequest:
    if type(raw) is not dict or len(raw) > 3:
        raise InputError("invalid_shape")
    if any(type(key) is not str for key in raw):
        raise InputError("invalid_shape")

    operation = raw.get("operation")
    if type(operation) is not str or not 1 <= len(operation) <= 7:
        raise InputError("unsupported_operation")
    if operation not in ALLOWED:
        raise InputError("unsupported_operation")

    expected = {"operation", "name"}
    if operation == "summary":
        expected.add("limit")
    if raw.keys() != expected:
        raise InputError("invalid_shape")

    name = raw["name"]
    if type(name) is not str or not 1 <= len(name) <= 64:
        raise InputError("invalid_name")
    name = unicodedata.normalize("NFC", name)
    if not 1 <= len(name) <= 64 or not name.strip():
        raise InputError("invalid_name")
    for ch in name:
        category = unicodedata.category(ch)
        if category.startswith("C") or category in {"Zl", "Zp"}:
            raise InputError("invalid_name")

    limit = raw.get("limit")
    if operation == "summary":
        if type(limit) is not int or not 1 <= limit <= 5:
            raise InputError("invalid_limit")
    return ReportRequest(operation, name, limit)


def authorize(role: object, operation: str) -> None:
    # Role comes from a trusted adapter; not from raw request data.
    if type(role) is not str or len(role) > 7:
        raise AccessDenied("forbidden")
    if role == "analyst" and operation in ALLOWED:
        return
    if role == "reader" and operation == "count":
        return
    raise AccessDenied("forbidden")


def handle(raw: object, role: object, lookup: Lookup) -> Result:
    request = validate(raw)
    authorize(role, request.operation)
    return lookup(request)


def query(conn: sqlite3.Connection, request: ReportRequest) -> Result:
    # Internal adapter: call through handle with a validated request.
    if request.operation == "count":
        row = conn.execute(
            "SELECT COUNT(*) FROM reports WHERE name = ?",
            (request.name,),
        ).fetchone()
        return row[0]
    if request.operation == "summary":
        rows = conn.execute(
            "SELECT amount FROM reports WHERE name = ? ORDER BY id LIMIT ?",
            (request.name, request.limit),
        ).fetchall()
        return [row[0] for row in rows]
    raise InputError("unsupported_operation")


def render_name(name: str) -> str:
    # Only an HTML text node inside fixed markup; not script or URL context.
    return f"<p>{html.escape(name, quote=True)}</p>"


def seed(conn: sqlite3.Connection) -> None:
    # Trusted fixture setup; only synthetic records.
    with conn:
        conn.execute(
            "CREATE TABLE reports (id INTEGER PRIMARY KEY, "
            "name TEXT NOT NULL, amount INTEGER NOT NULL)"
        )
        conn.executemany(
            "INSERT INTO reports (id, name, amount) VALUES (?, ?, ?)",
            [(1, "O'Neil & Co.", 12), (2, "O'Neil & Co.", 7),
             (3, "Café", 4)],
        )


def main() -> None:
    with closing(sqlite3.connect(":memory:")) as conn:
        seed(conn)
        lookup = lambda request: query(conn, request)
        raw = {"operation": "count", "name": "O'Neil & Co."}
        print(handle(raw, "reader", lookup))
        print(render_name(raw["name"]))
        try:
            handle({"operation": "summary", "name": "Café", "limit": 1},
                   "reader", lookup)
        except AccessDenied as exc:
            print(f"Rejected: {exc}")


if __name__ == "__main__":
    main()
```

Run `python boundary_lab.py`. Expected output (the last line is an intentionally handled demonstration of rejection, not a CLI exit-code contract):

```text
2
<p>O&#x27;Neil &amp; Co.</p>
Rejected: forbidden
```

### 5.4 Execution walkthrough and control rationale

1. The initial dictionary is bounded to at most three keys; arbitrary objects and non-string keys are rejected. Check types before length, membership, normalization or arithmetic.
2. Operation names are short and exact. `frozenset` prevents accidental mutation of the permitted set, but is not a security sandbox. Exact keys prevent unexpected role fields and operation-specific ambiguity.
3. NFC creates a local canonical name, then explicit length and character-class policy are checked. The original dictionary is unchanged. No punctuation is removed to make it “safe.”
4. `ReportRequest` is a frozen dataclass: it discourages accidental field reassignment; it is not an authentication token or unforgeable proof of validation. Its constructor is public. Only the service `handle` is the intended request entry point. Do not expose the internal query adapter directly to untrusted callers.
5. Authorization checks the trusted role before invoking the callable. A supplied `role` field cannot grant access. If the upstream caller incorrectly treats untrusted role text as authenticated context, the lab's assumption is violated.
6. A bound query uses a fixed grammar. The SQLite count returns one row even for no matches; summary is deterministically ordered by `id`. Each call is read-only after seed setup. The fixture uses the connection context to commit/roll back setup and `closing` to close the connection itself.
7. `render_name` demonstrates HTML text encoding independently. It neither validates the name nor grants permission; callers must authorize any sensitive value before rendering. The fixed demo is not a web service.

The injected callable is a testable dependency, not a remotely selectable plugin. The database itself is not a permission-enforcing multi-tenant system here. If `lookup` can be replaced by an untrusted caller or another public route bypasses `handle`, these guarantees do not hold.

**Cost reasoning:** with a fixed-size decoded mapping, validation does work proportional to name length `n` for scanning and normalization (actual normalization cost depends on Unicode data and implementation). The original and canonical text can coexist, requiring additional storage related to their sizes; raw length is limited to 64. Summary result materialization is capped at 5 rows, but SQLite may still scan a larger table and count may scan many rows; `LIMIT` is not a CPU or deadline bound. No timing or memory benchmark is claimed. Protect decoding, database workload and concurrent request budgets separately in later lessons.

### 5.5 Verification — `test_boundary_lab.py`

Use AAA from M09. Each invalid case has a known error code and a no-call assertion; a real database integration test proves literal data is preserved. A mock alone cannot prove parameter binding works. The fixture closes the isolated connection regardless of the test outcome.

```python
import sqlite3
from contextlib import closing
from unittest.mock import Mock

import pytest

from boundary_lab import (
    AccessDenied, InputError, ReportRequest, handle, query,
    render_name, seed, validate,
)


@pytest.fixture
def conn():
    with closing(sqlite3.connect(":memory:")) as db:
        seed(db)
        yield db


@pytest.mark.parametrize("raw,code", [
    (None, "invalid_shape"),
    ([], "invalid_shape"),
    ({1: "count"}, "invalid_shape"),
    ({"operation": "count", "name": "x", "role": "analyst"}, "invalid_shape"),
    ({"operation": "count"}, "invalid_shape"),
    ({"operation": "count", "name": "x", "limit": 1}, "invalid_shape"),
    ({"operation": "summary", "name": "x"}, "invalid_shape"),
    ({"operation": "other", "name": "x"}, "unsupported_operation"),
    ({"operation": [], "name": "x"}, "unsupported_operation"),
    ({"operation": "COUNT", "name": "x"}, "unsupported_operation"),
    ({"operation": "count", "name": ""}, "invalid_name"),
    ({"operation": "count", "name": "  "}, "invalid_name"),
    ({"operation": "count", "name": 7}, "invalid_name"),
    ({"operation": "count", "name": "a" * 65}, "invalid_name"),
    ({"operation": "count", "name": "x\ny"}, "invalid_name"),
    ({"operation": "count", "name": "x\u2028y"}, "invalid_name"),
    ({"operation": "count", "name": "x\ud800"}, "invalid_name"),
    ({"operation": "summary", "name": "x", "limit": 0}, "invalid_limit"),
    ({"operation": "summary", "name": "x", "limit": 6}, "invalid_limit"),
    ({"operation": "summary", "name": "x", "limit": True}, "invalid_limit"),
    ({"operation": "summary", "name": "x", "limit": "1"}, "invalid_limit"),
    ({"operation": "summary", "name": "x", "limit": 1.0}, "invalid_limit"),
])
def test_invalid_never_reaches_lookup(raw, code):
    lookup = Mock()
    with pytest.raises(InputError) as error:
        handle(raw, "analyst", lookup)
    assert str(error.value) == code
    lookup.assert_not_called()


@pytest.mark.parametrize("name", ["x", "x" * 64, "O'Neil & Co.", "A < B"])
def test_valid_literal_names(name):
    raw = {"operation": "count", "name": name}
    assert validate(raw) == ReportRequest("count", name)
    assert raw == {"operation": "count", "name": name}


def test_normalization_without_mutating_raw():
    raw = {"operation": "count", "name": "Cafe\u0301"}
    assert validate(raw).name == "Café"
    assert raw["name"] == "Cafe\u0301"


@pytest.mark.parametrize("role,operation", [
    ("reader", "summary"), ("guest", "count"), (None, "count"),
    ("ANALYST", "summary"),
])
def test_forbidden_never_reaches_lookup(role, operation):
    raw = {"operation": operation, "name": "Café"}
    if operation == "summary":
        raw["limit"] = 1
    lookup = Mock()
    with pytest.raises(AccessDenied) as error:
        handle(raw, role, lookup)
    assert str(error.value) == "forbidden"
    lookup.assert_not_called()


@pytest.mark.parametrize("raw,role,want", [
    ({"operation": "count", "name": "O'Neil & Co."}, "reader", 2),
    ({"operation": "count", "name": "Cafe\u0301"}, "reader", 1),
    ({"operation": "count", "name": "Unknown"}, "analyst", 0),
    ({"operation": "count", "name": "A < B"}, "reader", 0),
    ({"operation": "summary", "name": "O'Neil & Co.", "limit": 1},
     "analyst", [12]),
    ({"operation": "summary", "name": "O'Neil & Co.", "limit": 5},
     "analyst", [12, 7]),
    ({"operation": "summary", "name": "Unknown", "limit": 2}, "analyst", []),
])
def test_real_database_preserves_data(conn, raw, role, want):
    before = conn.execute("SELECT * FROM reports ORDER BY id").fetchall()
    result = handle(raw, role, lambda request: query(conn, request))
    assert type(result) is type(want)
    assert result == want
    assert conn.execute("SELECT * FROM reports ORDER BY id").fetchall() == before


@pytest.mark.parametrize("raw,role,exc", [
    ({"operation": "summary", "name": "x", "limit": 0}, "analyst", InputError),
    ({"operation": "summary", "name": "x", "limit": 1}, "reader", AccessDenied),
])
def test_rejection_preserves_database(conn, raw, role, exc):
    before = conn.execute("SELECT * FROM reports ORDER BY id").fetchall()
    changes = conn.total_changes
    lookup = Mock(wraps=lambda request: query(conn, request))
    with pytest.raises(exc):
        handle(raw, role, lookup)
    lookup.assert_not_called()
    assert conn.total_changes == changes
    assert conn.execute("SELECT * FROM reports ORDER BY id").fetchall() == before


def test_html_text_encoding():
    assert render_name("A < B & C") == "<p>A &lt; B &amp; C</p>"
    assert render_name("O'Neil") == "<p>O&#x27;Neil</p>"


def test_lookup_operational_error_is_not_success():
    lookup = Mock(side_effect=sqlite3.OperationalError("fixture failure"))
    with pytest.raises(sqlite3.OperationalError):
        handle({"operation": "count", "name": "Café"}, "reader", lookup)
    lookup.assert_called_once_with(ReportRequest("count", "Café"))
```

Run from the practice folder:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m compileall -q boundary_lab.py test_boundary_lab.py
```

Expected: 42 collected cases and 42 passing in a compatible environment. Compare your actual output and exit status; a different count needs investigation. Compilation checks syntax, not security. No coverage, dependency scan, CI, or production assessment is established by these commands. Do not run pytest with `-O` as a substitute for normal verification.

### 5.6 Test plan, failure reproduction and review

| ID | Requirement | Oracle / expected observable behavior |
|---|---|---|
| V01 | Shape, type and operation checks | Exact documented errors; zero lookup calls |
| V02 | Length, range, format, semantic constraints | 1/64 valid; 65 invalid; 1/5 valid; 0/6 and True invalid; count forbids limit |
| V03 | Preserve valid data, normalize consistently | Literal apostrophe retained; NFC equivalent lookup returns 1; input dictionary unchanged |
| A01 | Authorization | Invalid principal or forbidden role-action rejected before lookup |
| S01 | Safe database values | Real SQLite results match independent fixture oracle; rows unchanged |
| S02 | No side effect on rejection | Spy records zero calls; table snapshot and total changes unchanged |
| S03 | Context-specific HTML text output | Exact expected entity representation |
| F01 | Operational failure is not success | Expected database exception propagates; one call with validated request |

**Negative-control drill (guided):** On a disposable copy only, temporarily remove `authorize(role, request.operation)` from `handle`. Run `python -m pytest -q -k forbidden_never_reaches_lookup`. Expect the four cases to fail because an expected access exception is missing. Do not execute the changed program against any real data. Restore the original line and rerun the full suite. A failure in a different location is not evidence of the intended defect. Record the targeted command, failure reason, restored diff and passing count. Do not weaken or delete assertions. This is a controlled local defect demonstration, not a security attack.

**Optimization-mode check (guided):** use the following temporary `check_optimized.py` in the same practice folder. It relies on explicit conditions rather than assertions so it remains meaningful with `-O`.

```python
from boundary_lab import InputError, handle


def forbidden_lookup(request):
    raise RuntimeError("lookup should not run")


try:
    handle({"operation": "summary", "name": "x", "limit": True},
           "analyst", forbidden_lookup)
except InputError as exc:
    if str(exc) != "invalid_limit":
        raise
    print("validation remains active")
else:
    raise RuntimeError("invalid input was accepted")
```

Run `python -O check_optimized.py`. Expected: `validation remains active`. This checks one representative rejection, not every runtime mode. Delete the temporary script when finished.

### 5.7 Debugging and failure handling

| Symptom | Evidence to inspect | Corrective action |
|---|---|---|
| Unexpected `TypeError` from set membership | Type of operation; smallest synthetic input | Check exact type before membership |
| Boolean accepted as integer | Compare `type(True)` and `isinstance(True, int)` | Enforce exact type where required |
| Valid punctuated name disappears or fails | Raw and canonical synthetic values; bound query call | Remove unjustified stripping; use parameter binding |
| Unauthorized lookup is called | Spy calls; service call order | Move authorization ahead of any protected operation |
| Wrong query result after normalization | Fixture storage normalization; exact equality policy | Align canonical form at ingestion and lookup |
| Error leaks user content | Captured exception and output from synthetic sentinel | Return fixed code and restricted diagnostic fields |
| Tests unexpectedly pass after removing a guard | Collection count, test selection, spy placement, expected exception | Restore requirement-based test; make it detect the missing guard |

Debug systematically: reproduce one failing case, identify the first violated invariant, state a hypothesis, change one relevant thing, rerun the focused test and then the suite. Use only synthetic inputs in logs. At a real API adapter, distinguish invalid input, forbidden access and operational failure without disclosing sensitive internals; log safe event codes under a reviewed policy. Do not catch all exceptions and return empty data as if the operation succeeded. Cleanup remains necessary on exceptions. Here `closing` ensures the in-memory connection closes; no rollback of a real external effect is demonstrated. Future write operations need explicit transaction/recovery contracts.

## 6. Engineering decisions and limitations

| Decision | Benefit | Trade-off / remaining risk |
|---|---|---|
| Strict exact-key contract | Rejects unexpected input early | Schema evolution needs explicit versioning or compatibility policy |
| NFC for fictional names | Stable canonical matching | Does not solve confusable characters; may change representation |
| Fixed allowed operations | Small reviewable action surface | New features need explicit policy and tests |
| Pure validator and separate lookup | Fast tests and inspectable control order | Internal adapter must not be exposed as an alternative public entry point |
| Parameter binding | Keeps SQL value separate from grammar | Does not restrict result visibility, all resource costs or future dynamic grammar |
| Least privilege | Reduces impact of defects | Requires trustworthy identity and resource policies outside this lab |
| Generic error codes | Less leakage, stable test contract | Less detail for legitimate users; safe field-level feedback may be appropriate |

Further production considerations: bound transport bytes and parser work before allocating full payloads; restrict privileges and sensitive sinks; use trusted configuration; avoid storing raw sensitive requests in logs; apply authorization to each resource; review dependencies and deployment. Client-side validation is useful for feedback but never a replacement for server-side checks. Avoid overengineering a small application with a custom security framework; rely on established APIs and explicit contracts. Do not treat passing local tests as proof against all input, concurrency, encoding or platform risks.

## 7. Industry applications and curriculum transfer

| Discipline | Example | Reuse the lesson's principle |
|---|---|---|
| Software/backend engineering | Report search or account API | Validate shape and action, enforce resource-level authorization, bind query values |
| Data engineering | CSV/JSON ingestion pipeline | Validate record contracts and preserve valid punctuation; reject unknown fields or quarantine under policy |
| DevOps / SRE | Internal operational CLI | Fixed operations, least privilege, safe errors and separate resource budgets |
| ML engineering | Inference feature payload | Enforce shape, dtype, ranges and model-specific semantic constraints before inference |
| MLOps / ML platforms | Model registry request | Treat artifact paths, identifiers and metadata as untrusted; authorize access to artifacts |
| Generative AI engineering | RAG documents and response rendering | Treat retrieved text as data; encode output for its rendering context |
| AI agent engineering | Model-generated tool calls | Validate arguments, restrict allowed actions, check identity and permission outside the model; constrain tools and require approval for high-impact actions |
| AI infrastructure | Job submission interface | Validate resource requests, approved operation types and ownership; enforce quotas separately |

Prompt injection is a related risk where model behavior can be influenced by untrusted instructions in text or retrieved content. Ordinary string validation cannot reliably distinguish every instruction from data in an LLM. The model's generated arguments must still pass deterministic external validation and authorization; don't grant a model direct unrestricted command, file or database access. Full agent security and model evaluations belong to later disciplines.

Stage-level project reuse: apply the pure validator and negative-case tests to `06-reusable-python-validation-library/`, the allowlisted action design to `09-plugin-based-task-execution-engine/`, and trust-boundary mapping to `02-log-investigation-and-reliability-cli/` and `07-concurrent-api-data-collector/`. The Module 17 project later integrates file/command controls, not required here.

## 8. Independent practice — no complete solutions provided

All exercises use the same local disposable folder, Python 3.13 and approved pytest environment from section 5. Use tiny synthetic values only, no unauthorized endpoints or databases, real credentials or executable payloads. Write the contract and expected cases first. Use the shared workflow: requirements → implementation → test collection → focused run → full run → safe cleanup → evidence. Do not copy the guided implementation unchanged and claim independent completion.

### Exercise A — Strict report identifier (beginner)

**Objective:** independently implement a narrow grammar and explicit error handling. **Prerequisites:** sections 2–3, M06 and M09. **Task:** create `validate_report_id(value: object) -> str` in a temporary `exercise_a.py`; valid identifiers consist of the prefix `R-` followed by exactly four ASCII digits. Preserve the value unchanged. Reject every other value with `InputError("invalid_report_id")`; use the existing `InputError` or define an equivalent documented exception.

| Input | Expected |
|---|---|
| `"R-0000"`, `"R-9999"` | Same string |
| `"R-123"`, `"R-12345"`, `"r-1234"` | Reject |
| `"R-１２３４"`, `"R-1234\n"`, `None`, `1234` | Reject |

**Hints:** first check type and exact length; then consider full-string matching with an explicit ASCII digit range. Keep validation pure. A Unicode digit class may accept more than ASCII digits. **Evidence:** create `test_exercise_a.py`, run `python -m pytest -q test_exercise_a.py` then the full suite; show positive, boundary and invalid cases and unchanged input. Intentionally change the exact length requirement in a disposable copy and confirm your tests detect it. Restore and rerun. **Acceptance:** every listed case plus two independently invented cases, fixed error code, no side effects, explain why this narrow grammar should not be applied to names. No external resource or recovery procedure is necessary beyond restoring the disposable copy.

### Exercise B — Extend the service safely (intermediate)

**Objective:** enforce a new business contract without widening authority. **Prerequisites:** guided lab and M09. **Task:** work in a separate copy of the two lab files. Add operation `total`, exact keys `operation` and `name`, no limit. Return the sum of matching amounts as an integer, zero when no match. Only `analyst` may request `total`; maintain existing reader and analyst behavior. Use a fixed SQL alternative and bound name; never build SQL grammar from the operation or name.

| Request | Role | Expected |
|---|---|---|
| total, O'Neil & Co. | analyst | `19` |
| total, Café | analyst | `4` |
| total, Unknown | analyst | `0` |
| total, Café | reader | Access denied; no lookup |
| total, Café, limit 1 | analyst | Invalid shape; no lookup |

**Hints:** examine validation, authorization and query dispatch independently; consider the database's behavior for aggregate results on an empty set, and preserve the original `Result` contract. **Test design:** add unit tests, real SQLite tests, negative no-call tests and before/after state checks. Retain all original tests. Include NFC and punctuation cases; create two holdout cases before editing code. Simulate a missing role check only in your disposable copy, confirm a new test detects it, restore, and verify the suite. **Acceptance:** all old and new tests pass; no altered original oracle; no database writes beyond seed; explain each changed line without AI; submit diff, command outputs, test plan and residual-risk statement. Keep the same fixture and bounded input sizes.

### Exercise C — Boundary review and change request (advanced within scope)

**Objective:** reason about trust rather than pattern memorization. **Prerequisites:** exercises A/B. **Scenario:** a local report adapter now receives a model-produced decoded dictionary containing operation, name, optional limit, and an extra `role` field that claims `analyst`. The real authenticated caller is a `reader`. A teammate proposes silently dropping unknown fields, trusting the claimed role, and deleting punctuation from names before constructing queries.

**Task:** write a one-page review and a small regression test in a temporary `test_exercise_c.py` against the unchanged baseline. Map B1–B4; specify what must be rejected versus preserved; justify authoritative role source and appropriate sink controls. Provide a safe correction proposal, but do not implement a real authentication system. Use a mocked lookup to demonstrate no call on the malformed dictionary and a real SQLite test for an authorized literal name. Predict the behavior of an otherwise valid summary request from the reader. Include an independent case where an authorized, valid request still needs output encoding. **Hints:** distinguish field validity, permission, SQL grammar, and HTML context. **Acceptance:** complete flow diagram, risk/control/test table, no unsafe effects for malformed or forbidden requests, actual positive behavior, and explicit residual risk. Record commands and test results; no network/model service required. Explain your decisions without AI and retain existing tests.

## 9. Knowledge assessment

Answer in your own words before consulting the lesson again. Provide a small example or trace for each. No full answer key is supplied before your attempt.

1. Can an authenticated user's input be untrusted? Give two reasons.
2. What is the difference between an input source, trust boundary and sensitive sink?
3. Classify JSON `true` in an integer field and a valid summary limit of 6.
4. Why check runtime type before set membership? Why is `bool` a special case?
5. Why is an allowlist suitable for operation names but not necessarily ASCII-only human-name rules?
6. Explain the difference between NFC and output encoding. Why check raw and normalized length?
7. Describe how fixed SQL with parameters preserves a legitimate apostrophe. Can a value placeholder select a column?
8. Explain why a non-shell subprocess API is not complete command safety.
9. Why is path traversal related to trust boundaries even when no code is executed?
10. Why must permission checks be separate from syntactic and semantic validation?
11. Why is `html.escape` not a universal sanitizer?
12. How can an invalid request avoid a database call yet still consume excessive resources before validation?
13. A suite verifies only mock calls; what real integration evidence is missing?
14. What does the controlled removal of authorization prove, and what does it not prove?
15. Explain how an AI agent's proposed tool call should reach a protected operation, and which decisions cannot be delegated to the model.

## 10. AI-assisted coding verification and mastery gate

Use AI only after writing your own contract, expected values, and first implementation attempt. Review each suggested dependency and API against trusted documentation. Ask the agent to explain a change, but verify it yourself. Keep the independent oracle unchanged. Reject suggestions that remove guard clauses, broaden permissions, rewrite expected values, delete cases, over-mock SQL, suppress errors, or claim a green suite establishes security. Keep holdout cases that the code generator did not design. Run them independently; review the diff and reproduce at least one failure. Never submit real secrets, private data or sensitive logs to a coding agent.

**Evidence packet (learner fills, not pre-certified):**

| Evidence | Record |
|---|---|
| Environment | Date, Python implementation/version, OS, SQLite version, pytest version, approved dependency provenance |
| Contract and assumptions | Input fields, authoritative role, trust boundaries, fixed grammar, data policy and limits |
| Test plan | Case ID, independently derived expected result, actual result, command, pass/fail |
| Guided execution | Demo output, collection count, full suite status, optimization-mode output |
| Negative control | Failing command and intended reason, restored diff, rerun result |
| Independent work | Your implementation, holdout cases, no-AI explanation, residual risks |
| Limitations | Unexecuted checks, unverified environments, missing prerequisites and next action |

Use the curriculum's approved lesson, coding exercise, security/data handling, test-plan, code review and completion evidence templates when available. Record only real observed results, not expected values copied into the actual column. Clean up by closing the connection (automatic in the supplied fixture), removing only your own disposable practice files/cache and deactivating the environment if used. Never delete another project's files.

**Proposed lesson readiness criteria:** all critical conditions below must be satisfied; this is not the full module completion gate.

- Trace one unseen input from source through validation, authority check, protected sink and output. Identify assumptions and at least one residual risk at each relevant boundary.
- Explain the distinct control responsibilities and predict the supplied oracle without running code.
- Run guided checks successfully, inspect collection and observe intended failure after the local guard removal; restore the original code.
- Complete A, B and C independently with passing meaningful tests and state/no-call evidence. Explain code changes and limitations without AI.
- Correct inaccurate assessment answers; repeat an unseen variant, including a legitimate punctuation case and forbidden operation. A mentor/reviewer should confirm the evidence before recording mastery.

If any required check is missing or fails, record `PENDING`, `BLOCKED` or `NEEDS REWORK`, remediate the relevant prerequisite and repeat. Reading this file or seeing green tests alone does not establish mastery or production security.

## 11. Next learning dependency

Next lesson: `08-threat-modelling-small-python-services.md` in the same subcategory. Carry forward your flow diagram, initial assumptions, control/test table and residual risks. Its introductory threat modelling pass may precede the later detailed controls; revisit the model after those lessons. Then `10-trust-boundaries-resource-exhaustion-and-input-size-limits.md` establishes resource budgets. The detailed file, subprocess, SQL, secret, network and dependency lessons retain their own scope. Do not begin the next topic until the current learning evidence and prerequisite gaps have been reviewed.
