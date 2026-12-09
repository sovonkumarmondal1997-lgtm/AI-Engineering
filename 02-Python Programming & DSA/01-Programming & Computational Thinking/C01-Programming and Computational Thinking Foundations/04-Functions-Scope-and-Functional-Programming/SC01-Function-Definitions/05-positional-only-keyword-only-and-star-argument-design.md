# Positional-Only, Keyword-Only, and Star Argument Design

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC01-Function-Definitions-Arguments-and-Call-Contracts |
| Position | Module 05/26 · Category 272/309 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Imagine you are writing a function to calculate the price of a product after applying a discount. A colleague writes `price(200, 0.15)`. Another writes `price(0.15, 200)`. Both calls contain two numbers, but the intended roles are different. An ordinary two-parameter function cannot tell whether the author has accidentally swapped the values merely from their positions. A clearer interface can make the caller write `price(200, rate=0.15)`. Python can enforce that spelling instead of relying on a comment or a coding convention.

This lesson completes the subcategory on function definitions, arguments and call contracts. Files 01–04 covered function responsibilities, ordinary arguments, defaults, object sharing, and variable-length argument collection and expansion. You will now decide deliberately which arguments should be positional, named, or flexible. This decision matters in a library because every caller depends on the interface, not just the calculation hidden inside it.

An **API (application programming interface)** is a contract through which one component uses another. In this lesson an API is a local Python function, not an HTTP endpoint. A **signature** describes the parameters and how they accept values. A complete **function contract** also specifies valid values, units, defaults, results, errors and side effects. A good signature helps enforce part of the contract; it cannot enforce all of it.

By the end, you should be able to:

- Identify all five parameter kinds and read mixed signatures from left to right.
- Distinguish `/`, bare `*`, `*args`, `**kwargs`, and call-site unpacking.
- Explain required versus optional parameters independently of their parameter kind.
- Predict successful binding and rejection before running a call.
- Explain the difference between a binding error and an error raised by the body.
- Use `inspect.signature()` to examine a signature and simulate ordinary binding.
- Implement and independently test a small price calculation with a deliberately restricted call contract.
- Compare flexible and restrictive APIs and assess compatibility when a signature changes.
- Explain when not to use special parameter markers.

### 1.1 Prerequisites and how to study

Revise Module 02 numeric types, tuples, dictionaries, Boolean values and object identity; Module 03 branching, iteration and execution tracing; and Module 04 Files 01–04. In particular, explain why `f(*[1, 2])` is not equivalent to `f([1, 2])`, why `f(x=3)` supplies a named argument, and why a default list is not automatically copied on each call. If these explanations are difficult, revise the relevant lesson before continuing.

Study progression: read the signature → predict permitted calls on paper → trace parameter binding → execute the demonstration → compare with the prediction → implement the guided task → solve an independent variation without AI → defend your interface decisions. No classes, decorators, web services, external packages or advanced typing are required. Small `try`/`except` examples are included only to inspect rejection behavior; comprehensive exception handling belongs later.

## 2. The five parameter kinds

### 2.1 Terminology and signature map

A parameter is a name declared in the definition; an argument is a value supplied at the call. A positional argument is associated by position, whereas a keyword argument supplies a name. An optional parameter has a default or receives an empty variadic collection if no matching values are supplied. A required parameter must obtain an argument. Neither requiredness nor the type of the value is determined simply by whether a parameter is positional-only or keyword-only.

| Kind | Definition example | How a value enters | Omitted value |
|---|---|---|---|
| Positional-only | `def f(a, /):` | Position only | Required unless a default exists |
| Positional-or-keyword | `def f(a):` | Position or name | Required unless a default exists |
| Variable positional | `def f(*items):` | Extra positional values | Empty tuple |
| Keyword-only | `def f(*, mode):` | Name only | Required unless a default exists |
| Variable keyword | `def f(**options):` | Extra keyword values | Empty dictionary |

The standard ordering, when all five kinds are present, is:

```text
 def process(source, /, limit, *extras, mode, **options):
             ------     -----   -------  ----   ---------
                 |        |         |      |        |
 positional-only +        |         |      |        |
 positional-or-keyword ---+         |      |        |
 variable positional ---------------+      |        |
 keyword-only -----------------------------+        |
 variable keyword ----------------------------------+
```

The slash and stars are part of the definition's syntax. `/` and bare `*` do not introduce parameters or occupy argument slots. A parameter after `*extras` is keyword-only, just as one after a bare `*` is keyword-only. A `**options` parameter ends the parameter list (a trailing comma is permitted). A call uses the usual argument syntax; callers do not copy the slash or bare star into the call.

### 2.2 Ordinary parameters as the baseline

**D01 — Three equivalent call shapes.** Predict all outputs before executing.

```python
def rectangle_area(width, height):
    return width * height

print(rectangle_area(4, 3))
print(rectangle_area(width=4, height=3))
print(rectangle_area(4, height=3))
```

Expected output:

```text
12
12
12
```

The first call binds both values by order; the second binds both by name; the third uses both mechanisms. In the example the calculation happens to be symmetric, but in general the order of positional arguments affects behavior. If `width` were renamed to `horizontal`, callers spelling `width=` would break even though positional callers would still work. This is why an ordinary parameter's name is often part of the public API.

### 2.3 Parameter kind is independent of value type

A positional-only parameter can receive a string, integer, list or other object. A keyword-only parameter can receive any of those too unless the function's own rules reject them. The interpreter checks argument shape when calling a normal Python function; it does not infer what `height`, `rate` or `limit` means. Passing the wrong type or unit in a legally shaped call may produce a wrong result without any binding error. Designing a signature and validating business data are two separate engineering tasks.

## 3. Positional-only parameters: `/`

A slash establishes a boundary: named parameters before it cannot be filled by keyword. Parameters after it, before any star boundary, remain positional-or-keyword. The slash does not divide any number, and the name is still usable in the function body. It simply is not a keyword by which callers may bind that parameter.

**D02 — A positional-only data operand.**

```python
def scale(value, /, factor=2):
    return value * factor

print(scale(5))
print(scale(5, 3))
print(scale(5, factor=4))
try:
    scale(value=5)
except TypeError:
    print("keyword value rejected")
```

Expected output:

```text
10
15
20
keyword value rejected
```

Trace:

| Call | `value` | `factor` | Outcome |
|---|---:|---:|---|
| `scale(5)` | 5 by position | default 2 | 10 |
| `scale(5, 3)` | 5 by position | 3 by position | 15 |
| `scale(5, factor=4)` | 5 by position | 4 by keyword | 20 |
| `scale(value=5)` | Not legally bound | — | `TypeError` |

The last call is valid Python syntax but violates the function's binding contract. No normal calculation begins in the function body. Error wording may differ across Python implementations and versions, so this example prints a stable label rather than comparing an exact interpreter-generated message.

### 3.1 Why use positional-only parameters?

When an operation takes one obvious main operand, its local name need not be a permanent public keyword. A library can change that local name while keeping its position and semantics. For example, a conversion function might accept a number followed by named conversion settings; the operand's meaning is obvious from the function name. Positional-only parameters also allow a same-spelled keyword to belong to an independent extra-options mapping, discussed in Section 7.

However, making many similar-looking operands positional-only can worsen readability. A function accepting three coordinates with a well-understood order may be appropriate; a function accepting three unrelated monetary values may be hard to review when no names appear at the call site. Positional-only is not a universal quality rule. Even positional-only names remain visible in introspection and documentation, so a rename is not necessarily invisible to tools or generated documentation.

**D03 — Defaults can be positional-only.**

```python
def convert_count(count=4, /):
    return count * 2

print(convert_count())
print(convert_count(0))
try:
    convert_count(count=4)
except TypeError:
    print("named count rejected")
```

Expected output:

```text
8
0
named count rejected
```

The first call needs no argument because `count` has a default. The second explicitly supplies zero; zero is a real argument, not an instruction to use the default. The third is rejected despite matching the default value. Parameter kind controls the route by which a value is supplied, not the value itself.

Python source-level positional-only syntax was introduced in Python 3.8. Some built-in operations already had positional-only behavior before that syntax became available. You are using a Python 3.12 learning baseline, so the feature is available. Do not promise compatibility with older interpreters without checking them.

## 4. Keyword-only parameters: bare `*`

A bare star marks the end of positional parameter slots. The named parameters following it can only be supplied by keyword. Unlike `*args`, a bare star does not collect surplus positional values. If there are too many positional arguments, Python rejects the call.

**D04 — Explicit processing options.**

```python
def describe_batch(count, *, unit="records", verbose=False):
    if verbose:
        return f"Batch contains {count} {unit}"
    return f"{count} {unit}"

print(describe_batch(12))
print(describe_batch(count=12, unit="items", verbose=True))
try:
    describe_batch(12, "items", True)
except TypeError:
    print("positional options rejected")
```

Expected output:

```text
12 records
Batch contains 12 items
positional options rejected
```

`count` remains positional-or-keyword because there is no slash. `unit` and `verbose` are optional keyword-only parameters. A call such as `describe_batch(12, verbose=True)` is easier to review than a series of unrelated anonymous values. The tiny function is a syntax demonstration, not a fully validated batch-reporting API.

### 4.1 Required keyword-only parameters

Keyword-only does not mean optional. A caller may be required to explicitly state a unit, policy, or mode even when there are no sensible defaults. A default is a separate decision about behavior when an input is omitted.

**D05 — Required option after an optional option.**

```python
def format_measurement(value, *, prefix="", unit):
    return f"{prefix}{value} {unit}"

print(format_measurement(25, unit="ms"))
print(format_measurement(25, unit="ms", prefix="latency: "))
try:
    format_measurement(25)
except TypeError:
    print("required unit missing")
```

Expected output:

```text
25 ms
latency: 25 ms
required unit missing
```

This signature is legal even though `unit` has no default and follows `prefix` which has one: both are keyword-only. Their definition order does not require the caller to spell them in that order. This is different from ordinary positional parameter ordering rules.

### 4.2 Engineering use cases and limitations

Use keyword-only options when a name conveys safety-relevant meaning: `preview=True`, `timeout_seconds=5`, `max_records=100`, `threshold=0.8`. These examples are proposed local interface designs, not guarantees about real provider SDKs. A keyword-only Boolean is clearer than a bare Boolean, but the name does not authorize external actions, establish permissions, or ensure the caller chose an appropriate value. A typo in a keyword is normally rejected if the function has no `**kwargs`; a permissive mapping can change that property.

## 5. Combining `/` and `*`: a complete fixed contract

The roadmap's central example is a discount price calculation. Start with a minimal demonstration before introducing validation. For learning purposes `amount` is a numeric quantity in illustrative units, and `rate` is a discount fraction between zero and one. A rate of `0.1` means ten percent, not ten units and not one-tenth of one percent.

**D06 — Both markers in the same definition.**

```python
def price(amount, /, *, rate=0.1):
    return amount * (1 - rate)

print(f"{price(200):.2f}")
print(f"{price(200, rate=0.25):.2f}")
try:
    price(200, 0.25)
except TypeError:
    print("rate must be named")
try:
    price(amount=200, rate=0.25)
except TypeError:
    print("amount must be positional")
```

Expected output:

```text
180.00
150.00
rate must be named
amount must be positional
```

Here `amount` is required and positional-only; `rate` is optional and keyword-only. There are no positional-or-keyword parameters, no variadic collectors, and no permission to supply unknown options. A valid call may still fail the eventual value contract. The demonstration is intentionally minimal: it does not yet validate types, finiteness or ranges. Do not reuse it for accounting or invoice settlement.

### 5.1 Worked calculation and binding trace

For `price(200, rate=0.25)`:

1. Evaluate the provided argument expressions: integer `200` and floating-point `0.25`.
2. Bind `amount` to the object supplied in the first positional slot.
3. Bind `rate` to the object supplied under the keyword `rate`.
4. Do not use the default because `rate` is already supplied.
5. Compute `1 - 0.25 = 0.75` and `200 * 0.75 = 150.0`.
6. Return the result. The surrounding f-string displays two digits after the decimal point.

The formatting controls display, not arithmetic precision. Floating-point calculations are approximate in general. The guided exercise uses an explicitly bounded numerical model and approximate tests, not a currency settlement rule.

| Call | Binding of `amount` | Binding of `rate` | Accepted by signature? |
|---|---|---|---|
| `price(200)` | 200 | Default 0.1 | Yes |
| `price(200, rate=0)` | 200 | 0 | Yes |
| `price(200, rate=1)` | 200 | 1 | Yes |
| `price(200, rate=2)` | 200 | 2 | Yes; validation should reject it |
| `price(200, 0.1)` | 200 | Cannot bind positionally | No |
| `price(amount=200)` | Cannot bind by keyword | Default possible only in valid call | No |
| `price(rate=0.1)` | Missing | 0.1 | No |
| `price(200, discount=0.1)` | 200 | Unknown keyword | No |
| `price(*[200], **{"rate": 0.2})` | 200 | 0.2 | Yes |
| `price(200, rate=0.2, **{"rate": 0.3})` | — | Duplicate keyword supply | No |

These are conceptual binding traces; on a rejected call no completed set of local bindings is delivered to a successfully entered function body. Do not assume the exact order of error reporting if several violations are present.

## 6. Star argument design and parameter ordering

### 6.1 Bare star versus named star

Sometimes the caller genuinely has a variable number of values. A named star collects additional positional arguments in a tuple, and later named parameters must be keyword-only. A bare star rejects extra positions instead. The choice affects the API's meaning, not just its appearance.

**D07 — A variadic aggregation with a required named option.**

```python
def summarize_batch(first, /, *others, unit, label="total"):
    total = first + sum(others)
    return f"{label}: {total} {unit}"

print(summarize_batch(10, unit="records"))
print(summarize_batch(10, 20, 5, unit="records", label="accepted"))
try:
    summarize_batch(10, 20, "records")
except TypeError:
    print("unit must be supplied by name")
```

Expected output:

```text
total: 10 records
accepted: 35 records
unit must be supplied by name
```

In the last call `"records"` would be an extra positional value, not `unit`; the required named option is missing, so the body is not entered. In the second call `first=10`, `others=(20, 5)`, `unit="records"` and `label="accepted"`. A separate input contract would be necessary to reject an invalid element of `others` when `unit` is present. This example is deliberately scoped to binding and aggregation.

### 6.2 All five kinds together

**D08 — A mixed call and binding trace.**

```python
def route(source, /, limit=10, *tags, mode, **metadata):
    return source, limit, tags, mode, metadata

print(route("orders", mode="local"))
print(route("orders", 5, "new", "daily", mode="local", owner="team-a"))
print(route("orders", limit=3, mode="local"))
```

Expected output:

```text
('orders', 10, (), 'local', {})
('orders', 5, ('new', 'daily'), 'local', {'owner': 'team-a'})
('orders', 3, (), 'local', {})
```

The first position fills `source`. The next position, if present, fills `limit` before any values enter `tags`. A named `limit=3` also works because `limit` is not positional-only. All extra keyword arguments not assigned to regular named slots enter `metadata`. Here `mode` is required even if metadata is supplied. If a positional value has already filled `limit`, supplying `limit=` as well is invalid; `**metadata` does not rescue duplicate assignments to a positional-or-keyword parameter.

| Parameter | Kind | Second call's bound value |
|---|---|---|
| `source` | Positional-only | `"orders"` |
| `limit` | Positional-or-keyword | `5` |
| `tags` | Variable positional | `("new", "daily")` |
| `mode` | Keyword-only | `"local"` |
| `metadata` | Variable keyword | `{"owner": "team-a"}` |

A design with all five kinds is useful to understand, but is rarely necessary for a small stable function. In the business-rule library prefer the smallest signature that captures the requirements. Many options can instead become a separate, validated configuration object in later modules.

### 6.3 Ordering rules and syntax errors

- A slash requires at least one preceding positional-only parameter, can appear only once, and precedes any star boundary.
- Before the star boundary, a required ordinary positional parameter cannot follow one with a default, even across `/`.
- The bare `*` must be followed by at least one named keyword-only parameter; `**kwargs` alone is not sufficient after it.
- `*args` and bare `*` are alternative ways to establish the keyword-only boundary; do not combine them as separate markers.
- `*args` and `**kwargs` cannot have explicit default expressions. Empty collectors are supplied when no extra arguments match.
- A `**kwargs` parameter comes last, except for an optional trailing comma. Parameter names cannot be repeated.

Consider these deliberately invalid definitions. They are strings for analysis, not code to paste into a Python source file as function definitions.

| Invalid definition | Reason |
|---|---|
| `def f(/, x): pass` | No parameter before slash |
| `def f(a=1, /, b): pass` | Required positional slot follows a default |
| `def f(a, *): pass` | Bare star has no named keyword-only parameter |
| `def f(a, *, **kw): pass` | Bare star still lacks a named keyword-only parameter |
| `def f(*args, *, mode): pass` | Two star boundaries |
| `def f(*args=()): pass` | Explicit default for a variadic parameter |
| `def f(**kw, mode): pass` | Named parameter follows variable keywords |
| `def f(a, /, a): pass` | Duplicate parameter name |

**D09 — Verify grammar without executing the invalid definitions.** `compile()` checks the source string; here we do not execute the resulting code object. Use only the fixed educational strings below, not arbitrary downloaded code.

```python
invalid = [
    "def f(/, x): pass",
    "def f(a=1, /, b): pass",
    "def f(a, *): pass",
    "def f(a, *, **kw): pass",
    "def f(*args, *, mode): pass",
    "def f(*args=()): pass",
    "def f(**kw, mode): pass",
    "def f(a, /, a): pass",
]
for index, source in enumerate(invalid, start=1):
    try:
        compile(source, "<signature-example>", "exec")
    except SyntaxError:
        print(index, "rejected")
    else:
        raise AssertionError("expected invalid syntax")
```

Expected output:

```text
1 rejected
2 rejected
3 rejected
4 rejected
5 rejected
6 rejected
7 rejected
8 rejected
```

In contrast, `def f(a=1, /, *, b): pass` is valid: the required `b` is keyword-only, so it does not compete for a positional slot. `def f(a, /, b=1, *, c=2, d): pass` is also valid. Read the signature by parameter groups rather than memorizing an absolute rule about all defaults.

## 7. Call-site unpacking, duplicates and the positional-only name corner case

File 04 established that `*iterable` expands items into positional arguments and `**mapping` supplies keyword arguments. Those expansions obey exactly the same parameter-kind restrictions as manually written arguments. The caller cannot use unpacking to force a keyword into a positional-only slot or an extra positional value into a keyword-only slot.

**D10 — Unpacking respects the public contract.**

```python
def discount(amount, /, *, rate=0.1):
    return amount * (1 - rate)

print(f"{discount(*[100], **{'rate': 0.2}):.2f}")
try:
    discount(*[100, 0.2])
except TypeError:
    print("too many positional values")
try:
    discount(**{"amount": 100, "rate": 0.2})
except TypeError:
    print("amount cannot bind by name")
try:
    discount(100, rate=0.2, **{"rate": 0.3})
except TypeError:
    print("duplicate keyword")
```

Expected output:

```text
80.00
too many positional values
amount cannot bind by name
duplicate keyword
```

### 7.1 The advanced corner case: positional-only names and `**kwargs`

A positional-only parameter has a local name but does not occupy a keyword binding slot. Consequently, if a function also accepts arbitrary extra keywords, a keyword with that same spelling can be stored in `**kwargs`. It is not a second assignment to the positional-only parameter. Contrast this with a positional-or-keyword parameter.

**D11 — Distinguish two independent channels.**

```python
def record(identifier, /, **fields):
    return identifier, fields

print(record("row-1", identifier="external-7"))
try:
    record(identifier="row-1")
except TypeError:
    print("required positional identifier missing")

def ordinary_record(identifier, **fields):
    return identifier, fields

try:
    ordinary_record("row-1", identifier="external-7")
except TypeError:
    print("duplicate binding")
```

Expected output:

```text
('row-1', {'identifier': 'external-7'})
required positional identifier missing
duplicate binding
```

In the first call the record key `identifier` and the local positional parameter happen to share spelling; they represent separate values. In the second call `**fields` cannot supply the missing positional parameter. The third call violates a regular parameter's single-binding rule. This special behavior is useful for APIs that distinguish an input object from an independent field namespace. It is not a reason to allow arbitrary unvalidated metadata everywhere. A dictionary may also contain a key that would collide with an explicit keyword option, which still raises an error if supplied twice in the same call. A mapping with non-string keys cannot be expanded as keyword arguments.

### 7.2 Object sharing still applies

Parameter-kind markers do not create copies, freeze objects, make a function pure, or provide isolation. A mutable list supplied positionally or by keyword remains a shared object unless the program explicitly copies it. The tuple or dictionary collecting extra arguments is not a deep copy of their values. Revisit File 03 for ownership decisions; we will study side effects and purity in Files 13–14.

## 8. How binding works and how to inspect a signature

### 8.1 A conceptual runtime model

For a normal Python function call, reason in these stages:

```text
Caller expressions / unpacking
              |
              v
     Positional and keyword supplies
              |
              v
   Match positional slots in their order
   Match keyword-eligible slots by name
   Collect extras where declared
   Fill omitted defaults
   Check missing, duplicate and surplus supplies
              |
      +-------+-------+
      | valid         | invalid
      v               v
 Function body       TypeError
      |
      v
 Return value or body-raised exception
```

This is an observable binding model, not a promise of exact interpreter internals, allocation order or diagnostic precedence. Argument expressions can execute and have side effects before a binding error is reported. For example a function used to compute an argument may already have written a local message. Also, unpacking can fail before the target's body begins. Invalid target binding is not a sandbox or rollback mechanism.

**D12 — Distinguish caller evaluation from target execution.**

```python
def supply():
    print("argument evaluated")
    return 5

def target(*, value):
    print("target body entered")
    return value

try:
    target(supply())
except TypeError:
    print("target binding rejected")
print(target(value=supply()))
```

Expected output:

```text
argument evaluated
target binding rejected
argument evaluated
target body entered
5
```

The first call is rejected because `value` is keyword-only. Nevertheless `supply()` already ran. When the second call is valid, the target prints its own message and returns the value. In a real application keep effectful actions separate from experimental call-shape validation.

### 8.2 Inspecting parameter kinds

`inspect` is a standard-library module. The `signature()` function returns a `Signature` describing the callable when available; each parameter has a `kind`. `bind()` maps supplied arguments to parameter names without invoking the function body. It can raise `TypeError` for incompatible binding. Defaults do not appear in the initial mapping unless supplied explicitly; `apply_defaults()` fills omitted defaults and empty variadic collectors. This is a useful learning and diagnostic tool, not a substitute for actual calls, business validation or authorization. Some callables lack an inspectable signature; metadata and introspection behavior may vary, so test the real callable rather than assuming universal equivalence.

**D13 — Inspect and trace a mixed interface.**

```python
from inspect import signature


def configure(source, /, limit=10, *tags, mode, **metadata):
    return source, limit, tags, mode, metadata

sig = signature(configure)
print(sig)
for parameter in sig.parameters.values():
    print(parameter.name, parameter.kind.name)
bound = sig.bind("orders", mode="local")
print(bound.arguments)
bound.apply_defaults()
print(bound.arguments)
try:
    sig.bind(source="orders", mode="local")
except TypeError:
    print("binding rejected")
```

Expected output:

```text
(source, /, limit=10, *tags, mode, **metadata)
source POSITIONAL_ONLY
limit POSITIONAL_OR_KEYWORD
tags VAR_POSITIONAL
mode KEYWORD_ONLY
metadata VAR_KEYWORD
{'source': 'orders', 'mode': 'local'}
{'source': 'orders', 'limit': 10, 'tags': (), 'mode': 'local', 'metadata': {}}
binding rejected
```

`sig.parameters.values()` iterates over parameter descriptors in definition order. `bound.arguments` is a dictionary of bound names and values; the second print includes omitted defaults. The result is a description of binding, not proof that `configure` would satisfy its business requirements. `help(configure)` is another discovery tool from File 02; do not assert an exact full help rendering across environments.

## 9. Guided practical exercise — Restricted price calculation

### 9.1 Problem, objectives and contract

**Difficulty:** foundational to intermediate. **Associated lesson:** File 05. **Prerequisites:** Files 01–04, numeric types, conditions, and elementary percentage calculations. You will implement a small local business-rule function with an explicit interface. The function must distinguish invalid call shapes from invalid data, expose no global mutable state, and return a value rather than printing inside the calculation.

Scenario: a synthetic catalog contains integer starting amounts in illustrative units. The caller supplies one amount and may optionally specify a discount fraction. The client wants a clear API that cannot accept a second anonymous positional value. They also want to avoid silent acceptance of invalid data. This is a numerical exercise only; real billing requires a separately agreed currency, representation, rounding, reconciliation and domain rules.

| Contract item | Requirement |
|---|---|
| Signature | `price(amount, /, *, rate=0.1)` |
| `amount` | Required positional-only; exact built-in `int` (exclude `bool` and subclasses); 0 to 1,000,000 inclusive |
| `rate` | Optional keyword-only; exact built-in `int` or `float`; 0 to 1 inclusive; NaN and infinities rejected |
| Result | Built-in `float`, approximate discounted amount in illustrative units |
| Formula | `amount * (1.0 - rate)` |
| Invalid type | `TypeError` raised inside the function |
| Invalid range / non-finite rate | `ValueError` raised inside the function |
| Invalid call shape | `TypeError` raised by binding or call expansion |
| Validation order | Amount type → amount range → rate type → rate range |
| Side effects | None intended; no printing, file writes, mutation, network calls or external dependencies |

These limits are chosen for the exercise, not for all price APIs. Strict built-in type acceptance excludes Boolean and third-party numeric types, which are not required by the scenario. The rate range check is also sufficient to reject non-finite floats: neither infinity nor NaN satisfies both ordered comparisons. There is no conversion from a string; parsing belongs at the caller boundary. A zero rate must be preserved, not replaced by a default through `rate or 0.1`.

### 9.2 Design the algorithm before coding

Inputs: `amount` and optionally `rate`. Output: a floating-point number. Preconditions: binding succeeds and both values satisfy the table. Postcondition: result represents the discounted amount, remains between zero and the original amount inclusive within the stated numeric model, and neither input is modified. Invariants: there is no accumulated state; repeated identical accepted calls return the same numeric result. Termination: no loops or recursion; the bounded primitive operations finish.

Worked examples:

| Input | Reasoning | Expected result |
|---|---|---:|
| `price(200)` | 200 × (1 − 0.1) | 180.0 |
| `price(200, rate=0.25)` | 200 × 0.75 | 150.0 |
| `price(200, rate=0)` | No discount | 200.0 |
| `price(200, rate=1)` | Full discount | 0.0 |
| `price(0)` | Zero initial amount | 0.0 |
| `price(1, rate=0.1)` | One unit at 10% off | approximately 0.9 |
| `price(1_000_000, rate=0)` | Maximum allowed amount | 1,000,000.0 |
| `price(200, 0.25)` | Invalid binding | `TypeError` |
| `price(amount=200)` | Invalid binding | `TypeError` |
| `price(True)` | Boolean not accepted | `TypeError` |
| `price(200, rate=float("nan"))` | Not in permitted interval | `ValueError` |

Pseudocode:

```text
FUNCTION price(amount [positional only], rate [keyword only] = 0.1)
    IF amount is not exactly an integer: reject type
    IF amount is outside [0, 1000000]: reject range
    IF rate is not exactly an integer or float: reject type
    IF NOT (0 <= rate <= 1): reject range
    multiplier = 1.0 - rate
    result = amount * multiplier
    RETURN result
END FUNCTION
```

Before implementation, write the expected values and failure classes in your notebook. Draw a simple flowchart: each validation diamond has a rejection exit and a success arrow to the next check. The final valid branch computes and returns. No branch should calculate with invalid types. Decide which validation should run first when two values are invalid and preserve the stated order.

### 9.3 Guided reference implementation

**D14 — Write and run the function.** Save in a scratch file such as `lesson05_price.py` if you want to rerun it. It is a local practice file, not a new entry in the curriculum tree.

```python
def price(amount, /, *, rate=0.1):
    """Return an illustrative discounted amount as a float.

    amount: exact int from 0 to 1_000_000, passed positionally.
    rate: exact int or float from 0 to 1, passed by keyword if supplied.
    Raise TypeError for unsupported types and ValueError for invalid ranges.
    The result uses floating-point arithmetic, not currency settlement.
    """
    if type(amount) is not int:
        raise TypeError("amount must be an integer")
    if not 0 <= amount <= 1_000_000:
        raise ValueError("amount must be between 0 and 1000000")
    if type(rate) not in (int, float):
        raise TypeError("rate must be an integer or float")
    if not 0 <= rate <= 1:
        raise ValueError("rate must be between 0 and 1")
    return amount * (1.0 - rate)


if __name__ == "__main__":
    print(f"{price(200):.2f}")
    print(f"{price(200, rate=0.25):.2f}")
    print(f"{price(200, rate=0):.2f}")
    print(f"{price(200, rate=1):.2f}")
```

Expected output:

```text
180.00
150.00
200.00
0.00
```

Walkthrough: the first line establishes the binding contract before the body runs. The docstring records the restrictions and result semantics. `type(amount) is not int` deliberately rejects Boolean values, unlike an `isinstance(amount, int)` check. It also rejects integer subclasses; that is an exercise-specific constraint, not a universal recommendation. The chained comparisons reject out-of-range values without coercing strings. The final calculation uses `1.0` so the result is consistently a float for supported inputs. The main guard prevents printing demonstrations when the file is imported for testing. Its full module-execution details belong later; for this lab simply preserve the guard.

Trace for `price(200, rate=0.25)`: `amount=200`; exact integer check passes; range passes; `rate=0.25` is a float; interval check passes; multiplier `0.75`; returned float `150.0`. For `price(200, rate=float("nan"))`, binding and type checks succeed but the interval condition fails, so there is no returned price. For `price(200, 0.25)`, no body checks occur because binding is rejected.

### 9.4 Guided verification

**D15 — Run this block in the same interpreter session after D14, or append it below D14 in the scratch script.** In a separate test file, explicitly import `price` from the local scratch module. The expected numbers below come from the contract and hand calculations, not from the function under test.

```python
from math import isclose

valid_cases = [
    ((200,), {}, 180.0),
    ((200,), {"rate": 0.25}, 150.0),
    ((200,), {"rate": 0}, 200.0),
    ((200,), {"rate": 1}, 0.0),
    ((0,), {}, 0.0),
    ((1,), {"rate": 0.1}, 0.9),
    ((1_000_000,), {"rate": 0}, 1_000_000.0),
]
for args, kwargs, expected in valid_cases:
    observed = price(*args, **kwargs)
    assert type(observed) is float
    assert isclose(observed, expected, rel_tol=1e-12, abs_tol=1e-9)

invalid_cases = [
    ((200, 0.25), {}, TypeError),
    ((), {"amount": 200}, TypeError),
    ((), {"rate": 0.2}, TypeError),
    ((200,), {"discount": 0.2}, TypeError),
    ((True,), {}, TypeError),
    ((200.0,), {}, TypeError),
    ((-1,), {}, ValueError),
    ((1_000_001,), {}, ValueError),
    ((200,), {"rate": False}, TypeError),
    ((200,), {"rate": "0.1"}, TypeError),
    ((200,), {"rate": -0.01}, ValueError),
    ((200,), {"rate": 1.01}, ValueError),
    ((200,), {"rate": float("nan")}, ValueError),
    ((200,), {"rate": float("inf")}, ValueError),
]
for args, kwargs, expected_error in invalid_cases:
    try:
        price(*args, **kwargs)
    except expected_error:
        pass
    else:
        raise AssertionError("expected rejection")

try:
    price(200, rate=0.2, **{"rate": 0.3})
except TypeError:
    pass
else:
    raise AssertionError("expected duplicate keyword rejection")
print(f"passed {len(valid_cases) + len(invalid_cases) + 1} checks")
```

Expected output:

```text
passed 22 checks
```

The table has seven accepted and fourteen rejected calls plus a duplicate-keyword rejection. Each accepted case checks both the result type and approximate numeric value. `math.isclose()` compares floating-point values with explicit relative and absolute tolerances; for this bounded learning problem the selected tolerance is suitable for the demonstrated arithmetic, not a universal tolerance for all engineering applications. The test catches only the expected exception class; an unrelated exception propagates as a failure. An assertion is a development check and can be disabled by optimized execution. Run the guided tests without `-O`; the function's input validation is explicit and remains active under optimization. Full table-driven testing and assertion design will be taught in File 16.

One limitation of testing the exception type alone is that it may not distinguish a binding error from a body-raised error of the same class. Inspect the signature and, when debugging, use a separate harmless marker demonstration like D12. Do not alter the validated business function simply to print trace messages permanently.

### 9.5 Guided exercise deliverables and acceptance

Record the written signature contract, hand-calculated outcomes, pseudocode, source code, test table, actual interpreter version and output. Explain why the two invalid call shapes fail and why the zero-rate case must not silently use the default. Make a second run with a changed rate and an additional invalid input of your choice. For each, record expected versus observed outcomes and resolve mismatches. Acceptance requires all guided checks to pass, no secret data or external effects, and a successful independent variation. A copied output or generated implementation that you cannot explain does not satisfy the learner gate.

## 10. Independent programming exercises (no complete solutions)

Complete these without AI-generated implementations on your first attempt. Each exercise follows the current lesson's concepts. Predict outcomes before executing, use synthetic values only, and keep your scratch work outside the original curriculum tree. Hints are graduated; reveal them only after attempting the problem. The stated examples are acceptance oracles, not implementations.

### Exercise A — Named unit conversion

**Difficulty:** beginner. **Goal:** choose and enforce a fixed mixed signature. Implement `to_seconds(value, /, *, unit)` for exact nonnegative built-in integers up to 10,000 inclusive. Accept exactly `"s"` and `"min"` as strings; other string values raise `ValueError`, non-string values raise `TypeError`. Return an integer number of seconds. Reject invalid integer types including `bool` with `TypeError`, and out-of-range values with `ValueError`. Validate `value` before `unit`. No default unit. No IO or external dependencies.

| Example | Expected |
|---|---|
| `to_seconds(3, unit="min")` | 180 |
| `to_seconds(3, unit="s")` | 3 |
| `to_seconds(0, unit="min")` | 0 |
| `to_seconds(10_000, unit="min")` | 600000 |
| `to_seconds(3, "min")` | TypeError |
| `to_seconds(value=3, unit="s")` | TypeError |
| `to_seconds(3)` | TypeError |
| `to_seconds(3, unit="hours")` | ValueError |

Decompose the work into binding, data checks and conversion. Write your own pseudocode and trace the minute branch. Hint 1: choose the conversion multiplier using a condition. Hint 2: the unit must be explicitly stated; a default would contradict the requirement. Add at least four invalid-data tests, including a Boolean value, and one independent boundary test. Explain the constant-size arithmetic model, record the observed outputs, and demonstrate the two binding failures. Acceptance: all contract tests pass, output has exact `int` type, and you can explain why the slash and star are useful here.

### Exercise B — A variadic sensor-count summary

**Difficulty:** intermediate. **Goal:** design a named star collector and a required keyword-only option. Implement `count_report(first, /, *others, unit, label="total")`. Each count must be an exact built-in integer from 0 to 10,000 inclusive. Accept at most 20 total counts including `first`. Reject invalid count types with `TypeError` and counts outside the range or excess count length with `ValueError`. `unit` and `label` must be exact strings and must be one of `"records"`, `"items"` for unit and `"total"`, `"accepted"` for label. Reject invalid option types with `TypeError` and unsupported strings with `ValueError`. Return a string in the form `label: total unit`; no side effects. For combined invalid inputs, choose and document one validation order; tests for individual defects should not rely on that order.

| Example | Expected |
|---|---|
| `count_report(0, unit="items")` | `total: 0 items` |
| `count_report(5, 8, unit="records", label="accepted")` | `accepted: 13 records` |
| `count_report(unit="items")` | TypeError |
| `count_report(5, 8)` | TypeError |
| `count_report(5, True, unit="items")` | TypeError |
| `count_report(5, -1, unit="items")` | ValueError |

Hint 1: `others` contains extra positions, and the required `unit` cannot enter that tuple as a valid named option. Hint 2: count the number of arguments before processing all of them. Hint 3: use one validation path for each numeric value. Draw a trace for first plus two extras; write tests for 20 and 21 counts, a zero-only batch, a typo and unknown option, and a bad label. Explain O(n) processing time for n values under the bounded arithmetic model and why call expansion may occur before the limit check. Acceptance: required options remain required, the label default works, the output contains the correct total, and at least one new variation is verified without assistance.

### Exercise C — Compatibility audit and migration

**Difficulty:** intermediate. **Goal:** identify breaking changes without altering a real project. A published local function has signature `def quota(total, used, reserve=0): ...` and returns `total - used - reserve`. Its new proposed signature is `def quota(total, /, used, *, reserve=0): ...`. Assume all three values are nonnegative integer counts with `used + reserve <= total`; value validation is not the focus here.

Create two separate scratch implementations or functions named `quota_old` and `quota_new`. Construct a compatibility table for at least these calls:

```text
quota(100, 20)
quota(100, used=20)
quota(total=100, used=20)
quota(100, 20, 5)
quota(100, 20, reserve=5)
quota(100, used=20, reserve=5)
quota(100, 20, reserve=0)
```

For each, predict whether each version accepts it, and the result if accepted. Add one list/mapping-unpacked call and one typo case. Hint 1: the original accepts all three by position or name; the proposal restricts two independent binding routes. Hint 2: a migration can retain the old public function and expose a differently named stricter interface while consumers transition. Write a short migration plan, including documented examples, compatibility tests, deprecation communication, and criteria for eventual removal. Do not implement warning infrastructure or modify actual curriculum repositories. Acceptance: demonstrate at least two broken historical call shapes, identify preserved shapes, and explain why stricter syntax is a breaking API change even when the arithmetic remains identical. Record time and memory expectations for each unchanged calculation; no benchmark needed.

### Exercise D — Debugging and independent test design

**Difficulty:** intermediate. **Goal:** detect a signature defect and a value-contract defect. The following intentionally flawed fragment is for inspection, not the reference implementation:

```text
 def allocation(amount, /, *unused, rate=0.1, **options):
     rate = rate or 0.1
     return amount * (1.0 - rate)
```

Required contract: one positional-only amount, optional keyword-only rate, no surplus arguments or unknown keywords, explicit zero rate preserved, and the same bounded value restrictions as the guided price function. Write at least six tests before repairing it. Include `allocation(100, rate=0)`, `allocation(100, 0.2)`, `allocation(100, rat=0.2)`, one invalid type, one non-finite rate and one valid default call. Explain where the extra values currently go and why truthiness is not an omission check. Hint 1: a named star collects extras; a bare star does not. Hint 2: the interpreter supplies omitted defaults automatically. Repair independently and rerun your original tests; do not remove a failing test to make the suite pass. Acceptance: all specified call-shape and value checks succeed or reject as required; provide a before/after defect log and explain one more deliberately introduced mutation that your tests detect.

## 11. Systematic debugging and common mistakes

When a call fails, first classify the layer of failure. A syntax error means the source cannot be parsed or compiled as written; a binding error means the call cannot match the target signature; a value error can occur after successful binding when the body validates data. Some value-type violations also raise `TypeError`. The exception class alone may not uniquely identify the layer, so inspect the traceback and reproduce with the smallest safe example. If the caller computes an argument using another function, that computation can fail before binding. Do not immediately blame the target signature.

| Symptom | Likely cause | First check |
|---|---|---|
| SyntaxError at a definition | Invalid marker ordering or defaults | Compare against the five-kind ordering |
| Too many positional arguments | A keyword-only boundary or too many slots | Count fixed positional slots and named star collectors |
| Missing required keyword-only argument | Option omitted or supplied positionally | Check the named option and its default |
| Unexpected keyword | Misspelling or positional-only name | Read `inspect.signature()` and the call site |
| Multiple values | Positional slot already filled or duplicate unpacking | Trace explicit values and expanded mappings |
| Unexpected zero behavior | Truthiness replacing a valid value | Check default semantics and explicit zero tests |
| No error for typo | `**kwargs` swallowed the unknown key | Check whether extras are intentionally supported |
| Wrong result despite successful binding | Invalid value, units or calculation | Verify business rules separately |

A practical workflow:

1. Copy the minimal relevant call into a local scratch file; use synthetic data.
2. Write the expected call shape and result/error before executing.
3. Print or inspect the signature, not arbitrary object internals or sensitive values.
4. Expand the call mentally: which positional slots are filled, which keywords match, and which extras remain?
5. If binding succeeds, trace validation and arithmetic. If it fails, repair the call or deliberately redesign the API rather than randomly trying parameters.
6. Reproduce with one defect at a time; record the exact environment and observed exception.
7. Add a regression test, run the entire relevant test table, and explain why the repair works.

Avoid `except Exception: pass` around an entire calculation. It hides both expected and unexpected failures and may let bad results propagate. Likewise, do not catch a `TypeError` from a body and automatically retry with a different argument order: the function may already have performed effects or the error may reflect an invalid value. Only implement retry or adaptation logic against a specific documented contract.

## 12. API design, compatibility, complexity and industry applications

### 12.1 Choose parameter kinds from requirements

| Design question | Prefer | Trade-off |
|---|---|---|
| Is there one obvious primary operand whose local name should not be a public keyword? | Positional-only | Callers cannot name the operand for clarity |
| Are both positional and named forms useful, especially for existing callers? | Positional-or-keyword | More call forms to maintain and test |
| Are options easy to confuse, safety-sensitive or semantically important? | Keyword-only | Longer calls; existing positional callers may break |
| Is the number of homogeneous operands naturally variable and bounded? | `*args` | Extra values may be consumed accidentally; tuple collection and validation cost |
| Are there genuinely arbitrary independent names? | `**kwargs` with a documented policy | Unknown keys and collisions need explicit handling |
| Is the caller already holding a collection? | A collection or iterable parameter | Caller passes one object; element validation remains necessary |

Use ordinary parameters by default when the interface is small and clear. Restrict a particular parameter only when you can state the reason. Do not use a positional-only marker merely to appear advanced. For related values with different units, named options can make mistakes more visible. For variable-length data, accepting a list or iterable can be a better design than expanding it into many arguments. It avoids forcing callers to construct a large positional call and may permit bounded iteration in a later implementation.

### 12.2 Compatibility as preservation of accepted calls and semantics

A change is backward compatible for a set of consumers only if their supported old usage remains usable with equivalent promised behavior. Merely retaining the number of parameters or return type does not guarantee this. For example:

| Change | Effect on existing callers |
|---|---|
| Ordinary parameter becomes positional-only | Former keyword calls fail unless an explicitly designed adapter handles them |
| Ordinary parameter becomes keyword-only | Former positional calls fail or can acquire a different meaning with collectors |
| Rename ordinary/keyword-only parameter | Existing uses of its old keyword may fail or be captured by `**kwargs` |
| Rename positional-only parameter | Ordinary positional calls can remain valid; introspection and extra-key semantics still deserve review |
| Add optional keyword-only parameter | Often preserves old direct calls; may change behavior if a formerly extra keyword now binds explicitly |
| Add required keyword-only parameter | Existing calls that omit it fail |
| Change a default | Omitted-argument behavior can change silently |
| Remove `**kwargs` | Callers relying on extra keys may fail |
| Insert or reorder positional parameters | Existing values may bind to different roles |

**D16 — Compare old and new signatures with real calls.**

```python
def old_adjust(value, factor=2):
    return value * factor


def new_adjust(value, /, *, factor=2):
    return value * factor

calls = [((5,), {}), ((5,), {"factor": 3}),
         ((), {"value": 5}), ((5, 3), {})]
for args, kwargs in calls:
    results = []
    for function in (old_adjust, new_adjust):
        try:
            results.append(str(function(*args, **kwargs)))
        except TypeError:
            results.append("rejected")
    print(" -> ".join(results))
```

Expected output:

```text
10 -> 10
15 -> 15
10 -> rejected
15 -> rejected
```

A library migration should inventory representative call sites, test old and new call shapes, document changes, and choose a versioning/deprecation policy appropriate to the existing contract. If consumers cannot all migrate at once, retaining an old wrapper with the original explicit signature and introducing a new function under a distinct name can be safer than changing the original. Preserve old value semantics, not only syntax. Do not silently accept two conflicting option names or swallow errors to maintain superficial compatibility. This lesson does not implement release tooling, dependency pinning, warning infrastructure or semantic-versioning governance.

### 12.3 Complexity and resource reasoning

Let p be the number of positional arguments supplied, k the number of keyword arguments supplied, and n the number of extra values processed by a variadic function. With a fixed small signature and bounded primitive inputs, the guided price calculation takes constant time and constant auxiliary space in terms of those bounded inputs. This is an algorithmic model, not a Python interpreter performance guarantee; general arbitrary-precision integer operations are not constant in bit length. The exact bound on accepted amount and rate makes a fixed-size calculation reasonable for this exercise.

A variadic aggregation over n bounded values needs O(n) element visits. Extra positional and keyword collectors have sizes proportional to the number of collected values; the objects they reference are not automatically deep-copied. Expanding a large iterable can consume time and memory before the function body runs; a count check inside the callee cannot prevent that caller-side cost. With untrusted or unbounded input, prefer a bounded collection or a streaming interface with explicit limits at the ingestion boundary. Runtime binding costs depend on implementation and call shape. Do not claim that `/` makes an arbitrary application materially faster or that `*` is a performance optimization. Profile real workloads later when performance is a requirement.

### 12.4 Industry connections (illustrative interfaces)

| Domain | Example proposed signature | Why it helps / remaining work |
|---|---|---|
| Data engineering | `validate_rows(rows, /, *, max_errors=100)` | Separates input collection from named limit; schema, bounded iteration and error policy still needed |
| ML engineering | `classify(scores, /, *, threshold)` | Requires explicit threshold and makes policy visible; shape, range and model semantics still need validation |
| AI inference | `estimate_tokens(text, /, *, model_name)` | Names a model selection; real tokenization and supported models must be verified separately |
| Backend services | `build_response(payload, /, *, status=200)` | Distinguishes payload from protocol option; serialization, HTTP semantics and security remain separate |
| Platform engineering | `plan_cleanup(resources, /, *, preview=True)` | Makes preview explicit and separates data from policy; authorization and real action safeguards cannot be supplied by a signature alone |

These signatures are design sketches, not implementations or verified third-party APIs. They illustrate a general principle: define a narrow, understandable interface and enforce both the call shape and the domain rules. In larger systems, the same discipline helps with adapters, public libraries, schema validation, policy enforcement and compatibility testing. You will implement those deeper mechanisms in their owning modules and disciplines.

## 13. Practical execution, safety and AI-assisted coding verification

Work locally in a disposable learner-owned scratch directory. Use an already installed interpreter and record its version using `python --version` (or `python3 --version` if that is your configured command). Run an example by saving it into a local `.py` file and executing `python lesson05_price.py`. Use the same command family for version reporting and execution. Run without optimization for assertion-based exercises. No network calls, installation, secrets, real financial records, elevated permissions, or live service operations are required. Do not paste arbitrary input into `eval()` or `exec()`; D09 compiles only static known strings and does not execute them. Avoid unbounded argument expansion and sensitive argument logging.

AI-assisted verification process:

1. Before asking AI for help, produce your own signature, expected call matrix and pseudocode. Protect a separate independent test table from changes by the assistant.
2. Ask for explanations of a specific failure, not a replacement for the whole exercise. Read generated code line by line, verify all parameter kinds, check defaults and check for newly permissive collectors.
3. Run the original tests against the proposed change. Add negative cases for typo, positional-only misuse, keyword-only misuse, duplicate unpacking and explicit zero; do not weaken the contract to get green tests.
4. Compare actual outputs to independent calculations or explicit requirements. Confirm reported commands yourself. Never record that an example executed unless it really did.
5. Reimplement one exercise without AI and explain how the signature affects callers. Demonstrate a new test that rejects a deliberately flawed version. Restore your good implementation and rerun the tests.

Suggested evidence record (fill in your real results; blank is not passed):

| Field | Learner entry |
|---|---|
| Interpreter and OS | |
| Exercise and revision | |
| Expected binding/result | |
| Observed binding/result | |
| Test command and actual output | |
| Defect and root cause | |
| Repair and regression check | |
| Independent work and AI assistance, if any | |
| Remaining limitations | |

The evidence is your own practice record; this lesson cannot establish your mastery merely because a reference implementation has been tested.

## 14. Integration with the reusable business-rule function library

The module project `Projects/01-reusable-business-rule-function-library.md` will integrate function contracts, defaults, scope, pure functions, composition and table-driven checks. This lesson contributes the signature-design portion. When designing a discount, threshold, unit conversion or other deterministic rule, specify which operand must be positional, which options must be named, and which forms should be rejected. Keep calculation logic separate from external input parsing and printing. Apply explicit type and value validation when the project contract requires it. Before replacing an existing project function, inspect callers and tests and preserve its documented contract unless a change has been approved.

Stage-level project connections are intended learning applications, not verified implementation claims:

| Existing project | Possible application of this lesson |
|---|---|
| 01-personal-expense-ledger-cli | Named calculation options, preserving currency policy and existing CLI semantics |
| 02-log-investigation-and-reliability-cli | Named filtering limits and units |
| 03-data-quality-and-transformation-pipeline | Explicit rule options and bounded validation inputs |
| 04-rule-based-risk-review-engine | Named threshold and policy selections, without confusing syntax with governance |
| 05-inventory-management-system | Clear quantity-update contracts and compatibility checks |
| 06-reusable-python-validation-library | Stable public signatures and controlled additional options |
| 07–10 stage repositories | Later adapters, streaming, plugins and application interfaces; do not implement prematurely |

For the current module, submit a short design note containing your proposed signature, valid/invalid call matrix, justification of parameter kinds, value contract, and compatibility risks. Preserve previously approved project behavior. Full project code, OOP, packaging, advanced scope, decorators and infrastructure are outside this file's deliverable. Use the named project specification when it becomes available instead of inventing its existing contract.

## 15. Knowledge check and mastery verification

Answer the following independently and show reasoning before looking back at the worked examples:

1. Explain the five parameter kinds and the difference between a parameter and an argument.
2. Why does a slash not consume an argument slot? Why can the positional-only name still appear inside the function?
3. In `def f(a=1, /, *, b): ...`, which input is optional and which is required? Why is the definition legal?
4. Why is `def f(a=1, /, b): ...` invalid? How would you redesign the interface if `b` must be required?
5. Predict the bindings for `def f(a, /, b=2, *args, mode, **kw): ...` called with `f(1, 3, 4, mode="test", owner="a")`.
6. Explain why `f(1, 3, b=4, mode="test")` fails for that same signature.
7. Explain when a positional-only name can also be present inside a `**kwargs` dictionary.
8. Does a keyword-only parameter validate a numeric range? Give an example of a valid call shape but invalid data.
9. Why does `price(200, rate=0)` require a test even though the default rate is 0.1?
10. Why can an argument-producing expression execute even when target binding fails?
11. What is the difference between `inspect.signature(fn).bind(...)` and a real call?
12. Give one case in which adding an optional named parameter changes previously accepted keyword behavior.
13. Why might an ordinary parameter be a better choice than a positional-only one?
14. Explain how variadic collection differs from call-site expansion and what memory costs might follow.
15. Describe a migration from a flexible public signature to a stricter one without immediately breaking all old callers.

### 15.1 Practical mastery gate

This is a provisional lesson-level self-assessment, not the formal module completion gate. All critical items must be demonstrated; a high written score cannot compensate for a failure to implement or test independently.

| Evidence | Pass condition |
|---|---|
| Concept explanation | Correctly distinguish all five kinds, defaults, binding and value validation |
| Prediction and tracing | Predict at least 8 of 10 new calls correctly, then correct and explain every mistake |
| Guided implementation | All 22 checks pass in your recorded environment |
| Independent implementation | Exercises A and B meet their contracts without copied solutions |
| Compatibility analysis | Exercise C identifies both broken call forms and a workable migration strategy |
| Debugging | Exercise D detects and repairs the permissive collectors and zero-rate defect, with meaningful negative tests |
| Technical defense | Explain why signature restrictions are not data validation, copying, isolation or authorization |
| Evidence integrity | Record actual outputs and remaining uncertainty; distinguish your work from AI assistance |

If any critical item fails, revise the relevant section, design a different call or input, and repeat without simply memorizing the earlier example. Do not advance based solely on recognizing syntax. When you can design a function's interface, predict its behavior, verify it and explain the compatibility consequences, the learning purpose of this file has been met.

## 16. Summary and next learning requirements

The signature is a deliberate contract. `/` restricts earlier parameters to positional binding. Bare `*` requires later named parameters to be supplied by keyword and rejects extra positional arguments. A named star collects extra positions and also creates a keyword-only boundary for parameters that follow. `**kwargs` collects unmatched keyword values, including a same-spelled positional-only name where applicable. Defaults supply omitted values independently of parameter kind. None of these mechanisms changes object-sharing semantics or proves that values are valid. Prefer the clearest interface for the problem, test positive and negative call shapes, and consider compatibility before changing a public function.

Before the next lesson, independently implement a small restricted API, predict its accepted and rejected calls, explain how a zero option differs from omission, and defend one signature migration decision. This completes the function-definition subcategory. The next scheduled file is `06-scope-lifetime-and-global-state.md` in `SC02-Scope-Namespaces-Closures-and-Binding/`. It will address local and global names, state across calls, and object lifetime. Continue only after the applicable prerequisite and progression requirements are satisfied.
