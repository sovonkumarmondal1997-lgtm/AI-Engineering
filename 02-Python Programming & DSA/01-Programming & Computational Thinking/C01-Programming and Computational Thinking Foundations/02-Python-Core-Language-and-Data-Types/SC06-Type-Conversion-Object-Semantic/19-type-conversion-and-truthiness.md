# 19 — Type Conversion and Truthiness

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC06-Type-Conversion-Object-Semantics-and-Builtins/`

## 1. Purpose and learning objectives

A program that receives the text `"7"` cannot assume that it has received the integer `7`. Similarly, the text `"False"` does not automatically become the Boolean value `False`. These distinctions matter whenever software accepts user input, reads configuration, processes data or passes a value to another component.

In this lesson you will learn to select a target type, convert values deliberately, predict the information retained or lost, distinguish conversion from truth testing, and reject inputs that violate a declared contract. This is a foundational skill for reliable Python software, data pipelines and ML systems.

After completing the lesson, you should independently be able to:

- Explain explicit conversion, implicit numeric conversion, parsing and truth testing using your own examples.
- Use `int`, `float`, `complex`, `str`, `bool`, `list`, `tuple`, `set`, `frozenset` and `dict` within their supported input contracts.
- Predict conversion outcomes for integers, floats, strings, bytes and collections, including type and value changes.
- Explain truncation, precision loss, invalid syntax, unsupported inputs and non-finite floating-point values.
- Distinguish an empty collection from a populated collection containing falsy members, and a missing input from a valid zero or false value.
- Design a strict text-to-Boolean parser and a validated numeric configuration parser; test both against independently specified expectations.
- Explain why no constructor is a universal validator and why a failed conversion should not silently become a default.

### 1.1 Prerequisites and learning order

Review Module 01 input–process–output (IPO), expression evaluation and tracing. Reuse Module 02 numbers, strings, lists, tuples, dictionaries, and sets. The immediate predecessor is [File 18 — Set Operations, frozenset and Membership](../SC05-Dictionaries-Sets-and-Membership/18-set-operations-frozenset-and-membership.md). You should be able to explain membership in a set or dictionary, read a small dictionary, distinguish strings from numbers, and predict the result of converting a list to a set.

Before coding, predict these four expressions on paper: `int('7')`, `int('x')`, `bool('False')`, `bool([])`. Include result type or exception class. Do not run them until you have written your predictions. Return to Section 11 to compare them.

Suggested study allocation: 6–9 hours including independent exercises; repeat the remediation tasks if necessary. This is a suggested study plan, not a time-based completion gate.

### 1.2 Practice environment and safety

Use a supported local Python interpreter, with Python 3.12 as the instructional baseline. Record the actual version with `python --version` (or `python3 --version` on systems where that is the command). Save individual examples as separate `.py` scripts and run `python example.py`. Use an ordinary interpreter invocation without `-O`, so that example assertions execute. `assert` checks a learning expectation; it is not an input-validation mechanism because optimization can remove assertions.

Every Python fence is a standalone example. Examples marked `EXPECT_ERROR` intentionally raise the indicated exception and should be run separately. Other examples should complete without an exception. `text` fences contain diagrams, pseudocode or expected output, not Python source. Predict before running, record actual results and investigate differences.

Use synthetic inputs only. Do not read real credentials, modify environment variables or change live deployment settings. Limit independent collections to 10,000 elements and practice text fields to short strings (lab-specific limits below). Never feed untrusted text to `eval` or `exec` to convert it. Keep formal control flow, exception handling, function design and object protocols for later modules; short `if`, `for`, `try/except`, `def`, `return` and `raise` previews are explained where needed.

## 2. The mental model: representation is not meaning

A type specifies supported operations and behavior. Conversion is an operation that obtains a target representation of a source value. Some conversions preserve mathematical meaning, some discard information, and some cannot be performed. Calling a constructor does not necessarily allocate a new object, and does not change the type of the original object in place.

```text
Source value and type     Conversion rule        Result value and type
"7" (str)           ---> int("7")         ---> 7 (int)
7 (int)             ---> str(7)           ---> "7" (str)
7.9 (float)         ---> int(7.9)         ---> 7 (int; fraction lost)
"x" (str)           ---> int("x")         ---> ValueError
"False" (str)       ---> bool("False")    ---> True (nonempty text)
```

The result is useful only if the conversion rule corresponds to the intended meaning. For example, a customer ID `"0007"` is often an identifier rather than an arithmetic quantity. Converting it to `7` loses the leading zeros, which could be significant in an external system.

```python
raw = "007"
quantity = int(raw)
assert type(raw) is str
assert type(quantity) is int
assert raw == "007"
assert quantity == 7
assert str(quantity) == "7"
```

The name `raw` still refers to the original text. The name `quantity` refers to an integer. `type` is used here only to inspect the result, and `is` checks whether the type object is exactly the expected type; full object-identity reasoning belongs to File 21.

### 2.1 Explicit versus implicit conversion

Explicit conversion is requested by code, such as `float(7)`. Python also supports mixed arithmetic between built-in numeric types, with the operation selecting a suitable common representation. This does not mean Python automatically parses text into numbers or rewrites your variables.

```python
count = 7
rate = 0.5
result = count + rate
assert result == 7.5
assert type(result) is float
assert type(count) is int
assert type(float(count)) is float
```

```python
# EXPECT_ERROR: TypeError
result = "7" + 2
```

The same `+` symbol performs numeric addition or string concatenation depending on operands. It does not infer whether a string should be treated as a number.

```python
assert "7" + "2" == "72"
assert int("7") + 2 == 9
assert "7" + str(2) == "72"
```

Choose by intent, not by whichever expression suppresses an error.

### 2.2 Conversion, parsing, validation and formatting

| Operation | Question answered | Example |
|---|---|---|
| Conversion | Can this input be represented using the target type? | `int(4.9)` gives `4` |
| Parsing | Does the text match a supported representation, and what value does it describe? | `int('42')` gives `42` |
| Validation | Does the input or converted value satisfy the application's rules? | Retry count must be an integer between 0 and 5 |
| Truth testing | Should this object count as true or false in a Boolean context? | `bool('false')` gives `True` |
| Formatting | How should a value be displayed? | `f'{2.5:.2f}'` gives `'2.50'` |

These can occur in sequence, but they are not interchangeable. A valid integer may be an invalid port or batch size. A nonempty string can be syntactically invalid. A formatted number is text, not an updated number. A successful truth test is not a successful parse.

## 3. Integer conversion

`int()` constructs an integer. Its no-argument form gives zero; this is not a recommendation to replace missing data with zero.

### 3.1 Converting numeric values and text

```python
assert int() == 0
assert int("7") == 7
assert int("  -12  ") == -12
assert int("+007") == 7
assert int("1_000") == 1000
assert int(True) == 1
assert int(False) == 0
```

The constructor accepts more than just unsigned ASCII digits. It can accept surrounding whitespace, signs, leading zeros and certain underscore placements. Unicode decimal digits can also be accepted. The input grammar of a business field may intentionally be narrower.

```python
assert int("৭") == 7  # Bengali digit seven
assert int(b"42") == 42  # ASCII bytes representing a number
```

A text conversion uses a textual grammar, not a general mathematical expression evaluator. Decimal fractions are not integer strings, even if they denote a whole number.

```python
# EXPECT_ERROR: ValueError
int("x")
```

```python
# EXPECT_ERROR: ValueError
int("7.0")
```

```python
# EXPECT_ERROR: ValueError
int("1,000")
```

```python
# EXPECT_ERROR: ValueError
int("")
```

```python
# EXPECT_ERROR: TypeError
int(None)
```

### 3.2 Truncation is not rounding

For finite built-in floats, integer conversion removes the fractional part toward zero. Negative numbers demonstrate why this is different from rounding down to the next integer.

```python
assert int(7.9) == 7
assert int(-7.9) == -7
assert int(-0.9) == 0
assert round(7.9) == 8
assert -7.9 // 1 == -8.0
```

| Input | `int` result | Information lost |
|---|---:|---|
| 7.9 | 7 | Fractional part |
| -7.9 | -7 | Fractional part |
| -0.9 | 0 | Fractional part and negative direction |
| 7.0 | 7 | Floating-point representation |

Do not use `int(float(text))` merely because `int(text)` failed. The two-step operation defines a different contract and can admit fractional or scientific-notation input and discard information. If quantities must be whole numbers, reject fractional syntax rather than truncating silently.

```python
raw = "2.9"
assert int(float(raw)) == 2
# Successful conversion does not prove that raw is a valid whole-number field.
```

### 3.3 Bases and number systems

Reuse the Computer Fundamentals number-system model: a base tells the parser how to interpret digit positions. Default base 10 is decimal. Explicit bases range from 2 through 36; base 0 recognizes supported literal-style prefixes and otherwise uses decimal rules, subject to its leading-zero restriction.

```python
assert int("101", 2) == 5
assert int("FF", 16) == 255
assert int("0xFF", 0) == 255
assert int("0b101", 0) == 5
assert int("101") == 101
```

```python
# EXPECT_ERROR: ValueError
int("102", 2)
```

```python
# EXPECT_ERROR: ValueError
int("007", 0)
```

```python
# EXPECT_ERROR: TypeError
int(7, 10)
```

With an explicit base, the source must be supported textual input (including appropriate bytes or bytearray), not an already constructed integer. For a decimal business field, do not enable automatic base detection unless the interface explicitly defines that behavior.

### 3.4 Resource and range constraints

Python integers can grow to represent very large values, subject to memory and implementation limits. CPython applies a configurable limit to certain integer/string conversions (including long decimal strings) to reduce excessive computation. This is not a substitute for a field-specific length and numeric-range policy. Do not change or disable interpreter limits in this lesson.

An integer constructor can accept `-1`, `0` and `999999`. Whether these are allowed depends on the field: a count may need to be nonnegative, a batch size strictly positive, and an identifier preserved as text.

## 4. Floating-point and complex conversion

### 4.1 Floating-point inputs

`float()` constructs a floating-point value. It accepts ordinary decimal and scientific-notation text as well as special floating-point spellings.

```python
assert float() == 0.0
assert float("  -2.5 ") == -2.5
assert float("1e3") == 1000.0
assert float(".5") == 0.5
assert float("1_000.5") == 1000.5
assert float(7) == 7.0
assert float(False) == 0.0
```

```python
# EXPECT_ERROR: ValueError
float("12,5")
```

```python
# EXPECT_ERROR: TypeError
float([1, 2])
```

A locale-specific decimal separator needs an explicit locale-aware input policy. Python's ordinary `float` constructor does not interpret a comma as a decimal separator.

### 4.2 Precision and round-trip loss

On common CPython platforms, float is a binary double-precision value. Many decimal fractions are approximations in binary, and large integers may not survive a float round trip. Reuse the earlier numeric representation lesson instead of assuming arbitrary exactness.

```python
# Demonstration for ordinary binary64 Python builds.
original = 9007199254740993  # 2**53 + 1
converted = float(original)
assert int(converted) == 9007199254740992
assert int(converted) != original
assert 0.1 + 0.2 != 0.3
```

A float may be suitable for an approximate measurement, but not for an exact identifier, integer count or exact decimal accounting requirement. For the latter, preserve exact units or consider a decimal representation with a defined rounding policy (covered later). Never assume that converting back recovers discarded information.

```python
# EXPECT_ERROR: OverflowError
float(10 ** 400)
```

This example uses a modest integer in memory but one beyond the range of ordinary binary64 floats. Do not try enormous exponents as a stress test.

### 4.3 Non-finite numbers: syntax succeeds but meaning may fail

```python
import math
assert math.isfinite(float("0"))
assert not math.isfinite(float("nan"))
assert not math.isfinite(float("inf"))
assert not math.isfinite(float("-Infinity"))
assert not math.isfinite(float("1e999"))
```

`import math` makes the standard-library mathematical module available. `math.isfinite` checks whether a floating-point number is neither infinity nor NaN (not-a-number). A score, timeout or physical measurement generally requires a defined finite range. Some data formats deliberately allow non-finite markers, but then they need an explicit missing/error policy rather than uncontrolled downstream propagation.

```python
# EXPECT_ERROR: ValueError
int(float("nan"))
```

```python
# EXPECT_ERROR: OverflowError
int(float("inf"))
```

Underflow can also hide nonzero magnitude, and rounding can place a value on a boundary. For example, on binary64, `float('1e-999')` becomes `0.0`. If original decimal precision or exact boundaries matter, use a representation suited to that requirement; the lab below deliberately validates the parsed floating-point value, not the exact mathematical decimal text.

### 4.4 Complex values (awareness)

Python supports complex numbers with real and imaginary components. `complex` accepts suitable numeric inputs or a supported textual form. Converting an arbitrary complex number directly to a real float is not a well-defined ordinary constructor operation.

```python
z = complex("2+3j")
assert z.real == 2.0
assert z.imag == 3.0
assert complex(2, 3) == z
assert complex(2) == 2 + 0j
```

```python
# EXPECT_ERROR: TypeError
float(2 + 0j)
```

Selecting `.real` discards the imaginary component; do so only when the mathematical contract permits it. Detailed complex arithmetic is outside this lesson.

## 5. String conversion and text representation

`str(value)` obtains a text representation, often intended for humans. Text can be printed, concatenated or formatted, but does not retain every property of the source. `repr(value)` is useful for inspecting representations such as quotes, whitespace and escape sequences, but should not be treated as a universal serialization format or a promise of round-trip recovery.

```python
assert str(7) == "7"
assert str(7.0) == "7.0"
assert str(False) == "False"
assert str(None) == "None"
assert str() == ""
assert repr("7") == "'7'"
```

```python
raw = " 7\n"
print(repr(raw))  # ' 7\n'
assert len(raw) == 3
assert int(raw) == 7
```

Use `repr` with synthetic values during debugging. Do not log untrusted raw data indiscriminately; representations may expose confidential fields, and converting a custom object to text may itself execute object-defined methods.

### 5.1 Display formatting versus numeric state

```python
amount = 2.5
label = f"{amount:.2f}"
assert label == "2.50"
assert type(label) is str
assert amount == 2.5
assert type(amount) is float
```

Formatting may round the displayed representation. It does not mutate the underlying numeric value. Store a numeric value for computation and format only at a presentation or protocol boundary.

### 5.2 Bytes and strings are different types

A byte sequence is encoded data, while a string represents text. `str(bytes_value)` by default produces a printable representation of the bytes, not decoded text. Use an explicit encoding and decoding policy at the boundary.

```python
raw = b"False"
assert str(raw) == "b'False'"
assert raw.decode("utf-8") == "False"
assert "False".encode("utf-8") == raw
assert str(raw, "utf-8") == "False"
```

```python
# EXPECT_ERROR: UnicodeDecodeError
b"\xff".decode("utf-8")
```

A malformed byte sequence should not silently become a different valid configuration token. Decide whether to reject, quarantine or intentionally replace invalid bytes. Encoding, streaming and file I/O receive fuller treatment later.

## 6. Collection conversions

Collections describe different structural properties: order, duplicates, membership, mapping keys and mutability. Changing collection types can preserve some properties while discarding others. Reuse the lessons on lists, tuples, dictionaries and sets rather than treating conversion as a universal deep-copy operation.

### 6.1 Sequences and sets

```python
values = [3, 1, 3]
assert tuple(values) == (3, 1, 3)
assert list(tuple(values)) == [3, 1, 3]
assert set(values) == {1, 3}
assert frozenset(values) == frozenset({1, 3})
assert sorted(set(values)) == [1, 3]
assert values == [3, 1, 3]
```

| Target | What it preserves or changes |
|---|---|
| `list` | Follows the source iteration order; allows duplicate elements |
| `tuple` | Follows the source iteration order; allows duplicate elements; fixed outer structure |
| `set` | Removes equal duplicate elements, requires hashable members; no guaranteed iteration order |
| `frozenset` | Set-style membership in an immutable outer collection |

Converting a set to a list does not restore original order or frequency. `sorted` provides an explicit ordering only when elements can be meaningfully compared or an appropriate key is supplied.

```python
source = [3, 1, 3]
unique = set(source)
assert set(list(unique)) == {1, 3}
assert len(list(unique)) == 2
```

### 6.2 Strings are iterable, not automatically delimited records

```python
assert list("123") == ["1", "2", "3"]
assert tuple("ab") == ("a", "b")
assert set("banana") == {"b", "a", "n"}
assert "a,b".split(",") == ["a", "b"]
assert list("a,b") == ["a", ",", "b"]
```

For a comma-delimited field, splitting a simple string can be appropriate. It is not a complete CSV parser: quoted separators and escaping require proper CSV handling. `str(list_value)` does not serialize a list into a documented interchange protocol.

### 6.3 Dictionary conversion contracts

A dictionary can be constructed from a mapping or from an iterable of two-element key/value entries. Dictionary iteration normally yields keys; converting a dictionary to a sequence does not yield its values or records automatically.

```python
pairs = [("workers", 2), ("retries", 0), ("workers", 4)]
config = dict(pairs)
assert config == {"workers": 4, "retries": 0}
assert list(config) == ["workers", "retries"]
assert list(config.values()) == [4, 0]
assert list(config.items()) == [("workers", 4), ("retries", 0)]
```

When duplicate keys are supplied in this constructor, later entries replace earlier values. This is useful for deliberate overrides but unsafe when duplicate records indicate a data-quality error. Detect duplicate keys before conversion if the contract prohibits them.

```python
# EXPECT_ERROR: ValueError
dict([("a", 1, 2)])
```

```python
# EXPECT_ERROR: TypeError
dict([([1, 2], "value")])
```

```python
# EXPECT_ERROR: TypeError
set([[1], [2]])
```

```python
# EXPECT_ERROR: TypeError
list(7)
```

### 6.4 Empty constructors and shallow structure

```python
assert list() == []
assert tuple() == ()
assert dict() == {}
assert set() == set([])
assert frozenset() == frozenset([])
```

```python
nested = [[1], [2]]
converted = tuple(nested)
nested[0].append(9)
assert converted == ([1, 9], [2])
```

The tuple has a fixed outer structure but still refers to inner lists. This demonstrates why conversion is not automatically deep copying or deep immutability. File 20 develops this object-reference model in depth.

## 7. Boolean conversion and truthiness

### 7.1 Truth testing is an object-level question

`bool(value)` produces `True` or `False` using Python's truth-testing behavior. It does not interpret the natural-language meaning of a string, validate its contents, test every member of a collection or establish that a value is usable.

For ordinary built-in types, the most relevant falsy cases are:

| Category | Falsy examples | Truthy examples |
|---|---|---|
| Boolean and absence | `False`, `None` | `True` |
| Numeric | `0`, `0.0`, `-0.0`, `0j` | `-1`, `2.5`, `1j` |
| Text and bytes | `''`, `b''` | `'0'`, `'False'`, `' '`, `b'0'` |
| Sequences | `[]`, `()`, `range(0)` | `[0]`, `(False,)`, `range(1)` |
| Mappings | `{}` | `{'enabled': False}` |
| Sets | `set()`, `frozenset()` | `{0}`, `frozenset({False})` |

Other numeric and custom types can define their own truth behavior. For example, decimal and rational zero values are falsy; a custom class may define a truth value or length. This table is not a list of every possible object.

```python
assert bool() is False
assert bool(None) is False
assert bool(False) is False
assert bool(0) is False
assert bool(-0.0) is False
assert bool(0j) is False
assert bool([]) is False
assert bool(()) is False
assert bool({}) is False
assert bool(set()) is False
assert bool(frozenset()) is False
assert bool(range(0)) is False
```

```python
assert bool(-1) is True
assert bool("False") is True
assert bool("0") is True
assert bool(" ") is True
assert bool([False]) is True
assert bool({"enabled": False}) is True
assert bool({0}) is True
assert bool(range(1)) is True
```

The container is nonempty even when all of its contents are falsy. To decide whether a collection contains a valid record or whether all flags are enabled, specify a separate content-level rule.

```python
assert bool(float("nan")) is True
assert bool(float("inf")) is True
```

Do not use truthiness to test floating-point finiteness or quality. Non-finite values are not zero.

### 7.2 How truth testing works conceptually

```text
Object enters a Boolean context
             |
             v
   Does its type provide __bool__?
      yes -> use Boolean result (or propagate error)
      no  -> does its type provide __len__?
               yes -> zero is false, positive length is true
               no  -> true by default
```

The methods must satisfy their respective contracts; an invalid return value or exception can cause truth testing itself to fail. For example, libraries may intentionally reject ambiguous truth tests for multidimensional or multi-element data. Do not assume `bool` always succeeds for every possible object. These method names describe the mechanism; custom class implementation is deferred.

### 7.3 Boolean contexts and operand results

A Boolean context can occur without explicitly calling `bool`. `if` uses truth testing to choose a branch. Here `if` means execute its indented block when the condition is truthy; `else` means execute the other block.

```python
items = []
if items:
    status = "nonempty"
else:
    status = "empty"
assert status == "empty"
```

The operators `and` and `or` choose operands using truthiness and may skip evaluating the second operand. `not` produces a Boolean. Formal short-circuit behavior is covered in Module 03. Do not assume every logical expression has type `bool`.

```python
assert ("" or "fallback") == "fallback"
assert (0 or 5) == 5
assert ("ready" and 7) == 7
assert (not []) is True
assert type("ready" and 7) is int
```

This is especially important for defaults. `retries or 3` changes an intentional zero to three. Use an explicit missing-value policy instead of a truthiness-based fallback when zero or false are valid.

## 8. Truth testing versus parsing Boolean text

Imagine a CLI, configuration file or HTTP input supplies the word `"false"` as text. Its nonempty nature says only that the input contains characters, not that a feature is enabled. This is a common integration defect.

| Raw text | `bool(raw)` | Intended strict parser (Lab A) |
|---|---|---|
| `'true'` | `True` | `True` |
| `'false'` | `True` | `False` |
| `' FALSE '` | `True` | `False` |
| `''` | `False` | Reject |
| `'0'` | `True` | Reject |
| `'maybe'` | `True` | Reject |
| `' '` | `True` | Reject |

The last column is an application-specific policy; it is not Python's built-in Boolean grammar. Some external interfaces accept `yes/no`, `on/off` or `1/0`, and others accept only exact lowercase tokens. Do not guess the vocabulary. An explicit Boolean parser should accept approved tokens, map them to the intended Boolean, and reject everything else.

```python
raw = "False"
assert bool(raw) is True
assert raw.lower() == "false"
assert (raw.lower() == "true") is False
```

The equality expression on its own also fails as a general parser: `"maybe".lower() == "true"` evaluates to `False`, silently treating malformed input as a valid false token. You must check both accepted outcomes explicitly or use an approved lookup mapping with an explicit missing-key rule.

```python
assert ("maybe" == "true") is False
# This is a comparison, not evidence of valid Boolean syntax.
```

## 9. Missing, empty, zero and invalid are distinct states

A correct program often needs more than a yes/no answer. Consider a configuration field for retries:

| Input state | Example | Possible intended handling |
|---|---|---|
| Missing key | `{}` | Apply explicitly documented default or reject |
| Present null | `{'retries': None}` | Reject or interpret as explicit null according to contract |
| Present zero | `{'retries': 0}` | Preserve if zero is allowed |
| Present false | `{'retries': False}` | Reject for a strict integer field |
| Present empty string | `{'retries': ''}` | Reject or treat as blank under explicit policy |
| Present malformed text | `{'retries': 'two'}` | Reject |
| Present valid text | `{'retries': '2'}` | Parse and validate |

```python
settings = {"retries": 0, "enabled": False, "label": ""}
assert settings.get("retries", 3) == 0
assert (settings.get("retries") or 3) == 3
assert "enabled" in settings
assert settings["enabled"] is False
assert "timeout" not in settings
assert settings.get("timeout", 30) == 30
```

`dict.get` with a default handles missing keys; it does not automatically replace values of existing keys. An explicit null value is different from an absent key, even though a lookup with no default may produce `None` in both situations. File 23 covers sentinels and missing-value design in more depth.

### 9.1 Boolean values are also integers in Python's type hierarchy

```python
assert isinstance(True, int)
assert type(True) is bool
assert type(True) is not int
assert int(True) == 1
assert True == 1
```

`isinstance` accepts subclasses; `type(value) is int` requires exactly the built-in integer type. For a deliberately strict input contract that accepts only built-in ints, the latter excludes Booleans and custom integer subclasses. This is a domain decision, not a rule that all Python programs should reject subclasses. More general interface and object design belong to later lessons.

## 10. Conversion failures and safe boundary design

### 10.1 Recognizing failure categories

| Exception | Typical lesson example | Response |
|---|---|---|
| `ValueError` | `int('x')` | Input type is supported but its content violates conversion rules |
| `TypeError` | `int(None)` | Source type or argument combination is unsupported |
| `OverflowError` | `int(float('inf'))` | Value cannot be represented by the requested operation |
| `UnicodeDecodeError` | Invalid UTF-8 | Bytes violate the decoding contract |
| `KeyError` | Approved-token dictionary lookup of unknown key | Reject unknown token rather than assume false |

These are examples, not an exhaustive taxonomy for arbitrary objects. Some failures occur even after parsing because the application has narrower requirements. In particular, a parsed infinity can be a valid Python float but an invalid timeout.

### 10.2 Handling a known conversion failure

A `try` block contains the operation that may fail. A matching `except` block handles the selected exception; `else` runs only if the try block completed without exception. Keep the protected operation small. Do not catch every exception or convert every error to a successful-looking default.

```python
raw = "x"
try:
    number = int(raw)
except ValueError:
    status = "REJECT"
else:
    status = "ACCEPT"
assert status == "REJECT"
```

```python
raw = "0"
try:
    number = int(raw)
except ValueError:
    status = "REJECT"
else:
    status = "ACCEPT"
assert status == "ACCEPT"
assert number == 0
```

These examples assume a string source. When a field may have different types, validate its type first, or explicitly handle the relevant type exception. Do not include unrelated operations inside the conversion's `try` block; they might raise the same exception for an entirely different reason.

### 10.3 A reusable pipeline for typed boundaries

```text
Raw input
  |
  +--> shape and type check ---- failure --> reject with stable error code
  |
  +--> length and syntax policy - failure --> reject
  |
  +--> explicit conversion ----- failure --> reject
  |
  +--> domain validation ------- failure --> reject
  |
  +--> typed output; downstream computation may begin
```

A field can have both syntactic constraints (allowed characters, representation, length) and semantic constraints (allowed range, units, meaning, relationships). Normalize only where the contract says normalization is allowed. Avoid interpreting untrusted input as code. Validate before any irreversible or expensive operation. These small local checks are not a replacement for authentication, authorization, schema validation, safe query construction or broader production security controls.

## 11. Guided lab A — Strict text-to-Boolean parsing

### 11.1 Problem statement and contract

A synthetic inference demo receives an `enabled` field from a text-only settings source. It must distinguish true and false tokens from malformed or absent input. No model is actually called. The parser must be deterministic for its documented input types.

Proposed lab policy:

- Accept exactly built-in `str` values, at most 32 characters before normalization; require ASCII characters.
- Strip leading/trailing whitespace and lower-case the result. Only `true` and `false` are permitted after normalization. Leading/trailing ASCII whitespace is permitted; internal whitespace is not.
- Return the tuple `(status, value, error)` where status is `'ACCEPT'` or `'REJECT'`. On success, value is a real `bool` and error is `None`; on failure value is `None` and error is a stable code: `TYPE`, `LENGTH`, `CHARSET`, or `TOKEN`.
- Validate in the specified order (type, length, charset, token). Do not echo raw input in errors. Reject empty, unknown, non-ASCII, numeric and null input. Do not use `bool(raw)` as parsing logic.
- No side effects; input is unchanged. This policy is a teaching example, not a universal configuration standard.

### 11.2 Predict the roadmap examples

| Expression | Expected result |
|---|---|
| `int('7')` | `7`, integer |
| `int('x')` | `ValueError` |
| `bool('False')` | `True`, Boolean |
| `bool([])` | `False`, Boolean |

If your prediction differs, identify which rule you applied incorrectly before continuing.

### 11.3 IPO, pseudocode and execution trace

```text
INPUT: raw
PROCESS:
    if raw is not exactly text: reject TYPE
    if raw has more than 32 characters: reject LENGTH
    if raw contains non-ASCII characters: reject CHARSET
    token = lowercase(trim(raw))
    if token is true: accept True
    if token is false: accept False
    reject TOKEN
OUTPUT: status, typed value or None, error or None
```

Trace for the valid text `' FALSE '`: type check passes; length is 7; ASCII check passes; trimmed token is `'FALSE'`; lowered token is `'false'`; the false branch returns `('ACCEPT', False, None)`. Trace for `'maybe'`: the first three checks pass, neither token comparison succeeds, and the parser rejects with `TOKEN`. The result is intentionally different from the valid false case.

### 11.4 Implementation

A function (`def`) is a named block of reusable behavior. Here `raw` is its input parameter and `return` ends the function with the specified tuple. `if` statements choose branches. These simple previews will be studied formally in Modules 03 and 04. `isascii()` checks for ASCII-only characters; the empty string also passes it, and is rejected by the later token rule.

```python
# LAB_A_ALGORITHM

def parse_flag(raw):
    if type(raw) is not str:
        return ("REJECT", None, "TYPE")
    if len(raw) > 32:
        return ("REJECT", None, "LENGTH")
    if not raw.isascii():
        return ("REJECT", None, "CHARSET")
    token = raw.strip().lower()
    if token == "true":
        return ("ACCEPT", True, None)
    if token == "false":
        return ("ACCEPT", False, None)
    return ("REJECT", None, "TOKEN")

# LAB_A_CHECK
assert parse_flag("true") == ("ACCEPT", True, None)
assert parse_flag(" FALSE ") == ("ACCEPT", False, None)
assert parse_flag("maybe") == ("REJECT", None, "TOKEN")
assert parse_flag(None) == ("REJECT", None, "TYPE")
assert type(parse_flag("false")[1]) is bool
print(parse_flag(" FALSE "))
```

Expected printed output:

```text
('ACCEPT', False, None)
```

The accepted values are exactly the two tokens after normalization. All rejection branches return no Boolean value. This is a useful postcondition: a caller may consume the Boolean only after inspecting the status. A false value must never be treated as a failure merely because it is falsy.

### 11.5 Test plan (write predictions before execution)

| ID | Raw input | Expected status/value/error |
|---|---|---|
| A1 | `'true'` | ACCEPT / True / None |
| A2 | `'false'` | ACCEPT / False / None |
| A3 | `' FALSE '` | ACCEPT / False / None |
| A4 | `'TrUe'` | ACCEPT / True / None |
| A5 | `''` | REJECT / None / TOKEN |
| A6 | `'  '` | REJECT / None / TOKEN |
| A7 | `'maybe'` | REJECT / None / TOKEN |
| A8 | `'0'` | REJECT / None / TOKEN |
| A9 | `None` | REJECT / None / TYPE |
| A10 | `False` | REJECT / None / TYPE |
| A11 | `'false' + ' '*27` | ACCEPT / False / None (32 chars) |
| A12 | `'false' + ' '*28` | REJECT / None / LENGTH (33 chars) |
| A13 | `'ＦＡＬＳＥ'` | REJECT / None / CHARSET |
| A14 | `'tr ue'` | REJECT / None / TOKEN |

After testing, change one assumption: allow `yes` and `no` in addition to the original two tokens. Write the new token contract, add positive and negative cases, then edit the algorithm yourself. Keep all old cases that still apply. Do not replace rejection with a generic fallback. Explain why accepting the new vocabulary is an interface change.

### 11.6 Acceptance and failure injection

- All 14 fixtures must match; additionally inspect the exact type of accepted Boolean values, not just equality (`True == 1`).
- Test a defect by temporarily replacing the token logic with `bool(raw)` after the input checks. Predict and observe which tests fail, particularly A2 and A7. Restore the correct logic and rerun all affected tests.
- Demonstrate a new input not in the table. Record expected and actual output and explain any mismatch.
- In your own words, explain why a valid false result and a rejected input need different statuses.

## 12. Guided lab B — Validated numeric configuration

### 12.1 Problem statement

A toy ML request-processing component receives three text fields: `batch_size`, `retries`, and `threshold`. A naive conversion may accept malformed data, truncate a fraction, or admit NaN and infinity. The boundary parser must validate all fields before returning a typed configuration. This example never deploys or executes a model.

### 12.2 Data contract

Input must be an exact built-in dictionary containing exactly the three keys, each an exact built-in string. Field values must be exact built-in strings, ASCII only, at most 32 characters before trimming, with surrounding whitespace allowed. Batch size and retries must be nonempty ASCII decimal digits (no sign, decimal point, exponent or underscore); leading zeroes are allowed. Batch size is an integer from 1 to 128 inclusive; retries from 0 to 5 inclusive. Threshold accepts the ordinary `float` text grammar restricted to ASCII and must be finite and within `[0.0, 1.0]` after conversion. Thus scientific notation and underscores supported by `float` are deliberately allowed for threshold; the policy differs from integer fields. Signed zero is accepted, and decimal rounding/underflow semantics are those of the parsed float. This is not exact decimal validation.

Output: `('ACCEPT', typed_dict, None)` with typed integers and float, or `('REJECT', None, error_code)`. Reject a non-dictionary as `RECORD_TYPE`, missing, extra or non-string keys as `FIELDS`, and then validate in the fixed order `batch_size`, `retries`, `threshold`. Error codes use `field:TYPE`, `field:LENGTH`, `field:CHARSET`, `field:SYNTAX`, `field:RANGE`, or `field:NONFINITE` as appropriate. Report the first error in that fixed order. Input stays unchanged; no partial output on failure. This is a local teaching contract rather than real service configuration advice.

### 12.3 Algorithm and reasoning

```text
Require correct mapping type, exactly three string keys and exact field set
For each field in declared validation order:
    Require exact string type, bounded length, ASCII
    Trim surrounding whitespace
    For integer fields: require nonempty decimal digit syntax
    Parse to the designated numeric type (handle conversion error)
    For threshold: reject non-finite numeric values
    Check field-specific inclusive bounds
    Store verified typed value in local candidate
Return candidate only after every field passes
```

A loop (`for`) processes each listed field in order. At the beginning of each iteration, every earlier field in `candidate` has passed its type, syntax and domain checks. An invalid field exits the function without returning the partially built dictionary. If all three pass, the candidate contains exactly the required validated values. This invariant assumes the stated built-in synthetic input contract and no concurrent mutation.

### 12.4 Implementation and trace

```python
# LAB_B_ALGORITHM
import math


def parse_config(raw):
    fields = ("batch_size", "retries", "threshold")
    if type(raw) is not dict:
        return ("REJECT", None, "RECORD_TYPE")
    if len(raw) != len(fields):
        return ("REJECT", None, "FIELDS")
    for key in raw:
        if type(key) is not str:
            return ("REJECT", None, "FIELDS")
    if set(raw) != set(fields):
        return ("REJECT", None, "FIELDS")
    candidate = {}
    for field in fields:
        value = raw[field]
        if type(value) is not str:
            return ("REJECT", None, field + ":TYPE")
        if len(value) > 32:
            return ("REJECT", None, field + ":LENGTH")
        if not value.isascii():
            return ("REJECT", None, field + ":CHARSET")
        token = value.strip()
        if field == "threshold":
            try:
                number = float(token)
            except (ValueError, OverflowError):
                return ("REJECT", None, field + ":SYNTAX")
            if not math.isfinite(number):
                return ("REJECT", None, field + ":NONFINITE")
            if not 0.0 <= number <= 1.0:
                return ("REJECT", None, field + ":RANGE")
        else:
            if not token.isdecimal():
                return ("REJECT", None, field + ":SYNTAX")
            try:
                number = int(token)
            except ValueError:
                return ("REJECT", None, field + ":SYNTAX")
            if field == "batch_size":
                if not 1 <= number <= 128:
                    return ("REJECT", None, field + ":RANGE")
            else:
                if not 0 <= number <= 5:
                    return ("REJECT", None, field + ":RANGE")
        candidate[field] = number
    return ("ACCEPT", candidate, None)

# LAB_B_CHECK
raw = {"batch_size": " 16 ", "retries": "0", "threshold": "0.75"}
status, parsed, error = parse_config(raw)
assert status == "ACCEPT" and error is None
assert parsed == {"batch_size": 16, "retries": 0, "threshold": 0.75}
assert type(parsed["batch_size"]) is int
assert type(parsed["retries"]) is int
assert type(parsed["threshold"]) is float
assert raw == {"batch_size": " 16 ", "retries": "0", "threshold": "0.75"}
assert parse_config({"batch_size": "16", "retries": "0", "threshold": "nan"}) == (
    "REJECT", None, "threshold:NONFINITE"
)
print(status, parsed)
```

Expected output:

```text
ACCEPT {'batch_size': 16, 'retries': 0, 'threshold': 0.75}
```

`str.isdecimal()` checks whether every character is a decimal digit and the string is nonempty. Since the raw string is restricted to ASCII, only digits `0` through `9` survive the combined policy. Chained comparisons express inclusive bounds. Tuple unpacking assigns three result components to names. `except (ValueError, OverflowError)` handles either listed exception; do not broaden this to unrelated failures.

| Iteration | Raw field | Token | Parsed value | Local candidate after success |
|---|---|---|---|---|
| 1 | `' 16 '` | `'16'` | `16` | `{'batch_size': 16}` |
| 2 | `'0'` | `'0'` | `0` | `{'batch_size': 16, 'retries': 0}` |
| 3 | `'0.75'` | `'0.75'` | `0.75` | All three validated values |

The check `if not number` would incorrectly reject retry count zero. The range check accepts it. If the last field is invalid, the candidate may have intermediate values internally but none is returned to the caller as a successful configuration.

### 12.5 Test fixtures

Use baseline `{'batch_size': '16', 'retries': '0', 'threshold': '0.75'}`. Every change below is separate, not cumulative. For successful cases compare the entire output dictionary and exact value types. For failures verify all three tuple components, including the absence of a partial result.

| ID | Variation | Expected |
|---|---|---|
| B1 | Baseline | ACCEPT: 16, 0, 0.75 |
| B2 | Batch `'1'`, retries `'5'`, threshold `'0'` | ACCEPT: 1, 5, 0.0 |
| B3 | Batch `'128'`, threshold `'1'` | ACCEPT: 128, 0, 1.0 |
| B4 | Batch `'0'` | batch_size:RANGE |
| B5 | Batch `'129'` | batch_size:RANGE |
| B6 | Batch `'2.9'` | batch_size:SYNTAX |
| B7 | Batch `True` | batch_size:TYPE |
| B8 | Retries `'6'` | retries:RANGE |
| B9 | Retries `'-1'` | retries:SYNTAX |
| B10 | Threshold `'nan'` | threshold:NONFINITE |
| B11 | Threshold `'inf'` | threshold:NONFINITE |
| B12 | Threshold `'1.01'` | threshold:RANGE |
| B13 | Threshold `'x'` | threshold:SYNTAX |
| B14 | Remove threshold key | FIELDS |
| B15 | Add `'debug': 'true'` | FIELDS |
| B16 | Replace record with `None` | RECORD_TYPE |
| B17 | Batch `'৭'` | batch_size:CHARSET |
| B18 | Batch `'1' * 33` | batch_size:LENGTH |
| B19 | Threshold `' 5e-1 '` | ACCEPT: 16, 0, 0.5 |
| B20 | Batch `'0007'`, threshold `'-0.0'` | ACCEPT: 7, 0, -0.0 |
| B21 | Threshold `'1e999'` | threshold:NONFINITE |
| B22 | Batch `'1_0'` | batch_size:SYNTAX |
| B23 | Batch `'x'`, retries `'6'` | batch_size:SYNTAX (first error) |
| B24 | Threshold `'1_0e-1'` | ACCEPT: 16, 0, 1.0 |
| B25 | Threshold `'1e-999'` | ACCEPT: 16, 0, 0.0 on binary64 |
| B26 | Threshold `''` | threshold:SYNTAX |
| B27 | Replace threshold key with integer `7` | FIELDS |
| B28 | Batch `'1' + ' ' * 31` | ACCEPT: 1, 0, 0.75 (32 chars) |

Change one assumption independently: allow a batch size up to 256 while retaining every other rule. Add tests for 128, 129, 256 and 257. Demonstrate that the original policy rejects 129 and the revised policy accepts it, and confirm that retries and threshold policies have not changed.

### 12.6 Fault injection and acceptance

Temporarily introduce one defect at a time: (1) remove the lower batch bound, (2) treat retry zero as invalid using truthiness, (3) replace the threshold finite and range checks with only `number < 0 or number > 1` (both comparisons are false for NaN), (4) remove the decimal-digit guard and use `int(float(token))` instead of integer parsing. Predict the test failures before executing. Restore the original implementation after each experiment. Run the entire fixture set again; do not weaken the tests to make a defective implementation pass.

The lab is accepted when every fixture and the changed-policy boundary tests pass, valid zero remains valid, invalid inputs yield explicit rejection, types are correct and the source dictionary is unchanged. It is not a production configuration service or security certification.

## 13. Independent coding exercises (no complete solutions)

Work without AI during the first attempt. Write an IPO description, exact input/output rules, at least one normal, boundary and negative test before implementation. You may reuse language constructs but not copy a complete guided algorithm. These exercises are separate from the author-run demonstration checks.

### Exercise A — Typed item quantity (beginner)

A synthetic stock form supplies a quantity as text. Accept exact built-in ASCII strings of at most 12 characters; permit surrounding whitespace and leading zeros, require decimal digits, and allow values from 0 to 999. Return `(status, value)` with an integer for success or `None` on rejection. Reject `None`, Boolean values, decimal fractions and signs. Never default invalid text to zero.

| Input | Expected |
|---|---|
| `' 007 '` | ACCEPT, 7 |
| `'0'` | ACCEPT, 0 |
| `'999'` | ACCEPT, 999 |
| `'1000'` | REJECT, None |
| `'2.5'` | REJECT, None |
| `True` | REJECT, None |
| `'৭'` | REJECT, None |

Independent variation: change the upper bound to 50, then derive three tests around that boundary. Explain whether leading zeros survive the numeric conversion and why this is acceptable for a quantity but not necessarily an item ID.

### Exercise B — Normalize a textual feature switch (beginner to intermediate)

Design a parser for a different approved vocabulary: exactly `on/off` after stripping surrounding whitespace and lowercasing. Require built-in ASCII strings up to 16 characters. Return a dictionary with `status`, `value`, and `reason` fields. Use `None` for reason on success, `None` for value on failure; failure reason is `INVALID` for any invalid input. Do not silently support tokens from Lab A.

| Input | Expected value/status |
|---|---|
| `' ON '` | True / ACCEPT |
| `'off'` | False / ACCEPT |
| `'false'` | None / REJECT |
| `'0'` | None / REJECT |
| `''` | None / REJECT |
| `False` | None / REJECT |

Add one length-boundary and one charset case. Compare a buggy `bool(text)` solution against your oracle and explain why the bug occurs.

### Exercise C — Preserve order while converting tags (intermediate)

Given a list of short, nonempty case-sensitive string tags, produce a tuple of distinct tags in first-occurrence order, a set of unique tags, and a count of discarded duplicate occurrences. The caller guarantees valid tags; the empty list is allowed. Do not mutate the source. You may use a set for membership and a list for ordered accumulation. Do not rely on set traversal order.

| Input | Ordered tuple | Unique members | Duplicate count |
|---|---|---|---:|
| `['ml','api','ml']` | `('ml','api')` | `{'ml','api'}` | 1 |
| `[]` | `()` | `set()` | 0 |
| `['x','x','x']` | `('x',)` | `{'x'}` | 2 |
| `['ML','ml']` | `('ML','ml')` | `{'ML','ml'}` | 0 |

Independent variation: use case-insensitive membership while preserving the first original spelling. Specify whether the set should contain normalized keys or original spellings. Derive tests before changing your code.

### Exercise D — Distinguish absent, blank and zero measurements (intermediate)

Given an exact built-in dictionary with zero or one `temperature` key, classify it as `MISSING` if the key is absent, `NULL` if value is `None`, `BLANK` if an exact ASCII string of at most 32 characters becomes empty after stripping, `VALID` for finite parsed floating-point text in inclusive range -50 to 100, or `INVALID` otherwise. For non-VALID states return value `None`; for VALID return the parsed float. Reject non-ASCII, overlong and non-string inputs other than explicit null. Caller guarantees record shape. Use ordinary float grammar and parsed-float boundaries, not exact decimal comparison.

| Record | Expected status/value |
|---|---|
| `{}` | MISSING / None |
| `{'temperature': None}` | NULL / None |
| `{'temperature': ' '}` | BLANK / None |
| `{'temperature': '0'}` | VALID / 0.0 |
| `{'temperature': '-50'}` | VALID / -50.0 |
| `{'temperature': '101'}` | INVALID / None |
| `{'temperature': 'nan'}` | INVALID / None |
| `{'temperature': False}` | INVALID / None |

Independent variation: blank should now be invalid while absence retains its own classification. Confirm other classifications remain unchanged. Explain why a single truthiness check cannot implement this contract.

### Deliverables for every exercise

Keep your own practice scripts and test evidence in a disposable local practice directory, separate from the curriculum source. Submit the requirement summary, assumptions, pseudocode, implementation, expected versus observed test table, one new independent input, one failed attempt or intentional defect and its correction, and a short explanation of complexity and limitations. Do not claim an exercise is completed merely because the worked examples run.

## 14. Performance, correctness and engineering trade-offs

### 14.1 Reasoning about cost

Let `n` be input text length, `m` be the number of source collection elements, and `u` be the number of distinct elements. These are conceptual cost models for ordinary built-in inputs, not promises of precise interpreter timing.

| Operation | Cost considerations |
|---|---|
| `bool` of an ordinary built-in list or dictionary | Constant-time size/truth check in typical CPython implementations; custom objects can differ |
| Text strip/lower/ASCII/digit validation | At most linear scanning of bounded text; normalization can allocate a new string |
| Integer conversion | Depends on number of digits, base and implementation; decimal conversion may be more costly than a single linear pass |
| Float parsing | Depends on length and conversion implementation; avoid claiming exact complexity for all grammars/platforms |
| `list` or `tuple` from an ordinary finite sequence | Typically O(m) time and O(m) space for a newly materialized outer collection; immutable input reuse may avoid copying |
| `set` from ordinary finite hashable values | Expected O(m) insertions/time under ordinary hash/equality assumptions; collisions or expensive comparisons can degrade it; O(u) distinct-member storage |
| `dict` from ordinary pairs | Expected O(m) processing under ordinary hash/equality assumptions; retains distinct keys, with later duplicate values replacing earlier ones |

Do not use these asymptotic estimates as a production latency budget. A conversion may call user-defined code, materialize a large or nonterminating iterable, or consume memory proportional to the input. Bound text lengths and collection sizes before materializing when possible. In Lab A the input normalization is bounded at 32 characters. In Lab B there are three expected fields, and the length check rejects wrong-sized dictionaries before materializing their keys. Upstream decoding must still enforce input-size bounds before allocating the dictionary, and records must be isolated from concurrent modification.

### 14.2 Select the appropriate representation

| Requirement | Prefer | Avoid |
|---|---|---|
| Exact whole number | `int` with strict text grammar and range | `int(float(text))` as a convenience |
| Approximate measurement | Finite `float` with documented units and range | Interpreting NaN or infinity as valid by truthiness |
| Identifier with significant leading zeros | Validated `str` | Numeric conversion merely because it contains digits |
| Display text | Formatting or `str` | Reusing formatted output as numeric state |
| Ordered repeated observations | `list` or `tuple` | A set that erases sequence/frequency |
| Unordered membership identity | `set` or `frozenset` | Repeated sequence scans or relying on arbitrary order |
| Explicit Boolean setting | Strict token parser or already-typed Boolean | `bool` of raw text |

A typed value is only one stage of a valid data contract. A score may also need units, range, provenance and calibration. A parsed feature flag does not grant permission. Validation should precede side effects.

## 15. Debugging and common misconceptions

When the result is surprising, start with the source representation and input contract, not a guess about the fix. Reproduce using a small synthetic value, inspect its type and representation, predict the expected behavior, run the smallest conversion, and compare the result. If it fails, inspect the exception type. If it succeeds but violates the contract, fix validation rather than catch an unrelated exception. Keep the original failing test for regression.

| Symptom | Likely conceptual error | Corrective approach |
|---|---|---|
| `'False'` enables a feature | Confused truth testing with parsing | Explicit accepted-token mapping |
| Zero retry count becomes 3 | Used `value or default` | Distinguish missing key from present value |
| `int('3.0')` fails | Assumed decimal syntax is integer syntax | Define the intended grammar |
| A fractional quantity becomes 2 | Used truncation as validation | Reject non-integer syntax |
| NaN passes a naive range rejection | Comparisons with NaN do not establish finite validity | Check finiteness explicitly |
| A leading zero vanishes | Converted identifier to numeric value | Preserve text identity |
| Duplicate input records disappear | Converted to set/dict without collision policy | Detect or preserve multiplicity first |
| Empty list differs from `[0]` | Tested contents instead of container presence | Separate existence and member predicates |
| A tuple's nested list changes | Assumed conversion deeply freezes data | Review reference semantics in File 20 |
| Failed input appears as zero | Used a broad exception handler/default | Keep an explicit failure state |

### Small debugging demonstration

```python
raw = "false"
incorrect = bool(raw)
correct = raw == "true"  # Only valid here because raw is a known approved token.
assert incorrect is True
assert correct is False
assert raw in {"true", "false"}
```

Here the equality expression is only safe under the known-token precondition; the general solution is Lab A, not a single comparison. A debugging experiment must not become a misleading production implementation.

## 16. Real-world engineering applications and boundaries

- **Software engineering:** CLI flags and forms arrive as text; explicit parsing and validation prevent defaults from overwriting intentional zero or false values. An interactive `input()` normally returns text without the line-ending newline; an end-of-file condition is separate.
- **Data engineering:** raw delimited fields may be blank, malformed, null or valid zero. Define a field contract and preserve rejected-row evidence rather than silently dropping or coercing them.
- **DevOps and MLOps:** environment and configuration sources can supply strings; parse feature flags and limits before starting resource-consuming operations. Actual environment variables are not modified in this lesson.
- **Machine learning:** numeric features need explicit dtype, finite-value and missingness policies. Array/tensor conversion rules differ from ordinary scalar Python types; libraries can reject ambiguous truth tests or have different precision and overflow behavior. Study them in their owning modules.
- **AI infrastructure and agents:** convert request budgets and limits only after checking shape, types and ranges. Never treat a truthy tool response or permission string as authorization. A production system needs identity, policy and audit checks outside this lesson.

The stage-level expense and temperature calculator will reuse numeric parsing and correct handling of zero. The data-quality pipeline will reuse typed validation and rejection reporting, and the validation-library project will later generalize these contracts. Do not implement those repositories as part of File 19; their own acceptance criteria and prerequisites remain authoritative.

## 17. Knowledge checks, mastery and remediation

### 17.1 Concept checks (answer before consulting the key)

1. Explain why `int('7')` succeeds and `int('7.0')` fails.
2. Predict `int(-3.9)` and explain how it differs from rounding downward.
3. What is lost in `str(int('0007'))`? Give an example where the loss matters.
4. Why does `bool('False')` return true?
5. Why are `[]` and `[0]` treated differently in a Boolean context?
6. What is the difference between `bool('maybe')` and a strict Boolean parser?
7. Why does `float('nan')` succeed and why might the result be rejected?
8. What is the difference between missing, null and zero?
9. What do `list({'a': 1})` and `list({'a': 1}.items())` produce?
10. Why can `isinstance(True, int)` be true while a strict integer contract rejects `True`?
11. Why is `list(set(values))` not a correct order-preserving deduplicator?
12. Explain why `assert` is appropriate for an example test but insufficient for untrusted input validation.

### 17.2 Answer key (concepts only)

1. The first string conforms to an integer grammar; the second is decimal floating-point syntax.
2. `-3`; truncation approaches zero, whereas downward rounding would give -4.
3. Leading zeros disappear; external ID spelling could be significant.
4. It is a nonempty string; Python does not parse its linguistic meaning.
5. The first has no elements; the second has one, even though that member is zero.
6. Truthiness only evaluates presence for this string; the parser rejects tokens outside the vocabulary.
7. NaN is valid float syntax; a finite score contract excludes it.
8. Missing means no field, null is an explicitly present absence marker, and zero is a valid numeric value where permitted.
9. `['a']` and `[('a', 1)]`, respectively.
10. Boolean is a subclass of integer; the domain may require exactly the built-in integer type.
11. Duplicates and original order are not retained by set conversion.
12. Assertions can be disabled; explicit validation remains required at a boundary.

### 17.3 Mastery rubric

| Dimension | Suggested points | Evidence |
|---|---:|---|
| Type and conversion reasoning | 25 | Correct predictions, explain truncation and information loss |
| Truthiness versus parsing | 20 | Correct examples, reject unknown tokens, preserve false/zero |
| Guided implementation and testing | 20 | Full fixtures, changed assumptions, actual results |
| Independent coding | 25 | All four exercises independently implemented and tested |
| Debugging and evidence integrity | 10 | Detect faults, restore code, document differences and limits |

Suggested self-assessment threshold: 80/100, plus mandatory correctness on unknown Boolean token rejection, non-finite numeric rejection, valid zero preservation and negative tests. A passing point total cannot compensate for a failed mandatory condition. This is a proposed local rubric; apply the approved stage gates when available.

If you fail a conversion question, return to Sections 2–6 and create your own conversion matrix. If you fail truthiness, trace each falsy category and compare a nonempty string with a parsed Boolean. If the parser admits invalid inputs, reproduce the smallest counterexample and write the expected rejection before editing. If you need AI to explain or modify every line, repeat one exercise without AI and defend each decision. Do not move on until you can reproduce and explain the results independently.

### 17.4 Evidence and AI-assisted verification

Record interpreter version, example IDs, raw synthetic fixture (or safe description), prediction, observed value and type or exception, and the final conclusion. Preserve failing tests and document every corrective change. During the first independent attempt do not use AI. Later, use AI to critique your contract or suggest adversarial cases, but independently validate every suggestion. Reject any generated code that silently coerces invalid values, replaces false or zero with defaults, removes tests, logs secrets, changes the approved input policy or performs live external actions. Modify and explain at least one solution without AI. No test result in your evidence should be marked observed until you actually execute it.

## 18. Summary and next lesson

Conversion changes or obtains a representation under the target type's rules. It may fail or lose information. Truthiness asks a different question and must not be used to parse a textual Boolean or decide whether a value is missing. Correct boundary code explicitly defines admissible input, validates syntax, converts, checks domain rules, and returns a clear success or failure state. Preserve important distinctions between zero, false, empty, absent and invalid.

Next topic: [20 — Mutability and Immutability](20-mutability-and-immutability.md). That lesson owns mutation versus rebinding, shared references and nested mutable structures. File 21 owns full identity/equality/hashability reasoning; File 22 covers general built-in functions; File 23 develops sentinels and missing-versus-empty policies. Module 03 owns detailed conditional and loop semantics, and Module 04 owns function design. Do not begin those topics until the current lesson's independent practice is complete.
