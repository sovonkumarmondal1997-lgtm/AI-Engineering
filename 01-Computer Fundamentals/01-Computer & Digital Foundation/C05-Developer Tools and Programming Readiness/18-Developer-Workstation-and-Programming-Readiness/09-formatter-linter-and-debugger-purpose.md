# Module 18 — Lesson 09: Formatter, Linter and Debugger Purpose

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `09-formatter-linter-and-debugger-purpose.md`

## 1. Lesson orientation, learning objectives and prerequisites

### 1.1 The engineering problem

Imagine that three developers work on the same Python project. One writes assignments without spaces, another leaves unused variables in a function, and a third observes an incorrect value while running the program. These are different problems. Making the code look consistent does not establish that it is correct. A warning about an unused variable does not necessarily mean execution will fail. Pausing a program to inspect its value does not automatically fix its logic.

In Lessons 01–08 you established the editor, file structure, trust boundary, interpreter, project environment, dependency tooling and reproducibility model. Here you will learn to identify the appropriate code-quality or diagnostic tool and interpret its evidence. You will read and run a supplied program, compare a formatting example, examine a lint warning and inspect runtime state using a breakpoint. You do not need to design algorithms or write a Python application. The ability to read a tiny supplied fixture is enough.

### 1.2 Learning objectives

By the end you should be able to:

- Distinguish formatting, linting, type checking, debugging, ordinary execution and behavioral verification.
- Explain why a consistent layout and static diagnostics help engineering teams without guaranteeing program correctness.
- Describe how tools parse source, produce edits or diagnostics, and how debuggers control a running program.
- Identify a breakpoint, current execution line, variable, stack frame, call stack, step over, step into and continue operation.
- Explain the relationship between VS Code, tool extensions, their underlying executables and the selected Python interpreter.
- Verify the file, working directory and intended interpreter before execution.
- Preserve an original file, inspect a proposed formatting change, and compare the supplied program's behavior before and after.
- Interpret an unused-local-variable diagnostic without assuming that all linter configurations produce it.
- Observe a real breakpoint and inspect a synthetic local variable where tooling is available.
- Compare expected output with actual output, independently of exit status.
- Diagnose tooling failures using the smallest safe investigation and document evidence honestly.

### 1.3 Prerequisite checkpoint

| Earlier topic | Required understanding | Recall question |
|---|---|---|
| Module 08 — operating systems and processes | Process, source file and execution state | Is a file itself a running process? |
| Module 12 — programs and runtimes | Interpreter, instructions, runtime errors | Does saving code execute it? |
| Module 17 — performance measurement and troubleshooting | Observation, hypothesis, controlled change | Does one observation prove every possible behavior? |
| Lesson 01 | Editor, terminal, shell, Problems and Output panels | Is the terminal the interpreter? |
| Lesson 03 | Trusted extensions, settings, permissions | Does a verified publisher guarantee harmless code? |
| Lesson 05 | Interpreter identity, working directory, PATH | Can two commands choose different interpreters? |
| Lesson 06 | Project-specific environment and direct invocation | Must a venv be activated to run its Python? |
| Lessons 07–08 | Tool dependencies and reproducibility | Does a successful dependency check prove correct application behavior? |

**Recall answers:** No; no; no; no; no; yes; no; no. Revisit any missing concept before beginning practical work.

### 1.4 Scope and learning progression

Study the tool roles first, then the source analysis and runtime mechanisms, then the safe command reference. Complete the guided activity before independent practice. Use one local breakpoint and one small diagnostic. Complex launch configurations, remote debugger connections, profiler internals, advanced refactoring, custom lint rules, typing systems and automated test frameworks are reserved for later stages. Git-based recovery is taught in Lessons 10 and 16; use a separate file copy here.

## 2. Fundamental concepts — separate the engineering questions

### 2.1 Source code, syntax, style and behavior

Source code is text containing instructions in a programming language. Syntax determines which combinations of those instructions are valid in the language. Style describes conventions for expressing valid code consistently. Behavior describes what actually happens when code is executed under particular conditions.

Read these two supplied lines without running them:

```python
message="Hello"
```

```python
message = "Hello"
```

Both assign a text value to a name. The spaces around the assignment operator differ. For this example the spacing change does not alter the assigned value. In Python, however, indentation can determine which statements belong to a block; whitespace inside a quoted string can also change the value. Do not conclude that all whitespace changes are harmless. A Python-aware formatter needs to understand language structure rather than indiscriminately delete or insert spaces.

| Question | Category | Example |
|---|---|---|
| Can the parser understand the source? | Syntax | A missing closing quote can prevent execution |
| Is the source written consistently? | Style | Spacing around `=` |
| Does source analysis reveal a potential problem? | Static diagnostic | An assigned local name is never read |
| Is a value what we expect at a particular point? | Runtime state | `message` contains `"Hello"` |
| Does the program meet the requirement? | Behavioral correctness | Required output is exactly `Hello` plus a newline |

Syntax-valid code can contain bugs. Beautifully formatted code can return the wrong answer. Correctly running code can still produce a warning. Treat these as separate claims requiring separate evidence.

### 2.2 Formatter

A formatter rewrites the presentation of source code according to a style policy. Typical changes include spaces, indentation, line wrapping, quote conventions and blank lines, subject to the tool's language and configuration. Its principal purpose is to make code easier to read and review, with fewer irrelevant style disagreements.

For Python, Black and the Ruff formatter are examples. They are different implementations and are not guaranteed to emit identical text for every input. A team normally chooses one agreed formatting policy. Formatting is intended to preserve program meaning for supported input, but tools and configurations have limitations and defects. Review the diff and verify behavior. It is not a guarantee that arbitrary source transformations are safe.

A formatter may offer a check or diff mode that does not rewrite the source. An editor's Format Document action usually changes the editor buffer, and saving writes the changed text to disk; auto-save can write it sooner. Always preserve the original before invoking a formatter.

### 2.3 Linter

A linter analyzes source against rules and reports selected problems: unused variables, unused imports, suspicious expressions, undefined names or style violations, depending on the tool. Examples include Ruff's linter and Pylint. Rules can overlap with formatting and type analysis, but the responsibilities remain distinct.

A diagnostic normally describes a location, a rule identifier and an explanation. Severity may be classified as an error, warning, information or hint by an editor integration. A diagnostic's severity and the command's exit status are different things. Read the rule description before changing a file.

A linter usually examines code without executing the target application's normal instructions. The linter itself is software and runs on your computer; certain tool plugins or configurations can load other code. Never infer that linting arbitrary untrusted files is necessarily a safe sandbox operation.

An optional automatic fix may rewrite the source. Some fixes aim to preserve behavior; others may change it, remove useful comments or hide intent. This lesson uses no automatic lint fixes. A diagnostic is evidence of a selected pattern, not an instruction to delete code blindly.

### 2.4 Type checking — awareness only

A type is a category of value, such as an integer or a string. Type annotations can express what kinds of values a program expects. A static type checker reasons about such expectations without running the target program in its ordinary way. Some editors and linters incorporate type-related diagnostics; dedicated tools include mypy and Pyright.

Illustrative supplied example:

```python
quantity: int = "three"
```

Read this as a declared integer expectation paired with a text value. A configured type checker may report a mismatch. Ordinary Python variable and function annotations do not by themselves enforce those types at runtime. Do not run this to learn type syntax yet; the conceptual distinction is sufficient. Later programming lessons will teach annotations and contracts in depth.

### 2.5 Debugger

A debugger lets a developer control program execution and inspect runtime state. It can stop at a selected point, display values and stack frames, step through code and resume execution. Unlike a linter, it normally observes an actual execution path. Python's standard-library `pdb` and VS Code's Python Debugger integration are examples of local debugging tools.

A debugger is not an automatic bug-fixing program. It helps test a hypothesis about how execution reached an unexpected state. Debugging may affect timing, process lifetime and behavior. Evaluating expressions in a debugger can execute code and change state; restrict yourself to reading known synthetic scalar values in this lesson.

### 2.6 Tests and ordinary execution

Running a program produces observations, such as output and an exit status. A test compares an observation to a predefined expectation. Tests may be manual or automated. Here a manual behavioral check is enough:

- Requirement: the program writes `Hello` followed by a newline to stdout, writes nothing to stderr, and exits with status 0.
- Observation: the program writes `Goodbye` and exits 0.
- Conclusion: the process reports success, but the specified output contract failed.

Later modules introduce automated tests, test suites, fixtures and coverage. A test only evaluates its chosen assertions and inputs; passing one test does not prove complete correctness.

### 2.7 Comparison of tool responsibilities

| Tool or activity | Primary question | Main input | Typical result | Target program normally runs? | Can modify source? |
|---|---|---|---|---|---|
| Formatter | Is presentation consistent? | Source and style configuration | Proposed or applied text changes | No | Yes, in write mode |
| Linter | Are selected suspicious patterns present? | Source and configured rules | Diagnostics | Usually no | Optional fix mode |
| Static type checker | Are type expectations consistent? | Source, annotations, stubs | Type diagnostics | Usually no | Not ordinarily |
| Debugger | What is happening during execution? | Program, inputs and runtime | Paused state, values and stack | Yes | Normally not source; may change runtime state |
| Manual or automated test | Does behavior match a defined expectation? | Program, test inputs and expected results | Pass or fail for a check | Often yes for behavioral tests | Not its primary purpose |

A single tool can implement several roles. For example, Ruff exposes both a formatting operation and a linting operation. Do not classify tools only by product name: classify the operation actually being performed.

## 3. Internal working mechanisms and architecture

### 3.1 Static source analysis

A typical language-aware source tool uses a process similar to this conceptual pipeline:

```text
Saved source (CLI) or editor buffer (integration)
                |
                v
      Read text and tokenize
                |
                v
      Parse language structure
                |
       +--------+---------+
       |                  |
       v                  v
 Formatting rules     Analysis rules
       |                  |
       v                  v
 Proposed text edits   Diagnostics with locations
       |                  |
       v                  v
 Diff or file update   Problems panel / terminal
```

Tokenization identifies meaningful elements such as names, operators and quoted values. Parsing establishes relationships between them. An abstract syntax tree (AST) is a structured representation of language constructs; many source tools use syntax trees or related representations. Different formatters may retain comments and whitespace through a richer concrete representation or other mechanisms. The diagram is a general model, not a claim that every tool uses an identical parser, AST or execution pipeline.

A linter may additionally track which names are defined and read in particular scopes, or infer selected properties across expressions. It cannot generally know all inputs, dynamically generated values or behaviors of arbitrary Python code. More analysis can increase diagnostic coverage but also increase complexity, time and false positives.

### 3.2 Formatting example: presentation without a logic change

A formatter must distinguish indentation that defines a Python block from spacing that merely affects presentation. It may reject syntactically invalid code instead of guessing the intended structure.

For a valid assignment, a formatter might report a text difference:

```diff
-    message="Hello"
+    message = "Hello"
```

A minus-prefixed line is the old text and a plus-prefixed line is the proposed text. These are diff markers, not part of the Python program. A formatter check may report that a file needs formatting and return a nonzero status even though Python would execute the file correctly. Interpret status according to the tool that produced it.

### 3.3 Linting example: local variable use

A scope is the region of a program where a name is available under the language's name-resolution rules. A function introduces a local scope for ordinary assignments inside it. In our fixture, `unused = 1` assigns a local name that is never read. A rule such as Ruff F841 can detect that pattern. At module level, an assignment may be intentionally exported; the same rule is not guaranteed to report it. This is why the supplied demonstration groups the assignments inside a function.

```text
Function scope: demo
  message  --> assigned on line 2 --> read on line 4
  unused   --> assigned on line 3 --> no subsequent read
                                        |
                              possible unused-local diagnostic
```

A diagnostic can be absent because the rule is disabled, the tool is missing, the source is unsaved, the file was excluded, analysis failed, or the rule does not apply. A real diagnostic may also be a false positive for a developer's intention. Neither presence nor absence alone proves a program bug.

### 3.4 Runtime debugging model

```text
Developer / editor
       |  start, break, step, continue
       v
Debugger frontend and runtime control mechanism
       |                           ^
       v                           | state, events, stack, values
Python execution of supplied program
       |
       v
Output streams and process termination
```

The debugger receives commands and observes runtime events or uses other runtime-specific instrumentation. In a graphical Python debugging integration, a debug adapter connects editor controls to the Python debugging machinery. Python's `pdb` presents a terminal command interface. The implementation can use different tracing or monitoring facilities depending on interpreter and debugger version. A debugger need not be a separate OS process in every implementation; `pdb`, for example, can control Python code within the interpreter process.

A breakpoint is a request to suspend execution at a location when that location is reached. It is not necessarily a new line of source code. A debugger may move or reject a breakpoint on a blank or non-executable line. A paused program still has process state; memory and resources may remain allocated. Stop or resume the session deliberately.

### 3.5 Stack frames and the call stack

A function is a named group of instructions. Calling it starts execution of that group. A stack frame is a runtime context for an executing call, including information about local names and the current execution position. The call stack describes active calls and their calling relationships.

For the supplied fixture at the breakpoint on `print(message)`:

```text
Conceptual active stack (newest at top)
+-----------------------------------------+
| demo() frame                            |
| message = "Hello"                      |
| unused = 1                             |
| next statement: print(message)          |
+-----------------------------------------+
| module-level frame                      |
| called demo()                           |
+-----------------------------------------+
| debugger/runtime support frames         |  may be visible depending on tool
+-----------------------------------------+
```

When the function returns, its frame ceases to be an active call on the normal stack. A debugger can retain or show additional state depending on its implementation. The call stack is a snapshot of active calls, not a complete history of all previously executed instructions. It is also distinct from an OS process list.

### 3.6 Debugging operations

| Operation | Intended behavior | Example in this lesson |
|---|---|---|
| Breakpoint | Suspend at a reachable executable location | Line 4, before printing |
| Continue | Resume until another stop or completion | Resume after inspecting the variable |
| Step over / next | Execute the current line, normally stop at the next line in the same frame or its return | Execute `print(message)` |
| Step into | Stop inside a called function when supported and possible | Enter `demo()` from its call |
| Step out / return | Resume until the current function returns or another stop occurs | Return from `demo()` |
| Inspect variables | Read values in the selected frame | `message` is the string `Hello` |
| Call stack | Identify active call contexts | `demo()` was called by the module |
| Stop / quit | End the debugging session; may abort target execution | End the disposable session |

These are source-level abstractions, not guarantees that every step executes exactly one CPU instruction. Exceptions, breakpoints and debugger policies can interrupt stepping. Do not expect stepping into a built-in function such as `print` to expose its native implementation.

## 4. Worked example — the same program viewed by different tools

### 4.1 Supplied fixture: `quality_demo.py`

Use this exact text in the guided activity. The first version is valid but deliberately untidy. The unused local is intentional.

The file should contain exactly these five lines:

```python
def demo():
    message="Hello"
    unused = 1
    print(message)
demo()
```

| Line | Meaning in plain language |
|---:|---|
| 1 | Define a function named `demo` |
| 2 | Store the text `Hello` under the local name `message` |
| 3 | Store the integer `1` under the local name `unused` |
| 4 | Print the text stored in `message` |
| 5 | Call the function so its body executes |

The four spaces on lines 2–4 identify the function body. Line 5 is at the outer level. The function merely groups the fixture; formal function design is not required. The unused variable is retained to make the linting demonstration meaningful.

### 4.2 Supplied illustrative formatted version

```python
def demo():
    message = "Hello"
    unused = 1
    print(message)


demo()
```

This is a supplied style example, not an observed output from any particular formatter. Additional blank lines and assignment spacing are intentional. A configured formatter may produce a different result. Notice that `unused` remains: formatting and fixing a lint finding are separate operations.

### 4.3 Predicted behavior and evidence

| Observation | EXPECTED result | Interpretation |
|---|---|---|
| Normal stdout | `Hello` followed by newline | Printed `message` |
| Normal stderr | Empty | No error expected |
| Normal process exit | 0 | Reported normal completion |
| Configured F841 analysis | Possible unused-local diagnostic on line 3 | Static rule identifies an assignment not read |
| Breakpoint at original line 4 | Stops before print | Locals assigned, print not yet executed |
| `message` at breakpoint | String `Hello` | Current value supports output prediction |
| `unused` at breakpoint | Integer `1` | A local can exist even if not read by the program |
| Formatted fixture | Same expected stdout and status | Selected behavior should remain unchanged |

Treat this table as predictions. Actual output varies in presentation by tool, platform and version. A debugger may display quotes around `Hello` because it displays a representation of the string; `print(message)` normally prints the contents without those quotes. The debugger prompt and source trace are not ordinary program stdout alone.

### 4.4 Example of an incorrect result without a crash

The following separate fixture will be used for independent practice:

```python
def demo():
    message = "Goodbye"
    unused = 1
    print(message)


demo()
```

If the requirement is still `Hello`, the observed value would be incorrect even if formatting is acceptable and Python exits normally. Static linting may still report an unused local, but it does not know the product requirement unless a relevant rule or specification expresses it. Debugging can explain which value was printed; a test establishes the output mismatch. This is an essential difference between a diagnostic and a behavioral contract.

## 5. Editor integration, configuration and trust boundaries

### 5.1 VS Code is the coordination layer

```text
VS Code workbench
  |-- Editor buffer and saved file
  |-- Formatting integration --> formatter (bundled or external)
  |-- Lint integration -------> linter / language analysis service
  |-- Problems panel <--------- diagnostics
  |-- Run and Debug ----------> Python Debugger extension
  |                              |--> selected/configured Python
  |-- Integrated terminal ----> shell --> chosen executable
  `-- Output panel <----------- tool logs (not necessarily program output)
```

The editor UI, extension, underlying tool executable and Python interpreter are different components. Some extensions bundle their tool; others use an executable or package in an environment. Selecting a workspace Python does not guarantee that every formatter or linter uses that interpreter or a particular tool version. Inspect the relevant extension's logs and documented settings when the behavior differs from the terminal.

### 5.2 Identify the relevant interface

| VS Code surface | Purpose for this lesson |
|---|---|
| Explorer | Verify opened folder and target filename |
| Editor | Read source and view the breakpoint margin |
| Command Palette | Select interpreter, invoke Format Document or other available tool actions |
| Problems panel | Read diagnostic source, rule identifier and location |
| Output panel | Inspect extension-specific log channel and initialization failures |
| Terminal | Run the known fixture using the verified shell and interpreter |
| Run and Debug | View debugger controls, variables and call stack |
| Debug Console | Debugger-specific output and evaluation, not always the same as a shell |

Do not copy arbitrary commands into the Debug Console. Evaluating a Python expression there can run code. Inspect only the provided `message` and `unused` variables, preferably through the Variables view.

### 5.3 Safe configuration choices

Use only the approved installed extensions already available. The Python extension, a formatting extension, a linting extension and the Python Debugger extension may have separate responsibilities. Do not install several overlapping tools simply to make a warning appear. Current Python integrations use dedicated tool extensions for linting and formatting; old generic `python.linting.*` and `python.formatting.*` settings are not supported by the modern Python extension. Do not apply old tutorials blindly.

Prefer manual formatting and a single selected provider for this exercise. In your new disposable workspace, inspect the effective `editor.formatOnSave`, `editor.formatOnPaste` and `editor.formatOnType` settings. If automatic formatting interferes with preserving the untidy fixture, use a plain editor to create the original, or make an authorized temporary workspace-level adjustment and record it. Do not change global settings or organizational policy. The following is an illustrative workspace setting fragment for Python files, not a required file to create:

```json
{
  "[python]": {
    "editor.formatOnSave": false,
    "editor.formatOnPaste": false,
    "editor.formatOnType": false
  }
}
```

`false` disables the named editor-triggered formatting behavior in the effective applicable scope. It does not disable every possible extension action, code action on save or auto-save itself. A workspace setting can be restricted or overridden by other applicable settings or policies. Inspect, rather than assuming the fragment has taken effect. Keep code actions from applying automatic fixes to the synthetic original; if necessary use the plain-editor route. Do not replace existing settings files with this snippet.

### 5.4 Trust and authorization

Follow Lesson 03: verify the tool and publisher before executing anything. Do not trust an unknown repository merely to enable debugging. Open only the new learner-owned directory. Do not attach to an existing service or other person's process, expose debug ports, inspect real credentials or customer records, or install software without authorization. A virtual environment is not a security sandbox. A debugger can read data in memory that never appears in the source file, so screenshots and debugger views require privacy care even when the source looks harmless.

## 6. Tools, commands and cross-platform procedures

### 6.1 Preparation and tool availability

Use a new empty `module18-lesson09-guided` folder in the authorized private learning workspace. This is not the later integrated `module18-guided` lab. Open the folder using the file manager or editor, then open a terminal there. Check the current directory before creating files. Reuse an approved interpreter from Lesson 06 when available; the examples below assume a fresh `.venv` created inside this directory, or an already verified disposable `.venv` intentionally associated with it. Do not overwrite an existing unknown environment. If necessary, create a new `.venv` using the verified base interpreter from Lesson 05. No additional software is required for the normal fixture or the built-in debugger if that module is present.

| Track | Location inspection | File listing | Environment creation if absent |
|---|---|---|---|
| Windows PowerShell | `Get-Location` | `Get-ChildItem -Force` | `python -m venv .venv` using verified `python` |
| Linux/macOS Bash or zsh | `pwd` | `ls -a` | `python3 -m venv .venv` using verified `python3` |
| Windows Command Prompt | `cd` (without arguments) | `dir /a` | `python -m venv .venv` using verified `python` |

On Windows, a verified launcher can be used instead of `python` only if you have established which installed runtime it will choose and no unauthorized automatic download occurs. Follow Lesson 04's manager/launcher checks. `-m venv` runs the standard-library environment creation module; `.venv` is its target path. It creates files and directories and normally bootstraps bundled pip. Do not run it in an existing unknown target. On distro-managed installations where venv support is missing, record a blocker and follow the approved route described in Lesson 06. No administrator privileges or execution-policy changes are necessary to invoke an existing environment directly.

### 6.2 Interpreter and working-directory verification

**Windows PowerShell:**

```powershell
Get-Location
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys, os; print(sys.executable); print(os.getcwd()); print(sys.prefix != sys.base_prefix)"
```

**Linux/macOS Bash or zsh:**

```bash
pwd
./.venv/bin/python --version
./.venv/bin/python -c "import sys, os; print(sys.executable); print(os.getcwd()); print(sys.prefix != sys.base_prefix)"
```

**Windows Command Prompt:**

```bat
cd
.venv\Scripts\python.exe --version
.venv\Scripts\python.exe -c "import sys, os; print(sys.executable); print(os.getcwd()); print(sys.prefix != sys.base_prefix)"
```

The PowerShell `&` is the invocation operator. The Unix `./` prefix explicitly starts from the current directory. `--version` reports the chosen Python version. `-c` executes the supplied quoted inspection statement. `sys.executable` identifies the runtime executable, `os.getcwd()` the process working directory and the prefix comparison supports identification of a normal venv. These inspections do not modify the project's source. Expect a project-local interpreter path, intended working directory and `True`. If these do not match, stop and reconcile before proceeding. Do not share raw user paths.

### 6.3 Normal program execution and immediate status capture

Run after creating the five-line fixture in Section 4. Do not type the expected output as if it were a command.

**PowerShell:**

```powershell
& .\.venv\Scripts\python.exe quality_demo.py
$LASTEXITCODE
```

**Bash/zsh:**

```bash
./.venv/bin/python quality_demo.py
echo $?
```

**Command Prompt:**

```bat
.venv\Scripts\python.exe quality_demo.py
echo %ERRORLEVEL%
```

The first line launches the explicit Python interpreter with the relative script filename. The second line reports the last relevant native process status; execute it immediately, at the normal prompt, before unrelated commands. In Command Prompt use separate prompt commands, not a single parenthesized batch block where variable expansion may differ. A clean default environment is assumed. Expected output is `Hello`, and expected status is 0. A terminal can merge stdout and stderr visually. Record stream separation as unverified if it has not actually been captured or inspected. The script does not write application files or use the network. Running any program is still an execution action; inspect supplied source first.

### 6.4 Optional formatter and linter CLI (Ruff example)

This route requires an already approved compatible Ruff executable. Do not run `uvx`, package installation or any command that downloads tools for this lesson. Verify executable identity before use. Bash/zsh: `command -v ruff`; PowerShell: `Get-Command ruff -All`; Command Prompt: `where ruff` (lists possible matches, not proof of actual resolution). If you cannot identify the executable confidently, skip this route. Use `ruff --version`, `ruff check --help` and `ruff format --help` to verify supported options. Use only in the disposable folder. The following commands use the identified `ruff` command in all three shells; substitute a verified explicit path if needed.

```bash
ruff format --isolated --no-cache --diff quality_demo.py
ruff check --isolated --no-cache --no-fix --select F841 quality_demo.py
```

Run each separately and capture its status immediately using the matching shell method above. The first is a formatting preview; the second selects one lint rule and disables automatic fixes.

| Component | Meaning | Scope or implication |
|---|---|---|
| `format` | Formatting operation | Parses and proposes presentation changes |
| `--diff` | Show proposed formatting difference | Does not write formatted source back; a difference can cause nonzero exit |
| `check` | Lint analysis | Reports selected diagnostics |
| `--select F841` | Select unused-local-variable rule | Deliberately narrow rule coverage |
| `--no-fix` | Disable applying lint fixes | Prevents this explicit lint operation from rewriting source |
| `--isolated` | Ignore configuration files | Avoids inherited project/user configuration for this demonstration |
| `--no-cache` | Avoid cache use in this operation | Keeps analysis separate from cached results; inspect local generated state if needed |
| `quality_demo.py` | Exact input file | No recursive whole-project scan |

A formatting diff and a reported F841 are expected for the original fixture with compatible Ruff behavior and options. Ruff's usual status convention is 1 for a detected issue/difference in these modes, 0 for none, and 2 for an abnormal tool failure. Read the actual diagnostic and applicable version help; do not interpret every nonzero value as a Python runtime crash. If a flag is unavailable or the tool returns an unexpected error, record it instead of weakening security or changing global configuration. The tool itself still executes; use trusted software and avoid untrusted environment settings.

After preserving the original, optional live formatting of **only the copy** is allowed:

```bash
ruff format --isolated --no-cache quality_demo_formatted.py
```

This command may overwrite the named copy's source text in place. Verify the exact filename and backup first; do not substitute `.` or a directory. No auto-fix command is required. If a different approved formatter is available, use its documented preview/check mode or format only the disposable copy through VS Code and record the tool. Do not claim that a hand-edited example was generated by a formatter.

### 6.5 Optional local debugger CLI — Python `pdb`

`pdb` is a standard-library debugger on normal supported CPython installations. No third-party debugger package is necessary for this route. It starts and executes the supplied program under debugger control. Before using it, inspect whether `.pdbrc` exists in the current directory or your home directory; `pdb` can read and execute debugger commands from these files. In a new folder there should be no local `.pdbrc`. If an existing home configuration is present and not known/approved, do not modify or bypass the owner's configuration: skip this route or use an approved debugger. Use the file manager to inspect the presence of those names, with hidden files visible; do not display unrelated contents. A custom Python startup or debugging configuration can also affect behavior. Stop if unexpected commands run or if the debugger accesses non-lab files.

| Shell | Start the debugger on the exact original fixture |
|---|---|
| PowerShell | `& .\.venv\Scripts\python.exe -m pdb quality_demo.py` |
| Bash/zsh | `./.venv/bin/python -m pdb quality_demo.py` |
| Command Prompt | `.venv\Scripts\python.exe -m pdb quality_demo.py` |

`-m pdb` runs the debugger module; `quality_demo.py` is the target. The normal shell prompt is replaced temporarily by a debugger prompt. Enter the following commands **inside `(Pdb)`**, one at a time, not at the OS shell. Commands are listed here for reference; the detailed sequence is in Section 7.

| Debugger command | Meaning | Expected observation |
|---|---|---|
| `break 4` | Set breakpoint on original line 4 | Confirmation of breakpoint location |
| `continue` | Run until next stop | Reaches line 4 before printing |
| `p message` | Display representation of current local value | `'Hello'` or equivalent representation |
| `p unused` | Display representation of the integer | `1` |
| `where` | Show stack frames | Active `demo` and caller frame |
| `next` | Step over current source line | `Hello` printed; may stop on function return |
| `continue` | Resume execution | Target finishes; CLI may restart it and stop at entry |
| `quit` | Exit debugger | Returns to shell; may abort the restarted target |

The original file has exactly five lines. If you add a comment or blank line, breakpoint numbering changes; use the actual executable print line instead. Do not paste the prompt label `(Pdb)` itself. Debugger displays include extra text and may restart a finished target when invoked using `-m pdb`; quit at the next prompt instead of continuing a second time. Normal program output and exit evidence must be collected separately using Section 6.3. Do not treat the debugger's own exit code as the target's ordinary exit status.

### 6.6 Optional graphical debugging in VS Code

If the approved Python and Python Debugger extensions are available, open only the new folder, select its verified `.venv` with Python: Select Interpreter, open the exact saved `quality_demo.py`, and place a breakpoint in the margin at `print(message)`. Choose Python Debugger: Debug Python File from the run dropdown, or the equivalent Python File action in Run and Debug. Avoid creating persistent launch configurations unless necessary and authorized; no custom launch file is required here. Check the interpreter indication and debug context. A custom existing launch configuration can specify a different interpreter, file or working directory; do not run it blindly.

The debugger should stop before the print line if that breakpoint is reached. Inspect the Variables and Call Stack views, step over the print, continue to completion, and stop the session if it remains active. Do not enter real values, connect to remote processes or expose a network port. If a breakpoint does not bind, verify the executable line, selected file and tool availability; use the local `pdb` alternative or mark graphical execution pending.

## 7. Guided practical activity — compare source analysis and runtime observation

### 7.1 Goal, required resources and boundaries

The goal is to distinguish layout, static diagnostics, runtime state and behavioral verification by examining the same five-line supplied program. Use approximately 60–90 minutes as a flexible study estimate. You need an authorized local directory, an approved text editor and an existing compatible Python installation with venv support for the complete local activity. `pdb` is normally included in CPython. A formatter/linter and the VS Code debugger are optional if already approved. No internet, subscription, cloud resource, GPU, package download, network listener, administrator privilege or new extension installation is required.

| Access condition | Practical track |
|---|---|
| Existing approved Python, editor and debugger | Run the supplied fixture and observe a breakpoint; choose GUI or CLI debugger |
| Existing approved Python, but no third-party quality tools | Run the fixture and use `pdb` if approved and available; compare the supplied formatting example and diagnostic illustration |
| Existing approved formatter or linter | Perform the relevant preview/analysis on the synthetic fixture; no automatic lint fixes |
| No usable interpreter or restricted execution | Complete the conceptual paper exercise only; record runtime, formatter/linter and breakpoint observations as pending unless actually performed |

Never treat the last track as proof of execution. Record unavailable operations and the minimum authorized next step. Do not use another person's workspace or a real application to compensate for unavailable tools.

### 7.2 Step 1 — create and identify the lab

Create `module18-lesson09-guided` as a new empty folder using your file manager. Within it create the exact five-line `quality_demo.py` from Section 4.1. Save it using a plain editor if automatic formatting or code actions would alter it. Create a second copy of that original named `quality_demo_formatted.py` using the file manager; do not overwrite a file that already exists. You may save your observations as `evidence.md` after redacting them. The example tree is separate from the curriculum project tree.

```text
module18-lesson09-guided/
├── quality_demo.py              # preserved original, five lines
├── quality_demo_formatted.py    # disposable copy for comparison
├── .venv/                       # generated local environment, if created
└── evidence.md                  # optional sanitized observations
```

Use Section 6.1 to verify the directory and prepare the environment only if required. Then run the appropriate Section 6.2 inspection commands. Confirm that the editor and shell refer to the correct folder. Check that the saved original is still untidy on line 2, contains the unused variable on line 3 and has the print statement on line 4. If the file manager hides extensions, verify that the file is really named `quality_demo.py`, not `quality_demo.py.txt`.

**Record:** platform, shell, approved interpreter version and redacted identity, prefix check, workspace scope and available tools. A missing formatter does not imply that Python is missing. A missing debugger extension does not imply that `pdb` is unavailable.

### 7.3 Step 2 — predict, run and compare

Before running any command, predict the output and status. Explain why assigning `unused` does not print its value. Use the ordinary execution commands in Section 6.3 on `quality_demo.py`. Observe the output and capture status immediately.

**EXPECTED (not an actual transcript):**

```text
Hello
0
```

The first line is the program's expected visible output. The second is the shell's separately displayed status. If your terminal shows additional shell or editor messages, distinguish them from program output. Record stdout and stderr separately only to the extent that you actually observed them. If the output differs, do not format or debug yet: verify the exact saved file, interpreter and cwd first.

### 7.4 Step 3 — inspect a formatting difference

Choose one route:

**Route A — approved formatter available.** For an already approved Ruff CLI, execute the preview command in Section 6.4 on the preserved original. Inspect the proposed diff without applying it. If using another approved formatter, follow its verified preview procedure. If only VS Code Format Document is available, first ensure the original has been preserved, switch the active tab to `quality_demo_formatted.py`, verify the filename and use Format Document from the Command Palette only on that copy. If multiple providers are offered, choose an already approved one and record its name. This action may edit the buffer and auto-save may update disk. Save the copy intentionally and inspect the change. Do not format the original.

**Route B — no formatter available.** Replace only the disposable copy's contents using the illustrative formatted version from Section 4.2. This is a manual comparison, not real formatter output. Label actual formatter execution PENDING. The supplied example demonstrates intended layout changes without requiring a download.

For Route A with Ruff, use the file-scoped formatting command in Section 6.4 only on the copy after preview and backup verification. Whether Route A or B, compare the two saved files side by side. Check that both still assign `Hello`, keep `unused = 1`, print the same variable and call `demo()`. A valid formatter might adjust other harmless layout details; investigate unexpected semantic edits rather than accepting them.

VS Code can compare files via its Explorer comparison actions when available. Alternatively, open the two files in separate tabs or windows and compare visually. On Linux/macOS the following read-only text comparison is optional:

```bash
diff -u quality_demo.py quality_demo_formatted.py
```

`-u` requests a unified diff; the two relative paths are the original and the copy. The command does not edit them. Expected: layout differences. Conventional `diff` statuses are 0 for no differences, 1 for differences and a value greater than 1 for trouble; capture immediately if you use it. On Windows use side-by-side visual comparison to avoid confusing shell aliases and file-compare programs. The comparison tool is separate from the formatter; a diff is a description of text changes, not a proof of behavioral equivalence.

Now run the copy under the same interpreter and capture status. Use the matching command below, then the matching status command in Section 6.3.

| Platform / shell | Execute the copy |
|---|---|
| PowerShell | `& .\.venv\Scripts\python.exe quality_demo_formatted.py` |
| Bash/zsh | `./.venv/bin/python quality_demo_formatted.py` |
| Command Prompt | `.venv\Scripts\python.exe quality_demo_formatted.py` |

Expected: `Hello` and status 0. Compare with your original run. If the original changed unexpectedly, stop and investigate; preserve the current files rather than overwriting unique evidence. Matching results support only the selected fixture behavior, not general semantic equivalence.

### 7.5 Step 4 — interpret a lint diagnostic

If an approved linter is integrated in VS Code, open the preserved original and view the Problems panel. Save the file if required by the tool. Identify the diagnostic provider and rule. Inspect the tool's Output channel if it reports an error or fails to start. If the approved Ruff CLI is available, run the file-scoped `check` command in Section 6.4 with `--select F841` and `--no-fix`.

**ILLUSTRATIVE diagnostic (not an executed transcript):**

```text
quality_demo.py:3:5: F841 — Local variable 'unused' is assigned but never used
```

A location convention like `3:5` usually describes line 3 and column 5; exact message layout and severity vary. The line number assumes the original five-line file. A tool's location can refer to a buffer rather than saved disk state. Confirm which snapshot was analyzed.

Explain the finding: line 3 assigns a local value; the later print reads `message`, not `unused`. The assignment is intentionally retained. Do not use `--fix`, suppress the warning or delete the local merely to get a clean report. If the expected diagnostic does not appear, record the actual result and check whether the relevant rule is enabled and the linter ran. If no linter exists, interpret the supplied example and mark actual linting PENDING.

### 7.6 Step 5 — observe one local breakpoint

Make sure the original still has five lines, and select it rather than the formatted copy. Predict `message` and `unused` before starting. At the breakpoint before line 4, expect both assignments to be complete and the ordinary print not yet executed. Choose one approved debugger track.

**Track A — VS Code:**

1. Select the verified project interpreter. Open the saved original in the authorized folder.
2. Set one breakpoint on `print(message)` using the editor margin.
3. Start the Python File debugging action, as described in Section 6.6. Observe the target file and stop location. If the debugger runs a different file, stop rather than continuing unknown code.
4. In the Variables view inspect `message` and `unused` in the `demo` frame. In Call Stack identify the calling module. Record only synthetic values and redact paths.
5. Step over `print(message)`, observe output and the next stop or return. Continue to completion. Stop debugging if it remains active. Remove the synthetic breakpoint afterward if desired.
6. Run the normal fixture independently again and capture status; the debug session is not the baseline status measurement.

**Track B — `pdb`:**

Use the local debugger command from Section 6.5 after checking for unapproved debugger startup files. At the first `(Pdb)` prompt enter:

```text
break 4
continue
```

Inspect the stopped source line. If the debugger did not stop at `print(message)`, do not proceed blindly; verify the file and breakpoint. At the stop enter these commands one at a time:

```text
p message
p unused
where
next
```

**EXPECTED conceptual trace (not exact console output):**

```text
Breakpoint at quality_demo.py, line 4
Current line: print(message)
message representation: 'Hello'
unused representation: 1
Active call: demo, called by the module
After next: Hello
```

`where` may show additional runtime frames. Its ordering and the line representation depend on debugger version. After stepping, if you are still stopped in the finishing program, type `continue`. If the CLI restarts at the beginning after normal completion, type `quit` at the restarted prompt; do not accidentally execute another run. If stepping itself has already restarted the program, quit directly instead. At the ordinary shell prompt run the original normally again to verify its standalone output/status.

**Track C — no approved debugger:** Draw the stack diagram from Section 3.5 with your predicted values. Explain the meaning of stepping over the print and distinguish a suspended execution state from completed execution. Mark the actual breakpoint and variable-inspection checks PENDING. A paper prediction is not a debugger observation.

### 7.7 Step 6 — evaluate the evidence and preserve files

| Evidence item | What to record | Success condition or limitation |
|---|---|---|
| Original source | File name and preserved contents | Unchanged five-line fixture |
| Interpreter and cwd | Redacted identity, version, prefix and root | Matches intended environment |
| Ordinary original run | Actual output and status | Meets output/status contract if observed |
| Formatting | Provider/version, diff or supplied comparison | Actual formatter operation or honest pending flag |
| Ordinary copy run | Actual output and status | Matches defined original behavior if observed |
| Linting | Provider/rule/message or reason unavailable | Correct interpretation; no auto-fix |
| Breakpoint | Tool, line and active frame | Real stop or pending |
| Variable and stack | Observed values and caller, or predicted diagram | Correct distinction between runtime evidence and prediction |
| Security | Scope, no credentials, no unauthorized changes | All operations remain in approved lab |

Use evidence categories from the module README: OBSERVED for actual execution or inspection, EXPECTED for a prediction, ILLUSTRATIVE for invented explanatory output, SUPPLIED for provided fixture or scenario, and PENDING for an unavailable operation. A diagnostic from the roadmap's example is SUPPLIED/ILLUSTRATIVE, not a new OBSERVED result. Record date, tool version, operation and interpretation. If sharing a transcript, remove personal paths and other unrelated data. Do not change actual output to match an expectation.

Stop all debugging sessions when finished. Keep the original, copy and sanitized evidence in the private lab. Generated environments can remain for review; there is no required destructive cleanup. If you later remove a disposable workspace, use a file manager only after verifying its identity, preserving necessary evidence and ensuring no unique work is lost. Do not clean shared directories or delete an unknown `.venv`.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Industry-relevant scenarios

| Domain | Example engineering problem | Appropriate use and limitation |
|---|---|---|
| Software engineering | Code review contains unrelated spacing changes | Adopt a shared formatter and review the diff; formatting does not verify feature behavior |
| Data engineering | A record unexpectedly contains a null-like value | Use a local debugger on a synthetic fixture to inspect the value before transformation; never inspect live customer records in a beginner exercise |
| DevOps / SRE | A helper script exits normally but produces an invalid status message | Compare expected output and actual output; avoid treating process exit as sole verification |
| Backend engineering | A function returns an unexpected value | Debug a reproducible local example, inspect inputs and return path; avoid attaching to a live service |
| ML engineering | Training script has an unused configuration variable | A lint warning may identify dead configuration; review intended use, not blindly delete it |
| MLOps | A pipeline environment differs from the developer's editor context | Verify interpreter, tool versions and dependency environment before interpreting diagnostics |
| Generative AI engineering | A synthetic response-parsing fixture yields the wrong string | Compare a known output contract and inspect runtime state locally; never print real API keys or private prompts |

These are applications of the current mental model, not tasks to implement now. For instance, debugging an ML program may later require controlling random seeds, data versions, hardware and asynchronous execution. That complexity does not belong in this introductory lesson.

### 8.2 Trade-off matrix

| Decision | Benefit | Trade-off and appropriate response |
|---|---|---|
| Consistent team formatter | Less review noise and stable layout | Large reformatting changes can obscure functional edits; separate and review them |
| Automatic format on save | Convenient consistent formatting | Unexpected rewrites are possible; preserve original work and use approved settings |
| Broad lint rule set | More potential issues detected | More noise, false positives and onboarding effort; choose relevant rules intentionally |
| Automatic lint fixes | May reduce repetitive edits | Can alter behavior or remove useful context; review scope and changes; not used here |
| Static type checking | Helps detect some mismatched assumptions earlier | Depends on annotations and modeling; does not enforce all runtime values |
| Interactive debugging | Precise inspection of a selected execution path | Pauses execution, changes timing and can reveal sensitive memory; use synthetic local data |
| Manual output checks | Simple for a tiny fixture | Limited coverage and repeatability for larger projects; automated testing taught later |
| Bundled extension tools | Easier installation and integration | May differ in version from terminal tools; record actual tool identity |
| Project-pinned tool versions | More repeatable results | Requires maintenance and compatibility review; no new package setup required in this lesson |

### 8.3 A disciplined investigation workflow

1. Define the expected behavior before touching the code.
2. Confirm the workspace, saved file, interpreter and relevant tool identity.
3. Reproduce the symptom in a disposable synthetic case.
4. Choose the tool that addresses the question: formatter, linter, type checker, debugger or behavioral check.
5. Inspect evidence, formulate a plausible explanation and identify alternative explanations.
6. Preserve original text before a change; change one thing at a time.
7. Repeat the relevant observation and the original behavior check.
8. Record results and remaining limitations. Stop if scope, authorization or privacy becomes uncertain.

Do not format an entire repository to diagnose a single variable. Do not change interpreter, rule settings and code at once, because this makes it difficult to determine the cause. Do not suppress warnings just to obtain a green indicator. A useful quality process is one whose evidence supports the engineering decision, not one that merely produces a favorable status.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic decision table

| Symptom | First observation | Plausible explanation | Smallest safe action | Verify afterward |
|---|---|---|---|---|
| Format Document is unavailable | Active file language, approved extensions, Workspace Trust | No provider, wrong language mode or restricted tool | Inspect installed provider and file; use supplied comparison if unavailable | Correct file and a known provider or documented pending status |
| File formatted before baseline | Original saved text and effective auto-actions | Format on save/paste/type or another code action | Preserve current file; use new synthetic original in plain editor | Original five lines intact and copy separate |
| Formatting and linting disagree | Tool identity and configuration | Different responsibilities or overlapping rules | Review diagnostics and actual diff; do not cycle auto-fixes | Selected role explained and output contract retested |
| Linter reports no warning | Provider, rule, file inclusion, Output channel | F841 disabled, wrong scope, stale buffer or analysis failure | Inspect configuration; optional approved narrow CLI check | Actual diagnostic or honest reason for absence |
| Linter shows diagnostics but program runs | Rule identifier and ordinary output/status | Static issue not an execution failure | Interpret rule in context; no forced deletion | Correct distinction between diagnostic and behavior |
| Editor and CLI report different findings | Provider/version, target file, rule configuration | Different bundled executable or rules; unsaved changes | Save intended file, inspect versions and settings | Compare matching inputs and tool versions |
| Python cannot find the file | Current directory and filename | Wrong cwd or hidden extension | Open intended folder or use verified path | Explicit normal run succeeds |
| Debugger runs wrong interpreter | Status indication and debug context | Launch configuration override or wrong selection | Stop session; choose verified interpreter and local Python File action | Correct runtime identity and breakpoint context |
| Breakpoint stays unbound or never hit | Actual file, line and reachable call | Non-executable line, wrong target, no function call or debugger unavailable | Stop, select the correct executable line and fixture; use approved `pdb` if appropriate | Actual pause at print or pending |
| Variable not visible | Selected stack frame and current line | Wrong frame or assignment not yet executed | Select `demo` frame at line 4 | `message` and `unused` visible with expected values |
| Debugger restarts after printing | Prompt and current line | `pdb` command-line restart behavior | Quit at restart; do not continue another run | Ordinary shell prompt restored |
| Program exits 0 but prints wrong text | Expected output vs observed text | Logic or input contract mismatch | Inspect synthetic value before print; run known correct fixture | Contract outcome evaluated separately from status |
| Security or permission warning | Exact operation and authority | Restricted environment, unapproved software or data | Stop; ask authorized owner; use conceptual alternative | No policy bypass or exposure; record pending |

### 9.2 Worked troubleshooting example — diagnostic absent

Suppose your program prints `Hello` and the Problems panel is empty. You expected an unused-variable warning. These are the facts: the run produced the expected visible output, and the panel currently contains no relevant item. Neither fact establishes that the linter ran successfully.

Potential explanations include: no linter extension, rule F841 not enabled, another tool uses different rules, the analyzer examined a different file or buffer, the file is excluded, or initialization failed. First inspect the provider and Output channel. If a trusted compatible Ruff CLI already exists, the isolated single-file rule check can provide a separate observation. Do not install unrelated extensions or remove the variable simply to obtain a desired diagnostic. If the narrow check reports F841, it supports the analysis for that specific tool invocation, not every editor configuration.

### 9.3 Worked troubleshooting example — correct layout, wrong result

A neatly formatted fixture prints `Goodbye`, but the requirement is `Hello`. A formatting check may pass. A linter may report only the unused variable. Use a normal execution record to establish the mismatch, then inspect the value at the print line under a debugger. If the value is `Goodbye`, the observed state explains why that statement prints it; it does not prove why every earlier decision in a larger system occurred. Compare with the intended source and expected contract. For this synthetic fixture, the supplied correct source is the reference. Do not change actual evidence to fit it.

### 9.4 Stop and escalate criteria

Stop if a tool asks to run unapproved code, an unknown startup script is present, the debugger attaches to an unintended process, a real secret or customer value appears, a command targets existing non-lab files, an operation requires policy changes, or a previously unknown write is about to occur. If your device is restricted, record the exact gap and seek authorized help. Do not disable Workspace Trust, execution policies, signature checks or organization controls to complete a lesson.

## 10. Independent practice and evidence collection

Use a new `module18-lesson09-independent` directory; do not copy the previous `.venv`, debugger configuration or evidence report. If Python is available, reconstruct a fresh environment using the verified base interpreter as in Lesson 06, or explicitly use another approved disposable interpreter and document the deviation. No new tool downloads are required. Work without following the guided sequence line for line; use the command reference only when necessary.

### 10.1 Task A — choose the correct engineering operation

For each scenario, choose the primary operation and explain what it cannot establish:

| Scenario | Your answer |
|---|---|
| Valid code contains inconsistent assignment spacing | |
| An imported module is never used | |
| A declared integer expectation is paired with a string | |
| A runtime value differs from your prediction | |
| A program prints an unexpected label while exiting 0 | |
| A formatter and linter both report success, but a business requirement is not met | |

Suggested reasoning after attempting: formatting; linting (with applicable unused-import rule); type checking; debugging; behavioral verification followed by targeted diagnosis; behavioral verification. In every case, choose further evidence as necessary rather than assuming one tool proves correctness.

### 10.2 Task B — distinguish behavior from layout

Create two new files from the supplied examples: `quality_demo.py` (Section 4.1) and `wrong_value.py` (Section 4.4). Read the requirements and predict their output before executing them. Use the intended interpreter to run each, capturing status immediately. The expected contract is `Hello` plus newline with normal exit. Classify each observed result against that contract. Use the same ordinary execution syntax from Section 6.3, changing only the script filename to `wrong_value.py` for the second run.

If a formatter/linter is approved, repeat only the appropriate file-scoped preview or diagnostic on one fixture and explain whether it can detect the output contract violation. If not available, compare the supplied formatted text and diagnostic conceptually. Preserve both files. Do not delete the intentionally unused variable. Your report must explain why layout and a successful exit code cannot establish the required output.

### 10.3 Task C — inspect the wrong value

For the `wrong_value.py` fixture, predict its local value before printing. Place a breakpoint at `print(message)` using the appropriate tool and actual line number (line 4 in the supplied text). Inspect the `demo` frame and value without modifying it. Step over, observe what is printed and end the session. Then compare with the normal output result. If no debugger can be used, draw the expected frame and label the live observation PENDING. Do not change `message` through the debugger; the point is to observe the failure, not manufacture a pass.

### 10.4 Task D — diagnose a supplied mismatch

SUPPLIED scenario: the editor's Problems panel is empty, but an approved isolated CLI check reports F841 for the same saved file. The debugger also appears to have launched another interpreter. Write a short evidence-based investigation plan. Identify the independent tool identities, rule sets, interpreter, workspace, cwd and file snapshot you would inspect. Describe the safest next action for each discrepancy and how to verify it. You do not need to deliberately misconfigure your real workstation.

### 10.5 Evidence template

| Field | Your record |
|---|---|
| Date / authorized workspace | |
| Platform, shell, interpreter and relevant tool version | |
| Fixture and intended behavior | |
| Prediction | |
| Operation / command | |
| Actual observation or pending reason | |
| Evidence class | |
| Interpretation and alternative explanation | |
| Safety check | |
| Follow-up verification | |

Keep evidence private or share only a redacted summary. If a required capability is unavailable, provide a correct conceptual explanation and leave the practical status pending rather than claiming completion. Record a single safe remediation step, if available, before repeating a failed operation.

## 11. Knowledge assessment — attempt before viewing answers

### 11.1 Questions

1. What is the difference between syntax, source style and program behavior?
2. What does a formatter primarily do? Why should you preserve the original before using one?
3. Why can Python whitespace be semantically significant?
4. What is a linter, and what is a lint rule?
5. Does a linter normally execute the target application's instructions? Is linting untrusted code automatically safe?
6. Why might a rule detect an unused local variable inside `demo()` but not a module-level assignment?
7. Does a formatter automatically remove unused variables? Explain the operation distinction.
8. What does a static type checker attempt to determine? Do Python annotations alone enforce types at runtime?
9. What is a breakpoint? What is the difference between a breakpoint and a completed execution?
10. What is a stack frame? How does the call stack help diagnose a program?
11. Distinguish step over, step into and continue.
12. At the breakpoint on line 4 of the original fixture, what are the values of `message` and `unused`? Has the print executed yet?
13. Why might a debugger display `'Hello'` while the program prints `Hello`?
14. What is the difference between a behavioral test and simply running a program?
15. If a program exits 0 but prints `Goodbye` instead of the required `Hello`, how do you classify it?
16. What is the difference between a VS Code extension and the underlying formatter or linter executable?
17. Can the selected Python interpreter, debug interpreter and linter's underlying tool differ? What evidence would you inspect?
18. What should you inspect if an expected linter warning is missing?
19. Why is `ruff format --diff` safer than formatting the original directly for this exercise? What does a nonzero difference status mean?
20. Why are `--no-fix`, an exact filename and a disposable directory important for the optional lint command?
21. Why must a debugger not be attached to a live production service or used to inspect real secrets for this lesson?
22. Why do you check for unapproved `.pdbrc` files before starting `pdb`, and why might its CLI return to the program start after completion?
23. If you manually create the supplied formatted example because no formatter is installed, how should you label the evidence? Does a stack diagram demonstrate a live breakpoint?
24. A colleague has valid formatting, an unused-import warning and an incorrect runtime value. Which operations address the three concerns, and what final verification is needed?

### 11.2 Answer key

1. Syntax concerns valid language structure; style concerns presentation conventions; behavior concerns execution under given conditions.
2. It proposes or applies consistent layout. Write mode or editor auto-save may overwrite text, so preserve an original and review the difference.
3. Indentation groups Python statements; spaces inside strings may change the value. Not every whitespace edit preserves meaning.
4. A source analysis tool; a rule specifies a pattern or property it checks and can report as a diagnostic.
5. Usually it analyzes source without ordinary target execution. The linter, configuration and plugins may execute code; trusted authorized tools are still necessary.
6. The function local can be determined unused within its scope, whereas a module-level name might be imported or accessed externally. The selected rule and scope determine behavior.
7. No. Formatting concerns layout; removing a variable is a source transformation or lint fix with possible semantic consequences.
8. It checks consistency with type expectations using source and available information. Ordinary Python annotations are not automatic runtime enforcement.
9. A request to pause at a reachable location. A breakpoint leaves execution suspended; completion occurs only when the run finishes or is terminated.
10. An active call's runtime context. The call stack shows active call relationships and helps identify the relevant frame and its local state.
11. Step over runs the current line without intentionally stopping inside its calls; step into attempts to enter a called function; continue resumes until another stop or completion. Exact behavior depends on runtime and other breakpoints.
12. `message` is `Hello`, `unused` is `1`; the print line has not yet executed at the intended pre-line stop.
13. The debugger commonly shows a representation with quotes; print outputs string contents.
14. A test compares an observation with an explicit expected result; running alone produces observations without necessarily evaluating a contract.
15. Normal process termination but failed output contract. Record these separately.
16. The extension integrates editor features and may bundle or invoke another tool; the underlying tool performs source analysis or formatting.
17. Yes. Inspect editor selection, launch configuration, runtime executable, cwd, tool version, extension logs and the exact saved file.
18. Provider availability, rule enablement, applicable scope, file inclusion, saved/buffer state and tool errors. Do not invent a diagnostic.
19. It proposes a text difference without writing formatted source back. In a compatible Ruff diff invocation, nonzero status may indicate changes are needed, not that the Python program crashed; examine the actual status/message.
20. They prevent automatic lint fixes, restrict the operation to a known file and protect existing work from unintentional changes. The tool itself still executes.
21. Debugging can suspend execution, affect service availability and disclose in-memory data; only a synthetic local authorized target is appropriate.
22. The CLI can execute startup debugger commands from `.pdbrc`; unknown configuration can change behavior. Module-mode `pdb` can restart a finished target automatically, so quit at the next appropriate prompt.
23. Label the comparison SUPPLIED/ILLUSTRATIVE (with actual manual file comparison OBSERVED if performed); live formatter execution remains PENDING. A stack diagram is conceptual, not real breakpoint evidence.
24. No formatting change is needed merely for valid layout; inspect the lint warning with a linter; debug the runtime value; verify actual behavior against an explicit contract after any authorized change.

**Formative target:** aim for at least 20 of 24 correct, with Questions 3, 5, 15, 20, 21, 22 and 23 answered correctly. This lesson-level target guides remediation; it does not replace the module project rubric. Revisit the relevant concept, explain it in your own words, and attempt an equivalent question if you miss it.

## 12. Mastery verification and curriculum transition

### 12.1 Demonstrate the mental model

Without notes, draw the following relationships in your own words and explain the evidence produced at each branch:

```text
Source file / buffer
  |-- formatter -----> layout edits / preview
  |-- linter --------> selected static diagnostics
  |-- type checker --> type-related findings
  `-- interpreter ---> running program ---> output and status
                          |
                     debugger: stop, inspect, step, resume
                          |
                 compare behavior with expected contract
```

The diagram shows distinct activities, not a mandatory ordering or a requirement to install all tools. Debugger observations complement the normal run; the test compares an actual behavior with a separately defined expectation.

### 12.2 Lesson mastery gates

| Gate | Required evidence | Status interpretation |
|---|---|---|
| Tool-role reasoning | Distinguish formatter, linter, type checker, debugger and test | PASS when explanations are correct |
| Safe setup | Approved new workspace, verified interpreter, exact synthetic files | PENDING if unavailable; STOP on unsafe scope |
| Ordinary execution | Original and copy output/status comparison | PASS when actual behavior matches contract; PENDING if not run |
| Formatting understanding | Review a real diff or supplied comparison; original preserved | Conceptual pass possible; real formatter capability pending if unavailable |
| Lint understanding | Interpret an actual or supplied unused-local diagnostic | Conceptual pass possible; real lint capability pending if unavailable |
| Debugger capability | Actual stop, selected frame, inspected variable, step and resume/stop | PENDING if no real breakpoint was observed |
| Correctness distinction | Explain wrong-but-zero fixture and its failed contract | PASS for correct interpretation and observed result where execution available |
| Evidence integrity | Honest classifications, no real sensitive data, limitations recorded | Mandatory; remediate misclassified evidence |

Use PASS for achieved knowledge or an actually demonstrated capability, REMEDIATE for a correctable gap, PENDING for unavailable evidence, and STOP for a safety concern. Keep conceptual and practical status separate. A learner who explains a supplied breakpoint correctly but cannot use a debugger has conceptual understanding, not demonstrated interactive debugging skill. The module's later assessment establishes its own required practical gates; this lesson does not replace them.

### 12.3 Teach-back checklist

- Explain which tool you would use for inconsistent spacing, an unused import, and an incorrect runtime value.
- Describe why a lint warning and a program error are different things.
- Show the preserved original and the compared copy, and explain how you verified the output rather than simply accepting the diff.
- Show an observed breakpoint and local value or explicitly mark live debugging pending.
- Explain why correct interpreter selection and a verified saved file matter to troubleshooting.
- Name one safety risk of source rewriting and one of runtime inspection, and explain your safeguard.
- Distinguish a supplied diagnostic or expected output from your own actual observation.

### 12.4 Next scheduled file

`10-git-local-repositories-commits-and-working-tree.md`

In the next lesson, version control will provide a structured way to record and review changes instead of relying only on manual copies. The source-layout and diagnostic distinctions learned here will help you review changes and interpret evidence. Do not initialize Git, stage files or perform recovery commands as a requirement of this lesson. Wait for the next lesson and its scope-specific safety instructions.
