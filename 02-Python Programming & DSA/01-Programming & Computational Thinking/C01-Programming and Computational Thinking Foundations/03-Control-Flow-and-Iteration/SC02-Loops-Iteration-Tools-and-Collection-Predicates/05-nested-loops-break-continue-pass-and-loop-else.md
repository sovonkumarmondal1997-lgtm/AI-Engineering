# 05 — Nested Loops, Break, Continue, Pass and Loop Else

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC02-Loops-Iteration-Tools-and-Collection-Predicates/`  
**Level:** Beginner → independent foundational programming  
**Estimated study time:** 3–4 hours, plus independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

In the preceding lessons, you learned how to execute conditional branches, repeat a block with a loop, and obtain items and their positions with iteration tools. This lesson combines those abilities. Real engineering problems often contain groups of records: a shipment contains items, an evaluation dataset contains batches, a table contains rows and columns, and a log collection contains events from several services. A single loop can visit the groups; another loop can visit the items in each group. The important question is not merely how to write two loops. It is how to control exactly which work happens, when a search stops, and what the result means.

Suppose a program searches several batches of synthetic model scores for a particular value. Finding the target in the first batch does not automatically stop traversal of the remaining batches. A misplaced `break` could silently return a later match, an incorrect `continue` could skip a required counter update, and a misplaced `else` could report failure after a successful search. Such mistakes frequently produce plausible output instead of a syntax error. Learning to trace execution and specify success and failure precisely is therefore essential.

By the end of this lesson you should independently be able to:

- Trace nested `for` and `while` loops, including variable changes, inner-loop restarts and termination.
- Explain and demonstrate the nearest-enclosing-loop rule for `break` and `continue`.
- Distinguish `pass` from `continue`, `break` and an actual implementation.
- Predict when a loop's `else` suite runs, including empty inputs, all-skipped iterations and abnormal exits.
- Search a grid using a flag and using `for...else`, with consistent first-match behavior.
- Separate unsuccessful search from invalid input, incomplete work and exhausted retry budgets.
- Calculate nested iteration counts and distinguish rectangular, ragged and triangular work.
- Test normal, boundary and invalid inputs, detect a deliberate defect, and defend a new solution without AI.

### 1.1 Prerequisite diagnostic

Review [File 03 — For and While Loops](03-for-while-loops-and-loop-control.md), [File 04 — Range, Enumerate, Zip and Reversed](04-range-enumerate-zip-and-reversed.md), and [File 01 — Conditionals](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md). You also need Module 02's lists, tuples, indexing, `None`, identity and comparison operators.

Before continuing, predict: (a) the values of `range(3)`; (b) what `enumerate(["x", "y"])` produces; (c) whether `0` is the same object as `None`; (d) the number of executions of a `while` body when its initial condition is false. Check your predictions: 0, 1, 2; pairs `(0, "x")`, `(1, "y")`; no; zero. If any answer is unclear, revisit the relevant earlier lesson. Formal function design begins in Module 04; the small function wrapper used in the guided lab is only an advance preview for repeatable testing.

### 1.2 Safe learning setup

Use a local scratch directory, Python 3.12 as the language baseline or another supported compatible Python 3 interpreter, and synthetic data only. Record `python --version` (or `python3 --version` if that is your command). Save each complete `python` block as a separate temporary script, then run `python example.py`. Blocks are independent unless explicitly indicated otherwise. Predict output before running; `text` blocks show expected output, not a transcript from your machine. Pseudocode is not Python. No installation, network requests, credentials, files containing real records, or paid services are required. Keep the input sizes small. If a modified loop fails to terminate, interrupt it with Ctrl+C in your terminal and inspect the state on paper before trying again. Do not intentionally execute an unbounded faulty loop.

## 2. Nested iteration — the execution model

A nested loop is a loop whose body contains another loop. The enclosing loop is commonly called the outer loop; the enclosed loop is the inner loop. The inner loop runs each time control reaches its statement. For an ordinary list or range expression, a new iterator is obtained at that point. A previously created iterator, however, may already be exhausted. Nesting does not mean parallel execution: these examples execute sequentially.

### 2.1 A rectangular traversal

```python
for row in range(2):
    for column in range(3):
        print(row, column)
```
Expected output:
```text
0 0
0 1
0 2
1 0
1 1
1 2
```

The outer loop first binds `row` to 0. The inner loop binds `column` to 0, then 1, then 2. After the inner iterator finishes, the outer iterator supplies the next row. The next inner traversal starts at column 0. In a two-dimensional list this ordering is called row-major traversal: all visited columns of a row precede the next row.

| Step | Outer value | Inner value | Observable action |
|---:|---:|---:|---|
| 1 | 0 | 0 | Print `0 0` |
| 2 | 0 | 1 | Print `0 1` |
| 3 | 0 | 2 | Print `0 2` |
| 4 | 1 | 0 | Print `1 0` |
| 5 | 1 | 1 | Print `1 1` |
| 6 | 1 | 2 | Print `1 2` |

Conceptual control-flow diagram (not machine instructions):

```text
Start outer traversal
         |
    next row? ---- no ----> after outer loop
         | yes
  start inner traversal
         |
   next column? -- no ----> next row?
         | yes
    process cell
         |
         +---------------> next column?
```

Indentation decides whether a statement belongs to the inner body, outer body or neither. A statement aligned with the inner `for` executes once after each completed inner traversal, provided control reaches it. A statement aligned with the outer `for` executes after the outer loop, not once per row. Use distinct descriptive names rather than reusing `i` for both levels. Python loops do not create separate local scopes: reusing the same target name can overwrite the outer value. Do not rely on a loop variable to be initialized if its iterable may be empty.

### 2.2 Ragged data and actual row lengths

A grid need not be a mathematical rectangular matrix. A list of rows can contain different numbers of elements, including empty rows. Use actual row lengths or iterate directly over rows, rather than assuming every row has the length of the first.

```python
grid = [[10, 20], [], [30]]
visited = 0
for row_index, row in enumerate(grid):
    for column_index, value in enumerate(row):
        print(row_index, column_index, value)
        visited += 1
print("visited", visited)
```
Expected output:
```text
0 0 10
0 1 20
2 0 30
visited 3
```

Row 1 exists but contains no cells. Its inner body never executes. This is different from a missing row or a row with one `None` cell. The coordinate `(2, 0)` identifies the first value of the third row; coordinates are zero-based throughout this lesson. If a business report needs one-based positions, convert them at the presentation boundary rather than silently changing indexing conventions.

### 2.3 Nested `while` loops and reset placement

```python
row = 0
while row < 2:
    column = 0
    while column < 3:
        print(row, column)
        column += 1
    row += 1
```
Expected output:
```text
0 0
0 1
0 2
1 0
1 1
1 2
```

Here the inner counter must be initialized inside the outer body. Moving `column = 0` before the outer loop would leave the counter at 3 after the first row, causing the second inner loop to execute zero times. Forgetting `row += 1` prevents progress of the outer loop. Forgetting `column += 1` prevents progress of the inner loop. Each loop has its own condition and progress mechanism. Mixing `for` and `while` is also legal; use `for` when traversing a finite iterable and `while` when continuation depends on changing state. Nested loops are not required merely because a data structure is nested: for example, if you need only the number of rows, `len(grid)` suffices.

### 2.4 Reusable iterables versus exhausted iterators

```python
columns = iter(range(2))
for row in range(2):
    for column in columns:
        print("shared", row, column)
for row in range(2):
    for column in range(2):
        print("fresh", row, column)
```
Expected output:
```text
shared 0 0
shared 0 1
fresh 0 0
fresh 0 1
fresh 1 0
fresh 1 1
```

The first example consumes a single iterator. Calling `iter()` on that iterator does not rewind it. A range is reusable; a new traversal of it can supply the same values again. In a real pipeline a streaming input might be intentionally single-pass. Recreating a stream can require I/O, and converting it to a list can exceed memory limits. Choose the traversal strategy according to the data contract, not just the desired syntax. This lesson uses stable finite lists so those external issues do not obscure the control-flow behavior.

## 3. `break` — exiting a loop

`break` is a statement, not a function. It immediately ends the nearest enclosing active `for` or `while` loop in its body and skips that loop's optional `else`. In the ordinary examples here, execution resumes after that loop statement. An enclosing `if` does not change which loop is exited. The outer loop continues unless its own execution is also redirected. Python has no labeled `break` or numeric multi-level break syntax.

```python
grid = [[1, 7, 9], [7, 2]]
for row_index, row in enumerate(grid):
    for column_index, value in enumerate(row):
        if value == 7:
            print("found", row_index, column_index)
            break
    print("row done", row_index)
print("finished")
```
Expected output:
```text
found 0 1
row done 0
found 1 0
row done 1
finished
```

Trace the first inner loop: `(0,0)` has value 1, so execution continues; `(0,1)` has value 7, so the print runs and `break` exits only that inner loop. Cell `(0,2)` is never inspected. The outer statement `print("row done", row_index)` runs and the second row starts. The second match is also printed. This is correct for finding the first match **per row**, but wrong for finding just the first match in the whole grid.

When designing a search, decide whether the contract needs the first match globally, the first match per group, all matches, or just existence. These are different results and require different control flow. Do not use an early `break` if later records must be validated or counted. Stopping early is valuable only if the result can be established from the visited prefix.

### 3.1 Exiting two loops using explicit state

```python
grid = [[1, 7, 9], [7, 2]]
position = None
for row_index, row in enumerate(grid):
    for column_index, value in enumerate(row):
        if value == 7:
            position = (row_index, column_index)
            break
    if position is not None:
        break
print(position)
```
Expected output:
```text
(0, 1)
```

`position` serves as both the result and a flag indicating that the search succeeded. `None` is an unambiguous marker because every valid result is a coordinate tuple. Test `is not None` instead of relying on truthiness when a valid result could be zero or another false-like value. The inner `break` prevents unnecessary work in the current row; the outer `break` prevents later rows from overwriting the result. Explicit state is useful if a team finds the nested `else` alternative difficult to read.

A later refactoring may extract the search into a function and use `return` to leave the whole function at the first match. That also exits enclosing loops within the function, but is not a multi-level `break`: it transfers control to the caller and skips subsequent statements in that function. Use it only when the function's responsibilities allow immediate completion. Detailed return contracts belong to Module 04.

## 4. `continue` — skipping the remaining work of an iteration

`continue` transfers control to the next cycle of the nearest enclosing loop. In a `for`, this means requesting another item (or reaching exhaustion); in a `while`, it means reevaluating the condition. It does not end the loop, undo work already performed, or skip all enclosing loops.

```python
batches = [[3, None, 5], [None, 0]]
visited = 0
accepted = 0
total = 0
for batch in batches:
    for value in batch:
        visited += 1
        if value is None:
            continue
        accepted += 1
        total += value
    print("batch complete")
print(visited, accepted, total)
```
Expected output:
```text
batch complete
batch complete
5 3 8
```

The `visited` counter is updated before the guard because even missing cells were inspected. `accepted` counts only usable values, including zero. The outer print still executes after each inner traversal. In a real system, missing values must be handled by a specified policy: skip, impute, quarantine, reject or report. This example deliberately chooses skip. A generic `if not value: continue` would incorrectly discard zero.

### 4.1 Avoid skipping the progress update in a `while`

A common defective design is the following pseudocode. **Do not execute it as Python.**

```text
index = 0
while index < length of values:
    if values[index] is missing:
        continue
    process values[index]
    index = index + 1
```

On a missing cell, the update is bypassed and the same index is inspected repeatedly. One safe approach is to take the current value and advance the index before the guard. If processing requires the original coordinate, save it before incrementing.

```python
values = [None, 4, None, 0]
index = 0
while index < len(values):
    current_index = index
    value = values[index]
    index += 1
    if value is None:
        continue
    print(current_index, value)
print("done", index)
```
Expected output:
```text
1 4
3 0
done 4
```

Use a trace with index before and after each update. If `continue` is possible, examine its path separately. For more complicated loops there may be multiple progress variables or exit conditions; the same principle applies. A bounded number of attempts is not a real-time deadline: external operations can block. Timeouts and cancellation are downstream topics.

## 5. `pass` — a statement with no action

Python requires a nonempty suite after a compound statement header. `pass` is a valid simple statement that intentionally performs no operation. A comment alone is not an executable statement. Unlike `continue`, it does not skip the next statement; unlike `break`, it does not stop the loop. It can make a temporary stub syntactically valid or explicitly show an intentional no-op branch.

```python
for value in [1, 2, 3]:
    if value == 2:
        pass
    print(value)
for value in [1, 2, 3]:
    if value == 2:
        continue
    print(value)
```
Expected output:
```text
1
2
3
1
3
```

Notice that 2 is printed by the first loop. The conditional suite did nothing, then execution reached `print(value)`. It is not equivalent to `else`, which controls whether an alternative suite runs. A placeholder is not a finished feature: for example, `if invalid_record: pass` followed by a write can incorrectly publish invalid data. Never use `pass` to make an unfinished validation path appear complete. An empty busy loop such as `while True: pass` can consume CPU indefinitely; it is not a safe waiting mechanism. Do not run it.

## 6. Loop `else` — reasoning about how a loop completes

Python permits an optional `else` clause on both `for` and `while`. Think of it as the normal-completion path of that specific loop, not as the inverse of the condition in the last `if`. The header aligns with the loop header. In ordinary control flow, a `for` reaches it when its iterator is exhausted and a `while` reaches it when its test becomes false. The clause can run even when the body never runs. A `break` that exits that particular loop bypasses the clause. A `return` or exception that escapes the loop also bypasses it. An exception caught inside the body does not itself prevent normal completion later.

| Situation | Does this loop's `else` run? | Reason |
|---|---|---|
| Finite `for` consumes its last item | Yes | Normal exhaustion |
| Empty `for` | Yes | Exhausted immediately |
| `while` condition initially false | Yes | Normal condition-false exit |
| All iterations use `continue` and the loop finishes | Yes | `continue` is not `break` |
| `break` exits this loop | No | Explicit early exit |
| Only a nested inner loop breaks, outer loop then finishes normally | Outer: yes | Each loop has its own completion path |
| Exception or `return` leaves the loop | No | Execution does not reach normal completion |

This table assumes the `else` suite itself is reachable and no other transfer supersedes the stated path. Exception cleanup with `finally` can run before an effective `break` or `continue` completes; advanced exception-control interactions are deferred to the exception-handling module. Avoid control transfers inside cleanup code that obscure the original outcome.

### 6.1 Single-row search with `for...else`

```python
values = [3, 5, 8]
for target in [5, 9]:
    for value in values:
        if value == target:
            print("found", target)
            break
    else:
        print("not found", target)
```
Expected output:
```text
found 5
not found 9
```

For target 5 the inner loop breaks. For target 9 the inner loop inspects all three values without a match and reaches its `else`. The `else` is aligned with `for value`, not `if value`. The outer loop merely demonstrates two searches. This pattern is natural when a loop's purpose is to find one item and `break` is used exclusively for success. If `break` also signals malformed input or a deadline, the absence of an `else` does not establish success. Use explicit status values to distinguish exit reasons.

### 6.2 Empty and all-continued loops

```python
for value in []:
    print("never")
else:
    print("empty completed")
for value in [None, None]:
    if value is None:
        continue
    print(value)
else:
    print("all skipped completed")
remaining = 0
while remaining > 0:
    remaining -= 1
else:
    print("while completed")
```
Expected output:
```text
empty completed
all skipped completed
while completed
```

An exhausted search over no usable records can be considered `NOT_FOUND` under one contract or `NO_DATA` under another. The loop syntax does not decide the business meaning. Explicitly specify the policy. In the guided grid exercise later in this lesson, a valid empty grid is a legitimate completed search with no match.

### 6.3 `while...else` and bounded attempts

```python
for outcomes in [[False, True, False], [False, False], []]:
    attempt = 0
    limit = len(outcomes)
    while attempt < limit:
        outcome = outcomes[attempt]
        attempt += 1
        if outcome:
            print("success", attempt)
            break
    else:
        print("exhausted", attempt)
```
Expected output:
```text
success 2
exhausted 2
exhausted 0
```

The input is a precomputed local simulation, not a network retry system. In this example all explicit breaks signify success and exhaustion signifies that no success occurred within the supplied budget. If attempts involve side effects, a retry policy must separately address idempotency, errors, backoff and timeouts. An exhausted local counter alone does not guarantee that a remote action was not executed.

### 6.4 Abnormal exits and cleanup awareness

The next demonstration introduces only enough exception syntax to distinguish outcomes. `try` runs a block, `except ValueError` handles that particular failure, and `raise ValueError(...)` deliberately signals one. `def` creates a callable function; `return` ends its current call. These concepts receive full treatment later.

```python
try:
    for value in [1, 2]:
        if value == 2:
            raise ValueError("bad record")
    else:
        print("complete")
except ValueError as error:
    print(error)

def find_first(values):
    for value in values:
        if value == 2:
            return "found"
    else:
        return "not found"

print(find_first([2]))
print(find_first([]))
```
Expected output:
```text
bad record
found
not found
```

The first loop does not complete normally; the exception is handled outside it. The first function call leaves the function before reaching the loop's `else`. In the second call, the empty iterable reaches the `else` immediately. Do not treat a failed traversal as proof that the target is absent. Errors must be surfaced or handled under an explicit contract.

## 7. Whole-grid search: flags versus nested loop `else`

The next version solves the same first-match problem as §3.1 using loop `else`. Read the indentation carefully: the inner `else` belongs to the inner `for`; the outer `else` belongs to the outer `for`.

```python
grid = [[1, 2], [], [3, 7, 7], [7]]
for target in [7, 8]:
    for row_index, row in enumerate(grid):
        for column_index, value in enumerate(row):
            if value == target:
                print("found", target, row_index, column_index)
                break
        else:
            continue
        break
    else:
        print("not found", target)
```
Expected output:
```text
found 7 2 1
not found 8
```

The inner `else` runs when the current row contains no match. Its `continue` belongs to the outer loop: the inner traversal has finished and the clause is part of the outer body. It bypasses the outer `break` and advances to another row. When the inner loop breaks, its `else` is skipped; control reaches the outer `break`. If every row finishes without a match, the outer loop exhausts and its own `else` reports absence.

| Row | Cell | Target 7 action | Next control location |
|---:|---:|---|---|
| 0 | 0 | 1 differs | Next cell |
| 0 | 1 | 2 differs | Inner exhaustion |
| 0 | — | Inner `else` | Next row |
| 1 | — | Empty row; inner `else` | Next row |
| 2 | 0 | 3 differs | Next cell |
| 2 | 1 | Match; inner `break` | Outer `break` |
| 3 | — | Not entered | After outer loop |

A useful way to check the target of a `continue` or `break` is to identify the enclosing loop **body**, not simply count the nearest preceding `for` keywords. In the inner loop's `else`, the completed inner loop is not an available target. A `continue` or `break` in a top-level loop's own `else` without another enclosing loop body is invalid syntax. Do not attempt to jump into or out of a different function's loop.

### 7.1 Choosing a design

| Pattern | Strength | Limitation |
|---|---|---|
| One loop with `break` | Clear early exit within one collection | Does not stop outer loops |
| Explicit result/flag and two breaks | Readable success condition; result retained | State must be initialized and checked correctly |
| Nested `for...else` | Avoids separate Boolean flag | Requires careful indentation and one clear meaning of inner break |
| Early function return | Clear result for a focused search function | Skips remaining function work; function design prerequisites |
| Full traversal collecting results | Finds all matches | Cannot terminate at first match; output consumes memory |

Prefer the simplest design that expresses the requirements and can be explained by another engineer. If the loop has several distinct exit reasons, explicitly represent those outcomes. A compact nested `else` is not automatically superior to a flag. Never use an exception as routine multi-level loop control merely to save a few lines.

## 8. Nested iteration costs and resource reasoning

The cost depends on how often the body executes, what the body does and how much data is retained. Big-O describes growth relative to input size; it does not give milliseconds. Assume constant-cost integer comparisons and bounded-size values for the following counting examples. Python integers can have arbitrary precision, so the cost model is an approximation for large integers, not a universal constant-time guarantee.

### 8.1 Rectangular, ragged and triangular work

For `r` outer rows and exactly `c` columns per row, a complete traversal inspects `r × c` cells. With 3 rows and 4 columns that is 12 inspections. If both sizes grow together as `n`, the number of visits becomes `n²`. For a ragged grid with row lengths `c₀, c₁, …`, total cell visits equal the sum of those lengths, denoted `N`. The outer loop still visits `r` rows, even if many are empty. The total traversal cost is O(r + N), or O(r + rc) for rectangular data. For positive dimensions it is often simplified to O(rc). This distinction matters when `c = 0`.

For triangular traversal, the inner bound depends on the outer index. For `range(i + 1)` and outer `range(n)`, the visits are `1 + 2 + ... + n = n(n + 1)/2`. To examine unordered pairs of distinct positions exactly once, use `range(i + 1, n)`: the number of pairs is `n(n - 1)/2`. For five items there are ten such pairs, not 25.

```python
for n in [0, 1, 3, 5]:
    rectangular = 0
    triangular = 0
    pairs = 0
    for i in range(n):
        for j in range(4):
            rectangular += 1
        for j in range(i + 1):
            triangular += 1
        for j in range(i + 1, n):
            pairs += 1
    print(n, rectangular, triangular, pairs)
```
Expected output:
```text
0 0 0 0
1 4 1 0
3 12 6 3
5 20 15 10
```

Two loops placed sequentially rather than nested do not necessarily multiply their costs. For two loops of `n` iterations, each doing constant work, the count is `2n`, O(n). Likewise, two loops nested in syntax do not necessarily execute `n²` times if the inner bound is fixed or if a shared iterator is consumed only once. Count what the program actually does. With 10,000 records, all unordered pairs total 49,995,000; do not casually materialize that many pairs. Even constant memory does not imply acceptable runtime.

### 8.2 Early exit and the cost of validation

For an already valid nonempty grid with a match in the first cell of the first row, the search inspects one cell. If the match is last or absent, it can inspect all cells. Empty leading rows add row overhead even before the first cell is visited. A first-match search needs only a small coordinate and counters, O(1) auxiliary objects under the ordinary bounded-integer model, while collecting all `k` matching positions needs O(k) additional storage. Printing every trace also produces output proportional to the number of visits.

A separate full validation pass changes the best-case total cost. Even if the target is the very first cell, an algorithm that must reject malformed trailing cells must inspect the entire input first. Its overall valid-input time is O(r + N); early exit saves search work, not validation work. Optimizing away validation may change semantics. Distinguish input storage, temporary state, returned output, trace/log storage and total work. A later indexed lookup may be faster for repeated searches but adds construction cost and storage; formal data-structure selection is deferred to Module 05 and the DSA stage.

### 8.3 Industry transfer

| Domain | Example | Important boundary |
|---|---|---|
| Software engineering | Find first unavailable inventory item in grouped orders | A first match is not a full audit |
| Data engineering | Validate partitioned rows and skip declared missing values | Skipped records must not disappear from quality metrics |
| ML engineering | Search batches for an out-of-domain feature value | Do not omit invalid later records if the contract requires full validation |
| AI engineering | Inspect bounded local evaluation scenarios for first failing case | A single failure is enough to reject a gate, but not to estimate the failure rate |
| Reliability engineering | Simulate a limited sequence of retry outcomes | Distinguish exhaustion, error and success; real retries require deadlines and side-effect safeguards |

These are transferable control-flow patterns, not claims that a nested Python loop is the best implementation for every workload. Numerical libraries, databases and distributed execution engines can offer alternatives later. Measure on representative inputs when performance matters.

## 9. Guided practical lab — first valid target in a grouped score grid

**Difficulty:** intermediate foundation. **Purpose:** implement a bounded, deterministic search with full validation and compare two control-flow designs. Use only local synthetic inputs. The problem models integer scores from a fictional evaluation process; it is not a real scoring system or an ML model.

### 9.1 Requirements and acceptance contract

The caller provides a grid and a target. The exact built-in type of the grid and each row must be `list`. There may be at most 20 rows and at most 20 cells in each row. Ragged rows, empty rows and an empty grid are allowed. Every cell must be `None` (missing) or an exact `int` between 0 and 100 inclusive. The target must be an exact `int` in the same inclusive range. In particular, `True`, `False`, `1.0` and strings are not accepted as integer scores. These limits are teaching decisions, not established production policies.

Reject the entire input on any invalid target, container, size or cell, including a malformed cell after a matching value. Do not mutate the input. Validate completely before search. Search valid cells in row-major order; skip `None` with `continue` but count it as visited. Stop at the first match globally. If no match exists, report `NOT_FOUND`, including for empty or all-missing grids. Return a tuple of `(status, position, visited)` where status is `FOUND`, `NOT_FOUND` or `INVALID_INPUT`; position is a zero-based `(row, column)` pair on success and `None` otherwise; visited is the number of cells inspected in the **search phase only**, zero if rejected. There is no separate metric for validation visits in this contract. The result must not imply that the unvisited search suffix was not validated.

For `[[None, 3], [], [7, 7], [2]]` and target 7, the result is `('FOUND', (2, 0), 3)`. For target 8 it is `('NOT_FOUND', None, 5)`. With a trailing invalid cell instead of 2, both searches must return `('INVALID_INPUT', None, 0)`.

| Requirement | Evidence required |
|---|---|
| R1: Strict type and size policy | Valid boundaries plus invalid types, oversized rows and grids |
| R2: Full validation precedes search | Early match followed by invalid cell must reject |
| R3: Correct row-major first match | Multiple matches and non-square grid with an empty row |
| R4: Missing cells skipped but counted | Missing prefix; zero remains valid |
| R5: Correct absent/empty status | Empty grid, empty rows, all missing, absent target |
| R6: No mutation | Compare input before and after; include row contents |
| R7: Equivalent algorithms | Flag and nested `else` implementations match expected outputs |

### 9.2 Problem decomposition and pseudocode

Separate validation from search so that a successful match cannot hide an invalid suffix. Within validation, use short-circuit conditions to avoid applying length or numeric comparisons to a wrong type. Within search, keep `visited` independent of the success flag. The outer loop selects a row, the inner loop selects a cell. Missing values are skipped after counting. A successful inner break leads to a second outer break. The no-match path is reached only when the search traverses every cell.

```text
VALIDATE target type and range
VALIDATE grid type and row limit
FOR each row:
    VALIDATE row type and length
    FOR each cell:
        IF missing: move to next cell
        VALIDATE exact integer type and range
IF validation failed: return INVALID_INPUT, no position, zero visits
SET visits = 0, position = no position
FOR each row and its index:
    FOR each cell and its index:
        INCREMENT visits
        IF missing: continue inner loop
        IF target matches:
            SAVE coordinates
            EXIT inner loop
    IF position is available: EXIT outer loop
IF position is available: return FOUND, position, visits
OTHERWISE return NOT_FOUND, no position, visits
```

### 9.3 Reference implementation and fixed acceptance cases

This is a **guided** reference, not an independent exercise solution. The small function boundaries are provided so you can test many inputs without copy-pasting the same loop body. `def` names a block that can receive input arguments; `return` gives a result to the caller. In the reference, each call receives fresh local counters and does not alter its inputs. The next module teaches function design systematically. Type checks here deliberately use `type(value) is int` instead of `isinstance(value, int)` because Boolean values are a subclass of `int` and must be rejected under this contract.

Predict the result for each case in the test list before running. The expected tuples are written explicitly, not derived from the search implementations. Save this entire block in one scratch script; the two implementations and tests belong together.

```python
def valid_grid(grid, target):
    if type(target) is not int or not 0 <= target <= 100:
        return False
    if type(grid) is not list or len(grid) > 20:
        return False
    for row in grid:
        if type(row) is not list or len(row) > 20:
            return False
        for value in row:
            if value is None:
                continue
            if type(value) is not int or not 0 <= value <= 100:
                return False
    return True


def search_flag(grid, target):
    if not valid_grid(grid, target):
        return ("INVALID_INPUT", None, 0)
    visited = 0
    position = None
    for r, row in enumerate(grid):
        for c, value in enumerate(row):
            visited += 1
            if value is None:
                continue
            if value == target:
                position = (r, c)
                break
        if position is not None:
            break
    if position is None:
        return ("NOT_FOUND", None, visited)
    return ("FOUND", position, visited)


def search_loop_else(grid, target):
    if not valid_grid(grid, target):
        return ("INVALID_INPUT", None, 0)
    visited = 0
    for r, row in enumerate(grid):
        for c, value in enumerate(row):
            visited += 1
            if value is None:
                continue
            if value == target:
                position = (r, c)
                break
        else:
            continue
        break
    else:
        return ("NOT_FOUND", None, visited)
    return ("FOUND", position, visited)


cases = [
    ("first", [[7, 2]], 7, ("FOUND", (0, 0), 1)),
    ("duplicates", [[1, 7, 7], [7]], 7, ("FOUND", (0, 1), 2)),
    ("ragged", [[None, 3], [], [7, 7], [2]], 7,
     ("FOUND", (2, 0), 3)),
    ("absent", [[None, 3], [], [7, 7], [2]], 8,
     ("NOT_FOUND", None, 5)),
    ("empty", [], 7, ("NOT_FOUND", None, 0)),
    ("empty rows", [[], []], 7, ("NOT_FOUND", None, 0)),
    ("missing only", [[None], [None]], 0, ("NOT_FOUND", None, 2)),
    ("zero", [[None, 0]], 0, ("FOUND", (0, 1), 2)),
    ("upper", [[0, 100]], 100, ("FOUND", (0, 1), 2)),
    ("last", [[1], [], [2, 7]], 7, ("FOUND", (2, 1), 3)),
    ("bool target", [[1]], True, ("INVALID_INPUT", None, 0)),
    ("negative target", [], -1, ("INVALID_INPUT", None, 0)),
    ("high target", [], 101, ("INVALID_INPUT", None, 0)),
    ("float target", [[1]], 1.0, ("INVALID_INPUT", None, 0)),
    ("invalid grid", ((7,),), 7, ("INVALID_INPUT", None, 0)),
    ("invalid row", [[7], "7"], 7, ("INVALID_INPUT", None, 0)),
    ("bool suffix", [[7, True]], 7, ("INVALID_INPUT", None, 0)),
    ("negative cell", [[-1]], 0, ("INVALID_INPUT", None, 0)),
    ("high cell", [[101]], 100, ("INVALID_INPUT", None, 0)),
    ("text cell", [["7"]], 7, ("INVALID_INPUT", None, 0)),
    ("oversized row", [[0] * 21], 0, ("INVALID_INPUT", None, 0)),
    ("oversized grid", [[] for _ in range(21)], 0,
     ("INVALID_INPUT", None, 0)),
    ("max grid", [[0] * 20 for _ in range(20)], 1,
     ("NOT_FOUND", None, 400)),
    ("invalid late row", [[7], [1.0]], 7,
     ("INVALID_INPUT", None, 0)),
]

from copy import deepcopy

for name, grid, target, expected in cases:
    before = deepcopy(grid)
    for search in [search_flag, search_loop_else]:
        observed = search(grid, target)
        if observed != expected or grid != before:
            raise AssertionError((name, search.__name__, observed, expected))
print("passed", len(cases), "cases for both designs")
```
Expected output:
```text
passed 24 cases for both designs
```

The list comprehension syntax used to construct two bounded fixtures is a compact test-data generator; it is not required for your search solution and is taught in detail in Module 05. `deepcopy` creates a separate copy of nested data for the no-mutation check. `raise AssertionError` makes the script fail if results or input contents differ; it is not disabled by Python's optimized execution mode. Do not replace input validation with `assert`: validation is a required program behavior even when assertions are disabled. The `__name__` attribute merely identifies which implementation failed. Copy the exact script before editing, so the expected results remain stable when you test a defect.

### 9.4 Guided trace and debugging procedure

Use the ragged case. First validate all five cells and every row, including the trailing value 2. The result phase starts with visited zero. Row 0, column 0: visited becomes 1; value `None` triggers `continue`. Row 0, column 1: visited becomes 2; value 3 does not match. Row 1 has no cells; visited remains 2. Row 2, column 0: visited becomes 3; value 7 matches, position becomes `(2,0)`. Inner `break` stops that row. The flag implementation tests position and breaks outside; the nested-else implementation skips its inner `else` and reaches outer `break`. Neither searches later cells. The validation pass already inspected them.

| Symptom | Likely defect | Discriminating test |
|---|---|---|
| Last row's match returned instead of first | Missing outer break | duplicates |
| Wrong `visited` when missing values precede match | Increment placed after missing guard | zero or ragged |
| `NOT_FOUND` for a valid zero | Truthiness used instead of identity | zero |
| `FOUND` despite invalid suffix | Missing full validation | bool suffix or invalid late row |
| Empty input raises undefined name error | Result initialized only inside loop | empty |
| Wrong branch after empty inner row | Misplaced loop `else`/outer break | ragged or empty rows |

For a guided negative drill, remove the outer break in a separate copy of `search_flag`, then run the unchanged test list. Predict which case fails and why. Restore the code and rerun all cases. Next change `if value is None:` in the search phase only to `if not value:`; predict the failure for zero. Restore the code. The goal is not simply to get a green result: it is to demonstrate that tests detect behavior the requirements prohibit. Do not delete failing cases or change their expected outputs to match a broken program.

### 9.5 Practical evidence and complexity

Record the interpreter, command, input, predicted result, observed result, and whether the comparison passed. Save a hand-drawn or text execution trace for one success and one absence. Provide the original failing test output and repaired output for the negative drill. The validator has at most 400 cell inspections, with row and target checks in addition; the search has at most 400 inspections. The total number of cell inspections on valid input is therefore at most 800. The output and auxiliary state are bounded; the test fixture copying is a test-harness overhead, not part of either search implementation. Do not extrapolate measured elapsed time to real systems. Demonstrate a new grid not in the guided list and explain why both designs agree.

## 10. Independent programming exercises

Attempt these without a complete AI-generated solution. For each exercise, write requirements in your own words, draw or describe the control-flow paths, predict outputs, implement, run and compare. Use only bounded synthetic data. The examples below are acceptance anchors, not an exhaustive test suite. No complete solutions are supplied. Keep code and expected outputs separate; review failures without changing the oracle to fit your implementation.

### Exercise 1 — first matching value per row

**Level:** beginner/intermediate. **Prerequisites:** nested `for`, `enumerate`, `break`, loop `else`. Given a list of at most ten lists of at most ten exact integers (trusted inputs, no extra validation required), and an integer target, produce a list with one entry per row: the zero-based column of its first match, or `None` if that row has no match. Preserve row order and do not mutate input. For `[[2, 5, 5], [], [5], [9]]`, target 5, expect `[1, None, 0, None]`. Empty grid gives `[]`; `[[0,0]]` with target 0 gives `[0]`. A row containing multiple matches must yield its first. Trace one row with a hit and one without. Hint 1: the output needs exactly one entry per outer iteration. Hint 2: think about what an inner `break` and inner normal completion mean. Test a deliberate defect that stops the outer loop after a hit. Explain time O(r + N) worst case, and O(r) output storage. Evidence: independent program, four explicit cases plus a mutation-detection record.

### Exercise 2 — bounded task completion simulation

**Level:** intermediate. **Prerequisites:** `while`, `continue`, `break`, `else`. Accept a list of at most ten synthetic outcome strings, each one of `"skip"`, `"retry"`, `"success"`, `"fatal"`; reject a malformed list or invalid item before starting. Process from index zero. Every inspected item consumes one attempt, including `skip`. On success return `("SUCCESS", attempts)`; on fatal return `("FAILED", attempts)`; if the list ends without either return `("EXHAUSTED", attempts)`; invalid input returns `("INVALID", 0)`. For `["skip", "retry", "success", "fatal"]` expect `("SUCCESS", 3)`; `["retry", "fatal"]` → `("FAILED", 2)`; `[]` → `("EXHAUSTED", 0)`; `["success", "bad"]` → `("INVALID", 0)`. No network or real retry action. Hint 1: separate validation from attempts. Hint 2: put progress before any `continue`; choose a distinct outcome for the two early exits. Draw a transition diagram and test a last-attempt success. Explain why skipping an update would threaten termination. Acceptance: all status paths, no mutation, bounded attempts, no unbounded waits.

### Exercise 3 — detect duplicate sensor identifiers

**Level:** intermediate. **Prerequisites:** nested loops, list indices, comparisons and early exit. Given a trusted list of at most 30 nonempty synthetic identifier strings, compare each pair of distinct positions exactly once until the first duplicate pair is found in increasing outer index, then increasing inner index. Return the coordinate pair and comparison count, or `None` and the count when no pair matches. For `["a", "b", "a", "a"]`, expect `((0, 2), 2)`; for `["a", "b", "c"]`, expect `(None, 3)`; for `[]` or `["a"]`, expect `(None, 0)`. Hint 1: exclude self comparisons and reversed duplicates. Hint 2: the second index begins after the first. Test two identical adjacent IDs and the last possible pair. Compare your count for an absent duplicate against `n(n-1)/2`. Explain why the nested design can become expensive and why a future hash-based design might help. No requirement to implement hashing now. Evidence: trace, test table, source code and complexity explanation.

### Exercise 4 — full anomaly report, not just first failure

**Level:** integrated foundational. Given a list of up to ten lists of up to ten cells, each exact integer from 0 to 100 or `None`, report every coordinate containing a value greater than 80 and a separate count of missing cells. Validate exact types, dimensions and domain before publishing any result. Return `("OK", coordinates, missing_count)` on success or `("INVALID", [], 0)` on invalid input. For `[[81, None, 80], [], [100, 0, 82]]`, expect `("OK", [(0,0), (2,0), (2,2)], 1)`; empty grid gives `("OK", [], 0)`; `[[99], [True]]` must reject. Hint 1: unlike the guided first-match lab, you cannot use `break` on the first anomaly. Hint 2: count missing values separately and use `continue` if helpful. Test 80, 81, 100, zero, missing and invalid suffix. Compare the returned list with an independently constructed expected coordinate list and verify source data remain unchanged. Then independently change the threshold to 90 and defend the affected test boundaries. Explain O(r + N) work and O(k) result storage for k anomalies. No model inference or real monitoring deployment is involved.

### Exercise evidence template

| Field | Learner record |
|---|---|
| Exercise name, requirement and input domain | |
| Interpreter and exact command | |
| Manual pseudocode and trace | |
| Expected normal, boundary and invalid cases (where applicable) | |
| Actual outputs and comparison | |
| Deliberate defect and unchanged test that detected it | |
| Correction and regression test evidence | |
| Independent changed assumption and explanation | |
| Remaining limitations | |

If you use AI after your initial attempt, request explanation or critique rather than complete assessment answers. Record what assistance was used and independently verify every change. Reject invented execution claims and keep original expected results. Do not weaken the requirements, remove tests or substitute mocked outcomes to hide a bug. Reimplement a fresh variation without AI and explain every control transfer.

## 11. Knowledge assessment and mastery check

Answer before executing examples. Use fresh traces where possible.

1. How many cell visits occur for 4 rows and 3 columns? What if all four rows are empty?
2. Why does an inner range restart but a shared iterator may not?
3. What happens when the same variable name is used in both loop headers?
4. Which loop does an inner-body `break` exit? Which statements can still run afterward?
5. How do you stop the entire search using a coordinate as a flag?
6. What is the difference between a first-per-row search and a first-global search?
7. Does `continue` undo earlier changes to variables? What happens in `while`?
8. Why can a skipped counter update cause a nonterminating loop?
9. What is the difference between `pass` and `continue`?
10. When does `else` run on an empty `for` or a condition-false initial `while`?
11. Does an inner `break` prevent the outer `else` from running automatically?
12. Which loop receives `continue` in the inner `else` of §7?
13. Why does an exception escaping a search not prove the target is absent?
14. Why is the absence of a `while...else` clause's output insufficient evidence of success if break can signal fatal error?
15. Derive the number of distinct unordered pairs from 6 items. Why is it not 36?
16. Why must validation still inspect a suffix when the first cell matches in the lab?
17. Why does the lab count missing cells in `visited` while ignoring them in matching?
18. How would you modify the requirements to report all matches rather than just the first? What storage changes?

Self-check anchors: 1–3 concern actual iteration counts and binding; 4–6 concern control scope and result contracts; 7–9 concern state progress and no-ops; 10–14 concern normal completion versus early or abnormal exit; 15–18 concern counting, validation, metric definitions and output cost. For question 15, there are 15 distinct unordered pairs. For questions 1 and 16 distinguish cell visits from row overhead and search work from validation work. If a result is unclear, make a small counterexample and verify it.

Score each competency separately: 0 = unable to demonstrate; 1 = can demonstrate with substantial help; 2 = independently explains, implements and tests a fresh task.

| Competency | Required evidence | Learner score |
|---|---|---|
| Nested traversal | Trace a ragged grid and an empty row; explain shared iterator behavior | Not assessed |
| Break scope | Produce correct first-per-row and first-global behavior | Not assessed |
| Continue and progress | Preserve visited counts, zero values and termination in a fresh example | Not assessed |
| Pass and completion | Contrast pass/continue; demonstrate empty, break and abnormal exit cases | Not assessed |
| Search design | Independently compare flag and nested else, with matching expected results | Not assessed |
| Cost reasoning | Calculate rectangular, ragged and pair counts; separate output memory | Not assessed |
| Verification and safety | Complete independent tests, detect a defect, defend fresh work without AI | Not assessed |

Recommended lesson-level exit: all seven competencies score 2; if one fails, review the relevant section and attempt a fresh variation before reassessment. This is a proposed local learning criterion, not a replacement for the module completion gate. No learner score is preassigned. Completing the reference script does not establish independent mastery.

## 12. Curriculum handoff

The module's Transaction Classifier and Summary project can reuse nested traversal when inputs are grouped and explicit completion semantics when determining whether a scan was completed. Do not assume the existing project supports grouped input from its filename alone; follow its actual specification when available. The later data engineering, machine learning and AI engineering disciplines will reuse these patterns for batch validation and bounded evaluation, but this lesson does not implement any external production system.

Next: [File 06 — Any, All and Sorted in Control Flow](06-any-all-and-sorted-in-control-flow.md). That lesson owns collection predicate short-circuit behavior, empty predicate semantics and deterministic sorted reporting. File 07 owns pattern matching, File 08 assignment expressions, and File 09 formal loop invariants and correctness tests. Module 04 owns function interfaces and refactoring. Advanced exception handling, profiling, algorithmic data structures and distributed execution remain downstream.
