# Args, Kwargs, and Call-Site Unpacking

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC01-Function-Definitions-Arguments-and-Call-Contracts |
| Position | Module 04/26 · Category 271/309 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose and learning objectives

Imagine a data-processing program receives different numbers of small batch counts. One batch contains 10 records, another contains 20, and a third contains 5. A function with exactly two parameters cannot accept all three as separate positional arguments. You could pass a list to a function instead, which is often the best design. Python also offers a variable-length parameter when callers naturally want to provide separate values. Similarly, a report formatter may accept an optional collection of named formatting choices. A flexible interface is useful only when the caller and implementer understand what can enter it, what it returns, and which inputs it rejects.

The previous three lessons taught ordinary parameters, return values, documented defaults, argument binding, and shared objects. This lesson connects those foundations to flexible call shapes without changing the fundamental object model.

By the end, you should be able to:

- Distinguish variable-length positional and keyword parameters from unpacking expressions at a call site.
- Explain how `*args` receives a tuple and `**kwargs` receives a dictionary; predict their empty forms and which arguments enter them.
- Expand a finite iterable into positional arguments and a mapping into keyword arguments.
- Trace named parameters, surplus values, defaults, and invalid calls, including duplicate names from multiple sources.
- Recognize that collection and expansion do not deep-copy the supplied objects.
- Forward arguments to a known function without confusing a collection with the collection's contents.
- Design a small variadic total and options formatter with an explicit validation contract.
- Choose among explicit parameters, a collection parameter, and variable-length arguments using correctness, readability and resource costs.
- Verify normal, boundary, negative and repeated-call cases independently.

### 1.1 Prerequisites and study method

Revise Module 02 lists, tuples, dictionaries, mutability, and identity; Module 03 conditions, iteration, and execution tracing; and Module 04 Files 01–03. You should be able to explain the difference between `f(10, 20)` and `f([10, 20])`, a default value and an explicitly passed value, and mutation and rebinding. If necessary, first revise those concepts. You do not need classes, decorators, external libraries, or advanced typing.

Study sequence: predict the call on paper → draw the argument containers and parameter bindings → execute the example → compare with the prediction → repair an error → implement a different problem without AI. In this file, small `try`/`except` blocks reveal failure categories; the full exception-handling curriculum comes later.

## 2. The mental model: collecting versus expanding

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Positional argument | Value supplied by position in a call |
| Keyword argument | Value supplied with a name, e.g. `unit="items"` |
| Parameter | Declared name that receives a value when the function is called |
| Variadic function | Function allowing a variable number of arguments of a particular kind |
| Packing / collection | Receiving surplus arguments in a tuple or dictionary |
| Unpacking / expansion | Supplying elements or mapping entries as separate arguments |
| Iterable | Object from which iteration can obtain items, such as a list, tuple, string or range |
| Mapping | Object associating keys with values; a dictionary is the common example |
| Forwarding | Passing arguments received by one function to another function |
| Call contract | The accepted argument shapes, types, values, outcomes and failure behavior |

`args` and `kwargs` are conventional names, not reserved keywords. The stars and their context determine the behavior. `*values` and `**options` are equally legal parameter names; choose names that convey purpose. Outside a call or parameter declaration, `*` can also mean multiplication and `**` exponentiation. Do not interpret an operator without its syntactic context.

| Syntax | Context | Effect |
|---|---|---|
| `def f(*args):` | Definition | Collect surplus positional values in a tuple |
| `def f(**kwargs):` | Definition | Collect surplus keyword values in a dictionary |
| `f(*values)` | Call | Expand an iterable into positional values |
| `f(**options)` | Call | Expand a mapping into keyword values |
| `f(values)` | Call | Pass one positional value, the object itself |
| `f(options=options)` | Call | Pass one keyword value named `options` |

A compact conceptual diagram:

```text
caller: f(*[10, 20], **{"unit": "items"})
                  |                    |
          positional: 10, 20     keyword: unit="items"
                  |                    |
callee: def f(*args, **kwargs): ...
         args --> (10, 20)    kwargs --> {"unit": "items"}
```

This is a model of observable binding, not a claim that the interpreter constructs exactly those intermediate containers in that order for every call. Implementations can optimize how arguments are conveyed.

## 3. Variable-length positional arguments: `*args`

### D01 — Observe the collected tuple

```python
# D01
def show_values(*args):
    print(type(args).__name__, args)


show_values()
show_values(7)
show_values(7, 9, 12)
show_values([7, 9])
```

Expected output:

```text
tuple ()
tuple (7,)
tuple (7, 9, 12)
tuple ([7, 9],)
```

Trace: the definition creates a function; each call binds the variable-length parameter to a tuple of the positional values not assigned to ordinary parameters. The function body prints the type and contents. An empty tuple means no extra positional values. The comma in `(7,)` distinguishes a one-element tuple from `(7)`, which is an integer expression. A list passed without a star is one value; the tuple contains a reference to that list.

The tuple is immutable as a container; its elements can refer to mutable objects. It can be indexed, iterated, passed to other functions or returned. It cannot be appended to with `list.append()`. A tuple does not promise numeric elements, homogeneous types, nonempty input or valid business data. Those are contract choices, not properties of `*args`.

### D02 — A first variable-length total

```python
# D02
def add_numbers(*numbers):
    total = 0
    for number in numbers:
        total += number
    return total


print(add_numbers())
print(add_numbers(6))
print(add_numbers(6, -2, 8))
```

Expected output:

```text
0
6
12
```

For the last call, trace the accumulator:

| Step | Current number | Total before | Total after |
|---|---:|---:|---:|
| Initialization | — | — | 0 |
| 1 | 6 | 0 | 6 |
| 2 | -2 | 6 | 4 |
| 3 | 8 | 4 | 12 |

The loop invariant is that `total` equals the sum of the values already processed, under the intended integer-input assumption. The empty input returns the additive identity, zero. Every iteration advances through the finite tuple, so the loop terminates. This introductory implementation does not enforce types or ranges. For example, a string would fail when added to an integer, while `True` would contribute one. The guided exercise in Section 9 will make the contract stricter. `sum(numbers)` is another clear way to aggregate appropriate numeric inputs; use a loop here to expose the reasoning.

### D03 — Ordinary parameters consume their own values

```python
# D03
def show_batch(batch_id, *counts):
    print(batch_id, counts)


show_batch("B01", 3, 4)
show_batch("B02")
show_batch(batch_id="B03")
```

Expected output:

```text
B01 (3, 4)
B02 ()
B03 ()
```

The first ordinary parameter does not also appear in `counts`. Calling `show_batch()` would still fail because the required `batch_id` is missing. The presence of a variadic parameter does not make earlier parameters optional.

## 4. Variable-length keyword arguments: `**kwargs`

### D04 — Observe the dictionary

```python
# D04
def show_options(**kwargs):
    print(type(kwargs).__name__, kwargs)


show_options()
show_options(unit="records", show_count=True)
show_options(kwargs=10)
```

Expected output:

```text
dict {}
dict {'unit': 'records', 'show_count': True}
dict {'kwargs': 10}
```

Keyword names are strings in the resulting dictionary. A declared parameter named `**kwargs` does not create an ordinary parameter named `kwargs` that can be assigned directly. The call `show_options(kwargs=10)` contributes an extra keyword whose key happens to be `"kwargs"`. The dictionary is new for the call, including the empty case; it is not a shared mutable default. Its values, however, are references to supplied objects.

Dictionary iteration follows insertion order in the Python 3.12 baseline. This lets you predict the display of keyword entries, but interface semantics should not accidentally depend on option order unless the contract intentionally defines that order.

### D05 — Fixed keywords are not collected twice

```python
# D05
def show_report(label, unit="items", **options):
    print(label, unit, options)


show_report("Stock", unit="records", show_count=True)
show_report("Stock")
```

Expected output:

```text
Stock records {'show_count': True}
Stock items {}
```

`label` and `unit` have ordinary parameter bindings. Only `show_count` is extra. Defaults are applied to unfilled ordinary slots; the caller's explicit `None`, `False`, or zero would fill a slot rather than trigger a default. This follows File 02's default-value rule.

### 4.1 Reading options safely

For a dictionary called `options`, `options["unit"]` raises `KeyError` when absent. `options.get("unit", "items")` uses `"items"` only when the key is absent. `options.get("unit") or "items"` instead replaces every falsey result; that can hide invalid or intentionally empty input. Validate values separately. Do not assume that accepting arbitrary keywords automatically means their names or values are valid. An unknown option might be a spelling mistake, a stale configuration field or an unauthorized override.

## 5. Call-site iterable unpacking with `*`

### D06 — Expand lists, tuples and ranges

```python
# D06
def pair(left, right):
    return left, right


print(pair(*[10, 20]))
print(pair(*(30, 40)))
print(pair(*range(2)))
print(pair(*"AB"))
print(list(range(*[3, 6])))
```

Expected output:

```text
(10, 20)
(30, 40)
(0, 1)
('A', 'B')
[3, 4, 5]
```

A list, tuple, range and string are iterables. Expansion obtains individual elements and supplies them as positional values. The fixed-arity `pair` function accepts exactly two. `pair([10, 20])` would fail for missing `right`; `pair(*[10, 20, 30])` would fail for too many arguments. The `range` example also shows that expansion works with built-in callables, not just functions you define.

### D07 — Multiple expansions and iteration order

```python
# D07
def collect(*values):
    return values


print(collect(0, *[1, 2], *(), 3, *range(4, 6)))
print(collect(*{"first": 1, "second": 2}))
iterator = iter([8, 9])
print(collect(*iterator))
print(collect(*iterator))
```

Expected output:

```text
(0, 1, 2, 3, 4, 5)
('first', 'second')
(8, 9)
()
```

Ordinary positional arguments and starred iterables contribute their items in positional sequence. Empty expansion contributes nothing. Iterating a dictionary gives its keys, not its values or key-value pairs. Iterating a set does not provide a reliable business ordering; sort or choose an explicitly ordered input when order matters. An iterator can be exhausted by expansion. Here `iter()` gives an iterator over a list, and the second expansion finds no remaining values. More detailed iterator mechanics are deferred. Do not expand an unbounded iterator or a huge input merely to call a function.

## 6. Call-site mapping unpacking with `**`

### D08 — Use a dictionary to supply keyword arguments

```python
# D08
def format_pair(left, right):
    return f"{left}:{right}"


config = {"right": "R", "left": "L"}
print(format_pair(**config))
print(format_pair("A", **{"right": "B"}))
print(config)
```

Expected output:

```text
L:R
A:B
{'right': 'R', 'left': 'L'}
```

Order of the dictionary entries does not change which ordinary named parameter receives each value. Keyword binding uses names, not positions. `**` accepts a mapping, not simply any iterable of pairs; `dict([("right", "B")])` can turn valid pairs into a dictionary first. The conversion itself may discard repeated keys, so validate upstream duplicate policy before converting where duplicates matter. Mapping keys used as keyword names must be strings. They need not all be valid Python identifiers when a callee accepts extra keywords; e.g. `f(**{"job-id": 1})` can supply the extra key `job-id`, though you cannot write `f(job-id=1)` as a keyword expression. A function with only fixed ordinary parameters would reject that unmatched name.

### D09 — Multiple mappings and intentional merge policy

```python
# D09
def receive(**options):
    return options


print(receive(**{"unit": "items"}, **{"show_count": False}))
defaults = {"unit": "items", "show_count": False}
overrides = {"unit": "records"}
merged = {**defaults, **overrides}
print(receive(**merged))
print(defaults)
```

Expected output:

```text
{'unit': 'items', 'show_count': False}
{'unit': 'records', 'show_count': False}
{'unit': 'items', 'show_count': False}
```

Dictionary construction with overlapping keys uses the last supplied value; direct call expansion with overlapping keyword names rejects the call. These are different operations. If you intend configuration overrides, explicitly merge after deciding which options may be overridden. A merge is shallow, not a security boundary. If overrides should be forbidden, detect the intersection before merging; do not silently let a later input replace a protected setting.

## 7. Argument binding: a combined trace and failure model

### D10 — Combine ordinary, variadic positional and variadic keyword parameters

```python
# D10
def collect_call(label, *args, **kwargs):
    return label, args, kwargs


print(collect_call("run", *[10, 20], **{"unit": "items"}))
print(collect_call(label="run"))
print(collect_call("run", args=5, kwargs=6))
```

Expected output:

```text
('run', (10, 20), {'unit': 'items'})
('run', (), {})
('run', (), {'args': 5, 'kwargs': 6})
```

For the first call, the conceptual sequence is:

| Phase | Result |
|---|---|
| Resolve callable | `collect_call` |
| Obtain positional contributions | `"run"`, `10`, `20` |
| Obtain keyword contributions | `unit` → `"items"` |
| Bind ordinary positional parameter | `label` → `"run"` |
| Collect extra positional values | `args` → `(10, 20)` |
| Collect extra keyword values | `kwargs` → `{"unit": "items"}` |
| Execute function body | Return tuple of the three bound objects |

For the simple signatures used here, fill ordinary positional slots, match eligible named slots, collect unmatched values into the corresponding variadic parameter if present, and apply defaults to remaining optional slots. Missing required values, duplicates, and unmatched inputs without a variadic receiver cause errors. The next file explains special parameter kinds more fully. Do not treat this simplified model as an exact description of compiler internals or all built-in functions.

### D11 — Negative calls: distinguish binding errors from body errors

```python
# D11
def fixed(a, b=0):
    print("body entered")
    return a + b


try:
    fixed(1, a=2)
except TypeError:
    print("positional and keyword collision")

try:
    fixed(**{"a": 1}, **{"a": 2})
except TypeError:
    print("mapping collision")

try:
    fixed(a=1, **{"a": 2})
except TypeError:
    print("explicit and mapping collision")

try:
    fixed(*5)
except TypeError:
    print("not iterable")

try:
    fixed(**[("a", 1)])
except TypeError:
    print("not mapping")

try:
    fixed(**{1: "value"})
except TypeError:
    print("non-string keyword")

try:
    fixed(c=1)
except TypeError:
    print("unexpected keyword")

try:
    fixed()
except TypeError:
    print("missing argument")

print(fixed(b=2, *(1,)))
```

Expected output:

```text
positional and keyword collision
mapping collision
explicit and mapping collision
not iterable
not mapping
non-string keyword
unexpected keyword
missing argument
body entered
3
```

Notice that the body runs only for the final successful call. A `TypeError` can also originate inside a function; the exception class alone does not establish the failure phase. Read the traceback and locate whether the target body was entered. Argument expressions and expansion can already have performed work or raised an exception before the body begins; failed binding is not a transaction that undoes earlier effects. In `fixed(b=2, *(1,))`, the starred positional value fills `a` before keyword binding fills `b`. This legal but confusing ordering is best avoided in normal code. Prefer positional values and iterable expansions before keyword arguments and mapping expansions.

Repeated explicit keyword syntax, such as `fixed(a=1, a=2)`, is a `SyntaxError` when compiled, not the runtime duplicate-expansion `TypeError`. Keep such invalid examples as text or in a separate scratch file. Similarly, `fixed(**{"a": 1}, *[2])` is invalid syntax. Do not expect a surrounding runtime exception handler in the same source file to catch a compilation failure. Test the exception class rather than exact wording, which may vary with interpreter and version.

## 8. Object sharing, forwarding and interface boundaries

### D12 — Collection does not clone nested values

```python
# D12
def change(*args, **kwargs):
    args[0].append("new")
    kwargs["tags"].append("checked")
    kwargs["local_only"] = True
    return kwargs


values = ["original"]
config = {"tags": ["initial"]}
result = change(values, **config)
print(values)
print(config)
print(result)
print(result is config)
```

Expected output:

```text
['original', 'new']
{'tags': ['initial', 'checked']}
{'tags': ['initial', 'checked'], 'local_only': True}
False
```

The caller's `values` and `args[0]` refer to the same list. The `config` dictionary and the collected `kwargs` dictionary are different containers, but their `tags` values refer to the same list. Adding an outer key to `kwargs` does not add it to `config`; appending to the shared list is visible through both. This is a deliberately mutating demonstration, not recommended report behavior. If ownership must be isolated, copy the specific mutable data that will be modified, according to File 03. A fresh tuple or dictionary does not itself prove deep isolation.

### D13 — Forwarding to a known target

```python
# D13
def describe(name, count=1):
    return f"{name}: {count}"


def adapter(*args, **kwargs):
    return describe(*args, **kwargs)


print(adapter("batch", count=3))
print(adapter(*["batch", 4]))
try:
    adapter("batch", unexpected=True)
except TypeError:
    print("target rejected unknown option")
```

Expected output:

```text
batch: 3
batch: 4
target rejected unknown option
```

The adapter receives a flexible call and expands it into the target's call. Forwarding without the stars would pass the entire tuple and dictionary as two positional arguments, not recreate the original call. The wrapper must return the target result if it promises the same output. A wrapper may bind successfully but fail when calling its target. This example forwards to one known local function; it does not implement arbitrary dynamic dispatch. Decorators, metadata preservation and sophisticated callable types are deferred.

When the target interface is stable, `def adapter(name, count=1): return describe(name, count=count)` is easier to understand and discover. A flexible wrapper is appropriate when it must preserve a genuinely variable call shape, but it should document the target's contract. Never forward arbitrary external configuration into a privileged operation without checking permitted options and authorization at the relevant boundary.

## 9. Guided practical exercise — bounded batch total and report formatter

### 9.1 Problem, objectives and contract

**Level:** foundational to intermediate. **Associated concepts:** variadic arguments, unpacking, loops, dictionaries, defaults, validation, error classification, composable function responsibilities. **Prerequisites:** Sections 2–8. **Scenario:** a local data-quality simulation reports the total number of processed items or records across several synthetic batches. This is not an accounting, billing or production telemetry service. The report is one line of text returned to the caller. Separate numeric validation/aggregation from presentation.

Implement two functions, `total_units(*amounts)` and `format_total(label, *amounts, **options)`.

| Input or outcome | Contract |
|---|---|
| Amounts | 0 to 100 separate values; each exact built-in `int` in 0–10,000 inclusive |
| Empty amounts | Total 0 and count 0 |
| Maximum total | 100 × 10,000 = 1,000,000 |
| `label` | Required exact built-in `str`; 1–20 ASCII letters, digits or spaces; at least one non-space character; preserve spaces |
| `unit` option | Exact `str`, either `"items"` (default) or `"records"` |
| `show_count` option | Exact `bool`, default `False` |
| Unknown option | Raise `TypeError`; do not silently ignore |
| Incorrect types | Raise `TypeError`, including `bool` as an amount |
| Out-of-range amounts, invalid label content or length, invalid unit string, excess count | Raise `ValueError` |
| Successful total | Integer |
| Successful format | `label: total unit` optionally followed by ` (batches=count)` |
| Side effects | No printing inside either function, no input mutation, no I/O, no retained state |

The formatter validates label type and content first, then unknown option names, then unit type/value, then count flag type, then amount count/types/ranges. The total validates count before scanning values in order. A call-binding failure can occur before any of these checks. This precedence makes combined-invalid inputs reproducible, although most tests should vary one factor at a time. Exact built-in types and numeric limits are deliberate educational simplifications, not general Python restrictions. Unit words remain plural even for one item; this fixed grammar is a documented design choice. A more polished formatter could vary the wording, but changing the rule would change expected outputs.

### 9.2 Decompose and predict before coding

For `format_total("Import", *[12, 8], **{"unit": "records", "show_count": True})`, the amount tuple is `(12, 8)` and the option dictionary contains two entries. Compute the total as 20 and the batch count as 2. First produce `Import: 20 records`, then add the count suffix. For an empty list, the total and count are both zero. A batch count of zero is not an absent batch: passing one amount of zero has count one.

Pseudocode:

```text
TOTAL_UNITS(amounts):
    reject more than 100 arguments
    total = 0
    for each amount in order:
        reject non-integer or boolean
        reject amount outside allowed range
        add amount to total
    return total

FORMAT_TOTAL(label, amounts, options):
    validate label
    reject option keys outside allowlist
    read unit and show_count using defaults for absent keys
    validate unit and show_count
    total = TOTAL_UNITS(expand amounts)
    result = format label, total and unit
    if show_count is true:
        append batch count to result
    return result
```

The flowchart separates binding and business checks:

```text
Call expressions --> Expand arguments --> Bind parameters
                         |                     |
                     failure                 failure
                         v                     v
                      exception             exception
                                               |
                                     (success enters body)
                                               v
                                  Validate label/options
                                      | invalid --> raise
                                      v valid
                                  Validate amounts and sum
                                      | invalid --> raise
                                      v valid
                                  Format text --> return
```

### D14 — Complete guided implementation

Create a local scratch file named `batch_report.py`. Predict the example outputs before running. The code is self-contained; copy this block only for the guided activity, not for independent exercises.

```python
# D14
def total_units(*amounts):
    """Return the sum of up to 100 integer counts in [0, 10000]."""
    if len(amounts) > 100:
        raise ValueError("at most 100 amounts")

    total = 0
    for amount in amounts:
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 <= amount <= 10000:
            raise ValueError("amount outside permitted range")
        total += amount
    return total


def format_total(label, *amounts, **options):
    """Return a batch total with optional unit and show_count settings."""
    if type(label) is not str:
        raise TypeError("label must be a string")
    allowed = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 "
    if not 1 <= len(label) <= 20 or not label.strip():
        raise ValueError("invalid label length or blank label")
    for character in label:
        if character not in allowed:
            raise ValueError("invalid label character")

    for key in options:
        if key not in ("unit", "show_count"):
            raise TypeError("unknown report option")

    unit = options.get("unit", "items")
    show_count = options.get("show_count", False)
    if type(unit) is not str:
        raise TypeError("unit must be a string")
    if unit not in ("items", "records"):
        raise ValueError("unsupported unit")
    if type(show_count) is not bool:
        raise TypeError("show_count must be a boolean")

    total = total_units(*amounts)
    result = f"{label}: {total} {unit}"
    if show_count:
        result += f" (batches={len(amounts)})"
    return result


print(total_units(10, 20, 5))
print(total_units())
print(format_total("Import", *[12, 8], **{"unit": "records", "show_count": True}))
print(format_total("Import", *[], show_count=True))
print(format_total("Import", 0, show_count=True))
print(format_total("Stock", 7))
```

Expected output:

```text
35
0
Import: 20 records (batches=2)
Import: 0 items (batches=0)
Import: 0 items (batches=1)
Stock: 7 items
```

### 9.3 Implementation walkthrough

The total accepts variadic positional input, enforces the count, initializes an accumulator and scans once. `type(amount) is int` is stricter than `isinstance(amount, int)`, which would accept `True` because Boolean is a subclass of integer. That distinction matters for business counts. The strict check also excludes custom integer subclasses intentionally. The bound makes each permitted input and the resulting total small. The function returns an integer rather than formatting it; this keeps it reusable from different callers.

The formatter's ordinary parameter `label` receives the first positional value or an eligible keyword. Remaining positional values become `amounts`. Its extra keyword names and values become `options`. It checks the label before constructing the result, including rejecting tabs, newlines, non-ASCII text and all-space labels in this deliberately limited report protocol. It checks every option name against the allowlist. Then `.get()` resolves defaults only for absent keys. Unit and flag types are validated before use. The total helper receives each amount as a separate argument using `*amounts`. The final output is built with an f-string; the count suffix is conditional. The function returns rather than printing so the caller can test, display or store it later.

Trace the first formatted example:

| Stage | State |
|---|---|
| Binding | `label="Import"`, `amounts=(12,8)`, options with unit and flag |
| Validation | label valid, both option names known, values valid |
| Helper start | `total=0` |
| After first amount | `total=12` |
| After second amount | `total=20` |
| Base report | `Import: 20 records` |
| Count branch | True, add ` (batches=2)` |
| Return | `Import: 20 records (batches=2)` |

Precondition for successful aggregation: each value conforms and number of values is within the bound. The prefix-sum invariant and finite tuple give correctness and termination. Postcondition: total equals the mathematical sum, with `0 <= total <= 1000000`. Postcondition for formatting: the text matches the specified fields and optional suffix. Neither function retains input references between calls. The body contains no external effects. This does not make arbitrary argument expressions or arbitrary mapping expansion safe.

### 9.4 Guided verification matrix

Before testing, write the expected result or exception class independently. For normal cases compare the entire string, not just whether it contains the total. Include these cases and add your own combinations:

| Call or condition | Expected |
|---|---|
| `total_units()` | `0` |
| `total_units(0, 10000)` | `10000` |
| `total_units(*([10000] * 100))` | `1000000` |
| `total_units(*([0] * 101))` | `ValueError` |
| `total_units(True)` | `TypeError` |
| `total_units(2.0)` | `TypeError` |
| `total_units(-1)` | `ValueError` |
| `total_units(10001)` | `ValueError` |
| `format_total("A", 1)` | `A: 1 items` |
| `format_total("A", 0, show_count=True)` | `A: 0 items (batches=1)` |
| `format_total("A", show_count=True)` | `A: 0 items (batches=0)` |
| `format_total("A", unit="records")` | `A: 0 records` |
| `format_total("A", show_count=False)` | `A: 0 items` |
| `format_total("A", unit="")` | `ValueError` |
| `format_total("A", unit=None)` | `TypeError` |
| `format_total("A", show_count=1)` | `TypeError` |
| `format_total("A", units="items")` | `TypeError` |
| `format_total(" ")` | `ValueError` |
| label with newline | `ValueError` |
| `format_total("A", unit="items", **{"unit": "records"})` | `TypeError` before body |

### D15 — Execute a small test harness

Run this block after D14 in the same scratch file (or import the functions from a version that does not print on import). The harness uses explicit conditional checks rather than relying solely on assertions that can be disabled by optimized interpreter execution. It checks an expected exception class and fails if the operation unexpectedly returns or raises a different class.

```python
# D15 (requires D14)
def check_equal(actual, expected):
    if actual != expected:
        raise AssertionError(f"expected {expected!r}, got {actual!r}")


check_equal(total_units(*([10000] * 100)), 1000000)
check_equal(format_total("A", 0, show_count=True), "A: 0 items (batches=1)")
check_equal(format_total("A", show_count=True), "A: 0 items (batches=0)")
counts = [3, 7]
settings = {"unit": "records", "show_count": True}
check_equal(format_total("A", *counts, **settings), "A: 10 records (batches=2)")
check_equal(counts, [3, 7])
check_equal(settings, {"unit": "records", "show_count": True})
check_equal(format_total("A", *counts), "A: 10 items")

try:
    total_units(True)
except TypeError:
    pass
else:
    raise AssertionError("boolean accepted as count")

try:
    format_total("A", show_count=1)
except TypeError:
    pass
else:
    raise AssertionError("invalid flag accepted")

try:
    format_total("A", unit="items", **{"unit": "records"})
except TypeError:
    pass
else:
    raise AssertionError("duplicate keyword accepted")

print("guided checks passed")
```

Expected additional output after D14:

```text
guided checks passed
```

A success message has meaning only when failure paths actually cause the harness to fail. Deliberately change the `type(amount)` check in a disposable copy to `isinstance(amount, int)` and see whether the Boolean test fails. Restore the original, rerun all checks, and record the outcome. Also add a test for an unknown option and a test for an explicitly empty string; these detect different defects. Do not remove a test to get a green result. Later lessons introduce reusable table-driven tests in more depth.

## 10. Independent programming exercises — no full solutions supplied

These tasks are deliberately different from the guided batch formatter. For each, write a contract and predicted results first, implement manually, then run and record observations. Use a scratch directory, synthetic inputs only, and no external packages. The acceptance criteria are local learning criteria, not a replacement for the module completion gate. Hints are progressive: read hint 1 only if stuck, then hint 2 if necessary.

### E01 — Count accepted samples (foundational)

**Objective:** practise `*args`, empty inputs and strict values. Define `count_accepted(*flags)` returning the number of `True` values among at most 50 exact Boolean arguments. Reject a non-Boolean with `TypeError` and more than 50 arguments with `ValueError` before scanning. Return an integer, do not print or mutate anything. Do not use the guided total unchanged: the output counts accepted flags, not the sum of numeric records.

| Input | Expected |
|---|---|
| `count_accepted()` | 0 |
| `count_accepted(True, False, True)` | 2 |
| `count_accepted(*[False, False])` | 0 |
| `count_accepted(*([True] * 50))` | 50 |
| `count_accepted(*([True] * 51))` | `ValueError` |
| `count_accepted(1)` | `TypeError` |

Decompose into count check, per-value check and aggregation. Hint 1: use an accumulator and branch on a validated flag. Hint 2: compare the exact type before interpreting truth. Deliver pseudocode, implementation and at least six tests, plus a dry run. Complexity target: one scan, no unnecessary copy beyond variadic argument collection.

### E02 — Join synthetic tags with validated options (intermediate)

**Objective:** combine both variadic parameters and mapping expansion. Define `join_tags(*tags, **options)`. Accept 0–20 exact strings, each 1–8 characters from lowercase ASCII letters. Support `separator` with default `","` and permitted values `","`, `"|"`, `"-"`; support `uppercase` as an exact bool with default `False`. Return the tags in original order joined with the selected separator; when uppercase is true convert the tags to uppercase. Empty tags input returns an empty string, after validating options. Duplicates are preserved. Reject unknown options and incorrect types with `TypeError`, invalid content, count or separator with `ValueError`. No input changes or prints inside the function. Validate count first, then option names and values (separator then uppercase), then tags in order.

| Input | Expected |
|---|---|
| `join_tags()` | `""` |
| `join_tags("a", "bb", "a")` | `"a,bb,a"` |
| `join_tags(*["a", "b"], **{"separator": "|", "uppercase": True})` | `"A|B"` |
| `join_tags("a", separator="")` | `ValueError` |
| `join_tags("a", uppercase=1)` | `TypeError` |
| `join_tags("A")` | `ValueError` |
| `join_tags("a", other=True)` | `TypeError` |
| duplicate `separator` across two mappings | `TypeError` before body |

Hint 1: separate option validation from tag validation. Hint 2: accumulate validated strings and use the string's `join` operation once. Use a flowchart and test at least twelve cases including 20 and 21 tags, 8 and 9 character tags, non-string tags, an empty mapping, and preservation of caller-owned inputs. Complexity: aim for linear work in the total input text plus number of tags and options; output space grows with the joined text. Deliver a small no-AI implementation and explain why explicit option parameters might be better for this fixed contract.

### E03 — Repair a forwarding adapter (intermediate)

**Objective:** distinguish wrong call shape from wrong returned value. Read the following *intentionally defective* program (not a runnable demonstration to copy):

```text
 def area(width, height):
     return width * height
 def forward(*args, **kwargs):
     area(args, kwargs)
```

Implement a corrected adapter forwarding to the given fixed function. Keep the area function unchanged and return its result. Assume the exercise's successful calls use positive integers; the target deliberately performs no separate numeric validation. Binding errors must not be swallowed. Expected outcomes: `forward(3, 4)` → 12; `forward(*[3], **{"height": 4})` → 12; `forward(width=3, height=4)` → 12; missing height → `TypeError`; duplicate width → `TypeError`; unexpected keyword → `TypeError`. Hint 1: distinguish the argument collection from its contents. Hint 2: trace both levels of binding and check the return path. Deliver a before/after diff, six tests and an explanation of why a fixed signature would be clearer in this specific case.

### E04 — Design a contract decision without code (engineering judgment)

You need a pipeline component that receives a list of up to 100,000 synthetic row counts and two fixed settings. Compare a single iterable parameter against `*counts, **options`. Explain what happens to memory if callers expand a huge list, when validation runs, whether unknown keys should fail, and which interface you would select for repeated operation. No large actual allocation or benchmark is required. Draw a call-flow diagram and describe two negative tests. Then change the assumption to a small interactive helper with two to five ad hoc values. Explain whether your choice changes and why.

## 11. Systematic debugging and common mistakes

Use a reproducible routine: isolate the smallest failing call; record the exception type and traceback; inspect the declared signature; write the expanded positional and keyword inputs; identify which slots are already filled; distinguish binding failure from body failure; reduce the input; repair only the faulty behavior; rerun the original and neighboring cases. Avoid printing secrets or real customer data during diagnosis.

| Symptom | Likely cause | Diagnostic and corrective action |
|---|---|---|
| Tuple contains a list instead of individual numbers | Passed `f(values)` instead of `f(*values)` | Decide whether the function expects a collection or separate values |
| `TypeError` from non-iterable expansion | `*` applied to a scalar | Pass scalar directly or a known finite iterable |
| `TypeError` from keyword expansion | `**` applied to a list of pairs or non-string keys | Check mapping contract and key types; don't coerce blindly |
| Duplicate argument error | A named slot received two values, or a keyword was repeated | List all contributions, remove duplication or define an intentional merge policy |
| Unknown option silently ignored | Broad `**kwargs` with `.get()` only | Check permitted keys; add a typo regression test |
| Explicit false or empty option replaced | Truthiness fallback instead of absence check | Use `.get(key, default)` and validate actual value |
| Output changes across calls | Mutation of shared nested values or retained state | Trace references and repeat calls with independent inputs |
| Wrapper returns `None` | Forgot `return` | Verify actual returned value, not only printed text |
| Wrapper binds but target rejects | Wrapper's signature is broader | Check target contract and propagate or deliberately translate errors |
| Empty input unexpectedly errors | Implicit first-element access | Define empty behavior explicitly and test it |
| Large expansion consumes time or memory | Eager argument expansion | Use bounded data and an iterable-taking interface for large streams |

A function accepting `**kwargs` is not automatically safer or more extensible. It can allow spelling mistakes through the interpreter and make runtime validation more important. A `TypeError` from the body should not be misreported as a missing argument merely because the same exception class is used for both.

## 12. Engineering trade-offs, complexity and industry applications

### 12.1 Choose the narrowest useful interface

| Interface | Appropriate use | Trade-off |
|---|---|---|
| `f(a, b)` | Stable fixed inputs | Clear signature; cannot accept arbitrary extras |
| `f(values)` | Bulk inputs, large or streamed collections | Can process an iterable incrementally; callers pass a collection explicitly |
| `f(*values)` | Small ad hoc groups of positional inputs | Convenient call syntax; argument collection and expansion cost |
| `f(**options)` | Truly dynamic named option family | Flexible but requires documented keys, validation and compatibility management |
| `f(*args, **kwargs)` | Generic adapter forwarding a known target's calls | Can hide target contract and defer errors |

For the guided formatter, the options are fixed. An explicit keyword-only signature would expose defaults and reject typos during binding. That would ordinarily be preferable for a stable API; we deliberately use `**options` to practise collection and validation. File 05 will teach the explicit keyword-only syntax and parameter ordering. Do not change existing public signatures without assessing caller compatibility: adding, renaming, or removing named parameters can alter whether a keyword enters `**kwargs`, binds directly, or raises. Adding an ordinary parameter before `*args` may consume a value previously collected as an extra. Tests should cover existing calling styles, not just the new feature.

### 12.2 Time and space reasoning

Let `n` be the number of supplied counts, `k` the number of extra keyword entries and `L` the label length. In the accepted domain, `n <= 100`, `k <= 2`, `L <= 20`, each number is bounded and each allowed character check scans a fixed-size alphabet at worst. The helper scans `n` once, uses one accumulator and returns a bounded integer: O(n) time and O(1) additional algorithmic working space, excluding input arguments. Receiving a variadic call may require O(n) argument-reference storage; forwarding may incur another O(n) amount of reference processing/storage depending on runtime optimizations. Do not promise exact tuple allocations. The formatter scans the label and options, aggregates, and emits a bounded string: O(L + k + n) time under these assumptions, plus output construction, and bounded local scalar storage excluding collected arguments and output. Since these input sizes have hard ceilings, successful calls are also bounded in absolute work in this model. Complexity describes growth when reasoning across input sizes, not measured runtime.

For invalid calls with many keyword arguments, label/options validation may stop at the first invalid key. However, the call machinery must already process supplied keyword entries. For large integers outside the accepted range, Python's arbitrary-precision arithmetic and comparisons are not generally constant cost independent of integer bit length. This lesson's bounded accepted input model avoids that issue for aggregation. A streaming `for value in values` interface can process a finite iterable without expanding all elements into separate arguments first; if it validates lazily, it must define partial-progress and failure behavior. No speed benchmark is claimed.

The application-level count guard executes after arguments have been supplied. A caller doing `total_units(*huge_iterable)` may exhaust resources before the guard runs. Enforce bounds before expansion: for the lab, use small known lists and dictionaries. A real untrusted data source needs size limits and parsing controls upstream. Custom iterables and mappings may run user-defined code during expansion; arbitrary external objects are outside this lab's trust model. Do not try an infinite iterator as a negative test.

### 12.3 Industry examples (illustrative)

- **Software and backend engineering:** a stable request validator should expose its required fields explicitly; a small adapter may forward validated arguments to a known helper. Avoid letting unexpected configuration options silently override security-relevant values.
- **Data engineering:** variable batch counts are convenient in unit tests and ad hoc tools. Large input partitions should instead use bounded collections or iterable processing. Decide whether duplicate configuration keys are errors or approved overrides before constructing the mapping.
- **DevOps and platform engineering:** a local report wrapper may forward a small set of documented settings. Do not expand untrusted strings into shell commands or arbitrary configurations into deployment actions; use validated typed settings and appropriate authorization.
- **ML and MLOps:** experiment adapters may forward known model or metric options. Record resolved configurations for reproducibility; verify actual library signatures for the installed version rather than guessing that every model accepts the same kwargs. Use explicit contracts for stable training and evaluation functions.
- **Generative AI and agent engineering:** provider adapters sometimes translate supported parameters. A model-generated options dictionary is untrusted data, not authority to invoke arbitrary tools. Validate keys and values, reject unauthorized operations, preserve provider-specific semantics, and never blindly forward credentials or hidden control options.
- **AI infrastructure:** request batches and scheduler settings have explicit limits and resource budgets. The existence of a variadic parameter does not provide admission control or make expansion lazy. Large workload boundaries belong outside the simple helper.

These are applications of the concept, not implemented services or claims about specific provider APIs. Production architecture, concurrency, logging, model-serving contracts and authorization enforcement are covered in later disciplines.

## 13. Practical execution, safety and AI-assisted verification

Use the previously established local Python environment. From a terminal in your disposable working directory run `python --version` and `python batch_report.py` (or the appropriate configured interpreter command, such as `python3` on some systems or `py -3.12` where the Windows launcher and version are installed). Record the actual command and interpreter version. Each D01–D14 block can be executed independently; D15 follows D14. Save each isolated example in a separate scratch script or replace its contents deliberately. Do not combine all demonstrations without understanding name redefinitions. No dependency installation, network requests, elevated privileges, paid services or real data are necessary. Do not create additional curriculum directories for scratch work.

If a call fails, capture only the necessary non-sensitive traceback. Keep the input finite and within the lab bounds; do not experiment with arbitrarily large allocations. Do not execute shell commands or packages supplied by a model just because it claims they are required. Python 3.12 supports the multiple-unpacking forms used here (introduced in Python 3.5). The baseline does not require a specific CPython internal call implementation. Use exception classes and contractual outputs for portability; exact error messages and low-level allocation strategies can vary.

For the guided work, AI can help explain a traceback after you have predicted the call. For independent work, first produce the solution, tests and explanations without AI. If AI later suggests a change:

1. Identify which requirement it is addressing. Trace the call manually.
2. Check the actual language behavior in your local interpreter. Do not trust invented APIs or unsupported claims of execution.
3. Review the diff. Watch for removal of the key allowlist, accepting booleans as counts, silently overwriting duplicate options, adding hidden mutable state, or forgetting the return value.
4. Keep independently written expected outcomes unchanged unless a documented requirement changes. Test empty, normal, boundary, invalid and repeated calls.
5. Temporarily introduce a known defect in a disposable copy, verify the appropriate test fails, restore and rerun. Never weaken tests merely to pass.
6. Explain the final code and modify one requirement independently. Record which changes were assisted and which were manual.

Evidence template for each task:

| Field | Learner entry |
|---|---|
| Task identifier / file | |
| Interpreter and OS | |
| Contract and expected outcomes written before execution | |
| Command / test identifiers | |
| Observed results, failures and exact exception classes | |
| Diagnosis and repair | |
| Independent variation and result | |
| AI assistance, if any, and independent checks | |
| Unverified assumptions or limitations | |

Keep failed observations instead of replacing them with a fabricated successful transcript. Distinguish expected example output from actual execution output. Cleanup only your own disposable scratch scripts when finished, after retaining evidence. Never delete unrelated files.

## 14. Module-level project integration

The module project `Projects/01-reusable-business-rule-function-library.md` integrates reusable functions, contracts, composition and verification. This lesson contributes the ability to aggregate a small variable number of values, accept or reject options deliberately, and forward arguments without changing their meaning. It does not require the whole library to be implemented yet. When the project is reached, identify a function that genuinely benefits from variable-length input and compare it with an explicit collection-based or fixed interface. Reuse the contract-testing approach; do not automatically reuse the demonstration's arbitrary limits as project requirements.

Stage-level project connections include the personal expense ledger (small count totals in a local report), data-quality pipeline (bounded row-count summaries), reusable validation library (explicit accepted option keys), concurrent API collector (documented adapter contracts rather than unrestricted forwarding), and plugin-based task execution engine (later lessons on callable boundaries and registration). These are prospective design links based on the roadmap; no implementation or integration is asserted. Their actual interfaces belong to their project files. Do not modify those repositories during this lesson.

## 15. Knowledge check and mastery verification

Answer without executing first, then verify with small new examples. Do not look for generated answers before attempting.

1. What is the type of `args` in `def f(*args)`? What is its value for no arguments and for one list argument?
2. Why does `f(*[1, 2])` differ from `f([1, 2])`? What happens with a string or dictionary?
3. Which values bind to `name`, `values` and `options` for `def f(name, *values, **options)` called with `f("x", 3, 4, debug=False)`?
4. Why does `f(**{"a": 1}, **{"a": 2})` fail while `{**{"a": 1}, **{"a": 2}}` succeeds?
5. Why can `f(**{"job-id": 7})` work with an extra keyword collector but `f(**{7: "job"})` cannot?
6. Explain the difference between repeated explicit keywords and a duplicate arriving from runtime unpacking.
7. Does `**kwargs` copy nested lists? Draw an object-reference diagram to justify the answer.
8. What is wrong with a wrapper that invokes `target(args, kwargs)`? What happens if it forgets to return the result?
9. Why is an explicit `False` option different from an absent option? How would a truthiness-based default hide an invalid input?
10. Why cannot a variadic function's `len(args)` guard prevent all resource consumption from expansion?
11. Compare a fixed signature, a list-taking function and a variable-length argument interface for one concrete business task.
12. Explain why a failing test should distinguish a binding error from a business rule violation wherever practical.

**Provisional mastery gate:** independently answer at least 10 of the 12 questions correctly, and correct all misunderstandings involving duplicate arguments, object sharing, option validation and resource bounds. Complete E01–E03 with all stated acceptance cases and at least one new test per exercise; explain E04 with a justified interface choice. Trace one previously unseen mixed call and predict its result or failure; debug one deliberately defective adapter; change a requirement independently and demonstrate updated tests. Retain the evidence in the learning tracker. If any critical condition fails, revisit Sections 5–8 and independently redo the corresponding exercise with fresh inputs. Completion is demonstrated by your own reasoning and execution, not by downloading the lesson or running guided code once. The formal module gate may impose additional criteria.

## 16. Summary and next learning requirement

Definition-side `*name` collects extra positional values as a tuple; `**name` collects extra keywords as a dictionary. Call-side `*expression` expands an iterable, and `**expression` expands a mapping with string keys. Ordinary eligible parameters are filled separately from extra values. Duplicate bindings and invalid call shapes fail; dictionary merge override semantics are not the same as call expansion. The collected containers do not deep-copy their elements. A flexible interface is useful for small ad hoc argument groups and known adapters, but explicit stable APIs and collection-taking functions often provide better clarity and scalability.

Before the next lesson, independently predict and verify a call using a list and a dictionary, demonstrate a duplicate-keyword failure, implement a variable-length total or count and a formatter, and justify a fixed versus variadic interface. The next scheduled lesson is `05-positional-only-keyword-only-and-star-argument-design.md`, which will explain `/`, bare `*`, parameter kinds and deliberate signature design. Continue only after your current evidence and the applicable curriculum progression requirements are satisfied.
