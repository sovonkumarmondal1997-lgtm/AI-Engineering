# Module 02 — Practice Questions: Python Core Language and Data Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Prerequisites:** Module 01 input–process–output and expressions; study the corresponding Module 02 lessons before attempting each block.

## 1. Purpose and practice protocol

This bank trains you to use objects, types and collections without aliasing or numeric confusion. It is not the formal exit assessment or a replacement for the [completion gate](completion-gate.md). See the [module README](README.md), [project index](Projects/README.md), [calculator brief](Projects/01-interactive-expense-and-temperature-calculator.md) and [module roadmap](roadmap-Python-Core-Language-and-Data-Types.md) (scheduled separately). If a resource is unavailable, record that dependency rather than inventing its content.

**How to use:** complete Level 1 (explain), then Level 2 (predict and trace), Level 3 (independent coding), Level 4 (debug/review) and Level 5 (integrated practice). Within each level, follow L01–L23 in order. Difficulty increases within the foundational module scope; “advanced” means integration and independent reasoning, not later Python frameworks. Each numbered question counts as one task even when it has subparts. Do not read later practice examples as solutions to the current attempt. Complete the initial reasoning and implementation independently, without AI-generated answers; ask for feedback after submitting your attempt. No answer key or complete solution is included. A separate reviewer may derive a key and keep it private until the attempt is submitted.

**Environment and safety:** use Python 3.12 as the teaching baseline, standard library, an authorized scratch workspace, local terminal and synthetic data. Record actual Python version/OS and commands. Do not use real credentials, personal records, `eval`, `exec` or unsafe commands to parse input. Code fragments are isolated: start a fresh interpreter or script for each; the only input-driven trace Q04-T uses the supplied single line `08`. Some fragments deliberately fail. Run each separately, never concatenate them into one script. Record first failure class/phase; exact error messages and raw set order, object addresses or hash numbers are not required. Use a reversible copy for fault injection. No third-party packages, network or completed project solution is required.

**Scope:** fixed small inputs and sequential scripts suffice. Use minimal previously previewed conditions or bounded loops only where needed; a branch/loop paper trace plus core executable operations is acceptable where the mechanism belongs to later modules. Robust arbitrary-input validation, exception recovery, general algorithms, function architecture and classes are deferred to their owning lessons. For unsupported cases, distinguish an actual conversion error from input a constructor happens to accept; never claim guarded rejection if it was not implemented. All independent coding tasks require actual core executable behavior, not pseudocode alone.

**For each applicable task:** record the input/output contract, prediction or expected error before execution, relevant types/reference state, observations, explanation of mismatches, normal and boundary/negative tests, and one new input or changed assumption (not a mere variable rename). For numeric results separate raw and displayed values; use exact arithmetic for money and predeclared tolerances for approximate values. For sets compare members, not print order. For unsupported input, document the precondition or test actual claimed validation. Use the evidence template at the end. If a concept question is not runnable by itself, explain it and construct a counterexample or short local probe. For trace tasks write the state after every significant statement, including aliases and types when relevant, and predict the first failure and which later statements do not execute. Never change expected values merely to agree with an implementation.

### Navigation and competency mapping

The IDs `Qnn-C`, `Qnn-T`, `Qnn-I`, `Qnn-D` map to completion-gate records `Lnn`. Level 5 tasks use `X01–X08`. The practice bank prepares W02, W03, W05, W06 and W07; it does not replace W01 evidence review, W04 project acceptance A01–A10 or the evaluator-selected fresh W05 challenge. Practice completion does not grant marks or a pass automatically.

| Record | Owning lesson | Question IDs |
|---|---|---|
| L01 | [Python files, interpreter, REPL and indentation](SC01-Interpreter-Syntax-Variables-and-Console-IO/01-python-files-interpreter-repl-and-indentation.md) | Q01-C / T / I / D |
| L02 | [Comments, naming, keywords and syntax diagnostics](SC01-Interpreter-Syntax-Variables-and-Console-IO/02-comments-naming-keywords-and-reading-syntax-errors.md) | Q02-C / T / I / D |
| L03 | [Variables, basic types and None](SC01-Interpreter-Syntax-Variables-and-Console-IO/03-variables-basic-types-and-none.md) | Q03-C / T / I / D |
| L04 | [Input, print and console formatting](SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md) | Q04-C / T / I / D |
| L05 | [Integer, float, complex, bool and numeric representations](SC02-Numeric-Types-Operators-and-Precision/05-integer-float-complex-bool-and-numeric-representations.md) | Q05-C / T / I / D |
| L06 | [Operators and precedence](SC02-Numeric-Types-Operators-and-Precision/06-operators-and-precedence.md) | Q06-C / T / I / D |
| L07 | [Floating-point precision, rounding and isclose](SC02-Numeric-Types-Operators-and-Precision/07-floating-point-precision-rounding-and-isclose.md) | Q07-C / T / I / D |
| L08 | [Decimal, fractions and choosing numeric types](SC02-Numeric-Types-Operators-and-Precision/08-decimal-fractions-and-choosing-numeric-types.md) | Q08-C / T / I / D |
| L09 | [Strings, indexing, slicing and formatting](SC03-Strings-and-Text-Operations/09-strings-indexing-slicing-and-formatting.md) | Q09-C / T / I / D |
| L10 | [String methods, split, join, strip and search](SC03-Strings-and-Text-Operations/10-string-methods-split-join-strip-and-search.md) | Q10-C / T / I / D |
| L11 | [Lists, mutation, copying and aliasing](SC04-Lists-Tuples-and-Sequence-Operations/11-lists-mutation-copying-and-aliasing.md) | Q11-C / T / I / D |
| L12 | [List methods, nested lists and shallow/deep copy](SC04-Lists-Tuples-and-Sequence-Operations/12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md) | Q12-C / T / I / D |
| L13 | [Tuples and unpacking](SC04-Lists-Tuples-and-Sequence-Operations/13-tuples-and-unpacking.md) | Q13-C / T / I / D |
| L14 | [Tuple methods, starred unpacking and swap](SC04-Lists-Tuples-and-Sequence-Operations/14-tuple-methods-starred-unpacking-and-swap.md) | Q14-C / T / I / D |
| L15 | [Dictionaries and lookups](SC05-Dictionaries-Sets-and-Membership/15-dictionaries-and-lookups.md) | Q15-C / T / I / D |
| L16 | [Dictionary methods, iteration, get, update and missing keys](SC05-Dictionaries-Sets-and-Membership/16-dictionary-methods-iteration-get-update-and-missing-keys.md) | Q16-C / T / I / D |
| L17 | [Sets and unique values](SC05-Dictionaries-Sets-and-Membership/17-sets-and-unique-values.md) | Q17-C / T / I / D |
| L18 | [Set operations, frozenset and membership](SC05-Dictionaries-Sets-and-Membership/18-set-operations-frozenset-and-membership.md) | Q18-C / T / I / D |
| L19 | [Type conversion and truthiness](SC06-Type-Conversion-Object-Semantics-and-Builtins/19-type-conversion-and-truthiness.md) | Q19-C / T / I / D |
| L20 | [Mutability and immutability](SC06-Type-Conversion-Object-Semantics-and-Builtins/20-mutability-and-immutability.md) | Q20-C / T / I / D |
| L21 | [Object identity, is, equality and hashability](SC06-Type-Conversion-Object-Semantics-and-Builtins/21-object-identity-is-equality-and-hashability.md) | Q21-C / T / I / D |
| L22 | [Built-ins len, sum, min, max, abs, round and type](SC06-Type-Conversion-Object-Semantics-and-Builtins/22-builtins-len-sum-min-max-abs-round-and-type.md) | Q22-C / T / I / D |
| L23 | [None, sentinels and missing versus empty values](SC06-Type-Conversion-Object-Semantics-and-Builtins/23-none-sentinels-and-missing-vs-empty-values.md) | Q23-C / T / I / D |

## 2. Level 1 — Conceptual and technical foundations

### Q01-C — Python files, interpreter, REPL and indentation

Define interpreter, script, REPL, statement and indentation block. Explain why typing an expression in a REPL can show a value while running the same expression in a script may not. Describe how you would reproduce a script run from its directory.

### Q02-C — Comments, naming, keywords and syntax diagnostics

Distinguish keywords, identifiers, comments and string literals. Classify `batch_size`, `_count`, `2items`, `class` and `ModelName` as legal or illegal identifiers; discuss naming quality separately from legality. What should an intent-focused comment communicate?

### Q03-C — Variables, basic types and None

Explain binding, rebinding, object, type and value. Is a name permanently typed? Contrast `None`, `0`, `False` and `""` using a monitoring field whose unavailable state is explicit.

### Q04-C — Input, print and console formatting

What type does `input()` return, even if the person types digits? Explain `sep`, `end`, f-string format specifications and the difference between stored numerical value and rendered text. Why is a prompt not necessarily part of a result protocol?

### Q05-C — Integer, float, complex, bool and numeric representations

Compare int, float, complex and bool. Explain arbitrary-precision integers subject to memory, binary float approximation, real/imaginary components and why a Boolean may behave numerically but is not a valid count under a strict count contract. Give a suitable engineering example for each type.

### Q06-C — Operators and precedence

Explain precedence, associativity, floor division, remainder, exponentiation, comparisons and short-circuiting awareness. Explain why negative operands can expose a mistake in a truncation assumption. State the intended grouping before evaluating an expression.

### Q07-C — Floating-point precision, rounding and isclose

Explain binary floating-point approximation, display rounding versus raw computation, relative and absolute tolerance, and the near-zero limitation of relative tolerance alone. Why should tolerances be selected from the contract rather than enlarged after a failure?

### Q08-C — Decimal, fractions and choosing numeric types

Compare integer minor units, Decimal constructed from text, Fraction and float. Explain finite decimal precision contexts and why exact representation does not mean all arithmetic is unconditionally exact. When would a rational fraction be preferable to a formatted decimal?

### Q09-C — Strings, indexing, slicing and formatting

Explain sequence indexing (including negatives), slicing with an exclusive stop and optional step, immutability and f-string formatting. Contrast length in Unicode code points with display width or encoded byte length; use plain ASCII for the core exercise.

### Q10-C — String methods, split, join, strip and search

Explain which string operations return new text, how explicit-separator splitting differs from whitespace splitting, how strip arguments are interpreted, and when `find` versus membership is suitable. Explain why lowercasing an identifier may change business identity.

### Q11-C — Lists, mutation, copying and aliasing

Define ordered mutable sequence, duplicate, alias, index and slice. Compare assignment, slicing and `copy()` for a flat list; distinguish mutation from rebinding. Why might preserving repeated measurements matter?

### Q12-C — List methods, nested lists and shallow/deep copy

Compare append, extend, insert, remove, pop, count, index, sort and reverse by mutation and return value. Explain shallow copying and nested references, plus why independent matrix rows cannot be assumed from repetition.

### Q13-C — Tuples and unpacking

Explain fixed-position records, tuple construction with commas, singleton tuples, ordinary unpacking and why tuple immutability does not make referenced objects immutable. When is a named mapping clearer than a positional tuple?

### Q14-C — Tuple methods, starred unpacking and swap

Explain count, index, starred unpacking and simultaneous assignment. What type is the starred collection? Compare absent index search and too-few elements with a successful empty middle.

### Q15-C — Dictionaries and lookups

Define mapping, key, value, key uniqueness and hashability. Contrast indexing, membership and mutation. Explain why insertion order is not sorted key order, and why a present key whose value is None is not absent.

### Q16-C — Dictionary methods, iteration, get, update and missing keys

Compare indexing, get, setdefault and update; describe key/value/item views, overwrite policies and why changing the key set during traversal is unsafe. Explain the difference between counting occurrences and counting unique labels.

### Q17-C — Sets and unique values

Explain set creation, uniqueness, hashable members, membership and mutable set operations. Why does `{}` not construct an empty set? Why is set display order not a valid oracle? Distinguish unique identifiers from repeated observations.

### Q18-C — Set operations, frozenset and membership

Define union, intersection, directional difference, symmetric difference, proper subset, superset and disjointness. Contrast mutable set and frozenset; compare operator and named-method operand contracts. What is the difference between overlap and full coverage?

### Q19-C — Type conversion and truthiness

Explain explicit vs implicit conversions, successful conversion vs domain validation, falsy values and why truth testing differs from parsing Boolean text. Compare int truncation with floor division, and explain how collection conversions can lose order or multiplicity.

### Q20-C — Mutability and immutability

Define mutable object, immutable object, alias, rebinding, shallow immutability and ownership. Explain augmented assignment with a list versus an integer; give an example of a tuple with a mutable referent.

### Q21-C — Object identity, is, equality and hashability

Compare `is`, `==`, `id()` and `hash()`. State the equality/hash implication and why its converse fails. Explain why object identity is not persistent business identity, and distinguish language guarantees from CPython interning or cached-object observations.

### Q22-C — Built-ins len, sum, min, max, abs, round and type

Explain purpose, argument shape, result and limitations of all seven built-ins. Compare empty sum with empty extrema, abs with signed error, round with formatting and type with a domain predicate. Explain why mixed incomparable inputs and NaN need policy.

### Q23-C — None, sentinels and missing versus empty values

Contrast an absent dictionary key, None, empty string, empty collection, zero and False. Explain identity-based sentinel checks, default lookup and why private in-process sentinels should not be serialized as business values. When is None an appropriate explicit value?


## 3. Level 2 — Syntax, code reading, output prediction and state tracing

### Q01-T — Python files, interpreter, REPL and indentation

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
total = 6
if total > 2:
    print("inside", total)
print("outside")
3 + 4
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q02-T — Comments, naming, keywords and syntax diagnostics

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
# synthetic measurement
batch_size = 4
class = 2
print(batch_size)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q03-T — Variables, basic types and None

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
reading = 12
snapshot = reading
reading = "12"
print(snapshot, type(snapshot).__name__)
print(reading, type(reading).__name__)
reading = None
print(reading is None, snapshot)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q04-T — Input, print and console formatting

Supply the text line `08` followed by Enter (without quotation marks).

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
raw = input()
number = int(raw)
print(raw, number + 2, sep="|")
print(f"{number / 4:.2f}", end="!")
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q05-T — Integer, float, complex, bool and numeric representations

For the float comparison, assume the usual binary64 float (53-bit significand); record the actual platform if different.

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
x = 2**60 + 1
z = 3 + 4j
print(x - 2**60, float(x) == float(2**60))
print(z.real, z.imag, abs(z))
print(True + 2, type(True).__name__)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q06-T — Operators and precedence

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
print(2 + 3 * 4, (2 + 3) * 4)
print(-3**2, (-3)**2, 2**3**2)
print(-7 // 3, -7 % 3)
print(0 < 3 < 5, not False and False)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q07-T — Floating-point precision, rounding and isclose

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
from math import isclose
v = 0.1 + 0.2
print(v == 0.3, isclose(v, 0.3))
print(f"{v:.2f}")
print(isclose(1e-10, 0.0), isclose(1e-10, 0.0, abs_tol=1e-9))
print(round(2.5), round(3.5), round(2.675, 2))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q08-T — Decimal, fractions and choosing numeric types

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
from decimal import Decimal
from fractions import Fraction
print(Decimal("0.15") + Decimal("0.35"))
print(Decimal(0.1) == Decimal("0.1"))
print(Fraction(1, 3) + Fraction(1, 6))
print(Fraction("0.125"))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q09-T — Strings, indexing, slicing and formatting

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
label = "MODEL-07"
print(label[0], label[-1])
print(label[0:5], label[6:], label[::-1])
print(label[100:], len(label))
print(f"{7:03d}")
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q10-T — String methods, split, join, strip and search

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
text = "  red,,blue  "
parts = text.strip().split(",")
print(parts)
print("|".join(parts))
print("blue" in text, text.find("green"))
print("  a   b  ".split())
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q11-T — Lists, mutation, copying and aliasing

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
a = [3, 3, 8]
b = a
c = a[:]
b[0] = 5
b.append(9)
c[1] = 0
print(a, b, c)
print(a is b, a is c)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q12-T — List methods, nested lists and shallow/deep copy

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
from copy import deepcopy
rows = [[1], [2]]
a = rows.copy()
b = deepcopy(rows)
a[0].append(3)
result = b[1].append(4)
print(rows, a, b)
print(result, rows[0] is a[0])
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q13-T — Tuples and unpacking

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
a = (5)
b = (5,)
name, count = ("node", 2)
record = (name, [count])
record[1].append(3)
print(type(a).__name__, type(b).__name__)
print(name, count, record)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q14-T — Tuple methods, starred unpacking and swap

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
data = (2, 7, 2, 9)
first, *middle, last = data
print(first, middle, last, data.count(2), data.index(2))
first, last = last, first
print(first, last)
a, *rest, b = (4, 5)
print(a, rest, b)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q15-T — Dictionaries and lookups

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
record = {"name": "alpha", "quota": 0}
record["region"] = "east"
record["quota"] = 4
print("region" in record, 4 in record)
print(list(record))
del record["name"]
print(record)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q16-T — Dictionary methods, iteration, get, update and missing keys

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
d = {"a": 1, "b": 0}
keys = d.keys()
print(d.get("c", 9), "c" in d)
print(d.setdefault("c", 4))
d.update({"a": 7, "d": 2})
print(list(keys))
print(list(d.items()))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q17-T — Sets and unique values

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
seen = set([8, 2, 8, 5])
seen.add(2)
seen.discard(99)
seen.remove(5)
print(len(seen), sorted(seen), 8 in seen)
print(type({}).__name__, type(set()).__name__)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q18-T — Set operations, frozenset and membership

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
required = {"id", "size"}
present = {"id", "zone"}
print(sorted(required | present), sorted(required & present))
print(sorted(required - present), sorted(required ^ present))
print(required <= present, required.isdisjoint(present))
registry = {frozenset(["x", "y"]): "ready"}
print(registry[frozenset(["y", "x", "x"])])
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q19-T — Type conversion and truthiness

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
print(int("007"), int(-3.8), float("2.5"))
print(bool("False"), bool(""), bool([]), bool([0]))
print(list("aa"), len(set("aa")))
print(int("x"))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q20-T — Mutability and immutability

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
a = [1]
b = a
b += [2]
x = 1
y = x
y += 2
t = (a,)
t[0].append(3)
print(a, b, x, y, t)
b = b + [4]
print(a, b, t)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q21-T — Object identity, is, equality and hashability

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
a = [4]
b = [4]
c = a
print(a is b, a == b, a is c)
print(hash(1) == hash(True), len({1: "int", True: "bool"}))
print(None is None)
print(hash(("k", [1])))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q22-T — Built-ins len, sum, min, max, abs, round and type

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
values = [-2, 0, 4, 4]
print(len(values), sum(values), min(values), max(values))
print(abs(values[0]), round(4.5), type(values).__name__)
print(sum([]), min([], default=None))
print(max([1, "2"]))
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.

### Q23-T — None, sentinels and missing versus empty values

Predict the output or first failure before running. Explain the relevant mechanism and state changes.

```python
MISSING = object()
record = {"retry": 0, "note": None, "tags": []}
print(record.get("retry") or 3)
print(record.get("note") is None, record.get("zone") is None)
print(record.get("zone", MISSING) is MISSING)
print(record.get("note", MISSING) is MISSING)
print(bool(record["tags"]), "tags" in record)
```

Record a fresh variant: change one literal, operand, collection member or binding and predict how it affects the contract. For a failing fragment, also make a minimal correction in your scratch copy and verify that the intended behavior is achieved.


## 4. Level 3 — Independent coding and boundary reasoning

### Q01-I — Python files, interpreter, REPL and indentation

In a learner scratch directory, write `run_probe.py` that prints a version-independent label and the result of adding two named integers. Run it from a terminal, then enter the equivalent expression in a REPL. Save the actual command, output and Python version. Change one integer and predict the result before rerunning.

### Q02-I — Comments, naming, keywords and syntax diagnostics

Create a short script with meaningful names for quantity, unit cost in paise and total cost. Include one comment explaining the unit convention, not merely restating a line. Test zero quantity and a positive quantity. Rename a variable consistently and verify identical behavior.

### Q03-I — Variables, basic types and None

Represent a synthetic run identifier as text, retry count as an integer, an enabled flag as a Boolean and unavailable latency as None. Print each value and type. Update only the latency and show the other values remain unchanged. Include a zero-latency observation and explain why it is not the unavailable state.

### Q04-I — Input, print and console formatting

Read two supported unsigned integer text tokens from a user (0–100 inclusive); print their sum with a clear unit label and their arithmetic mean with two decimal places. Write expected raw and displayed values before tests. Test equal numbers, zero and an upper boundary. Unsupported blank/letters need only be documented at this stage.

### Q05-I — Integer, float, complex, bool and numeric representations

Create a fixed record for count 7, estimated latency 1.25, complex measurement 2-3j and flag False. Report values, types and complex magnitude. Test count 0 and a purely imaginary value. Explain what would be lost if everything were converted to float; do not implement arbitrary complex parsing.

### Q06-I — Operators and precedence

Given 29 items and container capacity 6, compute full containers and remainder using integer operations. Restrict capacity to a supplied positive integer; test 0 items, exact divisibility and a changed capacity. State the reconstruction invariant and verify it. On paper explain why a capacity of zero is outside the domain.

### Q07-I — Floating-point precision, rounding and isclose

Convert a bounded synthetic measurement from metres to centimetres and back using finite floats. Pick independently derived expected values, use rel_tol=1e-12 and abs_tol=1e-9 for this exercise, and display two decimals separately. Test 0, a fractional value and a small nonzero value; retain raw results.

### Q08-I — Decimal, fractions and choosing numeric types

Read or use three bounded nonnegative INR text tokens with at most two fractional digits; compute their exact sum using Decimal from strings OR integer paise. Render two decimal places, preserve duplicates and verify with an independently chosen exact representation. Test `0.05`, `0.15`, `0.05`, all-zero and a large valid amount. Keep decimal context unchanged.

### Q09-I — Strings, indexing, slicing and formatting

Given a fixed ASCII identifier with four-letter prefix, one hyphen and two digits, extract the prefix and suffix using slicing, render the suffix as a three-digit numeric display, and preserve the original identifier. Test `DATA-09`, `PIPE-00` and document the behavior of a short unsupported token. No arbitrary identifier validator required.

### Q10-I — String methods, split, join, strip and search

Normalize a fixed three-field synthetic CSV-like label string containing no quoted delimiters. Strip outside whitespace, split on commas and preserve blank fields; produce a pipe-delimited display. Use `east,,west`, ` a,b,c ` and `,,`. State why this is not a general CSV parser and why whitespace inside a field is not automatically removed.

### Q11-I — Lists, mutation, copying and aliasing

Start with a fixed list of three quantities including duplicates. Produce a separate candidate list with its first item replaced and one extra quantity appended; the original must remain unchanged. Verify value, order, duplicates and independence by changing the candidate again. Repeat with a single-item input and explain the empty-input contract.

### Q12-I — List methods, nested lists and shallow/deep copy

Create a fixed two-row synthetic matrix, make a candidate with independently owned rows and mutate one candidate row. Verify the other row and both original rows are unchanged. Include an empty row and a source whose rows are aliases. The candidate contract requires its own independent rows even when the source shares them; choose explicit reconstruction if needed.

### Q13-I — Tuples and unpacking

Use a three-field fixed tuple `(identifier, quantity, unit)` for two synthetic records and unpack each into clearly named variables. Preserve field order and types. Test quantity 0 and an independently changed unit. Observe a wrong-length unpack in isolation and explain which record shape the contract requires.

### Q14-I — Tuple methods, starred unpacking and swap

Represent a fixed sequence of checkpoints, extract endpoints and a list of middle values using starred unpacking; swap endpoint names for a reverse-view report without changing the original tuple. Test two endpoints with no middle and repeated middle values. State the minimum tuple length.

### Q15-I — Dictionaries and lookups

Create a small model metadata mapping using synthetic string keys; read an existing field, insert a new one, update a quantity to zero and remove one optional field. Record membership, value and key order after each operation. Test absent key access separately and state whether it is intentionally supported.

### Q16-I — Dictionary methods, iteration, get, update and missing keys

Process a fixed three-label sequence (unroll the steps or use the bounded loop preview from L16). Count occurrences in a mapping and preserve repeated labels. Test `red, blue, red`, three identical labels and a conceptual empty sequence. Separately merge two small configuration dictionaries under an explicit override-wins policy without changing the originals.

### Q17-I — Sets and unique values

Given exactly four synthetic event IDs including repeated IDs, report distinct IDs as a set, total event count and number of extra occurrences beyond the first. Verify all-identical and all-distinct cases; preserve the original sequence. Use sorted display only if the output contract explicitly requires it.

### Q18-I — Set operations, frozenset and membership

Given fixed required, optional and present field sets, report missing required keys, unexpected keys and overlap. Include a present key whose value is None in a companion mapping; distinguish key presence from value validity. Test exact coverage, empty present and extra-only fields. Build a capability-key example using frozenset and verify permutation invariance.

### Q19-I — Type conversion and truthiness

Design an exact text-to-Boolean policy: strip outside whitespace; accept only ASCII `true`/`false` case-insensitively; all other values unsupported. Demonstrate both supported outcomes in a minimal conditional preview or with a two-entry mapping after checking membership. Test blank and `0` as unsupported, and contrast with bool() in a separate probe.

### Q20-I — Mutability and immutability

Given a source list of two fixed measurement values, create a new adjusted list without changing the source or a second name bound to it. Use simple arithmetic on both positions; test negative and zero adjustments. Then design a nested record with a list-valued branch and show how to make its branch independent.

### Q21-I — Object identity, is, equality and hashability

Construct a fixed index of two synthetic requests whose business identity is `(tenant, request_id)`. Use immutable strings; demonstrate that separate equal records refer to the same logical key but are separate objects. Test same request ID in different tenants and a repeated key. Explain an explicit collision policy before adding a changed payload.

### Q22-I — Built-ins len, sum, min, max, abs, round and type

Summarize a fixed three-item list of bounded integer errors: count, total signed error, minimum, maximum, and mean absolute error. Preserve the original signs and repeated values; test all zeros and mixed signs. For an empty conceptual input, specify a count/total policy and an unavailable extrema/mean policy. Use exact arithmetic for integers and document any float mean tolerance.

### Q23-I — None, sentinels and missing versus empty values

Using small synthetic configuration dictionaries, distinguish omitted, explicit None, zero and empty text for one optional field. Policy: omitted retains prior value; None clears it; other supported supplied values replace it. Use a private sentinel or explicit membership; a minimal conditional preview or separate branch trace plus executable operations is sufficient. Verify all four states and input preservation.


## 5. Level 4 — Debugging, verification, code review and refactoring

### Q01-D — Python files, interpreter, REPL and indentation

A teammate pasted the REPL prompt `>>>` into a script and added four leading spaces to a top-level assignment. On paper, identify the two independent syntax problems, repair them in a scratch copy and verify the file runs. Compare the location of the reported error with its actual cause.

### Q02-D — Comments, naming, keywords and syntax diagnostics

Review `total-cost = 12` and `print("ready"` as two separate snippets. Predict the failure phase, inspect one diagnostic at a time, repair each and explain why the caret need not point to the original omission. Do not depend on exact exception message wording.

### Q03-D — Variables, basic types and None

A developer overwrites a numeric count with text from a UI and later adds 1. Diagnose the failure with `type()` and an isolated conversion probe; decide which conversion belongs at the input boundary. Do not silently convert arbitrary malformed text to zero.

### Q04-D — Input, print and console formatting

A script adds the results of two `input()` calls directly, so entering 12 and 3 displays 123. Reproduce with synthetic input, fix the representation at the boundary, and test a pair containing leading zeros. Explain why formatting the wrong total cannot fix the arithmetic.

### Q05-D — Integer, float, complex, bool and numeric representations

Review a count policy that treats True and False as valid quantities simply because they behave numerically. Propose an explicit type rule and provide a counterexample. Separately observe what happens when ordering two complex values; record the failure class, not a replacement order.

### Q06-D — Operators and precedence

A developer computes a discount as `price - price * percent / 100 + fee` but business policy says fee is added before discount. Use fixed integer or Decimal inputs, construct a counterexample and rewrite with explicit grouping. Preserve both policy interpretations in the trace.

### Q07-D — Floating-point precision, rounding and isclose

A report claims a computation is accurate because actual 1.2349 and expected 1.2301 both display as 1.23. Construct a raw-value tolerance check and explain what the display hides. Repeat with a pair near zero. Do not change tolerance to make an incorrect computation pass.

### Q08-D — Decimal, fractions and choosing numeric types

An amount parser creates Decimal from `float(raw)` and a second version parses `12.5` as 1205 paise. Investigate both separately. Explain the defect and design a counterexample, corrected expected result and regression cases without changing the monetary domain.

### Q09-D — Strings, indexing, slicing and formatting

A script tries `code[0] = "X"` and later indexes `""[0]`. Explain each distinct failure, design a non-mutating transformation for the first, and specify a valid-input precondition or a separate paper guard for the second.

### Q10-D — String methods, split, join, strip and search

A developer uses `if label.find("err")` as a paper branch rule. Compare a match at index zero, a later match and no match. Replace with an appropriate membership or index comparison and derive expected states before running. Explain why changing the test oracle to agree with the original condition is invalid.

### Q11-D — Lists, mutation, copying and aliasing

Review a correction step that binds `candidate = baseline` and then changes `candidate[0]`. Draw the object-reference diagram, show the unexpected source mutation and repair it for a flat list. Test by mutating both directions after construction.

### Q12-D — List methods, nested lists and shallow/deep copy

Diagnose `items = items.sort()` and `matrix = [[0, 0]] * 2` as separate defects. Record original state, method result and reference relationships. Correct each using simple operations and test duplicated data and mutation of only one row.

### Q13-D — Tuples and unpacking

A teammate attempts `name, count = ("a", 1, "items")` and later assigns to a tuple slot. Predict each failure independently, then repair the record contract or construct a replacement tuple without mutating the original.

### Q14-D — Tuple methods, starred unpacking and swap

A record may have only one item but a consumer uses `head, *middle, tail`. Construct a boundary case and explain its failure. Separately review a sequential `a = b; b = a` swap and use a fresh input to verify a corrected version.

### Q15-D — Dictionaries and lookups

Review a mapping keyed by a mutable list and a mistaken membership test for a value. Explain which operation fails and which may merely produce a misleading result; design an immutable key representation and a value-membership check appropriate to the contract.

### Q16-D — Dictionary methods, iteration, get, update and missing keys

A cleanup routine removes keys while iterating over a live keys view. Explain why the traversal is unsafe; design a snapshot-based plan (paper trace or small scratch execution). Also show why `get("new", 0)` alone does not create a counter entry. Keep a collision test for the merge.

### Q17-D — Sets and unique values

A billing routine converts expense amounts to a set before summing. Construct a duplicate counterexample and explain the data loss; keep set conversion only for distinct category names. In a separate scratch probe compare removing an absent member with discarding it.

### Q18-D — Set operations, frozenset and membership

Review a schema checker using `present - required` as the missing field set. Supply a counterexample with both missing and extra fields. Correct the direction and test empty and equal sets. Explain why a mathematical permission comparison alone does not implement production authorization.

### Q19-D — Type conversion and truthiness

Review a configuration loader using `bool(raw)` for an enable flag and `int(float(raw))` for a required integer token. Construct counterexamples showing both erroneous policies. Propose type-appropriate contracts, distinguishing rejection from silently returning defaults.

### Q20-D — Mutability and immutability

A reviewer assumes a tuple of lists is a deeply immutable snapshot and `deepcopy` always removes all internal aliasing. Construct separate counterexamples using a tuple containing a list and a repeated shared list. Explain which ownership requirement requires targeted reconstruction instead.

### Q21-D — Object identity, is, equality and hashability

Review a deduplication routine using `is` on user-entered strings and a stored hash as a permanent ID. Explain both incorrect contracts and propose value/composite-key alternatives. Test an equal dynamically produced string without depending on its identity or printing exact hash values.

### Q22-D — Built-ins len, sum, min, max, abs, round and type

A summary reports an empty window minimum of 0 and treats rounding a raw error as evidence of accuracy. Explain how both can mislead. Create separate fixtures for true zero versus empty, ties at integer midpoints, and incompatible types; propose explicit comparison and display policies.

### Q23-D — None, sentinels and missing versus empty values

A measurement summary uses `value or default` and counts missing observations as numeric zero. Construct a counterexample containing legitimate zero and missing data. State the numerator/denominator policy and compare an absent key with an explicit None. Do not infer that missing observations are zero.

## 6. Level 5 — Integrated engineering practice (advanced within Module 02)

These eight problems use new synthetic data and combine skills from several lessons. They are practice, not the final unseen challenge. Work independently: derive your own oracle and tests before writing code; no solution is supplied. Unless otherwise stated, only the given fixed-shape supported inputs are required. Document unsupported cases separately. You may use a sequential script or isolated expressions and state traces; no arbitrary-length loops or reusable function architecture is required. Each problem must include a changed assumption, a code-review check, and a short defense of the chosen representation.

### X01 — Exact monetary receipt with duplicate preservation

**Mapping:** L03, L04, L05, L06, L08, L09, L11, L15, L17, L19, L22, L23.

A synthetic service receipt contains three expense tokens `"12.50"`, `"12.50"`, `"0.05"`, categories `("compute", "compute", "storage")`, and optional note `None`. Each amount follows the calculator brief's bounded nonnegative INR grammar. Produce a record containing original tokens in order, exact total, number of expense entries, distinct categories and an explicit note state. Display the monetary total with two decimals and INR label. A missing note key must remain distinguishable from a present null or blank note. Do not deduplicate amounts. Derive expectations for the supplied data, all-zero expenses, three distinct categories and a repeated value. Changed assumption: allow a blank note as meaningful text rather than as absent. Review any conversion through float and any unintended input mutation. Explain how a wrong prediction about duplicates would alter the total.

### X02 — Independent temperature calculation investigation

**Mapping:** L04, L05, L06, L07, L08, L09, L19, L22.

Use the established calculator formulas, units, supported ranges and raw tolerances from the project brief. This is a separate scratch practice, not the project's required variation. Use two independent temperature observations `-12.5` Celsius and `77.5` Fahrenheit. Compute both conversions without rounding intermediates; format displays to two decimal places. Independently derive expected raw values by rational or high-precision decimal reasoning. Add tests at Celsius zero, the equal-temperature crossing, a fractional case near zero and a lower supported boundary. Construct a counterexample to floor division or missing parentheses. Change the Celsius observation by 5 degrees and predict the output delta. Explain the difference between a temperature interval and an absolute temperature; do not treat the two independent inputs as a round trip unless you deliberately feed one result into the inverse formula.

### X03 — Text record and fixed-shape unpacking

**Mapping:** L02, L03, L09, L10, L11, L13, L14, L19.

Given `"  EDGE-02,,ready  "`, parse exactly three comma-separated fields using the same simple unquoted delimiter contract as Q10-I. Remove only outer whitespace; preserve the empty middle field and original raw text. Represent the parsed record as a tuple, unpack it into meaningful names, create a separate list for a changed status and produce a pipe-delimited display. Do not invent default content for the empty field. Test `"CORE-00,west,down"`, `",,"` and unsupported wrong-field-count input. Change the delimiter to semicolon in a new valid sample, documenting the revised contract. Explain why blindly normalizing the identifier or dropping empty fields is a defect.

### X04 — Configuration snapshot ownership audit

**Mapping:** L11, L12, L13, L15, L16, L20, L21, L23.

Use a synthetic baseline mapping with `"model": "tiny"`, `"retry": 0`, `"labels": ["blue"]`, `"note": None`; bind a second name to the baseline. Build a candidate with retry set to 2 and an extra label `"green"`. The original and its alias must retain their old values; candidate labels must be independent. A note omitted from a separately supplied patch leaves the old note unchanged; a present None clears it. Repeat the note omission/clear test with a non-null prior note so the two outcomes are observable. Test empty labels, zero retry and two branches that originally reference one shared list; for the last case explicitly require independent output branches. Draw object graphs before and after construction. Change one ownership requirement and justify a different copy strategy. Review any use of `is` as value comparison and any shallow-copy assumption.

### X05 — Dataset field and capability membership

**Mapping:** L15, L16, L17, L18, L21, L23.

Required keys are `{"id", "score"}`, optional keys `{"note"}`, and the input record is `{"id": "r3", "note": None, "extra": 1}`. Report missing required keys, unexpected keys, overlap with required keys and whether all required keys are present. Report note presence separately from value state. Use an unordered capability registry keyed by frozenset for a fixed example with capabilities `"read"` and `"summarize"`; test reversed order and repeated capabilities. Test empty and exact-match field sets. Change the policy so `"extra"` becomes an optional field and derive the changed results. Explain why the presence report is not full schema validation or authorization.

### X06 — Type-sensitive request identifiers

**Mapping:** L03, L05, L13, L15, L17, L19, L21, L22.

A toy indexing contract supports exactly int, bool and str IDs, and requires these domains to remain distinct. The supplied IDs are `1`, `True`, `"1"`, `1` with payloads `"first"`, `"enabled"`, `"text"`, `"repeat"`. Define an immutable representation that incorporates the ID domain. Keep the first payload when a key repeats and separately report conflicting payloads. A fixed four-step trace and executable dictionary operations are sufficient; general streaming processing is not required. Compare distinct counts under raw-key and type-sensitive policies; test zero, False and `"0"`. Change the collision policy to last-wins on a scratch copy and predict the different result. Explain why `id()` or a hash alone is not a business identifier.

### X07 — Missing-aware measurement summary

**Mapping:** L05, L07, L11, L15, L16, L19, L20, L22, L23.

Three synthetic records are `{"reading": 0.0}`, `{}`, `{"reading": None}`. Count total records, absent keys, explicit nulls and valid observations separately. The valid domain is finite floats in [-100, 100]; integers and bool are outside this particular exercise's domain. A valid zero contributes to the mean; if there are no valid readings, mean is unavailable (None). For an optional negative probe, use `{"reading": "0"}` and document its invalid classification; add an invalid count when using that probe so the categories still reconcile. No robust parser required. Report valid count and raw mean, and display the mean only when available. Test a window with no valid readings and one with mixed negative and positive valid values; use abs_tol=1e-9 and rel_tol=1e-12 for float comparisons. Reconcile counts; changed assumption: explicit null means a separate unavailable category with its own reporting label. Explain why missingness masks for ML must follow a domain contract rather than truthiness.

### X08 — Code review and fault investigation portfolio

**Mapping:** L01–L23 (cross-module synthesis; select relevant lessons per defect).

Review your own solutions to X01 and X04 plus one other integrated exercise. Pick three independent defects: one numeric representation or precedence issue, one aliasing/ownership issue, and one missing-value or duplicate issue. Work only on copies. Write a failing counterexample, expected outcome and first-divergence trace for each before injecting or investigating a defect; document which evidence detects it. Restore correct code and run the unchanged original tests plus one new regression case per defect. Choose a fourth defect from a concept/trace question (e.g. a wrong prediction, missing key, incompatible type or syntax error) and explain the failure phase. If the original prediction was wrong, preserve it and justify the corrected oracle independently. Provide a short review explaining naming, data representation, unit conventions, scope, reproducibility, resource bounds and how you verified any permitted AI suggestion after your independent attempt. Do not execute unsafe examples, alter test expectations to match bugs, or claim review results you did not obtain.

## 7. Practice evidence and self-review

Copy this minimal ledger into your learner workspace; use the applicable approved shared templates when available. Do not add these temporary files to the original curriculum tree. A completed ledger is preparation, not formal signoff.

| Field | Your record |
|---|---|
| Question ID / owning L record(s) / attempt date | |
| Input, valid domain, intended behavior, units and output type | |
| Prediction, expected error or independent oracle (before execution) | |
| State/type/reference trace or reason a trace is not applicable | |
| Actual script path, command, interpreter version, OS | |
| Observed output / exception / unsupported behavior | |
| Normal case, boundary/negative case and changed assumption | |
| Discrepancy, earliest incorrect state, correction and regression results | |
| Trade-off, limitation and independent explanation | |
| Help/AI use after independent attempt and how checked | |
| Status: NOT ATTEMPTED / NEEDS REVIEW / REMEDIATE / EVIDENCED | |

For every test, record the case ID, input, expected result before running, actual result, status and evidence location. If a case is not executable under your contract or environment, explicitly mark it unsupported or blocked with the reason. Do not imply that unsupported input was rejected merely because it is out of scope. In code-review tasks, capture both the defect and the corrected behavior; in output predictions, capture the original wrong prediction if any.

### Review and targeted revision

Use the owning L record to identify a gap. If a concept answer lacks a mechanism or counterexample, return to the lesson; if a trace is wrong, locate the first divergent state; if an implementation fails, preserve the test oracle and fix the responsible operation. Rerun unchanged affected tests and a fresh variant. A genuine correct answer without independent explanation, ownership proof or critical boundary evidence may remain incomplete. Do not score the practice bank as a separate 100-point assessment; the [completion gate](completion-gate.md) owns the proposed rubric, mandatory conditions and formal progression rules. The fresh exit challenge remains separate; the evaluator supplies new inputs/requirements. Ask for review only after attempting the questions, and do not request the next module merely because every question was read.
