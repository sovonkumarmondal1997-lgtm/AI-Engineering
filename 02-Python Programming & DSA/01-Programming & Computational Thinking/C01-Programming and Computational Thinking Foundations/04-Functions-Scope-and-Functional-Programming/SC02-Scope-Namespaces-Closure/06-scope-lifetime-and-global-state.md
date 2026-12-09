# Scope, Lifetime, and Global State

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC02-Scope-Namespaces-Closures-and-Binding |
| Position | Module 06/26 · Category 273/309 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Suppose an application receives a batch of five orders from customer A, then a batch of three orders from customer B. A function reports eight orders for customer B. There is no error message; the program runs successfully. The calculation might even be mathematically correct for the combined batches. It is wrong because the program has accidentally reused state that belongs to a different request.

In the previous five lessons you learned to define functions, establish call contracts, and reason about objects passed to functions. This lesson moves the focus from the call interface to the environment in which a function executes. You will learn where a name is visible, how long an object can remain accessible, and how hidden shared state creates dependencies that are absent from a function's signature. The goal is to design functions whose state ownership is understandable before you run them.

By the end you should be able to:

- Distinguish a name, a binding, a namespace, a scope, an execution frame, an object and program state.
- Predict the behavior of ordinary local names, parameters, module-level names and explicit `global` declarations.
- Trace independent invocations of the same function and distinguish scope from the lifetime of a binding or object.
- Explain why returning an object or storing it elsewhere can keep it reachable after a call ends.
- Identify module-level rebinding, shared-object mutation and accidental cross-call contamination.
- Refactor a global accumulator into a function with explicit state input and a returned result.
- Verify normal, empty, boundary, rejected-input and repeated-call behavior independently.
- Choose between local state, explicit state passing and deliberately managed shared state, with reasons.

### 1.1 Prerequisite diagnostic

Review Module 02 (names, objects, numeric types, lists, dictionaries, identity and mutability), Module 03 (branching, loops, trace tables, invariants) and Module 04 Files 01–05. Recall the Computer Fundamentals distinction between a running process, its memory and persistent storage. No detailed OS memory layout or garbage-collector implementation is required here.

Before proceeding, explain on paper: what happens when a function assigns a new integer to its parameter? What happens when it appends to a caller-owned list? Why does an omitted mutable default sometimes retain earlier data? If any answer is unclear, revisit File 03. Scope adds a new question to those earlier examples: which name is being used, and which execution context owns that binding?

Study order: predict → draw bindings → execute → compare → refactor → test → solve a new task without AI → defend your decisions. Run each numbered demonstration as a separate script unless explicitly told otherwise. Full enclosing-scope lookup, closures and `nonlocal` are reserved for Files 07, 11 and 12 respectively; functional purity is treated in depth in File 13.

## 2. Mental model: scope, binding and execution context

A **name** is an identifier in program text, such as `total`. A **binding** associates that name with an object. A **namespace** organizes names and their associated objects; think of it as a conceptual lookup table, not necessarily a literal dictionary representing all local variables. A **scope** is the region of code in which a binding can be referred to directly by its name. Scope is about visibility, not about a physical memory address.

An **object** is a value-bearing entity with identity and type. Several names can refer to one object. A **lifetime** is the period during which a particular entity exists; distinguish the duration of a binding from that of the object to which it refers. **State** is information that influences or records a computation, such as a running total, the current status of an order or the contents of a list. **Shared state** is state accessible through more than one part of a program. It may be intentionally shared; it is not inherently a defect.

A function definition creates a function object and binds its name when the definition executes. Calling an ordinary Python function establishes an execution frame for that invocation, binds arguments to parameters and executes the body. A frame represents the active execution context, including the local bindings and where execution should resume. A useful beginner model is a set of per-call slots and references, not a claim that every Python object lives on the machine stack. Implementations may organize frames and objects differently.

**D01 — Two calls, independent local accumulators.**

```python
def count_items(items):
    count = 0
    for item in items:
        count += 1
    return count

print(count_items(["a", "b"]))
print(count_items(["c"]))
print(count_items([]))
```

Expected output:

```text
2
1
0
```

Trace the first call. `items` is bound to the supplied list; `count` starts at zero; the loop binds `item` to each element and increments `count`; `return` supplies the final integer to the caller. The second call creates its own local bindings and starts at zero again. The empty call never enters the body of the loop and returns zero.

| Execution point | First call | Second call |
|---|---|---|
| After initialization | `count = 0` | `count = 0` |
| After first item | `count = 1` | `count = 1` |
| After second item | `count = 2` | Not executed |
| Returned value | 2 | 1 |

Conceptual execution diagram:

```text
module code
  |
  +-- count_items([a, b]) -> frame A: items, count, item -> 2
  |
  +-- count_items([c])    -> frame B: items, count, item -> 1
```

Frames A and B are separate invocations, not two copies of the function definition. Even recursive calls (studied later) have separate invocation contexts. Separate frames do not automatically mean separate input objects: if both calls receive the same mutable list, they can still share that list. This distinction is the bridge to File 03's argument-sharing model.

## 3. Local names and module-level names

### 3.1 Local parameters and assignments

Parameters are local bindings. Ordinary assignment to a name in a function also creates or changes a local binding unless a scope declaration changes the rule. A local name may use the same spelling as a name outside the function without changing the outside binding.

**D02 — Same spelling, different bindings.**

```python
amount = 100

def calculate(amount):
    result = amount * 2
    amount = 5
    return result, amount

print(calculate(7))
print(amount)
```

Expected output:

```text
(14, 5)
100
```

The argument value 7 binds the local parameter `amount`. Computing `result` binds it to 14. Rebinding the local parameter to 5 does not alter the module-level name `amount`. Returning the two values does not export the local names themselves. The caller can assign the returned tuple to a name of its own choice.

### 3.2 Reading a module-level setting

At the top level of a module, ordinary names belong to the module namespace. They are often called global names. Here **global** means global to that module, not universally visible to every Python program, process or module. A module's functions normally use that module's global namespace even when called from another module. Modules can have independent names with the same spelling.

**D03 — Reading a global value requires no declaration.**

```python
UNIT_SIZE = 4

def package_count(boxes):
    return boxes * UNIT_SIZE

print(package_count(3))
UNIT_SIZE = 5
print(package_count(3))
```

Expected output:

```text
12
15
```

In this example `UNIT_SIZE` is read when the function runs, not copied into the function at definition time. Uppercase spelling is a convention that communicates a constant-like intention, not an enforced restriction on rebinding. The second assignment violates that intention deliberately to reveal the dependency. An actually stable numeric constant is often a reasonable module-level dependency. A changing business setting is better supplied as explicit validated configuration when callers need reproducible behavior.

A name visible in the module can be referenced inside an ordinary function when the function has no competing local binding. File 07 explains the complete ordinary lookup sequence and important exceptions. For now, distinguish a module read from local assignment and explicit global rebinding.

### 3.3 Names local to functions are not accessible by spelling outside them

**D04 — A local name is not a module variable.**

```python
def build_label():
    private_label = "batch-ready"
    return private_label

label = build_label()
print(label)
try:
    print(private_label)
except NameError:
    print("local name is not visible here")
```

Expected output:

```text
batch-ready
local name is not visible here
```

The returned string is accessible through `label`. The name `private_label` is not accessible as a bare name at module level. The word `private` in that identifier is only descriptive; Python scope is not a security sandbox or access-control mechanism. `try` and `except` in these small demonstrations let us inspect error classes without ending the script; full error-handling design is covered later.

## 4. Scope is not created by every indentation level

Python functions introduce a local scope. Ordinary `if`, `for` and `while` suites do not introduce a separate local namespace simply because they are indented. A name assigned in a branch can be used later in the same function if execution actually reached that assignment. A loop variable may still be bound after the loop, but an empty loop may never bind it.

**D05 — Branch and loop bindings.**

```python
def inspect_batch(items):
    label = "empty"
    if items:
        label = "nonempty"
    last = None
    for item in items:
        last = item
    return label, last

print(inspect_batch([10, 20]))
print(inspect_batch([]))
```

Expected output:

```text
('nonempty', 20)
('empty', None)
```

Both `label` assignments affect the same local name. Initializing `last` before the loop makes the empty case explicit. In this exercise inputs are integers, so `None` is an unambiguous marker for no final item. If `None` were a legitimate item, another representation of absence would be needed. Avoid assuming that a variable declared in an indented suite is automatically unavailable afterwards. Conversely, do not assume a binding exists merely because an assignment appears in the source.

**D06 — Assignment makes a name local even if its branch does not execute.**

```python
label = "module"

def choose_label(enabled):
    if enabled:
        label = "local"
    return label

print(choose_label(True))
try:
    choose_label(False)
except UnboundLocalError:
    print("local label was never bound")
print(label)
```

Expected output:

```text
local
local label was never bound
module
```

Python determines ordinary function-local names from binding operations in the function's code block, not from the runtime path taken on a particular call. In the false branch no local value has been assigned, so reading it fails. `UnboundLocalError` is a subclass of `NameError`. Initializing a local value intentionally or passing in a fallback explicitly solves the missing-binding problem; declaring `global` just to silence this error changes the ownership model and may introduce another bug. Full shadowing and name-resolution debugging follows in File 07. Comprehensions, class scopes and annotation scopes have their own details and are not modeled by the ordinary `if` and `for` rule.

## 5. Global rebinding and shared-object mutation

### 5.1 The `global` declaration

Inside an ordinary function, assignment to an unqualified name normally targets a local binding. The `global` statement directs the function's references and bindings for the specified names to the module-level namespace (with normal global lookup behavior for reads). It is a declaration for the current code block, not an instruction that runs a search across all processes. It does not allocate shared memory or make an object immutable. Put the declaration before uses of that name in the function. An invalid declaration can cause a `SyntaxError` before the body executes.

**D07 — Explicit global rebinding.**

```python
processed = 0

def record_batch(count):
    global processed
    processed += count
    return processed

print(record_batch(5))
print(record_batch(3))
print(processed)
```

Expected output:

```text
5
8
8
```

The integer object representing 0 is not mutated. `processed += count` computes the new integer and rebinds the module name. With a deliberately cumulative contract the output could be appropriate. With a per-request contract the second result is incorrect. It is a semantic defect, not a Python syntax defect. Removing the `global` line without any further change would make `processed` local; the augmented assignment needs its old value first and would fail because that local is unbound.

### 5.2 Mutation does not require a global declaration

**D08 — Shared dictionary mutation versus rebinding.**

```python
stats = {"processed": 0}

def record(count):
    stats["processed"] += count
    return stats["processed"]

def replace_locally():
    stats = {"processed": 100}
    return stats

print(record(4))
print(replace_locally())
print(stats)
```

Expected output:

```text
4
{'processed': 100}
{'processed': 4}
```

`record` looks up the module name `stats`, then modifies the dictionary's entry. It does not bind the bare name `stats`, so it does not require `global stats`. `replace_locally` instead binds the bare name in a separate local namespace. The module dictionary retains its identity and the earlier mutation. A subscript update may replace the object referred to by an item; in this case the dictionary changes while the integer values remain immutable.

| Operation within a function | Binding or object affected |
|---|---|
| `stats = {...}` | Local name by default |
| `global stats` followed by `stats = {...}` | Module name rebound |
| `stats["processed"] = 4` | Dictionary item changed (after resolving `stats`) |
| `stats.clear()` | Dictionary mutated (after resolving `stats`) |

The absence of the keyword `global` is not evidence that a function has no shared-state effects. In a review inspect assignments to attributes and items, mutating method calls and functions that receive shared references. Similarly, `+=` on a list can mutate it while still requiring a name binding operation for a bare target. Do not infer ownership from the operator alone.

## 6. Lifetime of a name, invocation and object

### 6.1 Three different timelines

Scope tells you **where** a reference by name is meaningful. The execution of a normal function call tells you **when** its local bindings are created and used. Object lifetime tells you how long the object continues to exist. A typical completed ordinary call is no longer active, and its local bindings are no longer available by normal name lookup from the caller. This does not imply that all objects reached by those bindings are destroyed. Returned objects, shared containers, suspended execution and retained frames can preserve references beyond the ordinary call; the last two are advanced cases.

**D09 — Return an object and retain an alias.**

```python
def make_batch():
    values = [10, 20]
    return values

first = make_batch()
second = make_batch()
alias = first
print(first is second)
print(alias is first)
del first
alias.append(30)
print(alias)
print(second)
```

Expected output:

```text
False
True
[10, 20, 30]
[10, 20]
```

Each evaluated list display creates a separate list. Returning a list transfers a reference to the caller; it does not automatically copy the list. `del first` removes that binding, but `alias` keeps the list reachable. The local name `values` cannot be accessed by spelling from module code, yet both returned objects remain accessible. The result is not a special feature of lists; it follows from the distinction between names and objects.

```text
During first call:    frame A.values --> list A [10, 20]
After return:         module.first ----> list A
Second call:          module.second ---> list B [10, 20]
After alias = first:  module.alias ----> list A
After del first:     module.alias ----> list A (still reachable)
```

The arrows indicate references, not physical RAM addresses. `is` tests identity. `==` tests equality according to the objects' type. Never rely on small integer interning or memory addresses to determine object lifetime.

### 6.2 Containers may retain objects after local names disappear

**D10 — Retaining results in an explicit collection.**

```python
def collect_result(destination, number):
    entry = {"value": number}
    destination.append(entry)

history = []
collect_result(history, 7)
collect_result(history, 9)
print(history)
print(history[0] is history[1])
history.clear()
print(history)
```

Expected output:

```text
[{'value': 7}, {'value': 9}]
False
[]
```

The dictionary created in each call survives because the list contains a reference. The list is caller-owned, and mutation is intentional in this example. Its contract must disclose the change. Clearing the list removes its item references; any other aliases would still keep the dictionaries reachable. `clear()` is not a secure erasure operation and does not guarantee immediate memory release. This matters when a cache or application history accumulates records: even if the function that created those records has returned, the owner of the collection still controls their retention.

### 6.3 Reachability, garbage collection and resources

An object is reachable if the running program can access it through a chain of live references, such as a module variable, a currently active frame or an object in a retained container. Once an object is no longer reachable, it may be collected. Python does not promise a particular collection time. A cycle of objects can retain references to each other even when no live root can reach them. CPython typically combines reference counting with cyclic garbage collection; other implementations can behave differently. Debuggers, retained traceback objects and caches can extend lifetimes. Do not treat an unreachable object as proof that process memory immediately decreases: the runtime allocator may retain memory for future allocation, and other references may exist.

External resources need a different policy. A file handle, socket or database connection has an operational lifecycle in addition to the Python object's lifetime. Close it explicitly or use an appropriate context manager. Do not rely on the interpreter immediately destroying an object when a name disappears. Full file I/O and resource-management patterns belong to later modules. In this lesson no real file or network resource is opened.

## 7. Global-state risks and execution boundaries

Hidden coupling occurs when a function's behavior depends on something that is not apparent from its arguments or contract. A module-level counter may create dependence on call order. A configuration variable may make the same test pass on Monday and fail on Tuesday after another test changes the configuration. A module-level list may retain records beyond their intended retention period. A shared mutable dictionary might combine data belonging to different requests or tenants.

**D11 — Reproduce cross-request contamination.**

```python
running_total = 0

def summarize_batch(amounts):
    global running_total
    for amount in amounts:
        running_total += amount
    return running_total

print("A:", summarize_batch([5, 7]))
print("B:", summarize_batch([3]))
print("empty:", summarize_batch([]))
```

Expected output (observed buggy behavior, not acceptance targets):

```text
A: 12
B: 15
empty: 15
```

The desired independent results are 12, 3 and 0. For B, the old total 12 is added to 3. For the empty batch the loop performs no update, so the contaminated state is returned unchanged. Resetting the variable at the beginning of every call might fix this sequential demonstration, but it still leaves a shared mutable location, changes state outside the call and may be unsafe when calls overlap. The appropriate design depends on whether accumulation is genuinely required.

### 7.1 Scope is not a concurrency or security boundary

A process often runs many function calls over its lifetime. Threads in one interpreter can access shared Python objects; asynchronous tasks can interleave work and access the same module state. Different processes normally have separate address spaces, so a module counter is not a reliable cross-worker total. Multiple interpreters, shared memory, external stores and process start methods add nuance. Do not assume that a global variable is shared everywhere or that a local variable makes all referenced objects exclusive. Even in conventional GIL-enabled CPython, do not treat a multi-step read-modify-write operation as a general synchronization guarantee. Free-threaded configurations further reinforce the need for explicit concurrency contracts. Actual locking, task isolation and distributed state are taught later; no concurrency test or thread-safety certification is performed here.

Example: an AI service may load a model once per worker as a deliberately shared resource. That does not justify appending every user's prompt to a global history. Separate model ownership from request-specific data and consider documented thread safety, retention, authorization, memory budgets and lifecycle management. An integer demo cannot establish those production guarantees.

## 8. Choosing a state-management strategy

A useful design question is: who owns the state, who may change it, how is its lifetime bounded, and how is the transition verified?

| Strategy | Good fit | Main trade-off |
|---|---|---|
| Local accumulator | Independent calculation from input | No implicit persistence |
| Explicit state parameter and returned state | Running total per stream, account or request | Caller must retain the correct result |
| Explicit caller-owned mutable container | Efficient updates to intentionally shared collection | Aliasing and mutation must be documented |
| Stable module-level constant | Truly invariant policy value | Convention alone cannot enforce immutability or prevent rebinding |
| Managed shared resource | Deliberately reused model, cache or service client | Requires ownership, synchronization, cleanup and operational limits |
| External durable state | Cross-process or persistent business state | Adds I/O, failure and consistency concerns (later disciplines) |

**D12 — Explicitly pass the previous total.**

```python
def add_batch(previous, amounts):
    total = previous
    for amount in amounts:
        total += amount
    return total

print(add_batch(0, [5, 7]))
print(add_batch(0, [3]))
print(add_batch(12, [3]))
print(add_batch(0, []))
```

Expected output:

```text
12
3
15
0
```

The caller chooses whether a batch starts fresh (previous total zero) or continues an earlier stream. The function has no module accumulator. Because the totals are integers, computing a new total does not mutate the previous value. The same function can handle both per-batch and cumulative use cases through explicit inputs. This is a simplified demonstration with trusted inputs; the guided implementation below strengthens the contract.

**D13 — Two streams and a discarded result.**

```python
def add(previous, amount):
    return previous + amount

stream_a = 0
stream_b = 0
stream_a = add(stream_a, 5)
stream_b = add(stream_b, 3)
add(stream_a, 7)
print(stream_a, stream_b)
stream_a = add(stream_a, 7)
print(stream_a, stream_b)
```

Expected output:

```text
5 3
12 3
```

Calling a function that returns new state does not automatically replace the caller's binding. The result must be retained if the caller wants to use it. The third call deliberately discards the result, illustrating the main trade-off of explicit state passing. The next call assigns it. This is different from a mutating function with a documented side effect.

## 9. Guided practical exercise — Isolated batch totals

### 9.1 Problem statement and requirements

A synthetic data-processing job receives lists of nonnegative integer item quantities. An old function uses a global cumulative total, which breaks independent processing. Refactor it into an explicit state transition. The same function must support independent jobs and a caller-directed running total. No real customer data, network, persistence or external package is necessary.

Define `add_batch(previous, amounts)` with these local exercise policies:

| Field | Contract |
|---|---|
| `previous` | Exact built-in `int` (not Boolean), 0 through 1,000,000,000 inclusive |
| `amounts` | Exact built-in `list` or `tuple`, at most 1,000 items |
| Each amount | Exact built-in `int` (not Boolean), 0 through 10,000 inclusive |
| Result | Exact integer equal to previous plus all amounts, at most 1,000,000,000 |
| Empty batch | Return previous unchanged in value |
| Invalid type | Raise `TypeError` |
| Out-of-range value, excess size or excessive result | Raise `ValueError` |
| Ownership | Do not mutate input, retain input in a global, read a changing global total or write external state |

These constraints are a deliberately narrow teaching contract, not universal production policy. Exact types avoid surprising subclass behavior in a beginner exercise; a real public interface may choose a broader protocol. A Boolean is an instance of `int` in Python, so `isinstance(value, int)` alone would accept it. The intended failure precedence is: previous type and range; collection type and size; all item types and ranges in traversal order; result cap last. Thus an invalid later item is reported before an excessive computed result. No silent coercion, truncation or filtering is permitted. State supplied by a caller is a snapshot; assume no concurrent mutation of the input during execution.

### 9.2 Plan before coding

For previous `10` and amounts `[2, 0, 3]`, the expected total is `10 + 2 + 0 + 3 = 15`. For a second independent call with previous `0` and `[4]`, the expected result is 4. If you use the result 15 as previous in that second call, the expected result is 19. The caller determines the meaning of continuity. On an invalid batch, the caller should keep its previous successful state, because no new state was returned.

Pseudocode:

```text
FUNCTION add_batch(previous, amounts)
    validate previous type and allowed interval
    validate collection type and maximum length
    total <- previous
    FOR each amount in amounts
        validate amount type and allowed interval
        total <- total + amount
    END FOR
    IF total exceeds result limit
        raise value error
    END IF
    RETURN total
END FUNCTION
```

Flowchart:

```text
Start
  |
Validate previous and batch -- invalid --> Raise error / stop
  | valid
Initialize total = previous
  |
  +--> Next item exists? -- no --> Check result cap
  |          | yes                     | pass      | fail
  |          v                         v           v
  |       Validate item             Return      Raise error / stop
  |          | invalid
  |          +-----------> Raise error / stop
  |          | valid
  |          v
  +------ Add item to total
```

Read the chart as a loop whose valid-item path adds the amount and returns to the next-item check; all error paths end that invocation. The code and pseudocode are authoritative for validation order.

Loop invariant: after processing the first `k` valid items, `total = previous + sum(amounts[0:k])` and the input sequence is unchanged by this function. Initially `k = 0` and the sum of zero items is zero. Each successful iteration adds precisely one valid item. The loop terminates after at most 1,000 iterations, or earlier with a rejection. The final cap is checked before returning. This reasoning covers both normal completion and no externally visible partial updates. The notation `amounts[0:k]` describes the prefix mathematically; the implementation does not create a slice on each iteration.

### 9.3 Complete implementation

**D14 — Validated, explicit state transition.** Save this block as `scope_batch.py` in a new disposable learning folder.

```python
def add_batch(previous, amounts):
    """Return a bounded total without changing caller-owned state.

    Accept exact integers and a list or tuple of nonnegative quantities.
    Raise TypeError for unsupported types and ValueError for bounds.
    """
    if type(previous) is not int:
        raise TypeError("previous must be an integer")
    if not 0 <= previous <= 1_000_000_000:
        raise ValueError("previous outside allowed range")
    if type(amounts) not in (list, tuple):
        raise TypeError("amounts must be a list or tuple")
    if len(amounts) > 1_000:
        raise ValueError("too many amounts")

    total = previous
    for amount in amounts:
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 <= amount <= 10_000:
            raise ValueError("amount outside allowed range")
        total += amount
    if total > 1_000_000_000:
        raise ValueError("result outside allowed range")
    return total


if __name__ == "__main__":
    print(add_batch(0, [5, 7]))
    print(add_batch(0, [3]))
    print(add_batch(12, [3]))
    print(add_batch(12, []))
```

Expected output:

```text
12
3
15
12
```

The main guard runs the demonstration when the script is executed directly, but not on an ordinary import. You do not need to implement packaging or advanced imports to complete this exercise. The body contains only local computation and validation. Integer addition is exact, so no floating-point rounding policy is needed. The numeric limits constrain resource usage for this exercise; they do not make this a general untrusted-input service.

Trace the call `add_batch(10, [2, 0, 3])`:

| Phase | Local total | Input sequence |
|---|---:|---|
| After initial validation | 10 | [2, 0, 3] |
| After 2 | 12 | [2, 0, 3] |
| After 0 | 12 | [2, 0, 3] |
| After 3 | 15 | [2, 0, 3] |
| After result validation | 15 returned | [2, 0, 3] |

### 9.4 Verification plan and execution

Write the expected values independently before running the code. The previous result and the input collection are separate observations; a correct numeric result alone does not prove the absence of mutation. Test at least these scenarios:

| Case | Previous | Batch | Expected |
|---|---:|---|---|
| Ordinary | 10 | [2, 0, 3] | 15 |
| Independent A | 0 | [5, 7] | 12 |
| Independent B | 0 | [3] | 3 |
| Continuation | 12 | [3] | 15 |
| Empty | 12 | [] | 12 |
| Exact result cap | 999999999 | [1] | 1000000000 |
| Over result cap | 1000000000 | [1] | ValueError |
| Boolean quantity | 0 | [True] | TypeError |
| Negative quantity | 0 | [-1] | ValueError |
| Invalid late item | 10 | [2, "bad"] | TypeError; input unchanged |

**D15 — Guided regression checks.** Save as `check_scope_batch.py` next to the file from D14. The checks use explicit failures so they are not removed by Python's optimization flag. This is a small executable verification script, not a replacement for a test framework.

```python
from scope_batch import add_batch


def check(condition, label):
    if not condition:
        raise AssertionError(label)


def expect_error(error_type, previous, amounts):
    try:
        add_batch(previous, amounts)
    except error_type:
        return
    raise AssertionError("expected rejection")


for previous, amounts, expected in [
    (10, [2, 0, 3], 15),
    (0, [5, 7], 12),
    (0, [3], 3),
    (12, [3], 15),
    (12, [], 12),
    (0, (10_000,), 10_000),
    (999_999_999, [1], 1_000_000_000),
    (0, [10_000] * 1_000, 10_000_000),
]:
    before = list(amounts)
    result = add_batch(previous, amounts)
    check(type(result) is int and result == expected, "incorrect total")
    check(list(amounts) == before, "input was changed")

for error_type, previous, amounts in [
    (TypeError, True, []),
    (TypeError, 0, [True]),
    (TypeError, 0, [1.5]),
    (TypeError, 0, "12"),
    (ValueError, -1, []),
    (ValueError, 1_000_000_001, []),
    (ValueError, 0, [-1]),
    (ValueError, 0, [10_001]),
    (ValueError, 0, [0] * 1_001),
    (ValueError, 1_000_000_000, [1]),
]:
    expect_error(error_type, previous, amounts)

state = 10
invalid = [2, "bad"]
try:
    state = add_batch(state, invalid)
except TypeError:
    pass
else:
    raise AssertionError("invalid batch accepted")
check(state == 10 and invalid == [2, "bad"], "failed call changed state")

shared = [5, 7]
check(add_batch(0, shared) == 12, "first independent call")
check(add_batch(0, [3]) == 3, "second independent call")
check(add_batch(0, shared) == 12, "replay changed result")
check(shared == [5, 7], "replay changed input")
print("All guided checks passed")
```

Expected output:

```text
All guided checks passed
```

Run these commands in the directory containing both scratch files (use your actual interpreter command if it differs):

```bash
python --version
python scope_batch.py
python check_scope_batch.py
```

The assignment `state = add_batch(state, invalid)` evaluates the right side first. If the function raises, the caller's assignment does not occur. That does not in general roll back side effects that happened before a failure; the reason this example retains its state and input is that the implementation does not mutate them. In a stateful database operation, rollback is a separate transactional concern.

### 9.5 Acceptance and evidence

You pass the guided task when you can trace both independent batches, explain why the original global implementation returns 15 for B, and demonstrate the corrected result of 3. Record the two scripts, actual interpreter version, test results, predicted versus observed output, and evidence that inputs remained unchanged after successful and rejected calls. Do not edit expected values to accommodate a broken implementation. If an error appears, keep the failing case, diagnose it, correct the implementation and rerun all checks.

## 10. Independent programming exercises (no worked solutions)

Complete these without copying D14. Write the input/output contract, pseudocode, a trace and expected results before writing code. Use synthetic data only. For each exercise add one original boundary case and one rejected-input case, record results and explain a design trade-off.

### Exercise A — Independent request counters

An old counter accumulates all lengths globally. Implement a function that accepts an explicit previous count and a list of nonempty string event labels, then returns the new count without mutation. Exact nonnegative integer previous count; exact list of at most 20 labels; exact strings of length 1–20. Reject incorrect types with TypeError and out-of-range values/lengths with ValueError. Limit previous and result to 100. Demonstrate `0, ["open", "close"] -> 2`; `0, ["open"] -> 1`; `2, [] -> 2`; `99, ["a", "b"]` rejected. Demonstrate interleaved calls for two independent streams. Explain why a local count can still be wrong if initialized from a hidden global.

### Exercise B — Batch maximum without hidden state

Implement `update_max(previous, readings)` where previous is either `None` or an exact integer between -100 and 100, and readings is an exact list of up to 20 integers in the same interval. Return the largest of all supplied values and previous, or `None` if neither exists. Use TypeError for invalid types and ValueError for invalid ranges/size. Do not modify the list. Expected: `None, [-9, -2] -> -2`; `None, [] -> None`; `0, [-9] -> 0`; `4, [1, 5] -> 5`. Reject `[True]`. Demonstrate that two unrelated calls do not preserve each other's maximum. The challenge is to avoid an incorrect zero default for negative readings.

### Exercise C — Object lifetime and retention

Build a function that creates and returns a new list of synthetic integer readings. Call twice and retain both returned objects, then create a second name for the first object. Predict identity comparisons, delete one binding, mutate through the alias and prove the second list is unaffected. Define a separate explicit history list of at most three retained batches; design a policy that rejects a fourth without modifying the existing history. Show which references disappear when you clear the history and which still exist through other names. Do not attempt to prove exact garbage-collection timing using memory addresses or process memory readings.

### Exercise D — A failed state transition must not leak partial results

Design a function that takes an explicit prior number of accepted records and a list of synthetic record statuses. Accept only exact strings `accepted` or `rejected`; exact integer prior in 0–100; at most 20 statuses. Return the prior plus the number accepted, bounded at 100. Invalid types raise TypeError; invalid statuses, size or range raise ValueError. Expected `3, ["accepted", "rejected"] -> 4`; `3, [] -> 3`; `0, ["accepted", "unknown"]` rejected with unchanged inputs and caller binding. Show a successful call after failure. Then design a test that would catch an implementation using a global accumulator. Justify the test order and document the intended behavior on invalid input.

## 11. Debugging scope and state defects systematically

Start with the smallest call sequence that reproduces the problem. An isolated test may pass even when a second call fails. Inspect the code's state dependencies rather than adding an arbitrary reset. List the input bindings, local accumulators, module names read or written, objects mutated, and results returned. Trace state after both successful and failed calls. When printing diagnostics use only synthetic or redacted data; never print real secrets or full customer records to debug ownership.

| Symptom | Likely cause | Investigation and repair |
|---|---|---|
| Second call includes first call | Module accumulator or retained shared input | Compare fresh versus repeated calls; pass state explicitly |
| Same input produces different output | Changing hidden configuration | Identify dependencies; pass configuration when variation is intended |
| Local variable read before assignment | Conditional or loop path left binding unset | Trace all paths; initialize or reject missing input |
| Module object changes without `global` | Mutation through shared reference | Inspect item/attribute updates and mutating calls; document or remove mutation |
| Memory grows with batches | Retained history/cache references or other allocation behavior | Inspect ownership and retention, measure rather than infer from scope |
| Caller total unchanged after success | Returned state discarded | Assign returned result intentionally |
| Failure leaves partially changed list | In-place work before validation | Define failure atomicity contract; stage local changes or validate first |

**D16 — Diagnose order-dependent testing.**

```python
seen = []

def remember(value):
    seen.append(value)
    return len(seen)

print(remember("x"))
print(remember("y"))
seen.clear()
print(remember("y"))
```

Expected output:

```text
1
2
1
```

A test expecting `remember("y") == 1` succeeds if it runs first or after a reset; it fails after `remember("x")`. Clearing in a test fixture can be appropriate for deliberately stateful code, but it cannot prove the function is independent when the real application does not perform that reset. Change the design if independent behavior is the requirement. For deliberately stateful code, test initialization, transitions, failure behavior and cleanup separately.

When investigating an unfamiliar module, first identify which component should own each piece of state. A global declaration is a clue, not the only cause. Avoid editing `globals()` or manipulating frame internals as a repair. A clean explicit interface makes the error easier to reproduce and the corrected behavior easier to test.

## 12. Engineering trade-offs, complexity and real-world applications

### 12.1 Cost of explicit state

For `add_batch`, let `n` be the number of amounts. The input size check and previous validation take constant work for the bounded built-in types. The loop processes each item once, and the final check and return are constant work under the declared integer limits. Time complexity is O(n); auxiliary space is O(1) because only a fixed number of bindings and bounded-size integer objects are needed at once, excluding caller-owned input and returned result. The numeric bounds matter: Python integers have arbitrary precision, so addition of unbounded integers is not universally constant-cost. The total during processing is at most 1,010,000,000, even before the final cap check, by the input limits. The test harness's `list(amounts)` copies are O(n) extra memory; they are not part of the implementation. No benchmark is implied by these asymptotic estimates.

Explicit state passing does not require copying every object. Passing a reference to a large mutable dictionary is cheap relative to copying the dictionary, but the callee may alter the shared object. Copying the outer container costs additional time and memory proportional to its size and may preserve nested aliases. A new integer state is easy to return; a large structured state may justify controlled mutation, persistent structures or a state store. Choose ownership and correctness first, then measure if copying becomes a bottleneck.

### 12.2 Real engineering scenarios

| Discipline | Hidden-state failure example | Better boundary |
|---|---|---|
| Software engineering | One unit test changes defaults for another | Explicit test inputs and independent setup |
| Data engineering | Batch total or deduplication state leaks across partitions | Per-partition state, intentional checkpoint/reconciliation policy |
| Backend engineering | Module list accumulates request-specific data | Request-owned state; authorized durable store where needed |
| DevOps | One automation run reuses counters from a previous target | Explicit run context and structured results |
| ML engineering | Evaluation totals accidentally combine separate datasets | Per-evaluation accumulators with dataset and run identity |
| MLOps | Metrics or model versions mixed between runs | Explicit run metadata and tracked lifecycle |
| Generative AI | User conversation history mixed with another session | Authorized session-specific state and bounded retention |
| Agent engineering | An agent step reuses another task's working context | Explicit task state and controlled transition contracts |
| AI infrastructure | Per-worker counter interpreted as fleet-wide total | Appropriate aggregate metrics and distributed coordination |

These are architecture examples, not implementations. In production, explicit state is necessary for reasoning about isolation but not sufficient for access control, persistence, synchronization, transactional integrity, privacy or reliable distributed accounting. A model loaded globally as a reusable worker resource may be a valid design with documented lifecycle; a global tenant-specific prompt buffer is a different ownership problem. Use state only as widely as the requirements justify.

## 13. Practical execution, safety and independent AI verification

Use a local disposable folder and synthetic integer quantities. Python 3.12 is the teaching baseline. The examples use ordinary language features and built-in types; no package installation or credentials are required. On Windows, the interpreter command may be `py -3.12`; on Linux or macOS it may be `python3.12`. Check the actual installed version before running. Do not claim runtime compatibility merely because a script parses. No real files other than your local scratch scripts and evidence are needed. Avoid running unfamiliar code in an existing business repository. Resource bounds in the guided function do not authorize accepting arbitrary remote traffic or evaluating untrusted Python expressions.

If using an AI coding assistant, first solve the core refactoring and design the test table independently. Ask the assistant to review whether its proposed function depends on hidden state, not to replace your reasoning. Read each line and predict output before executing it. Reject claims that a function is stateless just because the word `global` is absent; look for container mutation, retained references and default values. Verify imports and interpreter behavior rather than assuming the assistant executed code.

Suggested independent failure drills: introduce one defect at a time into a disposable copy of the guided function, such as ignoring `previous`, accepting `True`, mutating an input list or retaining a previous result in a module counter. Predict which existing check should fail; run it; restore the original and rerun. If a mutant survives, add an independent test with a predeclared expected result. Do not weaken tests, remove cases, or use fabricated pass logs. Keep an unseen variation for a final no-AI implementation. A passing regression suite is evidence about its tested cases, not proof against every conceivable error.

Evidence record (fill with actual observations):

| Field | Learner entry |
|---|---|
| Interpreter and OS | |
| Script paths and revision | |
| Predicted versus observed outputs | |
| Normal, empty, boundary and invalid cases | |
| Repeated-call / reversed-order checks | |
| Input snapshot before and after failure | |
| Independently introduced defect and detecting test | |
| AI use, if any, and independent verification | |
| Residual uncertainties and remediation | |

## 14. Module project integration

The module project `Projects/01-reusable-business-rule-function-library.md` will integrate documented functions, explicit contracts, composition and independent verification. This lesson contributes the removal of hidden global accumulators and clear state ownership. The following is a design preparation exercise, not an implementation of that repository.

Select one proposed rule (quantity summary, eligibility count or validation result). Write a short state contract naming the owner, lifetime, allowed changes, result and failure behavior. Identify whether the rule must remember past calls at all. For a rule that truly accumulates, pass the previous state explicitly and return the updated value. For an independent rule, initialize local state every time. Keep caller orchestration separate from the core calculation and preserve independent input fixtures. Document deliberate mutations if needed. Later, the module project will use independent tests to establish repeated-call agreement, unchanged inputs where promised, boundary behavior and an unseen rule implementation. Do not claim project acceptance from this lesson alone.

A simple contract record might read: owner = caller's batch context; lifetime = until the caller discards or persists the result; state = nonnegative integer total; transition = add validated batch; failure = reject without changing input or caller-owned total; scope = local calculation; persistence = none. This is enough to explain the design without introducing classes, frameworks or cloud infrastructure prematurely.

## 15. Knowledge check and mastery gate

Answer before reading the checkpoints below:

1. What is the difference between scope, namespace and object lifetime?
2. Does each ordinary function call create a new function object? What does it create instead?
3. Why does rebinding an integer parameter not change the caller's name?
4. Why can a function read a module-level name without `global`?
5. Why can a function mutate a global list without declaring the name global?
6. Why can reading a conditionally assigned name raise `UnboundLocalError`?
7. Does a normal `if` statement create a new local scope?
8. A function returns a local list. Can the list survive the function? Explain.
9. Does deleting one alias guarantee that its object has been collected?
10. Why is resetting a global total before each call weaker than using a local accumulator for independent requests?
11. How does explicit state passing support both independent and cumulative calls?
12. Why does explicit state passing not automatically guarantee thread safety or authorization?
13. What happens to the caller's assignment when the right side raises? What about side effects already performed?
14. What time and auxiliary-space assumptions make the guided loop linear-time and constant-space?

Checkpoints: (1) visibility, name organization and existence differ; (2) a new invocation context, not a newly defined function object; (3) independent bindings; (4) ordinary lookup when no competing local binding exists; (5) object mutation is not rebinding the bare name; (6) the name is local but not initialized on that path; (7) no; (8) a returned reference can retain the object; (9) no, other references and collection timing matter; (10) reset retains shared ownership and possible interleaving; (11) caller selects previous total; (12) aliases, external dependencies and concurrency contracts remain; (13) assignment does not occur, prior side effects are not automatically undone; (14) one traversal and bounded-size integer operations, no input copy in implementation.

Provisional mastery rubric (lesson-level practice, not an approved stage freeze rule): explain at least 12 of 14 questions correctly without notes, including questions 5, 8, 9, 11 and 13; pass every guided critical case; independently implement Exercise A or D and one of B or C; demonstrate order-independence, failure isolation and a newly chosen boundary test; reproduce and repair one defect without AI. Do not progress on the basis of a percentage if you cannot explain a critical ownership or lifetime issue. Remediate by drawing references, tracing two calls, and rerunning the relevant tests. Record actual results, not a retrospective assertion of mastery.

## 16. Summary and subsequent learning requirements

Scope determines where a name can be referred to directly; a binding connects a name to an object; object lifetime depends on reachability and runtime behavior, not indentation or the end of a call alone. Ordinary function invocations have separate local contexts, but references can point to shared objects. Global names belong to a module; rebinding one from a function requires the appropriate declaration, while mutating an object through a global reference does not. Hidden mutable state can contaminate repeated calls and make tests dependent on order. Prefer an explicit ownership model and test the transitions, including failures. Use globals deliberately for stable definitions or properly managed shared resources, not as accidental request storage.

This concludes the study material for Module 04 position 06; your mastery remains to be demonstrated. The next scheduled lesson is `07-legb-namespaces-and-name-resolution.md`, which explains ordinary local, enclosing, global and built-in resolution, shadowing and the limits of the simplified LEGB model. Closures and `nonlocal` follow in the same subcategory. Do not move on until you can independently explain why the corrected batch function produces 12 and 3 for independent inputs, and why a returned local object may still exist after its name is no longer visible.
