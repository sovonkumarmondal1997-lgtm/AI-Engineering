# Pickle, Marshal and Shelve Risks

**Discipline:** Python Programming & DSA  
**Stage:** Programming & Computational Thinking  
**Category:** C02 — Practical Python and Data Processing  
**Module:** 15 — Bytes, Binary Data and Advanced Text Processing  
**Subcategory:** SC03 — Serialization, Encoding and Compression Safety  
**Topic:** 06 | **Scheduled file:** 65/88 (category), 07/16 (module)  
**Baseline:** Python 3.13; standard library only  
**Suggested study time:** 2–3 focused hours plus independent practice (adjust to mastery)

## 1. Purpose, prerequisites and learning path

You already know how to turn text into bytes, inspect binary records, and reconstruct text across chunk boundaries. Now consider a program that needs to remember a collection of Python objects after it exits. How can it represent those objects on disk? More importantly, what happens when another program reads the representation?

This lesson teaches Python-specific serialization and persistence, not merely the syntax of three modules. Its central engineering distinction is between **representing data** and **reconstructing executable Python objects**. An object reconstruction operation can perform work before returning a value to your application. Consequently, checking the returned value is too late to prevent unsafe reconstruction.

**Non-negotiable safety rule:** Never unpickle, unmarshal, or open a shelf supplied by an untrusted or potentially tampered-with source. All pickle, marshal and shelve examples in this lesson use tiny objects created by the same program in memory or in a new private temporary directory. Do not substitute downloads, attachments, model checkpoints, user input or existing database files. Do not construct or execute attack payloads.

### 1.1 Prerequisite diagnostic

| Prerequisite | Before starting, explain or demonstrate |
|---|---|
| C01 core data types and identity | `list`, `dict`, `tuple`, `set`, `bytes`; equality versus `is`; mutable references |
| Module 06 — validation and cleanup | Explicit checks, narrow exception handling, `with`, ownership of resources |
| Module 07.04 — JSON | Convert a dictionary to JSON and back; distinguish parsing from validation |
| Module 07.05 and 15.01 | Encode a string, measure bytes and inspect hex |
| Module 14.09 and 14.12 | Temporary directories; difference between digest and authentication |
| Module 15.02 and 15.09 | Framing, declared lengths, byte limits and strict UTF-8 |

If any check fails, revisit the corresponding lesson and repeat a small exercise before continuing. A basic understanding of classes is enough here: an instance is an object associated with a class that defines its behavior. Advanced reduction hooks, descriptors and object lifecycle internals belong to Module 13; hardened security belongs to Module 17.

### 1.2 Outcomes and progression

By the end you should be able to:

- Explain serialization, persistence, object identity and reconstruction.
- Choose appropriate pickle protocols for explicitly trusted internal workflows and explain why this does not make the data safe.
- Use `dump`, `dumps`, `load`, `loads` for trusted, self-generated fixtures, and distinguish file handles from in-memory bytes.
- Explain marshal's interpreter-specific role, limitations and the Python 3.13 `allow_code` option.
- Use a small private shelf, predict mutation behavior, and close it correctly.
- Reject prohibited formats at an external boundary without touching their contents.
- Parse bounded UTF-8 JSON using a narrow, documented schema and test invalid inputs independently.
- Document compatibility, provenance, resource budgets and migration choices.

Study in order: theory → predict each demonstration → execute → change one input → guided code and tests → independent exercises → mini-project → mastery review. All displayed outputs are expected outputs; collect your own observed results. Use `python --version` and `python -c "import sys; print(sys.executable)"` to record the interpreter. Run each demonstration as a separate script in a private scratch directory, not in your curriculum source tree. No external packages, network or paid resources are necessary.

## 2. Serialization from first principles

### 2.1 Why objects do not simply live on disk

A Python variable refers to an object in a running process. A list may contain references to other objects, and two variables may refer to the same list. A memory address is not a portable representation of that list: it is meaningful only in the relevant process and lifetime. To save the information, a program needs a format and a reconstruction rule.

| Term | Meaning |
|---|---|
| Serialization | Convert an object or data structure to a representation for storage or transfer |
| Deserialization | Interpret that representation and construct corresponding values or objects |
| Persistence | Keep information beyond the lifetime of one program execution |
| Protocol | Rules for interpreting a representation; pickle protocols are format versions |
| Schema | Application-level rules defining fields, types, ranges and relationships |
| Object graph | Objects plus references between them, including shared references and cycles |
| Trust boundary | A point where data from another principal or less trusted component enters a system |
| Provenance | Evidence about who produced an artifact and how it reached the consumer |

```text
Python values / object graph
        |
        | serializer (format and version)
        v
 bytes or text representation  ---> file / transport / store
        |
        | deserializer (format, version, reconstruction policy)
        v
 reconstructed values / object graph
        |
        | application validation
        v
 domain values
```

For passive data formats, schema validation is a necessary step after parsing. For Python object reconstruction, the deserializer itself can perform unsafe actions before validation. The trust decision must precede it.

### 2.2 Do not confuse related operations

| Operation | Purpose | Reversible? | Does it authenticate the producer? |
|---|---|---|---|
| Serialization | Represent data or objects | Within the supported contract | No |
| Character encoding | Map text to bytes | For valid supported text | No |
| Compression | Reduce representation size where possible | Lossless compression, yes | No |
| Encryption | Protect confidentiality | With the appropriate key | Not by itself; authenticated encryption also checks integrity/authenticity |
| Hashing | Produce a fixed-size digest | Not a reversible encoding | No, an unkeyed digest alone does not identify the producer |
| HMAC | Authenticate bytes with a shared secret | Not an encoding | For holders of the secret, under the relevant trust assumptions |

A `.pkl` extension is a name, not a safety guarantee. A compressed pickle remains pickle when expanded. Base64 (next lesson) can wrap arbitrary bytes without changing their trustworthiness. A file copied from a known directory can be unsafe if another principal can write there. A matching digest downloaded from the same untrusted location can be replaced along with the file.

### 2.3 JSON versus object graphs

JSON represents a tree of data values. It has no native reference identity, cycles, arbitrary Python class instances, tuples, sets or raw bytes. Some values can be explicitly mapped into a JSON-compatible schema. For example, a tuple may become a list and a set may become a sorted list of strings if the receiving contract defines that representation. It is not sufficient to call `str()` on unknown objects: the result loses type and may expose secrets.

**Example 1 — value equality does not preserve reference identity.**

```python
import json
import pickle

shared = [7]
original = {"left": shared, "right": shared}
pickled = pickle.dumps(original, protocol=4)
restored = pickle.loads(pickled)  # only bytes generated immediately above
json_text = json.dumps(original)
json_value = json.loads(json_text)
print(restored == original)
print(restored["left"] is restored["right"])
print(restored["left"] is shared)
print(json_value["left"] is json_value["right"])
```

Expected:

```text
True
True
False
False
```

The original contains two references to one list. Pickle records the sharing and reconstructs a new list that both restored entries refer to. JSON writes two arrays and builds two separate lists. Equality checks values; identity checks whether references designate the same object. Do not interpret the third result as a general guarantee that all reconstructed objects have new identities (immutable singleton values are a counterexample).

## 3. Pickle: Python object serialization

### 3.1 Four core functions

| Function | Input | Result |
|---|---|---|
| `pickle.dumps(obj, protocol=...)` | Python object | Serialized `bytes` |
| `pickle.loads(data)` | Trusted pickle bytes-like object | Reconstructed object |
| `pickle.dump(obj, file, protocol=...)` | Object and writable binary file | Writes representation; returns `None` |
| `pickle.load(file)` | Trusted readable binary file | Reconstructs one object |

`dumps` and `loads` work on an in-memory representation. `dump` and `load` operate on file-like objects (use binary modes). The reader recognizes the pickle protocol; it does not need a protocol parameter. Neither file variant is automatically a bounded or transactional operation. Writing a failed serialization directly to an important destination may leave partial output.

**Example 2 — memory and file APIs.**

```python
import io
import pickle
from pathlib import Path
from tempfile import TemporaryDirectory

record = {"id": 1, "tags": ("lab", "local")}
blob = pickle.dumps(record, protocol=4)
print(type(blob).__name__, pickle.loads(blob) == record)
with io.BytesIO() as stream:
    pickle.dump(record, stream, protocol=4)
    stream.seek(0)
    print(pickle.load(stream)["tags"])
with TemporaryDirectory() as directory:
    path = Path(directory) / "self-made.pkl"
    with path.open("xb") as writer:
        pickle.dump(record, writer, protocol=4)
    with path.open("rb") as reader:
        print(pickle.load(reader)["id"])
    print(reader.closed)
```

Expected:

```text
bytes True
('lab', 'local')
1
True
```

The directory belongs to the program and the file is exclusively created. The loader never accepts a caller-supplied path. `seek(0)` returns the in-memory binary stream to its start after writing. The file context closes the handle; the outer context removes the scratch directory. Closing does not prove crash durability.

### 3.2 Protocol versions and compatibility

| Protocol | Historical introduction | Why it matters |
|---|---|---|
| 0 | Original human-readable-style protocol | Historical compatibility; not a safe interchange format |
| 1 | Early binary protocol | Older representation |
| 2 | Python 2.3 | More efficient representation of certain object types |
| 3 | Python 3.0 | Explicit bytes support; Python 2 cannot read it |
| 4 | Python 3.4 | New framing and support for larger objects and more types |
| 5 | Python 3.8 | Out-of-band buffer support and improvements to in-band serialization |

On Python 3.13, `pickle.DEFAULT_PROTOCOL` is 4 and `pickle.HIGHEST_PROTOCOL` is 5. Query these constants rather than assuming future versions use the same defaults. Protocol 5 is not automatically faster for your workload and is not a secure version. The target reader must support the chosen protocol. The classes, import paths, dependencies and reconstruction behavior must also remain compatible. A protocol version is not the version of your application schema.

**Example 3 — explicit protocol selection and shared version constants.**

```python
import pickle

print(pickle.DEFAULT_PROTOCOL, pickle.HIGHEST_PROTOCOL)
value = {"id": 1}
for protocol in (0, 1, 2, 3, 4, 5):
    data = pickle.dumps(value, protocol=protocol)
    print(protocol, pickle.loads(data) == value)
```

Expected on Python 3.13:

```text
4 5
0 True
1 True
2 True
3 True
4 True
5 True
```

This is a same-interpreter test, not proof of compatibility with six different interpreter versions. For an actual migration, test in every supported source and destination environment with approved fixtures. Protocol `-1` selects the highest available protocol; explicitly selecting a version makes a deployment decision easier to review.

### 3.3 How reconstruction works

Pickle is not a simple dump of raw RAM. Conceptually the producer walks the object graph, emits instructions for reconstructing objects, and tracks previously visited objects in a memo. The reader interprets the stream and maintains a corresponding reconstruction state. That explains why shared references and some recursive structures can be represented. An ordinary class instance often requires its class definition to be importable at the same qualified name. The class's code is not generally bundled with the instance.

**Example 4 — a tiny cycle from trusted local data.**

```python
import pickle

items = []
items.append(items)
restored = pickle.loads(pickle.dumps(items, protocol=4))
print(len(restored))
print(restored[0] is restored)
```

Expected:

```text
1
True
```

A naive recursive walker that assumes a tree would repeatedly revisit this object. Pickle tracks identity. JSON's default encoder detects circular references and rejects them; it cannot represent the cycle as ordinary JSON. Cycles matter for memory accounting, validation and debugging. Do not use uncontrolled recursive examples to explore resource limits.

### 3.4 Object support and limitations

Common built-in numbers, strings, bytes, lists, tuples, sets and dictionaries can be serialized when their contents are supported. Many custom instances can be reconstructed if the relevant class remains available. Top-level functions and classes are normally referred to by name, not by a bundled copy of their implementation; local functions, lambdas and live handles generally cannot be pickled using standard pickle. Open files, active sockets and locks have process-specific resources that do not become portable merely because you want to save them. Explicitly design a persistent representation of the information needed to recreate the resource instead.

A benign operation inspection can illustrate the instruction-based representation without reconstructing it. `pickletools.genops` yields operation metadata from a stream; `pickletools.dis` produces a human-readable disassembly. Neither is a general-purpose safety verdict, and even inspection of unknown data has resource and parser risks. Only inspect the small self-generated sample here.

**Example 5 — inspection without loading.**

```python
import pickle
import pickletools

blob = pickle.dumps({"id": 1}, protocol=4)
names = [op.name for op, arg, offset in pickletools.genops(blob)]
print(names[0], names[-1])
print("SETITEM" in names)
```

Expected:

```text
PROTO STOP
True
```

The operation names demonstrate a representation, not a safe whitelist. Do not build a detector that blesses unknown pickle data based on these names. Do not use `python -m pickle` on external artifacts: it reconstructs objects. Protocol 5 can describe external buffers using `PickleBuffer`, a producer callback and a consumer `buffers` iterable. These buffers are part of the artifact's trust and lifetime contract. Avoid assuming zero copies: the data types, transport and receiving implementation determine copy behavior. The deeper buffer API is optional later performance work.

### 3.5 Failure, trailing bytes and trust

Pickling can raise `PicklingError` or other exceptions such as `TypeError`; unpickling can raise `UnpicklingError`, `EOFError`, import/attribute failures and others. An exception is not a rollback of side effects. Pickle `loads` accepts one representation and ignores trailing bytes; `load` can be called repeatedly on a trusted stream when a protocol explicitly defines multiple representations. There is no application-level integrity or schema validation from this behavior. A length cap or a successful round-trip does not establish safe deserialization.

**Example 6 — controlled empty input and framing awareness.**

```python
import pickle

blob = pickle.dumps(17, protocol=4)
print(pickle.loads(blob + b"tail"))
try:
    pickle.loads(b"")  # empty local fixture, not external data
except EOFError:
    print("empty fixture rejected")
```

Expected:

```text
17
empty fixture rejected
```

For authorized internal data, distinguish I/O failure, incompatibility, corruption and schema mismatch. Do not automatically try a different object deserializer after an error. Do not retry repeatedly or repair a corrupt artifact in place. Generate to a private staging location and publish only after a controlled writer succeeds. More complete crash-consistency and deployment guarantees belong to subsequent modules.

## 4. Marshal: an interpreter-oriented format

### 4.1 What it does and what it is not

The interpreter needs a representation of compiled module information. CPython's `.pyc` cache contains version-related header information and serialized code data; `marshal` supports this internal need. It is not a stable general-purpose file-format specification and should not be chosen as a database or service-exchange format. It is also not the entire `.pyc` file format. Do not load or execute unknown `.pyc` artifacts.

Marshal supports several built-in scalar and container types, including numbers, strings, bytes, tuples, lists, dictionaries and sets. It does not generally reconstruct arbitrary user-defined instances. Code objects can be supported, but they are tied to interpreter versions and are not interchangeable simply because the marshal format version is the same. Loading a code object is distinct from executing it; that distinction does not make hostile marshal bytes safe to parse.

| API | Behavior |
|---|---|
| `marshal.dumps(value, version, allow_code=False)` | Produce bytes for supported values (version is optional positional argument) |
| `marshal.loads(data, allow_code=False)` | Read a value from trusted bytes; ignores extra bytes |
| `marshal.dump(value, file, version, allow_code=False)` | Write to a binary file; failed writes may contain unusable data |
| `marshal.load(file, allow_code=False)` | Read one value from a trusted binary file |
| `marshal.version` | Current writer format version |

The `allow_code` keyword was introduced in Python 3.13. `False` excludes code objects, but **does not turn marshal into a safe deserializer**. Its parser is not designed to safely accept hostile bytes. Do not attempt to work around the restriction on older versions by accepting arbitrary inputs. Python 3.13 uses marshal format version 4. Different versions can change supported types and representation; do not equate this number with a pickle protocol.

**Example 7 — simple trusted values, byte and file APIs.**

```python
import io
import marshal

value = {"id": 7, "coords": (2, 3), "blob": b"AB"}
encoded = marshal.dumps(value, marshal.version, allow_code=False)
print(marshal.version)
print(marshal.loads(encoded, allow_code=False) == value)
with io.BytesIO() as file:
    marshal.dump(value, file, allow_code=False)
    file.seek(0)
    print(marshal.load(file, allow_code=False)["coords"])
try:
    marshal.dumps(object(), allow_code=False)
except ValueError:
    print("unsupported object")
```

Expected on Python 3.13:

```text
4
True
(2, 3)
unsupported object
```

Use only this harmless local fixture. The failing operation is serialization of an unsupported ordinary object, not parsing hostile data. Invalid input can produce `EOFError`, `ValueError` or `TypeError` among other errors; there is no safe external recovery procedure that simply retries the parser. When a writer fails, discard the staged output. Do not use `marshal` as a shortcut to make JSON or pickle faster; benchmark only after choosing a format that satisfies the trust and compatibility contract.

## 5. Shelve: persistent Python mappings

### 5.1 Abstraction and lifecycle

A shelf is a dictionary-like interface for storing Python values beyond a process lifetime. String keys map to pickled values in a database backend provided through `dbm`. It is not a relational database and does not supply SQL queries, schema constraints, cross-record transactions or general concurrent write safety.

```text
shelf["key"] = python_object
    -> serialize value using pickle
    -> encode string key
    -> store key/value in dbm backend
shelf["key"]
    -> retrieve stored bytes
    -> reconstruct Python object using pickle
```

The reconstruction step on lookup is the reason shelf values share pickle's risks. Do not open an untrusted shelf even in read-only mode. Backend files also have their own parsers. The filename is a base name; the backend can add extensions or produce several files. Copying one guessed filename is not a reliable backup.

| `shelve.open` parameter | Meaning |
|---|---|
| `filename` | Base path in a trusted private directory |
| `flag='c'` | Open read/write, create if absent |
| `flag='r'` | Read-only, existing store |
| `flag='w'` | Read/write, existing store |
| `flag='n'` | Create a new empty store, potentially replacing existing data; never use on important paths casually |
| `protocol=None` | Use pickle's default protocol |
| `writeback=False` | Store on explicit assignment, not by tracking changes to fetched objects |

Use `with` or explicit `close()`; `sync()` writes cached values where applicable and asks the backend to synchronize if possible. It does not promise atomic commits or power-loss durability. Avoid simultaneous reader/writer use; multiple read-only opens can be supported, but a single writer needs exclusive access. Backend portability, key/value size limits and corruption behavior vary. Do not use a shelf as a shared service database.

**Example 8 — the mutable-value pitfall.**

```python
import shelve
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "self-made-shelf"
    with shelve.open(path, flag="c", writeback=False) as db:
        db["counts"] = [1]
        db["counts"].append(2)
        print(db["counts"])
        counts = db["counts"]
        counts.append(3)
        db["counts"] = counts
        print(db["counts"])
    with shelve.open(path, flag="r") as db:
        print(db["counts"])
```

Expected:

```text
[1]
[1, 3]
[1, 3]
```

Trace: the first assignment stores a representation of `[1]`; the next lookup reconstructs a list, appends to that temporary list and does not write it back. The later explicit assignment persists `[1, 3]`. This is not the behavior of an ordinary in-memory dictionary containing a list. Use explicit read–modify–write for local single-owner work, while recognizing it is not a transactional multi-user update.

**Example 9 — writeback trade-off.**

```python
import shelve
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "cached-shelf"
    with shelve.open(path, flag="c", writeback=True) as db:
        db["events"] = []
        db["events"].append("ready")
        db.sync()
    with shelve.open(path, flag="r") as db:
        print(db["events"])
```

Expected:

```text
['ready']
```

`writeback=True` caches accessed entries and writes them back at synchronization or closure. Even entries that were read but not changed may be cached and rewritten. For K entries of average reconstructed size S, cached memory can grow on the order of K × S plus object/cache overhead; this is a conceptual estimate, not a measurement. A long-running service with millions of keys is a poor fit. `writeback=False` is generally clearer for small trusted stores. A context manager guarantees an ordinary cleanup attempt, not rollback if the body raises, and not guaranteed successful disk writes if close fails. Keep fixture data tiny and delete only the directory created by the lab.

## 6. Trust boundaries and safe format decisions

### 6.1 Why object reconstruction is different from ordinary parsing

Imagine two separate trust domains: a developer-controlled program and a public upload service. Both might receive a byte sequence that appears to describe a dictionary. An object loader can invoke reconstruction behavior, import code and instantiate objects before giving the caller its result. A malicious producer can exploit this capability to run arbitrary code with the privileges of the loading process. Checking `isinstance(result, dict)` afterwards cannot reverse actions that already happened. A similar risk applies to shelf access because it reconstructs pickled objects.

Marshal has a different purpose and different hazards; it is not a safe general-purpose parser for malformed or hostile data. Do not claim that marshal necessarily executes code objects as part of loading; parsing untrusted data and later executing a code object are distinct hazards.

```text
External bytes
    |
    +-- format not on data-only allowlist --> reject, no object loader
    |
    +-- explicitly allowed data format
            |
            +-- bound input --> parse --> validate schema --> domain operation
```

Keep trusted object persistence in a different code path from public data ingestion. Do not offer a user-controlled `trusted=True` switch, a filename-based trust rule, a magic-byte-based approval rule or a catch-and-fallback strategy. A prefix can identify a candidate format but cannot certify its producer. Do not rely on a blacklist of pickle operations or a restricted unpickler as a general safety guarantee. Access controls, signature verification, dependency hygiene, isolation and least privilege are useful layers for genuinely approved internal workflows; they do not justify loading unknown artifacts.

### 6.2 Provenance, integrity and authorization

| Situation | Decision |
|---|---|
| Self-generated tiny fixture in a new private directory | Allowed for the controlled object-persistence labs |
| Public `.pkl` file, with a checksum from the same website | Reject object loading; checksum alone does not authenticate origin |
| Shelf supplied by another user | Reject opening; read-only mode does not remove reconstruction risks |
| Unknown `.pyc` or marshal artifact | Reject loading or execution |
| Signed artifact from an approved build service | Verify authorized producer, authenticated bytes, version, dependencies, revocation/freshness policy and environment; only load if the entire trust contract permits it |
| External JSON file | Permit only through explicit byte, syntax and schema limits; not automatically authorized or trustworthy |
| Unknown model weights/checkpoint | Reject unsafe object loaders; require an approved format and artifact-provenance policy |

An HMAC can authenticate bytes to parties sharing a protected key, and a signature can verify possession of an authorized signing key. Neither confirms that the producer's dependencies or code are free of vulnerabilities. An approved signer could itself be compromised. Signatures must cover the actual bytes consumed, including any separately transported buffers and format/version context. Do not verify one pathname and then reopen a possibly replaced pathname; verify and consume the same protected representation. Key handling and signature infrastructure are later security topics. An unkeyed SHA-256 checksum may detect accidental corruption when compared with a previously trusted expected value; it is not proof of who produced the file.

### 6.3 Format selection

| Need | Candidate | Constraint |
|---|---|---|
| Portable configuration or event records | JSON, JSONL or TOML as appropriate | Explicit schema, finite sizes, compatible numeric/encoding rules |
| Fixed-width wire or telemetry records | Documented binary format (`struct`) | Version, length, byte order and validation |
| Local durable structured storage | SQLite | Parameterized queries, schema, transactions, backups and resource ownership |
| Temporary internal Python object snapshot | Pickle, if truly authorized | Same trust domain, compatible protocol/classes, controlled artifact lifetime |
| Interpreter cache | Marshal as used by interpreter tooling | Version-bound; not a general data interchange API |
| Small trusted local mapping | Shelve | One owner, backend-dependent portability, no external stores |
| Model tensors and metadata | Approved data-oriented tensor format plus validated metadata | Verify format-specific parser limits, artifact origin, shapes, dtypes and resource budgets |

JSON parsing itself does not run arbitrary Python reconstruction instructions, but it can allocate memory, consume CPU or deliver dangerous strings to subsequent code. Treat returned values as data, never commands. An application-defined hook can itself execute code; only use reviewed, narrowly scoped hooks. `eval` is not a JSON parser. Valid syntax does not establish business correctness. CSV formula injection, SQL injection and HTML escaping are separate downstream concerns.

### 6.4 Migration instead of format guessing

A safe migration begins with an inventory of trusted producer, exact versions, storage backend, format, schema and retention requirement. If provenance is missing, do not load to discover the contents; ask the authorized producer to export data from its controlled environment. For a legitimately trusted legacy store, a controlled migration can read with its compatible environment, explicitly map supported values to a new schema, validate the result, and publish a separate data-oriented artifact. Keep original files unchanged, compare counts and known-answer records, and retain the approved rollback plan. Never design a universal converter that accepts arbitrary pickle files. If a source cannot be safely read, the migration is blocked, not a reason to bypass controls.

## 7. Guided practical coding — Bounded JSON Record Importer

### 7.1 Problem and contract

You maintain a service that receives tiny catalog records. The old internal tool used Python-specific storage, but the new external interface must only accept an explicitly declared JSON format. The caller provides a format label and a byte sequence; both are untrusted. The label is a policy selector, not proof of actual format or provenance. This example does not implement the legacy reader; its import boundary has no unsafe object loader at all.

Contract for one record:

| Field/constraint | Rule |
|---|---|
| Format selector | Exactly `json`; all other labels rejected |
| Input type | Exact `bytes` (no implicit conversion of an arbitrary object) |
| Byte budget | At most 512 bytes, checked before UTF-8 decoding |
| Encoding | UTF-8, strict; no BOM (a BOM decoded into text is rejected by JSON parsing) |
| Object shape | Exactly `version`, `id`, `label`, `tags`; no duplicate keys |
| `version` | Exact integer 1; Boolean is not accepted |
| `id` | Exact integer in 1–1000 inclusive |
| `label` | Nonempty string, at most 32 code points and 64 UTF-8 bytes; reject Unicode control characters in category `Cc` and lone surrogates (category `Cs`) |
| `tags` | List of 0–4 unique strings, each 1–12 characters from ASCII lowercase letters and digits |
| Numbers | No floating point or non-finite constants; integer token limited to 4 digits excluding sign |
| Output | A new ordinary dictionary containing validated fields; label preserved without implicit normalization |
| Failure | `ValueError` for unsupported format, invalid content or size; `TypeError` for wrong byte type; no partial result |

The field and size limits are deliberately small instructional choices, not universal production thresholds. The format rejects floats because its domain has no float fields. Duplicate keys must be rejected before a normal dictionary discards their occurrence. An exact type check rejects `True` where an integer is required (`bool` is a subclass of `int`). No automatic strip, casefold or NFC is applied to identity-bearing labels; later applications may define a separate comparison key as taught in Topic 03. No claim of confusable or bidirectional-display safety is made.

### 7.2 Implementation plan and invariant

1. Check the format selector before processing the payload. Reject all unsupported formats without attempting detection or fallback.
2. Check input type and byte length before decoding.
3. Decode strict UTF-8 and parse JSON. Supply a duplicate-rejecting hook, a bounded integer converter and reject unsupported numeric token types.
4. Validate the object and every field. A syntactically valid JSON array, `null`, or extra field is a domain error.
5. Return only a validated record. The caller owns storage and publication; no side effect is performed by this function.

Invariant: whenever the function returns normally, the returned dictionary satisfies all fields of the contract. On any invalid input, there is no returned domain record and no write. The caller may classify the failure, but cannot pretend it was a successful import.

### 7.3 Implement the importer

Save the following block as `safe_record.py` in your scratch workspace. No package install is required. `object_pairs_hook` receives key-value pairs before construction of a dictionary; `parse_int`, `parse_float` and `parse_constant` provide controlled conversion policies. The code uses no pickle, marshal or shelve import and has no fallback branch.

**Example 10 — guided implementation.**

```python
import json
import string
import unicodedata

MAX_BYTES = 512
FIELDS = {"version", "id", "label", "tags"}
TAG_CHARS = frozenset(string.ascii_lowercase + string.digits)


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate JSON key")
        result[key] = value
    return result


def bounded_integer(token):
    if len(token.removeprefix("-")) > 4:
        raise ValueError("integer token too long")
    return int(token)


def reject_number(token):
    raise ValueError("unsupported JSON number")


def validate_record(value):
    if type(value) is not dict or set(value) != FIELDS:
        raise ValueError("invalid record fields")
    version = value["version"]
    item_id = value["id"]
    label = value["label"]
    tags = value["tags"]
    if type(version) is not int or version != 1:
        raise ValueError("unsupported record version")
    if type(item_id) is not int or not 1 <= item_id <= 1000:
        raise ValueError("invalid record id")
    if type(label) is not str or not 1 <= len(label) <= 32:
        raise ValueError("invalid label length or type")
    if any(unicodedata.category(c) in {"Cc", "Cs"} for c in label):
        raise ValueError("invalid label character")
    if len(label.encode("utf-8", errors="strict")) > 64:
        raise ValueError("label byte limit exceeded")
    if type(tags) is not list or len(tags) > 4:
        raise ValueError("invalid tag list")
    for tag in tags:
        if (type(tag) is not str or not 1 <= len(tag) <= 12
                or any(c not in TAG_CHARS for c in tag)):
            raise ValueError("invalid tag")
    if len(set(tags)) != len(tags):
        raise ValueError("duplicate tag")
    return {"version": version, "id": item_id,
            "label": label, "tags": tags.copy()}


def import_record(format_name, payload):
    if type(format_name) is not str or format_name != "json":
        raise ValueError("unsupported format")
    if type(payload) is not bytes:
        raise TypeError("payload must be bytes")
    if len(payload) > MAX_BYTES:
        raise ValueError("input byte limit exceeded")
    try:
        text = payload.decode("utf-8", errors="strict")
        value = json.loads(
            text, object_pairs_hook=unique_object,
            parse_int=bounded_integer, parse_float=reject_number,
            parse_constant=reject_number,
        )
    except (UnicodeDecodeError, json.JSONDecodeError, RecursionError) as exc:
        raise ValueError("invalid JSON representation") from exc
    return validate_record(value)


def export_record(value):
    validated = validate_record(value)
    data = json.dumps(validated, ensure_ascii=False, allow_nan=False,
                      separators=(",", ":")).encode("utf-8")
    if len(data) > MAX_BYTES:
        raise ValueError("output byte limit exceeded")
    return data


if __name__ == "__main__":
    sample = {"version": 1, "id": 7, "label": "বাংলা", "tags": ["lab"]}
    data = export_record(sample)
    result = import_record("json", data)
    print(result == sample)
    print(result["label"] == sample["label"], len(result["label"]))
    print(len(data))
    try:
        import_record("pickle", b"not a serialized object")
    except ValueError as exc:
        print(str(exc))
```

Expected:

```text
True
True 5
61
unsupported format
```

The sample label has five Bengali code points and fifteen UTF-8 bytes. The other parts of the compact JSON contain ASCII; count the literal prefix/suffix and verify the byte total with `len(data)` rather than counting displayed glyphs. The dictionary is reconstructed as ordinary data, not as a custom instance. `tags.copy()` produces an independent list so a caller cannot change the source list through the returned result. The schema contains only immutable strings in this list; for a nested mutable schema this shallow copy would not suffice.

The JSON hook rejects duplicates even in nested objects that would later be rejected by the schema. The parser is not a full resource sandbox: it still allocates objects within the raw byte budget before schema validation, and the byte cap is checked after the caller has acquired the payload. Rejecting long integer tokens avoids expensive conversions for this narrow domain. `json.loads` rejects a trailing second JSON document; unlike `pickle.loads` it is not an implicit multi-object framing API. The exception cause is useful for local debugging, but do not expose full tracebacks or payloads to external users. The message is deliberately generic.

### 7.4 File acquisition and cleanup

When the source is a file, do not first call an unlimited `read()` and then claim that import is bounded. For this exercise only, read from an authorized, private, immutable local regular file with a one-byte overflow probe. The path is not user supplied. The file handle is owned by the reading function. A short read from a network/custom stream would require the loop and timeout policy of Module 15.09; this helper is intentionally for ordinary blocking buffered local files.

**Example 11 — bounded acquisition from a self-created fixture.** Save as `read_fixture.py` beside `safe_record.py`.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from safe_record import MAX_BYTES, import_record, export_record


def read_private_fixture(path):
    with path.open("rb") as stream:
        data = stream.read(MAX_BYTES + 1)
    return import_record("json", data)


if __name__ == "__main__":
    with TemporaryDirectory() as directory:
        path = Path(directory) / "sample.json"
        sample = {"version": 1, "id": 1, "label": "Ada", "tags": []}
        with path.open("xb") as file:
            file.write(export_record(sample))
        print(read_private_fixture(path) == sample)
        large = Path(directory) / "large.json"
        with large.open("xb") as file:
            file.write(b" " * (MAX_BYTES + 1))
        try:
            read_private_fixture(large)
        except ValueError as exc:
            print(str(exc))
    print(not path.parent.exists())
```

Expected:

```text
True
input byte limit exceeded
True
```

The reader acquires at most 513 bytes at the application interface, although an underlying buffered file implementation may read ahead internally. The oversized sample is only 513 bytes; do not create huge files to test bounds. A local file can still change if another actor is authorized to write to it; the private fixture assumption is critical. Production ingestion of untrusted paths requires the filesystem safeguards of Module 07.12 and Module 17. Do not use existence checks as a substitute for handling I/O exceptions.

## 8. Automated tests and independent verification

Before running code, write test oracles (expected outcomes) independently. A round-trip alone can hide matching defects in encoder and decoder; use literal external-format fixtures too. Save this next block as `test_safe_record.py` in the same workspace. All rejected-format payloads are harmless marker bytes or `None`; none is a crafted serialized attack object. Tests use `unittest`, whose checks remain active under `python -O`.

**Example 12 — test suite.**

```python
import json
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from safe_record import MAX_BYTES, import_record, export_record
from read_fixture import read_private_fixture

BASE = {"version": 1, "id": 7, "label": "Ada", "tags": ["lab"]}
KNOWN = b'{"version":1,"id":7,"label":"Ada","tags":["lab"]}'


def changed(**updates):
    return json.dumps(BASE | updates, ensure_ascii=True).encode("utf-8")


class RecordTests(unittest.TestCase):
    def test_literal_fixture(self):
        self.assertEqual(import_record("json", KNOWN), BASE)
        self.assertEqual(export_record(BASE), KNOWN)

    def test_format_rejected_before_payload_type(self):
        for name in ("pickle", "marshal", "shelve", "pkl", "JSON", "", None):
            with self.subTest(name=name):
                with self.assertRaisesRegex(ValueError, "unsupported format"):
                    import_record(name, None)

    def test_wrong_payload_type(self):
        for value in ("{}", bytearray(b"{}"), None):
            with self.subTest(value=type(value).__name__):
                with self.assertRaises(TypeError):
                    import_record("json", value)

    def test_byte_boundary(self):
        exact = KNOWN + b" " * (MAX_BYTES - len(KNOWN))
        self.assertEqual(import_record("json", exact), BASE)
        with self.assertRaisesRegex(ValueError, "input byte limit"):
            import_record("json", exact + b" ")

    def test_malformed_and_trailing_data(self):
        for data in (b"", b"{", KNOWN + b"{}", b"\xff", b"\xef\xbb\xbf" + KNOWN):
            with self.subTest(data=data):
                with self.assertRaises(ValueError):
                    import_record("json", data)

    def test_duplicate_keys(self):
        duplicate = KNOWN.replace(b'"id":7', b'"id":7,"id":7')
        with self.assertRaisesRegex(ValueError, "duplicate JSON key"):
            import_record("json", duplicate)

    def test_fields_and_top_level(self):
        for data in (b"[]", b"null", b"{}", changed(extra=1)):
            with self.subTest(data=data):
                with self.assertRaises(ValueError):
                    import_record("json", data)

    def test_version_and_id(self):
        for v in (True, 2, "1"):
            with self.subTest(version=v):
                with self.assertRaises(ValueError):
                    import_record("json", changed(version=v))
        for item_id in (0, 1001, False, "7", -1, 10000):
            with self.subTest(item_id=item_id):
                with self.assertRaises(ValueError):
                    import_record("json", changed(id=item_id))
        for item_id in (1, 1000):
            self.assertEqual(import_record("json", changed(id=item_id))["id"], item_id)

    def test_unsupported_numbers(self):
        for token in (b"7.0", b"7e0", b"NaN", b"Infinity", b"-Infinity", b"12345"):
            with self.subTest(token=token):
                with self.assertRaises(ValueError):
                    import_record("json", KNOWN.replace(b'"id":7', b'"id":' + token))

    def test_label_policy(self):
        for label in ("", "x" * 33, "😀" * 17, "\n", "\ud800", None):
            with self.subTest(label=repr(label)):
                with self.assertRaises(ValueError):
                    import_record("json", changed(label=label))
        for label in ("x" * 32, "😀" * 16, "বাংলা", "e\u0301"):
            self.assertEqual(import_record("json", changed(label=label))["label"], label)

    def test_tags(self):
        for tags in ("lab", ["a", "a"], ["A"], ["é"], [1], [""], ["a"*13],
                     ["a", "b", "c", "d", "e"], [[]]):
            with self.subTest(tags=tags):
                with self.assertRaises(ValueError):
                    import_record("json", changed(tags=tags))
        self.assertEqual(import_record("json", changed(tags=[]))["tags"], [])

    def test_export_validation_and_preservation(self):
        with self.assertRaises(ValueError):
            export_record(BASE | {"id": True})
        source = BASE | {"tags": ["lab"]}
        restored = import_record("json", export_record(source))
        restored["tags"].append("new")
        self.assertEqual(source["tags"], ["lab"])

    def test_file_budget_and_cleanup(self):
        with TemporaryDirectory() as directory:
            path = Path(directory) / "sample.json"
            path.write_bytes(KNOWN)
            self.assertEqual(read_private_fixture(path), BASE)
            path.write_bytes(KNOWN + b" " * MAX_BYTES)
            with self.assertRaisesRegex(ValueError, "input byte limit"):
                read_private_fixture(path)
        self.assertFalse(path.parent.exists())


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run from the scratch workspace:

```sh
python -m unittest -v test_safe_record
python -O -m unittest -v test_safe_record
```

Expected: 13 test methods pass in each mode. Subtests cover additional inputs. The literal fixture verifies exact compact encoding, and the byte-boundary case would fail if the size guard were removed. The duplicate case uses equal duplicate values deliberately: a last-value-wins parser could otherwise appear correct after validation. The tests never run an unsafe loader on external bytes.

### 8.1 Test matrix and independent checks

| Case | Oracle | Why it matters |
|---|---|---|
| Literal known record | Exact fields | Independent of export implementation |
| 512 bytes with trailing JSON whitespace | Accepted | Boundary must be inclusive |
| 513 bytes with trailing whitespace | Rejected before decode | Size policy cannot depend on syntax |
| Duplicate `id` with same value | Rejected | Parser must not hide duplicate occurrence |
| `id: true` | Rejected | Boolean/int semantic mismatch |
| `id: 7.0` | Rejected | Domain requires integer token |
| `"label": "e\\u0301"` as JSON escape | Decoded decomposed text preserved | No normalization side effect |
| 16 four-byte emoji in label | Accepted | 64-byte bound |
| 17 four-byte emoji | Rejected | 68 bytes despite 17 code points |
| Unsupported format with missing payload | Format error | No input-dependent object loader |
| Invalid UTF-8, BOM, incomplete JSON | Rejected | Explicit representation contract |

For a mutation exercise, make a separate scratch copy of the implementation, remove only the `len(payload) > MAX_BYTES` guard, and run the unchanged test suite. It should fail the boundary test and the file budget test. Restore the original and repeat. Then remove the duplicate-key check on a scratch copy: the duplicate test should fail. Do not weaken test assertions to produce a green result. Never mutate the format policy to invoke object loaders. Record the failed test names, restoration and rerun outcome. A mutation test establishes detection of a particular defect, not comprehensive security proof.

## 9. Engineering reasoning and trade-offs

### 9.1 Complexity and resource accounting

Let N be input bytes, G the number of objects/references in an object graph, B serialized bytes and R reconstructed object memory. For the bounded JSON importer, strict UTF-8 decoding and parsing of the small flat-schema fixture generally scale with N, and the schema checks scale with the bounded fields and tag lengths. Dictionary/set membership is expected constant time per key under ordinary conditions, not a worst-case guarantee. Parsing arbitrary nested JSON is not the same cost model as validating this fixed schema. The raw buffer, decoded string, intermediate parser objects and output dictionary can coexist. Peak memory includes them all; the 512-byte input cap is not a 512-byte process-memory guarantee.

For a simple trusted object graph, pickle traversal generally depends on G and B; memoization consumes memory for references, and reconstruction can allocate R. Custom reconstruction or serialization behavior prevents a general linear-time guarantee. Neither B nor a small file length bounds arbitrary object reconstruction cost. Marshal has interpreter-specific behavior and limits, not a resource sandbox. For a shelf, reads incur backend access plus deserialization; writes incur serialization plus backend updates. With writeback enabled, the accessed values remain cached until synchronization/closure, so memory and close cost may increase even if few values are modified.

Example estimate: if 200 accessed shelf entries each contain roughly 4 KiB of reconstructed payload, the payload alone is approximately 800 KiB (200 × 4096 = 819200 bytes), excluding Python objects, memo, backend buffers and allocator overhead. This is an illustrative calculation, not an observed benchmark. Avoid benchmarking arbitrary unknown serialized data. Profile controlled representative workloads later in Module 21, recording interpreter, backend, file sizes, CPU time, elapsed time and peak memory.

### 9.2 Design for production boundaries

Separate transport/acquisition from data parsing, schema validation and persistence. The guided function returns a record without writing; callers can decide whether to fail a whole batch or quarantine a safely framed record with a reason. Unknown binary formats or damaged framing can prevent record-level recovery. Do not report success for discarded data. Log safe error categories and bounded counts, not raw inputs, serialized bytes, keys or full tracebacks containing private content. Use bounded retries only for appropriate transient operations; retrying corrupted serialization cannot establish trust.

For multi-record ingestion, apply independent limits on per-record bytes, total bytes, record count, processing time and output/state size. A byte cap alone does not enforce elapsed time or protect a process from all resource problems. Apply deployment-level limits and isolation in later modules. The guided file reader intentionally does not handle hostile filesystem paths, network deadlines, concurrent writes or durable atomic publication. Do not advertise it as a production-ready service.

### 9.3 Use in engineering disciplines

| Domain | Application and caution |
|---|---|
| Software/backend | Use data-only API schemas; reject unsafe object-deserialization endpoints |
| Data engineering | Convert approved legacy records to versioned interoperable schemas; reconcile counts and rejects |
| DevOps/SRE/platform | Verify artifact provenance, prevent tampering in build/cache storage, record runtime compatibility |
| ML/MLOps | A checkpoint may contain object reconstruction instructions, not just weights; verify approved format and source; validate dtype, shape and limits |
| Generative AI | External tool responses and retrieved documents should be data, not executable serialized objects |
| Agent engineering | Do not let untrusted tool output select a loader or grant itself trust |
| AI infrastructure | Choose buffer/transport formats using measured memory and throughput; protocol 5 is not a universal zero-copy or safe RPC guarantee |

A public model file may be labelled as weights but still use pickle internally. A trusted tensor format can reduce object-execution risk yet still needs correct parser use, validation and resource controls. Model artifact signing, framework-specific loading modes, distributed checkpoints and safe deployment architecture belong to later ML/security modules. Do not load any model artifact in this lesson.

## 10. Systematic debugging and common misconceptions

| Symptom or belief | Likely explanation | Correct action |
|---|---|---|
| `TypeError` when writing pickle to text file | Binary output passed to text handle | Use private binary file, `wb` only when overwrite is authorized or `xb` for a new file |
| Pickling a lambda/local object fails | Not normally importable by name or unsupported | Define an explicit data representation; do not use another arbitrary-object serializer to bypass a trust boundary |
| Trusted artifact fails after upgrade | Protocol, class import path or dependency mismatch | Compare recorded versions and use a controlled migration |
| `EOFError` in trusted fixture | Empty/truncated input | Check known length and producer completion; regenerate approved fixture |
| Shelf list append disappears | Fetched value was not reassigned | Explicit read–modify–write under single ownership |
| Shelf close takes unexpectedly long | Writeback cached many accessed values | Bound use, prefer explicit assignment, inspect backend under controlled conditions |
| `allow_code=False` means safe marshal | It excludes a type, not hostile parser behavior | Never unmarshal external bytes |
| `.pkl` hash matches | Expected digest may be untrusted | Verify independent provenance and authorization before any loader |
| `json.loads` returns a dictionary | Valid syntax is not valid schema | Enforce duplicates, types, required fields and sizes |
| `True` accepted as id | `isinstance(True, int)` is true | Use exact type when the contract excludes bool |
| Text comparison differs after round-trip | Encoding or normalization policy changed | Inspect code points and bytes; preserve original when required |

Debugging method: reproduce the issue in a tiny self-generated fixture; state expected versus actual; identify whether the boundary, representation, environment, schema or persistence operation caused the mismatch; repair one layer; rerun a negative and a positive regression. If the real artifact is untrusted, do not attempt to reproduce by opening it. Use harmless mock inputs and review provenance instead. If a suspected unsafe load has already occurred in a real environment, stop using the process, preserve evidence and follow the organization's incident-response procedure; do not assume an exception means nothing happened.

## 11. Independent programming exercises

Complete these without AI-generated solutions first. Write input/output contracts, predictions and tests before coding. All binary persistence exercises use only fixtures generated in your own script, never existing downloads. Hints are intentionally not complete solutions.

| Exercise | Task | Acceptance oracle and hint |
|---|---|---|
| 1 — Representation comparison (beginner) | Compare JSON and pickle for a dictionary with tuple, set and bytes fields. Design an explicit JSON schema for them; only round-trip locally generated pickle. | Tuple converted to list, sorted tag set, bytes represented as agreed hex text; reject invalid hex. Explain why implicit string conversion is lossy. |
| 2 — Shared identity (beginner/intermediate) | Create two references to a list and a separate equal list. Round-trip locally created pickle and JSON. | Identify which restored references share identity; mutate one list and predict which others change. Use equality and `is` separately. |
| 3 — Version inventory (intermediate) | Build a report of interpreter version, default/highest pickle protocol and marshal version; test protocols 0–5 with one tiny record. | On 3.13, all six supported protocols round-trip the local fixture. Record the actual runtime and do not claim cross-version tests. |
| 4 — Shelf lifecycle (intermediate) | Use a private temporary shelf to maintain three counters. Compare explicit assignment with mutable list access; inject a harmless `RuntimeError` inside a context. | Verify close and cleanup by reopening only your own fixture after ordinary exception handling; no rollback claim. Inspect the difference between changed values and persisted values. |
| 5 — External format gate (advanced within scope) | Implement a new JSON-only importer for `{version, quantity}` with integer quantity 0–1000, ≤128 bytes, exact fields and duplicate rejection. | Accept both endpoints; reject bool, float, duplicate, unknown format, malformed UTF-8 and 129-byte valid JSON-with-padding. Never call unsafe loaders. |
| 6 — Migration policy (advanced within scope) | From a known local Python dictionary, produce an explicit JSON representation that preserves a stable ID and label, refusing unsupported fields. Design a decision table for unknown legacy artifacts. | Round-trip approved data; reject unsupported records; refuse external pickle/shelf/marshal by policy without opening them. Document provenance and source immutability. |

For each exercise: one ordinary case, one boundary case and at least one failure case; explain errors and memory ownership. Record observed test output and one improvement. If AI suggests a solution, inspect each import, loader call, input validation branch and exception policy. Compare against your independently written tests; reject code that silently falls back to pickle, changes tests to accept unsafe behavior or treats a user-provided trust flag as authority. Reimplement a small variant without AI and explain it aloud.

## 12. Mini-project — External Record Intake and Migration Auditor

### 12.1 Purpose and scope

Build a local educational intake tool that accepts a batch of tiny explicitly JSON-labelled catalog records and produces a validated summary. Separately export a tiny trusted, self-created legacy data dictionary into the same JSON schema. This is a lesson exercise, not a new canonical module project or an implementation of a general legacy converter. The canonical module's Q1 binary format (magic Q1, unsigned 16-bit big-endian length, 64-byte payload maximum, strict UTF-8 and selected-field NFC) remains unchanged. Q1 framing is covered elsewhere; never interpret Q1 payload as pickle.

### 12.2 Requirements and architecture

- Input: a list of at most 8 `(format_name, bytes)` pairs, each no larger than 512 bytes, aggregate payload ≤2048 bytes; reject invalid tuple/type and global limits before processing. Only synthetic in-memory fixtures. No external paths, network or actual model files.
- Process: validate declared format; call a JSON-only importer for allowed data; record safe reason categories (`unsupported_format`, `invalid_record`, `duplicate_id`, or `accepted`); preserve accepted labels without implicit normalization. Reject duplicate accepted IDs rather than silently overwriting. No fallback. Reject whole batch on invalid batch envelope or aggregate limits.
- Output: `{total, accepted, rejected, reason_counts, records}` with accepted records in input order and reason counts summing to total. Return only when the whole bounded batch is classified. The batch summary contains no raw rejected payloads. If exporting the summary, define and enforce an additional output-byte cap of 4096 before writing it in a private new file. No claims of atomic publication or crash durability.
- Ownership: pure parsing and validation functions, separate batch coordinator, optional private-file writer, and tests. Use standard library `json`, `unittest`, `tempfile`, `pathlib` only, plus the importer. Any local trusted legacy persistence experiments remain in a separate script with no path parameter from external sources. The migration portion takes the self-created dictionary as input, not serialized external data.

```text
batch envelope + limits --> classify each allowed record --> ID uniqueness
                                      |                         |
                                      +--> rejected reason      +--> accepted record
                                                                |
                                    reconcile totals --> validated summary
```

### 12.3 Known-answer fixtures

Use `KNOWN` from the test suite for the first accepted record (id 7), and construct these additional harmless bytes without any unsafe serializer. A format name does not prove what the payload contains.

| # | Format | Payload (UTF-8 bytes unless shown) | Expected |
|---:|---|---|---|
| 1 | json | `{"version":1,"id":7,"label":"Ada","tags":["lab"]}` | accepted |
| 2 | pickle | `not a serialized object` | unsupported_format |
| 3 | json | `{"version":1,"id":8,"label":"বাংলা","tags":[]}` | accepted |
| 4 | json | `{"version":1,"id":7,"label":"Other","tags":[]}` | duplicate_id |
| 5 | json | `{"version":1,"id":true,"label":"X","tags":[]}` | invalid_record |
| 6 | marshal | `marker only` | unsupported_format |
| 7 | json | `{` | invalid_record |
| 8 | shelve | `marker only` | unsupported_format |

Expected summary: total 8, accepted 2, rejected 6; accepted IDs `[7, 8]`; reason counts accepted 2, unsupported_format 3, duplicate_id 1, invalid_record 2. Verify that `accepted + rejected == total` and all reason counts sum to total. A batch of 9 records or 5 records of 512 bytes each must be rejected before processing; 5 × 512 = 2560 > 2048. Reject a malformed envelope rather than reporting a fabricated per-record count. An empty batch yields zero counts and an empty records list. Additional independent tests should cover exact aggregate limit and one byte above, duplicate only after a valid first record, UTF-8 failure, wrong type, and the output cap if implementing file export.

### 12.4 Steps and evidence

1. Write a batch contract and fixture table before implementation.
2. Implement envelope limits, then reuse the single-record importer. Introduce reason codes deliberately instead of matching raw error text for unrelated failures; check the explicit format policy first.
3. Build a bounded `seen_ids` set. Verify reconciliation and order.
4. Implement the trusted dictionary-to-JSON export with explicit field mapping. Test original dictionary unchanged.
5. Run positive, negative and boundary tests in normal and optimized execution. Run with no unsafe object loaders in the external ingestion module.
6. Review your code without AI; explain what is validated before parsing and why schema checks alone cannot protect unsafe deserialization. Record known limitations, test command, actual results and proposed production controls.

This specification is not a provided completed batch implementation. Do not claim acceptance until you independently write it and produce evidence. No paid compute, external credentials, sensitive data or destructive filesystem activity is needed.

## 13. Knowledge assessment and mastery gate

Answer without looking at the explanations, then compare with the cues. Implement the two coding prompts independently.

| Question | Answer cue (check after answering) |
|---|---|
| What is serialized: a live memory address or a representation? | Representation; object graph may encode identity and references |
| Why is `pickle.loads` followed by type checking unsafe for external bytes? | Reconstruction may already have executed code |
| What does a pickle protocol number mean? | Representation compatibility, not a security level |
| How does pickle differ from JSON for shared references? | Pickle can preserve sharing; JSON ordinary values do not encode identity |
| Why may a pickled instance fail after a module rename? | It may need the original importable qualified name |
| Does protocol 5 guarantee zero-copy? | No; buffer provider, transport, consumer and lifetime matter |
| What is marshal used for? | Interpreter-oriented serialization, notably compiled module caches |
| Is `allow_code=False` a safe marshal sandbox? | No |
| Why can an unknown read-only shelf still be unsafe? | Pickled values and backend parsing remain risks |
| Why did a list mutation disappear from a shelf? | `writeback=False` requires explicit assignment |
| Does `sync()` establish transaction rollback or crash durability? | No |
| Does a checksum downloaded beside an unknown file prove origin? | No |
| Why reject duplicate JSON keys before schema validation? | Dictionary construction may discard duplicate occurrences |
| Why enforce exact int type for this ID? | Boolean is a subclass of int |
| Why is a bounded reader not a general security sandbox? | Other resource, provenance, parser and deployment risks remain |

Coding prompt A: implement Exercise 5 in a fresh scratch file and test the 128/129 byte cases without copying the guided code. Coding prompt B: construct two self-generated shared-reference fixtures and explain the difference between restored values and identity, without loading anything external.

### 13.1 Completion checklist

- [ ] Explain all three modules and their trust boundaries without notes.
- [ ] Demonstrate the self-generated pickle and marshal APIs, including an explicit protocol/format version.
- [ ] Explain shelf mutation and close behavior and reproduce it with private fixtures.
- [ ] Independently implement a bounded external JSON parser; show positive and negative tests, including optimized mode.
- [ ] Demonstrate that unsupported formats are rejected before any deserializer is invoked and no fallback exists.
- [ ] Demonstrate duplicate-key, type, byte-limit and schema checks with tests that fail under a deliberate safe mutation.
- [ ] Complete the mini-project and reconcile expected/observed counts; distinguish specification from implementation.
- [ ] State compatibility, memory and security limitations; do not call unknown-object loading safe.

A failed critical safety check blocks mastery regardless of other scores. Remediation: revisit Sections 3–6, predict behavior, implement the external-format gate again without AI, add a negative test, rerun regression tests and explain the result. For documentation, record interpreter/version/backend, exact source filename, fixture policy, chosen protocol, test commands, expected and observed outputs, status and outstanding limitations. Keep results redacted and separate from secrets. A learner has not completed the gate just by reading this file.

## 14. Compatibility and subsequent learning

| Area | Baseline and limitation |
|---|---|
| Python | 3.13 selected curriculum baseline; query installed interpreter and patch version |
| Pickle | Default protocol 4, highest 5 on 3.13; protocol 5 introduced in 3.8; choose supported writer protocol |
| Marshal | Version 4 on 3.13; `allow_code` keyword new in 3.13; do not assume cross-version code compatibility |
| Shelve | Path-like filename support since 3.11; backend varies by build/OS; no shared-write portability guarantee |
| JSON | Standard library; explicit UTF-8, data contract and budgets; no third-party dependencies |
| Platforms | Private temporary-directory examples use pathlib; backend availability and behavior must be verified locally |

If the local Python version differs, do not silently remove validation or `allow_code=False` merely to make an example run. Use the selected baseline or document a reviewed alternative; never relax trust rules. The shelf may fail if no suitable database backend is available; record that as an environment limitation, not an exercise pass.

Next scheduled lesson: `07-base64-zlib-gzip-and-stream-compression.md`. You will distinguish binary-to-text encodings from compression and apply output limits. Then Topic 10 covers untrusted archives and decompression resource limits. Topic 08 covers memory-mapped files. Module 17 owns deeper secure coding, Module 21 measurement, Module 13 object lifecycle hooks, and later ML disciplines own framework-specific artifact security. The main rule transfers unchanged: an encoding, compression layer or storage backend does not make an untrusted serialized object safe to reconstruct.
