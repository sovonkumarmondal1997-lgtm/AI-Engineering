# 02 — Function Arguments, Defaults, and Docstrings

| Curriculum level | Location |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC01-Function-Definitions-Arguments-and-Call-Contracts |
| Position | Module 02/26 · Category 269/309 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose and learning objectives

In the previous lesson, you learned to define functions, supply arguments, receive results and establish an input/output contract. Now you will learn how to design the **calling interface** of a function so that other programmers can use it correctly without reading its implementation every time.

Consider a price-calculation function. It needs the price and quantity, but most orders do not have a discount. Should every caller supply `0` explicitly? Should a caller have to remember which number represents price and which represents quantity? What if the price is measured in rupees in one component and paise in another? A clear signature, carefully selected defaults, and accurate documentation solve different parts of these problems.

After completing this lesson, you should be able to:

- Distinguish a parameter declaration from a positional or keyword argument at a call site.
- Read a function signature and identify required parameters and parameters with defaults.
- Predict which value each parameter receives in ordinary function calls, including mixed calls.
- Explain when default expressions are evaluated and distinguish omission from explicitly passing `None`, zero, or another value.
- Diagnose syntax errors, call-binding errors and violations of application-level input contracts.
- Write useful one-line and multi-line docstrings, documenting units, supported values, return behavior, errors and side effects.
- Discover an interface using `help()`, `__doc__` and introductory signature inspection.
- Design, test and independently modify a small function with optional arguments while preserving its existing contract.

### 1.1 Prerequisites and readiness

Revise `01-functions-parameters-and-return-values.md` if you cannot explain the difference between returning a value and printing it. You also need the earlier modules' integer arithmetic, strings, `None`, boolean conditions, name binding, program tracing and basic error recognition.

Before studying further, sketch a function that multiplies price by quantity. Identify its inputs, output unit, and what happens if the quantity is negative. Predict how `multiply(3, 4)` differs from a function definition. No advanced exception handling, decorators, type annotations, package installation or object-oriented programming is required. The examples introduce simple `raise` and `try`/`except` only as bounded contract-verification tools; full exception engineering belongs later.

**Learning sequence:** understand → predict → trace → run → compare → modify independently → test → defend.

## 2. The function interface as an engineering contract

A function's interface is what its caller needs to know. Its implementation is how it achieves the result. A contract includes more information than a function name: accepted inputs, meanings, valid ranges, required and optional arguments, output semantics, and observable side effects or errors.

```text
Caller
  |
  | Arguments: quantities, values, explicit options
  v
+------------------------------------------------+
| Function interface: name, signature, contract   |
+------------------------------------------------+
  | Bind arguments to parameters
  v
  Function body: validate -> calculate -> return
  |
  v
Returned result or raised exception
```

This is a conceptual flow, not a physical memory diagram. A caller does not need to know the internal calculation steps if the contract is reliable. Conversely, an attractive interface cannot compensate for an incorrect implementation.

| Term | Meaning | Example |
|---|---|---|
| Parameter | Name declared by a function | `quantity` |
| Argument | Value supplied through a call | `3` in `calculate(3)` |
| Positional argument | Argument matched by position | `calculate(3, 250)` |
| Keyword argument | Argument matched using a parameter name | `calculate(quantity=3, unit_price=250)` |
| Required parameter | Must receive a value from the caller in this lesson's ordinary signatures | `quantity` |
| Parameter with a default | Can receive its stored default when omitted | `discount=0` |
| Signature | Callable's parameter interface, including order, kinds and defaults; annotations may also be represented | `(quantity, unit_price, discount=0)` |
| Docstring | Documentation attached to a function via its first string-literal statement | `"""Return the total price in paise."""` |

The examples in this lesson use ordinary positional-or-keyword parameters. Some Python interfaces intentionally restrict argument kinds; the dedicated File 05 covers those restrictions. In casual conversation, programmers may include the function name when writing a signature. Python's inspection tools display the parameter signature separately from the name.

## 3. Positional arguments

A positional argument supplies a value without naming the corresponding parameter. For the ordinary signatures used here, Python associates these values with parameters from left to right.

### Demonstration D01 — Order determines meaning

```python
# D01
def rectangle_area(width, height):
    return width * height


def remaining_stock(current_stock, sold):
    return current_stock - sold


print(rectangle_area(4, 6))
print(remaining_stock(20, 3))
print(remaining_stock(3, 20))
```

Expected output:

```text
24
17
-17
```

The first function happens to give the same result if its two values are reversed because multiplication is commutative. The stock calculation does not. This stock example has no validation and is only a demonstration of argument order; it is not a safe inventory update. Validated inventory behavior belongs to a more complete contract.

Why positional arguments are useful: they are concise and natural for a small number of unmistakable inputs. They become risky when several parameters share a type or when a caller cannot infer their meaning from the values. A wrong order can be syntactically valid and produce a plausible but incorrect result. This is a logical error, not necessarily an interpreter error.

## 4. Keyword arguments

A keyword argument makes the target parameter explicit at the call site using `name=value`. It is not an assignment to the caller's variable with the same name. The ordinary parameter names are part of the interface callers may depend on.

### Demonstration D02 — Named arguments and mixing styles

```python
# D02
def remaining_stock(current_stock, sold):
    return current_stock - sold


print(remaining_stock(current_stock=20, sold=3))
print(remaining_stock(sold=3, current_stock=20))
print(remaining_stock(20, sold=3))

sold = 99
print(remaining_stock(current_stock=20, sold=3))
print(sold)
```

Expected output:

```text
17
17
17
17
99
```

Notice that all four calls bind `current_stock` to `20` and `sold` to `3`. The final output demonstrates that spelling the keyword `sold` does not assign `3` to the caller's own `sold` name.

| Call style | Suitable use | Trade-off |
|---|---|---|
| All positional | A short, conventional calculation | May conceal meaning or order mistakes |
| All keyword | Several domain parameters, units or configuration options | More typing; depends on the names remaining stable |
| Mixed | Essential inputs by position and meaningful options by keyword | Must obey the binding rules and team conventions |

For the ordinary explicit calls taught here, write positional arguments before keyword arguments. Unpacking has additional rules that are deferred to File 04.

### Demonstration D03 — Keyword order versus expression evaluation order

```python
# D03
def label(value):
    print("evaluate", value)
    return value


def subtract(left, right):
    return left - right


print(subtract(right=label(2), left=label(9)))
```

Expected output:

```text
evaluate 2
evaluate 9
7
```

The call evaluates the argument expressions in the written order, then associates the resulting values with the named parameters. Thus, the mathematical operation is `9 - 2`, not `2 - 9`. Avoid writing unnecessarily side-effectful argument expressions in real programs because they make execution harder to reason about. This demonstration prints deliberately to reveal evaluation order.

## 5. Default parameter values

A default supplies a value when the caller omits a particular parameter. It allows a single function interface to support a common case and explicit variations. It does not constrain which types or values a caller may pass.

### Demonstration D04 — A configurable display label

```python
# D04
def format_label(name, prefix="INFO", separator=": "):
    return prefix + separator + name


print(format_label("ready"))
print(format_label("ready", "WARN"))
print(format_label("ready", separator=" | "))
print(format_label("ready", prefix="", separator=""))
```

Expected output:

```text
INFO: ready
WARN: ready
INFO | ready
ready
```

| Call | `name` | `prefix` | `separator` |
|---|---|---|---|
| `format_label("ready")` | `"ready"` | `"INFO"` (default) | `": "` (default) |
| `format_label("ready", "WARN")` | `"ready"` | `"WARN"` | `": "` (default) |
| `format_label("ready", separator=" | ")` | `"ready"` | `"INFO"` (default) | `" | "` |
| `format_label("ready", prefix="", separator="")` | `"ready"` | `""` | `""` |

A default is not automatically selected because a value is false or empty. In the final call, both empty strings are supplied intentionally and therefore remain empty.

### 5.1 Required parameters come before defaulted ordinary parameters

In an ordinary parameter list of the kind used here, after a parameter receives a default, the following parameters must also have defaults. Write `def format_label(name, prefix="INFO"):` rather than putting a required ordinary parameter after a defaulted one. File 05 will introduce keyword-only parameters, which have different ordering rules.

### Demonstration D05 — Definition-time evaluation

```python
# D05
base_timeout = 10


def get_timeout(seconds=base_timeout):
    return seconds


base_timeout = 30
print(get_timeout())
print(get_timeout(30))
print(get_timeout())
```

Expected output:

```text
10
30
10
```

Trace:

| Step | `base_timeout` | Stored default for `seconds` | Result |
|---|---:|---:|---|
| Initial assignment | 10 | Not created yet | — |
| Execute the `def` statement | 10 | 10 | Function created |
| Rebind `base_timeout` | 30 | 10 | — |
| Call without an argument | 30 | 10 | 10 |
| Call with `30` | 30 | 10 | 30 |
| Call without an argument again | 30 | 10 | 10 |

The default expression is evaluated when Python executes the function definition, not whenever the parameter is omitted. More precisely, it is evaluated each time that particular `def` statement executes. An explicit override supplies a value for that invocation; it does not replace the stored default. This is not a dynamic timeout configuration mechanism.

Use simple immutable defaults such as integers, strings, booleans or `None` for now. Mutable objects as defaults can retain changes across calls; the detailed explanation, object-sharing trace and correction patterns belong to `03-argument-binding-object-sharing-and-mutable-defaults.md`.

### Demonstration D06 — Missing is not the same as false or None

```python
# D06
def retry_limit(max_attempts=3):
    return max_attempts


print(retry_limit())
print(retry_limit(0))
print(retry_limit(None))
print(retry_limit(max_attempts=False))
```

Expected output:

```text
3
0
None
False
```

This deliberately unvalidated function shows binding only. A real retry policy would define whether each of these values is allowed and enforce the contract before scheduling any work. `None` is an ordinary object, not a request to substitute a different default automatically. If a function explicitly defines `None` to mean "choose a value later", that is an application design decision and must be documented. The function body must implement it.

## 6. Reading a signature and diagnosing calls

### 6.1 A mechanical binding model for this lesson

For ordinary functions with explicit positional and keyword arguments (without unpacking), reason through these steps:

1. Identify the function and its signature.
2. Evaluate the argument expressions in the written order.
3. Match positional values from the beginning of the parameter list.
4. Match keyword values to corresponding parameter names; reject unknown names or repeated bindings.
5. Fill remaining parameters with stored defaults where available. Reject missing required values and excess positional values.
6. If binding succeeds, execute the function body. Input validation is a separate responsibility.
7. Return the result or propagate an exception.

This model explains valid and invalid calls but does not prescribe the exact ordering of diagnostic messages when more than one error is present. Argument expressions can themselves fail or perform side effects before the function body starts.

Use this signature for a manual trace: `estimate(units, unit_cost, fee=0)`.

| Call | `units` | `unit_cost` | `fee` | Outcome |
|---|---:|---:|---:|---|
| `estimate(2, 100)` | 2 | 100 | 0 | Valid binding |
| `estimate(2, 100, 10)` | 2 | 100 | 10 | Valid binding |
| `estimate(unit_cost=100, units=2)` | 2 | 100 | 0 | Valid binding |
| `estimate(2, unit_cost=100, fee=10)` | 2 | 100 | 10 | Valid binding |
| `estimate(2)` | 2 | Missing | — | `TypeError` |
| `estimate(2, 100, units=4)` | Conflicting | 100 | — | `TypeError` |
| `estimate(2, 100, tax=10)` | 2 | 100 | — | `TypeError` |
| `estimate(2, 100, 10, 5)` | — | — | — | `TypeError` |

### Demonstration D07 — Binding errors versus domain errors

```python
# D07
def estimate(units, unit_cost, fee=0):
    print("body entered")
    return units * unit_cost + fee


try:
    estimate(2)
except TypeError:
    print("missing argument")

try:
    estimate(2, 100, units=4)
except TypeError:
    print("duplicate binding")

try:
    estimate(2, 100, tax=10)
except TypeError:
    print("unknown keyword")

try:
    estimate(2, 100, 10, 5)
except TypeError:
    print("too many arguments")

print(estimate(-2, 100))
```

Expected output:

```text
missing argument
duplicate binding
unknown keyword
too many arguments
body entered
-200
```

The first four calls do not enter the body. The last enters it because `-2` is a valid argument binding. The negative total is a domain problem if negative units are prohibited. Python cannot infer this rule from a name such as `units`. A production interface must check domain requirements explicitly.

The exception handlers above let the demonstration continue after each deliberate failure. They catch the expected exception type, not every exception. You will learn structured exception handling later. Do not copy broad exception suppression into application code.

### 6.2 Syntax errors are different

The following are deliberately invalid source fragments, shown as text so you do not accidentally run them alongside a valid example:

```text
estimate(units=2, 100)
estimate(units=2, units=3, unit_cost=100)
def estimate(fee=0, units):
    return units + fee
```

The first has a plain positional argument following a keyword argument; the second repeats an explicit keyword in the same call; the third places a required ordinary parameter after a defaulted one. Each is rejected as a `SyntaxError` when compiled. These differ from the runtime duplicate binding `estimate(2, 100, units=4)`.

When experimenting with deliberately invalid syntax, put each fragment in a separate disposable file, or inspect it as text. Do not put it in the same script as the working exercises. Exact error wording can vary across Python versions.

## 7. Docstrings: documentation that follows the interface

A function docstring is a string literal placed as the first statement inside the function body. Python normally makes it available as the function's `__doc__` attribute. Use it to explain the externally relevant behavior instead of merely repeating the function header. Triple double quotes are the conventional style; they are not required for every string literal by the grammar.

### Demonstration D08 — A useful one-line docstring

```python
# D08
def minutes_to_seconds(minutes):
    """Return the number of seconds for an integer number of minutes."""
    return minutes * 60


print(minutes_to_seconds(5))
print(minutes_to_seconds.__doc__)
```

Expected output:

```text
300
Return the number of seconds for an integer number of minutes.
```

This minimal example assumes integer minutes; it does not enforce the input type or sign. A documented precondition and an enforced precondition are different. A one-line docstring is suitable for an uncomplicated helper if the remaining contract is obvious or documented at its owning interface. If callers need to know specific constraints and failures, document them more explicitly.

### Demonstration D09 — Docstring versus comment versus other string

```python
# D09
def double(value):
    """Return twice the supplied numeric value."""
    # Multiplication implements the calculation in one step.
    return value * 2


def misplaced(value):
    result = value * 2
    "This is not the function docstring."
    return result


print(double.__doc__)
print(misplaced.__doc__)
```

Expected output:

```text
Return twice the supplied numeric value.
None
```

Comments explain relevant implementation decisions to source readers. Docstrings describe the interface and can be retrieved at runtime or processed by documentation tools. A string appearing after another statement is not the ordinary function docstring. Run examples without Python's `-OO` optimization option, which can remove docstrings. Neither a comment nor a docstring enforces input constraints automatically.

### 7.1 Multi-line docstrings for domain functions

A useful multi-line docstring begins with a concise action-oriented summary, followed by a blank line and further details. For this curriculum, use simple `Args:`, `Returns:`, and `Raises:` headings when the interface needs them; these are a readable convention, not special Python syntax. Other teams may use different styles. Choose one consistent convention in a project.

Document parameter names, expected types, units and permissible ranges; which arguments are optional and why; what the result means; failures callers should expect; and whether the function modifies data, prints, writes a file or performs another observable action. Do not promise behavior the implementation does not provide. If no relevant side effects occur, say so where useful.

A docstring is not a substitute for a descriptive name, a clear signature, or tests. Avoid inaccurate claims such as "always succeeds", vague language such as "processes things", and documentation of unstable implementation details. If a function changes, review its docstring and tests in the same change.

## 8. Discovering an interface without reading its implementation

### Demonstration D10 — Inspect a function

```python
# D10
from inspect import signature


def format_label(name, prefix="INFO"):
    """Return a text label using the given prefix and name."""
    return prefix + ": " + name


print(signature(format_label))
print(format_label.__doc__)
```

Expected output:

```text
(name, prefix='INFO')
Return a text label using the given prefix and name.
```

`inspect` is part of the standard library; this single import retrieves a callable's signature for inspection. No installation is required. Here `signature()` receives the function object itself, not a returned string from calling `format_label`. Some other callables cannot be inspected in the same way; we restrict this exercise to ordinary Python functions.

In the same script or an interactive Python session where the definition exists, run `help(format_label)`. The displayed text should contain the function name, the parameters, the default prefix and the documentation summary. The exact formatting, module label and pager behavior depend on the execution environment. The following command is an interactive exploration, not an exact output promise: if a pager appears, exit it according to its interface (often `q`).

```python
# D11


def format_label(name, prefix="INFO"):
    """Return a text label using the given prefix and name."""
    return prefix + ": " + name


help(format_label)
```

A signature can reveal the parameter names and defaults but not whether a quantity is measured in bytes, items, or kilograms. That meaning comes from the contract. Later lessons cover type annotations and more advanced interface design. Even with annotations, runtime validation is not automatic.

## 9. Guided practical exercise — Discounted price in paise

**Associated lesson:** File 02, Module 04. **Difficulty:** foundational/intermediate. **Prerequisites:** File 01; integer arithmetic, modulo and floor division, boolean conditions, early validation, and basic console execution. **Goal:** design a discoverable and testable price function with one optional argument, explicit units, correct rounding, and documented failures.

### 9.1 Problem statement and functional contract

A synthetic shop needs a function that calculates a discounted order price. The default policy is zero discount. Callers can specify a whole-number discount percentage. The function returns integer paise, never rupees or a float. In this exercise, discounts are rounded down to whole paise before subtracting them from the subtotal. This rounding policy is an educational design choice, not a legal, tax or accounting convention.

| Contract element | Requirement |
|---|---|
| Function | `discounted_price(unit_price_paise, quantity, discount_percent=0)` |
| Unit price | Exact built-in integer, 0–1,000,000 paise inclusive |
| Quantity | Exact built-in integer, 1–1,000 inclusive |
| Discount | Exact built-in integer, 0–100 inclusive; default 0 |
| Output | Nonnegative integer paise, at most 1,000,000,000 |
| Wrong input type | Raise `TypeError` |
| Out-of-range integer | Raise `ValueError` |
| Validation order | Check types first in parameter order, then ranges in parameter order |
| Side effects | None: no console output, file operations, network calls, or caller-data mutation |
| Non-goals | Taxes, shipping, currency conversion, floating-point prices, real payment processing |

The exact integer restriction deliberately excludes booleans, because `True` and `False` should not silently represent monetary values or quantities. This rule also excludes custom integer subclasses. A more general production contract might make a different choice.

### 9.2 Input–process–output and algorithm

Inputs are three parameter values after binding. Processing validates the inputs, computes subtotal, computes the rounded-down discount and subtracts it. Output is the integer total. The three inputs are bounded, so the calculation has fixed-size integer operands under this contract. The result lies between zero and the subtotal because the discount percentage is between zero and one hundred.

- Subtotal = unit price × quantity.
- Discount in paise = floor(subtotal × discount percent / 100).
- Final price = subtotal − discount in paise.

Use integer `//` rather than converting a floating-point division to an integer. For the allowed nonnegative operands, floor division produces the specified rounded-down integer discount.

```text
PROCEDURE discounted_price(price, quantity, percent = 0)
    FOR each input in (price, quantity, percent)
        IF its exact type is not integer: RAISE TypeError
    IF price outside allowed range: RAISE ValueError
    IF quantity outside allowed range: RAISE ValueError
    IF percent outside allowed range: RAISE ValueError
    subtotal = price * quantity
    discount = (subtotal * percent) FLOOR_DIVIDE 100
    RETURN subtotal - discount
END PROCEDURE
```

```text
Start -> Bind arguments / use default if omitted
           |
           v
         Types valid? -- no --> TypeError
           | yes
           v
         Ranges valid? -- no --> ValueError
           | yes
           v
         subtotal -> rounded discount -> return total -> End
```

The flowchart assumes a valid call shape. If binding fails, the function body is never entered. The algorithm terminates after a fixed number of checks and operations. No loops depend on user-supplied counts.

### 9.3 Hand-derived expected examples

Write the expected values before running the code. Keep the rounding-sensitive examples separate from easy multiples of 100.

| Unit price | Quantity | Discount | Subtotal | Discount in paise | Total |
|---:|---:|---:|---:|---:|---:|
| 250 | 3 | Omitted (0%) | 750 | 0 | 750 |
| 250 | 3 | 10% | 750 | 75 | 675 |
| 101 | 1 | 10% | 101 | 10 | 91 |
| 101 | 1 | 1% | 101 | 1 | 100 |
| 1 | 1 | 99% | 1 | 0 | 1 |
| 250 | 3 | 100% | 750 | 750 | 0 |
| 0 | 3 | 10% | 0 | 0 | 0 |
| 1000000 | 1000 | 0% | 1000000000 | 0 | 1000000000 |

For `(101, 1, 10)`, the raw discount is 10.1 paise, so round down to 10 paise; the result is 91 paise. Rounding the final price instead would yield 90 paise if rounded down, which is a different policy. Neither policy should be silently substituted for the other.

### 9.4 Reference implementation and guided checks

Save this standalone example as a disposable `discount_demo.py` in a personal practice directory, not inside the official curriculum tree. Read it line by line before execution.

```python
# D12
def discounted_price(unit_price_paise, quantity, discount_percent=0):
    """Return the discounted order price in integer paise.

    Args:
        unit_price_paise: Exact int from 0 to 1_000_000, in paise.
        quantity: Exact int from 1 to 1_000, in items.
        discount_percent: Exact int from 0 to 100, default 0.

    Returns:
        The subtotal minus the discount rounded down to whole paise.

    Raises:
        TypeError: If any input is not an exact built-in int.
        ValueError: If any integer input is outside its allowed range.

    This function has no external side effects.
    """
    for value in (unit_price_paise, quantity, discount_percent):
        if type(value) is not int:
            raise TypeError("all inputs must be integers, excluding bool")

    if not 0 <= unit_price_paise <= 1_000_000:
        raise ValueError("unit price out of range")
    if not 1 <= quantity <= 1_000:
        raise ValueError("quantity out of range")
    if not 0 <= discount_percent <= 100:
        raise ValueError("discount out of range")

    subtotal = unit_price_paise * quantity
    discount_paise = subtotal * discount_percent // 100
    return subtotal - discount_paise


print(discounted_price(250, 3))
print(discounted_price(250, 3, discount_percent=10))
print(discounted_price(quantity=1, unit_price_paise=101,
                       discount_percent=10))
print(discounted_price(250, 3, 100))
print(discounted_price(0, 3, 10))
print(discounted_price(250, 3))
```

Expected output:

```text
750
675
91
0
0
750
```

The final call confirms that the previous override did not alter the default. The `print` calls are part of the demonstration caller, not part of the function. Use `help(discounted_price)` in the same session or append the call temporarily to your practice script. Compare its displayed signature and documentation with the contract table. Check that it describes the unit and the rounding rule and names the exceptions accurately.

### 9.5 Guided verification — tests should reject wrong implementations

The following block continues D12; append it to the same script. This uses explicit checks instead of relying on `assert`, because detailed assertion engineering belongs to File 16. The simple exception handlers isolate the expected failures. Do not change expected results merely to make the code pass.

```python
# D13 — requires the discounted_price definition from D12
for actual, expected in (
    (discounted_price(250, 3), 750),
    (discounted_price(250, 3, discount_percent=10), 675),
    (discounted_price(101, 1, 10), 91),
    (discounted_price(101, 1, 1), 100),
    (discounted_price(1, 1, 99), 1),
    (discounted_price(250, 3, 100), 0),
    (discounted_price(0, 3, 10), 0),
    (discounted_price(1_000_000, 1_000), 1_000_000_000),
    (discounted_price(250, 3), 750),
):
    if type(actual) is not int or actual != expected:
        raise AssertionError("incorrect price result")

try:
    discounted_price(250, 0)
except ValueError:
    pass
else:
    raise AssertionError("zero quantity must fail")

try:
    discounted_price(250, 3, None)
except TypeError:
    pass
else:
    raise AssertionError("None discount must fail")

print("11 guided checks passed")
```

Expected output from this block alone:

```text
11 guided checks passed
```

The failure branches ensure that missing exceptions are detected. An unexpected exception type propagates instead of being silently swallowed. A check of the integer result type prevents a numerically equal float from passing. These checks are not an exhaustive proof of correctness; add the independently selected cases below.

### 9.6 Negative and boundary test design

| Scenario | Example input or call | Expected behavior |
|---|---|---|
| Lower price bound minus one | `(-1, 1, 0)` | `ValueError` |
| Upper price bound plus one | `(1000001, 1, 0)` | `ValueError` |
| Quantity upper bound plus one | `(250, 1001, 0)` | `ValueError` |
| Discount below zero | `(250, 3, -1)` | `ValueError` |
| Discount above 100 | `(250, 3, 101)` | `ValueError` |
| Boolean instead of price | `(True, 3, 0)` | `TypeError` |
| Text instead of quantity | `(250, "3", 0)` | `TypeError` |
| Float instead of discount | `(250, 3, 10.0)` | `TypeError` |
| Misspelled keyword | `discounted_price(250, 3, discount=10)` | Binding `TypeError` |
| Parameter given twice | `discounted_price(250, 3, quantity=2)` | Binding `TypeError` |

Use one invalid property at a time so you can identify which constraint a test exercises. Also design a combination where both a type and range are invalid, and explain why the documented type-first rule determines the result.

### 9.7 Resource, correctness and engineering considerations

Because the contract bounds each input and uses a fixed number of arithmetic operations, the accepted computation uses constant time and constant auxiliary space relative to the input values within these bounds. Unbounded Python integers can have size-dependent arithmetic costs; do not generalize this exercise to arbitrary-length integer complexity. There is no dependency, network, database or money transfer. The function does not claim to implement actual commercial pricing, authorization or financial compliance.

Deliver your handwritten trace, local script, test matrix, actual results, and one description of a mistake you corrected. Acceptance requires correct output types and values, explicit default and override behavior, correct failures, and documentation that matches the implementation. You must be able to explain the rounding policy and why `None` and `False` are rejected.

## 10. Independent practice — no complete solutions

Work in disposable scripts using synthetic values and the same local environment as the guided exercise. For every task, write the signature, input/output contract, expected results and a short algorithm before writing code. Execute normal, boundary and negative checks; save your results and explain discrepancies. Use the hints only when necessary. The input contracts here are exercise-specific, not existing project specifications.

### Exercise A — Predict, trace and diagnose (beginner)

Given the following definition, trace each call on paper. The body formats an identifier; assume strings for `name` and `prefix` and an integer for `number`.

```python
# D14 — definition for independent prediction; no calls or output
def make_identifier(name, number=1, prefix="job"):
    """Return a label containing prefix, name, and number."""
    return f"{prefix}-{name}-{number}"
```

Trace these calls separately: `make_identifier("daily")`, `make_identifier("daily", 0)`, `make_identifier(prefix="run", name="daily")`, `make_identifier("daily", number=2, prefix="run")`, `make_identifier(number=2)`, and `make_identifier("daily", name="weekly")`. For each, specify the binding of all parameters, whether the body runs, and the predicted result or error class. Include an independently chosen valid call using an empty prefix and explain whether it uses the default. This is a binding exercise, not a validated identifier generator. Do not add validation to the given function for this exercise.

**Hints:** First map positional arguments, then map names, then fill omissions. An explicitly supplied value need not be truthy.

**Acceptance:** all predictions match observed behavior, with a reason for each failed call; no solution key is provided before your attempt.

### Exercise B — Implement a storage allocation calculator (beginner/intermediate)

Design `storage_budget_mib(files, size_mib, reserve_mib=64)`. Each input must be an exact built-in integer. `files` is between 0 and 100 inclusive, `size_mib` between 1 and 1024 inclusive, and `reserve_mib` between 0 and 1024 inclusive. Return the required storage in MiB, computed as the total file size plus a fixed reserve. Reject wrong types with `TypeError` and out-of-range values with `ValueError`; check types before ranges. No files should actually be created.

| Example call | Expected result |
|---|---|
| `storage_budget_mib(3, 20)` | 124 |
| `storage_budget_mib(3, 20, reserve_mib=0)` | 60 |
| `storage_budget_mib(size_mib=10, files=0)` | 64 |
| `storage_budget_mib(100, 1024, 1024)` | 103424 |
| `storage_budget_mib(3, 0)` | `ValueError` |
| `storage_budget_mib(True, 20)` | `TypeError` |

**Design guidance:** separate validation from arithmetic within a single function for now. Sketch the flow of successful binding, type checks, range checks and return. Write a multi-line docstring explaining MiB (a binary storage unit), the reserve default and the exceptions. Inspect it with `help()`.

**Hints:** (1) Do not substitute a default for zero. (2) Decide the maximum result from the given bounds. (3) Keep the formula in MiB rather than introducing a byte conversion.

**Independent work:** add at least one below-minimum and above-maximum case per parameter, a wrong-type case per parameter, and one repeated default after an override. Explain why the fixed-size calculation requires no file allocation and no loop over the number of files. Deliver code, contract, test matrix and observed results. Acceptance requires the documented default, all validation behavior and the specified results to agree.

### Exercise C — Refactor an ambiguous interface (intermediate)

A synthetic event formatter has two strings and an integer count. Its existing interface is `format_event(source, status, count=1)`, returning a string in the form `source:status:count`. Existing valid calls include `format_event("ingestion", "ok")` → `ingestion:ok:1` and `format_event("ingestion", status="failed", count=0)` → `ingestion:failed:0`. Preserve these calls and their behavior. For this exercise, accept exact strings of length 1–20 for both text parameters, containing only lowercase ASCII letters, and an exact integer count from 0 to 100. Invalid types raise `TypeError`; invalid values raise `ValueError`. Validate types first. No logging or network work is performed.

Write the function and its documentation independently; then make ambiguous positional calls clearer by using keyword arguments in the caller. Keep the existing parameter names and order. Compare `format_event("ok", "ingestion")` with the intended call: both may satisfy validation, yet one gives the wrong domain meaning. Explain why validation alone cannot detect every semantic mix-up.

**Hints:** consider string length and membership checks using the earlier collection and control-flow lessons; a simple loop over at most 20 characters is sufficient. Do not use regular expressions or advanced parsing here.

**Acceptance:** preserve both documented valid calls; test zero, 100, invalid 101, missing or unknown arguments, uppercase text, empty strings and boolean count. Provide a before/after call example and show the resulting help text. Discuss the bounded character-scanning cost and why it grows with string length until the specified limit.

### Exercise D — Independent variation and technical defense (intermediate)

Without copying the guided price implementation, design a bounded synthetic fee calculator `service_charge_paise(amount_paise, rate_percent=5)` that returns the fee, not the remaining amount. Exact integers only; amount from 0 to 1,000,000 paise and rate from 0 to 100. Round the fee down to whole paise. Wrong types raise `TypeError`, bad ranges raise `ValueError`, type checks first. No external effects.

Examples: `(2000)` → 100; `(101, 5)` → 5; `(2000, rate_percent=0)` → 0; `(2000, 100)` → 2000; `(2000, None)` → `TypeError`. Change one assumption independently: propose an alternate default rate of 7, but keep the original function unchanged in your first implementation. In a separate practice copy, make the change, identify which default-call expectations change, and which explicit calls remain unchanged. Explain whether that change is backward compatible at the behavioral level.

**Hints:** state the distinction between a fee and final amount; compute using whole-number arithmetic; derive expected results before executing. Deliver the original and practice revision, test evidence and a short compatibility assessment. Acceptance requires passing all documented cases plus independent negative/boundary cases and a clear explanation of the changed assumption.

## 11. Debug systematically: common errors and repair strategies

| Symptom | Likely cause | Diagnostic action |
|---|---|---|
| Missing required positional argument | Omitted a parameter without default | Read the signature; supply the missing value |
| Unexpected keyword | Misspelling, renamed parameter or unsupported option | Compare keyword against the interface, not a guess |
| Multiple values for argument | Positional and keyword forms target one parameter | Draw a binding table; remove the duplicate |
| SyntaxError before any output | Invalid definition or explicit argument ordering | Isolate the invalid source fragment |
| Default seems ignored | A value was supplied explicitly | Compare omitted call with zero or `None` |
| Wrong total despite no exception | Arguments reversed or units misunderstood | Trace names, units and arithmetic; compare with contract |
| Default unexpectedly stale | Expected a definition-time expression to be dynamic | Trace when `def` executed; revisit File 03 for object sharing |
| Help shows no documentation | String not first statement, or docs removed by optimization | Inspect `__doc__` in a normal interpreter |
| Documentation conflicts with output | Implementation and interface drift | Identify authoritative requirement; fix code or obtain approval to change contract |

### Worked debugging scenario — the accidental truthiness fallback

```python
# D15
def bad_limit(limit=5):
    return limit or 5


def correct_limit(limit=5):
    return limit


print(bad_limit(0))
print(correct_limit(0))
print(correct_limit())
```

Expected output:

```text
5
0
5
```

Suppose zero is a legitimate option in this simplified contract. `bad_limit` mistakes zero for an omitted argument; `correct_limit` preserves it. This repair is about default binding, not a complete limit validator. In a validated system, additionally reject unsupported values. A test covering only the omitted case would fail to reveal the defect.

Debugging workflow: reproduce the smallest failing call, inspect the signature, predict binding, confirm whether the body is entered, trace intermediate values and units, identify the violated requirement, make the smallest correction, rerun the original and neighboring cases, and record evidence. Do not weaken tests or silently change the stated contract to accommodate the bug.

## 12. Interface design, trade-offs and real engineering applications

A good default represents a common, meaningful and safe behavior. It should not hide a policy decision that every caller ought to make explicitly. A default is part of the function's observable contract: changing it can change existing results even when call syntax still works. Renaming an ordinary parameter can break callers using its old keyword. Reordering positional parameters can silently change meaning. New optional parameters at the end often preserve simple old calls, but inspect supported call patterns and behavioral guarantees before calling a change compatible.

| Design decision | Prefer when | Risk to manage |
|---|---|---|
| Required input | No sensible default exists; decision is important | More verbose call sites |
| Immutable default | Common value is stable and safe | Changed defaults may alter existing behavior |
| Keyword argument at call site | Several arguments share a type or need explicit units | Parameter names become compatibility commitments |
| Multi-line docstring | Behavior, units, ranges or failure modes are non-obvious | Stale documentation if not reviewed |
| Explicit validation | Invalid data would produce unsafe or misleading results | Overly strict rules can reject legitimate inputs |

Examples of downstream relevance:

| Engineering domain | Example of interface concern |
|---|---|
| Software engineering | Reusable validation helpers with clear accepted ranges |
| Data engineering | Batch-size and missing-value policy parameters, with documented schema assumptions |
| Backend engineering | Pagination helper defaults and explicit units for timeouts |
| DevOps/SRE | Retry-limit and dry-run options; zero must not accidentally trigger extra work |
| Machine learning | Metric threshold parameters; document threshold scale and boundary semantics |
| MLOps | Evaluation configuration defaults and reproducibility of experiments |
| Generative AI / agent engineering | Explicit request budgets, deterministic mock options and failure behavior |
| AI infrastructure | Memory estimates that distinguish bytes, MiB and GiB; avoid hidden unit conversions |

These are interface-design illustrations, not complete operational designs. A simple function default does not impose a real spend cap, authorize a tool call, enforce a security policy or guarantee a retry budget across distributed services. Later roadmaps address those system requirements.

## 13. Practical execution, evidence and responsible AI assistance

Use a local disposable directory that you control. Confirm the interpreter with `python --version` (or `python3 --version` if that is your configured command). Save each standalone demonstration in its own `.py` script; D13 is the explicit exception and follows D12. Run with the same interpreter, for example `python discount_demo.py`. Do not paste every block into one file: repeated definitions are intentionally isolated demonstrations. The syntax-error fragments in §6.2 are text, not runnable examples. D14 is an independent exercise definition. D11 is an inspection exercise whose help formatting varies.

No package installation, privileged commands, network connections, real credentials, real payments or customer data are required. Keep input values small and within the specified limits. Do not use `eval()` or `exec()` to process untrusted input. Run the scripts without `-OO` so docstrings are available. Remove only practice files you personally created when you no longer need them, using the file manager or a carefully checked explicit path. Never delete an approved curriculum file or an unrelated directory as part of cleanup.

Record actual evidence using this compact template:

| Evidence field | Your record |
|---|---|
| Lesson / exercise ID | |
| Interpreter version and OS | |
| Script filename and revision | |
| Input, expected output or error | |
| Actual output or error | |
| Pass/fail and mismatch explanation | |
| Correction and retest | |
| Independent change and explanation | |
| Assistance used, if any | |
| Known limits / not executed | |

The expected outputs in this lesson are teaching expectations, not observations from your computer. You must supply your own observed evidence. Do not record a predicted result as an actual test outcome.

### AI-assisted coding verification

For guided learning, you may ask an assistant to explain a confusing trace or suggest a test category after your first attempt. For independent exercises, first design, code, test and defend your own solution without AI. If you later request an AI review, retain the original and review each change. Check that generated code actually uses the stated default, rejects wrong types (including bool), preserves zero, retains meaningful tests, matches rounding requirements and contains no unnecessary dependencies. Compare any generated docstring with observed behavior. Do not trust a tool's assertion that code ran; reproduce the checks in your authorized local environment. Never share real data or credentials. Do not count an AI-written solution as your independent implementation.

## 14. Connection to the Module 04 practical project

`../Projects/01-reusable-business-rule-function-library.md` will integrate reusable business rules, documented contracts, defaults, scope, purity, composition and meaningful verification. From this lesson, carry forward a small, independently verified function with an understandable signature and a docstring that states its units and failure contract. Do not treat the guided discount function as a pre-approved project interface. The eventual project specification controls its own requirements, and full project implementation must wait for the relevant lessons.

## 15. Knowledge check and mastery gate

Answer without running first, then verify your own examples. No complete independent assessment solutions are supplied here.

1. Explain why the same value can be supplied as a positional argument or a keyword argument for an ordinary parameter.
2. Why does changing a keyword parameter's name risk breaking callers? How can positional reordering be even harder to detect?
3. When is a default evaluated? What happens if the definition executes again?
4. Distinguish an omitted argument, an explicit `None`, and an explicit zero.
5. Classify missing argument, repeated explicit keyword, duplicate positional/keyword binding and a negative value outside a documented range by failure type.
6. Can a function call enter its body and still violate the contract? Give an example.
7. What information does a signature convey, and what must the docstring add?
8. Explain why a docstring does not validate values automatically.
9. Explain how the guided price rounding differs from rounding down the final price.
10. Why should you write expected results before execution? What test catches a changed default?

You are ready to proceed when you can perform all of these observable tasks independently:

- [ ] Trace ordinary calls with positional, keyword and mixed arguments, including reordered keywords and omitted defaults.
- [ ] Distinguish syntax, binding and validation failures; demonstrate each safely.
- [ ] Explain definition-time defaults and why explicit false-like values are not omissions.
- [ ] Write a function with a clear name, required inputs, a safe immutable default, and a docstring describing inputs, units, return and relevant exceptions.
- [ ] Inspect the signature and help text; reconcile both with actual behavior.
- [ ] Implement Exercises B and D independently; complete the prediction and refactoring exercises; provide normal, boundary and invalid-input evidence.
- [ ] Modify a default or contract in a separate practice copy, predict compatibility impact, and defend your choice without AI.
- [ ] Record actual version, test outcomes and any outstanding limitations.

If a check fails, revisit §§3–6 for binding, §§7–8 for documentation, §9 for contract validation, or §11 for debugging. Repeat with new inputs rather than memorizing outputs. Reading or copying the guided implementation is not demonstrated mastery.

## 16. Summary and next lesson

Ordinary positional arguments bind by position, and keyword arguments bind by name. Omitted optional parameters receive their stored defaults; explicit values override those defaults only for the call. Default expressions are evaluated at definition time. A signature exposes the shape of the call, while the docstring communicates the meaning of the interface. Correctness requires implementation and tests that enforce or respect the documented contract.

Next: [03-argument-binding-object-sharing-and-mutable-defaults.md](03-argument-binding-object-sharing-and-mutable-defaults.md). That lesson will deepen the object model, distinguish mutation from reassignment, and explain why mutable default objects can produce surprising shared state. Do not advance until you can demonstrate this lesson's competencies independently.
