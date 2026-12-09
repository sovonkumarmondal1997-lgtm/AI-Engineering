# 23 — `None`, Sentinels and Missing versus Empty Values

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC06-Type-Conversion-Object-Semantics-and-Builtins/`

## 1. Purpose, learning objectives and prerequisites

Imagine that an AI inference service reports the number of retries for each request. One request reports `0`, another reports `None`, and a third omits the field entirely. A program that replaces every falsy value with `3` reports three retries for all three requests. The first was a genuine observation of zero; the second was explicitly unavailable; the third supplied no field. The program has destroyed information rather than handled it. An engineer must define the meaning of each state before selecting a Python operation.

By the end of this lesson, you should be able to:

- Explain what `None` is, what a sentinel is and how neither is the same as an empty string or collection.
- Distinguish missing keys, explicit nulls, empty data, zero, false, invalid data and legitimate nonempty values.
- Predict `if value`, `if value is None` and identity-based sentinel checks before execution.
- Use `dict.get`, key membership and unique object sentinels to preserve meaningful falsy values.
- Choose default policies that distinguish omitted arguments, explicit `None` and actual values.
- Explain implicit `None` returns, in-place method returns and missing names or indices.
- Define a missing-data contract for a bounded measurement summary and partial configuration updates.
- Trace, implement, test and independently defend both algorithms without silently discarding valid zero or false values.

### 1.1 Prerequisite diagnostic

Review Module 01 input–process–output, problem decomposition, preconditions and execution traces; Files 15–16 on dictionaries; Files 19–21 on truthiness, ownership, identity and equality; and [File 22 — Built-ins](22-builtins-len-sum-min-max-abs-round-and-type.md). Reuse earlier computer-fundamentals knowledge of memory, representation and execution rather than repeating it.

Before running Python, predict the following: `bool(None)`, `bool(0)`, `bool("False")`, `{}.get("retries")`, `{"retries": None}.get("retries")`, `sum([])`, and whether `None is None`. Explain which outcomes can distinguish absence from data. If you confuse equality with identity, revisit File 21. If you confuse truth testing with parsing, revisit File 19.

Suggested study budget: 5–7 hours, including independent exercises. Record the actual interpreter and OS. Use Python 3.12 as the instructional baseline, or a supported compatible interpreter with its version recorded. Each fenced `python` block is self-contained; run it in a separate script, without optimization (`-O`). Blocks marked `EXPECT_ERROR: ExceptionName` intentionally raise the stated exception. Assertions check educational examples; use explicit validation for untrusted inputs. All activities are local, standard-library-only and synthetic. No real customer data, model calls, installation, network access or paid resources are needed. Use at most 1,000 records in the labs; do not allocate excessive data to test limits.

Conditional statements, loops, functions, exceptions and JSON appear as limited previews because they are needed for practical demonstrations. Study their full treatment in subsequent modules.

## 2. A value is not its business meaning

A program has several layers of representation:

```text
World / requirement -> data contract -> Python representation -> decision
No retries          -> known count   -> 0                     -> retain zero
Unknown retries     -> unavailable   -> None                  -> report unknown
No field supplied   -> omitted       -> missing dictionary key -> apply policy
```

The value `None` does not carry a universal business meaning such as "sensor disconnected". That meaning comes from the contract. A field can be optional but non-nullable (may be omitted; if supplied, must be a valid value), required but nullable (must exist; may contain `None`), both, or neither. Requiredness and nullability are separate design choices.

| State | Example | Possible meaning in a contract | Appropriate decision |
|---|---|---|---|
| Omitted | `{}` lacks `retries` | Caller provided no update | Retain prior value or reject if required |
| Explicit null | `{"retries": None}` | Unknown or explicitly cleared | Respect field-specific policy |
| Zero | `{"retries": 0}` | Known count of zero | Keep it |
| False | `{"enabled": False}` | Feature disabled | Keep it |
| Empty text | `{"note": ""}` | Intentionally blank note | Keep or reject according to contract |
| Empty list | `{"labels": []}` | Known collection with no members | Keep or reject according to contract |
| Invalid | `{"retries": "bad"}` | Wrong representation | Reject or report invalid |
| Present data | `{"retries": 2}` | Known count | Validate and use |

A common failure is to treat "no data was collected" and "data was collected with value zero" as interchangeable. They have different denominators, reporting implications and downstream model behavior. Even an empty collection of measurements is not a measurement of zero.

```python
records = [{}, {"count": None}, {"count": 0}, {"count": 4}]
assert "count" not in records[0]
assert "count" in records[1]
assert records[1]["count"] is None
assert records[2]["count"] == 0
assert records[3]["count"] == 4
```

**Prediction:** If the first two records were converted into `{"count": 0}`, could you reconstruct which record was omitted and which was explicitly null? No. Once the original distinction is discarded, an additional record or provenance source would be needed to recover it.

## 3. Understanding `None`

### 3.1 What it is and how it works

`None` is the single instance of Python's `NoneType`. It is a real object, not an undefined variable, null pointer you can manipulate, empty string, or numeric zero. Assigning `None` binds a name to that object. It does not delete the name. It is immutable and hashable. Python does not allow assignment to the keyword `None` itself.

```python
value = None
other = None
assert type(value).__name__ == "NoneType"
assert value is other
assert value is None
assert bool(value) is False
```

```text
value ------+
            +----> single None object
other ------+
```

Use `is None` or `is not None` for checks specifically about the singleton. The `is` operator tests whether two references designate the same object; it does not ask whether their values compare equal. The earlier identity lesson explains why identity is not a substitute for numeric or string equality.

```python
value = 0
assert value is not None
assert value == 0
assert not value
```

`None` can occur as a list element, dictionary value, or dictionary key. Using it as a key may be appropriate for a deliberate domain policy, but it does not cause missing keys to map to that key.

```python
values = [None, 0, ""]
lookup = {None: "explicit null key"}
assert len(values) == 3
assert lookup[None] == "explicit null key"
assert "other" not in lookup
```

### 3.2 No value versus no name

A name that has not been bound is not automatically `None`. Deleting a name removes its binding. Accessing a missing key with brackets raises `KeyError`; accessing a nonexistent list index raises `IndexError`.

```python
# EXPECT_ERROR: NameError
print(unbound_example_name)
```

```python
# EXPECT_ERROR: KeyError
record = {"count": None}
print(record["missing"])
```

```python
# EXPECT_ERROR: IndexError
values = []
print(values[0])
```

```python
value = None
assert value is None
del value
# A subsequent read of value would fail; deletion did not create a new None.
```

### 3.3 `None` as a return value

A function without an executed value-bearing `return` returns `None`. A bare `return` also returns `None`. Explicit `return None` can communicate an intentional no-result contract. Functions that perform an action may not produce a useful result, but a missing return in a calculation is often a bug.

```python
def action():
    message = "completed"
    assert message == "completed"

def stop():
    return

def unavailable():
    return None

assert action() is None
assert stop() is None
assert unavailable() is None
```

```python
def calculate_total(a, b):
    total = a + b  # BUG: no return

assert calculate_total(2, 3) is None
```

Repair the function by returning `total`. Do not convert the unintended `None` to zero to hide the bug.

```python
def calculate_total(a, b):
    return a + b

assert calculate_total(2, 3) == 5
assert calculate_total(-2, 2) == 0
```

Many in-place methods return `None` rather than the modified collection. Distinguish the effect on the object from the returned value.

```python
items = [2, 1]
result = items.sort()
assert items == [1, 2]
assert result is None
record = {"count": 0}
assert record.update({"count": 1}) is None
assert record == {"count": 1}
```

### 3.4 Operations that do not accept `None`

Python does not silently treat `None` as a number or a string of length zero. A type mismatch should be resolved by specifying a policy, not by guessing a replacement.

```python
# EXPECT_ERROR: TypeError
print(None + 1)
```

```python
# EXPECT_ERROR: TypeError
print(len(None))
```

```python
# EXPECT_ERROR: TypeError
print(int(None))
```

`str(None)` creates the text `"None"`. It does not preserve a null value if the receiving contract expects text versus actual missing information.

```python
assert str(None) == "None"
assert str(None) is not None
assert type(str(None)) is str
```

## 4. Falsy values, emptiness and explicit conditions

### 4.1 Truth testing is not absence testing

A truth test asks whether a value is treated as true in a Boolean context. For ordinary built-in types, `None`, `False`, numeric zero and empty containers are falsy. Empty strings and empty bytes are falsy. A nonempty string such as `"False"`, `"0"` or a string containing spaces is truthy. Containers with one element are truthy even when that element is falsy. A type can customize truth testing; advanced protocols are deferred.

| Expression | Truth test | Identity test `is None` |
|---|---|---|
| `None` | False | True |
| `False` | False | False |
| `0`, `0.0`, `0j` | False | False |
| `""`, `b""` | False | False |
| `[]`, `()`, `{}`, `set()` | False | False |
| `"False"`, `"0"`, `" "` | True | False |
| `[None]`, `[0]`, `{"x": None}` | True | False |
| `-1` | True | False |

```python
falsy = [None, False, 0, 0.0, 0j, "", b"", [], (), {}, set(), range(0)]
for value in falsy:
    assert bool(value) is False
assert sum(value is None for value in falsy) == 1
```

```python
for value in ["False", "0", " ", [None], [0], {"x": None}, -1]:
    assert bool(value) is True
```

### 4.2 Required roadmap trace: `if value` versus `if value is None`

Predict both branches for `None`, zero and a nonzero measurement, then compare the output.

```python
for value in [None, 0, 7]:
    if value:
        truth_branch = "truthy"
    else:
        truth_branch = "falsy"
    if value is None:
        state = "unavailable"
    else:
        state = "supplied"
    print(value, truth_branch, state)
```

Expected output:

```text
None falsy unavailable
0 falsy supplied
7 truthy supplied
```

A trace table makes the difference visible:

| Iteration | `value` | `if value` | `if value is None` | Correct availability interpretation |
|---:|---|---|---|---|
| 1 | `None` | false | true | unavailable |
| 2 | `0` | false | false | supplied |
| 3 | `7` | true | false | supplied |

The trace does not validate the numeric type. A supplied string or Boolean could still violate a measurement contract. Availability checking and validation are separate operations.

```python
def availability(value):
    if value is None:
        return "unavailable"
    return "supplied"

assert availability(None) == "unavailable"
assert availability(0) == "supplied"
assert availability("") == "supplied"
assert availability(False) == "supplied"
```

### 4.3 When truth testing is appropriate

If the question really is "does this known list contain any elements?", `if items` is a concise and appropriate test. If the contract also allows `None`, distinguish the unavailable collection first. An empty list is evidence of a known collection with no elements, not necessarily unavailable data.

```python
def queue_state(items):
    if items is None:
        return "unknown"
    if not items:
        return "empty"
    return "nonempty"

# Contract: items is either None or a list.
assert queue_state(None) == "unknown"
assert queue_state([]) == "empty"
assert queue_state([0]) == "nonempty"
```

### 4.4 Falsy is not invalid; truthy is not valid

`True` and `False` are Boolean values. Because `bool` is a subclass of `int`, a broad `isinstance(value, int)` check accepts Booleans. For a strict count field, an exact-type check can be intentional. Different interfaces may deliberately accept subclasses, but the decision must be explicit.

```python
assert isinstance(False, int)
assert type(False) is not int
assert type(0) is int
```

Non-finite floating-point values illustrate another trap. NaN is neither `None` nor zero, and it is truthy; infinity is truthy as well. If a numerical contract excludes non-finite values, explicitly validate them rather than filtering by truthiness.

```python
import math
nan = float("nan")
inf = float("inf")
assert nan is not None and bool(nan)
assert bool(inf)
assert not math.isfinite(nan)
assert not math.isfinite(inf)
assert math.isfinite(0.0)
```

## 5. Dictionary presence, lookup and defaults

### 5.1 Key membership is independent of the value

The `in` operator on a dictionary tests keys. A key whose value is `None`, zero or an empty string is still present.

```python
record = {"retries": 0, "note": None, "tag": ""}
assert "retries" in record
assert "note" in record
assert "tag" in record
assert "unknown" not in record
```

`record[key]` is appropriate when the key is required and the caller should not silently ignore absence. For optional fields, choose an explicit policy. `dict.get(key)` defaults to `None` for missing keys; it does not insert a new entry.

```python
record = {"note": None, "retries": 0}
assert record.get("note") is None
assert record.get("other") is None
assert "other" not in record
assert record.get("retries", 3) == 0
assert record.get("note", "default") is None
assert record.get("other", "default") == "default"
```

The default argument is selected only when the key is absent. A present value of `None` is returned as-is. If you want to apply a default to explicit nulls, perform a separate check.

### 5.2 Membership-first versus sentinel lookup

If the only question is whether a key exists, membership is often enough. If you need both presence and value and cannot reserve a normal value to represent absence, a unique sentinel is useful.

```python
record = {"note": None}
if "note" in record:
    note = record["note"]
    state = "present"
else:
    state = "omitted"
assert state == "present"
assert note is None
```

The two-step membership-and-read pattern assumes the mapping is not changed between the two operations. This lesson uses ordinary local dictionaries; concurrent state, custom mappings and transactional concerns are later topics. Neither pattern by itself makes a distributed update atomic.

### 5.3 `setdefault` is not read-only

`setdefault` retrieves a present value (including `None`) or inserts and returns a default when absent. Do not use it simply to inspect missing data when the source must remain unchanged.

```python
record = {"note": None}
assert record.setdefault("note", "fallback") is None
assert record == {"note": None}
assert record.setdefault("retries", 3) == 3
assert record == {"note": None, "retries": 3}
```

Python evaluates ordinary call arguments before invoking a function or method. A default expression passed to `get` can run even if the key is present. An `if` guard can avoid that work.

```python
calls = []
def make_default():
    calls.append("called")
    return 3
record = {"retries": 0}
assert record.get("retries", make_default()) == 0
assert calls == ["called"]
```

```python
calls = []
def make_default():
    calls.append("called")
    return 3
record = {"retries": 0}
if "retries" in record:
    retries = record["retries"]
else:
    retries = make_default()
assert retries == 0
assert calls == []
```

## 6. Sentinel objects

### 6.1 Meaning and creation

A sentinel is a distinguished marker used to represent a special condition in a program. It may mark an omitted parameter, end of a stream, or missing key. A sentinel is not a new Python primitive. Its safety depends on the contract and whether ordinary data can collide with the marker.

If `None` is not a valid domain value, it can serve as the marker. If `None` is legitimate data, use a separate unique object. Create the object once and retain its reference; test identity against that same object.

```python
MISSING = object()
assert MISSING is not None
assert MISSING is not object()
alias = MISSING
assert alias is MISSING
assert bool(MISSING) is True
```

A plain `object()` instance has no special absent-value truth behavior. The fact that it is truthy is a further reason not to detect it with `if not value`.

### 6.2 Required roadmap example: unique sentinel with `dict.get`

```python
missing = object()
for record in [{}, {"retries": None}, {"retries": 0}, {"retries": 2}]:
    value = record.get("retries", missing)
    if value is missing:
        state = "omitted"
    elif value is None:
        state = "unknown"
    else:
        state = "provided"
    print(state)
```

Expected output:

```text
omitted
unknown
provided
provided
```

```text
Get key with MISSING default
            |
       value is MISSING? -- yes --> omitted
            | no
       value is None? ---- yes --> explicit null
            | no
       validate actual value --> preserve zero/false/empty if valid
```

| Input | Lookup result | Identity with marker | Identity with None |
|---|---|---|---|
| `{}` | sentinel | true | false |
| `{"retries": None}` | None | false | true |
| `{"retries": 0}` | 0 | false | false |
| `{"retries": False}` | False | false | false |

The last two cases are both present; a later type check decides whether they are allowed. The sentinel remains internal to the function or module. Do not permit it as ordinary business data in the same field. If callers can supply arbitrary Python objects, use validation or membership checks to ensure that a caller-supplied marker does not masquerade as omitted data.

### 6.3 Common sentinel defects

A newly created object is not the original marker. The following pattern fails to recognize absence because each call to `object()` creates a different object.

```python
record = {}
value = record.get("x", object())
assert value is not object()  # Demonstration of the bug, not a missing check.
```

```python
MISSING = object()
record = {}
value = record.get("x", MISSING)
assert value is MISSING
```

A string marker such as `"MISSING"`, a magic integer such as `-999`, or a special Boolean may collide with real data. Equality-based comparisons can also be customized by objects. Use identity for a deliberately unique marker rather than relying on overloaded equality.

```python
record = {"note": "MISSING"}
assert record.get("note", "MISSING") == "MISSING"
assert record.get("absent", "MISSING") == "MISSING"
MISSING = object()
assert record.get("note", MISSING) is not MISSING
assert record.get("absent", MISSING) is MISSING
```

```python
# Limited preview of a custom equality method.
class EqualToEverything:
    def __eq__(self, other):
        return True

MISSING = object()
value = EqualToEverything()
assert value == MISSING
assert value is not MISSING
```

A plain object sentinel is useful within a process. It has no portable textual value or stable identity across serialization, process restarts or arbitrary copying. Its representation may include an implementation-dependent address-like value. Do not record that representation as a business identifier.

```python
import copy
MISSING = object()
assert copy.deepcopy(MISSING) is not MISSING
assert copy.copy(MISSING) is not MISSING
```

This demonstrates the ordinary plain-object copy behavior; custom sentinel types may implement other copy or serialization semantics. Reconstruct protocol states explicitly at the boundary rather than expecting arbitrary marker identity to survive.

### 6.4 Other special objects are not interchangeable

`NotImplemented` is reserved for special method protocols (such as binary-operation fallback); it is not a general absent-data marker. `NotImplementedError` is an exception, not that object. `Ellipsis` has its own language/library uses. Avoid repurposing these values casually. Standard-library APIs sometimes expose dedicated sentinels; follow the API's contract, not a presumed universal meaning. A local `object()` marker is sufficient for this lesson.

## 7. Default policies and optional arguments

### 7.1 The `or` fallback trap

`x or default` returns `x` when truthy; otherwise it returns the fallback. It is useful when the requirement intentionally treats **all** falsy values as equivalent for that operation, not when only absence should trigger the fallback.

```python
retries = 0
assert (retries or 3) == 3  # Incorrect if zero is permitted.
assert (False or True) is True
assert ("" or "default") == "default"
```

```python
retries = 0
result = 3 if retries is None else retries
assert result == 0
retries = None
result = 3 if retries is None else retries
assert result == 3
```

The second form is a conditional expression (a short preview of Module 03). A longer `if`/`else` can be clearer for beginners. `None`-only fallback still assumes that `None` should mean default and that every other value passes separate validation.

### 7.2 Default matrix

| Input | `value or 3` | `3 if value is None else value` | Interpretation if only null triggers fallback |
|---|---|---|---|
| `None` | 3 | 3 | default |
| `0` | 3 | 0 | preserve |
| `False` | 3 | False | preserve, then validate |
| `""` | 3 | `""` | preserve, then validate |
| `2` | 2 | 2 | preserve |

```python
for value in [0, False, "", [], {}, 2]:
    result = 3 if value is None else value
    assert result is value
```

### 7.3 Omitted argument versus explicit `None`

A function default is the value used when a caller omits the argument. If the default is `None`, omitted and explicit `None` are indistinguishable inside that function. That is acceptable only if the API defines both the same way.

```python
def configure_retries(retries=None):
    if retries is None:
        return 3
    return retries
assert configure_retries() == 3
assert configure_retries(None) == 3
assert configure_retries(0) == 0
```

If the API distinguishes omission from explicit clear, use a private marker. Defaults are evaluated when the function definition is executed, not afresh for each call. The marker must be bound before defining the function and must remain the same object.

```python
_MISSING = object()
def update_note(current, proposed=_MISSING):
    if proposed is _MISSING:
        return current
    return proposed
assert update_note("existing") == "existing"
assert update_note("existing", None) is None
assert update_note("existing", "") == ""
```

Here the inputs are restricted to a current note and valid proposed note (`str` or `None`), with omission allowed. A public function receiving arbitrary values needs validation; Lab B demonstrates this. Do not reassign `_MISSING` after defining the function: the captured default would then differ from the marker used by the condition.

### 7.4 Safe mutable defaults

File 20 explained why a default list can be shared between calls. If `None` is not a valid user-supplied collection state, allocate a new collection on each omitted/None input. If explicit `None` means something different, use a dedicated sentinel instead.

```python
def add_label(label, labels=None):
    if labels is None:
        labels = []
    labels.append(label)
    return labels
first = add_label("a")
second = add_label("b")
assert first == ["a"] and second == ["b"]
assert first is not second
```

The function intentionally mutates a caller-provided list. If the contract requires preserving caller inputs, create a copy or build a new list. Missing handling alone does not establish ownership safety.

```python
def add_label(label, labels=None):
    if labels is None:
        labels = []
    labels.append(label)
    return labels
original = []
assert add_label("x", original) == ["x"]
assert original == ["x"]
```

## 8. Boundaries: missing data in records and external representations

### 8.1 JSON null and omission

JSON `null` decodes to Python `None`. An omitted member remains absent. JSON `false` becomes `False`; zero and empty collections remain data. An internal plain-object marker is not a supported JSON value by default. Encode the **meaning** (e.g., omit the field, use null, or use an explicit status) rather than the marker itself. Do not replace unknown values with zero merely to satisfy a serializer.

```python
import json
record = json.loads('{"retries":0,"enabled":false,"note":null,"labels":[]}')
assert record["retries"] == 0
assert record["enabled"] is False
assert record["note"] is None
assert record["labels"] == []
assert "owner" not in record
```

```python
import json
assert json.loads(json.dumps({"x": None})) == {"x": None}
assert json.loads(json.dumps({})) == {}
```

```python
# EXPECT_ERROR: TypeError
import json
json.dumps({"x": object()})
```

Keep parsing separate from schema validation. JSON decoding does not guarantee a valid application record, unique object keys, acceptable numeric ranges or safe size. For example, Python's default JSON decoder accepts duplicate object names and keeps the last value; production ingestion must choose an explicit duplicate-key policy if relevant. This lesson does not build an untrusted JSON parser. Use only small known local examples. Never use `eval` to parse external input.

### 8.2 Empty input and aggregation

`sum([])` returns zero, but the mean of an empty observation set is undefined. A zero total and zero count are different facts; report counts with the aggregate. When ignoring missing values, the denominator must count accepted observations, not all source rows, and legitimate zeros must participate.

```python
readings = [0, None, 10]
accepted = []
for value in readings:
    if value is not None:
        accepted.append(value)
assert accepted == [0, 10]
assert sum(accepted) / len(accepted) == 5
```

```python
readings = [None, None]
accepted = [x for x in readings if x is not None]
mean = sum(accepted) / len(accepted) if accepted else None
assert mean is None
assert sum(accepted) == 0
```

A list comprehension is a compact preview of later collection-processing lessons. The policy is not "all missing values should be ignored". In a complete-case analysis, an invalid row may be rejected; in a training pipeline a feature may require imputation, an explicit missingness indicator, or quarantine. Domain constraints and evaluation determine the proper decision. Never learn a statistical imputation policy from evaluation data; that is a later ML discipline topic.

### 8.3 Status and value as separate fields

Sometimes one scalar is inadequate. An explicit status can explain why an output has no numeric value. A zero-valued successful result remains distinct from a failed observation. Use small, documented status vocabularies and ensure counts reconcile.

```python
results = [
    {"status": "observed", "value": 0},
    {"status": "unavailable", "value": None},
    {"status": "invalid", "value": None},
]
assert results[0]["value"] == 0
assert results[1]["status"] != results[2]["status"]
```

SQL NULL, dataframe missing markers, nullable tensor masks and API patch semantics are related but not identical to Python `None`. Do not assume that Python's `is None` or Boolean truth test will work for every library-specific missing-value representation. Learn those systems in their dedicated modules and test adapter boundaries.

## 9. Choosing an explicit representation and validation strategy

Start with the problem rather than the syntax. For each field ask:

1. Is the field required to be present?
2. Can a present field contain null?
3. Are zero, false, blank text and an empty collection valid values?
4. What is the type and range contract? Are Boolean values allowed as numbers?
5. If missing, should processing reject, retain a prior value, use an explicit default or report unavailable?
6. If invalid, should processing fail, quarantine or produce an explicit error record?
7. What information must survive conversion, aggregation and serialization?

A useful decision matrix for a synthetic service:

| Field | Omitted | Null | Falsy legitimate value | Malformed |
|---|---|---|---|---|
| Observed retry count | count as omitted | count as unavailable | 0 | invalid row |
| Retry setting in patch | retain | reject | 0 | reject patch |
| Enabled setting in patch | retain | reject | False | reject patch |
| Note in patch | retain | clear | empty string | reject patch |

These are proposed exercise policies, not universal API standards. The same field name can mean different things in a measurement record and a configuration update. Write the rules first, implement them second, and create test cases from the rules independently of the implementation.

## 10. Guided Lab A — Missing-aware measurement window

### 10.1 Overview and specification

**Difficulty:** Beginner to intermediate. **Purpose:** Apply missing-state classification, strict type checking and safe aggregation. **Prerequisites:** Files 15, 19, 21 and 22; Module 01 problem specification and trace. **Context:** A synthetic monitoring window records request retry counts. A monitoring summary must not silently count unobserved requests as zero or discard known zeros.

Define `summarize_retries(records)` with the following contract:

- Input is an exact built-in list of at most 1,000 entries. A non-list raises `TypeError`; a longer list raises `ValueError` before processing.
- Each valid row is an exact built-in dictionary. Ignore unrelated fields; do not retain or mutate rows. A non-dictionary row counts as invalid.
- An absent `retries` key counts as `omitted`; a present `None` counts as `unavailable`.
- A present exact `int` in `[0, 10]` counts as `observed`. Booleans, floats, strings, containers and out-of-range integers count as `invalid`. Use no coercion.
- Return a new dictionary with `rows`, `observed`, `omitted`, `unavailable`, `invalid`, `total`, `mean`. All counts and total are integers; mean is a float for at least one observation, otherwise `None`. Total of no accepted observations is 0 by convention; it is not evidence of a zero retry measurement.
- Each row contributes to exactly one status. The mean denominator is `observed`. Do not alter the input or return raw records. No real identifiers or service calls are involved.

Example input:

```text
[{"retries": 0}, {}, {"retries": None}, {"retries": 4},
 {"retries": False}, {"retries": -1}]
```

Expected output:

```text
{"rows": 6, "observed": 2, "omitted": 1, "unavailable": 1,
 "invalid": 2, "total": 4, "mean": 2.0}
```

### 10.2 Decomposition and algorithm design

1. Validate the outer list and length.
2. Allocate counters and a total. Keep the sentinel local, or use explicit membership.
3. Process each row once; classify it before doing arithmetic.
4. Accumulate only accepted retry counts.
5. Calculate the mean only when the accepted count is positive.
6. Return a new summary.

```text
INPUT records
REQUIRE bounded list
missing = unique internal marker
SET all counters and total to zero
FOR each row:
    IF row is not a dictionary: increment invalid
    ELSE:
        read retries with missing marker
        IF marker: increment omitted
        ELSE IF null: increment unavailable
        ELSE IF exact integer in range: increment observed; add count
        ELSE: increment invalid
IF observed is zero: mean = null
ELSE: mean = total / observed
RETURN reconciled summary
```

```text
             Start
               |
       Validate container ---- fail --> raise
               |
         Next row? ---------- no -----> calculate guarded mean --> return
               | yes
      Exact dict? ----------- no -----> invalid++ --------+
               | yes                                      |
      Key present? ---------- no -----> omitted++ --------+
               | yes                                      |
      Value is None? -------- yes ----> unavailable++ ----+
               | no                                       |
      Type and range valid? -- no -----> invalid++ --------+
               | yes                                      |
       observed++; total += value ------------------------+
               ^                                          |
               +--------------- next row -----------------+
```

### 10.3 Trace on paper

Write predicted counter values before running the code. Trace the six rows above.

| Row | Value/state | Observed | Omitted | Unavailable | Invalid | Total |
|---:|---|---:|---:|---:|---:|---:|
| 0 | Initial | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 2 | absent | 1 | 1 | 0 | 0 | 0 |
| 3 | None | 1 | 1 | 1 | 0 | 0 |
| 4 | 4 | 2 | 1 | 1 | 0 | 4 |
| 5 | False (wrong type) | 2 | 1 | 1 | 1 | 4 |
| 6 | -1 (wrong range) | 2 | 1 | 1 | 2 | 4 |

The counter sum equals the number of processed rows at every step. The total equals the sum of all observed retry counts seen so far. These are loop invariants: properties true initially, maintained by each iteration and useful at termination to explain correctness. With no observations the total remains zero, but the mean is unavailable. A legitimate zero alone yields mean `0.0`.

### 10.4 Guided reference implementation

Read every branch. The marker is created locally and is not externally supplied. For these ordinary dictionaries no row can contain this newly created marker before the function runs. Use type checks before comparisons to avoid invalid comparisons or accepting Boolean counts.

```python
# LAB_A

def summarize_retries(records):
    if type(records) is not list:
        raise TypeError("records must be a list")
    if len(records) > 1000:
        raise ValueError("too many records")
    missing = object()
    observed = omitted = unavailable = invalid = total = 0
    for row in records:
        if type(row) is not dict:
            invalid += 1
            continue
        value = row.get("retries", missing)
        if value is missing:
            omitted += 1
        elif value is None:
            unavailable += 1
        elif type(value) is int and 0 <= value <= 10:
            observed += 1
            total += value
        else:
            invalid += 1
    mean = total / observed if observed else None
    return {
        "rows": len(records),
        "observed": observed,
        "omitted": omitted,
        "unavailable": unavailable,
        "invalid": invalid,
        "total": total,
        "mean": mean,
    }

rows = [{"retries": 0}, {}, {"retries": None}, {"retries": 4},
        {"retries": False}, {"retries": -1}]
expected = {"rows": 6, "observed": 2, "omitted": 1, "unavailable": 1,
            "invalid": 2, "total": 4, "mean": 2.0}
assert summarize_retries(rows) == expected
assert summarize_retries([{"retries": 0}])["mean"] == 0.0
assert summarize_retries([])["mean"] is None
```

### 10.5 Verification plan

Predictions are specified independently of the implementation. In the table, the vector is `(observed, omitted, unavailable, invalid, total, mean)`. `rows` must equal the input length in every successful case.

| Case | Input | Expected vector / exception |
|---|---|---|
| A01 | `[]` | `(0,0,0,0,0,None)` |
| A02 | `[{"retries":0}]` | `(1,0,0,0,0,0.0)` |
| A03 | `[{"retries":10}]` | `(1,0,0,0,10,10.0)` |
| A04 | `[{}]` | `(0,1,0,0,0,None)` |
| A05 | `[{"retries":None}]` | `(0,0,1,0,0,None)` |
| A06 | `[{"retries":False}]` | `(0,0,0,1,0,None)` |
| A07 | `[{"retries":True}]` | `(0,0,0,1,0,None)` |
| A08 | `[{"retries":0.0}]` | `(0,0,0,1,0,None)` |
| A09 | `[{"retries":"0"}]` | `(0,0,0,1,0,None)` |
| A10 | `[{"retries":-1}]` | `(0,0,0,1,0,None)` |
| A11 | `[{"retries":11}]` | `(0,0,0,1,0,None)` |
| A12 | `[None]` | `(0,0,0,1,0,None)` |
| A13 | `[{"retries":[]}]` | `(0,0,0,1,0,None)` |
| A14 | `[{"other":0}]` | `(0,1,0,0,0,None)` |
| A15 | `[{"retries":0},{"retries":4},{"retries":None}]` | `(2,0,1,0,4,2.0)` |
| A16 | 1,000 rows with retry count 10 | `(1000,0,0,0,10000,10.0)` |
| A17 | 1,001 empty dictionaries | `ValueError` |
| A18 | `None` | `TypeError` |

Use assertions to compare complete summary dictionaries, not just their mean. Verify the type of `mean` for observed windows, because `0 == 0.0` does not verify the type. For every successful test, also verify that `observed + omitted + unavailable + invalid == rows` and that the source is unchanged. Record expected exception classes for failures. Test output isolation by editing a returned summary and running again.

### 10.6 Failure injection, independent variation and hints

First implement the reference manually after predicting the trace. Then create a disposable copy and change the valid branch to `elif value and type(value) is int and 0 <= value <= 10:`. Predict which fixtures fail. A02 must detect the lost zero; A15 must detect the incorrect denominator. Restore the original condition and rerun all tests. Separately try using `row.get("retries")` and treating `None` as omitted; A05 must fail.

Independent variation (do not copy the reference): change the accepted range to `0..5` inclusive and add a `zero_count` output; leave all other semantics unchanged. Derive an oracle for `[0, 5, 6, None, omitted]`. Hint 1: separate presence from type and range. Hint 2: only count a zero after it is accepted. Hint 3: check that a window with zero observations still reports `mean=None` and that `zero_count <= observed`.

Complexity: for `n` bounded rows, one pass with expected constant-size field lookup and bounded integer arithmetic per row; expected O(n) time under ordinary dictionary behavior and O(1) additional summary space (not counting input). This is not a guarantee for pathological hash collisions or custom key behavior. Exact dictionaries with ordinary string keys and controlled synthetic records are assumed; unrelated fields are ignored and their sizes are not bounded by the row-count limit. This is not a general untrusted-input security boundary. No network, files, external dependencies or unbounded loops are used.

**Deliverables and acceptance:** Produce your own local script, handwritten trace, full fixture outputs, changed-policy trace, evidence of both deliberate failures and restored success. Every specified fixture must pass, input must remain unchanged, all status counts must reconcile and the mean must preserve legitimate zero. Explain why division by the number of source rows is incorrect. Do not claim mastery until the independent variation passes your own tests.

## 11. Guided Lab B — Partial configuration updates with explicit null policy

### 11.1 Overview and problem definition

**Difficulty:** Intermediate beginner. **Purpose:** Distinguish omission, explicit null and valid falsy updates without introducing partial mutation. **Prerequisites:** Files 16, 19–21 and Lab A. **Context:** A synthetic inference service has a local configuration. A caller supplies only the settings to change. A patch is a dictionary of requested changes, not a complete replacement configuration. The caller must be able to disable a feature, set retries to zero, clear a note or set a note to an empty string.

The baseline must be an exact built-in dictionary containing exactly three string keys: `retries`, `enabled`, `note`. A patch must be an exact built-in dictionary containing only a subset of those keys. Validate both inputs, including the baseline: an invalid existing configuration is not silently repaired. For each field use the following domain:

| Field | Accepted supplied value | Meaning of omission in patch | Meaning of explicit `None` |
|---|---|---|---|
| `retries` | exact int, 0 through 5 | keep baseline | invalid |
| `enabled` | exact bool | keep baseline | invalid |
| `note` | exact str of at most 80 Unicode code points, or `None` | keep baseline | clear / no note |

Empty text is a valid note and is distinct from no note. Whitespace is retained, not trimmed. Unknown keys and wrong container/value types are errors. A wrong outer container raises `TypeError`; invalid keys or field values raise `ValueError`. Reject a baseline whose key set is not exact or a patch containing more than three keys before iterating over keys. Check that each key is an exact string before using set membership. All fields are immutable built-in values, so a new outer dictionary is sufficient for ownership isolation in this specific schema. No mutation of either input is allowed, even if validation fails. No external actions or actual service configuration writes occur.

Example baseline and patch:

```text
baseline = {"retries": 3, "enabled": True, "note": "initial"}
patch    = {"retries": 0, "enabled": False, "note": None}
result   = {"retries": 0, "enabled": False, "note": None}
```

An empty patch returns an equal but separate dictionary. `{"note": ""}` replaces the existing note with blank text. `{"enabled": None}` is rejected: null is not a Boolean. Do not change null into `False` or treat it as absent.

### 11.2 Problem decomposition and pseudocode

```text
VALIDATE container types
VALIDATE baseline keys exactly match schema
VALIDATE patch keys are a subset of schema
VALIDATE every baseline field
FOR each known field:
    LOOKUP patch using a newly created private missing marker
    IF missing: select baseline value
    ELSE: validate supplied value and select it
RETURN new dictionary of selected values
```

```text
Input baseline + patch
           |
   Container/key validation -- invalid --> raise error
           |
   Baseline value validation -- invalid --> raise error
           |
   For each schema field
           |
   Patch lookup with marker
      /             \
  omitted          supplied
     |                 |
 keep baseline     validate value -- invalid --> raise error
      \             /
     construct local output
           |
   All fields complete --> return candidate (no input write)
```

Trace for the example above:

| Field | Baseline | Patch result | Is missing marker? | Decision | Candidate value |
|---|---|---|---|---|---|
| retries | 3 | 0 | false | valid int; replace | 0 |
| enabled | True | False | false | valid bool; replace | False |
| note | initial | None | false | nullable; clear | None |

Try another trace with `{"note": ""}`. The first two fields use the missing marker and preserve their prior values. The third is supplied and replaces the note. Using `patch.get(field) or baseline[field]` would incorrectly keep all three original fields in the first trace.

### 11.3 Guided reference implementation

```python
# LAB_B

def validate_setting(field, value):
    if field == "retries":
        if type(value) is not int or not 0 <= value <= 5:
            raise ValueError("invalid retries")
    elif field == "enabled":
        if type(value) is not bool:
            raise ValueError("invalid enabled")
    elif field == "note":
        if value is not None and (type(value) is not str or len(value) > 80):
            raise ValueError("invalid note")
    else:
        raise ValueError("unknown field")


def apply_patch(baseline, patch):
    if type(baseline) is not dict or type(patch) is not dict:
        raise TypeError("baseline and patch must be dictionaries")
    fields = ("retries", "enabled", "note")
    if len(baseline) != len(fields) or len(patch) > len(fields):
        raise ValueError("invalid field count")
    for mapping in (baseline, patch):
        for key in mapping:
            if type(key) is not str or key not in fields:
                raise ValueError("unknown field")
    for field in fields:
        validate_setting(field, baseline[field])
    missing = object()
    candidate = {}
    for field in fields:
        value = patch.get(field, missing)
        if value is missing:
            candidate[field] = baseline[field]
        else:
            validate_setting(field, value)
            candidate[field] = value
    return candidate

base = {"retries": 3, "enabled": True, "note": "initial"}
patch = {"retries": 0, "enabled": False, "note": None}
assert apply_patch(base, patch) == patch
assert apply_patch(base, {"note": ""}) == {
    "retries": 3, "enabled": True, "note": ""
}
assert apply_patch(base, {}) == base
assert apply_patch(base, {}) is not base
assert base == {"retries": 3, "enabled": True, "note": "initial"}
```

### 11.4 Correctness reasoning

Because `fields` contains three distinct keys, a baseline with exactly three keys all drawn from `fields` must have every required key. The implementation validates baseline values even if the patch replaces them. Each loop iteration selects exactly one valid value; after processing the first `k` fields, the candidate has exactly those `k` keys with values determined by the omission policy. The candidate is local: failure after a valid earlier field cannot mutate the source dictionaries or return an incomplete candidate. This is an in-memory function contract, not a database transaction or concurrent service-update guarantee.

Exact-type restrictions prevent `True` from being accepted as integer `1` and reject custom classes with surprising equality or truth behavior in values. They are intentionally strict for these educational inputs. Exact built-in dictionaries are assumed to contain ordinary keys, not hostile objects with custom equality/hash implementations. Do not treat these checks as a security boundary for executing arbitrary Python objects. A production boundary would parse and validate trusted representations, manage concurrent state, authorize updates and audit changes separately.

### 11.5 Test cases and acceptance

Unless otherwise specified use baseline `{"retries": 3, "enabled": True, "note": "initial"}`. The expected tuple is `(retries, enabled, note)`; verify exact field types in addition to values.

| Case | Patch / changed baseline | Expected tuple or exception |
|---|---|---|
| B01 | `{}` | `(3, True, "initial")` |
| B02 | `{"retries":0}` | `(0, True, "initial")` |
| B03 | `{"enabled":False}` | `(3, False, "initial")` |
| B04 | `{"note":None}` | `(3, True, None)` |
| B05 | `{"note":""}` | `(3, True, "")` |
| B06 | `{"note":" "}` | `(3, True, " ")` |
| B07 | `{"retries":5,"enabled":False,"note":None}` | `(5, False, None)` |
| B08 | `{"retries":0,"enabled":False,"note":""}` | `(0, False, "")` |
| B09 | `{"retries":None}` | `ValueError` |
| B10 | `{"retries":False}` | `ValueError` |
| B11 | `{"retries":-1}` | `ValueError` |
| B12 | `{"retries":6}` | `ValueError` |
| B13 | `{"retries":"0"}` | `ValueError` |
| B14 | `{"enabled":None}` | `ValueError` |
| B15 | `{"enabled":0}` | `ValueError` |
| B16 | `{"note":[]}` | `ValueError` |
| B17 | `{"note":"a" * 80}` | `(3, True, "a" * 80)` |
| B18 | `{"note":"a" * 81}` | `ValueError` |
| B19 | `{"extra":1}` | `ValueError` |
| B20 | `{1:"invalid key"}` | `ValueError` |
| B21 | `{"retries":0,"enabled":None}` | `ValueError`, no partial input mutation |
| B22 | patch `None` | `TypeError` |
| B23 | baseline `{}`, patch `{}` | `ValueError` |
| B24 | baseline retries `None`, patch `{"retries":0}` | `ValueError` |
| B25 | baseline enabled `False`, note `None`, retries `0`; patch `{}` | `(0, False, None)` |
| B26 | baseline `[]`, patch `{}` | `TypeError` |

Save a copy of each baseline and patch before invocation. Verify both remain unchanged on success and failure. Confirm `result is not baseline` and `result is not patch` for successful cases. Change a returned value and demonstrate the baseline remains unchanged. Check field count and exact types, including `type(result["retries"]) is int` and `type(result["enabled"]) is bool`. Equality alone cannot distinguish Boolean from integer zero.

### 11.6 Fault injection and independent policy change

Use a disposable copy. Replace the sentinel selection with `value = patch.get(field) or baseline[field]` and omit the subsequent sentinel branch. Preserve validation of the selected value. B02, B03, B04 and B05 must expose the incorrect fallback. In a separate mutation, treat explicit `None` as if it were omitted; B04 and B14 must expose the defect. Then try writing directly into `baseline` as fields are validated: B21 must detect a partial update even when the function raises the expected exception. Restore the original implementation after each isolated experiment.

Independent variation: allow explicit null for `retries`, interpreting it as reset to the documented default `3`. Omission continues to retain the baseline; a supplied zero remains zero. Derive expected outcomes for baseline retries `5` and patches `{}`, `{"retries":None}`, `{"retries":0}`, and `{"retries":False}` before modifying code. Hint 1: make the reset policy a separate branch specific to `retries`. Hint 2: baseline still cannot contain `None`. Hint 3: ensure the original note and enabled contracts remain unchanged. Do not replace all falsy values with the reset default.

Complexity: the schema has exactly three fields, so work and additional space are bounded by a constant for these inputs. Generalizing to `k` fields with a set-based membership check gives expected O(k) time for full validation and construction, O(k) additional space for the result, assuming bounded field validation and ordinary hashing. The example's tuple membership is linear in `k` if generalized, so do not claim the current implementation scales linearly for arbitrary schemas. This lab is not a real service write, authorization or distributed transaction.

**Deliverables and acceptance:** Write your own implementation and traces, a complete test table with observed results, negative tests for explicit null versus omission, proof of unchanged inputs, three failure/restoration demonstrations and changed-policy tests. All fixtures and independent changes must pass. Explain why the sentinel is local and why no input write occurs even when the last field is invalid.

## 12. Independent coding exercises (no complete solutions)

All exercises use the same local, bounded, standard-library-only environment. Predict outcomes before executing; do not consult AI-generated solutions until completing your own attempt. Keep requirements, oracle cases, traces, code, failures, fixes and retests. Each exercise includes normal, boundary and invalid cases; add at least two of your own. Use explicit validation instead of assertions for inputs. Do not use real operational data. The hints are progressively less directive.

### Exercise A — Optional inventory quantity

**Difficulty:** Beginner. **Goal:** Distinguish field absence, null, zero and invalid quantity. **Prerequisite:** Sections 4–6. Implement `classify_quantity(record)` for exact dictionaries with an optional `quantity` key; extra keys are ignored. Return one of `"omitted"`, `"unavailable"`, `"valid"`, `"invalid"`. A present exact integer between 0 and 100 is valid; `None` is unavailable; all other values are invalid. A non-dictionary is invalid. Do not mutate records or coerce strings.

| Input | Expected |
|---|---|
| `{}` | omitted |
| `{"quantity":None}` | unavailable |
| `{"quantity":0}` | valid |
| `{"quantity":100}` | valid |
| `{"quantity":101}` | invalid |
| `{"quantity":False}` | invalid |
| `{"quantity":"0"}` | invalid |
| `[]` | invalid |

Design a four-branch decision diagram and trace each row. Hints: (1) check outer type before reading; (2) use key membership or one sentinel; (3) check exact numeric type before range. Expected work is constant per bounded record. Acceptance: all states distinguish zero and null, inputs unchanged, and a deliberate truthiness-based bug is caught. Deliver a script, trace and test outcomes; explain the classification without AI.

### Exercise B — Optional text update

**Difficulty:** Beginner to intermediate. **Goal:** Differentiate omitted arguments, explicit null and blank text. **Prerequisite:** Section 7. Design `replace_note(current, proposed=<your private sentinel>)`. Current must be `None` or an exact string of at most 40 characters. A supplied proposed value obeys the same rule. Invalid current or supplied values raise `ValueError`; omitted proposal returns the current value, explicit `None` clears, `""` is an intentional blank. The marker is internal; the API reserves it and must not treat it as regular data.

| Invocation | Expected |
|---|---|
| `replace_note("a")` | `"a"` |
| `replace_note("a", None)` | `None` |
| `replace_note("a", "")` | `""` |
| `replace_note(None, "new")` | `"new"` |
| `replace_note("a", "b" * 40)` | 40 b characters |
| `replace_note("a", "b" * 41)` | `ValueError` |
| `replace_note("a", 0)` | `ValueError` |
| `replace_note(0, "valid")` | `ValueError` |

Write the validation order, branch diagram and a trace for three calls. Hint 1: reserve a unique object at definition time. Hint 2: validate `current` even if replacing it. Hint 3: do not use `or`. Resource use is constant under the text-length bound. Acceptance: no omitted/null/blank conflation, validation precedes return, every listed fixture and two new cases pass. Deliver code, table and a failing mutation test.

### Exercise C — Missing-aware feature preparation

**Difficulty:** Intermediate. **Goal:** Preserve alignment and missingness in a miniature ML preprocessing task. **Prerequisite:** Labs A and File 22. Implement `prepare_features(values)` for an exact list of at most 1,000 entries. Each entry is `None` or an exact integer from 0 to 10; reject invalid entries with `ValueError`, non-list with `TypeError`, oversize with `ValueError`. Return a new dictionary containing `values` (replace `None` with 0), `missing_mask` (1 if input was `None`, else 0), and `observed_count`. This fixed replacement is a synthetic policy, not a recommended statistical imputation strategy. Preserve order; do not change the original list.

| Input | Expected |
|---|---|
| `[0,None,4]` | `{"values":[0,0,4],"missing_mask":[0,1,0],"observed_count":2}` |
| `[]` | `{"values":[],"missing_mask":[],"observed_count":0}` |
| `[None,None]` | values `[0,0]`, mask `[1,1]`, count 0 |
| `[10,0]` | values `[10,0]`, mask `[0,0]`, count 2 |
| `[False]`, `[-1]`, `[11]`, `["0"]` | `ValueError` each |
| `None` | `TypeError` |

Design the input/output contract, row-by-row algorithm and invariant: after `k` inputs, both output lists have length `k`; each missing flag describes the original input, not the imputed output. Verify that `observed_count + sum(missing_mask) == len(values)` on valid inputs. Hint: build both lists in the same pass and count accepted non-null values. Complexity is O(n) time and O(n) result space under bounds. Acceptance: alignment, zero preservation, type rejection and independent output ownership; add a test that detects a mask derived from the filled values. Deliver script, test table and explanation of why zero imputation without a mask loses information.

### Exercise D — Reconcile optional configuration fields

**Difficulty:** Intermediate. **Goal:** Design a richer missing/null/empty update policy. **Prerequisite:** Lab B, File 20. Implement `update_labels(current, patch)` with an exact baseline list of at most 10 exact nonempty strings of at most 20 characters, and an exact patch dictionary with zero or one key, `labels`. If absent, retain labels by returning an independent list; if `None`, reset to `["default"]`; if a valid list (including empty), replace with a new list preserving order and duplicates. Validate current even if replacing. Reject bad key or field content with `ValueError`, wrong outer container types with `TypeError`. No other fields are allowed; no source mutation.

| Current | Patch | Expected |
|---|---|---|
| `["a"]` | `{}` | `["a"]`, separate list |
| `["a"]` | `{"labels":None}` | `["default"]` |
| `["a"]` | `{"labels":[]}` | `[]` |
| `["a"]` | `{"labels":["b","b"]}` | `["b","b"]`, separate list |
| `["a"]` | `{"labels":[""]}` | `ValueError` |
| `["a"]` | `{"labels":False}` | `ValueError` |
| `["a"]` | `{"other":[]}` | `ValueError` |
| `[""]` | `{"labels":[]}` | `ValueError` |
| `None` | `{}` | `TypeError` |

Design the decision table, validation sequence and ownership trace. Hint: separate selection of the candidate from validation and allocation; validate the baseline first. In the generalized case time is linear in the total number of inspected labels and result space linear in the selected list, with bounded string lengths. Acceptance: all fixtures pass, unknown keys rejected, editing the result cannot affect either source, empty list stays empty, explicit null resets rather than retaining. Submit test code, a changed-policy case (null instead clears), and an explanation of the selected ownership strategy. No solution is supplied.

## 13. Engineering trade-offs, debugging and practical applications

### 13.1 Choosing a technique

| Technique | Use when | Main limitation |
|---|---|---|
| `if value is None` | None alone marks unavailable | Cannot distinguish absent key from null after plain `get` |
| `if not value` | Any falsy state meets the requirement | Conflates zero, empty, false and None |
| `key in mapping` | Presence itself matters | Separate lookup assumes stable mapping |
| `mapping.get(key, default)` | Only absent keys trigger a fallback | Default expression is evaluated before call |
| `get(key, sentinel)` + identity | Need presence plus arbitrary legitimate values | Keep marker internal; no portable serialized identity |
| Explicit status plus value | Need reason codes and auditability | More schema fields and validation work |
| Reject or quarantine | Malformed data violates the contract | Requires explicit failure policy and operational handling |

For ordinary built-ins, testing identity is a simple bounded operation; do not equate the cost of arbitrary truth or equality methods with a constant-time guarantee. Dictionary lookup is typically expected constant time under ordinary hash behavior, not guaranteed for all keys. Reading missing state via one lookup avoids an additional lookup when a value is required, but readability, correctness and concurrency assumptions matter more than unmeasured micro-optimizations. The labs intentionally avoid retaining raw records or unnecessary collections. More complex missingness policies may require extra status fields or masks to preserve information; that space cost is justified when the information is needed.

### 13.2 Debugging workflow

1. Write the intended field contract and a failing example before editing code.
2. Inspect the exact type and representation (`type(value)`, `repr(value)`) using synthetic data. Avoid logging sensitive values.
3. Check whether the field exists before deciding what its value means.
4. Check whether the sentinel is the same object as the marker you created.
5. Follow the branch that ran; trace counters, selected values and denominator.
6. Compare input snapshots before and after the operation to detect unwanted mutation.
7. Fix the narrow cause; do not change expected outputs merely to make tests green.
8. Rerun normal, missing, null, zero, false, empty and invalid cases plus the independent variation.

Example: an engineer observes that retry setting zero becomes three. Inspecting `type` shows it is an integer and key membership is true. The defect is not a conversion failure; it is `value or 3` incorrectly applying a truthiness fallback. Replace it with the intended absence-only decision, then test explicit null separately. A second defect could appear when the code uses `get` without a sentinel and treats an absent field and explicit null identically. Write a different test to catch it.

```python
# Debugging demonstration: preserve exact value and state.
record = {"retries": 0}
missing = object()
value = record.get("retries", missing)
assert "retries" in record
assert value is not missing
assert value is not None
assert type(value) is int
assert repr(value) == "0"
assert (value or 3) != value
```

### 13.3 Real-world engineering handoffs

| Discipline | Example | Why missing semantics matter |
|---|---|---|
| Software engineering | Optional arguments, return values and configuration | Avoid surprising defaults and partial writes |
| Backend engineering | Partial-update APIs | Omitted versus null versus empty may represent separate actions |
| Data engineering | Ingestion, schema contracts and quality reports | Preserve missingness and reconcile rejected rows |
| DevOps / SRE | Monitoring windows, optional settings | No telemetry is not proof of zero errors |
| ML engineering | Feature preparation and evaluation masks | Preserve genuine zeros; avoid biased denominators and leakage |
| AI engineering | Provider usage records or optional tool inputs | Unknown usage is not zero cost; omitted arguments differ from explicit null |
| AI infrastructure | Retry, batch and resource settings | Zero or false can deliberately disable a feature; validation still matters |

These are conceptual handoffs, not implementations of production data pipelines, authorization policies, imputation systems or APIs. Use the later roadmaps for their full contracts. In particular, a missing tool parameter should never automatically authorize a consequential action; authorization is a separate check.

## 14. Knowledge checks, independent verification and mastery

### 14.1 Predict and explain before execution

Write the result, type where useful, and explanation for each. Do not copy the earlier examples; consult them only after attempting the questions.

1. `bool(None)`, `bool(0)`, `bool(False)` and `bool("")`: why are these results insufficient to distinguish domain states?
2. `None is None` and, after `value = 0`, `value is None`: what is being compared?
3. `bool([None])` and `bool({"x":None})`: why are both truthy?
4. `{}.get("x")` versus `{"x":None}.get("x")`: what information is lost?
5. `{"x":0}.get("x", 99)` versus `{"x":0}.get("x") or 99`.
6. `"x" in {"x":None}` versus `"x" in {}`.
7. `str(None)` versus `None`: which has type `str`?
8. `None + 1` and `len(None)`: predict the exception class.
9. `sum([])` and an empty mean: distinguish defined total and unavailable mean.
10. `isinstance(False, int)` versus `type(False) is int`: which suits a strict count contract?
11. `m = object(); {}.get("x", m) is m` versus `{}.get("x", object()) is m`.
12. `bool(object())`: why is it not a missing test?
13. `a = []; r = a.append(0)`: state `a` and `r` after the call.
14. A function with no `return`: what value reaches its caller?
15. JSON `{}` versus `{"x":null}`: describe the decoded mappings.
16. A default argument of `None`: can a function tell whether it was omitted or explicitly supplied as `None`?
17. Given 3 rows (0, null, and omitted), derive accepted count, total and mean for Lab A.
18. Given baseline enabled `True` and patch enabled `False`, derive the result and explain why a truthiness fallback is wrong.

### 14.2 Design and defend

Explain the difference between requiredness and nullability; when `None` is enough versus when a unique sentinel is required; why the identity marker should not cross a JSON boundary; and why missing-state detection precedes validation. Defend Lab A's denominator and Lab B's failure atomicity within the local function. Explain why a new dictionary is sufficient for Lab B's scalar schema but would not guarantee nested independence for arbitrary mutable values. Derive the loop invariants on paper. Describe how a valid zero and a missing value can both become numeric zero in an ML feature pipeline yet remain distinguishable with a mask. Give one situation where an empty collection is valid and one where it violates the contract.

### 14.3 Evidence and proposed mastery criteria

Maintain a record containing the actual interpreter version, OS, exact script version, expected outcomes written before execution, observed outputs or exception classes, any mismatches, corrective actions and retest results. A suggested rubric (not an approved stage-completion rule):

| Competency | Required evidence |
|---|---|
| Conceptual | Explain None, identity, truthiness, omission and sentinel without notes |
| Prediction | At least 16 of 18 tasks correct after remediation; explain each correction |
| Guided implementation | Both labs pass all listed cases, including input-preservation checks |
| Independent coding | Implement all four exercises; all specified cases and at least two additional cases per exercise pass |
| Defect detection | Demonstrate failures for truthiness fallback, null/omission conflation and partial mutation; restore and retest |
| Transfer | Complete both changed-policy variations unaided and justify the revised contract |
| Technical defense | Trace a zero, null, missing and invalid record, and justify types, counters, mean and resource bounds |

If zero/false preservation, explicit null behavior, missing-state classification, input ownership or validation remains incorrect, the learner must remediate that gap regardless of the numerical score. Repeat with fresh examples rather than memorizing outputs. Author-side test success does not establish your own mastery.

### 14.4 AI-assisted coding verification rules

First predict and implement without AI. Later use AI to ask for counterexamples, explain unexpected tracebacks or critique your test design. Keep your original oracle; independently verify any AI-generated claim against the interpreter. Do not let AI weaken input validation, change acceptance tests, replace exact null checks with `if not value`, remove zero cases, return an internal sentinel as business data, or hide partial mutation. Inspect every changed line and rerun your own negative tests. Independently implement a policy variation and explain the code without assistance. Do not send real configuration, credentials, customer identifiers or private telemetry to an assistant.

## 15. Summary and downstream learning boundaries

`None` is a singleton object often used to represent absence; it is not an undefined name, zero or empty collection. Truth testing groups multiple values and must match the business question. Key membership, explicit identity checks and private sentinels preserve the distinction between absent and supplied values. Choose field-specific default policies, validate supplied values separately, and preserve counts, ownership and provenance when aggregating or updating data.

Before moving forward, independently explain how to preserve legitimate zero, false, blank text and empty lists while detecting an omitted field. The next scheduled file is `Projects/01-interactive-expense-and-temperature-calculator.md`, integrating the module's language fundamentals into a bounded calculator project. Its implementation and acceptance specification belong to that separate file. Module 03 owns systematic conditionals and iteration; Module 04 owns parameter design, function returns, scope, purity and assertions; subsequent modules own full exception handling, serialization, data contracts, missing-value statistical methods and production engineering. This topic completes the technical lessons of SC06, not the whole module or a formal completion gate.
