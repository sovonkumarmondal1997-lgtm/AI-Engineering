# 07 — Validation at boundaries and fail-fast vs recovery

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `06-Exceptions-Validation-and-Resource-Management/`  
**Subcategory:** `SC03-Boundary-Validation-and-Recovery-Policy/`  
**Scheduled position:** 07/88 (category), 07/14 (module)  
**Teaching baseline:** Python 3.13; standard library only.  
**Estimated focused study:** 4–6 hours, including independent practice; use demonstrated mastery rather than elapsed time as the progression criterion.

## 1. Purpose and learning outcomes

A program can execute without raising an exception and still destroy the meaning of its data. For example, an inventory service that replaces every malformed quantity with zero may generate valid integers and produce a correct mathematical sum of incorrect inputs. This is *silent data corruption*: the program represents rejected, unknown or malformed information as though it were valid.

Earlier lessons taught you to distinguish failures, raise and catch precise exceptions, preserve causes and release resources. This lesson combines those mechanisms into a design discipline: decide what counts as valid **before** processing; decide whether a failure permits continuation **before** catching it; make every intentional rejection observable. The next lesson explains why assertions cannot enforce these external contracts. The module project will integrate validation and file cleanup. Module 07 will extend the same ideas to real text, CSV, JSON, JSONL and CLI boundaries.

After completing this file, you should independently be able to:

- Identify application, function and trust boundaries; describe why internal values are only trustworthy for the guarantees already established.
- Write precise input contracts, including types, field presence, lengths, formats, ranges, semantic relationships and limits.
- Convert text when conversion is part of the contract, but reject incompatible structured values without guessing their intended meaning.
- Separate record-level invalidity from unusable configuration, unreadable sources and programmer defects.
- Compare fail-fast, rejection, controlled normalization, skipping, quarantine and bounded retry using a decision table.
- Implement a batch processor that accounts for every record it has processed when it returns a complete report, never pretends an aborted batch completed, and propagates unexpected failures.
- Verify boundaries, policy decisions, data conservation, resource cleanup and absence of confidential values in outward errors using independent evidence.

This lesson does not implement a production schema framework, authorization system, transaction engine, streaming parser, external network client or comprehensive observability platform. Those belong to later modules. All operational examples are small, local and synthetic.

## 2. Prerequisites and entry diagnostic

You should already be comfortable with values, `type`, strings, `int`, comparisons, short-circuiting, conditions, loops, lists, dictionaries, functions and return values (C01 Modules 02–05). From Module 06, revisit:

| Previous file | Required capability |
|---|---|
| 01 — Exceptions, validation and useful errors | Distinguish conversion from semantic validation; document a function contract. |
| 02 — Syntax, runtime and logic errors and tracebacks | Compare expected and actual output and trace the real cause of a failure. |
| 03 — Try, except, else, finally and raise | Catch only the operation whose failure you understand; let other failures propagate. |
| 04 — Exception hierarchy, specific catches and cleanup | Distinguish `ValueError`, `TypeError`, `OSError` and specific subclasses. |
| 06 — Exception chaining, notes and custom hierarchies | Preserve the original cause when translating a lower-level error. |
| 05 — With statement, resource lifetime and file-handle cleanup | Own and close a file even on exceptional exits. |

Before reading further, answer without AI: (1) What are the types of `0`, `'0'`, `False` and `None`? (2) What happens if `int('abc')` executes? (3) Does `if not value` distinguish missing input from zero? (4) If a caller raises `RuntimeError` outside your `try` block, can its `except ValueError` handler catch it? (5) What does a file's `.closed` property tell you? If you cannot explain any answer, reproduce a small experiment from the relevant preceding lesson. Do not infer mastery from a completed roadmap.

## 3. How to study and run the examples safely

Use your installed Python 3.13 interpreter; run `python --version` and `python -c "import sys; print(sys.executable)"` and record the output. On a system where the command is `python3` or `py -3.13`, substitute that command consistently. No package installation, external API, GPU, special OS permission or paid resource is necessary. Work in a new private scratch directory outside the canonical curriculum tree. Save each code block with its indicated filename; snippets in the same guided lab share a directory. Do not create extra canonical curriculum files. Run one script at a time with `python filename.py`. The output blocks below are **expected** output, not your observed results.

Use only the supplied tiny fixtures. The lab caps batches at 100 already-materialized records, IDs at 16 characters, text quantities at 32 characters in the introductory parser, config text at 16 characters and retry attempts at three. These are teaching limits, not universal security thresholds. The in-memory checks do not bound resources already consumed by upstream decoding or parsing. No network calls or sleeps are performed; the retry examples simulate immediate outcomes. For a real process, bound input bytes before parsing and impose suitable timeouts, deadlines, isolation and resource budgets. Never experiment with actual large hostile inputs, real secrets, unknown code or unauthorized files. Stop an unexpectedly long-running lab, inspect the code and reduce it to the supplied fixture. Temporary file demonstrations use `TemporaryDirectory`; normal/exceptional context exit removes its scratch contents, subject to OS and cleanup failures. Keep a sanitized evidence log and delete your scratch scripts when no longer needed.

Study in this order: read the contract → predict the examples by hand → run them → trace state and failures → implement guided code → design negative tests → attempt independent exercises → explain your design and evidence without assistance. Avoid reading the guided implementation before writing your own proposed decision table.

## 4. Boundaries, trust and contracts from first principles

### 4.1 What is a boundary?

A boundary is a point where data or control crosses from one responsibility, representation or trust domain into another. A Python function call is a logical boundary. An HTTP request crossing from a client into a server, a file being decoded into Python strings, and a model feature vector arriving at a prediction service are examples of application or representation boundaries. A trust boundary is where the receiving component cannot assume the sender has enforced the receiving component's requirements.

A boundary does not imply that all data is hostile. Data can be invalid by accident: a stale spreadsheet, a different schema version, a truncated file, a missing value, a wrongly configured service or a bug in another internal component. A value being authenticated, encrypted or produced internally does not establish its semantic validity. Conversely, a correctly validated quantity does not prove the caller may place an order.

| Boundary | Incoming representation | Guarantee to establish |
|---|---|---|
| User input | Text | Accepted syntax, conversion and business range |
| Structured record | Plain Python dictionary after parsing | Required/allowed keys, exact field types and rules |
| Configuration | File contents or supplied parameters | Supported policy, required values, bounds before processing |
| Domain function | Already validated values or unknown caller input | Documented preconditions, ownership and result invariant |
| External system | Bytes/messages/responses | Format, limits, integrity and compatibility for that operation |
| Output/publication | Validated results plus status | Consistency, permissions, truthful completeness and safe diagnostics |

A validated value is trusted **for the particular contract, at the time it was checked**. A mutable dictionary can change after a check. Our single-threaded lab assumes the input list and records are not changed while processing; it constructs new accepted dictionaries containing immutable strings and integers. Real shared mutable state may require immutable records, ownership transfer, locking, transactional checks or validation immediately before the action. A time-of-check/time-of-use gap is the interval during which a fact that was true can become false (e.g. inventory becomes unavailable); validating a quantity does not reserve stock.

### 4.2 The language of an input contract

A contract defines permissible inputs and outputs and how failures are represented. A *schema* describes data structure, required fields and rules. A *precondition* is a condition required before an operation; a *postcondition* is a guarantee after normal completion; an *invariant* is a condition that must remain true at specified points in the algorithm. Validation enforces a contract; parsing interprets syntax; normalization converts permitted alternate representations to a chosen canonical form. Recovery is a policy for what happens after a known failure, not a property of a particular exception class.

Suppose a purchase quantity is an exact integer in the inclusive range 0–1000. Then `1000` is valid, `1001` is not; `0` is a legitimate value, not missing. The business contract determines whether it is meaningful to order zero. Here zero is allowed to represent an explicit no-unit record. Another system might require at least one unit. Do not confuse a teaching policy with a universal business rule.

| Input | Text-input contract | Structured exact-integer contract |
|---|---|---|
| `'42'` | Parse to 42 | Reject type |
| `42` | Reject nontext caller value | Accept |
| `' 42 '` | Accepted by the existing bounded `int` parser | Reject type |
| `True` | Reject type | Reject type (not quantity 1) |
| `42.0` | Reject type | Reject type (even though equal to 42) |
| `0` | Reject type | Accept |
| `None` | Reject type | Reject type (not default zero) |
| `'1001'` | Parses, fails range | Reject type |

These two contracts are deliberately different. The earlier lessons accept Python's base-10 `int` text grammar (including valid signs, underscores, surrounding whitespace and Unicode decimal digits), within a character limit and value range. A structured schema here requires an exact Python `int`; it must not silently coerce strings, floats or booleans. If a protocol requires ASCII digits only, write that narrower grammar explicitly rather than pretending `int` itself enforces it.

### 4.3 Pipeline: validate before irreversible work

```text
External data
    |
    v
Bound input size, authenticate/authorize where required
    |
    v
Decode and parse under limits ---- invalid framing/source --> abort source
    |
    v
Check schema and field types ---- invalid record ----------> policy decision
    |
    v
Check format, range, cross-field and domain rules ----------> policy decision
    |
    v
Perform business logic on validated values
    |
    v
Stage result, reconcile counts, check output contract
    |
    v
Publish only if the chosen policy permits it
```

The order is conceptual: enforce relevant resource and authorization limits at the correct stages, and recheck state-dependent business rules at the point they matter. Do not perform irreversible writes, transfers or model-training updates merely because some fields passed. Parse safely before semantic checks; a schema validator cannot undo CPU or memory already consumed by a parser. Authorization, parameterized SQL, context-aware escaping and safe output handling are separate controls; validation alone is not a full security solution.

## 5. Type, format, range and semantic validation

### 5.1 Distinguish missing, null, empty and false values

`key in record` tests presence; indexing retrieves the value; `record.get(key)` defaults to `None` when absent, which may be indistinguishable from an explicitly supplied `None`. `if not value` rejects all false-valued objects, including zero. That can be correct for some contracts, but not ours. Use explicit checks instead. The Boolean type is a subclass of `int`, so `isinstance(True, int)` is true; `type(True) is int` is false. An exact-type check is appropriate for a narrow primitive schema, not necessarily for general-purpose polymorphic Python interfaces. Use `isinstance` when the contract explicitly accepts subclasses.

### Demonstration A — type, presence and truthiness

```python
# run: boundary_types.py
for row in ({}, {'qty': None}, {'qty': 0}, {'qty': False}, {'qty': '0'}):
    if 'qty' not in row:
        print('missing')
        continue
    value = row['qty']
    print(type(value).__name__, bool(value), type(value) is int)
print('bool is int subclass:', isinstance(True, int))
```

Expected:

```text
missing
NoneType False False
int False True
bool False False
str True False
bool is int subclass: True
```

Trace each row: only the first is absent; the remaining four have a present key. Neither truthiness nor equality is a reliable substitute for the required type and presence checks. For an exact integer, checking type before range also prevents an inappropriate comparison with `None` or a string. A supplied `False` should not be accepted because it compares equal to zero.

### 5.2 Parsing versus domain checks

```python
# run: text_contract.py
def parse_quantity(raw):
    if type(raw) is not str:
        raise TypeError('quantity must be text')
    if len(raw) > 32:
        raise ValueError('quantity text too long')
    try:
        quantity = int(raw)
    except ValueError as original:
        raise ValueError('quantity must be integer text') from original
    if not 0 <= quantity <= 1000:
        raise ValueError('quantity outside 0..1000')
    return quantity

for raw in ('42', ' 42 ', '', 'abc', '-1', '1001', '0', True, '1_0'):
    try:
        value = parse_quantity(raw)
    except (TypeError, ValueError) as error:
        print(type(error).__name__, str(error))
    else:
        print('accepted', value)
```

Expected:

```text
accepted 42
accepted 42
ValueError quantity must be integer text
ValueError quantity must be integer text
ValueError quantity outside 0..1000
ValueError quantity outside 0..1000
accepted 0
TypeError quantity must be text
accepted 10
```

The `try` contains only conversion. The type guard avoids converting a Boolean or another object's custom conversion methods. The text-length bound prevents excessive integer conversion work in this small lab. Python versions since 3.11 can also enforce a decimal integer string-conversion limit; do not rely on the interpreter's global setting as an application-level length contract. The raised messages are static, but the original cause can contain the input, so the demo prints only the known outer message and never a full chain. Production outward errors should be generated from permitted codes rather than arbitrary exception text. `int` conversion does not prove the quantity is nonnegative, and range validation does not prove that stock exists.

### 5.3 Format, allowlists and business meaning

The ID contract used below is a synthetic reference code of one to sixteen characters, only ASCII letters, decimal digits and hyphens. It allows repeated references and case differences, and does not trim or change case. The allowed character set is deliberately narrow for this field, not a policy for names or general multilingual text. Reject rather than remove unexpected characters: removing a character from an identifier may change which entity it refers to. A real account ID can be correctly formatted and still not belong to the caller; check authorization independently.

Syntactic validation establishes the representation (type, shape and grammar). Semantic validation establishes domain acceptability (range, consistency and required business relationships). Length can serve both syntactic and resource policies. For two quantities, a cancellation count must not exceed the original count. Both fields might be valid individually but invalid together.

```python
# run: semantic_pair.py
def remaining_units(ordered, cancelled):
    for value in (ordered, cancelled):
        if type(value) is not int:
            raise TypeError('counts must be integers')
        if not 0 <= value <= 1000:
            raise ValueError('count outside 0..1000')
    if cancelled > ordered:
        raise ValueError('cancelled exceeds ordered')
    return ordered - cancelled

for ordered, cancelled in ((5, 2), (5, 5), (3, 4), (True, 0)):
    try:
        print('remaining', remaining_units(ordered, cancelled))
    except (TypeError, ValueError) as error:
        print(type(error).__name__, str(error))
```

Expected:

```text
remaining 3
remaining 0
ValueError cancelled exceeds ordered
TypeError counts must be integers
```

The subtraction runs only after the individual and cross-field rules hold. The postcondition is `0 <= remaining <= ordered`. A general precondition about real inventory is not checked here; this function operates on a supplied snapshot, with no reservation or transaction. When the data comes from an untrusted caller, explicit validation must remain active in optimized execution. Assertion-specific behavior is taught next, not used to enforce these requirements.

## 6. Fail-fast, recovery and the responsibility to decide

Fail-fast means stop the affected operation as soon as a known condition makes proceeding unsafe or meaningless. It does not mean every exception must terminate the entire Python process. A server may reject one request and continue serving others. A startup configuration failure may require the whole service to refuse startup. A record validation error may be isolated to one item only if the surrounding data is still interpretable and a policy permits partial success.

Recoverable means that a safe, documented alternative exists for this operation and its state. A missing *optional* input might legitimately use a documented default; a missing required input cannot. An invalid record may be corrected only under a defined rule that preserves intent, preferably with audit evidence. A programming defect is not automatically recoverable merely because it is a subclass of `Exception`. The same `ValueError` can represent invalid user data, invalid program configuration or a defect in a calculation. Context and provenance determine the response.

### 6.1 Decision table — decide before writing handlers

| Observed failure | Scope | Preferred policy | Why / evidence required |
|---|---|---|---|
| Required config absent, unknown mode or invalid budget | Whole operation | Fail-fast before business processing | No known safe policy; report config category without secrets. |
| Required source absent or unreadable | Source / batch | Abort source | Cannot assert that any records were read; do not return a successful empty batch. |
| Malformed source framing makes later record boundaries ambiguous | Source | Abort source | Skipping arbitrary bytes/lines can invent records; parser-specific recovery belongs to Module 07. |
| One independently framed record has invalid quantity | Record | Reject in strict mode; quarantine metadata in recovery mode | Continue only if other records are interpretable and partial results are allowed. |
| Explicitly permitted surrounding whitespace in numeric text | Field | Normalize by specified parser | The contract allows this representation; not an error or speculative correction. |
| Required quantity missing | Record | Reject, never default to zero | Missing data and legitimate zero have different meanings. |
| Invalid optional field with documented default | Field / record | Use default only for the documented absence case | Invalid supplied values need their own policy; record provenance if consequential. |
| Confirmed transient fault in a safe read | Operation | Bounded retry, then propagate | Known retryable error, safe semantics, limits and diagnostic evidence. |
| Write timed out, outcome unknown | Operation | Stop / reconcile or use a verified idempotency contract | Repeating may duplicate side effects. |
| Unexpected `TypeError`, `RuntimeError` or logic defect | Program | Propagate, diagnose, repair | Do not label unknown bugs as rejected customer records. |
| Required security or authorization check fails | Request | Deny by default | Format validity cannot grant privileges. |

*Reject* means refuse the invalid unit. *Skip* means move on without using it, but its rejection must remain observable. *Quarantine* means isolate rejected information for review; in this lab we quarantine **only position and error code**, not the rejected payload. A real secure quarantine store needs an approved data-handling, retention, access and deletion policy. *Correction* means applying an explicit, authorized transformation, not guessing a value. *Retry* means trying the operation again, not fixing invalid data. These choices can be combined at different levels, but they must be clearly specified.

### 6.2 Why silent defaults are dangerous

```python
# run: silent_default.py
raw_values = ['4', 'bad', '0']
wrong_total = 0
for raw in raw_values:
    try:
        quantity = int(raw)
    except ValueError:
        quantity = 0  # deliberately wrong policy
    wrong_total += quantity
print('misleading:', wrong_total, 'accepted', len(raw_values))

accepted = []
rejected = []
for position, raw in enumerate(raw_values, start=1):
    try:
        quantity = int(raw)
    except ValueError:
        rejected.append((position, 'QTY_FORMAT'))
    else:
        accepted.append(quantity)
print('accounted:', sum(accepted), 'accepted', len(accepted),
      'rejected', len(rejected))
print(rejected)
```

Expected:

```text
misleading: 4 accepted 3
accounted: 4 accepted 2 rejected 1
[(2, 'QTY_FORMAT')]
```

This small fixed fixture isolates the accounting issue; the production-style lab below enforces a full schema and range. The total is 4 in both versions; the first falsely claims three valid observations. A metric based on record count, e.g. mean of accepted quantities, would be 4/3 instead of 4/2 = 2. A dashboard, ML training set or invoice reconciliation can be distorted even when the sum appears correct. Never choose a fallback solely because it avoids an exception. In a recovery pipeline, account for input record count, accepted count, rejected count and reason distribution. An aborted read cannot claim a known total if the source was never fully inspected.

## 7. Recovery boundaries and safe retries

A retry is appropriate only when the failure is plausibly temporary **and** another attempt has acceptable effects. An idempotent operation is one whose intended effect is unchanged by repeating the same operation under its contract. A read-only fetch is often safe to retry, although it may return a changed snapshot or incur resource costs. A payment, resource creation or model-training update may already have succeeded even though its acknowledgement was lost. Without a deduplication/idempotency contract or reconciliation, retrying can apply an effect twice. Even read retries can amplify overload or generate API charges.

Set an attempt budget (including the initial call), per-attempt timeout and an overall deadline for real external operations. A production policy may need increasing delays, jitter (randomized delay), cancellation, circuit breaking and coordinated retry limits across layers. Do not nest retry loops without accounting for their multiplied attempts. A timeout setting depends on the specific API and does not guarantee all forms of I/O are interruptible. No actual remote call is made here; this is a finite, deterministic simulation of retry *control flow* only. The callable is trusted test code that immediately returns or raises a synthetic `TimeoutError` for a known repeat-safe read; it is not supplied by an untrusted user.

```python
# file: retry_read.py
def retry_safe_read(operation, attempts=3):
    """Only for a known repeat-safe read with immediate simulated outcomes."""
    if type(attempts) is not int or not 1 <= attempts <= 3:
        raise ValueError('attempts must be an integer from 1 to 3')
    for attempt in range(1, attempts + 1):
        try:
            return operation()
        except TimeoutError:
            if attempt == attempts:
                raise
```

```python
# run: retry_demo.py
from retry_read import retry_safe_read

calls = []

def simulated_read():
    calls.append('call')
    if len(calls) < 3:
        raise TimeoutError('synthetic transient fault')
    return '42'

print('result:', retry_safe_read(simulated_read), 'attempts:', len(calls))

calls.clear()

def always_timeout():
    calls.append('call')
    raise TimeoutError('synthetic transient fault')

try:
    retry_safe_read(always_timeout, attempts=2)
except TimeoutError:
    print('exhausted:', len(calls))

calls.clear()

def forbidden_read():
    calls.append('call')
    raise PermissionError('synthetic permanent fault')

try:
    retry_safe_read(forbidden_read)
except PermissionError:
    print('not retried:', len(calls))
```

Expected:

```text
result: 42 attempts: 3
exhausted: 2
not retried: 1
```

| Attempt | First simulation | Decision |
|---:|---|---|
| 1 | Timeout | Budget remains; try again |
| 2 | Timeout | Budget remains; try again |
| 3 | Returns text | Return result; no further calls |

`TimeoutError` is an `OSError` subclass, but catching every `OSError` would also retry permanent failures such as missing files or access denial. Here the narrow handler is valid only because the callable contract establishes that this particular timeout is retryable. A real service may use different exception types and a timeout may not be retryable; do not copy this function as a production HTTP client. It has no time enforcement, delay or cancellation mechanism beyond ordinary propagation. A successfully returned `'42'` still needs separate validation. Keep validation outside the retry so invalid returned data is not retried. Track real retry attempts at the appropriate operational boundary; do not report a recovered timeout as though it never occurred.

## 8. Guided engineering lab — bounded order-record processing

### 8.1 Problem, objective and contract

Difficulty: intermediate within Module 06. Use C01 dictionaries, lists, loops, function calls and the error classes from File 06. The goal is a deterministic pure processor for tiny independently framed synthetic records, with a separate policy validated before iteration. It is not a file-format parser or database writer. All rows are already represented as plain Python data from a trusted parser or fixture; arbitrary executable objects, concurrent mutation and arbitrary upstream allocation are outside the contract. The learner should write the test cases first and independently modify the lab after understanding it.

| Element | Requirement |
|---|---|
| `records` | Exact list, 0–100 elements, stable during processing. Each item is independently framed; record position is one-based. |
| Record | Exact dict with exactly two exact string keys: `id` and `qty`; missing and extra fields are invalid. |
| `id` | Exact string, 1–16 characters from ASCII letters, digits and `-`. No implicit normalization. Reference labels may repeat; no uniqueness or authorization guarantee. |
| `qty` | Exact int, 0–1000 inclusive. `bool`, string, float, `None` and out-of-range integers are rejected. |
| `mode` | Exact string: `strict` or `quarantine`; invalid configuration is fatal before any record work. |
| `max_rejections` | Exact int 0–100; in quarantine mode, maximum tolerated rejected records; strict mode ignores the threshold but validates it. |
| Expected record failures | `RecordError` with one controlled static reason code. First failing rule determines the reason; do not claim all errors were collected. |
| Fatal failure | `ConfigurationError`, `SourceError`, or `BatchRejected` for strict/budget abort; unexpected failures propagate unchanged. No result dictionary is returned. |
| Complete report | `status` (`complete` or `complete_with_rejections`), `observed`, `accepted_count`, `rejected_count`, `total_quantity`, `accepted`, `rejected`, `reason_counts`. |
| Accepted list | New dicts containing validated `id` and `qty`, in input order. |
| Rejected list | Only numeric record position and static code; preserve input order; never raw payload, ID or traceback. |
| Publication | Return in-memory report only after traversal completes. No file/database write, external side effect or partial commit. |

Use these codes consistently: `RECORD_TYPE`, `RECORD_FIELDS`, `ID_TYPE`, `ID_LENGTH`, `ID_FORMAT`, `QTY_TYPE`, `QTY_RANGE`. Reject wrong-shaped records before accessing fields. Reject wrong types before length, iteration or arithmetic. Type validation on all keys is important even when expected keys compare equal to other Python objects. The narrow schema is not intended as a general sandbox for hostile objects; it assumes plain deserialized data.

The distinction between previous `parse_quantity` and this `validate_record` is deliberate: text conversion is legitimate at a text boundary; a value of the wrong type *inside an untrusted record* becomes a known `RecordError` here. A programming error such as a `TypeError` from implementation code is not caught and relabeled. These classes are lesson-local, not a replacement for the previously frozen error classes or a stable cross-package API.

### 8.2 Design before coding

```text
validate_policy(mode, budget)
    -> validated configuration or ConfigurationError
validate_source(records)
    -> bounded input list or SourceError
for each independently framed record:
    try validate_record(raw)
    except RecordError:
        record safe position + reason
        if strict or budget exceeded: raise BatchRejected (chain cause)
        otherwise continue
    else:
        append canonical record
        add quantity
return report after traversal
```

Choose the policy before accessing the source in an application entry point. The pure batch function validates policy before source shape or records; if the caller already opened a file to build the list, the earlier acquisition cannot be undone by this guard. In a real application validate configuration at startup before opening the input when feasible. A source that cannot produce trustworthy independently framed records must fail at the source boundary, not be converted into an empty list.

During processing, `accepted_count + rejected_count` equals the number of classified records. In a complete report, that number equals `len(records)`. `total_quantity` is the sum of accepted quantities only. `sum(reason_counts.values())` equals rejected count. The invariant is meaningful only for complete traversal or an explicitly scoped observed prefix, never a claim about unknown remaining data. In strict/budget-aborted mode no complete report is produced; `BatchRejected` identifies the triggering record and policy and preserves the record cause. No earlier accepted item is committed because this function only stages in memory. Actual database/file atomic publication requires later techniques.

### 8.3 Implementation

Create the following file in your scratch directory. The small class declarations are the inheritance preview from File 06; `class X(ValueError)` creates a distinct exception type that can be caught specifically. The single string passed to `RecordError` is its controlled code; no raw values enter that message. `enumerate(records, start=1)` pairs each row with its one-based position. `dict.get(code, 0)` is appropriate here because an absent *counter* genuinely means zero occurrences, unlike an absent quantity.

```python
# file: boundary_batch.py
ID_CHARS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-'


class RecordError(ValueError):
    """One record violates the schema; message is a controlled reason code."""


class ConfigurationError(ValueError):
    """The operation has no valid processing policy."""


class SourceError(ValueError):
    """The already-materialized source violates its container contract."""


class BatchRejected(ValueError):
    """Strict policy or rejection budget prevents a complete report."""


def validate_policy(mode, max_rejections):
    if type(mode) is not str or mode not in ('strict', 'quarantine'):
        raise ConfigurationError('mode must be strict or quarantine')
    if type(max_rejections) is not int or not 0 <= max_rejections <= 100:
        raise ConfigurationError('max_rejections must be an integer in 0..100')


def validate_source(records):
    if type(records) is not list:
        raise SourceError('source must be a list of independently framed records')
    if len(records) > 100:
        raise SourceError('source exceeds 100 records')


def validate_record(raw):
    if type(raw) is not dict:
        raise RecordError('RECORD_TYPE')
    if (len(raw) != 2 or
            any(type(key) is not str for key in raw) or
            'id' not in raw or 'qty' not in raw):
        raise RecordError('RECORD_FIELDS')
    record_id = raw['id']
    quantity = raw['qty']
    if type(record_id) is not str:
        raise RecordError('ID_TYPE')
    if not 1 <= len(record_id) <= 16:
        raise RecordError('ID_LENGTH')
    if any(char not in ID_CHARS for char in record_id):
        raise RecordError('ID_FORMAT')
    if type(quantity) is not int:
        raise RecordError('QTY_TYPE')
    if not 0 <= quantity <= 1000:
        raise RecordError('QTY_RANGE')
    return {'id': record_id, 'qty': quantity}


def process_batch(records, mode='strict', max_rejections=10):
    validate_policy(mode, max_rejections)
    validate_source(records)
    accepted = []
    rejected = []
    reason_counts = {}
    total = 0
    for position, raw in enumerate(records, start=1):
        try:
            record = validate_record(raw)
        except RecordError as error:
            code = str(error)  # from our validator's fixed codes only
            rejected.append({'position': position, 'code': code})
            reason_counts[code] = reason_counts.get(code, 0) + 1
            if mode == 'strict':
                raise BatchRejected(f'strict rejection at record {position}') from error
            if len(rejected) > max_rejections:
                raise BatchRejected(f'rejection budget exceeded at record {position}') from error
        else:
            accepted.append(record)
            total += record['qty']
    return {
        'status': 'complete_with_rejections' if rejected else 'complete',
        'observed': len(records),
        'accepted_count': len(accepted),
        'rejected_count': len(rejected),
        'total_quantity': total,
        'accepted': accepted,
        'rejected': rejected,
        'reason_counts': reason_counts,
    }
```

`and`/`or` short-circuit: once the dict length is invalid, we need not iterate keys. Once a non-string key is encountered, the key membership checks are not executed. `any` stops at the first disallowed item. The ID membership test checks each character against a fixed string; this is an allowlist, not an attempt to enumerate every dangerous character. The return value is newly constructed; callers cannot modify the original row by changing the returned dict. The `try` covers only `validate_record`. The calculation and append are in `else`, so a defect in successful processing does not become a record rejection. The catch is meaningful because we own the validator's `RecordError` contract; do not catch all `ValueError` from a broad pipeline or trust arbitrary externally defined error classes as safe messages. There is no input mutation, no hidden fallback and no public traceback.

For this lab, rejected entries are built even if strict/budget-aborted, but remain local; the raised exception gives the triggering record position and chained reason. This does not provide a complete or partial report to the caller. If operational policy requires counts for the observed prefix on fatal failure, design a separate explicit aborted-report contract with `complete=False`, counts of classified prefix and unprocessed/unknown remainder; never present those counts as complete. The independent exercise asks you to design that variant.

### 8.4 Run the guided fixture and trace it

```python
# run: batch_demo.py
from boundary_batch import BatchRejected, ConfigurationError, process_batch

rows = [
    {'id': 'A-1', 'qty': 3},
    {'id': 'B-2', 'qty': -1},
    {'id': 'C-3', 'qty': 0},
    {'id': 'D-4', 'qty': True},
    {'id': 'E-5'},
    {'id': 'F-6', 'qty': 1000},
]
report = process_batch(rows, mode='quarantine', max_rejections=3)
print(report['status'], report['observed'], report['accepted_count'],
      report['rejected_count'], report['total_quantity'])
print(report['accepted'])
print(report['rejected'])
print(report['reason_counts'])
for mode, budget in (('strict', 3), ('quarantine', 2), ('unknown', 3)):
    try:
        process_batch(rows, mode, budget)
    except BatchRejected as error:
        print('aborted:', str(error), 'reason:', str(error.__cause__))
    except ConfigurationError:
        print('aborted: invalid configuration')
```

Expected:

```text
complete_with_rejections 6 3 3 1003
[{'id': 'A-1', 'qty': 3}, {'id': 'C-3', 'qty': 0}, {'id': 'F-6', 'qty': 1000}]
[{'position': 2, 'code': 'QTY_RANGE'}, {'position': 4, 'code': 'QTY_TYPE'}, {'position': 5, 'code': 'RECORD_FIELDS'}]
{'QTY_RANGE': 1, 'QTY_TYPE': 1, 'RECORD_FIELDS': 1}
aborted: strict rejection at record 2 reason: QTY_RANGE
aborted: rejection budget exceeded at record 5 reason: RECORD_FIELDS
aborted: invalid configuration
```

Trace of the complete quarantine run:

| Position | Outcome | Accepted so far | Rejected so far | Quantity total |
|---:|---|---:|---:|---:|
| 1 | valid 3 | 1 | 0 | 3 |
| 2 | QTY_RANGE | 1 | 1 | 3 |
| 3 | valid 0 | 2 | 1 | 3 |
| 4 | QTY_TYPE | 2 | 2 | 3 |
| 5 | RECORD_FIELDS | 2 | 3 | 3 |
| 6 | valid 1000 | 3 | 3 | 1003 |

At record 5, the count equals the budget (3), so the operation may continue. With budget 2 it exceeds the budget, so abort before record 6. Strict mode aborts at record 2; it does not claim record 6 was processed. The report status is not simply `success`; downstream code must decide whether `complete_with_rejections` is acceptable. Counts are classified records, not database commits. An empty source produces a complete report with zero observations; a missing source is a different failure. All rejected records are represented even when repeated reason codes occur; the reason distribution is a summary, not a replacement for the per-position record.

## 9. Distinguish bad records from an unreadable source

A source-level failure destroys the assumption that an input batch is available or safely interpretable. The following real-file demonstration uses an authorized temporary directory and tiny configuration/data fixtures. It reads up to 17 **characters** for configuration and 33 for the one-value data-file preview (one extra character beyond each 16- or 32-character limit); explicit UTF-8; permitted surrounding whitespace by `.strip()`; exact allowed mode after normalization. This is a minimal File 05 preview, not general config-file parsing. A missing required config is not a default; invalid config should stop work before records are processed. The fixture directory is private and we never accept user-supplied paths. Use `with` so that the handle closes on ordinary failures. File acquisition and operating-system I/O failures propagate as `OSError` or its subclasses; malformed UTF-8 raises `UnicodeDecodeError` and is fatal here. The caller prints controlled categories only. Do not expose paths or raw config values.

```python
# run: source_boundary.py
from pathlib import Path
from tempfile import TemporaryDirectory
from boundary_batch import ConfigurationError, process_batch, validate_policy


def read_mode(path):
    with open(path, encoding='utf-8') as handle:
        raw = handle.read(17)
    if len(raw) > 16:
        raise ConfigurationError('mode text too long')
    mode = raw.strip()
    validate_policy(mode, 3)
    return mode


def run_job(path, rows):
    mode = read_mode(path)  # acquire policy before any record processing
    return process_batch(rows, mode, max_rejections=3)


def read_single_quantity(path):
    """Minimal required data-file preview; no full record parser yet."""
    with open(path, encoding='utf-8') as handle:
        raw = handle.read(33)
    if len(raw) > 32:
        raise ValueError('quantity text too long')
    try:
        quantity = int(raw)
    except ValueError as original:
        raise ValueError('quantity must be integer text') from original
    if not 0 <= quantity <= 1000:
        raise ValueError('quantity outside 0..1000')
    return quantity


def demo():
    rows = [{'id': 'A', 'qty': 2}, {'id': 'B', 'qty': -1}]
    with TemporaryDirectory() as directory:
        root = Path(directory)
        valid = root / 'valid.txt'
        invalid = root / 'invalid.txt'
        malformed = root / 'malformed.txt'
        missing = root / 'missing.txt'
        with open(valid, 'x', encoding='utf-8') as handle:
            handle.write('quarantine\n')
        with open(invalid, 'x', encoding='utf-8') as handle:
            handle.write('unknown\n')
        with open(malformed, 'xb') as handle:
            handle.write(b'\xff')
        for path in (valid, invalid, malformed, missing):
            try:
                report = run_job(path, rows)
            except ConfigurationError:
                print('fatal: invalid configuration')
            except UnicodeDecodeError:
                print('fatal: invalid encoding')
            except OSError:
                print('fatal: required configuration unavailable')
            else:
                print(report['status'], report['accepted_count'], report['rejected_count'])
        quantity_file = root / 'quantity.txt'
        with open(quantity_file, 'x', encoding='utf-8') as handle:
            handle.write('2')
        for path in (quantity_file, missing):
            try:
                quantity = read_single_quantity(path)
            except OSError:
                print('fatal: required data source unavailable')
            else:
                print('data quantity:', quantity)


if __name__ == '__main__':
    demo()
```

Expected:

```text
complete_with_rejections 1 1
fatal: invalid configuration
fatal: invalid encoding
fatal: required configuration unavailable
data quantity: 2
fatal: required data source unavailable
```

The first run has a recoverable record because the policy source is readable and valid and the input rows are independently available. The second, third and fourth configuration attempts cannot run a valid job. The final two attempts isolate a required data-file boundary: one reads a quantity of 2, the other raises an actual missing-file error. The single invalid UTF-8 byte is a deliberately tiny synthetic fixture, not a general binary processing exercise. The same principle applies to any required data file: if open/read/decoding fails before trustworthy records are available, do not turn the exception into `[]`. A malformed CSV quote may invalidate framing for later lines; a JSONL record may have independent line boundaries if those are still trusted. Later Module 07 establishes parser-specific conditions and safe output. A config length limit in text characters does not establish a byte budget on underlying buffering; avoid untrusted streams or special files in this demonstration.

## 10. Automated verification — test policy, not just syntax

### 10.1 Test plan and acceptance oracle

A test oracle is an independent specification of the correct result. Write expected cases before running code. Testing only happy paths or verifying that a function returns a dictionary cannot establish correctness. Test invalid types, missing/extra keys, malformed IDs, exact endpoints, budget equality/exceedance, empty source, invalid policy before any record work, unknown exceptions, no input mutation and privacy-safe rejection output. Test attempts and failure propagation for the retry helper. Use the actual validator and processor for normal and negative cases; use narrowly scoped fault injection only to demonstrate an unexpected failure escaping the real control flow. No tests are replaced by mocks of the function under test.

| Case | Expected outcome |
|---|---|
| Exact integers 0, 1000 | Both accepted; 1000 total |
| -1, 1001 | QTY_RANGE |
| `True`, `False`, `'3'`, `3.0`, `None` | QTY_TYPE |
| Missing, extra or non-string key | RECORD_FIELDS |
| Non-dict record | RECORD_TYPE |
| Empty ID, 17-character ID | ID_LENGTH |
| Non-ASCII, newline or space in ID | ID_FORMAT |
| Wrong type for ID | ID_TYPE |
| Invalid config plus invalid source | ConfigurationError (policy first) |
| 101 rows | SourceError before iteration |
| One rejected; budget 1 | Complete with rejection |
| Two rejected; budget 1 | BatchRejected at second rejection; no returned report |
| Strict with any rejection | BatchRejected with original reason as cause |
| Unanticipated validator defect | Original exception escapes |
| Complete report | Counts reconcile, reasons count all rejects, total matches accepted records |
| Temporary timeout then success | Exactly required calls; returns result |
| Exhausted timeout / permanent failure | Propagates; bounded calls / one call |

`unittest` is the standard-library test framework. The `TestCase` subclass and assertion methods are a narrow preview of Module 09, not an OOP lesson. `self.assertEqual` compares actual and expected; `self.assertRaises` verifies a specific exception; `self.subTest` labels individual table-driven cases. These framework method calls are not Python `assert` statements and remain executed under `python -O`. The `mock.patch` context temporarily replaces a known function for a single fault-injection check, then restores it. Do not use this tool to simulate success of the function you are supposed to test. This is deliberate local test code only.

```python
# test: test_boundary_batch.py
import unittest
from unittest.mock import patch
from boundary_batch import (
    BatchRejected, ConfigurationError, RecordError, SourceError,
    process_batch, validate_record,
)
from retry_read import retry_safe_read


class BoundaryTests(unittest.TestCase):
    def assert_code(self, raw, code):
        with self.assertRaises(RecordError) as caught:
            validate_record(raw)
        self.assertEqual(str(caught.exception), code)

    def test_quantity_endpoints(self):
        rows = [{'id': 'A', 'qty': 0}, {'id': 'B', 'qty': 1000}]
        report = process_batch(rows)
        self.assertEqual(report['accepted'], rows)
        self.assertEqual(report['total_quantity'], 1000)
        self.assertEqual(report['status'], 'complete')

    def test_quantity_wrong_types(self):
        for value in (True, False, '3', 3.0, None, []):
            with self.subTest(value=type(value).__name__):
                self.assert_code({'id': 'A', 'qty': value}, 'QTY_TYPE')

    def test_quantity_range(self):
        for value in (-1, 1001):
            self.assert_code({'id': 'A', 'qty': value}, 'QTY_RANGE')

    def test_record_shape(self):
        self.assert_code([], 'RECORD_TYPE')
        for row in ({}, {'id': 'A'}, {'id': 'A', 'qty': 1, 'extra': 2},
                    {1: 'A', 'qty': 1}):
            with self.subTest(size=len(row)):
                self.assert_code(row, 'RECORD_FIELDS')

    def test_id_rules(self):
        for record_id, code in ((1, 'ID_TYPE'), ('', 'ID_LENGTH'),
                                ('a' * 17, 'ID_LENGTH'), ('é', 'ID_FORMAT'),
                                ('A B', 'ID_FORMAT'), ('A\n', 'ID_FORMAT')):
            with self.subTest(code=code):
                self.assert_code({'id': record_id, 'qty': 1}, code)
        self.assertEqual(validate_record({'id': 'Ab-9' * 4, 'qty': 1})['id'],
                         'Ab-9' * 4)

    def test_configuration_precedes_source(self):
        with self.assertRaises(ConfigurationError):
            process_batch(None, mode='unknown')
        for budget in (-1, 101, True, '2'):
            with self.subTest(budget=budget):
                with self.assertRaises(ConfigurationError):
                    process_batch([], max_rejections=budget)

    def test_source_limits(self):
        for source in (None, (), [{}] * 101):
            with self.assertRaises(SourceError):
                process_batch(source)
        row = {'id': 'A', 'qty': 1000}
        report = process_batch([row] * 100)
        self.assertEqual(report['observed'], 100)
        self.assertEqual(report['total_quantity'], 100_000)

    def test_empty_source(self):
        self.assertEqual(process_batch([]), {
            'status': 'complete', 'observed': 0, 'accepted_count': 0,
            'rejected_count': 0, 'total_quantity': 0, 'accepted': [],
            'rejected': [], 'reason_counts': {},
        })

    def test_quarantine_accounting(self):
        rows = [{'id': 'A', 'qty': 4}, {'id': 'B', 'qty': -1},
                {'id': 'C', 'qty': -2}, {'id': 'D', 'qty': 0}]
        report = process_batch(rows, 'quarantine', 2)
        self.assertEqual(report['status'], 'complete_with_rejections')
        self.assertEqual(report['observed'], 4)
        self.assertEqual(report['accepted_count'], 2)
        self.assertEqual(report['rejected_count'], 2)
        self.assertEqual(report['accepted'], [rows[0], rows[3]])
        self.assertEqual(report['rejected'], [
            {'position': 2, 'code': 'QTY_RANGE'},
            {'position': 3, 'code': 'QTY_RANGE'},
        ])
        self.assertEqual(report['reason_counts'], {'QTY_RANGE': 2})
        self.assertEqual(report['total_quantity'], 4)
        self.assertEqual(report['observed'],
                         report['accepted_count'] + report['rejected_count'])
        self.assertEqual(report['rejected_count'], sum(report['reason_counts'].values()))

    def test_all_rejected(self):
        report = process_batch([{}, {}], 'quarantine', 2)
        self.assertEqual(report['accepted_count'], 0)
        self.assertEqual(report['rejected_count'], 2)
        self.assertEqual(report['status'], 'complete_with_rejections')
        self.assertEqual(report['total_quantity'], 0)

    def test_strict_first_failure(self):
        rows = [{'id': 'A', 'qty': 3}, {'id': 'B', 'qty': -1}, {}]
        with self.assertRaises(BatchRejected) as caught:
            process_batch(rows, 'strict')
        self.assertEqual(str(caught.exception), 'strict rejection at record 2')
        self.assertIsInstance(caught.exception.__cause__, RecordError)
        self.assertEqual(str(caught.exception.__cause__), 'QTY_RANGE')

    def test_budget_exceeded_and_zero(self):
        for budget, position in ((1, 2), (0, 1)):
            with self.subTest(budget=budget):
                with self.assertRaises(BatchRejected) as caught:
                    process_batch([{}, {}], 'quarantine', budget)
                self.assertEqual(str(caught.exception),
                                 f'rejection budget exceeded at record {position}')
                self.assertEqual(str(caught.exception.__cause__), 'RECORD_FIELDS')

    def test_no_input_mutation_or_aliasing(self):
        rows = [{'id': 'A', 'qty': 5}]
        report = process_batch(rows)
        report['accepted'][0]['qty'] = 9
        self.assertEqual(rows, [{'id': 'A', 'qty': 5}])

    def test_redacted_reject(self):
        marker = 'SYNTHETIC_SECRET_MARKER'
        report = process_batch([{'id': marker, 'qty': 2}], 'quarantine', 1)
        self.assertNotIn(marker, repr(report))
        self.assertEqual(report['rejected'], [{'position': 1, 'code': 'ID_LENGTH'}])

    def test_unexpected_failure_propagates(self):
        failure = RuntimeError('injected programmer defect')
        with patch('boundary_batch.validate_record', side_effect=failure):
            with self.assertRaises(RuntimeError) as caught:
                process_batch([{'id': 'A', 'qty': 1}], 'quarantine', 3)
        self.assertIs(caught.exception, failure)

    def test_fatal_policy_does_not_validate_records(self):
        with patch('boundary_batch.validate_record') as probe:
            with self.assertRaises(ConfigurationError):
                process_batch([{}], 'unknown')
            probe.assert_not_called()


class RetryTests(unittest.TestCase):
    def test_eventual_success(self):
        calls = []
        def operation():
            calls.append(1)
            if len(calls) < 3:
                raise TimeoutError('synthetic')
            return '42'
        self.assertEqual(retry_safe_read(operation), '42')
        self.assertEqual(len(calls), 3)

    def test_exhaustion(self):
        calls = []
        def operation():
            calls.append(1)
            raise TimeoutError('synthetic')
        with self.assertRaises(TimeoutError):
            retry_safe_read(operation, 2)
        self.assertEqual(len(calls), 2)

    def test_permanent_failure(self):
        calls = []
        def operation():
            calls.append(1)
            raise PermissionError('synthetic')
        with self.assertRaises(PermissionError):
            retry_safe_read(operation)
        self.assertEqual(len(calls), 1)

    def test_invalid_budget_never_calls(self):
        calls = []
        def operation():
            calls.append(1)
        for budget in (0, 4, True, '2'):
            with self.assertRaises(ValueError):
                retry_safe_read(operation, budget)
        self.assertEqual(calls, [])


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run `python -m unittest -v test_boundary_batch` from the scratch directory, then `python -O -m unittest -v test_boundary_batch`. Expected summary in each mode: 20 test methods, `OK` (durations and output formatting vary). Subtests are additional cases within methods; don't count them as separate methods. A single non-passing test means the lab is not yet complete. Record observed output and interpreter version. Execute all seven standalone demonstrations (`boundary_types.py`, `text_contract.py`, `semantic_pair.py`, `silent_default.py`, `retry_demo.py`, `batch_demo.py`, `source_boundary.py`); verify the exact expected outputs. The two helper modules define functions and are imported by scripts/tests; they are not additional standalone demos.

### 10.2 Demonstrate test effectiveness with deliberate defects

In a separate temporary copy of `boundary_batch.py`, replace `type(quantity) is not int` with `not isinstance(quantity, int)`. Predict which test detects Boolean acceptance; run the entire unchanged suite. Restore the original, then change `len(rejected) > max_rejections` to `len(rejected) >= max_rejections`. Predict which test detects rejection at the allowed threshold. Run the entire unchanged suite again. A deliberately broken implementation should produce a failure or error, not green tests. Restore the correct code and rerun both modes. Do not delete or alter tests to make mutants pass. Keep only the correct code as your working copy, and record the actual failing test names. This controlled mutation exercise does not involve any production data.

### 10.3 Systematic troubleshooting

| Symptom | Possible root cause | Investigation and fix |
|---|---|---|
| True accepted | `isinstance` or `int()` coercion used for a strict schema | Check type first; reproduce `True` and `False`. |
| Zero rejected | Truthiness treated as missing | Check presence and exact type separately. |
| Batch stops at budget equality | `>=` instead of `>` | Trace 0, 1 and 2 rejected for budget 1. |
| Empty batch appears after missing file | File exception replaced by `[]` | Separate source failure from actual empty input. |
| Valid rows reported as invalid | Handler covers unrelated calculation or broad `ValueError` | Narrow catch to the domain validator and specific class. |
| Count discrepancy | Rejections not recorded, duplicate updates or wrong denominator | Trace each record; reconcile observed count and reason counts. |
| Invalid config processed rows | Policy checked inside the loop or after side effects | Validate once before traversal or acquisition. |
| Retry loop never terminates | No cap or budget reset | Count attempts, validate bound before calling, propagate exhaustion. |
| Sensitive payload printed | Raw input or cause/traceback logged outward | Map known codes to safe responses; restrict internal diagnostics. |

When debugging, reproduce the smallest case, state the contract, predict the correct decision, identify the failing statement and trace the path. Fix the underlying rule, then run the negative case and regression tests. Keep error categories consistent; do not change the contract just because a test fails. Unexpected exception diagnostics may contain private information, so inspect only synthetic local tracebacks and preserve authorized diagnostic evidence safely.

## 11. Engineering design, trade-offs and resource limits

### 11.1 Separate policy, validation, processing and presentation

Our code divides responsibilities: `validate_policy` knows allowed operation choices, `validate_source` knows container bounds, `validate_record` knows field rules, `process_batch` knows recovery and accounting. An application boundary translates report status or known fatal error into a safe user response and selects whether publication is allowed. The validator must not decide to skip a row or retry a service, because it cannot know the surrounding operation's consistency requirements. A low-level function should not call `exit()` or print generic success on error. This separation allows tests to evaluate field correctness separately from operational policy, while preserving failure causes for diagnosis.

| Design choice | Advantages | Trade-offs |
|---|---|---|
| Strict whole-batch rejection | Strong completeness requirement, no returned partial result | One invalid record blocks otherwise useful results; remediation required. |
| Quarantine-and-continue | Useful independent records available; measurable quality loss | Partial results may bias downstream metrics; must have clear budget and status. |
| Correct known representations | Better interoperability when rule is unambiguous | Speculative correction can change identifiers, money or model features. |
| Explicitly typed schema | Prevents unwanted coercion and catches producer mismatches | Less permissive; versioned producer/consumer agreement needed. |
| Permissive text parser | Convenient at a text boundary | Broad grammar may conflict with a protocol; document actual accepted syntax. |
| Collect all accepted/rejected metadata | Easy reconciliation and inspection in small batch | Retains memory proportional to batch; not appropriate for arbitrary streams. |
| Count-only diagnostics | Lower retained storage | Less per-record traceability unless a separate authorized audit channel exists. |

### 11.2 Complexity and numerical reasoning

Let `n` be the number of records, `L` the maximum accepted ID length (16) and `k` the number of reason categories (at most seven). The lab prechecks list length and rejects more than 100 rows. The record structure check examines at most two keys after its length guard. ID validation scans at most `L` characters, each against a fixed 63-character allowlist. The per-record loop is bounded by O(1 + L) operations under a small built-in primitive model; with fixed `L` and quantity bounds, processing a fully traversed batch uses O(n) such operations. Python integers are arbitrary precision; do not claim universal constant-time arbitrary-size arithmetic or string comparisons. Rejected input objects may already be huge, and dictionary hash/key equality and upstream parsing costs are outside this simple model. This analysis assumes ordinary built-in data and bounded per-field work, not a performance benchmark. Early abort may process only a prefix.

Space for the returned accepted and rejected lists is O(n) entries plus retained bounded IDs; the reason dictionary is O(k) and counters are small. The original input list is already in memory and remains outside the returned allocation count; we do not claim constant memory. A complete valid batch of 100 rows at qty 1000 has maximum total 100 × 1000 = 100,000. The rejection list can hold up to 100 entries on a completed recovery run. A budget exceeded path can temporarily hold one entry above the permitted budget, but no more than the source cap. No external storage, CPU time or network usage is measured. The retry example uses at most three callable invocations; the time of a real invocation is not bounded by this loop alone. Choose practical resource limits and validate raw bytes, depth, record framing and parser budgets upstream in real workloads.

### 11.3 Security, operational reliability and evidence

- Bound input and operations before allocating or parsing whenever possible. Do not accept arbitrary callables, paths or objects from an untrusted request.
- Use allowlists that fit the specific field and purpose; do not apply the ID grammar to human names or arbitrary text. Distinguish canonicalization from changing meaning.
- Never silently substitute a required field, swallow an unexpected exception, or retry indefinitely. Enforce explicit runtime checks, not optimization-dependent assertions.
- Keep raw input, original causes, tracebacks and internal file paths out of outward errors. The lab retains only static rejection codes and positions; even these may be sensitive in some deployments. Accepted records are legitimate data, not automatically safe logs. Use authorized diagnostic access, redaction, bounded retention and review; do not log the entire report in production.
- A complete in-memory report does not imply a durable write, atomic commit or successful external action. Use transaction and safe-publication techniques in later modules. Fail-fast after effects have already happened cannot undo them. Resource cleanup is not rollback.
- Avoid claiming that a recoverable error is gone because the retry eventually worked; observe retries and final result. Never claim success for an operation with unknown outcome. Verify any user-facing status and downstream acceptance policy.
- Review contracts when producer versions change; missing/new fields may indicate a schema mismatch rather than random bad rows. A high rejection rate can reveal a broken source. The budget here prevents processing beyond a chosen rejection count, not a statistical or universally appropriate quality threshold.

## 12. Real-world engineering applications

| Discipline | Boundary and policy example |
|---|---|
| Software/backend engineering | Validate order requests before domain writes; reject malformed request, let infrastructure failure reach service error handling. A valid customer ID still needs authorization. |
| Data engineering | Validate schema and type for each independently framed record; quarantine with safe evidence only if dataset contract permits it. Stop on unreadable source or invalid schema version. Reconcile counts before downstream publication. |
| DevOps/SRE/platform | Validate configuration at startup, fail readiness if mandatory configuration is invalid; do not start a job with a guessed default. Bound retries to avoid escalating overload. |
| ML engineering | Enforce feature contracts (types, units, shape, missing-value rules). A zero-imputed invalid sensor value can bias training; use a documented imputation strategy fitted appropriately, not a generic fallback. Reject incompatible model metadata before inference. |
| MLOps | Validate training/evaluation dataset identity and schema; fail a pipeline if a required artifact is unreadable. Track rejected counts and dataset-quality policy; compare metrics only with known denominators. |
| Generative AI/agent engineering | Treat generated structured output and tool arguments as untrusted; validate schema and permissions before action. A retry of a side-effecting tool call can duplicate an external action. Use controlled error codes; never expose prompts or credentials in diagnostic notes. |
| AI infrastructure | Validate token budgets, job configuration and allowed resource settings before scheduling. Distinguish transient read failures from an unknown state of an expensive training/inference job. Bound retries and reconcile outcomes. |

These are engineering transfer examples, not claims that the tiny lab is production-ready or integrates these systems. Advanced distributed reliability, network APIs, model validation, security, observability and transaction design are taught in their respective later modules and disciplines.

## 13. Independent coding exercises — attempt without AI first

Use the same Python version, scratch environment, no network and tiny synthetic inputs from §3. For each exercise, write the input/output contract, expected cases and policy table before coding. Deliver your source code, test cases, command transcripts, a brief dry run, failure analysis, resource/security notes and a short explanation without AI. No complete solutions are supplied. Use hints progressively, only when blocked. Cleanup scratch data at the end; never use real identifiers, secret values or external services. Acceptance requires actual observed results, not simply copying expected outputs.

### Exercise 1 — separate absence, type and range (beginner)

**Objective and prerequisites:** Use dictionaries, membership, exact type guards and explicit exceptions; §§4–5. Implement a pure validator `read_limit(settings)` for an exact dict containing a required `limit` exact integer in 1–100. Ignore no unknown keys: reject extra keys. Return the integer, or raise an appropriate documented exception with a safe static message. Empty dict and present `None` must be distinguishable by reason. Do not use truthiness or coerce strings. Small inputs only (at most two fields in test fixtures); no I/O. Expected cases: `{'limit': 1}` → 1; `{'limit': 100}` → 100; `{}` → missing; `{'limit': None}` and `{'limit': True}` → type error; `{'limit': 0}` and `{'limit': 101}` → range; `{'limit': '5'}` → type; `{'limit': 5, 'extra': 1}` → extra field. Wrong container → type. Decompose: shape → presence → type → range. Hint 1: use membership before indexing. Hint 2: compare the exact type before arithmetic. Test all categories, both endpoints and a wrong container in normal/optimized modes. Deliver reason table and test results. Pass when all specified cases are correct, no inputs mutate and required validation is explicit. Explain why a missing field and zero must not become the same value. Fixed small-field work, no retained resources.

### Exercise 2 — distinguish normalization from unauthorized correction (intermediate)

**Objective and prerequisites:** String processing, parsing, `raise`, chained exceptions and §§5–6. Implement a text-boundary `parse_sku_count(raw)` with a deliberately different protocol from `parse_quantity`: exact `str`, at most eight ASCII decimal digits, at least one digit; leading zeroes allowed; no whitespace, signs, underscores, Unicode digits or decimal point; parsed quantity must be 0–1000. Return integer or a safe documented format/range exception. Expected `'0007'` → 7, `'0'` → 0, `'1000'` → 1000, `'1001'` → range, `' 7'`, `'+7'`, `'1_0'`, `'７'`, `'3.0'`, `''`, nine digits → format; `7` and `False` → wrong type. No regex needed. Explain why simply calling `int` or `.strip()` would accept inputs outside this protocol. Hint 1: bound length first. Hint 2: check each character against `'0123456789'`; only then convert. Tests must distinguish format from range and include exact length boundary (`'00001000'` → 1000). No external data; O(L) character scan on bounded string with small integer result. Deliver parser, tests, and comparison with prior parser's broader grammar. Pass when every specified case matches and no raw payload appears in errors.

### Exercise 3 — accountable recovery with a rejection threshold (intermediate)

**Objective and prerequisites:** Loops, dictionaries, exception selection and §8. Independently implement a batch of exact dicts with keys `id` and `qty` under the §8 field contract. Accept at most ten records for this exercise; strict/quarantine policy and a budget from 0–10, exact int; define errors and report schema before code. The first invalid record in strict mode prevents a complete report. In quarantine mode keep one safe position/code per rejected item and a histogram. Test `A:2`, `B:-1`, `C:0` (use actual dictionaries): budget 1 → complete-with-rejections, 2 accepted, 1 rejected, total 2; budget 0 → abort at second record; strict → abort at second record; unknown mode → fatal before any record validation; missing source vs `[]` distinct; `True` rejected; duplicate reason counts and all-invalid input accounted. Include an unexpected-failure injection or a deliberately broken validator that raises `RuntimeError`; it must not become a record rejection. Hint 1: draw the per-row state transition. Hint 2: let the narrow catch handle only the documented record error. Hint 3: test the allowed equality at the threshold. Report newly constructed accepted records; no mutation or partial writes. O(n) retained output, bounded lab sizes; no network/files. Deliver contract, decision table, implementation, tests and two trace tables. Pass when counts and reasons reconcile, fatal paths never return a complete report and all failure paths are distinguished.

### Exercise 4 — explicitly model aborted reports and bounded retry (advanced within scope)

**Objective and prerequisites:** Exceptions, safe cleanup, policy design, §§7–10. Design a small in-memory coordinator that first validates configuration, then calls a trusted simulated repeat-safe read operation to obtain a list of independently framed rows, then validates rows. No real network or external writes. At most three attempts, at most ten rows, max rejections from 0–10; use the exact ID/quantity schema from §8. Simulate `TimeoutError` then success, permanent `PermissionError`, exhausted timeout, valid empty list and wrong source type. An optional expected record failure produces either a strict abort or a controlled quarantine result. Define a distinct aborted summary with `status='aborted'`, `complete=False`, `observed_classified`, `accepted_prefix`, `rejected_prefix`, `reason` and `remaining` only if the source count is known (otherwise `None`). No accepted prefix is published as a successful batch. Unexpected programmer defects propagate; no broad catch. A complete summary must explicitly say `complete=True`; counts reconcile; the number of attempts is known for the simulated operation. Example: known three rows `[valid 2, invalid -1, valid 0]`, strict → observed_classified 2, accepted_prefix 1, rejected_prefix 1, remaining 1, aborted; timeout exhaustion before source acquisition → observed_classified 0, remaining None, aborted for a known failure; actual empty successful source → complete with 0 counts. Record only static codes. Hint 1: separate acquisition failure from record traversal. Hint 2: account for the triggering rejection before constructing an aborted prefix. Hint 3: test that the third record is not inspected in strict mode, and that invalid returned data is not retried. Write tests for bad policy before call, success on last allowed attempt, exhaustion, permanent failure, zero budget, budget equality, all-invalid and unexpected exception. Verify simulated call counts exactly, no actual external calls or side effects. Deliver a decision table, code, tests, example outputs, limits and explanation of how real per-attempt timeouts and publication would differ. Pass when prefix vs complete counts are never confused, retries only occur for the documented synthetic transient condition, and no unknown exceptions are hidden. Actual timeouts, persistence, distributed idempotency and advanced cancellation are deliberately outside this exercise.

## 14. Knowledge assessment and independent defence

Answer first without consulting the code. For prediction questions, write the answer before executing an isolated scratch script. No complete answer key is included for the independent assessment; use the earlier concepts to self-check and request targeted review only after attempting.

1. Define a function boundary and a trust boundary. Can they be different?
2. Why does successful authentication not establish data correctness?
3. Distinguish schema, parsing, normalization, validation and authorization.
4. Explain type, format, range and cross-field semantic validation with separate examples.
5. Why is `int('1001')` successful even when the quantity is unacceptable?
6. Why does `isinstance(True, int)` return true, and how does the schema reject it?
7. Distinguish a missing key, `None`, `0`, empty text and `False`.
8. What exactly does the text parser promise about whitespace, underscores and Unicode digits?
9. Why should a narrowly specified ID not be repaired by stripping arbitrary characters?
10. Explain how a validated mutable record can become invalid after validation.
11. What is fail-fast, and why need it not terminate the entire application?
12. Give a case where the same exception type calls for different operational policies.
13. When is it reasonable to quarantine an invalid record? What if record framing is lost?
14. Why is an unreadable input file different from a readable empty file?
15. Why can a silent default produce the same sum but a wrong mean?
16. What does a report with `complete_with_rejections` guarantee and not guarantee?
17. With budget 1, what happens on first and second rejection? What about strict mode?
18. Explain why catching broad `ValueError` around business processing may hide a defect.
19. Which data should a rejected-record entry contain? What should it not contain?
20. When can a timed-out write be dangerous to retry? Define idempotency and give an example.
21. What is the difference between an attempt budget, a per-call timeout and an overall deadline?
22. Prove the completed count/reason invariants for a three-row fixture by tracing the loop.
23. Why does this batch not guarantee constant memory or protection against oversized upstream input?
24. Explain why a complete in-memory report is not a committed or durable output.
25. Which specific tests detect each deliberate mutation, and what do their failures mean?

Defend the design orally: choose a new small data-ingestion problem, describe its contract, draw the failure decision table, distinguish a record rejection from a source failure, then implement a small variant without AI. Explain exactly what your handler catches and what it cannot catch. If your design requires advanced knowledge (e.g. atomic publication), identify the gap instead of inventing a guarantee.

## 15. AI-assisted coding verification

First write contracts and test expectations yourself. When using AI for feedback, provide only synthetic data and the relevant code; never paste production records, credentials, private paths or whole tracebacks with confidential locals. Treat generated suggestions as untrusted. Review each proposed change: did it silently coerce `True`, convert missing data to zero, widen the exception catch, retry permanent faults, remove rejection accounting, weaken bounds, or log raw inputs? Do not allow a coding agent to delete tests, mock the function under test into returning expected values, change assertions merely to make a suite green or execute unauthorized commands. Inspect diffs, run the original tests and your independent holdout cases, then repeat the mutation exercise with restored code. Review all generated dependencies (none required for this lab) and explain every branch without AI. Passing tests are evidence about the tested cases, not proof of total correctness. Keep an independent record of expected vs actual results and unresolved limitations.

## 16. Completion evidence and mastery gate

The following is a lesson-level proposed competency check, not the future module completion gate. Record a table for each test or exercise with: requirement, source/script revision, interpreter/OS, fixture, command, expected result, actual result, pass/fail, diagnostic evidence and remediation. Preserve test integrity and anonymize all results. State what was actually executed, what was predicted and what remains untested. Suggested mastery threshold: at least 20/25 conceptual answers correct and all critical practical checks satisfied. Do not average away a critical failure. If unsure, reproduce a simpler exercise, repair the defect and rerun the original and regression cases; repeat independent work without AI before proceeding.

- [ ] I can distinguish all validation stages and describe trust boundaries and resource limits.
- [ ] I can explain `bool`/`int`, missing vs null, text grammar and exact structured types; zero remains valid under the stated quantity contract.
- [ ] I have executed the seven standalone demos, captured actual output and explained each result; failures in the real-file example are not misreported as empty data.
- [ ] The guided suite passes in normal and optimized execution; I verified both intentionally introduced defects are caught and restored the original code.
- [ ] I can implement and test the four independent exercises without copying a complete solution; my code rejects bad fields, validates policy before processing, distinguishes complete from aborted, reconciles counts and limits retries.
- [ ] I can identify unexpected failures that must propagate, avoid raw diagnostic exposure, and distinguish actual I/O from simulated retries.
- [ ] I have written a decision table and justified each policy with a contract, trace and tests; I can defend my work without AI.
- [ ] Evidence is recorded honestly; no source files overwritten, no external resources contacted and scratch artifacts cleaned up.

Critical failures include accepting a Boolean or invalid required field as a valid quantity, hiding a failed source behind an empty successful report, losing a rejection without accounting, reporting an aborted batch as complete, hiding unexpected defects, retrying without a finite policy, violating privacy/safety rules or presenting unexecuted results as observed. Remediate any failed gate before claiming mastery. Independent human review is helpful where available; self-review is not peer approval. Completion of this learning file's design does not imply you have completed the learning activities.

## 17. Summary and next lesson

Validate representations at the boundary, validate business meaning before processing, and use an explicit failure policy at the layer that owns the operation. Keep a distinction between recoverable record invalidity and fatal configuration/source/implementation errors. Make rejections accountable, keep retries bounded and safe, and never promise a complete result when traversal was aborted. Resource closure, validation and durable publication are different guarantees.

Next scheduled file: [08 — Assertions are not untrusted input validation](08-assertions-are-not-untrusted-input-validation.md). This will demonstrate why explicit exception-based checks must enforce external requirements even when Python runs in optimized mode. Do not advance until you can explain and reproduce the critical checks above.
