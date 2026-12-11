# 04 — Exception Hierarchy, Specific Catches, and Cleanup

> **Lesson 06.04 · SC01 — Error Taxonomy and Exception Handling**  
> **Category:** C02-Practical Python and Data Processing  
> **Stage:** 01-Programming & Computational Thinking  
> **Discipline:** 02-Python Programming & DSA  
> **Module:** 06-Exceptions-Validation-and-Resource-Management  
> **Teaching baseline:** Python 3.13; built-ins and standard library only.  
> **Suggested study time:** 3–4 hours including independent practice; progress by demonstrated competence, not elapsed time.

## 1. Purpose and learning outcomes

A reliable application must not treat every failure in the same way. If a file is missing, a user may be able to select a different file. If access is denied, an authorized administrator may need to review permissions. If a function has a programming defect, asking the user to correct the file will not help. In all three situations, any resources that the program already acquired must still be released appropriately.

File 01 introduced useful exceptions and validated quantities. File 02 taught how to diagnose errors using their type and traceback. File 03 established the mechanics of `try`, `except`, `else`, `finally`, and `raise`. This lesson brings those skills together: select handlers using the exception hierarchy, decide where responsibility lies, and prove that a failure does not leave an acquired resource open.

By the end, you should be able to independently:

- Draw and explain the relevant portion of Python's built-in exception hierarchy.
- Distinguish `BaseException` from `Exception`; explain why catching every exception is unsafe.
- Predict which handler runs when parent, child, and unrelated exception types are involved.
- Distinguish missing-file, permission, other I/O, conversion, and unexpected programming failures.
- Keep `try` blocks narrow and use grouped catches only when the response really is the same.
- Trace an exception through several function calls and choose the layer responsible for handling it.
- Distinguish successful acquisition, failed acquisition, successful use, failed use, and failed cleanup.
- Demonstrate an actual resource closing on normal return and on propagated failure, without relying on garbage collection.
- Design and test a caller-owned response to expected failures without converting unexpected failures to success.

### 1.1 Scope and boundaries

You do not need to implement classes yet. Treat a class as a category of objects and a subclass as a more specific category; Module 10 will explain class design in depth. Here we inspect existing exception types and use a small callable-based test probe. File 06 owns custom exceptions, chaining and notes; File 05 owns `with` and file-handle lifetime in detail; Files 07–08 own full recovery policy and assertion safety. Module 07 owns filesystem, file formats, CLI and logs; 09 owns systematic automated testing; 12 owns context-manager implementation; 14 owns database/network/subprocess lifecycles; 17–18 own hardened security and production observability; 19 owns cancellation and concurrency; 21 owns measured performance; 27 owns CPython internals. Exception groups are mentioned only to avoid overgeneralizing ordinary `except`; `except*` is not a required skill here.

## 2. Prerequisites and entry diagnostic

| Previous learning | Required skill | Remediation |
|---|---|---|
| Computer Fundamentals | Distinguish a file, path, process and permission; run a script as a normal user | Terminal and filesystem lessons |
| C01 Modules 01–03 | State a contract; use conditions, comparisons, strings and small loops | Preconditions, types and control flow |
| C01 Modules 04–05 | Define and call functions; pass functions as values; read small lists/dicts | Function contracts, first-class functions, collections |
| 06.01 | Explain `ValueError` vs `TypeError`; validate input with explicit checks | Reimplement the quantity parser |
| 06.02 | Identify failing statement and exception type from traceback | Reproduce a conversion error |
| 06.03 | Predict `try`, `except`, `else`, `finally` and bare `raise` | Trace the four ordinary paths |

Before studying further, predict these results without AI: `int('bad')`, `int(None)`, `10 / 0`; explain why a statement after a failed conversion inside `try` is skipped; describe whether a `finally` suite runs when a matching handler returns. Cues: ValueError, TypeError, ZeroDivisionError; control has left the protected suite; ordinary return still executes finally. If you cannot explain all five, revise Files 01–03 first. Then draw a function call chain of three functions and identify the caller of each. Do not claim prerequisite mastery based on reading alone.

## 3. Study workflow and safe environment

Use an existing Python 3.13 installation and a private scratch working directory that is not a production repository. Run `python --version` and record the interpreter with `python -c "import sys; print(sys.executable)"`. On systems where `python` is not the selected Python 3 command, substitute `python3` or `py -3.13` consistently. No packages, credentials, network, GPU or privileged commands are required. Use synthetic data only. Save each marked Python block under its indicated filename in the scratch directory; these are learner-created temporary scripts, not additions to the curriculum tree. Run `python filename.py` from that directory. Examples are self-contained unless stated otherwise. Printed outputs below are expected results; record your own observed results separately.

Predict → execute → compare → explain → vary one condition → test negative cases → implement independently → record evidence. Use only the supplied tiny fixtures. The only real filesystem demo creates a private temporary directory and writes a two-character synthetic value; it removes the fixture on normal and ordinary exceptional exits. Do not change permissions, run as administrator, target existing files, inspect private paths, or deliberately terminate a process to test cleanup. Use the injected permission error instead. A process crash may leave scratch artifacts; inspect only your own scratch directory before removing any leftovers. No destructive cleanup of unrelated files is authorized.

## 4. A hierarchy is a relationship, not a list of messages

### 4.1 Terminology

| Term | Meaning in this lesson |
|---|---|
| Class/type | A category describing an object's behavior; e.g. `ValueError` |
| Instance | One object of a class; e.g. `ValueError('quantity invalid')` |
| Parent/base class | A more general class in an inheritance relationship |
| Child/subclass | A more specific class that inherits from a parent |
| Handler | An `except` suite selected by Python for a matching exception |
| Propagation | Passing an unhandled exception outward through enclosing scopes and callers |
| Recovery | An explicit response that restores a valid continuation or reports rejection without pretending success |
| Resource ownership | Responsibility to release an acquired resource or explicitly transfer that obligation |
| Cleanup | Releasing an acquired resource or restoring owned state when use ends |

Think of a filing system: a missing-file error is a kind of operating-system-related error. A handler for the general category may accept it, but a handler for missing files does not accept every operating-system error. The direction matters. The analogy does not mean that an exception is stored in a folder; it is an object whose type has inheritance relationships.

### 4.2 Selected built-in exception hierarchy

```text
BaseException
├── SystemExit
├── KeyboardInterrupt
├── GeneratorExit
├── BaseExceptionGroup       (Python 3.11+, awareness only)
│   └── ExceptionGroup       (also derives from Exception)
└── Exception
    ├── ArithmeticError
    │   ├── ZeroDivisionError
    │   └── OverflowError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── OSError
    │   ├── FileNotFoundError
    │   ├── PermissionError
    │   ├── IsADirectoryError
    │   ├── NotADirectoryError
    │   ├── TimeoutError
    │   └── ConnectionError
    │       ├── ConnectionRefusedError
    │       └── ConnectionResetError
    ├── ValueError
    │   └── UnicodeError
    │       ├── UnicodeDecodeError
    │       └── UnicodeEncodeError
    ├── TypeError
    ├── RuntimeError
    │   └── NotImplementedError
    ├── NameError
    │   └── UnboundLocalError
    ├── SyntaxError
    │   └── IndentationError
    │       └── TabError
    ├── AssertionError
    ├── AttributeError
    ├── StopIteration
    └── ExceptionGroup       (same class shown above, two parents)
```

This is a selected map, not a complete inventory. A line connecting two nodes represents a subclass relationship, not a guarantee of recoverability. `ExceptionGroup` has two parent relationships and is shown twice to preserve both; ordinary `except` does not split its contained failures. Groups, iteration protocols and advanced inheritance are not required here. A syntax error in the same source file can prevent the surrounding code from starting at all, even though `SyntaxError` belongs to the hierarchy; File 02 explained that distinction.

### 4.3 Inspect type relationships rather than guessing

`type(obj)` returns its actual type. `isinstance(obj, class_or_tuple)` checks whether an object belongs to the specified type or a related subclass (for the built-in classes here). `issubclass(child, parent)` checks a relationship between classes. Do not confuse a class with an instance. For a FileNotFoundError instance, `type(problem) is OSError` is false while `isinstance(problem, OSError)` is true.

```python
# run: hierarchy.py
problem = FileNotFoundError('synthetic missing input')
print(type(problem).__name__)
print(type(problem) is OSError)
print(isinstance(problem, OSError))
print(isinstance(problem, Exception))
print(issubclass(PermissionError, OSError))
print(issubclass(OSError, PermissionError))
print(issubclass(KeyboardInterrupt, Exception))
print(issubclass(SystemExit, BaseException))
print(issubclass(UnicodeDecodeError, ValueError))
```

Expected output:

```text
FileNotFoundError
False
True
True
True
False
False
True
True
```

The expressions do not raise these errors; they inspect class relationships. `.__name__` is the class name, used here for learning and not as a production error-routing key. Python uses the class relationship when matching ordinary handlers; matching does not depend on the error message. Renaming the message would not alter the handler selection. Do not compare strings such as `'FileNotFoundError' in str(problem)` to decide recovery. Localized text, Python versions, and OS messages vary.

## 5. BaseException versus Exception

`BaseException` is the common base. `Exception` covers ordinary application exceptions and most built-in errors you encounter in practical code. `KeyboardInterrupt`, `SystemExit`, and `GeneratorExit` are not subclasses of `Exception`. They serve control/lifecycle purposes: a typical interactive interrupt, interpreter exit request, and generator closing, respectively. These are not merely malformed user input. Do not deliberately interrupt your own process or call a real shutdown in this exercise; the following code raises synthetic objects under an outer diagnostic handler. A process receiving a forceful OS kill may not execute Python cleanup at all.

```python
# run: control_exceptions.py
for failure in (ValueError('bad data'), KeyboardInterrupt(), SystemExit(2), GeneratorExit()):
    try:
        try:
            raise failure
        except Exception:
            print('inner: ordinary exception')
    except (KeyboardInterrupt, SystemExit, GeneratorExit) as problem:
        print('outer demonstration:', type(problem).__name__)
```

Expected output:

```text
inner: ordinary exception
outer demonstration: KeyboardInterrupt
outer demonstration: SystemExit
outer demonstration: GeneratorExit
```

The outer handler is deliberately present only so the finite demonstration continues. Production code should not routinely intercept these control exceptions. A top-level program that has an explicit interruption policy may handle a particular one, perform bounded cleanup and terminate appropriately. A generator may have its own protocol; do not invent one here. `except:` matches raised exceptions regardless of their class, as does `except BaseException:` for ordinary matching of these types. Using either to continue with a default output can prevent shutdown and hide defects. Even `except Exception:` is too broad for most local operations: it would catch an unrelated `NameError`, `AssertionError`, or `MemoryError`, among many others. Cleanup should generally be implemented with `finally` (and later `with`), not by capturing all possible exceptions simply to release resources.

## 6. Specific catches, ordering, and narrow regions

### 6.1 Choose a handler by both type and response

An ordinary `try` with several handlers checks them from top to bottom. The first matching handler is executed; Python does not search for the most specific handler automatically. A parent catches its children; a child does not catch its parent or a sibling. If no handler matches, propagation continues. A failure inside a selected handler does not restart matching among its siblings; File 03 demonstrated this.

```text
try raises a FileNotFoundError
           |
           v
except FileNotFoundError? -- yes --> missing-file response --> finish construct
           | no
           v
except PermissionError?   -- yes --> access-denied response
           | no
           v
except OSError?           -- yes --> broader I/O response / re-raise
           | no
           v
propagate to caller
```

```python
# run: handler_order.py
def specific_first(problem):
    try:
        raise problem
    except FileNotFoundError:
        return 'missing'
    except PermissionError:
        return 'denied'
    except OSError:
        return 'other I/O'


def broad_first(problem):  # intentional bad ordering
    try:
        raise problem
    except OSError:
        return 'other I/O'
    except FileNotFoundError:
        return 'missing'  # unreachable for FileNotFoundError


for cls in (FileNotFoundError, PermissionError, OSError, IsADirectoryError):
    print(cls.__name__, specific_first(cls('synthetic')))
print('bad ordering:', broad_first(FileNotFoundError('synthetic')))
try:
    specific_first(ValueError('unrelated'))
except ValueError:
    print('unrelated reached caller')
```

Expected output:

```text
FileNotFoundError missing
PermissionError denied
OSError other I/O
IsADirectoryError other I/O
bad ordering: other I/O
unrelated reached caller
```

The broad-first function compiles under the teaching baseline but violates the intended policy. A missing file is matched by `OSError`, so its specific message is never selected. This is a logic defect rather than necessarily a syntax error. Put specific handlers before their broad ancestors; do not rely on a linter to enforce business correctness.

### 6.2 Common built-in classes and reasonable interpretations

| Exception | Typical trigger | Example response (context matters) |
|---|---|---|
| `ValueError` | Invalid value for an accepted type | Reject invalid field, but only at the actual validation operation |
| `TypeError` | Unsupported type or incorrect call | Reject an external wrong-type input when that is the contract; otherwise diagnose a defect |
| `FileNotFoundError` | Requested path/component unavailable | Ask for an existing approved input; required startup config may instead be fatal |
| `PermissionError` | OS denies an operation | Report access issue; request authorized review, never bypass access controls |
| `IsADirectoryError` / `NotADirectoryError` | Unexpected filesystem object/path component | Correct the path in an authorized directory |
| `TimeoutError` | A timed operation expires | May be retryable with a documented bounded, safe policy; outcome can be uncertain |
| `OSError` | Other system-related failures | Preserve diagnostic details internally; do not assume every one is transient |
| `UnicodeDecodeError` | Bytes cannot be decoded by chosen rules | Report encoding failure, not invalid numeric value |
| `KeyError` / `IndexError` | Missing mapping key / invalid index | Expected absence or a programming defect, depending on contract |
| `ZeroDivisionError` | Arithmetic division by zero | Reject invalid divisor if permitted by contract; otherwise investigate |
| `NameError` / `AttributeError` | Name or attribute not available | Usually investigate a defect unless API explicitly defines expected absence |
| `RuntimeError` | A runtime failure not represented more precisely | Preserve and investigate; not a universal recovery signal |

Exception type alone does not establish cause, blame, permission, or whether retry is safe. `OSError` instances may carry `errno` (an OS-related error number), `filename`, and other information, but these may be absent or platform dependent and may contain sensitive paths. `IOError` is an alias of `OSError` in this baseline. `OSError` constructed with certain errno values may itself return a more specific built-in subclass. Do not hardcode a platform's numeric error codes. Use the documented types where available; keep messages safe.

```python
# run: os_error_details.py
import errno

for code in (errno.ENOENT, errno.EACCES):
    problem = OSError(code, 'synthetic failure', 'private-demo.txt')
    print(type(problem).__name__, problem.errno == code)
print(IOError is OSError)
```

Expected output on the baseline:

```text
FileNotFoundError True
PermissionError True
True
```

These objects are constructed, not triggered by real OS permissions. Never print full `problem.filename` or `str(problem)` into a public response; this example only displays type and a boolean. A subclass constructor and other error-producing APIs need not populate all attributes.

### 6.3 Grouping exceptions with the same treatment

`except (TypeError, ValueError):` matches either class and their subclasses. Group only when the exact protected operation and the response justify treating them the same. Do not write `except TypeError or ValueError:`: it evaluates an expression that selects the first truthy class rather than specifying two alternatives. Parentheses around the tuple are appropriate for Python 3.13.

```python
# run: grouped_catches.py
for raw in ('42', 'bad', None):
    try:
        quantity = int(raw)
    except (TypeError, ValueError):
        print('reject: supply integer text')
    else:
        print('converted:', quantity)
```

Expected output:

```text
converted: 42
reject: supply integer text
reject: supply integer text
```

This tiny conversion example is not a complete quantity contract: `int` accepts more than strings and can truncate floats. In the later lab we require text, a length bound and a range. Do not place conversion, file reading, business calculation and publication in the same broad catch. `UnicodeDecodeError` is a subclass of `ValueError`, so `except ValueError` around decoding and numeric conversion might incorrectly label corrupt text as a bad quantity. Isolate the operation for which the failure is expected.

```python
# run: narrow_scope.py
def unsafe(raw_bytes):  # intentional misclassification
    try:
        return int(raw_bytes.decode('utf-8'))
    except ValueError:
        return 'bad quantity'


def precise(raw_bytes):
    text = raw_bytes.decode('utf-8')  # encoding failure belongs to caller
    try:
        return int(text)
    except ValueError:
        return 'bad quantity'


print(unsafe(b'\xff'))
print(precise(b'bad'))
try:
    precise(b'\xff')
except UnicodeDecodeError:
    print('encoding failure reached caller')
```

Expected output:

```text
bad quantity
bad quantity
encoding failure reached caller
```

The first function loses the cause classification; the second returns an explicit teaching rejection only for conversion. Real interfaces should distinguish result and rejection structurally (the integrated lab uses a boolean tag). `bytes.decode` is a small preview; the full encoding model belongs to Modules 07 and 15. No external bytes or file are processed.

## 7. Exception propagation and responsibility

### 7.1 Trace the call chain

When a raised exception is not handled within a function, the ordinary execution of that call ends and control transfers outward to the nearest matching surrounding handler, if any. Local `finally` suites are executed as their constructs are left. The caller does not receive a normal return value. Unhandled exceptions reaching the main thread's top level generally produce a traceback and terminate the script with a failure status; interactive interpreters and other execution environments may behave differently. No failed call magically restarts. Side effects completed before the failure are not rolled back automatically.

```python
# run: propagation.py
def parse(raw):
    print('parse entered')
    return int(raw)


def transform(raw):
    try:
        return parse(raw) * 2
    finally:
        print('transform cleanup')


def caller(raw):
    try:
        value = transform(raw)
    except ValueError:
        print('caller rejected input')
    else:
        print('caller accepted:', value)


caller('3')
caller('bad')
try:
    caller(None)
except TypeError:
    print('outer caller received unexpected type')
```

Expected output:

```text
parse entered
transform cleanup
caller accepted: 6
parse entered
transform cleanup
caller rejected input
parse entered
transform cleanup
outer caller received unexpected type
```

| Input | Parse outcome | Transform finally | Caller handler | Outer handler |
|---|---|---|---|---|
| `'3'` | returns 3 | executes before returning 6 | no | no |
| `'bad'` | ValueError | executes before propagation | ValueError | no |
| `None` | TypeError | executes before propagation | unmatched | TypeError |

In a real contract that explicitly accepts only text, a wrong type from a user may be expected; this demonstration chooses a caller policy that handles conversion ValueError only. It is the boundary contract, not a universal rule, that defines the expected error. The print statement is a cleanup marker, not a real resource release; the next section verifies actual state.

### 7.2 Choosing the handling layer

```text
external caller / application boundary  --> chooses user response or terminates
             |
             v
service or orchestrator                 --> decides whether continuation is valid
             |
             v
adapter that acquired a resource        --> releases resource when use ends
             |
             v
parser / domain function                --> returns validated result or raises
```

A parser does not know whether the overall job can continue without a record. A storage adapter knows whether it acquired a handle, but might not know whether the user should select another file. A batch coordinator knows its accounting contract. The application entry point knows how to indicate failure to its caller. Handle where you can make a correct decision; otherwise allow propagation. Bare `raise` inside an active handler can preserve the same exception after recording a safe category. File 06 adds more detailed cause preservation.

A broad `Exception` handler may be useful at an outer boundary to prevent raw diagnostics being sent to a user and to mark an operation failed. It must not pretend success or automatically continue an inconsistent workflow. An example boundary later in the lab returns nonzero status for an unexpected exception; production systems also need authorized internal diagnostics and appropriate process/request lifecycle policies. Do not apply this boundary pattern to every helper.

## 8. Cleanup ownership: who acquired what?

### 8.1 Resource lifetime model

A resource is something the program uses that has a finite lifetime or capacity: an open file, network connection, database connection, lock, temporary directory, or in-memory stream. A reference to the object is not the same as an obligation to close it. The owner is the component responsible for release, unless that obligation is explicitly transferred. A borrower may use it but must not close it unexpectedly.

| State | Meaning | Required behavior |
|---|---|---|
| Not acquired | No handle returned | Do not release an unassigned handle |
| Acquired | Acquisition succeeded | Arrange cleanup immediately |
| In use | Work is using the acquired handle | Stop safely when work fails |
| Released | Cleanup succeeded | Do not use it again; observe release when possible |
| Cleanup failed | Release raised or completion is uncertain | Do not assert release or return success; preserve diagnostic evidence |

```text
acquire ---- failure ----------------> report/propagate (no returned handle)
   |
 success
   v
try: use ---- normal or exceptional --> finally: release
                                         |          |
                                      success      failure
                                         |          |
                              return / propagate   propagate cleanup failure
```

If acquisition itself allocates a resource and then raises before returning it, the acquiring API must own that partial cleanup or expose an explicit contract for recovery. A caller cannot close an object it never received. With multiple resources, arrange cleanup for each successfully acquired one and release them in reverse order when dependencies require it. If the second acquisition fails, the first still needs cleanup. Detailed context-manager composition comes later. A release does not undo writes, refund API charges, commit/rollback a database transaction, or guarantee durability; those require separate contracts.

### 8.2 Demonstration with observable state

`io.StringIO(initial_text)` is an in-memory text stream. `.read(n)` reads at most n characters, `.close()` closes it, and `.closed` lets us inspect its closed state. It is not an OS file descriptor. File 05 will deepen real file ownership; using this tiny stream here makes failure injection deterministic.

```python
# run: ownership.py
from io import StringIO


def read_owned(stream):  # caller explicitly transfers close responsibility
    try:
        return int(stream.read(33))
    finally:
        stream.close()


for raw in ('12', 'bad'):
    handle = StringIO(raw)
    try:
        print('result:', read_owned(handle))
    except ValueError:
        print('caller saw invalid text')
    print('closed:', handle.closed)

borrowed = StringIO('7')
try:
    print('borrowed result:', int(borrowed.read(33)))
    print('borrowed closed during use:', borrowed.closed)
finally:
    borrowed.close()
print('owner closed:', borrowed.closed)
```

Expected output:

```text
result: 12
closed: True
caller saw invalid text
closed: True
borrowed result: 7
borrowed closed during use: False
owner closed: True
```

`read_owned` demonstrates a transfer contract, not a general recommendation that every function close its arguments. A caller expecting to use a borrowed stream afterwards would be surprised by that design. The example reads at most 33 characters but does not validate range or reject truncation; use only the literal fixture. For arbitrary input a bounded read must include a length check so an oversized input cannot be accepted as a valid prefix. The guided lab does this.

### 8.3 Partial acquisition and cleanup order

```python
# run: partial_acquisition.py
from io import StringIO


def acquire_second(fail):
    if fail:
        raise PermissionError('synthetic second acquisition denied')
    return StringIO('second')


for fail in (False, True):
    first = StringIO('first')
    second = None
    try:
        try:
            second = acquire_second(fail)
            try:
                print(first.read(), second.read())
            finally:
                second.close()
                print('second closed:', second.closed)
        finally:
            first.close()
            print('first closed:', first.closed)
    except PermissionError:
        print('second never returned:', second is None)
```

Expected output:

```text
first second
second closed: True
first closed: True
first closed: True
second never returned: True
```

When the second acquisition raises, execution never enters its inner use/cleanup region. The outer `finally` still closes the first handle. This arrangement also attempts first cleanup if second cleanup raises. Do not simply close both variables without checking which acquisitions succeeded. Do not infer that `.close()` will always succeed on all resource implementations.

### 8.4 Suppression and cleanup failure

A return from `finally` can override a pending return or exception; File 03 demonstrated this. Avoid it. A new exception from cleanup can replace the propagating exception as the one the caller receives; earlier diagnostic context may remain available. Do not suppress cleanup errors merely to preserve a success result. A `pass` in `except` can make a broken program look healthy. A false default such as zero may be a valid business value; using it for errors destroys the distinction between rejected data and legitimate zero.

```python
# run: cleanup_failure.py
def operate(fail_use):
    try:
        if fail_use:
            raise ValueError('use failed')
        return 7
    finally:
        raise OSError('synthetic cleanup failure')


for fail_use in (False, True):
    try:
        print('result:', operate(fail_use))
    except OSError:
        print('caller saw cleanup failure; no result')
```

Expected output:

```text
caller saw cleanup failure; no result
caller saw cleanup failure; no result
```

This is a simulated release failure, not a real resource. The pending normal return or use failure is superseded by cleanup failure. When both use and cleanup fail, a well-designed system preserves information about both; the following scheduled File 06 explains exception context and explicit causes. Do not attempt to hide either problem. Neither ordinary `finally` nor `with` guarantees cleanup under abrupt process termination, power loss, or a failure in cleanup itself.

## 9. Real missing-file versus injected permission failure

For this controlled exercise, `TemporaryDirectory()` creates an isolated temporary directory. `Path(root) / 'quantity.txt'` constructs the intended child path. `open(path, 'r', encoding='utf-8')` returns a text handle or raises; mode `'x'` creates a new file and refuses overwrite. These are previews of Module 07; no path from the user is accepted. A permission error is injected in a callable with the same no-argument acquisition shape. Real permissions vary by OS, filesystem, and effective privileges; do not use chmod or privileged operations to force an error.

```python
# run: file_errors.py
from pathlib import Path
from tempfile import TemporaryDirectory


def describe(open_source):
    try:
        handle = open_source()
    except FileNotFoundError:
        return 'missing input'
    except PermissionError:
        return 'access denied'
    except OSError:
        raise
    else:
        try:
            return 'read: ' + handle.read(33)
        finally:
            handle.close()


def denied():
    raise PermissionError('synthetic denial')


scratch = TemporaryDirectory()
try:
    path = Path(scratch.name) / 'quantity.txt'
    print(describe(lambda: open(path, 'r', encoding='utf-8')))
    print(describe(denied))
    handle = open(path, 'x', encoding='utf-8')
    try:
        handle.write('42')
    finally:
        handle.close()
    print(describe(lambda: open(path, 'r', encoding='utf-8')))
finally:
    scratch.cleanup()
```

Expected output:

```text
missing input
access denied
read: 42
```

`lambda: open(...)` creates a callable that opens the file only when `describe` calls it; equivalent to a small named function without parameters. The handler classifies acquisition failures only, not failures during read or close. On success the inner `finally` closes the returned handle; the enclosing scratch directory is removed by its owner. The broad OSError clause deliberately re-raises; it is redundant without additional handling and could be omitted without changing ordinary propagation. The permission scenario is simulated, while the missing-file and successful file accesses are real. Do not interpret the synthetic denial as a verified OS access control. Read is bounded for the known fixture; a general application must also reject oversize input and validate path authorization.

## 10. Guided engineering lab — validated quantity reader

### 10.1 Overview and contract

Build a small adapter that obtains a text stream, reads and validates a quantity, releases the handle, and returns an explicitly tagged result for expected rejection. This is a local learning slice of the future validated-input and resource-cleanup lab, not the complete module project. Difficulty: intermediate. Requires Sections 4–9, File 01 parser contract, File 03 control flow and C01 functions. Use Python 3.13 and standard library only. The parser is pure for the stated built-in text input; the reader deliberately performs acquisition, reading and closure; no actual production files or external systems are used by its tests.

| Contract item | Rule |
|---|---|
| `open_source` | Trusted no-argument callable; returns one newly owned, open text stream, or raises without transferring ownership |
| `read_source` | Trusted callable; default reads at most 33 characters from that stream; test probes may raise controlled failures |
| Input grammar | Same as File 01: exact `str`, at most 32 characters, Python `int` text grammar (whitespace, sign, supported decimal digits and underscores accepted by `int`), range 0–1000 inclusive |
| Oversize handling | Read one extra character; reject length >32 even if the prefix would parse; the contract assumes a regular blocking text stream returning up to n characters through EOF |
| Missing input at acquisition | `(False, 'input file missing; choose an existing input')` |
| Permission denied at acquisition | `(False, 'input access denied; request authorized access')` |
| Invalid text from parser | `(False, safe field message)` |
| Success | `(True, quantity)` only after cleanup succeeds |
| Other acquisition, read, or cleanup failures | Propagate; do not map read-time missing/denied to acquisition rejection |
| Unexpected parser failure or non-text stream result | Propagate; a wrong return type violates the trusted adapter contract |
| Resource ownership | `read_quantity` closes only successfully acquired handle, including on rejected input or propagated failure |

The fixed length cap is a teaching constraint, not a universal security policy. It counts characters, not bytes. Buffered text I/O can decode more bytes than the requested characters; a maliciously large data source needs limits at the transport/byte/framing boundary (Modules 07 and 15). This lab assumes finite blocking local text streams and trusted callable collaborators; it is not a generic network reader or hardened path validator. No retry is performed and no partial result is emitted. A normal zero is a legitimate result and must never be confused with rejection.

### 10.2 Decompose, implement and trace

1. Keep parser validation consistent with the earlier lessons. Use explicit type, length, conversion and range checks.
2. Acquire in a narrow `try` so missing/permission messages describe acquisition only.
3. After successful acquisition, use `try/finally` for cleanup. Read outside the parser catch, then catch only parser `ValueError`. A wrong type is an internal collaborator failure in this adapter, although a standalone parser reports TypeError for wrong-type input.
4. Let the caller distinguish `(True, ...)`, `(False, ...)` and raised exceptions. A return expression is evaluated before `finally`, but its value is not returned if cleanup raises.
5. Design tests for successful and failed acquisition, read failures including a ValueError subclass, rejected input, and cleanup failure. Observe the actual stream's closed property.

Save this as `quantity_reader.py`. The main guard allows import without executing the demo; Module 08 explains it fully. `read_source=read_bounded` provides a default callable, not a call executed at definition time. We pass a replacement only to test specific failures; this is a small application of first-class functions, not a mocking framework.

```python
# run: quantity_reader.py
from io import StringIO


def parse_quantity(raw):
    if type(raw) is not str:
        raise TypeError('quantity must be supplied as text')
    if len(raw) > 32:
        raise ValueError('quantity text must be at most 32 characters')
    try:
        quantity = int(raw)
    except ValueError:
        raise ValueError('quantity must be a whole number')
    if not 0 <= quantity <= 1000:
        raise ValueError('quantity must be between 0 and 1000')
    return quantity


def read_bounded(handle):
    return handle.read(33)


def read_quantity(open_source, read_source=read_bounded):
    try:
        handle = open_source()
    except FileNotFoundError:
        return False, 'input file missing; choose an existing input'
    except PermissionError:
        return False, 'input access denied; request authorized access'

    try:
        raw = read_source(handle)
        try:
            quantity = parse_quantity(raw)
        except ValueError as problem:
            return False, str(problem)
        return True, quantity
    finally:
        handle.close()


def demo_boundary(open_source):
    # Illustrative outer entry point; no generic success on failure.
    try:
        accepted, result = read_quantity(open_source)
    except Exception:
        print('internal failure; operation not completed')
        return 1
    if not accepted:
        print(result)
        return 2
    print('accepted:', result)
    return 0


if __name__ == '__main__':
    for raw in ('0', '1000', '-1', 'bad'):
        handle = StringIO(raw)
        print(read_quantity(lambda: handle), 'closed:', handle.closed)
    def missing():
        raise FileNotFoundError('synthetic private path')
    def broken():
        raise RuntimeError('synthetic internal detail')
    print('status:', demo_boundary(missing))
    print('status:', demo_boundary(broken))
    print('status:', demo_boundary(lambda: StringIO('5')))
```

Expected output:

```text
(True, 0) closed: True
(True, 1000) closed: True
(False, 'quantity must be between 0 and 1000') closed: True
(False, 'quantity must be a whole number') closed: True
input file missing; choose an existing input
status: 2
internal failure; operation not completed
status: 1
accepted: 5
status: 0
```

The two numbers 1 and 2 are local teaching statuses, not actual process exit codes; `demo_boundary` returns them to its caller. Module 07 will teach `sys.exit`, stderr, and machine-readable output. This demo does not persist diagnostics or expose raw exceptions. A production boundary would preserve authorized and appropriately redacted diagnostic evidence, and choose whether request failure or process termination is warranted. It would not use generic `Exception` catches to silently resume an unsafe state. `KeyboardInterrupt` and `SystemExit` bypass this handler. The `str(problem)` conversion is safe here only for the known fixed messages raised by this parser under its exact built-in str contract; do not generalize to arbitrary libraries or tracebacks. Even fixed messages may have underlying context containing raw input, so never serialize the full exception for external users.

### 10.3 Dry-run table

| Scenario | Acquisition | Read/parse | Close attempted? | Caller outcome |
|---|---|---|---|---|
| `'0'` | succeeds | 0 | yes | success 0 |
| `'1001'` | succeeds | ValueError from range | yes | rejected |
| 33 zero characters | succeeds | length rejection | yes | rejected, not zero |
| Missing | raises FileNotFoundError | not reached | no returned handle | rejected missing |
| Denied | raises PermissionError | not reached | no returned handle | rejected denied |
| Read raises PermissionError | succeeds | fails before parser | yes | PermissionError propagates |
| Decode failure during read | succeeds | UnicodeDecodeError before parser | yes | original type propagates |
| Read returns `None` | succeeds | TypeError | yes | TypeError propagates |
| Close raises | succeeds | success or failure | attempted, outcome uncertain | cleanup error propagates |

### 10.4 Automated checks — test contract, not just a printout

The test helper uses explicit `if` and `raise AssertionError` rather than assertion statements that can be removed by optimized execution. A test that expects an exception must fail if none arrives or the wrong type arrives. The read probes are controlled callables, and the close-failure probe is an intentionally faulty fake resource that records attempts. A minimal class is used solely as a test probe: `class` groups methods, `__init__` sets per-object data, `self` refers to that object. Copy it as provided; full class design belongs to Module 10. The probe's `closed` flag is intentionally false, not proof of actual resource state. A real StringIO is used for all other post-acquisition tests.

```python
# run: test_quantity_reader.py
from io import StringIO
from quantity_reader import read_quantity, demo_boundary
from contextlib import redirect_stdout


def check(condition, label):
    if not condition:
        raise AssertionError(label)


def fail_with(problem):
    def fail(*args):
        raise problem
    return fail


def expect_same(problem, call):
    try:
        call()
    except Exception as caught:
        check(caught is problem, 'unexpected exception object')
    else:
        raise AssertionError('expected failure did not propagate')


class FailingClose:
    def __init__(self, text, problem):
        self.text = text
        self.problem = problem
        self.attempts = 0
        self.closed = False
    def read(self, limit):
        return self.text[:limit]
    def close(self):
        self.attempts += 1
        raise self.problem


def run_tests():
    cases = [
        ('0', (True, 0)), ('1000', (True, 1000)),
        (' +7 ', (True, 7)), ('1_0', (True, 10)),
        ('٠٧', (True, 7)),
        ('-1', (False, 'quantity must be between 0 and 1000')),
        ('1001', (False, 'quantity must be between 0 and 1000')),
        ('', (False, 'quantity must be a whole number')),
        ('bad', (False, 'quantity must be a whole number')),
        ('0' * 33, (False, 'quantity text must be at most 32 characters')),
        ('0' * 32, (True, 0)),
    ]
    count = 0
    for raw, expected in cases:
        handle = StringIO(raw)
        try:
            check(read_quantity(lambda: handle) == expected, 'incorrect result')
            check(handle.closed, 'resource leaked')
        finally:
            handle.close()  # test owns emergency cleanup if implementation is faulty
        count += 1

    for problem, expected in (
        (FileNotFoundError('private-marker'), (False, 'input file missing; choose an existing input')),
        (PermissionError('private-marker'), (False, 'input access denied; request authorized access')),
    ):
        check(read_quantity(fail_with(problem)) == expected, 'wrong acquisition response')
        count += 1

    for problem in (OSError('disk'), RuntimeError('bug'), IsADirectoryError('directory')):
        expect_same(problem, lambda: read_quantity(fail_with(problem)))
        count += 1

    for problem in (PermissionError('read denied'), FileNotFoundError('read missing'),
                    UnicodeDecodeError('utf-8', b'\xff', 0, 1, 'invalid start byte'),
                    ValueError('reader bug'), RuntimeError('unexpected read')):
        handle = StringIO('7')
        try:
            expect_same(problem, lambda: read_quantity(lambda: handle, fail_with(problem)))
            check(handle.closed, 'read failure leaked handle')
        finally:
            handle.close()
        count += 1

    handle = StringIO('7')
    try:
        try:
            read_quantity(lambda: handle, lambda stream: None)
        except TypeError:
            check(handle.closed, 'wrong type leaked handle')
        else:
            raise AssertionError('wrong reader type accepted')
    finally:
        handle.close()
    count += 1

    for raw in ('7', 'bad'):
        problem = OSError('close failed')
        probe = FailingClose(raw, problem)
        expect_same(problem, lambda: read_quantity(lambda: probe))
        check(probe.attempts == 1 and not probe.closed, 'cleanup failure hidden')
        count += 1

    for problem in (KeyboardInterrupt(), SystemExit(2)):
        handle = StringIO('7')
        try:
            try:
                read_quantity(lambda: handle, fail_with(problem))
            except (KeyboardInterrupt, SystemExit) as caught:
                check(caught is problem and handle.closed, 'control failure lost or leaked')
            else:
                raise AssertionError('control exception suppressed')
        finally:
            handle.close()
        count += 1

    # redirect_stdout is a tiny test-only preview: capture the demo message.
    output = StringIO()
    try:
        with redirect_stdout(output):
            status = demo_boundary(fail_with(RuntimeError('private-marker')))
        check(status == 1, 'internal failure returned success')
        check(output.getvalue() == 'internal failure; operation not completed\n', 'unsafe output')
    finally:
        output.close()
    count += 1
    print('Passed cases:', count)


if __name__ == '__main__':
    run_tests()
```

Expected output from both `python test_quantity_reader.py` and `python -O test_quantity_reader.py`:

```text
Passed cases: 27
```

Here `with redirect_stdout(output)` is a narrow test-only preview of a standard library context manager: it temporarily sends `print` output to a stream and restores stdout afterwards. Do not use this process-global operation in a concurrent service; Module 12/19 will cover composition and concurrency. `-O` runs optimized Python; explicit test failures remain enabled. Test code is evidence only when you run it and check the result. The deliberately faulty close probe never acquires a real resource; its failed release is simulated.

### 10.5 Prove that tests detect wrong behavior

Keep original scripts and test expectations unchanged. In separate new scratch directories, copy the two lab scripts and make one deliberate change at a time to the implementation only:

- Mutation A: change the first acquisition `except FileNotFoundError:` to `except OSError:`. The denied case should fail because it is misclassified as missing.
- Mutation B: remove the `handle.close()` from the `finally` in `read_quantity` (replace with `pass` to keep legal syntax). The first success case should fail with `resource leaked` before the test's emergency cleanup.

Run the test script for each mutation, record the nonzero exit and diagnostic category, then rerun untouched originals. Do not change tests to accept wrong behavior. Do not retain mutated code in a real project. The test's emergency cleanup avoids leaking a real stream after detecting a defect; it does not mask the pre-cleanup assertion. For a third independent check, design a read-time failure that was not listed and verify that the original exception and closed state reach the caller. Do not change the contract to make the test pass.

## 11. Engineering trade-offs, troubleshooting and safety

### 11.1 Recovery selection is a policy decision

| Situation | Suitable policy in a given context | What not to assume |
|---|---|---|
| Missing optional input | Report rejection or ask for another input | All missing files may be ignored |
| Missing required configuration | Fail startup with clear error | A default is always safe |
| Permission denied | Ask for authorized access or terminate task | Retrying with higher privileges is appropriate |
| Invalid record in independent batch | Reject and count it if the record boundary remains trustworthy | Skipping is always lossless |
| Unexpected programming defect | Propagate; fail operation and investigate | Catching Exception locally makes the program reliable |
| Temporary service failure | Consider bounded retry only if documented safe | Every OSError or TimeoutError is transient |
| Failed write with unknown outcome | Preserve uncertainty; reconcile before repeating | Timeout guarantees no side effect |
| Failed cleanup | Mark operation failed or uncertain; preserve diagnostic evidence | Success can be returned just because work itself completed |

Recoverable means the application can satisfy a defined continuation contract, not that a class has a permanent recoverable label. Retry policy requires an operation that can be repeated safely (e.g. an idempotent operation has the same intended effect when repeated), bounded attempts and a failure budget. A duplicate write or charged model invocation can be costly. This lesson implements no retries, no network operations and no privilege escalation. File 07 develops fail-fast versus recovery in depth.

### 11.2 Cost and complexity reasoning

Handler selection is a sequential search over the ordinary handlers until a match is found; with H fixed clauses there are at most H clause candidates in that construct. This is a control-flow model, not a measured runtime bound for all arbitrary handler expressions or interpreter implementations. The call-chain traversal depends on nesting and stack depth. Exception creation, traceback storage and string conversion have costs; retaining many exception objects may retain traceback frames and other referenced objects. Do not accumulate unbounded diagnostics. Do not choose between prechecking and handling exceptions based on an unsupported speed claim.

The guided reader makes one bounded text read and converts at most 32 characters to an integer in a fixed range. Additional application text and integer state are bounded by the lesson's constants, assuming the promised stream and callable behavior. It does not bound bytes buffered by the underlying I/O system, upstream input already allocated, external resource latency, or arbitrary collaborator work. Do not call arbitrary-precision conversion linear for unbounded strings. For N independent bounded fixture records processed one at a time, total application work grows proportionally to N under fixed-cost acquisition and processing assumptions, provided results are not all retained. There is no throughput measurement or production memory claim. Real resource capacity and latency need separate monitoring (Modules 18 and 21).

### 11.3 Debugging checklist

| Symptom | Likely problem | Investigation |
|---|---|---|
| Denied file reported as missing | Parent handler appears too early | Inspect hierarchy and handler order; inject both types |
| Unicode failure reported as bad quantity | Over-broad protected operation | Separate read/decoding from conversion |
| A crash becomes zero | Silent default | Test legitimate zero vs rejection; preserve distinct outcome |
| Interrupt ignored | Bare except / BaseException catch | Remove indiscriminate handler; use finally for cleanup |
| Caller never receives expected failure | Suppression or unrelated handler | Trace each call and inspect handler return/raise |
| `UnboundLocalError` during cleanup | Acquisition failed before binding handle | Place finally after successful acquisition or track state |
| Handle closed too early | Borrower closed owner's resource | Specify ownership and test it |
| Handle remains open | Missing finalizer or partial acquisition | Inspect actual closed state on both paths |
| Cleanup error replaces earlier failure | Release itself failed | Examine both diagnostics internally; defer chaining design to File 06 |
| Test passes even if cleanup removed | Test only checks output or closes first | Assert closed before emergency cleanup; use mutation test |

Reproduce with the smallest synthetic case. Read the final type and relevant traceback frame in a private environment, isolate the statement, predict the correct handler and cleanup trace, change one responsible construct, then rerun all neighboring success and failure cases. Do not match unstable OS message text. Public responses must omit secret values, private paths, and raw tracebacks. If a traceback is needed, capture it only in authorized internal diagnostics with redaction and retention rules. Do not promise that `finally` solves every crash or that closure proves transactional integrity.

## 12. Real-world engineering applications

| Discipline | Hierarchy/response distinction | Cleanup/engineering consequence |
|---|---|---|
| Software/backend | Expected invalid argument vs programmer defect | Release acquired handle, mark failed operation, avoid misleading HTTP responses |
| Data engineering | Missing input vs decode failure vs invalid record | Close readers; account for accepted/rejected data; no silent data loss |
| DevOps/SRE/platform | Missing configuration vs permission denial vs infrastructure failure | Do not bypass access; fail startup or mark job failed; bounded cleanup |
| ML engineering | Invalid numeric feature vs model/preprocessor defect | Reject malformed input, preserve reproducibility; never replace all failures with zero features |
| MLOps | Missing artifact vs inaccessible registry vs invalid run state | Release job resources; mark failed run, not successful evaluation |
| Generative AI | Rejected input vs provider timeout vs unexpected internal error | Avoid unsafe repeat requests and hidden token cost; release clients |
| Agentic AI | Invalid tool argument vs denied tool access vs execution defect | Respect permissions; tool failure is not successful completion |
| AI infrastructure | Allocation failure vs unavailable resource vs programming defect | Release only successfully acquired capacity, account for partial acquisition |

These are conceptual mappings, not runnable service integrations. The actual provider exception classes may be library-specific and must be checked against their contracts. Later modules cover networks, concurrency, API security and model-specific resource lifecycles. Stage-level projects inherit the principle: expense ledger and risk review distinguish bad fields from calculation defects; log investigation, data-quality pipeline and streaming logs release readers; inventory distinguishes missing vs denied storage; validation library exposes precise types; concurrent API collector handles resource failures and later cancellation; plugin runner does not hide plugin defects; production application separates boundary reporting from domain logic. These are implications of project names and roadmap objectives, not claims that their source implementations were reviewed.

## 13. Independent coding exercises — no complete solutions

Use a fresh scratch script for each task. Attempt without AI. Each exercise inherits the environment and safety rules from Section 3: Python 3.13, no third-party packages, no real confidential data, no permissions changes, no network, small finite synthetic inputs, cleanup of any acquired stream. Record the input/output contract, predict the result, implement, trace, test, and explain. Use explicit checks that survive `-O`. Do not reuse the guided solution verbatim as proof of independent ability.

### Exercise A — Handler routing (beginner)

**Goal:** Predict and implement a handler order that preserves meaningful failure categories. Prerequisite: Sections 4–6. Create a function `route(operation)` where the operation is a trusted no-argument callable returning a small integer or raising. It returns `(True, value)` on success, `(False, 'missing')` on FileNotFoundError, `(False, 'denied')` on PermissionError. Every other OSError or unexpected exception must propagate unchanged. No resource ownership is transferred in this exercise. Use a synthetic callable that returns 0 or raises; do not touch disk. Bound each test to one call. Expected examples: return 0 → `(True, 0)`; FileNotFoundError → `(False, 'missing')`; PermissionError → `(False, 'denied')`; IsADirectoryError → caller receives that same object; RuntimeError → caller receives that same object. 

**Implementation guidance:** Write the decision table first; choose narrow acquisition scope; implement specific catches and fall-through; then test. Hints in order: (1) a child matches its parent; (2) avoid catching unrelated types; (3) a tagged result keeps zero distinct from rejection. Do not solve using message strings. Include a mutation that moves a broad parent ahead of a child and show a failed test. Deliver code, predicted and observed cases, and a two-sentence explanation of handler selection. Acceptance: five required cases plus one sibling case, no silent default, no unexpected suppression, normal and optimized tests pass. Complexity: one bounded callable invocation and fixed routing; no resource release needed.

### Exercise B — Separate read failures from parser rejection (intermediate)

**Goal:** Design a different adapter that reads a synthetic score (integer 0–100 inclusive) from a caller-provided *borrowed* `StringIO`. Prerequisite: Sections 6–8 and File 01. The score is at most 12 characters and follows Python int text grammar. Read at most 13 characters; reject empty, invalid, oversized or out-of-range text with a fixed safe message and tagged result. A read-time `UnicodeDecodeError` or `ValueError` from an injected trusted read callable must propagate unchanged; do not close the borrowed stream. The test caller owns cleanup in `finally`. Normal score `'80'` → `(True, 80)`; `'101'` → rejection; 13 zeros → rejection; synthetic decode failure → raised error; after each call, verify the borrowed stream remains open before the caller closes it. Wrong reader return type is a contract defect and propagates.

**Implementation guidance:** Decompose read, parse and response. Predict which scope catches the read error. Hints: (1) put decoding/read outside numeric validation catch; (2) ownership differs from Section 10; (3) use a callable with a known exception object to verify identity. Include boundary 0 and 100, invalid empty and wrong-type, and a negative ownership mutation. Deliver a contract table, code, tests, observed state and explanation of why the borrower does not close. Acceptance: every case distinguishes rejection/propagation, caller cleanup observed; no raw error text. Fixed input budget; no external resource.

### Exercise C — Partial resource acquisition (intermediate)

**Goal:** Develop `combine_owned(acquire_a, acquire_b)` using two newly owned in-memory text streams and explicit cleanup. Prerequisite: Sections 7–8. Return the concatenated text of two trusted synthetic strings, each at most 8 characters (reject longer using a 9-character read). Both successful handles must close before return; if B acquisition raises, A closes; if a read or validation raises, both acquired handles close; if A acquisition raises, do not call B. The acquisition callables return open handles or raise without transferring ownership. Use small controlled markers or a test-only callable to count calls. No real OS resource or permissions changes.

**Examples:** A `'ab'`, B `'cd'` → `'abcd'` and both closed; B raises PermissionError → original object to caller, A closed; A raises RuntimeError → no B call; B text 9 characters → ValueError with both closed; injected read failure → caller sees same object and both closed. Hints: (1) arrange cleanup immediately after each acquisition; (2) nesting can guarantee A cleanup if B cleanup fails; (3) a function that never received a handle cannot close it. Test cleanup order with a small trace probe if desired, marking simulation separately. Deliver contract, code, execution traces and actual closed checks. Acceptance: all specified cases, no unbound cleanup target or swallowed failure, no use after close. Bounded work for the two fixture reads; no persistence.

### Exercise D — Caller-owned policy and fault injection (advanced within scope)

**Goal:** Design a separate quantity reader for an import application with a strict mode and an optional-input mode. Prerequisite: whole lesson, C01 conditions/functions. Use the 0–1000 quantity contract and 32-character cap. The lower layer reads, parses and releases an owned stream; its unexpected failures propagate. The outer coordinator owns acquisition or calls a separate acquisition function, then transfers ownership to the use function. Keep acquisition and read failures in separate protection scopes. Missing optional input returns an explicit `('skipped', None)` outcome; missing required input and denied access are failures, not skipped. Invalid quantity returns `('rejected', safe_message)`; valid quantity returns `('accepted', value)`. Unexpected read, calculation and close failures propagate. A caught failure cannot result in accepted status. Do not introduce custom exception classes or retries; those are later lessons.

**Examples:** optional missing → skipped; required missing → FileNotFoundError; denied → PermissionError; valid 0 → accepted 0; invalid -1 → rejected; injected RuntimeError during read → same error reaches caller; simulated close failure → error, not accepted. Include a plan for what happens if both use and close fail (do not implement advanced chaining yet). Use at most one stream per call, finite synthetic data and no actual external service. Hints: (1) decide acquisition policy before transferring ownership; (2) parser rejection scope must not include I/O; (3) assert result tag, original failure object where appropriate, and closed state independently. Deliver decision table, implementation, test matrix, two defect injections and a short design rationale. Acceptance: every listed case; two tests that detect bad handler ordering or missing cleanup; no leaked resource, hidden failure, retry or broad local catch. Explicitly distinguish simulated from observed resource behavior.

## 14. Knowledge assessment and independent defence

Attempt these without looking back, then verify through your own explanation and a minimal reproducible program where relevant. Do not treat the absence of a traceback as proof of correctness.

1. Explain class, instance, parent and child using `PermissionError` and `OSError`.
2. Why does `except OSError` match FileNotFoundError but the reverse does not hold?
3. Draw a hierarchy with BaseException, Exception, SystemExit, KeyboardInterrupt, OSError and PermissionError.
4. Why should a general input loop not use bare `except:`?
5. When might `except Exception` be appropriate? What must its failure response do?
6. If OSError appears before PermissionError, which branch executes for permission denial? Explain how this can be a logic defect.
7. Why is `(TypeError, ValueError)` different from `TypeError or ValueError`?
8. Why can catching ValueError around both decoding and conversion misclassify an encoding problem?
9. Show how to test an exception object's type without comparing its message.
10. Trace a three-function call stack when the innermost function raises and the middle function has finally but no handler.
11. Explain why acquiring a handle inside a try and unconditionally closing a variable in finally may be wrong.
12. Distinguish an owner from a borrower and state who closes in each situation.
13. What must happen to resource A if resource B never returns from acquisition successfully?
14. Explain why an exception from close prevents a pending successful return.
15. Why does closing a stream not prove transaction rollback or crash durability?
16. Which failure cases would you inject rather than reproducing using OS permission changes, and why?
17. Explain why a timeout is not sufficient evidence that retry is safe.
18. Design a negative test proving that an unexpected error is not converted to a valid zero.
19. Explain the difference between a 33-character read and a complete bound on input bytes or memory.
20. Explain what evidence is required to prove cleanup in both success and failure scenarios, and why test cleanup must occur after checking the owned resource's state.

Independent defence: close the lesson, reproduce a specific-first handler and an owned-stream parser from memory with a different input contract, draw its call chain, inject an unrelated failure, and demonstrate closure before propagation. Explain why you selected each exception class and why you did not catch `BaseException`. If your explanation depends on memorized code rather than behavior, revisit Sections 4–10 and retry with new inputs.

## 15. AI-assisted coding verification

Treat generated code as a proposal. Before using an assistant, write your own contract, handler selection table and required negative cases; attempt the independent exercises unaided. When reviewing AI code, inspect the exact protected regions and match order. Reject claims that a generic catch is robust merely because execution continues; check that legitimate zero, malformed data, and unexpected failure are distinct. Look for secret-bearing exception text, cleanup after failed acquisition, wrong owner closing, return in finally, repeated side effects, deleted tests, and assertions that disappear under optimization. Do not permit a coding agent to change system permissions, install packages, access credentials or manipulate real files for this lesson.

Keep at least one holdout failure input and expected output separate from any AI-generated solution. Run it yourself. Review the actual diff and compare the exact implementation against the contract; preserve all negative tests. Introduce a known handler-ordering defect and confirm your tests detect it. Restore the original and rerun all cases. Explain the code and reproduce one fix without AI. A claim that a test passed is not evidence until you have actually run and inspected it. Do not copy the guided implementation as an independent submission.

## 16. Completion evidence and mastery gate

Record in your learning notes (not in new canonical curriculum files): lesson path and revision, interpreter version and executable, OS, scratch script names, input fixtures and contracts, expected versus actual result, exception type and identity if relevant, resource state before test cleanup, commands and return statuses, failure injection clearly labelled, defect/remediation, and remaining limitations. Keep diagnostic evidence redacted; do not retain raw private paths or payloads. Record the exact test count you observed rather than copying the expected count.

| Mandatory competency | Required evidence |
|---|---|
| Hierarchy and match direction | Correct hand-drawn hierarchy and type predictions, specific-first routing |
| Control exceptions | Demonstrate synthetic interrupt/exit bypass ordinary Exception; no indiscriminate catches in solution |
| Narrow protection | Distinguish conversion rejection from read/decoding failure |
| Failure propagation | Unrelated error reaches caller; no false success, original identity checked where applicable |
| Cleanup ownership | Actual stream closed before caller receives return or failure, borrower remains open until owner closes |
| Partial acquisition | First resource closes when second acquisition fails; no release of unreturned handle |
| Cleanup failure | Simulated failed release does not become success; limitations stated |
| Real vs injected failure | Missing fixture observed, synthetic permission denial explicitly identified |
| Testing | Guided tests normal and optimized; both mutations detected; original restored |
| Independent work | All four exercise contracts and tests implemented and explained without relying on AI |
| Safety | No permission changes, secrets, uncontrolled resource use, or arbitrary paths |

Suggested mastery decision: pass only when every mandatory competency has evidence, all critical tests pass, and you can independently explain the design. Mark not started / in progress / blocked / passed with observed evidence; a score cannot compensate for leaked resources, silent failures, fabricated evidence or unsafe behavior. For remediation, isolate the failed condition, revise the relevant section, repair your implementation, rerun the failing test and neighboring regression tests, and repeat the independent defence on a new fixture. Revisit the hierarchy after one day and again after a week. These are lesson-level criteria, not a claim that you have completed the module or the stage.

## 17. Summary and next lesson

A handler's scope and position determine which failure is handled; the hierarchy determines which types match. Specific catches protect the meaning of distinct failures. Catching broadly does not make an operation correct, and a valid default does not represent an error. Acquire before arranging owned cleanup, release on ordinary success and failure, and prove the released state. Propagate failures you cannot responsibly resolve. Use safe user-facing messages and preserve authorized diagnostic context internally.

The next scheduled lesson is `06-exception-chaining-notes-and-custom-hierarchies.md` (same SC01, position 05/14). It develops the representation of original causes, context, notes and domain-specific error types. File 05 in SC02 follows it in the prescribed generation order and deepens real file-handle lifetime and `with`. Do not advance your learning until the current mastery checks are demonstrated. The later module project integrates these skills with explicit validation and recovery policy.
