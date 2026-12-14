# Unsafe Deserialization

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC02-Unsafe-Data-Files-Commands-and-Database-Access/`  
**Lesson:** 17.02 | Scheduled module file 04/18 | Category file 20/69  
**Instructional baseline:** Python 3.13 | Suggested study: 3–5 hours, adjusted to readiness and independent practice.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a Python data-processing application accepts a file containing inventory records. The file is supposed to describe products and quantities. Instead of interpreting the file as a collection of data values, the application uses a loader capable of reconstructing arbitrary Python objects. The loader may invoke code while reconstructing the objects, before the program has an opportunity to check the result. This is a fundamentally different risk from receiving an incorrect inventory quantity.

The engineering question is not merely “Can I read this file?” It is “What behavior am I granting this input by selecting this loader, and what proof do I require before allowing its output to affect my system?”

This lesson applies the trust-boundary reasoning from 17.01, the threat-modelling process from 17.08 and the resource budgets from 17.10 to the reconstruction of data. Earlier lessons taught serialization as a practical programming capability; here we decide when that capability is appropriate, where reconstruction becomes unsafe, and how to verify defensive boundaries. It prepares you for file-path security, command execution, database access and later model-artifact ingestion. It does not teach offensive payload construction or execute untrusted objects.

### 1.1 Readiness diagnostic

| Prerequisite | Check yourself before proceeding | Revision if needed |
|---|---|---|
| M06 — exceptions and boundary validation | Reject an invalid integer using an explicit exception and explain why `assert` is unsuitable for external validation. | Revisit explicit validation and exception contracts. |
| M07 — JSON, files and CLI | Explain the difference between a JSON string, a Python dictionary and a file containing JSON. | Revise JSON and encodings. |
| M13 — object lifecycle | Explain the distinction between constructing an object and assigning data to an existing object. | Review object construction and lifecycle hooks. |
| M14 — standard library | Identify when an API reads text, bytes or an already-open stream. | Review resource management and configuration parsing. |
| M15 — serialization, bytes and text | Explain why a binary representation is not necessarily encrypted or safe. | Review serialization and pickle/marshal/shelve risks. |
| M09 — automated tests | Write a positive test and a rejection test with an exact expected error and unchanged state. | Review parametrization and exception assertions. |
| 17.01, 17.08, 17.10 | Draw an input-to-parser trust boundary; name the asset and propose a byte limit. | Review trust boundaries, threats and bounded processing. |

Do not assume that completing prerequisite reading establishes mastery. If a diagnostic is difficult, attempt it independently and revise before writing the lab.

### 1.2 Learning outcomes and study sequence

After completing this lesson, you should be able to:

- Explain serialization, deserialization, object reconstruction, provenance and the distinction between a data parser and an executable reconstruction mechanism.
- Explain why checking the type of an object after unsafe reconstruction is not a security control against behavior occurring during reconstruction.
- Distinguish the risks of `pickle`, `shelve`, `marshal`, general object loaders and data-oriented formats.
- Choose a loader explicitly, enforce a bounded data contract, reject unsupported formats before decoding and validate schema and business semantics before constructing domain objects.
- Handle duplicate keys, nonstandard numbers, numeric ranges, encoding, nesting and unexpected fields without confusing syntax validity with trust or authorization.
- Explain what integrity, authenticated provenance and restrictive loaders can and cannot guarantee, including model checkpoints.
- Implement and test a local data-only import boundary; verify rejection, no protected side effect, and subsequent valid processing.
- Independently review an unfamiliar or AI-generated loader, reproduce a defect, fix it without weakening tests and document the remaining risks.

Progression: theory → hand-traced examples → format-selection reasoning → guided implementation → verification and debugging → independent exercises → assessment and mastery. Keep the independent exercises unsolved until you have attempted them.

## 2. Foundations: what exactly is being reconstructed?

### 2.1 Data in memory and data on the wire

A Python dictionary exists in a running process, with references to other Python objects. A file or a network message is a sequence of bytes. Serialization converts selected information into a representation that can be stored or transported; deserialization interprets that representation and constructs values or objects in the receiving environment.

```text
producer process                     consumer process
Python values                        Python values / objects
    |                                         ^
    v                                         |
serializer -- text or binary bytes --> deserializer
                    |
             storage / transport
```

The serializer and deserializer are governed by a format contract. Encoding text as UTF-8 is a different operation from serializing a dictionary as JSON. Encoding defines how text is represented in bytes; serialization defines how structured information is represented. Compression reduces representation size. Encryption protects confidentiality under an appropriate cryptographic scheme. None of those operations alone establishes that the data is authorized, semantically valid or safe to load.

| Term | Meaning | Example |
|---|---|---|
| Serialization | Produce a storable or transferable representation of values or objects. | JSON representation of a report request. |
| Deserialization | Interpret a representation and create values or objects. | Reading a JSON object into a dictionary. |
| Parser | Recognize a representation according to a grammar. | Check JSON punctuation and decode values. |
| Schema | Define expected fields, structures and types. | `quantity` must be an integer. |
| Semantic validation | Check meaning according to the application. | Quantity is 0–100 and a batch total is at most 500. |
| Object reconstruction | Restore an object or object graph, potentially with format-specific reconstruction behavior. | Restoring an object instance with a Python-specific persistence mechanism. |
| Object graph | Objects and the references connecting them. | Two attributes may refer to the same object. |
| Provenance | Evidence about the origin and processing history of an artifact. | An approved build pipeline produced a particular model artifact. |
| Trust boundary | A point where data or requests cross between different security assumptions. | An external upload enters a privileged worker. |
| Sensitive sink | An operation where untrusted influence can cause meaningful effects. | A loader with code-execution capability, a repository write or an inference deployment. |

### 2.2 A harmless mental round-trip

Consider the Python value `{"sku": "A1", "quantity": 7}`. A JSON representation is `{"sku": "A1", "quantity": 7}` as text. UTF-8 encoding yields bytes representing those characters. The consumer decodes the bytes as text and parses the JSON object into a new dictionary. It can then check whether the two fields are present and valid.

The data looks similar in each representation, but the types differ. `json.dumps` returns a string; `str.encode` returns bytes; `bytes.decode` returns a string; `json.loads` returns a value according to the encoded document. `json.dump` writes to a text-capable file-like object, whereas `json.load` reads from a supported file-like object. The suffix `s` distinguishes the in-memory form of those APIs. Do not pass arbitrary text to `eval` as a substitute for a parser. In particular, Python expressions and JSON are different languages.

JSON's ordinary decoder creates basic Python values. It does not retain arbitrary Python class identity, shared references or tuple identity. For example, a tuple encoded as a JSON array returns as a list. Two occurrences of the same record in JSON need not refer to the same Python object when loaded. A Python-specific object format can preserve more of those relationships, which is useful in some trusted workflows but increases the capability entrusted to the loader.

### 2.3 What is unsafe deserialization?

Unsafe deserialization is a weakness in which externally influenced serialized input is reconstructed without adequate restrictions appropriate to the loader and application. Consequences can include arbitrary code execution, application-state corruption, privilege misuse, unauthorized data access or resource exhaustion. The outcome depends on the actual loader, permitted behavior, application logic and process privileges.

Do not equate every parsing failure with code execution. A plain JSON decoder accepting an out-of-range quantity is a validation defect, not automatically arbitrary code execution. An application that uses a JSON field to select arbitrary classes or invoke a command can introduce unsafe behavior in its own conversion layer, even if the JSON parser itself is data-oriented.

```text
Unsafe order (conceptual; do not implement):
external bytes -> unrestricted reconstruction -> inspect result -> use result
                              |
                              +-- behavior may already have occurred

Preferred order for this lesson:
external bytes -> format/size gate -> data-only parsing -> schema + semantics
                                                         |
                                       explicit domain model -> authorized sink
```

An unrestricted reconstructor is itself a sensitive sink. Checking a returned value's type, validating it with a schema, catching an exception or deleting a temporary result cannot reverse earlier side effects. An exception does not prove that reconstruction did nothing. The safer solution is to remove unrestricted reconstruction from the untrusted path, not to make its post-load checks more elaborate.

## 3. Threat model: where is the trust boundary?

### 3.1 Input sources and claims

Do not infer trust from a filename extension, content type, local directory, internal network address, upload form, cloud bucket, cache, database row, queue, signed-in user or model-generated tool call. Each is an input source with a separate security context. A file downloaded yesterday may be loaded tomorrow; its authenticity and authorization should not be inferred from its age or location. Local data can be modified by another process or by a compromised pipeline. An authenticated user may upload malformed content or content they are not allowed to submit.

“Trusted” must mean trusted for a defined purpose. A caller may be allowed to request a report but not to provide executable object reconstruction instructions. A publisher may be trusted to supply weights but not to run arbitrary code inside a service with production credentials. A valid signature may establish a relationship between bytes and a trusted signing key; it does not establish that every action described by those bytes is safe or authorized.

### 3.2 Small inventory import service

For the guided lab, assume a trusted caller invokes a local Python function with synthetic bytes and a claimed format. The input adapter has already assembled the bytes. The caller owns identity verification and authorization. The importer performs no network operations and invokes a trusted callback only after complete validation. In a real service the transport adapter must enforce a bounded read before constructing the bytes, as covered in 17.10.

```text
                   External producer (untrusted data)
                                |
                     format claim + byte payload
====================== ingress trust boundary =====================
 trusted adapter: authorize operation + bounded read (outside lab)
                                |
              [format allowlist and byte-length checks]
                                |
                    [strict UTF-8 decode]
                                |
                  [bounded nesting preflight]
                                |
       [JSON parser + fixed data-oriented numeric/key policies]
                                |
            [exact schema + semantic validation]
                                |
                   [explicit frozen domain model]
=================== protected operation boundary ==================
                                |
                  trusted callback (in-memory lab)
```

The protected assets are inventory correctness, importer availability, process privileges, data confidentiality and the integrity of the acceptance sink. The following threat register is a teaching design, not a claim of observed attacks.

| ID | Risk / violated assumption | Control and placement | Verification / residual risk |
|---|---|---|---|
| T1 | Caller selects an object-reconstruction format. | Only exact `json` selector; no fallback loader. | Reject unsupported labels before parser; dependency review still needed. |
| T2 | Bytes do not match claimed encoding or format. | Strict UTF-8, JSON grammar, no alternate decoding. | Malformed and mislabeled data rejected; no automatic format detection. |
| T3 | Extra fields influence privileges or domain state. | Exact field sets, explicit object construction. | Unknown fields rejected; actual authorization remains outside lab. |
| T4 | Ambiguous repeated keys produce inconsistent interpretation. | Reject duplicates at every JSON object boundary. | Repeated and escape-equivalent keys rejected; downstream contracts must agree. |
| T5 | Input uses costly nesting or large representation. | 4096-byte limit and nesting preflight; numeric/record caps. | Tiny exact-boundary tests; no hard CPU or process memory guarantee. |
| T6 | Well-formed data violates business rules. | Type, range, count, uniqueness and total checks before callback. | Rejection, unchanged state and positive counterexamples. |
| T7 | Error details expose supplied values. | Stable error codes, avoid printing payload or decoder exception. | Synthetic sentinel test; real logs, traceback monitoring and privacy controls remain outside lab. |
| T8 | Accepted batch is applied by an unauthorized caller or replayed. | Caller authorization; production replay policy separate. | Not enforced in this lab; residual assumption must be stated. |

For each control, distinguish the owner (adapter, parser, domain validator, sink) and the evidence. Validating a quantity does not authenticate a user, and authenticating a user does not validate a quantity. The lesson is not an enterprise threat model or a complete security boundary around arbitrary Python code.

## 4. Python serialization mechanisms and loader selection

### 4.1 `pickle`: general Python object persistence

Pickle is a Python-specific serialization mechanism. It can represent many Python objects and relationships not expressible directly in JSON. Its protocols describe reconstruction instructions interpreted during unpickling. Object reconstruction can involve resolving classes or functions and applying restoration behavior. Depending on the object and reconstruction mechanism, code can run before `load` or `loads` returns. You do not need to construct or execute a malicious pickle to understand the risk.

`pickle.dump` and `pickle.dumps` produce pickle representations; `pickle.load` and `pickle.loads` reconstruct from them. They are appropriate only when the source and the entire loading environment are trusted for the behavior that reconstruction permits. Python version, compatible modules, class definitions and protocol version can affect whether an artifact loads. An object's normal initializer is not necessarily called in the usual way during restoration; constructor validation is therefore not a sufficient guard.

Pickle should not be used as an external data interchange format for this application. Do not load an unknown pickle, even merely to see its type or convert it to JSON. Do not treat protocol version, binary magic, a file ending in `.pkl`, read-only file access, a try/except block or a scanner result as a guarantee of safety. A restricted unpickler may reduce permitted reconstruction behavior when carefully designed, but implementing a general-purpose safe unpickler is outside scope and is not recommended for this untrusted import path.

### 4.2 `shelve`: persistent mapping, inherited reconstruction risk

A shelf provides a dictionary-like interface backed by persistent storage. Unlike an ordinary in-memory dictionary containing only values you constructed, it can reconstruct stored values using pickle when accessed. A shelf's keys are strings; its stored values may be complex Python objects. Reading a value from an unknown shelf can therefore cross the same dangerous reconstruction boundary. Opening a shelf read-only may prevent ordinary writes through that shelf interface, but it does not remove the code-execution capability of reconstructing its values.

Use trusted, application-owned storage only under appropriate access and lifecycle controls. A shelf is not a security boundary, a replacement for a validated data schema or a general solution to concurrent durable storage. Underlying database implementations and file formats can vary by platform. Never open or retrieve values from an untrusted shelf in this lab.

### 4.3 `marshal`: Python internal format, not a general interchange protocol

The `marshal` module is primarily intended for Python's internal serialization needs, including representations used for compiled bytecode. It supports a narrower set of values than pickle and is not a stable, language-independent interchange format. Code objects may be represented, and compatibility across Python versions is not assured. In Python 3.13 the `allow_code` option permits rejecting code objects when false; that option does not turn marshal into a hardened parser of untrusted inputs. A code object is also distinct from its execution: reconstructing one is not by itself a statement that it has been executed. Do not use `marshal` to parse untrusted data, with or without that option.

### 4.4 Configuration and object loaders

Some YAML loaders support constructing language-specific objects or invoking reconstruction mechanisms. For PyYAML, use its data-oriented `safe_load` interface rather than loaders that permit arbitrary Python object construction when the task is ordinary data parsing. Still define an approved subset, size and structure constraints, aliases/expansion policy and semantic schema. Do not register untrusted custom constructors or assume that a name containing “safe” proves safety for every use case. PyYAML is discussed here only for format-selection awareness; it is not installed or executed in the lab.

For ordinary TOML configuration, `tomllib` in Python 3.11+ reads TOML into Python values. Configuration still requires size and schema validation; a valid configuration that selects an unauthorized resource or expensive workload can remain dangerous. Avoid arbitrary module/class names, dynamic imports, evaluation of expressions and plug-in instantiation based on externally supplied configuration. Loading a trusted local configuration and accepting a user-provided configuration are different security decisions.

### 4.5 Selection table and decision rule

| Mechanism | Typical fit | External or untrusted input policy | Important limitations |
|---|---|---|---|
| JSON | API messages, simple records, manifests | Use a data-only decoder with explicit admission and schema policy. | Parsing cost, duplicate keys, number semantics, Unicode, no authorization. |
| CSV | Flat tabular data | Use a real CSV reader and column/type/size constraints. | Dialect, encoding, spreadsheet formula interpretation at export, malformed rows. |
| TOML | Structured configuration | Data parser plus bounded input and exact settings validation. | Types and defaults need application policy. |
| YAML data subset | Human-authored configuration | Data-oriented loader, reviewed version and configuration, bounded structures. | Aliases, custom tags, parser resources, implicit types and schema differences. |
| Pickle | Trusted Python object persistence | Do not unpickle untrusted bytes. | Powerful reconstruction semantics, compatibility and provenance. |
| Shelve | Trusted local persistent mapping | Do not open/read untrusted shelves. | Pickle-based values; platform storage differences. |
| Marshal | Python internal serialization | Do not unmarshal untrusted bytes. | Not designed for hostile data, version-specific behavior. |
| Tensor-oriented artifact format | Model parameters/weights | Prefer vetted format and reader with restricted reconstruction, approved artifact origin and budgets. | Parser bugs, huge tensors, incompatible model or unsafe surrounding code. |

Select the least powerful format capable of representing the requirements. Do not expose a generic `load_anything(format, bytes)` function that chooses unrestricted loaders based on metadata. For a migration, make the conversion a separate authorized, reviewed workflow with explicit provenance and isolated resources; never add a silent pickle fallback to a live JSON endpoint. If legacy artifacts cannot be established as trusted, refuse them and obtain a safe export from an approved producer.

## 5. Defensive data-only deserialization

### 5.1 Parsing is not schema validation

The default Python JSON decoder maps objects to dictionaries, arrays to lists, strings to strings, integers to integers, real-number tokens to floats, `true`/`false` to booleans and `null` to `None`. A JSON top-level scalar is valid JSON; a business protocol may nonetheless require an object. A document containing `{"quantity": true}` is valid JSON but violates our integer-only business policy. Because Python booleans are a subclass of integers, `isinstance(True, int)` returns true. For this contract, check `type(quantity) is int` to explicitly exclude booleans and other types. A type annotation or a frozen dataclass does not perform such validation automatically.

A schema states the shape, types and field-level constraints. Semantic validation checks relationships and rules, such as uniqueness, total quantity or consistency with authoritative state. Schema validation must not be confused with authorization. If a valid `batch_id` names another user's batch, access is still unauthorized. The sink must continue to apply its own context-appropriate protections (parameterized SQL, controlled paths, output encoding and so on).

### 5.2 Duplicate keys and decoder hooks

Consider the illustrative JSON text `{"quantity": 2, "quantity": 7}`. Python's ordinary decoder accepts repeated object names and retains the last value. Another consumer might reject the document or use a different interpretation. In a system with multiple components, disagreement can make validation inconsistent. Our protocol rejects repeated keys rather than guessing which value is intended.

`object_pairs_hook` receives the ordered key/value pairs for each decoded JSON object, including nested objects. A fixed application-owned callback can reject a repeated decoded name before constructing its dictionary. This also detects names that differ only in their JSON escape representation but decode to the same string. An ordinary `object_hook` receives an already constructed dictionary, so it cannot reliably recover duplicate occurrences that were discarded. If both hooks are configured, the pairs hook takes precedence. Do not use a hook to resolve class names or call arbitrary functions chosen by data. Even a data-oriented format can be made unsafe by a custom application callback.

The duplicate-key check occurs during parsing, after the object pairs have been produced; it is not a memory admission control. Enforce byte and nesting budgets beforehand.

### 5.3 Numbers and coercion

Python's JSON decoder accepts some nonstandard numeric constants by default (`NaN`, `Infinity`, `-Infinity`). Finite JSON number syntax can also represent a value too large for a floating-point implementation, such as a very large exponent. An integer-only protocol has no need to accept any float or exponent token, even when mathematically integral.

- `parse_int` receives the text of an integer token. Our callback checks digit length before converting and accepts at most four digits excluding a leading minus sign. Business validation later restricts quantities to 0–100.
- `parse_float` receives the token text for a number containing a decimal point or exponent. Our protocol rejects those tokens.
- `parse_constant` handles the three nonstandard numeric constants above. Reject them explicitly. It does not handle `true`, `false` or `null`; schema validation handles those values.

The callbacks are fixed at development time and perform bounded data operations, not dispatch based on names supplied in the document. A different protocol could accept decimal numbers using a reviewed numeric policy with finite/range/precision limits. Do not blindly convert `"7"`, `7.0` or `true` to `7`, `7` or `1` in a boundary validator: doing so silently widens the contract. For producers, `allow_nan=False` makes the standard encoder reject nonstandard float constants; it does not enforce the receiving application's schema.

### 5.4 Encoding, Unicode and identifiers

The protocol explicitly accepts UTF-8 without a byte-order mark (BOM). Decode bytes using strict error handling. Although the JSON library can accept other encodings when given bytes, we deliberately narrow the contract by passing decoded text. A malformed UTF-8 sequence is rejected; replacement decoding would silently change the data. JSON escapes may still express characters that are problematic in downstream systems, including isolated surrogate code points. The lab's title policy rejects nonprintable characters, including isolated surrogates, and preserves printable data exactly.

Byte count is not character count. The string `Café` has four Unicode code points and five bytes in UTF-8. A byte cap controls representation size; a field-length cap controls a separate business property. The lab permits printable Unicode titles but uses ASCII identifiers matching `[A-Z][A-Z0-9_-]{0,15}`. This is an application-specific grammar, not a universal policy. Do not strip, uppercase or normalize input implicitly. If a real product needs Unicode identifiers, decide normalization and collision policy explicitly, test the policy and preserve legitimate text where appropriate. A printable title can still contain punctuation meaningful to HTML or SQL; protect those later sinks rather than deleting punctuation here.

### 5.5 Resource limits: before, during and after parsing

Layer the controls learned in 17.10:

| Phase | Example controls | Why this phase matters |
|---|---|---|
| Transport | Bounded streaming, request/tenant quotas, deadline, decompression limits. | Avoid allocating an entire oversized message before calling the loader. |
| Admission | Exact format, bytes type, 4096-byte cap, strict decode. | Refuse unsupported capabilities and oversized representations early. |
| Preflight | Limit nesting of containers while ignoring quoted text. | Stop overly nested input before the normal decoder. |
| Parsing | Fixed key and numeric policies, vetted decoder. | Reject ambiguity and unsupported values as they are decoded. |
| Domain validation | Exact field sets, row count, identifier/title limits, uniqueness and totals. | Constrain meaning and downstream work. |
| Execution | Authorized sink, bounded work and appropriate transaction policy. | Prevent valid-but-unauthorized or inconsistent effects. |

The built-in `json.loads` API does not expose a general `max_depth` parameter in Python 3.13. A small quote-aware structural preflight is suitable for our fixed protocol. It is not a substitute JSON parser; the real parser checks the full grammar. Count open arrays/objects outside quoted strings; account for escapes so a bracket inside a string is not structural. Stop when a fourth container would be opened. Malformed syntax is still rejected by the decoder or preflight. The accepted structure uses a root object, rows array and a row object, so the deepest required path has three containers.

Do not count braces using `text.count('{')`: braces within titles are data and wide arrays need a different limit from depth. Do not raise the recursion limit to accommodate arbitrary external documents. For other formats or complex grammars, use an appropriate reviewed bounded parser or a carefully constrained worker rather than casually porting this preflight. The bytes cap, structural preflight and post-parse limits are finite safeguards; they do not establish a hard memory, CPU or wall-clock guarantee. Compressed data, if allowed in a different protocol, needs separate limits on both representations.

### 5.6 Provenance, signatures and model-artifact decisions

Integrity asks whether bytes changed relative to a trusted reference. A hash comparison against an independently trusted expected digest can detect a mismatch. A digest supplied alongside untrusted bytes by the same untrusted source does not establish trust. A correctly verified signature or MAC can support authenticated provenance under the relevant key trust assumptions. Neither a digest nor a valid signature proves safe behavior, appropriate privileges, correctness of model outputs, absence of vulnerable dependencies or current authorization. Key management and cryptographic implementation belong to 17.05 and 17.11.

For ML systems, a model artifact may include weights, architecture configuration, code, preprocessing objects and dependencies. Treat each as a separate input and trust boundary. Pickle-derived checkpoints and persisted Python estimators are especially sensitive because object reconstruction can run code. A model filename or registry label alone does not guarantee a safe representation. Modern PyTorch offers restrictive `weights_only` loading behavior; from PyTorch 2.6 it is the default when no custom pickle module is supplied. This reduces reconstruction capabilities but does not guarantee safety against all resource exhaustion or memory hazards. Do not weaken restrictions to make an unknown checkpoint load. Prefer approved artifact sources, vetted data-oriented weight representations where compatible, explicit shape/dtype/size contracts and reviewed architecture code. Do not run remote repository code or arbitrary custom loaders merely because a model is useful. Loading is not the same as verifying model behavior or approving deployment.

A reasonable artifact-admission design records producer identity, expected artifact digest, schema and format version, dependencies, allowed architecture, resource limits, approval and revocation state. Verification happens before load, with the exact verified bytes or trusted immutable storage handed to the loader; checking one file and opening a mutable replacement is a different risk (17.03). No real artifact, key or external model service is needed for this lesson.

## 6. Guided practical lab — bounded inventory batch import

### 6.1 Objective, environment and safety

Build a local data-only importer that demonstrates the ordering of defensive controls and distinguishes validation from a protected operation. Difficulty: intermediate; prerequisites are §1.1. Use the standard library for the implementation and pytest for the tests. Baseline Python 3.13; the example was designed for CPython, with no OS-specific APIs. No external service, network calls, database, real records, unsafe object loaders, dependency downloads other than an approved pytest setup, or privileged access is required. Do not use real secrets or personal data. Use tiny synthetic fixtures only; do not generate stress payloads or try to execute a suspicious artifact.

Create a disposable local working directory outside the curriculum tree. The following are learner-created temporary files, not additional curriculum entries:

```text
unsafe-deserialization-lab/
├── import_batch.py
└── test_import_batch.py
```

Use the isolated environment from Module 08 if pytest is already installed. Otherwise create one using `python -m venv .venv` and activate it (`source .venv/bin/activate` on POSIX shells; `.\.venv\Scripts\Activate.ps1` in PowerShell). Install the approved pytest version from an approved source only; the commands below assume pytest 9.0.2 is available. If that dependency is not approved or available, mark automated testing blocked rather than installing an unreviewed replacement. Record `python --version`, `python -m pip --version` and `python -m pytest --version`. Use an ordinary terminal in the disposable directory; do not modify global settings.

### 6.2 Requirements and behavioral contracts

The trusted application calls `submit_batch(raw, format_name, accept)` with a bytes payload, format claim and trusted callback. The callback is not user-selected. The caller must already have authorized the operation. The pure loader `load_batch` returns a domain value without writing anything. `submit_batch` calls the callback exactly once per successful invocation, after full validation; it rejects before any call on invalid input. This is not exactly-once processing across retries or a durable transaction.

| ID | Contract | Boundary and oracle |
|---|---|---|
| R1 | Only exact string `json`; exact `bytes` payload; byte count ≤4096. | Unsupported label, wrong type and 4097 bytes rejected before parsing. |
| R2 | Strict UTF-8 without BOM; exactly one JSON document; container depth ≤3. | Bad encoding, malformed document or fourth container rejected. |
| R3 | No repeated JSON object keys; at most four decimal digits for integer tokens, no floating-point/exponent or nonstandard constant tokens. | Exact parser rejection codes; no silent coercion or default fallback. |
| R4 | Root object with exactly `version`, `batch_id`, `title`, `rows`; version integer 1, identifiers follow ASCII pattern, title 1–80 printable code points and not whitespace-only. | Missing/extra fields and invalid values rejected; punctuation preserved. |
| R5 | Rows list length 1–10; each row exactly `sku`, `quantity`; quantity exact integer 0–100. | Both endpoints accepted; booleans, strings, nulls, unknown fields rejected. |
| R6 | SKU unique within batch; total quantity ≤500. | 500 accepted, 501 rejected; duplicate SKU rejected; existing state unchanged. |
| R7 | Construct only explicit immutable domain values; call trusted callback after validation. | Accepted object matches independent expected value; invalid input never reaches callback. |
| R8 | Stable rejection codes without raw input; sink failure not relabelled as invalid data. | Synthetic sentinel absent from exception message; OSError propagates. |

The input is a JSON document with four fields. Example (synthetic):

```json
{"version":1,"batch_id":"B-1","title":"O'Neil [sample]","rows":[{"sku":"A1","quantity":0},{"sku":"A2","quantity":7}]}
```

Expected domain value: version 1, batch ID `B-1`, exact title `O'Neil [sample]`, two immutable rows, total 7. Expected rejection when the format claim is `pickle`: `ImportRejected('format')`, with no callback. Do not create actual pickle data to test this; use the harmless bytes literal supplied by the demo. Every size and count here is an instructional policy, not an industry standard.

Preconditions: the adapter supplies already-bounded bytes from an authorized operation, the callback is trusted, and the process has normal resource availability. Postconditions for a successful load: all fields obey the contract, no callback was invoked by `load_batch`, and the returned rows cannot be normally mutated. On a validation failure, no protected effect is attempted. On a callback failure, the exception propagates; this lab cannot undo arbitrary effects that a callback may already have performed. Production sinks need their own transactional or recovery strategy.

### 6.3 Implementation — `import_batch.py`

Read the contract first, predict the output, then create the file with the following complete guided implementation. The only parser in this module is the standard JSON decoder with fixed callbacks. No unsafe deserialization library is imported or called.

```python
"""Bounded data-only import; synthetic lab, not a production ingress."""
import json
import re
from collections.abc import Callable
from dataclasses import dataclass

MAX_BYTES = 4096
MAX_DEPTH = 3
MAX_ROWS = 10
MAX_TOTAL = 500
ID_PATTERN = re.compile(r"[A-Z][A-Z0-9_-]{0,15}")


class ImportRejected(ValueError):
    """Expected boundary rejection; message is a fixed error code."""


@dataclass(frozen=True)
class Row:
    sku: str
    quantity: int


@dataclass(frozen=True)
class Batch:
    version: int
    batch_id: str
    title: str
    rows: tuple[Row, ...]


def check_depth(text: str) -> None:
    """Bound container nesting before the decoder; not a JSON parser."""
    stack: list[str] = []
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
            if len(stack) == MAX_DEPTH:
                raise ImportRejected("depth")
            stack.append(char)
        elif char in "]}":
            opening = "[" if char == "]" else "{"
            if not stack or stack.pop() != opening:
                raise ImportRejected("syntax")
    if in_string or stack:
        raise ImportRejected("syntax")


def unique_object(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise ImportRejected("duplicate_key")
        result[key] = value
    return result


def small_int(token: str) -> int:
    digits = token.removeprefix("-")
    if len(digits) > 4:
        raise ImportRejected("number_length")
    return int(token)


def reject_number(_token: str) -> int:
    raise ImportRejected("number_format")


def decode_document(raw: bytes, format_name: str) -> object:
    # Metadata is a selector, not evidence of content or provenance.
    if type(format_name) is not str or format_name != "json":
        raise ImportRejected("format")
    if type(raw) is not bytes:
        raise ImportRejected("payload_type")
    if len(raw) > MAX_BYTES:
        raise ImportRejected("size")
    try:
        text = raw.decode("utf-8", errors="strict")
    except UnicodeDecodeError:
        raise ImportRejected("encoding") from None
    check_depth(text)
    try:
        return json.loads(
            text,
            object_pairs_hook=unique_object,
            parse_int=small_int,
            parse_float=reject_number,
            parse_constant=reject_number,
        )
    except json.JSONDecodeError:
        raise ImportRejected("syntax") from None
    except RecursionError:
        raise ImportRejected("parser_recursion") from None


def require_fields(value: object, expected: set[str]) -> dict:
    if type(value) is not dict or value.keys() != expected:
        raise ImportRejected("fields")
    return value


def identifier(value: object) -> str:
    if type(value) is not str or ID_PATTERN.fullmatch(value) is None:
        raise ImportRejected("identifier")
    return value


def validate_document(document: object) -> Batch:
    obj = require_fields(document, {"version", "batch_id", "title", "rows"})
    version = obj["version"]
    if type(version) is not int or version != 1:
        raise ImportRejected("version")
    batch_id = identifier(obj["batch_id"])
    title = obj["title"]
    if (type(title) is not str or not 1 <= len(title) <= 80
            or not title.strip() or not title.isprintable()):
        raise ImportRejected("title")
    items = obj["rows"]
    if type(items) is not list or not 1 <= len(items) <= MAX_ROWS:
        raise ImportRejected("row_count")
    rows: list[Row] = []
    seen: set[str] = set()
    total = 0
    for item in items:
        fields = require_fields(item, {"sku", "quantity"})
        sku = identifier(fields["sku"])
        quantity = fields["quantity"]
        if type(quantity) is not int or not 0 <= quantity <= 100:
            raise ImportRejected("quantity")
        if sku in seen:
            raise ImportRejected("duplicate_sku")
        seen.add(sku)
        total += quantity
        if total > MAX_TOTAL:
            raise ImportRejected("total")
        rows.append(Row(sku=sku, quantity=quantity))
    return Batch(version, batch_id, title, tuple(rows))


def load_batch(raw: bytes, format_name: str) -> Batch:
    return validate_document(decode_document(raw, format_name))


def submit_batch(raw: bytes, format_name: str,
                 accept: Callable[[Batch], None]) -> Batch:
    # Caller owns authentication, authorization and the trusted sink.
    batch = load_batch(raw, format_name)
    accept(batch)
    return batch


def main() -> None:
    original = {"version": 1, "batch_id": "B-1", "title": "O'Neil [sample]",
                "rows": [{"sku": "A1", "quantity": 0},
                         {"sku": "A2", "quantity": 7}]}
    wire = json.dumps(original, ensure_ascii=False, allow_nan=False).encode("utf-8")
    accepted: list[Batch] = []
    batch = submit_batch(wire, "json", accepted.append)
    print(f"accepted={batch.batch_id} rows={len(batch.rows)} total={sum(r.quantity for r in batch.rows)}")
    try:
        submit_batch(b"not a serialized object", "pickle", accepted.append)
    except ImportRejected as exc:
        print(f"rejected={exc} accepted_count={len(accepted)}")


if __name__ == "__main__":
    main()
```

### 6.4 Code walkthrough and internal execution trace

1. Module initialization defines policy constants, a regular-expression object, an exception class and two dataclasses. No request is parsed merely by importing this module. The main guard runs the demonstration only when the script is executed directly. Type annotations document interfaces; the explicit checks enforce boundary rules at runtime.
2. `decode_document` first validates the format selector. Because `or` short-circuits, a non-string does not undergo the format comparison. The exact bytes type prevents accidental coercion of an arbitrary in-process object. The byte-length check happens before decoding. It protects this function, not allocations that the caller has already made.
3. `raw.decode('utf-8', errors='strict')` produces text or raises `UnicodeDecodeError`. The boundary maps it to a fixed error code without copying the payload into the outward message. Passing text to `json.loads` means a leading BOM is not silently handled as an alternate byte encoding.
4. `check_depth` scans the characters once. `stack` tracks open structural containers; `in_string` and `escaped` track whether characters should be interpreted structurally. A backslash inside a string causes the next character to be skipped for quote-tracking purposes. It does not validate escape syntax; the decoder does that. A matching close removes the last opening container. An unmatched delimiter, unterminated string or unclosed structure is rejected. A fourth opening container is rejected before being appended. For valid JSON, this bounds the container nesting recognized by the subsequent parser.
5. `json.loads` parses the full document, invoking the fixed numeric and key callbacks. It rejects trailing non-whitespace content. `unique_object` compares decoded names using dictionary membership; `small_int` rejects long integer tokens before calling `int`; `reject_number` always raises the same safe exception. The callbacks may run in an order determined by document parsing, so if an input violates several rules the first reported error need not be the one a human notices first. Tests use single violations where possible.
6. `require_fields` checks exact dictionary type and equality of its key view against the expected set. There is no dynamic assignment from arbitrary keys, no default privilege, no arbitrary constructor selection and no silent ignoring of unknown fields. `identifier` uses a compiled regex and `fullmatch`, so the entire string must satisfy the grammar. The title is deliberately not sanitized for a particular future sink. The title rule checks Python code points, not grapheme clusters.
7. `validate_document` checks the version and each row. A boolean cannot pass `type(quantity) is int`. `seen` tracks previously validated SKUs. The cumulative total is nondecreasing because quantities are nonnegative, so exceeding 500 can be rejected immediately. Rows are only accumulated in a local list. They are converted to a tuple before returning the frozen `Batch`. `frozen=True` is useful for normal code discipline; it is not a sandbox against arbitrary Python code. The model consists only of immutable strings, integers, frozen row instances and a tuple.
8. `submit_batch` obtains a completely validated domain object and only then calls the supplied callback. The demo's `accepted.append` is a real in-memory effect. The `try/except` at the demo boundary handles only expected `ImportRejected` failures. Unexpected programming or sink errors are not swallowed. `raise ... from None` suppresses display of chained exceptions by default, not the existence of internal exception context; never serialize raw exception objects or unrestricted tracebacks to external clients.

Hand trace the successful input before running:

| Stage | Relevant state | Expected observation |
|---|---|---|
| Admission | `format_name == 'json'`; valid bytes within limit | Pass. |
| Preflight | `{` → `[` → `{` → `}` → `{` → `}` → `]` → `}` | Maximum depth 3; title brackets ignored. |
| Decoder | Unique keys; integer tokens `1`, `0`, `7` | Plain dict/list/str/int values. |
| Row 1 | `seen={'A1'}`; total 0 | Zero preserved. |
| Row 2 | `seen={'A1','A2'}`; total 7 | Valid range and total. |
| Domain | Two rows in tuple | One complete Batch returned. |
| Sink | Initially empty list | One appended Batch. |
| Second call | Format `pickle` | Immediate `format` rejection; count stays 1. |

Trace the title `quote " and slash \\` as a decoded string. JSON serialization escapes the embedded quote and backslash. The preflight must not confuse the escaped quote with a string terminator. The subsequent decoder reconstructs the original title; the validator checks it but does not modify it.

### 6.5 Run and predict output

```bash
python import_batch.py
python -O import_batch.py
```

Expected output for both commands (not a claim about your environment):

```text
accepted=B-1 rows=2 total=7
rejected=format accepted_count=1
```

Python optimization can remove `assert` statements. Because the importer uses explicit exceptions instead of assertions for boundary checks, its validation remains active in this demonstration. Do not use optimized mode for ordinary pytest verification; the point here is to demonstrate runtime validation separately from test assertions.

### 6.6 Automated security tests — `test_import_batch.py`

Design expected results from R1–R8 before reading the supplied tests. They use function-scoped data, small literal fixtures and exact rejection codes. The helper checks a real in-memory sink against a snapshot. In selected tests `monkeypatch` replaces the actual decoder with a failing sentinel to prove it is not reached; other tests exercise the real decoder and validation code. Do not mock the function under test just to obtain a green result.

```python
import json
from dataclasses import FrozenInstanceError

import pytest

import import_batch as app


@pytest.fixture
def document():
    return {"version": 1, "batch_id": "B-1", "title": "O'Neil [sample]",
            "rows": [{"sku": "A1", "quantity": 0},
                     {"sku": "A2", "quantity": 7}]}


def wire(doc):
    return json.dumps(doc, ensure_ascii=True).encode("utf-8")


def rejected(raw, fmt, code, accepted):
    before = accepted.copy()
    with pytest.raises(app.ImportRejected) as exc:
        app.submit_batch(raw, fmt, accepted.append)
    assert type(exc.value) is app.ImportRejected
    assert str(exc.value) == code
    assert accepted == before


def test_success_and_literal_text(document):
    accepted = []
    batch = app.submit_batch(wire(document), "json", accepted.append)
    expected = app.Batch(1, "B-1", "O'Neil [sample]",
                         (app.Row("A1", 0), app.Row("A2", 7)))
    assert batch == expected
    assert accepted == [expected]
    with pytest.raises(FrozenInstanceError):
        batch.rows[0].quantity = 99


@pytest.mark.parametrize("fmt", ["pickle", "marshal", "shelve", "yaml", "JSON", "", None, [], "json "])
def test_unsupported_formats_never_parse(document, monkeypatch, fmt):
    def forbidden(*args, **kwargs):
        pytest.fail("decoder called before admission")
    monkeypatch.setattr(app.json, "loads", forbidden)
    rejected(wire(document), fmt, "format", [])


@pytest.mark.parametrize("raw", [None, "{}", bytearray(b"{}"), memoryview(b"{}")])
def test_wrong_payload_type(raw):
    rejected(raw, "json", "payload_type", [])


@pytest.mark.parametrize("size", [4095, 4096, 4097])
def test_byte_boundary(document, size, monkeypatch):
    raw = wire(document)
    raw += b" " * (size - len(raw))
    assert len(raw) == size
    if size == 4097:
        def forbidden(*args, **kwargs):
            pytest.fail("oversize reached decoder")
        monkeypatch.setattr(app.json, "loads", forbidden)
        rejected(raw, "json", "size", [])
    else:
        assert app.load_batch(raw, "json").batch_id == "B-1"


@pytest.mark.parametrize("raw", [b"\xff", b"\xc3", "{}".encode("utf-16")])
def test_encoding(raw, monkeypatch):
    def forbidden(*args, **kwargs):
        pytest.fail("invalid encoding reached decoder")
    monkeypatch.setattr(app.json, "loads", forbidden)
    rejected(raw, "json", "encoding", [])


@pytest.mark.parametrize("raw", [b"", b"{", b"{}{}", b'{"x":}', b"[}", b'"abc', b"not a serialized object", b"\xef\xbb\xbf{}"])
def test_malformed(raw):
    rejected(raw, "json", "syntax", [])


@pytest.mark.parametrize("raw", [b"null", b"[]", b"42", b"true", b"{}", b'"name"'])
def test_root_structure(raw):
    rejected(raw, "json", "fields", [])


def test_raw_utf8_title_boundary(document):
    document["title"] = "é" * 80
    raw = json.dumps(document, ensure_ascii=False).encode("utf-8")
    assert len(document["title"]) == 80
    assert len(document["title"].encode("utf-8")) == 160
    assert app.load_batch(raw, "json").title == document["title"]
    document["title"] += "é"
    rejected(json.dumps(document, ensure_ascii=False).encode("utf-8"),
             "json", "title", [])


def test_depth_before_decoder(monkeypatch):
    def forbidden(*args, **kwargs):
        pytest.fail("too deep reached decoder")
    monkeypatch.setattr(app.json, "loads", forbidden)
    rejected(b'[[[[0]]]]', "json", "depth", [])


@pytest.mark.parametrize("title", ['[ { ] }', 'quote " and slash \\', 'Café', 'বাংলা', 'A/B <sample>', 'x' * 80])
def test_depth_ignores_string_syntax(document, title):
    document["title"] = title
    assert app.load_batch(wire(document), "json").title == title


@pytest.mark.parametrize("raw", [b'{"x":1,"x":2}', b'{"x":{"a":1,"a":2}}', b'{"x":1,"\\u0078":2}'])
def test_duplicate_keys(raw):
    rejected(raw, "json", "duplicate_key", [])


@pytest.mark.parametrize("token", [b"1.0", b"1e3", b"1e999", b"NaN", b"Infinity", b"-Infinity"])
def test_noninteger_numbers(token):
    rejected(b'{"x":' + token + b'}', "json", "number_format", [])


@pytest.mark.parametrize("token", [b"10000", b"-10000"])
def test_integer_length(token):
    rejected(b'{"x":' + token + b'}', "json", "number_length", [])


@pytest.mark.parametrize("key", ["version", "batch_id", "title", "rows"])
def test_missing_fields(document, key):
    del document[key]
    rejected(wire(document), "json", "fields", [])


def test_unknown_root_field(document):
    document["approved"] = True
    rejected(wire(document), "json", "fields", [])


@pytest.mark.parametrize("value", [True, False, 0, 2, "1", None])
def test_version(document, value):
    document["version"] = value
    rejected(wire(document), "json", "version", [])


@pytest.mark.parametrize("value", ["", "a1", "A" * 17, "A 1", "A\n", "Ａ1", 12, None])
def test_identifier(document, value):
    document["batch_id"] = value
    rejected(wire(document), "json", "identifier", [])


@pytest.mark.parametrize("value", ["", " ", "a" * 81, "hello\n", "\ud800", None, 1])
def test_title(document, value):
    document["title"] = value
    rejected(wire(document), "json", "title", [])


@pytest.mark.parametrize("items", [[], {}, None, [{"sku": f"A{i}", "quantity": 0} for i in range(11)]])
def test_row_count(document, items):
    document["rows"] = items
    rejected(wire(document), "json", "row_count", [])


@pytest.mark.parametrize("item", [{"sku": "A1"}, {"sku": "A1", "quantity": 1, "role": "admin"}, 1])
def test_row_fields(document, item):
    document["rows"] = [item]
    rejected(wire(document), "json", "fields", [])


@pytest.mark.parametrize("value", [True, False, -1, 101, "0", None, 9999, -9999])
def test_quantity(document, value):
    document["rows"][1]["quantity"] = value
    rejected(wire(document), "json", "quantity", [])


def test_duplicate_sku(document):
    document["rows"][1]["sku"] = "A1"
    rejected(wire(document), "json", "duplicate_sku", [])


@pytest.mark.parametrize("count,total", [(1, 100), (5, 500), (6, 501), (10, 500)])
def test_total_and_count(document, count, total):
    quantities = [min(100, max(0, total - i * 100)) for i in range(count)]
    document["rows"] = [{"sku": f"A{i}", "quantity": q} for i, q in enumerate(quantities)]
    if total > 500:
        rejected(wire(document), "json", "total", [])
    else:
        batch = app.load_batch(wire(document), "json")
        assert len(batch.rows) == count
        assert sum(row.quantity for row in batch.rows) == total


def test_rejection_preserves_existing_state_and_next_request(document):
    accepted = []
    good = wire(document)
    first = app.submit_batch(good, "json", accepted.append)
    document["rows"][1]["quantity"] = -1
    rejected(wire(document), "json", "quantity", accepted)
    assert accepted == [first]
    document["rows"][1]["quantity"] = 5
    second = app.submit_batch(wire(document), "json", accepted.append)
    assert accepted == [first, second]
    assert first.rows[1].quantity == 7
    assert second.rows[1].quantity == 5


def test_unexpected_sink_failure_is_not_validation_rejection(document):
    def failed_sink(_batch):
        raise OSError("synthetic sink failure")
    with pytest.raises(OSError, match="synthetic sink failure"):
        app.submit_batch(wire(document), "json", failed_sink)


def test_safe_error_message(document):
    document["batch_id"] = "synthetic private sentinel"
    with pytest.raises(app.ImportRejected) as exc:
        app.load_batch(wire(document), "json")
    assert str(exc.value) == "identifier"
    assert "sentinel" not in str(exc.value)
```

Run from the lab directory:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k 'byte_boundary or depth_before_decoder or duplicate_keys'
```

The complete supplied suite should collect 102 tests, and the expected result is that all pass without skips. Timings will vary. If collection differs, check the filenames, installed environment and parametrized cases. The final targeted command selects the named boundary and ambiguity checks; it is not a substitute for the full suite. A test is evidence about its specific assertions, inputs and environment, not a security certificate.

### 6.7 Why the test design matters

| Risk | Positive/negative tests and oracle | Why weaker tests are inadequate |
|---|---|---|
| Wrong format reaches decoder | `test_unsupported_formats_never_parse` supplies benign bytes and replaces decoder with a failing sentinel. | Checking an error only after parsing cannot establish ordering. |
| Oversize or deep input reaches decoder | 4095/4096/4097 padded bytes, depth 4, sentinel for rejected inputs. | Only checking huge malformed data would not verify exact inclusive boundary. |
| Grammar ambiguity | Duplicate root and nested keys; escape-equivalent key; quoted delimiters preserved. | Testing only one duplicate at the root misses nested objects and false rejection of ordinary strings. |
| Numeric coercion | Float/exponent tokens, nonstandard constants, integer length, bool/string/null and 0/100. | Equality alone may treat booleans and integers as equivalent in Python. |
| Unknown or missing field | Exact key checks for the root and rows. | Checking only required keys allows unnoticed extra authority-like fields. |
| Semantics and state | Duplicate SKU, totals 500/501, valid batch before and after rejection. | Testing one rejected row in an empty store can miss accidental partial commits. |
| Error policy | Fixed code and synthetic private sentinel, real callback raising OSError. | Catching broad `Exception` can hide real bugs or imply nonexistent rollback. |

In `rejected`, Arrange captures prior state, Act invokes the single operation expected to fail, and Assert checks the exact exception type, fixed code and final state. The test oracle is independent of the loader's logic. The normal tests pass the real decoder, validator and callback; the failing sentinel is used only for ordering tests. The fixtures contain synthetic data and are rebuilt for each test. Restoring monkeypatch state is pytest's responsibility at the end of each test.

There is no unsafe deserializer to patch in this implementation. Prove that property by reading the complete imports and dispatch logic as well as exercising the format gate. No test executes a dangerous payload. The no-call evidence is for the tested paths and implementation, not a general guarantee that future dependencies will never perform unexpected operations.

### 6.8 Guided debugging and a controlled negative control

Suppose an engineer reports that a 4096-byte document is rejected. Start with the specified inclusive limit, not the implementation. Reproduce with the small padded document in `test_byte_boundary`; run just `python -m pytest -q -k byte_boundary`. Determine whether failure occurs at admission or parsing by inspecting the exact rejection code. If the code is `size` at 4096 bytes, inspect the comparison against `MAX_BYTES`. Check that the fixture length is exactly 4096 and the document remains valid; whitespace padding is deliberate.

In a disposable copy of the guided file, temporarily change `len(raw) > MAX_BYTES` to `len(raw) >= MAX_BYTES`. This is a stricter off-by-one defect, not an unsafe loader. Predict which test will fail before running. Execute the targeted test; confirm the failure is specifically the expected valid boundary case. Restore only the production comparison; do not edit or remove the tests. Re-run the targeted and full suite. Keep the diff, commands and output. If no test failed, investigate collection and oracle quality. This is a selected defect-sensitivity check, not a mutation-testing score. Advanced mutation testing belongs to M20.

For a second diagnostic, inspect a malformed input such as `b'{"x":}'`. The preflight sees balanced delimiters, but the JSON decoder rejects the invalid value. That result is expected: preflight bounds structure, decoder validates syntax, schema validates shape. Do not modify preflight into a permissive parser or add fallback formats to avoid rejection.

Troubleshooting method: record exact command and version → isolate one failing input → state expected behavior → inspect the first violated contract → make one focused change → verify failure and recovery → review related cases. Avoid raw payload logging; for a synthetic local fixture you may inspect its known fields in your debugger, but real error reports should use stable codes and safe metadata.

### 6.9 Complexity, memory and resource reasoning

Let `n` be the size of the already-admitted input in bytes (at most 4096), `m` the decoded character count, `d` the maximum container depth (3), `r` the row count (≤10 after validation), and `k` the number of keys across parsed objects. The preflight scans `m` characters, requiring O(m) time and O(d) auxiliary stack space; `m` is at most `n` for valid UTF-8. The decoded string itself and parsed object graph require additional memory. Dictionary/set membership has expected constant-time cost for typical keys, not a universal worst-case guarantee. Duplicate checks have expected O(k) membership operations; actual decoder processing and object overhead depend on input and implementation. Row validation is expected O(r) membership work with O(r) storage, ignoring bounded string lengths. The identifier regex has a fixed small repetition range; the full request size further bounds the examined text.

Numeric example: 5 rows × 100 units = 500, which passes R6. Adding a sixth row with quantity 1 gives 501 and is rejected. Ten rows of 50 each also total 500; count and total are independent constraints. If `n=4096`, the size gate accepts; `n=4097` rejects before UTF-8 decoding. A two-stage parse can hold raw bytes, decoded text, parsed graph and domain objects at the same time. Do not estimate resident memory by counting only the 4096 payload bytes. The 4096-byte cap does not imply a 4096-byte memory budget or a guaranteed duration. No performance benchmark or hard memory test is required for this lesson. For production, instrument representative workload sizes, design admission/concurrency limits, and enforce appropriate worker isolation and deadlines where needed.

### 6.10 Operational constraints and cleanup

Use a fresh in-memory `accepted` list for each test or demonstration. The lab creates no persistent inventory file and accesses no network. If running in a disposable local directory, keep only sanitized evidence you intend to retain and remove the temporary directory through your normal file-management workflow after review. Do not apply recursive deletion commands to arbitrary user paths. No rollback of external state is needed for this lab. A callback raising after an external write would require a different design; do not infer atomicity from this test suite.

Do not add dynamic loader dependencies to satisfy unsupported input. Review the source for unrestricted reconstruction, arbitrary dispatch, hidden coercion, broad catches and test-only guards. Compile the exact files and run the tests; optional lint/type checks must use approved installed tools and be recorded if actually executed. No Bandit, dependency audit, coverage score or hosted CI result is asserted by the lab. Those controls are studied in their designated lessons.

## 7. Engineering decisions, limitations and common mistakes

### 7.1 Trade-offs

| Decision | Benefit | Cost / alternative |
|---|---|---|
| Data-only format instead of arbitrary objects | Smaller reconstruction capability; clearer cross-language contract. | Cannot faithfully serialize every Python class or graph. Explicit schema mapping required. |
| Reject unknown fields | Prevent accidental privilege/configuration widening; easier validation. | Strict version evolution; coordinate producer upgrades. An alternative explicit extension namespace needs its own contract. |
| Reject duplicate keys | Avoid parser disagreements and silent overwrites. | Additional callback and duplicate tracking; legacy producers with ambiguity must be corrected. |
| Reject all float tokens | Clear integer policy and bounded conversion. | Rejects otherwise valid JSON such as `7.0`; correct only for this contract. |
| Strict UTF-8 and printable title | Predictable encoding and a defined printable-character policy. | Excludes some otherwise meaningful Unicode sequences; does not replace output encoding. |
| Small byte/depth/row budgets | Reduced workload; easy to verify exact limits. | Large legitimate batches require a different bounded ingestion protocol, not arbitrary limit increases. |
| Separate decoder and validator | Independent review and testability. | More explicit interfaces; every public entry must preserve the intended order. |
| Construct frozen models only after validation | Clear typed interface and restricted normal mutation. | Dataclasses do not enforce authorization and are not a runtime security sandbox. |

### 7.2 Failure handling policy

Unsupported formats, malformed input and business violations are non-retryable for that same input under the same policy. A client should fix the request or use an approved format. An unexpected sink failure may be an operational incident; it should not be labelled as a bad JSON document. Retrying a sink failure may duplicate effects and is outside this lab's contract. The API or CLI adapter should translate stable rejection codes into documented client-facing errors without disclosing raw parser messages or sensitive contents. Actual status codes, logs, retry policy and observability are owned by M18 and later backend work. Distinguish “we refused before the sink” from “we attempted the sink and do not know its final state.”

### 7.3 Common misconceptions and corrective approaches

| Misconception / symptom | Reasoning and corrective approach |
|---|---|
| “I validate the object after unpickling.” | The loader may have performed behavior before returning; remove the unsafe loader from the untrusted path. |
| “The file has a `.json` extension.” | Extension is a hint; enforce protocol and parse with the intended decoder, no fallback. |
| “It came from our server, so it is safe.” | Establish producer, integrity, authorization and storage assumptions; internal systems can be compromised. |
| “Our model checkpoint has a hash.” | Verify against an independently trusted reference; the hash does not certify code or model safety. |
| “Read-only loading prevents side effects.” | Reconstruction capability can exceed the storage API's read/write mode. |
| “Use a safe YAML loader and everything is secure.” | Data-oriented loading reduces object-construction capability; schema, aliases, resource limits and later operations still matter. |
| “JSON never executes anything.” | Default data parsing differs from application hooks and later dispatch; do not let fields choose arbitrary behavior. |
| “A JSON schema handles every security issue.” | It checks the constraints it defines; parsing may already consume resources, and authorization and context-specific protections remain separate. |
| “NaN is simply another number.” | Nonstandard constants and nonfinite values can defeat business reasoning; define explicit policy. |
| “I will just cast every number to int.” | Coercion may accept strings, fractions and booleans and hide invalid data. |
| “The decoder accepted it, so it is valid.” | Syntax is one contract, not the application's complete schema or semantic policy. |
| “The parser rejected it, so state is safe.” | Verify no protected operation occurred; arbitrary reconstruction or a premature write may have happened. |
| “All tests passed, so any artifact is safe.” | Tests are scoped evidence, not proof against arbitrary inputs, dependencies, process compromise or future changes. |

### 7.4 Integration with other disciplines

- **Software/backend engineering:** API ingress should map external DTOs to explicit domain models and authorize actions independently. Use versioned message contracts; never interpret user data as code or classes.
- **Data engineering:** Validate incoming manifests and records before scheduling ingestion. Quarantine unsupported data without auto-opening it. Enforce file, expanded-size, record-count and schema policies; maintain reproducible provenance.
- **DevOps/SRE/platform:** Treat deployable configs and artifacts as software supply-chain inputs. Verify provenance and approved dependencies, limit worker privileges and resources, and avoid raw payloads in logs. Separate operational failures from invalid input.
- **Machine learning/MLOps:** Vet checkpoint and preprocessing formats. Restrict load capabilities, validate tensor shape/dtype/device budgets, and review architecture code independently. Model registry admission and model evaluation are separate gates.
- **Generative AI and agent engineering:** Model-produced JSON may be syntactically valid but is untrusted. Validate tool arguments and authority before acting; never permit generated loader names, paths or code to control arbitrary reconstruction. Prompt injection and agent authorization need additional controls beyond this Python lesson.
- **AI infrastructure:** Artifact intake may influence CPU, RAM, GPU memory and deployment state. Separate provenance checks, restricted parsing, admission quotas and workload isolation. A safe weight representation does not validate runtime operators or custom model code.

## 8. Independent practical exercises (no complete solutions supplied)

Use the same Python baseline, isolated environment, disposable directory and synthetic data policy as §6. For each exercise, create your own temporary module and tests; no additional curriculum directories are prescribed. Begin with a written contract and independently calculated outputs. Use the commands `python -m pytest --collect-only -q` and `python -m pytest -q` from the exercise directory. Record actual results, any blocked checks, and the reasoning for limits. Do not copy the guided implementation unchanged or have AI solve the exercise before your attempt. Review imports and loader capabilities manually; run available approved lint tools if appropriate, but scanner execution is not a mandatory dependency here. Keep only necessary sanitized evidence and clean up temporary files. These exercises have no production systems, credentials, real artifacts, external requests or unsafe object loading.

### Exercise A — Configuration snapshot importer (foundational)

**Objective:** independently design strict format admission, a new schema and exact validation before a callback. Prerequisites: §2–6 and M09. Tools: standard `json`, pytest; difficulty: foundational/intermediate. Implement `load_settings(raw: bytes, format_name: str)` and a wrapper that applies only valid settings to a synthetic in-memory list. The exact fields are `version` (integer 1), `mode` (one of `preview`, `summary`) and `max_records` (integer 1–50 inclusive, booleans excluded). Limit input to 256 bytes, UTF-8, no BOM, one JSON object, unique keys, integer-only numbers and no nested containers. Reject unknown formats and fields; use fixed error codes of your design. Do not coerce types, import loaders dynamically or read real configuration.

Example input `{"version":1,"mode":"preview","max_records":1}` should return a value with mode `preview` and count 1; the same document with `max_records:0` should be rejected. Write a table for 0,1,50,51, `true`, `"1"`, missing and unknown fields; 255/256/257 bytes; repeated mode keys; malformed data; and a valid request after a failure. Ensure unsupported format never invokes the decoder and rejected input never applies settings. Use harmless labels and bytes, not binary artifacts.

**Decompose:** define types and grammar; separate admission from parsing; define validation and protected callback; write tests from your table; implement; compare real results. Hints in increasing order: (1) shape and semantic rules are separate, (2) use an exact field set, (3) a fixed pairs hook can detect ambiguity. Troubleshooting: if `true` passes, inspect Python's integer type relationship; if exact maximum fails, examine the inclusive comparison. Deliver contract, implementation, tests, one red/green record from a safe stricter-boundary defect, and residual risk note. Acceptance: all defined cases pass; no state change on rejection; independent explanation of why decoder success does not authorize applying settings. No solution is provided.

### Exercise B — Reject ambiguous parser output (intermediate)

**Objective:** design a revised schema with nested objects and reliable duplicate detection. Prerequisites: §5.2 and pytest parametrization. Use local `load_manifest(raw, format_name)` returning a plain validated data model. Require exactly `schema` (integer 1) and `artifact` (object with exactly `name` and `size_bytes`); name is ASCII `[A-Z][A-Z0-9_-]{0,15}`, size is integer 0–1024. Accept only JSON in UTF-8, maximum 512 bytes, depth at most 2; reject repeated decoded keys at any level, extra fields, all noninteger numeric tokens and oversized inputs. Do not open or load the artifact itself.

Examples: `{"schema":1,"artifact":{"name":"A1","size_bytes":0}}` succeeds; a duplicate `name`, wrong type or `size_bytes:1025` fails. Design separate test cases for literal duplicates and equivalent escaped keys, depth 2 and 3, quoted braces in a field that is subsequently rejected by identifier policy, and the exact byte boundary. Verify whether the error originates at preflight, decoder or schema. Include a test that a missing check would fail; do not create exploit payloads or run any unsafe format. Hints: (1) dictionary conversion may lose duplicate information, (2) test nested cases before implementation, (3) decoder callbacks should not be controlled by document fields. Provide a trust-boundary diagram, code, test evidence and a paragraph on why passing the manifest does not establish the referenced artifact's provenance. Acceptance: all controls tested with independent oracles; no artifact I/O; no silent key overwrite.

### Exercise C — Code review and bounded ingress adapter (advanced within scope)

**Objective:** connect the previous resource-exhaustion lesson to safe reconstruction. Prerequisites: 17.10, §5.5 and M06 resource handling. Assume a caller supplies a trusted blocking binary stream adapter that honors requested read sizes, and an untrusted format label. Write `read_and_load(stream, format_name)` using Exercise B's loader. Enforce the format policy before reading; consume at most 513 bytes to decide whether the 512-byte cap is exceeded. Support short reads; stop at EOF; reject before parsing when oversized; distinguish stream I/O errors from invalid content. Document who closes the stream (choose caller ownership and keep it open, or explicit transfer and close it consistently). No actual files beyond synthetic temporary fixtures are needed.

Use `io.BytesIO` or a small fake returning at most 3 bytes per read. Test 0, 511, 512 and 513 bytes, invalid encoding, short reads, a simulated OSError and a valid request after failure. For valid size-boundary fixtures pad a valid document with whitespace. Record requested read sizes and demonstrate no unbounded read. An oversized input must not invoke the loader; use a narrow failing sentinel, plus actual successful integration. Hints: (1) EOF is not the same as a short read, (2) reason about remaining budget plus one sentinel byte, (3) the caller may already have allocated bytes, so describe the precise guarantee. Troubleshoot incorrect boundary behavior using a small deterministic reproduction. Acceptance: no unsafe loader, no network, no more than the stated read budget under the adapter contract, explicit ownership and recovery evidence. Deliver a contract, implementation, tests and a review of residual blocking-time and process-memory risks. A real transport deadline is outside this exercise.

### Exercise D — Model artifact admission review (integrated engineering assessment)

**Objective:** design the admission policy rather than load an actual model. Difficulty: advanced conceptual/integrated; prerequisites: §4 and §5.6, threat modelling. Use a synthetic in-memory manifest and fictional artifact identifiers. The service should accept only a designated data-oriented weight format and known schema version, approved producer identity, trusted expected digest reference, declared tensor count ≤8 and total declared size ≤4096 bytes (teaching limits). The test harness must use a fake artifact reader with benign bytes, not real models, signatures or unsafe deserialization. Treat digest/approval verification as a trusted dependency with a documented test stub; do not implement cryptography. A valid manifest alone must never trigger inference.

Write a decision table for an unapproved producer, unknown format, incorrect expected digest result, excessive declared size, unknown schema, unreviewed architecture, and a fully approved synthetic case. Explicitly state that declared size does not prove actual size; require a separate bounded artifact reader contract. Sketch interfaces for `approve_manifest` and a trusted admission result; assert no model-reader invocation on rejection. Distinguish that downstream reader from the trusted digest-verification dependency: in a real system digest verification must be tied to the exact bytes and may itself read the artifact. Include a review of a hypothetical design that falls back to unrestricted object loading, and propose a migration policy without opening unknown files. Hints: (1) approval and parsing are different, (2) integrity is not behavior, (3) a loader can be a sink, (4) later inference requires its own authorization and resource controls. Deliver a threat register (at least five risks, owner, control, evidence, residual risk), testable interface contracts, synthetic decision tests, and a concise architecture decision. Acceptance: independently explain what each gate proves and does not prove; no actual artifact loading, no claims of real cryptographic verification, model accuracy or production readiness. No complete solution is supplied.

## 9. Knowledge assessment and mastery verification

### 9.1 Retrieval and reasoning questions

Answer without AI or the lesson text first; then consult the relevant sections and correct your explanation. Use concrete counterexamples, not memorized slogans.

1. What is the difference between serialization, text encoding and deserialization? Why is a binary representation not inherently safer than text?
2. At which point can an unrestricted reconstructor cause effects, and why is post-load type checking insufficient?
3. Compare pickle, shelve, marshal and ordinary JSON with respect to capability, trust and compatibility.
4. What does `allow_code=False` in Python 3.13 marshal restrict, and why is it not a safe-untrusted-data setting?
5. How can a data-oriented JSON parser be followed by unsafe application behavior? Name two separate boundaries.
6. Why are a filename, a content-type field and a valid signature different from a safe-loader decision?
7. Why does `isinstance(True, int)` matter? What should an exact integer-only contract do?
8. What information is lost if a duplicate-key check is applied only to an already-decoded dictionary?
9. Explain the three JSON numeric callbacks. How would a decimal-valued protocol differ?
10. For this schema, draw the maximum legal nesting. Why must a quote-aware check ignore bracket characters inside strings?
11. Explain why a length check on existing bytes cannot protect the caller's earlier allocations. Give one complementary control.
12. Distinguish the effect of an invalid input from an unexpected callback failure. Why would retrying the latter require additional reasoning?
13. What does a model artifact digest prove relative to a trusted reference? What does it not prove?
14. Why is restrictive weights loading not equivalent to a complete sandbox or production authorization?
15. How would you demonstrate that unsupported formats are rejected before any parser call? What test double is justified?
16. Which parts of this lab remain unverified for a real network service, persistence system or model registry?

### 9.2 Independent defense against AI-assisted coding errors

Before asking an AI tool for a solution, write the acceptance table and at least three independent holdout cases. Keep the expected values outside the agent's edit scope. If AI proposes a change, inspect the source diff including tests and imports. Challenge the following possible claims: “checking the type after loading is enough”, “JSON is always secure”, “we can support legacy files with a fallback”, “the dataclass validates its types”, “signature equals safety”, or “a passing test means no side effects occurred”. Explain the correct behavior with a counterexample or a small safe test. Reject changes that add unrestricted loaders, weaken format or size checks, broaden exception assertions, delete tests or mock the implementation itself.

Run the collected test inventory before and after each change. Record actual output and hashes or diffs when demonstrating defect detection. Verify the unchanged tests still fail for an intentionally stricter boundary defect, then restore the implementation. Ask a reviewer to select a withheld case after you finish; do not change the oracle in response to a failure. Independently implement a changed contract (e.g. maximum total 400, or a new versioned schema) and explain which tests must change because the requirements changed, not to conceal a defect. Never supply real secrets or untrusted executable artifacts to an AI tool.

### 9.3 Evidence packet and lesson-level readiness gate

Record the lesson ID, learner, date, Python/interpreter/OS, approved tool versions, exact commands, input contract, fixture descriptions, expected outputs, actual outputs, test collection count, pass/fail/skip counts, before/after diff, failure cause, safety assumptions, residual risks and verification limitations. Separate documented behavior, expected output, actual observation, and proposed production safeguards. Keep exercises and evidence local, using the approved shared templates when available.

| Gate | Required demonstration |
|---|---|
| G1 Concept | Explain reconstruction-time behavior, distinguish data-only parsing from unsafe object loading, and select an appropriate format for four scenarios. |
| G2 Architecture | Draw input-to-sink diagram and identify authorization, parser, validation, resource and provenance responsibilities. |
| G3 Implementation | Write a strict JSON boundary without copying the guided implementation; reject unsupported formats before decoder, preserve legitimate input, enforce exact schema/semantics. |
| G4 Verification | Pass independently defined normal, boundary, malformed, duplicate, wrong-type, oversized and failure cases; prove no sink call on rejection; verify a subsequent valid request. |
| G5 Debugging | Demonstrate a failing boundary test for the intended defect, minimal correction, full rerun and unchanged expected results. |
| G6 Independence | Complete at least Exercises A and B without AI-generated solutions; independently defend one of C or D and a reviewer-selected holdout. |
| G7 Safety and limitations | No unsafe object loading, unauthorized resources or real secrets; accurately explain what remains unverified. |

All applicable gates require evidence; reading this file or copying successful output is insufficient. If a tool, prerequisite or environment is unavailable, mark the relevant gate blocked and revisit it; if a requirement fails, mark needs rework. This lesson does not replace the formal module completion gate or establish production readiness. The lesson's evidence requirements are proposed instructional criteria and do not override approved curriculum governance.

## 10. Curriculum connections and next step

M17.01 established the distinction between input and instructions; 17.08 made the boundary visible in a threat model; 17.10 established resource budgets. Here the parser selection itself became a sensitive operation, and an explicit data contract separated reconstruction from business effects. In subsequent lessons you will apply the same control ordering to file paths (17.03), external commands (17.04), SQL (17.09), secrets/configuration, HTTP requests and package provenance. The Module 17 secure file and command validation lab will combine defensive input selection, no-effect rejection and residual-risk documentation. Later M18 covers operational configuration and recovery, M20 advances verification depth, and later ML/AI engineering applies the same reasoning to real data and artifact pipelines.

Your next scheduled topic is `03-path-traversal-and-safe-file-handling.md`. Do not advance just because the guided tests pass: complete the independent evidence and resolve any readiness blockers first.
