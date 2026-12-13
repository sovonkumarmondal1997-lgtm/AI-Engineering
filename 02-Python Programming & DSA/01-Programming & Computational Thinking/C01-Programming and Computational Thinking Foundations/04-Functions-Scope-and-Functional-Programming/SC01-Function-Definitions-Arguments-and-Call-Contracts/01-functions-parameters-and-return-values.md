# 01 — Functions, Parameters, and Return Values

| Curriculum level | Location |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC01-Function-Definitions-Arguments-and-Call-Contracts |
| Position | Module 01/26 · Category 268/309 |
| Level | Foundational |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose and learning objectives

So far you have learned to represent data, calculate expressions, select branches and repeat operations. A function lets you give a name to a useful piece of behavior and invoke it wherever that behavior is needed. It provides a boundary between the code that requests a computation and the code that implements it.

This lesson establishes the foundation for reusable business rules, data transformations, validation routines and testable interfaces. By the end, you should independently be able to:

- Define and call an ordinary Python function with zero, one or several required parameters.
- Distinguish a definition, a function object, a parameter, an argument, a call and a returned result.
- Trace argument evaluation, local name binding, body execution and transfer of control back to the caller.
- Distinguish printing from returning, including implicit `None` and early returns.
- Design a small function with one clear responsibility and an explicit input/output contract.
- Predict, implement, test and debug functions using normal, boundary and invalid inputs.

### 1.1 Prerequisites and readiness

You should be able to use a terminal and Python interpreter, create a `.py` file, read indentation, bind names to values, evaluate arithmetic and comparisons, use integers, booleans and tuples, and trace `if` and `for` statements. Revise the following modules if necessary:

- Module 01 — Computational Thinking and Program Design: decomposition, input–process–output, preconditions, postconditions and debugging.
- Module 02 — Python Core Language and Data Types: names and objects, numeric values, tuple unpacking, `None` and console output.
- Module 03 — Control Flow and Iteration: branch coverage, loop termination and tracing.

Before continuing, predict the result of `3 * (4 + 2)`, explain what `None` means, and trace a loop that adds the integers in `[2, 4, 6]`. If you cannot explain any step, review that topic and repeat with different inputs.

**Study sequence:** read → predict by hand → run the example → explain discrepancies → implement a variation without assistance → test → defend your choices.

## 2. Why functions exist

Suppose an application calculates the total number of items in several orders. Without a function, the same calculation can appear repeatedly:

```python
order_a = 3 * 4
order_b = 5 * 2
print(order_a, order_b)
```

Expected output:

```text
12 10
```

This is simple, but when a rule changes, duplicated implementations may become inconsistent. Name the operation instead:

```python
def total_items(boxes, items_per_box):
    return boxes * items_per_box


print(total_items(3, 4), total_items(5, 2))
```

Expected output:

```text
12 10
```

The multiplication has one implementation. The calls provide different inputs. A future rule change can be made in that one place and verified against all supported cases.

A function is not inherently faster than duplicated code. Calls introduce some runtime overhead; the primary benefit here is abstraction, reuse, readability and testability. Do not create functions merely to reduce line count. Extract a function when its responsibility and interface have a useful meaning.

## 3. Fundamental vocabulary

| Term | Meaning | Example |
|---|---|---|
| Function | A callable object representing behavior | The object bound to `total_items` |
| Definition | Statement establishing a user-defined function | `def total_items(boxes, items_per_box):` |
| Function name | Identifier bound to the function object | `total_items` |
| Parameter | A named input slot in the definition | `boxes` |
| Argument | A value supplied by an expression at a call site | `3` in `total_items(3, 4)` |
| Call | Expression invoking a callable | `total_items(3, 4)` |
| Body | Indented statements belonging to the function | `return boxes * items_per_box` |
| Caller | Code that requests execution of the function | `count = total_items(3, 4)` |
| Return value | Result object delivered to the caller on normal completion | Integer `12` |
| Local name | Name belonging to the current function invocation | `boxes` during a call |
| Contract | Agreed inputs, output, assumptions and failure behavior | Nonnegative integer counts produce a nonnegative integer |
| Side effect | An observable action other than returning a result | Writing text to the terminal |

A function can accept no arguments, return no meaningful result, or perform an action. Even when no meaningful result is needed, an ordinary function that finishes normally returns an object: `None`. A function can also terminate by raising an exception or fail to terminate; it does not always return normally.

## 4. Defining and calling functions

### 4.1 Syntax

```text
def function_name(parameter_one, parameter_two):
    statements
    return result_expression
```

This is a syntax illustration, not a runnable program.

- `def` begins a function definition.
- Choose a descriptive lowercase name with underscores, such as `total_items`.
- Put the parameter names in parentheses; use empty parentheses if there are none.
- End the header with a colon and indent the body consistently (four spaces is the convention).
- Use `return` when the caller needs a result.

The statements inside the body must form a valid Python block. `pass` can act as a placeholder, but it is not a finished computation.

### 4.2 A function with two parameters

```python
def total(a, b):
    return a + b


first = total(4, 6)
second = total(0, 0)
third = total(-2, 5)
print(first, second, third)
```

Expected output:

```text
10 0 3
```

The function is defined once and called three times. For the first call, `a` receives the object representing `4` and `b` receives the object representing `6`. The expression `a + b` evaluates to `10`, and the caller binds `first` to the returned object.

This example assumes integer inputs. Python does not automatically enforce that assumption merely because the parameters are named `a` and `b`. For example, addition of two strings has different behavior. A real interface must specify the domain of accepted values.

### 4.3 Zero and one parameter

```python
def default_batch_size():
    return 32


def double(value):
    return value * 2


print(default_batch_size())
print(double(7))
print(double(default_batch_size()))
```

Expected output:

```text
32
14
64
```

The nested call is evaluated first because the outer call needs its result as an argument. The batch size is illustrative, not a recommended universal setting for ML systems.

### 4.4 Definition is not invocation

```python
print("before definition")


def announce():
    print("inside function")


print("after definition")
announce()
print("after call")
```

Expected output:

```text
before definition
after definition
inside function
after call
```

When Python reaches an ordinary `def` statement like this one, it creates a function object and binds the function name to it. It does not immediately execute the indented body. The body runs when the function is called.

`announce` refers to the function object; `announce()` invokes it. Accidentally omitting the parentheses is a common error when you want a result rather than a function reference.

Defaults, decorators, annotations, generator functions and asynchronous functions introduce additional behavior. They are outside this lesson's ordinary-function execution model.

## 5. How function execution works internally

Python source is interpreted according to Python's language semantics. In CPython, the implementation compiles source into code objects containing bytecode and executes them using its interpreter. A function object associates executable code with context needed for execution. Do not equate a Python function call with a single CPU instruction or assume that Python locals have a fixed physical memory layout.

For an ordinary successful call:

1. Evaluate the callable expression and argument expressions.
2. Bind the provided argument objects to the corresponding parameter names.
3. Begin the function body in a new execution context (conceptually a call frame).
4. Evaluate statements in the body. Local names track values for that invocation.
5. Evaluate the return expression, or use `None` when the body completes without an explicit result.
6. Resume the caller and use or discard the returned object.

For the simple required positional parameters in this lesson, arguments are matched in order. Missing or extra arguments raise `TypeError` before the body starts. A failure evaluating an argument can also prevent the body from starting.

### 5.1 Execution trace

```python
def calculate_units(packs, units_per_pack):
    units = packs * units_per_pack
    return units


number_of_packs = 3
answer = calculate_units(number_of_packs + 1, 5)
print(answer)
```

Expected output:

```text
20
```

| Step | Caller state | Function-local state | What happens |
|---|---|---|---|
| 1 | `calculate_units` → function | No active call | Definition executes |
| 2 | `number_of_packs = 3` | No active call | Caller binds a name |
| 3 | Arguments evaluate to `4`, `5` | Not yet entered | Evaluate expressions |
| 4 | Caller awaits result | `packs = 4`, `units_per_pack = 5` | Bind parameters |
| 5 | Caller awaits result | `units = 20` | Execute multiplication |
| 6 | Result `20` available | Call completes | Return result |
| 7 | `answer = 20` | No active call | Bind and print answer |

```text
Caller: calculate_units(4, 5)
             |
             v
       Function invocation
       packs ---------> integer 4
       units_per_pack -> integer 5
             |
       units = 4 * 5
             |
       return units
             |
             v
Caller: answer --------> integer 20
```

The arrows represent name-to-object bindings, not physical addresses. Parameter names are local names bound to the supplied objects; Python does not automatically clone those objects. Rebinding a parameter does not rebind the caller's variable. Mutating a shared mutable object is a different operation, covered in File 03.

### 5.2 Local names are separate per invocation

```python
def increase(value):
    value = value + 1
    return value


original = 10
changed = increase(original)
print(original, changed)
```

Expected output:

```text
10 11
```

`value` is rebound to a result object inside the call. `original` remains bound to `10`. The next call has its own local bindings. This model is sufficient for the current examples; detailed scope, lifetime and captured references belong to SC02.

## 6. Returning results versus printing results

### 6.1 The distinction

```python
def display_total(a, b):
    print(a + b)


def compute_total(a, b):
    return a + b


displayed = display_total(2, 3)
computed = compute_total(2, 3)
print(displayed)
print(computed * 2)
```

Expected output:

```text
5
None
10
```

`display_total` writes `5` to the terminal and implicitly returns `None`. `compute_total` returns `5` without displaying it. The caller can multiply the returned value, store it in a collection, pass it to another function or test it.

In the interactive REPL, a bare expression can display its non-`None` value automatically. A script does not automatically print the result of an expression statement. Do not confuse this REPL convenience with output from a function.

| Question | `print(value)` | `return value` |
|---|---|---|
| Main purpose | Display text | Deliver a result |
| Ends the current function? | No | Yes, for the ordinary examples here |
| Can the caller reuse the supplied value? | Not via the return of `print` | Yes |
| Return of the operation | `print` normally returns `None` | Function returns the expression's object |

### 6.2 Explicit, implicit and empty return

```python
def explicit_none():
    return None


def empty_return():
    return


def implicit_none():
    pass


print(explicit_none() is None)
print(empty_return() is None)
print(implicit_none() is None)
```

Expected output:

```text
True
True
True
```

`None` is a specific Python object, not zero, an empty string or the absence of a return object. A meaningful result should be returned explicitly on every successful path. If `None` is part of a contract, callers should handle it deliberately.

### 6.3 Returning early and returning on every path

```python
def stock_status(quantity):
    if quantity < 0:
        return "invalid"
    if quantity == 0:
        return "empty"
    return "available"


print(stock_status(-1))
print(stock_status(0))
print(stock_status(3))
```

Expected output:

```text
invalid
empty
available
```

Once a return statement is reached, subsequent ordinary body statements are not executed. A `finally` cleanup clause, when present, may execute before control leaves; exception and cleanup semantics are taught later.

The branches above handle three mutually exclusive integer cases. The invalid case has a documented result, not an accidental `None`.

### 6.4 Returning more than one piece of information

Python returns one object per normal call. That object can contain several values, such as a tuple.

```python
def split_minutes(total_minutes):
    hours = total_minutes // 60
    minutes = total_minutes % 60
    return hours, minutes


duration = split_minutes(125)
hours, minutes = duration
print(duration)
print(hours, minutes)
```

Expected output:

```text
(2, 5)
2 5
```

For nonnegative integer input, `total_minutes = 60 * hours + minutes`, with `0 <= minutes < 60`. A tuple is a single result object. The caller can unpack it into two names. The example assumes its stated domain; it does not validate external input.

## 7. Designing a function contract before writing code

A function contract describes what a caller can rely on. Think of the function as a small component with a public boundary.

| Contract element | Question |
|---|---|
| Responsibility | What single operation does it perform? |
| Inputs | Which parameters, types, units and valid ranges? |
| Preconditions | What must be true before the computation? |
| Processing | Which rule converts inputs into results? |
| Output and postconditions | What is returned, and what guarantees hold? |
| Invalid inputs | How is failure communicated? |
| Side effects | Does it change external state, print or write data? |

### 7.1 Worked design: calculate invoice subtotal in paise

**Problem:** compute the subtotal of one product line from a unit price in integer paise and an integer quantity. Exclude tax, discounts, shipping and currency conversion. Integer paise avoids binary floating-point rounding for this restricted arithmetic.

**Contract:**

- `unit_price_paise`: exact integer from 0 through 1,000,000 inclusive.
- `quantity`: exact integer from 0 through 1,000 inclusive.
- Result: exact integer subtotal in paise for valid inputs; `None` for unsupported types or out-of-range inputs.
- Boolean values are rejected: `True` and `False` are not legitimate business quantities even though Python's `bool` is a subclass of `int`.
- The function neither prompts the user nor displays output; no external state changes.
- Zero is a valid result and must not be treated as failure.
- Limits are illustrative local business constraints, not universal financial policy.

Pseudocode:

```text
FUNCTION invoice_subtotal(unit_price_paise, quantity)
    IF either input is not an exact integer
        RETURN missing-result marker (None)
    IF price or quantity is outside its allowed interval
        RETURN missing-result marker (None)
    RETURN unit_price_paise multiplied by quantity
END FUNCTION
```

Flowchart:

```text
Start call
    |
Are both inputs exact integers? -- No --> Return None
    | Yes
Are both within allowed bounds? -- No --> Return None
    | Yes
Multiply price by quantity
    |
Return integer subtotal
```

First write your expected results, independently of the implementation:

| Price (paise) | Quantity | Expected result |
|---|---|---|
| 1250 | 4 | 5000 |
| 0 | 4 | 0 |
| 1250 | 0 | 0 |
| 1000000 | 1000 | 1000000000 |
| -1 | 4 | `None` |
| 1250 | -1 | `None` |
| 1000001 | 1 | `None` |
| 1 | 1001 | `None` |
| `"1250"` | 4 | `None` |
| 1250 | `True` | `None` |

### 7.2 Guided implementation and verification

**Difficulty:** foundational to intermediate. **Prerequisites:** integer multiplication, `type`, identity comparison, `if`, Boolean operators, `None`.

Create `invoice_lab.py` inside a new personal practice folder outside the curriculum tree. The following complete demonstration is for guided learning only.

```python
def invoice_subtotal(unit_price_paise, quantity):
    if type(unit_price_paise) is not int or type(quantity) is not int:
        return None

    if not 0 <= unit_price_paise <= 1_000_000:
        return None

    if not 0 <= quantity <= 1_000:
        return None

    return unit_price_paise * quantity


cases = [
    (1250, 4, 5000),
    (0, 4, 0),
    (1250, 0, 0),
    (1_000_000, 1_000, 1_000_000_000),
    (-1, 4, None),
    (1250, -1, None),
    (1_000_001, 1, None),
    (1, 1001, None),
    ("1250", 4, None),
    (1250, True, None),
]

passed = 0
for price, quantity, expected in cases:
    actual = invoice_subtotal(price, quantity)
    if type(actual) is type(expected) and actual == expected:
        passed += 1
    else:
        print("FAIL:", price, quantity, expected, actual)

print("Passed:", passed, "/", len(cases))
```

Expected output:

```text
Passed: 10 / 10
```

The exact-type checks are deliberate in this contract; they reject booleans, floats and strings rather than silently converting them. This is not a general rule that every Python interface must reject subclasses.

Trace `invoice_subtotal(1250, 4)`: both types are valid, both ranges are valid, and multiplication gives 5000 paise (₹50). Trace `invoice_subtotal(1250, True)`: the type check rejects the Boolean before arithmetic. No multiplication occurs on that path.

### 7.3 Independent variation of the guided lab

Without copying the implementation, change the requirement: the function now accepts a third parameter representing a fixed packaging charge in paise, added once per order line, even if the quantity is zero. Accept exact integers in the range 0–500 for this charge. Keep all previous limits. Return `None` for invalid inputs.

Write your own pseudocode, implement in `invoice_variation.py`, and construct at least eight independently calculated cases, including:

| Inputs: price, quantity, packaging | Expected |
|---|---|
| 1250, 4, 100 | 5100 |
| 1250, 0, 100 | 100 |
| 0, 0, 0 | 0 |
| 1000000, 1000, 500 | 1000000500 |
| 1250, 4, 501 | `None` |
| 1250, 4, `False` | `None` |

Add at least two novel cases of your own. First hint: extend the input contract before changing the formula. Second hint: keep validation before calculation.

**Acceptance:** all supplied and novel cases match both expected type and value; explain why the fee is not multiplied by quantity, and why zero remains valid. Submit your source, predictions, run output and explanation of any corrections. No solution is provided for this variation.

## 8. Debugging common function mistakes

The following fragments are deliberately faulty or incomplete. Read each independently; do not concatenate them into a single script.

| Faulty fragment | Symptom | Investigation and correction |
|---|---|---|
| `def double(x)` | `SyntaxError` | Header needs a colon |
| Unindented body after `def` | `IndentationError` | Indent the function body |
| `result = total` | Stores function, not computed total | Supply parentheses and required arguments |
| `total(4)` for `def total(a, b)` | `TypeError` | Compare call arguments with parameters |
| `total(4, 5, 6)` for the same definition | `TypeError` | Remove unintended extra argument |
| `print(a + b)` as the only body statement when result is needed | Caller receives `None` | Return the computation |
| Return only inside one branch | Other paths may produce `None` | Trace all supported input paths |
| Using `if result:` to detect failure | Valid result `0` is treated as failure | For the invoice contract use `result is None` |
| `return` at script top level | `SyntaxError` | Return belongs inside a function |

### 8.1 Debugging a missing return path

```python
def label_score(score):
    if score >= 50:
        return "pass"


print(label_score(80))
print(label_score(40))
```

Expected output (demonstrates a logic defect):

```text
pass
None
```

If the contract requires `"pass"` or `"fail"` for every integer score in 0–100, the second branch is missing. Correct that behavior:

```python
def label_score(score):
    if score >= 50:
        return "pass"
    return "fail"


print(label_score(80))
print(label_score(49))
print(label_score(50))
print(label_score(0))
```

Expected output:

```text
pass
fail
pass
fail
```

The corrected example assumes the score already satisfies the stated precondition. The case 50 tests the exact decision boundary. Add invalid-input handling only if the contract specifies it.

When a call fails, read the exception type and last relevant traceback line, verify the definition, inspect argument values and types, trace the branch actually entered, and rerun both the failing case and earlier successful cases. Never fix a failure by changing the expected result to match incorrect behavior.

## 9. Reuse, separation of responsibilities and trade-offs

Business logic is usually easier to test when separated from display and input handling. In the following demonstration the calculation and presentation responsibilities are distinct.

```python
def count_successful_jobs(statuses):
    count = 0
    for status in statuses:
        if status == "success":
            count += 1
    return count


def format_report(count):
    return f"Successful jobs: {count}"


statuses = ["success", "failed", "success"]
count = count_successful_jobs(statuses)
print(format_report(count))
print(count_successful_jobs([]))
```

Expected output:

```text
Successful jobs: 2
0
```

The calculation accepts a list of valid status strings (`"success"` or `"failed"` in this exercise); the empty list is allowed. The formatting function accepts a nonnegative count. No function here validates an untrusted list, modifies it or performs external I/O. The caller prints the formatted result.

For `n` list entries and bounded-length strings, counting visits each entry once: O(n) time and O(1) auxiliary space in the conventional bounded-word model. This excludes the input list, counts only fixed local storage and assumes the count fits a machine word. Python integers can grow; exact bit-level costs depend on their size. The invoice example has fixed input bounds and a bounded number of operations, so its time and extra space are O(1) over its stated domain; unbounded integer multiplication is not constant in operand bit length.

Do not infer measured speed or memory consumption from complexity notation. No benchmarking is necessary for this lesson. Avoid unnecessary function calls inside a hot loop only after measuring a real workload. Correctness and clarity come first.

### 9.1 Engineering applications

| Discipline | Example responsibility of a function |
|---|---|
| Software / backend engineering | Calculate an order subtotal from validated fields |
| Data engineering | Convert a valid source record into a normalized representation |
| DevOps / SRE | Count failed jobs or classify a synthetic log record |
| ML / MLOps | Convert an input feature using a documented transformation |
| Generative AI / agents | Check a proposed tool action against an explicit allowlist |
| AI infrastructure | Compute a synthetic usage estimate from input counts |

These are conceptual mappings, not complete production systems. A real tool authorization function must be part of an independently enforced authorization architecture; a cost function must use verified rates, units and billing rules; production ML transformations require consistent training and serving behavior. Such details belong to later modules.

## 10. Practical work: run safely and record evidence

Use a local, non-privileged Python environment with synthetic data. No installation, credentials, external requests, cloud resources or third-party dependencies are required.

In a terminal, from your personal practice directory, run one of the following command pairs, depending on your installed interpreter:

```bash
python3 --version
python3 invoice_lab.py
```

On Windows, if using the Python launcher and an installed 3.12 interpreter:

```powershell
py -3.12 --version
py -3.12 invoice_lab.py
```

If `python` is your configured interpreter, use it consistently instead. Verify the version before running. The lesson uses ordinary Python 3.12-compatible syntax; record your actual version and platform. Do not install packages from an unfamiliar source or use `eval`/`exec` to process user inputs. Do not paste genuine financial records, tokens or credentials into examples or AI tools.

Before executing, write expected outputs. Compare observed outputs with them. A printed test summary is evidence only when you actually run the script and retain the inputs and results.

## 11. Independent programming and assessment

Complete these tasks without AI-generated implementations. You may consult your notes and the relevant language documentation after making a genuine first attempt. Each task uses exact integers unless specified otherwise.

### Exercise A — Predict and trace (beginner)

For the following complete program, write the output and a trace of both calls before running it.

```python
def adjust(value):
    updated = value + 3
    return updated


first = adjust(4)
second = adjust(first * 2)
print(first, second)
```

Explain what would happen if you changed the last line of the function to `print(updated)`. Do not run that mutation until you have predicted the behavior.

**Acceptance:** correctly identify argument expressions, local parameter bindings, returned objects and caller state. Record the output, any exception type in the mutation and why the original behaves differently. Hint: evaluate the argument expression before entering the call.

### Exercise B — Implement a storage-capacity rule (beginner/intermediate)

Design `remaining_slots(capacity, used)` for a synthetic inventory system. Inputs must be exact integers in 0–10,000; `used` cannot exceed `capacity`. Return the unused capacity as an integer, or `None` for invalid inputs. Do not print inside the function.

| Input | Expected result |
|---|---|
| 100, 40 | 60 |
| 100, 100 | 0 |
| 0, 0 | 0 |
| 0, 1 | `None` |
| 10001, 0 | `None` |
| 100, -1 | `None` |
| 100, 2.5 | `None` |
| `True`, 0 | `None` |

Write a contract, a short pseudocode description, implementation and a test loop. Add at least two novel cases (one invalid and one valid). Hint 1: validate types first. Hint 2: identify the relation that must hold between used and capacity.

**Acceptance:** all cases pass with correct result types; no hidden global input, no state mutation, no console output in the function; explain why `0` and `None` differ. For fixed bounded inputs, explain the constant number of operations.

### Exercise C — Return a summary (intermediate)

Implement `summarize_jobs(statuses)` for a list of at most 100 status strings. Each status must be either `"success"` or `"failed"`. Return a tuple `(successful_count, failed_count)`; return `None` for an invalid outer type, excessive length or invalid element. Accept the empty list. For this exercise require exact built-in list and string types.

| Input | Expected result |
|---|---|
| `["success", "failed", "success"]` | `(2, 1)` |
| `[]` | `(0, 0)` |
| `["failed"]` | `(0, 1)` |
| `["unknown"]` | `None` |
| `["success", 1]` | `None` |
| `"success"` | `None` |

Add length-100 and length-101 cases. Preserve the input list. Validate the outer type and length before iterating. During the loop, each valid item contributes to exactly one counter. Hint: trace both counters for a three-item list.

**Acceptance:** correct tuple shape and integer element types; invalid cases return `None`; input unchanged; no print inside; on valid inputs the sum of counts equals list length. Explain termination and linear scanning time in the number of inspected items (the cap bounds the total work). Do not provide a complete solution until after your own attempt.

### Exercise D — Refactor and defend (intermediate)

A reporting script repeats the arithmetic `processed - failed` for several synthetic workloads. Extract a function `successful_count(processed, failed)` with exact integer inputs in 0–1000 inclusive and `failed <= processed`. Return a nonnegative integer or `None` for invalid inputs. Keep displaying output outside the function.

Representative inputs: `(10, 2)` → `8`, `(10, 10)` → `0`, `(0, 0)` → `0`, `(2, 3)` → `None`, `(-1, 0)` → `None`, `("10", 2)` → `None`.

**Deliverables and acceptance:** original and refactored scripts, hand-derived test cases (include 1000, 1001 and a Boolean), comparison of valid outputs, and a brief explanation of why extracting the function improves testability. Explain why the function should not silently correct an invalid count. Do not add libraries or classes.

## 12. Connection to the Module 04 project

The module project `Projects/01-reusable-business-rule-function-library.md` will combine small rules into a reusable interface. This lesson supplies the basic building block: a named computation with an explicit contract and predictable returned result. Use one of Exercises B–D as a local rehearsal, not as a claim that the project has been completed.

Later lessons teach argument styles, shared objects, scope, higher-order operations, pure functions, composition, assertions and refactoring. The stage-level rule-based risk review engine and validation library are downstream applications; do not attempt their full implementations until the relevant prerequisites and project contracts are available.

## 13. AI-assisted coding verification

For the independent exercises:

1. Derive the contract, pseudocode, and expected cases yourself.
2. Implement and run the first version without AI assistance.
3. If you later consult AI, ask for an explanation or review of your own code, not a replacement implementation.
4. Check every suggested change against the original contract. Preserve the independently derived test oracle.
5. Add a novel case the reviewer has not seen. Reproduce all tests locally and reject any suggestion that weakens validation or removes failures.
6. Close the AI tool and explain the implementation line by line; make a small requirement change and test it unaided.

AI suggestions, test outputs it claims to have seen and generated code are not evidence of your execution or mastery. Do not expose private repository files, credentials or personal data.

## 14. Knowledge check

Answer in your own words before referring back to the lesson.

1. What is the difference between a parameter and an argument?
2. What happens when Python executes a simple `def` statement?
3. What happens when you refer to a function without parentheses?
4. In what order are argument expressions evaluated and the body executed?
5. Why does a function that only calls `print` return `None`?
6. Why is a return value useful in a second computation?
7. Can a function return zero as a valid result? How can a caller distinguish it from `None`?
8. Why does `return hours, minutes` return one object rather than two independent objects?
9. What happens if a required argument is missing?
10. Why does the invoice contract reject `True`? Is that a universal Python requirement?
11. Why is it useful to specify valid inputs before implementing a function?
12. Why does a loop that scans a list of `n` bounded-length status strings have O(n) time under the stated assumptions?
13. When is a reusable function preferable to duplicating logic? When could an extraction add needless complexity?

## 15. Mastery gate and evidence

The following is a lesson self-check, not the module's official completion gate.

- [ ] Explain the six main steps of the call lifecycle in your own words.
- [ ] Trace a two-call example without using the interpreter first.
- [ ] Write a zero-, one- and multi-parameter function from a blank file.
- [ ] Demonstrate normal, explicit-empty and implicit-`None` returns.
- [ ] Complete the guided lab and the independent variation, including invalid-type and boundary checks.
- [ ] Complete Exercises A–D unaided and verify novel cases, not only supplied examples.
- [ ] Repair a missing return path and demonstrate that the original failing case and prior passing cases now pass.
- [ ] Explain the relationship between a contract, validation, the result and the caller.
- [ ] Defend a function's responsibility, input constraints and resource assumptions.
- [ ] Reimplement one rule or adapt one requirement without AI.

Record the following evidence for each exercise: date, Python version and platform, your source filename or revision identifier, contract, predicted cases, actual stdout or exception type, test summary, defect and correction history, remaining limitations and whether AI was used. Do not fill observed results before running. Store only synthetic data.

If any mandatory item is missing, revisit the corresponding section, try a new problem, and repeat verification. Proceed only when you can explain and modify your own implementation without assistance.

## 16. Summary and next lesson

- `def` establishes a function object; a call executes ordinary function behavior.
- Parameters are local names; arguments supply objects through the call.
- `return` provides a result for the caller. Printing serves a different purpose.
- Ordinary normal completion without a result expression yields `None`.
- Small, clearly contracted functions support reuse, independent verification and maintainability.

Next: `02-function-arguments-defaults-and-docstrings.md` — positional and keyword arguments, default values and documented call interfaces.
