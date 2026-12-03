# 12 — Syntax errors, runtime errors and system errors

**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Level:** Foundational | **Version:** v1.0

## 1. Lesson identity, prerequisites and learning objectives

A program can fail before it runs, while it starts, while it performs an operation, or even after apparently successful execution when someone checks its result. These failures are not interchangeable. A syntax correction cannot supply a missing native library; installing a package cannot repair an incorrect mathematical formula.

**Central question:** How can you locate the boundary at which a computation failed, interpret the available evidence and choose a safe, targeted diagnostic rather than guess at a repair?

This lesson integrates the translation model from lesson 03, interpreter and script execution from lesson 07, process startup from lesson 08, function calls and tracebacks from lesson 09, the external process contract from lesson 10, and dependencies from lesson 11. It also uses system calls from `08-Operating-Systems-and-Process-Management/` and file/path concepts from `10-Filesystems-Files-and-Data-Formats/`. Linking and loading from lessons 04–05 are recalled only to locate failure boundaries.

### 1.1 Readiness check

Explain each question before reading the rest of the lesson:

- What is the difference between translating source and executing the resulting representation?
- Can a Python process start successfully even though the script it reads is invalid?
- What is a traceback, and how does it relate to function invocations?
- How do stdout, stderr and exit status differ?
- How does a relative filename depend on the working directory?
- Why might a Python import succeed on one computer but fail on another?

If any answer is uncertain, revisit the associated lesson. You need only basic arithmetic, a text editor, the ability to run a trusted local script and a private workspace. No compiler, package installation, debugger, cloud service, elevated permissions or advanced Python programming is required.

### 1.2 Learning objectives

By the end you should be able to:

1. Distinguish source parsing/compilation, native linking, loading, execution, OS access and semantic correctness.
2. Explain why invalid syntax prevents ordinary execution of the invalid compiled block.
3. Recognize execution-time exceptions, including `ZeroDivisionError`, `ModuleNotFoundError` and `FileNotFoundError`.
4. Explain why an OS-originated problem can also be a runtime exception.
5. Read an error type, message, location, traceback and process status without confusing them with a verified root cause.
6. Identify an intentionally handled validation failure and a wrong result with exit status zero.
7. Reproduce a failure using the smallest relevant safe example and verify recovery without global changes.
8. Record observed, inferred and simulated evidence accurately.

### 1.3 Scope

Core depth: identify the phase, understand the mechanism, collect minimal evidence and suggest a first check. Recognition depth: error codes, exception handling, transient versus persistent failures and native build diagnostics. Defer comprehensive exception-handling design, debugging tools, distributed retry algorithms, resource exhaustion testing, native crash analysis and production incident management. This lesson does not teach general Python programming or require deliberately damaging an environment.

## 2. Fundamental mental model — success at one boundary is not success everywhere

Imagine a warehouse picking instruction. The instruction sheet may contain an unreadable sentence; a correctly written instruction might refer to a missing shelf; a worker might divide a quantity by zero; or the worker might complete the job but pick the wrong quantity. Each failure requires a different response. The analogy is limited: software translation and execution are formal processes, not human interpretation of intent.

### 2.1 The computation contract

A **contract** here means the expected behavior: given particular inputs and an appropriate environment, which outputs and completion conditions should occur? For this lesson the intended operation is integer addition. Given `7` and `5`, the expected result is `12`. A validation rule rejects a missing or invalid integer. An execution trace is evidence of what happened, not a replacement for the contract.

```text
                  EXPECTED CONTRACT
                    input: 7, 5
                    result: 12
                         |
                         v
  source --> translation --> prepared execution representation
                         |
                         v
                process / runtime execution
                         |
             +-----------+-----------+
             |                       |
             v                       v
         OS services              computation
          (as needed)                |
             +-----------+-----------+
                         v
          actual output / diagnostics / status
                         |
                         v
              compare with expected contract
```

This is a conceptual dependency diagram, not an exact chronological trace of every implementation. For example, launching CPython happens before CPython compiles the script, and the runtime can translate new source later. Native building generally precedes launching the resulting executable.

### 2.2 A classification map

| Failure boundary | What failed? | Typical clue | First question |
|---|---|---|---|
| Source parsing or compilation | Source cannot be accepted or translated | `SyntaxError`, compiler diagnostic | Is the exact source valid for this language and version? |
| Native linking | Required compiled definitions cannot be connected | Unresolved external symbol | Is the defining object/library included in the build? |
| Launch or loading | Executable/interpreter/library cannot be prepared | Missing executable, incompatible format, missing shared library | What artifact was actually launched, and which prerequisite failed? |
| Application execution | A valid operation encounters an exceptional condition | `ZeroDivisionError`, `TypeError` | Which input and operation produced the error? |
| Dependency resolution during execution | Required module or library cannot be found/initialized | `ModuleNotFoundError`, `ImportError` | Which dependency and which selected environment? |
| OS-backed operation | A requested filesystem or other system service fails | `FileNotFoundError`, `PermissionError` | Which operation and resource were requested? |
| Input validation | Application deliberately rejects an input | Expected diagnostic, explicit nonzero status | Does the input meet the documented contract? |
| Logic or semantic correctness | Computation completes but violates its intended behavior | Unexpected result, failed test | What should the result have been? |

These are diagnostic categories, not mutually exclusive exception types. An import may fail because a native library cannot load. A missing file is both a runtime exception and an OS-backed failure. A syntax error in a dynamically imported module may be encountered during the parent program's execution. Identify the specific operation and its enclosing phase rather than forcing every failure into one box.

### 2.3 Defect, error and failure

In ordinary engineering discussion, a defect is a flaw in code, assumptions or configuration; an error can describe an incorrect internal state or reported problem; a failure is a deviation from expected external behavior. Usage varies across disciplines. A missing input is not necessarily a defect in the program. A deliberately rejected bad argument is a failure to complete the requested calculation, but can be *correct* application behavior. Use the contract to decide.

## 3. Syntax and compilation errors — when source cannot be accepted

### 3.1 What syntax means

Syntax is the permitted structure of a language. A missing closing parenthesis, invalid statement arrangement or inappropriate indentation may make a Python code block invalid. A language implementation must recognize the source before ordinary execution of that block. The parser organizes tokens according to grammar; further compilation checks can also reject source. Not every `SyntaxError` is purely a punctuation mistake.

Compare these source fragments (the invalid fragment is intentional):

```text
Valid:    print(7 + 5)
Invalid:  print(
```

The valid fragment expresses a function call with an addition expression. The invalid fragment starts a call but does not complete it. The compiler cannot prepare the ordinary executable representation of that invalid block. Fixing the closing parenthesis alone to `print()` produces a valid call but not the intended sum; syntax and semantics remain separate.

### 3.2 CPython script execution

```text
Shell launches CPython
       |
       v
Interpreter reads script text
       |
       v
Parse and compile the script block
       |
       +-- rejection --> diagnostic --> abnormal script termination
       |
       v (success)
Evaluate the prepared code
```

A normal CPython script containing invalid syntax anywhere in its top-level compiled source does not execute earlier ordinary statements in that same script block. The interpreter itself has already started. Do not conclude that no process was created or that no initialization code ran. In a REPL, earlier separately completed inputs can already have executed; in an import or dynamically compiled block, a surrounding program may already be executing.

Consider this paper-only illustration:

```text
print("begin")
print(
```

If saved as a normal script and launched, the invalid script block will be rejected before the `begin` statement is executed. If the first statement was entered and completed in a REPL before the invalid statement was attempted, `begin` could already have appeared. Incomplete interactive input can also prompt for continuation instead of immediately failing.

### 3.3 Reading syntax diagnostics

A representative diagnostic for a one-line file named `bad_syntax.py` is:

```text
  File "bad_syntax.py", line 1
    print(
         ^
SyntaxError: '(' was never closed
```

This is an illustrative, path-sanitized presentation; exact wording, caret position and formatting depend on version and context. The type gives a classification, the location guides inspection and the message describes what the implementation detected. The indicated location need not be the character that caused the original mistake: a missing delimiter on an earlier line can affect later parsing. Do not blindly replace the indicated line without reading the surrounding source.

### 3.4 Compilation failures beyond Python

A conventional native C build has preprocessing, compilation proper, assembly and linking stages. A compiler may reject an invalid declaration or a type-related constraint, while a preprocessor may report a missing header. A compiler warning, by contrast, is not automatically a build failure: build flags and policy determine whether warnings are treated as errors. A valid translation is not proof of correct behavior. Recognize the tool reporting the failure and the artifact it was supposed to produce.

| Situation | Likely location | Safe first diagnostic |
|---|---|---|
| Python `SyntaxError` in the script | Source acceptance | Inspect that script and nearby lines |
| C diagnostic about invalid declaration | Native compilation | Inspect the source and compiler diagnostic |
| Missing header during preprocessing | Build dependency | Inspect documented build requirements |
| Warning but successful build | Tool diagnostic, not necessarily failure | Review warning and applicable quality policy |

No native toolchain exercise is required here. Lessons 03–05 already cover the artifact-building mechanism.

## 4. Linking and loading failures — correct source is not enough

### 4.1 Link-time failure

Suppose `main.o` refers to a function `add` and `math.o` supplies its definition. Both may have compiled successfully. If the final link command omits `math.o` and no suitable alternative definition is provided, a conventional executable link can fail with an unresolved-symbol diagnostic.

```text
main.o: needs add -----+
                       +--> linker --> executable (if requirements met)
math.o: defines add ---+

main.o: needs add -----+--> linker --> undefined reference (if unresolved)
```

A symbol is a name used to refer to an entity in compiled artifacts. A link failure is not the same as a syntax error, because translation may already have succeeded. Not every link operation requires all symbols to be resolved at that point; shared libraries and dynamic linking have platform-specific rules. The example concerns a conventional native executable build.

Representative clue: `undefined reference to 'add'`. Inspect the build command, intended defining object, library and symbol compatibility. A build tool may leave a stale artifact from an earlier successful run; merely finding a file with the expected name does not establish that the latest build succeeded. Never run an unverified stale output as evidence of a successful new build.

### 4.2 Launch and load-time failure

Even after linking succeeds, the selected host may not be able to start the executable. The launch operation can fail because the file is missing, the format is unsupported, permissions prevent execution, or a required interpreter is unavailable. For a dynamically linked executable, the platform loader may start but fail to locate or prepare a required shared library before application entry.

```text
Existing executable
      |
      v
Launcher / OS accepts program image?
      |                         +--> launch diagnostic
      v
Dynamic loader, if required
      |                         +--> dependency / loading diagnostic
      v
Runtime initialization and application entry
```

This is a simplified native path; some libraries are loaded later during execution. A missing shared-library error on Linux can occur after the process image is established and before `main` runs. Do not claim that every loader failure means no process existed. Windows uses different loader mechanisms and diagnostics.

### 4.3 The same word can describe different failures

| Symptom | Context that matters |
|---|---|
| File not found | Was it the launcher, the Python interpreter opening the script, or an application reading its input? |
| Library not found | Was it the build linker, startup loader or an import during runtime? |
| Symbol missing | Was it a native link failure or a dynamic symbol resolution failure? |
| Invalid format | Is it a native executable format, a Python data format or source syntax? |

Do not download random binaries, edit global library paths, install packages on guesswork or elevate permissions to diagnose these examples. Instead confirm the intended artifact, runtime, architecture and trusted dependencies. The actual linker and loader cases in this lesson are reasoning scenarios; they do not require creating a broken native environment.

## 5. Runtime exceptions — valid source can encounter invalid conditions

### 5.1 Execution-time checks

After translation succeeds, the runtime performs operations on actual values. Division, conversion, indexing, name lookup and import may fail for particular inputs or state. Python uses exceptions to communicate many such conditions. An exception is an object carrying information about an exceptional situation, including its type and possibly a message and context. Some exceptions can be handled and execution can continue; not all exceptions end a process.

Consider:

```python
print(7 / 2)
```

Expected output: `3.5`. Both operands are integers, and Python's `/` performs true division in this example. But the equally valid syntax `print(1 / 0)` raises `ZeroDivisionError` when evaluated: the division cannot produce an ordinary valid result. Because the expression is evaluated before calling `print`, this statement does not print a numeric result. Other earlier output, if any, is a separate matter.

### 5.2 Traceback and propagation

Use the call-frame model from lesson 09. When an exception is raised, ordinary execution of the failing operation cannot proceed. Python looks for applicable handling in the current context and enclosing calls. If no handler resolves an ordinary exception in a simple top-level script, it usually reports the traceback to stderr and exits with nonzero status.

```text
main frame
   |
   +--> calculate frame
             |
             +--> divide frame
                       |
                       +--> division by zero
                             |
                             v
                   exception propagates outward
             no applicable handler in this example
                             |
                             v
                   top-level error reporting
```

A traceback normally lists relevant source-level calls and locations, with the most recent call near the bottom. It is not a dump of native CPU registers or physical stack memory. The final exception type and message are useful starting points; callers explain how control arrived there. Chained exceptions may include multiple traceback sections. The deepest line is not always the root cause: the caller could have supplied invalid data.

### 5.3 Common Python exception categories

| Type | Illustrative operation | Meaning at this depth |
|---|---|---|
| `ZeroDivisionError` | `1 / 0` | Division by zero for these numeric operands |
| `NameError` | Use an unbound name | Name cannot be resolved in the applicable context |
| `TypeError` | `"7" + 5` | Operation not supported for the given operand types |
| `ValueError` | `int("abc")` | Accepted kind of input, but its value cannot be converted as requested |
| `ModuleNotFoundError` | Import a genuinely absent module | Import machinery cannot locate a required module |
| `FileNotFoundError` | Read a confirmed absent file | Requested file/path component could not be found |
| `PermissionError` | Authorized access denied | OS-backed operation lacks required permission (paper-only here) |

`RuntimeError` is also the specific name of one Python exception class; it is not the parent class of every execution-time exception. Likewise `SystemError` is a distinct Python exception associated with certain interpreter-internal problems, not the general label for operating-system failures. In this lesson, *runtime error* and *system error* are broader diagnostic descriptions. `OSError` and its subclasses are often relevant when Python reports OS-related conditions.

### 5.4 Expected validation versus unhandled failure

The shared program validates argument count before converting values. It catches `ValueError` from integer conversion and deliberately reports a short message with status 2. That is a planned rejection, unlike an unhandled `ZeroDivisionError`.

```text
Input strings --> count check --> integer conversion --> addition
                    |                    |
                    +--> reject          +--> handle ValueError and reject
                         stderr + status 2
```

The program uses `sys.exit(2)`, which raises `SystemExit`; when not intercepted in the main thread, the interpreter terminates with the requested status under normal conditions. Do not memorize 2 as a universal meaning: it is this program's validation contract, consistent with a common CLI convention. A handler can recover, reject or propagate an error; hiding exceptions or reporting false success is not recovery. Detailed exception programming belongs later in the curriculum.

## 6. System errors — failures across the OS boundary

### 6.1 How a file operation travels through layers

A source statement that reads a file does not directly control disk hardware. It calls runtime and library services, which use OS facilities to locate and open the resource and read its content. The kernel checks the path and applicable access conditions. If the operation cannot complete, the OS reports failure through the relevant interface. The library/runtime can represent it as a Python exception.

```text
Python Path(...).read_text(encoding="utf-8")
       |
       v
Python file / I/O implementation
       |
       v
OS file-opening service (platform-dependent)
       |
       +--> path lookup cannot find a required component
       |       |
       |       v
       |   OS error indication
       |       |
       |       v
       |   Python FileNotFoundError (typical missing-path case)
       v
If opened successfully: read and decode text
```

On Linux, a file-opening operation may return an error corresponding to `ENOENT` for an absent path component or file; Python commonly maps that condition to `FileNotFoundError`, a subclass of `OSError`. Other platforms have different underlying error interfaces. This diagram is a conceptual mechanism, not a captured syscall trace; a single high-level read need not correspond to exactly one kernel call. Opening, reading and decoding are distinct steps. A file can exist but contain bytes that cannot be decoded as UTF-8, producing a decoding error rather than a missing-file error.

### 6.2 Why current directory matters

Suppose the supplied script requests `runtime_demo_absent_9f4a.txt` without an absolute path. With an ordinary relative path, the process's working directory determines the starting point for resolution. Running a script by absolute path does not automatically make its source directory the working directory. The first diagnostic is to confirm the intended private working directory and exact requested name, not to create files in system directories or change permissions.

```text
Private workspace A/                 Private workspace B/
  runtime_demo.py                      runtime_demo_absent_9f4a.txt
  (target absent)

Run from A: relative target absent.
Run from B: relative target may exist even if script lives in A.
```

This example is conceptual; do not create the target in your real test directory or switch into another user's folder. A preflight observation is only a snapshot: a path can change before the read. Use a new private workspace under your control and no concurrent modifications to reduce ambiguity.

### 6.3 Other OS-related conditions (recognition only)

| Condition | Possible evidence | Safe diagnostic |
|---|---|---|
| Missing file or directory | `FileNotFoundError` | Verify expected filename and working directory |
| Access denied | `PermissionError` | Verify authorized account and documented access; request assistance if needed |
| A directory supplied instead of a regular file | `IsADirectoryError` or platform-specific error | Check expected resource type |
| Storage unavailable or full | OS-backed write error | Report evidence and consult authorized operator |
| Network service unreachable | Connection-related exception | Check documented service availability in an authorized environment |

Do not intentionally change permissions, fill storage, exhaust memory, interrupt services or contact external systems for this lesson. Error messages vary; use actual context and error attributes when available. A missing Python module is not automatically a file-opening failure: Python import discovery is a different abstraction even when filesystem access is involved.

## 7. Logic errors — valid execution can produce an incorrect answer

### 7.1 The semantic contract

A logic error is a deviation between the intended algorithm/behavior and what the code actually does. Syntax can be valid, operands can be legal, dependencies can be present, and process execution can complete normally. Without a comparison to intended behavior, a monitoring system might see nothing abnormal.

For the shared program, the intended normal operation is:

```text
expected total = a + b
```

Its intentionally wrong branch performs subtraction instead:

```text
actual total = a - b
```

| Inputs | Intended addition | Wrong subtraction | Difference (actual minus expected) |
|---|---:|---:|---:|
| 7, 5 | 12 | 2 | -10 |
| 13, -4 | 9 | 17 | 8 |
| 0, 0 | 0 | 0 | 0 |
| 21, 8 | 29 | 13 | -16 |

The absolute error in the first case is `|2 - 12| = 10`. The third input is a useful caution: a defective operation can coincidentally return a correct result for a particular case. Test cases need discriminating inputs. A passing single test is not proof of general correctness.

### 7.2 Output, diagnostics and status are different signals

Recall lesson 10. Standard output normally carries the result; stderr often carries diagnostics; exit status communicates a separate completion outcome to a caller. In our fixture a successful normal run intentionally emits a trace on stderr. Thus nonempty stderr is not itself evidence of failure. Conversely, a `wrong` run returns status zero while violating the addition contract.

| Evidence | What it supports | What it cannot establish alone |
|---|---|---|
| stdout `total=12` | The process emitted that text | Which instructions ran, whether all other inputs are correct |
| stderr `trace: mode=normal` | A trace was emitted | That the program failed |
| exit status 0 | Normal/success-reported completion under the caller's convention | Mathematical correctness or security |
| nonzero status | Failure or other non-success completion according to contract | Exact error type or root cause |
| expected and actual result comparison | Correctness for the checked input | Correctness across all possible inputs |

An independent check is a separate calculation or test oracle (a method for determining expected results). Here mental arithmetic supplies the oracle. In AI engineering, expected behavior can involve dataset checks, tolerances, evaluation scores or explicit safety contracts rather than a single exact output. Do not equate successful inference execution with good prediction quality.

## 8. A disciplined diagnostic workflow

### 8.1 Observe first, change second

```text
Define the expected behavior
           |
           v
Capture actual result + diagnostic + status
           |
           v
Locate earliest evidenced failed boundary
           |
           v
Form a specific hypothesis
           |
           v
Reduce to a safe minimal reproducible case
           |
           v
Perform one targeted check or authorized correction
           |
           v
Rerun the original case and a known-good baseline
           |
           v
Record resolution or remaining uncertainty
```

A *minimal reproducible case* is a small trusted example that reproduces the essential symptom under stated conditions. It should remove irrelevant complexity but preserve the condition that triggers the failure. A missing-module import can be investigated without the entire data pipeline; a missing-file problem needs the actual relevant working directory; a logic error requires both input and expected result. If a reduced case stops reproducing the error, the removed context may matter.

### 8.2 Interpret a diagnostic systematically

Read the reporting component first (shell, compiler, linker, loader, interpreter or application). Then identify the exception type or diagnostic class, message, location, operation and inputs. Note status immediately; record which stream carried which text. If multiple diagnostics appear, do not automatically assume the first or last line is the root cause; examine their causal context and identify the earliest failed requirement supported by evidence.

For example, a traceback ending in `FileNotFoundError` for the synthetic filename supports a missing-path hypothesis. If the program had accidentally launched from a different directory, the real cause might be the launch configuration rather than the absence of the intended data. A safe next check is current directory and filename, not reinstalling Python.

### 8.3 Observation versus inference

- **Observed:** actual command, sanitized traceback, exit status, displayed value, interpreter version and controlled file-presence check.
- **Inferred:** a likely failure boundary or underlying system mechanism based on the observed symptom and known platform behavior.
- **Simulated or predicted:** paper-based linking/loading scenarios, expected output before a run, or hypothetical incident examples.

A diagnosis is a hypothesis until supported by enough evidence. Do not claim to have captured kernel error codes or machine instructions unless they were actually measured. Redact private paths, tokens, user data and credentials. Keep the exception type, synthetic filename, relevant source line and status intact when sanitizing.

### 8.4 Retries and failure categories

A retry repeats an operation. It may help an authorized operation that failed because a temporary condition changed, but cannot repair an unchanged invalid script, missing required dependency or deterministic wrong formula. For state-changing operations, repeating without knowing whether the previous attempt completed can duplicate side effects. This lesson uses read-only or output-only toy cases; no retry loops or real service tests are needed. A bounded baseline rerun after a targeted correction is evidence, not an indiscriminate retry policy.

### 8.5 Engineering relevance

| System | Example symptom | Useful first boundary check |
|---|---|---|
| Backend service | Build rejects source | Inspect the failed build stage and exact revision |
| Data pipeline | Input dataset missing | Verify authorized path and input contract; avoid dummy production data |
| ML training job | Native numerical library fails to load | Verify intended runtime, artifact architecture and dependency origin |
| Model evaluation | Script exits 0 but calculates an incorrect metric | Compare known reference cases and formula |
| LLM/agent application | A tool reports success with an invalid result | Verify result schema and semantic contract, not only transport success |
| CI/CD | New build failed but old artifact exists | Match artifact provenance to successful build |

In a production system, a misleading workaround can hide a failure or create a worse one. Correct classification narrows the responsible layer and improves recovery, reliability and incident communication.

## 9. Guided practical activity — classify controlled failures and verify recovery

**Objective:** distinguish a syntax failure, runtime exception, missing dependency, OS-backed exception, handled validation failure and semantic failure using actual local evidence. This lesson activity prepares for the later guided laboratory; it is not a substitute for the full module project.

### 9.1 Prepare a safe environment

Use an authorized non-administrator account, the private workspace established in module 00 and an already available Python 3 interpreter. Create or select a new dedicated, otherwise empty lesson subfolder. Do not overwrite previous files; copy only the known teaching fixture from the earlier lesson or save the exact version below. Do not change global environment variables, search paths, system settings or package installations. No network or real data is needed. Use only synthetic values.

Commands below use `python3` as a placeholder for your verified launcher. Windows PowerShell commonly uses `py -3` or `python`; confirm from lesson 07 and substitute accordingly. Do not paste prompt characters. If Python cannot be safely launched, do paper predictions and mark live evidence pending. If an existing file conflicts with a reserved exercise name, stop and choose a new private subfolder; never delete unrelated files to force a result.

Check the interpreter and working directory using the shell and previous lesson guidance:

| Purpose | POSIX shell | PowerShell |
|---|---|---|
| Version | `python3 --version` | `py -3 --version` |
| Current directory | `pwd` | `Get-Location` |
| Immediately report native status | `echo $?` | `$LASTEXITCODE` |

Use the verified launcher in every subsequent example. Status must be recorded before running another command that could change it. Sanitize the directory before including it in notes.

### 9.2 Original shared program — `runtime_demo.py`

The following is the unchanged shared fixture used throughout this module. Save it only inside the new workspace. Read the source before running it. The deliberately failing branches are controlled teaching cases, not production code. You do not need to write it from scratch.

```python
import os
import sys
import time
from pathlib import Path

mode = sys.argv[1] if len(sys.argv) > 1 else "normal"
if mode == "zero":
    print(1 / 0)
elif mode == "missing":
    import runtime_demo_missing_module_9f4a
elif mode == "file":
    Path("runtime_demo_absent_9f4a.txt").read_text(encoding="utf-8")
elif mode == "hold":
    print(f"pid={os.getpid()}", flush=True)
    time.sleep(15)
    print("done")
elif mode in ("normal", "stdin", "wrong"):
    values = sys.stdin.readline().split() if mode == "stdin" else sys.argv[2:]
    if len(values) != 2:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    try:
        a, b = map(int, values)
    except ValueError:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    total = a - b if mode == "wrong" else a + b
    print(f"total={total}")
    print(f"trace: mode={mode}", file=sys.stderr)
elif mode == "env":
    print(os.environ.get("RUNTIME_DEMO_MODE", "unset"))
else:
    print("unknown mode", file=sys.stderr)
    sys.exit(2)
```

The selected mode is `sys.argv[1]`. `normal` adds, `wrong` subtracts, `zero` evaluates a division by zero, `missing` attempts an import, `file` attempts to read a named relative path, and invalid arguments produce a validation diagnostic. `stdin`, `env` and `hold` are earlier module exercises; no need to repeat those modes here. The `file` branch does not print the read text. If the target exists, the expected missing-file demonstration no longer applies. If the missing module actually exists, do not import it. The following preflight must be satisfied first.

### 9.3 Preflight: check the deliberately absent resources

Run these commands from the private lesson folder only. They do not import the target module or read the target file. Use the verified launcher.

```bash
python3 -c "import importlib.util; print(importlib.util.find_spec('runtime_demo_missing_module_9f4a') is None)"
python3 -c "import os; print(not os.path.lexists('runtime_demo_absent_9f4a.txt'))"
```

Expected output from each command: `True`. `find_spec` asks the normal import discovery machinery about the synthetic top-level module without executing its body; use only your trusted interpreter and environment. `lexists` checks whether a path entry exists, including a dangling symbolic link, subject to normal OS and access limitations. These checks are snapshots, not a proof of perpetual absence. If a result is `False`, an error occurs, the environment is untrusted, or the directory cannot be confirmed private, skip the corresponding exercise and document the blocker. Do not modify import paths, delete the resource or bypass access controls. Use a clean authorized workspace before retrying.

### 9.4 Baseline and validation cases

Before running each case, write a prediction for stdout, stderr and status. Run one at a time and capture status immediately.

```bash
python3 runtime_demo.py normal 7 5
```

Expected stdout: `total=12`. Expected stderr: `trace: mode=normal`. Expected status: 0. Both streams may appear together in a terminal, and display ordering can differ due to buffering. If you need separate evidence, use the redirection examples in section 9.8.

Now run separately:

```bash
python3 runtime_demo.py normal 7
python3 runtime_demo.py normal abc 5
```

Each should produce no stdout, `expected two integers` on stderr, and status 2. The first rejects the count; the second handles the conversion exception. They produce the same message and status, so the invocation and code path are necessary to tell them apart.

### 9.5 Syntax failure — separate disposable file

Save a new file named `bad_syntax.py` in the same private workspace containing only this intentionally invalid source:

```text
print(
```

Do not modify `runtime_demo.py`. Run:

```bash
python3 bad_syntax.py
```

Expected: no ordinary script output, a `SyntaxError` diagnostic on stderr and nonzero status (commonly 1 for normal CPython). The source block cannot be accepted. Record the actual line and message. If the wrong file was launched, correct the invocation rather than claiming syntax failure. For the recovery example, create a *different*, new file `lesson12_fixed_syntax.py` containing:

```python
print(7 + 5)
```

Run `python3 lesson12_fixed_syntax.py`. Expect `12` and status 0. This controlled comparison changes one source expression from incomplete to valid and meaningful. Preserve the original intentionally invalid file for evidence or remove only your own disposable files after review.

### 9.6 Runtime and OS-backed failures

Run separately, after preflight for the last two cases:

```bash
python3 runtime_demo.py zero
python3 runtime_demo.py missing
python3 runtime_demo.py file
```

Record status immediately after each run. Expected: empty stdout and nonzero status for each, with `ZeroDivisionError`, `ModuleNotFoundError` naming the synthetic module, and `FileNotFoundError` naming the synthetic path, respectively. Exact traceback paths and formatting vary. If the outcome differs from the prediction, stop and analyze the evidence. Do not fabricate a matching traceback.

For each identify:

- Which source operation was attempted?
- Was the script syntactically valid?
- Did the failure originate in arithmetic, import discovery or an OS-backed file operation?
- What does the traceback support, and what underlying mechanism is only inferred?
- What would be the safe first check for an analogous real failure?

Rerun `python3 runtime_demo.py normal 7 5` and verify the expected normal result and status. This demonstrates the shared program and environment still support the baseline operation. It does not prove that the intentional missing resource has been repaired; those cases are designed to remain failing.

### 9.7 Logic failure and a discriminating input

```bash
python3 runtime_demo.py wrong 7 5
```

Expected stdout `total=2`, stderr `trace: mode=wrong`, status 0. The status is successful, but `2 != 12`, so the addition contract is violated. Compare `normal 7 5` with `wrong 7 5`; the input pair is unchanged and the selected operation differs. The fixture deliberately contains the wrong mode; do not edit or remove it. As a paper prediction, compare `normal 0 0` and `wrong 0 0`. Both give zero, so that input cannot distinguish addition and subtraction. Choose at least one nonzero second operand in your independent check.

### 9.8 Separate stream capture and immediate status

Use new output filenames in the private workspace. Redirection with `>` and `2>` can overwrite existing files. If any named file exists, choose new names instead. These commands are examples for the verified shell; execute one case and its status command at a time.

POSIX shell:

```bash
python3 runtime_demo.py normal 7 5 > lesson12_normal_out.txt 2> lesson12_normal_err.txt
echo $?
cat lesson12_normal_out.txt lesson12_normal_err.txt
python3 runtime_demo.py zero > lesson12_zero_out.txt 2> lesson12_zero_err.txt
echo $?
cat lesson12_zero_out.txt lesson12_zero_err.txt
```

Windows PowerShell (replace `py -3` if needed):

```powershell
py -3 runtime_demo.py normal 7 5 > lesson12_normal_out.txt 2> lesson12_normal_err.txt
$LASTEXITCODE
Get-Content lesson12_normal_out.txt, lesson12_normal_err.txt
py -3 runtime_demo.py zero > lesson12_zero_out.txt 2> lesson12_zero_err.txt
$LASTEXITCODE
Get-Content lesson12_zero_out.txt, lesson12_zero_err.txt
```

Compare text content, not exact bytes; PowerShell versions can differ in native stream redirection and encoding. If redirection behaves unexpectedly, retain terminal evidence and mark channel-separation verification pending, or use the trusted portable capture technique from lesson 10. Do not combine stdout and stderr and then claim they were separately observed. The zero-case stdout file should be empty under ordinary conditions.

### 9.9 Prediction table and evidence record

These are **expected outcomes**, not your observations. Fill in a separate actual-results table after each run. Unhandled exception status is normally nonzero; record the actual integer rather than assuming one for every platform.

| Case | Expected stdout | Expected stderr / clue | Expected status | Failure boundary |
|---|---|---|---|---|
| `normal 7 5` | `total=12` | `trace: mode=normal` | 0 | None for this input |
| `normal 7` | Empty | `expected two integers` | 2 | Input validation |
| `normal abc 5` | Empty | `expected two integers` | 2 | Handled conversion/validation |
| `bad_syntax.py` | Empty | `SyntaxError` | Nonzero | Script parsing/compilation |
| `lesson12_fixed_syntax.py` | `12` | Normally empty | 0 | None for this input |
| `zero` | Empty | `ZeroDivisionError` | Nonzero | Arithmetic execution |
| `missing` | Empty | `ModuleNotFoundError` | Nonzero | Runtime dependency discovery |
| `file` | Empty | `FileNotFoundError` | Nonzero | OS-backed file access |
| `wrong 7 5` | `total=2` | `trace: mode=wrong` | 0 | Semantic correctness |

For each case record: case ID, date, OS/architecture, verified interpreter and version, redacted working directory, exact command, synthetic input, intended behavior, expected and actual stdout/stderr/status, evidence class, likely failure boundary, safe next diagnostic, and rerun result. Preserve the relevant error type and source location; redact private absolute paths. A blocked or skipped case is **pending**, not passed. If you choose paper-only practice, mark the entire outcome predicted, not observed.

### 9.10 Completion gate and cleanup

You should be able to distinguish every controlled failure and explain why the normal rerun does not fix the deliberate failure branches. The lesson-level practical gate requires actual baseline, validation, syntax, arithmetic, dependency, file and wrong-result evidence, including status and a separate-channel check; a resource-preflight blocker leaves its corresponding observation pending. Keep useful sanitized notes, close any temporary sessions and remove only your own disposable artifacts if appropriate. Do not change the original curriculum files or shared fixture.

## 10. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| Any error means the CPU never executed anything. | An interpreter or loader can execute before a user script is rejected. |
| A syntax error always points exactly to the missing character. | It points to a detected problem; surrounding source may explain the cause. |
| A syntax error in one REPL input erases prior state. | Earlier completed interactive inputs may remain in that session. |
| Every compiler diagnostic means compilation failed. | A warning can accompany success; check policy and result. |
| Every missing library is a compiler error. | Build linking, startup loading and runtime import are different boundaries. |
| A link error means no object file was built. | Translation units may already have compiled successfully. |
| Valid syntax guarantees execution. | Legal source can encounter invalid operations or unavailable resources. |
| Every runtime exception is `RuntimeError`. | That is one specific Python class, not the broad category. |
| Every OS problem is `SystemError`. | Many are reported through `OSError` subclasses; `SystemError` has a distinct meaning. |
| All exceptions kill the process. | Exceptions may be caught, recovered from or deliberately converted to status. |
| A traceback is a native stack dump. | It reports language-level execution context. |
| Missing module and missing data file are identical. | Import discovery and file operations have different contracts. |
| Any text on stderr means failure. | Normal diagnostics can also use stderr. |
| Zero status proves correctness. | It reports completion, not semantic correctness. |
| One passing input proves the algorithm. | Different incorrect algorithms can agree on some inputs. |
| Retrying always repairs an error. | Persistent failures need the relevant condition corrected. |
| A successful baseline rerun fixes every mode. | It establishes only the tested normal behavior. |
| The safest first response is reinstalling or running as administrator. | First localize the failure with minimal authorized evidence. |

## 11. Independent practice, knowledge assessment and mastery verification

Attempt these exercises without looking at the checkpoints. Use only the trusted workspace, same fixture and authorized interpreter. Do not modify the original fixture to make a result match a prediction.

### Exercise A — classify diagnostics on paper

For each situation, identify the likely boundary, one additional piece of evidence and a safe first diagnostic: a C build says `undefined reference to add`; a previously built executable reports a required shared library is unavailable; a Python script reports `SyntaxError`; a Python application reports `FileNotFoundError`; a correct-looking batch job gives an incorrect total but exits 0.

Checkpoint: likely link, startup load (confirm when), script acceptance, OS-backed runtime access, and logic failure. Evidence should include the actual build/launch command, source location, exact missing resource or intended result as relevant. A message alone is not always conclusive.

### Exercise B — independent validation and success

Predict and then execute `normal 13 -4` and `normal x 3`. Capture streams separately or using the established capture method and status immediately. Explain whether each run meets the program's input contract.

Checkpoint: `total=9`, trace on stderr, status 0; then empty stdout, `expected two integers`, status 2. The rejected value is handled by the application. Do not equate stderr with failure in the first run.

### Exercise C — compare semantic behavior

Predict `wrong 13 -4` and compare it with the earlier normal result. Calculate signed and absolute differences. Then predict `normal 8 0` and `wrong 8 0`. Run these safe cases if possible.

Checkpoint: wrong result 17 instead of 9, difference +8, absolute error 8, status 0. Both zero-second-operand cases yield 8 with status 0. The latter pair cannot expose the substitution of subtraction for addition.

### Exercise D — smallest reproducible case

In a separate new file `lesson12_minimal_zero.py`, save:

```python
print(1 / 0)
```

Predict the outcome, run it and capture the type, source line and status. Compare it with the fixture's `zero` mode. Write one sentence explaining which context was removed and which condition remained. Keep this example isolated; no resource limits or system settings should change.

Checkpoint: both report `ZeroDivisionError`, no numeric stdout from the failing statement and nonzero status under normal CPython script execution. The reduced example removes mode dispatch and unrelated imports, preserving the invalid division. It does not prove that every arithmetic exception is division by zero.

### Exercise E — diagnose and communicate

Repeat the `file` case only if the preflight is satisfied. Record observed evidence and a separate inferred explanation. Write a concise incident note: expected behavior, actual outcome, failure boundary, one safe check, and a baseline rerun. Then compare with a hypothetical missing native library. Do not attempt to reproduce permission denial, resource exhaustion or loader corruption.

Checkpoint: a file read in an already executing Python program is different from native application startup. A normal baseline can work while the file operation remains intentionally failing. The safe first check is expected working directory/path, not a global change. If the preflight fails, mark the exercise pending and retain the paper comparison.

### 11.1 Knowledge assessment

Answer these without notes; use the answer checkpoints only afterward.

| ID | Question |
|---|---|
| Q01 | Why can an invalid Python script produce a syntax diagnostic even though the interpreter process started? |
| Q02 | What is the difference between a compiler failure and an unresolved native link reference? |
| Q03 | How could a valid native executable fail before its application entry point? |
| Q04 | Why is `print(1 / 0)` valid syntax but unsuccessful execution? |
| Q05 | What evidence in a traceback helps you locate a failing operation? |
| Q06 | Why is `ModuleNotFoundError` not automatically a missing data-file error? |
| Q07 | How can a missing file be both a system-related error and runtime exception? |
| Q08 | Why does a normal trace on stderr not prove failure? |
| Q09 | What is the difference between status 2 for invalid input and an unhandled arithmetic exception in the fixture? |
| Q10 | Why does `wrong 7 5` violate the contract even when status is zero? |
| Q11 | Why is indiscriminate retrying inappropriate for invalid syntax? |
| Q12 | What is the minimal safe evidence record for a reproducible failure? |

### 11.2 Answer checkpoints

1. Interpreter startup precedes acceptance of the script block; invalid script source prevents its ordinary evaluation, not necessarily creation of the interpreter process.
2. The former rejects translation; the latter cannot connect required compiled definitions for the requested link. Identify the reporting tool.
3. An unavailable required shared library or incompatible artifact can prevent normal loading/initialization.
4. The expression conforms to grammar but division by zero raises `ZeroDivisionError` when evaluated.
5. Error type/message, source location, relevant frames/callers and input context; the location is a clue, not proof of root cause.
6. It concerns import discovery, possibly a direct or transitive dependency; ordinary data-file reads use another interface.
7. An OS file-opening failure can be represented by Python's `FileNotFoundError`, an `OSError` subclass, during execution.
8. stderr is a stream; the fixture emits normal trace information there. Compare status and actual contract.
9. The former is planned application rejection using `sys.exit(2)`; the latter propagates a runtime exception in this simple script and normally returns nonzero status.
10. Expected 12, actual 2. Exit status is not semantic verification.
11. Repeating unchanged invalid source does not change the grammar or compiler input; make a targeted authorized correction instead.
12. Exact command, version/platform, sanitized context, synthetic input, expected vs actual streams/status, relevant diagnostic, boundary hypothesis and rerun result. Distinguish observation from inference.

### 11.3 Mastery checklist

- [ ] I can draw the source, link, load, execute and result-check boundaries, noting that a Python interpreter launches before script compilation.
- [ ] I can identify the relevant reporting component and interpret type/message/location/status separately.
- [ ] I can distinguish runtime exception, OS-backed failure, handled validation and wrong-result cases without confusing specific Python exception class names with broad categories.
- [ ] I can show expected and actual evidence for the mandatory controlled cases or mark blocked observations pending.
- [ ] I can explain why a zero status and a nonempty stderr stream are not semantic verdicts.
- [ ] I can construct a minimal safe reproduction, propose a targeted diagnostic and rerun a known-good baseline.
- [ ] I can explain when a retry is unlikely to help and why unsafe modifications are prohibited.

Suggested formative gate: at least 10 of 12 answers accurate, with Q01, Q07, Q09, Q10 and Q12 correct; all independent exercises attempted and critical misconceptions corrected. Practical completion requires the mandatory actual evidence in section 9.10. Paper reasoning may demonstrate conceptual understanding, but blocked observations remain pending. These are lesson-level formative checks, not the later module acceptance rubric. Revisit the weakest section, correct your notes and repeat a changed case before reassessing.

## 12. Learning notes, retention and next lesson

Update `learning-notes.md` with your own failure-boundary diagram, a comparison table of error types and phases, the prediction/actual evidence for the controlled runs, one sanitized traceback with an explanation, and a description of the logic-error test oracle. Record your weakest distinction and one corrected misconception. Keep unresolved questions, pending evidence and safe remediation separate. Do not copy private environment values or unrelated paths.

Retain these relationships:

```text
Valid syntax         != correct execution
Successful linking   != successful loading
Runtime exception    may represent an OS-backed failure
Nonzero status       != exact root cause
Zero status          != correct result
Minimal reproduction + independent expectation + actual evidence
                     --> stronger diagnostic reasoning
```

These are conceptual relationships, not mathematical laws. Later programming lessons will extend exception handling, testing and debugging; DevOps and backend lessons will extend diagnostics, incident response and observability. The next lesson integrates the entire execution path from source through the operating system to CPU hardware. Use the same evidence discipline: label what you observed, what you inferred and what you only simulated.

**Next scheduled lesson (do not begin until instructed):** `13-tracing-source-to-operating-system-to-cpu.md`.
