# First-Class Functions and Callables

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC03-First-Class-Functions-and-Functional-Operations |
| Position | Category 277/309 · Module 10/26 · Subcategory 01/03 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Suppose a data-processing application receives customer labels from three synthetic sources. One source requires lowercase labels, another requires uppercase labels, and another requires removal of leading and trailing whitespace. A beginner might write three almost identical processing functions. An engineer can separate the common processing logic from the transformation that varies. The transformation itself becomes an input to a reusable function.

This is possible because Python lets us handle functions as objects, not merely as fixed instructions embedded in a program. A function can be referenced by a name, stored in a collection, passed to another function, and returned from a function. The application can select a permitted operation by a configuration key and then execute it on the data.

The important engineering question is not merely whether the syntax works. It is whether the selected operation satisfies a known contract, can be tested independently, and is permitted to run. Treating arbitrary text as executable code is not a necessary part of function-based dispatch.

### Prerequisites and readiness

Review Module 03 conditional logic and iteration, Module 02 strings, dictionaries, object identity and name binding, and Module 04:

- Files 01–05: function definitions, return values, argument binding, defaults, keyword-only parameters and call contracts.
- Files 06–07: scope and lexical name resolution.
- Files 11–12: returning nested functions, captured references, deferred calls, state and late-binding pitfalls.

Before executing any examples, predict whether `str.lower` is a string, a callable, or the result of a call; whether `f = str.lower` invokes anything; whether `return f` and `return f(text)` produce the same kind of result; and whether `callable(f)` guarantees that `f(text)` is valid. Revisit the earlier lessons if you cannot explain the distinctions.

### Learning objectives

By the end of the lesson, you should be able to:

1. Explain first-class functions using the Python object and name model.
2. Distinguish retrieving a function object from invoking it.
3. Assign, store, pass and return functions without accidental execution.
4. Explain the difference between user-defined functions, built-in functions, methods, classes and callable instances at an introductory level.
5. Use `callable()` as a limited capability check rather than a complete interface or trust check.
6. Pass `str.lower` to a function that accepts a text-normalization operation.
7. Build an allowlisted dictionary-based dispatcher and explicitly reject unsupported operations.
8. Trace, test and defend normal behavior, failure propagation, output contracts and call counts.

Study progression: predict → trace → execute → compare → explain → implement independently → review. Each Python block in this lesson is a standalone script unless stated otherwise. Use synthetic data and a local, disposable working directory. The goal is to learn a mechanism, not to build a plugin execution platform.

## 2. Functions as first-class objects

### 2.1 What first-class means

A function is a kind of object in Python. Like other objects, a user-defined function has an identity and a type. A name can bind to it, another name can refer to the same object, and a collection can retain a reference to it. It can participate in data flow just as an integer or string can, although its supported operations are different.

First-class is a description of how freely functions can be used as values. It does not mean that every object is a function, every callable is pure, or functions can be transmitted to another process without special handling. It also does not make Python a purely functional language.

**D01 — Assign a function without invoking it.**

```python
def double(value):
    return value * 2


operation = double
print(operation is double)
print(type(operation).__name__)
print(operation(6))
print(double(6))
```

Expected output:

```text
True
function
12
12
```

The assignment binds `operation` to the same function as `double`. There is no copy of the function body, no execution of the body and no automatic creation of independent closure state. Two calls can produce the same result without being the same invocation. Each ordinary function invocation has its own local execution context.

```text
name double ──────┐
                  ├──> function object: double
name operation ───┘       code: return value * 2
                          call with value=6 -> 12
```

| Expression | What happens | Result kind |
|---|---|---|
| `double` | Look up the name | Function object |
| `operation = double` | Bind another name | Assignment statement |
| `operation(6)` | Invoke the referenced callable | Integer result |
| `double(6)` | Invoke through the original name | Integer result |
| `operation is double` | Compare object identity | Boolean |

### 2.2 Rebinding does not modify the original object

**D02 — An alias survives rebinding of the original name.**

```python
def transform(value):
    return value + 1


saved = transform


def transform(value):
    return value - 1


print(saved(10))
print(transform(10))
print(saved is transform)
```

Expected output:

```text
11
9
False
```

The second definition creates a different function and rebinds `transform`. It does not rewrite the earlier function. This matters when a dictionary, callback list or other component already retains a reference. Updating a name is not a reliable method of replacing every existing reference. If the retained function reads global names or shared mutable objects, its behavior may still change through those dependencies; identity stability is not a behavioral guarantee.

## 3. Reference versus invocation

Parentheses following a callable expression initiate a call. Evaluating a name or retrieving a dictionary entry may produce a callable without invoking it. A useful habit is to name the intermediate value and ask what it contains before proceeding.

**D03 — Compare passing an operation with passing its result.**

```python
def make_label():
    print("body executed")
    return "ready"


handler = make_label
print("reference stored")
label = handler()
print(label)
print(callable(handler), callable(label))
```

Expected output:

```text
reference stored
body executed
ready
True False
```

The first print occurs before the body runs. If an application is scheduling work for later, storing `make_label()` would store the returned string rather than the operation. The body would execute at registration time, potentially causing effects too early. Sometimes immediate evaluation is intended; the contract of the receiving component determines which form is correct.

### Function attributes and diagnostics

**D04 — Inspect a function without invoking its body.**

```python
def normalize_spaces(text):
    """Remove leading and trailing whitespace."""
    return text.strip()


print(normalize_spaces.__name__)
print(normalize_spaces.__doc__)
print(callable(normalize_spaces))
```

Expected output:

```text
normalize_spaces
Remove leading and trailing whitespace.
True
```

A function's name and documentation can support diagnostics. They do not authorize execution, establish origin or guarantee behavior. Not all callable objects expose the same attributes. Avoid relying on object representation strings that include memory addresses, and do not edit function internals to implement dispatch. A declared public operation key is usually more appropriate for configuration than a function's introspected name.

## 4. Passing functions as arguments

When a function is passed as an argument, the receiving parameter is bound to the supplied object. If the receiving code calls that parameter, it invokes the referenced operation with the provided arguments. This uses the same argument-binding principles already learned in Files 01–05.

**D05 — Pass `str.lower` as a normalization function.**

```python
def normalize(text, normalizer):
    return normalizer(text)


print(repr(normalize("  ALPHA  ", str.lower)))
print(repr(normalize("  ALPHA  ", str.strip)))
print(normalize("alpha", str.upper))
```

Expected output:

```text
'  alpha  '
'ALPHA'
ALPHA
```

`normalize` does not contain three versions of the same workflow. It receives the operation that varies. Notice that lowercasing preserves whitespace; stripping preserves the case of the remaining characters. The name "normalize" is an application abstraction, not a guarantee of a specific Unicode normalization algorithm.

```text
caller supplies text="  ALPHA  " and normalizer=str.lower
                         |
                         v
                  normalize(text, normalizer)
                         |
                  normalizer(text)
                         |
                         v
                     "  alpha  "
```

| Step | Binding or action | Value |
|---|---|---|
| 1 | Evaluate `str.lower` | Callable associated with the string type |
| 2 | Bind `text` | `"  ALPHA  "` |
| 3 | Bind `normalizer` | `str.lower` |
| 4 | Invoke with `text` | Lowercase transformation |
| 5 | Return the result | `"  alpha  "` |

**D06 — Select a named custom transformation.**

```python
def clean_label(text):
    return text.strip().lower()


def normalize(text, normalizer):
    return normalizer(text)


print(repr(normalize("  ALPHA  ", clean_label)))
print(repr(normalize("  ALPHA  ", str.lower)))
```

Expected output:

```text
'alpha'
'  alpha  '
```

The reusable caller depends on the contract "one string in, one string out," not the implementation name. This is an introductory example of supplying behavior rather than hard-coding it. It can make a workflow easier to test and extend. It also introduces a responsibility: an operation might accept different arguments, return an inappropriate value, mutate shared state or raise an exception. A reusable caller must either document those assumptions or validate the relevant parts at its boundary.

## 5. Returning and storing functions

A function that takes another function as an argument or returns a function is commonly called a higher-order function. The earlier closure lesson taught one way to construct specialized functions. Here the focus is the ability to select and transport callable values. Returning an existing callable does not necessarily create a closure.

**D07 — Return an existing operation.**

```python
def select_case(uppercase):
    if uppercase:
        return str.upper
    return str.lower


operation = select_case(False)
print(callable(operation))
print(operation("MiXeD"))
print(select_case(True)("MiXeD"))
```

Expected output:

```text
True
mixed
MIXED
```

The final expression contains two calls: `select_case(True)` returns the chosen callable, and the second pair of parentheses invokes it. Splitting the expression into named steps is often easier to debug. This selector is a minimal demonstration, not an input-validation contract for arbitrary Boolean-like values.

**D08 — Store callables in a list.**

```python
def prefix(text):
    return "tag:" + text


operations = [str.strip, str.lower, prefix]
for operation in operations:
    print(repr(operation("  A  ")))
```

Expected output:

```text
'A'
'  a  '
'tag:  A  '
```

Each operation receives the original input in this demonstration. The list does not automatically represent a pipeline. A sequential pipeline would instead pass each returned result to the next operation; File 15 develops composition systematically. A collection stores references to callable objects. Aliasing, captured values and lifetime rules from earlier lessons still apply.

### When delayed execution is appropriate

A callback is a callable that is provided to another component so that component can invoke it at an appropriate time. Some callbacks are invoked immediately; others run later. The term does not imply background execution, concurrency, or a separate process. A function stored in a dictionary is not scheduled by Python merely because it is stored there.

## 6. Callable objects: broader than Python functions

A callable is an object on which the call operation is supported. A user-defined function is callable, but built-in functions, many methods, class objects and instances with appropriate call behavior also belong to this broader category. Some classes are invoked to construct instances; calling a callable instance may execute its class-defined call behavior. Full class design belongs to a subsequent object-oriented module.

**D09 — Recognize different callable categories.**

```python
def identity(value):
    return value


for item in (identity, len, str, str.lower, "AB".lower, "AB", 7, None):
    print(callable(item))
```

Expected output:

```text
True
True
True
True
True
False
False
False
```

The result `True` is only a preliminary capability signal. It says nothing about which arguments are acceptable, return type, exceptions, cost, side effects, security or fitness for a particular task. A callable can be inappropriate for a text-to-text interface even if invoking it is valid Python.

**D10 — Compare a type-level method reference and a bound method.**

```python
operation = str.lower
bound_operation = "HELLO".lower
print(operation("WORLD"))
print(bound_operation())
try:
    bound_operation("WORLD")
except TypeError:
    print("TypeError")
```

Expected output:

```text
world
hello
TypeError
```

`str.lower` accepts the target string as an explicit positional argument. Looking up `lower` on a particular string yields a method already associated with that string. That bound method can be called without supplying another string. Both are callable, but they are not interchangeable under a one-argument contract. Built-in methods are not necessarily user-defined function objects internally. Avoid assuming all callable objects have a `__code__` attribute.

**D11 — Callable instance awareness (read-only OOP preview).**

```python
class Prefixer:
    def __init__(self, prefix):
        self.prefix = prefix

    def __call__(self, text):
        return self.prefix + text


operation = Prefixer("id:")
print(callable(operation))
print(operation("42"))
```

Expected output:

```text
True
id:42
```

For this preview, read `Prefixer("id:")` as creating an object containing configuration and `operation("42")` as calling that configured object. The instance is not a function; the class supplies `__call__`. Python's special-method lookup is not equivalent in every case to looking up an arbitrary attribute named `__call__` on an instance. Do not dynamically attach special methods as a workaround. No independent class implementation is required for this lesson.

Callable instances can be useful where behavior needs configuration, but they may also maintain mutable state. When comparing functions and callable instances, evaluate the input/output contract and state model rather than choosing a representation by habit.

## 7. Callable contracts, compatibility and failures

A useful callback interface describes at least the expected inputs, result and error behavior. For example, a trusted text normalizer is expected to accept one positional string and return a string. The callable could be a user-defined function, a suitable built-in method, or another compatible callable. It should perform only the intended transformation under the exercise's trust assumptions.

**D12 — A callable is not necessarily a compatible normalizer.**

```python
def no_arguments():
    return "ready"


for operation in (no_arguments, len, str.lower):
    print(callable(operation))
    try:
        result = operation("Ab")
        print(type(result).__name__, result)
    except TypeError:
        print("TypeError")
```

Expected output:

```text
True
TypeError
True
int 2
True
str ab
```

The first operation is callable but cannot accept the provided argument. The second accepts it but returns the wrong result kind. The third satisfies the minimal contract for this example. There are more subtle cases: a callback can return a string with incorrect semantics, raise `TypeError` from inside its body, or produce side effects before failing. Catching all `TypeError` exceptions and calling a different function would hide real defects. Do not execute a callback twice simply to determine whether it is compatible.

A signature can help with diagnostics (File 02 introduced `inspect.signature`), but not every callable supports introspection. A compatible signature is not a semantic proof. Runtime checks can validate the observed result, not guarantee that arbitrary code is safe. A type hint, if later used, documents and supports static checking; it is not a runtime sandbox. This lesson does not require typing generics or callable protocols.

| Question | Appropriate technique |
|---|---|
| Is it apparently callable? | `callable()` |
| Does this invocation bind successfully? | Document the signature; execute controlled tests |
| Is this returned value a valid string? | Validate the result |
| Is it the correct transformation? | Independent expected-output tests |
| Is it permitted to run? | Restrict selection to trusted, reviewed operations |
| Is it safe to retry? | Explicit side-effect and failure contract; not implied by callability |

## 8. Allowlisted dictionary-based dispatch

Dispatch means selecting an operation at runtime and invoking it. A dispatch table maps public operation keys to permitted callable objects. It separates selection from execution, which makes the supported operations visible and makes individual rules easier to test. For a tiny two-branch decision, a clear `if` may still be simpler.

**D13 — Select from a small, allowlisted dictionary.**

```python
operations = {
    "lower": str.lower,
    "upper": str.upper,
    "strip": str.strip,
}
for mode in ("upper", "strip", "missing"):
    if mode not in operations:
        print("unsupported operation")
        continue
    operation = operations[mode]
    print(repr(operation("  Ab  ")))
```

Expected output:

```text
'  AB  '
'Ab'
unsupported operation
```

In this table, the keys are data and the values are callable objects. The user may choose an existing key; the user does not provide executable code. The programmer establishes the finite set of permitted operations. Lookup retrieves the operation; the subsequent call invokes it. There is no automatic fallback to an unspecified transformation. Unsupported configuration is an observable error rather than a silent change in business behavior.

```text
external key (data) -> exact allowlist membership check
                              |
                  +-----------+-----------+
                  | missing               | present
                  v                       v
              reject key             retrieve callable
                                          |
                                          v
                                 call with validated text
```

Avoid `eval`, dynamic imports or arbitrary attribute lookup from untrusted strings as replacements for the explicit table. The table is a selection boundary, not a general security sandbox. It does not make trusted code incapable of side effects, prevent table mutation by arbitrary code in the same process, or enforce operating-system permissions. Maintain control over who supplies the table and the callback objects. Separate the application-facing key from implementation names; that allows a controlled internal refactor without changing the public interface.

## 9. Guided practical exercise — Bounded text normalization and allowlisted dispatch

### 9.1 Problem and scope

Build two functions for an imaginary local data-quality component. The first accepts a trusted callable so developers can reuse the same validation workflow. The second accepts a mode string and resolves it to one of three reviewed operations. A customer-controlled setting may select a mode, but it must never be interpreted as executable code.

**Difficulty:** foundational to intermediate. **Prerequisites:** strings, dictionaries, functions, exceptions, keyword-only arguments, object references, explicit validation and basic testing. **Inputs:** synthetic labels only. No files, external services, credentials, private data or additional dependencies are required. This is not a production text-cleaning or multilingual identity-matching service.

### 9.2 Interface contract and requirements

These are exercise-specific design choices. Do not generalize them into restrictions on all Python strings or callables.

| Interface | Input contract | Result |
|---|---|---|
| `normalize_text(text, normalizer)` | Exact built-in `str`, 0–100 code points; trusted callable accepting one positional string | Exact built-in `str`, 0–200 code points |
| `normalize_by_name(text, *, mode="lower")` | Same text contract; exact built-in `str` mode, one of `lower`, `upper`, `strip` | Result of the selected operation |

The use of exact built-in types (rather than accepting subclasses) keeps the beginner exercise's validation behavior narrow and predictable. Real libraries may intentionally accept compatible subclasses or protocols. The length limit counts Python string elements (Unicode code points), not encoded bytes, grapheme clusters, display columns or tokens. Empty text is valid. No automatic stripping, Unicode canonical normalization, case folding or normalization of mode keys occurs. The `str` methods apply their documented behavior; Unicode case conversion can change string length. The 200-character output limit is enforced after invocation; it does not prevent a callback from allocating a large result before validation.

Functional requirements:

- `normalize_text` must validate text type and length before inspecting or invoking the supplied normalizer.
- Reject a non-callable normalizer with `TypeError`.
- Invoke the trusted callable exactly once on valid input. Do not retry or swallow its exceptions.
- Check the observed result's exact type and length; reject invalid results.
- `normalize_by_name` must check mode type first, then allowlist membership. Unknown modes raise `ValueError` before any text validation or transformation. This precedence is an explicit teaching decision.
- Delegate selected operations to `normalize_text`; do not duplicate the validation workflow.
- No hidden accumulation, mutation of input data, automatic fallback or arbitrary code execution. With the three built-in operations and immutable inputs, repeated calls are independent. For arbitrary developer-supplied callables, side effects are not ruled out by the wrapper; trusted callers are responsible for satisfying the behavior contract.

| Condition | Expected outcome |
|---|---|
| `normalize_text("  A  ", str.lower)` | `"  a  "` |
| `normalize_text("", str.upper)` | `""` |
| `normalize_by_name("Ab", mode="upper")` | `"AB"` |
| `normalize_by_name("  Ab  ", mode="strip")` | `"Ab"` |
| `normalize_by_name("Ab")` | `"ab"` |
| `normalize_by_name("Ab", mode="LOWER")` | `ValueError` |
| `normalize_by_name(7, mode="unknown")` | `ValueError` (mode precedes text) |
| `normalize_text(7, str.lower)` | `TypeError` |
| `normalize_text("x" * 101, str.lower)` | `ValueError` |
| `normalize_text("Ab", len)` | `TypeError` after callback result validation |
| A compatible callback raises an exception | Original exception propagates; no retry |

### 9.3 Decomposition, pseudocode and correctness reasoning

The responsibilities are selection, input validation, execution and output validation. The selection layer is small; the trusted-callback layer owns the common contract. Keeping them separate makes it possible to test a custom normalizer and the public configuration boundary independently.

```text
NORMALIZE_TEXT(text, normalizer):
    REQUIRE exact string input
    REQUIRE length <= 100
    REQUIRE normalizer is callable
    result <- invoke normalizer(text) exactly once
    REQUIRE exact string result
    REQUIRE result length <= 200
    RETURN result

NORMALIZE_BY_NAME(text, mode):
    REQUIRE exact string mode
    DEFINE approved operations
    REQUIRE mode exists in approved operations
    RETURN NORMALIZE_TEXT(text, approved operation for mode)
```

```mermaid
flowchart TD
    A[Mode and text] --> B{Exact string mode?}
    B -- No --> C[Raise TypeError]
    B -- Yes --> D{Known mode?}
    D -- No --> E[Raise ValueError]
    D -- Yes --> F[Select trusted callable]
    F --> G[Validate text type and size]
    G --> H{Valid text and callable?}
    H -- No --> I[Raise contract error]
    H -- Yes --> J[Invoke once]
    J -- Exception --> K[Propagate original exception]
    J -- Result --> L{Valid output type and size?}
    L -- No --> M[Raise contract error]
    L -- Yes --> N[Return result]
```

Correctness argument: every normal return passes both input and output validation. If any pre-invocation check fails, execution cannot reach the callback. A valid invocation reaches exactly one call site, with no retry loop. If the callback raises, control exits before result validation. Public dispatch reaches the call site only after a permitted key is selected. These properties do not guarantee that arbitrary supplied callbacks are semantically correct or have no side effects. The independent oracle must establish the expected behavior of the three selected transformations within the tested domain.

### 9.4 Guided implementation and tests

**D14 — Complete reference implementation with executable checks.** Save this entire block in one local file. The verification functions are intentionally simple and do not require `pytest`. The checks raise explicit exceptions rather than relying on `assert`, so they remain active under Python's optimization flag. The counter tracks checks, not the number of individual operations run inside each check.

```python
def normalize_text(text, normalizer):
    """Run one trusted text-to-text operation with bounded input/output."""
    if type(text) is not str:
        raise TypeError("text must be a string")
    if len(text) > 100:
        raise ValueError("text is too long")
    if not callable(normalizer):
        raise TypeError("normalizer must be callable")

    result = normalizer(text)
    if type(result) is not str:
        raise TypeError("normalizer must return a string")
    if len(result) > 200:
        raise ValueError("result is too long")
    return result


def normalize_by_name(text, *, mode="lower"):
    """Select one approved normalization operation by an exact key."""
    if type(mode) is not str:
        raise TypeError("mode must be a string")
    operations = {
        "lower": str.lower,
        "upper": str.upper,
        "strip": str.strip,
    }
    if mode not in operations:
        raise ValueError("unsupported mode")
    return normalize_text(text, operations[mode])


def check_equal(actual, expected):
    if actual != expected or type(actual) is not type(expected):
        raise AssertionError(f"expected {expected!r}, got {actual!r}")


def expect_error(error_type, operation, *args, **kwargs):
    try:
        operation(*args, **kwargs)
    except error_type as error:
        if type(error) is not error_type:
            raise AssertionError("unexpected exception subclass") from error
        return error
    raise AssertionError(f"expected {error_type.__name__}")


def run_checks():
    checks = 0
    for text, mode, expected in [
        ("  A  ", "lower", "  a  "),
        ("  a  ", "upper", "  A  "),
        ("  Ab  ", "strip", "Ab"),
        ("", "lower", ""),
        ("", "upper", ""),
        ("", "strip", ""),
        ("\t\n", "strip", ""),
        ("a" * 100, "upper", "A" * 100),
        ("Straße", "upper", "STRASSE"),
        ("A B", "strip", "A B"),
    ]:
        check_equal(normalize_by_name(text, mode=mode), expected)
        checks += 1
    check_equal(normalize_by_name("MiXeD"), "mixed")
    checks += 1
    check_equal(normalize_text("Ab", str.lower), "ab")
    checks += 1

    def expand(text):
        return text + text

    check_equal(normalize_text("a" * 100, expand), "a" * 200)
    checks += 1

    class StringSubclass(str):
        pass

    for bad_text in (None, 12, True, b"a", ["a"], StringSubclass("a")):
        expect_error(TypeError, normalize_text, bad_text, str.lower)
        checks += 1
    for bad_mode in (None, 12, True, ["lower"], StringSubclass("lower")):
        expect_error(TypeError, normalize_by_name, "a", mode=bad_mode)
        checks += 1
    for bad_mode in ("", "LOWER", " lower", "unknown", "__class__"):
        expect_error(ValueError, normalize_by_name, "a", mode=bad_mode)
        checks += 1

    expect_error(ValueError, normalize_text, "x" * 101, str.lower)
    checks += 1
    expect_error(TypeError, normalize_text, "a", "lower")
    checks += 1
    expect_error(TypeError, normalize_text, "a", len)
    checks += 1
    expect_error(TypeError, normalize_text, "a", "b".lower)
    checks += 1

    def too_long(text):
        return "x" * 201

    def subclass_result(text):
        return StringSubclass(text)

    expect_error(ValueError, normalize_text, "a", too_long)
    checks += 1
    expect_error(TypeError, normalize_text, "a", subclass_result)
    checks += 1

    expect_error(ValueError, normalize_by_name, 42, mode="unknown")
    checks += 1
    expect_error(TypeError, normalize_by_name, "x" * 101, mode=None)
    checks += 1
    expect_error(ValueError, normalize_text, "x" * 101, None)
    checks += 1

    calls = []

    def counted(text):
        calls.append(text)
        return text.upper()

    expect_error(TypeError, normalize_text, 1, counted)
    expect_error(ValueError, normalize_text, "x" * 101, counted)
    check_equal(calls, [])
    checks += 1
    check_equal(normalize_text("a", counted), "A")
    check_equal(calls, ["a"])
    checks += 1

    failure = RuntimeError("synthetic callback failure")

    def fail(text):
        calls.append(text)
        raise failure

    caught = expect_error(RuntimeError, normalize_text, "b", fail)
    if caught is not failure:
        raise AssertionError("callback exception was replaced")
    check_equal(calls, ["a", "b"])
    checks += 1

    def fail_type(text):
        raise TypeError("error inside callback")

    error = expect_error(TypeError, normalize_text, "a", fail_type)
    check_equal(str(error), "error inside callback")
    checks += 1

    check_equal(normalize_by_name("A", mode="lower"), "a")
    check_equal(normalize_by_name("A", mode="upper"), "A")
    check_equal(normalize_by_name("A", mode="lower"), "a")
    checks += 1
    return checks


if __name__ == "__main__":
    print(repr(normalize_text("  ALPHA  ", str.lower)))
    print(repr(normalize_by_name("  ALPHA  ", mode="strip")))
    print("guided checks:", run_checks())
```

Expected output:

```text
'  alpha  '
'ALPHA'
guided checks: 43
```

### 9.5 Dry run and design review

Trace `normalize_by_name("  Ab  ", mode="upper")` by hand before running the reference solution.

| Step | Operation | Observation |
|---|---|---|
| 1 | Bind arguments | `text="  Ab  "`, `mode="upper"` |
| 2 | Check mode type | Exact string, valid |
| 3 | Build operation table | Three public keys |
| 4 | Test membership and retrieve | `str.upper` |
| 5 | Enter common validator | Text type is valid; length is 6 |
| 6 | Check callability | True |
| 7 | Invoke once | `"  AB  "` |
| 8 | Validate result | String, length 6 |
| 9 | Return | No further transformation |

Now trace `normalize_by_name(42, mode="unknown")`. The key is a string, but membership fails. The common validator is never entered. Compare `normalize_text("Ab", len)`: validation admits the callable, it returns integer 2, and the output type check fails. These two failures arise at different layers. Do not classify both as "bad input" without identifying which contract is violated.

The `counted` function in the guided tests deliberately records calls. It is a test double, not an approved production normalizer. It demonstrates that a call-count guarantee can be checked without changing the wrapper. The raised exception object is also retained in a local variable for a specific identity comparison; the exercise does not require retaining arbitrary real error tracebacks in production logs.

### 9.6 Independent variation (do not copy the reference solution)

After completing the guided work, design a different dispatcher for local, synthetic log labels. The public keys must be `trim`, `lower`, and `clean` (remove surrounding whitespace then lowercase). Use a single reusable callback runner with a 40-code-point input limit and a 80-code-point result limit. Do not change the guided code to make the independent task pass. Write a new exercise script in your disposable workspace.

Before coding, specify the error precedence for invalid keys and invalid text. Record expected outputs for `"  ALERT  "`, an empty string, all whitespace, a 40-character value, a 41-character value, an unknown key and an incompatible callable. Include a call-count probe and exception-propagation probe. Verify that `trim` and `clean` produce different output on the same uppercase input. Then change one assumption, for example whether leading whitespace should be retained by `lower`, and explain which tests must change and why. Do not silently change expected outcomes after seeing the implementation's behavior.

Graduated hints: (1) write the contract for a one-argument text operation; (2) implement the smallest named `clean` function; (3) construct a table of references, not results; (4) put prechecks before invocation and result checks after invocation; (5) test an unsupported key before testing happy paths. The independent implementation and its evidence are deliberately not supplied.

Acceptance: exact mode allowlist; correct text transformations and explicit rejection; no dynamic execution; test evidence for valid/invalid cases, invocation count and propagation; explanation of each name binding; successful change of one assumption without AI-generated implementation. Submit the independently written code, predicted and observed results, and a short defect/remediation log.

## 10. Independent programming exercises

Complete these in order, without using an AI-generated implementation. Each exercise is a small local script, not an addition to the official project tree. First state the contract, draw the relevant data flow, write independent expected results, then implement. If you need a hint, take one level at a time. No complete solutions are included.

### Exercise A — Deferred operation registry (beginner)

**Purpose:** distinguish a function from its return value and prove that registration is not invocation. **Prerequisite:** Sections 2–5. Create a local dictionary whose keys `"inc"` and `"double"` refer to two named functions accepting an exact integer in the range -10 through 10. An unknown key raises `ValueError`; a non-string key or invalid integer type raises `TypeError`; out-of-range integer raises `ValueError`. Validate the key before the numeric input. Return the incremented or doubled integer. Do not print inside the functions except in a controlled test probe. Do not allow `bool` as input.

Examples: `inc(3)` produces 4; `double(-3)` produces -6; `double(0)` produces 0; `inc(10)` produces 11 (output need not be within the input interval). Test -10 and 10, `False`, a missing key and an unhashable key such as a list. Predict what happens if the table stores `increment(0)` instead of `increment`. Add a local call log that proves no body executes during table construction and only the selected body executes on a valid dispatch. Remove the log from the actual operation implementation afterward.

Hints: start with an operation signature; separate lookup from invocation; validate before membership lookup. Expected complexity: constant number of bounded integer operations for each dispatch; fixed-size table. Deliver the contract, two functions, dispatcher, at least ten cases and call-count evidence. Accept only if the unknown key fails explicitly and the body of the unselected function is not invoked.

### Exercise B — Trusted formatter boundary (intermediate)

**Purpose:** distinguish callable capability from interface compatibility. **Prerequisite:** Sections 6–7 and guided exercise. Write a function that accepts an exact integer in 0–999 and a trusted callable accepting that integer and returning an exact string of length 1–12. Reject invalid input before invocation, non-callables with `TypeError`, wrong result types with `TypeError`, and results outside the length interval with `ValueError`. Do not catch and retry callback failures. Define a named formatter that produces `"id-7"` for 7. Use the callable `str` as a second formatter. A callback returning the integer itself must be rejected.

Examples: `7` with the named formatter produces `"id-7"`; `0` with `str` produces `"0"`; 999 is accepted; 1000 and -1 fail. Test a no-argument callable, a callback raising a synthetic exception, an empty returned string, exactly 12 characters, and 13 characters. Record call counts on successful and failed invocations. Draw the flowchart from input validation to result validation. Hints: split preconditions and postconditions; call exactly once; test `type` before numeric comparisons. Complexity: wrapper is constant relative to the callback, but callback cost is not bounded by that claim. Deliver the code, at least twelve independently designed tests, the trace and a failure explanation.

### Exercise C — Returned rule selection (intermediate)

**Purpose:** return a callable rather than a computed Boolean. **Prerequisite:** File 11 and Sections 4–5. Design two named rules for synthetic scores: `pass_basic(score)` is true for scores at least 50; `pass_strict(score)` is true for scores at least 80. Each rule accepts exact integers 0–100 and rejects invalid type or range with the same error policy as Exercise A. Write a selector that takes an exact string key `basic` or `strict`, rejects other keys, and returns the matching callable. Retain two selected references, invoke them after both selections have occurred, and compare results.

Examples: score 50 gives true for basic and false for strict; score 80 gives true for both; score 0 fails both but is a valid input; score 100 passes both. Test 49, 79, invalid values and unknown keys. Do not use global configuration to store the currently selected rule. Do not use closures unnecessarily: existing named functions are adequate. Hints: selection and evaluation should have separate contracts; check identity using `is` where appropriate; interleave calls. Deliver a decision table, independent implementation, test results and a defense of why retaining a callable does not imply retaining one result.

### Exercise D — Dispatch refactoring and negative test (intermediate)

**Purpose:** compare two design approaches without changing public behavior. **Prerequisite:** Sections 8–9. Implement a simple branch-based classifier for synthetic severity names `"low"`, `"medium"`, `"high"` that returns the corresponding integer 1, 2, 3. Input must be an exact string. Reject unknown keys with `ValueError` and invalid type with `TypeError`. Then refactor to an allowlisted dispatch table whose values are named no-argument functions returning these integers. Use explicit function calls only after validation.

Examples: `"high"` gives 3; `"LOW"`, `" low"`, `""`, and `"__dict__"` are unknown keys. A list and `None` are invalid types. Freeze the expected-output table before refactoring, run both implementations against it, and introduce a deliberate swapped mapping defect. Verify that the unchanged tests catch it. Restore the original correct code. Hints: the branch-based solution may actually be clearer for constant values; compare against a simple dictionary of data values too, without replacing the required callable exercise. Discuss whether the extra abstraction is justified. Deliver the original and refactored implementations, independent tests, defect evidence and a short engineering decision. Do not claim that one approach is faster without measuring.

## 11. Systematic debugging and common mistakes

| Symptom | Likely cause | Diagnostic and corrective action |
|---|---|---|
| Work occurs before registration completes | Stored `handler()` instead of `handler` | Trace evaluation order; retain the function object |
| `'str' object is not callable` | A string result or name shadowed a callable | Inspect the binding at the exact call site; restore the reference |
| Missing/excess positional argument | Wrong function or bound method selected | Compare documented signature and call contract |
| A numeric result passes through a text pipeline | Checked `callable` but not the return type | Enforce the postcondition, test wrong-result callback |
| Unknown mode unexpectedly succeeds | Silent fallback or permissive key conversion | Reject unsupported exact keys before invocation |
| Callback runs twice | Probe execution, retry, or accidental duplicate invocation | Count calls and define explicit failure behavior |
| All registered callbacks behave identically | Shared mutable state or late binding | Apply File 12 reasoning; test delayed/interleaved calls |
| A valid key calls the wrong handler | Incorrect registry entry | Write expected results per key before testing |
| Code with untrusted input reaches arbitrary functions | Dynamic execution or uncontrolled lookup | Use a finite trusted registry and reject unknown keys |

**D15 — Diagnose a premature invocation defect.**

```python
def label():
    print("created")
    return "ready"


broken = {"status": label()}
print(callable(broken["status"]))
try:
    broken["status"]()
except TypeError:
    print("TypeError")

fixed = {"status": label}
print(callable(fixed["status"]))
print(fixed["status"]())
```

Expected output:

```text
created
False
TypeError
True
created
ready
```

Debugging workflow: reproduce with the smallest case; identify whether the object is a callable or the result of calling it; write a hypothesis; compare expected with actual call order; make a minimal fix; rerun the original test and an independent negative case. A change that removes the failing assertion is not a correction. If an exception originates inside the callback, preserve the distinction from a call-shape or output-contract error. Avoid dumping all local variables or internal function attributes into logs; synthetic operation keys and sanitized error categories are enough for this exercise.

## 12. Engineering decisions, complexity and industry applications

### 12.1 Choose the simplest representation of behavior

**D16 — Equivalent branch selection and dictionary dispatch.**

```python
def via_branch(text, mode):
    if mode == "lower":
        return str.lower(text)
    if mode == "upper":
        return str.upper(text)
    raise ValueError("unsupported mode")


def via_table(text, mode):
    operations = {"lower": str.lower, "upper": str.upper}
    if mode not in operations:
        raise ValueError("unsupported mode")
    return operations[mode](text)


for mode in ("lower", "upper"):
    print(via_branch("Ab", mode) == via_table("Ab", mode))
```

Expected output:

```text
True
True
```

This demonstration assumes valid string input and mode types. It compares results for two selected keys, not complete equivalence on every possible Python object. A real refactor must preserve the documented invalid-input behavior too.

| Approach | Strength | Trade-off |
|---|---|---|
| Direct named call | Explicit, easy to read and debug | Behavior fixed at that call site |
| Conditional selection | Clear for few options or asymmetric rules | Can become repetitive as options grow |
| Pass a callable | Reuse common orchestration, inject test behavior | Caller must supply a compatible trusted operation |
| Return a callable | Separate configuration from later execution | More indirection; captured state requires care |
| Allowlisted dictionary | Visible supported choices, uniform dispatch | Registry entries must be controlled and tested |
| Callable instance | Encapsulates behavior and configuration | Adds object lifecycle/state; advanced OOP coverage later |

### 12.2 Cost model

Let `n` be input string length, `r` output length, `k` number of registered operations and `T_callback` the cost of executing a callback. Evaluating a simple function reference does not copy the function body. Storing `k` references uses O(k) reference storage, apart from the objects they retain. Creating a table with `k` entries incurs O(k) expected construction cost under ordinary hash-table behavior and O(k) additional storage. Dictionary lookup usually has expected constant probe cost for ordinary keys; hashing/comparing a string depends on its length and worst-case collision behavior differs. Do not claim guaranteed constant time for arbitrary mappings. In the fixed three-entry exercise the table size is constant; mode length is not explicitly bounded, so do not ignore the cost of long mode strings at a public service boundary.

The wrapper performs a fixed number of checks and one callback invocation. On ordinary CPython strings, obtaining the length uses stored length information; a portable algorithmic analysis can treat this as a primitive operation within the chosen runtime model. Built-in case conversion and stripping generally process characters and may allocate result strings; estimate O(n + r) time and O(r) output storage, with implementation-specific details. For arbitrary trusted callables the total time includes `T_callback`, and memory includes whatever the callback retains or allocates. A length check on the returned string is not an allocation budget, deadline, or limit on arbitrary callback cost. No measured performance claim is made.

### 12.3 Where the design appears in engineering

Data engineering: normalization steps can be selected by an approved source schema. A transformation function may be unit-tested against a fixture without a database connection. Real pipelines must also handle schema evolution, provenance, rejected records and locale-sensitive text policies. Lowercasing alone is not a universal data-cleaning strategy.

Machine learning: text preprocessing can use a consistent operation for offline training and online inference. Store the stable configuration key and version, not a raw function object, in a model configuration artifact. Verify that both paths resolve it to equivalent behavior. A different normalization policy can change tokenization and model outputs; do not substitute this exercise for model-specific preprocessing.

AI engineering: a tool router can associate an approved operation key with a local handler. This resembles the table mechanism, but actual tool execution requires explicit authorization, input schema validation, side-effect policies, resource limits and audit evidence. A function dictionary is not an agent security architecture. Untrusted model output should remain data until validated by a controlled execution boundary.

Backend engineering: a command handler or business rule can be selected by a known type. Stable keys allow internal refactoring without changing the API contract. Exceptions and error translations should be defined by the service boundary; blindly retrying arbitrary handlers can duplicate effects.

Testing: a trusted test double can record inputs and return a known result, allowing you to verify call order and argument passing without invoking external services. Test doubles should complement, not replace, tests against the real reviewed local transformations. Preserve independent expected results.

## 13. Safe execution, evidence and AI-assisted coding verification

Use a clean local directory. Save each demonstration separately (for example `d01.py` through `d16.py` in your temporary practice area, not in the authoritative curriculum tree). Record your actual Python version with `python --version` (or the appropriate `python3`/`py -3` command). Run `python d01.py` and compare the output with the documented expectations. For D14 use `python d14.py` and `python -O d14.py`. Do not install anything or enable network permissions for this lesson. The script names are illustrative learner workspace names, not additional deliverable files.

Use `repr()` for inspecting string whitespace. Record expected outputs before execution. Preserve the exact input (including blank strings, tabs and spaces), mode, callable identifier, observed result/exception category, interpreter version, and pass/fail decision. For failure tests, record whether invocation occurred and how many times. Do not collect credentials, real customer text, source-code secrets, or live callback payloads in evidence.

AI-assisted review may be useful after independent prediction and implementation. Ask AI to identify contract gaps or propose negative cases, but do not treat generated code as authoritative. Verify callable references, signatures, actual return types and whether the operation registry is explicitly allowlisted. Reject suggestions that use arbitrary dynamic execution or weaken checks to accept unknown keys. Do not grant a coding agent network access or permission to execute arbitrary plugins for this lesson. Keep test expectations independent from the implementation. If AI changes a test, review the diff and justify the change against the original requirement; do not accept deleted assertions, broad exception swallowing or fabricated output. Perform the independent variation and one deliberate defect-and-repair cycle without AI assistance.

Suggested evidence table (fill with actual observations, never pre-mark as passed):

| Case ID | Input/mode | Predicted result or error | Observed result/error | Calls | Status |
|---|---|---|---|---:|---|
| E01 | `"  A  "`, lower | `"  a  "` | Pending | — | Pending |
| E02 | `"A"`, unknown | `ValueError` | Pending | — | Pending |
| E03 | `"A"`, trusted callback returning `1` | `TypeError` | Pending | — | Pending |
| E04 | Independent variation | Write before run | Pending | — | Pending |

A passing guided script is not proof that the learner can write or explain the solution independently. Preserve the original implementation and tests when testing a deliberate defect; restore the correct code afterward. Work with synthetic local data only. A callable check, output validation and an allowlist do not constitute a general sandbox or safety guarantee.

## 14. Module project integration

The Module 04 project is `Projects/01-reusable-business-rule-function-library.md`. The design skills in this lesson will support its reusable function contracts and higher-order functions where appropriate. A potential small integration is a rule selector returning a permitted validation or transformation function and a shared routine accepting that function. Keep operations narrow and testable, prefer explicit configuration, and separate input checking from rule-specific logic.

Traceability to the stage-level roadmap is conceptual: the Data Quality and Transformation Pipeline can later reuse a reviewed normalizer; the Rule-Based Risk Review Engine can select deterministic rules through controlled keys; the Reusable Python Validation Library can accept a documented validation callable; the later Plugin-Based Task Execution Engine can build on controlled dispatch with additional loading, lifecycle and security responsibilities. These are examples of downstream use, not existing repository contracts. Do not modify or prematurely implement those project repositories during this lesson.

Before using a function-based registry in the module project, establish the public key set, operation signature, error policy, intended side-effect behavior, version compatibility and test coverage for each operation. Demonstrate two independent calls and a rejected unknown key. If the project only needs a straightforward conditional or data dictionary, explain why no callable abstraction is required. Subsequent lessons will address lambda readability, collection operations, pure functions, composition and systematic function verification.

## 15. Knowledge assessment and mastery verification

Answer without running code or using AI assistance on the first attempt. Explain your reasoning, not just the result.

1. What makes a function a first-class object? Which parts of this description also apply to other Python objects?
2. What is the difference between `f`, `f()` and `g = f`?
3. If `g = f` and `f` is later rebound to another function, what does `g` refer to?
4. Why does `str.lower` work as a one-argument string normalizer while `"HELLO".lower` normally does not?
5. What does `callable()` establish, and what three properties does it not establish?
6. Explain the two calls in `select_case(True)("Ab")`. Is returning an existing callable the same as creating a closure?
7. Why is `len` not an appropriate text-to-text normalizer despite being callable?
8. Trace `normalize_by_name(42, mode="unknown")`. Which check wins and why?
9. What can an allowlisted dictionary prevent, and what does it not protect against?
10. If a callback raises an internal `TypeError`, why might broad exception handling around invocation obscure a defect?
11. How would you show that an invalid text input does not invoke a callback and that valid input invokes it only once?
12. When would you prefer a simple conditional to a dispatch table? Explain how you would preserve compatibility during refactoring.

Suggested mastery gate (lesson-local, not formal stage approval): correctly explain at least 10 of 12 questions, including 2, 4, 5, 8, 9 and 11; accurately trace D05 and D13 before executing; complete D14; implement the independent variation with normal, boundary, unknown-key, incompatible-callback and failure-propagation checks; independently identify and repair a premature-invocation or incorrect-mapping defect using unchanged tests. Explain the security limitations of the design and present evidence without claiming unobserved execution. Finish the four independent exercises or record remediation work for each unfinished competency.

Remediation: if references and results are confused, repeat D01–D03 and draw two names pointing to the same object. If bound method behavior is unclear, repeat D10 and compare the explicit receiver with the retained receiver. If output validation is missed, repeat D12 and change the expected result type before testing. If unsupported keys pass silently, redo D13 with a negative case and explain why automatic fallback is risky. If a callback runs twice, instrument a trusted test double with an independent call log. Repeat the independent task on a fresh small specification after correcting errors. Do not advance on the basis of reading alone.

## 16. Summary and subsequent learning requirements

Functions are values with executable behavior. Names, collections, arguments and returns can carry references to them. Retrieving a reference is distinct from calling it. A higher-order function accepts or returns function values; a callable is a broader category than a user-defined function. Callability does not imply interface compatibility, purity, security, or correctness. A bounded wrapper can enforce observable input and output conditions; an allowlisted dispatcher selects known operations without interpreting arbitrary input as executable code. A trusted callback may still fail or perform effects, so retain explicit error and ownership policies.

Remember the mental model: select the reference → validate the contract → invoke once → verify the result. Choose direct calls and conditional logic when simpler. Add a callable abstraction only when it makes the design easier to extend, reuse or verify.

The next scheduled lesson is `09-lambda-expressions-and-when-not-to-use-them.md`, within SC03. It will examine anonymous function expressions, expression restrictions and when named functions provide greater clarity. File 10 will cover map, filter, reduce and sorting key functions. File 13–17 will develop purity, immutability, higher-order design, composition, testable interfaces and refactoring. Do not expand this lesson into full OOP, asynchronous programming, plugin loading, type-system design or production agent execution.

Before advancing, retain the independent implementation, traces, observed test results and your explanation of function references and safe selection. Completion of this learning material is distinct from demonstrated mastery.
