# Nonlocal and Late-Binding Pitfalls

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC02-Scope-Namespaces-Closures-and-Binding |
| Position | Category 276/309 · Module 09/26 · Subcategory 04/04 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Imagine an AI evaluation program that creates three callbacks, one for each score threshold: 40, 60 and 80. Each callback is supposed to evaluate a score against its own threshold. The callbacks are created successfully, but when invoked later they all use 80. There is no syntax error. Every call returns a valid Boolean result. Nevertheless, two rules have silently become incorrect. A test that merely confirms that the program runs will not find this defect.

Now imagine an evaluation progress counter. Each independent evaluation job needs to remember how many items it has processed. If a function reads an enclosing count but tries to assign a new count without declaring its intended scope, it can raise `UnboundLocalError`. If it instead uses a module-level global, separate jobs may interfere with each other. A closure with an explicitly retained and rebindable variable can solve the sequential, local version of this problem.

These are different problems: **choosing which binding to modify** and **choosing when a value is obtained from a binding**. `nonlocal` addresses the first. Capturing per-operation configuration intentionally addresses the second.

### Prerequisites

Complete Module 03 control-flow and tracing work and the previous Module 04 lessons, especially:

- File 02: default values are evaluated when the function definition executes.
- File 03: mutation differs from rebinding; default arguments can retain object references.
- File 06: scope differs from object lifetime; prefer explicit state when appropriate.
- File 07: ordinary lexical name resolution and `UnboundLocalError`.
- [File 11](11-closures-and-captured-variables.md): nested functions, closure cells, independent factory calls and retained bindings.

Before proceeding, answer without running code: If two functions read the same enclosing list, can an append through one be observed through the other? If an outer function is called twice, do its local scalar bindings automatically become shared? Does `return f` invoke `f`? If these are unclear, revisit Files 03 and 11.

### Learning objectives

By the end, you should be able to:

1. Trace a name classified as local, nonlocal or global and explain the selected binding.
2. Rebind the nearest eligible enclosing function variable using `nonlocal`.
3. Explain why a mutation can work without `nonlocal`, while assignment to the same name can fail.
4. Predict results of loop-created lambdas both before and after the loop finishes.
5. Correct accidental late binding using a default argument or a separate factory call, and explain the difference between the remedies.
6. Design and independently test a small stateful counter with a clear failure policy and isolated state.
7. Identify when explicit state passing or a plain function is easier to maintain than a stateful closure.

Study pattern: predict → draw bindings → execute → compare → explain → change one assumption → verify independently. All runnable blocks are separate scripts unless explicitly paired in the guided exercise. Never paste an entire Markdown file into the interpreter.

## 2. From reading an enclosing variable to rebinding it

A name is a binding to an object, not the object itself. When an inner function reads a name that is defined in an enclosing function, ordinary lexical lookup can access the enclosing binding. But an assignment to a bare name inside the inner function normally makes that name local to the inner function throughout its body, even if the assignment occurs in a branch that never runs.

Recall the two distinct questions:

- Where does the right-hand side obtain its value?
- Which binding does the left-hand side update?

**D01 — Reading works, assignment without a declaration fails.** Predict both results.

```python
def demonstrate():
    count = 4

    def read():
        return count

    def broken_increment():
        count = count + 1
        return count

    print(read())
    try:
        broken_increment()
    except UnboundLocalError:
        print("UnboundLocalError")
    print(read())


demonstrate()
```

Expected output:

```text
4
UnboundLocalError
4
```

Python determines that `count` is local to `broken_increment` because the function assigns to that name. At execution of `count + 1`, no local value exists yet. It does not fall back to the enclosing count. The exception occurs before assignment. The enclosing count remains 4.

A similar issue arises with `count += 1`: augmented assignment to a bare name reads the current value and then assigns the result to the target. It does not mean "automatically change the nearest existing variable". For an integer the result is a new integer binding, rather than mutation of the original integer object.

## 3. The `nonlocal` statement

`nonlocal` declares that a name in a function body refers to an existing binding in an enclosing function scope, rather than a newly created local name. The declaration is a scope directive, not a runtime search for a variable in whichever function called this function. It applies throughout the relevant block; it cannot be used after a conflicting use or assignment in that block.

**D02 — A minimal stateful counter.**

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


counter = make_counter()
print(counter())
print(counter())
print(counter())
```

Expected output:

```text
1
2
3
```

Think of the captured binding as a cell that can refer to different objects over time. This is a conceptual reference model, not a physical memory address diagram.

```text
make_counter() invocation
    count cell ──────────────► integer 0
          ▲
          │ retained by
    increment function ─────► returned to caller as counter

counter() #1: count cell ────► integer 1
counter() #2: count cell ────► integer 2
counter() #3: count cell ────► integer 3
```

| Phase | Previous count | Action | New count | Returned value |
|---|---:|---|---:|---:|
| Factory | — | Bind initial value | 0 | Function object |
| Call 1 | 0 | Add 1 and rebind | 1 | 1 |
| Call 2 | 1 | Add 1 and rebind | 2 | 2 |
| Call 3 | 2 | Add 1 and rebind | 3 | 3 |

The outer invocation has returned, but the inner function retains access to the cell. The same function invoked later sees the most recent value. There is no need for the outer call to remain active on the call stack.

**D03 — The nearest eligible enclosing function wins.**

```python
level = "module"


def outer():
    level = "outer"

    def middle():
        level = "middle"

        def change():
            nonlocal level
            level = "changed"

        change()
        return level

    return middle(), level


print(outer())
print(level)
```

Expected output:

```text
('changed', 'outer')
module
```

The declaration selects the `middle` binding; it does not skip it to change `outer` or the module. If the middle function did not establish a binding for this name, the outer binding could instead be selected. A module-level variable alone cannot satisfy a `nonlocal` declaration.

| Operation | Typical target in an ordinary function |
|---|---|
| `x = value` | Local binding, unless declared otherwise |
| `global x` then `x = value` | Defining module's binding |
| `nonlocal x` then `x = value` | Nearest eligible enclosing function binding |
| `x.append(value)` | Mutates the object obtained by looking up `x`; no bare-name assignment |

Avoid using `nonlocal` merely to suppress a scope error. First decide who should own the state and whether mutation or explicit input/output is the intended design.

## 4. Invalid declarations and failure phases

An eligible enclosing binding must exist in the source structure. A declaration does not create a new variable in the enclosing scope. A declaration may not conflict with a parameter of the same function, a `global` declaration of the same name, or a prior use or assignment within that block.

**D04 — Inspect deliberately invalid source without executing it.** Each string below is fixed instructional source. `compile` checks whether the source can be compiled; do not accept user-supplied source or execute the compiled result.

```python
examples = {
    "no enclosing binding": "def f():\n    nonlocal x\n",
    "module only": "x = 1\ndef f():\n    nonlocal x\n",
    "parameter conflict": (
        "def outer():\n    x = 1\n    def f(x):\n        nonlocal x\n"
    ),
    "prior use": (
        "def outer():\n    x = 1\n    def f():\n        print(x)\n"
        "        nonlocal x\n"
    ),
    "global conflict": (
        "def outer():\n    x = 1\n    def f():\n"
        "        global x\n        nonlocal x\n"
    ),
}
for label, source in examples.items():
    try:
        compile(source, "<fixed example>", "exec")
    except SyntaxError:
        print(label, "SyntaxError")
```

Expected output:

```text
no enclosing binding SyntaxError
module only SyntaxError
parameter conflict SyntaxError
prior use SyntaxError
global conflict SyntaxError
```

There is a second distinction: a binding can be identified lexically but not yet have a value at runtime. For example, an assignment in an outer conditional branch establishes the name's scope, but if the branch is skipped, reading that captured variable can fail. The error in an inner function reading an empty free-variable cell is `NameError`, not necessarily `UnboundLocalError` (which is specifically about an unbound local of the current function).

**D05 — A lexically valid but uninitialized enclosing binding.**

```python
def make_reader(enabled):
    if enabled:
        amount = 10

    def read():
        return amount

    return read


print(make_reader(True)())
try:
    make_reader(False)()
except NameError as error:
    print(type(error).__name__)
```

Expected output:

```text
10
NameError
```

| Symptom | Phase | First diagnostic question |
|---|---|---|
| `SyntaxError` | Source compilation | Is the declaration legal in this block? |
| `UnboundLocalError` | Execution | Did the current function classify the name as local before assigning it? |
| `NameError` for free variable | Execution | Did the enclosing binding actually receive a value? |
| Wrong result, no exception | Execution | Did the function read the intended binding at the intended time? |

Initialize required state on every valid factory path. Do not catch name-resolution errors and return a made-up count; that hides the programming defect.

## 5. Rebinding versus mutation and state ownership

You can mutate a captured list without rebinding its name. That does not make the operation free of side effects. The captured object may also be visible to other functions or the caller.

**D06 — Mutate an object, then replace the binding.**

```python
def make_buffer():
    values = []

    def append_value(value):
        values.append(value)

    def reset():
        nonlocal values
        values = []

    def read():
        return values.copy()

    return append_value, reset, read


append_value, reset, read = make_buffer()
append_value(7)
old = read()
reset()
append_value(9)
print(old)
print(read())
```

Expected output:

```text
[7]
[9]
```

All three sibling functions access the same enclosing `values` binding. `append_value` modifies the list object, `reset` makes the cell refer to a different list, and `read` returns a shallow copy. The saved `old` list remains separate. For nested mutable items, a shallow copy would not provide full isolation; here the example uses integers only.

Augmented assignment is subtle for mutable values: `values += [7]` may modify a list in place, but it is also assignment to the bare name `values` and therefore requires a correct declaration if the intent is to use the enclosing name. In contrast, `values.append(7)` uses a method without assigning to that name. Do not choose either solely because of syntax; choose the behavior that the ownership contract permits.

**D07 — Aliases share state; separate factory calls do not.**

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


first = make_counter()
second = make_counter()
alias = first
print(first(), second(), alias(), first(), second())
```

Expected output:

```text
1 1 2 3 2
```

`alias` and `first` refer to the same function object and its retained cell. `second` comes from another factory invocation with a different local count. Distinct function objects do not always imply distinct state: sibling closures from one factory can intentionally share a cell, and separate factories can capture the same mutable caller object.

## 6. Late binding: when a function reads its configuration

A function body is executed when invoked, not merely when created. A free-variable reference normally obtains the object currently associated with its binding at invocation. This behavior is called late binding in the context of these closure examples. It is useful when the function is intentionally supposed to see changing state, as with a counter. It is a bug when the caller expects a fixed per-callback configuration but the callback instead reads a shared changing binding.

A lambda is a compact expression that creates a function object. For this lesson, `lambda score: score >= threshold` means a function taking one argument and returning the comparison. Detailed lambda design belongs to File 09; here we use lambdas only to expose the binding problem.

**D08 — Required roadmap demonstration: loop-created lambdas.** Predict the output before running.

```python
def make_rules():
    rules = []
    for threshold in (40, 60, 80):
        rules.append(lambda score: score >= threshold)
    return rules


rules = make_rules()
print([rule(65) for rule in rules])
print([rule(80) for rule in rules])
```

Expected output:

```text
[False, False, False]
[True, True, True]
```

The intended first result was `[True, True, False]`. All rules have a shared enclosing `threshold` cell; the last loop iteration bound it to 80. The second result is consistent with both the intended and broken algorithms. Testing only at 80 would therefore miss the defect.

```text
After iteration 1: threshold cell ─► 40; rule_0 reads that cell
After iteration 2: threshold cell ─► 60; rule_1 reads that cell
After iteration 3: threshold cell ─► 80; rule_2 reads that cell
After factory return:
    rule_0 ─┐
    rule_1 ─┼──► same cell ─► 80
    rule_2 ─┘
```

| Loop iteration | Binding at creation | Binding read after loop |
|---|---:|---:|
| 1 | 40 | 80 |
| 2 | 60 | 80 |
| 3 | 80 | 80 |

An ordinary `for` loop does not create a new function scope each iteration. Creating a new function object per iteration is not the same as creating a new enclosing binding per iteration.

**D09 — Immediate invocation can conceal the problem.**

```python
def compare():
    callbacks = []
    immediate = []
    for factor in (2, 3, 4):
        operation = lambda value: value * factor
        callbacks.append(operation)
        immediate.append(operation(5))
    deferred = [operation(5) for operation in callbacks]
    return immediate, deferred


print(compare())
```

Expected output:

```text
([10, 15, 20], [20, 20, 20])
```

The immediate call happens before the loop rebinds `factor`; the delayed call happens afterward. A test inside the creation loop can pass even when the actual deferred work is incorrect. Simulate delayed execution with a list of functions and a second loop rather than starting real threads or network requests.

Module-level loops can produce a similar symptom through global lookup rather than an enclosing closure cell. Comprehensions have their own scope rules, but lambdas created within a single comprehension can still share its iteration binding. The important question is the binding identity and invocation time, not whether the loop is spelled as a comprehension or a `for` statement.

## 7. Corrective pattern A — Default-argument capture

A default expression is evaluated at function creation. A new lambda created during each iteration can therefore store the current threshold as its default parameter value. Inside the function, the parameter is local, and an omitted argument uses that stored object.

**D10 — Compare the required default-capture repair.**

```python
def make_rules():
    rules = []
    for threshold in (40, 60, 80):
        rules.append(lambda score, threshold=threshold: score >= threshold)
    return rules


rules = make_rules()
print([rule(65) for rule in rules])
print([rule(80) for rule in rules])
print(rules[0](65, threshold=90))
```

Expected output:

```text
[True, True, False]
[True, True, True]
False
```

The left `threshold` is a parameter; the right `threshold` is the value obtained from the surrounding environment when the lambda expression is evaluated. At call time, an omitted threshold uses the default stored on that function. For immutable integers this behaves like saving the value for the intended use. The last line illustrates an important API trade-off: a caller can override the default. If the operation must accept only a score and must not expose an override, a factory is generally clearer.

**D11 — A default holds a reference, not an automatic deep copy.**

```python
settings = [40]
read_live_object = lambda snapshot=settings: snapshot[0]
read_immutable_value = lambda snapshot=settings[0]: snapshot
settings[0] = 80
settings = [99]
print(read_live_object())
print(read_immutable_value())
```

Expected output:

```text
80
40
```

The first default holds the original list; mutation to that list is observable even after the module name is rebound to a new list. The second default holds the integer that was read earlier. Capturing a list by default is not an ownership boundary, and a shallow copy may still share nested mutable objects. Choose immutable configuration where practical; otherwise establish explicit copy and ownership policies.

## 8. Corrective pattern B — A separate factory call

A factory invocation creates its own parameter binding. Returning an inner function that uses that parameter provides independent configuration without adding an override parameter to the returned interface.

**D12 — Independent threshold rules.**

```python
def make_rule(threshold):
    def check(score):
        return score >= threshold

    return check


rules = [make_rule(threshold) for threshold in (40, 60, 80)]
print([rule(65) for rule in rules])
print([rule(60) for rule in rules])
try:
    rules[0](65, threshold=90)
except TypeError:
    print("override rejected")
```

Expected output:

```text
[True, True, False]
[True, True, False]
override rejected
```

```text
make_rule(40) → cell A (40) ← rule A
make_rule(60) → cell B (60) ← rule B
make_rule(80) → cell C (80) ← rule C
```

Each rule has a one-argument public contract. Its threshold is still an accessible binding for the function, but not an ordinary override parameter. This is interface design, not security isolation; Python introspection is not an access-control boundary.

| Approach | When useful | Trade-off |
|---|---|---|
| Default capture | Small internal callback with harmless override | Additional parameter; mutable reference may remain shared |
| Factory call | Stable configured behavior, validation at creation | Extra definition and function allocation |
| Plain function with explicit argument | Configuration changes per call; clear dependency | Caller must supply configuration |
| Intentional shared binding | Sibling functions coordinate one local state | Call history and ordering matter |

Do not replace a late-binding bug with `nonlocal` indiscriminately. That directive does not create a new binding per loop iteration. It is intended to select an existing enclosing binding for assignment.

## 9. Guided practical exercise — Isolated bounded progress counters and deferred rules

### 9.1 Overview and functional contract

Difficulty: intermediate foundation. Prerequisites: §§2–8, integer operations, loops, conditional branching, exact type checks and function contracts. Purpose: combine explicit retained-state ownership with independent callback configuration in a small synthetic evaluation workflow. This is not a production monitoring system.

Implement `make_counter(limit, *, start=0)` returning `advance(step=1)` and `read()`; the two functions intentionally share one count. Also implement `make_threshold_rules(thresholds)` returning a list of independent single-score rules. The latter illustrates the late-binding repair; the former illustrates deliberate nonlocal state. Do not mix their state.

| Contract | Input / behavior |
|---|---|
| `limit` | Exact built-in int, 0 through 100 inclusive |
| `start` | Exact built-in int, 0 through limit inclusive |
| `step` | Exact built-in int, 1 through 100 inclusive |
| `advance` | Return the new count; reject a result above limit with `ValueError`; no state change on failure |
| `read` | Return current integer without changing state |
| `thresholds` | Exact built-in list or tuple, at most 20 entries, each an exact built-in int in 0..100 |
| Score | Exact built-in int in 0..100 |
| Rule output | `True` when score is greater than or equal to its own threshold; otherwise `False` |
| Invalid type | `TypeError`, including booleans and subclasses |
| Invalid range or size | `ValueError` |

Validate limit completely before start. Validate step completely before computing and committing a candidate. Validate threshold collection type, length, then items left-to-right before creating any rules. Validate score at every rule invocation. Duplicate thresholds and an empty collection are valid; preserve original order and duplicates. The function reads the caller collection but does not modify it or retain it as a live dependency; captured integers are immutable. This is a sequential contract. Concurrent modifications of the input collection are outside it.

Examples (predict before reading implementation):

| Action | Expected |
|---|---|
| `advance, read = make_counter(3)`; `read()` | 0 |
| `advance()` | 1 |
| `advance(2)` | 3 |
| `advance()` | `ValueError`; `read()` still 3 |
| Counter with limit 0 | `read()` returns 0; any valid step exceeds limit |
| Rules for `[40, 60, 80]`, score 65 | `[True, True, False]` |
| Rules for `[0, 100]`, score 0 | `[True, False]` |
| Rules for `[]` | Fresh empty list |

### 9.2 Decomposition, algorithm and invariants

Separate factory validation from invocation validation. Maintain count only within the factory invocation. Calculate a candidate before committing any update. Build each threshold rule using a helper call with its own parameter binding. For a list of length n, rule j must use the threshold at original index j, not the final loop variable.

```text
MAKE_COUNTER(limit, start):
    validate limit type and range
    validate start type and range
    bind count = start
    ADVANCE(step):
        declare count nonlocal
        validate step type and range
        candidate = count + step
        if candidate > limit: reject without assigning
        assign count = candidate
        return count
    READ(): return count
    return ADVANCE and READ

MAKE_THRESHOLD_RULES(thresholds):
    validate container type and length
    for each threshold: validate type and range
    result = empty list
    for each threshold: append MAKE_ONE_RULE(threshold)
    return result
```

```text
Advance invocation
     |
validate step ── invalid ──► raise; count unchanged
     | valid
compute candidate
     |
 candidate <= limit? ── no ─► raise; count unchanged
     | yes
 rebind count to candidate
     |
 return count
```

Invariants: `0 <= count <= limit`; after k successful advances, count equals start plus the sum of the k accepted steps. Rejecting a call leaves the count unchanged. The count never decreases. For a rule list, after building k rules, its first k entries correspond to the first k original thresholds in order. A rule's result is independent of subsequent calls to sibling rules and subsequent changes to the original list. These properties concern sequential execution on the bounded input domain.

### 9.3 Guided implementation

**D13 — Save as `closure_rules.py` in a temporary practice directory.** This is a local exercise file, not an addition to the curriculum tree. The following complete guided implementation includes a short demonstration only when run directly; importing it does not run the demonstration.

```python
def _bounded_int(value, low, high, name):
    if type(value) is not int:
        raise TypeError(f"{name} must be an integer")
    if not low <= value <= high:
        raise ValueError(f"{name} outside allowed range")


def make_counter(limit, *, start=0):
    """Return (advance, read) for one bounded sequential counter."""
    _bounded_int(limit, 0, 100, "limit")
    _bounded_int(start, 0, limit, "start")
    count = start

    def advance(step=1):
        nonlocal count
        _bounded_int(step, 1, 100, "step")
        candidate = count + step
        if candidate > limit:
            raise ValueError("limit exceeded")
        count = candidate
        return count

    def read():
        return count

    return advance, read


def _make_one_rule(threshold):
    def check(score):
        _bounded_int(score, 0, 100, "score")
        return score >= threshold

    return check


def make_threshold_rules(thresholds):
    """Return independent one-argument rules in input order."""
    if type(thresholds) not in (list, tuple):
        raise TypeError("thresholds must be a list or tuple")
    if len(thresholds) > 20:
        raise ValueError("too many thresholds")
    for threshold in thresholds:
        _bounded_int(threshold, 0, 100, "threshold")
    rules = []
    for threshold in thresholds:
        rules.append(_make_one_rule(threshold))
    return rules


if __name__ == "__main__":
    advance, read = make_counter(3)
    print(read(), advance(), advance(2))
    try:
        advance()
    except ValueError:
        print("rejected", read())
    rules = make_threshold_rules([40, 60, 80])
    print([rule(65) for rule in rules])
```

Expected output:

```text
0 1 3
rejected 3
[True, True, False]
```

### 9.4 Execution trace and correctness reasoning

Trace a counter starting at 1 with limit 5. Advance by 2, attempt 3, then advance by 2. Independently create another counter with limit 2.

| Event | Before A | Candidate A | After A | After B | Observation |
|---|---:|---:|---:|---:|---|
| Create A | — | — | 1 | — | State initialized |
| Create B | 1 | — | 1 | 0 | Separate cell |
| A(2) | 1 | 3 | 3 | 0 | Commit |
| B() | 3 | — | 3 | 1 | Only B changes |
| A(3) | 3 | 6 | 3 | 1 | Reject before assignment |
| A(2) | 3 | 5 | 5 | 1 | Exact boundary accepted |

For correctness, at initialization the validation establishes the invariant. On each valid step, candidate is at least count+1. It is committed only if it is no greater than limit, so the invariant is preserved. Invalid steps are rejected before the candidate is committed. Induction on successful calls yields the sum relationship. For a rejected operation the code does not write to count, so its value stays unchanged. This reasoning assumes no concurrent call or external introspection mutation.

For thresholds `[20, 20, 90]`, score 20 should produce `[True, True, False]`; duplicate rules are still independently created functions. Changing the caller list to `[99]` after construction must not change old rules. Do not compare a collection of Boolean results only with `==` if the type matters: integers 0 and 1 compare equal to False and True. Include a type check in verification.

### 9.5 Guided verification

Write expected values first. Save the next script as `check_closure_rules.py` alongside `closure_rules.py` in the temporary directory. It uses explicit checks rather than `assert` so running Python with `-O` does not silently disable the tests. Exception type is part of the contract; exact traceback text is not.

**D14 — Run the fixed contract suite.**

```python
from closure_rules import make_counter, make_threshold_rules


def equal(actual, expected):
    if type(actual) is not type(expected) or actual != expected:
        raise AssertionError(f"expected {expected!r}, got {actual!r}")


def rejects(error_type, action):
    try:
        action()
    except error_type as error:
        if type(error) is not error_type:
            raise AssertionError("wrong exact exception type") from error
    else:
        raise AssertionError(f"expected {error_type.__name__}")


a, read_a = make_counter(5, start=1)
b, read_b = make_counter(2)
equal(read_a(), 1)
equal(read_b(), 0)
equal(a(2), 3)
equal(b(), 1)
rejects(ValueError, lambda: a(3))
equal(read_a(), 3)
equal(read_b(), 1)
equal(a(2), 5)
rejects(ValueError, a)
equal(read_a(), 5)
equal(b(), 2)

for step, error in [(True, TypeError), (1.0, TypeError),
                    (0, ValueError), (-1, ValueError), (101, ValueError)]:
    advance, read = make_counter(100)
    rejects(error, lambda: advance(step))
    equal(read(), 0)
    equal(advance(), 1)

for limit, start, error in [(True, 0, TypeError), (101, 0, ValueError),
                            (-1, 0, ValueError), (4, True, TypeError),
                            (4, 5, ValueError), (4, -1, ValueError)]:
    rejects(error, lambda: make_counter(limit, start=start))
zero, read_zero = make_counter(0)
equal(read_zero(), 0)
rejects(ValueError, zero)
equal(read_zero(), 0)

thresholds = [40, 60, 80]
rules = make_threshold_rules(thresholds)
equal(thresholds, [40, 60, 80])
equal([rule(65) for rule in rules], [True, True, False])
equal([rule(60) for rule in rules], [True, True, False])
equal([rule(39) for rule in rules], [False, False, False])
thresholds[:] = [99]
equal([rule(65) for rule in rules], [True, True, False])
equal(rules[0](40), True)
equal(rules[2](79), False)
rejects(TypeError, lambda: rules[0](65, threshold=90))
for rule in rules:
    rejects(TypeError, lambda: rule(True))
    rejects(ValueError, lambda: rule(101))
    rejects(ValueError, lambda: rule(-1))
    equal(type(rule(65)) is bool, True)
equal([rule(65) for rule in rules], [True, True, False])
equal([rule(0) for rule in make_threshold_rules((0, 100))], [True, False])
equal([rule(100) for rule in make_threshold_rules([100, 100])], [True, True])
equal(make_threshold_rules([]), [])
equal(make_threshold_rules([]) is make_threshold_rules([]), False)
for bad, error in [("40", TypeError), ([True], TypeError),
                   ([40, 101], ValueError), ([-1], ValueError),
                   ([0] * 21, ValueError)]:
    rejects(error, lambda: make_threshold_rules(bad))
equal(len(make_threshold_rules([0] * 20)), 20)
print("guided checks passed")
```

Expected output:

```text
guided checks passed
```

Run `python closure_rules.py`, `python check_closure_rules.py`, and `python -O check_closure_rules.py` from the practice directory. A nonzero exit or traceback is a failure. Record actual results. This is a small fixed suite; it is not a proof of all behaviors. Verify an independent variation rather than changing the expected result to match a broken implementation.

### 9.6 Independent variation and acceptance evidence

Change the counter's specification so it permits a configurable positive increment selected at factory creation, with an optional per-call override explicitly forbidden. Decide how to keep the public interface small while retaining both count and configuration. Preserve failure atomicity and the original factory independence requirement. Do not copy the guided implementation line for line. Draw your binding diagram and design expected results before writing code.

Example acceptance scenario: factory A starts at 1, limit 7, increment 3; its next values are 4 then 7, and the third invocation rejects without changing 7. Factory B starts at 0, limit 4, increment 2; its first invocation returns 2 even after A is exhausted. Reject an invalid increment at creation. An invocation that supplies a positional override must raise `TypeError`. Choose and document the increment domain before implementation; use exact integers 1..100 if retaining the guided bounds.

Hints in increasing detail: (1) Which state must change and which configuration must remain stable? (2) A read-only enclosing binding does not need `nonlocal`. (3) Validate the configuration before returning a function; validate the candidate before assignment. No complete solution is supplied.

Deliverables: a short contract, pseudocode, implementation, hand trace, tests for normal/boundary/invalid cases, two independent factory calls, and evidence that a rejected operation does not modify state. Explain why a mutable default or module global is unnecessary. Acceptance requires every stated case to pass and a fresh independent variation to be demonstrated without AI assistance.

## 10. Independent programming exercises

Attempt these without reading an AI-generated solution. Use a fresh local script for each task; none requires changes to the curriculum repository. Write the expected results before running the code. Each exercise is scoped to this lesson and the preceding function/control-flow lessons.

### Exercise A — Deferred processing labels (foundation)

**Problem and goal:** A loop creates three functions that receive a record ID and return a string containing a fixed stage label followed by a colon and the ID. The stages are `extract`, `validate`, and `publish`. Detect and repair a shared loop-binding defect. The input ID must be a nonempty exact string of at most 20 ASCII alphanumeric characters; invalid type raises `TypeError`, invalid value raises `ValueError`. Stage names are the fixed synthetic values above. Output must preserve the creation order; the caller should be able to invoke each function with one ID.

**Expected examples:** with ID `A7`, the outputs are `extract:A7`, `validate:A7`, `publish:A7`. An empty ID and `A-7` reject. Integer `7` rejects. Invoke the last function first and then the first; their labels must still be correct. Verify length 20 is accepted and 21 rejected.

**Algorithm guidance:** Identify the stage binding; compare a callback using the loop variable directly with a callback that captures a parameter at creation. First predict what a buggy implementation would return for `A7`. Use a separate factory if the label must not be overrideable. Draw the three independent bindings before coding. Hints: inspect the loop after its last iteration; distinguish `stage` as a parameter from `stage` as a free variable; use a helper to validate IDs without mutating configuration.

**Evidence:** Provide the faulty and repaired traces, the independent solution, normal and rejection checks, and a changed-order test. Building three callbacks requires constant bounded space here; generalized to n labels the construction requires O(n) references. Process only synthetic IDs; no real customer identifiers or file operations. Acceptance: all three stage labels correct after the loop, all boundary/error expectations met and no hidden override if using the strict factory interface. Explain why simply adding `nonlocal` cannot fix this bug.

### Exercise B — A bounded retry-budget simulator (intermediate)

**Problem and goal:** Model the budget for a single simulated job without actually making requests. Design `make_budget(capacity)` returning `consume()` and `remaining()`. Capacity is an exact integer 0..10. `consume()` spends one unit and returns the remaining count; when exhausted it raises `ValueError` and leaves the count at zero. Invalid capacity type raises `TypeError`, invalid range raises `ValueError`. No module-level mutable state. A separate factory call must have a separate budget.

**Expected examples:** capacity 2 gives remaining values 2, 1, 0 across initial read and two spends. A third spend fails; remaining is still 0. Capacity 0 rejects the first spend. Capacity 10 allows exactly ten successful spends. Reject `True`, `2.0`, `-1` and `11` according to the specified exception types.

**Algorithm guidance:** Model available units as an invariant `0 <= remaining <= capacity`; decide the owner of the binding. Predict an interleaved history using capacities 1 and 2. Hints: a reader does not need a rebinding declaration; compute/check the transition before assignment; an alias should share the original budget, unlike another factory result.

**Evidence:** Provide the state-transition table, implementation, tests including an alias and an independent factory, and a failure followed by an unchanged read. Each call does bounded constant work; retained state scales with the number of active independent budgets. No retries, network actions, real billing or concurrency. Acceptance: independently predict every state and show the exact exhaustion boundary. Explain whether two callers using the same returned function share the budget.

### Exercise C — Mutable configuration and snapshots (intermediate)

**Problem and goal:** Build two read-only functions from a nonempty exact list of 1..10 exact integers in 0..100. The live reader returns the first item of the original list at invocation; the snapshot reader returns the integer that occupied the first position at creation. For this exercise the caller may replace existing items with valid integers but must not change list length after creation. Reject wrong container/element types with `TypeError`, wrong length or range with `ValueError`. Verify the entire list at creation, not just its first item. Both functions take no arguments. No deep-copy library is necessary for scalar snapshot semantics.

**Expected examples:** create from `[20, 30]`; both return 20. Replace index zero with 99: live returns 99, snapshot returns 20. Rebind the caller name to `[8]`: the live reader still refers to the original list (99). Reject `[]`, `[True]`, `[101]` and a tuple. Check one and ten elements, then reject eleven.

**Algorithm guidance:** Draw the caller name, captured list reference and captured integer separately. Decide whether a default parameter or a factory parameter best describes the contract. Hints: holding a reference is not copying; reading an integer at creation is a distinct operation from reading a list element during invocation. Use a reference to the original list for the live reader; do not look up the caller's variable name dynamically.

**Evidence:** Show predictions before and after mutation and rebinding, validation checks, and a second independently configured pair. Construction is O(n) validation; read is constant work for the bounded list and integer domain. The live reader retains the list, which may increase retained memory; no actual measurement required. Use local synthetic lists only. Acceptance: demonstrate the two different contracts, not merely two functions that produce equal initial results. Explain why modifying a captured list is not necessarily a failure when a live contract expressly permits it.

### Exercise D — Compare hidden and explicit state (intermediate engineering review)

**Problem and goal:** Independently design an explicit-state version of Exercise B with `consume(remaining)` returning a new remaining value rather than retaining a mutable binding. Accept exact integer remaining in 0..10, reject wrong type or out-of-range values, and reject exhaustion with `ValueError`. No global state, no closure state. Compare its observable behavior with the stateful budget from Exercise B for sequential histories. Do not modify the earlier implementation to make the comparison pass.

**Expected examples:** `consume(2)` returns 1; repeating `consume(2)` returns 1 again. A caller who saves the result and then passes 1 receives 0. `consume(0)` rejects. Reject Boolean, string, and out-of-range values. Given two independent caller variables initially 1 and 2, spending from one must not modify the other.

**Algorithm guidance:** Establish the domain, then validate, check exhaustion and return a new scalar. Compare histories using a simple hand-written expected-state table; decide when the caller must store the returned value. Hints: identical input should yield identical output in this contract; forgetting assignment is a caller-side error, not hidden state. Contrast explicit-state replay with calling a counter twice.

**Evidence:** Provide a design comparison, independent test inputs, state trace and recommendation for a hypothetical replayable evaluation pipeline. Constant bounded work; state storage is delegated to the caller. No persistence or distributed-state promises. Acceptance: correct transitions, correct rejections, correct explanation of deterministic replay versus stateful invocation, and an independent variation with a different bounded domain.

## 11. Systematic debugging and common mistakes

Start with a minimal example that reproduces the failure after the creation loop has completed. Record exact inputs, expected result and actual result. For an error, record its type and location rather than depending on interpreter-specific traceback wording. For incorrect output, ask which object the returned function reads and when it reads it.

**D15 — Inspect binding identity and default storage without modifying them.**

```python
def create():
    late = []
    fixed = []
    for number in (2, 3):
        late.append(lambda: number)
        fixed.append(lambda number=number: number)
    return late, fixed


late, fixed = create()
print(late[0].__code__.co_freevars)
print(late[0].__closure__[0] is late[1].__closure__[0])
print(late[0].__closure__[0].cell_contents)
print(fixed[0].__defaults__, fixed[1].__defaults__)
print([f() for f in late], [f() for f in fixed])
```

Expected output:

```text
('number',)
True
3
(2,) (3,)
[3, 3] [2, 3]
```

The function metadata gives evidence about the current Python function objects. It is not a stable serialization format, a permission boundary, or proof that a function has no side effects. Do not assign to closure cells or modify defaults to "fix" the program. Fix the factory source and create new functions. Existing returned functions can remain bound to their previous implementation and state.

| Symptom | Probable cause | Verification / correction |
|---|---|---|
| All callbacks produce the final iteration's result | Shared late-bound loop name | Invoke after loop with distinguishing inputs; use a factory or intentional default capture |
| Counter never increments | New local binding shadows retained count, or function returns before commit | Trace before/after state, inspect assignment target |
| `UnboundLocalError` | Bare-name assignment makes local name | Determine whether local, explicit input or enclosing binding is intended |
| `SyntaxError` at `nonlocal` | Missing eligible enclosing binding or declaration conflict | Inspect lexical nesting; compile fixed source |
| Two counters interfere | Alias or shared global/captured mutable object | Compare factory call histories; inspect ownership |
| Failed advance still changes count | Commit performed before validation | Test rejection then read; compute candidate before commit |
| One callback accepts an unexpected override | Default capture exposed as public parameter | Use separate factory or document override contract |
| Initial outputs correct, later drift | Captured mutable object was modified | Decide live vs snapshot contract; test mutation explicitly |

Controlled defect drill: copy the guided exercise into a disposable directory. Change only one thing: commit the candidate before the limit check, or replace the independent rule factory with a lambda reading the loop variable directly. Predict which existing tests should fail, then run the unchanged checks. Restore the original implementation and rerun. A test that fails only because the program cannot import does not demonstrate the intended semantic defect; inspect the failing condition. Preserve original expected outputs and log the change. Never inject defects into an approved curriculum file or a real production service.

## 12. Engineering trade-offs, complexity and industry applications

### Statefulness and replay

A stateful closure is a compact way to package a small local state machine. Its behavior is not a function of arguments alone. Calling `advance(1)` twice intentionally returns two different counts. A pure-style explicit-state transformation can instead return a new value from an old value and a step; the caller owns the state. This is often easier to replay, test and serialize. The detailed pure-function lesson comes later; here focus on the observable call history.

**D16 — Explicit state versus retained state.**

```python
def next_count(previous, step):
    return previous + step


def make_counter():
    count = 0

    def advance(step):
        nonlocal count
        count += step
        return count

    return advance


advance = make_counter()
print(advance(2), advance(2))
print(next_count(0, 2), next_count(0, 2))
state = next_count(0, 2)
print(next_count(state, 2))
```

Expected output:

```text
2 4
2 2
4
```

These intentionally minimal functions omit validation and are used with fixed small integers only. The production-like boundary and rejection policy belongs to the guided exercise. The explicit-state example returns the same result when given the same inputs; the stateful one depends on previous calls. Neither is inherently better. Choose based on the state lifetime, replay requirement, and ownership model.

| Design | Appropriate use | Avoid when |
|---|---|---|
| Stateless rule factory with immutable configuration | Per-model threshold, text normalizer configuration | Configuration is meant to change on every call |
| Small stateful closure | Sequential local counter or controlled simulator | Many coordinated state transitions, persistence or multiple workers |
| Explicit state | Replayable rules, deterministic test cases, state reconciliation | Caller ownership is cumbersome and state really is private to one operation |
| Shared mutable global | Rare intentionally shared module state with a documented owner | Independent jobs, tests, tenants or request-local state |

In AI evaluation, imagine a batch of callbacks configured per dataset, language or score threshold. If each callback inadvertently reads the last loop variable, reported metrics can be assigned to the wrong slice even though computation succeeds. In data engineering, a worker's transform might select a wrong column because a deferred function captures the final field name. In backend or agent workflows, separate per-request counters can accidentally share state if a factory is reused incorrectly. These examples are conceptual; no real customer data, model service, production deployment or security control is implied.

Stateful closures are not automatically thread-safe, durable, distributed or retry-safe. The guided counter's read/compute/check/write sequence has no synchronization. Two overlapping calls could observe a previous count and make conflicting updates. The Global Interpreter Lock in some CPython builds does not constitute a correctness guarantee for such a multi-step operation. Do not infer thread safety from sequential interleaving tests. A failed process loses in-memory state; another process cannot automatically read that closure. Real distributed quotas, exactly-once effects, concurrency controls and durable checkpoints belong to later engineering modules.

### Complexity and resource considerations

For n threshold entries, the guided factory validates all entries and then creates n functions. Under the bounded scalar model the work is O(n), and retained output is O(n) function references and captured bindings. The factory does not retain the original list via each rule. Each invocation validates one bounded integer and performs one comparison: O(1) work and O(1) additional space in this model. A counter retains two functions, one shared count and one bounded limit per factory invocation; this is O(1) per factory, O(m) for m retained counters, and O(k) total work for k sequential calls. These descriptions count logical operations and references, not exact bytes or interpreter instruction costs. General Python integers have variable-size representations; unlimited arithmetic would not necessarily be constant cost. Here the domain limits the integer size. No measured performance claim is made.

Retained closures keep referenced objects reachable. Holding a large configuration or dataset through a callback may extend its lifetime. Capturing only needed immutable scalars can avoid unnecessary retention. Releasing references may allow collection, but do not depend on collection occurring at a particular instant. Use clear names, small captures, documented return contracts and explicit resource lifecycle management where resources are involved. Do not use closure lifetime as a substitute for closing files or connections.

## 13. Safe execution, evidence and AI-assisted verification

Use a local practice directory and the standard library only. Check `python --version` before execution; the lesson baseline is Python 3.12. Use a supported local interpreter compatible with your learning environment. If your command is `python3` rather than `python`, substitute it consistently. Do not install unrelated packages or run real jobs for this exercise. The `compile` demonstration uses fixed literal strings only; do not turn it into a service that accepts arbitrary source. All thresholds, labels and counters are synthetic. Do not expose configuration, tokens, credentials or private records in closure diagnostics or AI prompts.

Record the exact interpreter, script contents (or revision/hash), expected results, commands, observed stdout/exception types, exit status and deviations. A sample evidence record is a template, not observed learner evidence:

| Evidence field | Learner record |
|---|---|
| Interpreter version and OS | To record |
| Source revision / SHA-256 | To record |
| Test scenario and expected outputs | To record before running |
| Command and exit status | To record after running |
| Actual outputs and state trace | To record |
| Mismatch and corrective action | To record, or explicitly none observed |
| Independent variation and defense | To record |

AI-assisted learning workflow: first predict results without assistance, draw the shared cells, and write your own implementation and tests. If requesting AI review, provide the synthetic contract and your code only after the independent attempt. Ask for counterexamples and possible scope defects, not a replacement solution. Verify every suggested change yourself, including whether a test was removed, weakened, or made to depend on the implementation's own output. Keep expectations fixed, rerun the negative tests, and perform at least one independent change without AI. Never claim execution based on generated output alone.

## 14. Integration with the reusable business-rule function library

The later module project `Projects/01-reusable-business-rule-function-library.md` is intended to integrate reusable functions, contracts, scope, side-effect separation, composition, higher-order functions and verification. This lesson contributes two design skills: create independently configured business rules and distinguish intentional local state from unintended coupling. In a synthetic rule library, a fixed score threshold can be a returned one-argument rule, while mutable progress state belongs in a separate explicit component or caller-owned value. Keep evaluation rules independent of the progress counter so re-running a decision does not silently change operational state.

A later integration review should check threshold equality, invalid type rejection, multiple configured rules invoked after creation, duplicate configuration, caller input preservation, and failure isolation. If an operation is documented as a pure rule, reject hidden counter mutation in its implementation. The guided constraints are local exercise choices, not approved requirements for the project. Do not add new repository files, change project APIs, or introduce packaging, classes or concurrency here. Project integration occurs only when its own specification and prerequisites are reviewed.

## 15. Knowledge assessment and mastery verification

Answer these before consulting notes or AI. For questions involving code, draw the binding and write the expected output or error before executing a minimal example.

1. What is the difference between reading an enclosing variable and rebinding it?
2. Why can `count += 1` raise `UnboundLocalError` in an inner function that reads an outer count?
3. Which binding does `nonlocal x` select in three nested functions where both enclosing functions bind `x`?
4. Can `nonlocal` target a module variable if no enclosing function binds it? When is the error detected?
5. Why may `items.append(1)` not require `nonlocal`, while `items += [1]` can?
6. Two counters are created in separate factory calls. A third name is an alias of the first. Predict which operations share a state and why.
7. Why can a function defined in a loop be correct when called immediately but wrong when called after the loop?
8. Explain each side of `lambda score, limit=limit: score >= limit`. When does the right-hand expression run?
9. Why does default-capturing a list not create an immutable snapshot? Give an example of a scalar snapshot alternative.
10. Compare a default-captured callback and a factory-created one-argument callback in terms of override behavior.
11. In a bounded counter, why must the candidate be checked before assigning it to the retained binding? Write an error test that verifies the count is unchanged.
12. Why is successful sequential interleaving insufficient evidence for concurrent safety? When would explicit state passing be preferable?

### Mastery gate (provisional lesson-level rubric)

- Explain at least 10 of 12 questions correctly, with correct answers to 2, 4, 7, 8, 9 and 11 mandatory; remediate any errors in these essential mechanisms.
- Predict the broken and repaired delayed callback outputs, including one distinguishing boundary case not used in the guided examples.
- Independently implement the variation in §9.6 and complete at least Exercises A and B, meeting their acceptance criteria. Complete C and D before claiming full lesson practice completion.
- Demonstrate two independent factory histories, alias sharing, a rejected operation preserving state, and a mutable-reference versus scalar snapshot distinction.
- Diagnose at least one deliberately introduced semantic defect without changing the tests, restore the implementation and rerun.
- Explain and defend your solution without AI, including one new change in configuration or state transition.

If the learner fails the scope questions, return to Files 06 and 07; if unable to trace closure ownership, return to File 11; if unable to explain default capture, revisit Files 02 and 03. If delayed tests fail, reproduce the loop and evaluate callbacks after it. If the counter fails, write a state table and validate before assigning. Repeat the relevant task using new synthetic input. No completion is claimed simply because the lesson exists or because the guided script passes on someone else's computer.

## 16. Summary and subsequent learning requirements

`nonlocal` directs assignment to an existing enclosing function binding. It does not create a binding or snapshot a value. A captured binding can be read after the factory has returned; sibling closures may intentionally share it, while separate factory calls normally create separate local bindings. Mutation of an object is different from rebinding its name. Late binding is useful for live state but risky when creating deferred callbacks that should use distinct configuration. Default-argument capture evaluates the expression at creation and stores a reference; a separate factory establishes a new binding with a smaller public interface. Validate before committing changes and verify both independent histories and rejected operations.

This lesson completes the SC02 topic sequence at the material-design level. The next scheduled lesson is `../SC03-First-Class-Functions-and-Functional-Operations/08-first-class-functions-and-callables.md`. It will develop callable objects, assigning and passing functions, and allowlisted function dispatch. Full lambda design and functional collection operations follow there. Do not advance your learning sequence until the independent exercises and mastery requirements above have been met.
