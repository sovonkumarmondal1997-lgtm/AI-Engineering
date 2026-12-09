# 14 — Pure Functions, Immutability and Higher-Order Functions

## 1. Learning context and objectives

| Curriculum level | Location |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C01-Programming and Computational Thinking Foundations/` |
| Module | `04-Functions-Scope-and-Functional-Programming/` |
| Subcategory | `SC04-Pure-Functions-Composition-and-Design-Verification/` |
| Previous lesson | `13-pure-functions-and-side-effects.md` |
| Next lesson | `15-function-composition-and-small-testable-interfaces.md` |

**Purpose:** Move from identifying side effects to designing reusable transformations that preserve caller-owned state. Learn to pass behavior as an argument, return configured behavior from a function, combine simple transformations, and choose deliberately between copying and mutation.

**Prerequisites:** Module 02 object references, equality, lists, tuples and copying; Module 03 branches and loops; Module 04 function contracts, first-class functions, callables, closures and captured variables; File 13 purity and side effects. Revisit these topics if you cannot explain why two names referring to the same list can observe the same change. No classes, third-party packages, concurrency or formal functional programming background is required.

**Study sequence:** Recall purity → trace shared state → build new values → pass and return behavior → combine normalizers → verify results and ownership → assess resource costs → implement independent variations. Suggested time: 3–4 hours, plus remediation if needed; this is a planning estimate rather than a mastery requirement.

After this lesson, you should independently be able to:

- Explain how immutability supports purity without guaranteeing it.
- Distinguish rebinding, shallow copying, private mutation, nested aliasing and caller-visible mutation.
- Implement higher-order functions that accept or return functions and explain the lifetime of captured configuration.
- Explain why a higher-order function is only as predictable as the behavior it invokes and the state on which that behavior depends.
- Apply two pure transformations in a documented order; preserve the input and test both normal and failure cases.
- Estimate the cost of copying a list and decide when controlled mutation is appropriate.
- Verify an AI-generated transformation manually and defend the resulting design without AI assistance.

## 2. Connect purity, immutability and higher-order behavior

File 13 established two practical conditions for purity: the result depends on explicit input values and fixed semantics, and the calculation has no externally observable side effects. This lesson uses that value-oriented model for ordinary built-in objects. Defined validation failures are part of the contract, not successful return values. We do not treat allocation, execution time or private temporary storage as effects in this model.

| Term | Meaning in this lesson |
|---|---|
| Immutability | An object's type does not permit changing its own value or immediate contained references after creation. |
| Mutable object | An object whose contents can change without replacing the object itself. |
| Aliasing | Multiple names or containers refer to the same object. |
| Rebinding | A name is made to refer to a different object. |
| Ownership | A design convention specifying who may read or modify an object; not a Python-enforced access rule. |
| Transformation | A computation that takes data and produces a result in a defined form. |
| Higher-order function | A function that accepts one or more functions as arguments, returns a function, or both. |
| Callback | A callable supplied for another piece of code to invoke. |
| Composition | Connecting the result of one transformation to the input of another. |
| Snapshot | A representation of state at a particular point, with isolation determined by its contents and how it was created. |

These concepts address different questions:

```text
Immutability:      Can this object itself be changed?
Purity:            Does this computation depend on hidden state
                   or cause externally observable changes?
Higher-order code: Is behavior supplied or returned as a value?
Composition:       How do successive transformations connect?
```

None is a synonym for another. A function accepting a mutable list can be pure under a value-oriented contract if it does not modify the list and returns a value determined by its contents. A function accepting only integers can still be impure if it prints, reads changing global state or writes a file. A higher-order function can perform either pure or effectful work depending on its implementation and supplied callbacks.

## 3. Immutability and state ownership

### 3.1 Rebinding is not mutation

Strings and integers are immutable. Lists are mutable. A variable name is a binding to an object, not a box that necessarily contains an independent copy of a value.

**Example 1 — Predict before running.** Each demonstration in this lesson is a standalone Python script unless identified as a named file in the guided lab. Output blocks are expected outputs, not learner execution records.

```python
name = "  API  "
original = name
name = name.strip()
print(repr(original), repr(name))

values = [10, 20]
alias = values
values.append(30)
print(values, alias)

values = [100]
print(values, alias)
```

Expected output:

```text
'  API  ' 'API'
[10, 20, 30] [10, 20, 30]
[100] [10, 20, 30]
```

Trace:

| Statement | `values` refers to | `alias` refers to | Action |
|---|---|---|---|
| `values = [10, 20]` | List A | Not bound | Create list A |
| `alias = values` | A | A | Bind another name |
| `values.append(30)` | A: `[10, 20, 30]` | A | Change list A |
| `values = [100]` | List B | A | Rebind only `values` |

```text
Before rebinding:                  After rebinding:
values ─┐                          values ───> B [100]
        ├──> A [10, 20, 30]
alias ──┘                          alias ────> A [10, 20, 30]
```

These arrows show conceptual references, not physical addresses. Do not depend on the identity of equal immutable values; Python may reuse them. `==` compares values according to the objects' equality behavior; `is` compares identities.

### 3.2 Replace caller-visible mutation with a new result

Suppose an input list stores counts in a small local exercise. A business requirement says the original counts must remain available for a comparison. A new list is therefore part of the output contract, not just a stylistic preference.

**Example 2 — Refactor an in-place transformation.** Assume a finite, ordinary list of bounded integers; no concurrent changes. The first implementation intentionally changes the caller's list. The second performs the same numeric transformation with a new list.

```python
def increment_in_place(counts):
    for index in range(len(counts)):
        counts[index] += 1
    return counts


def incremented(counts):
    result = []
    for count in counts:
        result.append(count + 1)
    return result


first = [2, 5, 0]
second = [2, 5, 0]
print(increment_in_place(first), first)
changed = incremented(second)
print(changed, second)
print(changed is second)
changed.append(99)
print(second)
```

Expected output:

```text
[3, 6, 1] [3, 6, 1]
[3, 6, 1] [2, 5, 0]
False
[2, 5, 0]
```

In `incremented`, the empty list is private when the function starts. Each iteration reads an input value, calculates a new integer value, and appends it to that private list. The returned list becomes visible to the caller only after the work completes. This local mutation does not change the caller's original list. Under the given contract, the transformation is pure in the value-oriented sense.

Do not interpret the result list as immutable. The caller may subsequently modify it. That does not retroactively change what `incremented` did. Because the elements are immutable integers, this example also avoids nested mutable aliases.

**Trace for the second function:**

| Iteration | `count` | Private `result` | Original `counts` |
|---|---:|---|---|
| Before loop | — | `[]` | `[2, 5, 0]` |
| 1 | 2 | `[3]` | `[2, 5, 0]` |
| 2 | 5 | `[3, 6]` | `[2, 5, 0]` |
| 3 | 0 | `[3, 6, 1]` | `[2, 5, 0]` |

A useful loop invariant (a property that stays true between iterations) is that after processing `k` elements, `result` holds exactly the first `k` incremented values in order, and the input remains unchanged. Initially `k = 0`, the invariant holds; each iteration extends it by one item; after `n` items, the postcondition holds. Termination follows from iterating a finite list that is not changed during traversal.

### 3.3 Immutable container does not imply deeply immutable content

A tuple cannot replace its elements, but an element may refer to a list. A shallow list copy similarly creates a new outer list while retaining references to its elements. It is not a recursive copy.

**Example 3 — Trace nested references.** This demonstration intentionally mutates synthetic nested data to reveal a defect in a copying assumption.

```python
from copy import deepcopy

original = [["new"], ["review"]]
shallow = original.copy()
separate = deepcopy(original)
fixed_container = (original[0],)

print(shallow is original)
print(shallow[0] is original[0])
shallow[0].append("done")
print(original)
print(separate)
print(fixed_container)
```

Expected output:

```text
False
True
[['new', 'done'], ['review']]
[['new'], ['review']]
(['new', 'done'],)
```

```text
original (outer A) ── slot 0 ─┐
shallow  (outer B) ── slot 0 ─┼──> inner list ["new", "done"]
fixed_container (tuple) ──────┘

separate (outer C) ── slot 0 ───> different inner list ["new"]
```

The tuple's slot still refers to the same inner list. Its contents are not deeply immutable. `deepcopy` isolates the nested lists in this example; it is not a universal mechanism for isolating arbitrary resources, custom objects or all identities. It can be expensive, preserve shared references within the copied graph, and use custom copying behavior. Prefer a clear data contract over copying blindly.

If you need immutable values for this particular shape, you can represent the two rows as `(("new",), ("review",))`. Both nested containers and strings then have immutable contents. That representation does not establish deep immutability for arbitrary tuples. Hashability is a separate property; a tuple containing a list cannot be used as a dictionary key.

### 3.4 Choose an ownership contract

| Contract | Appropriate example | Risk to manage |
|---|---|---|
| Read input, return new value | Feature normalization or label preparation | Additional allocation |
| Mutate private workspace | Building a result list inside a function | Accidentally exposing or sharing workspace before completion |
| Mutate caller-owned input with permission | Explicit `sort_in_place` operation | Other aliases observe change; partial update on failure |
| Share immutable configuration | Tuple of allowed text labels | Nested contents may still be mutable |
| Copy a nested object | Small snapshot of ordinary nested records | Copy depth, cost and retained aliases |

For an API receiving input that belongs to another component, start by documenting whether mutation is permitted. A function name is helpful but not sufficient; its contract and tests must agree. Python does not automatically make arguments read-only.

## 4. Higher-order functions: pass behavior as a value

You already encountered first-class functions, closures, `map`, `filter`, and `sorted(key=...)`. Here the purpose is not to repeat their syntax, but to design behavior that can be reused without losing control of state.

### 4.1 Accept a function

**Example 4 — Separate a traversal from a transformation.** `apply_one` accepts a function and invokes it. The supplied behavior determines the computation.

```python
def double(value):
    return value * 2


def square(value):
    return value * value


def apply_one(value, transform):
    return transform(value)


print(apply_one(4, double))
print(apply_one(4, square))
print(callable(double))
print(callable(double(4)))
```

Expected output:

```text
8
16
True
False
```

`double` is the function object; `double(4)` is the returned integer. Passing `double` makes the function available to the receiving code. Inside `apply_one`, the parameter `transform` is bound to that callable; `transform(value)` creates a new function call. The outer function returns its result.

| Call | `value` | `transform` | Inner result |
|---|---:|---|---:|
| `apply_one(4, double)` | 4 | `double` | 8 |
| `apply_one(4, square)` | 4 | `square` | 16 |

The same `apply_one` implementation can support different behavior. In a real interface, document the expected argument and return types, whether the callback may have effects, what exceptions may propagate, and whether the callback is called once, repeatedly, or not at all. `callable` detects whether an object appears callable, not its signature, result type, safety or purity. A callable can still fail when invoked.

### 4.2 Return a function with fixed configuration

**Example 5 — A function factory.** A factory is a function that creates and returns another object; here it returns a function. The example assumes bounded integer arguments and configuration, and no external mutation of the returned function's implementation.

```python
def make_offset(offset):
    def add_offset(value):
        return value + offset
    return add_offset


add_three = make_offset(3)
add_ten = make_offset(10)
print(add_three(5))
print(add_ten(5))
print(add_three(5))
```

Expected output:

```text
8
15
8
```

```text
make_offset(3)  ──> add_offset function with captured offset = 3
make_offset(10) ──> add_offset function with captured offset = 10

add_three(5) ──> 5 + 3  ──> 8
add_ten(5)   ──> 5 + 10 ──> 15
```

Each call creates its own nested function with access to the enclosing binding. Although the outer call has returned, the captured binding remains available to that function. Integer configuration is immutable, and the example has no mechanism that rebinds it. For a fixed returned function, the result depends on the explicit argument and fixed configuration. At the factory boundary, the configuration was supplied explicitly.

A closure captures bindings, not an automatic deep copy of every value. If the captured object is mutable or the binding is later reassigned through `nonlocal`, behavior may change. This is why closures are not automatically pure.

### 4.3 Higher-order behavior can introduce effects

**Example 6 — Inspect an intentionally stateful callback.** This is a counterexample, not a recommended design.

```python
def apply_one(value, transform):
    return transform(value)


def make_counter():
    count = 0

    def add_count(value):
        nonlocal count
        count += 1
        return value + count

    return add_count


counter = make_counter()
print(apply_one(10, counter))
print(apply_one(10, counter))
```

Expected output:

```text
11
12
```

The outer `apply_one` contains no assignment to external data, yet invokes code that changes retained state. With the same argument values and same callback object, different results appear on successive calls. It is not an unconditional pure function for arbitrary callbacks. It behaves purely when the callback and its dependencies satisfy an appropriate purity contract.

Another common example is a callback that returns the same value but logs it. The return is repeatable, but the call still has an effect. Python's function syntax, `lambda`, `map`, type annotations and `callable()` do not enforce purity or establish security isolation.

Never invoke arbitrary callbacks from untrusted users or generated code merely because a callable passed a type check. This lesson uses only small, reviewed, local functions; no dynamic execution, plugins or network services.

## 5. Composable transformations and controlled state

A transformation becomes reusable when it has a stable responsibility and a predictable contract. For this lesson, we will connect two string normalizers. File 15 will expand composition into interface design, multi-step pipelines and integration behavior; do not build a general-purpose framework here.

Consider a synthetic operations label `"- API-DOWN -"`. A local business rule specifies two operations:

1. Replace each hyphen with one space.
2. Remove surrounding whitespace and lowercase the result.

```text
"- API-DOWN -"   -> replace hyphens -> "  API DOWN  "
                 -> trim and lower  -> "api down"
```

Python strings are immutable; neither step edits the original string object. The operations return string values. The order matters: trimming first leaves the hyphens in place, then replacing them can introduce new surrounding spaces. The correct order follows the stated requirement, not a universal convention.

For this illustrative policy, internal whitespace is preserved, blank input is permitted, and Unicode `str.lower()` and `str.strip()` behavior is used. This is not a universal text normalization algorithm: it does not remove all punctuation, perform Unicode canonical normalization, collapse internal spaces, or preserve case-sensitive identifiers. Do not apply it to passwords, API keys, actual account IDs or identifiers whose equality rules are not specified.

## 6. Guided practical lab — a non-mutating label transformation library

**Difficulty:** Beginner to intermediate. **Goal:** Implement two normalizers, connect them using a higher-order function, and apply the result to a list without changing the input. Practise reasoning about callbacks, data ownership, correctness and verification. This is a small instructional library, not an installed package or production data cleaning service.

### 6.1 Environment and safety

Use an existing Python 3.12 environment (or the approved compatible interpreter). No installation, network, credentials or real customer records are needed. Create a new disposable directory in a location you control. Do not overwrite existing curriculum files. In that directory, create `label_rules.py` and `test_label_rules.py` as temporary lab work, not new entries in the curriculum tree.

Use `python --version` (or `python3 --version` on systems where that is the interpreter command; on Windows you may use `py -3.12 --version` if installed). Record the actual version. Use the same interpreter for all subsequent commands. A virtual environment is optional for this standard-library-only lab. Keep the source and tests in the same scratch directory and run from that directory.

### 6.2 Problem statement and requirements

A downstream application needs normalized labels, but another component still needs the original labels. Design a calculation that can be reused with other trusted transformations without duplicating its list traversal.

| ID | Requirement |
|---|---|
| R1 | Convert each ASCII hyphen (`-`) to one ordinary space; leave other characters alone. |
| R2 | Strip surrounding whitespace and lowercase text using ordinary Python string operations. |
| R3 | Apply R1 before R2. Preserve order and duplicates in the batch. |
| R4 | Return a distinct list, including for an empty input; never mutate the source list. |
| R5 | Accept an exact built-in list of exact built-in strings, at most 100 items, each at most 200 Unicode code points. Reject invalid input before invoking the callback. |
| R6 | Accept a trusted callable that takes one string and returns one exact built-in string of at most 200 code points. Reject a non-callable, wrong output type or excessive output length. |
| R7 | On a successful batch, invoke the callback exactly once per item in order. On callback failure, propagate the exception; do not return a partial result. |
| R8 | The supplied normalizers and batch result computation must not print, write files, read changing external state or alter the caller's input. |

Limits are authored lab constraints, not general Python restrictions. Exact built-in types deliberately exclude subclasses and arbitrary iterators to avoid introducing custom behavior, consumption effects or unbounded input. The string length is a count of Unicode code points, not bytes or visible grapheme clusters. A normalizer's lowercasing can expand the string length; validate the output as well as the input.

**Purity assumption:** R4 and R8 apply to the batch function used with trusted pure callbacks that obey the contract. The function does not sandbox callbacks and cannot prevent an arbitrary callback from modifying external state, including a list captured elsewhere. It must not be advertised as safe for arbitrary code. No concurrent mutations are allowed. Callback failures do not roll back effects of an untrusted callback.

**Input/output/error specification:**

| Interface | Valid input | Successful output | Defined rejection |
|---|---|---|---|
| `replace_hyphens(text)` | Exact `str`, at most 200 code points | String with every `-` replaced by space | `TypeError` for wrong type; `ValueError` for excessive length |
| `trim_and_lower(text)` | Same | Trimmed lowercase string (may expand in length) | Same input errors; the standalone result is not length-limited |
| `compose_two(first, second)` | Two trusted callables with compatible interfaces | Function applying `second(first(value))` | `TypeError` if either is not callable; inner exceptions propagate |
| `transform_labels(labels, transform)` | List and callback per R5/R6 | Distinct list of valid result strings | `TypeError` for type/non-callable errors; `ValueError` for length limits; callback exceptions propagate |

The standalone second normalizer intentionally does not impose a result length cap: the batch adapter owns its output constraint. This means a standalone result may be longer than its input and is not automatically a valid batch result. Composition checks callability, not signature compatibility; the trusted callbacks and caller own that contract. A valid callable with the wrong argument signature may raise `TypeError` at invocation.

### 6.3 Predict examples and decompose the problem

Write your expected outputs on paper first. Compare with this worked table only after prediction.

| Input list | Expected result | Reason |
|---|---|---|
| `["- API-DOWN -", " OK "]` | `["api down", "ok"]` | Replace then trim and lower |
| `["A--B", "A--B"]` | `["a  b", "a  b"]` | Preserve internal spaces and duplicates |
| `["", " - "]` | `["", ""]` | Blank outputs are valid |
| `[]` | `[]` (new object) | No items to transform |
| `["ok", 7]` | `TypeError` | Reject entire invalid list before callbacks |
| One string of length 201 | `ValueError` | Input exceeds boundary |

Break the problem into five responsibilities: validate one text value, replace separators, normalize surrounding whitespace and case, connect two callables, and traverse the validated list into private output storage.

**Pseudocode**

```text
COMPOSE_TWO(first, second)
    reject if either is not callable
    return function(value):
        intermediate = first(value)
        return second(intermediate)

TRANSFORM_LABELS(labels, transform)
    reject invalid list type, list length, or non-callable transform
    for each label in labels:
        validate label type and length
    create empty private result list
    for each label in labels:
        transformed = transform(label)
        validate transformed type and length
        append transformed to result
    return result
```

**Flow of data**

```text
Original labels (read only by convention)
           |
           v
Validate entire batch and callable ---> reject invalid input
           |
           v
For each label (in order):
    replace_hyphens -> trim_and_lower -> validate result
           |                                   |
           |                              failure: raise
           v
Append to new private list
           |
           v
Return complete new list
```

If validation fails during the result-building pass, the private list is not returned. Do not confuse this with a transaction: an effectful callback could already have done outside work. Avoiding such callbacks is part of the contract.

### 6.4 Guided implementation — `label_rules.py`

The following complete reference is for guided study. Type it yourself and predict the behavior before running. Do not modify unrelated existing projects.

```python
MAX_LABELS = 100
MAX_CHARS = 200


def validate_text(text):
    """Check the type and length of a label; return None on success."""
    if type(text) is not str:
        raise TypeError("label must be a built-in string")
    if len(text) > MAX_CHARS:
        raise ValueError("label exceeds the code-point limit")


def replace_hyphens(text):
    """Replace every ASCII hyphen with one space."""
    validate_text(text)
    return text.replace("-", " ")


def trim_and_lower(text):
    """Trim surrounding whitespace and lowercase; result may grow."""
    validate_text(text)
    return text.strip().lower()


def compose_two(first, second):
    """Connect trusted, compatible callables in the supplied order."""
    if not callable(first) or not callable(second):
        raise TypeError("both transformations must be callable")

    def combined(value):
        intermediate = first(value)
        return second(intermediate)

    return combined


def transform_labels(labels, transform):
    """Return new labels using a trusted, contract-compliant callback."""
    if type(labels) is not list:
        raise TypeError("labels must be a built-in list")
    if len(labels) > MAX_LABELS:
        raise ValueError("too many labels")
    if not callable(transform):
        raise TypeError("transform must be callable")

    for label in labels:
        validate_text(label)

    result = []
    for label in labels:
        transformed = transform(label)
        validate_text(transformed)
        result.append(transformed)
    return result


def main():
    raw = ["- API-DOWN -", " OK ", "A--B"]
    normalize = compose_two(replace_hyphens, trim_and_lower)
    result = transform_labels(raw, normalize)
    print("Input:", raw)
    print("Output:", result)
    print("New list:", result is not raw)


if __name__ == "__main__":
    main()
```

Run `python label_rules.py`. Expected standard output:

```text
Input: ['- API-DOWN -', ' OK ', 'A--B']
Output: ['api down', 'ok', 'a  b']
New list: True
```

The uppercase module constants are fixed policy by convention for this lesson, not language-enforced constants. Changing either binding while the program runs would change behavior; do not do so. In a system with changeable policy, make that configuration explicit at the function or factory boundary, rather than relying on mutable global settings. For this lab the fixed module policy is part of the documented semantics.

`validate_text` checks inputs and batch outputs, and returns `None` when validation succeeds. A wrong type or length produces a defined exception. `replace_hyphens` and `trim_and_lower` return strings. `compose_two` returns a new closure and does not call either transformation until the returned function is invoked. `transform_labels` performs a preflight pass before any callback is invoked; the second pass executes the callback and validates its result before appending it. The I/O is confined to `main`, guarded so importing the module does not execute the example.

**Trace one run:**

| Index | Original | After first | After second | Private result after append |
|---:|---|---|---|---|
| 0 | `"- API-DOWN -"` | `"  API DOWN  "` | `"api down"` | `["api down"]` |
| 1 | `" OK "` | `" OK "` | `"ok"` | `["api down", "ok"]` |
| 2 | `"A--B"` | `"A  B"` | `"a  b"` | `["api down", "ok", "a  b"]` |

For a successful run with a stable list and a terminating, contract-compliant callback, after `k` items the private result contains exactly the first `k` transformed strings, each within the length limit; the original list has not changed. The two finite traversals terminate under those assumptions. An arbitrary callback might not terminate; the lab is not an execution timeout or sandbox.

### 6.5 Verify with tests — `test_label_rules.py`

Predict the expected result of each test before execution. `unittest` is a guided testing tool here; File 16 teaches a broader verification method. `assertEqual` checks equality, `assertIsNot` checks distinct identity, and `assertRaises` requires the specified exception (or a subclass). These are test methods, not replacements for input validation. Do not remove tests to make them pass.

```python
import io
import unittest
from contextlib import redirect_stdout

from label_rules import (
    compose_two,
    replace_hyphens,
    transform_labels,
    trim_and_lower,
)


class LabelRulesTests(unittest.TestCase):
    def setUp(self):
        self.normalize = compose_two(replace_hyphens, trim_and_lower)

    def test_normalizers(self):
        self.assertEqual(replace_hyphens("A--B"), "A  B")
        self.assertEqual(trim_and_lower("  API  "), "api")
        self.assertEqual(trim_and_lower("İ"), "i\u0307")

    def test_composition_order(self):
        reverse = compose_two(trim_and_lower, replace_hyphens)
        self.assertEqual(self.normalize("- API -"), "api")
        self.assertEqual(reverse("- API -"), "  api  ")

    def test_batch_preserves_input_and_returns_new_list(self):
        original = ["- API-DOWN -", " OK ", "A--B", "A--B"]
        snapshot = original.copy()
        result = transform_labels(original, self.normalize)
        self.assertEqual(result, ["api down", "ok", "a  b", "a  b"])
        self.assertIsNot(result, original)
        self.assertEqual(original, snapshot)
        result.append("extra")
        self.assertEqual(original, snapshot)

    def test_boundaries(self):
        empty = []
        empty_result = transform_labels(empty, self.normalize)
        self.assertEqual(empty_result, [])
        self.assertIsNot(empty_result, empty)
        self.assertEqual(transform_labels(["", " - "], self.normalize), ["", ""])
        self.assertEqual(
            transform_labels(["A" * 200] * 100, self.normalize),
            ["a" * 200] * 100,
        )

    def test_invalid_inputs_before_callback(self):
        calls = []

        def spy(text):
            calls.append(text)
            return text

        with self.assertRaises(TypeError):
            transform_labels(("ok",), spy)
        with self.assertRaises(TypeError):
            transform_labels(["ok", 7], spy)
        with self.assertRaises(ValueError):
            transform_labels(["ok", "x" * 201], spy)
        with self.assertRaises(ValueError):
            transform_labels(["ok"] * 101, spy)
        with self.assertRaises(TypeError):
            transform_labels(["ok"], 7)
        with self.assertRaises(TypeError):
            compose_two(7, trim_and_lower)
        self.assertEqual(calls, [])

    def test_callback_invocation_order(self):
        calls = []

        def spy(text):
            calls.append(text)
            return text.lower()

        self.assertEqual(transform_labels(["B", "A", "B"], spy), ["b", "a", "b"])
        self.assertEqual(calls, ["B", "A", "B"])
        self.assertEqual(transform_labels([], spy), [])
        self.assertEqual(calls, ["B", "A", "B"])

    def test_callback_result_validation_and_failure(self):
        original = ["OK"]
        with self.assertRaises(TypeError):
            transform_labels(original, lambda text: 7)
        with self.assertRaises(ValueError):
            transform_labels(original, lambda text: "x" * 201)
        with self.assertRaises(ValueError):
            transform_labels(["İ" * 101], self.normalize)

        def fail(text):
            raise RuntimeError("synthetic callback failure")

        with self.assertRaisesRegex(RuntimeError, "synthetic callback failure"):
            transform_labels(original, fail)
        self.assertEqual(original, ["OK"])

    def test_repeatability_without_output(self):
        original = ["- API -", "OK"]
        capture = io.StringIO()
        with redirect_stdout(capture):
            first = transform_labels(original, self.normalize)
            second = transform_labels(original, self.normalize)
        self.assertEqual(first, ["api", "ok"])
        self.assertEqual(second, first)
        self.assertIsNot(second, first)
        self.assertEqual(original, ["- API -", "OK"])
        self.assertEqual(capture.getvalue(), "")


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_label_rules`. Expected summary (timing varies):

```text
Ran 8 tests
OK
```

The deliberate spy callbacks write to a private test list to observe invocation order. They are not pure callbacks and must not be used as the normalizers in production. The tests verify the particular behaviors specified; no finite test suite establishes the purity of all possible functions. Stream capture checks standard output for the selected normalizers, not every possible I/O channel. For the Unicode case, capital dotted I (`İ`, one code point) lowercases to `i` plus a combining dot (two code points). A 101-code-point input of this character therefore produces 202 code points and is rejected by the batch output limit.

### 6.6 Debugging and deliberate failure drill

If a test fails, read the failing test name and expected/actual values. Check these questions in order:

1. Did the call execute the intended callback, or did you pass its return value instead?
2. Are `first` and `second` called in the documented order?
3. Is the result list new, or did you assign `result = labels` and mutate a shared list?
4. Did validation check the whole input before the first callback? Was the output also checked?
5. Did a callback raise an exception or return something outside its contract?
6. Is an unexpected print, global assignment or captured mutable value responsible?

To verify test effectiveness, use a temporary copy of the scratch implementation. First reverse the two calls inside `combined`; run the unchanged tests and observe the expected failure of the composition-order check. Restore the original implementation. Next replace `result = []` with `result = labels.copy()`; the batch tests should detect duplicated contents, because the loop appends transformed items after the copied originals. Restore again and require the original tests to pass. Do not modify the assertions or use the deliberately defective implementation outside the scratch exercise. Record observed results, not only predictions.

## 7. Copying cost, complexity and design trade-offs

Creating a new list is useful but not free. A shallow copy of an ordinary list creates a new outer container containing references to the same elements. For a typical array-backed list implementation such as CPython, copying `n` references requires work proportional to `n` and additional reference storage proportional to `n`. This is a model of implementation cost, not a Python language-level timing guarantee. The referenced strings or integers need not be duplicated. New values generated by transformations may require their own memory.

**Example 7 — Observe object sharing, not a timing benchmark.**

```python
rows = [["a"], ["b"], ["c"]]
copy_of_rows = rows.copy()
shared_slots = 0
for index in range(len(rows)):
    if rows[index] is copy_of_rows[index]:
        shared_slots += 1
print(len(rows), len(copy_of_rows), shared_slots)
print(rows is copy_of_rows)
```

Expected output:

```text
3 3 3
False
```

The number `3` in `shared_slots` is a count of corresponding shared element references, not a byte measurement. At `n = 0`, a new list object still has overhead even though there are no element references. At `n = 100`, a shallow copy contains 100 element-reference positions; at `n = 10,000`, it contains 10,000. Exact memory bytes depend on interpreter, architecture and allocation strategy. Do not equate `sys.getsizeof` of an outer list with total memory of its referenced graph.

| Strategy for flat list of `n` bounded values | Work in typical CPython usage | Extra storage (beyond input) |
|---|---|---|
| Modify each list element in place | O(n) | O(1) auxiliary slots, excluding values created |
| Shallow-copy the list, then modify each copied slot | O(n) | O(n) reference slots |
| Build new list directly from transformed items | O(n) if each transformation is O(1) | O(n) output slots; O(1) auxiliary slots excluding output and callback work |
| Repeatedly grow a list using `result = result + [item]` | O(n²) reference-copy work | O(n) peak slots, excluding input and created values |

O(n) means growth proportional to item count under the assumptions, not an exact number of instructions. Repeated list concatenation copies prefixes of size 1, 2, ..., n; their sum is n(n+1)/2. For n = 4, the modeled reference placements total 10. A loop that appends to one private list avoids repeatedly rebuilding the whole prefix; typical CPython list append has amortized constant cost (some individual appends require resizing). For the in-place row of the table, the O(1) statement refers to traversal bookkeeping, not any new element objects. Deep copies require additional traversal of the reachable graph and must be evaluated according to the actual data shape and copying behavior.

### 7.1 Analyze the guided lab

Let `n` be the number of labels, `L` the sum of input string lengths, and `R` the sum of output lengths. For the specific normalizers, character-processing work is proportional to the text traversed in the common implementation model. The two passes contribute O(n) bookkeeping and the normalizers contribute work proportional to input, intermediate and output text sizes. The separator replacement does not increase length; lowercasing can. A useful model is O(n + L + R) time and O(n + R) output storage (plus transient strings for the current item). String storage in bytes is representation-dependent. With the lab limits, accepted inputs and outputs each contain at most 20,000 code points in total; object overhead and intermediate work are additional. This is a bound on accepted label sizes, not a byte limit or a guarantee about arbitrary callback resources.

For a generic callback, the time is traversal overhead plus the sum of actual callback costs. Do not claim an arbitrary higher-order function is O(n) when its callbacks have unbounded or nonconstant work. Likewise, its peak extra storage includes callback allocations, not only the result list.

### 7.2 When to prefer each approach

- Prefer explicit non-mutating transformations when callers share data, need original values, compare results, or use the function in multiple contexts.
- Prefer private mutable buffers for building large output collections efficiently while maintaining an effect-free interface.
- Consider documented in-place operations when the caller grants exclusive ownership and copying cost matters. Test failure behavior; an exception halfway through can leave partial changes.
- Prefer simple named functions and ordinary loops when they communicate intent better than a chain of callbacks. Do not create a generic composition framework without a real reuse need.
- For large datasets, copying every intermediate result may be impractical. Measure representative workloads before changing the design. Streaming and iterator pipelines are later topics; they are not necessary to implement this lesson.

## 8. Independent practice — solve before requesting assistance

For each exercise, write a contract, predict normal and boundary examples, sketch pseudocode and trace at least one case before coding. Keep the data synthetic and bounded. Use local scratch scripts and tests; do not alter the guided reference or any approved curriculum files. No full independent solutions are supplied.

### Exercise A — Preserve a numeric input (beginner)

**Objective:** Refactor mutation into a pure value transformation without unnecessarily copying nested data. Prerequisites: lists, loops, integer comparison, validation, File 13.

**Problem:** Implement `clamped_nonnegative(values)` that replaces negative readings with zero in a new list, preserving the original input, ordering and duplicates. Accept an exact list containing at most 100 exact integers (exclude `bool`), each between -10,000 and 10,000 inclusive. Reject wrong types with `TypeError` and out-of-range size or values with `ValueError`. The input must remain unchanged on both successful and failing calls. Do not print from the core.

| Input | Expected output or rejection |
|---|---|
| `[-3, 0, 4, -3]` | `[0, 0, 4, 0]` |
| `[]` | Distinct empty list |
| `[-10000, 10000]` | `[0, 10000]` |
| `[1, True]` | `TypeError` |
| `[10001]` | `ValueError` |

**Hints:** (1) Determine what caller-owned data must stay unchanged. (2) Separate checking the values from constructing the result. (3) Use a private list and a branch for each validated number. Do not implement by aliasing the input.

**Evidence and acceptance:** Demonstrate original-list equality and distinct result identity for all valid cases, both invalid categories, repeatability, empty input, exact size limit, no core printing, and one independently chosen test. Explain the invariant and estimate time and extra output storage under the bounded-integer contract. Save the implementation, tests, trace and actual execution output in your scratch evidence location.

### Exercise B — Configured pure behavior (intermediate)

**Objective:** Return a reusable function with fixed configuration. Prerequisites: closures, argument binding, validation and Exercise A.

**Problem:** Implement `make_prefixer(prefix)` returning a function that prepends a fixed prefix to a string. The factory accepts an exact built-in string of at most 20 code points; the returned function accepts an exact built-in string of at most 100 code points. Wrong types raise `TypeError`, excessive lengths raise `ValueError`. Empty prefix or input is valid. The result may be up to 120 code points. No logging, file operations or mutable global configuration.

| Operation | Expected outcome |
|---|---|
| Factory with `"ops:"`, then call with `"ready"` | `"ops:ready"` |
| Separate factory with `"ml:"`, call with `"ready"` | `"ml:ready"` |
| Factory with `""`, call with `"ready"` | `"ready"` |
| Factory with `"ops:"`, call with `""` | `"ops:"` |
| Factory with integer `5` | `TypeError` |
| Valid returned function called with 101-code-point input | `ValueError` |

**Hints:** Identify the information known when constructing the function versus calling it. Use an immutable captured string. Validate factory arguments at creation and call arguments at invocation. Explain why two returned functions can coexist with different configuration.

**Evidence and acceptance:** Draw the two closures and their captured values. Interleave calls to both and show repeatability, boundary behavior, invalid factory and call inputs, and no output effects. Explain the character-work and result-storage cost in terms of prefix and input lengths. Do not assume that every factory captures only immutable state.

### Exercise C — Change the normalization policy (intermediate)

**Objective:** Reuse higher-order behavior and demonstrate why composition order follows requirements. Prerequisites: guided lab and earlier practice.

**Problem:** Independently design a new pair of trusted pure text normalizers. The policy is to convert underscores to spaces first and then strip surrounding whitespace and uppercase the result. Preserve internal spaces and duplicates. Use the same list and string constraints and failure conventions as the guided batch adapter, including a 200-code-point output cap. Reuse `compose_two` and `transform_labels` in your own scratch copy rather than editing their verified behavior or duplicating the traversal. Implement and test both standalone transformations with the same input validation as the guided pair.

| Input | Expected batch result |
|---|---|
| `["_ new_item _", "ready"]` | `["NEW ITEM", "READY"]` |
| `["a__b", "a__b"]` | `["A  B", "A  B"]` |
| `["___", ""]` | `["", ""]` |
| `[]` | New empty list |
| `["valid", None]` | `TypeError` before callback invocation |
| `["ß" * 101]` | `ValueError` after uppercase expansion |

**Hints:** (1) Identify which step introduces whitespace and which step removes it. (2) Choose one responsibility for each normalizer. (3) Add an order-sensitive test with an underscore at each end. (4) Validate results at the batch boundary; do not truncate silently.

**Evidence and acceptance:** Before implementation, predict the result of reversing the two operations for one new input. Record observed results and any mismatch. Verify input preservation, length boundaries, Unicode expansion, and successful reuse of the existing traversal. Include a negative test that detects incorrect ordering, and explain why a callback that changes a captured list is outside your purity contract. Explain the cost model for the changed policy. No complete implementation is supplied.

### Exercise D — Diagnose a hidden mutable reference (intermediate)

This flawed snippet is an independent code-reading and debugging exercise. Predict the output before execution; the reference answer is not provided.

```python
def make_labeler(settings):
    def label(text):
        return settings[0] + text
    return label


configuration = ["A:"]
label = make_labeler(configuration)
print(label("ready"))
configuration[0] = "B:"
print(label("ready"))
```

**Task:** Explain whether the returned function has stable behavior, identify the alias that permits a change, and redesign the factory to preserve the prefix configured at creation. For this exercise the settings input must be an exact one-element list containing an exact string of at most 20 code points; the returned callable has the same text contract as Exercise B. Reject wrong types using `TypeError`, wrong list length or excessive string lengths using `ValueError`. The original settings list must not be mutated. Your tests must modify the original configuration after the factory call and demonstrate that the returned callable retains its specified behavior.

**Hints:** Draw the captured reference before considering a copy. Decide whether you need an entire copied list or just an immutable string value. A test that never changes the original configuration cannot detect this defect.

**Evidence and acceptance:** Provide the original trace, root cause, corrected code, independently written tests, original-list preservation, type and length checks, and an explanation of why the redesigned closure is stable within its contract. Document whether and why copying the entire list would be unnecessary for this specific shape.

## 9. Common mistakes and engineering review

| Mistake | Why it fails | Better approach |
|---|---|---|
| `result = labels` followed by changes | Both names refer to the same list | Allocate a private result or explicitly copy |
| Assume `tuple([some_list])` freezes nested data | The tuple still refers to mutable objects | Use an explicitly immutable representation or appropriate ownership contract |
| Assume `copy()` recursively copies all contents | Nested references remain shared | Inspect data shape; copy only what must be isolated |
| Pass `normalize(value)` when a callable is expected | Passes the result, not behavior | Pass `normalize` and let the receiver invoke it |
| Assume every closure captures a snapshot | Closures can share mutable state or observe rebinding | Capture stable immutable configuration where needed |
| Assume `callable()` proves signature or safety | It establishes neither | Document and verify trusted callable behavior |
| Assume a result is pure because it is deterministic | Printing or mutation can still occur | Check both repeatability and observable effects |
| Claim a tuple or function annotation guarantees purity | Python does not enforce that property | Use ownership, code review and tests |
| Ignore callback order | Noncommuting operations produce different results | Add an order-sensitive test |
| Copy the entire collection at every loop iteration | Repeated allocation and copying can dominate work | Build a private result once |
| Mutate input to avoid allocation without measuring | May silently break the caller | Review requirements and measure before optimizing |

A design review should begin with the concrete requirement. Is another component entitled to the original data? Can a callback read time or change state? Is configuration stable? Is a new list part of the contract? Could a direct function be more readable than an abstraction? These are engineering questions, not rules requiring functional style everywhere.

## 10. Real-world engineering applications

These are illustrative architecture mappings, not claims that the lab implements enterprise systems.

| Domain | Controlled transformation | Effectful boundary |
|---|---|---|
| Software engineering | Calculate business rules from explicit inputs | Store or display decisions |
| Data engineering | Normalize records with versioned rules | Read sources, publish datasets and track failures |
| Backend engineering | Validate and transform request values | Network handling, authorization and persistence |
| DevOps/SRE | Calculate alert classifications from recorded metrics | Fetch telemetry and send alerts |
| Machine learning | Apply a fixed feature preprocessing rule to input values | Fit statistics, load datasets, train models and persist artifacts |
| MLOps | Compute a deterministic metric from fixed predictions and labels | Run evaluation jobs, record results, promote models |
| Generative AI | Prepare a prompt using fixed templates and explicit data | Invoke a model API, meter usage and log approved metadata |
| Agentic AI | Evaluate a deterministic local policy or validate tool arguments | Execute authorized tool actions and record state transitions |
| AI infrastructure | Calculate an estimated token cost from explicit usage and rates | Retrieve provider usage, reconcile actual billing, enforce limits |

An ML preprocessing transform is not necessarily pure merely because it is named `transform`. Check mutable fitted state, random augmentation, device behavior and other dependencies; this lesson addresses simple deterministic local values only. A model API or agent action remains effectful even if wrapped in a higher-order function. Do not claim that using immutable structures automatically guarantees concurrency safety, reproducibility or authorization.

**Module project connection:** `../Projects/01-reusable-business-rule-function-library.md` will develop a cohesive reusable rule library. Apply this lesson's principles to the calculation components: documented input ownership, stable configuration, predictable transformations, trusted callbacks only where they reduce duplication. Full project interfaces, persistence and acceptance checks are not designed in this lesson.

## 11. Independent verification, evidence and safe AI use

Before using AI assistance on a practice task, write your own problem decomposition, expected cases and at least one failure test. Implement a manual version and trace it. If you later ask an assistant to review the code, inspect every change against the contract. Never send private labels or real user data; do not execute generated code or commands you cannot explain. This lab requires no dependencies or external services.

Review AI-generated code for hidden mutation, incorrect callback order, false claims about deep copies, invalid type/length checks, unnecessary abstraction, and tests that merely repeat the implementation. Keep the independent expected results fixed. Do not allow an assistant to remove assertions, weaken invalid-input tests, replace actual calls with mocks that bypass the behavior, or claim execution that you did not observe.

Record the following for the guided lab and independent tasks:

| Evidence item | What to record |
|---|---|
| Environment | Actual Python version, OS, interpreter command, no third-party dependencies |
| Contract | Accepted types, bounds, mutation policy, callback trust assumption and failure behavior |
| Prediction | Expected results and traces written before execution |
| Implementation | Your scratch source and explanation of ownership and control flow |
| Test evidence | Command, actual output and exit status; independent boundary/negative cases |
| Failure drill | Defect injected only in scratch copy, failing test observed, original restored and passing |
| Resource reasoning | Input size variables, assumptions, complexity and copying implications |
| AI attribution | What you implemented independently, what AI suggested, what you verified or rejected |
| Limitations | Untested environments, excluded data, and behavior not proved by the tests |

On completion, retain your learning evidence in an authorized location and remove only the temporary files you created if they are no longer needed. Avoid broad recursive deletion commands. No cloud costs or external data are needed.

## 12. Knowledge assessment and mastery checkpoint

Answer these without consulting the examples first. Then check your explanations against actual Python behavior.

1. Why can a function accept a mutable list and still be pure within its contract?
2. Explain why an immutable tuple may not represent deeply immutable data.
3. Draw the reference diagram for `alias = data` and `copy = data.copy()` when `data` contains two lists.
4. What is the difference between passing a function and passing its returned value?
5. What does a higher-order function do that an ordinary numeric calculation need not do?
6. Why does a closure with a mutable captured object risk unpredictable behavior?
7. Does `callable(obj)` establish a compatible argument signature? Explain.
8. Why do the guided normalizers produce a different result when their order is reversed on an order-sensitive input?
9. Explain the two-pass input-validation strategy. What does it guarantee, and what can it not guarantee for an effectful callback?
10. Why is a new result list not necessarily an immutable result? What can its caller do?
11. Derive the reference-copy work of repeated list concatenation for n = 5 and explain how that differs from appending to a private list.
12. Give an example where documented in-place mutation is a reasonable engineering choice, and state its failure risk.

### Mastery gate (lesson-local, not a module completion claim)

- [ ] Explain purity, immutability, higher-order functions and composition as distinct concepts in your own words.
- [ ] Correctly trace local rebinding, shallow nested aliasing and a mutable closure without using the interpreter first.
- [ ] Reproduce the guided lab, preserve the input and explain why the order of the two normalizers matters.
- [ ] Run the eight guided tests and record actual results; demonstrate at least one failing deliberate mutation, restore the correct implementation and rerun.
- [ ] Complete Exercises A–D independently and satisfy their contracts, including normal, empty, boundary and invalid-input cases.
- [ ] Independently change one transformation policy, predict the outcome and verify it with your own test.
- [ ] Explain the copying cost and callback assumptions for your solution, without claiming unmeasured memory or performance results.
- [ ] Defend one design choice and correct a small defect without AI assistance.

If you cannot trace aliases, revisit Module 02 copying and object semantics. If you cannot explain captured configuration, revisit File 11 and File 12. If you confuse deterministic return values with purity, revisit File 13. If your tests pass despite a known defect, revise the test oracle before continuing. Do not mistake reading or copying examples for mastery.

**Next lesson:** [15-function-composition-and-small-testable-interfaces.md](15-function-composition-and-small-testable-interfaces.md) — expand from two small transformations to cohesive, documented interfaces and testable pipelines after satisfying the relevant prerequisite and curriculum review requirements.
