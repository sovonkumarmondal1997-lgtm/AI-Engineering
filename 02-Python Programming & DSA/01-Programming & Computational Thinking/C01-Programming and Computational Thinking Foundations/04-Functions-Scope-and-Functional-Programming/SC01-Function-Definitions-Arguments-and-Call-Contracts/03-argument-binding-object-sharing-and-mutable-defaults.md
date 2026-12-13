# Argument Binding, Object Sharing, and Mutable Defaults

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC01-Function-Definitions-Arguments-and-Call-Contracts |
| Position | Module 03/26 · Category 270/309 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose and learning objectives

The preceding lessons established how to define functions, call them, return values and document interfaces. This lesson addresses a deeper question: **what happens to an object when it enters a function, and who is affected when it changes?**

Imagine that a function prepares a list of validation errors for each incoming order. The first order contains one error. The second order has a different error. If the second order's result unexpectedly contains the first order's error, the arithmetic and conditionals may be correct while the function's state management is wrong. Another function might normalize a customer's record and accidentally change the original record used in an audit. Both defects involve ownership and object sharing, not merely Python syntax.

By the end, you should be able to:

- Explain Python's argument-passing model as binding local parameter names to objects, not conventional pass-by-reference.
- Trace the caller's names, parameter names, identities, values and returned references independently.
- Distinguish rebinding, in-place mutation, shallow copying and copying nested mutable data.
- Predict how ordinary and augmented assignments behave for built-in integers, lists and tuples.
- Explain definition-time evaluation, default-object lifetime and repeated-call contamination.
- Correct mutable defaults with a `None` sentinel, and decide when that alone is insufficient.
- Distinguish a caller-owned mutable collection from a function-owned working collection; document whether an interface mutates its input.
- Design and independently verify a small function with optional collection arguments, including repeat calls, explicit empty inputs, invalid arguments and isolation between outputs.

### 1.1 Prerequisites and readiness

Revise Module 02 lessons 11–12 (lists, aliases and copying), 20–21 (mutability and identity), 23 (`None`), Module 03 conditionals and loops, and the preceding two Module 04 lessons. You should be able to trace `a = [1]; b = a`, distinguish `is` from `==`, explain a default value, and know that returning a result differs from printing it. If not, revise those concepts before the independent tasks. The `copy` module will be used only for a small nested-list example; no installation is needed. Simple exceptions are used to express contracts; comprehensive exception design belongs later.

Study order: read the mechanism → draw the objects and names → predict outputs → execute → compare → repair a defect → independently design and test a variation. Do not use an AI assistant to predict or implement the independent assessment for you.

## 2. The runtime model: names, objects and references

In Python, a name is a way of referring to an object. An object has an identity, type and value. Assigning another name to the object does not automatically duplicate it. This is a language-level model; the arrows below represent references, not physical addresses, CPU registers or fixed locations in RAM.

| Term | Meaning in this lesson |
|---|---|
| Binding | Association between a name and an object |
| Argument | Object obtained by evaluating an expression supplied at a call site |
| Parameter | Name declared by the function, bound during a call |
| Reference | Relationship that lets a name or container refer to an object |
| Alias | Another name or access path to the same object |
| Identity | Distinguishes one object from another; `is` compares identity |
| Equality | Whether objects compare equal according to their type's equality rules |
| Mutation | Change to an existing object's observable contents or state |
| Rebinding | Changing which object a name refers to |
| Ownership | An interface-design convention describing who may retain or change data; Python does not enforce exclusive ownership automatically |

A list is a mutable container; an integer is immutable. A tuple cannot have its element references replaced, but an element may itself be a mutable list. A reference does not imply a copy, and immutability of an outer container does not necessarily imply immutability of all reachable objects.

### D01 — Observe an argument's identity

Predict the three lines before running this standalone demonstration.

```python
# D01

def inspect_argument(values):
    print(values is original)
    print(values == original)


original = [10, 20]
inspect_argument(original)
print(original is [10, 20])
```

Expected output:

```text
True
True
False
```

The caller's name `original` and the local parameter `values` refer to one list while the call is executing. The last expression constructs a different list with equal contents. The function reads `original` from the surrounding module only to illustrate identity; actual business functions should not depend on such a hidden comparison. Detailed name lookup is reserved for the scope lessons.

```text
Caller: original -----+
                      +----> List A [10, 20]
Callee: values -------+

New list literal ----------> List B [10, 20]
```

Use `is` for identity questions (and for the `None` sentinel). Use `==` for content comparison where supported. Do not test identity of small integers or strings to deduce Python's argument-passing model: object reuse is implementation-dependent. `id()` is useful for a live-object diagnostic, but its numeric output is not portable or stable across runs; an identity number may be reused after an object ceases to exist.

## 3. How ordinary argument binding works

For an ordinary user-defined function with positional-or-keyword parameters, reason using this simplified sequence:

1. Python evaluates the callable and the supplied argument expressions.
2. Positional arguments fill parameters in declaration order; ordinary keywords match parameter names.
3. A parameter not filled by a supplied argument receives its stored default, if any.
4. Missing required arguments, duplicate bindings or unsupported keywords cause a call error rather than entering the function body.
5. For a valid call, parameter names are bound to the selected objects in the new execution context.
6. The body executes. It may read, mutate or rebind names. Returning a value passes an object back; it does not automatically copy it.

This model does not require knowing CPython's internal frame or calling optimizations. The function can share objects with its caller even though its parameter bindings are local. For example, supplying `None` explicitly fills a slot; it does not ask Python to substitute the default.

### D02 — One object passed into two parameters

```python
# D02

def mark(first, second):
    print(first is second)
    first.append("checked")
    print(second)


flags = []
mark(first=flags, second=flags)
print(flags)
```

Expected output:

```text
True
['checked']
['checked']
```

| Step | Caller `flags` | Callee `first` | Callee `second` | List A contents |
|---|---|---|---|---|
| Before call | A | not bound | not bound | `[]` |
| After binding | A | A | A | `[]` |
| After append | A | A | A | `['checked']` |
| After ordinary return | A | call ended | call ended | `['checked']` |

The two parameters do not promise independent collections. A function accepting two mutable inputs may need an explicit contract permitting or forbidding aliasing. If both arguments refer to the same object, two independent-looking operations may affect the same data.

### D03 — Invalid calls do not enter the body

```python
# D03

def show(value, label="sample"):
    print("body", value, label)


show(7, label="ok")
try:
    show(7, value=8)
except TypeError:
    print("duplicate binding rejected")
try:
    show(label="missing")
except TypeError:
    print("missing argument rejected")
```

Expected output:

```text
body 7 ok
duplicate binding rejected
missing argument rejected
```

Notice that the two failed calls do not print `body`. Argument expressions can themselves have side effects before a call is rejected, so a binding failure does not imply that no preceding expression executed. Do not confuse a call-binding error with a `TypeError` raised inside a valid function call during application-level validation.

### 3.1 Why Python is not conventional pass-by-reference

In a conventional pass-by-reference model, a parameter can be an alias for the caller's variable itself; assigning to it can replace the caller's binding. Python does not work that way for ordinary function parameters. It is commonly described as **pass-by-assignment** or **call-by-sharing**: the same object can be shared, but the callee's local name is distinct from the caller's name. The rules do not switch between pass-by-value for integers and pass-by-reference for lists. Object mutability explains the different observable behavior.

To communicate a replacement object back, return it and let the caller decide whether to assign it. To communicate an in-place change, mutate a shared object only when the interface permits that behavior. This distinction is foundational for debugging library code, where the caller and callee may be maintained by different engineers.

## 4. Mutation versus reassignment

### D04 — Mutating a list and replacing a local binding

```python
# D04

def append_flag(flags):
    flags.append("review")


def replace_flags(flags):
    flags = ["replacement"]
    return flags


current = ["new"]
append_flag(current)
print(current)
replacement = replace_flags(current)
print(current)
print(replacement)
print(current is replacement)
```

Expected output:

```text
['new', 'review']
['new', 'review']
['replacement']
False
```

`append_flag` mutates the list that the caller already owns. It returns `None` implicitly. `replace_flags` binds its parameter to a different list, then returns that list. It leaves the original unchanged. In both cases, a local parameter was originally bound to the caller's list.

```text
During replace_flags, before assignment:
current ----+----> A ['new', 'review']
flags ------+

After flags = ['replacement']:
current --------> A ['new', 'review']
flags ----------> B ['replacement']

After replacement = replace_flags(current):
current --------> A ['new', 'review']
replacement ----> B ['replacement']
```

### D05 — Immutable values and caller-controlled replacement

```python
# D05

def increase(count):
    count = count + 1
    return count


processed = 9
result = increase(processed)
print(processed, result)
processed = increase(processed)
print(processed)
```

Expected output:

```text
9 10
10
```

The integer 9 is never changed into 10. Arithmetic computes a result and assignment changes a binding. The final caller assignment explicitly updates `processed`. Do not infer that the integer object was copied on function entry. An immutable value can be shared safely with respect to mutation of that value.

### 4.1 Predict the effect of common operations

Assume `items` is a local parameter bound to a caller-owned built-in list.

| Operation | Effect on original list | Effect on local name |
|---|---|---|
| `items.append(5)` | Appends an element | Same object |
| `items[0] = 5` (nonempty list) | Replaces an element reference | Same object |
| `items.clear()` | Removes elements | Same object |
| `items[:] = [5]` | Replaces contents | Same object |
| `items = [5]` | None | Different list |
| `items = items + [5]` | None | Concatenated list |
| `items += [5]` | Extends built-in list | Same object |
| `items = items.copy()` | None | New shallow copy |

`=` is not always rebinding: the target matters. `items[0] = ...` assigns through the object rather than replacing the name `items`. Likewise, augmented assignment combines an operation with assignment and may mutate in place depending on the type. The table assumes built-in lists, not custom classes with operator implementations.

### D06 — The `+=` trap

```python
# D06

def extend_in_place(items):
    items += [3]
    return items


def extend_by_rebinding(items):
    items = items + [4]
    return items


def extend_tuple(items):
    items += (5,)
    return items


numbers = [1, 2]
first = extend_in_place(numbers)
second = extend_by_rebinding(numbers)
fixed = (1, 2)
third = extend_tuple(fixed)
print(numbers, first is numbers)
print(second, second is numbers)
print(fixed, third)
```

Expected output:

```text
[1, 2, 3] True
[1, 2, 3, 4] False
(1, 2) (1, 2, 5)
```

The list operation extends in place; ordinary concatenation produces a different list. Tuple concatenation cannot modify the original tuple. For integers, `+=` similarly changes the binding to an arithmetic result rather than changing the original integer. Never mechanically replace `x = x + y` with `x += y` in a function that promises not to mutate caller-owned data.

## 5. Returning references and deciding ownership

A function can return the same object it received, a different object, or a reference into a container. The return statement is not a copy boundary. A caller might unintentionally mutate a function's retained state by modifying a returned list.

### D07 — A returned object can remain shared

```python
# D07

def first_record(records):
    return records[0]


orders = [{"status": "new"}]
selected = first_record(orders)
selected["status"] = "reviewed"
print(orders)
print(selected is orders[0])
```

Expected output:

```text
[{'status': 'reviewed'}]
True
```

The function returns the first dictionary, not a detached snapshot. The example requires a nonempty list. In a real interface, specify whether an empty collection raises an error or produces a documented absence result. If the caller needs a snapshot of a flat dictionary of immutable values, a shallow copy is sufficient. If there are mutable nested values, inspect those too.

### 5.1 Three legitimate interface styles

| Style | Caller expectation | Typical result |
|---|---|---|
| Read-only access | Input unchanged by this call | Calculated result or documented shared read reference |
| Explicit in-place update | Input may be modified as documented | Often `None`, a count or other meaningful result |
| Copy-and-transform | Input unchanged; output owns the changed portion | New collection |

Python does not prevent future mutation of a reference returned by a read-only function. A promise of no mutation during a call is weaker than a promise of independent output. Clearly document which guarantee is intended. It is often better to return a result than to maintain hidden state, but deliberate in-place operations can avoid unnecessary copying for large data structures.

## 6. Default arguments and the lifetime of default objects

A default expression is evaluated when execution reaches the function definition, not whenever the function is called. The resulting object is retained as a default associated with that function object. Each omitted argument uses the stored object. An explicit argument uses the supplied object instead, including an explicit `None`.

### D08 — A default is an evaluated object, not a live expression

```python
# D08
limit = 3


def get_limit(value=limit):
    return value


limit = 8
print(get_limit())
print(get_limit(limit))
print(get_limit(None))
```

Expected output:

```text
3
8
None
```

The default was evaluated while `limit` referred to 3. Changing the outer binding to 8 does not change the stored default. If execution reaches a `def` again, a new function is created with newly evaluated default expressions; this is not a rule that defaults are evaluated only once for the entire lifetime of a process.

### D09 — The mutable-default defect

```python
# D09 — intentionally defective; do not reuse as a safe implementation

def collect_error(code, errors=[]):
    errors.append(code)
    return errors


first = collect_error("E01")
print(first)
second = collect_error("E02")
print(second)
print(first)
print(first is second)
print(collect_error.__defaults__[0] is first)
```

Expected output:

```text
['E01']
['E01', 'E02']
['E01', 'E02']
True
True
```

The function looks as if it creates a fresh list every time, but `[]` executes when the `def` statement runs. The first and second calls both omit `errors`, so they both operate on the same list. The first caller's returned list also changes during the second call. `__defaults__` on this user-defined function exposes a tuple containing its stored positional defaults; the tuple is immutable, but its element is a mutable list. Use this attribute for observation only, not to edit a live function's defaults. Keyword-only defaults are introduced in File 05.

```text
Definition:
function collect_error -> default tuple -> List D []

Call 1: errors -> D; append E01; first -> D
Call 2: errors -> D; append E02; second -> D

first -----+
second ----+----> D ['E01', 'E02']
function --+      (through its default tuple)
```

| Event | List D | Observable result |
|---|---|---|
| Definition | `[]` | No call yet |
| First omitted call | `['E01']` | First result refers to D |
| Second omitted call | `['E01', 'E02']` | Both results refer to D |
| Later explicit independent list | D unchanged by that call | Supplied list is used instead |

A default list is not necessarily destroyed at function return, because the function itself retains a reference. Returned references can also prolong the lifetime of the object. Exact reclamation timing depends on the implementation and reachability; do not build correctness around when memory is reclaimed.

### D10 — A tuple default is not automatically safe

```python
# D10 — intentionally defective nested mutable default

def collect_nested(code, state=([],)):
    state[0].append(code)
    return state[0]


print(collect_nested("A"))
print(collect_nested("B"))
```

Expected output:

```text
['A']
['A', 'B']
```

The tuple retains the same list reference. Mutation of the nested list is permitted even though tuple element replacement is not. A constant integer, string or tuple containing only immutable values is normally suitable as a default for a stateless interface. Do not treat an immutable outer wrapper as proof that the entire object graph is immutable.

### 6.1 Real engineering consequences

Suppose a long-lived backend worker invokes a defective function for two different requests. A later request may see results from an earlier one, even without concurrency. The scope of sharing depends on which function object is invoked and which calls omit that argument. Separate processes generally have separate ordinary in-process Python objects; this bug is not a mechanism for sharing objects across servers. But within a reused function object, repeated calls are sufficient to reproduce it.

A mutable default used as a cache or accumulator might be intentional, but then state, lifetime, eviction, failure behavior, concurrency, reset and ownership need deliberate design. A hidden list in a default parameter is usually a poor interface for such state. We will study broader state-management designs in later files.

## 7. Corrective pattern 1: use `None` and allocate inside

When omission means "start with an empty collection," use an immutable sentinel such as `None` and create a list during execution. This guarantees that omitted calls do not share that newly created outer list. It does **not** guarantee that explicit caller-provided lists remain unchanged.

### D11 — Fresh omitted defaults and deliberate mutation of explicit inputs

```python
# D11

def collect_error(code, errors=None):
    """Append code to errors, creating a list when errors is None."""
    if errors is None:
        errors = []
    errors.append(code)
    return errors


first = collect_error("E01")
second = collect_error("E02")
provided = []
third = collect_error("E03", provided)
print(first, second, first is second)
print(provided, third is provided)
print(collect_error("E04", None))
```

Expected output:

```text
['E01'] ['E02'] False
['E03'] True
['E04']
```

For omitted and explicit `None` inputs, the branch creates a separate list for each call. For the explicit list, that branch does not run and the function mutates the supplied list. This is a valid contract only if callers are told that an explicit list is modified. For this introductory example the caller must supply `None` or a list; defensive input validation appears in the guided exercise.

### 7.1 Why `if not errors` and `errors or []` are different

An empty list is a valid supplied object and evaluates as false in a condition. A `None` check distinguishes it from the sentinel. Replacing an explicit empty list with a fresh list changes ownership behavior even if the resulting contents appear correct.

### D12 — A truthiness-based repair can introduce a new bug

```python
# D12 — deliberately incorrect for a mutate-explicit-input contract

def add_notice(code, notices=None):
    notices = notices or []
    notices.append(code)
    return notices


empty = []
existing = ["old"]
result = add_notice("new", empty)
other = add_notice("new", existing)
print(empty, result, result is empty)
print(existing, other is existing)
```

Expected output:

```text
[] ['new'] False
['old', 'new'] True
```

The function silently abandons one caller-owned list and mutates another depending on whether it is empty. A test using only nonempty inputs would miss the defect. Write the desired policy first, then test explicit empty and nonempty arguments using both content and identity. The same caution applies to zero, `False` and empty strings in other interfaces.

### 7.2 When `None` is itself a meaningful value

Some APIs must distinguish omission from explicit `None`. For example, omission might mean "use the current configured timeout" while `None` means "no timeout". In that case choose a dedicated sentinel object or redesign the interface. A sentinel is a marker for a special case, not ordinary business data. Earlier Module 02 introduced sentinel concepts; this is their application to call contracts.

### D13 — Optional awareness: a unique sentinel

```python
# D13
MISSING = object()


def select_label(label=MISSING):
    if label is MISSING:
        return "automatic"
    return label


print(select_label())
print(select_label(None))
print(repr(select_label("")))
```

Expected output:

```text
automatic
None
''
```

The stored sentinel is intentionally shared as an identity marker, not mutated. It is created once for this example and the name should not be rebound. A local program can compare it with `is`; do not assume that a sentinel's identity survives serialization or crossing a process boundary. Here this is an optional awareness example, not a requirement to use sentinels for ordinary defaults.

## 8. Corrective pattern 2: copy when explicit inputs must remain unchanged

A `None` default solves unwanted reuse of the default object. A copy-and-transform interface solves a different problem: avoiding changes to a supplied object. For a flat list of strings or integers, a shallow copy is usually sufficient because these elements cannot be mutated in place.

### D14 — Shallow copy versus nested mutation

```python
# D14
from copy import deepcopy

original = [["new"], ["held"]]
shallow = original.copy()
shallow[0].append("review")
print(original)
print(shallow is original, shallow[0] is original[0])

deep = deepcopy(original)
deep[0].append("approved")
print(original)
print(deep)
print(deep[0] is original[0])
```

Expected output:

```text
[['new', 'review'], ['held']]
False True
[['new', 'review'], ['held']]
[['new', 'review', 'approved'], ['held']]
False
```

```text
Before nested mutation:
original -> Outer A -> Inner X ['new']
                  |--> Inner Y ['held']
shallow  -> Outer B -> Inner X
                  |--> Inner Y

After deepcopy (for these plain nested lists):
deep     -> Outer C -> Inner X2 ['new', 'review']
                  |--> Inner Y2 ['held']
```

A shallow copy duplicates the outer container but retains element references. `deepcopy` recursively copies supported compound objects and remembers objects already encountered during that copying pass. It can preserve alias relationships within the new structure; it is not guaranteed to make every reachable object a new object. Immutable objects may be reused. Some resources (e.g., open files, sockets) cannot simply be copied, and custom classes can control copying behavior. Do not deep-copy arbitrary untrusted objects or use `deepcopy` as a security isolation mechanism.

When the structure is known, copying only the part that will be changed can be simpler and cheaper. For example, for a list containing dictionaries of immutable strings, explicitly copy each dictionary if each must be independently editable. Deeper schemas need a stronger contract and validation. Decide how far isolation must extend before choosing a copy strategy.

## 9. Guided practical exercise — Build an isolated validation-error report

**Associated lesson:** File 03, argument binding and mutable defaults. **Difficulty:** Beginner to intermediate. **Prerequisites:** Lists, strings, `None`, conditionals, loops, function calls, simple exceptions and object identity. **Purpose:** Construct a function that generates a new error-code list for a request while preserving an optional caller-provided list. Demonstrate both value correctness and object independence.

### 9.1 Problem statement and functional requirements

A fictional order validator generates a short list of error codes. Sometimes an earlier processing stage supplies an existing list of codes. Implement `with_error(code, existing=None)` which adds one new code without modifying that existing list. The function must not retain any hidden collection between calls. All data is synthetic; it is not an actual risk decision system or production validator.

| Requirement | Contract |
|---|---|
| R1 — code | Exact built-in `str`; 1–16 characters; ASCII uppercase letters `A`–`Z`, digits `0`–`9` or underscore only |
| R2 — existing | `None` or exact built-in `list` of valid codes; at most 100 elements |
| R3 — omitted or `None` | Start with no prior codes |
| R4 — explicit collection | Preserve original contents, order and identity; return a separate list |
| R5 — append | Append the supplied code once at the end; duplicate codes allowed |
| R6 — result | Built-in list of valid strings; length is prior length + 1 (maximum 101) |
| R7 — type failures | Raise `TypeError` for non-string code, non-list/non-None input or non-string prior element |
| R8 — value failures | Raise `ValueError` for invalid code format, invalid prior element format or prior list over 100 |
| R9 — failure isolation | No mutation to caller's collection on rejected input |

Validation order: validate the new code first, then container type, then container length, then each prior code from left to right. The restrictions are exercise-specific, not a universal error-code standard. A result of length 101 is valid output but is too long to be supplied as `existing` in a subsequent call under this particular contract. That deliberate boundary prevents unbounded copying in the exercise. Strict built-in type checks are used to keep the model limited to predictable plain objects; production interfaces may deliberately accept broader sequence types.

### 9.2 Design before implementation

Identify three responsibilities: validate individual code strings, validate the optional collection, and construct a new result. A function that mutates the input and then copies it is wrong: the modification has already happened. A function that copies before validating does unnecessary work and could allocate too much memory. Validate first, then allocate.

```text
START with code and existing
    |
Validate new code ----------------invalid---> raise; no mutation
    |
Is existing None? -- yes --> create new empty list
    | no                                |
Check type and length                   |
    | invalid -> raise                  |
Validate each existing element          |
    | invalid -> raise                  |
Shallow-copy existing list              |
    +-----------------------------------+
    |
Append code to newly owned list
    |
Return list
```

Pseudocode:

```text
VALIDATE_CODE(value):
    require exact string type
    require length between 1 and 16
    for each character: require character in allowed alphabet

WITH_ERROR(code, existing = NONE):
    VALIDATE_CODE(code)
    if existing is NONE:
        result = empty list
    else:
        require exact list type
        require length at most 100
        for each old_code in existing:
            VALIDATE_CODE(old_code)
        result = shallow copy of existing
    append code to result
    return result
```

### 9.3 Guided reference implementation and walkthrough

Save the next block as `error_report.py` in a disposable local learning directory. The file is an exercise, not an additional entry in the official curriculum tree. Run it with the Python interpreter used for your prior lessons. Read the code first; identify which operations modify data and which only bind names.

```python
# D15 — guided reference implementation

def validate_code(code):
    """Require a 1–16 character ASCII uppercase error code."""
    if type(code) is not str:
        raise TypeError("code must be a string")
    if not 1 <= len(code) <= 16:
        raise ValueError("code length must be 1 to 16")
    allowed = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_"
    for character in code:
        if character not in allowed:
            raise ValueError("code contains an invalid character")


def with_error(code, existing=None):
    """Return a new list with code appended; never modify existing.

    existing must be None or a built-in list of at most 100 valid codes.
    Invalid types raise TypeError; invalid formats or size raise ValueError.
    Duplicate codes are preserved. The result may contain 101 elements.
    """
    validate_code(code)
    if existing is None:
        result = []
    else:
        if type(existing) is not list:
            raise TypeError("existing must be a list or None")
        if len(existing) > 100:
            raise ValueError("existing contains too many codes")
        for previous in existing:
            validate_code(previous)
        result = existing.copy()
    result.append(code)
    return result


first = with_error("MISSING_ID")
second = with_error("BAD_AMOUNT")
prior = ["CHECK_DATE"]
third = with_error("MISSING_ID", prior)
print(first)
print(second)
print(prior)
print(third)
print(first is second, third is prior)
```

Expected output:

```text
['MISSING_ID']
['BAD_AMOUNT']
['CHECK_DATE']
['CHECK_DATE', 'MISSING_ID']
False False
```

Line-by-line reasoning: `validate_code` rejects unsupported types before using `len`; checking characters against a fixed alphabet rejects whitespace, non-ASCII letters and punctuation not explicitly allowed. The `None` branch allocates an empty list. The other branch validates every original element and then shallow-copies the list. Because the elements are exact built-in strings, there is no nested mutable element to protect. Only `result` is appended to. The returned list belongs to the caller and is not retained by the function as a default. No hidden error list is created at definition time.

### 9.4 Dry run and correctness reasoning

For `with_error("BAD_ID", ["CHECK_DATE", "CHECK_DATE"])`, name the input list A and result list B.

| Step | A | B | Reason |
|---|---|---|---|
| Bind | `['CHECK_DATE', 'CHECK_DATE']` | absent | existing refers to A |
| Validate | unchanged | absent | No mutations during validation |
| Copy | unchanged | same contents as A | New outer list |
| Append | unchanged | `['CHECK_DATE', 'CHECK_DATE', 'BAD_ID']` | Only B changes |
| Return | unchanged | result | Caller receives B |

Preconditions for a successful call: input types, length and allowed characters satisfy R1–R2. Postconditions: R3–R6 hold and A is unchanged. During the validation loop, all earlier examined elements are valid and the input collection has not been modified. The loop terminates after at most 100 prior items; each string inspection examines at most 16 characters after its length check. If any validation fails, the function raises before constructing or modifying the working list. This reasoning assumes no concurrent modification of the input during execution; thread synchronization and arbitrary user-defined objects are outside this contract.

### 9.5 Guided test matrix (predict before running)

| ID | Input or sequence | Expected |
|---|---|---|
| T01 | `with_error('A')`, then `with_error('B')` | `['A']`, `['B']`, different objects; first unchanged |
| T02 | `with_error('A', None)` | `['A']` |
| T03 | Explicit empty list | New `['A']`; original stays `[]` |
| T04 | Prior `['B']`, add `'A'` | `['B', 'A']`; original unchanged |
| T05 | Prior `['A']`, add `'A'` | `['A', 'A']` |
| T06 | 16-character code and 100 prior codes | Valid 101-element list |
| T07 | Empty or 17-character code | `ValueError` |
| T08 | Lowercase, space, hyphen or Unicode letter | `ValueError` |
| T09 | Integer or `None` as code | `TypeError` |
| T10 | Nonempty tuple, empty tuple, or `False` as existing | `TypeError` |
| T11 | 101 prior codes | `ValueError` |
| T12 | Prior list containing integer or invalid string | Correct exception; prior unchanged |
| T13 | Change returned list after success | Original and other call's output unchanged |

Append the following guided verification block below D15 in the same file. It relies on the preceding definitions. These checks are learning examples, not a full production test suite. Run Python without `-O` so assertions are enabled. Assertions here check expected behavior; the actual input contract uses exceptions so it is not disabled by optimization.

```python
# D16 — append to D15 before running
one = with_error("A")
two = with_error("B")
assert one == ["A"] and two == ["B"] and one is not two
assert with_error("A", None) == ["A"]
empty = []
new = with_error("A", empty)
assert new == ["A"] and empty == [] and new is not empty
prior = ["B"]
combined = with_error("A", prior)
assert combined == ["B", "A"] and prior == ["B"]
assert combined is not prior
assert with_error("A", ["A"]) == ["A", "A"]
large = ["X"] * 100
bounded = with_error("A" * 16, large)
assert bounded == large + ["A" * 16] and len(large) == 100
combined.append("C")
assert prior == ["B"] and one == ["A"] and two == ["B"]

bad_cases = [
    ("", None, ValueError),
    ("A" * 17, None, ValueError),
    ("a", None, ValueError),
    ("A B", None, ValueError),
    ("A-B", None, ValueError),
    ("É", None, ValueError),
    (1, None, TypeError),
    (None, None, TypeError),
    ("A", ("B",), TypeError),
    ("A", (), TypeError),
    ("A", False, TypeError),
    ("A", ["X"] * 101, ValueError),
    ("A", ["B", 3], TypeError),
    ("A", ["B", "bad"], ValueError),
]
for code, data, expected_error in bad_cases:
    before = data.copy() if type(data) is list else data
    try:
        with_error(code, data)
    except (TypeError, ValueError) as error:
        assert type(error) is expected_error
    else:
        raise AssertionError("expected input rejection")
    assert data == before
print("guided checks passed")
```

Expected additional output (after D15's five lines):

```text
guided checks passed
```

### 9.6 Complexity and resource considerations

For a valid input let `n` be the number of prior codes, `m` the maximum code length in the call. Validation visits each prior code and the new one: up to `(n + 1) × m` character checks, plus a shallow copy of `n` references. Membership in the fixed 37-character alphabet has a bounded cost; the input-size model therefore gives O((n + 1) × m + n) time and O(n + 1) additional list-reference storage including the returned list. For the exercise, `m <= 16` and `n <= 100`; within those limits the costs are bounded. If input is over the list bound, reject before traversing the elements. If a string is over its length bound, reject before inspecting characters. These are abstract operation counts, not measured latency or bytes.

Copying a list does not duplicate all immutable strings. Returning a new list trades extra storage and traversal for isolation. A mutable default that grows for every call can retain references to previous data, increase memory use and introduce incorrect cross-call results. Fix the ownership defect before optimizing allocation. No claim about exact allocation sizes or amortized behavior on all Python implementations is required.

### 9.7 Safe execution, evidence and guided acceptance

Use only synthetic codes; no customer records, secrets, network access or external services. Keep the script local, use the standard library only, and limit experiments to the stated input bounds. Avoid logging raw sensitive data when investigating shared-state defects. Do not run an unknown AI-generated command. Record the interpreter version, script content, predicted outputs, observed outputs, test cases and differences. A guided exercise is complete when all listed test cases pass, you can explain why both `None` and copying are necessary for this contract, and you can demonstrate that changing one output does not change another. This is practice, not independent mastery.

## 10. Independent programming exercises — no complete solutions

Complete the following without copying the guided implementation or requesting AI-generated answers. For all exercises, use Python's standard library, plain built-in objects, synthetic data and no external services. Start with the contract, draw object graphs, predict normal and negative results, then implement and run. Record actual outcomes separately from predictions. For invalid types use `TypeError`; for invalid lengths or values use `ValueError` unless otherwise stated. Use a small disposable script per exercise, not additional curriculum files. Submit your code, trace, test matrix with expected and actual outcomes, and explanation of ownership choices.

### A. Repair an accumulating warning list (foundational debugging)

**Purpose:** Reproduce and repair a mutable default while preserving a deliberate in-place interface. **Prerequisite:** Sections 3–7. **Starter code (intentionally defective):**

```python
# I01 — independent exercise; intentionally defective

def append_warning(warning, warnings=[]):
    warnings.append(warning)
    return warnings
```

Requirements: warning is a nonempty exact string of at most 30 characters; warnings is `None` or a built-in list of at most 10 existing valid warnings. Omitted or `None` creates a new list; explicit list is updated in place and returned; no changes on invalid input. Maximum result length is 11. Duplicates are allowed. Validate the new warning and all prior warnings before updating. Use no external state.

| Scenario | Expected |
|---|---|
| Omitted `'late'`, then omitted `'missing'` | `['late']`, `['missing']`; different lists |
| Explicit empty list, add `'late'` | Caller list becomes `['late']`; same identity |
| Explicit `['old']`, add `'late'` | `['old', 'late']`; same identity |
| Ten valid warnings | 11 entries after success |
| Invalid warning `''`, number, or list over bound | Correct exception; no caller mutation |

Guidance: first reproduce the bug in one process, then draw the default object. In your own pseudocode separate the branch that selects the destination from the mutation step. Hint 1: when is `[]` evaluated? Hint 2: what comparison distinguishes `None` and `[]`? Hint 3: validate before committing an update. Test the explicit empty list by identity, not merely equality. Reason about O(n) validation for bounded-size strings and no copy of the explicit outer list. Acceptance: all examples and at least two additional failure cases pass; explain why a repair using truthiness fails. Independently change the maximum prior count to 3 and update only the related tests and contract.

### B. Generate an isolated retry plan (intermediate design)

**Purpose:** Design a copy-and-transform interface instead of an in-place update. **Prerequisite:** Sections 4–9. Write `next_delay(delay, history=None)` that returns a new list containing prior retry delays followed by the new delay. An exact integer delay must be 0–60 seconds inclusive (reject bool); history must be `None` or an exact list of at most 5 exact integers in that range. Do not mutate or retain the supplied list. Result length at most 6. No sleeping, networking or actual retries. Repeated omitted calls must be isolated.

Examples: `(0, None)` → `[0]`; `(60, [1, 2])` → `[1, 2, 60]`, original unchanged; `(5, [])` → `[5]`, original still empty. Negative delay, 61, `True`, a tuple, or an invalid prior element must be rejected without changes. Include maximum-length and result-mutation checks. Design a two-stage pseudocode algorithm for validation and construction. Hint 1: identify who owns each list; hint 2: for integers, what depth of copying is sufficient? Time and output-storage cost should scale linearly with prior length. Acceptance: all examples, at least two repeated-call sequences and three independently chosen edge cases pass; explain the difference from Exercise A. Change the contract to disallow repeated delay values and define the new expected behavior before coding the variation.

### C. Repair a shallow-copy leak in a nested record (intermediate reasoning)

**Purpose:** Choose isolation depth based on known data shape. **Prerequisite:** Section 8. Write `flag_first(records, flag)` for a built-in list of 1–5 dictionaries. Each dictionary must contain exactly the key `flags` mapped to a built-in list of at most 5 exact nonempty strings of at most 10 characters. The new flag follows the same string rule. Return a fresh outer list, with fresh dictionaries and fresh flag lists for **each record**, adding the flag only to the first result record. Output first record may have 6 flags. Preserve input, including nested lists. Define error behavior for malformed keys and empty input (use `ValueError`); use `TypeError` for incorrect container or element types. If two original records share a flag list, the corresponding output records must have independently editable flag lists; deliberate copying per record is required rather than preserving that alias.

Example: `[{"flags": ["new"]}, {"flags": []}]` with `"review"` returns `[{"flags": ["new", "review"]}, {"flags": []}]`; original remains unchanged. Include aliasing fixture: two distinct dictionaries sharing `shared = []`; both result flag lists must be distinct from `shared` and from each other. Test mutation of the second result's flags, and verify the first and input remain unchanged. Reject a malformed later record before making any caller-visible change. Hint 1: sketch all three levels of references; hint 2: a shallow outer copy fails; hint 3: copying the same nested object once and reusing it can violate the requirement for independent records. Give an operation count based on total flags and records. Use only bounded fixtures. Acceptance: normal, boundary, invalid and alias tests pass; explain why a generic deep copy of an aliased graph may preserve aliases and therefore not meet this particular contract. Independent variation: select the record to flag by a validated integer index, including out-of-range cases.

### D. Code-reading and failure investigation (independent assessment)

**Purpose:** Demonstrate reasoning before running code. **Prerequisite:** Sections 2–8. Treat each of the following statements as a separate hypothetical function body, with `items` initially bound to caller-owned `[1, 2]`: `items = items + [3]`, `items += [3]`, `items[:] = [9]`, `items.append([4])`, `items = items.copy()`. Predict caller content, parameter content, same-object status and whether returning the parameter would expose shared state. Then implement minimal experiments yourself. Repeat the augmented-assignment case with a tuple and explain why the outcome differs. Deliver an identity/contents trace for each case and a correction of any initial wrong prediction. Acceptance: predictions or corrected reasoning accurately explain all cases; no complete solution is provided here.

## 11. Systematic debugging: follow the object, not just the value

The common symptom of a shared-state bug is that a function passes an isolated test but fails when called multiple times in one interpreter. A different symptom is that the result looks correct but an unrelated caller later sees changed input data. A third is that an empty supplied collection behaves differently from a nonempty one. Debugging requires tracking both identity and content.

Use this workflow:

1. Write the intended ownership contract: may input change? Should output be distinct? Are duplicate elements allowed? Does omission mean fresh data?
2. Reproduce a minimal failing sequence in one process. Preserve the first returned reference rather than printing and discarding it.
3. Draw separate caller names, parameter names, retained defaults and any nested objects. Label objects A, B and so on.
4. Trace assignments: distinguish assigning a name, assigning an indexed item, calling a mutating method, and augmented assignment.
5. Compare contents with `==` and identity with `is`. Record booleans rather than relying on numeric memory addresses.
6. Inspect defaults read-only if needed. Compare explicit empty, nonempty and omitted arguments.
7. Choose a repair based on the contract. Do not replace every mutable argument with `None` indiscriminately.
8. Re-run the failing sequence and add a regression test that would fail on the old behavior. Preserve tests of input mutation, failure behavior and output isolation.

| Symptom | Likely investigation | Corrective decision |
|---|---|---|
| Earlier call's list contains later call's result | Stored mutable default or another retained reference | Allocate fresh collection for omitted calls |
| Explicit empty list not updated but nonempty one is | Truthiness substituted for absence | `is None` for a None sentinel |
| Original data unexpectedly changed | In-place method or indexed assignment | Copy or document mutation |
| Caller reassignment did not happen | Parameter rebound locally | Return replacement and assign in caller |
| Outer copy but inner records changed | Nested references still shared | Copy required nested parts |
| Assigning `items = items.append(x)` yields `None` | Mutating method returns `None` | Append as statement, return intended list |
| Input partially changed before failure | Validation after mutation | Validate complete input first when atomicity is required |
| Tests pass individually, fail together | Shared state survives calls | Run ordered and repeated sequences in one process |

A test checking only the most recent returned value is inadequate for cross-call isolation. Even two outputs equal by content can share an object; even two different outer lists can share nested elements. Make the tests match the actual contract rather than assuming `is not` at the outer layer guarantees independence everywhere.

## 12. Engineering decisions, trade-offs and industry applications

Decide which guarantee matters before selecting syntax. A function that increments a counter should usually return the new integer. A function that deliberately accumulates items can accept an explicit list and document the mutation. A function preparing new response data from a request should generally avoid modifying caller-owned fields unless designed as a transformation in place. These are design choices, not universal rules that all functions must be pure.

| Decision | Advantages | Costs and risks |
|---|---|---|
| Reuse immutable default | Clear, compact and no mutable accumulation | Cannot represent fresh mutable work directly |
| `None` and allocate inside | Fresh collection for omitted calls; low complexity | Explicit mutable argument may still be changed |
| Shallow copy then mutate | Independent outer collection; suitable for flat immutable elements | Nested aliases remain; O(n) references |
| Selective nested copy | Explicit ownership at known schema boundaries | Requires careful schema knowledge and verification |
| Generic deep copy | Convenient for supported nested structures | Cost depends on graph and copying behavior; may preserve aliases and copy too much |
| Intentional in-place mutation | Avoids extra collection copy; can be useful for accumulators | Requires clear ownership, alias and failure contract |

Real-world transfer (illustrative, not claims about a specific company's implementation):

- **Software engineering:** reusable validation utilities must not append diagnostics to a hidden default list. Document whether a returned collection can be independently edited.
- **Backend engineering:** per-request metadata should be separate between calls of a long-lived worker. Copying alone is not authorization, tenant isolation or thread synchronization.
- **Data engineering:** cleaning nested records in place can corrupt raw-input fixtures or later data-quality checks. Decide whether transformations own their outputs or consume input batches.
- **DevOps/SRE:** a log-classification helper should not retain prior alert codes in an implicit accumulator. Model explicit operation state and bound its size.
- **Machine learning/MLOps:** modifying a shared feature configuration can change subsequent runs. For nested Python configurations, establish a copy boundary and preserve the original experiment specification. Array and tensor copy/view semantics depend on their libraries and are not taught here.
- **Generative AI and agent engineering:** a function assembling a conversation or tool-argument list must not accidentally share mutable defaults across sessions. Use explicit session state; copying nested Python data is only one safeguard, not a complete security solution.
- **AI infrastructure:** shared in-process routing or evaluation metadata can cause unintended cross-request state. Avoid hidden mutable state; later courses address synchronization, process boundaries and resource lifecycle.

In a large system, the cheapest repair may be an interface change that makes the intended ownership obvious, rather than copying every data structure everywhere. Measure performance later on representative workloads. In this file, reason first about correctness, isolation and bounded resource use.

## 13. Practical execution, evidence and responsible AI-assisted coding

Run each D01–D15 block independently in a fresh script or interpreter session; D16 is appended to D15. The D09, D10 and D12 defects are intentional and must never be reused as safe implementations. I01 is intentionally incomplete from a correctness standpoint and is for independent repair. Code examples use syntax available in Python 3.12; their semantic behavior is not dependent on an OS-specific path or interpreter identity number. Record your actual runtime with `python --version` (or the interpreter command configured on your system). Use no external dependencies. Do not claim that an example has been executed merely because a predicted output looks plausible.

For each practical activity retain this evidence locally:

| Evidence field | Learner entry |
|---|---|
| Exercise and revision | |
| Interpreter, OS, command | |
| Input/ownership contract | |
| Predicted output and object graph | |
| Observed output and exception type | |
| Normal, boundary, invalid and repeated-call cases | |
| Regression test and original failure | |
| Explanation of differences and correction | |
| Independent variation and result | |
| AI assistance used (if permitted) and limitations | |

AI tools may help explain a concept after you have attempted it or review your own guided code. Do not let them complete the independent exercises. When reviewing generated code, check every default expression, every mutating operation and the depth of any copy. Run repeated-call tests in the same process, check explicit empty values and nested alias fixtures, and compare output identity and contents with an independently written oracle. Never accept a repair that deletes the test that exposes the defect, replaces it with a weaker equality check, or mocks away the actual function. A passing test is evidence only for the case exercised; it does not certify all possible inputs.

Avoid printing sensitive objects or recording real customer data in evidence. If you investigate memory consumption, use synthetic bounded fixtures and document the workload, runtime and limitations rather than making up benchmark values. Never mutate a live production function's default tuple or its contents as a debugging workaround. Keep the fix in reviewed source code.

## 14. Connection to the Module 04 project

The later `Projects/01-reusable-business-rule-function-library.md` requires reusable functions and explicit interfaces. Apply this lesson to independent business-rule evaluation and validation results. A rule evaluating one record should not inherit another record's diagnostics through a default list. Document any intentional in-place aggregation; otherwise return an independent collection where required. In the project, design tests that call the same rule twice, inspect the earlier result after the later call, test supplied empty lists, and use nested fixtures only when the project contract requires them. These are prospective design requirements to consider, not claims that the project has been implemented or verified. The stage-level validation library and rule-based risk review engine also benefit from these habits after their prerequisites are completed.

## 15. Knowledge check and mastery gate

Answer without consulting the examples first:

1. Why does assigning a new list to a local parameter not change the caller's name?
2. Why does appending to a parameter sometimes change the caller's list?
3. If two distinct parameters refer to one object, how many lists exist?
4. What does it mean for two lists to be equal but not identical?
5. At what event is a default expression evaluated? What happens when execution reaches the definition again?
6. Why does an omitted mutable default sometimes retain data between calls?
7. Why is explicit `None` distinct from omission at binding time even if your function treats both identically?
8. Why might `if not existing` be wrong for an explicit empty list?
9. How does `+=` differ for a built-in list and tuple?
10. Why is shallow copying insufficient for some nested structures?
11. Does `deepcopy` guarantee that all aliases inside the output disappear? Explain.
12. How would you design tests for a function that must never mutate its input, even on failure?

Suggested lesson-level acceptance (not a replacement for the official module completion gate): explain the binding mechanism without using misleading pass-by-reference terminology; independently draw mutation and rebinding traces; reproduce and fix the repeated-call defect; show separate results for omitted calls and the intended behavior of explicit empty and nonempty collections; implement Exercises A–C with their stated acceptance cases; complete Exercise D without external help; explain one failed prediction and its correction if any; and defend a choice of copy depth and complexity. If any competency is missing, revisit its owning section, add a new independently chosen test and reassess. Do not advance merely because the guided script ran successfully.

## 16. Summary and next lesson

The central mental model is that a function binds local names to objects. Mutation affects a shared object; rebinding changes a local name. Default expressions are evaluated when the definition executes, so retained mutable objects can accumulate data across omitted calls. A `None` sentinel plus allocation inside the function solves omitted-default sharing; copying or explicit ownership contracts address caller-supplied objects. Identity and content tests together reveal defects that isolated value tests miss.

**Next:** `04-args-kwargs-and-call-site-unpacking.md`. It will extend the ordinary call-binding model to variable-length argument collection and call-site expansion. Positional-only and keyword-only interface design belongs to File 05; complete scope and namespace reasoning, closures, pure functions and more advanced test design are covered in their respective later files. Do not treat those topics as prerequisites for the current lesson's core examples.
