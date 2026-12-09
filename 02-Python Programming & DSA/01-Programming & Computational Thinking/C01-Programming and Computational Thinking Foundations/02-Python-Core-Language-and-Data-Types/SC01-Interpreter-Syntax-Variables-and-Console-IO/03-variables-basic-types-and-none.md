# 03 — Variables, Basic Types and None

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC01-Interpreter-Syntax-Variables-and-Console-IO/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Learning objectives and prerequisites

Programs need to represent information: a quantity, a temperature, an experiment name, a success flag or a measurement that has not arrived. Python gives us objects to represent data and names to refer to those objects. Choosing the right representation is a correctness decision, not just a syntax decision.

After this lesson, you should be able to:

- Distinguish a name, object, value, type, literal, expression and assignment statement.
- Explain assignment and reassignment using a name-to-object diagram, rather than a fixed memory-box model.
- Trace evaluation of the right-hand side before rebinding a simple name.
- Explain dynamic typing without confusing it with arbitrary automatic conversion.
- Recognize common built-in scalar and collection types and inspect a value using `type()`.
- Distinguish a numeric value from its textual representation.
- Explain the meaning and singleton nature of `None`, and distinguish it from zero, false, empty text and an unbound name.
- Identify basic name and type errors and test a corrected program independently.

Recall Module 01 input–process–output (IPO), expressions, state tracing and expected results. From [File 01](01-python-files-interpreter-repl-and-indentation.md), recall how to run a script; from [File 02](02-comments-naming-keywords-and-reading-syntax-errors.md), recall identifiers, keywords, descriptive names and diagnostic reading.

**Readiness check:** Can you predict `2 + 3`, explain why `class = 3` is invalid and run a `.py` file? If not, revisit the corresponding earlier topic. No functions of your own, loops, classes or external libraries are required here.

### 1.1 Safe practice setup

Use a disposable local directory with synthetic data only. Python 3.12 is the instructional reference; the examples use ordinary Python 3 features. Record your actual interpreter version. In your terminal (not the Python REPL), run:

```text
python --version
python example.py
```

Use your verified `python3` or `py` launcher if appropriate. Save each numbered code block in its own file (for example, `e01.py`) and run that file separately. The outputs below are expected results, not records of your execution. Intentionally failing examples are labelled; do not combine them with successful scripts. No network, credentials, installation or privileged commands are needed.

**Method:** Predict on paper → draw bindings → run → compare value and type → diagnose differences → vary the example without copying a solution.

## 2. Mental model: names are not typed boxes

| Concept | Meaning | Example |
|---|---|---|
| Name (identifier) | A label used to refer to an object | `quantity` |
| Object | Python's representation of data, with identity, type and value | An integer object representing 7 |
| Value | The information represented by an object | Seven |
| Type | The object's classification, governing supported operations | `int` |
| Literal | Source notation for a value | `7`, `"7"`, `True` |
| Expression | Code evaluated to produce an object | `3 + 4` |
| Binding | An association between a name and an object | `quantity` refers to 7 |
| Assignment | A statement that can establish or change bindings | `quantity = 7` |
| Reassignment | Binding a name that already has a binding | `quantity = 9` |
| Namespace | A mapping of names to objects, introduced here conceptually | Names in a module |

In Python, an ordinary variable is a name associated with an object. It is not a permanently typed slot into which the bytes of every later value must fit. Hardware still uses memory; the Python runtime manages how objects and references are represented there. The diagram below is a model of language semantics, not a physical RAM map.

### E01 — Establish a binding

```python
quantity = 7
print(quantity)
print(type(quantity))
```

Expected output:

```text
7
<class 'int'>
```

```text
Namespace                 Object
+----------+              +--------------+
| quantity |------------->| type: int    |
+----------+              | value: 7     |
                          +--------------+
```

`quantity` is an identifier; `7` is an integer literal; `=` performs assignment. `print` displays information, and `type(quantity)` inspects the type of the object currently referred to by the name. Neither call changes that binding.

### 2.1 What happens internally?

For this simple script-level assignment, the interpreter recognizes the statement, evaluates the right-hand expression and associates the target name with the resulting object. Reading a name later resolves its current binding. In CPython, compiled instructions and runtime structures implement those operations; the precise bytecode, object layout and reference-management mechanism are implementation details.

```text
Source: quantity = 3 + 4
             |
             v
       Evaluate 3 + 4
             |
             v
       Obtain int object (value 7)
             |
             v
       Bind name quantity to that object
             |
             v
       Later expression quantity retrieves its object
```

Do not assume each literal evaluation allocates a new object or that an object's lifetime equals the lifetime of one variable. Objects may be shared or reused; an unreachable object may be collected. Exact allocation and reclamation timing are not portable assumptions. Later lessons cover mutability, identity and runtime memory behavior.

### E02 — Expressions supply the value

```python
unit_price = 12
quantity = 3
total = unit_price * quantity
print(total)
print(type(total))
```

Expected: `36`, then `<class 'int'>` on separate lines. First evaluate the multiplication; then bind `total`. Trace the program after every assignment. All prices here are synthetic whole units, not a design for financial settlement.

## 3. Assignment and reassignment

### E03 — Update an existing name

```python
count = 4
print(count)
count = count + 1
print(count)
```

Expected: `4`, then `5`.

| Step | Right-hand result | Binding after the statement |
|---|---:|---|
| `count = 4` | 4 | count → int 4 |
| `count = count + 1` | 5 | count → int 5 |

The second statement reads the old binding before replacing it. This is not a mathematical equation saying four equals five. Assignment changes the program's state; `==` asks a comparison question.

### E04 — Assignment versus comparison

```python
count = 4
print(count == 4)
print(count == 5)
print(count)
```

Expected: `True`, `False`, `4`. Neither comparison changes `count`.

### E05 — Two names can refer to one object

```python
original = 7
saved = original
original = 9
print(original)
print(saved)
```

Expected: `9`, then `7`.

```text
Before rebinding:
original ----+
             +----> int(7)
saved -------+

After rebinding:
original ---------> int(9)
saved ------------> int(7)
```

`saved = original` evaluates the name and binds `saved` to that object; it does not create a live connection between the names or automatically copy the object. Rebinding `original` leaves `saved` alone. This example uses immutable integers. Changing a shared mutable object is a different operation and is studied in Files 11 and 20.

### E06 — An expression is not a spreadsheet formula

```python
quantity = 3
price = 10
total = quantity * price
quantity = 5
print(total)
total = quantity * price
print(total)
```

Expected: `30`, then `50`. Assignment stores a binding to an evaluated result, not a formula that recalculates automatically when another name changes.

### E07 — Assignment order matters

```python
print(sample_count)
sample_count = 3
```

**Intentional runtime failure:** `NameError` in a fresh script. The name has not been bound when the first statement runs. A later line does not retroactively initialize it. Repair by assigning before reading, not by inventing an unrelated default.

## 4. Dynamic typing and type inspection

Python does not require a fixed type declaration for ordinary names. Objects have types, and a name can be rebound to an object of another type. Dynamic typing does not mean values have no types or that every operation between different types succeeds.

### E08 — Rebinding across types

```python
reading = 7
print(type(reading))
reading = "7"
print(type(reading))
reading = None
print(type(reading))
```

Expected output:

```text
<class 'int'>
<class 'str'>
<class 'NoneType'>
```

The name is unchanged; the referenced objects differ. The integer object has not turned into a string. At the language level, no static declaration is required; in engineering practice, keep a name's semantic role stable. Rebinding `reading` across types demonstrates what is legal, not necessarily what a production data contract should permit. Type hints and static analysis belong to later modules; runtime types and validation still matter even when hints exist.

### E09 — Inspect literal values directly

```python
print(type(7))
print(type('7'))
print(type(None))
```

Expected: the same three type displays as E08. `type()` with one argument returns the object's type object, not a text label. Printing that result produces the shown representation. Do not use `type` as a variable name. Subclass-aware checks are deferred.

### 4.1 Common scalar types

| Type | Representative literal | Suitable meaning |
|---|---|---|
| `int` | `7` | Counts and other whole numbers |
| `float` | `7.5` | Approximate real-valued measurements |
| `complex` | `2 + 3j` | Complex-valued scientific calculations |
| `bool` | `True`, `False` | Logical flags |
| `str` | `"7"`, `"ready"` | Text, labels and identifiers |
| `NoneType` | `None` | Explicit absence of a value when the contract permits it |

The term scalar is used here as a teaching classification, not a Python runtime superclass. Integers and floating-point numbers are different types; floats have representation and precision limitations. `bool` is a distinct type and a subclass of `int`, so numeric checks must not accidentally accept flags when a count is required. File 05 studies these numeric relationships in depth.

### E10 — Inspect common scalar types

```python
print(type(7))
print(type(7.5))
print(type(2 + 3j))
print(type(True))
print(type("ready"))
print(type(None))
```

Expected: `int`, `float`, `complex`, `bool`, `str`, `NoneType` in the `<class '…'>` display form, one per line.

### 4.2 Preview: collections and binary data

| Type | Example | Use case |
|---|---|---|
| `list` | `[7, 8]` | Ordered, editable collection |
| `tuple` | `(7, 8)` | Ordered collection with fixed element references |
| `dict` | `{"count": 7}` | Key-to-value association |
| `set` | `{7, 8}` | Distinct elements, no guaranteed iteration order |
| `bytes` | `b"OK"` | Binary data, not general Unicode text |

A collection is still an object with a type. This is a recognition preview only: collection operations, memory effects and copying are owned by subsequent lessons. Binary encoding and I/O are covered later.

### E11 — Inspect container and binary types

```python
print(type([7, 8]))
print(type((7, 8)))
print(type({"count": 7}))
print(type({7, 8}))
print(type(b"OK"))
print(type({}))
print(type(set()))
```

Expected type names: `list`, `tuple`, `dict`, `set`, `bytes`, `dict`, `set` in that order. Notice that `{}` means an empty dictionary, not an empty set.

## 5. Value versus representation

A type describes the kind of object. Its display is a representation of that object. Different objects can produce identical-looking text when printed.

### E12 — Same display, different semantics

```python
count = 7
count_text = "7"
print(count)
print(count_text)
print(type(count))
print(type(count_text))
print(repr(count))
print(repr(count_text))
print(count == count_text)
```

Expected output:

```text
7
7
<class 'int'>
<class 'str'>
7
'7'
False
```

`repr()` returns a string intended to represent an object for inspection. For these simple strings it shows quotes; not every object's representation is a reconstructible Python expression. `print()` normally uses a more human-oriented string representation. Neither changes the original type. File 04 covers console presentation; for now use these functions to inspect data.

### E13 — Operations depend on types

```python
print(7 + 2)
print("7" + "2")
```

Expected: `9`, then `72`. The first operation adds integers; the second joins text. This explains why a program can be syntactically valid but calculate the wrong result if data is represented incorrectly.

### E14 — Mixed text and numeric operands

```python
print(7 + "2")
```

**Intentional runtime failure:** `TypeError`. Python does not silently interpret arbitrary text as a number for this operation. Identify the intended domain before fixing it: arithmetic and text joining require different representations. Explicit conversion is introduced in File 04 and developed in File 19.

### E15 — Wrong type, no exception

```python
first_count = "4"
second_count = "5"
combined = first_count + second_count
print(combined)
print(type(combined))
```

Expected: `45`, then `<class 'str'>`. If the requirement was to compute a count of nine, this is a logical defect. A successful exit alone is not evidence of correctness. For fixed numeric data, correcting the literal types is appropriate; for external data, conversion and validation need a defined contract.

## 6. None: explicit absence, not an unbound name

`None` is a special object, the sole instance of `NoneType`. The keyword cannot be assigned to. A name can refer to `None`, indicating that a value is absent according to a program's data contract. The runtime does not know whether that absence means not collected, unknown, not applicable or intentionally cleared; those meanings must be defined by the application.

### E16 — Missing versus present

```python
measurement = None
print(measurement)
print(type(measurement))
print(measurement is None)
measurement = 0
print(measurement)
print(type(measurement))
print(measurement is None)
```

Expected output:

```text
None
<class 'NoneType'>
True
0
<class 'int'>
False
```

`is None` checks whether the object is the singleton `None`. This is the usual idiom for an explicit absence check. Full identity, equality and conditional logic are covered later. Here, the zero reading is valid, not missing.

### 6.1 Distinguishing data states

| Expression | Type | Example domain interpretation |
|---|---|---|
| `None` | `NoneType` | Sensor measurement not received |
| `0` | `int` | Sensor measured zero |
| `False` | `bool` | Device explicitly reported not ready |
| `""` | `str` | A text field exists but is empty |
| `"None"` | `str` | Four textual characters, not the singleton |
| Unbound name | No object resolved | Programming error when read in this fresh script |

The first five values may be legitimate under different contracts. An empty string is not automatically missing. `None`, zero, false and empty text all behave as false in a truth test, but they are not interchangeable. File 19 teaches truth-value testing; File 23 teaches sentinel design and missing-versus-empty handling in depth.

### E17 — Identical display can hide missing data errors

```python
print(None)
print("None")
print(repr(None))
print(repr("None"))
print(None is None)
print("None" == None)
```

Expected: `None`, `None`, `None`, `'None'`, `True`, `False` on separate lines. The equality comparison here contrasts these particular built-in values; use `is None` for absence checks.

### E18 — Explicit absence is not arithmetic zero

```python
measurement = None
print(measurement + 1)
```

**Intentional runtime failure:** `TypeError`. Do not repair this by universally replacing missing data with zero. The business requirement must determine whether to wait, reject, impute or otherwise handle absence. These policy choices are previewed here, not implemented.

### E19 — False, zero and empty are not None

```python
reading = 0
ready = False
label = ""
print(reading is None)
print(ready is None)
print(label is None)
print(type(ready))
```

Expected: `False`, `False`, `False`, `<class 'bool'>`. The variables avoid literal identity-comparison warnings and demonstrate the intended distinction.

### E20 — None is not an assignable name

```python
None = 7
```

**Intentional syntax failure:** `SyntaxError`. Use a valid identifier on the left side instead. Binding a name to `None` is legal; rebinding the keyword itself is not.

## 7. Guided engineering exercise — Sensor snapshot

**Difficulty:** Beginner. **Purpose:** Combine name binding, value inspection, a missing-data contract and state tracing. **Prerequisites:** E01–E20 and Module 01 IPO. **Input:** fixed synthetic values in source code, not console input. **Output:** a report of measurement values, types and absence checks before and after a simulated update.

**Contract:** `sample_id` is a text identifier, even if it contains only digits. `reading_celsius` is either an integer in the supplied scenarios or `None` for not received. `ready` is an explicit Boolean flag; in this toy scenario it records receipt of the reading. There is no range validation or sensor integration. No real identifiers are used.

Pseudocode:

```text
SET sample ID to text "007"
SET current reading to None
SET ready flag to False
DISPLAY ID, current reading, type, missing check, ready flag
SET current reading to integer 0
SET ready flag to True
DISPLAY reading, type, missing check, ready flag
```

Before running, trace each binding and write the expected output. The leading zeroes in `sample_id` belong to the textual identifier and must be preserved.

### E21 — Guided implementation

```python
sample_id = "007"
reading_celsius = None
ready = False
print(sample_id)
print(reading_celsius)
print(type(reading_celsius))
print(reading_celsius is None)
print(ready)

reading_celsius = 0
ready = True
print(reading_celsius)
print(type(reading_celsius))
print(reading_celsius is None)
print(ready)
```

Expected output:

```text
007
None
<class 'NoneType'>
True
False
0
<class 'int'>
False
True
```

| Checkpoint | sample_id | reading_celsius | ready | Missing? |
|---|---|---|---|---|
| Initial | text `"007"` | `None` | `False` | True |
| Updated | text `"007"` | integer `0` | `True` | False |

Guided variation: use a reading of `-2`, then a reading of `12`. Predict the output before running. In each case, the updated type is `int` and the missing check is false. The flag is manually assigned for the scenario; this does not implement synchronization or an automatic invariant check. Later control-flow lessons will derive state from validated data rather than updating related flags manually.

**Failure drill:** In a separate scratch script, try to add one to the initial absent reading and record the exception class. Restore the safe code. Explain why zero substitution would alter the data contract. Do not suppress errors or adjust expected results merely to make a test pass.

**Evidence:** prediction table, saved script, interpreter version, actual output, at least one failure record and a corrected explanation. Acceptance: ID preserved, initial absence recognized, zero and both variations remain valid readings, and no unplanned exception in normal scenarios.

## 8. Independent coding exercises (no AI during first attempt)

No complete independent solution is supplied. For each task create a separate scratch script. Use only names, literals, simple assignments, `+`, `*`, comparisons and inspection calls introduced here or earlier. Write predictions first. Run cases independently, record exit status and output, and preserve a failed attempt before correcting it. Use hand calculations as the oracle, not the program under test.

### Exercise A — Order-count binding trace

**Level:** Beginner. **Goal:** distinguish snapshot from recalculation. Start with a synthetic warehouse count of 6, retain the original count under another name, add 4 to the current count, then print current count, original count and current type. Repeat with the boundary case of zero initial count and zero increment.

| Initial | Increment | Current | Original | Current type |
|---:|---:|---:|---:|---|
| 6 | 4 | 10 | 6 | int |
| 0 | 0 | 0 | 0 | int |
| 2 | 3 | 5 | 2 | int |

Hint 1: decide which name changes. Hint 2: evaluate the right side using the previous binding. Hint 3: draw both arrows before and after reassignment. Do not use a list or loop. As a separate negative exercise, read a new unbound name before any assignment and explain the diagnostic. Acceptance: the three cases match the table and the negative case produces `NameError`; justify why rebinding does not change the retained count.

### Exercise B — Correct data representations

**Level:** Beginner–intermediate. **Goal:** repair a logical bug. A synthetic job counter contains two numeric quantities, but a colleague used text literals. Inspect the following deliberately faulty script as text (it runs, but produces the wrong business result):

```python
first_batch = "12"
second_batch = "3"
combined = first_batch + second_batch
print(combined)
print(type(combined))
```

Requirements: preserve the purpose of each name; correct only the representation of fixed numeric data; print the combined count and its type. Do not introduce input conversion yet. Cases: `(12, 3)` → `15`; `(0, 0)` → `0`; `(1, 9)` → `10`, all `int`. An intentionally mixed integer/text operand must produce `TypeError`; test it separately. Hints: compare the original display to the expected arithmetic; inspect both operand types; distinguish a number from a numeric-looking string. Acceptance: all normal/boundary cases and the failure case meet the contract, with an explanation of why the original result was not evidence of arithmetic success.

### Exercise C — Model missing, zero and empty

**Level:** Beginner–intermediate. **Goal:** model a small ML experiment's metadata without conflating absence and valid data. The synthetic `run_id` must be the text `"0042"`; `sample_count` is absent initially, and later takes the integer `0` or `8`; `note` may be empty text. Print the identifier once, the count value/type/absence flag before and after assignment, and `repr(note)` plus whether it is `None`. Define the expected results first.

| Scenario | Initial count | Final count | Final missing? | Note | Note missing? |
|---|---|---:|---|---|---|
| Confirmed zero samples | None | 0 | False | empty string | False |
| Eight samples | None | 8 | False | `"ok"` | False |

For both, initial missing is `True`, initial type is `NoneType`, final type is `int`, identifier remains `0042`. For an invalid-input drill, substitute the text `"0"` for the final count. It is not `None`, but its type is `str`, violating the contract. No automatic rejection is required yet; diagnose using `type()` and explain why absence checking alone is insufficient. Hints: keep text ID separate from the numeric measurement; use the singleton check; use `repr` for the note. Acceptance: both normal cases satisfy the contract and the invalid case is correctly detected by inspection. No data is transmitted, persisted to a service or taken from actual experiments.

### 8.1 Resource and evidence requirements

These scripts execute a bounded sequence of operations on small fixed values. No loop or large allocation is required. Do not generalize their fixed workload into a universal constant-time bound for Python arithmetic or string operations: operand size matters. Keep files small and avoid stress-testing memory. Remove only your own scratch files when no longer needed; retain evidence locally without secrets.

For each exercise submit:

| Evidence field | Record |
|---|---|
| Environment | Actual Python version, launcher and OS |
| Requirement | Intended type and value for each name |
| Prediction | Trace and independently derived expected output |
| Execution | Script name, output, diagnostic class if applicable, exit status |
| Correction | Minimal change and reason, if needed |
| Independent variation | New case and comparison against prediction |

Use AI only after completing your first independent attempt; if you receive a suggestion, check it manually, execute positive and negative cases, and explain every change without assistance. Do not alter or remove tests to hide a mismatch.

## 9. Debugging decision guide

| Symptom | Likely cause in this lesson | First check |
|---|---|---|
| `NameError` | Name not bound at the point of use, or misspelling | Inspect earlier assignments and exact spelling |
| `SyntaxError` | Invalid assignment target or grammar | Inspect the indicated source and nearby lines |
| `TypeError` | Unsupported operation for the actual objects | Inspect each operand's type and intended meaning |
| `45` instead of `9` | Text concatenation instead of numeric addition | Check literal spelling and types |
| Old total after count changes | Earlier expression result not recomputed | Trace assignment order |
| Valid zero treated as absent | Missing-data contract confused with truthiness | Check explicitly for `None` and inspect the expected domain |
| Printed `None` but expected text | Display alone is ambiguous | Compare `type` and `repr` |

Debug systematically: reproduce in a fresh process, read the final exception class if present, inspect the smallest relevant set of names, compare actual types with requirements, make one justified correction and rerun all cases. If a type is wrong, do not indiscriminately force it to another type; decide what the source and contract require first.

## 10. Where engineers apply these concepts

| Domain | Example | Why the representation matters |
|---|---|---|
| Software engineering | Order ID `"0007"` and quantity `7` | IDs preserve formatting; quantities support arithmetic |
| Data engineering | Missing observation versus zero sales | Replacing missing values with zero can distort aggregates |
| DevOps/SRE | Unknown metric versus confirmed zero errors | An unavailable reading is not proof of system health |
| ML engineering | Absent label versus class label `0` | A missing annotation is not a legitimate class unless explicitly defined |
| AI engineering | No response yet versus empty text response | Transport state and returned content require distinct handling |

These are conceptual examples, not complete schemas or production implementations. Databases, arrays, tensors and external data formats may have their own missing-value representations. Do not assume every system uses Python `None`. The skill developed here is to define a data contract before choosing a representation.

## 11. Review questions and mastery gate

Answer without executing first, then verify where relevant:

1. Why is a Python name not accurately described as a fixed typed memory box?
2. What does `total = quantity * price` evaluate before changing the binding?
3. Explain why `a = 7; b = a; a = 9` leaves `b` referring to seven.
4. Does rebinding a name from integer to string change the original integer object's type?
5. What are the results and types of `7 + 2` and `"7" + "2"`?
6. What does one-argument `type()` return? Why can `print(7)` and `print("7")` look the same?
7. What makes `None` a singleton? Why is the name `None` not a legal assignment target?
8. Distinguish `None`, `0`, `False`, `""`, `"None"` and a fresh unbound name.
9. What fails when adding one to `None`, and why is replacing it with zero not automatically correct?
10. Why can a correct exit status still accompany a wrong result?

**Self-check criteria (proposed lesson-level rubric, not an official stage score):**

| Competency | Required evidence |
|---|---|
| Explain | Correct answers to at least 8/10 questions, including 1, 3, 4, 7 and 8 |
| Trace | Independently draw correct bindings for E05 and Exercise A |
| Implement | Complete all three independent exercises without copying solutions |
| Verify | All specified normal and boundary cases match; negative cases are recognized |
| Debug | Explain and correct one type or name defect without AI |
| Defend | Explain why missing, zero and empty values must be distinguished |

All practical competencies and mandatory questions must be satisfied before treating this lesson as mastered. If any fail, revisit the corresponding section, use different values and repeat the check. A generated reference file or an AI-produced answer is not evidence of your mastery.

## 12. Summary and next lesson

- Python names refer to objects; assignment binds and reassignment rebinds names.
- Object types govern supported operations; dynamic typing does not remove data contracts.
- A display is not the type or full meaning of a value.
- `None` is an explicit singleton value, not an unbound name, false flag, zero or empty text.
- Predict, trace, inspect, execute and compare independent expected results.

Next in the original sequence: [04-input-print-and-console-formatting.md](04-input-print-and-console-formatting.md). That lesson introduces reading text from users, explicit introductory conversion and formatting. Files 05–18 deepen numeric, text and collection behavior; Files 19–23 own conversion, truthiness, mutability, identity, built-ins and sentinel semantics. Scope and namespaces are deepened in Module 04. Proceed after demonstrating this lesson's learning objectives and following the applicable curriculum gates.
