# 05 — Debuggers, Breakpoints and Call Stacks

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC02-Systematic-Debugging-and-Minimal-Reproduction/`  
**Scheduled position:** 06/69 category; 06/16 module (lesson number 05)  
**Baseline:** CPython 3.13; pytest 9.0.2 for test examples. **Suggested effort:** 3–4 hours, plus remediation.

## 1. Purpose and learning outcomes

A test tells you that the program did not satisfy an expectation. It does not necessarily tell you *why*. Consider a data-processing job that accepts a quantity of 7 but rejects 0. Both are legitimate according to the business contract. The failure might originate in parsing, a type conversion, a conditional expression, an incorrect caller argument or an unintended change to a shared object. Guessing and editing all these places at once destroys evidence and makes it harder to explain why the repair works.

A debugger lets you suspend execution at selected points, examine the state of an actual running program and follow the sequence of calls. In this lesson you will learn to use that capability as part of a disciplined investigation, not as a substitute for thinking about requirements. You will first follow a tiny program, then investigate a deliberate regression in the quantity transformation introduced in SC01. Finally, you will diagnose new defects without being told the root cause.

By the end you should be able to:

1. Distinguish a defect, an observable failure, testing, debugging and a corrective change.
2. Predict the execution state of a function and explain the relationship between a call, a frame, local names, module globals and a call stack.
3. Use `python -m pdb`, `breakpoint()` and `pdb.set_trace()` in controlled Python programs; explain the default breakpoint hook.
4. Choose executable lines for normal and conditional breakpoints and use stepping, continuing, frame navigation and expression inspection without accidentally changing state.
5. Inspect a failed program after an exception, distinguish post-mortem from live debugging and understand when either is useful.
6. Diagnose incorrect control flow and unexpected mutable-object state, using an independently established contract to identify the first violated assumption.
7. Preserve a failing test, repair only the demonstrated cause, and verify the repair outside the debugger.
8. Explain how to reproduce a debugger session with an IDE, why debugging affects timing and state, and why it is unsafe to expose production secrets or accept a debugger result as proof of correctness.

Learning cycle: **contract → prediction → reproduction → hypothesis → observation → root cause → minimal repair → regression verification → independent defence**. Do not proceed on the basis of reading alone.

## 2. Prerequisites and readiness diagnostic

| Prior curriculum | Required capability |
|---|---|
| Computer Fundamentals; M01 | Understand processes, memory, basic terminal use, program tracing, input/output and correctness assumptions. |
| M02–03 | Truthiness, integer vs Boolean types, dictionary/list mutation, comparisons, short-circuiting, branches and loops. |
| M04–05 | Function calls, parameter binding, local/global names, object sharing and pure transformations. |
| M06 | Exceptions, propagation, tracebacks, explicit validation, cleanup. |
| M07–08 | Run a Python script from a chosen directory; manage the interpreter, environment and small Git changes. |
| [09.01](../SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Distinguish verification scopes and independent expected values. |
| [09.02](../SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Run pytest and select a single case. |
| [09.03](../SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Arrange–Act–Assert, observable contracts and test design. |
| [09.04](../SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Boundary testing, zero preservation, invalid data and regression cases. |
| [09.08](../SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Narrow exception checks, error propagation and input preservation. |

### Entry diagnostic (no AI)

Before executing the following lesson, answer these prompts on paper:

- What happens to `if not quantity` when `quantity` is `0`, `-1`, `None` or `True`? Why is that condition different from checking a numeric range?
- A caller passes a dictionary to a function that changes one key. Why can the caller see the change? Does passing the dictionary copy it?
- If `outer()` calls `inner()` and `inner()` raises `ValueError`, where can the exception be caught? Does the statement immediately after the failing call run?
- For a contract that accepts integers from 0 to 100 inclusive, supply three accepted and three rejected inputs without reading an implementation.
- What is the difference between a test that was collected and passed, a test that did not run, and a failing test?

If unsure, review the corresponding topic, execute a two-line or short function example in the REPL, and explain your result. In particular, do not use the debugger to avoid learning truthiness or parameter binding. No advanced object model, threading, distributed tracing or native debugging knowledge is required.

## 3. Testing, debugging and the evidence model

### 3.1 Essential terminology

| Term | Meaning in this lesson |
|---|---|
| Requirement | What the software must do under specified conditions. |
| Oracle | A rule or independently determined value used to judge actual behavior. |
| Defect (bug) | A fault in implementation, design or related artifact that can cause incorrect behavior. |
| Failure | An observed departure from a requirement; a defect might exist without being triggered. |
| Exception | An object and control-flow mechanism reporting an abnormal condition; an expected exception is not necessarily a failure. |
| Symptom | What you observe, such as a wrong number, error message or exit status. |
| Root cause | The evidenced underlying reason for a particular failure, within the defined scope; complex incidents may have multiple causes. |
| Debugger | A tool for controlling and inspecting execution. |
| Breakpoint | A configured stop location, optionally subject to a condition. |
| Step | Resume execution until the selected stepping condition is reached. |
| Frame | Execution context for Python code, including the active position and accessible local/global namespaces. |
| Call stack | The chain of active calls for a particular execution context. |
| Traceback | Exception-associated record of frames and positions along propagation; not a complete chronological execution log. |
| Invariant | A condition that must hold at specified stages of computation. |
| Regression | Previously correct or required behavior that has been broken by a change. |

For example, `ValueError` for an invalid quantity is required behavior. The same exception for zero is a failure. The exception label is evidence, not the root cause. The contract determines which outcome is correct.

### 3.2 Testing and debugging are complementary

| Activity | Input | Output | Limitation |
|---|---|---|---|
| Test | Requirement, controlled case, oracle | Repeatable pass/fail observation | Does not necessarily identify cause. |
| Debugger | Running or failed process, hypothesis | Observed states, branch/call relationships | A single session is not a general correctness proof. |
| Fix | Demonstrated cause and contract | Focused code/configuration change | Can introduce new failures. |
| Regression verification | Original and new tests | Evidence that specified behavior is restored | Only covers tested behavior and conditions. |

Do not change the expected value to match the observed result unless the requirement itself has legitimately changed and that change is independently authorized. Do not hide an unexpected exception with a broad catch to make a test pass.

### 3.3 A systematic workflow

```text
Requirement + independent expected result
                  |
                  v
Reproduce failure using a fixed case
                  |
                  v
Record symptom and one falsifiable hypothesis
                  |
                  v
Choose a discriminating observation / breakpoint
                  |
                  v
Observe frame, value, branch and caller
                  |
         hypothesis supported?
         /                 \
       no                   yes
       |                     |
 revise hypothesis       identify violated rule
       |                     |
       +-- reproduce         v
                       minimal source change
                             |
                             v
                     same failing test + full suite
                             |
                       review residual risk
```

A good hypothesis predicts an observation: "the zero reaches the range guard as an integer and the guard treats its falsiness as invalidity." A weak hypothesis says only "something in validation is broken." The first can be disproved by observing a different type, value or branch. If disproved, record the observation and try the next hypothesis. Do not force the program to fit your guess.

### 3.4 Select a diagnostic tool by the question

A test plus a traceback is often enough for a simple mistake. A debugger is useful if you need to inspect a specific call, branch, intermediate value or unexpected state. For a process that fails only under load, pauses can distort the phenomenon; logs, metrics, traces, deterministic concurrency tests or a profiler may be more suitable. A syntax error prevents normal program execution, so repair parsing first rather than attempting to step into code that never ran. For native crashes, subprocesses, threads and distributed components, a single Python debugger is not a complete diagnostic system. These deeper topics belong to later modules.

## 4. Execution state, stack frames and object references

### 4.1 A conceptual model of a call

When a Python function is invoked, arguments are bound to parameters in its execution context. While its body runs, it has a current source position, local names and access to its module's global namespace. If it calls another function, the caller remains suspended at the call until the callee returns or raises. Ordinary synchronous calls form a chain; recursion may create several frames for the same function with different arguments. Returning releases the active call, but frame objects or references held by a debugger or traceback can keep associated objects alive.

Do not confuse the call stack with a literal diagram of all process memory. Python names refer to objects; multiple frames may refer to the same mutable object. The implementation's physical stack layout, bytecode and memory allocator are separate concerns. CPython's runtime internals belong to M27. A suspended generator or coroutine and another thread have different execution-context complications; this lesson uses single-threaded ordinary functions only.

### 4.2 First worked example: three nested calls

**Guided exercise G1 — Follow a successful calculation.** Purpose: predict state and identify how stepping changes the active frame. Difficulty: beginner. Prerequisites: function calls, multiplication and terminal use. Tools: Python 3.13 and built-in `pdb`; no pytest needed for this example. In a new private scratch folder (setup in §5), create the following file. The input is the literal integer 3; the expected result is 7 (3 × 2 + 1). This function assumes ordinary small integers; it is not a public validator. No external I/O except stdout, no network, no personal information.

<!-- lab-file: stack_demo.py -->
```python
FACTOR = 2


def double(value):
    result = value * FACTOR
    return result


def add_one(value):
    doubled = double(value)
    return doubled + 1


def main():
    original = 3
    answer = add_one(original)
    print(answer)


if __name__ == "__main__":
    main()
```

Before running, predict the locals at the marked points:

| Location | Names and expected values | What has not happened yet? |
|---|---|---|
| `main`, before call to `add_one` | `original = 3` | `answer` is not assigned. |
| `add_one`, before call to `double` | `value = 3` | `doubled` is not assigned. |
| `double`, before multiplication | `value = 3`; module global `FACTOR = 2` | `result` is not assigned. |
| `double`, before return | `result = 6` | Caller has not completed assignment to `doubled`. |
| `add_one`, before its return | `doubled = 6` | `answer` in `main` is not yet assigned. |
| `main`, before print | `answer = 7` | Output not yet emitted. |

The active stack at the first statement inside `double` looks conceptually like this:

```text
newest  double(value=3)    <-- currently executing
           | returns 6
        add_one(value=3)   <-- waits for double
           | returns 7
        main(original=3)   <-- waits for add_one
oldest  <module>          <-- calls main
```

The real debugger may display additional framework/runner frames. Frame order in a debugger listing is not necessarily the same orientation as a drawn stack; identify the current marker and the callers by name. Local `value` in `double` is a different *binding* from local `value` in `add_one`, even though both refer to the integer 3. `FACTOR` is in the shared module namespace. In this example there is no mutation.

### 4.3 A line is not an atomic transaction

A debugger stopping on a source line normally shows state before that line's next execution at a line stop; an exception stop or return stop is different. A single line may call functions, evaluate multiple expressions or raise halfway through. At `answer = add_one(original)` the assignment is not complete until the right-hand side returns successfully. At an exception stop inspect the stack and actual state rather than assuming the line completed. Source-line stepping does not guarantee a stop at every individual expression or bytecode operation. Python versions may differ in precisely where a debugger reports a stop.

## 5. Tools, environment and a safe first session

### 5.1 Prepare a scratch workspace

Use a newly created folder outside the curriculum repository (for example `debugger-lesson-05-scratch` in your private training workspace). Do not overwrite an existing folder or add new files to the official curriculum tree. All `.py` and test files in this lesson are learner-created local exercise artifacts. The Markdown file is the curriculum entry. Use a normal unprivileged account and no sensitive environment variables, network access, production processes or customer records. Review any existing home or local `.pdbrc` file; pdb can execute its commands at startup. Do not execute an unfamiliar configuration. If your environment is managed, ask its owner for an approved isolated setup.

From the scratch folder, check your interpreter and use the already approved M08 isolated environment where available. Otherwise create a new venv; the following are shell commands, not Python statements.

```bash
# Linux/macOS (use a verified Python 3.13 executable)
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
```

```powershell
# Windows PowerShell; run using an installed Python 3.13 launcher
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
```

On Windows you can use the full venv interpreter path instead of changing PowerShell execution policy. In subsequent commands, substitute that path for `python` if not activated. `pdb` is part of Python's standard library; do not install an unrelated package named pdb. For §§7–9 only, use the reviewed pinned pytest environment from earlier lessons; if installation is required and authorized, install `pytest==9.0.2` through the approved M08 dependency workflow, with reviewed transitive versions/lock and trusted package origin. Record actual installed versions and run `python -m pip check`. A direct version pin alone does not lock transitive dependencies. Do not upgrade the environment just to match this example if the approved curriculum environment already works.

```bash
python -m pytest --version
python stack_demo.py
python -m pdb stack_demo.py
```

Expected normal output from the second command: `7`. The third launches the script under debugger control and normally stops at its initial executable line. `(Pdb)` denotes the debugger prompt; do not type that prefix. At the prompt, `help` or `h` lists commands and `help next` describes a specific command. `q` exits the debugger; normal application work may be aborted. In command-line pdb, finishing the program can lead to automatic restart, so use `q` when finished rather than repeatedly continuing. Debugger exit status is not a replacement for a normal program/test exit status.

### 5.2 What a breakpoint does internally

At a high level a Python debugger participates in runtime execution monitoring and uses execution events and configured stop rules to decide when to suspend normal progress. It can associate a stop with a Python frame and allow you to examine the context of that frame. Depending on the debugger, Python version and backend, monitoring can use different implementation mechanisms. You do not need to implement a tracing hook to use pdb. Do not assume every line in all languages or native extensions is debuggable by pdb. A process paused at a Python breakpoint is not an OS-wide pause, and other execution contexts may continue.

Two ways to enter debugging:

- **External launch:** `python -m pdb stack_demo.py` lets you configure stops without modifying the source.
- **In-code entry:** `breakpoint()` invokes `sys.breakpointhook()` with the arguments supplied. Under the standard default hook and normal environment it opens pdb. `import pdb; pdb.set_trace()` explicitly invokes pdb; it is not controlled by the default hook's environment-variable switch.

`breakpoint()` was introduced in Python 3.7. With the default hook, `PYTHONBREAKPOINT=0` suppresses that hook's debugger entry, while an unset or empty value uses pdb; a dotted callable path can select another implementation. A programmatically replaced hook need not honor that setting. Avoid setting unfamiliar callable paths or relying on environment suppression as a production safety control. CPython 3.13 changed `pdb.set_trace()` to enter immediately; older versions may show the next line instead. This affects the initial displayed line and should not be mistaken for a program defect.

### 5.3 Essential pdb command reference

| Command (at `(Pdb)`) | Purpose | Important qualification |
|---|---|---|
| `h` / `help next` | List help / inspect one command | Use local version help for differences. |
| `l` / `list 8,17` | Display nearby / specified source lines | Repeated `l` can show the next range. |
| `ll` | Display source for the current function or frame | Source may be unavailable for some code. |
| `b 9` | Set breakpoint in selected file at line 9 | Choose a real executable line. |
| `b stack_demo.py:9` | Specify another file and line | Confirm intended path. |
| `b` | List breakpoints and numbers | Numbers are not source line numbers. |
| `b 9, value == 0` | Conditional breakpoint (illustrative) | Condition uses state at that line; must be valid there. |
| `condition 1 value == 0` | Set condition on breakpoint number 1 | Use an actual breakpoint number. |
| `disable 1` / `enable 1` | Disable / reenable a breakpoint | Disabled stop remains defined. |
| `cl 1` | Remove breakpoint number 1 | `cl` without args may ask to clear all. |
| `s` / `step` | Resume and stop at first possible next step, including inside a Python callee | Can enter library code; not guaranteed to enter native code. |
| `n` / `next` | Resume to next line or return of current function | Still executes calls; another enabled breakpoint can interrupt. |
| `r` / `return` | Resume until current function returns (or relevant stop) | Does not force a return value; exceptions and breakpoints can interrupt. |
| `c` / `continue` | Resume until another stop or program completion/failure | Do not continue indefinitely on a hung program. |
| `w` / `where` | Print stack listing | Identify current frame marker. |
| `u` / `up` | Select older caller frame | Does not undo execution. |
| `d` / `down` | Select newer callee frame | Does not advance execution. |
| `a` / `args` | Inspect arguments of selected function | Arguments can refer to mutable objects. |
| `p value` | Evaluate expression in selected frame and display its representation | Expressions and representation methods may have side effects. |
| `pp record` | Pretty-print expression result | Use small synthetic values only. |
| `p list(locals())` | Inspect local names | Avoid dumping real locals; even names may be sensitive. |
| `p FACTOR` | Inspect a particular accessible global | Do not dump the complete environment. |
| `q` / `quit` | Leave debugger, abort live execution | Post-mortem exit behavior depends on runner. |

**Do not use `jump`, arbitrary assignment, `!` statement execution, nested debug commands or calls with unknown effects during evidence collection.** They can change the experiment; even read-looking expressions can invoke user-defined methods, descriptors or properties. The examples inspect only known built-in integers, lists and dictionaries. `up` and `down` select a context for inspection; they do not travel through time. After navigating, return to the intended frame before stepping. An empty line can repeat a previous pdb command, so do not press Enter repeatedly by accident.

### 5.4 Guided session A — stepping and frame selection

Launch `python -m pdb stack_demo.py`. Using the file exactly as printed in §4, execute these commands one at a time. The number 16 is the `answer = add_one(original)` line in the example; if you have changed the file, use `l`/editor line numbering and adjust. First predict each result.

```text
b 16
c
p original
s
p value
n
s
n
p value
p FACTOR
w
u
a
u
p original
d
d
n
p result
r
n
p doubled
r
n
p answer
c
q
```

Expected checkpoints (not a verbatim transcript): `original=3`, `value=3` in both `add_one` and `double`, `FACTOR=2`, `result=6`, then `doubled=6`, `answer=7`, output `7`. At a call stop, `n` reaches the first body line before the next `s` enters the nested call; the extra `n` inside `double` reaches its first body line. At a return stop the caller's assignment may not yet have completed; the following `n` advances to it. If a version stops on a different line, inspect `l` and `w` before issuing the next command. Additional frames and paths are normal. In the stack listing you should see `double` with `add_one` and `main` as callers. The two `u` commands select those callers while execution is still stopped in `double`. The two `d` commands return to `double`. You have not rerun any code by navigating.

Repeat a fresh session with `b 16`, `c`, `n`, `p answer`, `q`. Here `n` executes the entire `add_one` call without normally stopping in its internals, and you observe 7 before printing. Contrast this with `s`. In both cases the computation still happens. For this second session, quitting before print means you have inspected the value, not observed normal stdout. Run the script normally afterward to confirm.

### 5.5 Guided session B — in-code entry and hook behavior

<!-- lab-file: inline_demo.py -->
```python
def calculate(value):
    total = value * 2
    breakpoint()
    return total + 1


if __name__ == "__main__":
    print(calculate(4))
```

Run `python inline_demo.py`. At `(Pdb)` use `p value`, `p total`, `w`, `c`. Expected state: 4, 8, then output 9. This example deliberately includes a source breakpoint only in a scratch file. To test the default hook's no-op behavior in a separate process:

```bash
PYTHONBREAKPOINT=0 python inline_demo.py
```

For Windows PowerShell, avoid a persistent environment change by using a child interpreter command:

```powershell
python -c "import os, runpy; os.environ['PYTHONBREAKPOINT']='0'; runpy.run_path('inline_demo.py', run_name='__main__')"
```

Expected output: `9` without a prompt under the default hook. The `-c` example runs only fixed local code in the scratch folder. Do not set or alter machine-wide settings. If the normal script never enters pdb, check the environment and hook configuration, or run the external pdb launch. Remove the inline breakpoint from any real implementation after diagnosis; the switch does not remove it from source. The inline example is a deliberate teaching artifact and should stay outside the regression suite. Do not commit it as application code.

**G1 acceptance:** observe at least six correct values, identify three caller/callee frames, explain the difference between stepping and selecting a frame, explain why `q` before print does not verify stdout, and record the normal run. If a breakpoint fails to bind, select the actual executable line and rerun. Stop after 10 minutes of stalled setup, record the blocker and check interpreter/path instead of changing random settings. Clean up the scratch files after saving sanitized notes, or retain them privately for later study.

## 6. Inspecting state without changing the experiment

### 6.1 Guided exercise G2 — Unexpected object state

Sometimes the value is correct at entry but wrong later. This happens particularly with shared mutable objects. The requirement for `make_preview(record)` is to produce a new dictionary with a quantity increased by one without modifying its caller's dictionary. Inputs in this exercise are ordinary dictionaries with a small integer quantity; general input validation is outside its contract. The expected input remains `{"quantity": 7}` and the preview is `{"quantity": 8}`. Difficulty: beginner/intermediate; tools and safety: same scratch environment, Python and pdb, no external resources.

<!-- lab-file: alias_demo.py -->
```python
def make_preview(record):
    preview = record  # deliberately faulty alias
    preview["quantity"] += 1
    return preview


def main():
    original = {"quantity": 7}
    result = make_preview(original)
    print("original:", original)
    print("preview:", result)


if __name__ == "__main__":
    main()
```

Run `python alias_demo.py`. Expected observed *faulty* output (not the contract):

```text
original: {'quantity': 8}
preview: {'quantity': 8}
```

Before investigating, propose two possibilities: the caller passed the wrong initial quantity, or the function changed the caller's data. Launch `python -m pdb alias_demo.py` and type:

```text
b 3
c
p record
p preview is record
u
p original
d
n
p record
p preview
u
p original
d
q
```

The first stop is before the mutation at line 3. You should observe 7 and `True`; after `n` you should see 8 in both local names and in the caller. The original was correct before the mutation, so the first hypothesis is contradicted. The same object has two names; `preview = record` did not make a copy. When you moved to the caller's frame you observed the same updated object, not an earlier snapshot of it.

For this narrow contract of a flat dictionary containing immutable integer values, replace only the line `preview = record  # deliberately faulty alias` with `preview = record.copy()`. A shallow copy is not a general solution for deeply nested mutable data; if nested contents were to be changed you would need a different ownership/copying policy. Before making that replacement, create the permanent behavioral check below and establish red evidence; then make the change and rerun it normally.

<!-- lab-file: test_alias_demo.py -->
```python
from alias_demo import make_preview


def test_preview_preserves_original():
    record = {"quantity": 7}
    result = make_preview(record)
    assert result == {"quantity": 8}
    assert record == {"quantity": 7}
    assert result is not record
```

For consistency with the regression-first workflow, actually run `python -m pytest -q test_alias_demo.py` on the original faulty source before replacing the line, save the failure, then rerun the same command on the fixed source. The test should fail on input preservation first and then pass. Keep its expected values literal; do not replace the assertions with a calculation that mirrors the faulty function.

**G2 acceptance:** show the three observations (pre-state, identity, post-state), identify the first mutation and its ownership violation, save red/green results, explain why shallow copying is sufficient here and where it is insufficient. Leave the fixed copy for the final suite. No test requires an object address or a particular reference-count value.

### 6.2 Live debugging versus post-mortem

Live debugging stops a program before or during work; post-mortem examines context preserved by an exception after the failure occurred. In the latter case the stack frames may still be accessible through exception-associated objects, but you cannot simply continue from the failed line as though the exception had not happened. Earlier frames might already have unwound and cleanup may have run. An inspected mutable object can reflect later changes; a traceback is not a deep copy of every value at every point in time.

Choose live debugging to observe the state just before a condition or mutation. Choose post-mortem when you already have a reliable exception and need to inspect the path and values associated with it. A successful but wrong result may instead require live debugging or a test assertion that exposes the mismatch. We will exercise both methods in the same defect next.

## 7. Guided lab — investigate the zero-quantity regression

### 7.1 Problem, behavioral contract and test design

**G3 — Regression investigation across a function boundary.** Difficulty: intermediate. Purpose: reproduce, inspect a branch, locate the first violated rule, apply the smallest source correction and verify the original test suite. Prerequisites: §§3–6 and SC01. Tool stack: CPython 3.13, pdb, pytest 9.0.2, ordinary Git or a private source copy. Use only the provided synthetic data; no paid services, database or network. This is a local educational lab, not the module's final project.

The reference interface from Files 04 and 08 is unchanged: `transform_quantity(record)` accepts an ordinary dictionary with a quantity whose exact type is `int`, within the inclusive range `[0, 100]`. It returns a fresh `{"quantity": quantity}`. `transform_batch(records)` accepts a list of records and returns a new list of transformed dictionaries, preserving order. Invalid records or quantities raise `ValueError`. An empty batch is allowed. Neither function modifies caller-owned data. The functions have no external effects and no output-file contract. This is a deliberately narrow local specimen; limits for arbitrary untrusted inputs are owned by M17. Use at most 10 records per exercise and small ordinary Python values. Do not intentionally stress the interpreter.

| ID | Input | Independent expected behavior |
|---|---|---|
| Q1 | `{"quantity": 0}` | `{"quantity": 0}`, fresh object |
| Q2 | `{"quantity": 100}` | `{"quantity": 100}` |
| Q3 | `{"quantity": 7}` | `{"quantity": 7}` |
| Q4 | `{"quantity": -1}` or `{"quantity": 101}` | `ValueError` |
| Q5 | `True`, `False`, `None`, `"7"` as quantity values, or missing quantity | `ValueError` |
| Q6 | Non-dictionary record, non-list batch | `ValueError` |
| Q7 | `[{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]` | The same values and order, fresh list and dictionaries |
| Q8 | `[{"quantity": 7}, {"quantity": -1}]` | `ValueError`, input unchanged |
| Q9 | `[]` | `[]`, fresh list |

The error-message text is useful for diagnosis but is not specified as an exact public contract here. Do not write an overly broad exception expectation. Q1 and Q7 are specifically intended to detect the zero regression. Q4 and Q5 prevent an overcorrection such as removing all validation.

Architecture:

```text
specimen.py (small local CLI-style driver)
    main() -> transform_batch(records) -> transform_quantity(record)
                     |                            |
                     |                        type/range guard
                     |                            |
                     +------- ordered results <---+

tests/test_quantity_transform.py --> public transformation functions
```

The driver constructs exactly three small records, invokes the public batch interface and prints only on success. No catch block suppresses the exception. The driver is a diagnostic specimen; it is not a hardened CLI with a stable failure-code policy. A traceback for rejected zero is the symptom we will investigate.

### 7.2 Create the faulty implementation and tests

Use the same scratch directory as G1–G2. Do not edit the original files from the previous lessons. This copy differs from the established `quantity_transform.py` by a single intentionally incorrect range-guard expression. The final corrected version restores the previous contract and source exactly. The line numbers matter for the guided session, so preserve the printed layout.

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not quantity or not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

<!-- lab-file: specimen.py -->
```python
from quantity_transform import transform_batch


def main():
    records = [{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]
    result = transform_batch(records)
    print(result)


if __name__ == "__main__":
    main()
```

Create a subfolder `tests` inside the scratch workspace. Save this file there. Test design intentionally uses separate positive cases, an invalid partition, and an input-preservation assertion. `deepcopy` is appropriate for these ordinary built-in structures, not a guarantee about arbitrary custom objects or transient state.

<!-- lab-file: tests/test_quantity_transform.py -->
```python
from copy import deepcopy

import pytest

from quantity_transform import transform_batch, transform_quantity


@pytest.mark.parametrize("quantity", [0, 7, 100])
def test_accepts_quantity(quantity):
    record = {"quantity": quantity}
    result = transform_quantity(record)
    assert result == {"quantity": quantity}
    assert type(result["quantity"]) is int
    assert result is not record
    assert record == {"quantity": quantity}


@pytest.mark.parametrize("record", [
    {"quantity": -1}, {"quantity": 101}, {"quantity": True},
    {"quantity": False}, {"quantity": None}, {"quantity": "7"},
    {}, [],
])
def test_rejects_invalid_record(record):
    before = deepcopy(record)
    with pytest.raises(ValueError):
        transform_quantity(record)
    assert record == before


def test_batch_preserves_order_and_zero():
    records = [{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]
    before = deepcopy(records)
    actual = transform_batch(records)
    assert actual == [{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]
    assert records == before
    assert actual is not records
    assert all(new is not old for new, old in zip(actual, records))


def test_invalid_batch_preserves_input():
    records = [{"quantity": 7}, {"quantity": -1}]
    before = deepcopy(records)
    with pytest.raises(ValueError):
        transform_batch(records)
    assert records == before


def test_empty_batch():
    records = []
    result = transform_batch(records)
    assert result == []
    assert result is not records


def test_rejects_non_list_batch():
    with pytest.raises(ValueError):
        transform_batch({"quantity": 7})
```

The quantity-acceptance oracle uses each already selected valid literal as the expected quantity because the public requirement is preservation, not because it calls production code. The batch test includes literal expected outputs to exercise ordering. It is not necessary to duplicate the validation algorithm in the tests. The unit-level tests call domain functions directly; the normal driver run is a small manual external-interface smoke check, not a comprehensive E2E suite.

### 7.3 Establish red evidence before debugging

Run the following commands from the scratch directory (ensure the alias demo is already fixed, or select only the quantity suite):

```bash
python specimen.py
python -m pytest --collect-only -q tests/test_quantity_transform.py
python -m pytest -q tests/test_quantity_transform.py
python -m pytest -q 'tests/test_quantity_transform.py::test_accepts_quantity[0]'
```

Expected: the driver raises `ValueError` without printing the result. The collection lists 15 cases. The quantity suite reports two failures and thirteen passes: the zero unit case and the batch containing zero. The selected zero test fails because the required successful call unexpectedly raises `ValueError`. A collection/import error is not acceptable red evidence. If anything differs, check that you copied the faulty version, ran from the intended directory and selected the intended interpreter. Save commands, actual failure text (synthetic only) and version. Do not use `--pdb` yet; first show the reproducible failure without it.

### 7.4 Form hypotheses before stepping

| Hypothesis | Predicted evidence | How to discriminate |
|---|---|---|
| H1: caller passes an incorrect value | `record` contains something other than integer zero | Inspect the actual argument inside the callee. |
| H2: type guard incorrectly rejects zero | Stop at the type guard's exception | Compare `type(quantity) is int`; see whether range guard is reached. |
| H3: the range guard conflates falsiness with invalidity | `quantity == 0`, `not quantity` is `True`, numeric membership is `True` | Stop at the range guard and evaluate those expressions independently. |

Do not choose the hypothesis simply because the source comment or lesson says the defect is deliberate. Predict the exact values and branch first; they must agree with the observed run.

## 8. Guided debugger investigation and post-mortem analysis

### 8.1 Conditional breakpoint at the suspected guard

Launch `python -m pdb specimen.py`. At the initial stop, type the following commands. The range guard is line 7 of `quantity_transform.py`. Use filename-qualified breakpoints because the initial file is the driver. If you altered the source, use the actual line number instead.

```text
b quantity_transform.py:7, quantity == 0
b
c
p record
p quantity
p type(quantity) is int
p not quantity
p 0 <= quantity <= 100
p not quantity or not 0 <= quantity <= 100
w
u
p records
d
l
n
w
q
```

The conditional breakpoint is evaluated when execution reaches that source location. It should not stop on the first record (7); it should stop when `quantity` is 0. It also never stops on 100 in this faulty run, because the exception interrupts the batch before that record is reached. For production-sized loops conditional breakpoints can reduce manual stepping, but evaluating the condition repeatedly costs time and can itself have effects if you use unsafe expressions.

Expected observations for the supplied specimen:

| Observation | Expected value / location | Interpretation |
|---|---|---|
| `record` | `{'quantity': 0}` | Correct caller argument; H1 contradicted. |
| `quantity` | `0` | Integer zero is present, not missing. |
| `type(quantity) is int` | `True` | Exact type valid; H2 contradicted. |
| `not quantity` | `True` | Zero is false in Boolean context. |
| `0 <= quantity <= 100` | `True` | Zero belongs to the accepted numeric range. |
| combined condition | `True` | Invalid rejection branch selected; H3 supported. |
| `where` | `transform_quantity`, `transform_batch`, `main` and module/runner frames | Shows the path by which the valid data reached the guard. |
| caller `records` | `[{'quantity': 7}, {'quantity': 0}, {'quantity': 100}]` | Input batch remains as supplied at this point. |
| `n` from guard | `raise ValueError(...)` | Branch selected; exception statement is the next operation. |

On CPython 3.13 the list comprehension here is inlined in the surrounding function; on some earlier Python versions an additional comprehension frame can appear. In that case move further `up` until the caller frame contains `records`, then return the appropriate number of frames. Do not assume a fixed absolute stack depth across runners or interpreter versions. Inspect `w` to orient yourself.

The call stack identifies responsibility, not automatic blame. `main` has supplied valid records; the batch calls the validator; the validator's range guard is the first observed violation of the acceptance rule. The eventual exception is a symptom of that branch. It is not necessary to change the caller or catch the exception in the driver.

### 8.2 Compare with a normal breakpoint

In a fresh session run `python -m pdb specimen.py`, then `b quantity_transform.py:7`, `c`, `p quantity`, `c`, `p quantity`, `q`. Expected first two quantities: 7 and 0. Without the condition the debugger interrupts both records. In another fresh session you may use `b quantity_transform.py:7`, `condition 1 quantity == 0`, `b`, `c`, `p quantity`, `q`; when breakpoint numbering is different, use the actual number printed at creation. Do not set conditions involving values before they are assigned. A condition that raises can interrupt debugging and is not evidence of an application failure. Use `disable`, `enable` and `cl` to manage breakpoints; if you change the source on disk restart a fresh process and confirm the line numbers rather than trusting cached source listings.

### 8.3 Post-mortem through a failing test

Keep the faulty implementation for this exercise. Run:

```bash
python -m pytest -q -x --pdb 'tests/test_quantity_transform.py::test_accepts_quantity[0]'
```

`--pdb` enters pytest's debugger on a failure; `-x` limits the session to the first failure. At the prompt, try `w`, `p quantity`, `p record`, `u`, `w`, `d`, `q`. The deepest relevant application frame should contain quantity 0 and the faulty guard's exception. The caller of this direct unit test is the test function, not the batch driver. If a different frame is selected, use the stack listing to reach the relevant frame before evaluating variables. `q` ends the debugging session and can interrupt the test runner (exit status 2 in this scenario); the test run is not a success. Do not consider a debugger session a passing test result. Do not add `--pdb` to CI jobs; they should run without interaction.

For a standalone failure, `python -m pdb specimen.py`, then `c` also normally enters post-mortem after the unhandled exception; inspect `w` and `p quantity`, then `q`. The command-line driver may announce that it restarts after post-mortem. Exit rather than inadvertently running the program again.

### 8.4 Explicit post-mortem API awareness

For controlled local investigation, Python also provides `pdb.post_mortem()` when handling an exception. In Python 3.13 it accepts an exception object as well as a traceback object. This minimal demonstration deliberately catches only the expected specimen exception, invokes the debugger, and reraises the original error so the script does not falsely report success. This file is not a normal application entry point or a test.

<!-- lab-file: postmortem_demo.py -->
```python
import pdb

from quantity_transform import transform_quantity


if __name__ == "__main__":
    try:
        transform_quantity({"quantity": 0})
    except ValueError as exc:
        pdb.post_mortem(exc)
        raise
```

Before the fix, run `python postmortem_demo.py`; at the prompt inspect `p quantity`, `w`, `q`. Expected: zero appears; the original failure propagates after the inspection. In Python versions before 3.13, use `pdb.post_mortem(exc.__traceback__)` for the corresponding API. Do not retain exceptions/frames or export their locals indefinitely; retained references can preserve large or sensitive object graphs. The next lesson will cover sanitized traceback records and minimal reproduction in more depth.

### 8.5 Read-only diagnosis and repair

Complete the following causal trace in your own notes:

```text
Expected: integer zero must survive the transform
Observed: ValueError from the range guard
Argument: quantity = 0, type int
Violated rule: truthiness is treated as numeric membership
Cause: the additional `not quantity` disjunct
Correction: remove only that disjunct; keep type and range checks
```

Evaluate the Boolean expression on four representative cases before editing:

| q | `not q` | `not 0 <= q <= 100` | Faulty condition | Correct rejection |
|---:|---|---|---|---|
| 0 | True | False | True | False |
| 7 | False | False | False | False |
| -1 | False | True | True | True |
| 101 | False | True | True | True |

The table gives logical values of each subexpression considered separately. Python's `or` short-circuits: for 0 the right operand of the faulty combined expression is not actually evaluated. The exact-type guard already runs before this condition. The correction must not replace the exact-type check with `isinstance(quantity, int)`, because that would accept booleans, a separate violation.

Make this one-line change in the scratch file after saving red evidence:

```diff
-    if not quantity or not 0 <= quantity <= 100:
+    if not 0 <= quantity <= 100:
```

Do not alter the tests. End all debugger sessions and run the same selected regression, the full quantity suite, the alias test and the driver normally:

```bash
python -m pytest -q 'tests/test_quantity_transform.py::test_accepts_quantity[0]'
python -m pytest -q tests/test_quantity_transform.py test_alias_demo.py
python specimen.py
```

Expected: one selected test passes, the full combined suite has 16 passes, and the driver prints `[{'quantity': 7}, {'quantity': 0}, {'quantity': 100}]`. The driver now completes with exit status 0. This is evidence for these contracts and inputs; it is not proof that no defect exists. Compare your final `quantity_transform.py` against the reference from File 08. Only the deliberate expression should have changed from the faulty specimen. Save a focused before/after diff or use your local Git branch and review the actual changes. The corrected quantity source should match the previously established interface.

**G3 acceptance:** the selected red case fails for the intended unexpected `ValueError`; demonstrate a conditional breakpoint, a live stack trace and a post-mortem inspection; record the two contradicted hypotheses and supported one; show the independently calculated truth table; restore the one-line guard and pass all 16 combined cases without changing any test. Repeat an investigation with a changed synthetic case without AI. A green run after suppressing exceptions, manually setting `quantity` inside pdb, changing input, or removing tests is unacceptable.

## 9. Engineering reasoning and troubleshooting

### 9.1 Common symptoms and responses

| Symptom | Diagnostic action | What not to conclude |
|---|---|---|
| Breakpoint never hits | Confirm executed file, executable line, call path, breakpoint enablement and condition. Try a normal stop. | The function is necessarily unused. |
| Variable name not defined | Check selected frame and whether assignment has executed. | The source must contain a typo. |
| `n` lands outside a function | Inspect whether current frame returned or raised; use `w`. | The debugger lost data. |
| `s` enters a library | Use `r` or continue to a planned stop, if safe; reorient. | Library is the bug. |
| `up` shows altered data | Compare object identity and time of mutation; frame selection is not time travel. | Caller was always wrong. |
| `breakpoint()` does nothing | Check `PYTHONBREAKPOINT`, hook replacement and IDE/run configuration. | `pdb` is absent from the standard library. |
| Pdb session appears after program finishes | Command-line driver may restart; `q` exits. | Program necessarily has an infinite loop. |
| pytest passes after inspecting value manually | Rerun without interaction and check actual code/test diff. | Inspection was the repair. |
| Failure vanishes while stepping | Preserve normal failure evidence; suspect timing, external state or nondeterminism. | Bug has been fixed. |
| Debugger commands unexpectedly run on launch | Inspect approved local/home `.pdbrc` and IDE startup configuration. | All environments are equivalent. |
| Output missing or terminal not interactive | Use a local interactive terminal; check capture/IDE settings. | An empty output is proof of success. |

### 9.2 Performance, memory and design trade-offs

The quantity transformation examines each of `n` records once, and its output requires O(n) list entries and new small dictionaries, assuming constant-sized ordinary records. Single-record validation is O(1) for this bounded integer/dictionary contract under ordinary lookup assumptions. Debugger event handling adds work and can produce many stops; step-by-step inspection of a loop is not a throughput benchmark. Evaluating a large expression or expanding a large container can consume memory/time. Frame or exception references may prolong the lifetime of objects. Use bounded inputs, targeted breakpoints, narrow inspections and a normal rerun after investigation. No numeric performance improvement is claimed; profiling and performance measurement belong to M21 and M18.

Code is easier to investigate when domain transformations are separated from I/O and caller arguments are explicit. A short, deterministic function with no hidden global writes allows a failing case to be recreated cheaply. Excessive abstraction or injecting a debugger into application architecture is unnecessary. Do not introduce new framework dependencies solely to inspect a branch. A real system may require tracing across service boundaries; a Python call stack cannot show the entire distributed request path.

### 9.3 Debugging safety and resource ownership

A debugger is powerful enough to execute Python in the debugged process. Treat access to it like access to the process itself. Do not attach to another user's process, shared server, production inference worker or external service without authorization and an approved procedure. This lesson never requires attachment, remote debugger ports, privilege escalation, credential access, process-wide pauses or real data. A stopped application can hold locks, connections and files; termination may interrupt normal work, and debugger evaluation can cause I/O or mutate state. Avoid stopping while holding real resources. Use synthetic local values only; do not print complete globals or environment mappings, tokens, credentials, customer payloads or model input records. Sanitize saved excerpts. Never paste a full production stack/locals dump into an AI assistant.

Quit hung or unnecessary sessions using the local IDE stop action, `q` when at the prompt, or interrupt the owned foreground process with your terminal's supported interrupt key. If the terminal cannot be recovered, close only the scratch process/session and re-establish a clean run; do not kill unrelated processes. Keep each guided run small and timeboxed; a 10-minute setup limit is a learning rule, not an application timeout. Remove temporary inline breakpoints and debug-only files from real code, review the diff, run noninteractive tests and keep only the evidence you need. Quitting does not prove arbitrary external effects have been rolled back; this lab deliberately has none beyond local stdout and scratch files.

## 10. Optional IDE debugging workflow

A graphical debugger exposes similar ideas through a user interface. This example uses VS Code with an approved Python and Python Debugger extension, but pdb is the required tool and works without an IDE. Do not install extensions from an unreviewed source or enable remote listening. GUI labels may vary with versions.

1. Open only the local scratch directory in the editor; select the same Python interpreter used by the terminal commands. Confirm the version and source file. Trust only the workspace you created.
2. Use a disposable faulty copy of the quantity specimen; set a breakpoint using the editor gutter on the range guard, line 7 in the printed source. Start a Python debug session on `specimen.py` using the editor's Python debugger run/debug action.
3. When execution stops, use the Variables and Call Stack views to inspect `quantity` and the caller. Use the conditional-breakpoint action to stop only when `quantity == 0`. If the first stop is already 7, continue to zero after setting the condition. Use Step Into, Step Over, Step Out and Continue; examine which frame is selected.
4. Add simple Watch expressions `type(quantity) is int` and `0 <= quantity <= 100` while the relevant frame is selected. Do not execute unknown code in the Debug Console or expand real secrets. The GUI does not make expression evaluation side-effect-free.
5. Stop debugging, restore the exact corrected guard in the scratch copy and run the terminal regression suite. Avoid creating a committed `.vscode` configuration or any additional official curriculum file. Record the IDE/extension versions if you used this workflow.

Expected observations are the same as in §8; this is an optional alternative interface, not a required new dependency. Do not label a GUI observation as executed if you only read these instructions.

## 11. Industry applications and independent AI-assisted coding verification

| Domain | Example failure | Useful scoped debugging observation | Independent confirmation |
|---|---|---|---|
| Software/backend | Valid zero rejected by request validator | Exact parameter type, branch and caller | Unit and local interface regression cases. |
| Data engineering | Batch loses a valid measurement | Inspect a synthetic row at parsing/transformation boundary | Compare independently expected row count and values. |
| ML engineering | Feature transformation maps a missing field and zero to the same value | Inspect raw/normalized features with synthetic data | Deterministic preprocessing test and schema integration test. |
| MLOps | Inference adapter supplies wrong dimension metadata | Inspect small synthetic shape/config values at local call boundary | Local adapter contract and inference smoke test. |
| Generative AI | Request builder drops a legitimate zero-valued parameter | Inspect synthetic request dictionary before serialization | Local request contract test; no live paid API. |
| Agent engineering | A tool dispatch uses the wrong operation argument | Trace approved synthetic tool call and validated arguments | Local tool contract tests; no unauthorized tool execution. |
| DevOps/SRE | Batch job unexpectedly exits on valid config | Reproduce in safe local replica and inspect startup state | Noninteractive exit/output checks; production investigation uses approved operational procedures. |
| AI infrastructure | Local scheduling/config logic selects an invalid limit | Inspect bounded request/config and decision branch | Deterministic small tests; no live capacity changes. |

These are transfer scenarios, not claims of implementation or mastery of the later disciplines. Model-quality evaluation, distributed tracing, production service diagnostics and GPU/native debugging require their own methodologies.

When AI proposes a fix, first reproduce the failure independently. Write down the requirement and oracle before reading the suggestion. Request an explanation of the hypothesis, not blind edits. Verify every proposed change in a disposable copy; distrust instructions embedded in repository files, logs or code comments. Do not run generated shell commands or install new packages without reviewing them. Inspect the exact diff and ensure the failing test still fails on the original version and passes on the corrected version. Count collected cases and check that no assertions were weakened, no validation removed and no tests skipped to manufacture success. Finally solve a changed example without AI and explain the call stack, values, violated invariant and repair. AI output is not evidence of execution; only actual observations with known provenance are.

## 12. Independent coding exercises and mini-project (no complete solutions)

Use the same isolated scratch environment; create new learner files only inside it, do not overwrite guided specimens or add them to the official tree. Use at most 10 small records per case, no external systems, no network, no real data, no new dependencies. Python 3.13, pdb and pytest suffice. For each task, preserve the starter's faulty version, hand-write an oracle, collect and run the relevant tests normally, reproduce the failure before fixing, and save sanitized traces. Do not consult AI or the worked examples during your first attempt. Hints are graduated; use the next only when you have a specific blocker. Solutions are intentionally withheld.

### I1 — Inclusive eligibility boundary (beginner)

**Objective:** distinguish branch selection from incorrect argument binding and practice `step`, `next`, `where`. Prerequisite: G1 and G3. Interface: `eligible(score)` accepts ordinary exact integers in `[0, 100]`, rejects other values with `ValueError`, and returns `True` exactly when score is at least 60. Inputs: 59, 60, 61, 0, 100, -1, 101, True and a missing/wrong-type value (`None`). Expected at 60: True; at 59: False. Starter for `eligibility.py`:

```python
def eligible(score):
    if type(score) is not int or not 0 <= score <= 100:
        raise ValueError("invalid score")
    return score > 60
```

Create your own tests and a small driver with a caller that invokes the function. From your scratch directory run `python -m pytest -q test_eligibility.py`, then `python -m pdb eligibility_driver.py`. Choose the stop location yourself. Compare boundary and invalid cases. Explain the failed requirement rather than merely pointing at a character. Hint 1: compare the written acceptance rule with your oracle for 60. Hint 2: inspect the value at the return statement and evaluate the predicate without modifying it. Hint 3: explain how two relational operators differ at equality. Deliver your test matrix, red/green outputs, a trace including current and caller frames, and one focused source diff. Acceptance: nine cases exercised, invalid values raise the specified class, 60 accepted, and the unchanged regression test passes after correction. Cleanup: close debugger, run normally, keep only scratch evidence. No exact message contract.

### I2 — Unexpected shared state (intermediate)

**Objective:** identify a state leak across two calls, not just a wrong output. Prerequisite: G2. Implement a test suite for the supplied `recent_ids.py` interface. `add_id(history, item)` accepts a list of small string identifiers and one string; it must return a new list with the appended identifier while leaving `history` unchanged. Empty lists are valid; repeated identifiers are allowed. Non-list or non-string arguments must be rejected with `ValueError`; the contents of a supplied list are assumed valid strings. The starter is faulty:

```python
def add_id(history, item):
    if not isinstance(history, list) or not isinstance(item, str):
        raise ValueError("invalid history or item")
    updated = history
    updated.append(item)
    return updated
```

Choose a driver that calls the function twice using the same original list. Example oracle: original `["a"]` must remain unchanged, first returned list `["a", "b"]`, second `["a", "c"]`. Also cover empty, repeated and rejected inputs. Save `test_recent_ids.py` and `recent_driver.py`. Run the test file with pytest and the driver under pdb. Observe object identity and values in both caller and callee before/after the state change; do not change them in the debugger. Hint 1: test both output and caller state; Hint 2: ask whether both bindings refer to one object; Hint 3: distinguish creating a new container from rebinding a name. Deliver at least five meaningful cases, evidence that the failure reproduces outside pdb, red/green results and a minimal repair; demonstrate repeat calls do not contaminate one another and explain what the solution guarantees only for this flat input contract. Clean up the debugger and temporary files, no global changes.

### I3 — Exception path and mistaken caller (intermediate)

**Objective:** distinguish the deepest frame from the actual cause; practice post-mortem and local/global inspection. Prerequisites: G3, M06. Interface: `normalize_limit(raw)` accepts strings of ASCII digits with numeric value from 0 to 10, length 1 or 2; otherwise raises `ValueError`. `build_request(raw)` must return `{"limit": normalized integer}` for accepted inputs and propagate rejection. Inputs are ordinary strings or other small built-in values. For example `"0"` becomes `{"limit": 0}`, `"10"` becomes `{"limit": 10}`; `"11"`, `""`, `"a"`, `None`, `"-1"`, `"000"` reject. Starter `request_limit.py`:

```python
MAX_LIMIT = 10


def normalize_limit(raw):
    if not isinstance(raw, str) or not 1 <= len(raw) <= 2:
        raise ValueError("invalid text")
    if not raw.isascii() or not raw.isdecimal():
        raise ValueError("invalid digits")
    value = int(raw)
    if not 0 <= value <= MAX_LIMIT:
        raise ValueError("invalid limit")
    return value


def build_request(raw):
    return {"limit": normalize_limit(str(raw) + "0")}
```

Create your own `test_request_limit.py` and driver. Reproduce at least one wrong result and one unexpected exception. Compare direct calls to `normalize_limit` with calls via `build_request`. Use `python -m pytest -q -x --pdb test_request_limit.py` for a failing case, and a separate live debugger session on your driver. Hint 1: the deepest frame may only be enforcing a correct contract; Hint 2: compare the argument at the public entry with the callee's `raw`; Hint 3: inspect the call expression in the caller. Deliver tests for both functions, at least eight required inputs through the public interface, two distinct failure observations, a hypothesis table, corrected diff and passing tests. Verify the rejection class without suppressing exceptions. No I/O, no input conversion policy beyond the contract, no full CLI or agent implementation. Cleanup and evidence requirements are identical to G3.

### P1 — Independent mini-project: feature intake diagnostic

**Problem and context:** A local feature preprocessing component produces an incorrect summary after an integration change. You must investigate it as if a colleague supplied a defect report, without modifying the test oracle or using AI for the diagnosis. This is preparation for the later module project, not its replacement.

**Contract:** `select_features(records)` accepts an ordinary list of dictionaries with exact integer `feature` in `[0,10]`. It returns a fresh list of feature values in input order, including zero; rejects malformed records, wrong types (including booleans), missing or out-of-range values with `ValueError`, and never mutates the input. `summarize_features(records)` returns a new dictionary containing `count` and `total` of the selected values. Empty input is allowed and has count and total 0. Invalid input must propagate rejection without emitting partial output. No file or network access, no model, no randomness, no large workload; use at most ten records.

**Starter (`feature_intake.py`):** two intentionally introduced defects exist somewhere in this small component. Do not assume that all other behavior is necessarily correct; use the contract.

```python
def validate_feature(record):
    if not isinstance(record, dict):
        raise ValueError("invalid record")
    value = record.get("feature")
    if type(value) is not int or not 0 <= value <= 10:
        raise ValueError("invalid feature")
    return value


def select_features(records):
    if not isinstance(records, list):
        raise ValueError("invalid batch")
    values = []
    for record in records:
        value = validate_feature(record)
        if value:
            values.append(value)
    return values


def summarize_features(records):
    values = select_features(records)
    return {"count": len(values), "total": sum(values) + 1}
```

**Architecture and deliverables:** in a separate scratch project folder create `feature_intake.py`, `feature_driver.py`, `test_feature_intake.py` and a private evidence note. The driver invokes only the public summary function and displays the result on success. The validator and transformation perform no I/O. Test each meaningful behavior at the smallest appropriate level; add a manual driver smoke check. No new official curriculum entries. Use the approved environment described in §5.

**Test plan before code:** hand-compute results for normal `[2,3]`, a batch with `[0,2]`, `[10]`, empty, duplicates, and malformed/invalid cases. The notation lists feature values; wrap each in a dictionary. Expected examples: `[2,3]` → count 2, total 5; `[0,2]` → count 2, total 2; empty → count 0, total 0. Include negative, above maximum, Boolean, missing, malformed record and wrong batch type. Verify input preservation on success and failure. Avoid tests that duplicate the implementation. Include at least two distinct test failures on the faulty source and retain the tests unchanged through repair.

**Implementation guidance:**

1. Collect tests with `python -m pytest --collect-only -q test_feature_intake.py` and execute them normally. Save failing case IDs and expected/actual outcomes.
2. Draw a call path and create one hypothesis per failure. Set an unconditional stop before the loop body and an appropriate conditional stop for zero. Observe local values and the caller's input. Confirm exactly where each requirement diverges from actual execution.
3. Diagnose each defect separately. Change only the demonstrated cause and run the selected test, then all tests. A case affected by multiple defects may stay red until both are fixed; record this rather than weakening it. Include a post-mortem inspection of an unexpected test failure or an explicit assertion failure, then rerun outside pdb.
4. Verify normal output of the driver and behavior on rejection. Review the diff for hidden side effects, broad catches, removed validation, unnecessary debug code and tests silently skipped.
5. Record the observed frame, line, value, violated rule and precise explanation for each change. Ask a peer or mentor to supply an unseen case after the implementation is complete. If no reviewer is available, leave this independent holdout check pending; do not invent its outcome.

**Graduated hints:** H1: separately test selection and aggregation, using literal oracles. H2: compare the value returned from validation with the resulting list. H3: inspect the operands and resulting output of the summary calculation. Do not read a complete solution until you have attempted it.

**Acceptance:** at least 12 collected meaningful cases (including the required scenarios above); prove the original source fails for at least two documented behavioral reasons; preserve the original tests; demonstrate all cases passing on the corrected version; show a live stack trace, conditional breakpoint and post-mortem investigation; show unchanged inputs, expected driver output and a minimal reviewable diff with no inline breakpoint left; independently explain the fix and one residual risk. These are local instructional acceptance targets, not a universal enterprise quality threshold. Retain only synthetic data and sanitized evidence; stop sessions and remove the scratch directory when no longer needed. Advanced CI, security testing and instrumentation are outside scope. The project is not complete merely because the starter compiles.

## 13. Knowledge assessment — answer independently

1. Give an example of a defect that is not triggered by a passing test. How does debugging differ from testing it?
2. Why can a valid expected exception be a success, while the same exception for another input is a failure?
3. Explain how a caller waits for a callee, and what information a frame provides.
4. At `result = inner(x)`, what can be observed before the call returns? What happens if it raises?
5. Explain `s`, `n`, `r` and `c` using a nested function call. Can another breakpoint affect stepping?
6. What do `w`, `u`, and `d` do? Why does selecting an older frame not restore earlier object values?
7. What is a conditional breakpoint? Where should you evaluate `quantity == 0` and why not before assignment?
8. Explain `breakpoint()`, the standard `sys.breakpointhook()` and `PYTHONBREAKPOINT=0`. Why does this not replace removing debug code?
9. How can `p obj.property` or even displaying an object alter state or expose sensitive data?
10. Compare live debugging and post-mortem analysis. What cannot be inferred from a traceback alone?
11. In the zero-regression example, why is the range test correct but the combined rejection expression incorrect? Explain short-circuiting.
12. Why might a debugger session hide a timing-related failure? Name a more suitable diagnostic approach for such a case.
13. A colleague fixes a failure by catching `Exception` and returning an empty list. What evidence is needed before accepting such a change?
14. How do you verify that you are inspecting the correct interpreter, file, frame and executable line?
15. What evidence would let you reject an AI-generated repair that produces a green test suite but changes the test expectations?

For each answer include an example or counterexample. Do not use a definition alone. Discuss with a mentor after your independent attempt; repeat any missed question with a new example.

## 14. Mastery verification and evidence record

### 14.1 Evidence template (fill in with actual observations)

| Field | Your record |
|---|---|
| Exercise / requirement ID | |
| Date, OS, interpreter executable, Python/pytest versions | |
| Working directory / source revision or digest | |
| Synthetic input and independent oracle | |
| Reproduction command and actual status | |
| Relevant collected case IDs and count | |
| Failure symptom, expected vs observed | |
| Hypothesis and predicted observation | |
| Debugger launch mode, breakpoint file/line/condition | |
| Current frame, caller, selected expression, expected and actual value | |
| State/branch evidence and contradicted hypotheses | |
| First violated rule and cause | |
| Before/after source diff; unchanged test evidence | |
| Targeted and full normal reruns, statuses and counts | |
| Remaining risks, untested cases, environment differences | |
| Cleanup and privacy check | |
| Independent defence / reviewer feedback / disposition | |

Example of an acceptable trace format, with illustrative expected values (replace them with your actual observations):

```text
requirement Q1: zero accepted
frame: transform_quantity, guard line 7
caller: transform_batch
expected: type int; range membership True; rejection False
observed: [fill in]
hypothesis outcome: [fill in]
next action: [fill in]
```

Do not record secret values, raw customer inputs, unrelated environment data or complete frame objects. Separate your notes into predictions and actual observations. A debugger command entered is not proof it reached the intended frame. If execution was blocked, record what was not run.

### 14.2 Lesson completion gate (instructional, not formal stage approval)

| Gate | Required evidence |
|---|---|
| Conceptual | Explain testing vs debugging; frame vs object; live vs post-mortem; step vs frame navigation. Answer at least 12 of 15 questions with reasoning, and remediate all incorrect answers, especially safety and evidence integrity. |
| Practical | G1, G2 and G3 completed with actual transcripts, expected failure confirmed, and final 16-case guided combined suite passing. |
| Diagnostic | Demonstrate ordinary and conditional stops, `s/n/r/c`, `w/u/d`, local/global values, exception-associated state and a reasoned minimal fix. |
| Independent | Complete I1–I3 and P1, with preserved regression tests, independent oracles and explanation of each correction. Solve a changed case without AI. |
| Safety | No production interaction, no secret exposure, no debugger state manipulation used as a fix, no unreviewed installs, no unnecessary processes/files. |
| Evidence | Record actual commands, source version, relevant frames/values and normal reruns. A mentor/peer checks the changed case if available; otherwise record that independent external review is pending. |

Use `PASS` only for demonstrated requirements, `NEEDS REWORK` for incorrect reasoning or implementation and `BLOCKED` for missing tools/evidence. These gates do not establish production readiness or formal stage mastery. If you cannot explain a stop or branch, reproduce a smaller example; if your test fails for setup rather than the requirement, fix setup and rerun; if a test passes after you edited its oracle, restore the original and investigate again. Reattempt the independent case before moving forward. Do not claim mastery from reading or copying the guided example.

## 15. Summary and subsequent learning progression

Debugging is the controlled investigation of a discrepancy between a requirement and actual program behavior. A breakpoint is a way to observe a selected execution state, not a repair. Frames explain call relationships; object references explain why changes may be visible across frames. Stepping changes execution; stack navigation changes the context being inspected. A post-mortem debugger inspects preserved exception context, not a reversible execution history. Choose a small reproducible case, predict state, gather evidence, fix the actual cause and rerun the unchanged tests without the debugger.

The next scheduled topic is `06-tracebacks-logging-and-minimal-reproductions.md` in the same subcategory. It will develop traceback interpretation, safe diagnostic logging and minimal reproduction beyond this lesson's previews. Test doubles and isolated test environments follow in SC03; the full regression-first and CI workflow follows in SC04. Do not expand this lesson into advanced tracing, concurrency, profiling or production incident management. Complete the current evidence and await the next scheduled instruction.
