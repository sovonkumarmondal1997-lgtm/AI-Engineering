# JSON and Serialization — Structured Data, Contracts and Safe Interchange

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC02-Structured-Data-and-Incremental-Processing/`  
**File:** `04-json-and-serialization.md`  
**Level:** Beginner → intermediate practical engineering  
**Baseline:** Python 3.13; standard library only  
**Study time:** 4–6 focused hours (estimate).

## 1. Purpose and learning outcomes

In the CSV lesson you converted tabular text into validated order records. Another program may need those records, their total quantity and metadata in one document. JSON (JavaScript Object Notation) represents nested data in text, independently of a particular programming language. An ML experiment can store its model name, input feature list, training settings and metrics in this format. A backend can send structured results to a client. Both need a reliable agreement about the meaning of those values.

By the end you should be able to distinguish Python objects from JSON text and encoded bytes; use all four standard-library serialization APIs; navigate nested objects and arrays; explain unsupported types and numeric precision; diagnose syntax errors; reject duplicate keys, nonstandard numbers and invalid records; bound small-document processing; and independently design and verify a safe file transformation. Serialization is not validation, authorization, encryption or a transaction.

## 2. Prerequisites and study sequence

| Dependency | Entry capability | Remediation |
|---|---|---|
| C01 modules 02–05 | Strings, lists, dictionaries, sets, functions, conditions, numeric types | Write a function validating required keys and an integer range. |
| Module 06 | Specific exceptions, explicit boundary checks, `with` | Demonstrate cleanup on ordinary exceptions and explain why `assert` is not input validation. |
| 07.01, 07.02 | Text I/O, modes, portable paths | Create and read a scratch file; explain why `w` truncates. |
| 07.05 | UTF-8, newline, BOM | Round-trip Bengali text and compare characters and bytes. |
| 07.12 | Private workspace, no-overwrite policy | Explain why existence checks do not guarantee exclusive creation. |
| 07.03 | CSV fields, schema, duplicate IDs | Validate `id,qty` records and distinguish grammar from domain errors. |

Diagnostic: Is `None` the same as a missing key? Does `isinstance(True, int)` return true? Does closing a file undo a write? Does JSON preserve tuple type? Answers: no, yes, no, no. If you cannot explain these, revise the relevant prerequisite.

Study in order: predict → execute each demonstration → change one variable → explain result → guided lab → independent exercises → project → mastery review. This lesson owns bounded JSON documents. File 10 owns large-file streaming; File 11 owns JSON Lines; SC03 owns CLI, streams and configuration; Module 15 owns Python-specific serialization, advanced Unicode and binary data; Module 17 owns deeper security; Module 21 owns profiling; Module 09 owns testing architecture. No external libraries are required. Do not start a distributed data platform to learn this topic.

## 3. Environment and safety contract

Run `python --version` and `python -c "import sys; print(sys.executable)"` in a terminal. Use a supported Python 3.13 patch release with an ordinary account. Substitute `python3` or `py -3.13` if appropriate. Save D1–D8 as `demo01.py` through `demo08.py` in a new scratch directory; save T1 as `test_demo08.py` alongside D8. Run each with `python demo01.py` (change number); run tests with `python -m unittest -v test_demo08`. These are temporary learner-created names, not canonical curriculum files.

Use small synthetic fixtures, no real personal data, credentials, financial records or system configuration. File demonstrations use private temporary directories. The integrated helper accepts a caller-owned stable directory containing controlled regular files; it does not accept arbitrary external paths or protect against concurrent malicious changes. Do not create resource-exhaustion payloads: negative tests exceed budgets only by small controlled amounts. No network calls or installations. Record interpreter, OS, commands, fixture, expected/actual results and limitations. A passing Linux run does not establish Windows or macOS compatibility.

## 4. Mental model and JSON grammar

**Serialization** converts data into a representation suitable for storage/exchange. **Deserialization** reconstructs data from that representation. A **document** is a complete JSON value. A **parser** recognizes grammar and constructs values. A **schema** describes allowed shape and types. A **business rule** specifies application constraints; a **trust boundary** is where external information enters your program.

```text
Python values → json.dumps → JSON text (str) → UTF-8 encode → bytes
Python values ← json.loads ← JSON text (str) ← UTF-8 decode ← bytes
      |
      v
shape/type/range/cross-record validation → application authorization → use
```

JSON text can be stored in a file or transmitted; it is not itself an in-memory dictionary. Reading JSON does not execute it as Python code, but your subsequent use of values may be dangerous. Never use `eval` or `exec` to interpret JSON. A string containing a command or an instruction does not authorize its execution.

| JSON value | Example | Default Python decoding |
|---|---|---|
| Object | `{"id":"a","qty":3}` | `dict` |
| Array | `[1,2,3]` | `list` |
| String | `"hello"` | `str` |
| Number | `3`, `-2`, `1.25`, `1e3` | `int` for integer tokens, `float` for decimal/exponent tokens |
| Boolean | `true`, `false` | `True`, `False` |
| Null | `null` | `None` |

Objects contain string member names, colons and comma-separated name/value pairs. Arrays are ordered sequences of values. Empty containers and top-level scalar values are allowed. Object ordering is not a JSON semantic requirement; member names should be unique for interoperability. JSON strings require double quotes. Escapes include `\"`, `\\`, `\n`, `\t`, `\uXXXX`. A literal line break inside a string is invalid, whereas the escape `\n` represents a newline after decoding. Outside strings, space, tab, CR and LF are permitted whitespace. Standard JSON does not allow comments, trailing commas, single-quoted strings, leading plus signs or multi-digit integer parts beginning with zero. Fractions require digits before and after the decimal point; exponents require digits and optionally a sign. NaN and infinity are not standard numeric literals.

```json
{
  "batch_id": "001",
  "orders": [{"id": "a", "qty": 3}, {"id": "b", "qty": 0}],
  "complete": true,
  "note": null
}
```

The outer object has four members; `orders` is a list of objects. The string `001` retains its leading zeros; zero is a valid quantity; null is not automatically zero. CSV normally yields strings for fields, so you must explicitly convert numeric columns. JSON expresses numeric and Boolean values directly, but still needs validation. A parser conceptually reads tokens, builds nested containers, decodes string escapes and checks the end of the document. Do not split JSON on commas: a comma can be inside a quoted string or a nested container. Two consecutive JSON values are not one document. Appending `dump` calls does not create a valid sequence format; File 11 introduces a separate convention.

## 5. In-memory serialization: dumps and loads

`json.dumps(obj, ...)` returns a `str`; `json.loads(s, ...)` parses one complete document from a `str`, `bytes` or `bytearray`. The `s` is a useful string mnemonic. The decoder constructs fresh Python containers, not original object identities.

### D1 — Nested data and primitive values

```python
import json

record = {"id": "001", "qty": 3, "active": True, "note": None,
          "tags": ["train", "test"]}
text = json.dumps(record, allow_nan=False)
print(type(text).__name__)
print(text)
restored = json.loads(text)
print(type(restored).__name__, restored["id"], restored["qty"])
print(restored == record, restored is record)
print(type(json.loads("null")).__name__)
print(type(json.loads("1e3")).__name__)
```

Expected output:

```text
str
{"id": "001", "qty": 3, "active": true, "note": null, "tags": ["train", "test"]}
dict 001 3
True False
NoneType
float
```

Trace: encoder visits each member, quotes strings, converts Python Boolean/None to JSON literals and builds text. Decoder reads tokens and builds a new dictionary, list and primitive values. Value equality does not imply identity. `1e3` is a float token even though its mathematical value is integral. Modify the ID to integer 1; predict the changed representation. Try `json.loads('false')` and `json.loads('[]')`; the result need not be a dict.

## 6. File serialization: dump and load

`json.dump(obj, fp, ...)` writes string pieces to a writable text file-like object and returns `None`. `json.load(fp, ...)` reads a complete document and returns its decoded value. File ownership remains yours. `dump` can write in pieces without constructing a single output string, but `load` reads the document before parsing in the standard implementation; it is not a record-streaming API. A binary file does not accept the strings emitted by `dump`. `load` also supports binary input, but use a specified encoding for interoperable application contracts.

### D2 — Context-managed UTF-8 round-trip

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    path = Path(tmp) / "record.json"
    record = {"name": "বাংলা", "qty": 2}
    with path.open("x", encoding="utf-8", newline="\n") as f:
        result = json.dump(record, f, ensure_ascii=False, allow_nan=False)
        f.write("\n")
    print(result is None, f.closed)
    with path.open("r", encoding="utf-8") as f:
        decoded = json.load(f)
    print(decoded == record, f.closed)
    print(path.read_bytes().endswith(b"\n"))
    try:
        with path.open("x", encoding="utf-8") as f:
            json.dump({}, f)
    except FileExistsError:
        print("existing output preserved")
```

Expected output:

```text
True True
True True
True
existing output preserved
```

The temporary context owns the directory; inner contexts close the file handles. Exclusive mode `x` prevents truncation of existing output. Direct `dump` may leave partial output if serialization or writing fails. For bounded output, pre-serialize and encode before exclusive creation. That prevents serialization failures from creating a file, not write/close failure or crash damage. See 07.12 for deliberate replacement strategies.

| API | Inputs/options | Returns and common errors |
|---|---|---|
| `dumps` | Object, `ensure_ascii`, `indent`, `sort_keys`, `separators`, `allow_nan`, `default` | String; TypeError for unsupported value, ValueError for rejected non-finite or cycle |
| `dump` | Object, writable text sink, same options | None; above plus I/O and encoding errors |
| `loads` | String/bytes/bytearray, `parse_int`, `parse_float`, `parse_constant`, `object_pairs_hook`, `strict` | Decoded value; JSONDecodeError, callback errors, possible UnicodeDecodeError/RecursionError |
| `load` | Readable file, same decoder options | Decoded value; above plus read errors |

Use keyword options. `encoding=` on `loads` was removed in Python 3.9. JSONDecodeError and UnicodeDecodeError are ValueError subclasses (the latter via UnicodeError); catch them before a broader ValueError when classifying. Missing/permission errors are OSError subclasses. RecursionError is not a configurable document depth policy.

## 7. Formatting, encoding and interoperability

`indent=2` makes output readable; `separators=(',', ':')` makes it compact. `sort_keys=True` can produce deterministic text for known data but is not a cryptographic canonicalization standard. `ensure_ascii=True` escapes non-ASCII characters; `False` preserves Unicode in the string. Encoding to bytes is a separate operation.

### D3 — Same values, different representations

```python
import json

value = {"z": "é", "a": [1, 2]}
compact = json.dumps(value, ensure_ascii=False, sort_keys=True,
                     separators=(",", ":"), allow_nan=False)
escaped = json.dumps(value, ensure_ascii=True, sort_keys=True,
                     separators=(",", ":"), allow_nan=False)
pretty = json.dumps(value, ensure_ascii=False, sort_keys=True, indent=2)
print(compact)
print(escaped)
print(len(compact), len(compact.encode("utf-8")))
print(len(escaped.encode("utf-8")))
print(json.loads(compact) == json.loads(escaped) == json.loads(pretty))
print(pretty)
print(json.loads(r'"first\nsecond"').splitlines())
```

Expected output:

```text
{"a":[1,2],"z":"é"}
{"a":[1,2],"z":"\u00e9"}
19 20
24
True
{
  "a": [
    1,
    2
  ],
  "z": "é"
}
['first', 'second']
```

Count the code points and bytes: one non-ASCII `é` needs two UTF-8 bytes and its escaped representation needs six ASCII bytes. A raw Python string literal preserves the backslash for the JSON parser. For open interchange use UTF-8 without BOM. Python also accepts UTF-16 and UTF-32 byte input; BOM behavior differs for text versus bytes. Explicitly choose a policy. Escaped unpaired surrogates may be accepted by the decoder but can fail strict UTF-8 encoding and are not interoperable Unicode scalar values. D8 rejects them via its narrow ID schema. Unicode normalization and incremental decoding belong to Module 15.

## 8. Type loss and numeric precision

Default encodable Python values include dicts, lists, tuples, strings, integers, floats, bools and None. Tuples decode as lists. Primitive non-string dict keys can be converted to strings, creating collisions. Other keys may raise TypeError; `skipkeys=True` can silently lose fields. Prefer unique string keys. Sets, bytes, Decimal, dates and arbitrary instances require explicit representations. `default=` supplies a conversion for unsupported values; it does not make arbitrary keys supported. Avoid `default=str` as a blanket policy. Circular references cannot be represented by ordinary JSON; disabling circular checks does not solve them. Shared references are copied by value.

### D4 — Representation choices and type loss

```python
import json
from decimal import Decimal

value = {"pair": (1, 2), "mapping": {1: "one"}}
back = json.loads(json.dumps(value))
print(type(back["pair"]).__name__, back["mapping"])
try:
    json.dumps({"items": {1, 2}})
except TypeError:
    print("unsupported set")

def encode_decimal(obj):
    if isinstance(obj, Decimal):
        return str(obj)
    raise TypeError("unsupported type")

text = json.dumps({"amount": Decimal("12.30")}, default=encode_decimal,
                  allow_nan=False)
print(text)
print(type(json.loads(text)["amount"]).__name__)
shared = []
back = json.loads(json.dumps([shared, shared]))
print(back[0] is back[1])
cycle = []
cycle.append(cycle)
try:
    json.dumps(cycle)
except ValueError:
    print("cycle rejected")
print(json.dumps({1: "number", "1": "string"}))
```

Expected output:

```text
list {'1': 'one'}
unsupported set
{"amount": "12.30"}
str
False
cycle rejected
{"1": "number", "1": "string"}
```

The Decimal becomes a string deliberately. The receiver must validate scale, range and format then explicitly reconstruct Decimal. Dates may use an agreed ISO date/time format (Module 14), bytes a documented Base64 convention (Module 15), sets a sorted list if ordering/comparability is defined. Do not instantiate arbitrary objects from untrusted type markers. JSON is a data format, not a lossless Python object persistence format.

### D5 — Numeric interoperability and non-finite values

```python
import json
import math
from decimal import Decimal

n = 2**53 + 1
print(n, int(float(n)))
print(json.loads(str(n)) == n)
print(json.loads("0.1") + json.loads("0.2"))
print(json.loads("0.1", parse_float=Decimal)
      + json.loads("0.2", parse_float=Decimal))
print(json.dumps(float("nan")))
try:
    json.dumps(float("inf"), allow_nan=False)
except ValueError:
    print("non-finite output rejected")
print(math.isinf(json.loads("1e400")))
print(json.loads("1e400", parse_float=Decimal))
```

Expected output:

```text
9007199254740993 9007199254740992
True
0.30000000000000004
0.3
NaN
non-finite output rejected
True
1E+400
```

JSON grammar does not guarantee receiver precision. Python ints support arbitrary lengths subject to resource/conversion limits, but many receivers use IEEE 754 binary64. The commonly interoperable exact consecutive integer range is −(2^53−1) to 2^53−1 inclusive. Some larger integers are exact but not every consecutive integer. The integer 2^53+1 rounds to 2^53 in binary64. Identifiers are often better strings; money may use integer minor units or an explicit decimal string. The Decimal example demonstrates exact short operands, not that all Decimal operations are exact under every context. `parse_float=Decimal` changes the type and still requires explicit encoding and magnitude limits. `1e400` has standard numeric grammar but default float conversion produces infinity. `parse_constant` alone cannot reject it. Validate finiteness or use a bounded numeric policy. `allow_nan=False` affects encoding only. Python 3.13's CPython integer-string digit limit is configurable; do not disable it for arbitrary payloads. The lab adds a domain digit limit and rejects fractional/exponent tokens entirely.

## 9. Document validation versus application validation

Three failure boundaries: raw input/encoding (I/O, bytes), JSON document (grammar, duplicate keys, numeric policy, nesting), domain (required fields, types, ranges, cross-record rules). Each needs a distinct contract. A syntactically valid object can be unauthorized or semantically invalid.

### D6 — Parsing errors and duplicate members

```python
import json

for text in ['{"qty":}', '{"qty": 2,}', '{} {}']:
    try:
        json.loads(text)
    except json.JSONDecodeError as exc:
        print("syntax", exc.lineno, exc.colno)
print(json.loads('{"qty": 1, "qty": 9}'))
print(json.loads("NaN") != json.loads("NaN"))

def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate object member")
        result[key] = value
    return result

def reject_constant(token):
    raise ValueError("nonstandard number")

for text in ['{"qty":1,"qty":9}', '[NaN]',
             r'{"a":1,"\u0061":2}']:
    try:
        json.loads(text, object_pairs_hook=unique_object,
                   parse_constant=reject_constant)
    except ValueError as exc:
        print(str(exc))
```

Expected output:

```text
syntax 1 8
syntax 1 10
syntax 1 4
{'qty': 9}
True
duplicate object member
nonstandard number
duplicate object member
```

`JSONDecodeError` exposes `msg`, `pos`, `lineno`, `colno`, `doc`; position is a decoded string index, not byte offset. Lines and columns are one-based. The parser notices an error at a location, not necessarily where the producer made the mistake. Avoid echoing `doc` or raw invalid values in diagnostics. Python's default decoder retains the last duplicate value. `object_pairs_hook` receives ordered pairs for every object, including nested ones, before duplicate information is lost. `object_hook` receives a dictionary after construction; when both hooks exist the pairs hook takes precedence. Escaped names can compare equal to literal names. `parse_constant` is called for NaN and positive/negative infinity tokens; `strict=True` (default) rejects unescaped control characters inside strings but does not enforce the other policies. Callback errors propagate.

### D7 — Validate required fields and exact types

```python
import json

def validate_record(record):
    if type(record) is not dict or set(record) != {"id", "qty"}:
        raise ValueError("record shape")
    if type(record["id"]) is not str or not record["id"]:
        raise ValueError("id type or empty")
    qty = record["qty"]
    if type(qty) is not int or not 0 <= qty <= 1000:
        raise ValueError("quantity type or range")
    return {"id": record["id"], "qty": qty}

for text in ['{"id":"a","qty":0}', '{"id":"a","qty":true}',
             '{"id":"a","qty":null}', '{"id":"a"}',
             '{"id":"a","qty":"3"}', '{"id":"a","qty":1001}']:
    try:
        print(validate_record(json.loads(text)))
    except ValueError as exc:
        print(str(exc))
```

Expected output:

```text
{'id': 'a', 'qty': 0}
quantity type or range
quantity type or range
record shape
quantity type or range
quantity type or range
```

The function checks shape before indexing; `or` short-circuits before calling `set` on non-dicts. `bool` subclasses int, so exact `type(qty) is int` prevents Boolean quantities. Missing, null, empty and zero mean different things. Do not use `.get('qty', 0)` to hide missing required fields. D7 accepts any nonempty string ID; the integrated lab narrows the grammar. For nested data, validate each outer container before indexing the next level. Formal JSON Schema validation tools can help later, but the standard `json` module itself does not implement schema validation, and structural checks cannot replace authorization or cross-record business rules.

## 10. Guided engineering implementation — Bounded order-document transformer

The previous CSV lesson established an `id,qty` contract. Here the input is a JSON array and the output is a JSON summary. This isolates JSON concerns before the module's CSV-to-JSON CLI project.

| Boundary | Lab contract |
|---|---|
| Workspace | Caller-owned private stable directory, controlled regular files, fixed `orders.json` and `summary.json` |
| Input | At most 4,096 raw bytes; strict UTF-8; no BOM; acquire at most 4,097 bytes |
| Document | One array; at most four simultaneously nested containers; no duplicate object members at any level |
| Numbers | Integer tokens only; at most 16 digits excluding minus; reject NaN/Infinity/-Infinity; reject fractions/exponents |
| Records | 0–50 records; exact fields `id`, `qty`; ID begins with lowercase ASCII letter, remaining characters lowercase ASCII letters/digits, length 1–16; unique IDs; exact int qty 0–1000 |
| Output | `count`, `orders`, `total_qty`; input order preserved; compact sorted-key JSON, UTF-8, terminal LF, max 4,096 bytes |
| Failure | Fail entire batch on any invalid input; serialize and encode before creating output; exclusive creation; propagate I/O failures |

The limits are small instructional budgets, not universal production thresholds. `-0` is accepted as mathematical zero; token spelling is not preserved. `3.0` and `3e0` are rejected by the narrower integer-token contract. Empty arrays are valid. No recovery after malformed document syntax; a future JSONL lesson introduces record framing.

```text
bounded bytes → UTF-8 + BOM check → nesting guard → parser + hooks
       → schema and unique IDs → aggregate → serialize → encode
       → output size check → exclusive create → write → close
```

The nesting guard tracks open containers outside strings and remembers escaped quotes and backslashes. It limits nesting before the parser builds a graph; it is not a JSON grammar validator. On well-formed input its counter equals the current number of open containers. On malformed input it is only a preliminary guard; the real parser rejects invalid brackets, escapes and framing. A hostile public service needs more than this guard, including appropriately hardened parsing, process-level resource budgets, concurrency limits and path controls.

### D8 — Complete runnable implementation (`demo08.py`)

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

MAX_BYTES = 4096
MAX_DEPTH = 4
MAX_RECORDS = 50
MAX_INT_DIGITS = 16
MAX_OUTPUT_BYTES = 4096


def guard_depth(text):
    depth = 0
    in_string = False
    escaped = False
    for char in text:
        if in_string:
            if escaped:
                escaped = False
            elif char == "\\":
                escaped = True
            elif char == '"':
                in_string = False
        elif char == '"':
            in_string = True
        elif char in "[{":
            depth += 1
            if depth > MAX_DEPTH:
                raise ValueError("nesting limit exceeded")
        elif char in "]}":
            depth = max(0, depth - 1)


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate object member")
        result[key] = value
    return result


def reject_constant(token):
    raise ValueError("nonstandard number")


def reject_float(token):
    raise ValueError("integer tokens required")


def bounded_int(token):
    if len(token.lstrip("-")) > MAX_INT_DIGITS:
        raise ValueError("integer digit limit exceeded")
    return int(token)


def parse_document(raw):
    if len(raw) > MAX_BYTES:
        raise ValueError("input byte limit exceeded")
    text = raw.decode("utf-8", errors="strict")
    if text.startswith("\ufeff"):
        raise ValueError("BOM not allowed")
    guard_depth(text)
    return json.loads(text, object_pairs_hook=unique_object,
                      parse_constant=reject_constant,
                      parse_float=reject_float, parse_int=bounded_int)


def valid_id(value):
    if type(value) is not str or not 1 <= len(value) <= 16:
        return False
    return ("a" <= value[0] <= "z"
            and all("a" <= char <= "z" or "0" <= char <= "9"
                    for char in value))


def summarize(records):
    if type(records) is not list:
        raise ValueError("array required")
    if len(records) > MAX_RECORDS:
        raise ValueError("record limit exceeded")
    seen = set()
    orders = []
    total = 0
    for index, record in enumerate(records, start=1):
        if type(record) is not dict or set(record) != {"id", "qty"}:
            raise ValueError(f"record {index}: shape")
        ident, qty = record["id"], record["qty"]
        if not valid_id(ident):
            raise ValueError(f"record {index}: invalid id")
        if type(qty) is not int or not 0 <= qty <= 1000:
            raise ValueError(f"record {index}: invalid qty")
        if ident in seen:
            raise ValueError(f"record {index}: duplicate id")
        seen.add(ident)
        orders.append({"id": ident, "qty": qty})
        total += qty
    return {"count": len(orders), "orders": orders, "total_qty": total}


def transform(root):
    # root is a caller-owned, private, stable workspace, not an external path.
    source = root / "orders.json"
    destination = root / "summary.json"
    with source.open("rb") as f:
        raw = f.read(MAX_BYTES + 1)
    summary = summarize(parse_document(raw))
    text = json.dumps(summary, ensure_ascii=False, allow_nan=False,
                      sort_keys=True, separators=(",", ":")) + "\n"
    payload = text.encode("utf-8", errors="strict")
    if len(payload) > MAX_OUTPUT_BYTES:
        raise ValueError("output byte limit exceeded")
    with destination.open("xb") as f:
        f.write(payload)
    return summary


def main():
    with TemporaryDirectory() as tmp:
        root = Path(tmp)
        original = b'[{"id":"a","qty":3},{"id":"b","qty":0},{"id":"c","qty":2}]'
        with (root / "orders.json").open("xb") as f:
            f.write(original)
        result = transform(root)
        print(result["count"], result["total_qty"])
        print((root / "summary.json").read_text(encoding="utf-8"), end="")
        print((root / "orders.json").read_bytes() == original)
        try:
            transform(root)
        except FileExistsError:
            print("existing summary preserved")


if __name__ == "__main__":
    main()
```

Expected output:

```text
3 5
{"count":3,"orders":[{"id":"a","qty":3},{"id":"b","qty":0},{"id":"c","qty":2}],"total_qty":5}
True
existing summary preserved
```

### Walkthrough and correctness

`transform` owns file I/O. Binary reading counts actual bytes, not Unicode code points. The extra byte distinguishes an exact-limit input from a larger one without a stale metadata check. The input context closes before parsing, so even a syntax error leaves no open input handle. `parse_document` checks bytes, decodes, checks BOM, scans depth and calls the decoder. `summarize` is independent of I/O; shape comes before indexing, exact type before numeric comparisons, duplicates before aggregation. Controlled error reasons contain the one-based logical record index, not raw values.

| Step | Record | Seen after success | Count | Total |
|---|---|---|---:|---:|
| Initial | — | empty | 0 | 0 |
| 1 | a, 3 | a | 1 | 3 |
| 2 | b, 0 | a,b | 2 | 3 |
| 3 | c, 2 | a,b,c | 3 | 5 |

Invariant: after each accepted record, `seen` contains exactly the IDs of `orders`; each record satisfies the schema; total equals the sum of its quantities. It holds initially and is preserved by the checks and updates. A later failure yields no returned or published summary. On completion the count equals input length, total is correct and order preserved. Pre-encoding catches serialization/encoding errors before publication; `xb` prevents accidental overwrite. Actual write or close failures can leave incomplete output. Do not claim atomic publication or durability. Never delete an existing file just because a write attempt failed. The private workspace assumption is essential; don't expose this helper to arbitrary paths, devices or concurrently modified directories.

The main guard avoids running demo side effects when tests import `demo08` (Module 08 owns the full explanation). `enumerate` supplies logical indexes; `all` checks each character using a generator expression without building a list. The depth guard's escape flag consumes exactly the next character after a backslash inside a string. Brackets in strings do not change depth. Excess closing brackets clamp the counter to zero; malformed syntax remains the real parser's responsibility.

## 11. Automated verification

Write expected results before execution. Tests must compare against independent oracles, not simply recalculate with the same implementation. Save the block below as `test_demo08.py`. `setUp` prepares a fresh temporary directory for each method; `addCleanup` schedules cleanup even on test failure. The class and test methods are a usage preview; Modules 09 and 10 teach the design in depth. `assertEqual`/`assertRaises` are unittest methods, not Python `assert` statements removed by optimization.

### T1 — Regression suite

```python
import json
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
import demo08 as lab


class JsonTests(unittest.TestCase):
    def setUp(self):
        tmp = TemporaryDirectory()
        self.addCleanup(tmp.cleanup)
        self.root = Path(tmp.name)
        self.source = self.root / "orders.json"
        self.output = self.root / "summary.json"

    def put(self, raw):
        self.source.write_bytes(raw)  # only this test's owned fixture

    def reject(self, raw, error, message=None):
        self.put(raw)
        if message is None:
            with self.assertRaises(error):
                lab.transform(self.root)
        else:
            with self.assertRaisesRegex(error, message):
                lab.transform(self.root)
        self.assertFalse(self.output.exists())
        self.assertEqual(self.source.read_bytes(), raw)

    def test_valid_exact_bytes(self):
        raw = b'[{"id":"b","qty":0},{"id":"a","qty":1000}]'
        self.put(raw)
        result = lab.transform(self.root)
        self.assertEqual(result, {"count": 2, "orders": [
            {"id": "b", "qty": 0}, {"id": "a", "qty": 1000}], "total_qty": 1000})
        expected = b'{"count":2,"orders":[{"id":"b","qty":0},{"id":"a","qty":1000}],"total_qty":1000}\n'
        self.assertEqual(self.output.read_bytes(), expected)
        self.assertEqual(json.loads(expected), result)
        self.assertEqual(self.source.read_bytes(), raw)

    def test_empty(self):
        self.put(b'[]')
        self.assertEqual(lab.transform(self.root)["total_qty"], 0)
        self.assertEqual(self.output.read_bytes(), b'{"count":0,"orders":[],"total_qty":0}\n')

    def test_exact_byte_limit(self):
        self.put(b'[]' + b' ' * 4094)
        self.assertEqual(lab.transform(self.root)["count"], 0)

    def test_over_byte_limit(self):
        self.reject(b'[]' + b' ' * 4095, ValueError, "input byte limit")

    def test_utf8_invalid(self):
        self.reject(b'["\xff"]', UnicodeDecodeError)

    def test_bom(self):
        self.reject(b'\xef\xbb\xbf[]', ValueError, "BOM")

    def test_malformed(self):
        self.reject(b'[{"id":"a","qty":}]', json.JSONDecodeError)

    def test_trailing_document(self):
        self.reject(b'[] []', json.JSONDecodeError)

    def test_wrong_top_level(self):
        self.reject(b'null', ValueError, "array required")

    def test_duplicate_member(self):
        self.reject(b'[{"id":"a","qty":1,"qty":9}]', ValueError,
                    "duplicate object member")

    def test_escaped_duplicate_member(self):
        self.reject(br'[{"id":"a","qty":1,"\u0071ty":9}]', ValueError,
                    "duplicate object member")

    def test_nested_duplicate_member(self):
        self.reject(b'[{"id":"a","qty":{"x":1,"x":2}}]', ValueError,
                    "duplicate object member")

    def test_nonstandard_constants(self):
        for token in (b'NaN', b'Infinity', b'-Infinity'):
            with self.subTest(token=token):
                self.reject(b'[{"id":"a","qty":' + token + b'}]', ValueError,
                            "nonstandard number")

    def test_float_tokens(self):
        for token in (b'3.0', b'3e0', b'1e400'):
            with self.subTest(token=token):
                self.reject(b'[{"id":"a","qty":' + token + b'}]', ValueError,
                            "integer tokens required")

    def test_large_integer(self):
        self.reject(b'[{"id":"a","qty":12345678901234567}]', ValueError,
                    "integer digit limit")

    def test_quantity_types_and_ranges(self):
        for token in (b'true', b'false', b'null', b'"3"', b'-1', b'1001'):
            with self.subTest(token=token):
                self.reject(b'[{"id":"a","qty":' + token + b'}]', ValueError,
                            "invalid qty")

    def test_shape(self):
        for raw in (b'[null]', b'[{"id":"a"}]',
                    b'[{"id":"a","qty":3,"extra":0}]'):
            with self.subTest(raw=raw):
                self.reject(raw, ValueError, "shape")

    def test_id_contract(self):
        for ident in ("", "A", "1a", "a-b", "a" * 17, "বাংলা", "a\ud800"):
            with self.subTest(ident=ascii(ident)):
                raw = json.dumps([{"id": ident, "qty": 0}]).encode("ascii")
                self.reject(raw, ValueError, "invalid id")

    def test_duplicate_id(self):
        self.reject(b'[{"id":"a","qty":1},{"id":"a","qty":2}]', ValueError,
                    "duplicate id")

    def test_record_boundary(self):
        self.put(json.dumps([{"id": f"a{i}", "qty": 1000}
                             for i in range(50)]).encode("utf-8"))
        result = lab.transform(self.root)
        self.assertEqual((result["count"], result["total_qty"]), (50, 50000))

    def test_record_over_limit(self):
        raw = json.dumps([{"id": f"a{i}", "qty": 1}
                          for i in range(51)]).encode("utf-8")
        self.reject(raw, ValueError, "record limit")

    def test_depth_boundary_and_escaped_brackets(self):
        self.assertEqual(lab.parse_document(b'[[[[0]]]]'), [[[[0]]]])
        value = ['[[[[[[', '"[', '\\', ']', {'a': '"}'}]
        raw = json.dumps(value).encode("utf-8")
        self.assertEqual(lab.parse_document(raw), value)

    def test_depth_over_limit(self):
        self.reject(b'[[[[[0]]]]]', ValueError, "nesting limit")

    def test_existing_output(self):
        self.put(b'[]')
        self.output.write_bytes(b'original')
        with self.assertRaises(FileExistsError):
            lab.transform(self.root)
        self.assertEqual(self.output.read_bytes(), b'original')
        self.assertEqual(self.source.read_bytes(), b'[]')

    def test_missing_source(self):
        with self.assertRaises(FileNotFoundError):
            lab.transform(self.root)
        self.assertFalse(self.output.exists())

    def test_output_budget_injected(self):
        self.put(b'[]')
        with patch.object(lab, "MAX_OUTPUT_BYTES", 1):
            with self.assertRaisesRegex(ValueError, "output byte limit"):
                lab.transform(self.root)
        self.assertFalse(self.output.exists())
        self.assertEqual(self.source.read_bytes(), b'[]')


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_demo08` and `python -O -m unittest -v test_demo08`. Expect 26 test methods to pass in each mode; subtests exercise additional values. Timing varies. The fixture helper overwrites only its own test source; do not copy that behavior into the application. The mock temporarily lowers the output cap to exercise a defensive branch, not to claim a real default-contract over-budget case. Review a failure before changing any test; preserve independent oracles. For failure after opening a file, use a synthetic injected exception and inspect `f.closed` as in Module 06. Never induce a real disk-full condition on a personal system.

## 12. Complexity and resource trade-offs

Let B be raw bytes, C decoded characters, D nesting depth, R records, K max ID length, O output bytes. With bounded numeric tokens and a fixed schema, reading/decoding costs work proportional to B; the depth scan is O(C) time and O(1) auxiliary state. Parsing allocates the complete graph plus nested parsing state. Typical parsing work grows with input size for these small values, but do not assert universal linear time for arbitrary numeric conversions, hooks and adversarial input. Validation costs O(R × K) for the ID checks, with expected efficient set membership; retained IDs and copied records occupy O(R × K) plus object overhead. Serializing traverses records and sorts small fixed-size key sets. Encoding and writing cost work proportional to O. Input bytes, decoded text, parser structures, validated records and output buffers may coexist at different points. These are analytical estimates, not measured timings or exact memory usage. File handle cleanup does not eliminate all allocated Python objects.

The total is bounded by 50 × 1,000 = 50,000. A maximum-length record `{"id":"abcdefghijklmnop","qty":1000}` occupies 36 ASCII bytes (16 fixed syntax + 16 ID + 4 quantity digits). The 50 records and 49 commas occupy 1,849 bytes. The surrounding summary syntax, including count, total and LF, adds 43 bytes, giving 1,892 bytes. This is attainable with 50 distinct 16-character IDs. The output cap of 4,096 is therefore defensive, not reachable by a valid default-contract batch. The injected smaller limit verifies the branch separately. The actual Python memory footprint can exceed these byte lengths substantially.

| Design | Benefit | Trade-off |
|---|---|---|
| `load` on a known small document | Simple file interface | Full materialization; no implicit raw byte cap |
| Bounded binary read + `loads` | Exact raw byte policy, explicit encoding | Holds raw bytes, text and decoded objects; suitable for small bounded files |
| `dump` directly to a file | Can emit pieces without a single large string | Partial output if serialization fails midway; use deliberate publication policy |
| `dumps` then encode/write | Validate output before creation; inspect exact bytes | Additional string/bytes memory |
| JSON array | One portable structured document | Standard-library load parses whole document |
| JSON Lines | Incremental record framing | Different contract; File 11 |
| CSV | Regular tabular exchange | Types/nesting require extra interpretation |

A byte cap limits some costs, not all resource consumption. Depth, collection count, string lengths, numeric magnitudes and total concurrency also matter. Apply budgets to the relevant boundary; do not use a length of decoded text as a substitute for raw byte length. Do not assume a size inspection remains true until open. For a larger arbitrary JSON array, use an appropriate incremental parser or change the producer contract; don't split by newline/comma. Performance profiling and production resource isolation belong to later modules.

## 13. Security, privacy and systematic debugging

Restrict paths and ownership as in 07.12, validate before side effects, avoid arbitrary execution and never accept a role field as proof of authorization. Model outputs and agent tool arguments require both schema validation and permission checks. Use synthetic fixtures and safe error categories rather than logging complete payloads or private values. `JSONDecodeError.doc` retains the source string; don't expose it. Do not use a broad handler returning `[]` when parsing fails; an error is not an empty batch. The integrated function propagates errors; the future CLI will map them to safe diagnostics and nonzero statuses.

| Symptom | Investigation | Remedy |
|---|---|---|
| FileNotFoundError | Check fixed filename and intended private directory | Report missing input; don't create it silently |
| PermissionError | Check authorized OS permissions | Report denial; don't bypass it |
| UnicodeDecodeError | Inspect small synthetic bytes and producer contract | Use declared encoding; don't ignore errors |
| JSONDecodeError | Inspect safe line/column, reduce to tiny fixture | Repair producer grammar; don't replace invalid input with empty data |
| Extra data | Look for multiple concatenated values | Choose one document or explicit record framing |
| Duplicate name | Identify producer ambiguity with synthetic example | Reject or use documented policy |
| TypeError on encode | Inspect Python type | Choose explicit encodable representation |
| NaN/Infinity | Inspect source calculation and numeric policy | Reject or deliberate domain-specific representation |
| Valid parse but wrong output | Check schema, bool/int, null/missing, ordering and duplicate IDs | Add independent negative test |
| FileExistsError | Check no-clobber policy | Preserve old output; choose authorized new name or replacement strategy |

Debug method: reproduce the failure, identify layer, write expected behavior, inspect relevant type or position, make a minimal fix, rerun failing and regression cases, record the reason. `strict=True` is not comprehensive strict JSON, `allow_nan=False` is not an input check, `sort_keys` isn't authentication, `ensure_ascii=False` is not encoding, `with` is not rollback, and syntax validity is not trust. Treat a write/close failure as unsuccessful publication; any incomplete artifact needs a caller-owned recovery policy. A future module will cover staging and wider production design in more depth.

## 14. Guided practical coding exercises

Perform each in a new scratch workspace. Predict first; run, change a fixture and explain. Record commands, expected and actual results, normal/negative cases and cleanup evidence.

### G1 — Nested record inspection

**Objective and prerequisites:** D1, D7; navigate nested data and check required values. **Fixture:** `{"batch":"001","orders":[{"id":"a","qty":2},{"id":"b","qty":0}],"note":null}`. Require an object with exactly these keys, a nonempty string batch, orders list and note present (null allowed). Validate orders using D7; compute count and total. Steps: parse, inspect types, validate outer shape, validate each record, aggregate. Expected batch `001`, count 2, total 2, note `None`. Remove note; reject. Replace a quantity with true; reject. Empty orders should yield zero; malformed syntax should raise JSONDecodeError. Hint: membership distinguishes absence from null. Acceptance: no hidden defaults or side effects, correct values and failure classification. Evidence: code, transcript and explanation.

### G2 — Formatting and file round-trip

**Objective and prerequisites:** D2–D3; measure bytes versus semantics. Fixture `{"name":"é","qty":2}` as a Python mapping. Write two new files, compact UTF-8 and ASCII-escaped compact UTF-8, each with LF. Serialize and encode before exclusive creation. Compare raw bytes and decoded values. Expected text `{"name":"é","qty":2}\n` (22 bytes) versus `{"name":"\u00e9","qty":2}\n` (26 bytes). Re-run and confirm existing targets are unchanged. Hint: `separators=(',', ':')` and `ensure_ascii`. Acceptance: both round-trip, lengths measured, no overwrite; verify closure. Evidence: exact synthetic bytes and command/output transcript.

### G3 — Strict decoder and schema

**Objective and prerequisites:** D5–D8; distinguish syntax, decoder policy and domain. Fixtures: `[{"id":"a","qty":1}]`, `[{"id":"a","qty":NaN}]`, `[{"id":"a","qty":1e400}]`, `[{"id":"a","qty":true}]`, `[{"id":"a","qty":1,"qty":2}]`. First parse then summarize. Catch specific syntax errors before broader ValueError; report controlled reason and stage. Expected first count 1 total 1; others reject respectively nonstandard number, integer tokens required, invalid qty, duplicate object member. Add a nested and escaped duplicate name. Hint: true parses normally. Acceptance: no invalid record reported as success; if using files preserve source and absent output on failure. Evidence: decision table, tests and stage explanation.

## 15. Independent programming exercises (without AI)

Write requirements, pseudocode and independent expected outputs before implementation. Documentation is allowed; no AI-generated solution until your own attempt and tests are complete. These are specifications, not solved assignments.

### I1 — Experiment configuration validator (foundation)

Implement a function accepting UTF-8 JSON bytes with exact fields `model`, `epochs`, `features`, `enabled`. Model and feature IDs follow D8, epochs exact int 1–20, features list 1–5 distinct identifiers, enabled exact bool. Input cap 1,024 bytes, max three open containers, repeated keys prohibited, integer tokens only; no BOM. Fixture `{"model":"baseline","epochs":3,"features":["age","score"],"enabled":true}` → accepted dictionary with these fields. Negative tests: missing features, duplicate feature, empty features, epochs true, 0, 21, repeated key, extra field, malformed syntax, oversize. Hint: separate parser checks from schema. Acceptance: no hidden defaults or side effects; valid round-trip; at least eight independently defined tests. Record normal/optimized results and explain which layer fails. Treat model names as data, not executable instructions.

### I2 — CSV-to-JSON bridge (intermediate)

Use prior CSV `id,qty` contract and fixture `id,qty\na,3\nb,0\nc,2\n`. Read with a real CSV parser, UTF-8, `newline=''`, validate exact header, row shape, ID, numeric lexical grammar and range before conversion; reject duplicates. Use 4,096-byte input and output caps, 50 rows maximum, fixed names in a private directory, fail-fast. Produce compact sorted-key UTF-8 JSON array with true integer quantities, terminal LF and exclusive creation after serialization/encoding. Expected `[{"id":"a","qty":3},{"id":"b","qty":0},{"id":"c","qty":2}]\n`, sum 5. Reject ragged rows, malformed quotes, duplicate headers/IDs, invalid qty, existing target. Hint: reuse the previous CSV schema logic rather than comma splitting. Acceptance: parse output independently, verify source bytes, no output on validation failure. Record test matrix, commands and a changed valid fixture. The full CLI project is later.

### I3 — Exact decimal interchange (challenge)

Define a separate schema `{"id":"a","amount":"12.30","currency":"INR"}`. Require amount string of ASCII digits and decimal point with exactly two fraction digits, whole part 1–5 digits, no leading zero except zero, range 0.00–99999.99. Use `Decimal` only after validation. IDs follow D8, currency must be INR. Input array of unique records; output object contains original records and total as a two-decimal string. Cap input/output at 2,048 bytes, records at 20, nesting at four; reject BOM, duplicates, nonstandard constants and wrong fields. For distinct IDs with amounts 12.30, 0.05 and 0.10, total is `"12.45"`. Reject numeric amount instead of string, missing currency, `"1.2"`, `"01.20"`, `"NaN"`, negative amount, duplicate ID and malformed document. Hint: validate lexical form before Decimal conversion; use explicit fixed-scale formatting. Accept exact output semantics, no accidental overwrite, source unchanged; add a boundary test for maximum amount and an independent sum oracle. Record tests and explain why default float isn't an exact money representation. Full monetary business and rounding policies are beyond this exercise.

## 16. Integrated mini-project — JSON batch quality report

**Problem:** A controlled warehouse export supplies a JSON batch. Build a reusable report generator that detects invalid inputs without producing a misleading partial success. The project consolidates JSON processing; it is not the module's later CSV-to-JSON CLI project.

**Prerequisites:** all demonstrations and exercises through I2. **Stack:** Python 3.13, json, pathlib, tempfile, unittest. **Workspace:** private scratch; no external services. Create a learner workspace with `report.py`, `test_report.py`, a README and synthetic fixtures. No changes to canonical tree. **Input schema:** exact object keys `batch`, `orders`; batch ID follows D8; orders list follows D8 record policy; 4,096 raw bytes, 50 records, four container levels, integer token policy, no BOM/repeated names. **Output schema:** `batch`, `count`, `orders`, `total_qty`; compact sorted keys, UTF-8 LF, max 4,096 bytes. Fixed filenames `batch.json`, `report.json`, exclusive output after full validation. All failures propagate with safe controlled reasons; no recoverable record skipping. Source remains unchanged. No claim of crash-proof publication.

Fixture:

```json
{"batch":"run1","orders":[{"id":"a","qty":3},{"id":"b","qty":0},{"id":"c","qty":2}]}
```

Expected output (with terminal LF):

```json
{"batch":"run1","count":3,"orders":[{"id":"a","qty":3},{"id":"b","qty":0},{"id":"c","qty":2}],"total_qty":5}
```

Architecture: acquisition → strict parser → pure batch validator → pure aggregation → serialization/size check → exclusive publication. Write the interface contract before implementation. Implement and test parser first, then domain checks, then output. Keep I/O in the boundary function; no import-time side effects. Record decisions: batch rejection versus quarantine (this project rejects whole batch); string IDs; explicit numeric policy; no-overwrite; input and output budgets. Compare with JSONL or a database conceptually, not by implementing those yet.

| Acceptance test | Expected behavior |
|---|---|
| Sample | Exact bytes, count 3 total 5; source bytes equal |
| Empty orders | Count and total zero |
| Max 50 distinct records, qty 1000 | Count 50 total 50,000 |
| Missing/extra top-level key or invalid batch | Reject before output |
| Duplicate name (including escaped duplicate) | Reject document |
| Duplicate ID, bool qty, null, out-of-range qty | Reject entire batch |
| Invalid UTF-8/BOM, trailing data, nonstandard number | Reject before output |
| Byte/depth/record limits | Exact boundary accepted at relevant parsing layer; over-limit rejected |
| Existing output | FileExistsError; preserve bytes |
| Missing file | FileNotFoundError; no output |

Test normal and optimized modes. Deliver working code, fixtures, test transcript, README (purpose/setup/commands/schema/errors/limitations), decision record and an independent explanation. Do not count a written plan as implementation. Review whether a later invalid record could publish partial results; explain why direct exclusive write is not crash durability. Stretch: implement a second strict valid summary with an additional numeric measurement only after specifying its finite/magnitude policy; keep it separate from the original contract. No full solution is provided: produce it independently.

## 17. Real-world engineering applications and downstream integration

| Discipline | Example and transferable skill |
|---|---|
| Software/backend | API request/response bodies; parse then validate; separate permissions |
| Data engineering | Convert tabular records to typed events; schema contracts and count reconciliation |
| DevOps/SRE | Small machine-readable configuration or diagnostic reports; failure visibility |
| ML/MLOps | Experiment settings, feature metadata, evaluation metrics; numeric precision and reproducibility |
| GenAI/agents | Structured model output and tool arguments; validate independently and enforce authorization |
| AI infrastructure | Bounded usage/configuration metadata; reject malformed inputs before resource use |

JSON is useful for metadata and interoperable small documents, not every data problem. Large tensors and model weights require suitable binary formats and artifact verification. Columnar data formats and databases offer different trade-offs; do not serialize large arrays merely because JSON is familiar. File 10 teaches bounded streaming, File 11 JSONL, then CLI and reporting. The module project combines CSV parsing, JSON serialization and safe failure behavior. Stage projects for expense ledgers, data-quality pipelines, log processing and reusable validation libraries reuse these same contracts; do not assume their complete implementation is available yet.

## 18. AI-assisted coding verification and reproducible evidence

If an assistant generates a parser, manually trace its data path. Verify source references and installed version. Ask what the program actually accepts, not what the comments claim. Check for broad `except`, silent defaults, duplicate loss, bool/int mistakes, unbounded reads, unsafe `w`, arbitrary path access and missing tests. Create an independent holdout fixture first. Deliberately modify only your local scratch copy to replace `xb` with `wb`, remove duplicate checking, or weaken the depth condition. The relevant tests must fail. Restore the code, rerun all tests and inspect unchanged source/old destination. Never weaken tests or mock away the behavior under evaluation. Do not run unreviewed commands or install suggested packages. Explain each change without AI.

Evidence template (local teaching template, not an official shared standard):

| Item | Record your result |
|---|---|
| Date, interpreter, OS, command | |
| Input fixture and contract version | |
| Expected output and reason | |
| Actual output / exception category | |
| Test result, negative and boundary cases | |
| Input/output preservation, cleanup | |
| AI assistance used and independently verified changes | |
| Limitations, remediation and rerun evidence | |

Keep evidence synthetic/redacted. A test pass is evidence for observed cases, not proof of universal safety. No learner mastery is assumed.

## 19. Knowledge assessment and mastery verification

Answer independently before reviewing the cues. For code questions, execute a small demonstration. Score one point per correct explanation, not memorized keywords.

| # | Question | Answer cue (review after attempt) |
|---:|---|---|
| 1 | Serialization vs encoding? | Data to representation vs text to bytes. |
| 2 | `load` vs `loads`? | File-like input vs supplied document. |
| 3 | `dump` vs `dumps` return? | None vs str. |
| 4 | Can JSON have a top-level null? | Yes; schema may forbid it. |
| 5 | Why not split JSON by commas? | Nested and quoted delimiters. |
| 6 | What happens to tuples? | Arrays; decoded lists. |
| 7 | Why require string dictionary keys? | Coercion can collide and lose meaning. |
| 8 | Why is 2^53+1 risky across systems? | Binary64 cannot represent that integer exactly. |
| 9 | Why parse decimals differently? | Binary approximation; explicit precision/scale contract. |
| 10 | Does `allow_nan=False` reject input? | No, encoder option. |
| 11 | Why does `parse_constant` not reject `1e400`? | Standard number token parsed via float callback. |
| 12 | How detect duplicate names? | Pairs hook before dict collapse. |
| 13 | Why not use `strict=True` alone? | Only control-character policy inside strings. |
| 14 | Missing vs null vs zero? | Distinct application states. |
| 15 | Why exact int check? | bool is int subclass. |
| 16 | Why byte limit before parsing? | Bound acquisition and parser input; text length is different. |
| 17 | Why string-aware depth scan? | Brackets inside strings are not containers. |
| 18 | Why pre-serialize and use `xb`? | Catch encoding/serialization failure before create; prevent overwrite. |
| 19 | Does `with` guarantee atomic output? | No, closes resources; no rollback/durability. |
| 20 | Does valid JSON authorize an action? | No; validate domain and permissions separately. |

**Provisional lesson gate:** at least 16/20 explanations correct AND all critical practical checks: D1–D8 predictions and actual results recorded; T1 passes normal and optimized modes; independent I1–I3 and mini-project completed with negative and boundary tests; duplicate keys and nonstandard numbers rejected; bool and wrong schema rejected; exact byte/depth bounds demonstrated; source/existing destination preserved; independent code walkthrough and no-AI modification defended. Critical failures cannot be averaged away. If blocked, isolate the failing prerequisite, repair, rerun tests and repeat teach-back after a delay (suggested next day and one week). Record status as not started/in progress/blocked/passed with observed evidence. Formal module governance takes precedence over this local gate.

**Next learning file:** `10-streaming-files-line-by-line-and-large-file-safety.md`. You should be able to explain why taking a file object does not imply bounded memory before proceeding. JSONL is subsequent, not a shortcut for arbitrary JSON arrays.
