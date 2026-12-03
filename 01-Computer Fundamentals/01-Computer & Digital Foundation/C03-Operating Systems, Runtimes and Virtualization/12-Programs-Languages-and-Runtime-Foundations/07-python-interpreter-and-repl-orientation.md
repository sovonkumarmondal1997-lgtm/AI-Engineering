# 07 — Python Interpreter and REPL Orientation

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current lesson | `07-python-interpreter-and-repl-orientation.md` |
| Level | Foundational runtime operation; no prior Python programming proficiency required |

### 1.1 The central question

How do you turn a piece of Python source text into an actual computation, and how do you know which Python interpreter performed it?

In lesson 03, you learned that a compiler translates a representation and an interpreter carries out program behavior. In lesson 06, you learned that CPython normally compiles source into bytecode and uses its runtime to execute it. You now put those ideas into practice using a small, trusted Python program. You will start an existing interpreter, distinguish its interactive prompt from the operating-system shell, evaluate expressions, save a script and execute that script in a fresh invocation.

This is an orientation to a language implementation, not the beginning of the full Python programming course. The emphasis is on execution boundaries, predictable observations and reproducibility.

### 1.2 Prerequisites

| Earlier topic | What to recall |
|---|---|
| Lesson 01 | A program is a description of computation; a process is a running execution context. |
| Lesson 03 | Source, compiler and interpreter have different responsibilities. |
| Lesson 06 | A runtime supports execution; CPython bytecode is not the hardware's native instruction set. |
| `08-Operating-Systems-and-Process-Management/` | A process has a lifetime and execution state. |
| `10-Filesystems-Files-and-Data-Formats/` | A filename, path, directory and text file are different concepts. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Shell prompts, current directory, command execution and exit status. |

Before continuing, answer these three questions. What is the difference between a saved file and a process? What program interprets a shell command? Does a CPU directly understand Python source text? If uncertain, revisit the relevant earlier lesson. You only need basic arithmetic, an existing text editor and the ability to operate a terminal in your approved workspace.

### 1.3 Learning objectives

By the end, independently:

- Explain the distinction between Python as a language, CPython as an implementation, and an interpreter executable as a launchable program.
- Distinguish a terminal, operating-system shell and Python interactive prompt.
- Identify an already-installed, authorized Python 3 launcher; check its version and the executable reported by the running interpreter.
- Explain the read–evaluate–print loop (REPL), including when it displays a value and when it does not.
- Evaluate simple expressions and recognize assignment, function calls and explicit output.
- Explain the difference between interactive session state and a saved script, including why a fresh process does not inherit ordinary variable bindings from an earlier REPL.
- Start a REPL, leave it normally and execute a trusted `.py` file from the shell.
- Use a short `-c` command to check interpreter identity, and recognize simple shell, file-path and Python diagnostic boundaries.
- Record expected and observed results separately, sanitize evidence and identify environment blockers without changing global settings.

### 1.4 Scope and safety boundary

This lesson uses only simple arithmetic, assignments, `print()`, the built-in `sys` module and the interpreter's ordinary launch interface. Writing functions, loops, classes, package installation, virtual environment creation, environment-variable configuration, debugger use, detailed process creation, argument handling and full exception analysis belong to later lessons or disciplines. Do not install Python merely to finish this lesson without approved access. No network, cloud, administrator rights, external dependencies or GPU are required.

## 2. Fundamental mental model — language, interpreter and execution environment

### 2.1 Python is not a single executable

Python is a programming language: it defines the form and meaning of programs written in that language. CPython is a particular implementation of Python. It supplies the machinery that reads, translates and executes Python code. Other implementations can use different internal strategies while supporting the language to varying degrees.

An interpreter executable is a program that the operating system can launch. On a typical CPython installation, it is backed by native machine code and can depend on native libraries. The Python source file supplied to it is usually text, not the executable image containing the interpreter itself.

| Term | Meaning | Example |
|---|---|---|
| Python language | Syntax and semantics of programs | `2 + 3` |
| Python implementation | Software realizing the language | CPython |
| Interpreter executable | Program used to start the implementation | An installed `python3` or `python.exe` binary |
| Launcher | Command or program selecting or invoking Python | `python3` or Windows `py -3` |
| Python source file | Stored text containing Python code | `hello_runtime.py` |
| Interpreter process | A live execution context of the implementation | The process started for one REPL session |

The command name and the executable are not necessarily identical. A shell can resolve a command through its search rules, a launcher can select an installation, and a symbolic link can refer to another path. You should verify what actually runs, rather than infer it from a command name or an editor's label.

### 2.2 The execution layers

```text
User enters a command
          |
          v
Terminal displays input/output
          |
          v
Operating-system shell interprets the command
          |
          v
Selected Python executable starts (possibly through a launcher)
          |
          v
Python runtime in a process
          |
          +--> reads interactive input OR reads a saved script
          |
          +--> compiles/evaluates Python code using its implementation
          |
          +--> produces values and requested output
          |
          v
Native CPU execution and OS-managed resources
```

This is a conceptual layer map, not a captured trace or a claim about the exact process creation sequence on every operating system. The terminal is an interface, the shell interprets shell commands, and Python interprets Python code. The CPU executes native instructions, including the runtime's implementation. The operating system manages process resources and scheduling; it does not need to understand the meaning of `2 + 3` in Python.

### 2.3 A useful analogy and its limitation

A terminal is like the window through which you communicate with a worker. The shell is a dispatcher that understands requests to start tools. The interpreter is one of those tools, with a different vocabulary. If the dispatcher starts a calculator, typing arithmetic into the calculator is different from asking the dispatcher to start another tool.

Real systems are more flexible than the analogy: shells can themselves perform computations, terminals can be connected to many applications, and interpreters can be embedded inside other programs. The important lesson is to identify which component receives and interprets each input.

## 3. Recognize the terminal, shell and Python prompts

### 3.1 Three different things often called a shell

A terminal application presents a text-oriented input/output interface. An operating-system shell such as Bash or PowerShell reads commands and can launch programs. Python's interactive shell, also called a REPL, reads Python statements and expressions. These can occupy the same terminal window at different times.

For example, in a typical terminal, you start Python from the shell. While Python is running interactively in the foreground, it receives your input. When it exits normally, control returns to the shell. The window may look similar, but its active command language has changed.

| Prompt example | Usually indicates | What you type next |
|---|---|---|
| `$` | A POSIX-style shell prompt | Shell commands, such as `python3 --version` |
| `PS C:\sandbox>` | A PowerShell prompt | PowerShell commands, such as `py -3 --version` |
| `>>>` | Standard Python primary interactive prompt | Python code, such as `2 + 3` |
| `...` | Standard Python continuation prompt | The remaining lines of incomplete Python input |

Prompts can be customized. IDEs and alternative interactive environments may display different symbols. Use both the prompt and the context to identify the active tool. The examples use the ordinary CPython terminal REPL, not an IDE notebook or IPython.

**Do not type prompt characters or displayed results.** In a transcript such as the following, only `2 + 3` is entered by you. Python produces the `>>>` prompt and the line `5`.

```pycon
>>> 2 + 3
5
```

### 3.2 Follow a complete context switch

Here is an illustrative POSIX terminal transcript. The version banner is abbreviated, and actual text differs across installations.

```text
$ python3
Python 3.x.y ...
>>> 2 + 3
5
>>> quit()
$
```

Read it from top to bottom: the shell starts Python; Python shows its startup information; Python accepts an expression; Python displays the result; `quit()` requests termination; the shell is again ready for its commands. Do not enter the placeholder `3.x.y` yourself.

A shell command such as `python3 --version` belongs at the shell prompt, not at `>>>`. Conversely, Python source such as `print(2 + 3)` should be entered at the Python prompt or placed in a script, not pasted unquoted into an ordinary shell as a command.

If you accidentally type something inappropriate, stop and identify the active prompt before trying again. Do not interpret every diagnostic as a problem with Python's installation.

## 4. Identify and verify an existing Python interpreter

### 4.1 Choose one authorized launcher

Use the existing private workspace established in the stage overview. Start from your approved terminal and ensure your current directory is that workspace or a new empty lesson subfolder. Do not work inside unrelated repositories, system directories or another user's files.

The examples use `python3` as the shell command. Replace it with the same verified launcher throughout the lesson if yours differs. Common alternatives are shown below; the existence of any command is not guaranteed.

| Platform/shell | Read-only command lookup | Version check | Start Python |
|---|---|---|---|
| Linux/macOS, Bash or compatible POSIX shell | `command -v python3` | `python3 --version` | `python3` |
| Windows PowerShell with existing `py` launcher | `Get-Command py` | `py -3 --version` | `py -3` |
| Windows PowerShell with an existing `python` command | `Get-Command python` | `python --version` | `python` |

Run only the row applicable to your environment. If the first candidate is absent, another approved local command may be available. On Windows, an application alias can point to a launcher or a store prompt, not an installed usable interpreter. If an unexpected installation or store prompt appears, cancel it and record the blocker. Command lookup reports a resolution result; it is not a security certificate. Use only an installation whose origin and use are already authorized.

Do not run unfamiliar executables found on the internet, bypass an organizational restriction, add folders to global `PATH`, uninstall other versions, or use administrator privileges for this exercise. If no approved interpreter is available, do the paper exercises and mark live execution pending.

### 4.2 What does a version check mean?

At the operating-system shell, enter your selected version command. For a POSIX example:

```sh
python3 --version
```

A possible output is:

```text
Python 3.13.5
```

This is an example, not a required installed version. The three numbers conventionally represent major, minor and micro (patch) release components. Here the major version is 3, the minor version is 13, and the micro version is 5. Check that the output identifies Python 3. Different minor releases can have different behavior and supported libraries. Two separate installations can also report the same version number.

The `--version` option is interpreted by the Python command-line interface; it is not Python source code. An ordinary invocation prints version information and exits rather than opening an interactive prompt. A launcher may perform selection before passing control to the interpreter.

### 4.3 Verify the running executable

The version is not enough to identify the executable. Use this short, trusted inspection command from the shell:

```sh
python3 -c "import sys; print(sys.executable)"
```

PowerShell alternatives, if applicable:

```powershell
py -3 -c "import sys; print(sys.executable)"
```

```powershell
python -c "import sys; print(sys.executable)"
```

Read the command in parts:

| Component | Role |
|---|---|
| `python3` / `py -3` / `python` | Starts or selects the authorized interpreter. |
| `-c` | Requests execution of the following Python source string. |
| Outer double quotes | Keep the short source text together as one command-line argument in the illustrated shells. |
| `import sys` | Makes the built-in system-specific module available by the name `sys`. |
| `;` | Separates the two simple Python statements in this short command. |
| `print(sys.executable)` | Displays the executable path reported by this interpreter. |

The displayed value is normally an absolute path to the interpreter executable on a conventional desktop/server installation. It can be empty or `None` if the implementation cannot determine the path. It need not be the same spelling as the shell command or a canonical symlink-resolved path. This check does not establish the executable's authenticity, package inventory or binary compatibility by itself.

For an additional check, run the following using your verified launcher:

```sh
python3 -c "import sys; print(sys.implementation.name); print(sys.version_info.major); print(sys.version_info.minor); print(sys.version_info.micro)"
```

In a CPython 3.13.5 environment, the expected output is:

```text
cpython
3
13
5
```

The first line identifies the implementation; the next three identify the release components. Other authorized Python 3 implementations may report different values. Do not force their output to match this illustration.

### 4.4 Why identity matters

Imagine two authorized installations that both respond to a command named `python`, one in a developer's workspace and one in an operating-system-managed location. They may have different versions or libraries. Even if they have the same version, their environments can differ. Checking the command resolution, version and running executable helps establish the baseline for troubleshooting a reproducibility problem.

Record only a sanitized path in shared notes, for example `<private-root>/bin/python3` or `<private-root>\\python.exe`. These are labels, not paths to paste into a terminal. Never publish usernames, private directory names, machine inventory or the full environment. Do not change settings to make observations resemble a teaching example.

## 5. The REPL — Read, Evaluate, Print, Loop

### 5.1 What the four letters mean

The REPL is an interactive execution mode in which the interpreter repeatedly accepts Python input and responds. It is useful when learning, examining small expressions or testing a small assumption before writing a larger program.

```text
        +-----------------------------------------------+
        |                                               |
        v                                               |
  READ: obtain a complete piece of Python input          |
        |                                               |
        v                                               |
  EVALUATE / EXECUTE: translate and carry out behavior   |
        |                                               |
        v                                               |
  PRINT: show an expression result when appropriate      |
        |                                               |
        +------------ LOOP: request more input ----------+

  Normal exit request / end of input --> session ends
```

In a typical CPython session, the implementation must recognize valid Python syntax before executing a complete input unit. It compiles code into its internal representation and evaluates it using runtime machinery. Some inputs require multiple lines before execution. Errors can interrupt the current input while the interactive session remains available for another command. The diagram shows the normal loop, not every possible exception or termination path.

The word **Print** in REPL does not mean that every statement automatically produces a visible line. The normal interactive display mechanism shows suitable expression results. Assignments ordinarily do not display a value, and the default display hook suppresses the display of the result `None`. Code can also independently request output, as `print()` does.

### 5.2 Start a session and perform arithmetic

At the shell, start your verified interpreter:

```sh
python3
```

If you use PowerShell with the approved Windows launcher, enter `py -3` instead. Wait for the primary Python prompt. In each transcript, type only what follows `>>>`.

```pycon
>>> 2 + 3
5
>>> 7 - 2
5
>>> 4 * 3
12
>>> 8 / 2
4.0
>>> (2 + 3) * 4
20
```

These operations use small numbers to keep the arithmetic transparent. `*` means multiplication, `/` means ordinary division, and parentheses group an expression. Python 3's ordinary division of these integers produces a floating-point result, so `8 / 2` displays `4.0` rather than `4`. A full treatment of numeric types, rounding and operators is deferred to the programming discipline.

The first expression asks for addition of 2 and 3. Its value is 5. In the ordinary interactive environment that value is displayed for you. No file was saved merely because the result appeared.

### 5.3 Expression versus statement

An expression is a piece of code that produces a value when evaluated. A statement directs some operation; some statements contain expressions. You do not need the complete Python grammar yet. Learn the difference through these simple examples:

```pycon
>>> 2 + 3
5
>>> total = 2 + 3
>>> total
5
>>> print(total)
5
```

- `2 + 3` is an expression whose value is 5.
- `total = 2 + 3` is an assignment statement. Python evaluates the right-hand expression and binds the name `total` to the resulting object. The assignment itself does not automatically display a value.
- Entering `total` as an expression retrieves the object referred to by that name; the REPL displays its representation.
- `print(total)` calls a built-in function that writes output. Here the output is the text `5` followed by a newline.

Think of a name as a label referring to a value, not literally a fixed physical memory address. Later programming lessons teach objects, references, types and assignment in greater depth.

### 5.4 Automatic display is not the same as `print()`

Try both commands requested in the roadmap:

```pycon
>>> 2 + 3
5
>>> print(2 + 3)
5
```

They appear to do the same thing, but the source of output differs.

| Input | Value/operation | Why you see `5` |
|---|---|---|
| `2 + 3` | Evaluates to integer 5 | The default interactive display mechanism shows its representation. |
| `print(2 + 3)` | Evaluates the argument, calls `print`, and returns `None` | `print` itself writes the text; the default display mechanism does not show `None`. |

CPython's normal interactive display behavior is implemented through a display hook (`sys.displayhook`). For a non-`None` expression result, its default behavior displays the object's representation. The `print()` function generally converts its arguments into text for human-readable output. These paths can produce different visible strings:

```pycon
>>> "hello"
'hello'
>>> print("hello")
hello
>>> None
>>> print(None)
None
```

The quotes in the first displayed result are part of the representation of a string, not extra characters in the string itself. The bare `None` expression produces no displayed result in the default REPL; `print(None)` explicitly writes `None`. These examples are for understanding display behavior, not a complete lesson on strings or the `None` object.

### 5.5 Recognize the continuation prompt

A primary prompt usually indicates readiness for a new input unit. A continuation prompt indicates that more input is needed to complete the current construct. For a simple demonstration, type `(2 +` and press Enter, then type `3)` and press Enter. Do not type `...`.

```pycon
>>> (2 +
... 3)
5
```

The expression is incomplete after the opening parenthesis and plus sign; completing it lets the interpreter evaluate the entire expression. The displayed `5` is not generated from the first line alone. Terminal editing behavior can vary by version. If you accidentally enter an incomplete expression, finish it if you understand it, or press Ctrl+C to abandon that input in the usual terminal REPL. Wait for the primary prompt before trying again. Ctrl+C is an interrupt, not the normal exit command.

## 6. Interactive state, process lifetime and normal exit

### 6.1 State within a session

In the same ordinary Python session, enter:

```pycon
>>> lesson07_total = 7 + 5
>>> lesson07_total
12
>>> lesson07_total = lesson07_total + 3
>>> print(lesson07_total)
15
```

Trace the state transitions:

| Step | Input | Binding after the step | Visible result |
|---|---|---|---|
| 1 | `lesson07_total = 7 + 5` | Name refers to integer 12 | None displayed |
| 2 | `lesson07_total` | Still refers to 12 | `12` |
| 3 | `lesson07_total = lesson07_total + 3` | Name now refers to integer 15 | None displayed |
| 4 | `print(lesson07_total)` | Still refers to 15 | `15` |

The interactive inputs share the session's execution context, so a later input can use names bound by earlier inputs. This is one reason interactive exploration is convenient. It is also a source of mistakes: code can seem to work only because a name was defined several commands earlier.

### 6.2 Leave the REPL safely

At the primary Python prompt enter:

```python
quit()
```

In a normally configured CPython interactive environment, this requests a normal interpreter exit. The shell prompt should return. If `quit()` is unavailable due to a nonstandard startup configuration, use the ordinary end-of-input gesture at the primary prompt: Ctrl+D on Linux/macOS, or Ctrl+Z followed by Enter on a conventional Windows console. Another Python-level exit mechanism is `import sys` followed by `sys.exit()`; only use it in your own lesson REPL. Do not kill processes or close unrelated terminals.

Normal exit ends the interactive process's execution context. The source files and other persistent artifacts remain on storage unless some separate operation changes them. A REPL may save input history depending on its configuration, so command history is not the same as preserved variable bindings. Never enter secrets, customer data or credentials into the exercise session, even if you do not intend to save them.

### 6.3 Fresh process, fresh ordinary variable state

From the shell, start the same interpreter again. At `>>>`, enter `lesson07_total` without assigning it in this new session:

```pycon
>>> lesson07_total
Traceback (most recent call last):
    ...
NameError: name 'lesson07_total' is not defined
```

The diagnostic is abbreviated; the exact traceback format and path details vary. In a normal fresh REPL without custom startup code defining that name, the earlier binding is absent. Python reports `NameError` when it cannot resolve a referenced name. This is an intentional, harmless example inside your own session. If a startup customization unexpectedly creates that name, record the observation and choose a new unique synthetic name for the two-session comparison; do not edit startup settings.

Now enter:

```pycon
>>> lesson07_total = 9 + 4
>>> lesson07_total
13
>>> quit()
```

The new value comes from a new assignment, not from the previous session. Conceptually:

```text
Stored Python interpreter executable
      |                            |
      v                            v
Session A (ended)             Session B (fresh)
lesson07_total -> 15          no such binding initially
      |                            |
      X normal exit                +--> new assignment -> 13
```

The executable may be reused; its running contexts are distinct. This diagram is a state model, not a live PID or memory trace. Processes can communicate and use persistent files through deliberate mechanisms, but ordinary variable assignment alone does not establish such persistence. Details of process creation and memory mappings belong to lesson 08 and earlier OS modules.

## 7. Saved scripts and non-interactive execution

### 7.1 Save a trusted source file

A script is a stored program intended to be executed by a suitable interpreter. It makes the program repeatable because the source can be saved, inspected and run again. A `.py` suffix is a naming convention indicating Python source; it is not proof that the file is safe or correctly formatted.

Open your existing plain-text editor and create a new file named `hello_runtime.py` in your private lesson workspace. If this file already exists, use a new empty lesson subfolder; do not overwrite an unrelated file. Save exactly the following line as plain text, preferably UTF-8:

```python
print(2 + 3)
```

Ensure the name is exactly `hello_runtime.py`, not `hello_runtime.py.txt`. Do not include `>>>`, Markdown fences or output text in the file. Saving this text creates a source artifact; it does not execute it. Do not double-click an unknown script or depend on file associations for this lesson.

### 7.2 Launch from the operating-system shell

Check the active prompt and current directory before running the file. Use only the appropriate shell commands to inspect your private workspace:

| Action | POSIX shell | Windows PowerShell |
|---|---|---|
| Show current directory | `pwd` | `Get-Location` |
| Check the specific file | `ls hello_runtime.py` | `Get-Item hello_runtime.py` |
| Run the script | `python3 hello_runtime.py` | `py -3 hello_runtime.py` |

If you verified `python` instead of `py -3`, use `python hello_runtime.py`. If the file is not found, navigate to the approved lesson directory using the skills from module 11, or open a terminal there. Do not search unrelated directories or change system configuration.

On a POSIX shell, the run command is:

```sh
python3 hello_runtime.py
```

Expected output:

```text
5
```

After the short script finishes, the shell prompt returns. In the usual non-interactive invocation, Python does not enter a REPL after executing the file. A normal successful run generally returns exit status 0. If you already know exit status from module 11, you may record it immediately after running the script (`echo $?` in a POSIX shell, `$LASTEXITCODE` in PowerShell for the native launcher invocation). Do not run another native command before checking it. Detailed stream and status handling is covered in lesson 10.

### 7.3 What happens between the command and output?

```text
Shell command: python3 hello_runtime.py
             |
             v
Resolve and launch selected interpreter
             |
             v
Interpreter reads hello_runtime.py as source
             |
             v
CPython compiles source to a code representation
             |
             v
Runtime evaluates 2 + 3 -> integer 5
             |
             v
print() requests text output -> "5" and newline
             |
             v
Script finishes; interpreter normally exits
             |
             v
Shell accepts next command
```

This conceptual trace omits startup customization, library initialization and OS-level details. CPython can optimize simple constant expressions, so it is not a claim that a particular addition machine instruction executes at the moment of printing. The visible result establishes that the observed invocation produced that text, not an exact bytecode sequence, syscall count or hardware trace.

### 7.4 Why a bare expression may produce no output in a script

In a separate new file `silent_runtime.py`, save this single line:

```python
2 + 3
```

Run it with the same interpreter:

```sh
python3 silent_runtime.py
```

Expected observation: no output from the script; the shell returns normally. An ordinary non-interactive script does not automatically display the values of expression statements. The implementation may even optimize away a constant expression with no observable effect. Do not claim the CPU necessarily performed a visible addition just because the expression appeared in the source.

Compare the two files:

| Source | Ordinary REPL | Ordinary script |
|---|---|---|
| `2 + 3` | Displays `5` | No output from that expression |
| `print(2 + 3)` | Writes `5` | Writes `5` |
| `total = 2 + 3` | No automatic display | No automatic display |

An empty output is not necessarily a failure. Conversely, visible output is not by itself proof of correct results. Compare with an expected behavior, and record exit status where applicable.

### 7.5 Repeatable source versus hidden session state

Create `state_runtime.py` in your sandbox with these three lines:

```python
lesson07_total = 7 + 5
lesson07_total = lesson07_total + 3
print(lesson07_total)
```

Run it twice using the verified launcher:

```sh
python3 state_runtime.py
python3 state_runtime.py
```

Each ordinary fresh invocation is expected to display `15`, not `15` followed by `18`. The script creates its own starting binding on each run, then adds 3. The earlier run's binding is not required. The file's contents remain available after execution. This is a tiny example of repeatable execution, not a guarantee that all scripts are deterministic or have no persistent side effects.

## 8. Engineering applications and first-line troubleshooting

### 8.1 Choose the execution mode for the task

| Mode | Useful for | Limitation |
|---|---|---|
| Interactive REPL | Testing a small expression, checking an assumption, exploring a language feature | Session state can hide prerequisites; input history is not a reproducible project. |
| Saved script | Repeatable tasks, data transformations, scheduled jobs, test cases | Requires explicit source, inputs and output behavior; environment still matters. |
| Short `-c` invocation | One small trusted inspection or smoke check | Shell quoting becomes difficult for larger code; not a substitute for structured scripts. |

An AI engineer may first use a REPL to check a numerical assumption, then place the calculation into a test or script and run it independently. A data engineer may execute a saved transformation program in a scheduled job. A deployment engineer may check an interpreter's version and executable identity inside an approved runtime environment. These examples illustrate why the foundational skills matter; they do not require installing ML libraries or deploying a service now.

### 8.2 Reproducibility starts with explicit observations

Consider a hypothetical model-training script that succeeds in an IDE but fails when run from a terminal. Before changing packages or code, compare the interpreter version and executable used by each authorized environment, the working directory and the source being executed. Differences may suggest a cause, but a matching version does not rule out dependency or environment differences. The later compatibility and dependency lesson will expand this diagnostic method.

A reliable engineering record distinguishes the command typed, selected executable, input source, expected result, observed result and limitations. That distinction helps another person reproduce the behavior without relying on your private interactive session.

### 8.3 Diagnose before changing anything

| Symptom | Likely boundary | Safe first step |
|---|---|---|
| Shell says `python3` is not found or not recognized | Command resolution or unavailable interpreter | Confirm the shell and look for another already-approved launcher; record the blocker if absent. |
| Version command opens a store or installation prompt | Launcher/alias selection | Cancel; verify approved interpreter availability through existing guidance. |
| You see `>>>` instead of the usual shell prompt | Python interactive mode is active | Enter Python input, or exit normally before issuing shell commands. |
| You see `...` after incomplete input | Python input is not yet complete | Finish the intended simple expression or abandon it with Ctrl+C. |
| Python reports it cannot open the script | Script path/filename or file-access issue | Verify the specific file and working directory; do not change broad permissions. |
| Python displays `NameError` for a name from an earlier session | Name-resolution issue in current context | Establish the required binding in the current session; do not reinstall Python. |
| Script ends without text | Output behavior may be intentional | Inspect the trusted source for an explicit output operation and compare expected result. |
| Executable identity differs from expectation | Launcher or environment selection | Record the discrepancy; use the approved intended interpreter, not global changes. |

This table gives plausible starting boundaries, not guaranteed diagnoses. A message can vary with shell, OS, Python release and configuration. Record the exact relevant diagnostic privately and redact sensitive details when sharing. Lesson 12 develops error classification in more depth.

## 9. Guided practical activity — from a shell to a REPL and a saved script

### 9.1 Purpose and preparation

The activity verifies whether you can identify and operate an existing interpreter, not whether you can write a complex Python program. Use a dedicated private lesson folder, an approved terminal and plain-text editor, and only the small synthetic values supplied here. No external data or package is required. Make predictions before execution, then record observations. If an interpreter is not available, complete the conceptual alternative in section 9.5 and leave live work pending.

| Step | Task | Expected evidence |
|---|---|---|
| 1 | Locate and verify the approved launcher using section 4. | Command lookup, version, redacted executable identity; distinguish lookup from running identity. |
| 2 | Start the ordinary terminal REPL. | Recognize the primary prompt and record the observed version if shown. |
| 3 | Enter `2 + 3` and `print(2 + 3)` separately. | Both show 5, with different output mechanisms. |
| 4 | Enter `lesson07_total = 7 + 5`, inspect it, then add 3 as in section 6.1. | No automatic assignment output; values 12 and 15 when requested. |
| 5 | Enter the incomplete expression in section 5.5 and complete it. | Continuation prompt, then result 5; return to primary prompt. |
| 6 | Use `quit()` to exit and confirm the shell prompt. | Shell is ready for its commands again. |
| 7 | Open a fresh REPL using the same launcher; reference `lesson07_total` before defining it. | Expected `NameError` in an ordinary clean session. Record any genuine difference. |
| 8 | Assign `lesson07_total = 9 + 4`, display it, and exit. | New value 13; normal return to shell. |
| 9 | Save and run `hello_runtime.py` as described in section 7. | Actual text `5` and return to shell. |
| 10 | Save and run `silent_runtime.py`. | No output from the bare expression, not a failure by itself. |
| 11 | Save and run `state_runtime.py` twice. | Both runs produce `15`, without depending on REPL variables. |
| 12 | Repeat the executable identity check. | Compare version and redacted path with the initial baseline. |

Follow the sections in order; do not copy output lines as Python code. If an unexpected result occurs, stop that step, use the boundary table in section 8.3 and record what actually happened. A different banner, version, representation of a path or diagnostic layout is not necessarily a correctness failure.

### 9.2 Evidence worksheet

Make a small private evidence table in your learning notes. The expected column below is a prediction, not a report of your execution. Fill in the last two columns only after attempting each action. Record OS family, selected command, version, interpreter path (redacted if shared) and whether the run occurred in the REPL or operating-system shell.

| Case | Input or action | Predicted observation | Actual observation | Evidence class / discrepancy |
|---|---|---|---|---|
| G01 | Version and executable checks | Python 3; path reported or limitation explained | | |
| G02 | `2 + 3` in REPL | 5 | | |
| G03 | `print(2 + 3)` in REPL | 5 | | |
| G04 | Assignment, inspection and update | 12, then 15 on inspection | | |
| G05 | Multiline expression | Continuation prompt, then 5 | | |
| G06 | Normal REPL exit | Return to shell | | |
| G07 | Fresh REPL references old name | `NameError` in a clean session | | |
| G08 | New assignment | 13 on inspection | | |
| G09 | `hello_runtime.py` | 5 | | |
| G10 | `silent_runtime.py` | No output | | |
| G11 | Two runs of `state_runtime.py` | 15 each time | | |
| G12 | Repeat identity check | Same selected identity under unchanged conditions | | |

Record successful observations even when no text is produced. Where useful, distinguish an empty output from output that was not captured. Do not write a predicted exit code in the observed column. Record status only when actually captured; it is optional at this lesson's depth. Keep exact error details privately and share only relevant redacted excerpts.

### 9.3 Draw the execution boundary

Without copying the previous diagrams, make two simple drawings. One should show a shell launching an interactive Python process, the terminal input reaching that process, its REPL state and normal exit back to the shell. The other should show a shell launching Python with `hello_runtime.py` as its script input, then producing output and finishing. In both, label the stored interpreter executable, the language source, the runtime and the CPU. Label the observations (prompt, version, output) separately from inferred internal mechanisms (source compilation, bytecode execution, scheduling and machine instructions).

Explain why the same numeric output does not prove the same low-level instruction sequence. Explain why a new REPL can use the same stored executable but lack an old name. These explanations matter more than reproducing the visual layout of the supplied diagrams.

### 9.4 Completion and cleanup

Leave your own REPL normally and ensure you are at the operating-system shell. Close only temporary terminals you opened for the exercise if no longer needed. Keep the three small trusted source files and sanitized notes for review if useful. Do not remove or alter unrelated files or histories. These source files are learner-created practice artifacts in a private workspace, not additions to the curriculum project tree.

The guided activity is complete when you can explain the commands, compare predicted and observed results, distinguish the two execution modes, and record any blocker honestly. Do not claim mastery merely because you followed a transcript. The next section tests whether you can transfer the reasoning independently.

### 9.5 Paper-based alternative when local execution is blocked

Use the transcripts and expected outcomes as simulated evidence. Label each command as shell input or Python input. Trace `lesson07_total` across two sessions on paper. Predict the difference between the two source files in section 7.4, and explain the role of `-c`. Write down the actual access limitation, such as no approved Python installation, no terminal access or an unavailable text editor. Do not invent a version, path, result or exit code. A paper exercise can demonstrate understanding, but the launch, REPL and script-execution practical gate remains pending until safe access becomes available.

## 10. Common misconceptions and corrections

| Misconception | Correct understanding |
|---|---|
| Python is the same thing as CPython. | Python defines a language; CPython is an implementation of it. |
| The terminal, shell and Python REPL are the same program. | The terminal presents I/O; a shell launches or operates tools; the REPL accepts Python code. They can share one terminal window. |
| `>>>` must be typed before every Python expression. | It is normally a prompt produced by the interpreter. Type only the code. |
| The shell understands any Python source automatically. | Shell syntax and Python syntax differ. Start Python or invoke it with an appropriate input source. |
| `--version` belongs inside the REPL. | It is an option passed at interpreter launch. |
| A REPL expression that displays a number is necessarily using `print()`. | The default display mechanism can display expression results without an explicit call to `print()`. |
| Every statement shows its result in interactive mode. | Ordinary assignment has no automatic display; `None` is suppressed by the default display hook. |
| Saving a `.py` file runs it. | Saving creates a stored source artifact. Execution is a separate action. |
| A `.py` suffix proves a file is valid and safe. | Names are conventions; contents, origin and execution context matter. |
| An expression that produces no script output must have failed. | The absence of automatic expression display can be expected in non-interactive execution. |
| Closing a REPL saves all variables for the next session. | Ordinary variable bindings end with their execution context; saved files or input history are different. |
| Two interpreters reporting the same version are necessarily the same environment. | They can use different executables, paths, dependencies and configuration. |
| A displayed executable path proves the installation is trustworthy. | It reports identity information; authorization and provenance are separate. |
| A working script proves the exact internal execution path. | Output shows observable behavior, not specific bytecode, machine instructions or system calls. |

For every misconception you previously held, write the corrected statement and one concrete example in `learning-notes.md`. Avoid merely memorizing the table.

## 11. Independent practice, knowledge assessment and mastery verification

### 11.1 Independent exercises

Complete these without copying the guided results. Use the same verified launcher and approved workspace. Make predictions first. Use a fresh REPL when specified. If your practical environment is unavailable, solve the paper versions and mark the live components pending.

**Exercise 1 — Classify the input.** For each of `python3 --version`, `2 + 3`, `quit()`, `python3 hello_runtime.py`, `print(8 + 4)` and `python3 -c "print(8 + 4)"`, identify the appropriate execution context. Then explain which program receives the source code in each executable example. Assume a POSIX shell for the command spelling and use the corresponding verified launcher on other platforms.

**Exercise 2 — Trace values and display.** In an ordinary fresh REPL, enter the following lines one at a time (only the code, not any prompt). Before doing so, predict the visible output for each line and the final binding of `lesson07_count`.

```python
lesson07_count = 6 + 4
lesson07_count
lesson07_count = lesson07_count - 3
print(lesson07_count)
```

Explain why two lines produce no automatic display. Exit normally, then start a fresh REPL and try to inspect `lesson07_count` without assignment. Predict and record the outcome; exit normally afterward.

**Exercise 3 — Make a repeatable script.** Create a new private file called `independent_runtime.py` containing:

```python
lesson07_count = 9 + 6
print(lesson07_count)
```

Predict the output of two independent runs. Run the file twice from the operating-system shell using the verified launcher. Explain why the previous exercise's session state is not a prerequisite. Then create a separate new file called `independent_silent.py` with only `9 + 6` as its contents. Predict and compare its observable output with the script that explicitly prints. Do not modify the guided fixtures or other files.

**Exercise 4 — Choose the correct first diagnostic.** A teammate sees `>>>` and wants to execute `python3 hello_runtime.py`. Another teammate sees a shell error saying `python3` is unavailable. A third can start Python but receives a message that the requested file cannot be opened. For each, identify the boundary and propose a safe first step. Do not deliberately cause these failures on systems outside your workspace.

**Exercise 5 — Identify the implementation and explain a discrepancy.** In the shell run the version command and executable identity command from section 4. Compare the results with your original evidence. Then run this short command with your verified launcher:

```sh
python3 -c "print(13 - 4)"
```

Predict the output. Explain why `-c` is an interpreter invocation mode and not a separate programming language. Finally, consider two hypothetical interpreter paths `<root-A>/bin/python3` and `<root-B>/bin/python3` that both report Python 3.13.5. Explain what the matching version establishes and what it does not establish. The paths are illustrative labels, not runnable commands.

### 11.2 Answer checkpoints

Use these only after attempting the exercises independently.

| Exercise | Expected reasoning |
|---|---|
| 1 | The commands beginning with `python3` belong to the operating-system shell; the other three entries belong to the REPL in this exercise. Python evaluates the expression and the `print` calls, reads the script file when passed its filename, and executes the quoted source supplied via `-c`. The shell handles launching and argument passing. |
| 2 | First assignment binds 10 with no automatic display; inspection shows 10; update binds 7 with no automatic display; `print` writes 7. A clean fresh REPL has no such binding until assigned, so the bare reference is expected to raise `NameError`. |
| 3 | Both ordinary runs display 15. The file defines its own starting value. The bare-expression file normally produces no output. |
| 4 | Exit the active REPL before the shell command; verify another approved existing launcher or record the access blocker; inspect the specific filename and current directory for the file-open issue. No global configuration changes are needed. |
| 5 | Output is 9. The launcher passes the short source argument to Python. Matching versions establish the reported release components, not the same executable or package/configuration state. Compare selected interpreter identity and later dependency evidence. |

### 11.3 Knowledge assessment

Answer these questions without referring to the right-hand column. Explain mechanisms, not just terms. If you cannot explain the reason for an answer, treat it as partial knowledge and remediate it.

| ID | Question | Answer checkpoint |
|---|---|---|
| Q01 | What is the difference between Python, CPython and an interpreter executable? | Language contract, implementation and launchable program, respectively. |
| Q02 | What are the roles of a terminal, OS shell and Python REPL? | I/O interface, shell command execution, and interactive Python input/evaluation. |
| Q03 | Where should `python3 --version` and `2 + 3` be entered? | At the OS shell and Python prompt, respectively, for the intended activity. |
| Q04 | What does REPL stand for? | Read–evaluate–print loop; repeated input, execution/evaluation and display when appropriate. |
| Q05 | Why does bare `2 + 3` show 5 in the normal REPL but not in an ordinary script? | Interactive display of the expression result versus no automatic script display. |
| Q06 | Why does `print(2 + 3)` show 5 without displaying `None` in the REPL? | `print()` writes the text and returns `None`, suppressed by the default display hook. |
| Q07 | What happens when you assign `total = 2 + 3` in an ordinary REPL? | Right-hand value is evaluated; the name is bound to 5; no automatic display. |
| Q08 | Why is a previous REPL variable usually absent after closing and reopening Python? | A new ordinary process/session has a fresh execution context; assignment does not persist the binding across processes. |
| Q09 | What does `sys.executable` tell you? | The interpreter's reported executable path, when available; not proof of package identity or trust. |
| Q10 | How do you leave the ordinary REPL and run a saved `.py` file? | Exit normally with `quit()` and invoke the verified interpreter with the file path from the shell. |
| Q11 | What should you do if the approved launcher is unavailable? | Confirm context and approved alternatives; record a blocker, avoid global changes, and keep live evidence pending. |
| Q12 | What can a correct printed result establish about native CPU instructions? | It establishes observed output under the recorded conditions, not a particular native instruction trace. |

### 11.4 Mastery checklist

- [ ] I can explain the difference between Python, CPython and a running interpreter.
- [ ] I can distinguish the terminal, shell and REPL and interpret both primary and continuation prompts.
- [ ] I can verify an approved Python 3 command, release and reported executable without modifying system settings.
- [ ] I can explain how the REPL handles expression results, assignment and `print()`.
- [ ] I can predict how state changes during one session and why ordinary bindings are not preserved in a fresh session.
- [ ] I can start the interpreter, demonstrate a value, exit normally and run `hello_runtime.py` with the intended result.
- [ ] I can explain and demonstrate why a bare expression produces no automatic output in a normal script.
- [ ] I can complete independent examples with different values and separate observations from predictions and inferences.
- [ ] I have completed the knowledge assessment and corrected mistakes; I have recorded any remaining practical limitation honestly.

Suggested formative conceptual gate: at least 10/12 correct, with Q02, Q05, Q08, Q09, Q10 and Q11 all correct after remediation, and the conceptual checklist explainable without notes. The practical gate requires actual launcher identification, fresh REPL operation, normal exit, a saved script run, comparison of interactive and script output, and an evidence record. If access is blocked, mark the practical gate pending rather than passing it through simulation. These gates guide learning and do not replace the module-level assessment.

For remediation, identify the weakest concept, revisit the appropriate section, predict a changed-input example, verify it if safe access exists, and explain the difference in your own words. Record the revised answer, evidence and remaining uncertainty. Do not proceed based only on recognition of the correct answer.

## 12. Learning notes, retention and next lesson

Update `learning-notes.md` with your own definitions of language, implementation, interpreter executable, launcher, terminal, shell, REPL, expression, assignment, interactive display, script and session state. Record one shell-to-Python transcript, one execution-layer diagram and one corrected misconception. Include the expected and observed results, with any path redacted and any missing observation labeled as pending.

Retain four principles: (1) a shell command selects and starts a language implementation; (2) interactive display and explicit program output are distinct; (3) a stored script is not the same as a running interpreter process; and (4) reproducibility requires knowing the execution context, not just the source text or version number. These principles prepare you for later process initialization, arguments, environment, dependency and compatibility investigations. Your actual Python programming proficiency will be developed in the dedicated programming discipline.

**Next scheduled file:** `08-what-happens-when-a-program-starts.md`. That lesson follows the launch path more deeply, including operating-system process creation, executable loading, memory mapping, runtime initialization, scheduling and termination. Complete the current lesson's review, record the practical evidence or access blocker, and wait for the next learning instruction before advancing.
