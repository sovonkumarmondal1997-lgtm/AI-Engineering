# 02 — Syntax, Runtime, and Logic Errors and Tracebacks

> **Lesson:** 06.02 · SC01 — Error Taxonomy and Exception Handling  
> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 06-Exceptions-Validation-and-Resource-Management  
> **Teaching baseline:** Python 3.13; built-ins and standard library only.  
> **Estimated study time:** 2–3 hours, including exercises; extend according to mastery.

## 1. Purpose and learning outcomes

File 01 taught how a function returns a valid result or raises a meaningful exception. This lesson teaches how to investigate failures rather than merely catch them. A production-quality engineer needs to know whether the program cannot be interpreted, cannot complete an operation, or completes but produces a wrong answer. Each requires a different kind of evidence and a different repair.

Imagine a data-processing program that calculates the total quantity ordered. A missing colon prevents execution. Dividing by zero interrupts execution. Omitting an order may silently undercount the total. The third failure might never produce an error message, so it can be particularly difficult to detect without an independent correctness check.

After this lesson you should be able to:

- Classify syntax errors, runtime failures and logic defects, and explain how the categories relate to Python exceptions.
- Predict whether a script begins executing, where its execution stops and which side effects have already happened.
- Read a normal synchronous traceback, identify the exception type, message, file, line, caller and failing operation.
- Recognize a displayed chained exception and distinguish the outer error from its diagnostic context.
- Distinguish the location where a symptom appears from the reason the program violated its contract.
- Reproduce a failure using a minimal synthetic input, trace the relevant state, repair the smallest responsible cause, and verify the change with positive and negative regression tests.
- Explain why a successfully completed process is not proof of correct program behavior.

### 1.1 Curriculum placement and boundaries

This is the diagnostic foundation for File 03 (`try`, `except`, `else`, `finally`, and `raise`), File 04 (specific catches and hierarchy), and File 06 (chaining and custom exceptions). It builds on File 01's input contracts and error messages. File 05 owns file-handle cleanup; Files 07–08 own recovery decisions and assertion safety. Module 09 owns systematic debugging tools, test frameworks and broader testing methods; Module 20 owns advanced test architecture; Module 18 owns production observability; Module 27 owns CPython implementation internals. Here, use small synchronous functions, manual traces and explicit tests, not a debugger or logging framework as a prerequisite.

## 2. Prerequisites and diagnostic

| Prior lesson or skill | Entry check | Remediation |
|---|---|---|
| Computer Fundamentals / terminal | Save and run a `.py` script; distinguish terminal output from its prompt | Revisit script execution and working directory |
| C01 / computational thinking | State a precondition, postcondition and an edge case | Review requirements and dry runs |
| C01 / core Python | Explain `str`, `int`, `list`, division, `len`, `sum`, indexing | Revisit core types and operators |
| C01 / control flow | Trace a branch and a finite loop | Review conditions and loop traces |
| C01 / functions | Explain parameters, local names, caller, return values | Review function calls and scope |
| 06.01 | Predict `int("abc")`, `int("4")`; distinguish `ValueError` and `TypeError`; explain why a caller may handle a failure | Reproduce File 01's conversion and validation examples |

Before reading further, predict the value of `sum([2, 3])`, whether `10 / 0` returns a number, and whether `if 2 > 1` is a complete Python statement. Write a function that returns the sum of two integers. Expected cues: 5; no, it raises `ZeroDivisionError`; no, a colon and suite are needed. If you cannot explain a result, review the relevant prerequisite first. Do not assume that completing a reading task demonstrates coding proficiency.

## 3. Learning workflow and safe setup

Use an existing Python interpreter, an ordinary non-administrator account and a private scratch directory outside the curriculum tree. Check `python --version` and optionally `python -c "import sys; print(sys.executable)"`. Use `python3` or `py -3.13` instead if that is the command for your chosen interpreter. Keep the command consistent across the exercises. A plain editor and terminal suffice; no packages, GPU, cloud, credentials, datasets or external service are required.

Each fenced Python block with a `# run:` label is a complete scratch script. Save it using the indicated filename; do not overwrite an existing file. Deliberately invalid examples are marked; keep them separate from working code. Run each as `python filename.py`. Blocks labeled as text are explanations, transcripts or edits, not executable Python. Outputs are **expected results**, not evidence of your own runs. Traceback paths, colors, caret ranges and sometimes wording vary with environment; compare stable semantic information instead of exact presentation. Line numbers in this lesson assume exact copying including the first comment.

For each exercise: read contract → predict output or failure → run → compare → locate → hypothesize → make one change → rerun failing and other cases → record. Use only tiny synthetic values. Stop if a run takes more than five seconds after the interpreter starts (a study safety budget, not a performance guarantee), or if unexpected state changes occur. Interrupt with Ctrl+C if necessary. Keep or remove only your own scratch artifacts; do not clean entire directories or run commands against production systems. No example explicitly opens a resource handle or uses external input.

## 4. Error vocabulary and the execution pipeline

| Term | Meaning | Example |
|---|---|---|
| Syntax | Rules defining valid source constructs | `if condition:` followed by a suite |
| Semantics | What a valid construct actually means and does | `/` performs true division |
| Exception | Python object representing an exceptional control-flow event | `ZeroDivisionError` |
| Defect / bug | A flaw in code, contract or design | Iterating over only half the input |
| Failure | Observed behavior violates an intended requirement | Total 4 when required total is 5 |
| Symptom | Observable evidence of a problem | Wrong output, exception, nonzero status |
| Root cause | Underlying condition or defect explaining the symptom | Incorrect denominator derived upstream |
| Reproduction | Repeatable procedure and input that expose a failure | Running one script on an empty list |
| Test oracle | Independently established expected behavior | Hand-calculated expected total of 5 |
| Regression | A previously correct behavior that becomes incorrect | Accepting nonempty data after a fix but rejecting valid zero |

A useful mental model for CPython running a plain source file is:

```text
Source text
   |
   v
Tokenization / parsing / compilation
   |-- source rejected -> syntax/compilation diagnostic -> that script does not begin
   v
Executable code object(s)
   |
   v
Execution of statements and calls
   |-- operation raises -> exception propagates or is handled
   |-- normal completion -> actual result
   v
Compare actual result with independent requirements
   |-- mismatch -> investigate logic defect (or incorrect test/specification)
   '-- match -> evidence for tested case, not universal proof
```

This is a language-level teaching abstraction with a CPython compilation model, not a detailed interpreter implementation. CPython generally compiles source into code objects containing bytecode before running them. The language does not require all implementations to use the same internal representation. Compilation can detect invalid constructs beyond simple parsing, such as `return` outside a function. A compiled program can still fail during execution. A runtime exception is not necessarily a bug: rejecting a forbidden value may be correct. A logic defect may itself trigger an exception; the categories describe how a failure is observed, not mutually exclusive kinds of underlying defect.

Important nuance: a complete script is compiled before its top-level statements execute. In a REPL, earlier submissions may already have executed; during a running program, importing or compiling another invalid source can raise `SyntaxError` while the caller is executing. A handler in the invalid script itself cannot run if that script cannot be compiled. A handler in an already valid caller can catch a `SyntaxError` raised by a separate compilation or import.

## 5. Syntax errors — invalid source

### 5.1 First guided reproduction: missing colon

Save as `syntax_bad.py`. This is intentionally invalid; do not import it into other examples.

```python
# run: syntax_bad.py (intentional syntax error)
print("start")
if 3 > 1
    print("accepted")
```

Run it. Expected diagnostic (simplified; not a literal full transcript):

```text
  File ".../syntax_bad.py", line 3
    if 3 > 1
            ^
SyntaxError: expected ':'
```

The output does not contain a separate `start` line. The interpreter did not execute the print statement, even though it precedes the invalid line. The caret points near the detected problem; it need not be the exact place where a repair is required. Inspect surrounding lines for unclosed quotes, parentheses, missing punctuation and indentation.

Save the repaired version separately as `syntax_fixed.py`:

```python
# run: syntax_fixed.py
print("start")
if 3 > 1:
    print("accepted")
```

Expected stdout:

```text
start
accepted
```

The minimal repair is adding the colon. It proves only that this syntactic problem is corrected and that this tiny example runs as expected. Syntax acceptance does not certify business logic.

### 5.2 Indentation and other diagnostics

Indentation defines Python suites (the block controlled by an `if`, function, loop, etc.). `IndentationError` is a kind of `SyntaxError`; `TabError` is a kind of `IndentationError` involving inconsistent tab and space indentation. Use a consistent four spaces per indentation level as a style convention, not a rule that exactly four spaces are required by the grammar. Some missing closing delimiters are diagnosed at a later line, or at the opening delimiter. Avoid guessing fixes based only on a caret.

To observe a compilation failure inside a valid caller without running untrusted source, use a fixed tiny string. The `compile(source, filename, mode)` built-in returns a code object for suitable valid source in `"exec"` mode, or raises for invalid input. Here the filename is a diagnostic label; `compile` does not open that file or execute the returned code. Do not pass externally supplied code or use `eval`/`exec` in this exercise.

```python
# run: syntax_probe.py
source = "if True\n    pass\n"
try:
    compile(source, "synthetic_example.py", "exec")
except SyntaxError as error:
    print(type(error).__name__)
    print(error.filename, error.lineno)
    print(error.msg)
```

Expected on the teaching baseline: `SyntaxError`, `synthetic_example.py 1`, and `expected ':'` on separate lines. Attributes such as `lineno`, `offset`, `text`, `msg` and `filename` help describe the detected error; not every field is necessarily populated for every error. This example is a small preview of handling syntax errors raised by a separate operation, not a recommendation to catch them indiscriminately.

## 6. Runtime failures — valid source, failed operation

Save the following as `runtime_bad.py`:

```python
# run: runtime_bad.py (intentional unhandled ZeroDivisionError)
print("start")
result = 10 / 0
print(result)
print("finished")
```

Expected stdout: `start`. Expected diagnostic: a traceback referring to line 3 and ending with `ZeroDivisionError: division by zero`. Normal execution stops before the assignment completes; neither later print executes. Python evaluates the right-hand side before assigning the name. If that name already referred to another value, failure of the right-hand side does not replace it. More generally, operations before an exception may already have changed state; exceptions do not automatically roll back previous changes.

The term runtime error refers broadly to errors encountered while running a program. It is **not** a synonym for the particular built-in exception class `RuntimeError`.

| Exception | Example expression or operation | What to investigate |
|---|---|---|
| `ZeroDivisionError` | `10 / 0` | Denominator and contract |
| `ValueError` | `int("abc")` | Value format/range |
| `TypeError` | `"2" + 3` | Actual operand types and intended operation |
| `NameError` | Reading an undefined name | Spelling, binding, scope |
| `IndexError` | `[10, 20][2]` | Sequence length and valid indices |
| `KeyError` | `{"id": 1}["qty"]` | Required key, schema and caller |
| `AttributeError` | `None.strip()` | Actual object and expected interface |
| `FileNotFoundError` | Opening a nonexistent path for reading | Path, working directory, source availability; conceptual only |

These are typical causes, not universal fixes. For example, adding a default for a missing dictionary key can be correct for optional fields, but corrupt data for required fields. Do not wrap a faulty operation in a broad handler simply to keep execution moving. Module 06.04 will cover type relationships and handler selection in depth.

## 7. Stack frames and traceback mechanics

A function call activates execution of that function with its parameters and local state. A **frame** represents an executing code block's context, including local names and information about where execution is taking place. The **call stack** is a conceptual sequence of active calls. When a function returns normally, control resumes in its caller. When an exception is raised and not handled locally, control propagates toward an enclosing handler. A traceback records relevant Python execution locations associated with the exception, even after those calls have been exited. A traceback is not a dump of every previously executed statement, every local value or the entire process memory. Do not equate these frames with raw CPU stack memory or assume all implementations have the same layout.

### 7.1 Trace a nested failure

Save `stack_demo.py`:

```python
# run: stack_demo.py (intentional unhandled ZeroDivisionError)
def unit_price(total, count):
    return total / count

def make_summary(total, count):
    price = unit_price(total, count)
    return {"unit_price": price}

def run():
    return make_summary(120, 0)

print(run())
```

Expected diagnostic (paths abbreviated, optional markers omitted):

```text
Traceback (most recent call last):
  File ".../stack_demo.py", line 12, in <module>
    print(run())
  File ".../stack_demo.py", line 10, in run
    return make_summary(120, 0)
  File ".../stack_demo.py", line 6, in make_summary
    price = unit_price(total, count)
  File ".../stack_demo.py", line 3, in unit_price
    return total / count
ZeroDivisionError: division by zero
```

No successful summary is printed. `print` must evaluate `run()` before it is called with its result. The division never produces a price and the dictionary is never returned.

```text
Call direction                   Failure propagation
<module>                         <module> (no handler)
  | run()                           ^
  v                                 |
run                              run
  | make_summary(120, 0)             ^
  v                                 |
make_summary                     make_summary
  | unit_price(120, 0)               ^
  v                                 |
unit_price --------------------> raises ZeroDivisionError
```

| Frame at failing instant | Relevant local information | Next normal action if there were no failure |
|---|---|---|
| `<module>` | evaluating `run()` | call `print` with result |
| `run` | no local parameters | return summary |
| `make_summary` | total=120, count=0; price not bound | build dictionary |
| `unit_price` | total=120, count=0 | return division result |

The outermost listed frame is usually the entry point of the displayed ordinary traceback; the innermost frame is nearest the operation that raised. The printed order in this normal traceback is outer to inner. Start with the exception type and message at the bottom, then examine the innermost relevant frame and walk back to its callers. The innermost frame may belong to library code; your own caller might have supplied incorrect arguments. Not all failures print tracebacks: a handler may consume the exception, display a different diagnostic, or preserve it for later analysis. Source line text can be unavailable or no longer match the original code if the source changed.

### 7.2 Diagnostic precision and compatibility

File paths identify the source loaded, not necessarily the file you thought you ran. A line number refers to a location in that source version. The frame label identifies a function or `<module>` for top-level code. A caret or span can point to a subexpression (CPython's fine-grained traceback locations were introduced in Python 3.11); exact availability and color formatting depend on interpreter and configuration. A syntax diagnostic may have no normal `Traceback` header. Do not parse human-readable diagnostic text as a stable program interface.

A limited standard-library preview: `traceback.print_exc()` prints the currently handled exception's traceback, normally to stderr. Use it only in local synthetic debugging, not in an end-user response. A production boundary should use an approved redaction/access policy and preserve the appropriate diagnostics internally. File 03 will cover recovery control flow and Module 07 covers streams/logging.

```python
# run: traceback_preview.py
import traceback

try:
    int("not-a-number")
except ValueError as error:
    print(type(error).__name__)
    traceback.print_exc()
```

Expected stdout: `ValueError`. Expected stderr: a traceback with the failing `int` call and `ValueError`. The program exits normally because the handler completes normally. stdout and stderr can appear in a different order in a terminal; do not infer execution order from mixed streams alone. This preview is deliberately handled for teaching, not silent suppression.

### 7.3 Read a chained diagnostic (awareness only)

File 01 introduced safe error translation. The following isolated example illustrates how a new exception while handling an existing exception can produce two traceback sections.

```python
# run: chain_demo.py (intentional unhandled ValueError)
def parse_count(raw):
    try:
        return int(raw)
    except ValueError:
        raise ValueError("count must be whole-number text")

print(parse_count("demo"))
```

The first section describes the conversion failure at line 4. A connecting message indicates that another exception occurred during handling. The second section shows the exception at line 6 with the message `count must be whole-number text`; the latter is the outward-facing exception in this example. An explicitly chained exception may instead display a direct-cause relationship. Inspect both sections: the outer exception is the current error, the earlier one provides context that may explain why it occurred. A chain does not by itself establish the ultimate root cause. Chaining controls, custom classes, attributes and notes belong to File 06.

Notice the original diagnostic includes the supplied raw text. Even if the outer message is safe, the full chain may not be. Never assume that translating an exception automatically redacts its traceback.

## 8. Logic errors — running is not the same as being correct

A **logic error** occurs when the implemented behavior does not meet the intended rules. Python evaluates the operations you wrote; it cannot infer your business requirements. A logically incorrect calculation may be perfectly valid Python and return a plausible value.

```python
# run: logic_bad.py (intentional wrong result)
quantities = [2, 3]
expected = 5  # established from the requirement: sum every quantity
actual = sum(quantities) - 1
print("expected:", expected)
print("actual:", actual)
```

Expected stdout:

```text
expected: 5
actual: 4
```

There is no exception and the process completes normally. The defect is subtracting one contrary to the contract. Remove `- 1`, and the expected actual value is 5. However, do not stop with one example: zero, one item and multiple items distinguish several plausible bugs. Test expectations must come from the requirement or an independent calculation, not from the implementation being tested.

In a data or ML pipeline, silently omitting a record, applying the wrong unit conversion, dividing by the wrong population size or using the wrong feature order can produce a plausible but incorrect result. A green execution indicator tells you nothing about whether these rules were followed. Some logic defects cause exceptions (for example, wrong index arithmetic); some manifest as wrong outputs. Diagnose the defect separately from how it surfaces.

## 9. Guided diagnostic lab — the wrong denominator

**Objective:** separate observed failure, failing operation and underlying faulty assumption, then demonstrate a minimal correction and regression evidence. **Difficulty:** beginner to intermediate. **Tools:** Python 3.13 only; File 01 validation, functions, loops and comparisons. This is an in-memory miniature data-quality problem, not the later Module 06 resource cleanup project.

### 9.1 Contract before implementation

Calculate average units per completed order from a list of integer quantities. Each quantity is an exact built-in `int` from 0 to 1000 inclusive (booleans excluded). Input must be an exact built-in list of 1–20 entries. An empty list has no defined average for this business requirement. Return a `float` equal to the arithmetic mean. Raise `TypeError` for a wrong container or element type; raise `ValueError` for empty/oversized lists or out-of-range elements. The caller can decide how to present the error, but the calculator never substitutes zero for an undefined mean. Check type before length or arithmetic, and size before scanning. Do not modify the input.

| Input | Expected result | Reason |
|---|---|---|
| `[2, 3]` | `2.5` | 5 / 2 |
| `[0, 4]` | `2.0` | Zero is a real completed order and counts in denominator |
| `[0]` | `0.0` | Defined average of one zero |
| `[1000]` | `1000.0` | Valid maximum |
| `[]` | `ValueError` | No observations |
| `[True]` | `TypeError` | Boolean is not an exact int |

The 20-entry and quantity bounds are selected toy rules, not universal averages or security limits. Exact float comparisons below use fixtures with exactly representable expected values; use an appropriate numerical tolerance for other calculations (C01 numeric precision).

### 9.2 Reproduce and isolate two related failures

Save `average_buggy.py`. Assume the fixture values already meet the contract; this intentionally defective implementation ignores zeros when counting.

```python
# run: average_buggy.py (intentional wrong result then unhandled ZeroDivisionError)
def average_quantity(quantities):
    total = sum(quantities)
    count = 0
    for quantity in quantities:
        if quantity > 0:
            count += 1
    return total / count

print(average_quantity([2, 3]))
print(average_quantity([0, 4]))
print(average_quantity([0]))
```

Expected stdout: `2.5` and `4.0`. Expected stderr: `ZeroDivisionError` at line 8, reached through the call on line 12. Reproduce the last failure with only `[0]`. Before fixing, trace:

| Input | Total | Count after each iteration | Expected denominator | Predicted outcome |
|---|---:|---|---:|---|
| `[2, 3]` | 5 | 1, 2 | 2 | 2.5, correct |
| `[0, 4]` | 4 | 0, 1 | 2 | 4.0, wrong |
| `[0]` | 0 | 0 | 1 | Exception |

**Symptom:** crash or wrong mean. **Failing operation:** division, in the crashing case. **Root defect:** denominator counts positive quantities rather than completed orders. **Additional contract defect:** no validation of empty or invalid lists. Do not add `if count == 0: return 0.0` as a substitute for repair: it happens to yield the required result for `[0]`, but violates the empty-list rule and still returns 4.0 for `[0, 4]`.

A minimal logic repair is `count = len(quantities)` instead of the conditional counting loop. The separate validation requirements still need implementation. Distinguish these changes in your change record. Before editing, record the two reproductions; keep the original buggy script as evidence.

### 9.3 Correct implementation

Save as `average_quantity.py`:

```python
# run: average_quantity.py
def average_quantity(quantities):
    """Return the mean of 1–20 bounded exact integer quantities."""
    if type(quantities) is not list:
        raise TypeError("quantities must be a list")
    if not 1 <= len(quantities) <= 20:
        raise ValueError("quantities must contain 1 to 20 entries")
    for quantity in quantities:
        if type(quantity) is not int:
            raise TypeError("quantity must be an integer")
        if not 0 <= quantity <= 1000:
            raise ValueError("quantity must be between 0 and 1000")
    return sum(quantities) / len(quantities)

if __name__ == "__main__":
    for values in ([2, 3], [0, 4], [0], [1000]):
        print(average_quantity(values))
```

Expected stdout: `2.5`, `2.0`, `0.0`, `1000.0`, each on its own line. The type and length guards protect the precondition of division; the loop protects the quantity domain. `sum` and `len` implement numerator and denominator directly. No catch is necessary here: the function reports violated preconditions to its caller. Separating the calculation from presentation makes it easier to test. The main guard prevents the demonstration from running on import (preview from File 01; Module 08 teaches modules fully).

### 9.4 Verify independently specified expectations

Save `test_average_quantity.py` beside `average_quantity.py`. Use explicit checks that fail even when Python is run with `-O`; `AssertionError` raised here represents a failed test, not input validation. The `else` clause prevents a missing exception from masquerading as a pass (File 03 teaches the full construct).

```python
# run: test_average_quantity.py
from average_quantity import average_quantity

valid_cases = [([2, 3], 2.5), ([0, 4], 2.0), ([0], 0.0),
               ([1000], 1000.0), ([1000, 0], 500.0),
               ([1] * 20, 1.0), ([1, 2, 3, 4], 2.5),
               ([4, 0], 2.0)]
for values, expected in valid_cases:
    original = values.copy()
    actual = average_quantity(values)
    if type(actual) is not float or actual != expected:
        raise AssertionError("incorrect average or result type")
    if values != original:
        raise AssertionError("input list was modified")

invalid_cases = [([], ValueError), ([0] * 21, ValueError),
                 ([-1], ValueError), ([1001], ValueError),
                 ([True], TypeError), ([2.0], TypeError),
                 (["2"], TypeError), (None, TypeError),
                 ((1, 2), TypeError), ("12", TypeError),
                 ([1, -1], ValueError)]
for values, expected_type in invalid_cases:
    try:
        average_quantity(values)
    except (TypeError, ValueError) as error:
        if type(error) is not expected_type:
            raise AssertionError("wrong exception type")
    else:
        raise AssertionError("expected exception was not raised")

print("19 cases passed")
```

Expected: `19 cases passed`. Run `python test_average_quantity.py` and optionally `python -O test_average_quantity.py`. The expected values are independently derived, not generated by calling the implementation. Negative cases require the documented type; unrelated exceptions propagate and fail the test process. The non-mutation check covers all eight valid fixtures; add a negative-case non-mutation check yourself. A test may still have blind spots; 19 cases are evidence for those cases only.

### 9.5 Prove the tests detect defects

Work in a new scratch copy with both files. Change only the return expression's denominator from `len(quantities)` to `len(quantities) + 1`. Predict which test fails; run the original unchanged test script and record the nonzero outcome. Restore the expression. Next, remove the lower-bound part of the quantity guard (use `if quantity > 1000:`). Predict the first failing negative case; execute and record. Restore the correct source and run the complete test suite again. A regression test must fail on defective behavior and pass on the correction; do not weaken the tests to get a green result. A deliberately mutated copy is not the canonical lesson.

**Acceptance and evidence:** original failure transcript, hand trace, two separate corrections with explanations, successful final output, all 19 checks, two detected mutations and restored pass. Explain why returning zero for empty input is wrong under this contract. The lab uses at most 21 entries in a test and finite loops. No resources are acquired explicitly, no external data or dependencies, and no real production operation is attempted. Preserve the useful scratch copies or remove only those created for the exercise.

## 10. Systematic debugging procedure

Debugging is evidence-driven investigation; a traceback is a clue, not a solution. Use this procedure for all three failure modes.

| Step | Action | Evidence produced |
|---|---|---|
| 1. Establish contract | Write input, expected result, constraints, expected failure | Test oracle |
| 2. Reproduce | Use same interpreter, source version, command and smallest relevant synthetic input | Repeatable failure |
| 3. Observe | Capture stdout and diagnostic separately; compare expected vs actual | Failure category and symptom |
| 4. Locate | Syntax: examine surrounding construct. Runtime: read bottom and walk frames outward. Logic: compare intermediate state. | Candidate operation |
| 5. Hypothesize | Explain which assumption is false and why | Testable cause |
| 6. Check hypothesis | Inspect type, value, length, or intermediate result using local synthetic prints | Confirm/refute cause |
| 7. Correct | Change smallest responsible rule; keep unrelated edits separate | Reviewable patch |
| 8. Verify | Rerun reproducer, normal cases, boundaries, invalid inputs and relevant existing tests | Regression evidence |
| 9. Record | Note environment, expected/actual, fix and remaining risks | Reproducibility |

If you cannot reproduce a failure, record what differs (interpreter, source revision, input, working directory, configuration or external state). Do not claim it is fixed just because it disappeared. If a test is wrong, correct the test from an independently agreed contract, not from the current buggy output. A minimal reproducer should preserve the mechanism that causes the problem, not simply produce the same exception type by unrelated means.

Example hypothesis for the average lab: `count` excludes zero-valued observations. Falsify it by tracing `[0, 4]`; the traced count 1 supports the hypothesis; confirm it in your run. A separate hypothesis, “Python cannot divide zero by a positive number,” is false: `0 / 1` produces `0.0`. Test the mechanism instead of guessing from the error message.

### Common mistakes and countermeasures

| Mistake | Why it misleads | Better practice |
|---|---|---|
| Fixing the line indicated by a caret without reading context | Missing punctuation may precede detected location | Inspect surrounding syntax |
| Treating every exception as a defect | Valid rejection can be correct | Compare with contract |
| Treating `RuntimeError` as every runtime failure | It is one specific class | Identify actual type |
| Catching every exception and returning zero | Hides wrong inputs and programming defects | Propagate or handle only documented failure |
| Replacing denominator with `max(count, 1)` | Hides counting errors or undefined averages | Correct count and validate input |
| Reading only the last traceback line | Loses the caller that supplied invalid data | Trace relevant frames and context |
| Editing tests to match faulty output | Eliminates independent oracle | Preserve requirements and original tests |
| Re-running a mutating operation blindly | Prior side effects may persist | Reproduce with fresh safe fixtures; recovery is later |
| Trusting successful process status alone | Logic errors can exit normally | Compare values and required behavior |
| Printing full records or stack traces to customers | Exposes paths, values, identifiers or secrets | Safe external message; controlled internal diagnostics |

## 11. Engineering trade-offs, privacy and resource considerations

**Correctness before cleverness:** use a simple observable contract and pure calculations when possible. Adding defensive checks improves diagnostics and predictability but duplicates work if every internal layer validates already trusted values. Here each public calculator independently checks its contract. A larger design can formalize validated types and interfaces later. Do not catch an error solely to hide the symptom.

**Complexity:** for `n` quantities (1–20 here), validating each element and summing each element are both linear scans, O(n) time under the bounded-integer assumption. `len` for a built-in list is constant-time on CPython; the corrected function uses O(1) auxiliary space relative to n, excluding the input, with bounded numeric intermediates and no copied list. The test's `values.copy()` consumes O(n) additional space; it intentionally checks non-mutation. These are reasoning estimates, not benchmarks or guarantees for arbitrary integers or other containers. Diagnostic formatting usually grows with the number of displayed frames and message/source length. Retaining exception/traceback objects can also retain frames and referenced objects; do not accumulate them indefinitely. Advanced profiling, memory management and logging are later topics.

**Privacy:** exception messages can include input values; traceback lines can include sensitive literals, paths or internal implementation details. Chained diagnostics can expose earlier error content. Keep training data synthetic; avoid dumping all locals, tokens, customer records or real production paths. For known validation errors return an actionable, reviewed message such as `quantity must be between 0 and 1000`. For unexpected failures use a safe generic external response, preserve authorized sanitized diagnostics in internal systems, and do not pretend success. Redaction and logging policy, access control, retention and incident reporting belong to later security and production modules. Do not assume stderr is private merely because it is separate from stdout.

**Compatibility:** use the same CPython/Python 3.13 environment to reproduce these examples. Other Python releases or implementations may display different tracebacks, exception text, or source spans. Assess semantic outcomes rather than comparing complete paths or colored text. None of the examples require nonstandard packages. No benchmark, external transaction, network call or resource cleanup guarantee is claimed.

## 12. Real-world engineering transfer

| Domain | Example symptom | Diagnostic and corrective principle |
|---|---|---|
| Backend / software engineering | Request parser raises `ValueError` | Trace field conversion; decide expected validation vs unexpected failure; return safe response |
| Data engineering | ETL total looks low but job succeeds | Compare count/sum invariants and independently calculated fixture; inspect skipped records |
| DevOps / SRE | Script fails after configuration change | Reproduce in safe environment; inspect actual configuration type and source revision; avoid blind retries |
| ML engineering | Feature average differs between training and inference | Trace transformations, units and denominator; test identical fixture across paths |
| MLOps | Evaluation metric drops despite successful job | Verify expected metric definition, sample counts and evaluation data before attributing to model |
| Generative AI / agents | Tool output looks plausible but violates schema or task | Validate contract; distinguish tool-call exception from incorrect successful output; use deterministic test cases |
| AI infrastructure | Cost per request is wrong when no requests completed | Define denominator and zero-traffic behavior; inspect aggregation rather than silently defaulting |

These are conceptual transfer scenarios, not implementations of downstream domains. The ten Stage 1 projects will reuse these habits: expense ledger and inventory require exact totals; log investigation and streaming toolkit require reproductions; data-quality pipeline and validation library require error contracts; risk-review engine requires independent rule oracles; API collector and plugin engine require distinguishing failure layers; production Python application integrates all of them. Later project briefs own their specific requirements.

## 13. Independent exercises — do not read AI solutions before attempting

All exercises use the setup from §3: Python 3.13, local scratch scripts, built-ins, synthetic bounded fixtures only. Write your own code and expected outputs first. No complete independent solutions are provided. For each submit source, input/output contract, predicted versus actual results, failure location and type (if relevant), hypothesis, minimal patch, regression tests, environment/command, and a short teach-back. Keep defective and fixed variants separate; clean only your scratch artifacts. Use explicit test failures and preserve the oracle. No network, files beyond scratch scripts, real data or resource handles are needed. Aim to finish each run within the small study budget; do not benchmark.

### Exercise A — three separate failure modes (beginner)

**Goal and prerequisite:** distinguish source rejection, exceptional execution and wrong results; §§4–8. Write three independent scripts: a missing colon in a loop, a conversion of malformed text after printing `start`, and a subtotal which omits one of three values. Use `[2, 4, 6]` for the subtotal; expected total 12. In the invalid script, ensure a preceding print would otherwise run. In the conversion script, ensure a later success print would otherwise run.

**Requirements:** classify each failure, predict stdout and diagnostic class; repair punctuation, choose a valid conversion fixture and preserve a negative test for malformed input, correct the sum rule. Use empty list (total 0), singleton `[6]` (total 6) and three elements (total 12) for the subtotal contract. Explain why replacing invalid input with zero is not a required correction. **Hints:** ask whether source is compiled; identify the failing expression; compute the intended sum manually. **Acceptance:** each original failure independently reproduced; each correction demonstrably satisfies its defined contract, and no negative case is silently accepted. Complexity: linear subtotal scan for small bounded lists, constant scratch-state overhead excluding the list. No external side effects.

### Exercise B — locate the caller, not just the line (intermediate)

**Goal and prerequisite:** diagnose a nested runtime failure and use a trace table; §§6–7, §10. Implement three functions: `pick_price(prices, index)`, `make_quote(prices, selected)`, and `run_quote()`. The first returns the price at a valid **nonnegative** index, the second returns twice that price, the third supplies synthetic fixture `[10, 20, 30]` and selected index 3. Initially use direct indexing and no guard in the first function, and reproduce the `IndexError` in the three-call chain.

**Contract after repair:** valid list of 1–3 exact integer prices 0–100; exact integer index 0 to length minus one; reject wrong index type with `TypeError` and out-of-range index with `ValueError` (including -1). Reject invalid container/element type with `TypeError`, length/range errors with `ValueError`. `make_quote` returns integer twice the selected price. Correct `run_quote` to request an existing item only if that is the intended selection; do not change a request silently. Explicitly verify invalid requests separately. **Fixtures:** `[10,20,30], 2 → 60`; `[0], 0 → 0`; `[10], 1 → ValueError`; `[10], -1 → ValueError`; `[10], True → TypeError`; `[], 0 → ValueError`; `["10"], 0 → TypeError`. **Hints:** bottom frame shows access, caller supplies index; Python negative indexing is legal but this domain forbids it. Validate before indexing. **Acceptance:** traceback with all three functions, correct caller diagnosis, contract-based repair, all seven fixtures plus your own boundary case; no wrong-index defaulting. Bounded validation O(n), lookup O(1) for built-in lists; no mutation.

### Exercise C — silent data-processing defect (intermediate)

**Goal and prerequisite:** diagnose a wrong aggregation with a test oracle; §§8–10. Write a function `completed_total(orders)` taking a list of at most 10 records. Each record is an exact dictionary with required fields `status` (exact string `"completed"` or `"pending"`) and `qty` (exact int 0–1000). Extra keys are forbidden for this exercise. Return the integer sum of quantities only for completed records, without mutating inputs. Empty list returns 0. For wrong container/record/field type raise `TypeError`; for missing/extra fields, invalid status/range or oversized list raise `ValueError`. Validate all records before returning a result, including pending records. No output or external writes in the core function.

Construct a deliberately flawed variant that counts pending records too. Use `[{"status":"completed","qty":2},{"status":"pending","qty":9},{"status":"completed","qty":3}]` as the reproducer (expected 5, defective 14). Then implement the repair. **Additional tests:** empty list → 0; completed qty 0 → 0; all pending → 0; completed qty 1000 → 1000; missing qty → ValueError; pending qty -1 → ValueError; qty True → TypeError; extra key → ValueError; list of 11 valid records → ValueError. Add one wrong-container test. **Hints:** separate field validation from status filter; track total after each record; required fields must not default silently. **Acceptance:** original defect produces the predicted wrong number without exception; original regression test catches it; corrected version passes all listed and self-designed cases; explain why success status is insufficient. Complexity O(n) with bounded record fields, O(1) auxiliary space for sequential checking/aggregation (excluding fixtures); no resource acquisition. Submit a small decision table of field errors and explain your validation order if several errors occur together.

### Exercise D — engineering review and diagnostic privacy (intermediate)

**Goal and prerequisite:** read a chain, classify known vs unexpected failure and avoid unsafe diagnostics; §§7.3, 10–11. Create a fixed synthetic conversion fixture containing the marker `DEMO_PRIVATE_MARKER` (not a real secret). Implement a parser that translates malformed integer text to a fixed safe `ValueError` message, and a caller that prints only the reviewed public message for that known failure. Parser accepts exact text of at most 20 characters representing Python decimal integer conversion, range 0–100; wrong type raises `TypeError`, bad length/format/range raises `ValueError`. Test `"0" → 0`, `"100" → 100`, `"101" → ValueError`, marker → ValueError, `None → TypeError`, and 21 characters → ValueError. Use a separate deliberately unhandled synthetic reproduction to inspect the chain locally; show that the marker appears in diagnostic context but not in the safe public message. Inject an unexpected `RuntimeError` after parsing in a separate toy caller and demonstrate that a narrow parser handler does not relabel it as invalid input. **Hints:** remember File 01's separate parser and presentation; handler around conversion only; test error category independently of message. **Acceptance:** correct valid results, invalid rejection and safe public output, unexpected failure propagation, explanation of why local synthetic trace is different from a user response. No real secrets, logs or external calls; bounded text, no resource handle; never expose raw traceback at a real application boundary.

## 14. Knowledge assessment and independent defense

Answer aloud or in writing before using references. These are assessment prompts, not answered exercises.

1. What distinguishes syntax rejection from a runtime exception? When can `SyntaxError` appear during an already running caller?
2. Why can a print preceding an invalid statement in a script fail to execute, while the same print before a runtime exception does execute?
3. Why is `RuntimeError` not a name for all execution-time failures?
4. What is a frame, and what information does a normal traceback provide? What is missing from it?
5. In the stack example, what call supplied the invalid count? Which line fails, and why is editing only that line potentially misleading?
6. What is the difference between an outer exception message and an earlier chained exception?
7. Why does `[0, 4]` reveal the faulty average when `[2, 3]` does not?
8. What is the independent test oracle for an average of `[0, 2, 4]`? What result or error is required for an empty list in this lesson?
9. Why is a passing run after deleting a negative test not meaningful evidence?
10. How could a model preprocessing job succeed while giving incorrect features? Describe one independent verification strategy.
11. What privacy risks remain even when the outer error message is safe?
12. Explain why exceptions do not undo all previous side effects.

**Practical oral defense:** choose a new small example (not copied from this file). Predict the result, classify a defect, demonstrate the failure, trace the relevant state, repair it, run a regression test and explain each changed line without AI. If you cannot do so, revisit the relevant section and repeat using a different fixture.

## 15. AI-assisted coding verification

AI can suggest interpretations or corrections, but an explanation is a hypothesis until supported by the actual source and reproducible evidence. First perform your own classification and traceback reading. Write tests and expected results before requesting help. If you use AI, provide only synthetic/redacted context; never share full production tracebacks or credentials. Ask it to identify a minimal suspected cause and state assumptions. Compare the proposed patch with the contract and actual call chain. Reject broad catches, silent defaults, unrelated edits, unnecessary dependencies, weakened assertions or deleted tests. Execute the original reproducer and the same tests after the change; introduce one deliberate defect in a scratch copy to see whether tests detect it. Restore correct code. Then reproduce a new variation and defend the change without AI. Record precisely which observations you actually made and what remains a suggestion.

## 16. Completion evidence and mastery gate

Record a row for every required demonstration and exercise. Do not fill actual-output cells with expected values before execution.

| Evidence item | Record |
|---|---|
| Environment | Interpreter version/path, OS, source revision or local copy identifier |
| Contract | Input type, constraints, expected result or error |
| Reproducer | Scratch filename, input, exact command |
| Prediction and observation | Expected stdout/type vs actual stdout/diagnostic; exit status if observed |
| Diagnosis | Error class, relevant frames/line, symptom vs root cause, supporting trace |
| Correction | Small change and why it satisfies the contract |
| Verification | Normal, invalid, boundary and regression cases; mutation result and restored pass |
| Safety | Synthetic data, no secret disclosure, bounded work, scratch cleanup |
| Independence | Which steps were done without AI; teach-back; outstanding limitations |

Mark each as not started, in progress, blocked, or passed with observed evidence. For this lesson, the proposed required gate is all of the following (no averaging away critical failures):

- [ ] Independently classify and reproduce all three error categories, and explain that runtime exceptions may be expected and logic bugs may raise exceptions.
- [ ] Read the nested traceback accurately, identify the source location and caller, and explain the zero denominator's origin.
- [ ] Read a chained example and explain why its first exception can contain useful but sensitive context.
- [ ] Complete the guided average lab, with 19 case checks, both mutation failures, restored pass and explanation of zero versus empty input.
- [ ] Complete Exercises A–D, including expected-vs-actual evidence, independent oracle and regression tests.
- [ ] Answer the knowledge prompts and defend a new correction without AI.
- [ ] Show no silent defaults, swallowed unexpected failures, weakened tests, unsafe diagnostics or fabricated results.

If any check is blocked, revisit prerequisites or the relevant section, reduce to a minimal reproducer, fix and rerun. Repeat a fresh variation after one day and one week as retrieval practice. The lesson's presence in the curriculum or an author-side test report is not proof of your own mastery. Learner completion remains unassessed until you provide evidence.

## 17. Summary and next lesson

Syntax failures require correcting invalid source; execution failures require investigating the failing operation and its context; incorrect results require comparing behavior to an independently established contract. A traceback helps locate an exception, not automatically its root cause. Use a minimal reproducer, a precise hypothesis, a small fix and regression evidence. Respect exception semantics and keep internal diagnostics safe.

Next scheduled topic: [03 — try, except, else, finally, and raise](03-try-except-else-finally-and-raise.md). That lesson will systematically explain the control-flow constructs used here in limited previews. Begin only after the applicable learning prerequisites and generation governance are satisfied.
