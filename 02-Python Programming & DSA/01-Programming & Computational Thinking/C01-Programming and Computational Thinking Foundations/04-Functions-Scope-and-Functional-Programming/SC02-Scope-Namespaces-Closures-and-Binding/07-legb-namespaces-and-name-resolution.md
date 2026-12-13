# LEGB, Namespaces, and Name Resolution

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC02-Scope-Namespaces-Closures-and-Binding |
| Position | Module 07/26 · Category 274/309 · Subcategory 02/04 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Imagine a developer writing a batch summary for a machine learning evaluation pipeline. The developer creates a variable named `len` to store the number of accepted records. Later, the same function attempts `len(records)`. Instead of calculating a length, Python tries to call the integer stored in `len`. The code fails even though Python's built-in length function still exists. In another function, a developer reads a threshold before assigning a replacement threshold inside an optional branch. The global threshold exists, yet the function raises `UnboundLocalError`. Both defects concern **which binding Python selects**, not whether the number or function exists somewhere in memory.

File 06 established local state, module state and object lifetime. This lesson builds a more precise model of how an ordinary Python function resolves an unqualified name. You will learn to predict a lookup without running the program, then use small, controlled observations to validate the prediction. You will apply those skills to repair a synthetic score-review function without introducing hidden state.

After this lesson you should be able to:

- Distinguish identifiers, objects, name bindings, namespaces, lexical scopes and execution frames.
- Explain the LEGB mnemonic: local, enclosing, global and built-in scopes.
- Predict the selected binding in nested functions and distinguish the definition environment from the caller's local variables.
- Explain why name classification precedes execution and why an unbound local does not fall back to a global value.
- Distinguish a missing name, an unbound local, a non-callable object and a missing dictionary key or attribute.
- Diagnose and remove accidental shadowing of built-in functions and imported names.
- Inspect selected bindings with `locals()`, `globals()` and `builtins` without editing interpreter namespaces.
- Refactor a function to use explicit parameters and clear local names; verify valid, empty, boundary, invalid and repeated-call behavior.
- Recognize situations where the simple LEGB picture is insufficient, without attempting advanced scope mechanisms prematurely.

### 1.1 Prerequisites and study method

Review Module 02 names, types, mutability and dictionaries; Module 03 branching, loops and execution traces; Module 04 Files 01–06, particularly argument binding (File 03), explicit call contracts (File 05) and global-state risks (File 06). Recall the difference between a process and its memory from Computer Fundamentals. You do not need to know processor instructions or garbage-collector internals to learn name resolution.

Before running anything, answer three questions: Does `x = y` copy an object? Does a function's parameter rebind the caller's variable? Does an object necessarily disappear when a local name goes out of scope? If uncertain, revisit Files 03 and 06. Then ask a new question: if two scopes each contain `x`, which object does the expression `x` refer to?

Study order: predict → draw scopes → execute → compare → repair → test → independent variation → explain. Run each numbered demonstration in a fresh script unless otherwise specified. Never copy intentional defects into your own production code. Closure factories and captured state are reserved for File 11; `nonlocal` rebinding and late binding for File 12.

## 2. Names, namespaces and lexical scope

An identifier is a syntactically valid name in source code. A name becomes bound when an operation associates it with an object. A namespace is an organized collection of bindings. A scope is the region in which a particular binding can be referred to using an unqualified name. A frame is an execution context for a running block. These concepts are related, but not interchangeable: a namespace describes bindings, a scope describes their visibility, and a frame describes execution.

A dictionary makes a useful analogy for a namespace, because it relates keys to objects. However, the interpreter is not required to implement every function's local bindings as an ordinary, continuously updated Python dictionary. Optimized function locals may be represented differently. Likewise, a scope diagram is not a diagram of physical RAM or of the machine stack.

**D01 — Same spelling, separate bindings.**

```python
status = "module"


def report(status):
    return status


print(report("request-A"))
print(report("request-B"))
print(status)
```

Expected output:

```text
request-A
request-B
module
```

The parameter `status` is bound for each call. Its spelling matches the module name, but the bindings are independent. The function reads its local parameter. The last line runs outside the function and reads the module binding. The module-level string was never rebound by either call.

```text
Module namespace              report invocation A
status ──► "module"           status ──► "request-A"
report ──► function           
                              report invocation B
                              status ──► "request-B"
```

The objects are illustrated by their values, not their addresses. Python's object identity is a separate property. Two names may point to the same object; here the important fact is that each name binding belongs to a different execution context.

### 2.1 Lexical scope

Lexical scope is based on the structure of the program text: a function defined inside another function can refer to appropriate bindings in the containing function. This does not mean an arbitrary caller's local variables become visible to the called function. If a library function could silently pick up a variable from whichever function called it, reasoning about its behavior would be much harder. Python instead establishes a function's defining module and lexically enclosing function scopes.

## 3. LEGB: the ordinary function lookup model

For an ordinary unqualified name reference in a function, the mnemonic LEGB helps organize the relevant scopes.

| Letter | Scope | Example |
|---|---|---|
| L | Local to the current function | Parameters and variables bound by that function |
| E | Lexically enclosing function scope(s) | A variable in an outer function containing the current function definition |
| G | Global to the function's defining module | Module-level imports, constants and functions |
| B | Built-in scope | `len`, `sum`, `print`, `ValueError` and other built-in names |

The closest applicable binding takes precedence. But this mnemonic must not be interpreted as a literal runtime search of four dictionaries whenever a name is read. Python first determines which names are local, explicitly global, or refer to enclosing bindings. If a name is classified as local and is read before receiving a value, lookup fails there. It does not continue to an outer scope.

**D02 — One example of each scope.**

```python
module_label = "G"


def outer():
    enclosing_label = "E"

    def inner(local_label):
        print(local_label)
        print(enclosing_label)
        print(module_label)
        print(len([1, 2, 3]))

    inner("L")


outer()
```

Expected output:

```text
L
E
G
3
```

| Expression inside `inner` | Selected scope | Value |
|---|---|---|
| `local_label` | L | `"L"` |
| `enclosing_label` | E | `"E"` |
| `module_label` | G | `"G"` |
| `len` | B | Built-in function; its call returns 3 |

Notice that `inner` is called before `outer` returns. There is no need yet to understand retained enclosing state or function factories. We use a nested function solely to show E.

Conceptual decision diagram for an ordinary read (not a language implementation algorithm):

```text
                        Read an unqualified name
                                   |
                     Determine lexical classification
                    /              |                \
              Local name     Enclosing binding      Global lookup
                  |                  |                    |
              Bound now?         Bound now?         Defining module
              /       \          /       \          has the name?
            yes        no      yes        no         /        \
             |          |       |          |       yes         no
           value   Unbound-   value      Name-      |           |
                   LocalError            Error    value     Built-ins
                                                            /      \
                                                          found   absent
                                                            |        |
                                                          value   NameError
```

The enclosing-unbound case describes a free variable accessed from an inner function before its enclosing binding receives a value. Explicit `global` declarations select the global path; explicit `nonlocal` declarations select an existing enclosing function binding, with detailed rules deferred. Module-level code and other special scopes need their own rules (Section 8).

## 4. Local and enclosing names: shadowing and lexical nesting

**Shadowing** means that an inner binding with the same spelling makes an outer binding unavailable by that unqualified name at the inner read site. Shadowing is not deletion or mutation of the outer object. It can be intentional, such as an independent parameter with a natural name, or accidental, such as naming a count `len`.

**D03 — Follow the nearest binding.**

```python
label = "module"


def outer():
    label = "outer"

    def middle():
        label = "middle"

        def inner():
            return label

        return inner()

    return middle(), label


print(outer())
print(label)
```

Expected output:

```text
('middle', 'outer')
module
```

Draw three enclosing functions plus the module. At the read inside `inner`, the nearest enclosing binding for `label` is the one in `middle`. When `outer` reads its own `label`, the selected binding is local. Neither return changes the module string. If you rename only `middle`'s assignment to `middle_label`, `inner` will refer to the binding in `outer` instead. Predict the changed tuple before trying it.

**D04 — Caller locals do not become enclosing variables.**

```python
region = "module-region"


def read_region():
    return region


def caller():
    region = "caller-region"
    return read_region(), region


print(caller())
```

Expected output:

```text
('module-region', 'caller-region')
```

`read_region` is defined at the module level. Although its execution occurs during `caller`, it is not defined within `caller`. Its name reference therefore uses its defining module. A call-stack diagram would put `caller` underneath `read_region` at runtime, but the call stack is not the lexical scope chain.

This distinction matters when a function is imported from another file. The function does not start resolving its globals in the importing module merely because that module calls it. To configure behavior, use parameters or deliberate, documented configuration rather than attempting to create a caller local with a matching name.

## 5. Global names, built-ins and accidental shadowing

A global binding is associated with a module, not necessarily with the entire application, process, machine or deployment. Different modules can each have their own `threshold`. A built-in name is available to ordinary Python code without an explicit import; it is still a name with lookup rules, not a reserved keyword that can never be rebound. For example, `len` is not a Python keyword.

**D05 — Shadowing `len` and inspecting the selected object.**

```python
import builtins


def broken_count(records):
    len = 10  # Deliberate defect: shadows a built-in name.
    print(type(len).__name__)
    print(callable(len))
    print(len is builtins.len)
    return len(records)


try:
    broken_count(["a", "b"])
except TypeError as error:
    print(type(error).__name__)
print(builtins.len(["a", "b"]))
```

Expected output (intentional failure captured):

```text
int
False
False
TypeError
2
```

Execution trace:

| Step | Action | Selected binding / result |
|---|---|---|
| 1 | Call `broken_count` | Local `records` refers to the list |
| 2 | Assign `len = 10` | Local `len` refers to integer 10 |
| 3 | Inspect `type(len)` and `callable(len)` | The selected object is an integer, not callable |
| 4 | Evaluate `len(records)` | Attempts a call on the integer, raising `TypeError` |
| 5 | Execute handler | Prints the exception class |
| 6 | Call `builtins.len` | Explicit module attribute is the actual built-in |

The error is not caused by a missing `len` name; it occurs because lookup succeeded and selected an object of the wrong kind. The repair is to remove the misleading local binding or rename it consistently, not to catch every `TypeError` and return zero.

**D06 — Rename the local and inspect the corrected binding.**

```python
import builtins


def count_records(records):
    expected_count = 10
    print(len is builtins.len)
    return len(records), expected_count


print(count_records(["a", "b"]))
print(count_records([]))
```

Expected output:

```text
True
(2, 10)
True
(0, 10)
```

`builtins.len` is useful for a narrow diagnostic or a deliberate wrapper whose name conflicts with a built-in. In ordinary application code, descriptive variable names are preferable. Avoid routinely naming variables `list`, `dict`, `str`, `sum`, `min`, `max`, `id`, `type` or `input` when you also need those built-ins. A naming collision with an imported module or function can have the same kind of consequence. Do not modify the `builtins` module to fix an accidental collision: that changes behavior outside the current function.

**D07 — A module-level shadow and recovery in a disposable script.**

```python
import builtins

len = 99  # Deliberate module-level collision in this script only.


def read_count(records):
    return len(records)


try:
    read_count([1])
except TypeError as error:
    print(type(error).__name__)
print(len is builtins.len)
del len
print(read_count([1]))
```

Expected output:

```text
TypeError
False
1
```

The deletion removes the module binding, not the built-in function. The example shows why a function's global lookup can observe subsequent module rebinding. Use this experiment only in a standalone scratch file. In real code, remove the source of the collision and restart the relevant development session if needed. Do not blindly delete names in an active notebook or a service.

## 6. Name classification, binding and scope errors

The key distinction is between the interpreter recognizing a name as local in the function's code and execution actually reaching an operation that binds it. Parameters receive bindings when the call is made. Ordinary assignments, loop targets, imports and definitions can introduce local names; a deletion target also participates in determining the local classification. An assignment in an unexecuted branch still affects classification for that function. Assignment to an object's item or attribute is different from rebinding the object's name.

### 6.1 Reading a local before assignment

**D08 — The global exists, but an unbound local wins.**

```python
threshold = 70


def broken_threshold(use_override):
    if use_override:
        threshold = 80
    return threshold


print(broken_threshold(True))
try:
    broken_threshold(False)
except UnboundLocalError as error:
    print(type(error).__name__)
print(threshold)
```

Expected output:

```text
80
UnboundLocalError
70
```

| Phase | `use_override=True` | `use_override=False` |
|---|---|---|
| Function name classification | `threshold` is local | `threshold` is local |
| Execute branch | Binds local `threshold` to 80 | No local value assigned |
| Execute return | Returns 80 | Raises `UnboundLocalError` |
| Module state | Still 70 | Still 70 |

Python does not first read the global name and then change its mind when an assignment executes. The local classification is established for the block. It is possible for a local to have no current value. Do not confuse absence of a binding at this point with a local bound to `None`: `None` is an actual object and can be returned normally.

### 6.2 Augmented assignment and deletion

**D09 — Read-before-write with `+=`.**

```python
total = 5


def broken_increment():
    total += 1
    return total


def next_total(previous_total):
    return previous_total + 1


try:
    broken_increment()
except UnboundLocalError as error:
    print(type(error).__name__)
print(next_total(total))
print(total)
```

Expected output:

```text
UnboundLocalError
6
5
```

Augmented assignment needs a previous value and then assigns the operation's result to its target. Here `total` is local and unbound when read. The repair explicitly receives the previous value. A declaration of `global total` would make a different state-management choice; it is not the preferred repair when calls should remain independent. See File 06 for deliberate global state and File 03 for augmented operations that can mutate mutable objects.

**D10 — An empty loop, deletion and a missing name.**

```python
def last_item(items):
    for item in items:
        pass
    return item


def removed_value():
    value = 1
    del value
    return value


def missing_value():
    return unknown_demo_name


print(last_item([10, 20]))
for operation, arguments in [
    (last_item, ([],)),
    (removed_value, ()),
    (missing_value, ()),
]:
    try:
        operation(*arguments)
    except NameError as error:
        print(type(error).__name__)
```

Expected output:

```text
20
UnboundLocalError
UnboundLocalError
NameError
```

The first empty-loop example demonstrates that a `for` target is local even when the loop never iterates. In the second failing case `del` unbinds a name that had a value. In the third, no applicable binding for `unknown_demo_name` is found. `UnboundLocalError` is a subclass of `NameError`; a handler for `NameError` can catch both, so use the specific subclass first when distinguishing them. The function-object list in D10 is just a small verification harness; the general use of first-class functions belongs to File 08.

### 6.3 Selecting an appropriate repair

| Defect | Repair | Avoid |
|---|---|---|
| Misspelled or absent name | Correct the spelling or import/define the intended dependency | Creating an unrelated default value |
| Conditional initialization | Establish a valid value on every permitted path or reject the invalid path | Ignoring the missing branch |
| Read before local assignment | Pass state explicitly or initialize before the read | Adding `global` without justifying state ownership |
| Built-in shadowing | Rename conflicting variables and rerun the call | Patching `builtins` or suppressing the exception |
| Empty loop leaves a target unbound | Define empty-input behavior before entering the loop | Returning a stale variable from a different call |

## 7. Inspecting namespaces without changing them

Debugging requires evidence of which binding is present and which object it denotes. Start with the source: find the function definition, parameters, assignments, loop targets and imports. Then inspect only the relevant names in a small safe reproduction. A name inspection is not a substitute for a scope trace: a local namespace snapshot may omit a local that has not yet received a value.

**D11 — Read selected entries from local and global namespaces.**

```python
import builtins

threshold = 70


def inspect_threshold(threshold):
    local_value = locals()["threshold"]
    global_value = globals()["threshold"]
    print(local_value, global_value)
    print(len is builtins.len)
    print("threshold" in locals())


inspect_threshold(90)
print(locals() is globals())
```

Expected output:

```text
90 70
True
True
True
```

At module level, `locals()` and `globals()` refer to the same namespace. Within the function, the parameter is local and can be inspected separately from the module binding. `globals()` exposes the defining module's namespace, not the calling function's locals. `dir()` with no argument lists names available in the current local namespace; `dir(obj)` offers attribute discovery and is not an exhaustive security or correctness inspection. `vars()` with no argument has the behavior of `locals()`; `vars(obj)` concerns an object's namespace when available.

**Version caution:** On Python 3.12, treat the mapping obtained from function-level `locals()` as read-only for debugging; updating it is not a reliable way to alter actual local bindings. Python 3.13 specifies fresh snapshots for optimized scopes such as ordinary functions, and editing a snapshot does not rebind those local names. Module-level mappings are different. In both versions, a mapping may hold references to mutable objects, so mutating an object retrieved from it is not harmless just because the mapping is a snapshot. Never depend on identity, ordering or a complete dump of local snapshots in this lesson. Do not modify `globals()`, `locals()` or `__builtins__` to repair code.

**D12 — An unbound local is absent from the observed snapshot.**

```python
threshold = 70


def inspect_branch(enabled):
    if enabled:
        threshold = 80
    print("local binding present:", "threshold" in locals())
    print("global binding:", globals()["threshold"])
    return threshold


try:
    inspect_branch(False)
except UnboundLocalError as error:
    print(type(error).__name__)
print(inspect_branch(True))
```

Expected output:

```text
local binding present: False
global binding: 70
UnboundLocalError
local binding present: True
global binding: 70
80
```

Do not infer from `False` that the name has been classified as global. The source includes a local assignment. The snapshot simply lacks a bound object at that execution point. This is why the debugging workflow needs both source inspection and runtime evidence.

## 8. Limits of LEGB and related lookup mechanisms

LEGB is a useful mental model for simple reads in ordinary function bodies. It is not a complete description of every namespace operation in Python. Recognize these boundaries now; deeper implementation details belong to later modules.

| Situation | Why ordinary LEGB is insufficient |
|---|---|
| Explicit `global` / `nonlocal` | Declarations affect which scope the name refers to. Full enclosing rebinding belongs to File 12. |
| Module-level execution | There is no ordinary function-local versus enclosing chain; module locals and globals coincide. |
| Class bodies and methods | Class namespace rules differ from ordinary function scopes; methods do not generally inherit class attributes as unqualified enclosing names. OOP is deferred. |
| Comprehensions and generators | Iteration variables have special visibility rules; implementation details and introspection can vary across Python versions. File 05 of the next module develops comprehensions. |
| Annotation scopes and type declarations | Special scopes exist in modern Python, with version-specific rules; advanced typing owns the details. |
| `eval` and `exec` | Dynamic execution has special namespace rules; never use untrusted text as executable code. |
| `object.attribute` | Resolves `object`, then uses attribute access rules for `attribute`, not LEGB for the latter identifier. |
| `mapping[key]` | Resolves `mapping` and evaluates `key`, then uses subscription; a missing dictionary entry raises `KeyError`. |

**D13 — Name lookup versus dictionary key lookup.**

```python
config = {"threshold": 70}
threshold = 90

print(threshold)
print(config["threshold"])
try:
    print(config["missing"])
except KeyError as error:
    print(type(error).__name__)
try:
    print(missing_config_name)
except NameError as error:
    print(type(error).__name__)
```

Expected output:

```text
90
70
KeyError
NameError
```

The string literal `"threshold"` is a dictionary key, not an unqualified name. `config[threshold]` would instead evaluate the variable `threshold` first and use its value, 90, as a key. This distinction is common when processing configuration records, JSON objects and model metadata. Scope is also not a security boundary; avoiding a global name is not an authorization mechanism. Do not attempt to sandbox untrusted code by restricting its namespace.

## 9. Guided exercise — Repair a score-review summary

**Associated lesson:** LEGB, namespaces and name resolution. **Difficulty:** foundational to intermediate. **Prerequisites:** Files 01–06, conditional logic, list traversal, integer comparisons, simple exception handling (provided scaffolding here; comprehensive exception handling belongs to its later module). **Goal:** repair two distinct lookup defects, produce an explicit interface, and verify independent calls.

### 9.1 Problem and failure reproduction

A synthetic evaluation service reviews integer scores from 0 to 100. An item is accepted when its score is greater than or equal to a supplied threshold. A reviewer needs the total, accepted and rejected counts, including empty batches. These are simulated scores, not measurements from a real model or actual credit/risk decisions.

Two earlier prototypes fail for different reasons. Predict each result and identify the binding before executing D14.

**D14 — Reproduce both independent defects.**

```python
threshold = 70


def broken_shadow(scores):
    len = 0
    return len(scores)


def broken_branch(scores, use_override):
    if use_override:
        threshold = 80
    accepted = 0
    for score in scores:
        if score >= threshold:
            accepted += 1
    return accepted


try:
    broken_shadow([60, 80])
except TypeError as error:
    print(type(error).__name__)
try:
    broken_branch([60, 80], False)
except UnboundLocalError as error:
    print(type(error).__name__)
print(broken_branch([60, 80], True))
print(broken_branch([], False))
print(threshold)
```

Expected output:

```text
TypeError
UnboundLocalError
1
0
70
```

Why does the last empty-batch call return 0 even though `threshold` is unbound? The loop never executes the expression that reads it. A missing execution failure on one test does not prove the defect is absent. Test a path that actually reaches the suspicious read. The original module threshold remains 70 because both prototypes bind local names rather than rebinding the module variable.

| Defect | Classification | Evidence | Repair |
|---|---|---|---|
| `len = 0` | Local | Integer is selected at call | Remove collision; call actual `len` |
| Conditional threshold assignment | Local on both paths | No bound threshold when false and input nonempty | Receive explicit, validated threshold |

### 9.2 Functional requirements and contract

Implement `summarize_scores(scores, *, threshold=70)`.

| Item | Contract |
|---|---|
| `scores` | Exact built-in list of at most 1,000 elements |
| Each score | Exact built-in integer, inclusive range 0–100; booleans rejected |
| `threshold` | Keyword-only exact integer, 0–100 inclusive; default 70 |
| Output | New dictionary with keys `total`, `accepted`, `rejected`, each an integer count |
| Empty batch | All counts zero, but threshold must still be valid |
| Equality | A score exactly equal to threshold is accepted |
| Input ownership | Do not mutate the list; no persistent accumulator or hidden threshold |
| Failure | `TypeError` for wrong type; `ValueError` for out-of-range threshold/score or oversized batch |
| Validation precedence | Container type, length, threshold type, threshold range, then each score in order |
| Side effects | No file, network, credential access or logging inside the function |

Exact types and small bounds are instructional constraints, not universal API rules. They keep the exercise predictable and avoid accidental Boolean acceptance (`bool` is a subclass of `int`). Real libraries may accept additional sequence types, numeric scalars or configurable ranges, but such an expansion requires an explicitly revised contract. Do not reinterpret invalid input as an empty list or invalid threshold as the default.

Write these expected results before implementation:

| Scores | Threshold | Expected `(total, accepted, rejected)` |
|---|---:|---|
| `[69, 70, 100]` | omitted | `(3, 2, 1)` |
| `[69, 70, 100]` | 100 | `(3, 1, 2)` |
| `[]` | 0 | `(0, 0, 0)` |
| `[0, 100]` | 0 | `(2, 2, 0)` |
| `[0, 0]` | 1 | `(2, 0, 2)` |
| `[True]` | 70 | `TypeError` |
| `[101]` | 70 | `ValueError` |
| `[]` | -1 | `ValueError` |

### 9.3 Decomposition, pseudocode and correctness

First separate input validation from the calculation conceptually. Validate the container, its length and the threshold. Then traverse the scores, validating each before comparing it. Increment a local count only when a score meets the threshold. After all scores have passed validation, derive the rejected count by subtraction and return a new dictionary. Do not publish an intermediate result. A failure midway through the loop abandons the local accumulator; no caller data was modified.

```text
FUNCTION summarize_scores(scores, keyword threshold = 70)
    REQUIRE exact list AND length <= 1000
    REQUIRE exact integer threshold AND 0 <= threshold <= 100
    accepted_count = 0
    FOR score IN scores
        REQUIRE exact integer score AND 0 <= score <= 100
        IF score >= threshold
            accepted_count = accepted_count + 1
        END IF
    END FOR
    total_count = length(scores)
    RETURN new record(total_count, accepted_count,
                      total_count - accepted_count)
END FUNCTION
```

The `REQUIRE` statements are pseudocode, not Python syntax; use explicit errors in the implementation. The validation order in the pseudocode is the order written, with types checked before range comparisons.

```text
Start → validate container → validate size → validate threshold
          | failure at any validation → raise documented error
                                      ↓
                                accepted = 0
                                      ↓
                           more scores to process?
                           yes                 no
                            ↓                   ↓
                     validate next score     compute totals
                        | invalid → raise      ↓
                            ↓                return fresh dict
                    score >= threshold?
                       yes      no
                        ↓        |
                    increment    |
                        └────────┴──→ next iteration
```

Loop invariant: after processing `k` valid scores, `accepted_count` equals the number of qualifying scores among those first `k` entries. It starts at zero for `k = 0`. A valid qualifying score increases the count by exactly one; a valid nonqualifying score leaves it unchanged. At completion `k = n`, the invariant gives the desired accepted count. The rejected count is `n - accepted_count`, so both counts are nonnegative and their sum is `n`. A rejected input terminates the computation instead of returning a result for a partially valid batch.

### 9.4 Implementation and trace

**D15 — Save as `score_review.py` in a temporary learning directory.**

```python
def summarize_scores(scores, *, threshold=70):
    """Return total, accepted and rejected counts for bounded scores.

    Scores and threshold are exact integers from 0 through 100.
    Scores must be a list of at most 1,000 items, left unchanged.
    Raise TypeError for wrong types and ValueError for invalid bounds.
    """
    if type(scores) is not list:
        raise TypeError("scores must be a list")
    if len(scores) > 1000:
        raise ValueError("too many scores")
    if type(threshold) is not int:
        raise TypeError("threshold must be an integer")
    if not 0 <= threshold <= 100:
        raise ValueError("threshold out of range")

    accepted_count = 0
    for score in scores:
        if type(score) is not int:
            raise TypeError("score must be an integer")
        if not 0 <= score <= 100:
            raise ValueError("score out of range")
        if score >= threshold:
            accepted_count += 1

    total_count = len(scores)
    return {
        "total": total_count,
        "accepted": accepted_count,
        "rejected": total_count - accepted_count,
    }


if __name__ == "__main__":
    print(summarize_scores([69, 70, 100]))
    print(summarize_scores([69, 70, 100], threshold=100))
    print(summarize_scores([], threshold=0))
```

Expected output:

```text
{'total': 3, 'accepted': 2, 'rejected': 1}
{'total': 3, 'accepted': 1, 'rejected': 2}
{'total': 0, 'accepted': 0, 'rejected': 0}
```

The main guard ensures these print demonstrations run when the file is executed directly, not when the verification script imports its function. The guard is supplied as scaffolding; module and package architecture receive deeper treatment later. All variables used for computation are local to the current call, and the function uses ordinary built-ins in its unchanged defining module.

| Iteration | `score` | `threshold` | `accepted_count` after comparison |
|---:|---:|---:|---:|
| Before loop | — | 70 | 0 |
| 1 | 69 | 70 | 0 |
| 2 | 70 | 70 | 1 |
| 3 | 100 | 70 | 2 |

`threshold` is a local parameter bound at call time even if omitted by the caller, because its default supplies an object. `accepted_count` is initialized unconditionally after the admission checks. Neither name refers to a mutable module accumulator. `len` resolves to the built-in in this module; `total_count` has a distinct, descriptive name. No environment lookup is required for the business threshold.

### 9.5 Verification: keep expectations independent of implementation

Save the next script as `check_score_review.py` beside `score_review.py`. It imports the function rather than reproducing the implementation. The expected dictionaries below are calculated from the contract, not from the function under test. The check helper uses explicit exceptions so checks also run when Python is launched with `-O`. Do not rewrite expected counts to accommodate defects. The small testing harness is scaffolding; dedicated testing and assertions are covered in later lessons.

**D16 — Verify normal, boundary, invalid, replay and isolation behavior.**

```python
from score_review import summarize_scores


def check(condition, label):
    if not condition:
        raise AssertionError(label)


valid_cases = [
    ([69, 70, 100], 70, (3, 2, 1)),
    ([69, 70, 100], 100, (3, 1, 2)),
    ([], 0, (0, 0, 0)),
    ([0, 100], 0, (2, 2, 0)),
    ([0, 0], 1, (2, 0, 2)),
    ([100] * 1000, 100, (1000, 1000, 0)),
    ([70], 70, (1, 1, 0)),
    ([0], 100, (1, 0, 1)),
]
for scores, limit, expected in valid_cases:
    before = scores.copy()
    result = summarize_scores(scores, threshold=limit)
    check(result == dict(zip(("total", "accepted", "rejected"), expected)),
          "wrong counts")
    check(scores == before, "input changed")
    check(result["accepted"] + result["rejected"] == result["total"],
          "partition invariant")

invalid_cases = [
    ((70,), 70, TypeError),
    (None, 70, TypeError),
    ([0] * 1001, 70, ValueError),
    ([], True, TypeError),
    ([], 70.0, TypeError),
    ([], -1, ValueError),
    ([], 101, ValueError),
    ([True], 70, TypeError),
    ([70.0], 70, TypeError),
    (["70"], 70, TypeError),
    ([-1], 70, ValueError),
    ([101], 70, ValueError),
]
for scores, limit, error_type in invalid_cases:
    try:
        summarize_scores(scores, threshold=limit)
    except (TypeError, ValueError) as error:
        check(type(error) is error_type, "wrong rejection class")
    else:
        raise AssertionError("invalid input accepted")

scores = [70, 101]
try:
    summarize_scores(scores)
except ValueError:
    check(scores == [70, 101], "input changed after late failure")
else:
    raise AssertionError("late failure not detected")

batch = [60, 70, 80]
first = summarize_scores(batch)
second = summarize_scores(batch, threshold=80)
third = summarize_scores(batch)
check(first == {"total": 3, "accepted": 2, "rejected": 1}, "default")
check(second == {"total": 3, "accepted": 1, "rejected": 2}, "override")
check(first == third and first is not third, "independent replay")
check(batch == [60, 70, 80], "batch changed")
first["accepted"] = 999
check(third["accepted"] == 2, "shared returned dictionary")
check(summarize_scores(batch)["accepted"] == 2, "persistent state")
print("Score-review checks passed")
```

Expected output:

```text
Score-review checks passed
```

An unexpected error type must cause failure; there is no generic success handler. The intentional mutation of `first` tests ownership of the returned dictionary, not the input list. Each successful call returns a new dictionary containing integers. Test empty and invalid thresholds together because an implementation that validates threshold only inside the loop would miss the empty case. Tests that only check a printed line are insufficient; this script also verifies the returned structure, partition invariant and input preservation.

### 9.6 Practice workflow and acceptance evidence

1. Before executing D14, record the class of error, the scope and the first failing expression for each prototype. Explain why the empty case hides one defect.
2. Reproduce and inspect the two defects using the smallest inputs. Rename the colliding variable and replace conditional initialization with an explicit parameter.
3. Write your own algorithm trace and implement the corrected contract before comparing with D15. Run the demonstration and the verification script from Section 9.5.
4. Add tests for failure precedence: a wrong container plus wrong threshold, an oversized list plus wrong threshold, and an invalid threshold plus invalid element. Decide the expected failure from the contract first. Also test the exact maximum size and one item above it.
5. Independently change one requirement: use a strict comparison (`score > threshold`) instead of inclusive comparison. Create a differently named variant and predeclare cases where the two policies disagree. Do not change the existing guided implementation or its tests.

Acceptance evidence: your scope trace, original expected-output table, own implementation, command output, interpreter version, failure reproduction, added tests, independent variant and explanation of any discrepancies. The guided checks must pass, and your independent variant must match its revised contract. Explain how the repair avoids shadowing and hidden state without relying on a namespace edit. Do not mark yourself complete merely because the supplied reference works.

## 10. Independent programming exercises

Attempt these without AI-generated solutions first. Each exercise is linked to Sections 2–9. Use synthetic data, standard Python, a local disposable directory and the same predict-before-execute method. The supplied examples are acceptance cases, not full test suites. Write your own additional cases and keep a separate record of predictions, results and code changes.

### Exercise A — Repair a shadowed total function (foundational)

**Problem:** A batch counter stores `sum = 0`, then calls `sum(values)`. Repair the name collision and return the sum without mutating input. Accept an exact list of up to 100 nonnegative exact integers, each at most 100; reject a wrong container or element type with `TypeError`, negative/oversized values or excess items with `ValueError`. Examples: `[2, 3] → 5`, `[] → 0`, `[0] → 0`, `[True] → TypeError`, `[101] → ValueError`.

**Design:** Inspect the object selected by the identifier `sum` inside the faulty function, record the error class, choose a descriptive name, then validate and compute. Hints: (1) ask if `sum` is callable; (2) look for a local assignment; (3) rename consistently and preserve the built-in. Deliver the broken reproduction, before/after scope trace, repaired function, acceptance table and an independent case. Pass only if all contract cases and input-preservation checks succeed. Complexity: linear traversal, constant additional working state for bounded integers.

### Exercise B — Conditional selection without an unbound local (foundational)

**Problem:** `choose_limit(use_override, *, default_limit=10, override_limit=20)` must return the chosen nonnegative exact integer (0–100 inclusive). Require an exact Boolean flag, validate both limits even when not selected, reject wrong types with `TypeError` and out-of-range values with `ValueError`. No globals. Examples: `False → 10`, `True → 20`, `False` with default 0 → 0, `True` with override 0 → 0, flag `1 → TypeError`, unused override -1 → `ValueError`.

**Design:** Reproduce a function that only assigns `limit` in its true branch and returns it unconditionally. Trace both branches. Hint 1: a branch does not create an ordinary function scope. Hint 2: all accepted paths need a bound result. Hint 3: initialize from the validated default or return on each branch. Submit a two-path flowchart, repaired implementation, invalid unused-limit test, and an independent changed default. Pass only if no valid call raises `UnboundLocalError` and zero is not silently replaced. Complexity: constant work for bounded values.

### Exercise C — Map lexical versus caller scope (intermediate reasoning)

**Problem:** In one scratch script, bind `unit = "module"`; create a module-level reader of `unit`; define an outer function that binds `unit = "outer"` and defines an inner reader; call both readers from the outer function. Return the two results in order. Required result: `("module", "outer")`. Then rename the outer binding so the inner reader instead sees the module value, yielding `("module", "module")`. Add a local parameter named `unit` in a separate function and show that its own read selects the parameter, including an empty string passed explicitly.

**Design:** Draw lexical containment separately from call order. Hints: locate where each `def` is written; classify reads; do not add `global` merely to force a result. No arbitrary input or invalid value domain is needed; the independent negative case is an intentionally missing name, caught as `NameError`, with no enclosing binding introduced. Submit source, scope maps, expected and observed tuples and explanation. Pass only if you can explain why the caller local does not change the module-level reader. Do not return nested functions yet; that belongs to File 11.

### Exercise D — Independent business-rule refactor (intermediate)

**Problem:** Create `count_long_labels(labels, *, minimum_length=3)` returning a fresh dictionary with `total`, `qualifying` and `other`. Require an exact list of at most 100 exact strings, each at most 100 characters, and exact integer minimum length 0–100. Reject wrong types with `TypeError`, excess lengths/counts or invalid bounds with `ValueError`. Count Python string length (code points), not bytes or grapheme clusters. Empty strings are valid. The list must remain unchanged. Avoid `len` shadowing and hidden globals.

Acceptance examples: `["", "ab", "abc"]` with default gives `(3, 1, 2)`; `[]` gives `(0, 0, 0)`; `['']` with minimum 0 gives `(1, 1, 0)`; `[3]` raises `TypeError`; `[]` with minimum 101 raises `ValueError`. Add a Unicode example, repeated calls with distinct thresholds, and an invalid late element. Hints: define the contract first; trace one item below/equal/above the limit; use a descriptive local count; derive the remaining count. Deliver your code, pseudocode, tests and a new threshold policy as an independent variant. Pass only if your returned dictionaries are independent, inputs unchanged and counts reconcile. Complexity: linear in the number of labels for built-in strings under this bounded contract; do not claim an arbitrary object's length operation is constant-time.

## 11. Systematic debugging and common mistakes

When a scope-related defect appears, do not begin by adding declarations or moving random lines. Start with the observed failure and build a minimal reproduction. Then work through the following protocol.

| Step | Question | Evidence |
|---|---|---|
| 1 | What is the exact failing expression and exception type? | Traceback line and minimal input |
| 2 | Which block contains the expression? | Definition location, not merely caller |
| 3 | What binds or declares that name in this block? | Parameters, assignments, imports, loop targets, deletion, declarations |
| 4 | Did the necessary binding execute before the read? | Branch trace and selected namespace observation |
| 5 | Does the selected object satisfy the required operation? | Relevant type, identity or callability check |
| 6 | What is the minimal contract-preserving repair? | Rename, initialize, explicit parameter, or correct dependency |
| 7 | Could the change alter an outer binding or other call? | Repeated calls and input-preservation checks |
| 8 | Would your tests fail if the defect returned? | Negative and counterexample tests |

Typical mistakes: assuming LEGB always falls through an unbound local; assuming `global` means application-wide; confusing a caller local with an enclosing binding; catching `TypeError` broadly around an entire calculation; using `threshold or 70` (which would replace a valid zero); modifying locals snapshots; and printing entire namespaces to diagnose one name. Preserve the original failure evidence. Fix the root cause and rerun both the reproducer and the normal tests.

A traceback identifies the runtime site of failure. It does not necessarily identify the earlier assignment responsible for that failure. If a function is long, search for every binding operation involving the name, including branches that do not run for the current input. A small manually traced example is usually more useful than repeated trial-and-error execution.

## 12. Engineering trade-offs, complexity and industry applications

The goal is not to eliminate every global name. Modules naturally contain functions, imports and constants. What makes a dependency risky is hidden, changeable state that alters behavior without a corresponding call contract. Choose a name and an interface that communicate ownership.

| Approach | Appropriate use | Trade-off |
|---|---|---|
| Local variable | Temporary computation and per-call state | Not directly available outside the function; return required data |
| Explicit parameter | Caller-configurable threshold or processing policy | Slightly longer signature; better visibility and testability |
| Module constant | Stable, deliberately shared domain convention | Changes need careful review; uppercase name is a convention, not enforcement |
| Explicit `builtins.name` | Deliberate wrapper or debugging a collision | Extra qualification; not a substitute for readable naming |
| Enclosing function binding | Small nested implementation helpers | Adds lexical dependency; retained state is covered in File 11 |
| Mutable module state | Deliberately managed shared resource or cache | Requires ownership, synchronization, lifecycle and testing beyond this lesson |

The guided function processes each list item once. For `n` admitted scores it uses O(n) time and O(1) auxiliary state with bounded integers and a fixed-size output dictionary. The input list is not counted as newly allocated working storage. A rejected item can stop processing early; the worst case is a late rejection. Python integers can have size-dependent arithmetic costs in general, but the exercise's bounds keep counts and comparisons small. The verification harness may copy lists and retain test cases; its extra storage is not the function's auxiliary complexity. These are analytical bounds for this algorithm, not measured latency or a guarantee about interpreter lookup performance.

LEGB describes visibility, not CPU cache behavior. CPython may use optimized local slots and caches rather than searching ordinary mappings; no performance rule such as 'globals are always slow' follows from this lesson. Correct dependencies and clear contracts take priority over speculative micro-optimization. Detailed bytecode, profiling, concurrency and memory analysis belong to later modules.

Representative applications (conceptual, not deployed systems):

- **Data engineering:** avoid a local `list` or `sum` collision while implementing batch-quality summaries; pass validation limits explicitly to isolate datasets.
- **ML engineering:** a model-evaluation helper should receive its decision threshold rather than depend on whichever global threshold happened to be set during experimentation. Real evaluation requires additional metric and dataset contracts.
- **Backend engineering:** per-request status and counters should not accidentally select stale module state. Explicit inputs make repeated calls easier to verify; concurrency safety requires further work.
- **AI agent engineering:** tool wrappers need predictable names and configuration. Avoid arbitrary dynamic execution of untrusted tool output; use validated structured inputs. Name resolution alone does not enforce isolation or permissions.
- **Software engineering:** imported module names, constants and built-ins should be distinguishable in reviews. Rename with tests and check public interfaces before changing existing parameter names.

## 13. Safe execution, evidence and AI-assisted verification

Use an ordinary unprivileged Python interpreter and a fresh scratch directory containing only your lesson files. No packages, network access, cloud compute, credentials or real customer data are required. Do not dump entire `globals()` or `locals()` mappings in shared logs: they can contain tokens, configuration, personal records or references to sensitive objects. Inspect only known synthetic keys. Never mutate built-ins or evaluate untrusted strings to reproduce a scope issue.

Record your exact Python version using `python --version` (or your environment's selected `python3` launcher). Check that the interpreter used for the lesson is the one used for the verification script. From the scratch directory, run these commands with the chosen launcher:

```text
python score_review.py
python check_score_review.py
python -O check_score_review.py
```

On systems where the command is `python3`, substitute that name consistently. The final invocation checks that the explicit verification helper is still active under optimization; it does not imply the function is faster or prove every possible behavior. Capture the actual output, errors and exit status from your environment. Do not install unrelated libraries to make the examples work.

Evidence template:

| Evidence | Your record |
|---|---|
| Interpreter / OS | Fill in actual versions |
| Prediction | Expected binding, value or exception before execution |
| Observed output | Copy the relevant sanitized output |
| Reproduction | Minimal synthetic input and exact command |
| Root cause | Lexical classification and binding at failure |
| Repair | Change and reason |
| Regression | Cases and independently determined expected results |
| Remaining gap | Unresolved discrepancies or untested paths |

If you use an AI coding assistant, first write the scope map and expected results without assistance. Treat suggested edits as unverified. Verify that the assistant has not removed a failing test, weakened validation, added a `global` dependency, replaced valid zero with a default, changed the public signature or hidden exceptions behind broad handlers. An AI statement that tests passed is not evidence unless you can inspect the actual execution and test code. Keep your independent expected results unchanged and rerun the same suite. Test that a deliberately faulty local copy fails a meaningful check, without editing the original lesson or approved project files. Do not share private namespace dumps or secrets with an assistant. Complete at least one new variant without AI and explain it line by line.

## 14. Integration with the reusable business-rule function library

The Module 04 project is `Projects/01-reusable-business-rule-function-library.md`. It will combine documented function contracts, explicit dependencies, independent tests and composition after the required lessons. This lesson contributes a narrow foundation: every name used by a rule should have a predictable binding and every variable that influences its decision should be an intentional dependency.

For the future project, apply the following checks to each rule: identify parameters and local variables, identify module dependencies, ensure conditional paths initialize required values, avoid accidental built-in shadowing, preserve caller-owned inputs, verify boundary values and test calls in a different order. A configurable threshold is a parameter rather than a hidden global by default. The guided score-review exercise may serve as a practice artifact, but it does not implement or certify the module project. The same design principles will help when reviewing stage-level validation libraries, log processing tools and rule-based engines; do not change their existing interfaces without checking their own approved contracts.

## 15. Knowledge check and mastery verification

Answer the following without running Python first. Then use a minimal script to verify the trace questions. Compare the explanation, not only the final output.

1. Define namespace, binding and scope. Which of them describes the visibility of a name?
2. What does LEGB stand for? Why is it not a literal search algorithm in every Python situation?
3. A function assigns `limit` only in an `if` block and reads it after that block. Why can it fail even if a global `limit` exists?
4. If a local `len` is an integer, which error is expected from `len([1])`, and why is it not `NameError`?
5. If an inner function reads `label`, which of two lexically enclosing functions wins when both bind that name?
6. Why does calling a module-level function from another function not give it access to the caller's local variables?
7. Explain the difference between `globals()["threshold"]`, `threshold`, and `config["threshold"]`.
8. Why does reading a local snapshot fail to prove whether an absent binding has been classified as local?
9. How can a function with a conditional unbound threshold appear to work for an empty list?
10. Why should `locals()` be used as read-only diagnostic information here? Distinguish rebinding a snapshot entry from mutating an object referenced by it.
11. Explain why `UnboundLocalError` can be caught by a `NameError` handler. Which one would you catch first to distinguish them?
12. Give one limitation of ordinary LEGB involving classes, annotations, attributes or dynamic execution.

### Self-check guidance (consult after attempting)

1. A namespace holds bindings; a binding connects a name to an object; scope concerns visibility. 2. Local, enclosing, global, built-in; lexical classification, unbound names and special blocks impose additional rules. 3. The assignment classifies the name as local, even if the branch never executes. 4. `TypeError`, because the selected integer is not callable. 5. The nearest applicable enclosing binding. 6. Lexical containment is determined by the definition structure, not the runtime caller. 7. Explicit module mapping access, unqualified name resolution, and dictionary subscription respectively. 8. A local can have no value yet. 9. The loop does not execute the read. 10. Editing a function-local snapshot is not a portable rebinding technique; a referenced mutable object can still be shared. 11. It is a subclass; handle the specific subclass first. 12. Methods do not simply use their class namespace as an ordinary enclosing function scope, for example.

Provisional lesson gate (not a replacement for the official module completion gate): explain at least 10 of 12 accurately, with no unresolved misunderstanding of lexical versus caller scope, unbound local fallback, or shadowing. Reproduce both required failures, repair them, and pass the guided verification and at least one independently implemented exercise with additional negative cases. Show a prediction that differs from the original defect's observed result and explain the discrepancy. If a critical concept remains unclear, revisit its section, create a new minimal counterexample and repeat the independent task before advancing. Retain actual evidence rather than marking a checkbox based on reading alone.

## 16. Summary and next learning requirements

Python binds names to objects; it does not make all similarly spelled names the same variable. For ordinary function reads, local classification and lexical containment govern name resolution. The nearest applicable enclosing binding precedes the defining module and built-ins, but a local without a current value raises an error rather than falling back. Accidental shadowing selects an unintended object, so a successful lookup can still be followed by `TypeError`. Inspect names deliberately, use explicit dependencies, and verify both valid and failing paths.

Your next scheduled lesson in the original subcategory order is `11-closures-and-captured-variables.md` (Module 08/26, Category 275/309). It extends the enclosing-scope model to functions that retain access to bindings after an outer invocation returns. Do not infer that you have mastered retained state or late binding from the synchronous nested examples in this file. Complete the current learning evidence before moving on; File 12 will subsequently develop `nonlocal` and late-binding pitfalls. The original filenames and subcategory order are intentionally preserved.
