# 13 — Pure Functions and Side Effects

## 1. Learning context and purpose

| Curriculum level | Location |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C01-Programming and Computational Thinking Foundations/` |
| Module | `04-Functions-Scope-and-Functional-Programming/` |
| Subcategory | `SC04-Pure-Functions-Composition-and-Design-Verification/` |
| Previous lesson | `10-map-filter-reduce-and-sorting-with-key-functions.md` |
| Next lesson | `14-pure-functions-immutability-and-higher-order-functions.md` |

**Purpose:** Learn to separate calculations and decisions from changes to the outside world. This is a foundation for reusable business-rule functions, predictable data transformations, independently testable software, and reliable AI engineering.

**Prerequisites:** Functions, parameters, return values, local and global scope, closures, object sharing, list mutation and copying, integer arithmetic, conditionals, loops, and basic tracing. Revisit Module 02 lessons on lists and mutability and Module 04 lessons 03, 06, 11 and 12 if you cannot explain shared references or captured state. You do not need classes, advanced mathematics, a testing framework, or an AI model.

**Study sequence:** Learn the two conditions for purity → trace state → examine counterexamples → separate calculation from I/O → test a guided example → implement independent variations → defend your design.

Suggested study time: 2–3 hours, excluding remediation. Time is a planning estimate, not a mastery criterion.

### Learning objectives

By the end, you should be able to:

- Distinguish deterministic behavior from purity and explain both conditions of a pure function.
- Identify explicit inputs, hidden dependencies, return values and observable side effects.
- Explain the difference between local rebinding, private temporary mutation and mutation visible to the caller.
- Refactor a function to separate a deterministic calculation from printing, storage or external services.
- Specify a calculation contract, predict outputs, test boundaries and detect unintended input changes.
- Explain why effects are necessary and where to place them.
- Independently review and modify generated code without relying on an AI assistant.

## 2. Fundamental concepts

A function is a reusable unit of behavior. Some functions compute an answer; others perform an action; many do both. The distinction is important because a calculation can often be tested independently of the environment where it runs.

| Term | Meaning |
|---|---|
| Explicit input | Information supplied through the function's parameters. |
| Return value | The object returned to the caller when the function completes normally. |
| State | Information whose value matters at a particular point in execution. |
| External state | State outside the function's private computation, such as shared objects, mutable global settings, a clock or stored data. |
| Deterministic behavior | For the same input values, under the stated contract and fixed semantics, the same result is produced. |
| Side effect | An observable action or state change beyond producing the function's result, such as printing, mutating a caller-owned list or writing a file. |
| Pure function | A function whose result depends only on its explicit input values (and fixed semantics) and which produces no observable side effects. |
| I/O | Input/output: interaction with a user, file, database, network or another external system. |

For this lesson, purity is assessed at the function's public interface for ordinary built-in values under a documented input contract. We compare results by their meaning/value, not by physical memory addresses. Allocation, execution time and private temporary work are not automatically disqualifying effects in this practical model. An exception is part of the observable failure behavior: a deterministic rejection of invalid input can be a useful effect-free contract, but the mathematical notion of a total pure function requires a result for every input in its domain. Do not treat arbitrary exceptions, process termination or resource failure as equivalent to a successful return.

### 2.1 The two-condition test

A function must satisfy **both** conditions:

1. Same explicit input values → same result value, within the stated contract.
2. No externally observable actions or state changes other than returning that result (or reporting a defined validation failure).

A repeatable return value alone is insufficient. A function that always returns `4` but also prints a message is deterministic in its return value, yet impure.

A function may also be impure without writing anything itself. Reading mutable configuration, current time or random state introduces a hidden dependency. Two calls with identical arguments might return different results.

### 2.2 First example: calculation versus action

Run the following as a complete standalone script. Every Python example in this lesson is standalone unless explicitly stated otherwise.

```python
def double(number):
    return number * 2


def double_and_print(number):
    result = number * 2
    print("Calculated:", result)
    return result


print(double(4))
print(double_and_print(4))
```

Expected console output:

```text
8
Calculated: 8
8
```

`double(4)` binds the local parameter `number` to the supplied integer, evaluates multiplication and returns the resulting integer. It does not print. The outer `print()` displays the returned value. The entire script is effectful, but the `double` function is pure for ordinary integer inputs.

`double_and_print` performs the same calculation and additionally calls `print`. The side effect belongs to that function itself. Returning a result does not cancel the effect.

A useful reasoning principle is **referential transparency**: in a value-oriented context, replacing a pure expression with its result should preserve the program's relevant behavior. Replacing `double(4)` with `8` preserves the calculation. Replacing `double_and_print(4)` with `8` removes the message. Python also exposes object identity and mutable results; do not use this principle to claim that two separately allocated objects must be identical.

## 3. Hidden dependencies and deterministic behavior

### 3.1 Mutable global state

```python
rate_percent = 10


def hidden_tax(amount):
    return amount * rate_percent // 100


def explicit_tax(amount, rate):
    return amount * rate // 100


print(hidden_tax(1000))
rate_percent = 20
print(hidden_tax(1000))
print(explicit_tax(1000, 10))
print(explicit_tax(1000, 10))
```

Expected output:

```text
100
200
100
100
```

Both tax functions calculate a simplified integer percentage. For the nonnegative values in this demonstration, `//` rounds the result down to a whole unit. The complete validation contract appears in Section 6.

| Step | Explicit argument(s) | External `rate_percent` | Returned value |
|---|---|---|---|
| First hidden call | 1000 | 10 | 100 |
| Global assignment | — | 20 | — |
| Second hidden call | 1000 | 20 | 200 |
| First explicit call | 1000, 10 | 20 (unused) | 100 |
| Second explicit call | 1000, 10 | 20 (unused) | 100 |

The global assignment rebinds a module-level name. `hidden_tax` resolves that name at runtime. This is a read dependency, not a write by `hidden_tax`; the function nevertheless fails the explicit-input condition. `explicit_tax` receives its policy as an argument.

Not every name outside a function is automatically a problem: calling a fixed, effect-free helper or using a genuinely fixed mathematical constant can be part of the function's definition. In Python, an uppercase module name is a convention, not a guarantee that the binding cannot change.

### 3.2 Other hidden dependencies

| Operation | Problem for purity | Design alternative |
|---|---|---|
| Reading the current time | Result depends on the clock | Receive an explicit timestamp |
| Random sampling | Result depends on random state; many generators advance it | Receive the sampled value as input |
| Reading an environment variable | Configuration may change | Read and validate configuration outside |
| Reading a file or database | Content and availability may change; I/O can fail | Supply a validated snapshot |
| Reading a mutable closure | Captured state may change | Supply the current value explicitly |
| Logging or sending a request | Observable external action | Return information for a caller to log or send |
| Consuming a shared iterator | Advances its observable position | Use a bounded materialized collection or document consumption |

Passing a database connection or a random-number generator as a parameter does not make the resulting I/O or state change pure. Making a dependency explicit improves visibility, but both conditions still matter.

## 4. Input mutation and Python's object model

When Python calls a function, parameters are local names bound to the supplied objects. It does not automatically copy mutable arguments. Multiple names can refer to the same object (aliasing).

```python
def add_in_place(values, amount):
    values.append(amount)
    return values


def add_without_mutation(values, amount):
    return values + [amount]


original = [100, 200]
alias = original
changed = add_in_place(original, 50)
print(original, alias, changed is original)

original = [100, 200]
new_values = add_without_mutation(original, 50)
print(original, new_values, new_values is original)
```

Expected output:

```text
[100, 200, 50] [100, 200, 50] True
[100, 200] [100, 200, 50] False
```

### Object-reference diagram

During the first call:

```text
Caller original ──┐
Caller alias ─────┼──> list A: [100, 200]
Parameter values ─┘             |
                                | append(50)
                                v
                      list A: [100, 200, 50]
```

During the second call:

```text
Caller original ──┐
Parameter values ─┴──> list B: [100, 200]   (unchanged)

                       list C: [100, 200, 50]
                              ^
                              |
                         returned result
```

The first function mutates the shared list. The second builds a new outer list and returns it. `is` tests whether two references designate the same object; `==` compares values according to their equality semantics.

For a list of ordinary integers, the second function is a value-oriented pure transformation. Its new result is mutable, so the caller may subsequently modify it; that later change is a different operation. For nested mutable objects, list concatenation or a shallow copy shares element references. Creating a new outer list does **not** establish independent ownership of all nested data. Lesson 14 explores immutable design and copying trade-offs in more depth.

### 4.1 Local assignment is not necessarily an effect

```python
def total_positive(values):
    total = 0
    for value in values:
        if value > 0:
            total += value
    return total


def doubled_values(values):
    result = []
    for value in values:
        result.append(value * 2)
    return result


numbers = [3, -2, 4]
print(total_positive(numbers))
print(doubled_values(numbers))
print(numbers)
```

Expected output:

```text
7
[6, -4, 8]
[3, -2, 4]
```

`total` is private local state. Each addition computes an integer and rebinds the local name. `result.append` mutates a list created privately inside the function; the mutation does not affect caller-owned data. Both functions have pure value-oriented interfaces for lists of ordinary integers with no concurrent modifications.

Avoid the overgeneralization that every assignment or method call is impure. Ask which object is changed, who can observe it, and whether the returned result depends on hidden state.

### 4.2 Classification summary

| Function behavior | Deterministic return? | Observable side effect? | Pure? |
|---|---|---|---|
| Return `number * 2` for integer input | Yes | No | Yes |
| Return `number * 2` and print | Yes | Yes | No |
| Read mutable global rate | Not guaranteed | No write by function | No |
| Append to caller-owned list | May depend on prior list state | Yes | No |
| Build a private result list | Yes, by value | No | Yes, under the contract |
| Return current time | Not guaranteed | May involve I/O | No |
| Send an API request | Not guaranteed | Yes | No |

These classifications assume normal execution with the stated built-in input types. User-defined objects can execute arbitrary methods during operations such as `+`, equality or iteration. Syntax alone is not proof of purity; consider what called code actually does.

## 5. Why separate computation from I/O?

A software system must interact with the world to be useful. Purity is a design tool, not an obligation to eliminate all state.

A simple architecture separates the **calculation core** (decisions and transformations) from the **I/O boundary** (obtaining data and carrying out actions). The boundary can read data, validate it, invoke the core, display or save the result, and handle failures. The core should not independently obtain policy, print messages or perform remote writes.

```text
External input / configuration
            |
            v
  I/O boundary: obtain data
            |
            v
 Calculation core: validate and compute
            |
            v
  I/O boundary: present or persist result
            |
            v
    External output / action
```

The arrows show data flow, not a guarantee of delivery or successful storage.

Benefits: easier unit tests, predictable failures, reuse in different interfaces, fewer shared-state bugs, and clearer code review. Effects have distinct operational requirements: a database write may require authorization and recovery; an output statement can fail; an API may time out. A correct calculation does not imply successful delivery.

## 6. Guided practical exercise — refactor a tax calculator

**Difficulty:** beginner to intermediate. **Goal:** move output and policy selection out of a calculation while preserving the intended result. This is synthetic training logic, not a real tax rule.

### 6.1 Requirements and contract

Compute a tax amount in whole minor currency units. For this exercise, one rupee equals 100 paise. Use a nonnegative integer amount and an integer percentage from 0 through 100 inclusive. Round down to the nearest whole paise. Limit amounts to 100,000,000 paise for the lab.

- Input: `amount_paise`, `rate_percent`, both exactly built-in `int` (reject `bool`).
- Output: nonnegative integer tax in paise.
- Wrong input type: raise `TypeError`.
- Out-of-range integer: raise `ValueError`.
- Do not read external state, mutate input, print, write files or make network calls inside the calculation.
- The caller handles presentation and may choose the rate.

Python's `bool` is a subclass of `int`; the exact-type check is a deliberate contract choice. Other integer-like types are not accepted. Integer arithmetic avoids binary floating-point representation error for these inputs. The chosen rounding and maximum are educational policies, not general financial requirements.

Formula:

`tax_paise = (amount_paise × rate_percent) // 100`

For 12,345 paise at 5%, the product is 61,725. Dividing by 100 gives 617.25 paise, so the agreed rounding policy returns 617 paise.

### 6.2 Before refactoring

The following prototype accepts only assumed-valid inputs and mixes calculation, mutable policy and display. It is intentionally incomplete, not the reference implementation.

```python
rate_percent = 5


def calculate_and_display_tax(amount_paise):
    tax = amount_paise * rate_percent // 100
    print("Tax:", tax, "paise")
    return tax


calculate_and_display_tax(12345)
```

Expected output: `Tax: 617 paise`

Changing the module-level rate changes the result. The message is also unavoidable whenever the calculation is called.

### 6.3 Design before implementation

Pseudocode:

```text
FUNCTION calculate_tax(amount_paise, rate_percent):
    IF either input is not exactly a built-in integer:
        REPORT type error
    IF amount is outside [0, 100000000]:
        REPORT value error
    IF rate is outside [0, 100]:
        REPORT value error
    product = amount_paise * rate_percent
    RETURN floor(product / 100) using integer division

CALLER:
    SELECT synthetic amount and rate
    tax = calculate_tax(amount, rate)
    DISPLAY tax
```

Flowchart:

```text
Start
  |
  v
Both inputs exact integers? -- No --> TypeError --> Stop
  | Yes
  v
Both inputs within bounds? -- No --> ValueError --> Stop
  | Yes
  v
Multiply and divide with //
  |
  v
Return integer tax --> Stop
```

Preconditions for successful calculation: valid types and ranges. Postconditions: integer output between zero and the original amount inclusive; no mutation or output from the core. Because `0 <= rate <= 100`, the unrounded product divided by 100 lies between zero and the amount, and rounding down preserves those bounds. All steps are finite, with no loops.

### 6.4 Complete guided implementation

Save this code as `tax_demo.py` in a disposable local learning directory. Do not add it to the curriculum project tree.

```python
def calculate_tax(amount_paise, rate_percent):
    """Return whole-paise tax for a bounded nonnegative amount."""
    if type(amount_paise) is not int or type(rate_percent) is not int:
        raise TypeError("amount and rate must be integers")

    if not 0 <= amount_paise <= 100_000_000:
        raise ValueError("amount outside allowed range")

    if not 0 <= rate_percent <= 100:
        raise ValueError("rate outside allowed range")

    return amount_paise * rate_percent // 100


def display_tax(amount_paise, rate_percent):
    tax = calculate_tax(amount_paise, rate_percent)
    print(f"Tax: {tax} paise")


if __name__ == "__main__":
    display_tax(12_345, 5)
```

Expected output:

```text
Tax: 617 paise
```

The `if __name__ == "__main__":` guard runs the demonstration when this file is executed as a script, but not when it is imported normally for tests. Python functions use `def`, indented bodies and `return` as in the preceding lessons. `raise` signals failure instead of silently computing with invalid data. Exception-handling details belong to the later error-handling lessons; for now, recognize the error type and the reason.

Trace for `calculate_tax(12345, 5)`:

| Step | Evaluation | Result |
|---|---|---|
| Bind arguments | `amount_paise = 12345`, `rate_percent = 5` | Local parameter bindings |
| Check types | Both exactly `int` | Pass |
| Check amount | `0 <= 12345 <= 100000000` | True |
| Check rate | `0 <= 5 <= 100` | True |
| Multiply | `12345 * 5` | 61725 |
| Floor divide | `61725 // 100` | 617 |
| Return | `617` | Caller receives integer |

The core neither prints nor uses a global rate. `display_tax` is deliberately effectful. If displaying the answer fails, that is a boundary failure, not an error in the formula.

### 6.5 Predict, execute and verify

Use a local standard Python 3 environment; the teaching baseline is Python 3.12. Record your actual version. Run commands in your own scratch directory:

```sh
python --version
python tax_demo.py
```

On systems where `python` is not the Python 3 executable, use `python3` or the Windows launcher `py -3`. No package installation, API keys, administrator privileges, network or paid resources are needed.

Write your expected outcomes before execution.

| Amount (paise) | Rate (%) | Expected | Reason |
|---:|---:|---|---|
| 1000 | 10 | 100 | Ordinary case |
| 12345 | 5 | 617 | Fractional paise rounds down |
| 0 | 25 | 0 | Zero amount |
| 1 | 1 | 0 | Smallest positive amount |
| 450 | 0 | 0 | Zero rate |
| 450 | 100 | 450 | Upper rate |
| 100000000 | 100 | 100000000 | Upper amount and rate |
| -1 | 10 | `ValueError` | Negative amount |
| 100000001 | 10 | `ValueError` | Excess amount |
| 100 | -1 | `ValueError` | Negative rate |
| 100 | 101 | `ValueError` | Excess rate |
| True | 10 | `TypeError` | Boolean is excluded |
| 100 | "5" | `TypeError` | String is excluded |

Save the following separate scratch script as `check_tax.py` beside `tax_demo.py`. It uses `unittest`, `contextlib` and `io` from the standard library. Treat the framework syntax as a guided verification tool; the later verification lessons cover test design in more detail.

```python
import io
import unittest
from contextlib import redirect_stdout, redirect_stderr

from tax_demo import calculate_tax, display_tax


class TaxChecks(unittest.TestCase):
    def test_normal_and_boundary(self):
        cases = [
            (1000, 10, 100),
            (12345, 5, 617),
            (0, 25, 0),
            (1, 1, 0),
            (450, 0, 0),
            (450, 100, 450),
            (100_000_000, 100, 100_000_000),
        ]
        for amount, rate, expected in cases:
            with self.subTest(amount=amount, rate=rate):
                self.assertEqual(calculate_tax(amount, rate), expected)

    def test_invalid_ranges(self):
        for amount, rate in [
            (-1, 10), (100_000_001, 10), (100, -1), (100, 101)
        ]:
            with self.subTest(amount=amount, rate=rate):
                with self.assertRaises(ValueError):
                    calculate_tax(amount, rate)

    def test_invalid_types(self):
        for amount, rate in [(True, 10), (100, "5"), (2.0, 10), (100, False)]:
            with self.subTest(amount=amount, rate=rate):
                with self.assertRaises(TypeError):
                    calculate_tax(amount, rate)

    def test_repeatability_and_no_console_output(self):
        stdout = io.StringIO()
        stderr = io.StringIO()
        with redirect_stdout(stdout), redirect_stderr(stderr):
            first = calculate_tax(12_345, 5)
            second = calculate_tax(12_345, 5)

        self.assertEqual(first, 617)
        self.assertEqual(second, 617)
        self.assertEqual(stdout.getvalue(), "")
        self.assertEqual(stderr.getvalue(), "")

    def test_boundary_display(self):
        stdout = io.StringIO()
        with redirect_stdout(stdout):
            display_tax(12_345, 5)
        self.assertEqual(stdout.getvalue(), "Tax: 617 paise\n")


if __name__ == "__main__":
    unittest.main()
```

Run:

```sh
python -m unittest -v check_tax
```

Expected result: five test methods pass (with additional subcases); the runner reports `OK`. Elapsed time varies. `assertEqual` compares observed and independently calculated expected values; `assertRaises` checks the specified error type. Output capture checks console behavior only, not every possible side effect. It temporarily redirects process-global streams; use it in these sequential local tests, not as a concurrency-safe mechanism.

A test suite provides evidence, not a proof of purity across all environments. Inspect the source for hidden dependencies and effects as well. Never replace production input checks with `assert`: assertions may be disabled under optimization.

### 6.6 Verify input preservation separately

The tax function accepts immutable integers, so input-list preservation is not meaningfully tested by repeating that function. Use a list transformation as a separate check.

```python
def add_without_mutation(values, amount):
    return values + [amount]


original = [100, 200]
snapshot = original.copy()
first = add_without_mutation(original, 50)
second = add_without_mutation(original, 50)

print(original == snapshot)
print(first == second)
print(first is original)
print(first)
```

Expected output:

```text
True
True
False
[100, 200, 50]
```

The snapshot is suitable for a flat list of integers. A shallow snapshot can conceal nested mutations because it shares nested objects; use independently built expected nested values when relevant. The example tests return-value equality and input preservation separately.

### 6.7 Resource considerations and debugging

The tax calculation uses a fixed number of operations on bounded integers, so its time and auxiliary space are constant relative to this bounded lab input domain. For unbounded Python integers, arithmetic cost depends on operand size; do not generalize the bound to arbitrary precision.

The list example copies `n` element references into a new outer list; for a built-in list, work and extra result storage grow linearly with `n`. This is an algorithmic expectation, not a measured benchmark or universal implementation guarantee. Use at most 100 synthetic items in these exercises.

If a test fails:

1. Record the expected value and actual value/error.
2. Recalculate from the contract, not from the implementation.
3. Trace argument binding, type and range guards, multiplication and division.
4. Inspect any global reads, prints and mutations.
5. Correct the smallest responsible change.
6. Rerun all normal and negative cases. Do not alter a correct expected value merely to make a test pass.

Safety: use only synthetic data; never run the exercise against actual invoices, accounts or services. Keep files in your own scratch directory and remove only the files you created if no longer needed. Do not execute unrelated AI-suggested commands. Stop if a script unexpectedly requests credentials, network access or elevated permissions.

**Guided deliverables:** hand-written trace, both scratch scripts, version and command record, actual test output, list-preservation evidence, and a short explanation of why the core is pure and the display is not.

**Acceptance:** all documented cases match, both console streams are silent for the tested core calls, repeated results agree, the list input remains unchanged, and you can explain why tests alone do not prove purity.

## 7. Independent practice — do not request solutions yet

For each task, write the contract and expected results before coding. Use only synthetic data, standard Python and bounded inputs. Record actual output separately. Complete the implementation without AI; the hints are intentionally incomplete.

### Exercise A — fixed delivery fee (beginner)

**Goal:** design a pure function using explicit policy input.

Implement `delivery_fee(order_paise, threshold_paise, fee_paise)`.

- Accept exactly built-in integers from 0 to 100,000,000; reject other types with `TypeError` and out-of-range values with `ValueError`.
- Return zero when the order is at least the threshold; otherwise return the fee.
- Do not read external state or display anything inside the function.

Representative cases: `(4999, 5000, 300)` → `300`; `(5000, 5000, 300)` → `0`; `(0, 0, 300)` → `0`; `(-1, 5000, 300)` → `ValueError`; `(True, 5000, 300)` → `TypeError`.

Decompose into validation, threshold decision and return. Hint 1: consider equality at the threshold. Hint 2: put printing in the caller. Sketch pseudocode before coding. Add a zero-fee case and a second invalid-type case. Trace both branches. Explain the finite, bounded operation count.

**Evidence and acceptance:** code, prewritten expected cases, actual results, two identical calls, no console output, and an explanation of the boundary rule. No complete reference solution is supplied.

### Exercise B — normalize a batch (intermediate)

**Goal:** practice input preservation and private local state.

Implement `clean_labels(labels)` for an exact built-in list containing up to 100 exact built-in strings, each at most 40 Unicode code points (as counted by len()). Strip surrounding whitespace and lowercase each string; discard labels that become empty. Preserve order and duplicates. Return a new list. Reject inputs whose type is not exactly `list` or elements whose type is not exactly `str` with `TypeError`; reject excessive lengths with `ValueError`. Do not mutate the input, print or read configuration.

Representative cases:

| Input | Expected result |
|---|---|
| `["  Cat ", "", " DOG", "cat"]` | `["cat", "dog", "cat"]` |
| `[]` | `[]` |
| `["   "]` | `[]` |
| `["ok", 4]` | `TypeError` |
| A list of 101 empty strings | `ValueError` |

Hint 1: create a private accumulator. Hint 2: perform validation before each transformation. Hint 3: verify both the returned content and the original list, even after rejection of an invalid element.

Design the loop on paper, trace the accumulator, and write a test for the upper length bound and a second for overlong strings. Reason about work in terms of the number of labels and total characters; the limits bound the lab workload. Do not silently sort or deduplicate.

**Evidence and acceptance:** implementation, trace, normal/empty/invalid cases, unchanged input on success and failure, no shared result list across calls, and an explanation of why local `append` can be acceptable.

### Exercise C — diagnose and separate effects (intermediate)

**Goal:** debug a deterministic-looking function with shared state.

Read this intentionally flawed code without running it first.

```python
discount = 10


def record_discount(amount, history):
    saved = amount * discount // 100
    history.append(saved)
    print("Saved:", saved)
    return saved


history = []
print(record_discount(1000, history))
discount = 20
print(record_discount(1000, history))
print(history)
```

Predict every line of output and the final list. Identify the hidden dependency, input mutation and console effect.

Then independently refactor into a calculation and an effectful caller. The calculation must accept exactly two built-in integers: amount from 0 to 100,000,000 and percentage from 0 to 100; use the rounding and error rules from the guided tax contract. The caller may append each calculated value to a caller-owned history and display it deliberately. Preserve the two valid historical values and message order for the supplied scenario.

Hint 1: identify everything the old function reads or changes. Hint 2: pass policy explicitly. Hint 3: test the calculation without the history list or console.

**Evidence and acceptance:** predicted/actual trace, before/after code, tests for repeatability, zero, upper rate and invalid input, and separate evidence of intended caller effects. Explain which responsibilities moved and why. No corrected implementation is supplied.

## 8. Engineering trade-offs and misconceptions

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Pass policy explicitly | Predictable results; easy scenario testing | Additional parameters; need clear interface |
| Return new collection | Preserves caller-owned outer collection | Allocation and copying; nested sharing remains |
| Use private local accumulator | Efficient, understandable iteration | Must ensure it is not shared externally during construction |
| Deliberately mutate owned data | Can avoid expensive copying | Requires a clear ownership contract and careful tests |
| Keep I/O separate | Logic can be verified without live systems | Boundary failures still require tests and handling |

Common mistakes:

- Calling every deterministic function pure, even when it logs or mutates.
- Assuming that reading a global is harmless because no assignment occurs inside the function.
- Assuming that functions receive copies of all arguments.
- Assuming that returning a new outer list copies all nested values.
- Avoiding all local variables or loops in the name of purity.
- Assuming a `lambda` is inherently pure or a `def` inherently impure.
- Believing all functions must be pure. Useful applications need deliberate effects.
- Confusing one successful test with a proof; unknown input types and untested execution paths matter.
- Adding a cache, timestamp or logging inside a previously pure calculation without checking whether the public behavior or hidden state has changed.

Use pure logic where rules and transformations are naturally independent of the world. Use clearly named effectful functions when interacting with storage, users, devices or external systems. Do not force a functional style where it obscures ownership or requirements.

## 9. Industry applications

| Domain | Calculation or decision core | Effectful boundary |
|---|---|---|
| Software and backend engineering | Validate a quantity; calculate a fee | Receive HTTP input; persist an order |
| Data engineering | Normalize records; compute a quality rule | Read and write data |
| DevOps/SRE | Classify a supplied metric against a threshold | Fetch metrics; send alerts |
| ML engineering | Apply a fixed preprocessing rule to a supplied sample | Load datasets, model artifacts or configuration |
| MLOps | Compare evaluation metrics against explicit release policy | Update a registry; launch a deployment |
| Generative AI | Validate a local request schema; calculate a token budget from supplied counts | Call a model API; record usage |
| Agentic AI | Decide whether a proposed action meets an explicit policy | Request approval; execute an authorized action |
| AI infrastructure | Estimate a quota decision from supplied capacity and workload | Query infrastructure; allocate resources |

These are architectural examples, not implementations of those systems. Real ML inference is not necessarily deterministic, even with fixed inputs, due to sampling, mutable model state, hardware and runtime behavior. Do not claim purity merely because an API returns a value.

### Module project connection

For `Projects/01-reusable-business-rule-function-library.md`, reuse the pattern: small rule functions with explicit arguments, documented error behavior, independent expected cases and no unintended effects. Keep user interaction outside the rules. This lesson prepares you for that project; complete its remaining prerequisites before attempting the full specification. Later stages add formal testing, packaging, concurrency, security and operational reliability.

## 10. AI-assisted coding verification and evidence

If you use AI after attempting a task independently:

1. Supply only synthetic examples and the exact input/output contract.
2. Explain and trace your manual solution before requesting critique.
3. Inspect every proposed change for hidden globals, mutation, I/O, changed rounding and altered validation.
4. Retain your original expected cases. Add an unseen boundary/negative case independently.
5. Run the tests yourself; do not accept an assistant's unsupported claim that tests passed.
6. Reject deleted or weakened tests. Explain a defect and modify the function yourself with AI disabled.

Record the following for each exercise:

| Evidence item | What to record |
|---|---|
| Environment | OS, Python executable/version, dependencies (standard library only here) |
| Contract | Input types, ranges, assumptions, units and expected failures |
| Predictions | Hand-written output and expected state before running |
| Execution | Command, actual output, test status and mismatch explanation |
| Review | Hidden-state and mutation checks; any deliberate effects |
| Independent work | Whether AI was used, changes you made, your own explanation |
| Limitations | Tests not run, environments not checked, assumptions not verified |

## 11. Knowledge assessment and mastery

Answer without looking back at the lesson:

1. What two conditions define a pure function in the practical model?
2. Can a function with a deterministic return value be impure? Give your own example.
3. What is a hidden dependency? Why is a mutable global rate a problem?
4. What is the difference between `values.append(x)` on a parameter and local reassignment?
5. Why can mutation of a freshly created private list be compatible with a pure interface?
6. What can go wrong if a shallow copy contains nested lists?
7. Why is passing a database connection not sufficient to make a database operation pure?
8. What does capturing console output establish, and what does it not establish?
9. Explain why a real application cannot eliminate all effects.
10. How would you separate a calculation from an external action in a machine learning or AI system?

### Mastery checkpoint

Mark the following only after producing evidence:

- [ ] Explain purity, deterministic returns, hidden dependencies and side effects in your own words.
- [ ] Correctly predict the guided examples and explain differences between values and object identity.
- [ ] Implement and run the guided calculator and all verification cases.
- [ ] Verify caller-owned list preservation using an independently chosen input.
- [ ] Complete exercises A, B and C without AI implementation assistance.
- [ ] Demonstrate a previously unseen boundary and negative case.
- [ ] Identify and fix a deliberate mutation or hidden-state defect without weakening tests.
- [ ] Explain the calculation/I/O boundary and its trade-offs.
- [ ] Record actual results, limitations and any AI usage accurately.

If you cannot satisfy an item, revisit its relevant section and repeat the exercise with different input. Do not mark mastery merely because the code runs.

**Next lesson:** `14-pure-functions-immutability-and-higher-order-functions.md` develops immutable data design, reuse through higher-order functions and copying trade-offs. The current lesson intentionally stops before detailed composition, assertion methodology and the full refactoring checklist, which are owned by lessons 15–17.
