# 06 — Exception Chaining, Notes, and Custom Hierarchies

> **Lesson 06.06 · SC01 — Error Taxonomy and Exception Handling**  
> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 06-Exceptions-Validation-and-Resource-Management  
> **Scheduled position:** 05/88 (category), 05/14 (module)  
> **Baseline:** Python 3.13; built-ins and standard library only  
> **Suggested study time:** 3–4 hours; advance by demonstrated mastery rather than elapsed time.

## 1. Purpose and learning outcomes

Imagine a data ingestion function trying to convert an order's quantity into an integer. Python knows that the conversion failed, but it does not know why that quantity matters to your application. A caller may need to identify the affected field, the record position, and whether the failure is invalid input or an unexpected defect. Replacing the original exception with a generic message throws away useful evidence. Exposing the entire original traceback to a customer can also reveal private information.

This lesson teaches you to preserve the diagnostic relationship between failures while presenting an appropriate error contract to the caller. You will create small exception classes, translate failures at meaningful abstraction boundaries, and enrich existing exceptions without changing their identity. These skills are fundamental to building reusable validators, ingestion libraries and AI services whose callers can respond to failures consistently.

Files 01–04 established validation, tracebacks, control flow and inheritance-based handler selection. File 06 extends them: a higher-level function can expose a domain-specific error while preserving a lower-level failure, and a later layer can add context to that same error before allowing it to propagate.

After this lesson you should independently be able to:

- Explain the difference between implicit context, explicit cause and a re-raised exception.
- Predict `__context__`, `__cause__`, `__suppress_context__` and the ordinary displayed traceback.
- Choose between `raise`, `raise NewError(...) from exc` and `raise NewError(...) from None`.
- Define a simple exception subclass and a coherent, single-inheritance error family.
- Preserve `ValueError` compatibility for a domain error where it is semantically appropriate.
- Use `add_note()` to attach ordered, safe diagnostic information without changing an exception's message or type.
- Test public exception type, cause, identity, notes and the absence of raw confidential data from outward-facing error responses.
- Avoid hiding programming defects behind input-validation errors.
- Document a stable error contract and explain its limitations and version requirements.

### 1.1 Boundaries

Only a minimal class preview is required; full OOP belongs to Module 10. Public library API evolution and detailed error hierarchies belong to Module 16. Full retry, quarantine and fail-fast policy belongs to File 07; assertion behavior belongs to File 08. Resource lifetime and `with` belong to File 05 and Module 12. Structured logging and observability belong to Modules 07 and 18; security hardening to Module 17. Exception groups and `except*`, asynchronous failure aggregation, advanced class methods and CPython internals are not mandatory here. A conceptual mention does not require mastering them.

## 2. Prerequisites and entry diagnostic

| Earlier material | Required capability | Remediation |
|---|---|---|
| Computer Fundamentals | Run a script locally, understand process output and memory references | Terminal and process lessons |
| C01 Modules 02–05 | Strings, integers, dictionaries, loops, functions, identity vs equality | Revisit the corresponding exercises |
| 06.01 | Validate raw input, distinguish TypeError from ValueError | Reimplement quantity validation |
| 06.02 | Read traceback frames and identify the failing line | Reproduce a simple conversion failure |
| 06.03 | Raise and re-raise; predict handler and cleanup execution | Trace success and failure paths |
| 06.04 | Parent/child exception matching and specific-first catches | Draw a partial hierarchy |

Before proceeding, explain the following without running Python or consulting AI:

1. What type does `int('abc')` raise? What about `int(None)`?
2. Why does `except Exception` catch a `ValueError` but not an ordinary `KeyboardInterrupt`?
3. What is the difference between raising a new error and using bare `raise` inside a handler?
4. Can a caller receive an exception after an inner function's `finally` has executed?
5. Does `a is b` establish that two names refer to the same object?

Check your reasoning against the cues: ValueError; TypeError; inheritance; new object versus re-raising the active exception; yes, unless cleanup alters control flow or fails; yes. If any answer is unclear, revise the corresponding prerequisite before proceeding. The minimal class syntax needed here is taught in Section 7. Do not claim prerequisite mastery from reading the cues.

## 3. Study workflow and safe environment

Use an existing Python 3.13 installation. Run `python --version` and `python -c "import sys; print(sys.executable)"`. Use `python3` or `py -3.13` consistently if your OS uses those commands. No package installation, network, credentials, elevated privileges or paid compute is needed. Save the examples under the filenames indicated in the first line of each Python block, in a private scratch directory outside the canonical curriculum. These scripts are temporary learner-created artifacts, not additional roadmap files. Run each using `python filename.py`; guided tests explicitly import the guided module.

For every demonstration: predict the output, execute, compare, explain the control flow, change one condition, then rerun. Expected outputs are teaching oracles, not your observed evidence. Record actual results separately. Use only tiny synthetic values. Do not use real order identifiers, credentials, personal information, or production traces. All activities are local and in memory except saving scratch scripts. Delete only your own scratch files if desired; no destructive command is required. Use a short local execution budget (e.g. 10 seconds per example) and investigate if exceeded rather than repeatedly launching it. No example intentionally consumes large amounts of memory or leaves an external resource open.

## 4. Mental model: one failure can lead to another

### 4.1 Vocabulary

| Term | Meaning |
|---|---|
| Exception object | An instance of an exception class, with arguments and diagnostic attributes |
| Traceback | Information linking an exception to execution frames and locations |
| Exception chain | Diagnostic relationships between exception objects, not a list of every past error |
| Implicit context | An earlier exception associated automatically with a new exception raised during its handling |
| Explicit cause | A deliberately specified exception associated with a new exception using `raise ... from ...` |
| Suppression of context display | Preventing the default renderer from showing the implicit context; not deletion or sanitization |
| Translation | Representing a lower-level failure in a higher-level vocabulary |
| Domain | The business or application problem being modeled, e.g. order quantities |
| Error contract | Documented exception types, conditions and caller obligations for an interface |
| Note | Additional string attached to an existing exception for diagnostic display |

A useful analogy is an internal incident report. The top-level description tells the operator what failed at the application level; the technical investigation retains the underlying evidence. Both matter, but they are not interchangeable. A chain is not proof of causality in the scientific sense: explicit cause is a relationship chosen by code and can be incorrect if the programmer associates the wrong error.

### 4.2 Execution and information flow

```text
Caller: process order record
        |
        v
Domain boundary: parse quantity
        |
        v
Low-level conversion: int('abc') --> ValueError A
        |
        | handler catches A, creates RecordError B
        | raises B from A
        v
Caller receives B, B.__cause__ refers to A
        |
        | can add note and re-raise B
        v
Outer handler chooses response based on B's type
```

Normal return and raising are different paths. When the conversion raises, assignment of the result does not complete. The matching handler runs; if that handler raises a new exception, the same `try` statement's sibling handlers do not catch it. The exception travels outward. Cleanup from earlier lessons still applies. The caller receives the new exception, not two independent errors; its attributes can link to earlier objects. A handler for `ValueError` matches `RecordError` if the latter is a subclass of `ValueError`; the type of the cause does not independently determine handler matching.

### 4.3 Four useful attributes

| Attribute | Initial value on a fresh ordinary exception | Meaning |
|---|---|---|
| `__context__` | `None` | Earlier active exception associated automatically when another error is raised during handling |
| `__cause__` | `None` | Explicit cause, if assigned by a `from` clause (or other deliberate assignment) |
| `__suppress_context__` | `False` | Whether implicit context display is suppressed |
| `__traceback__` | `None` before raising | Traceback object associated with the exception when raised |

A fresh exception has no `__notes__` attribute until notes are first added in ordinary use. Read diagnostics to understand behavior; do not manually mutate these special attributes as a routine error-handling technique. They contain object references, not copies of message strings. Code can retain a cause even when its formatted display is hidden.

## 5. Implicit exception chaining

Python can encounter an exception while it is already handling another one. The new exception can be intentional or accidental. In ordinary cases Python associates the active exception with the new exception's `__context__`.

```python
# demo01_implicit.py
try:
    try:
        int('abc')
    except ValueError:
        raise RuntimeError('quantity conversion failed')
except RuntimeError as error:
    print(type(error).__name__)
    print(type(error.__context__).__name__)
    print(error.__cause__ is None)
    print(error.__suppress_context__)
```

Expected output:

```text
RuntimeError
ValueError
True
False
```

The inner `except` starts handling a `ValueError`. The `RuntimeError` is a different object, and its context refers to that conversion error. No explicit cause was specified. Default traceback rendering normally shows the earlier context first, followed by a separator describing a failure during handling and then the later exception. This is valuable if error-handling code itself is defective. It does not mean every RuntimeError is a conversion failure.

### 5.1 Accidental secondary failure

```python
# demo02_secondary.py
try:
    try:
        int('bad')
    except ValueError:
        missing = {}
        print(missing['message'])
except KeyError as error:
    print(type(error).__name__)
    print(type(error.__context__).__name__)
```

Expected output:

```text
KeyError
ValueError
```

The handler's own operation failed. The last error is KeyError, but the earlier ValueError explains why the handler was entered. Fix the reporting defect as well as investigating the original failure; changing the input alone does not repair the handler. A similar relationship can occur when `finally` raises during propagation. File 03 explains why a failed cleanup can replace the pending error while preserving contextual evidence.

**Trace exercise:** draw the two frames or scopes and label each exception object A and B. Which one reaches the outer handler? What changes if the inner handler returns a valid fallback instead of raising? A successful fallback ends that propagation path; it should only be used if the documented contract allows it.

## 6. Explicit cause, suppression and re-raising

### 6.1 Translate deliberately using `from`

```python
# demo03_explicit.py
import traceback

try:
    try:
        int('abc')
    except ValueError as original:
        raise RuntimeError('quantity could not be parsed') from original
except RuntimeError as error:
    print(type(error.__cause__).__name__)
    print(error.__cause__ is error.__context__)
    print(error.__suppress_context__)
    rendered = ''.join(traceback.format_exception(error))
    print('direct cause' in rendered)
```

Expected output:

```text
ValueError
True
True
True
```

`from original` explicitly declares the relationship. In this example, the cause and the context refer to the same earlier object because the translation happens inside its handler. This is not a universal requirement: you can explicitly choose a different cause, including an exception that has never been raised. Do not choose unrelated causes. `__suppress_context__` being true here means the default renderer prefers the explicit cause over implicit context. It does **not** mean that the explicit cause is hidden. The rendered diagnostic normally contains both errors connected by a direct-cause separator.

In everyday language, `raise NewError(...) from exc` says: expose this new error to my caller, and retain this earlier exception as the explanation for why I am raising it. A caller can catch the new domain error without knowing which low-level parser was used. The underlying error is still accessible for internal diagnosis.

### 6.2 Inspect an actual formatted chain

`traceback.format_exception(error)` returns a list of formatted strings, including line breaks. Join it to inspect the output; it does not print by itself. `traceback.print_exception(error)` prints the diagnostic (by default to standard error). Both normally include chains. The `chain=False` option omits the linked exceptions from this rendering, but still includes the outer exception and its traceback, including notes. Neither function is a redaction mechanism. These are diagnostic APIs; full logging design belongs to Module 07.

```python
# demo04_display.py
import traceback

try:
    try:
        int('abc')
    except ValueError as original:
        raise RuntimeError('quantity is invalid') from original
except RuntimeError as error:
    complete = ''.join(traceback.format_exception(error))
    outer_only = ''.join(traceback.format_exception(error, chain=False))
    print(any(line.startswith('ValueError:') for line in complete.splitlines()))
    print(any(line.startswith('ValueError:') for line in outer_only.splitlines()))
    print('RuntimeError: quantity is invalid' in outer_only)
```

Expected output:

```text
True
False
True
```

For manual inspection in the same synthetic example, temporarily print `complete`. You should see the failing conversion frame, then the explicit relationship separator and the translated failure frame. Exact paths, line numbers, caret positions and formatting vary with file locations, interpreter version and display environment. Do not test exact full traceback text or depend on separator wording as a public API; the exception-line and substring checks above are teaching demonstrations for ordinary Python 3.13 formatting. Type and object identity checks are stronger evidence for the relationship itself.

### 6.3 `from None`: a deliberate display policy

Sometimes an implementation detail is unnecessarily confusing in a trusted diagnostic view. For instance, a lookup implementation might use a dictionary but the public error is a missing configuration setting. `from None` can reduce ordinary traceback noise. It is not a security boundary.

```python
# demo05_suppress.py
import traceback

try:
    try:
        {}['quantity']
    except KeyError:
        raise ValueError('required field quantity is missing') from None
except ValueError as error:
    print(error.__cause__ is None)
    print(type(error.__context__).__name__)
    print(error.__suppress_context__)
    text = ''.join(traceback.format_exception(error))
    print(any(line.startswith('KeyError:') for line in text.splitlines()))
    print('ValueError: required field quantity is missing' in text)
```

Expected output:

```text
True
KeyError
True
False
True
```

The previous KeyError is still accessible in `__context__`. An inspector, custom logger or developer can read it; a traceback can still show source lines, outer messages and notes. Do not choose `from None` merely because the previous exception contains sensitive data. Instead, design a separate safe response that never serializes the exception object or full diagnostic to the untrusted caller. Keep authorized diagnostics protected and subject to data-handling policy. Do not promise perfect redaction just by hiding a traceback segment.

### 6.4 Bare raise versus `raise error`

Inside an active handler, bare `raise` propagates the currently handled exception. It does not allocate a replacement exception. `raise error` can raise the same object explicitly but introduces the explicit raise site into the traceback. Use bare raise when you are not translating and want ordinary re-raise behavior. Outside a context where an exception is active, bare raise produces RuntimeError. Python 3.11+ also honors modifications to the active traceback on bare re-raise; direct traceback modification is not a skill required here.

```python
# demo06_reraise.py
import traceback


def fail():
    raise ValueError('quantity invalid')


def propagate(explicit):
    try:
        fail()
    except ValueError as error:
        error.add_note('record 3')
        if explicit:
            raise error
        raise


for mode in (False, True):
    try:
        propagate(mode)
    except ValueError as error:
        frames = traceback.extract_tb(error.__traceback__)
        count = sum(frame.name == 'propagate' for frame in frames)
        print(mode, count, error.__notes__)
```

Expected output (Python 3.13, these exact scripts):

```text
False 1 ['record 3']
True 2 ['record 3']
```

Both paths propagate ValueError; the note remains. The explicit raise adds a frame entry in this demonstration even though the function name is the same. A re-raise is not a retry: no conversion or business operation is automatically repeated.

### 6.5 Decision table for ordinary fresh exceptions

| Operation inside active handler for A | Outward error | `__context__` | `__cause__` | Ordinary display |
|---|---|---|---|---|
| `raise B` | B | A | None | A followed by B |
| `raise B from A` | B | A | A | A as direct cause, then B |
| `raise B from None` | B | A | None | B only, including its own traceback and notes |
| bare `raise` | A | Existing context retained in ordinary use | Existing cause retained | A's existing chain |
| handle and return | No propagated exception from that path | Not applicable | Not applicable | No automatic traceback |

This table assumes A and B are distinct, B is a new exception with no manually manipulated diagnostic attributes, and no later failure changes the path. It is a mental model, not an instruction to construct artificial chains or modify exception internals. When a later exception is raised during handling, its own cause or context can extend the chain. A cause may be set even outside a handler; an implicit context may then be absent. The default formatter follows the cause first if present; otherwise, it follows context only when context display is not suppressed. This is why the last displayed exception is generally the one the caller sees, not necessarily the first one raised.

## 7. Minimal class preview and custom exception families

### 7.1 Class, instance and inheritance in five lines

You already know that a value has a type. A class defines a type of object; a subclass is a more specific type. `class RecordError(ValueError):` defines a new class inheriting behavior from ValueError. A class body can use `pass` when there is nothing to add; this example uses a docstring instead. Neither adds custom exception behavior. Calling `RecordError('invalid quantity')` constructs an instance; it does not raise it until a raise statement executes. Inherited exception construction stores arguments and supports normal exception formatting. Full class construction, methods and inheritance are covered in Module 10.

```python
# demo07_class.py
class RecordError(ValueError):
    """A record contains an invalid value."""


error = RecordError('invalid quantity')
print(type(error).__name__)
print(isinstance(error, ValueError))
print(issubclass(RecordError, Exception))
print(error.args)
try:
    raise error
except ValueError as caught:
    print(caught is error)
```

Expected output:

```text
RecordError
True
True
('invalid quantity',)
True
```

The `except` selects by class relationships, not message content. Naming a class RecordError is not enough to make it related to ValueError; the base class in parentheses establishes the relationship. A class can be raised directly when it can be constructed with no arguments, but prefer explicitly constructing an instance with a useful message. Never raise a string or a plain dictionary; exceptions must derive from BaseException. Normal application errors should derive from Exception or an appropriate subclass, not directly from BaseException.

### 7.2 Design a coherent family

A reusable validation library may expose a root error that callers can handle together and more specific children that support different actions. For a library whose family represents record *value* problems, choosing a ValueError root is appropriate. An environmental failure, network timeout or program bug is not inherently a record-value problem. Do not force every failure into RecordError simply to create a single catch-all.

```text
Exception
  +-- ValueError
  |     +-- RecordError
  |           +-- RecordFormatError
  |           +-- RecordRangeError
  +-- TypeError
  +-- OSError
  +-- RuntimeError
```

This is a selected hierarchy, not the complete Python tree. It deliberately keeps TypeError separate for a violated Python function-call type contract. If your library needs a family that includes environmental failures, a distinct root derived from Exception is often clearer. Choose one appropriate base. Multiple inheritance across built-in exception types is discouraged because some built-in implementations have incompatible layout or argument semantics. Do not use multiple inheritance to make every handler catch your class.

```python
# demo08_family.py
class RecordError(ValueError):
    """Root for invalid record values."""


class RecordFormatError(RecordError):
    """The record value has an invalid representation."""


class RecordRangeError(RecordError):
    """The parsed value violates a domain range."""


for problem in (RecordFormatError('invalid quantity text'),
                RecordRangeError('quantity outside range')):
    try:
        raise problem
    except RecordFormatError:
        print('correct the representation')
    except RecordError:
        print('correct the record value')
```

Expected output:

```text
correct the representation
correct the record value
```

If you reverse the handlers, the more general RecordError handler captures the format error too. The specific handler would become unreachable for those cases. This follows File 04's rule: place specific types before their ancestors when actions differ. If all actions are truly identical, catching the common domain base is simpler and avoids duplicating response code.

### 7.3 Type, message, code and metadata serve different consumers

| Field | Intended consumer | Example |
|---|---|---|
| Exception class | Python caller | RecordFormatError |
| Human message | Developer or approved user view | quantity must be integer text |
| Stable response code | Client or workflow | INVALID_RECORD |
| Note | Authorized diagnostic operator | record 3 |
| Cause | Authorized investigation | ValueError from int conversion |

Messages are prose, not stable machine interfaces. Clients should not split messages or search for the word 'invalid' to decide recovery. The small guided implementation uses exception types internally and a separate dictionary response code at its boundary. In a larger system you may define structured attributes (with documented names and types), a stable code namespace and a compatibility policy. That needs more OOP and API-design knowledge, so this lesson intentionally does not introduce custom constructors or serialization of exception instances. A new exception subclass may change which caller handler wins; document such changes and test callers before releasing them.

## 8. Enrich an existing error with notes

`BaseException.add_note(note)` was added in Python 3.11. It expects a string and returns None. It appends the note to the exception's `__notes__` list, creating the list when needed. Calling it repeatedly appends in call order. Notes appear after the exception's ordinary text in default traceback formatting. They do not change its type, message arguments, or cause. Non-string arguments raise TypeError. Do not assign the return value back to your exception. Notes are meant for concise human diagnostics, not structured programmatic metadata or confidential payloads.

```python
# demo09_notes.py
import traceback

error = ValueError('quantity invalid')
print(hasattr(error, '__notes__'))
result = error.add_note('record 3')
error.add_note('field quantity')
print(result is None)
print(str(error))
print(error.args)
print(error.__notes__)
try:
    raise error
except ValueError as caught:
    rendered = ''.join(traceback.format_exception(caught))
    print(caught is error)
    lines = rendered.splitlines()
    print(lines.index('record 3') < lines.index('field quantity'))
```

Expected output:

```text
False
True
quantity invalid
('quantity invalid',)
['record 3', 'field quantity']
True
True
```

Here the notes were added before raising. More commonly, a caller catches an exception and learns information the lower-level function did not possess, such as the current record number. Add it to the same object and re-raise. The note is displayed with the error it belongs to, so adding a note to a cause and adding a note to the outer error are different operations.

```python
# demo10_annotate.py
class RecordError(ValueError):
    """Invalid record value."""


def parse_amount(raw):
    try:
        return int(raw)
    except ValueError as error:
        raise RecordError('invalid amount') from error


def read_record(raw):
    try:
        return parse_amount(raw)
    except RecordError as error:
        error.add_note('record 3')
        raise


try:
    read_record('abc')
except RecordError as error:
    print(str(error))
    print(type(error.__cause__).__name__)
    print(error.__notes__)
```

Expected output:

```text
invalid amount
ValueError
['record 3']
```

This is a deliberately narrow demonstration of translation, not a complete amount parser: it does not validate the input type, limit size or enforce a business range. The guided lab adds an explicit contract. Do not copy the demonstration into a production boundary unchanged.

### 8.1 Note safety and lifetime

A note may be printed by Python without further action, or stored by an error-reporting tool. Never attach raw user records, credentials, request headers, entire prompts or confidential file paths. Prefer a validated numeric record position and known static field label. Even identifiers may be sensitive in an actual system; use only those permitted by the logging policy. Do not accumulate unbounded notes or keep a global collection of exceptions. An exception can retain a traceback, its frames and their local objects, and causes/context may retain more objects. Repeatedly reusing exception instances can also accumulate diagnostics and unexpected references. Create a fresh exception per failure; extract bounded, permitted metadata if durable records are needed. `traceback.TracebackException` can capture formatting information without retaining the original exception graph, but its strings may still contain secrets; advanced diagnostics are deferred.

### 8.2 Compatibility

| Mechanism | Availability |
|---|---|
| Custom subclasses, implicit context and explicit causes | Python 3 language family |
| `raise ... from None` | Python 3.3+ |
| `add_note()` and `__notes__` | Python 3.11+ |
| Exception-argument form `traceback.format_exception(error)` | Python 3.10+ |

Use the selected Python 3.13 baseline for all exercises. On older versions without add_note, do not silently assume notes exist. A compatibility design can keep contextual metadata separately, or require 3.11+ and state that explicitly. Do not substitute a fallback that destroys the original cause or changes a public error type without documenting it. Examples are not intended to run unchanged on Python 3.10 or earlier. This compatibility table is not a recommendation to deploy unsupported interpreters.

## 9. Guided engineering lab — translated quantity errors

### 9.1 Problem and design contract

**Difficulty:** beginner to intermediate. **Associated lesson:** Sections 4–8. **Objective:** develop a small reusable validator that preserves a low-level cause, enriches a domain exception and presents a safe outward response. **Prerequisites:** functions, dictionaries, conditions, loops, Files 01–04, and the minimal class preview. Use Python 3.13 and its standard library; no dependencies. The lab processes one bounded synthetic quantity at a time. It is not the full Module 06 project, and no file handling, authentication, database or network is needed.

We will use the same quantity range and conversion policy established in File 01: exact built-in `str`, maximum 32 characters, default decimal string grammar of `int()`, and resulting integer 0–1000 inclusive. The grammar permits Python-supported surrounding whitespace, signs, leading zeros, underscores and Unicode decimal digits. It is not a strict ASCII protocol. Exact type checks are intentional in this teaching contract: wrong Python types are caller contract violations, not record-value errors. `record_number` must be an exact built-in `int` from 1 to 1,000,000 inclusive; booleans are excluded. The cap and response code are local instructional design decisions, not universal engineering rules. The record number is trusted only after that validation and is used in diagnostics, not in the outward rejection message.

| Input condition | Public function behavior | Cause policy |
|---|---|---|
| Text representing integer 0–1000 | Return exact int | No exception |
| Non-str argument | TypeError, `quantity must be supplied as text` | Do not translate |
| Text longer than 32 characters | RecordFormatError, `quantity text is too long` | No explicit cause |
| Text not convertible with `int` | RecordFormatError, `quantity must be integer text` | Preserve ValueError as explicit cause |
| Converted integer outside range | RecordRangeError, `quantity must be between 0 and 1000` | No explicit cause |
| Wrong record-number type | TypeError, `record number must be an integer` | Do not translate |
| Record number outside permitted range | ValueError, `record number outside supported range` | Do not translate |

`parse_quantity(raw)` has no printing or side effects beyond raising/returning. `parse_record(raw, record_number)` checks record metadata first, calls the parser, and adds exactly one note of the form `record N` to a propagated RecordError. `public_result(raw, record_number)` translates only RecordError into `{'ok': False, 'code': 'INVALID_RECORD', 'message': 'Provide a quantity from 0 to 1000 as integer text.'}`. On success it returns `{'ok': True, 'quantity': value}`. Unexpected errors and wrong Python types propagate to the calling application; the example assumes a boundary adapter has already supplied a string and a valid record number. If exposing this function over HTTP, a higher-level adapter must handle missing/non-string user fields appropriately, distinguish defects and report a generic failure safely. Do not classify every TypeError from arbitrary code as invalid user input.

### 9.2 Decompose before coding

```text
public_result(raw, record_number)
  |
  +-- parse_record: validate record metadata
       |
       +-- parse_quantity: validate type and length
           |
           +-- narrow try: int(raw)
           |      +-- conversion ValueError -> RecordFormatError from cause
           |
           +-- range check -> RecordRangeError if invalid
           +-- return int
       |
       +-- RecordError only -> add note, bare raise
  |
  +-- RecordError only -> fixed safe rejection dictionary
  +-- otherwise return success or propagate unexpected error
```

Why three functions? The parser owns its value contract and knows how to translate conversion errors. The record layer knows the record position, not how to parse integer text. The outward presentation layer owns the response policy, not diagnostics. This keeps business logic and presentation separate. The `try` covers only the operations for which each layer has an appropriate response. There is no blanket catch or silent default; the negative paths cannot accidentally return quantity zero, which is itself valid input.

### 9.3 Guided implementation

Save the following module as indicated. It is deliberately free of top-level demo printing so that importing it from the test script has no user-visible output. The imported module is a scratch artifact; detailed module packaging is learned in Module 08.

```python
# quantity_errors.py
class RecordError(ValueError):
    """Root for record-value validation failures."""


class RecordFormatError(RecordError):
    """Invalid text representation."""


class RecordRangeError(RecordError):
    """Parsed value outside the accepted domain."""


def parse_quantity(raw):
    """Return a quantity from 0 to 1000 or raise a documented error."""
    if type(raw) is not str:
        raise TypeError('quantity must be supplied as text')
    if len(raw) > 32:
        raise RecordFormatError('quantity text is too long')
    try:
        quantity = int(raw)
    except ValueError as original:
        raise RecordFormatError('quantity must be integer text') from original
    if not 0 <= quantity <= 1000:
        raise RecordRangeError('quantity must be between 0 and 1000')
    return quantity


def parse_record(raw, record_number):
    """Attach safe record-position information to record-value errors."""
    if type(record_number) is not int:
        raise TypeError('record number must be an integer')
    if not 1 <= record_number <= 1_000_000:
        raise ValueError('record number outside supported range')
    try:
        return parse_quantity(raw)
    except RecordError as error:
        error.add_note(f'record {record_number}')
        raise


def public_result(raw, record_number):
    """Example outward response for a known record-value failure only."""
    try:
        quantity = parse_record(raw, record_number)
    except RecordError:
        return {
            'ok': False,
            'code': 'INVALID_RECORD',
            'message': 'Provide a quantity from 0 to 1000 as integer text.',
        }
    return {'ok': True, 'quantity': quantity}
```

The `except ValueError` covers only integer conversion. `RecordRangeError` is raised outside that protected region, so it does not get incorrectly classified as a conversion error. For length and range failures, no lower-level failure occurred; inventing a cause would mislead. When the functions run during an unrelated active exception, Python may associate implicit context even with a direct raise; the contract only promises no explicit cause for these direct validations. When the parser receives a wrong Python type, it raises TypeError before conversion; this is not caught by RecordError. The record layer attaches a note to the already translated exception, then bare raise preserves that object's identity. No external response includes its message, cause, note or traceback by default; the outward error is a separately constructed dictionary. This example does not persist any diagnostic evidence. A real application that needs internal diagnostics must capture them in an authorized layer before discarding the exception, with bounded redaction and retention rules; do not indiscriminately log entire exception chains.

### 9.4 Run and trace

```python
# demo11_guided.py
from quantity_errors import RecordError, parse_record, public_result

for raw in ('42', 'abc', '-1', '0', '1000'):
    try:
        print('accepted', parse_record(raw, 3))
    except RecordError as error:
        cause = error.__cause__
        cause_name = type(cause).__name__ if cause is not None else 'none'
        print(type(error).__name__, cause_name, error.__notes__)
print(public_result('abc', 3))
```

Expected output:

```text
accepted 42
RecordFormatError ValueError ['record 3']
RecordRangeError none ['record 3']
accepted 0
accepted 1000
{'ok': False, 'code': 'INVALID_RECORD', 'message': 'Provide a quantity from 0 to 1000 as integer text.'}
```

| Step | Input 'abc' | Input '-1' | Input '42' |
|---|---|---|---|
| Record metadata | 3 accepted | 3 accepted | 3 accepted |
| Type/length | Accepted | Accepted | Accepted |
| Conversion | ValueError | -1 | 42 |
| Domain check | Not reached | RecordRangeError | Valid |
| Parser outward type | RecordFormatError | RecordRangeError | int return |
| Explicit cause | Conversion ValueError | None | Not applicable |
| Record note | record 3 | record 3 | Not applicable |
| Public result | Rejected | Rejected | Success |

For a dry run, draw the call stack for each column. Mark which layer has knowledge of the record number and which has knowledge of the input grammar. Explain why the range failure should not acquire a fabricated ValueError as its explicit cause. Then modify one synthetic input at a time to predict whitespace, signs, underscores, Unicode decimal digits and the exact 32-character boundary.

### 9.5 Test the contract rather than the traceback's typography

The following test script uses standard-library `unittest`. A `TestCase` groups tests; `assertEqual`, `assertIs`, `assertIsInstance` and related methods check behavior and fail explicitly. `with self.assertRaises(SomeError) as captured` is a test helper that expects a matching exception and provides the captured error through `.exception`; the resource-management meaning of `with` is taught in the next scheduled lesson. `assertRaises` accepts subclasses, so use a separate exact-type check when your contract promises a specific class. These unittest methods are not the Python `assert` statement and are not removed by `python -O`. The lab itself uses explicit validation. Use `python -m unittest -v test_quantity_errors` and then `python -O -m unittest -v test_quantity_errors` in your scratch directory. The expected final summary is 19 tests passing; actual duration varies. No packages are required.

```python
# test_quantity_errors.py
import unittest
from quantity_errors import (
    RecordError, RecordFormatError, RecordRangeError,
    parse_quantity, parse_record, public_result,
)


class QuantityTests(unittest.TestCase):
    def test_valid(self):
        self.assertEqual(parse_quantity('42'), 42)
        self.assertIs(type(parse_quantity('42')), int)

    def test_zero(self):
        self.assertEqual(parse_quantity('0'), 0)

    def test_upper(self):
        self.assertEqual(parse_quantity('1000'), 1000)

    def test_default_int_grammar(self):
        for raw, expected in [(' +0042 ', 42), ('1_000', 1000),
                              ('৪২', 42), ('-0', 0)]:
            with self.subTest(raw=raw):
                self.assertEqual(parse_quantity(raw), expected)

    def test_exact_length(self):
        self.assertEqual(parse_quantity('0' * 31 + '1'), 1)

    def test_too_long(self):
        with self.assertRaises(RecordFormatError) as captured:
            parse_quantity('0' * 33)
        self.assertIs(type(captured.exception), RecordFormatError)
        self.assertIsNone(captured.exception.__cause__)

    def test_conversion_chain(self):
        with self.assertRaises(RecordFormatError) as captured:
            parse_quantity('abc')
        error = captured.exception
        self.assertIs(type(error), RecordFormatError)
        self.assertEqual(str(error), 'quantity must be integer text')
        self.assertIs(type(error.__cause__), ValueError)
        self.assertIs(error.__cause__, error.__context__)
        self.assertTrue(error.__suppress_context__)

    def test_empty_and_fraction(self):
        for raw in ('', '   ', '2.5', '1__2'):
            with self.subTest(raw=raw):
                with self.assertRaises(RecordFormatError):
                    parse_quantity(raw)

    def test_lower_range(self):
        with self.assertRaises(RecordRangeError) as captured:
            parse_quantity('-1')
        self.assertIs(type(captured.exception), RecordRangeError)
        self.assertIsNone(captured.exception.__cause__)

    def test_upper_range(self):
        with self.assertRaises(RecordRangeError):
            parse_quantity('1001')

    def test_wrong_type(self):
        for raw in (None, True, 42, 3.5, b'42', []):
            with self.subTest(raw=raw):
                with self.assertRaises(TypeError):
                    parse_quantity(raw)

    def test_hierarchy(self):
        self.assertTrue(issubclass(RecordFormatError, RecordError))
        self.assertTrue(issubclass(RecordRangeError, ValueError))
        self.assertFalse(issubclass(TypeError, RecordError))

    def test_note_and_cause(self):
        with self.assertRaises(RecordError) as captured:
            parse_record('abc', 3)
        error = captured.exception
        self.assertIs(type(error), RecordFormatError)
        self.assertIs(type(error.__cause__), ValueError)
        self.assertEqual(error.__notes__, ['record 3'])
        self.assertEqual(error.args, ('quantity must be integer text',))

    def test_range_note(self):
        with self.assertRaises(RecordRangeError) as captured:
            parse_record('-1', 1_000_000)
        self.assertEqual(captured.exception.__notes__, ['record 1000000'])
        self.assertIsNone(captured.exception.__cause__)

    def test_metadata_type(self):
        for number in (True, '3', None):
            with self.subTest(number=number):
                with self.assertRaises(TypeError):
                    parse_record('42', number)

    def test_metadata_range(self):
        for number in (0, -1, 1_000_001):
            with self.subTest(number=number):
                with self.assertRaises(ValueError) as captured:
                    parse_record('42', number)
                self.assertIs(type(captured.exception), ValueError)

    def test_public_success(self):
        self.assertEqual(public_result('0', 1), {'ok': True, 'quantity': 0})

    def test_public_rejection(self):
        marker = 'SYNTHETIC_PRIVATE_MARKER'
        response = public_result(marker, 3)
        self.assertEqual(response, {
            'ok': False, 'code': 'INVALID_RECORD',
            'message': 'Provide a quantity from 0 to 1000 as integer text.',
        })
        self.assertNotIn(marker, str(response))
        self.assertNotIn('record 3', str(response))

    def test_public_wrong_type_propagates(self):
        with self.assertRaises(TypeError):
            public_result(None, 3)


if __name__ == '__main__':
    unittest.main()
```

Test design notes: an exception being raised is not sufficient if the wrong type is raised. The cause identity test detects a common mistake: constructing an error with the same text rather than retaining the actual cause. The note test detects losing context while translating a second time. The privacy marker test establishes that the fixed response excludes that marker, not that every possible internal traceback has been sanitized. The tests exercise both boundary endpoints; the result for valid zero prevents a careless truthiness check from treating zero as missing.

### 9.6 Verify that unexpected defects are not relabeled

A narrow exception contract must not turn a programming error into an invalid-input response. The following small controlled fault injection uses a function substitution in a scratch process; `unittest.mock.patch` temporarily substitutes the named module attribute and restores it on leaving its context. This is a test-only preview; advanced mocking belongs to Module 20. The conversion tests above execute real conversion and real validation rather than mocks. Use injection only to reach an otherwise artificial defect path.

```python
# demo12_fault.py
from unittest.mock import patch
import quantity_errors

failure = RuntimeError('synthetic implementation failure')
with patch('quantity_errors.parse_quantity', side_effect=failure):
    try:
        quantity_errors.public_result('42', 3)
    except RuntimeError as caught:
        print(caught is failure)
    else:
        raise RuntimeError('unexpected defect was swallowed')
print(quantity_errors.public_result('42', 3))
```

Expected output:

```text
True
{'ok': True, 'quantity': 42}
```

The outer RuntimeError is the injected object, not a RecordError. After the patch is removed the real parser works normally. A broad catch could make this test fail. No network, process crash or privilege changes are involved. Test-only temporary substitution is not a recommendation to patch production modules.

### 9.7 Guided variation and acceptance criteria

Make a copy of the scratch module before changing it. In one variation remove `from original` but keep the replacement error; predict which attribute changes and rerun the test suite. In a second variation replace `except RecordError` in `public_result` with `except Exception`; predict which negative test will fail. Restore the original after each variation and rerun. The objective is not to make tests fail permanently; it is to establish that tests can detect meaningful defects and that restoration is evidenced. Do not weaken or remove tests to obtain a pass.

The guided activity is complete only when the 19 test methods (including their subcases) pass in both execution modes, the injected failure propagates unchanged, you explain the distinction between source error and domain error, and you can manually produce a safe outward response for each documented outcome. Retain sanitized command output, your predictions, actual observations and one corrected defect. These are your learner deliverables, not claims that you already executed them.

## 10. Design trade-offs and troubleshooting

### 10.1 When should I translate?

| Situation | Preferred action | Reason |
|---|---|---|
| The lower-level error already expresses the caller's contract | Allow propagation, optionally annotate and re-raise | No unnecessary wrapper |
| Implementation error must become a stable domain error | Narrow catch and `raise DomainError(...) from exc` | Preserve causal evidence and abstraction |
| Domain precondition fails before any lower-level call | Raise domain error directly | No invented cause |
| The same object needs additional diagnostic context | Add note, bare raise | Preserve type, message and chain |
| A trusted diagnostic should hide a distracting implementation detail | Deliberate `from None` | Display policy only |
| Unexpected bug or control exception | Propagate to responsible boundary | Do not misclassify or silently suppress |
| Untrusted client needs an actionable response | Map known errors to a separate safe response | No raw diagnostic serialization |

Translation has a cost: new exception objects, additional stack information, API surface and extra tests. Wrapping at every function can produce noisy chains and make root-cause investigation harder. Translate only when crossing a meaningful interface and when the new type is useful to its caller. If no translation is needed, bare propagation is simpler. A single domain root is convenient for grouping expected outcomes, but excessively broad roots make unrelated failures indistinguishable. More child types can improve response selection but increase contract maintenance. Begin with a small taxonomy motivated by distinct caller actions.

### 10.2 Investigate unexpected diagnostic behavior

| Symptom | Likely cause | Investigation or correction |
|---|---|---|
| `__cause__` is None even though two tracebacks appear | Implicit context rather than explicit cause | Inspect `__context__`; choose explicit translation if appropriate |
| Earlier traceback disappears | `from None`, `chain=False`, or different reporting policy | Inspect actual attributes in an authorized synthetic environment |
| A handler for RecordError fails to catch TypeError | They are not related by inheritance | Review contract and handler policy; don't add broad catches blindly |
| An integer range failure looks like a conversion error | Try block is too broad | Narrow the protected conversion |
| Note appears twice | Same exception annotated at multiple points or re-used | Define one annotation owner per context and bound note count |
| `NoneType` error after adding a note | Assigned return value of add_note | Call method without replacing error |
| add_note raises TypeError | Argument is not text | Use a short static string or controlled formatting |
| `RuntimeError: No active exception to reraise` | Bare raise outside active exception handling | Place re-raise in handler or propagate explicitly with a contract |
| A public error reveals raw input | Used `str(cause)` or whole traceback | Build fixed safe response; audit all output channels |
| Handler throws a new exception | Reporting/cleanup defect | Read chain from last error to earlier cause/context; reproduce both paths |

Debugging workflow: reproduce with synthetic input → inspect final exception type → inspect explicit cause, then implicit context if needed → identify failing operation using traceback → compare with contract → narrow or correct one translation boundary → rerun positive, negative, identity, notes and privacy tests. Do not assume the oldest error is the only root cause. A second failure may be a separate defect. Do not suppress it simply to make the original message look cleaner.

### 10.3 Complexity, resources and safety

For an already allocated string of length n, validation checks type and length before conversion. A 32-character cap bounds the accepted conversion work for this lab, but it does not bound upstream allocation of the input. Python integer conversion need not have universally linear time for arbitrary large inputs. Range checks operate on small bounded accepted values. The lab uses no external resource; the test patch has a scoped lifetime and is restored on ordinary exit. The generated diagnostic objects may retain stack frames and input values. The size of a chain depends on the number of failures, stack depth, messages, notes and objects referenced by frames. Do not claim constant memory for arbitrary chains or batch retention of exception objects. Bound input at acquisition, number of errors, diagnostic size and note count in real systems. No measured latency or memory guarantees are made here; Module 21 covers profiling. No real resource-exhaustion demonstration is needed.

Privacy is an architecture property, not a property of an exception class. A fixed outer message helps, but the raw conversion ValueError can include its input, traceback source lines may contain literals, and even a record number may identify sensitive information in context. Avoid indiscriminate printing, exception serialization, capturing locals and forwarding traces to users. Distinguish three channels: controlled user-facing message, authorized internal diagnostics, and machine-oriented stable error code. Actual logs require access controls, redaction, size bounds and retention policy. In a real service, do not catch `BaseException` to hide interrupts or process exit. If a retry is appropriate for a known transient environmental failure, its owner must define bounded attempts and safe operation semantics; invalid quantity text is not transient. This lesson's caller maps invalid record values without retrying them; File 07 develops full policy.

## 11. Real-world engineering applications

| Area | Example low-level failure | Domain representation / response | Important boundary |
|---|---|---|---|
| Software engineering | Integer conversion | Invalid order quantity | Keep library independent of console output |
| Backend engineering | Parsed field violates schema | Stable invalid-request code | API adapter should not return stack traces |
| Data engineering | Record field cannot be converted | RecordFormatError with safe position | Report reject counts and avoid leaking raw rows |
| DevOps / SRE | Invalid numeric worker setting | Configuration error with cause | Invalid configuration is usually not retryable |
| Machine learning | Feature value not numeric | Feature validation error | Reject invalid data, do not silently substitute zero |
| MLOps | Model configuration incompatible | Domain configuration error | Separate invalid config from unavailable storage |
| Generative AI | Invalid token-budget setting | Request validation error | Do not include user prompts or API keys in notes |
| AI agents | Malformed tool arguments | Tool-input error code | Only retry when caller policy permits; unexpected tool bugs propagate |
| AI infrastructure | Invalid batch-size specification | Scheduling configuration error | Resource exhaustion is different from invalid value |

These are architectural examples, not claims about a particular framework's API. The same principle applies even when the concrete exception names change: a component owns its public failure semantics, retains useful diagnostics, and delegates response policy to the appropriate caller. Avoid forcing Python exception objects across process or network boundaries; use documented error representations there.

## 12. Independent practical exercises — attempt before requesting solutions

Use a fresh scratch script for each exercise, no external packages, services, secrets or production data. All exercises use Python 3.13 and the prerequisites already taught. The specifications below are the test oracles. No complete independent solutions are supplied. For each exercise first write a contract and predicted normal/boundary/invalid outcomes, then implement, trace a failure, test without relying on AI, and record observed output and remediation. Reuse unittest methods from Section 9. Keep fixtures small (at most 32-character text except explicitly bounded length tests, no more than ten records per example), run each script locally with a short time budget, and avoid persisting exception graphs. There are no external resources to release. If you use a temporary patch, restore it before the next test. Do not print real raw data. The acceptance criteria require exact types and evidence, not only successful execution.

### Exercise A — amount translator (foundational)

**Purpose:** implement an explicit cause independently. **Prerequisite:** Sections 5–7. **Task:** define `AmountError(ValueError)` and `parse_amount(raw)` for exact strings of at most 16 characters, using default `int` grammar and inclusive integer range 0–500. Non-str must raise TypeError; too long or out-of-range raises AmountError directly; conversion failure raises AmountError with the real ValueError as explicit cause. Use static safe messages; no printing inside parser. Return exact int. Unlike actual monetary amounts, this is an illustrative integer unit count, not currency precision guidance.

| Input | Expected |
|---|---|
| '0', '500' | 0, 500 |
| ' +12 ' | 12 |
| 'abc', '', '1.5' | AmountError with ValueError cause |
| '-1', '501', '0' repeated 17 times | AmountError, no explicit cause |
| None, True, 4 | TypeError |

**Implementation guidance:** separate type, length, conversion and range before coding. Hint 1: draw the narrow try region. Hint 2: use the inherited constructor. Hint 3: compare cause type and identity with context in a test. Trace the conversion and range paths manually. **Deliverables:** parser, contract, at least one test per table row and both endpoints, sanitized output, explanation of why a range failure has no explicit cause. **Acceptance:** all cases meet the contract, wrong-type failures propagate, no raw input in outer message. **Common mistake:** catching your own range exception inside conversion handling. Repair by narrowing the try. The fixed length and small integer bound the exercise; no I/O or cleanup beyond scratch files.

### Exercise B — annotate without translation (intermediate)

**Purpose:** preserve exception identity and append safe notes. **Prerequisite:** Sections 6 and 8. **Task:** create `process_record(raw, number)` using your Exercise A parser. Accept exact integer number 1–100; wrong type raises TypeError, out-of-range raises ValueError before parsing. Catch only AmountError, append `record N`, then bare raise. A second layer `process_batch_item(raw, number)` adds one static note `batch training` to AmountError and re-raises. Both layers return the original valid amount unchanged. You may use a test-only capturing wrapper to observe the same exception in each layer, but do not keep a global collection of exceptions.

| Input | Expected |
|---|---|
| ('12', 1) | 12 |
| ('abc', 3) | AmountError; explicit cause ValueError; notes `['record 3', 'batch training']` |
| ('501', 100) | AmountError; no explicit cause; notes in same order |
| ('12', True) | TypeError before parser |
| ('12', 0) | ValueError before parser |

**Guidance:** sketch layer responsibilities; decide which layer owns each note. Hint: the note return value is None; do not assign it. For an identity probe, have a test helper deliberately raise a pre-created AmountError through the annotation layer and compare with `is`; use a fresh object per case. **Deliverables:** annotated functions, normal and failure tests, identity and note-order evidence. **Acceptance:** no new wrapper, existing cause retained, exactly two notes for the two-layer failure, no note added to TypeError. **Common mistake:** replacing bare raise with a new exception; inspect identity and cause to debug. Bounded two notes per propagated failure.

### Exercise C — domain taxonomy and safe presentation (intermediate)

**Purpose:** design a small public error contract that differentiates caller actions. **Prerequisite:** Sections 7–10. **Task:** build `parse_workers(raw)` for exact str, 1–8 ASCII digits (only `0`–`9`), integer range 1–64 inclusive. Define `WorkerError(ValueError)` with children `WorkerFormatError` and `WorkerRangeError`. TypeError for wrong Python argument type. Grammar and range failures are direct validations and must not invent explicit causes. After explicit grammar validation, integer conversion on these tiny valid strings should succeed; do not artificially inject a conversion failure into a normal grammar case. Implement `worker_response(raw)` returning `{'ok': True, 'workers': n}` or `{'ok': False, 'code': 'BAD_FORMAT'}` / `{'ok': False, 'code': 'BAD_RANGE'}` for the corresponding type. Wrong Python types and unrelated errors propagate.

| Input | Expected |
|---|---|
| '1', '64', '0002' | Success with 1, 64, 2 |
| '0', '65' | BAD_RANGE |
| '', '1_0', ' 2', '+2', '৪২', '123456789' | BAD_FORMAT |
| None, True, 2 | TypeError |

**Guidance:** write a grammar predicate before conversion, then range predicate. Hint: `isdigit()` alone accepts non-ASCII digits. Use explicit character membership. Map by exception type rather than text. Put sibling handlers in clear order; don't insert the parent before them. Add a synthetic marker test and a controlled unrelated RuntimeError injection. **Deliverables:** hierarchy sketch, implementation, test matrix, one mutated-handler test that fails and restoration proof. **Acceptance:** exact success/failure schema and code, no marker or traceback exposed, no broad catch, correct boundary behavior. The cap applies to already allocated input, not upstream size. No real infrastructure operation.

### Exercise D — diagnose chain visibility and contract regressions (advanced within scope)

**Purpose:** distinguish diagnostic visibility from information deletion and demonstrate tests detect errors. **Prerequisite:** Sections 5–9. **Task:** write three independent functions that fail on the same synthetic malformed token: implicit translation, explicit translation, and deliberate `from None`. Use the same outer custom type and safe message. Catch outside each function and inspect the three attributes, then render with `traceback.format_exception`. Create a separate outward response that does not include diagnostic content. Add a note `record 3` to the outer error; verify its presence in diagnostic rendering. Do not expose raw errors to the response. Use a token such as `SYNTHETIC_MARKER` rather than any real secret.

| Case | Expected relationship |
|---|---|
| Implicit | context is ValueError; cause None; suppression false |
| Explicit | cause is context and type ValueError; suppression true |
| From None | context is ValueError; cause None; suppression true |
| Outward response | No marker, traceback, cause text or note |

**Guidance:** before implementation write a table of expected attributes; use type and identity checks rather than exact traceback strings. Hint: a hidden context remains reachable. Verify explicit cause is rendered; suppressed context is not rendered by default. Then temporarily mutate explicit translation to implicit translation and show the test for explicit cause fails; restore. **Deliverables:** three functions, attribute matrix, sanitized diagnostic example, safe response test and before/after regression evidence. **Acceptance:** all attribute relationships correct, notes preserved, unrelated errors not swallowed, mutation detected and restored. Do not claim `from None` redacts all diagnostics. Scope the exception references to your test, avoid retaining raw objects after investigation.

## 13. Knowledge assessment and independent defence

Answer before consulting documentation, AI or the preceding examples. The assessment is intentionally not accompanied by complete solutions. Use a minimal synthetic script to settle any disputed prediction, record what happened and explain why.

1. Define an exception object, an implicit context and an explicit cause.
2. What is the difference between `__cause__` and `__context__` when you translate inside a handler?
3. Why is `__suppress_context__` true after an explicit non-None cause, and why can the cause still be displayed?
4. Does `from None` erase the previous exception? How would you demonstrate the answer?
5. Why does an `except ValueError` match a RecordError subclass but not an unrelated RuntimeError whose cause is a ValueError?
6. What happens when the error-reporting code itself raises KeyError inside a ValueError handler?
7. Predict the difference between bare `raise` and `raise error` for traceback entries.
8. What happens if bare raise is executed with no active exception?
9. Why not translate at every function boundary?
10. Why should a direct range validation error not invent a low-level cause?
11. Why is deriving a normal validation error from BaseException inappropriate?
12. When is a ValueError root an appropriate public contract, and when would an Exception root be clearer?
13. What does `add_note` return? What is its accepted argument type?
14. How are notes ordered, and do they change `str(error)` or `error.args`?
15. What Python version introduced notes? What must change when targeting an earlier version?
16. Why is note text a poor machine-readable contract?
17. Why might retaining thousands of exception objects consume more memory than retaining bounded error codes?
18. How can a safe top-level message still coexist with an unsafe internal trace?
19. Why should a caller not retry a malformed quantity just because an exception occurred?
20. Design a test that detects an accidental omission of `from exc` without asserting exact traceback text.
21. Explain the three layers of the guided lab and why the outward layer must not catch every exception.
22. Identify one error type and note policy you would use in an ML feature validator. Explain which failures must remain outside that family.

**Independent defence:** draw the guided chain without referring to the file, then implement a fresh validator for a small configuration value in 20–30 minutes without AI. Choose a different range from the guided lab, state it first, create a domain base and one child only if caller actions justify it, add a validated position note, and demonstrate success, malformed representation, range violation, wrong Python type and injected unexpected failure. Explain every line, including why the public response does not expose the cause. The time range is a practice estimate, not a pass condition; correctness and independence are the criteria.

## 14. AI-assisted coding verification

AI may propose a plausible error hierarchy while removing a critical failure path. Treat its suggestion as unverified code. Write the error contract, acceptance cases and predicted attributes yourself before requesting help. During a review, check whether the code replaces real conversion with mocks, drops `from exc`, catches Exception indiscriminately, adds unbounded notes, uses a message substring instead of a type, or removes negative tests. Check whether the AI claims `from None` destroys the original error. Prove the behavior with a tiny script rather than accepting the claim.

Recommended review sequence: independently implement Exercise A → ask AI for a review only after testing → inspect its diff line by line → keep the original test oracle → add one holdout case the suggested implementation did not see → run normal and optimized tests → intentionally mutate one line and confirm a test fails → restore and rerun → explain the solution without AI. For the privacy case, use a synthetic marker and check every response field; never paste genuine credentials, confidential traces or raw production records into an AI tool. Do not approve a change simply because tests were deleted, assertions weakened or the model says it ran a command. Actual local output is required. If you cannot explain the code without AI, return to the simpler demonstrations.

## 15. Completion evidence and mastery gate

Keep a short evidence record in your own learning workspace, not in the canonical lesson. Suggested columns:

| Requirement | Expected | Actual | Evidence | Status |
|---|---|---|---|---|
| Implicit and explicit relationships | Correct context/cause identity | Learner records | Script and output | Pending |
| Suppression | Context retained; hidden in default display | Learner records | Attribute test | Pending |
| Notes | Ordered, same exception, safe text | Learner records | Note test | Pending |
| Domain family | Specific and parent catches behave correctly | Learner records | Test matrix | Pending |
| Guided tests | 19 methods pass in normal and optimized execution | Learner records | Commands and output | Pending |
| Unexpected failure | Same injected error propagates | Learner records | Fault test | Pending |
| Test integrity | Both guided mutations detected and restored | Learner records | Before/after output | Pending |
| Independent exercises | Contracts, tests and explanations complete | Learner records | Scratch scripts | Pending |
| Safe public response | No marker or diagnostic disclosure | Learner records | Negative test | Pending |
| Independent defence | Explain decisions without AI | Learner records | Teach-back notes | Pending |

Record date, Python version, interpreter path (redact personal directories in shared evidence), OS, dependency assumptions, exact command, synthetic fixture, expected and actual result, pass/fail, remediation and remaining limitations. Do not equate code written with code executed, a simulated fault with a real external outage, or an author-tested example with your own mastery. No benchmark or production-readiness certification is implied.

**Proposed lesson gate:** all critical cases above must be demonstrated, with a correct explanation of chaining, notes, inheritance and safe error representation. Answer at least 18 of 22 assessment questions accurately and remediate every gap, regardless of score; all independent contracts must pass their stated acceptance checks. Any missing cause, swallowed unexpected error, secret disclosure, false execution claim or unverified independent implementation blocks completion. This threshold is an instructional choice for this lesson, not a substitute for the module or stage gate. If blocked, reproduce the smallest failing example, repair, rerun regressions and reassess. Revisit the core attribute matrix after a day and a week. Learning status remains pending until you supply evidence.

## 16. Summary and next lesson

- Implicit context is automatic; explicit cause is deliberate. Both link objects rather than merely formatting strings.
- `from None` hides implicit context in normal rendering; it does not delete it or guarantee privacy.
- Use bare raise when propagating the active exception; translate only at a meaningful boundary.
- Notes add ordered human diagnostic strings to the same exception and require Python 3.11+.
- Custom subclasses express domain failure contracts; select appropriate ancestors and specific handlers.
- Tests must verify type, identity, cause, notes, behavior and safe outward response; do not catch unexpected defects as invalid input.

Next scheduled lesson (06/14 in Module 06, 06/88 in the category): `SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md`. The filename numbering is intentional: File 06 belongs to SC01 and is studied before File 05. The next topic builds upon File 03–04 cleanup rules and this lesson's understanding of failures during handling. File 07 will then develop full boundary validation and recovery policy. Do not start the module project until its required lessons and learning checks are complete.
