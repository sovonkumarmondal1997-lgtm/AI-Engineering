# Assertions Are Not Untrusted-Input Validation

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** 06-Exceptions-Validation-and-Resource-Management  
**Subcategory:** SC03-Boundary-Validation-and-Recovery-Policy  
**Scheduled position:** 08/88 category · 08/14 module  
**Baseline:** Python 3.13; standard library only  
**Suggested study time:** 5–7 hours, including independent practice (an estimate, not a mastery guarantee).

## 1. Purpose and learning outcomes

You have learned how to classify failures, propagate exceptions, release resources, validate data before processing and choose a recovery policy. This lesson closes an important gap: a condition that appears to be enforced by the source code may not be enforced by the interpreter in every supported execution mode. In Python, `assert` is one such mechanism. It expresses a developer's expectation; it is not an unconditional validation or security control.

This matters because a service can appear correct during development, then accept an invalid amount, invalid data record or forbidden action when it is launched with optimization enabled. The defect is architectural: a required control was placed in optional diagnostic code. Running without optimization today is not a sufficient reason to use an optional control. Conversely, removing every assertion is not a good design either: internal postconditions are often valuable for diagnosing defects during development.

After completing the lesson, you should independently be able to:

- Explain preconditions, postconditions, invariants, trust boundaries and the purpose of an assertion.
- Trace evaluation of both forms of `assert`, including truth testing, the message expression and `AssertionError`.
- Explain `__debug__`, CPython's `-O` and `-OO`, and why optimization can change the behavior of poorly designed programs.
- Demonstrate removal of a required check and side effect using harmless local examples.
- Replace an assertion-based external check with explicit exception-based validation, choosing an appropriate exception and preserving the original contract.
- Use a side-effect-free assertion for an internal postcondition only when program correctness does not rely on its execution.
- Keep invalid inputs separate from unexpected defects when applying a recovery policy.
- Verify the same required behavior in both normal and optimized processes, using test checks that themselves remain active.
- Review AI-generated code for omitted checks, weakened tests and false confidence from a single successful execution mode.

Scope: the syntax and semantics of assertions, boundary contracts and verification. This lesson does not teach advanced testing frameworks, static typing, custom context-manager implementation, authentication systems, payment integration or model frameworks. The module project follows this lesson; its specification is a separate file. No claim of mastery is made merely by completing a read-through.

## 2. Prerequisites and entry diagnostic

You need Boolean expressions and short-circuiting, functions and return values, exact type checks, dictionaries and lists, exceptions and traceback interpretation (Files 01–04 and 06), context-managed file handles (File 05), and boundary validation/recovery policy (File 07).

Before continuing, predict these without running code:

| Diagnostic | What to explain |
|---|---|
| `0 <= 1000 <= 1000` | Why the upper bound is inclusive |
| `type(True) is int` versus `isinstance(True, int)` | Why an exact-integer contract excludes Boolean values |
| `if not condition: raise ValueError('invalid')` | Which control-flow path runs when the condition is false |
| `try: ... except ValueError: ...` | Whether `TypeError` or `AssertionError` matches this handler |
| A missing file versus a malformed record | Whether recovery is allowed and who owns that decision |
| `with open(...) as handle:` followed by an exception | Why closure is attempted during ordinary unwinding |

Check your reasoning: the first expression is true, the exact type check is false and the `isinstance` check true; the explicit raise executes only when the condition fails; `ValueError` does not catch those unrelated exception classes. A missing required source can invalidate the entire operation, while a malformed record may be quarantined only under an authorized policy. A successfully entered ordinary file context attempts closure on normal or exceptional exit. If you cannot explain one of these, revisit the preceding lesson and write a two- or three-line scratch demonstration before advancing. Avoid treating the answers as facts to memorize; trace them with concrete inputs.

## 3. Study workflow and safe environment

Use an isolated scratch directory outside the canonical curriculum tree. The filenames below are learner-created practice files, not additions to the roadmap. Save each named Python block into its indicated file; do not concatenate unrelated demonstrations. Do not run against production data, accounts or services. All amounts, principals and records are synthetic. No installation, network connection, privilege change or paid service is needed.

Run `python --version` and confirm that the interpreter is Python 3.13.x. On systems where the executable is named `python3`, substitute that command; on Windows the Python launcher may be used as `py -3.13` if installed. Use the same executable for every run. Commands below use `-E` to ignore `PYTHON*` environment settings, including an existing `PYTHONOPTIMIZE`, so that the comparison is controlled. For example:

```sh
python -E -c "import sys; print(sys.version); print(__debug__, sys.flags.optimize)"
python -E -O -c "import sys; print(__debug__, sys.flags.optimize)"
python -E -OO -c "import sys; print(__debug__, sys.flags.optimize)"
```

Expect the mode pairs `True 0`, `False 1`, `False 2` on CPython. Version details vary. If the first pair differs, check the exact interpreter and launcher. `-E` does not make arbitrary code safe; it is only environment isolation for this experiment. In a notebook the kernel was started earlier, so starting a shell command with `-O` does not alter the running kernel. Use fresh terminal processes. Never attempt to assign to `__debug__`.

For each example, predict output, run the script, compare, explain the difference, and record interpreter version, command, inputs, output and exit status. All outputs shown below are expected outputs; your results are not yet assessed. Deliberately flawed demonstrations are labelled and must not be used as actual validation.

## 4. Contracts, invariants and trust

A contract specifies which inputs a function accepts, what it returns on success and which failures are possible. For a public quantity boundary, an exact integer between 0 and 1000 inclusive is permitted. A precondition is a requirement before a computation. A postcondition is an expectation after successful completion. An invariant is a property that holds at designated points of an algorithm or object's lifecycle. For example, after every record in an accounting loop, the number of observed records equals accepted plus rejected. That is a relationship among internal state values, not a substitute for the original data contract.

A boundary is a point where representation, responsibility or trust changes. A value from a user, file, environment, model response or other service should not be assumed valid merely because it was parsed, authenticated, encrypted or produced by another internal component. A function called by a trusted module may still receive wrong data because of a bug. Establish which guarantees are required at each boundary and whether a caller can actually rely on them. A function that is public or reachable from an unknown caller cannot simply claim that its input is trusted.

| Condition | Example | Appropriate default |
|---|---|---|
| External input contract | Quantity is exactly `int`, 0–1000 | Explicit check and documented exception |
| Authorization | Trusted identity is permitted to act | Unconditional authorization control, distinct from input validation |
| Required output integrity | Reconciled count is correct before publication | Explicit failure, block publication |
| Internal diagnostic expectation | Locally computed subtotal is non-negative | Optional side-effect-free assertion, if required correctness is independently enforced |
| Required action | Close a resource or record a rejection | Ordinary control flow, `with`, `finally` as appropriate |
| Automated test expectation | Invalid quantity raises `ValueError` | A test framework check that stays active in the chosen modes |

A *trusted internal assertion* is meaningful only when its state was already established and is not being accepted as externally valid because the assertion ran. If a violated property would make a result unsafe, explicitly enforce the property before any external effect. You may keep an additional diagnostic assertion, but never depend on it for the required check. A postcondition can be both useful for development and mandatory at a publication boundary; these are separate responsibilities.

Think in terms of the following flow:

```text
External data --> unconditional boundary checks --> validated primitive values
                                                    |
                                               computation
                                                    |
                                      optional diagnostic invariant
                                                    |
                                  unconditional required output checks
                                                    |
                                              authorized result
```

The operation may also fail at any stage. File 07 established that expected invalid records can be accounted for under a recovery policy, while unexpected implementation failures should not be silently converted into normal rejected inputs. A violated internal expectation is usually evidence of a defect. It is not automatically a recoverable user error.

## 5. The assertion statement from first principles

### 5.1 Syntax and evaluation

The two forms are `assert condition` and `assert condition, message`. The condition is truth-tested, not restricted to the type `bool`. Under normal CPython compilation, if it is truthy execution continues; if falsey, an `AssertionError` is raised. The optional message is evaluated only on the failing path (if assertions are enabled). Conceptually, with the normal built-ins, the second form acts like a conditional raise nested inside an `if __debug__` check. The language's assertion statement is not an ordinary function call. Do not redefine `AssertionError` or try to assign `__debug__` to change it.

A false assertion may produce a traceback that includes file, line number, expression and message. The message should identify a violated expectation, not contain private record contents. If evaluating the condition or message raises another exception, that exception propagates; it does not magically become `AssertionError`. For example, an assertion condition containing division by zero can raise `ZeroDivisionError` before a truth test takes place. A false condition with no message has no custom message. An explicit `raise AssertionError('...')` is a normal raise statement and is not removed by `-O`; however, the type is generally inappropriate for expected bad external data.

### 5.2 Demonstration A — evaluation and lazy message

Save as `assert_semantics.py`.

```python
# Demonstration A: diagnostic behavior only

def explanation():
    print('message evaluated')
    return 'internal expectation failed'


print('debug:', __debug__)
assert 5 > 0, explanation()
print('positive passed')
try:
    assert 0, explanation()
except AssertionError as exc:
    print(type(exc).__name__ + ':', str(exc))
else:
    print('false condition did not raise')
print('finished')
```

Run `python -E assert_semantics.py`. Expected:

```text
debug: True
positive passed
message evaluated
AssertionError: internal expectation failed
finished
```

Run `python -E -O assert_semantics.py` (or `-OO`); expected:

```text
debug: False
positive passed
false condition did not raise
finished
```

Trace the calls: the message function is never called for the positive assertion. In the normal false case it is called, and the handler runs. In the optimized case neither condition nor message is evaluated; the `else` clause runs because the `try` suite completes normally. The print inside the message is deliberately a side effect to observe evaluation, not a recommended logging pattern. It would disappear when optimization removes the assertion. Catching here is strictly for a controlled demonstration, not the application recovery policy.

### 5.3 Common truth-testing and syntax mistakes

`assert amount` tests truthiness, not whether the quantity meets its contract. It rejects valid zero and accepts negative integers and many nonempty strings. `assert amount >= 0` alone neither checks exact type nor upper bound, even in normal mode. `assert (condition, 'message')` is a different expression: a nonempty tuple is truthy. CPython can emit a `SyntaxWarning` for that pattern. The correct second form is `assert condition, 'message'` (or parentheses around only the condition). Do not rely on the presence, wording or display frequency of compiler warnings as a correctness control. `assert (condition)` is fine, but the comma inside the parentheses changes the meaning. A boolean expression can itself call functions or overload operations; for diagnostic assertions, prefer pure, inexpensive expressions over known internal primitive values.

A false assertion does not return `False`; it raises. Catching `Exception` around all processing and continuing would also catch `AssertionError`, because it inherits from `Exception`, not from `ValueError`. Avoid such a broad recovery boundary. Use narrow handlers for the actual expected contract failure and let defects propagate to an appropriate outer error boundary.

## 6. Optimization and what happens internally

### 6.1 Compilation versus execution

When CPython runs a source script it parses source into a representation and compiles executable code before executing it. Compilation still parses assertion syntax under optimization: an invalid assertion is not made syntactically valid by `-O`. At optimization level 0, ordinary assertion code is generated. Under optimization levels 1 and 2, the compiler omits assertion code; this is not merely a branch that returns true. The expressions may not run at all. Required instructions must live outside assertion statements and `if __debug__:` blocks. An imported module can also be compiled or loaded from a cache appropriate to the selected optimization level.

| CPython mode | `sys.flags.optimize` | `__debug__` | Assertion statement | Docstrings |
|---|---:|---|---|---|
| Ordinary, with environment isolated | 0 | True | Present | Retained normally |
| `-O` | 1 | False | Omitted | Retained normally |
| `-OO` | 2 | False | Omitted | Removed by compiler where applicable |

`PYTHONOPTIMIZE` can set the mode at interpreter startup unless ignored; the mode is not a permission setting and has no guaranteed general speed benefit. CPython's `compile()` also supports explicit optimization levels, so even a process with normal settings can compile selected code with a different level. The precise bytecode instructions and cache layout are implementation/version details, not application contracts. Other Python implementations may expose different startup flags. The lesson's observable behavior is targeted at CPython 3.13. Do not switch to optimized mode as a way to hide a failing invariant. Diagnose the underlying defect.

### 6.2 Demonstration B — compiler observation, not opcode memorization

Save as `compile_modes.py`.

```python
# Demonstration B: compile only hard-coded teaching source
import dis

source = 'assert quantity >= 0, "negative amount"\nresult = quantity * 12\n'
for level in (0, 1, 2):
    code = compile(source, '<local teaching source>', 'exec', optimize=level)
    ops = [instruction.opname for instruction in dis.get_instructions(code)]
    print(level, 'assert opcode:', 'LOAD_ASSERTION_ERROR' in ops)
```

Run `python -E compile_modes.py`. Expected specifically on CPython 3.13.5 (the opcode observation is version-dependent):

```text
0 assert opcode: True
1 assert opcode: False
2 assert opcode: False
```

Run with `-O` or `-OO`; the explicitly chosen compile levels produce the same observations in this environment. This small experiment separates startup flags from an explicit compilation choice. It never executes the compiled source and never accepts external code. An opcode name is not the proof of portable semantics; use behavior-based tests below. `dis` is a diagnostic tool whose representation can change between releases.

## 7. Why external validation must be explicit

### 7.1 Demonstration C — the roadmap's amount comparison

Save as `amount_compare.py`. The first function is intentionally wrong. To isolate the effect of optimization, assume the supplied amount is already an integer; the full type and upper-bound check follows in the guided lab.

```python
# Demonstration C: unsafe versus safe range guard

def unsafe_amount(amount):
    assert amount >= 0, 'negative amount'
    return amount


def checked_amount(amount):
    if amount < 0:
        raise ValueError('negative amount')
    return amount


for function in (unsafe_amount, checked_amount):
    for amount in (0, 10, -1):
        try:
            result = function(amount)
        except (AssertionError, ValueError) as exc:
            print(function.__name__, amount, type(exc).__name__)
        else:
            print(function.__name__, amount, 'accepted:', result)
```

Normal: `python -E amount_compare.py`.

```text
unsafe_amount 0 accepted: 0
unsafe_amount 10 accepted: 10
unsafe_amount -1 AssertionError
checked_amount 0 accepted: 0
checked_amount 10 accepted: 10
checked_amount -1 ValueError
```

Optimized: `python -E -O amount_compare.py` (also `-OO`).

```text
unsafe_amount 0 accepted: 0
unsafe_amount 10 accepted: 10
unsafe_amount -1 accepted: -1
checked_amount 0 accepted: 0
checked_amount 10 accepted: 10
checked_amount -1 ValueError
```

The `checked_amount` rejection remains enforced because its branch is normal control flow. The loop's catches are diagnostic only. In a real boundary handler catch the documented `ValueError` from the narrow operation, not the internal `AssertionError`. Neither function is a complete money validator: floating point NaN can defeat an isolated `< 0` test; Boolean values can act numerically; domain limits, currency, scale, identity and authorization are separate concerns. The full exact-integer contract avoids those numeric ambiguities for this lesson. Do not treat the simplified nonnegative guard as sufficient financial-system design.

### 7.2 Choosing the correct exception and recovery policy

An explicit `TypeError` is useful when an exact required type is wrong; `ValueError` is useful when the type is accepted but the value lies outside the contract. A domain-specific `RecordError(ValueError)` can represent a known record rejection at the structured boundary (as in Files 06–07). Do not arbitrarily change established exception contracts when replacing an assertion. An explicitly raised `RuntimeError` can represent an unexpected required internal consistency failure; callers should abort the affected operation rather than present partial output as complete. Custom exception hierarchies are optional and must serve a meaningful distinction.

| Situation | Expected action | Why |
|---|---|---|
| Quantity wrong type | Raise `TypeError` at a direct public quantity boundary | Caller supplied unsupported representation |
| Quantity negative or above 1000 | Raise `ValueError` | Accepted type, invalid domain |
| Structured record malformed | Reject under documented record policy | Known input failure, not arbitrary programming error |
| Internal calculation invariant fails | Diagnose and propagate; explicit mandatory output guard if needed | A defect must not become routine user rejection |
| Permission denied | Explicit authorization decision and fail closed | Valid input does not imply permission |
| File cannot be read | Propagate or apply authorized source-failure policy | Not necessarily a recoverable record error |

Validation should occur before irreversible actions and before the expensive operation it protects. The point of an early check is not to duplicate every comparison everywhere; it is to establish the contract where ownership changes. A value that was checked earlier may have changed since then, especially if it is mutable. The lab uses immutable primitive integers and local lists with no concurrent mutation. Do not assume that checking a quantity once reserves inventory or authorizes spending.

## 8. Assertions, required side effects and internal postconditions

### 8.1 Demonstration D — disappearing side effects

Save as `side_effects.py`. This is a controlled anti-pattern demonstration with a local list; no external operation occurs.

```python
# Demonstration D: required work must not be inside assert

def record_event(events):
    events.append('processed')
    return True


unsafe_events = []
assert record_event(unsafe_events)  # deliberately wrong
print('unsafe:', unsafe_events)

safe_events = []
record_event(safe_events)
assert safe_events == ['processed']  # diagnostic only
print('safe:', safe_events)
```

Normal output:

```text
unsafe: ['processed']
safe: ['processed']
```

Optimized output:

```text
unsafe: []
safe: ['processed']
```

Use `python -E side_effects.py` and `python -E -O side_effects.py`. The unsafe implementation loses work; the safe implementation performs the append outside the assertion. In real systems this could be audit recording, updating a state flag, invoking a required validation function, closing a file or writing a rejection count. Do not place required operations inside either the condition or message. Do not put `assert file.close()` in a cleanup block: in ordinary execution `close()` generally returns `None`, which is falsey, and in optimized execution the closure may be skipped altogether. Use a `with` statement for the ordinary file lifetime, or explicit `finally` if you own the cleanup and need a manual protocol.

### 8.2 Demonstration E — optional postcondition after explicit processing

Save as `postcondition.py`.

```python
# Demonstration E: diagnostic invariant over already validated values

def total_units(quantity):
    if type(quantity) is not int:
        raise TypeError('quantity must be an integer')
    if not 0 <= quantity <= 1000:
        raise ValueError('quantity out of range')
    # Internal calculation: twelve units of price per quantity.
    total = quantity * 12
    assert total >= quantity, 'internal total invariant'
    return total


print(total_units(0))
print(total_units(3))
print(total_units(1000))
```

Expected both modes (including `-OO`):

```text
0
36
12000
```

The assertion checks a locally computed relationship using validated nonnegative integers. No required side effect is hidden in it. For the implementation as shown, arithmetic guarantees the relationship. This assertion is not a complete proof of correct multiplication: e.g. an incorrect multiplier of 13 would also satisfy it. If the total is about to control money movement or a durable business state change, explicitly check the required output contract and enforce authorization/transaction policy. The demonstration is deliberately a pure calculation with no such effects. Tests must independently check exact results, not just the same weak inequality.

### 8.3 Demonstration F — explicit invariant failure and cleanup

Save as `cleanup_check.py`. A synthetic failure demonstrates ordinary `with` unwinding without changing real user files.

```python
# Demonstration F: required output integrity and real file closure
from pathlib import Path
from tempfile import TemporaryDirectory


def verify_counts(observed, accepted, rejected):
    if observed != accepted + rejected:
        raise RuntimeError('internal count mismatch')


with TemporaryDirectory() as directory:
    path = Path(directory) / 'local.txt'
    path.write_text('synthetic record\n', encoding='utf-8')
    try:
        with path.open(encoding='utf-8') as handle:
            handle.read(80)
            verify_counts(2, 1, 0)  # deliberately inconsistent internal state
    except RuntimeError as exc:
        print(type(exc).__name__ + ':', str(exc))
    print('closed:', handle.closed)
```

Both modes: `RuntimeError: internal count mismatch` and `closed: True` on separate lines. The example deliberately supplies a known mismatch; it is not a failed test. The exception occurs after successful acquisition; `with` attempts closure and the outer handler observes the error. Temporary files are removed when the temporary directory exits. If acquisition itself fails, `handle` may not be assigned; this demonstration is only intended for a successful acquisition in a normal scratch environment. Do not write a generic exception handler that assumes a variable was bound. File 05 covers this detail. The result is not a claim about hardware durability or abrupt process termination.

## 9. Security boundaries and incorrect uses

An assertion is not authentication, authorization, validation, rate limiting, resource budgeting, data sanitization or an enforced postcondition. Even if assertions are enabled, treating expected hostile or accidental invalid data as a developer defect can cause unnecessary availability failures. If a service propagates an unhandled `AssertionError` to an outer boundary, its response policy decides whether an individual request fails or a larger operation terminates. It is not correct to claim every failed assertion crashes an entire server; that depends on the environment and handlers.

Consider an illustrative local decision about a role. The dangerous design is `assert allowed` before a protected operation. The correct design checks a decision from a trusted authorization mechanism using `if not allowed: raise PermissionError('operation denied')`, where `allowed` must already be a trusted Boolean from that mechanism. A user-supplied flag or role string is not proof of permission. The guided exercises use synthetic identities and no real access control system. Input validation and permission enforcement both must remain active in every supported configuration.

A safe boundary error should carry a controlled reason or fixed message. Avoid including raw tokens, personal identifiers, prompts, credentials or record contents in assertion messages and public errors. Internal traceback chains can contain source paths and values even if the outer message is controlled. Redaction and restricted diagnostic access remain important. Do not suppress exceptions to hide a defect or use `from None` as a confidentiality guarantee.

Required input caps also cannot be assertions. The amount of CPU, memory or I/O consumed by an assertion expression can be nontrivial, even when it is pure. Bound incoming text before parsing and bound records before expensive computation. The guided lab operates on already-materialized primitive values, not arbitrary untrusted Python objects. A separate upstream transport/parser limit is required for genuinely large untrusted payloads. Avoid invoking unknown object methods as part of validation. These examples do not accept arbitrary executable Python or deserialize untrusted code.

## 10. Guided engineering lab — mode-independent order quotation

### 10.1 Objective, contract and problem decomposition

Difficulty: beginner-to-intermediate integration. Goal: build a reusable calculation boundary that accepts a known input representation and guarantees identical required behavior in normal and optimized mode. Use Python 3.13, the standard library, and the scratch directory from §3. No database, financial transaction or real authorization service. The lesson uses price in integer minor units to avoid floating-point rounding; the price of 12 units is a local teaching convention, not a market price.

The quotation function accepts an exact `int` quantity 0–1000 inclusive. The text adapter accepts exact `str` of at most 32 characters, with Python's ordinary base-10 `int` grammar (including permitted signs, surrounding whitespace, underscores between digits and Unicode decimal digits). It rejects wrong type with `TypeError`; overlength, malformed text or out-of-range value with `ValueError`. This preserves File 01's text parser and File 07's structured exact-integer distinction. No implicit conversion of bool, float or numeric string occurs in the direct quantity function. The text adapter is the explicit parsing boundary. The calculation returns `quantity * 12` as an integer, 0–12000. Before returning it, independently enforce the required output relationship; an impossible calculation result raises `RuntimeError`. The optional internal assertion is purely diagnostic and does not replace that guard.

| Call | Required result |
|---|---|
| `quote(0)` | `0` |
| `quote(1000)` | `12000` |
| `quote(True)` | `TypeError` |
| `quote('3')` | `TypeError` |
| `quote(-1)` or `quote(1001)` | `ValueError` |
| `quote_text('  +3 ')` | `36` |
| `quote_text('abc')` | `ValueError` chained from conversion failure |
| `quote_text('0' * 33)` | `ValueError` before conversion |
| An injected wrong result from `_subtotal` | `RuntimeError` rather than normal quotation |

Decompose the work: (1) validate the direct representation; (2) parse text with a narrowly scoped conversion handler; (3) calculate only after validation; (4) enforce the required output before returning; (5) handle expected errors only at the demonstration caller; (6) verify behavior with both modes and injected defects. The underscore prefix on `_subtotal` is a naming convention indicating internal implementation, not an access-control restriction. It permits a controlled test of an internal defect. Do not expose this as an arbitrary user-provided function.

### 10.2 Reference implementation (guided)

Save as `quotation.py`.

```python
# Guided implementation
UNIT_PRICE = 12
MAX_QUANTITY = 1000
MAX_TEXT_LENGTH = 32


def validate_quantity(quantity):
    if type(quantity) is not int:
        raise TypeError('quantity must be an integer')
    if not 0 <= quantity <= MAX_QUANTITY:
        raise ValueError('quantity out of range')
    return quantity


def parse_quantity(raw):
    if type(raw) is not str:
        raise TypeError('quantity text must be a string')
    if len(raw) > MAX_TEXT_LENGTH:
        raise ValueError('quantity text too long')
    try:
        quantity = int(raw)
    except ValueError as exc:
        raise ValueError('invalid quantity text') from exc
    return validate_quantity(quantity)


def _subtotal(quantity):
    # Caller has established the exact-int bounded contract.
    return quantity * UNIT_PRICE


def quote(quantity):
    quantity = validate_quantity(quantity)
    total = _subtotal(quantity)
    # Required output integrity: active under optimization.
    if type(total) is not int or total != quantity * UNIT_PRICE:
        raise RuntimeError('internal quotation mismatch')
    # Optional diagnostic: no required side effect.
    assert 0 <= total <= MAX_QUANTITY * UNIT_PRICE, 'subtotal invariant'
    return total


def quote_text(raw):
    return quote(parse_quantity(raw))
```

Line-by-line engineering rationale: the exact type check prevents accidental bool acceptance and avoids calling arbitrary numeric comparison methods on external values. The range check establishes the contract before multiplication. The length cap prevents very long text from reaching conversion (it does not prevent an upstream sender from allocating a giant string). The `try` protects only conversion, so the format error and the range error remain distinct. The original exception is retained for restricted diagnostics; the caller should not expose its raw traceback. The duplicate direct validation in `quote_text` is intentional: `quote` is a public boundary and should be correct when called directly. The parser and calculator have separate responsibilities. `or` short-circuits so the equality check runs only for an exact integer. For this small computation the explicit independent recomputation is cheap; it can detect a wrong `_subtotal` result but not shared configuration corruption (both use the same constants). A real financial system needs separately controlled pricing and transactional checks. The optional assertion is redundant by design; it demonstrates that no guarantee is lost when it is omitted.

### 10.3 Run the caller

Save as `run_quotation.py` in the same scratch directory.

```python
# Guided caller: only known validation failures are recoverable here
from quotation import quote, quote_text

for function, raw in ((quote, 3), (quote, True), (quote, -1),
                      (quote_text, ' +3 '), (quote_text, 'bad')):
    try:
        total = function(raw)
    except (TypeError, ValueError) as exc:
        print('rejected:', type(exc).__name__, str(exc))
    else:
        print('quoted:', total)
```

Expected in all modes:

```text
quoted: 36
rejected: TypeError quantity must be an integer
rejected: ValueError quantity out of range
quoted: 36
rejected: ValueError invalid quantity text
```

Run `python -E run_quotation.py`, `python -E -O run_quotation.py` and optionally `python -E -OO run_quotation.py`. The caller's narrow protected scope covers the documented public calls, and it does not catch `RuntimeError` or `AssertionError`. In a larger system where arbitrary implementation `TypeError` or `ValueError` could arise inside the call, distinguish known contract exceptions with a domain-specific type and catch only that type. This demonstration is limited to a simple local operation. It reports fixed messages; it does not print raw invalid inputs or chain diagnostics. For accounting across batches, use the policy from File 07 rather than ignoring failures.

### 10.4 Trace example

For `quote_text(' +3 ')`, the exact string check succeeds, length is 4, `int` returns 3, range succeeds, `quote` validates again, `_subtotal(3)` yields 36, the mandatory type and equality condition is false (there is no mismatch), the optional postcondition succeeds in ordinary mode and is omitted in optimized mode, and the result is 36. For `quote(True)`, execution stops at the type guard; multiplication never runs. For `quote_text('bad')`, conversion raises, the adapter raises a new safe message with the original cause, and no calculation occurs. For an injected subtotal result of 37 on input 3, the unconditional output check raises before return in all modes. No quotation should be published after that exception.

## 11. Automated verification — test the contract, not the implementation mode

A bare Python `assert` inside a test script is also removable under optimization. A test suite can appear to pass because the checks vanished. The standard library's `unittest.TestCase.assertEqual`, `assertRaises`, `assertTrue` and related methods are ordinary method calls, not language assertion statements. They remain active in CPython optimized mode. This lesson uses a small preview of `unittest`: define a class inheriting `TestCase`, name methods `test_...`, run the test runner, and use the provided check methods. Full test design, mocks and fixtures are taught later; here we use `patch` narrowly to inject a wrong internal result and observe whether the boundary is still enforced. A patch temporarily replaces a named object and restores it when the context exits. Do not patch the validator to make a failing test pass.

Save as `test_quotation.py`.

```python
# Guided test suite
import unittest
from unittest.mock import patch
import quotation as q


class QuotationTests(unittest.TestCase):
    def test_zero(self):
        self.assertEqual(q.quote(0), 0)

    def test_upper_boundary(self):
        self.assertEqual(q.quote(1000), 12000)

    def test_interior(self):
        self.assertEqual(q.quote(7), 84)

    def test_negative(self):
        with self.assertRaisesRegex(ValueError, '^quantity out of range$'):
            q.quote(-1)

    def test_above_maximum(self):
        with self.assertRaises(ValueError):
            q.quote(1001)

    def test_bool(self):
        for value in (True, False):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    q.quote(value)

    def test_other_wrong_types(self):
        class IntChild(int):
            pass
        for value in ('3', 3.0, None, [], IntChild(3)):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    q.quote(value)

    def test_text_valid(self):
        for text, expected in (('0', 0), (' +3 ', 36), ('1_000', 12000),
                               ('٣', 36), ('0' * 32, 0)):
            with self.subTest(text=text):
                self.assertEqual(q.quote_text(text), expected)

    def test_text_malformed(self):
        for text in ('', ' ', '1.0', '1__0', 'PRIVATE_TEST_MARKER'):
            with self.subTest(text=text):
                with self.assertRaisesRegex(ValueError, '^invalid quantity text$') as caught:
                    q.quote_text(text)
                self.assertIsInstance(caught.exception.__cause__, ValueError)

    def test_text_out_of_range(self):
        for text in ('-1', '1001'):
            with self.subTest(text=text):
                with self.assertRaisesRegex(ValueError, '^quantity out of range$'):
                    q.quote_text(text)

    def test_text_too_long(self):
        with self.assertRaisesRegex(ValueError, '^quantity text too long$'):
            q.quote_text('0' * 33)

    def test_text_wrong_type(self):
        for value in (3, True, b'3', None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    q.quote_text(value)

    def test_invalid_input_does_not_calculate(self):
        with patch('quotation._subtotal') as calculate:
            with self.assertRaises(ValueError):
                q.quote(-1)
            calculate.assert_not_called()

    def test_wrong_internal_value(self):
        with patch('quotation._subtotal', return_value=37):
            with self.assertRaisesRegex(RuntimeError, '^internal quotation mismatch$'):
                q.quote(3)

    def test_wrong_internal_type(self):
        with patch('quotation._subtotal', return_value=36.0):
            with self.assertRaises(RuntimeError):
                q.quote(3)

    def test_unexpected_failure_propagates(self):
        with patch('quotation._subtotal', side_effect=AssertionError('defect')):
            with self.assertRaisesRegex(AssertionError, '^defect$'):
                q.quote(3)

    def test_required_exception_even_under_optimization(self):
        with self.assertRaises(ValueError):
            q.quote(-2)

    def test_contract_sweep(self):
        for quantity in range(1001):
            with self.subTest(quantity=quantity):
                self.assertEqual(q.quote(quantity), 12 * quantity)


if __name__ == '__main__':
    unittest.main()
```

Run the suite in fresh processes:

```sh
python -E -m unittest -v test_quotation
python -E -O -m unittest -v test_quotation
python -E -OO -m unittest -v test_quotation
```

Expected: 18 test methods run, `OK`, exit status 0 in each mode. The 1001-value sweep is a nested collection of cases within one method, not 1001 separate methods. Elapsed time varies. `assertRaisesRegex` checks type and message, and `assertRaises` checks the type; `subTest` helps isolate individual inputs. The exact-value test uses the documented price 12 rather than importing the implementation's constant as its oracle. A test that copies the wrong implementation calculation may pass even when both are incorrect. The type failure test checks an exact type contract including int subclasses. The fault tests use synthetic replacements only; the boundary code itself is not replaced. They do not demonstrate an external outage. Do not claim independent test quality solely from high counts.

### 11.1 Mutation experiment — prove the suite notices disappearing validation

Work on a scratch copy of `quotation.py`, keep an unmodified copy outside the import directory, and run the unchanged test suite. Replace only the range guard in `validate_quantity` with `assert 0 <= quantity <= MAX_QUANTITY, 'quantity out of range'`. This is deliberately defective. Under normal mode, expected `ValueError` tests now see an unexpected `AssertionError`; under optimized mode, the range check disappears and invalid input may reach calculation or return a result. Because the output guard enforces equality rather than the entire range independently, negative values can return negative totals with assertions disabled. The unchanged suite must fail in both modes. Observe a test error versus an assertion failure; either makes the suite non-passing.

For an additional subtle mutation, replace only the required output guard with `assert type(total) is int and total == quantity * UNIT_PRICE, 'internal quotation mismatch'`. The ordinary mode raises the wrong exception for the injected defect; optimized mode allows it through. Run both modes and observe the injected result and type tests. Restore the original file, rerun all modes and record that tests pass again. Do not weaken the test expectations or delete the mutation-sensitive tests. Do not leave the defective version in your working implementation.

### 11.2 Debugging and test integrity

If the optimized run unexpectedly passes the unsafe mutation, verify that you are importing the scratch file you changed; `python -E -c "import quotation; print(quotation.__file__)"` shows the actual imported path. Verify mode with `sys.flags.optimize`. If a test uses a bare `assert`, replace the test mechanism with an explicit framework check before interpreting a green result. If a type error appears instead of a value error, trace the exact input type and the order of the checks. If the wrong result is returned, check whether the explicit integrity guard was accidentally moved into `if __debug__:` or deleted. If an error message changes, check the documented outward contract rather than accepting any exception. Capture an observed traceback locally but do not expose sensitive paths or source data publicly. For meaningful evidence, preserve command, test count, exit status, mutation diff, original and restored results.

## 12. Engineering trade-offs, limitations and applications

### 12.1 Choosing a mechanism

Use unconditional checks when a condition controls required behavior. Use optional assertions for inexpensive development diagnostics over state already established by ordinary control flow. Use framework assertions for tests, according to how the framework actually implements them. Avoid duplicating expensive computation simply to create an assertion. If the predicate is expensive and must hold before publication, design an explicit integrity check or a separately verified algorithm; do not make it optional to save cost. Avoid using the `-O` flag as a supposed performance fix without profiling. It is not a guarantee of general acceleration. Do not replace validation with type annotations, comments, a successful test run or a static warning. These mechanisms may complement one another but do not enforce the same runtime guarantees.

For the guided lab, direct integer checks and multiplication operate over bounded integers; under that contract they have constant upper-bounded work and auxiliary storage. The text adapter checks length first and converts at most 32 characters, so conversion effort is bounded by that cap. The proof is not a benchmark. Python integers are arbitrary precision; unbounded multiplication and parsing are not generally constant-time. The test sweep is linear in the number of enumerated quantities; the suite has bounded synthetic data and no expensive external dependencies. The optional postcondition uses only simple bounded integer comparisons. The output recomputation trades small repeated work for clearer integrity; in more expensive algorithms design an independent cheaper oracle where possible. No actual performance measurements or universal safety guarantees are claimed.

### 12.2 Industry scenarios

| Discipline | Mandatory boundary check | Optional diagnostic example | Failure consequence |
|---|---|---|---|
| Software/backend engineering | Exact amount and supported operation; authorized caller | Local computed total agrees with algorithm expectation | Invalid request or incorrect result; never silently approve |
| Data engineering | Required columns, field types, ranges, rejection accounting | Count relation during a local loop | Silent data loss or incomplete published dataset |
| DevOps/platform | Configuration types, bounds and supported mode before startup | Internal normalized config state | Service fails to start safely instead of running invalid settings |
| ML engineering | Input shape, dtype, finite values and domain contract | Intermediate tensor shape expected from known computation | Incorrect features, model output or training instability |
| MLOps | Artifact/version and feature compatibility before deployment | Local pipeline bookkeeping relation | Incompatible release or wrong inference behavior |
| Generative AI/agents | Structured tool arguments, permission and cost limits | Internal state transition is one of expected states | Unsafe action or uncontrolled spend; model output is untrusted |
| AI infrastructure | Enforced request/resource budgets and routing compatibility | Local scheduler bookkeeping invariant | Resource exhaustion, inconsistent accounting |

These are engineering applications, not complete implementations. In ML, an assertion such as `assert len(features) == expected` is inadequate if inference must reject a wrong length in production. An explicit check should establish the feature contract; a diagnostic assertion can detect unexpected state after transformation. A shape check alone does not establish semantic correctness, finite values, feature order or training-serving compatibility. In an agent system, valid tool arguments do not prove the user authorized the tool action. Authorization and budgets must be separately enforced. The same rule applies to configuration received from an internal deployment system. Do not rely on an assertion to preserve a financial invariant, count audit or file closure that is required in every mode.

## 13. Independent coding exercises — solve without AI first

Use Python 3.13, local scratch files and standard library checks. None of these are the module project; they are independent lesson-level practice. For every exercise, save source, test file, a contract table, both mode commands, actual outcomes, and one paragraph explaining a rejected design. No full solution is provided. Use the staged hints only after attempting the problem. For each test, predict before running; if an exercise fails, reduce to the smallest reproducer and rerun after a minimal fix. Use only synthetic data. No network, real authorization decisions, sensitive information or production paths.

### Exercise A — repair an unsafe nonnegative amount boundary (beginner)

Purpose: replace a removable check with unconditional validation while preserving the public contract. Create a function `validate_amount(value)` accepting only exact `int` in 0–5000 inclusive; returns the same integer. Wrong type raises `TypeError('amount must be an integer')`; invalid range raises `ValueError('amount out of range')`. The starter design is the unsafe idea `assert 0 <= value <= 5000`; do not retain it as the required guard. A valid zero must return zero. An external string is not parsed at this boundary. No side effects.

| Input | Expected |
|---|---|
| 0, 42, 5000 | Same exact integers |
| -1, 5001 | ValueError |
| True, False, '42', 42.0, None | TypeError |

Decompose: establish type, then range, then return. Hint 1: ask which operations might fail before you know the type. Hint 2: bool is an int subclass. Hint 3: use a framework `assertRaises` check under `-O`. Tests must include both endpoints, invalid types and range, and one int subclass. Mutation task: briefly replace only the range enforcement with an assertion in a scratch copy; unchanged tests must detect the defect in both modes; restore and rerun. Complexity bounded by the input contract; no external resource. Acceptance: all documented cases and both modes pass, mutation detected, no required bare assertion. Explain why normal mode alone is not enough and why `isinstance` is not the chosen contract.

### Exercise B — accountable record processing (intermediate)

Purpose: distinguish required reconciliation from optional diagnostics and preserve File 07's recovery thinking. Implement `summarize_quantities(records)` for an exact list of at most 20 elements, each expected to be an exact integer between 0 and 1000. Wrong container type raises `TypeError`; overlength raises `ValueError` before iterating. Treat invalid elements as recoverable only for this exercise's explicit quarantine policy. Return a new dictionary with exact keys `observed`, `accepted`, `rejected`, `total`, and `rejections`. Rejections is a list of dictionaries with one-based `position` and `reason` (either `TYPE` or `RANGE`); no raw input included. Total is the sum of accepted quantities (not price). A complete result requires observed = accepted + rejected, `len(rejections) == rejected`, and nonnegative counts; enforce these through explicit checks. Unexpected implementation errors propagate. No mutation of input list or external side effects. The empty list is valid.

Example `[2, True, 0, -1, 3]` yields observed 5, accepted 3, rejected 2, total 5, rejection entries `(2, TYPE)` and `(4, RANGE)` represented as dictionaries. `[0]` yields accepted 1, total 0; `[]` yields all zero and empty rejections. `None` is a fatal container error. Hint 1: decide validity before updating accepted counters. Hint 2: build a new rejection list and check position accounting. Hint 3: a pure internal diagnostic assertion may be useful, but required reconciliation must be explicit. Test maximum list size, 21 elements, all invalid, mixed input, bool, string, and unchanged original data. Inject a count mismatch in a temporary variant to demonstrate no complete report is returned under either mode. Bounds imply O(n) iteration and O(n) maximum rejection storage, with n capped at 20. Acceptance: identical required outcomes in both modes, safe reason codes, no skipped accounting, no full report on fatal failure. Defend why a rejected zero would be data corruption.

### Exercise C — required cleanup cannot be asserted (intermediate)

Purpose: integrate resource ownership and explicit validation. Create `read_amount(path)` for a trusted scratch path. Use `with` to read at most 33 characters in UTF-8 text mode, reject lengths above 32 with `ValueError('amount text too long')`, parse text using ordinary `int`, and apply Exercise A's amount validator. The function owns the handle; on success, malformed input, range failure or decoding error after successful acquisition, closure must be attempted. Missing file and decoding errors propagate, no fake default amount. A malformed integer raises `ValueError('invalid amount text')` with preserved cause. Do not hide close, read, validation, or logging operations inside assert or a debug-only block. Assume scratch file fixtures, not arbitrary user-controlled paths. Do not return the handle.

Use `TemporaryDirectory` or an isolated scratch directory with synthetic files. Fixtures: `'0'` returns 0; `'5000'` returns 5000; `'bad'` gives malformed error; `'-1'` gives range error; `'0' * 33` gives length error; missing file raises `FileNotFoundError`; invalid UTF-8 byte fixture gives `UnicodeDecodeError`. Check actual `handle.closed` after successful acquisition in normal and exceptional runs by using a small controlled observer of the real opener (e.g. temporarily patch the module's opener to record the actual handle and return it unchanged). Do not replace `close` with a mock that pretends to close. If no handle was acquired, record that distinction. Hint 1: keep the `with` scope around read and validation. Hint 2: a read of at most 33 characters detects a longer decoded sequence, but is not a general transport-byte cap; decoding may prefetch. Hint 3: keep the `int` handler narrow. Evidence: actual closure checks and both-mode test runs, no real user files touched. Acceptance: correct errors and results, successful-acquisition closure evidence, bounded decoded read, no unsafe paths or system changes, explanation of cleanup failure and abrupt termination limitations.

### Exercise D — independent design review and holdout tests (advanced for this lesson)

Purpose: verify a new contract without copying the guided solution. Design `plan_action(permission, units, limit)` for a local simulated operation only. `permission` is a trusted Boolean decision supplied by the test harness, not a user claim. Require exact bool, otherwise `TypeError`; if false, `PermissionError('operation denied')` before processing quantities. Require exact `int` units and limit; units 0–1000, limit 0–1000; reject out of range with `ValueError`; reject units above limit with `ValueError('budget exceeded')`. On success return a new dictionary `{'status': 'planned', 'units': units, 'remaining': limit - units}`; no real action. Mandatory nonnegative remaining and accounting `remaining + units == limit` must be enforced before success; optional internal diagnostics must be pure. Choose and document fixed messages for other failures. Order: permission type, denial, quantity/limit types, ranges, budget, calculation, required integrity check. The design is not an authorization system.

Examples: `(True, 2, 5)` returns planned units 2 remaining 3; `(True, 0, 0)` returns remaining 0; `(False, -1, 5)` denies before validating quantities; `('yes', 1, 2)` raises type error; `(True, True, 2)` raises type error; `(True, 3, 2)` rejects budget. Design tests before implementation; hold out two additional combinations from your initial suite and use them after implementation. Test 0/1000 boundaries, wrong types, false decision and wrong internal calculation. Hint 1: denial is not ordinary invalid input; keep error classes distinct. Hint 2: no action is performed by the lab, but required checks would precede an actual effect. Hint 3: inspect the mutation diff for a single changed control; do not simulate success by changing tests. Test both modes, then inject one defect placing permission enforcement inside `assert` in a scratch copy. The unchanged suite must reject it; restore. Acceptance: deterministic documented precedence, correct output and accounting, no reliance on debug mode for security or test checks. Submit a short review identifying at least three limitations of the simulation before any real deployment.

## 14. Knowledge assessment and independent defence

Answer without looking at the code first; then verify uncertain answers using scratch scripts. Do not use a generated answer key to substitute for understanding.

1. What is a precondition, a postcondition and an invariant? Provide one original example of each.
2. Why does a validated integer not necessarily authorize a transaction?
3. Explain the two forms of `assert` and when the message expression is evaluated.
4. What happens if evaluating an assertion condition raises `ZeroDivisionError`?
5. Why does `assert (False, 'bad')` not check the intended condition?
6. Why is `assert amount` not a useful nonnegative quantity check?
7. What are the normal, `-O` and `-OO` mode pairs for `__debug__` and `sys.flags.optimize`?
8. What additional behavior does `-OO` have regarding docstrings?
9. Explain why an optimized assertion may not evaluate its condition at all.
10. Can a malformed assertion syntax become valid when optimization is enabled? Explain.
11. Why does `raise AssertionError('bad')` remain active under optimization, and why is that still usually the wrong boundary exception?
12. Distinguish `TypeError`, `ValueError`, `PermissionError` and unexpected internal `RuntimeError` in this lesson.
13. Why must the exact-integer contract reject `True`?
14. Why is `if __debug__:` not a safe place for required validation?
15. Describe two examples of required side effects that must remain outside assertions.
16. Explain what happens to an actual file handle during an ordinary exception inside a successfully entered `with` context.
17. Why does a pure optional assertion not prove a calculation is correct?
18. Why must a complete batch reconciliation be enforced explicitly before publication?
19. Why is catching all `Exception` and treating it as a rejected record risky?
20. What is the difference between a language `assert` and `unittest.TestCase.assertEqual`?
21. Why can an optimized test run using bare assertions appear to pass incorrectly?
22. Explain how a mutation experiment and restoration strengthen confidence in tests.
23. Which input bounds are enforced by the guided lab, and which upstream resource limits remain outside its scope?
24. Why should raw input and tracebacks not be returned indiscriminately at an external error boundary?
25. Give one ML or AI agent example in which assertions alone would be unsafe, and identify the explicit contract and control that must replace them.

Practical defence: without AI, draw a small control-flow trace for both modes of Demonstration C; implement Exercise A from a blank file; show the unchanged test suite detecting an assertion-based guard mutation in optimized mode; explain what the output and exit status prove and do not prove. Then explain how to distinguish a genuinely recoverable record error from an internal defect. If you cannot explain every critical distinction, repeat the corresponding section and rerun a minimal example before proceeding.

## 15. AI-assisted coding verification

Use AI after writing your contract and initial tests independently. A coding assistant may propose `assert` because the syntax is compact or because the code passes existing development tests. Review every guard against the contract and ask whether its removal changes required behavior. Inspect the diff rather than trusting the agent's summary. Check for `assert`, `if __debug__`, bare test assertions, broadened catches, deleted boundary cases, fake mocks, weakened error-type checks and changed test configuration. Verify that required work and resource closure remain unconditional. Run the same test suite in fresh normal and optimized processes; check test counts and exit status, not just a green icon. Independently choose a holdout invalid case and temporarily inject a defect. Restore source and rerun. Do not provide confidential data, source credentials or actual authorization tokens to AI tools. Ask the tool to explain trade-offs only after you can defend your own code without it. A generated patch or agent claim is not evidence until you verify it.

## 16. Completion evidence and mastery gate

Record an evidence table in your working repository (outside the curriculum tree): interpreter executable/version, OS, mode flags, scratch file names and revisions, input/fixture descriptions, expected versus actual outputs, commands, exit statuses, test counts, failure evidence for each mutation, restoration evidence, assumptions and limitations. For a failing test retain the relevant local diagnostic line, not private raw data. Separate actual learner results from expected outputs in this lesson. Never claim a test ran if it was only proposed. The suggested threshold is instructional guidance, not a formal stage-wide grade.

| Critical capability | Required evidence |
|---|---|
| Explain assertion semantics | Correct normal/optimized trace for A–C, including lazy message evaluation |
| Replace unsafe external validation | Exercise A independently implemented, all contract cases pass in both modes |
| Keep side effects unconditional | Demonstration D explained; Exercise C real-handle closure evidence |
| Preserve explicit integrity | Exercise B reconciliation and Exercise D permission/budget behavior in both modes |
| Test meaningful failure | At least two deliberate defects detected, restored code rerun; test checks remain active under `-O` |
| Independent defence | Explain why trusted internal state is not the same as a trust boundary; defend all critical safety decisions without AI |
| Recall and reasoning | Aim for at least 20 of 25 correct explanations; all safety-critical concepts correct regardless of score |

A learner is ready for the project only after all critical practical checks are satisfied, not just a numerical recall score. If validation disappears, the suite is ineffective under optimization, cleanup is conditional, or an authorization decision can be skipped, the gate is not passed. Remediate the specific defect, rerun normal and optimized verification, and document the correction. Learner mastery is currently unassessed. The following project has its own acceptance criteria and will integrate earlier topics.

## 17. Summary and next scheduled file

`assert` is a debugging statement for internal expectations; it may be omitted during optimized compilation. Explicit validation, authorization, mandatory integrity checks, required side effects and cleanup must remain ordinary control flow. Appropriate exceptions communicate expected invalid inputs separately from defects. Test the behavior of the contract in both normal and optimized execution with checks that remain active. A pure internal assertion can be valuable, but it is not a security guarantee or a replacement for correctness tests.

Next scheduled file (09/88, 09/14): [Validated Input and Resource Cleanup Lab](../Projects/01-validated-input-and-resource-cleanup-lab.md). This is the module project specification, not another theoretical lesson. It will build on all eight topic lessons. Do not proceed until you have completed the lesson's practical mastery checks. The link is intentionally forward-looking until the project file is generated.
