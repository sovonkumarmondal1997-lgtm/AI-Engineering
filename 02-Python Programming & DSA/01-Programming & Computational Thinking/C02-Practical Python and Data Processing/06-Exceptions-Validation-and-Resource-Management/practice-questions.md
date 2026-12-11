# Module 06 — Practice Questions: Exceptions, Validation, and Resource Management

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** `06-Exceptions-Validation-and-Resource-Management/`  
**File:** `practice-questions.md` · Module root · 13/88 category · 13/14 module  
**Baseline:** CPython 3.13; standard library; local CPU; synthetic data only.

## 1. How to use this question bank

This is a progressive retrieval, reasoning and independent coding assessment, not an additional theory lesson or a solved version of the project. Begin with the [module README](README.md), complete its six entry diagnostics, and study the lessons in dependency order. Use this bank after each lesson, again before the [integrated lab](Projects/01-validated-input-and-resource-cleanup-lab.md), and during the [completion gate](completion-gate.md). Read the [project README](Projects/README.md) before integrated work.

There are **76 core questions**: 32 foundational retrieval questions, 16 intermediate code-reading and execution-tracing questions, 16 advanced-within-scope independent coding or modification exercises, and 12 integrated engineering problems. The levels refer to this module, not professional seniority. All eight lessons have four retrieval questions, two trace questions and two practical exercises. The last group combines competencies across lessons. IDs are stable evidence references, not new grades or replacement project scenarios.

**Attempt protocol:** First explain each answer aloud in your own words without AI or answer cues. For code, predict output, exception type, handler order and resource state before running. For each implementation or modification, produce an executable demonstration, at least one positive and one meaningful negative test, and an independent explanation of the result. Test neighboring boundaries as applicable. Use the hints in §7 only after documenting an attempt; then return to the relevant lesson. No full answer key, completed independent solution or completed project implementation is included. Ask for targeted review after attempting, not for an entire solution beforehand.

**Safety:** Work in a learner-owned scratch directory outside the curriculum tree. Use freshly created temporary directories and files; never run malformed or deliberately defective code against live services, customer data, arbitrary paths or existing important files. Preserve original tests; make mutations on scratch copies and restore them. Use only trusted local injection functions; do not change system permissions, exhaust disk space, deliberately kill processes or contact external systems. Simulate permission, timeout and cleanup failures. Label simulated results separately from actual filesystem observations. Keep raw exception paths and sensitive payloads out of shared evidence. The deliberately malformed syntax example belongs in its own script. Stop if an exercise threatens existing data or resources.

For executable tasks record the actual interpreter and mode. The following commands assume `python` names the intended CPython 3.13 installation; use `python3` or `py -3.13` if necessary and record the substitution. `question.py` and `test_question.py` are learner-created scratch files, not pre-existing curriculum assets. Use `-E` to ignore Python-specific environment variables (such as `PYTHONOPTIMIZE`); this does not isolate the process from every environment influence.

```text
python -E --version
python -E -c "import sys; print(sys.flags.optimize, __debug__)"
python -E -O -c "import sys; print(sys.flags.optimize, __debug__)"
python -E question.py
python -E -O question.py
python -E -m unittest -v test_question
python -E -O -m unittest -v test_question
```

For the assertion exercises additionally compare `python -E -OO question.py`. Project `-OO` support remains optional unless claimed; do not relax any lesson-specific mode requirements. Capture stdout, relevant exception category and exit status separately. A deliberately failing script is a valid observation only when it fails for the expected reason; a nonzero status alone is not proof of correct validation. Avoid comparing unstable absolute paths or entire traceback text.

## 2. Learning map and assessment routing

| Lesson in learning order | Question IDs (retrieval / trace / implementation) | Completion gate focus |
|---|---|---|
| L01 — [Exceptions, validation and useful errors](SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md) | Q01–Q04 / Q33–Q34 / Q49–Q50 | G03, G04 |
| L02 — [Syntax, runtime and logic errors and tracebacks](SC01-Error-Taxonomy-and-Exception-Handling/02-syntax-runtime-and-logic-errors-and-tracebacks.md) | Q05–Q08 / Q35–Q36 / Q51–Q52 | G02 |
| L03 — [Try, except, else, finally and raise](SC01-Error-Taxonomy-and-Exception-Handling/03-try-except-else-finally-and-raise.md) | Q09–Q12 / Q37–Q38 / Q53–Q54 | G04, G06 |
| L04 — [Exception hierarchy, specific catches and cleanup](SC01-Error-Taxonomy-and-Exception-Handling/04-exception-hierarchy-specific-catches-and-cleanup.md) | Q13–Q16 / Q39–Q40 / Q55–Q56 | G04, G05, G06 |
| L06 — [Exception chaining, notes and custom hierarchies](SC01-Error-Taxonomy-and-Exception-Handling/06-exception-chaining-notes-and-custom-hierarchies.md) | Q17–Q20 / Q41–Q42 / Q57–Q58 | G04, G09 |
| L05 — [With statement, resource lifetime and file-handle cleanup](SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md) | Q21–Q24 / Q43–Q44 / Q59–Q60 | G05, G06, G09 |
| L07 — [Validation at boundaries and fail-fast vs recovery](SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) | Q25–Q28 / Q45–Q46 / Q61–Q62 | G03, G05, G07, G09 |
| L08 — [Assertions are not untrusted-input validation](SC03-Boundary-Validation-and-Recovery-Policy/08-assertions-are-not-untrusted-input-validation.md) | Q29–Q32 / Q47–Q48 / Q63–Q64 | G03, G08, G09 |
| Integrated project and defence | Q65–Q76 | G01–G12, D01–D08, E01–E08 |

The completion gate and project specification remain authoritative for all required underlying work. This bank adds retrieval and controlled variations; it does not replace lesson exercises, project M1–M7, T01–T28, A1–A9, or the module's independent defence. Do not require CSV, JSON, CLI architecture, custom context-manager implementation, databases, live networking or advanced class design. The project uses a bounded, deliberately simple delimiter-separated format, not CSV.

## 3. Beginner — foundational retrieval and terminology

### L01 — Input validation and useful exceptions

**Q01.** What is an exception? Describe the difference between a normal return, a raised exception, and a matching handler. Explain what happens to statements after the failing operation.

**Q02.** Under the lesson's exact-type contract, when should `parse_quantity(raw)` raise `TypeError` and when should it raise `ValueError`? Contrast a valid quantity of zero, an empty string and an invalid integer value. Why is returning `0` on failure ambiguous?

**Q03.** Separate representation, conversion and domain constraints. Explain why `int('1001')` can succeed while the quantity is invalid. Distinguish exact `int` from `isinstance(value, int)` for Boolean values. Which input check must precede conversion when the maximum raw length is 32 characters?

**Q04.** Design a user-safe error message for an invalid quantity without echoing the input. Why should a pure parser not print, read files, retry or choose whether an entire batch should abort? Give a backend or ML-feature ingestion example.

### L02 — Error taxonomy and tracebacks

**Q05.** What differs between a syntax error and a logic bug? Can a logic bug raise an exception? Give one example of each plus a runtime exception from your own code, not merely a definition.

**Q06.** Explain the purpose of traceback frames, filename, line number, function name and final exception line. Why might the indicated line be where a failure was detected rather than where its cause originated?

**Q07.** A mean-calculation function returns a plausible number, but one invalid row was silently treated as zero. Explain the symptom, root cause and an independent oracle. Why is checking only that the program did not crash inadequate?

**Q08.** Describe a reproducible debugging sequence from minimal failing input to regression verification. Which parts of an internal traceback might expose confidential data? What information can a controlled outward response contain instead?

### L03 — Exception control flow

**Q09.** When does `else` run in `try/except`? Contrast falling through the protected suite with `return`, `break`, `continue` and an exception. Can the preceding handlers catch an exception raised in `else`?

**Q10.** Explain the difference between handling a known error, re-raising the active exception with bare `raise`, and raising a new exception. What must be true for a bare `raise` to have an active exception to re-raise?

**Q11.** What is a narrow `try` block? Why should a calculation that can raise an unrelated `ValueError` not be included in a handler intended only for text conversion?

**Q12.** Describe `finally` on an ordinary success, return and exceptional exit. Why can a `return` in `finally` or a new cleanup exception alter an earlier outcome? Explain why a power loss or abrupt process termination is not covered by an ordinary control-flow guarantee.

### L04 — Hierarchy and cleanup ownership

**Q13.** Draw the relevant relationships among `BaseException`, `Exception`, `OSError`, `FileNotFoundError`, `PermissionError`, `ValueError`, `TypeError`, `KeyboardInterrupt` and `SystemExit`. Which relationships affect handler matching?

**Q14.** Explain why placing `except OSError` before `except FileNotFoundError` changes the result of a missing-file failure. When is a tuple of specific exception types appropriate?

**Q15.** Distinguish a recoverable known failure from a programming defect and a cancellation/interruption. Why should ordinary row recovery not catch every `Exception` or `BaseException` and continue? Give a suitable responsibility for a top-level application boundary without implementing a CLI.

**Q16.** Define resource owner, borrower, successful acquisition and partial acquisition. If the first handle opened but the second open failed, which handle exists, and which component must release it?

### L06 — Chaining, custom hierarchies and notes

**Q17.** Describe implicit `__context__`, explicit `__cause__` and `__suppress_context__`. What is the intended diagnostic purpose of `raise DomainError(...) from exc`?

**Q18.** How does `raise DomainError(...) from None` affect displayed traceback context? Does it erase the original exception object or make the outward result automatically safe?

**Q19.** Why might a small library expose `RecordError(ValueError)` and narrower subclasses? Compare handling a stable domain type with matching arbitrary exception message substrings. Explain when adding more custom types is unnecessary.

**Q20.** What does `add_note` contribute to an exception, and what Python version introduced it? Explain safe record-position notes, why notes must be strings, and why adding one at every layer may duplicate diagnostics. Contrast re-raising an enriched exception with creating another exception.

### L05 — Resource lifetime and context-managed files

**Q21.** Define resource acquisition, lifetime, release and ownership. How is closing a file different from deleting a reference to its Python object? Why not depend on garbage collection timing?

**Q22.** How do manual close, `try/finally` and `with` differ? Describe the managed-context entry and exit protocol at the level of use, including what happens when entry fails. Do not implement a custom context manager.

**Q23.** How do you prove a resource closes after failure? Explain why inspecting a retained real handle after its context exits but before test-owned fallback cleanup is stronger than merely printing `closed` or observing no exception.

**Q24.** Distinguish read mode, exclusive creation and destructive write mode; why specify UTF-8 for the text fixture? Explain the difference between closing/flushing a file and guaranteeing durable storage. How does a failed close affect a proposed success result?

### L07 — Boundaries and recovery policy

**Q25.** Define an application boundary and a trust boundary. Distinguish type/shape, format, range and cross-field semantic validation from authentication and authorization. Give one example for each validation category.

**Q26.** When should a batch fail rather than skip? Compare invalid configuration, unreadable source, lost record framing, a known invalid individual row and an unexpected programming failure. Which decisions belong to the caller rather than the parser?

**Q27.** Define strict versus quarantine processing, rejection budget and reconciliation. Is a complete report containing rejected rows the same as an aborted batch? Explain why silently skipping a row can change a mean even if the sum is unchanged.

**Q28.** What are bounded retry, transient failure and idempotency? Explain why a maximum attempt count alone does not guarantee an elapsed-time deadline. Why should a local conversion `ValueError` not be retried? No live network exercise is required.

### L08 — Assertions and explicit validation

**Q29.** Why not use `assert` to reject a bad API request? Describe normal, `-O` and `-OO` execution, `__debug__`, and the difference between assertion code omission and an explicitly raised `AssertionError`.

**Q30.** Define precondition, postcondition and invariant. Give a safe internal assertion and a mandatory input or authorization check. Why must required integrity checks remain active even for supposedly trusted data?

**Q31.** Explain assertion condition and message evaluation, truthiness, the tuple pitfall in `assert (False, 'bad')`, and the behavior if evaluating a condition itself raises another exception.

**Q32.** Why must required side effects, counting and cleanup be outside `assert` and `if __debug__:`? Distinguish a Python assertion statement from `unittest.TestCase.assertEqual` or `assertRaises`. How could a superficially green test run hide an optimized-mode defect?

## 4. Intermediate — predict, trace and verify

Run each Python block as a separate scratch script, except for the text-only malformed syntax case which must be copied into its own file. All snippets are deliberately small and self-contained; some intentionally exhibit incorrect or unsafe design for analysis. Do not reuse those defective patterns as implementations. Record the prediction first; compare actual output and explain any discrepancy. Use normal and optimized mode for the assertion snippet, and for other snippets verify that required behaviors do not depend on optimization. Code lines are stimuli, not answers.

### L01 — Conversion is not validation

```python
for raw in ("0", "1001", " +2 ", "1_0", "１２", "", True):
    try:
        value = int(raw)
    except (TypeError, ValueError) as exc:
        print(type(exc).__name__)
    else:
        print(value, type(value).__name__, type(raw).__name__)
```

**Q33.** Predict every line. Which values does ordinary `int()` accept that the lesson's exact-string parser or 0–1000 domain contract would reject? Name the relevant check without altering the code yet.

**Q34.** Trace the handler for each input. Now replace the last input with `None` in a scratch copy. Predict and verify the difference; explain why catching `TypeError` and `ValueError` together here is acceptable for a conversion demonstration but insufficient as a complete API contract.

### L02 — Three failure categories

```text
if True
    print("never reached")
```

```python
def divide(total, count):
    return total / count


def report():
    return divide(12, 0)


report()
```

```python
values = [2, 4, 6]
print(sum(values) / (len(values) + 1))
```

**Q35.** Predict the category and exit status (success or nonzero, not necessarily a portable exact number) of the malformed syntax script and the division script. For the latter, identify the outer call, intermediate call, innermost expression and exception type in the actual traceback. Do not publish absolute local paths. Which input or calling contract must be investigated before selecting a fix?

**Q36.** Predict the third script's numeric output and compare it with the contract of the arithmetic mean of all three values. Compute an independent expected result by hand. Modify only the responsible expression, and design a regression case for a different nonempty list plus a defined empty-input policy.

### L03 — Clause order and unexpected failures

```python
def route(raw, fail_after=False):
    try:
        number = int(raw)
        print("converted")
    except ValueError:
        print("invalid")
    else:
        print("success branch")
        if fail_after:
            raise ValueError("post-conversion failure")
        print(number)
    finally:
        print("cleanup")


for raw, fail_after in (("5", False), ("bad", False), ("5", True)):
    try:
        route(raw, fail_after)
    except ValueError:
        print("outer handler")
```

**Q37.** Write the complete event trace for all three calls, including the outer handler if it executes. Explain which protected suite is associated with each handler and why an exception in the success branch follows a different route from a conversion failure.

**Q38.** Modify a scratch copy so the `else` branch returns the converted value instead of printing it when no post-conversion failure occurs; make the caller print that return value only for the first call. Predict the position of cleanup relative to that print. Then replace cleanup with a deliberate `RuntimeError` for a single call, and explain what happens to the earlier exception or return. Keep the defective variants separate.

### L04 — Handler ordering and control exceptions

```python
for failure in (FileNotFoundError("fixture"), PermissionError("fixture"),
                RuntimeError("fixture")):
    try:
        try:
            raise failure
        except OSError:
            print("OS")
        except FileNotFoundError:
            print("missing")
    except RuntimeError as exc:
        print("outer", exc is failure)
```

**Q39.** Predict the handler selected for each synthetic exception and the identity comparison. Explain why the later missing-file handler cannot handle this example. Reorder handlers, add a specific permission handler, and test the new routing.

**Q40.** In a separate synthetic variation raise `KeyboardInterrupt` inside a `try` with `except Exception` and `finally` printing a cleanup marker. Catch the injected interruption only at the outer verification boundary. Predict the route and compare with `SystemExit`. This is not a request to interrupt or terminate a real process.

### L06 — Cause, context, and diagnostic notes

```python
class RecordError(ValueError):
    pass


for suppress in (False, True):
    try:
        try:
            int("not-a-number")
        except ValueError as original:
            translated = RecordError("QTY_FORMAT")
            translated.add_note("record 4")
            if suppress:
                raise translated from None
            raise translated from original
    except RecordError as exc:
        print(type(exc).__name__, str(exc))
        print(type(exc.__cause__).__name__, type(exc.__context__).__name__)
        print(exc.__suppress_context__, exc.__notes__)
```

**Q41.** Predict all six lines. Explain which metadata is set and which object retains the conversion failure. Why can both branches suppress the default display of implicit context while only one supplies an explicit cause?

**Q42.** Use a separate scratch variation with `raise translated` (no `from`), then re-raise the same caught `RecordError` with a second safe note from an enclosing handler. Verify the type, identity, note order and cause/context relationship. Explain which data is appropriate in an outward response and which is for restricted diagnostics.

### L05 — Actual managed file lifetime

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / "fixture.txt"
    with path.open("x", encoding="utf-8") as writer:
        writer.write("7\n")
    for fail in (False, True):
        try:
            with path.open("r", encoding="utf-8") as handle:
                print(handle.read(2).strip(), handle.closed)
                if fail:
                    raise RuntimeError("injected")
        except RuntimeError:
            print("caught outside")
        print("closed", handle.closed)
```

**Q43.** Predict every line, state when ownership is acquired and when release occurs, and explain why the reference is still accessible outside the `with` even though the resource is closed. Is the simulated failure an actual I/O fault?

**Q44.** Modify the scratch script to acquire the valid handle first and a second handle to a guaranteed missing file within the same fresh directory next, using nested `with` statements. Verify the first handle's state after the second open fails. Explain why the failed acquisition has no new handle to inspect. Do not create or access a path outside the temporary directory.

### L07 — Structured records and accountability

This toy example uses actual integer quantities, not the project's text-row grammar. Its policy is incomplete on purpose; it is a code-review stimulus, not a full solution.

```python
rows = [0, 4, True, -1, 1000, "2"]
accepted = []
rejected = 0
for value in rows:
    if type(value) is not int or not 0 <= value <= 1000:
        rejected += 1
        continue
    accepted.append(value)
print(accepted, rejected, sum(accepted))
print(len(rows) == len(accepted) + rejected)
```

**Q45.** Predict the accepted list, rejected count, total and reconciliation result. Compute the result independently by listing each row's classification. Explain the difference between this boundary and an external text parser that deliberately converts strings.

**Q46.** Change `type(value) is not int` to `not isinstance(value, int)` in a scratch mutation. Predict the changed total, count and reconciliation result. Why can reconciliation still hold despite a broken type contract? Identify at least two missing features needed before this could represent a bounded recovery policy (for example, configuration and failure accountability); do not turn it into the full project.

### L08 — Execution modes and required side effects

```python
import sys


def record(events):
    events.append("recorded")
    return True


print(sys.flags.optimize, __debug__)
for amount in (-1, 0):
    try:
        assert amount >= 0, "negative"
        print("assert accepted", amount)
    except AssertionError:
        print("assert rejected")
    try:
        if amount < 0:
            raise ValueError("negative")
        print("explicit accepted", amount)
    except ValueError:
        print("explicit rejected")

events = []
assert record(events)
print(events)
```

**Q47.** Predict the complete output in normal, `-O` and `-OO` mode. Identify every line that changes, and explain why the explicit branch preserves the required contract. Distinguish range checking in this toy code from full exact-type validation.

**Q48.** Write a scratch variation replacing the last assertion with an unconditional call to `record(events)`, then add an explicit `raise AssertionError('synthetic')` caught by an appropriate handler. Predict and verify the event list and exception behavior in all modes. Explain why the explicit exception remains active but is not the preferred public invalid-input category.

## 5. Advanced within scope — independent coding and modification

These are additional tasks beyond the original lessons, not complete project solutions. You may reuse the concepts but independently write or modify your scratch code. For each task document input/output contract, a positive example, exact failure expectation, tests, expected and actual observations, and independent explanation. Where a defect is deliberately inserted, run the original meaningful test before and after restoration. Use `unittest` methods or explicit checks in verification that must remain active under optimization. Do not rely on raw `assert` for the test evidence in `-O` mode. Questions mentioning a project-specific code are governed by the project, while the smaller stand-alone contracts below have their own stated API.

### L01 — Pure validation functions

**Q49.** Independently write `parse_limit(raw)` for an exact string of no more than 32 characters, using ordinary `int(raw)` base-10 grammar and the inclusive range 0–1000. Raise `TypeError` for wrong representation and `ValueError` for length/format/range. Return an exact integer; no I/O, fallback or retry. Test text `'0'`, `'1000'`, `'-1'`, `'1001'`, empty text, invalid digits, 32 vs 33 characters, plus wrong-type Boolean, integer, float and `None` inputs; include signs, underscores and Unicode decimal digits. Define stable messages before coding and ensure they do not contain a synthetic confidential marker. Defend the ordering of checks.

**Q50.** Modify an independent pure function `cost(quantity)` that accepts only exact integers in 0–1000 and returns `12 * quantity`. Deliberately replace the upper-bound test with an off-by-one variant rejecting 1000. Prove your independent test detects it; restore it and verify both bounds and unexpected types. Explain the separation of parsing and domain logic, including why accepting zero does not imply success for invalid input.

### L02 — Minimal debugging and regression tests

**Q51.** Create three scratch scripts: missing-colon syntax defect; valid function-call chain raising a runtime exception; plausible wrong sum caused by subtracting one. Reproduce each; for runtime identify relevant frames, for logic compute expected results independently. Correct the smallest responsible change, define behavior for empty input for your sum function, and write regression cases. Retain before/after evidence. Do not conflate the separate syntax failure with runtime exception handling.

**Q52.** Design a pure `mean_nonempty(values)` for a nonempty list of exact integers, rejecting empty input with `ValueError` and inappropriate element types with `TypeError`. First establish a test with `[3, 9, 12]` and at least one single-element and one invalid input. Introduce a denominator-plus-one defect. Explain the failure with an independent calculation and repair it without changing the test expectation. Use exactly representable examples or an appropriate comparison for floating results.

### L03 — Narrow handlers and cleanup events

**Q53.** Modify a scratch conversion workflow so the parser is protected narrowly; a success action runs in `else`, and a `finally` action appends an observable cleanup event. Define which conversion errors are handled and inject an unrelated `ValueError` in the success action. Verify valid conversion, invalid text and unexpected failure have distinct results and that cleanup runs before control returns to the caller. No shared mutable default arguments.

**Q54.** Write a small helper receiving a trusted test callback. If the callback raises an unexpected `RuntimeError`, record a fixed local diagnostic category, re-raise using bare `raise`, and run an unconditional cleanup marker in `finally`. Verify that the exact injected object reaches the caller, and that the success route returns the intended result. In a scratch copy add `return` to `finally` and detect the suppressed failure with a negative test; restore. No external callbacks or raw traceback in outward messages.

### L04 — Hierarchy and partial acquisition

**Q55.** Build a small local read adapter for a fresh temporary directory. Distinguish `FileNotFoundError` from a simulated `PermissionError` and other `OSError` using specific-before-general ordering, with fixed messages or domain categories. Use a real missing file and synthetic trusted failure injection for permission and generic I/O errors. Test that a separately injected `RuntimeError` propagates unchanged and that an interrupt is not converted into success. Do not modify permissions or require administrator access.

**Q56.** Independently modify a two-handle read operation to ensure the first real handle closes if the second acquisition fails. Test success (both closed), real second-file absence (first closed), and a synthetic failure during processing (both closed). Retain references before failure and observe state before fallback cleanup. Add a borrowing helper that receives an open file, reads at most four characters and does not close it; verify that the owning context eventually closes it. Distinguish the ownership contracts.

### L06 — Domain exceptions and safe diagnostic metadata

**Q57.** Design `RecordError(ValueError)` with two simple subtypes, `RecordFormatError` and `RecordRangeError`, for a standalone text-quantity parser. Use the L01 text/range contract, narrow conversion catch and explicit cause for format failure. Attach a single `record N` note at the enclosing row boundary where N is a trusted positive integer, not untrusted raw data. Test matching both child and parent, cause type/identity where injected, direct range failure without fabricated explicit cause, exact note order and outward safe code. A wrong type remains an API `TypeError`.

**Q58.** Modify your translation experiment to compare implicit chaining, explicit chaining and intentional display suppression. Check `__cause__`, `__context__`, `__suppress_context__` and the relevant exception-message lines from `traceback.format_exception` (not arbitrary substring search across source lines). Inject a marker into an original conversion failure, retain restricted diagnostics locally and construct a safe outward response. Test that it does not contain the marker, raw path or traceback. Explain why suppression is not redaction.

### L05 — Context-managed ownership and failure observation

**Q59.** Independently implement a bounded reader for one synthetic UTF-8 text fixture. Return at most four decoded characters and close the owned file in an ordinary managed context. Use a trusted injected processing callback inside the context for failure testing. Verify actual closure after normal success, `RuntimeError` injection and real invalid UTF-8 using a one-byte malformed fixture. A failed open propagates without a fictitious close. Do not open arbitrary user-provided paths; restrict the exercise to the fresh temporary directory. Distinguish four decoded characters from four bytes.

**Q60.** Modify the previous reader to a scratch-only manual-acquisition/`try/finally` equivalent. Compare ownership, success result and exceptional exit using the same retained-handle tests. Simulate cleanup failure with a trusted test double in an isolated variant and prove it does not become a successful return; label the failure as simulated. Restore the `with` implementation and repeat the regression tests. Explain why omitting close is a defect even if garbage collection eventually releases a resource.

### L07 — Recovery and finite work

**Q61.** Design a standalone in-memory processor for a list of at most 10 exact integer quantity candidates (0–1000); unlike project rows, the candidates are structured values. Reject non-list input and invalid exact-string policy or exact-integer budget (0–10) before processing. Strict aborts on first invalid element; quarantine records one-based rejected positions, accepts up to the budget and aborts on the next invalid element. Return a completed result only after traversal; include accepted values, rejected positions and total. Define the exception categories, verify the whole report, exact and exceeded budget, Boolean, empty list and unexpected injected processing failure. Prove no complete report is returned on abort. No file I/O is needed.

**Q62.** Implement a local retry wrapper for a trusted, side-effect-free synthetic callback: at most three attempts, retry only `TimeoutError`, preserve the last exception on exhaustion and immediately propagate other exceptions. No real network, sleep loop or external service. Test immediate success, two injected timeouts followed by success, three timeouts, and a first-attempt `ValueError` with zero retries. Count calls independently and explain idempotency and why a real application would also need deadline/operation-specific policy. This does not add retry to the project parser.

### L08 — Optimization-independent safety

**Q63.** Modify a scratch function that currently uses `assert` for exact integer type, nonnegative range and a required accounting update. Define 0–1000 inclusive as its contract. Replace required checks with appropriate explicit exceptions, put counting on the valid path, and keep any optional internal assertion pure. Test normal, `-O` and `-OO` with valid zero, boundaries, negative, Boolean, float and a synthetic invalid input. Verify that accounting is updated exactly once on acceptance and never on rejection.

**Q64.** Independently create two meaningful `unittest` tests for a parser with an explicit type and range contract. On a scratch copy mutate the range check into an `assert` statement, keeping the type check and outward exception contract unchanged in normal mode if possible (e.g. deliberately translating `AssertionError`); compare normal and optimized results. Also create a mutation that omits a mandatory counting or cleanup action in your earlier exercise. Capture failure category, restore the original code without editing tests, rerun and prove the relevant test was discovered. Explain why an assertion in a test body can itself disappear under optimization.

## 6. Integrated engineering and project defence — Q65–Q76

Use the frozen [lab specification](Projects/01-validated-input-and-resource-cleanup-lab.md) §§5–10 for exact project contracts. These problems are additional fixtures, reasoning tasks and review variations; they do not alter the required project matrix or supply a solved implementation. Use your own project code only after your independent attempt. Project error class/code, note, source limits, framing rules, budgets and exact report schema are as specified there. In every practical task include expected observations, actual results, negative evidence and remediation if needed.

### Q65 — Design the trust and ownership boundaries (G03–G06, G09; D02/D05/D08)

Draw a component diagram showing configuration validation, source opening and reading, framing, pure parser, row policy, accounting, managed exit and outward result. Label the owners and indicate which failures abort before acquisition, which are known row failures, and which must propagate. Explain why `RecordError` cannot be used as a catch-all for all sibling project exception classes. Review the diagram against the exact public contract; identify one security risk if a raw traceback is returned.

### Q66 — New complete-report oracle (G03/G07; D06)

Use the exact project grammar and a quarantine budget of 3. The fixture contains six rows (final newline optional):

```text
X-1|7
X-1|0
Y|abc
BAD_ID|5
Z|1000
Z|1001
```

Before execution derive the complete dictionary including status, observed, accepted and rejected counts, total, accepted list in order, one-based rejected entries and reason counts. Decide whether repeated IDs are valid. Compare every field with your independent implementation, verify all reconciliation conditions, and explain why checking just the total would miss wrong classifications. Repeat with a fresh valid value substituted for 7 and predict the effect.

### Q67 — Strict versus budget boundary (G04/G06/G07; D03/D06)

For Q66's same fixture predict strict mode and quarantine budgets 0, 2 and 3. Identify the first fatal rejection position for each abort, its class/code and cause chain; predict whether a report exists. Observe retained handle state on abort and success, even when earlier rows were valid. Test that a source/configuration failure aborts regardless of budget. Never label partial accumulated state a completed report.

### Q68 — Contract precedence and notes (G03/G04/G09; D02/D04)

Classify these framed rows in the order required by the project contract: `"BAD_ID|abc"`, `"|1001"`, `"X|1|2"`, `"X|"`, `"X|-1"`, `"X|１２"`, and an ID of length 17 with an otherwise valid quantity. For each invalid row choose the first failing code, whether an explicit conversion cause is required, and the safe one-based record note. Distinguish the direct parser's wrong-type `TypeError` from row errors. Verify with your own parser and add one case at exact length 32 vs 33.

### Q69 — Source framing, size and data representation (G05/G07/G09; D05/D06)

Construct synthetic fixtures for empty file, one newline, final valid row without newline, final valid row with newline, and an internal blank row. Compare CRLF, CR and LF forms using the specified universal newline behavior. Explain why removing all blank lines or applying `splitlines()` would change the defined framing. Design cases at exactly 4096/4097 decoded characters and 100/101 framed rows; ensure the length-cap fixture is within the row cap and the row-cap fixture is within the length cap. Predict which validation runs first, and test that row processing has not begun on fatal source failure. Use no uncontrolled data generation.

### Q70 — Source and configuration failures (G04/G05/G06; D03/D05)

Plan and implement tests for invalid configuration, real missing file, actual malformed UTF-8, injected permission denial beneath the opening helper and injected read `OSError` beneath the read helper. Compare failure class/code, preserved cause and actual acquisition/closure state. Why is replacing an entire translation helper with a fabricated `SourceError` weaker evidence? Add an unexpected `RuntimeError` after acquisition and confirm the exact injected object propagates. The controlled outward response must not reveal the path or raw input.

### Q71 — Test resource state, not only outputs (G06/G09; D05)

Review your implementation's handling of a returned report, strict abort, budget abort, unexpected validator error and cleanup failure. Create a retained-handle observation for each path where real acquisition occurs, checking state after operation exit and before test-owned cleanup. Use a simulated cleanup failure for the close-error scenario rather than unsafe disk faults. Explain which test proves actual OS-file ownership, which proves only a synthetic contract, and how a fallback close avoids leaking a deliberately defective test. Do not assume closure was successful when the cleanup mechanism itself raises.

### Q72 — Independent holdout and mutation design (G08/G10/G11; D07/D08)

Before reading a proposed fix, design holdout cases for Boolean coercion, upper boundary, exact budget, unexpected exception and missing closure. Use your own lab's T01–T28 obligations as the minimum; preserve the unchanged original suite. Apply the specification's two mandatory mutations (mandatory range check replaced by assertion-dependent validation; omission of owned cleanup) separately on scratch copies; show meaningful detection under the applicable mode, restore, and rerun both normal and `-O`. Compare test counts, skips and failure reasons. Why is deleting a failing test or mocking away the actual handle unacceptable?

### Q73 — Code review of an intentionally bad design (G04/G07/G08/G09; D03/D07/D08)

The following is a **non-executable pseudocode sketch**, not a valid project implementation. Review it without executing it or applying it to real files.

```text
try:
    open arbitrary user path for writing
    assert validate_configuration()
    read unrestricted input
    for row in input:
        try:
            assert parse_and_count(row)
        except every exception:
            ignore it
    return success with total
finally:
    return success
```

Identify contract, ordering, file safety, resource, control-flow, accounting, optimization and privacy defects. Prioritize critical fixes. Describe a minimal refactor at the component level and propose a negative test for each critical fix. Explain why replacing the last `return` alone does not repair the other issues. Do not provide or execute unsafe arbitrary-path code.

### Q74 — Engineering transfer and trade-offs (G07/G09/G11; D08)

Compare three scenarios: a backend request with an invalid mandatory field, a bounded data-ingestion batch with isolated malformed rows, and an ML preprocessing step receiving an out-of-domain feature. For each choose a validation boundary, expected error contract, fail-fast or recoverable policy, and safe diagnostic/evidence. Explain why successful execution with corrupted features can be worse than a clear failure. Discuss bounded work and preservation of causes. Relate your choices to later Module 07 without designing a CLI or production service. State limitations of an in-memory complete report versus durable publication.

### Q75 — Reproducible review and AI-assisted coding (G09–G12; D08)

Review a hypothetical agent claim: "All tests pass; I simplified the parser and cleanup." Require actual source/test diffs, exact environment, named test discovery, normal/optimized results and retained-handle evidence. Propose an independent fresh fixture and regression test not supplied by the agent. Explain how you would spot weakened assertions, skipped tests, overly broad catches, lost causes and unauthorized dependencies or external I/O. Independently modify and debug a new case without AI, then record assistance (if any), correction and evidence. Do not accept a claimed result in place of an observed result.

### Q76 — Final evidence-based gate decision (G01–G12; E01–E08)

A learner has passed all retrieval questions and most tests, but a mandatory invalid input is accepted under `-O`, and closure after unexpected failure was never observed. Decide the completion status under the frozen gate. Identify affected G and A checks, responsible lessons and project milestones, a targeted remediation plan, required reruns and an independent defence task. Then apply the same reasoning to your actual evidence manifest. Record one original gap, its repair and a fresh variation; if no gap has been observed, explicitly record what was tested and what remains unassessed rather than inventing a failure or a pass.

## 7. Delayed answer cues — consult only after an independent attempt

These are brief reasoning prompts, not a full answer key or solved code. First document your initial answer and prediction. Use a cue to locate a misconception, then close it and answer again in your own words. For implementation questions, use the stated contracts and lesson examples as your oracle; do not use a cue to bypass independent coding. Full solutions and exact trace answers are intentionally withheld from the learner-facing question bank.

<details>
<summary>Open foundational cues after attempting Q01–Q32</summary>

| Questions | Retrieval cue / self-check |
|---|---|
| Q01–Q04 | Separate representation, conversion, meaning and caller policy. Ask whether a zero is data or a sentinel and whether your message exposes the input. |
| Q05–Q08 | Syntax invalidates parsing; a logic bug may execute and return wrong results. A test oracle exposes it. Follow relevant caller frames back to the faulty assumption, not merely the final diagnostic. |
| Q09–Q12 | `else` follows normal fall-through of `try`; exceptions raised in `else` are not caught by preceding handlers. Track the pending return/exception through cleanup and ask whether it has been replaced. |
| Q13–Q16 | Handler selection is ordered and inheritance-sensitive. Do not confuse owning an acquired resource with merely using it. |
| Q17–Q20 | Separate the exception object, its diagnostic links and displayed text. Ask whether a note is controlled, useful and attached only once. |
| Q21–Q24 | Inject a failure inside an entered context and inspect closed state before fallback cleanup. Release is distinct from object lifetime and durable persistence. |
| Q25–Q28 | A batch should fail when configuration, schema, unreadable source or framing prevents safe record-level recovery. Think about ownership of policy, counts, finite attempts and side effects. |
| Q29–Q32 | Optimized execution can omit assertions; explicit validation enforces the external contract. Consider evaluation of both condition and message, and whether your test itself is removed. |

</details>

<details>
<summary>Open reasoning cues after attempting Q33–Q48</summary>

| Questions | Reasoning prompt |
|---|---|
| Q33–Q34 | Compare `int`'s accepted representations with the stricter declared parser input type; distinguish type from value failure. |
| Q35–Q36 | Parsing occurs before executing a malformed script; independently count the values used in the denominator. |
| Q37–Q38 | Mark the protected region on paper. Locate each raise, then trace cleanup and any outer handler in order. |
| Q39–Q40 | Draw the subclass relationships; ask which earlier handler already matches. Observe synthetic control exceptions at the test boundary only. |
| Q41–Q42 | Compare cause identity, context and suppression separately; a traceback display is not the entire object state. |
| Q43–Q44 | Trace successful acquisition separately from attempted acquisition. Observe `closed` before the test cleans up. |
| Q45–Q46 | Account for the Boolean's type and numeric behavior. A reconciled count is necessary, not sufficient for valid data. |
| Q47–Q48 | Ask which code the compiler may omit and which ordinary statements remain. Record the mode before interpreting the result. |

</details>

<details>
<summary>Open implementation and integration cues after attempting Q49–Q76</summary>

| Questions | Review direction |
|---|---|
| Q49–Q52 | Derive the oracle from the contract, choose adjacent boundaries, and reproduce the defect before changing code. |
| Q53–Q56 | Use the smallest protected operation, retain injected identity, and test ownership on partial acquisition. |
| Q57–Q60 | Separate low-level cause, stable public error, real cleanup and synthetic failure. Verify both result and resource state. |
| Q61–Q64 | Budget and retry bounds are explicit policies. Compare exact counts and required behaviors across execution modes; preserve the tests. |
| Q65–Q68 | Read the frozen project's exact grammar, precedence and report keys. Do not infer uniqueness or coerce structured and text boundaries interchangeably. |
| Q69–Q71 | Source limits precede row processing; distinguish empty data from unreadable input and real handle state from simulated errors. |
| Q72–Q76 | A green result is insufficient without meaningful discovery, negative evidence, restored tests and independent defence. No aggregate score overrides a critical failure. |

</details>

## 8. Evidence, delayed retrieval and remediation

Use the completion gate's E01–E08 bundles, especially E02 (lesson portfolio), E04 (verification), E06 (mutations) and E07 (independent reasoning). Reuse authentic evidence where one observation supports multiple checks; do not count the same run as multiple distinct tests. For each Q ID record the following outside the frozen curriculum tree. The blank record is an assessment aid, not a prefilled answer sheet.

| Field | Learner record |
|---|---|
| Question ID, lesson, linked gate, date | |
| First independent answer / prediction | |
| Synthetic fixture and intended contract | |
| Interpreter, version, OS, mode and source/test revision | |
| Command / test name / expected result | |
| Observed result, exception category, relevant frames and exit status | |
| Positive, negative and boundary checks; counts and skips | |
| Actual or simulated resource/failure evidence; observed state | |
| Misconception or defect, cue consulted, correction and rerun | |
| AI assistance, independent defence and limitations | |
| Status and next action | |

**Retrieval schedule:** On the day of the lesson, answer its four foundational questions and predict its two trace questions. Complete its two independent exercises after the relevant guided lesson. After one day, repeat at least one retrieval question and one changed-input/code modification exercise for each lesson studied; after one week, repeat with another fresh variation. Record original mistakes, corrected reasoning and actual results. The integrated questions follow the independent lab attempt, with Q65 usable during planning and Q76 during review. No time-based or percentage-based pass is introduced. Delayed practice supports retention; it is not a substitute for mandatory evidence or a new fixed waiting period before progression.

| Gap detected | Targeted revision | Reassessment |
|---|---|---|
| Wrong type, conversion or range | L01, L07, L08 | Fresh boundary variation, explicit checks, normal/optimized regression |
| Wrong traceback or logic diagnosis | L02 | Minimal reproducer and independent oracle; explain cause and fix |
| Swallowed failure or wrong clause | L03, L04 | Narrow protected region, predict new trace, inject failure and verify route |
| Lost cause, duplicate note or unsafe output | L06 | Verify object metadata and safe outward contract on a fresh marker |
| Leaked or incorrectly owned handle | L04, L05 | Retain actual handle; verify both paths before fallback cleanup |
| Wrong report, budget or retry policy | L07, project M3–M4 | Independent whole-report oracle and exact limit/next rejection |
| Optimization-dependent validation or ineffective tests | L08, project M6 | Detect mutations with original tests, restore, rerun all required modes |
| Inability to explain or modify independently | Responsible lesson, project M7 | Fresh no-AI teach-back and modification, actual negative and regression evidence |

Use `not started`, `in progress`, `blocked`, or `passed with observed evidence` consistently with the completion gate. Treat all core questions as required practice once supplied, with fresh variations and targeted reassessment for incorrect answers; optional extensions or extra fixtures do not replace mandatory tests. Record an independent attempt before requesting review. If any critical condition remains failed, unavailable or unassessed, mark it blocked and return to the responsible lesson. Keep every existing lesson threshold and all nine project acceptance gates intact; do not calculate an aggregate question-bank score to hide a failed mandatory condition. Independent human review is useful when available; self-review is not independent human approval.

## 9. Next step

After completing the bank, submit the evidence through the [module completion gate](completion-gate.md). The module exit decision depends on all mandatory lesson, project and module checks and actual independent reasoning, implementation and verification. The next scheduled curriculum authoring file is `roadmap-Exceptions-Validation-and-Resource-Management.md` (14/88 category, 14/14 module), which will consolidate the study sequence. It is not yet linked as an existing file. The module-wide documentation review remains a separate process; no learner result is asserted here.
