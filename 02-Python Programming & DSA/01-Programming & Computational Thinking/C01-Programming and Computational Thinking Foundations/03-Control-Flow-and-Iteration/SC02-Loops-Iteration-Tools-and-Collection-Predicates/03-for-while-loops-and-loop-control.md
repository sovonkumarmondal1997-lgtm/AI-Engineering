# 03 — For Loops, While Loops and Loop Control

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC02-Loops-Iteration-Tools-and-Collection-Predicates/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 2–3 hours, plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

The programs in the preceding lessons selected a decision for one input. Real applications usually need to repeat that decision for many inputs: calculate the total of an expense list, validate every row of a dataset, process pending jobs, or collect several observations until a stopping condition is met. Writing the same statement hundreds of times is neither practical nor maintainable. A loop expresses the repeated action once and defines how it progresses.

This lesson connects computational thinking from Module 01, data types from Module 02, and the conditional logic from Module 03 Files 01–02. It introduces the two primary synchronous loop constructs in Python and prepares you for batch transaction classification, collection algorithms and subsequent function design. Your goal is to be able to predict what happens on every iteration, including the case where nothing is processed.

By the end, you should independently be able to:

- Choose between direct collection traversal and condition-controlled repetition.
- Explain the difference between an iterable and an iterator and trace how a `for` loop obtains items.
- Write `for` and `while` loops with properly initialized counters and accumulators.
- Translate repeated computation into pseudocode, a flowchart and executable Python.
- Explain exactly when a loop condition is evaluated, how state changes and why the loop ends.
- Use basic `break` and `continue` safely in single loops; recognize progress failures.
- Handle empty inputs, sentinel values, boundary conditions and a bounded number of input attempts.
- Process a synthetic batch and reconcile its summary with independently calculated expectations.
- Detect and repair loop errors without relying on AI-generated solutions.

### 1.1 Prerequisite diagnostic

Review [File 01](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md) and [File 02](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md). You should already know names and objects, assignment, integers, strings, lists, dictionaries, equality, comparisons, truthiness and indentation.

Before running anything, answer these questions:

1. If `count = 2` and then `count += 1`, what is the new value? (3.)
2. Is `[]` truthy? (No.)
3. With `values = [10, 20]`, which indices are valid? (0 and 1.)
4. What happens to the right operand of `False and risky_operation`? (It is not evaluated.)
5. Is `True` an instance of `int`? (Yes, but an exact-integer contract can exclude it with `type(value) is int`.)

If you cannot explain a result, revisit the responsible earlier lesson before writing loops.

### 1.2 Study environment and learning method

Use a local, disposable folder and Python 3.12 as the reference language version. Record your installed interpreter with `python --version`, `python3 --version` or `py -3 --version`, as appropriate. Each fenced `python` block is a separate runnable program; save and execute it in its own file using your interpreter, for example `python loop_lab.py`. The blocks marked `text` are expected output, pseudocode or deliberately faulty snippets, not runnable exercises. All data are synthetic and no external package, network, account, administrator privileges or paid service is required.

For every example: read the requirements → write the expected output and state changes on paper → run → compare → explain discrepancies → change one input and predict again. Expected outputs here specify intended results; they are not records of your own execution. Use small inputs. If a program does not stop when expected, interrupt it with Ctrl+C in your terminal or your IDE's stop control. Do not run intentionally nonterminating examples.

## 2. Iteration: the computational idea

Imagine checking five boxes in a warehouse. You check the first box, record its condition, move to the next, and repeat until there are no boxes left. The inspection is the repeated action, each box is the current item, and the number of boxes already checked is part of the state. A loop is a control-flow structure that represents that pattern.

| Term | Meaning |
|---|---|
| Iteration | One repetition of the loop body. |
| Iterable | An object that can supply an iterator, such as a list, string, dictionary or range. |
| Iterator | An object supplying successive items and recording its traversal state. |
| Loop body | Indented statements that execute on an iteration. |
| Loop target | Name or assignment target receiving each item of a `for` loop. |
| Guard | A condition that determines whether work should continue. |
| Counter | State tracking how many events or steps have occurred. |
| Accumulator | State combining information across iterations, such as a total. |
| Sentinel | A designated value indicating that processing should stop. |
| Termination | Reaching the point where the loop no longer executes. |
| Progress | Moving closer to a valid stopping condition or consuming the next item. |

An algorithm is the plan; a loop is one way of expressing a repeated step of that plan. A finite list traversal normally consumes each item once, while a condition-controlled loop may execute zero times, a fixed number of times, an input-dependent number of times or indefinitely if its condition never becomes false and it never exits in another way.

### 2.1 Sequential, conditional and iterative execution

Sequential execution moves through statements in order. Conditional execution chooses a path. Iterative execution repeatedly revisits a body. They can be combined: a loop visits transactions, an `if` inside the body decides whether one transaction is valid, and sequential statements update the summary. A loop does not replace decision logic; it applies it to multiple items.

Consider the requirement: print the squares of three numbers. Writing three separate print statements duplicates the computation. Instead:

```python
numbers = [2, 4, 6]
for number in numbers:
    print(number * number)
print("Done")
```

Expected output:

```text
4
16
36
Done
```

`numbers` refers to a list. `number` is rebound to each item in turn. The final print is outside the loop because it is not indented under its header. It happens once, after traversal. If the list were empty, only `Done` would appear. The program's structure does not depend on the list having exactly three elements.

## 3. The Python `for` loop

### 3.1 Syntax and meaning

General form (schematic):

```text
for target in iterable_expression:
    repeated_statement
    another_repeated_statement
statement_after_loop
```

The colon introduces the body, and consistent indentation determines what belongs to that body. Prefer four spaces for each indentation level. A `for` loop is appropriate when the collection or source of work is already represented as an iterable. It is not limited to integer counters and does not require a manually written increment.

### 3.2 Internal execution model

At the language level, Python evaluates the iterable expression once, obtains an iterator, then repeatedly requests an item. If the iterator yields one, the target is assigned and the body executes. When normal iteration signals exhaustion, the loop finishes. Exceptions other than the exhaustion signal from retrieving an item are not automatically treated as successful completion. In an ordinary `for` body, an exception can interrupt the program. This description is an abstract runtime model, not a guarantee about particular CPython bytecode instructions.

```text
Evaluate iterable expression once
                |
         Obtain iterator
                |
        Request next item <-----------------+
           /          \                     |
    exhausted       item available         |
        |                 |                 |
        |         Assign loop target       |
        |                 |                 |
        |          Execute loop body ------+
        v
   After the loop
```

A list is reusable; you can create a fresh iterator for a new traversal. An iterator typically moves forward through its source, not backwards, and after exhaustion cannot be assumed to restart. Python's built-in `iter()` obtains an iterator; `next()` asks for its next item. The two-argument form of `next()` supplies a default when the iterator is exhausted. These are ordinary built-ins, not custom functions you must implement now.

```python
labels = ["queued", "ready"]
iterator = iter(labels)
print(next(iterator))
print(next(iterator))
print(next(iterator, "END"))
print(next(iter(labels)))
```

Expected output:

```text
queued
ready
END
queued
```

The third line uses a default string solely for demonstration; if that string could be an actual item, it would be ambiguous as an end marker. Without a default, requesting another item after exhaustion raises `StopIteration`. The final line obtains a new iterator from the original list. Later curriculum covers the iterator protocol, generators and streaming in greater depth. You do not need to use `next()` manually in most beginner traversal programs.

### 3.3 Collection traversal and object references

```python
for letter in "AI":
    print(letter)

counts = {"accepted": 2, "invalid": 1}
for label in counts:
    print(label, counts[label])
```

Expected output:

```text
A
I
accepted 2
invalid 1
```

Iteration over a string produces one-character strings (Unicode code points, not necessarily entire user-perceived characters). Iteration over a dictionary directly produces keys, not values. Dictionary iteration follows insertion order in the reference Python version. A set is iterable too, but its iteration order is not a business ordering contract. Never rely on a set's order for deterministic reporting.

A loop target receives a reference to the item, not an automatic copy. Rebinding the target does not replace the original collection entry. Modifying a mutable item, however, may change an object shared with the original collection.

```python
numbers = [1, 2]
for number in numbers:
    number = number + 10
print(numbers)
print(number)

rows = [[1], [2]]
for row in rows:
    row.append(0)
print(rows)
```

Expected output:

```text
[1, 2]
12
[[1, 0], [2, 0]]
```

The first loop leaves the original list unchanged. The second mutates the inner lists intentionally. The next item overwrites the current loop target binding, even if you rebind that name in the loop. Python does not give a `for` loop its own local scope. After a nonempty traversal, its target remains bound in the surrounding scope; after an empty traversal, there is no new target assignment. Avoid treating a loop variable as a reliable result after a loop unless all paths establish it.

Do not add or delete items from the same list or dictionary you are traversing without a precise, verified design. Structural changes can skip or repeat work, and some iterators can raise runtime errors. Prefer building a new output collection; understand the extra memory before copying large inputs.

## 4. Counters, accumulators and summing 1 through 5

### 4.1 Define the requirement before coding

Input: the integers 1, 2, 3, 4, 5 in that order. Output: the arithmetic total and the number of processed items. No input mutation is needed.

Hand calculation: 1 + 2 + 3 + 4 + 5 = 15. Number of items = 5. These results are the test oracle (an independently determined expected result).

Pseudocode:

```text
SET total to 0
SET count to 0
FOR EACH number in the five numbers
    ADD number to total
    ADD 1 to count
END FOR
OUTPUT total and count
```

```python
numbers = [1, 2, 3, 4, 5]
total = 0
count = 0
for number in numbers:
    total += number
    count += 1
print(total, count)
```

Expected output:

```text
15 5
```

| Iteration | Item | Total before | Total after | Count after |
|---:|---:|---:|---:|---:|
| Initial state | — | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 |
| 2 | 2 | 1 | 3 | 2 |
| 3 | 3 | 3 | 6 | 3 |
| 4 | 4 | 6 | 10 | 4 |
| 5 | 5 | 10 | 15 | 5 |

Initialize the accumulator **before** the loop. Resetting it inside the body discards previous work. A counter answers how many items were visited; an accumulator answers what their combined value is. These values can differ, for example a zero-valued transaction increases the count but not the total. When the accumulator is an integer, `+=` computes an updated value and rebinds the name; it does not mutate the old integer object.

For a simple total, Python's built-in `sum()` is usually the clearer application-level choice. We write the explicit loop here to understand aggregation, state and validation before relying on built-in operations. A minimal use of `range(1, 6)` also supplies 1 through 5 without constructing a list of all five integers. Its stop endpoint is excluded. Detailed range construction, stepping, indexing tools and combinations belong to the next file.

```python
total = 0
for number in range(1, 6):
    total += number
print(total)
```

Expected output:

```text
15
```

## 5. The Python `while` loop

### 5.1 Syntax and control flow

Use a `while` loop when the next iteration depends on a condition that may change during execution. Examples include collecting a fixed number of attempts, consuming work until a queue is empty, or repeating a numerical step until a defined limit is reached. A `while` guard is evaluated before every potential iteration, including the first. If it is false initially, the body does not run.

```text
Initialize state
       |
 Evaluate guard <----------------+
     /     \                     |
 false     true                  |
   |         |                   |
   |    Execute body             |
   |         |                   |
   |    Update state ------------+
   v
Continue after loop
```

Unlike a `for` loop, a `while` loop does not automatically advance a counter. Any state update must follow from your design. The guard may be an expression such as `remaining > 0` or truth testing such as `while pending:`. The latter only terminates normally if something eventually makes the pending collection empty (or otherwise falsy).

### 5.2 Solve the same summation with `while`

```python
number = 1
total = 0
count = 0
while number <= 5:
    total += number
    count += 1
    number += 1
print(total, count, number)
```

Expected output:

```text
15 5 6
```

| Guard check | `number` before body | `number <= 5` | `total` after body | `number` after body |
|---:|---:|---|---:|---:|
| 1 | 1 | True | 1 | 2 |
| 2 | 2 | True | 3 | 3 |
| 3 | 3 | True | 6 | 4 |
| 4 | 4 | True | 10 | 5 |
| 5 | 5 | True | 15 | 6 |
| 6 | 6 | False | 15 (unchanged) | 6 (unchanged) |

There are five body executions and six guard checks. The final value of `number` is 6, not 5, because the last body advances it before the next guard fails. The variable represents the next candidate to process. Progress is visible: at each completed body, the next number increases by one. Under these integer assumptions, the condition inevitably becomes false.

### 5.3 Zero iterations and the distinction between work and completion

```python
visited = 0
for item in []:
    visited += 1
print("for:", visited)

remaining = 0
while remaining > 0:
    remaining -= 1
print("while:", remaining)
```

Expected output:

```text
for: 0
while: 0
```

An empty batch is not necessarily an error. It could mean a quiet monitoring window, a filter with no matching records, or an empty data source. Decide what the contract requires. Never divide by a count until you establish that it is nonzero; never read a supposed first or last record without checking that one exists. These checks are the loop-level application of the guards taught in File 02.

### 5.4 Traversal by index: a useful comparison

```python
values = [12, 20, 8]
index = 0
while index < len(values):
    print(index, values[index])
    index += 1
```

Expected output:

```text
0 12
1 20
2 8
```

For a fixed list of length three, index 3 is not valid. Using `<= len(values)` instead would lead to an invalid access. Direct `for value in values` is simpler if positions are unnecessary. Next lesson introduces `enumerate()` for cases that genuinely need both the position and value. A manual index loop has additional failure modes: forgotten progress, incorrect starting position, an incorrect bound, or unexpected collection length changes.

## 6. Choosing a loop and controlling progress

| Situation | Usually prefer | Reason |
|---|---|---|
| Process each row of a finite list | `for` | Iterator already represents work. |
| Repeat a fixed count | `for` with a range | Clear count and fewer manual updates. |
| Repeat while a state condition holds | `while` | The condition is the central control rule. |
| Process input with a stop command or attempt limit | `while` or bounded `for` | Depends on whether condition or fixed count is more readable. |
| Aggregate a simple numeric sequence | A suitable built-in in application code | Often clearer, after understanding the explicit loop. |

Neither loop is inherently faster in every workload; clarity, correct bounds, and cost of the body matter more than syntax choice. A finite `for` loop does not imply that its body finishes quickly. An iterator can also be unbounded or fail to produce the next item, so do not assume that every `for` loop terminates. A bounded `while` loop can still block on a single operation.

### 6.1 Basic `break`: stop the current loop early

```python
statuses = ["ok", "ok", "stop", "ok"]
processed = 0
for status in statuses:
    if status == "stop":
        break
    processed += 1
print(processed)
```

Expected output:

```text
2
```

`break` immediately leaves the current loop. The stopping item was obtained, but was not counted as processed by the program. The final item was not visited. Distinguish visited, processed, accepted and skipped counts in your requirements. If a summary is based on an early exit, label it as partial rather than representing it as the full input total.

### 6.2 Basic `continue`: skip the remainder of this iteration

```python
amounts = [10, -1, 0, 5]
valid_count = 0
total = 0
for amount in amounts:
    if amount < 0:
        continue
    valid_count += 1
    total += amount
print(valid_count, total)
```

Expected output:

```text
3 15
```

In a `for` loop, `continue` moves to the next item request. In a `while` loop, it returns to the guard check. It does not automatically increment your manual counter. This distinction is critical.

Do not execute this faulty example:

```text
index = 0
while index < 3:
    if index == 1:
        continue
    index += 1
```

After the first body execution, `index` is 1. The next body skips the increment, so the same true guard is evaluated forever unless an external interruption occurs. Fix the design so that every path that returns to the guard makes progress, or restructure the code so a conditional branch does not require a `continue` at all.

```python
index = 0
while index < 3:
    current = index
    index += 1
    if current == 1:
        continue
    print(current)
print("next index:", index)
```

Expected output:

```text
0
2
next index: 3
```

Here the counter changes before the skip decision. Use this pattern only when it fits the contract: advancing the cursor before performing processing may be inappropriate if unsuccessful work must be retried. Nested-loop exit scope, `pass`, and loop `else` are taught in File 05; this lesson intentionally uses only the basic controls needed for single loops.

## 7. Bounded input loops and safe termination

### 7.1 A deterministic sentinel-and-budget simulation

A user may repeatedly submit invalid data. A service might receive a stream of requests. In a real system, a stop signal might not arrive. Therefore the requirement must say both what counts as successful completion and how much work can be attempted before stopping.

For this lab, use a finite list of simulated user commands. Only `"yes"`, `"no"` and `"quit"` are supported, after trimming spaces and normalizing case. Both invalid and valid commands consume one attempt. Stop on a quit command, an accepted answer, or a maximum of three attempts. If the finite test input ends before the maximum, report exhaustion. All statuses are distinct.

```python
commands = ["maybe", "  YES ", "quit"]
max_attempts = 3
attempts = 0
status = "NO_INPUT"
while attempts < max_attempts and attempts < len(commands):
    command = commands[attempts].strip().lower()
    attempts += 1
    if command == "quit":
        status = "CANCELLED"
        break
    if command in ("yes", "no"):
        status = "ANSWERED"
        break
    status = "INVALID"
if status not in ("CANCELLED", "ANSWERED"):
    if attempts == max_attempts:
        status = "LIMIT_REACHED"
    elif attempts == len(commands):
        status = "INPUT_EXHAUSTED"
print(status, attempts)
```

Expected output:

```text
ANSWERED 2
```

Trace: first read `maybe` and mark invalid; second read `YES` and normalize to `yes`; terminate without reading `quit`. Each non-exiting iteration consumes exactly one available command. The guard prevents out-of-range access and limits attempts. The order of the final checks deliberately gives `LIMIT_REACHED` priority when exhaustion and budget exhaustion coincide. The simulation assumes every command is a string and the attempt budget is the fixed nonnegative integer three. Do not confuse a simulation with an actual interactive session.

Additional expected results to reproduce manually by editing the first assignment only:

| Commands | Status | Attempts |
|---|---|---:|
| `[]` | INPUT_EXHAUSTED | 0 |
| `["quit"]` | CANCELLED | 1 |
| `["no"]` | ANSWERED | 1 |
| `["?"]` | INPUT_EXHAUSTED | 1 |
| `["?", "?", "yes"]` | ANSWERED | 3 |
| `["?", "?", "?"]` | LIMIT_REACHED | 3 |
| `["?", "?", "?", "yes"]` | LIMIT_REACHED | 3 |

### 7.2 Optional real interactive version

The following script collects one of the two accepted answers. Run it only in a local terminal where you can interrupt it. `input()` returns a string after a line is supplied. It may wait for a user indefinitely; the attempt cap limits returned submissions, not elapsed time or the size of an input line. End-of-file and interruption are handled here solely to make the exercise reproducible and safe; exception handling is taught properly in its later owner lesson.

```python
max_attempts = 3
attempts = 0
status = "LIMIT_REACHED"
while attempts < max_attempts:
    try:
        answer = input("yes/no/quit: ").strip().lower()
    except (EOFError, KeyboardInterrupt):
        status = "INPUT_CLOSED"
        print()
        break
    attempts += 1
    if answer == "quit":
        status = "CANCELLED"
        break
    if answer in ("yes", "no"):
        status = "ANSWERED"
        break
    print("Invalid answer")
print(status, attempts)
```

Expected interactive transcript (user-typed text shown inline, ordinary terminal echo may vary):

```text
yes/no/quit: maybe
Invalid answer
yes/no/quit: no
ANSWERED 2
```

Try three invalid answers, immediate quit and EOF in a disposable session. A closed input channel is different from an invalid answer and is not counted as a returned submission. For testing through an input pipe (no terminal echo), send `maybe\nno\n`; the output includes prompts but not the echoed input. No actual accounts, passwords or personal data should be entered. A real externally exposed service needs separate request-size limits, deadlines, cancellation, authentication and failure handling. Do not use a loop around an external action as a production retry strategy without understanding idempotency and recovery.

### 7.3 A practical progress check

Ask three questions before executing any loop:

1. What state is required at entry?
2. What changes on every path that returns to the guard or asks for another item?
3. What finite bound or exhaustion event makes that work stop?

For an integer countdown starting at 3 and subtracting 1 whenever the counter is positive, the remaining count reaches zero in exactly three iterations. In contrast, subtracting 0 or incrementing a positive countdown does not establish termination. A bound on iterations is not a bound on duration if one operation can block. Formal loop invariants and termination arguments belong to File 09. Here, practise writing a plain-language progress argument first.

## 8. Guided lab — synthetic transaction batch summary

### 8.1 Problem specification

The previous lesson processed individual decision conditions. We now apply a simple decision to every item in a finite batch and reconcile the results. This is a lesson-level lab, not the final Module 03 project or a real financial decision policy.

Input: an ordinary Python list containing at most 100 synthetic raw amounts. An accepted amount must be an exact `int` in the interval 0–10,000 inclusive, in integer minor units. `True` and `False` are not amounts. Every accepted amount below 5,000 is `STANDARD`; accepted amounts at least 5,000 are `REVIEW`. All other records are `INVALID`. In this lesson, a review label is an informational category and its amount remains valid for aggregation. Duplicates are individual records and must be counted separately. No rounding, implicit conversion, filtering of zero, real customer data, or state mutation of the input is permitted.

Output: processed count, count of each category, and the sum of valid amounts. Every visited item contributes to exactly one category. An empty list produces five zeroes. This is an admission precondition on the batch container (the supplied list is bounded and not mutated while traversing); the exercise validates individual records, not arbitrary externally provided containers. The integer limits are illustrative, not a regulatory or production threshold.

| Rule priority | Condition | Category | Contribution to total |
|---:|---|---|---|
| 1 | Not an exact int or outside 0–10,000 | INVALID | 0 |
| 2 | Valid and 5,000–10,000 | REVIEW | Amount |
| 3 | Valid and 0–4,999 | STANDARD | Amount |

Example batch: `[0, 4999, 5000, 10000, -1, 10001, True, "5000"]`. Compute on paper before implementing. The first four records are valid; 0 and 4999 are standard, 5000 and 10000 require review. Four records are invalid. The total is 0 + 4999 + 5000 + 10000 = 19,999 minor units. Processed count = 8, valid count = 4, category reconciliation = 2 + 2 + 4 = 8.

### 8.2 Pseudocode and decomposition

```text
SET processed, standard, review, invalid, total to 0
FOR EACH amount in batch
    INCREMENT processed
    IF amount is not an exact integer OR amount outside allowed interval
        INCREMENT invalid
        CONTINUE with next item
    END IF
    IF amount >= 5000
        INCREMENT review
    ELSE
        INCREMENT standard
    END IF
    ADD amount to total
END FOR
OUTPUT processed, standard, review, invalid, total
```

Separate input interpretation, per-record decision, accumulation and final reporting mentally. That separation helps future function design without requiring user-defined functions before Module 04. Short-circuiting ensures the range comparison is not attempted on an invalid type. The rejected path increments its own count before it skips the remainder of the body. The classification branches are mutually exclusive.

### 8.3 Guided implementation

```python
amounts = [0, 4999, 5000, 10000, -1, 10001, True, "5000"]
processed = 0
standard = 0
review = 0
invalid = 0
total = 0
for amount in amounts:
    processed += 1
    if type(amount) is not int or not (0 <= amount <= 10000):
        invalid += 1
        continue
    if amount >= 5000:
        review += 1
    else:
        standard += 1
    total += amount
print(processed, standard, review, invalid, total)
```

Expected output:

```text
8 2 2 4 19999
```

| Item | Category | Processed | Standard | Review | Invalid | Total |
|---|---|---:|---:|---:|---:|---:|
| Initial | — | 0 | 0 | 0 | 0 | 0 |
| 0 | STANDARD | 1 | 1 | 0 | 0 | 0 |
| 4999 | STANDARD | 2 | 2 | 0 | 0 | 4999 |
| 5000 | REVIEW | 3 | 2 | 1 | 0 | 9999 |
| 10000 | REVIEW | 4 | 2 | 2 | 0 | 19999 |
| -1 | INVALID | 5 | 2 | 2 | 1 | 19999 |
| 10001 | INVALID | 6 | 2 | 2 | 2 | 19999 |
| True | INVALID | 7 | 2 | 2 | 3 | 19999 |
| "5000" | INVALID | 8 | 2 | 2 | 4 | 19999 |

### 8.4 Tests to perform before declaring success

Keep the following expectations unchanged while testing. Edit only the first assignment in a copy of the program. Run each case separately so that counters start at zero. Expected tuple order is `(processed, standard, review, invalid, total)`; the program prints five space-separated values rather than literal tuple punctuation.

| ID | Input | Expected tuple | Purpose |
|---|---|---|---|
| T01 | `[]` | `(0, 0, 0, 0, 0)` | Zero iterations |
| T02 | `[0]` | `(1, 1, 0, 0, 0)` | Valid zero |
| T03 | `[-1]` | `(1, 0, 0, 1, 0)` | Lower rejection |
| T04 | `[4999]` | `(1, 1, 0, 0, 4999)` | Below review |
| T05 | `[5000]` | `(1, 0, 1, 0, 5000)` | At review boundary |
| T06 | `[5001]` | `(1, 0, 1, 0, 5001)` | Above review boundary |
| T07 | `[10000]` | `(1, 0, 1, 0, 10000)` | Upper inclusion |
| T08 | `[10001]` | `(1, 0, 0, 1, 0)` | Upper rejection |
| T09 | `[True, False]` | `(2, 0, 0, 2, 0)` | Reject booleans |
| T10 | `["5", None, 5.0]` | `(3, 0, 0, 3, 0)` | Reject coercion |
| T11 | `[[], {}]` | `(2, 0, 0, 2, 0)` | Guard before comparison |
| T12 | `[1, 1, 5000, 5000]` | `(4, 2, 2, 0, 10002)` | Duplicate records counted |
| T13 | `[0, 4999, 5000, 10000, -1, 10001, True, "5000"]` | `(8, 2, 2, 4, 19999)` | Mixed batch |
| T14 | `["bad", 10, -1, 20]` | `(4, 2, 0, 2, 30)` | Continue preserves later work |
| T15 | `[10000] * 100` | `(100, 0, 100, 0, 1000000)` | Maximum batch and total |
| T16 | `[-1, None, False]` | `(3, 0, 0, 3, 0)` | All invalid |

In addition to exact outputs, verify these properties for every case:

- `processed == len(amounts)`.
- `standard + review + invalid == processed`.
- `0 <= total <= 10000 * (standard + review)`.
- The original input list and any contained objects remain unchanged.

These properties are necessary, not sufficient. A program that always labels valid amounts STANDARD could still reconcile counts and totals. The exact boundary tests catch that defect. In your local test copy, add assertions after the loop (for each particular case) to compare the five values to its expected tuple and check the reconciliation identities. For example, the first worked batch should satisfy the expected tuple `(8, 2, 2, 4, 19999)`; do not change its expected tuple if the implementation fails. Assertions are suitable for this learning check, not for enforcing production input validation, because optimized execution can remove them.

### 8.5 Independent modification and deliberate failure detection

Close the worked implementation. Rewrite the same program using `while` with an index, keeping all 16 expected results and input-preservation requirements unchanged. Be particularly careful that invalid records advance the index. Reopen the reference only after your first manual attempt. Compare outputs for a new batch `[0, 5000, -3, 9]`: expected `(4, 2, 1, 1, 5009)`.

In a separate disposable copy, introduce these defects one at a time: change `>= 5000` to `> 5000`; replace the exact type check with `isinstance(amount, int)`; remove the `continue` after invalid count (use `[-1]` for a safe finite demonstration). Predict which tests fail and why; execute those cases and then restore the correct code. Do not run unbounded mutations. Record observed output and explain the defect, not just the fact that a test failed.

## 9. Debugging and complexity

### 9.1 Common errors and corrective reasoning

| Symptom | Likely cause | Diagnostic action |
|---|---|---|
| Only the last amount is in the total | Accumulator initialized in body | Trace two successive updates and move initialization before traversal. |
| Extra iteration or `IndexError` | Inclusive rather than exclusive index bound | Test an empty list and a one-item list; identify the first illegal index. |
| Infinite or unexpectedly long repetition | Missing or reversed state update | Draw every path back to the guard; check progress without running the defective loop. |
| Count lower than input size | Count updated after a skip or early break | Decide whether count means visited or accepted, and update at the correct point. |
| Last item never processed | Stop condition excludes valid final item | Trace the final guard or endpoint. |
| Valid zero disappears | Guard uses truthiness as validity | Use the precise domain contract instead of `if amount`. |
| Boolean counted as amount | Numeric subclass accepted unintentionally | Test both `True` and `False`. |
| Data changes unexpectedly | Shared mutable object updated | Compare input before/after and inspect aliasing. |
| Name retains unexpected value | Loop target persists or is unassigned after empty traversal | Initialize result separately and test empty input. |
| Program stops on an invalid record | Guard evaluated in wrong order | Check type before a range comparison; reproduce with `None`. |

Use a systematic debugging procedure: state the expected behavior; reduce to a small failing case; identify initial state, guard, current item and state updates; predict the first divergence; inspect via a temporary trace print or debugger; repair the root cause; run the failing test and the regression cases again. A syntax error prevents code from running; an exception interrupts execution; a logic error can produce a wrong but apparently successful output. Termination alone is not correctness.

### 9.2 Cost model

Let `n` be the number of records in an already materialized list. Under the usual unit-cost model for bounded numeric values and simple constant-cost per-item operations, a full single traversal requires O(n) time: twice as many records means roughly twice as many body executions, not necessarily exactly twice the wall time. The guided classifier performs one pass and maintains five scalar counters/accumulators; it uses O(1) auxiliary slots, excluding input and output storage. For unbounded Python integers the byte size and arithmetic cost can grow with value magnitude. The lab's input bound keeps amounts and totals small; asymptotic discussion describes the traversal pattern when scaled.

If you allocate a new list of accepted records, auxiliary storage may grow to O(n) references; copying a list is not automatically a deep copy of its elements. A range can describe an arithmetic sequence compactly without materializing every value, but using a range does not eliminate the time required to traverse its values. A `while` loop with at most `k` successful guard-true iterations is O(k) under the same per-iteration assumptions; if the condition or body performs expensive work, include that cost. A loop that stops after the first match has best-case one iteration for nonempty input and worst-case up to n. For an empty input it has zero body executions. Printing every record can dominate the runtime and leak data; prefer aggregate summaries unless a bounded diagnostic trace is needed. No benchmark is implied by this analysis.

### 9.3 Engineering application and trade-offs

| Domain | Example of loop reasoning | Engineering constraint |
|---|---|---|
| Software/backend | Validate every request item and produce a summary | Reject malformed items; do not lose successful or failed counts. |
| Data engineering | Scan a bounded partition of rows | Maintain reconciliation and data-quality rules; avoid unbounded materialization. |
| DevOps/SRE | Inspect a finite batch of synthetic log events | Limit output volume; distinguish a complete scan from an interrupted scan. |
| ML engineering | Count invalid features before handing off a batch | Missing is not zero; a skipped example must be accounted for. |
| MLOps | Review a finite set of evaluation results | Track attempted, failed and completed evaluations separately. |
| Generative AI / agents | Limit local simulated decision steps | Step budgets alone do not impose time or cost deadlines or authorize tool actions. |
| AI infrastructure | Process a list of synthetic workload measurements | Avoid repeated expensive work and unsafe resource consumption. |

These examples are conceptual bridges, not production designs. Later disciplines teach streaming, vectorized operations, retry policies, concurrency, observability, backpressure and distributed processing. A handwritten loop is often ideal for understanding a contract; a built-in operation, library primitive or vectorized implementation may be preferable at scale after correctness is established. Do not introduce an external service or dependency just to demonstrate repetition.

## 10. Independent programming exercises (no complete solutions)

Complete each without AI-generated implementation or solution lookup on the first attempt. Use pseudocode, trace tables, explicit expectations and a local interpreter. The fixtures below are minimum cases, not the complete test space. Invent at least one additional case per task.

### Exercise 1 — Count and sum valid measurements (beginner)

Given a list of exact integers and invalid items, valid measurements are integers from 0 to 100 inclusive. Count all visited items, valid items and their total. Do not mutate the input. Write a direct `for` loop. Expected `(visited, valid, total)` for `[0, 100, -1, 101, True, 50]` is `(6, 3, 150)`, for `[]` is `(0, 0, 0)`, and for `[100]` is `(1, 1, 100)`. Explain why `0` is valid and `True` is invalid. Add an all-invalid case. Deliver a trace table and runnable script.

### Exercise 2 — Countdown with explicit progress (beginner/intermediate)

For a supplied exact integer starting value in 0–20 inclusive, print that number down to 1, then `Done`. For an invalid starting value print `INVALID` and perform no countdown. Use `while` and a decreasing counter; do not use recursion. For 3 expect `3`, `2`, `1`, `Done` on separate lines; for 0 expect only `Done`; for -1, 21 or `True` expect only `INVALID`. Explain why every path terminates and why a condition `remaining >= 0` would violate the output contract.

### Exercise 3 — Bounded command queue (intermediate)

Given a finite list of strings and fixed maximum four attempts, read commands in order until `"stop"` or the attempt budget ends. Trim whitespace and normalize case. Count `"work"` as completed, all other non-stop commands as rejected. The stop command consumes an attempt but is neither completed nor rejected. Status priority: STOPPED, then LIMIT_REACHED if exactly four attempts used, otherwise INPUT_EXHAUSTED. Return the status and `(attempts, completed, rejected)` by printing. For `[]` expect INPUT_EXHAUSTED `(0,0,0)`; for `["work", "bad", " STOP ", "work"]` expect STOPPED `(3,1,1)`; for `["work"]*5` expect LIMIT_REACHED `(4,4,0)`; for `["bad"]*3 + ["stop"]` expect STOPPED `(4,0,3)`. No external actions or actual command execution are allowed. Prove that remaining input and attempt bounds are respected.

### Exercise 4 — Batch reconciliation refactor (challenge)

Independently implement the guided lab's `while` variant, then change the contract so that valid amounts below 2000 are STANDARD, valid amounts from 2000 through 7999 are REVIEW and valid amounts from 8000 through 10000 are HIGH. Maintain a separate high count. Report `(processed, standard, review, high, invalid, total)` and verify sum of category counts equals processed. For `[0, 1999, 2000, 7999, 8000, 10000, 10001, True]` expect `(8, 2, 2, 2, 2, 29998)`; for `[]` expect `(0,0,0,0,0,0)`. Include singleton tests for 1999, 2000, 7999 and 8000, invalid values, duplicates and the upper limit. Derive expectations separately, then implement. Demonstrate that all continuing paths increment the index once and the input is unchanged. Explain your code line by line without the reference.

## 11. Project bridge, AI-assisted verification and learning evidence

The Module 03 project is [Transaction Classifier and Summary](../Projects/01-transaction-classifier-and-summary.md). That project integrates additional lessons, so do not claim completion of it by finishing this lab. The transferable skills from this file are finite batch traversal, counter initialization, mutually exclusive classification, aggregation, bounded repetition, empty-input behavior and independent test oracles.

You may also recognize these patterns in the Stage 1 personal expense ledger and data-quality pipeline projects. This lesson does not specify their actual repository interfaces or change their acceptance criteria. Revisit project-specific contracts when those files are available and you have completed their prerequisites.

If you later use AI to review your code, first write your own requirements and protected expected results. Ask for identification of a specific progress, validation or reconciliation defect rather than the complete answer. Inspect every suggested change. Reject changes that delete tests, reduce boundary coverage, silently cast input types or add an unexplained iteration cap that hides lost work. Run the original tests and a new independent test. Then reproduce the corrected logic without assistance and explain why it terminates. Never treat a generated claim of execution as evidence without running and inspecting the actual result.

Record the following in your own learning notes (no new required curriculum files are introduced):

| Evidence field | Your record |
|---|---|
| Date, OS and Python implementation/version | |
| Example or exercise identifier and source version | |
| Requirements and assumptions | |
| Input and expected result written before execution | |
| State trace, observed output, exit status | |
| Normal, boundary, empty and invalid test results | |
| Defect, cause, correction and regression result | |
| AI assistance, if any; independently reproduced work | |
| Limitations and remaining questions | |

Do not place real transaction information, credentials or personal identifiers in learning evidence. Keep the programs and evidence local, and clean up only the disposable files you created if no longer needed.

## 12. Knowledge assessment and mastery check

Answer before consulting the examples again.

1. What is an iteration, and how is it different from a loop statement?
2. Explain the iterable/iterator difference using a list and two successive traversals.
3. How often does a `for` statement evaluate its iterable expression? What triggers normal exhaustion?
4. Why do the five-iteration `while` summation and `for` summation produce the same total but use different control state?
5. Why can both kinds of loop execute zero bodies? What variables are guaranteed initialized afterward?
6. What is the difference between a counter and an accumulator? Give an example involving zero.
7. For a three-element list, why does the index guard use `< len(values)` and not `<=`?
8. How does `continue` differ in `for` and `while`? Describe a progress bug and a safe correction.
9. When is `break` useful? What must a partial batch summary say?
10. Explain why an attempt cap does not guarantee a wall-clock deadline.
11. Why does the guided classifier check `type(amount) is int` before comparing ranges?
12. Why can a program pass reconciliation checks but still misclassify records? Identify a discriminating boundary test.
13. Under which assumptions does a single pass use O(n) time and O(1) auxiliary slots? What changes if accepted items are retained?
14. Explain why rebinding a loop target is different from mutating an object it references.

### Lesson-level mastery criteria

Use the following proposed learning gate; the module's eventual completion gate is separate. Score each area 0 = unable, 1 = with assistance, 2 = independently correct with evidence. Do not average a failure away.

| Area | Evidence required for score 2 |
|---|---|
| Semantic understanding | Correctly explain `for`, `while`, guard, exhaustion and zero iterations. |
| State tracing | Reproduce both 1–5 traces and predict a fresh case. |
| Safe control | Implement the bounded loop; demonstrate immediate stop, exhaustion and attempt cap. |
| Batch correctness | Pass all 16 guided cases and new independent cases with preserved input. |
| Independent problem-solving | Complete all four exercises, explain one unseen variation and show your own code. |
| Debugging and evidence | Detect deliberate defects with unchanged expectations; document cause, correction and retest. |

Progress when all six areas reach 2 on your own evidence and you can explain your program without assistance. If one area is incomplete, revisit that subsection and complete a new task rather than merely copying a previous output. No score is awarded in advance. The next lesson is [04 — Range, Enumerate, Zip and Reversed](04-range-enumerate-zip-and-reversed.md), which builds on your ability to traverse items and reason about loop progress.
