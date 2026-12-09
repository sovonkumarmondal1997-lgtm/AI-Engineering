# 01 — Python Files, Interpreter, REPL and Indentation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC01-Interpreter-Syntax-Variables-and-Console-IO/`  
**Level:** Beginner | **Mode:** Local, hands-on, standard Python 3

## 1. Purpose and learning objectives

In Module 01 you learned to describe computation, specify an algorithm, predict its output and trace it on paper. This lesson turns those designs into executable Python programs. It establishes the workflow you will use throughout the curriculum: write, predict, execute, inspect, correct and reproduce.

After studying this lesson, you should be able to:

- Distinguish source code, the Python language, an interpreter, a terminal, a shell, an editor and a running process.
- Start a Python interactive session, execute expressions and statements, and leave the session.
- Create a plain-text `.py` file and execute it from a terminal using the intended interpreter.
- Explain why a bare expression may display a result in the REPL but not in a script.
- Explain how indentation determines statement grouping; distinguish syntax rules from style conventions.
- Diagnose a missing indent, unexpected indent, inconsistent dedent and a mixed-whitespace error.
- Reproduce a small program in a fresh process and retain independently derived expected results alongside actual observations.

### 1.1 Prerequisite check

Recall Module 01's expressions, statements, input–process–output (IPO), sequence and selection, dry runs and debugging by tracing. From Computer Fundamentals, recall files and extensions, working directories, terminal versus shell, processes, RAM and CPU instruction execution.

Without using AI, calculate `2 + 3`, describe which step produces an output, and explain how to locate a saved file. If you cannot, revisit those owning lessons before proceeding. You do not need to know functions, package management, virtual environments, or complete control-flow syntax yet.

**Study order:** Read the mechanism → predict every example → run it → compare actual and expected behavior → explain discrepancies → complete the independent tasks → pass the mastery check.

## 2. The execution environment

| Term | Meaning |
|---|---|
| Python | A programming language: rules for writing programs and their meaning. |
| Source code | Human-readable instructions written in that language. |
| Source file | A saved text file containing source code, commonly ending in `.py`. |
| Interpreter | Software that executes Python programs. CPython is the reference implementation commonly installed as Python. |
| Terminal | An interface that displays textual input and output. |
| Shell | A program such as Bash or PowerShell that interprets operating-system commands and starts other programs. |
| Editor | A tool for creating or modifying text files. |
| Process | A running instance of a program, managed by the operating system. |
| REPL | Read–Evaluate–Print Loop: an interactive environment for trying Python input. |
| Script | Source code intended to be executed as a program. |
| Syntax | The rules that determine valid program structure. |
| Suite | A group of statements controlled by a compound statement's clause, such as the body of an `if`. |

An editor saves text; saving alone does not run a program. The terminal presents the shell, and the shell can launch Python. An IDE may combine these tools into one window, but the underlying responsibilities remain distinct.

### 2.1 How source code becomes behavior

For a normal CPython script, a simplified conceptual model is:

```text
Editor -> saved .py file (storage)
                 |
Shell launches CPython process
                 |
        Read and decode source
                 |
       Tokenize and parse syntax
                 |
       Compile to code/bytecode
                 |
       Execute in CPython runtime
                 |
         Output / error / exit
```

The tokenizer identifies language elements such as names, operators, and indentation boundaries. The parser checks their grammatical arrangement. CPython compiles valid code into code objects containing bytecode, and its execution engine carries out operations. The OS supplies process resources and schedules execution on the CPU.

Python source is not directly the CPU's machine instruction stream. CPython's bytecode mechanism is an implementation detail, not a requirement that all Python implementations execute identically internally. The diagram is a teaching model; it omits imports, runtime optimization and other details. You do not need to inspect bytecode in this lesson.

In ordinary non-interactive CPython script execution, the source file is parsed before its top-level statements run. A syntax error later in the same file can therefore prevent an earlier `print()` from running. A runtime error, in contrast, can occur after earlier statements have already executed.

## 3. Prepare a safe local workspace

Use an already installed, supported Python 3 interpreter. This curriculum uses Python 3.12 semantics as a teaching baseline. The examples require only basic Python 3 features. Record your actual interpreter version; do not assume the system's `python` command points to the desired installation.

1. Create a new disposable folder named `python-core-lab-01` using your file manager.
2. Open that folder in a plain-text code editor and open a terminal in the same folder.
3. Set the editor to UTF-8, spaces rather than tabs, and four spaces per indent. Enable visible whitespace if available.
4. Verify that you are in the intended folder using the commands below. Do not run commands in a system or production directory.

| Task | Linux/macOS (shell) | Windows (PowerShell) |
|---|---|---|
| Show current directory | `pwd` | `Get-Location` |
| List files | `ls` | `Get-ChildItem` |
| Check interpreter | `python3 --version` | `py -3 --version` |
| Start interactive Python | `python3` | `py -3` |
| Run a file | `python3 first_program.py` | `py -3 first_program.py` |

If a different command, such as `python`, is configured on your computer, verify it with `python --version` and use it consistently in place of the commands above. The Windows `py` launcher is not present on every installation. If none of the commands works, stop and use the official Python installation guidance for your OS; do not download arbitrary executables or modify system Python. Installation guidance: https://www.python.org/downloads/.

In this lesson, examples use `python3` for terminal commands; substitute your verified equivalent on Windows. Shell prompt symbols and Python prompt symbols are not part of the commands you type.

Optional diagnostic, to run at the Python prompt:

```pycon
>>> import sys
>>> print(sys.executable)
```

The output is the executable path on your machine, not a universal string. `import sys` makes interpreter information accessible; importing modules is taught later. Record the path privately or redact personal directory names before sharing evidence.

**Safety boundary:** Use synthetic examples only, no secrets, real customer data, external services, administrator privileges or third-party dependencies. Inspect any source before execution. Keep each negative test in a separate temporary file and remove only your own lab artifacts after saving evidence.

## 4. Working with the REPL

### 4.1 Read, evaluate, print, repeat

Start Python from the shell. You should see a version banner and typically the primary prompt `>>>`. The banner and prompt details vary with the installation.

Predict the outputs before typing the following inputs. Here and below, `pycon` blocks are illustrative transcripts; do not type `>>>`, `...` or the displayed result lines.

```pycon
>>> 2 + 3
5
>>> print(2 + 3)
5
>>> total = 2 + 3
>>> total
5
>>> print(total)
5
```

The expression `2 + 3` evaluates to the integer `5`. In the standard interactive interpreter a non-`None` expression result is displayed automatically using its representation. `print()` explicitly writes output (by default to standard output) and returns `None`, so it does not produce a second automatic display. The assignment binds the name `total` to the result; the assignment itself displays nothing.

| Input | Operation | Display |
|---|---|---|
| `2 + 3` | Evaluate an expression | `5` |
| `print(2 + 3)` | Evaluate and explicitly print | `5` |
| `total = 2 + 3` | Bind a name | Nothing |
| `total` | Look up name and display value | `5` |

The REPL retains bindings during that session. Exit by entering `quit()` at the standard interactive prompt, then launch Python again. A fresh ordinary session does not inherit the prior session's `total`. An IDE or notebook may maintain a separate persistent kernel; do not confuse that with a fresh shell-launched process.

### 4.2 Multi-line input

A secondary prompt, typically `...`, indicates that additional input is needed. For a compound statement in the standard interactive interpreter, finish with an empty line.

```pycon
>>> if True:
...     print("Inside")
...
Inside
```

Here `True` represents an always-true condition. `if` performs selection, which you already know conceptually from Module 01. Detailed conditional logic belongs to Module 03. If your editor or REPL automatically inserts spaces, do not add a second indent unintentionally. If stuck in an incomplete statement, `Ctrl+C` usually interrupts the input; the prompt should return. For a normal exit use `quit()`.

## 5. Working with Python files

### 5.1 Your first saved program

In your lab folder, save the following code as `first_program.py` (not `first_program.py.txt`). Use plain text, not a word processor.

```python
print(2 + 3)
```

From the shell, in the directory where you saved it, run:

```bash
python3 first_program.py
```

Expected standard output:

```text
5
```

Run it twice. Each invocation normally starts a separate process; the script is read from the saved file. Check that unsaved editor changes are not being mistaken for file contents.

### 5.2 Interactive display versus explicit output

Save `expression_only.py` with:

```python
2 + 3
```

Run `python3 expression_only.py`. Expected: successful completion with no output. A bare expression is valid script syntax, but the script does not display its value automatically.

Save `explicit_output.py` with:

```python
total = 2 + 3
print(total)
```

Run `python3 explicit_output.py`. Expected output:

```text
5
```

| REPL | Script |
|---|---|
| Executes submitted interactive input | Executes saved source in a fresh invocation |
| Displays non-`None` expression results | Normally requires explicit output |
| Useful for investigating a small idea | Useful for repeatable, reviewable programs |
| Session state can affect results | Starts with a new process's state |
| Easy to forget the sequence of experiments | Source can be saved and reviewed |

Scripts can still depend on files, environment settings or external systems; a fresh process alone does not guarantee reproducibility. Here the examples use only fixed local values, so those dependencies are deliberately absent.

## 6. Syntax, code blocks and indentation

Python's grammar defines which sequences of tokens are valid. For the examples here:

- `print(5)` is a call expression used as a statement; the parentheses enclose its argument.
- `"Inside"` is a string literal; the quotes delimit the text.
- `if True:` introduces a conditional clause; the colon is required.
- Its multi-line suite must be indented relative to the header.

A statement performs an action, whereas an expression produces a value when evaluated. A compound statement contains or controls other statements. Do not confuse indentation with decoration: moving a statement into or out of a suite can change its behavior.

### 6.1 One block, then an unindented statement

Save as `block_demo.py`.

```python
print("Start")
if True:
    print("Inside A")
    print("Inside B")
print("End")
```

Expected output:

```text
Start
Inside A
Inside B
End
```

```text
Indent level 0   print("Start")
Indent level 0   if True:
Indent level 1       print("Inside A")
Indent level 1       print("Inside B")
Indent level 0   print("End")
```

Both indented statements belong to the `if` suite. Returning to the outer indentation level ends the suite.

### 6.2 Valid code can have incorrect behavior

Save as `skip_demo.py`.

```python
print("Start")
if False:
    print("Inside A")
    print("Inside B")
print("End")
```

Expected output:

```text
Start
End
```

Trace:

| Step | Condition or action | Effect |
|---|---|---|
| 1 | Print `Start` | First output |
| 2 | Evaluate `False` | Skip suite |
| 3 | Print `End` | Final output |

If the requirement is to always print `End`, indenting the last statement inside the suite is a logic defect. It may run without an exception but fail the requirement. Testing only `True` would not expose that defect.

### 6.3 Nested blocks

Save as `nested_demo.py`.

```python
if True:
    print("Outer")
    if False:
        print("Inner")
    print("Outer again")
print("Done")
```

Expected:

```text
Outer
Outer again
Done
```

The inner statement at eight spaces belongs to the inner `if`. The next statement at four spaces belongs to the outer suite, and the final statement belongs to neither.

Conceptually Python tracks active indentation levels, like a stack of bookmarks: start at 0; enter 4; enter 8; return to 4; return to 0. For these logical lines the lexer emits indentation and dedentation markers when the levels change. A dedent must return to an active earlier level. The parser uses these markers to interpret the suites.

### 6.4 Language rules versus professional style

| Rule or convention | Classification |
|---|---|
| A multi-line suite has greater indentation than its header | Syntax requirement |
| Statements at the same level of a suite align | Syntax requirement |
| Dedents return to an existing enclosing indentation level | Syntax requirement |
| Four spaces per indentation level | Standard style recommendation |
| Prefer spaces; avoid mixing tabs and spaces | Style and reliability recommendation |
| One statement per line, clear multiline suites | Readability recommendation |

Two-space indentation can be syntactically valid if used consistently. Do not adopt it for this curriculum. Python permits certain simple one-line suites, such as `if True: print("Hi")`, but prefer the clear multi-line form. Empty suites are not valid; the placeholder statement `pass` is useful later.

Tabs can render at different widths in editors. Python interprets indentation tabs using eight-column stops; ambiguous mixtures can cause `TabError`. Do not assume the editor's visible column equals the interpreter's interpretation.

Not every indented physical line creates a suite. For example, a parenthesized expression can span multiple lines:

```python
print(
    2 + 3
)
```

Expected output: `5`. The inner indentation here is formatting for a continued expression, not a conditional block. A blank line in a saved file also does not automatically end a suite, unlike submitting a blank line to finish a compound statement in the standard REPL.

## 7. Guided debugging lab

Create separate files for each example. The intentionally invalid examples are **negative tests**, not code to copy into working programs. Predict whether any output will occur, then execute each file separately.

### 7.1 Missing required indentation

`missing_indent.py` (intentionally invalid):

```python
print("Start")
if True:
print("Inside")
```

Expected: `IndentationError`, no standard output from the script. CPython rejects the file before executing the initial print. Repair:

```python
print("Start")
if True:
    print("Inside")
```

Expected: `Start` followed by `Inside`, on separate lines.

### 7.2 Unexpected indentation

`unexpected_indent.py` (intentionally invalid):

```python
print("Start")
    print("End")
```

Expected: `IndentationError`. The second line is indented without an enclosing suite. Remove the leading spaces from that line. Both lines should print in order.

### 7.3 Invalid dedent

`bad_dedent.py` (intentionally invalid):

```python
if True:
    print("Inside")
  print("End")
```

Expected: `IndentationError`. Two spaces do not match either active level (0 or 4). If `End` should be outside the suite, align it with `if`.

### 7.4 Missing colon

`missing_colon.py` (intentionally invalid):

```python
if True
    print("Inside")
```

Expected: `SyntaxError`. Add the colon to the header and run again. Exact diagnostic wording, caret placement and paths can vary by interpreter version.

### 7.5 Tab/space conflict

In a separate `mixed_indent.py`, type `if True:` on line 1. On line 2 insert **one actual tab** before `print("A")`; on line 3 insert **eight actual spaces** before `print("B")`. Disable auto-conversion temporarily for this negative test only. Do not type the literal characters `\t`.

Expected in CPython: `TabError` (a kind of `IndentationError`, itself a kind of `SyntaxError`). Replace the leading whitespace of both body lines with four spaces and run again. Expected `A` and `B` on separate lines. Restore editor settings. If your editor silently converts tabs, record that the negative case was not reproduced; do not claim it passed.

### 7.6 Debugging workflow

1. Identify the execution environment: shell or Python prompt? Correct file and interpreter?
2. Read the error type, file name and reported line. Check preceding lines if the reported location is only where parsing failed.
3. Predict which statement grouping was intended.
4. Reveal whitespace; inspect the header's colon and consistent indentation.
5. Change one cause at a time. Save and rerun.
6. Compare the complete output against the written expectation; do not change the expected output simply to match a bug.

| Symptom | Likely explanation | First check |
|---|---|---|
| Shell cannot find `python3` | Interpreter command unavailable | Version command / configured launcher |
| Python cannot open a file | Wrong directory, name or extension | List the actual files |
| `>>>` appears unexpectedly | You entered the REPL | Exit before issuing shell commands |
| `...` persists | Incomplete interactive input | Finish the statement; empty line for a suite |
| Script runs but shows nothing | Expression without explicit output, or skipped suite | Trace the statement and condition |
| Output is wrong but no exception | Logic defect | Compare trace with requirements |

A syntax problem is a failure to form valid code. A runtime problem occurs while executing valid code (e.g. `print(1 / 0)` raises `ZeroDivisionError`). A logic problem is a valid execution that fails the intended requirement. In a throwaway REPL, compare these three classes; exception handling belongs to a later module.

## 8. Practical exercises

### Exercise A — Guided: reproducible batch check

**Difficulty:** Beginner. **Objective:** Move from a paper algorithm to a saved script and verify output in a new process.

**Problem:** A tiny synthetic batch report counts two groups of records. Group sizes are 2 and 3. Display their sum. There is no interactive input, file input or network call.

**IPO:** fixed counts → add → print total. **Preconditions:** counts are small nonnegative integers. **Postcondition:** one line containing the arithmetic sum. The program uses literals supplied by the learner; validation of external input is not in scope.

Pseudocode:

```text
Set first count to 2
Set second count to 3
Calculate their sum
Display the sum
```

Implementation (`batch_count.py`):

```python
first_count = 2
second_count = 3
print(first_count + second_count)
```

Before running, write the expected output for each case. Change the literals, save, run, and record the actual output.

| Case | First count | Second count | Expected output |
|---|---:|---:|---:|
| Normal | 2 | 3 | `5` |
| One empty group | 0 | 3 | `3` |
| Both groups empty | 0 | 0 | `0` |
| Variation | 7 | 4 | `11` |

No loops or growing inputs are needed. A handful of fixed-size integer operations suffice; formal complexity analysis is deferred. Do not interpret this exercise as a benchmark.

**Acceptance:** each run matches its independently derived arithmetic result; the script is readable, uses four-space indentation where applicable, and can be run again from the saved file.

### Exercise B — Independent: conditional report boundary

**Difficulty:** Beginner to intermediate within this lesson. **Prerequisites:** Sections 4–7. Do not ask AI for a solution.

Create `report_boundary.py`. It must print `Report started` and `Report finished` on every successful run. Between them, print `Review required` only when a fixed condition is true. Use a literal `True` or `False` condition, not console input or a function.

Write the two expected complete output sequences by hand before implementing.

| Case | Condition | Required output lines in order |
|---|---|---|
| Enabled | `True` | `Report started`, `Review required`, `Report finished` |
| Disabled | `False` | `Report started`, `Report finished` |

**Hints (use only if stuck):** (1) Translate the requirement into sequence plus selection. (2) The conditional suite contains only the optional message. (3) Revisit the indentation-level trace in Section 6 rather than copying a full solution.

**Negative test:** in a separate file, deliberately move the final message into the conditional suite. Show which case detects the defect. Repair it without changing the expected output. In another separate file, introduce a missing indentation error and repair that independently.

**Deliverables:** handwritten IPO and pseudocode; your saved script; expected and actual outputs for both cases; one negative-test diagnostic and one logic-defect comparison; corrected code; a short explanation of why the final message is outside the suite. No complete independent solution is provided here.

### Exercise C — Independent: REPL-to-script transfer

**Difficulty:** Beginner. Choose two small nonnegative counts different from Exercise A. In the REPL, first enter a bare addition expression, then an explicit `print()` of the same expression. Save two `.py` files, one for each variant. Before running, predict which will display text in script mode and calculate the sum yourself.

Run both files twice, each in a fresh invocation. Record the exact commands, results and whether each process succeeded. Then start a fresh REPL and explain why a name assigned in the previous session is not normally available. If you need a hint, revisit Section 4.1.

**Acceptance:** explain the distinction between evaluating and displaying a value, demonstrate repeatability, and show that the saved file contains only source code, not the transcript.

## 9. Engineering applications and trade-offs

| Context | Application |
|---|---|
| Software engineering | Save small reproductions of bugs instead of relying on interactive state. |
| Data engineering | Verify a transformation on synthetic records before writing a pipeline. |
| Backend engineering | Reproduce a calculation locally before integrating it into a service. |
| DevOps and MLOps | Record interpreter versions and exact commands so another engineer can repeat a diagnostic. |
| ML engineering | Move exploratory calculations into scripts that can be reviewed and rerun. |
| Generative AI and agent engineering | Inspect generated source and verify its behavior in a restricted environment before integrating it. |

The REPL reduces experimentation overhead; scripts improve reviewability and repeatability. Neither proves correctness. Use the REPL to explore and a saved program plus meaningful tests to verify. Do not add dependencies or a complex architecture to solve a five-line problem.

This lesson prepares the Module 02 calculator project by establishing the execution workflow. It also supports all ten stage-level repositories, beginning with the expense ledger. Do not build those repositories until their own learning prerequisites are met. Monetary precision, console input conversion, functions, exception handling, packaging, notebook workflows and CPython internals are addressed by later lessons and modules.

## 10. Independent evidence and mastery gate

Keep a private learning record. Expected outputs must be written **before** running; observations must come from actual runs, not copied from these examples.

| Evidence field | Your entry |
|---|---|
| Date and OS/shell | |
| Interpreter command and version | |
| Source file and exact invocation | |
| Input / fixed values / intended behavior | |
| Expected output or error type | |
| Actual output or error type | |
| Match? If not, cause and correction | |
| Independent or AI-assisted? | |
| Remaining limitation | |

You may use AI to request a conceptual hint after your first independent attempt. Do not execute unexplained generated commands, disclose local secrets, change expected outputs to conceal a defect, or count an AI-generated solution as independent mastery. Read and explain every line of any suggested change; reproduce the final result yourself.

### 10.1 Knowledge assessment — answer without looking back

1. How do a shell, interpreter and editor differ?
2. Why does an expression display a result interactively but not necessarily in a file?
3. Why can a syntax error on line three prevent a print on line one?
4. Is four-space indentation a language requirement or a style rule?
5. What is a suite and how is a nested suite ended?
6. How can indentation cause a logic error without causing an exception?
7. Why should a reproduction include the interpreter version and exact command?
8. What is the difference between a predicted result and observed execution evidence?

### 10.2 Completion criteria

- [ ] Explain the source-to-execution path in your own words, including the CPython-specific qualification.
- [ ] Demonstrate `print(2 + 3)` interactively and from a saved file.
- [ ] Independently reproduce the bare-expression versus explicit-output distinction.
- [ ] Diagnose a missing indent, unexpected indent and incorrect dedent; explain the mixed-whitespace case.
- [ ] Complete Exercises A, B and C with expected-versus-actual evidence, including both branches and a negative case.
- [ ] Demonstrate a new variation without AI and explain the outcome.
- [ ] Save only safe, synthetic lab evidence and restore editor settings.

If an item fails, revisit the relevant section, correct the issue and rerun the case. For a blocked environment, document the issue and complete the live exercise after it is resolved; reading alone is not a substitute. This is a lesson-level check, not the module or stage completion gate.

**Next topic:** `02-comments-naming-keywords-and-reading-syntax-errors.md` — comments, naming, keywords and systematic syntax diagnostics.
