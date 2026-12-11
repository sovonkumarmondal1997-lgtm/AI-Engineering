# 03 — Try, Except, Else, Finally, and Raise

> **Lesson:** 06.03 · SC01 — Error Taxonomy and Exception Handling  
> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 06-Exceptions-Validation-and-Resource-Management  
> **Teaching baseline:** Python 3.13; standard library only.  
> **Estimated study time:** 3–4 hours, including independent practice; extend according to mastery.

## 1. Purpose and learning outcomes

File 01 established the difference between valid data and data that violates a contract. File 02 taught you to diagnose syntax failures, exceptions and incorrect results. In this lesson you will learn how to deliberately control what happens when an operation succeeds or fails. A reliable application must do more than avoid crashing: it must preserve correct results, report meaningful failures and release what it owns.

Consider a program that reads the quantity of an order, validates it, computes a total and releases a temporary processing slot. Invalid input is expected occasionally. A defect in the total calculation is different: hiding it as invalid input would prevent engineers from detecting a real problem. Regardless of the outcome, the acquired slot must become available again. Python supplies complementary statements for these distinct responsibilities.

After studying this file you should be able to:

- Explain and implement `try`, `except`, `else`, `finally` and `raise`, including a bare `raise`.
- Predict which statements execute, which are skipped, and what reaches the caller on each path.
- Use multiple exception handlers, grouped types and a narrow protected region; distinguish expected failures from defects.
- Explain why a successful `except` does not cause the same statement's `else` to execute, and why an `else` failure is not caught by its preceding handlers.
- Raise appropriate exceptions for violated preconditions, re-raise an active exception, and preserve useful diagnostics.
- Demonstrate cleanup after normal completion, rejection, return, unexpected exceptions and loop control; explain limitations when cleanup itself fails or the process stops abruptly.
- Verify observable state, exception types, messages and execution order rather than assuming that no crash means success.

### 1.1 Curriculum boundaries

This is the control-flow foundation for File 04 (exception hierarchy, catch ordering and cleanup ownership), File 06 (chaining, notes and custom exceptions), File 05 (file handles and the `with` statement), and Files 07–08 (validation/recovery policies and assertions). Only the minimum exception-class relationship and resource-lifetime concepts needed to explain the statements are introduced here. Full exception hierarchy, chaining controls, context-manager protocols, concurrency, ExceptionGroup and `except*` (available since 3.11), production retry mechanisms, logging configuration and formal test frameworks are deferred to their designated lessons. Module 07 will use this knowledge in CLI and data-file processing; Module 12 owns custom context managers, Module 18 production habits, Module 09 systematic testing and Module 27 CPython internals.

## 2. Prerequisites and entry diagnostic

| Prior knowledge | Entry check | Remediation |
|---|---|---|
| Computer Fundamentals | Save and execute a script from the terminal; explain a process vs a file | Review terminal and process basics |
| C01 computational thinking | State a precondition and expected postcondition | Revisit requirements and dry runs |
| C01 core Python | Convert `"7"` to an integer; explain `None`, `bool`, strings and lists | Revisit types and conversion |
| C01 control flow | Explain `if`, `for`, `break`, `continue` | Trace one three-iteration loop |
| C01 functions | Explain `return`, local names, caller, mutable dictionary/list arguments | Review function calls and object sharing |
| 06.01 | Explain why `int("bad")` raises `ValueError`; why a parser must not silently return zero | Reproduce the quantity validation contract |
| 06.02 | Read a two-function traceback and identify the failing operation | Reproduce the nested failure and trace it |

Before advancing, predict `int("7")`, `int("bad")`, `10 / 0`, and the result of a function that executes `return 4` before a print statement. Expected cues: integer 7, `ValueError`, `ZeroDivisionError`, and 4 without executing the subsequent print. Explain why the second and third cases differ from a missing colon in a source file. If you cannot, review the specific prerequisite before continuing. Prior lesson generation does not establish your mastery.

## 3. Learning method and safe environment

Use a private scratch directory outside the canonical curriculum tree, an ordinary account and a local Python interpreter. Run `python --version` and, if necessary, `python -c "import sys; print(sys.executable)"`. Use `python3` or `py -3.13` in place of `python` if that is how your chosen interpreter is invoked. No external packages, credentials, network access, GPU, databases or real data are required. The only temporary files you need are the scripts you create for the exercises. Never overwrite existing work. Keep intentionally defective scripts separate from functioning ones.

Every fenced Python block marked `# run:` is a complete script; save it under its indicated scratch filename and run `python filename.py`. The integrated lab's test script imports its companion file; save both in the same scratch directory. Fenced text blocks are syntax diagrams or expected output, not programs. Predict each output before running. Expected results describe the contract, not your observed execution. Record actual results separately. Traceback locations and built-in messages can differ by interpreter or environment. Compare stable exception categories and authored messages rather than exact entire tracebacks.

For each demonstration: predict → execute → compare → explain → change one input → test a failure → record the result. For independent exercises: write requirements and cases first, implement without AI, check the results, then review. Use only the tiny fixtures described below. Use a five-second per-script study timeout after interpreter start (not a measured performance guarantee); interrupt with Ctrl+C if something unexpectedly keeps running. No deliberate termination of a real process, denial of service, real file corruption or permission changes are required. Preserve only sanitized evidence; remove only your own temporary files when finished.

## 4. Mental model: control flow under failure

### 4.1 Vocabulary

| Term | Meaning |
|---|---|
| Protected region | The statements in a `try` suite whose raised exceptions are eligible for that statement's `except` handlers |
| Clause / suite | A clause begins with a keyword and colon; its suite is the associated indented body |
| Handler | A suite selected when an exception matches an `except` clause |
| Matching | A raised exception's type is the named type or one derived from it (details in File 04) |
| Normal fall-through | Execution reaches the end of the suite without an escaping exception or a control transfer out of the suite |
| Propagation | An exception travels outward when no applicable handler resolves it |
| Active exception | The exception currently being handled; a bare `raise` re-raises it |
| Cleanup | Release or restore an acquired resource or temporary state before leaving a scope |
| Recovery | A contract-permitted response to a failure, such as reporting rejection and accepting another request |
| Pending outcome | A useful mental model for an exception, return value or loop transfer awaiting cleanup before it leaves the construct |

The `try` keyword does not make invalid syntax legal and does not retry operations. It gives runtime control flow an additional route. A raised exception interrupts the failing expression; remaining statements in the protected suite are skipped. Assignments and side effects that already completed remain in place. Python does not roll back an order, file or database simply because an exception occurred.

For ordinary synchronous code, think of the interpreter as tracking execution locations, active exception handlers and the reason execution is leaving a block. When a function fails, control can leave its frame and reach a suitable handler in a caller. During that process Python performs applicable cleanup constructs. This is often called stack unwinding. The diagram is a language-level model, not a claim about CPU interrupts, CPython bytecode layout or an implementation-specific exception table.

### 4.2 Clause structure and permitted forms

```text
try:
    operation
except SomeError:
    handle_that_error
except AnotherError as problem:
    handle_another_error
else:
    success_only_action
finally:
    cleanup_action
```

This is schematic syntax. `SomeError` and `AnotherError` stand for real exception classes. `try` and its associated clause headers align at the same indentation; each has a colon and body. The standard ordinary forms are `try/except`, `try/except/else`, `try/except/finally`, `try/except/else/finally`, and `try/finally`. Multiple ordinary `except` clauses are allowed. `else` requires at least one `except` in the ordinary forms; `try` by itself is incomplete. In `try/finally` there is no handler to absorb an exception. `except*` is deliberately outside this lesson.

```text
Enter try suite
   |
   +-- fall through normally --> else (if present)
   |
   +-- raised exception ------> first matching except, if any
   |                             | no match: exception remains pending
   |
   +-- return/break/continue leaving try --> skip else
                                 |
                after selected path, including any new failure
                                 v
                      finally (if present)
                                 |
              normal continuation / return / loop transfer / raise
```

If `finally` changes the outgoing outcome, the last line changes too; Section 9 explains how. A matching handler that completes normally permits continuation after the construct, but its success does not retroactively make the original `try` fall through normally. `else` is not the equivalent of `if not error_message`.

## 5. Try and except — protecting the right operation

### 5.1 First guided example: conversion

`int(raw)` converts permitted integer text into a Python integer. For invalid text, such as `"bad"`, conversion raises `ValueError`; for `None`, it raises `TypeError`. A caller that knows text is the input can catch just the expected conversion error. This demonstration deliberately uses only strings.

```python
# run: conversion_flow.py
for raw in ("7", "bad", "0"):
    print("start")
    try:
        quantity = int(raw)
        print("converted:", quantity)
    except ValueError:
        print("quantity must be a whole number")
    print("after")
```

Expected output:

```text
start
converted: 7
after
start
quantity must be a whole number
after
start
converted: 0
after
```

Walkthrough: `int("7")` returns 7, so the assignment completes and the handler is skipped. When `int("bad")` raises, the new assignment does not happen, the conversion-success print is skipped, the handler prints a fixed remedy, and execution reaches `after`. A subtle point: because this is a loop, `quantity` still refers to the earlier successful value at the time of the failed assignment. It is unsafe to use it after the handler as though conversion succeeded. The final iteration succeeds again. Moving the success print into `else` (Section 6) is preferable because only conversion then belongs to the protected region.

### 5.2 Multiple handlers and exception objects

Handlers are considered in source order. Ordinary `except` selects the first matching clause, not every matching clause. If the exception is a more specific kind of a named type, it matches that type too. File 04 will explain hierarchy in detail. For now, use distinct expected types rather than catch everything.

```python
# run: multiple_handlers.py
for raw in ("9", "bad", None):
    try:
        quantity = int(raw)
    except ValueError as problem:
        print(type(problem).__name__, "quantity must be integer text")
    except TypeError as problem:
        print(type(problem).__name__, "quantity must be supplied")
    else:
        print("accepted:", quantity)
```

Expected output:

```text
accepted: 9
ValueError quantity must be integer text
TypeError quantity must be supplied
```

`as problem` binds the exception object while the handler runs. `type(problem).__name__` is the class name, while `str(problem)` is its string representation, which may contain details you should not expose. The messages printed here are authored, stable and do not echo raw input. Python clears the handler's `as` target when the handler exits; this name is not a persistent diagnostic variable. If you need information later, record a sanitized category rather than retaining the entire exception object and its traceback (which can retain references to local state).

If both failure types have the same legitimate response, use `except (ValueError, TypeError):` rather than duplicating code. The parentheses make a tuple of exception types. Do not write `except ValueError or TypeError:`; that is a Boolean expression, not a list of alternatives. An `except` without a type can catch even termination-related exceptions; do not use it for ordinary recovery. An `except Exception` is also usually too broad for a parser: a programming bug can be mislabeled as input error. Do not catch `BaseException` for routine failures. Use the smallest known type and scope, and allow unrecognized failures to propagate.

### 5.3 Why narrow scope matters

Suppose conversion and calculation each can raise a `ValueError`. The type alone cannot tell you which operation failed. If both are under `except ValueError:`, an arithmetic/configuration failure can be mistaken for invalid quantity. Draw the protected boundary around the operation you are prepared to recover from. Use a separate `try` only if a different operation has its own documented recovery policy.

## 6. Else — work that requires success

`else` runs on fall-through from the protected suite. If that suite exits by raising an exception to its handlers, or returns or transfers loop control out of the suite, `else` does not run. An exception caught and resolved *inside* a nested statement in the try suite does not prevent outer fall-through. The rule is about the outer suite's completion, not whether any exception ever occurred in a called function. Exceptions raised in `else` are outside the preceding handlers' protected region; they can propagate or be handled by an enclosing construct.

```python
# run: else_scope.py
def calculate_total(quantity, price):
    if price <= 0:
        raise ValueError("price must be positive")
    return quantity * price


def show_order(raw, price):
    try:
        quantity = int(raw)
    except ValueError:
        print("rejected: quantity must be integer text")
    else:
        print("converted")
        print("total:", calculate_total(quantity, price))


for raw, price in (("2", 12), ("bad", 12), ("2", 0)):
    try:
        show_order(raw, price)
    except ValueError as problem:
        print("caller saw:", str(problem))
```

Expected output:

```text
converted
total: 24
rejected: quantity must be integer text
converted
caller saw: price must be positive
```

Here `price` is a trusted integer fixture, and the calculation is simplified; this is not yet the complete validated lab. The outer `except` is a diagnostic demonstration, not a production handler that blindly exposes all exception messages. Trace each input:

| Case | Protected conversion | Handler | Success branch | Caller |
|---|---|---|---|---|
| `"2", 12` | 2 | skipped | total 24 | normal |
| `"bad", 12` | raises | rejection | skipped | normal after recovery |
| `"2", 0` | 2 | skipped | raises | receives `ValueError` |

The last `print("total:", ...)` produces no partial total line because its arguments must be evaluated before that call begins. The already printed `converted` remains. Change `price` to 1 and predict the result. Then temporarily move the calculation into the protected suite in a separate copy: explain why its `ValueError` now follows the wrong recovery route. Restore the original. This is an example of a semantic bug that can run without an uncaught exception.

## 7. Raise — signal a failure deliberately

### 7.1 Raising a new exception

`raise ValueError("quantity must be between 0 and 1000")` constructs and raises an exception object, rather than returning a string. A function call that raises does not return its normal value. A bare class such as `raise ValueError` is also legal (Python instantiates it without arguments), but a useful message is generally better. Raising a non-exception object is invalid and produces a `TypeError`. For input contracts, use `TypeError` for the wrong type and `ValueError` for an unacceptable value of the intended type. This is the convention used in File 01, not a requirement to replace every library's error contract.

```python
# run: raise_contract.py
def validate_quantity(quantity):
    if type(quantity) is not int:
        raise TypeError("quantity must be an integer")
    if not 0 <= quantity <= 1000:
        raise ValueError("quantity must be between 0 and 1000")
    return quantity


for quantity in (0, 1000, -1, True, 1001):
    try:
        result = validate_quantity(quantity)
    except (TypeError, ValueError) as problem:
        print(type(problem).__name__, str(problem))
    else:
        print("accepted:", result)
```

Expected output:

```text
accepted: 0
accepted: 1000
ValueError quantity must be between 0 and 1000
TypeError quantity must be an integer
ValueError quantity must be between 0 and 1000
```

The exact built-in `int` check is intentional: `bool` is related to `int` and would pass an `isinstance(quantity, int)` check. This lesson's domain forbids booleans; other applications may have different policies. Here `str(problem)` is safe for the known authored messages, not for arbitrary library failures. No validation uses `assert`; required checks must continue to execute in optimized Python (File 08 expands this).

### 7.2 Re-raising the active exception

Sometimes a layer can record a useful fact but cannot decide how to recover. Use `raise` with no expression while handling the exception to send it onward. A bare `raise` outside an active handling context produces `RuntimeError`. `raise problem` explicitly raises an object and introduces a new raise location in the traceback; prefer bare `raise` when simply propagating the current exception. Raising a new exception for translation may preserve context automatically; File 06 owns explicit chaining and public error hierarchies.

```python
# run: reraise_flow.py
def read_quantity():
    raise ValueError("quantity must be integer text")


def process_quantity():
    try:
        read_quantity()
    except ValueError:
        print("processing recorded rejection")
        raise
    print("unreachable on this path")


try:
    process_quantity()
except ValueError as problem:
    print("caller received:", str(problem))

try:
    raise
except RuntimeError:
    print("no active exception")
```

Expected output:

```text
processing recorded rejection
caller received: quantity must be integer text
no active exception
```

The inner handler executes, but re-raising means it does not resolve the failure. The next print in that function is skipped. The outer handler owns the demonstration's recovery. In a real library, report only when the layer owns that responsibility; logging the same event at every call level can duplicate diagnostics. A bare `raise` is not a retry, a new default result or a signal to resume execution at the failed line.

## 8. Finally — deterministic cleanup on ordinary control flow

### 8.1 Why cleanup is separate from recovery

Imagine a temporary processing slot or an open handle. Acquisition makes a resource unavailable to others or consumes a finite system capability. Cleanup releases the acquired resource or restores its state. Recovery decides what to do about the failed operation. You can release a handle even when you cannot recover from the failure. You can also handle a failure without needing any resource cleanup (pure arithmetic, for example).

A `finally` clause executes as control leaves its associated construct under ordinary Python control flow, including on normal fall-through, a handled or escaping exception, `return` and loop transfers. It runs after the chosen handler or success suite, not before. If it finishes normally, the pending outcome continues. It is not a transaction, process supervisor or power-loss protection. An abrupt interpreter/OS termination, power loss or failure inside cleanup itself can prevent completion. Avoid a blocking or unbounded cleanup step.

Acquire a single resource before entering the protected construct if acquisition itself can fail and no cleanup is owed when it fails. For a successful acquisition, immediately enter the cleanup-protected region. Partial acquisition must be handled by the owner/acquisition API; multiple-resource management is deferred. Never blindly release something not acquired by your code.

### 8.2 Trace all four paths

```python
# run: full_flow.py
def trace(raw, fail_on_success=False):
    print("try")
    try:
        number = int(raw)
    except ValueError:
        print("except")
    else:
        print("else")
        if fail_on_success:
            raise ValueError("success action failed")
        print("value:", number)
    finally:
        print("finally")
    print("after")


for raw, fail in (("7", False), ("bad", False),
                  (None, False), ("7", True)):
    print("case")
    try:
        trace(raw, fail)
    except (TypeError, ValueError) as problem:
        print("outer:", type(problem).__name__)
```

Expected output:

```text
case
try
else
value: 7
finally
after
case
try
except
finally
after
case
try
finally
outer: TypeError
case
try
else
finally
outer: ValueError
```

| Case | Order excluding case marker | Outcome |
|---|---|---|
| Valid | try → else → value → finally → after | Normal continuation |
| Invalid text | try → except → finally → after | Handled rejection |
| Wrong type | try → finally → outer | Unmatched exception propagated |
| Failure in else | try → else → finally → outer | New failure propagated |

The `finally` print is a trace marker, not proof that a real resource was released. To prove cleanup, inspect the resource state or an independent cleanup counter. A handler failure behaves similarly to an else failure: the same sibling handlers do not catch it; the cleanup still runs before an outer handler sees the failure.

### 8.3 Minimal real cleanup preview: an in-memory text handle

The standard-library `io.StringIO` provides a file-like text stream in memory. You do not need filesystem access for this preview. A stream has a `closed` property that can be inspected after release. Its `.read()` returns text from its current position; `.close()` closes it. In File 05 you will work with actual file handles and `with`. Here the caller owns the stream; `consume` borrows it, so only the owner closes it.

```python
# run: stream_cleanup.py
from io import StringIO


def consume(stream, fail):
    text = stream.read()
    if fail:
        raise RuntimeError("injected processing failure")
    return len(text)


for fail in (False, True):
    stream = StringIO("abc")
    try:
        try:
            print("length:", consume(stream, fail))
        finally:
            stream.close()
    except RuntimeError:
        if not stream.closed:
            raise AssertionError("stream was not closed before propagation")
        print("processing failed")
    print("closed:", stream.closed)
```

Expected output:

```text
length: 3
closed: True
processing failed
closed: True
```

This controlled failure is deliberately handled by the outer try in the script that owns the stream; a library should not absorb every `RuntimeError` indiscriminately. The inner try/finally has no handler: it closes the stream before a failure can reach the outer handler. If `consume` returns, the caller prints the length; if it raises, the print call does not happen. Both cases close the stream. This checks actual closure for this specific in-memory resource; it does not establish file-system durability, transaction rollback or network cleanup. Do not extrapolate to all resource types. In independent practice, place ownership in a function that returns a value or lets a failure escape, and prove the stream is closed from its caller (Exercise C).

## 9. Control transfers and failures in cleanup

### 9.1 Return from try still runs finally

```python
# run: return_flow.py
def choose(events):
    try:
        events.append("try")
        return 7
    except ValueError:
        events.append("except")
    else:
        events.append("else")
    finally:
        events.append("finally")


events = []
print("result:", choose(events))
print(events)
```

Expected output:

```text
result: 7
['try', 'finally']
```

The return expression is evaluated before cleanup; if cleanup completes normally, that return takes effect. No `else` because the function leaves the try suite by returning. A mutable object selected for return is not automatically copied: if cleanup mutates that object, the caller may observe the mutation. Avoid such hidden coupling. Do not put a success return in `finally`.

### 9.2 Break and continue from try

```python
# run: loop_flow.py
for number in (1, 2, 3):
    try:
        print("try", number)
        if number == 1:
            continue
        if number == 3:
            break
    except ValueError:
        print("except")
    else:
        print("else", number)
    finally:
        print("finally", number)
    print("after", number)
print("done")
```

Expected output:

```text
try 1
finally 1
try 2
else 2
finally 2
after 2
try 3
finally 3
done
```

When `continue` transfers control to the loop's next iteration or `break` leaves the loop, cleanup precedes that transfer. `else` is skipped on those paths. For 2, there is normal fall-through, so the else and subsequent print run. These are transfers out of the try suite, not a warning about `break` or `continue` in try. If a loop is nested entirely inside a try suite and a break only leaves that inner loop, the outer try can still fall through normally.

### 9.3 Dangerous transfers out of finally (intentional anti-patterns)

**Demonstration only, do not reuse in real implementations.** In the Python 3.13 baseline, a `return`, `break` or `continue` that exits a `finally` suite can discard a pending exception or replace an earlier outgoing transfer. CPython 3.14 emits a compile-time `SyntaxWarning` for transfers out of finally; another conforming implementation may reject them. These examples illustrate 3.13 behavior; do not silence warnings or change interpreter settings to accept them. If your interpreter rejects the script, record the version and explain the documented 3.13 trace without running it. A break in a loop wholly inside finally does not exit the cleanup suite and is a different case.

```python
# run: finally_bad.py (intentional suppression; Python 3.13 demonstration)
def bad_return():
    try:
        raise ValueError("invalid data")
    finally:
        return 0


def override_return():
    try:
        return 7
    finally:
        return 9


print("suppressed:", bad_return())
print("overridden:", override_return())
for n in (1, 2):
    try:
        raise ValueError("invalid data")
    finally:
        break
print("break swallowed failure")
for n in (1, 2):
    try:
        raise ValueError("invalid data")
    finally:
        continue
print("continue swallowed failure")
```

Expected Python 3.13 output:

```text
suppressed: 0
overridden: 9
break swallowed failure
continue swallowed failure
```

The caller sees 0 instead of the pending `ValueError`, and 9 instead of the earlier 7. Both loops appear to complete without reporting failure. These are dangerous even if the programmer intended a convenient default. Repair by moving the desired return or loop transfer out of the finally suite, after a successfully handled path if appropriate. The cleanup suite should focus on releasing what was acquired, not choosing an alternative success result. Test that exceptions still escape after the repair.

### 9.4 A new failure inside a handler or cleanup

An exception raised while an exception is already being handled can become the new outgoing failure; the earlier exception is usually retained as implicit context. In a failing cleanup, the cleanup error becomes the exception delivered to the caller and the earlier failure is available for diagnostics. This is not successful release. File 06 teaches chaining controls; here inspect only the type of the earlier context to verify the behavior.

```python
# run: secondary_failure.py
def handler_fails(events):
    try:
        int("bad")
    except ValueError:
        events.append("handler")
        raise RuntimeError("handler failed")
    except RuntimeError:
        events.append("sibling")
    finally:
        events.append("cleanup")


def cleanup_fails():
    try:
        raise ValueError("processing failed")
    finally:
        raise RuntimeError("cleanup failed")


events = []
try:
    handler_fails(events)
except RuntimeError as problem:
    print(events, str(problem))
try:
    cleanup_fails()
except RuntimeError as problem:
    print(str(problem), "context:", type(problem.__context__).__name__)
```

Expected output:

```text
['handler', 'cleanup'] handler failed
cleanup failed context: ValueError
```

The second handler in `handler_fails` is not executed even though its type matches the new `RuntimeError`: handlers do not protect sibling handlers. The cleanup trace is reached. The second function never performs successful cleanup; it explicitly fails during cleanup. A real application should preserve diagnostics, report the unsuccessful release and avoid claiming the operation is safe to reuse. Recovery from a failed release depends on the particular resource; never suppress it with `pass`. Avoid collecting raw exceptions indefinitely. This preview inspects context only in a controlled fixture; no custom hierarchy or explicit chaining is needed yet.

## 10. Guided engineering lab — bounded order processing with observable cleanup

**Objective:** Implement a conversion boundary, expected rejection handling, a success-only calculation and cleanup that executes on every ordinary exit after acquisition. **Difficulty:** beginner to intermediate. **Prerequisites:** §§4–9, File 01 quantity contract, C01 functions and dictionaries. **Tools:** Python 3.13, plain editor and terminal; no packages or external systems. The lab uses a simulated single processing slot; it is not a real lock, distributed reservation, inventory update, or the module's later resource cleanup project.

### 10.1 Contract before implementation

The caller supplies a raw quantity, a trusted internal integer `unit_price` and a fresh state dictionary `{"busy": False, "events": []}`. This dictionary represents one request's processing slot and trace. It is caller-visible only for learning. No concurrency or shared untrusted state is allowed. The caller may pass a busy state for the acquisition-failure test. That case must preserve its existing state; the caller that already holds it remains responsible for release.

| Part | Contract |
|---|---|
| `parse_quantity(raw)` | Exact `str`; at most 32 characters; Python's base-10 `int` text rules (including whitespace, sign, Unicode decimal digits and legal underscores); result exact `int` 0–1000 inclusive. TypeError for non-text, ValueError for invalid text/length/range. |
| `calculate_total(quantity, unit_price)` | Called only with validated quantity. Price exact `int`, 1–100 inclusive. Wrong price type → TypeError; out-of-range → ValueError. These are trusted configuration failures, not customer rejection. Result is quantity × price, exact integer in toy units. |
| `process_order(raw, unit_price, state)` | Acquire free slot before the try. Return `(True, total)` on success or `(False, safe_message)` only for expected parser errors. Unexpected exceptions or calculation failures propagate. |
| Slot invariant | On successful acquisition set busy True and record `acquired`; cleanup restores False and records `released` once. Busy acquisition raises RuntimeError and changes nothing. |
| Trace | Fresh list for each request, with at most four events: acquired, parsed or rejected, calculated if successful, released. No user-provided data in trace. |

The 32-character bound and 0–1000 range preserve File 01's policy; the price bound, tuple status and slot model are exercise design decisions. Conversion does not enforce an ASCII-only grammar. For example, `"1_0"` is accepted as 10 under this contract; do not silently change it. In a real API stricter syntax may be appropriate. Here an incoming raw text object already exists; the bound does not prevent upstream allocation of huge input, and no network or streaming is involved. External input-size enforcement belongs to the boundary and later modules.

Precondition: the state is a correctly formed, ordinary in-memory dictionary supplied by the caller (not itself validated here). Its event list starts empty except in the busy-case test. `state` mutation is a deliberate observable side effect. Input data and unit price are not modified. The lab assumes normal execution resources and successful simple state restoration; it does not promise cleanup on abrupt process death or out-of-memory faults. The cleanup trace append follows setting busy False, so even a failure to append does not retroactively re-acquire the slot. Do not call the implementation thread-safe or transactional.

### 10.2 Decompose and implement

1. Write the pure parser from the File 01 contract; use a narrow conversion handler to produce a safe message.
2. Write the calculation separately; validate internal configuration before multiplying.
3. Check acquisition before entering the protected construct; acquire once. Enter try immediately.
4. Parse in the try, return an explicit rejection in except, perform success-only work in else, and release in finally.
5. Specify the expected tuple, exception and ordered trace for each case before testing. A caller that receives `(False, ...)` must not treat it as successful output.

Save the following script as `order_flow.py`. The main guard is a small preview from later Module 08: it executes the demo when the file is run directly and skips the demo when imported by tests.

```python
# run: order_flow.py
def parse_quantity(raw):
    if type(raw) is not str:
        raise TypeError("quantity must be supplied as text")
    if len(raw) > 32:
        raise ValueError("quantity text must be at most 32 characters")
    try:
        quantity = int(raw)
    except ValueError:
        raise ValueError("quantity must be a whole number")
    if not 0 <= quantity <= 1000:
        raise ValueError("quantity must be between 0 and 1000")
    return quantity


def calculate_total(quantity, unit_price):
    if type(unit_price) is not int:
        raise TypeError("unit price must be an integer")
    if not 1 <= unit_price <= 100:
        raise ValueError("unit price must be between 1 and 100")
    return quantity * unit_price


def process_order(raw, unit_price, state):
    if state["busy"]:
        raise RuntimeError("processing slot already acquired")
    state["busy"] = True
    try:
        state["events"].append("acquired")
        quantity = parse_quantity(raw)
    except (TypeError, ValueError) as problem:
        state["events"].append("rejected")
        return False, str(problem)
    else:
        state["events"].append("parsed")
        total = calculate_total(quantity, unit_price)
        state["events"].append("calculated")
        return True, total
    finally:
        state["busy"] = False
        state["events"].append("released")


if __name__ == "__main__":
    for raw, price in (("2", 12), ("bad", 12), ("2", 0)):
        state = {"busy": False, "events": []}
        try:
            result = process_order(raw, price, state)
        except ValueError:
            print("configuration failure")
        else:
            print(result)
        print(state)
```

Expected output:

```text
(True, 24)
{'busy': False, 'events': ['acquired', 'parsed', 'calculated', 'released']}
(False, 'quantity must be a whole number')
{'busy': False, 'events': ['acquired', 'rejected', 'released']}
configuration failure
{'busy': False, 'events': ['acquired', 'parsed', 'released']}
```

The protected region includes a fixed trace append on a trusted built-in list as well as the parser. Under the stated state precondition, that append cannot produce a TypeError or ValueError from malformed state. A stronger implementation with potentially fallible tracing would nest a narrow parser-only handler inside an outer try/finally; that refinement is an independent exercise below. The parser's translated ValueError has a fixed safe string, but its implicit traceback context can contain the original raw value. Do not return a full traceback to a client. The outer handler shown in the demo handles only the configured ValueError case; it is not a general production policy. The price TypeError and other unexpected exceptions remain visible to callers.

### 10.3 Dry run: state and outgoing result

| Step | Valid quantity `"2"`, price 12 | Invalid text `"bad"` | Valid quantity, price 0 |
|---|---|---|---|
| Acquire | busy True; acquired | busy True; acquired | busy True; acquired |
| Parse | integer 2 | ValueError | integer 2 |
| Branch | else: parsed | except: rejected | else: parsed |
| Work | total 24; calculated | no calculation | ValueError; no calculated |
| Pending outcome | `(True, 24)` | `(False, safe message)` | escaping ValueError |
| Finally | busy False; released | busy False; released | busy False; released |
| Caller | success | explicit rejection | exception |

A return inside except or else is legitimate here. It is deferred until finally finishes; the finalizer never returns a replacement value. Failure in price validation is not caught by the preceding except because price validation executes in else. If the slot was already held, the acquisition check raises before entering try, so cleanup must not run for this attempted acquisition. A successful cleanup is necessary for this contract but does not prove a correct total. Test both independently.

### 10.4 Automated verification with explicit checks

Use a separate script. Its `check` helper raises `AssertionError` explicitly for failed tests, rather than using an `assert` statement that can be removed under `-O`. This is a test-only helper; business validation uses TypeError or ValueError. Unexpected exceptions are allowed to fail the test process. Compare exact tuple values, exact types where required, full event sequences and the busy flag. Do not merely count exceptions or check that a message exists.

```python
# run: test_order_flow.py
from order_flow import process_order


def check(condition, label):
    if not condition:
        raise AssertionError(label)


success = [
    ("0", 12, 0), ("1000", 100, 100000), ("2", 1, 2),
    ("  +7  ", 12, 84), ("1_0", 12, 120), ("৭", 12, 84),
    ("0" * 32, 12, 0),
]
reject = [
    ("", "quantity must be a whole number"),
    ("bad", "quantity must be a whole number"),
    ("2.5", "quantity must be a whole number"),
    ("-1", "quantity must be between 0 and 1000"),
    ("1001", "quantity must be between 0 and 1000"),
    ("0" * 33, "quantity text must be at most 32 characters"),
    (None, "quantity must be supplied as text"),
    (True, "quantity must be supplied as text"),
    (7, "quantity must be supplied as text"),
    ("PRIVATE_MARKER", "quantity must be a whole number"),
]
config_fail = [(0, ValueError), (101, ValueError),
               (True, TypeError), ("12", TypeError)]
count = 0
for raw, price, expected in success:
    state = {"busy": False, "events": []}
    actual = process_order(raw, price, state)
    check(actual == (True, expected), "wrong success tuple")
    check(actual[0] is True and type(actual[1]) is int, "wrong success types")
    check(state == {"busy": False, "events": [
        "acquired", "parsed", "calculated", "released"]}, "success cleanup")
    count += 1
for raw, message in reject:
    state = {"busy": False, "events": []}
    actual = process_order(raw, 12, state)
    check(actual == (False, message), "wrong rejection tuple")
    check(actual[0] is False and "PRIVATE_MARKER" not in actual[1], "unsafe rejection")
    check(state == {"busy": False, "events": [
        "acquired", "rejected", "released"]}, "rejection cleanup")
    count += 1
for price, expected_type in config_fail:
    state = {"busy": False, "events": []}
    try:
        process_order("2", price, state)
    except (TypeError, ValueError) as problem:
        check(type(problem) is expected_type, "wrong config exception")
    else:
        raise AssertionError("configuration failure was suppressed")
    check(state == {"busy": False, "events": [
        "acquired", "parsed", "released"]}, "config failure cleanup")
    count += 1
state = {"busy": True, "events": ["already held"]}
try:
    process_order("2", 12, state)
except RuntimeError as problem:
    check(str(problem) == "processing slot already acquired", "wrong busy error")
else:
    raise AssertionError("busy slot was acquired again")
check(state == {"busy": True, "events": ["already held"]}, "released another owner's slot")
count += 1
print(count, "cases passed")
```

Run `python order_flow.py`, `python test_order_flow.py`, then `python -O test_order_flow.py`. Both test runs should print `22 cases passed`. The count is seven success cases, ten rejection cases, four configuration-failure cases and one acquisition-failure case. A nonzero process exit or missing output indicates failure, not an accepted result. Do not edit the expected values to agree with the implementation. For arbitrary input failures use known fixed messages at the boundary; the marker is synthetic, not a credential. Passing this check proves the marker does not appear in these returned rejection messages; it does not prove every possible traceback or log is secret-free.

### 10.5 Check that the tests detect real defects

Keep an unchanged copy of both files. Use a new scratch directory containing both scripts for each mutation so that a cached import cannot reuse an older module. On a fresh scratch copy of `order_flow.py`, change only `state["busy"] = False` in finally to `state["busy"] = True`. Run the unchanged tests. They must fail on the success cleanup check, showing that return values alone are insufficient. Restore the source and rerun. Then change the calculation return to `quantity * unit_price + 1`; the unchanged tests must detect the wrong success tuple. Restore and rerun again. If a defective version passes, examine your test harness before trusting it. This is a tiny form of deliberate defect (mutation) testing, not a substitute for broader test design in Module 09. No packages are needed.

For an additional fault-injection exercise, replace only the body of `calculate_total` in a temporary copy with `raise RuntimeError("injected calculation failure")`. Call `process_order("2", 12, state)` from a new scratch harness, catch only that expected RuntimeError in the outer caller, and independently verify `state` is `{"busy": False, "events": ["acquired", "parsed", "released"]}`. Require the failure if it does not propagate. Restore the source and run the original suite. This is a controlled failure of the real control flow, not mocking away the cleanup code or treating an exception as a successful order.

**Deliverables:** your trace table, two source copies in your scratch workspace, original tests and transcripts for both modes, mutation failure observations, restored suite output, injected-failure result, and a short explanation of the state invariant. **Acceptance:** all specified tuples and exact error categories, trace sequences, resource-ownership checks and intentional failure detections must agree. A successful demonstration run alone is insufficient.

## 11. Engineering design, safety, costs and troubleshooting

### 11.1 Decision rules

| Construct | Use when | Avoid |
|---|---|---|
| `if` + `raise` | You can detect a violated requirement before side effects | Returning a fake successful value |
| `try` | A specific operation may raise and a caller has a known handler or cleanup obligation | Enclosing unrelated work indiscriminately |
| `except` | You know the exception and have an authorized response | Hiding defects, catching termination indiscriminately |
| `else` | Work is contingent on fall-through from try | Treating an exception in else as caught by earlier handlers |
| `finally` | You own an acquired resource or temporary state that must be restored | Returning success, overriding pending failure, assuming crash durability |
| bare `raise` | You need the active failure to propagate after limited handling | Using it outside handling, or assuming it restarts the operation |

A branch-based check is often clearer for simple domain constraints; attempting a conversion and catching a known ValueError is appropriate when the conversion API already defines its grammar. Do not duplicate that grammar with fragile checks such as `raw.isdigit()` unless you intend a different input contract. There is no universal performance winner between checking first and attempting an operation. The cost depends on input distribution, operation and interpreter; measure only when it matters (Module 21). Never remove validation for assumed speed.

For the lab, input text is already allocated by the caller. The built-in string length check is performed before conversion, which scans only the permitted small text; do not assert arbitrary-precision integer conversion is always linear for unlimited strings. With at most 32 characters and bounded integer outputs the additional work and state are bounded by fixed teaching limits, not a measured latency or memory budget. A fixed single-request trace has at most four events; retaining traces for every request indefinitely would grow with request count. A loop over N independent bounded requests performs work proportional to N under these assumptions. Exceptions and tracebacks may retain objects while referenced; avoid storing them unboundedly. No benchmark or production throughput claim is made.

### 11.2 Safety and external error presentation

For expected validation failures return actionable messages such as `quantity must be between 0 and 1000`, not the raw payload. For an unexpected internal failure, allow the relevant application boundary to report an appropriate generic failure while preserving authorized, sanitized diagnostic evidence. Do not dump secrets, personal information, file paths, entire exception objects or untrusted text to an external response. Tracebacks are valuable for developers, not necessarily suitable for users. Even a safe outer message can have unsafe chained context. Trace storage and logging require separate access, redaction and retention decisions. Do not print a success result after failed calculation or failed cleanup. Do not retry automatically; a caller may know whether repeating an operation is safe, but the parser cannot decide. `finally` cannot undo already performed side effects; explicit transactional guarantees belong to the relevant data system.

### 11.3 Systematic debugging table

| Symptom | Likely mechanism | Diagnostic step and correction |
|---|---|---|
| Handler never runs | Wrong type, wrong scope or no raised exception | Read the traceback, isolate the operation and check actual type |
| Bad input prints an old result | Assignment failed; previous binding remains | Put success work in else or exit on explicit rejection |
| Price failure is reported as invalid quantity | Try covers conversion and calculation | Narrow region; move success work to else |
| Success print missing after handler | Else correctly skipped after handled failure | If continuation is required, place it after construct and use explicit status |
| Same failure disappears | Bare handler, pass or return from finally | Reproduce with negative test and remove suppression |
| Cleanup flag never resets | Missing finalizer or wrong owner | Inspect acquired and released state on both paths |
| A different exception reaches caller | Handler/finally raised new error | Inspect both error types and context, repair secondary failure |
| Cleanup runs for resource not acquired | Try starts before acquisition without tracking ownership | Acquire first when safe, or track partial acquisition explicitly |
| No active exception to re-raise | Bare raise outside handling | Raise appropriate new exception or re-raise in actual handler |
| Code works on 3.13 but warns on 3.14 | Transfer exits finally | Refactor; do not silence the diagnostic |

Start with the smallest reproducer and expected trace. Compare each completed side effect and control transfer. Repair the responsible scope or contract rather than suppressing the symptom. Rerun the original case, neighboring valid cases, failure cases and cleanup checks. Record exact Python version and any deviation from the examples.

## 12. Transfer to real engineering work

| Context | Expected failure boundary | Success-only work | Cleanup / later curriculum |
|---|---|---|---|
| Software engineering | Invalid function argument | Domain calculation | Restore temporary state; 04/05 |
| Backend service | Invalid request field | Execute authorized operation | Close acquired resources; safe boundary response, 07/17/18 |
| Data engineering | Invalid numeric record | Transform accepted record | Close reader; accounting/recovery policy in 07 |
| DevOps/SRE | Invalid setting | Start validated job | Release owned local resource; subprocess lifecycle in 14 |
| ML feature ingestion | Invalid numeric feature | Feature transform | Release source; preserve failure context, 07/14 |
| MLOps | Invalid run configuration | Start evaluation | Release run resources; distinguish failed vs successful run |
| Generative AI | Invalid bounded request | Dispatch validated request | Client/resource lifecycle and cost controls later |
| Agentic AI | Invalid tool arguments | Execute authorized tool | Release tool session; do not silently report success |
| AI infrastructure | Failed allocation or job | Use successfully acquired capacity | Release only acquired capacity; concurrency and platform-specific lifecycle later |

These are architectural mappings, not runnable integrations. No service call, financial operation, model execution or actual resource reservation is needed. The core distinction is reusable: a contract failure may have a permitted response, while an unexpected defect must not become ordinary success. Cleanup is not authorization and cannot guarantee that an external operation did not already happen.

Stage project handoff: the personal-expense ledger CLI needs validation before arithmetic; log investigation needs precise malformed-record handling; data quality pipelines need distinct conversion vs transformation failures; risk review must not default invalid inputs to low risk; inventory needs explicit rejection vs failed updates; reusable validation libraries propagate typed errors; concurrent API collection needs later ownership and cancellation rules; streaming logs need resource release on failure; plugin execution needs clear boundary failures; production applications need reliable cleanup and error policy. These are prerequisites inferred from the project titles and roadmap, not claims about their existing implementations.

## 13. Independent coding exercises — attempt before seeking solutions

All tasks are associated with 06.03. Use the environment, five-second study budget, synthetic fixtures and scratch-only policy in §3. No external systems or packages. For every task write a contract and expected trace first, implement without copying the guided code wholesale, run positive/negative cases, and save commands, actual outputs and an explanation. Do not inspect AI solutions before attempting; hints are progressive, not complete implementations. Treat unprovided behavior as an explicit design decision and document it. The reference results below are test oracles, not solutions.

### Exercise A — controlled division (beginner)

**Purpose:** Separate conversion, mathematical preconditions, handling and normal completion. **Prerequisites:** integer conversion, division and basic exceptions. Implement `divide_text(raw)` for exact string inputs of at most 16 characters, using base-10 `int` conversion and an inclusive integer range 0–10. Return `10 / n` as a float for 1–10. Raise TypeError for non-text, ValueError for length/format/range failures, and ZeroDivisionError for 0. A separate caller displays a safe rejection for each known category; no default result. A success branch prints only the numeric result. Record `attempt` before parsing and `finished` exactly once in a finally suite around the caller's handling. Use a fresh trace per call. There is no acquired external resource.

| Input | Expected core result | Caller outcome |
|---|---|---|
| `"1"` | 10.0 | success |
| `"10"` | 1.0 | success |
| `"0"` | ZeroDivisionError | zero-denominator rejection |
| `"11"`, `"-1"`, `"bad"`, `""`, `"0" * 17` | ValueError | invalid text/value rejection |
| `None`, `True` | TypeError | type rejection |

**Guidance:** (1) decide which function owns parsing and which owns presentation; (2) predict when else executes; (3) explicitly check that no successful result is produced for zero. **Verification:** check result type, rejection category and attempt/finished ordering for every case. Inject a `RuntimeError` into the core on a valid fixture and require propagation and a finished trace. **Debugging:** if zero becomes 0.0, your contract is broken; if the finish marker is absent, check the finally scope. **Resource cost:** bounded text and trace, no unbounded loop. **Acceptance:** all cases and injection pass, no raw input echoed, no broad recovery or assert-based validation. Explain why zero is not the same as a conversion failure.

### Exercise B — nested control and re-raise (intermediate)

**Purpose:** Explain propagation across three synchronous functions. **Prerequisites:** function calls, File 02 tracebacks, §7. Build a lower function `load_count(raw)` that parses an exact string (at most 16 characters, Python int grammar), accepts 0–20 and raises meaningful TypeError/ValueError. A middle `run_job(raw, events)` adds `middle entered`; on expected validation failure adds `middle saw rejection` and re-raises using bare raise; in finally appends `middle finished`. It returns the integer on success. The top-level caller handles only the expected input errors and records `caller rejected` or, on fall-through, `caller accepted`. Use a fresh list and no external resources.

| Input | Expected final event sequence |
|---|---|
| `"3"`, `"0"`, `"20"` | middle entered → middle finished → caller accepted |
| `"bad"`, `"21"`, `"-1"`, `"0" * 17`, `None` | middle entered → middle saw rejection → middle finished → caller rejected |
| Injected RuntimeError in lower function | middle entered → middle finished; error escapes to an outer diagnostic test |

**Hints:** first write the call stack on paper; then choose who handles the error and who only records it. Use one handler or a tuple for expected types. Do not call the lower function twice. **Verification:** independently check the lower function's exception type and safe message; capture a traceback for synthetic failure and ensure it reaches the intended caller. Test no duplicate finish, no duplicate success. **Debugging:** if the top caller accepts invalid input, examine whether middle returned a fallback instead of re-raising. **Acceptance:** exact event sequences, valid results, expected errors, injected failure propagation, no raw payload in events. Explain why the middle layer is not the recovery owner.

### Exercise C — cleanup ownership and control transfer (intermediate)

**Purpose:** Prove release of an actually acquired in-memory stream on return and failure, and no release of a borrowed stream. **Prerequisites:** §8.3, functions and lists. Use `io.StringIO` with fixture text `"abc"` or `""`. Implement a borrowing function returning the number of characters read, with an optional Boolean flag that raises RuntimeError after read. Implement a separate owner function that constructs the stream, appends its reference to a caller-provided fresh list for observation, calls the borrowing function and ensures its own acquired handle closes in finally. No disk file or external resource is opened. The caller-provided list holds exactly one observed handle per test; do not accumulate handles across cases.

| Scenario | Expected result and state |
|---|---|
| Nonempty stream, no injected fault | 3; owned stream closed |
| Empty stream, no injected fault | 0; owned stream closed |
| Injected fault | RuntimeError escapes; owned stream closed |
| Borrower called directly with caller-owned stream | normal result or RuntimeError; stream remains open until caller closes it |

**Hints:** initialize ownership before try; if adding the observation reference after acquisition, keep it inside the cleanup-protected region. Separate return from release. The diagnostic test's own borrowed stream must also be closed by the test in finally. **Verification:** use `.closed` after return and after outer exception handling; check the borrowed stream before closing it; test all four scenarios and borrowed failure. Deliberately remove the close call in a scratch copy and show the test detects the leak, then restore. **Cost/safety:** tiny in-memory streams; always close test-owned handles; no real filesystem experiments. **Acceptance:** state checks, expected result/exception, unchanged original tests and a failed mutation test. Explain what this does not prove about real filesystem durability or abrupt process termination.

### Exercise D — refine the order processor (advanced within lesson scope)

**Purpose:** Strengthen separation of parsing, trace operations, calculation and cleanup without changing File 01's parser policy. **Prerequisites:** guided lab, nested try/finally. Implement a new scratch `process_order` variant with an outer try/finally governing the acquired slot and an inner try/except/else governing only the parser call. Leave acquisition before the outer try; move trace and calculation work so a failure from them cannot be classified as an expected parser rejection. Preserve the tuple schema, all exact messages, original event order and preconditions. Do not add arbitrary callbacks or custom exception classes. For a controlled negative test, inject `ValueError("injected trace failure")` immediately after recording `acquired`, before the inner try. It must propagate, and the state must end with `busy=False` and events `["acquired", "released"]`. For a second injected failure in the calculation, require the same behavior as §10.5. No actual fault in the interpreter or external resource is needed.

**Hints:** draw an outer cleanup boundary around acquisition's subsequent operations; mark the single statement the inner handler should protect. Identify where a return travels before leaving the outer scope. **Verification:** use the entire original 22-case suite against the new implementation without weakening it, plus both controlled fault injections. Check busy acquisition still changes nothing. Test restoration in normal and optimized modes. **Cost and safety:** same bounds and state assumptions as §10.1, fixed small trace, no untrusted state dictionaries. **Debugging:** if the injected trace error turns into rejection, inspect the extent of the inner try. **Acceptance:** unchanged behavior for all original cases, no hidden failures, both injections propagate with correct release, no new source files in canonical tree. Write an explanation of the maintainability trade-off: additional nesting versus a clearer separation of recovery and ownership.

## 14. Knowledge assessment and independent defense

Answer in your own words before running a program. For trace questions write the event order and outgoing result separately; provide an executable check after your prediction.

1. What does `try` protect? Does it fix invalid syntax or repeat a failing operation?
2. Why is catching `ValueError` around both conversion and calculation often wrong?
3. What happens to an existing variable binding if the right-hand side of a new assignment raises?
4. How are ordinary multiple handlers selected? Can a sibling handler catch a new exception raised inside another handler?
5. Does `else` run after the handler resolves a failure? What if an exception was caught inside a nested function and the outer try finishes normally?
6. Why does an exception raised in else reach an outer caller instead of an earlier handler?
7. What is the difference between raising a new ValueError, returning an error status and a bare raise?
8. When does a bare raise itself produce RuntimeError?
9. Explain what finally does to a pending return and to an unmatched exception when cleanup completes normally.
10. Predict loop flow when continue in try exits the suite, and when break only leaves a loop entirely within try.
11. Why are transfers out of finally hazardous? Explain the CPython 3.14 version difference.
12. What happens when cleanup raises a new exception while an earlier one is pending? Is that successful cleanup?
13. Explain why an exception does not roll back an external side effect and why finally cannot guarantee cleanup after a power outage.
14. Why might `str(problem)` be inappropriate for a user-facing response? Why might even a translated traceback contain private data?
15. Explain why a failed acquisition should not release a resource already owned by someone else.
16. Without reading the guided lab, draw its flow from input to final tuple or propagated error. Prove the state invariant with a test.
17. Explain the difference between a failed validation, a configuration failure and a programmer defect in the same function. Who owns the recovery decision?
18. Design one test that fails if a handler silently defaults invalid data to zero and another that fails if cleanup is omitted. Do not use a test that accepts any exception as a pass.

**Self-check cues (concepts only):** protected operation; first applicable handler; no automatic rollback or retry; fall-through not recovered failure; separate cleanup and recovery; preserve active error; pending transfer resumes only after normal cleanup; error context not a guarantee of release; safe messages and ownership. For independent exercises do not treat these cues as solutions. Explain each answer aloud, then write a small variant without AI. If uncertain, return to the matching section and reproduce its controlled example.

## 15. AI-assisted coding verification

Before asking an AI tool to review your independent code, save the original implementation and tests. Write the contract, expected traces, negative cases and cleanup invariant yourself. Review each proposed edit: which operation is now protected, which failure types are captured, whether success code moved into try, whether a bare raise became a fallback return, and whether the cleanup still belongs to the actual owner. Reject proposals that delete negative cases, catch every exception, hide a bad configuration or report success after failed release. Require independent evidence from the unchanged suite and deliberate mutation tests. Do not accept a model's claim that a run passed in place of your own terminal output. Do not give an AI tool real credentials, raw records or unrestricted command execution for this lesson. After review, reproduce a variant from memory and explain every line, including the execution order for unexpected failures.

## 16. Completion evidence and mastery gate

Keep a compact record in your own learning workspace, not a new canonical curriculum directory. Record interpreter version, OS, scratch script names, exact input fixtures and any intentional change, command, expected result, actual result, status, sanitized output and remediation. Record which tests were run in optimized mode; do not confuse author-provided expected outputs with observations. If a run was not possible, mark it blocked or not run. The following table is a blank evidence plan, not an assertion of your progress.

| Requirement | Evidence to supply | Status |
|---|---|---|
| Prerequisites | Entry diagnostic and any remediation | Not assessed |
| Clause semantics | Output predictions and actual traces for §§5–9 | Not assessed |
| Valid and invalid inputs | Normal and optimized test transcripts for 22 cases | Not assessed |
| Unexpected failures | Injected calculation and trace failure tests; correct outward type | Not assessed |
| Actual cleanup | StringIO `.closed` on success and failure; owned vs borrowed | Not assessed |
| Mutation detection | Failed original tests on both mutated lab versions, restored pass | Not assessed |
| Independent exercises | Own code, acceptance cases, no-AI teach-back | Not assessed |
| Security | Synthetic marker absent from returned rejection, no private diagnostics | Not assessed |

Suggested lesson gate (instructional policy, not a formal stage score): all core contract, propagation, cleanup, test-integrity and security checks must pass; complete the independent exercises and explain the 18 conceptual questions without relying on AI. A missing negative test, unverified resource release, swallowed unexpected failure or fabricated result is a critical failure, not something to average away with other correct answers. Reproduce any failure in isolation, correct the responsible rule, rerun the failing case and all regression cases, and explain the result again. Revisit after one day and one week using new small fixtures. A design review or passing author test is not evidence of your personal mastery.

## 17. Summary and next lesson

`try` defines where failures can be handled. `except` handles a known failure when the handler has an appropriate response. `else` separates success-only work. `finally` performs cleanup on ordinary exits without changing the outgoing outcome when it completes normally. `raise` reports a violated contract or propagates the active failure. Correct error handling is a design decision about control flow, ownership and evidence, not a way to make exceptions disappear.

The next scheduled topic is [04 — Exception hierarchy, specific catches, and cleanup](04-exception-hierarchy-specific-catches-and-cleanup.md). It will explain the exception type relationships and selection strategies that this lesson introduced only at the minimum necessary level. Proceed in the prescribed order after demonstrating mastery; later File 06 covers exception chaining and File 05 expands actual file-handle cleanup. This link identifies a scheduled curriculum file, not a claim that the next file already exists.
