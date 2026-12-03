# Lesson 14 — Run a provided Hello World and inspect exit status

## 1. Lesson orientation, objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `14-run-a-provided-hello-world-and-inspect-exit-status.md`

**Learning position:** After Lesson 13 (README documentation and learning notes); before Lesson 15 (workspace health check and Stage 1 handoff). This lesson integrates the shell, OS process, interpreter, virtual environment and documentation knowledge already introduced. It does not require independent Python programming, a new software installation, remote access or a paid service.

### 1.1 The engineering problem

Suppose a colleague provides a program whose intended result is the message `Hello, Module 18!`. You run it in a terminal, and the command prompt returns. Did the program succeed? Did the intended Python interpreter run it? Was the visible message actually program output, a diagnostic from the shell, or a message from an earlier run? Did the result satisfy the stated requirement?

A program may finish without printing anything; a failing program may print a useful explanation; a program may report success and still produce the wrong result. The appearance of a returned prompt does not answer these questions. Reliable engineering requires observations about the actual execution and an independent expectation of what correct behavior looks like.

You will run three small supplied programs, predict and inspect their results, and learn to make a defensible distinction between **process-reported success** and **correctness against an explicit output contract**.

### 1.2 Learning objectives

By the end of this lesson you should be able to:

- Distinguish a saved source file, interpreter executable, shell command, running process and terminal display.
- Explain the roles of standard input (stdin), standard output (stdout), standard error (stderr) and exit status.
- Identify the intended project root and verify the actual Python interpreter and virtual environment before executing known code.
- Read the supplied programs line by line without needing to write Python independently.
- Run a provided Python file through the verified virtual environment executable on the appropriate platform.
- Capture the process status immediately in Bash, zsh or PowerShell; recognize the corresponding Command Prompt mechanism.
- Distinguish a shell or launch failure, a program-reported failure and a semantic mismatch.
- Compare expected and observed stdout, stderr and exit status; distinguish a combined terminal transcript from separately captured streams.
- Safely inspect a filename, current directory, interpreter identity and source when results differ.
- Record sanitized practical evidence, including missing observations and verification limitations.
- Explain how these skills support later software, data, ML and AI engineering work.

### 1.3 Prerequisite diagnostic

| Prior knowledge | Recall before starting | Revisit if needed |
|---|---|---|
| Program and process | Explain a file at rest versus an executing program, parent and child processes | Module 08 |
| Files and paths | Explain cwd, a relative filename and a project root | Module 10; Lesson 02 |
| Terminal and shell | Identify the shell and distinguish a command from terminal output | Module 11; Lesson 01 |
| Runtime | Explain how an interpreter runs source and reports errors | Module 12 |
| Safety | Explain why executing an unknown script is different from reading a text file | Module 14; Lesson 03 |
| Python installation and selection | Identify the actual executable and version, not just a command name | Lessons 04–05 |
| Virtual environments | Explain direct invocation, activation, and dependency versus security isolation | Lesson 06 |
| Quality tools | Explain why linting or normal execution alone cannot prove correctness | Lesson 09 |
| Documentation | Distinguish an expected result, an observed result and a limitation | Lesson 13 |

Before starting, answer: Which shell am I using? Where is its current directory? Which Python executable do I intend to run? What makes a supplied file safe to run? What evidence would establish that the output is correct? If a prerequisite is missing, review it before performing the corresponding practical step.

### 1.4 Learning sequence and scope

Follow this order: understand the execution chain → learn the three standard streams and status channel → read the fixtures → predict their outcomes → inspect the workspace and interpreter → execute one fixture at a time → capture status immediately → compare results → investigate a small mismatch → document evidence → assess mastery.

Use supplied code only. General Python syntax, control flow, exception handling, testing frameworks, shell scripting, pipelines and advanced process management belong to later lessons or disciplines. This lesson introduces just enough terminology to understand the supplied examples and verify their behavior. No independent implementation is required.

## 2. Fundamental concepts — source files, execution and standard streams

### 2.1 A source file is not a process

A source file is stored information. `hello.py` contains text written in Python syntax. The `.py` extension is a useful convention and editor association; it does not prove that the file contains valid or safe code. Opening the file in a text editor displays its contents, and saving the file writes the edited content to storage. Neither action is the same as running it.

A Python interpreter is a runnable program that understands Python. CPython is a widely used implementation. When the OS starts the interpreter to execute a script, there is a running process with an address space, execution state, access rights and input/output connections. The process ends after its work completes or it encounters a condition that terminates it.

| Component | Responsibility | Example in this lesson |
|---|---|---|
| Editor | Display, edit and save source text | VS Code or an approved plain-text editor |
| Source file | Store program instructions | `hello.py` |
| Shell | Interpret the user's command and coordinate execution | Bash, zsh, PowerShell, cmd |
| Interpreter executable | Start a Python runtime and execute supplied code | `.venv/bin/python` on Unix-like systems |
| Operating system | Manage processes, file access and I/O | Windows, Linux, macOS |
| Virtual environment | Associate the interpreter with project-local Python package state | `.venv/` |
| Terminal | Provide an interactive display and input interface to the shell and its commands | VS Code integrated terminal |
| Output contract | Define the expected observable behavior | One correct greeting, no stderr, status 0 |
| Evidence record | Store the actual measured or inspected outcome | Private learning notes |

A terminal is not a Python interpreter. A virtual environment is not an operating system or a security sandbox. Git records file snapshots; it does not execute Python or establish whether a program works. These roles cooperate but remain separate.

### 2.2 What a command means

Consider this command from a Bash or zsh terminal in the project root:

```bash
./.venv/bin/python hello.py
```

The first token identifies the interpreter to launch. The second token identifies a script file that the interpreter should read. The path to the interpreter contains directory separators, so the shell uses that explicit path rather than performing an ordinary PATH search for a bare command named `python`.

The `./` prefix refers to the shell's current directory. The relative argument `hello.py` is also resolved from the current directory when Python opens it. The shell does not automatically change its current directory to the editor's open file location. If you change directories, the same command may refer to a different file or fail.

Windows PowerShell uses a different path and invocation notation:

```powershell
& .\.venv\Scripts\python.exe hello.py
```

Here `&` is the PowerShell call operator. It invokes the command that follows. It is not Bash's background execution operator in this context. `Scripts` is the normal directory for executables in a standard Windows `venv`, whereas `bin` is normal on Unix-like platforms. These examples assume a standard project-local virtual environment named `.venv` and execution from the project root.

### 2.3 Standard input, output and error

A stream is a flow of data between a program and an input or output destination. A normal command-line process is started with standard I/O connections. In ordinary POSIX-style terminology the conventional file descriptor numbers are 0, 1 and 2. Windows provides standard input/output/error handles and Python normally exposes corresponding streams as well. These numerical descriptor conventions must not be confused with Windows handle values or with exit codes.

| Channel | Direction relative to program | Conventional descriptor | Typical use |
|---|---|---:|---|
| stdin | Into process | 0 | Typed input or data provided by another source |
| stdout | Out of process | 1 | Main program result, data or normal messages |
| stderr | Out of process | 2 | Diagnostics, errors, warnings or progress messages |
| Exit status | Termination information returned to caller | Not an I/O descriptor | Reported completion outcome |

In Python, ordinary text I/O uses `sys.stdin`, `sys.stdout` and `sys.stderr`. The built-in `print()` writes to stdout by default and typically adds a newline. A program can direct a `print()` call to stderr instead. A program can also read stdin with `input()`. The three required programs in this lesson do not read stdin, so you should not need to enter any values.

Streams are a convention for organizing information, not a guarantee about meaning. A developer may mistakenly write a normal result to stderr, or print an error to stdout. Some legitimate tools use stderr for warnings or progress even on success. An empty stderr stream does not prove correctness, and a nonempty stderr stream does not prove failure. Use the documented contract for the tool being run.

### 2.4 The terminal can display both output streams

```text
                         interactive terminal
                    keyboard             display
                        |                   ^
                        v                   |
                     stdin (0)              |
                        |                   |
                 +------+-------+          |
                 | Python process|         |
                 +------+-------+          |
                        |                   |
           stdout (1) --+-------------------+
           stderr (2) --+-------------------+
                        |
                  termination status
                        |
                        v
                      shell
```

This is a conceptual diagram: the shell arranges input/output connections; OS and terminal facilities route the data. The termination status travels through the process-management mechanism, not through the text streams. The two output streams can share the same terminal display. They can also be sent to different files or other destinations. If stdout and stderr appear in the same pane, color, order and wording are insufficient to identify their actual stream. Buffering, scheduling and shell presentation can change the observed order.

For example, if the screen displays `Synthetic failure` followed by `3`, the first text may be stderr from Python and the second text may be the shell displaying a stored status. Both are visible text, but they have different sources and meanings.

### 2.5 Standard input is not the script filename

The argument `hello.py` tells Python which file contains instructions. It does not supply interactive input to that program. A program may read input from the keyboard or a redirected stream, but the supplied Hello World program does not do so. If it unexpectedly waits for input, stop and inspect the file and the execution context rather than typing credentials or random values.

For awareness only, the supplied optional example in §4.6 reads one line of synthetic input. That optional exercise demonstrates the input/output distinction; it is not a requirement to learn Python input processing or write code of your own.

## 3. Internal working mechanisms — from saved source to completion status

### 3.1 Execution lifecycle

```text
Approved editor
    | save known text
    v
Project root / hello.py on disk
    ^
    | relative file access                       OS process management
    |                                                   |
Shell parses command -----------------------------------+
    | explicit interpreter path + script argument       |
    v                                                   v
Project .venv executable ---------------------> Python child process
                                                   |    |      |
                                    runtime setup --+    |      |
                                    read/parse/execute -+      |
                                    stdout / stderr -----------> terminal or capture files
                                                   |
                                           process terminates
                                                   |
                                      status reported to shell
                                                   |
                                 shell status inspected immediately
                                                   |
                                  compare observations with contract
```

The ordinary foreground execution path has the following stages:

1. The editor saves the intended file in the authorized workspace. Unsaved buffer contents may not match the file read by a separately entered shell command.
2. The shell parses the command, resolves the interpreter path, and arranges the standard streams. It asks the OS to start the program (implementation details differ across operating systems and shells).
3. The interpreter starts, initializes runtime state and determines the environment associated with that executable. In a standard virtual environment, Python uses the base installation's runtime resources together with environment-specific package locations.
4. The interpreter opens the supplied script, parses it and executes it. In CPython, normal source execution involves compilation into internal code objects and execution by its runtime. You do not need to study bytecode or write a compiler here.
5. Executed operations may write to stdout or stderr. The OS delivers the data to the connected destinations. Buffered data may be flushed at normal completion.
6. The process terminates. Its completion status is made available to the calling shell. With the foreground command complete, the shell normally returns to its prompt.
7. The learner captures the status before unrelated commands change or obscure it, records the observed output, and evaluates the contract.

This is a normal simplified path, not a universal implementation of all shells, runtimes or execution modes. Launch errors can occur before the interpreter starts; file-access and parse errors can occur before the program body executes; termination can also happen during execution or cleanup.

### 3.2 What an exit status actually represents

An exit status is a small integer-like completion outcome exposed by the execution environment. For ordinary command-line programs, zero conventionally represents successful termination and nonzero represents an exceptional or unsuccessful outcome according to the program or tool. The exact meanings of nonzero codes are application- and platform-specific.

In the supplied Python examples, reaching the end of the script normally yields status 0. The supplied failure script explicitly requests termination with status 3 using `raise SystemExit(3)`; with no exception interception or shutdown error, that request produces status 3. The number 3 is a local exercise convention, not a universal Python or operating system definition for every error. `SystemExit` is a Python exception used to request termination; a normally handled top-level exit request differs from an uncaught ordinary runtime error that often prints a traceback. Advanced exception handling is outside this lesson.

A successful return does not certify that a business rule, numerical result, security condition or model prediction is correct. It does not certify that a file was updated, that the right input was used, or that the intended interpreter was selected. Those require independent checks. A nonzero return similarly does not identify the root cause by itself.

| Situation | Typical status observation | What remains to investigate |
|---|---|---|
| Expected program completes normally | 0 | Output contract and intended runtime |
| Intentional failure fixture | 3 | Whether the expected diagnostic and code were observed |
| Wrong output fixture | 0 | Output contract mismatch despite normal termination |
| Shell cannot find a command | Bash commonly 127 | Command path and whether Python ever started |
| Shell finds a command but cannot execute it | Bash commonly 126 | Executability, permission or compatibility; never weaken controls blindly |
| Python starts but cannot open script | Nonzero; exact code depends on runtime | Cwd, filename, permissions and diagnostic |
| Program interrupted or killed | Nonzero or signal-related reporting in many environments | Caller and OS-specific termination details |

Bash often uses `128 + signal number` for termination by a fatal signal. These conventions are not portable numerical diagnoses. Do not deliberately terminate real processes, produce permission errors or force failures to learn these codes. The three safe fixtures are sufficient.

### 3.3 Shell-specific status tracking

| Shell | Command to display the recent outcome | Important distinction |
|---|---|---|
| Bash / zsh | `echo $?` | The value refers to the most recent command or pipeline outcome. The display command itself becomes a new command. |
| PowerShell | `$LASTEXITCODE` | Numeric exit code of the most recent native program or applicable script; `$?` is a Boolean success indicator, not the numeric code. |
| Windows Command Prompt (`cmd.exe`) | `echo %ERRORLEVEL%` | With ordinary command extensions and no shadowing `ERRORLEVEL` variable; run as a separate interactive line. |

In Bash/zsh, `echo $?` displays the previous value because expansion occurs before `echo` executes. If you run another `echo` afterward, a new status may be zero, even if the Python run failed. In PowerShell, an unrelated native executable can replace `$LASTEXITCODE`; ordinary cmdlets may not change that variable, so an old value can survive a failed launch. Do not interpret a stale value as the result of a process that never started. In Command Prompt, avoid capturing inside parenthesized blocks where expansion timing differs; an actual environment variable named `ERRORLEVEL` can shadow the dynamic value.

Use an ordinary foreground interactive shell, enter the run command, then immediately enter the correct status capture. Do not use a pipeline, background job, compound command, automatic wrapper or GUI action between these steps. In Bash a pipeline's status may be that of the last command rather than Python. Shell settings, such as automatic exit-on-error or PowerShell's native-command error behavior, can also affect control flow. If your session terminates or stops before capture, record the missing status as PENDING and use an authorized normal interactive session; do not change security policies or global shell configuration to force the result.

### 3.4 Save the value before later inspection

A shell variable is a temporary named value in the current shell. For a later evidence note you can preserve the number immediately after the program completes:

```bash
./.venv/bin/python failure.py
run_status=$?
printf 'Exit status: %s\n' "$run_status"
```

In the supplied failure case the expected displayed status is 3. The assignment copies the previous status; later commands can change `$?` without changing `run_status`. The `printf` format displays the saved value on its own line. Do not type the literal expected value into the variable.

PowerShell equivalent:

```powershell
& .\.venv\Scripts\python.exe failure.py
$runStatus = $LASTEXITCODE
$runStatus
```

Command Prompt equivalent (ordinary interactive prompt):

```bat
.\.venv\Scripts\python.exe failure.py
set "RUN_STATUS=%ERRORLEVEL%"
echo %RUN_STATUS%
```

These assignments affect the current shell session only and are not persistent system settings. They are useful for learning, not a requirement to build a shell script. If there was an interpreter launch error, inspect it and record launch failure rather than blindly trusting a previously stored value.

## 4. Supplied programs and worked output contracts

### 4.1 What is an output contract?

An output contract states observable behavior that must occur for a particular input, environment and operation. In this lesson the contract includes the text in stdout, the text in stderr, and the exit status. It also assumes the actual intended interpreter and file were run. A contract is chosen before observing the result, so it cannot be redefined after a mismatch merely to make a run appear successful.

For the primary greeting, the expected stdout is one line `Hello, Module 18!` (including the normal newline), stderr is empty, and exit status is 0. Platform-native line endings may differ at the byte level. Compare the logical text and number of lines in this beginner exercise; do not assert byte-for-byte equality across operating systems. The expected result is a specification, not a transcript of your machine.

### 4.2 Positive fixture: `hello.py`

Create a plain-text file named `hello.py` containing exactly the following supplied line:

```python
print("Hello, Module 18!")
```

| Part | Meaning |
|---|---|
| `print` | Built-in Python function that writes text, normally to stdout |
| `(` and `)` | Enclose the value supplied to the function |
| `"Hello, Module 18!"` | A string literal containing the exact message; the quote characters delimit it, not part of the printed message |
| End of file | The script has no additional work; normal completion is expected |

**EXPECTED stdout:**

```text
Hello, Module 18!
```

**EXPECTED stderr:** empty. **EXPECTED exit status:** `0`.

The display of the message is not the exit status. The number will only appear in your terminal if a caller or the shell explicitly displays it.

### 4.3 Intentional failure fixture: `failure.py`

Create a separate file named `failure.py` using the exact supplied content:

```python
import sys
print("Synthetic failure", file=sys.stderr)
raise SystemExit(3)
```

| Line | What it does |
|---|---|
| `import sys` | Makes Python's built-in runtime-related `sys` module available; no external package is needed |
| `print("Synthetic failure", file=sys.stderr)` | Writes a harmless diagnostic to the standard error stream rather than the default output stream |
| `raise SystemExit(3)` | Requests process termination with the integer status 3 |

**EXPECTED stdout:** empty. **EXPECTED stderr:** one line `Synthetic failure`. **EXPECTED exit status:** `3`.

This example is designed to report failure. It does not simulate a hardware problem, corruption, malicious behavior or a broken Python installation. Observing the planned diagnostic and status means the *negative test* passed; the process still reported nonzero. These two descriptions are compatible.

### 4.4 Incorrect-but-zero fixture: `wrong.py`

Create a third file named `wrong.py` containing:

```python
print("Goodbye")
```

**EXPECTED stdout for this fixture:** one line `Goodbye`. **EXPECTED stderr:** empty. **EXPECTED exit status:** `0`.

If the intended product requirement is `Hello, Module 18!`, the result is wrong. Python understands and executes the instruction it was given. The interpreter does not know that the learner wanted a different greeting. There is no syntax error, no deliberate nonzero return, and no need to reinstall Python. The mismatch lies between the supplied program's behavior and the external greeting requirement.

This example deliberately has two evaluation levels:

- The negative demonstration passes if you observe `Goodbye`, empty stderr and status 0.
- The Hello World output contract fails because the required greeting was not produced.

Do not edit `wrong.py` to make it print the correct greeting. Preserving the fixture demonstrates the point of the exercise.

### 4.5 Compare the three cases before running them

| Fixture | Expected stdout | Expected stderr | Expected status | Process report | Greeting requirement | Exercise outcome if matched |
|---|---|---|---:|---|---|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Success | Pass | Positive test passes |
| `failure.py` | Empty | `Synthetic failure` | 3 | Failure | Fail | Intended failure test passes |
| `wrong.py` | `Goodbye` | Empty | 0 | Success | Fail | Semantic mismatch test passes |

The table is a prediction. Write your own interpretation before executing. A test compares a stated expectation with observation; a zero exit status is one observation, not a substitute for the comparison.

### 4.6 Optional supplied standard-input demonstration

The following additional fixture is optional and is not part of the module's required three-program contract. If the core is understood and you have an authorized interactive terminal, create `input_demo.py` in the disposable lesson root:

```python
message = input()
print(message)
```

`input()` waits for a line of text on stdin and returns it without its trailing newline. The first line stores that value under the name `message`; the second prints it to stdout. Type only the synthetic word `practice`, followed by Enter. Do not enter a password or any personal information. The expected program stdout is `practice` followed by a newline, stderr is empty and status is 0. The terminal may echo your typed characters as well; the echo is not a second program result. If input is unavailable, an end-of-file condition may cause a different result. Do not run this optional fixture if you do not have an interactive input channel. Stop and record PENDING if it cannot be used safely.

## 5. Verification design, safety and engineering trade-offs

### 5.1 Verify identity before results

A repeatable experiment specifies its inputs and environment. Use the earlier lessons to check the following:

| Evidence | Reason |
|---|---|
| Authorized private root | Prevents accidental operation on a real project |
| Correct saved filename and contents | Prevents running an old buffer, another file or unexpected code |
| Interpreter path and version | Different commands can select different Python installations |
| Prefix comparison | Supports verification of a normal virtual environment |
| Shell and platform | Determines command syntax and status mechanism |
| Independent expected outputs | Establishes a test contract before execution |
| Actual output and immediately captured status | Establishes observed behavior under the tested conditions |
| Known limitations | Prevents unsupported claims about portability or safety |

All three fixtures use only built-in Python functionality or its standard library. There is no dependency to download, no need for network access, and no Git initialization requirement for this lesson. An approved existing interpreter and virtual environment are sufficient. Create a fresh project environment with the approved base interpreter only if needed, as in Lesson 06. Do not reuse a venv copied from another OS or architecture.

### 5.2 Evidence classification

Use the same terms as the module roadmap and Lesson 13:

| Class | Meaning in this lesson |
|---|---|
| SUPPLIED | The three known program texts and the provided exercise specification |
| EXPECTED | Predicted output or status, not yet measured |
| ILLUSTRATIVE | Constructed teaching transcript or scenario |
| OBSERVED | Actual output/status or actual file/interpreter information inspected by you |
| PENDING | A required observation cannot be made in the available environment |

A combined terminal display may establish that certain text appeared, but not separately prove which stream contained each line. The provided source explains the intended destination. Optional stream capture in §7.5 provides stronger evidence. If it is not possible, label stream attribution as inferred from the reviewed source, not independently captured. Separate the prediction from the observation; do not replace actual results with the expected table.

### 5.3 Practical safeguards

- Use a new authorized private directory, not an existing workplace repository, home directory as a project root, synced folder containing personal data or a production machine.
- Read and compare each supplied file before execution. The fact that code is short, local or written in Python does not make arbitrary code safe. A venv is dependency isolation, not a security boundary.
- Avoid new installations when suitable approved tools exist. If a venv is unavailable, follow Lesson 06 and the relevant trusted installation guidance only with permission; mark live gates pending if blocked.
- Never paste unknown commands from an error message or execute downloaded code to solve this exercise. Do not add administrator rights, bypass PowerShell policies or change global PATH.
- Do not collect raw environment dumps, credentials, unrelated logs, screenshots containing personal information or full identifying paths. Redact only the shareable copy, not the recorded meaning of the observation.
- Redirect output only to new known files in a fresh private evidence folder; `>` can replace existing contents. Do not use append mode to combine separate test runs ambiguously.
- Stop when the file or executable is unexpected, an authorization or security warning occurs, the directory is outside the agreed root, a real secret appears, or required resources are unavailable. Seek authorized help rather than forcing execution.

### 5.4 Trade-offs

| Choice | Benefit | Limitation / decision for this lesson |
|---|---|---|
| Explicit venv executable versus bare `python` | Explicit command removes normal PATH ambiguity | Path depends on OS and workspace; prefer explicit local path here |
| Terminal observation versus separate capture | Terminal is quick and beginner-friendly | Combined display cannot independently verify each stream; optionally capture them separately |
| Status-only verification versus full output contract | Status is cheap to check | It misses semantic failures; always compare expected behavior |
| Exact byte comparison versus logical text | Bytes can identify encoding and line-ending differences | Logical text suffices for this ASCII teaching fixture; do not generalize to binary protocols |
| Small known fixtures versus real application tests | Low cost, predictable evidence, safe practice | Does not establish full application or production readiness |
| GUI run button versus explicit terminal invocation | GUI convenience | Selected interpreter, file and terminal may differ; use explicit commands as primary evidence |
| Reusing an approved environment versus fresh creation | Saves disk space and setup time | Prior state may affect behavior; record identity and recreate when needed |

## 6. Tools, commands and platform-specific procedures

### 6.1 Required environment

Use an authorized local editor, a working shell and a verified compatible Python 3 installation with `venv` support from Lessons 04–06. No particular minor Python version is mandated by these simple fixtures; use the supported, compatible version selected for your curriculum. Check that the architecture and operating system are compatible with the installed interpreter. Existing approved VS Code is optional; a plain-text editor plus a separate terminal is sufficient.

No GPU, VM, account, paid tool, third-party dependency, debugger extension, Git remote or new security configuration is needed. If Python cannot be safely run on your device, use the conceptual alternative in §7.7 and leave execution gates pending.

### 6.2 Identify the shell and project root

Run only the row appropriate to your shell, from your new lesson project directory. The listing commands inspect names and metadata; they do not execute the files.

| Shell | Display current directory | List files | Read known source text |
|---|---|---|---|
| Bash/zsh | `pwd` | `ls -a` | `cat hello.py` |
| PowerShell | `Get-Location` | `Get-ChildItem -Force` | `Get-Content -LiteralPath .\hello.py` |
| Command Prompt | `cd` | `dir /a` | `type hello.py` |

- `-a`, `-Force` and `/a` expose more entries, including hidden entries as applicable to the command. They are not equivalent universal options. `Get-ChildItem -Force` here is read-only; do not generalize that option to write commands.
- `cat` and `type` display a known plain-text file; PowerShell's `-LiteralPath` avoids wildcard interpretation. Repeat only for the supplied `failure.py` and `wrong.py`. Do not read unrelated or secret-bearing files.
- `cd` without arguments displays the directory in Command Prompt; in Bash `cd` without arguments usually changes directory to the home directory, so use `pwd` instead.
- If the project path contains spaces, quote the complete path when navigating with the appropriate shell. Use the file manager to open the intended folder if uncertain. Verify the actual location again after navigation.

### 6.3 Verify the intended interpreter

After confirming the standard `.venv` already exists in the authorized root, inspect it with the following commands. Use the normal invocation path rather than resolving a venv symlink to a base executable. The `-c` argument instructs Python to execute the supplied short inspection text directly; you are not expected to write these statements.

Bash/zsh:

```bash
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

Command Prompt:

```bat
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

Expected: your approved Python version, an executable location corresponding to the project environment, and `True` for the prefix comparison in a standard venv. A venv executable may be a symbolic link on some systems. Record the invocation path and actual reported identity; do not assume the resolved target path alone establishes environment membership. `sys.executable` can be unavailable in unusual environments. Stop if it is missing or ambiguous rather than certifying the environment. A `True` result does not establish security isolation or prove all dependencies are present.

If `.venv` is absent, create it only in the new approved lesson directory using the already verified base interpreter (Lesson 06). For example, use `python3 -m venv .venv` on Unix-like systems, or `python -m venv .venv` in Windows PowerShell/Command Prompt only if that exact command has already been verified as the intended installed base runtime. If a Windows launcher is used, ensure the runtime is installed and explicitly approved first; do not trigger an automatic download. `-m venv` runs the standard environment-creation module, and `.venv` is its destination directory. This creates files and may bootstrap pip locally depending on the distribution; it is not a read-only operation. Do not run it over an existing or unknown directory. If it fails, consult Lesson 06; do not install missing system components or change policies without authorization.

### 6.4 Execute each file and inspect status immediately

Run one pair at a time and write down the observations before starting the next pair. Use the command pairs below, not a batch of commands pasted all at once. Python runs in the foreground. The expected values are not typed into the shell.

**Bash/zsh (Linux/macOS):**

```bash
./.venv/bin/python hello.py
echo $?
```

```bash
./.venv/bin/python failure.py
echo $?
```

```bash
./.venv/bin/python wrong.py
echo $?
```

**Windows PowerShell:**

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

```powershell
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
```

```powershell
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

**Windows Command Prompt (optional equivalent):**

```bat
.\.venv\Scripts\python.exe hello.py
echo %ERRORLEVEL%
```

```bat
.\.venv\Scripts\python.exe failure.py
echo %ERRORLEVEL%
```

```bat
.\.venv\Scripts\python.exe wrong.py
echo %ERRORLEVEL%
```

For each pair, the first line executes the known source; the second displays status in that shell. A returned number without the associated command and actual output is insufficient evidence. Do not type these shell-specific commands into the Python interactive prompt (`>>>`), and do not treat a visible old transcript as a new execution.

### 6.5 Command interpretation reference

| Syntax | Purpose and effect | Verification / common pitfall |
|---|---|---|
| `./.venv/bin/python` | Invoke local venv executable in Bash/zsh | Requires correct cwd and executable; missing path is a launch error |
| `& .\.venv\Scripts\python.exe` | Invoke native interpreter in PowerShell | `&` is PowerShell call operator, not part of the file path |
| `.\.venv\Scripts\python.exe` | Invoke interpreter in cmd | Does not use PowerShell's `&` syntax |
| `hello.py` | Argument naming supplied script | Python must be able to open the intended saved file |
| `--version` | Inspect runtime version | Does not show whether editor uses same executable |
| `-c "..."` | Run a short supplied inspection statement | Use verified code only; not the same as executing a script filename |
| `echo $?` | Display previous shell outcome in Bash/zsh | Running another command first loses the value |
| `$LASTEXITCODE` | Display last native exit code in PowerShell | `$?` is Boolean; a failed launch may leave old numeric state |
| `echo %ERRORLEVEL%` | Display command error level in cmd | Standard interactive context, no shadowing variable |
| `run_status=$?` | Preserve numeric result in Bash/zsh | No spaces around `=`; do immediately |
| `$runStatus = $LASTEXITCODE` | Preserve numeric result in PowerShell | Only trust if intended native process ran |
| `set "RUN_STATUS=%ERRORLEVEL%"` | Preserve result in cmd | Enter on its own line, not in an expansion-sensitive block |

None of the inspection commands requires administrator privileges. Actual execution can run code with your user permissions. This lesson restricts that capability to reviewed synthetic files.

### 6.6 Separate stream capture (optional, stronger evidence)

The `>` operator can redirect normal output to a file, and `2>` can redirect error output to another file. In Bash/zsh and cmd these follow standard descriptor-style syntax. PowerShell has its own stream numbering and redirection semantics; for native commands `>` and `2>` capture stdout/success output and stderr/error output respectively, but encoding, formatting and error records can vary by version. PowerShell 7.4 introduced preservation of native stdout bytes when directly redirecting that stream; this does not imply all stderr capture or combined output is byte-identical. Inspect text rather than assuming identical file bytes across shells.

**Safety:** Redirection can create or truncate files before the Python code starts. Verify that the new private evidence folder and output filenames do not exist before running a capture. Use unique filenames for each new run; never redirect to `hello.py`, a README, an earlier evidence file or a real log. Do not combine streams using `2>&1` for this exercise because you need separate destinations. See §7.5 for a bounded example. A redirection failure may prevent the interpreter from running, so a nonzero outcome from the shell is not automatically Python's status.

## 7. Guided practical activity — execute and verify the three supplied programs

### 7.1 Goal, resources and authorization

**Goal:** Show that you can execute known code through an identified virtual environment, observe program output and numeric status separately, identify a planned failure and explain a semantic mismatch despite status zero.

Use only a new private workspace within the learning area established in Module 00. Obtain permission before any setup on a managed computer. Use existing approved tools, no third-party downloads, no paid services and no real credentials. Disk usage consists of small text fixtures, a local environment if needed and small private evidence files. No elevated privileges are required with a suitable approved setup.

Choose a new parent such as `module18-lesson14-practice` and create the child `guided-run` using your file manager. If either name is already used, choose a new unique name rather than modifying the existing directory. The project tree below is a learner-owned exercise, not an addition to the original curriculum tree.

```text
module18-lesson14-practice/
├── guided-run/
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   └── .venv/                  # local generated state, if created
└── evidence-private/           # separate folder, created only when needed
```

The optional `input_demo.py` may be created later in the guided folder if appropriate. Keep private evidence outside any repository. No repository is created in this lesson. Do not copy an existing venv, run an executable from an unknown project or open a real credential-bearing folder to obtain examples.

### 7.2 Step 1 — prepare and verify

1. Open `guided-run` in your approved editor and open an ordinary interactive shell in that folder. Keep the terminal at the shell prompt, not the Python REPL.
2. Inspect the current directory and list files using §6.2. Confirm that the folder is the intended new workspace and no unrelated files are present.
3. Create and save exactly the three files from §4.2–§4.4 using the editor. Ensure the extensions really end in `.py`, not `.py.txt`. Do not copy the surrounding Markdown fences or prompts into the files. Compare their saved contents using the editor or the source inspection commands from §6.2.
4. Create the project-local `.venv` using Lesson 06 and §6.3 if required. Use an approved installed Python, not a newly downloaded runtime. Verify the executable, version and prefix difference before continuing. If a new environment cannot be created, use an already authorized environment with its verified explicit path only if the owner approves; document the changed arrangement. A missing or unsuitable environment means the venv-specific gate remains pending.
5. Record shell, OS, actual runtime version, redacted executable path, root and evidence class. Do not write the entire environment into the record. Confirm there is no active wrapper or auto-run mechanism that obscures which file is being executed.

**Stop condition:** If the source differs from the supplied text, the environment path is unknown, or any permission warning occurs, investigate safely before execution. Do not make unapproved software or system changes.

### 7.3 Step 2 — make predictions

Without running the files, write a table with one row per program. Include predicted stdout, stderr, numeric exit status, whether the process reports success, and whether the greeting requirement is satisfied. Refer to the source line that determines each prediction. Check your predictions against §4.5 after attempting them; preserve your original prediction and note corrections separately.

### 7.4 Step 3 — run and inspect the three fixtures

Use §6.4 and select your actual shell. Run one pair at a time. In each case, inspect the terminal output and capture the status immediately. If you prefer to preserve the number for later evidence, use the corresponding assignment in §3.4 instead of the immediate display alone. Do not inspect files, issue `git status`, run another Python command or switch tools between execution and status capture.

The following transcript is **ILLUSTRATIVE**, showing an ordinary Bash session with prompt markers. Do not type `$` prompt markers. Your path, prompt and terminal appearance will differ.

```text
$ ./.venv/bin/python hello.py
Hello, Module 18!
$ echo $?
0
$ ./.venv/bin/python failure.py
Synthetic failure
$ echo $?
3
$ ./.venv/bin/python wrong.py
Goodbye
$ echo $?
0
```

The line `Synthetic failure` is intended as stderr; the example transcript alone does not prove the streams were separated. The lines `0`, `3`, `0` are the shell's display of status, not output produced by the fixtures.

**Interpretation:** For `hello.py`, expected greeting and normal status meet the stated contract, subject to stream observation and verified identity. For `failure.py`, the intentional nonzero return is a successful negative test, not a successful process. For `wrong.py`, the fixture matches its predicted wrong behavior while failing the intended greeting requirement. If any actual result differs, record the difference and use §9 rather than rewriting the fixture or the record.

### 7.5 Step 4 — independently inspect stdout and stderr (optional capture)

If authorized and the shell supports the following syntax, create the separate empty `evidence-private` sibling directory shown in §7.1. Confirm the six filenames in the commands below do not exist and are not symbolic links or other references to existing files. If the folder is already used or its origin is unknown, create a new uniquely named private parent and adjust the verified paths; do not overwrite. Perform these runs only from `guided-run`. These are new executions; record their statuses separately from the earlier interactive runs.

**Bash/zsh:**

```bash
./.venv/bin/python hello.py > ../evidence-private/hello.stdout.txt 2> ../evidence-private/hello.stderr.txt
hello_status=$?
printf 'Hello status: %s\n' "$hello_status"
```

```bash
./.venv/bin/python failure.py > ../evidence-private/failure.stdout.txt 2> ../evidence-private/failure.stderr.txt
failure_status=$?
printf 'Failure status: %s\n' "$failure_status"
```

```bash
./.venv/bin/python wrong.py > ../evidence-private/wrong.stdout.txt 2> ../evidence-private/wrong.stderr.txt
wrong_status=$?
printf 'Wrong status: %s\n' "$wrong_status"
```

**PowerShell:**

```powershell
& .\.venv\Scripts\python.exe hello.py > ..\evidence-private\hello.stdout.txt 2> ..\evidence-private\hello.stderr.txt
$helloStatus = $LASTEXITCODE
$helloStatus
```

```powershell
& .\.venv\Scripts\python.exe failure.py > ..\evidence-private\failure.stdout.txt 2> ..\evidence-private\failure.stderr.txt
$failureStatus = $LASTEXITCODE
$failureStatus
```

```powershell
& .\.venv\Scripts\python.exe wrong.py > ..\evidence-private\wrong.stdout.txt 2> ..\evidence-private\wrong.stderr.txt
$wrongStatus = $LASTEXITCODE
$wrongStatus
```

The output files are the destination arguments of the redirection operators; the shell handles their opening, not the Python script. Save the actual status before inspecting the files. If a redirection fails or the interpreter does not start, stop and record the error rather than treating a stale native status as a valid test outcome. Do not run the Bash and PowerShell capture sets in the same evidence directory; use only your shell's set once with fresh filenames.

Inspect only the six newly generated files using the file manager and an approved text editor. In Bash/zsh you can use `cat ../evidence-private/hello.stdout.txt` and the corresponding known filenames. In PowerShell use `Get-Content -LiteralPath ..\evidence-private\hello.stdout.txt` and the corresponding known filenames. Expect the logical text below. For PowerShell, version-specific stderr presentation can add formatting; record that separately rather than claiming raw byte equivalence to the native stream. A zero-length file in Bash can establish absence of bytes in that capture, but a file size alone is not a portable text-content test due to encoding markers and other shell formatting. Inspect actual contents.

| Capture file | Expected logical text |
|---|---|
| `hello.stdout.txt` | One line `Hello, Module 18!` |
| `hello.stderr.txt` | Empty |
| `failure.stdout.txt` | Empty |
| `failure.stderr.txt` | `Synthetic failure` diagnostic |
| `wrong.stdout.txt` | One line `Goodbye` |
| `wrong.stderr.txt` | Empty |

The expected statuses for the separate runs remain 0, 3 and 0. The lack of visible Python output in the terminal during redirection is normal: it was directed into files. The shell's status display is not redirected by the first command because it is a separate command. Do not interpret the blank terminal as a failed program.

If capture is unavailable, keep your observed combined display and status, and document that stream destinations are understood from the supplied source rather than independently observed. Do not present an inferred empty stream as a measured fact.

### 7.6 Step 5 — record evidence and explain the results

Use your private learning notes from Lesson 13. The table below is intentionally blank for actual observations. The expected result comes from §4.5, not from an earlier user's run.

| Run ID / date | Fixture | Actual terminal or stdout text | Actual stderr / attribution method | Captured status | Contract comparison | Evidence class / limitation |
|---|---|---|---|---|---|---|
| | `hello.py` | | | | | |
| | `failure.py` | | | | | |
| | `wrong.py` | | | | | |

Also record platform, shell, base/venv identity, sanitized cwd, exact command, when status was captured, and any unexpected behavior. If using a redacted transcript, replace identifying paths with a consistent label such as `[private-root]` without altering the relevant filename, output or status. Do not paste real keys, entire environment variables or unrelated logs into your notes.

Write three short explanations: why the positive result is acceptable, why the nonzero result was expected and why zero is insufficient for the incorrect greeting. If the actual result differs, add a separate diagnostic record rather than deleting the initial observation.

### 7.7 Alternative track and cleanup

If a required tool is unavailable, use the supplied fixture text, diagram and expected table to predict all three outcomes on paper. Write the command syntax appropriate to your intended shell and explain each line. Mark actual execution, environment identity and stream capture as PENDING. A conceptual demonstration is not equivalent to having executed the scripts.

If the editor is unavailable, use an existing approved plain-text editor and external terminal; no VS Code-specific live observation is necessary for the core. If there is no approved compatible venv, return to the environment prerequisite rather than weakening a restriction. No remote system or account is needed.

When finished, preserve sanitized notes and any private evidence required by your learning contract. Close the lesson terminal if no longer needed. The fixture files and local environment can remain in their private workspace for review. If cleanup is necessary, verify exactly which files were created, preserve any unique evidence, and use an approved file manager to remove only that known disposable workspace after explicit review. Never remove a parent learning directory, an unknown environment or an existing project. There is no mandatory deletion command.

**Guided outcome:** You should be able to repeat the three core runs independently, report what was actually observed and explain the three different contract outcomes. If you cannot verify a mandatory operation, record the blocker and next authorized action.

## 8. Engineering applications, best practices and technical trade-offs

### 8.1 How this lesson transfers to industry

The small greeting program is intentionally simple. Its engineering structure, however, is shared by much larger systems: an agreed input, an identified execution context, a measurable result, diagnostics and a reported completion outcome. The following scenarios illustrate that relationship without requiring you to implement the later technologies.

| Engineering discipline | Illustrative situation | Why status alone is insufficient | Additional verification |
|---|---|---|---|
| Software engineering | A command-line application converts a document | It exits 0 but writes an empty output file | Compare format and required content against the specification |
| Data engineering | A data-processing script completes a batch | It exits 0 but processes fewer rows than intended | Verify input/output counts and quality rules |
| DevOps and SRE | An authorized operational health command completes | The command runs successfully but reports an unhealthy component | Evaluate the reported health measurement and its meaning |
| Backend engineering | A service client receives a successful HTTP response | The body contains unexpected fields or data | Verify response contract; distinguish HTTP status from process exit status |
| Machine learning | An experiment finishes training | It may produce a model with insufficient evaluation quality | Check evaluation metrics, data assumptions and saved model evidence |
| MLOps | A model-related job exits normally | It may have used an unintended model or environment | Check model/data/runtime identities and release criteria |
| Generative AI | An inference request returns text successfully | The output can be incorrect, unsupported or malformed | Evaluate task-specific output and quality constraints |

Do not infer that stdout, stderr and numeric process status are the same thing as an HTTP response, database status or model evaluation score. They operate at different interfaces. The transferable principle is to verify each relevant interface against its own contract.

### 8.2 The engineering verification loop

```text
Requirement / expected behavior
             |
             v
Confirm authorized environment + correct inputs
             |
             v
Execute the smallest known operation
             |
             v
Observe output, diagnostics and status independently
             |
             v
Compare with the requirement
        /                   \
  Match                     Mismatch / missing evidence
    |                              |
    v                              v
Record bounded result        Isolate the failing layer
                                  |
                                  v
                             Scoped correction
                                  |
                                  v
                          Repeat the same contract check
```

The loop separates execution from evaluation. A failure that is deliberately requested and correctly observed can demonstrate that the checking procedure works. Such a negative test is not a defect in the test environment. A positive test checks the expected successful behavior. The semantic mismatch fixture is especially important because a verification method that checks only status would incorrectly classify it as meeting the greeting requirement.

### 8.3 Best practices

- Write the expectation before observing the result. Keep input, interpreter, file and environment identity traceable.
- Prefer the smallest safe, deterministic fixture that answers your diagnostic question. Change one variable at a time.
- Capture completion status at the correct boundary. A pipeline, additional command or wrapper may report its own outcome rather than that of the intended program.
- Observe stderr separately when it matters. Avoid treating every diagnostic as fatal or every empty stream as reassuring.
- Preserve the original failure evidence and record a corrective attempt separately. Avoid repeated blind execution of unknown or unexpected code.
- Do not claim broad reproducibility, security or application correctness from a single successful execution.
- Keep documentation concise and useful: show the exact run command, intended result, observed result, context and limitations without collecting unrelated private information.

Later lessons introduce broader health checks and integrated assessment. Formal test frameworks, CI/CD automation, production monitoring and model evaluation are outside this lesson's implementation scope.

## 9. Evidence-based troubleshooting

### 9.1 Locate the failure layer before making changes

| Observation | Plausible explanations | First safe observations | Smallest appropriate action |
|---|---|---|---|
| Interpreter command cannot be launched | Wrong cwd; missing `.venv`; wrong OS path; permission issue | Confirm cwd, expected interpreter location and platform | Correct the verified path or revisit Lesson 06; stop on security/permission restriction |
| Python starts but says it cannot open the file | Wrong filename, directory, extension, permissions or missing file | Inspect cwd, file listing and exact saved filename | Navigate to the intended root or correct a documented typo; do not create files in unknown locations |
| The terminal shows `>>>` | You are in Python's interactive prompt, not the shell | Identify the actual prompt and session | Use a new approved shell terminal or end the known interactive session safely |
| Editor shows new text but shell produces old greeting | Unsaved buffer, different file, different cwd | Compare saved source and actual project root | Save only the intended fixture and rerun once after verification |
| `Hello, Module 18!` appears but status is nonzero | Shutdown or output error; wrong status attribution; unexpected code | Inspect exact command, source, diagnostic and capture timing | Stop if context is unclear; correct the evidence procedure and rerun only verified fixture |
| `failure.py` displays `Synthetic failure`, status 3 | Intended negative fixture | Confirm source, stderr attribution and immediate status | Record negative test pass; no repair required |
| `failure.py` displays the expected diagnostic but status is 0 | Status captured after another command; source edited; wrapper behavior | Inspect source, shell, capture timing and invocation | Repeat direct known run followed immediately by correct status command |
| `wrong.py` prints `Goodbye`, status 0 | Intended semantic mismatch | Compare greeting requirement and actual output | Record contract failure despite normal process completion; preserve the fixture |
| No text appears during capture | Redirection sends output to files; program or launch failure | Check capture paths and status; inspect only intended files | Interpret new files rather than assuming the program failed |
| Redirection produces an access error | Wrong destination, existing file protection or insufficient permission | Verify private destination and filename; determine whether process started | Stop; use fresh approved destination or mark capture pending |
| Program unexpectedly waits for input | Wrong file, interactive mode, different code or optional input fixture | Inspect source and prompt; do not supply sensitive values | Stop unexpected execution safely in the dedicated lesson terminal, then diagnose; do not kill unrelated processes |
| Status number changes after another command | Shell's recent status changed | Check order of commands | Save or display the value immediately after each run |
| stderr contains additional text | Warning, runtime configuration, shell formatting or unexpected program behavior | Compare source and environment; distinguish shell diagnostic from program output | Record extra text and investigate approved configuration; do not suppress it to force a pass |
| Runtime reports a different version or executable | Wrong environment, alias/launcher or editor selection mismatch | Compare explicit path, `sys.executable`, prefix and selected editor interpreter | Use verified project-local executable or revisit Lessons 05–06 |

### 9.2 Worked diagnostic case A — shell launch versus script open

**ILLUSTRATIVE scenario:** The learner types a relative command from the parent folder rather than `guided-run`. The path `./.venv/bin/python` does not exist there. In Bash this may report a command-not-found or no-such-file error and a nonzero shell outcome. The intended Python process might never have started. It is not evidence of a Python syntax error.

A second possibility is that the venv executable exists but `hello.py` is not in the current directory. Python can start, report that it cannot open the script and terminate nonzero. This is a different layer of failure. In both cases inspect the root and path before trying to repair anything. Do not reinstall the interpreter merely because the relative command failed.

The safe diagnostic order is:

1. Confirm the intended root with `pwd` or `Get-Location`.
2. Inspect the exact names and whether the interpreter path and source exist.
3. Verify the executable using §6.3 if it is known and authorized.
4. Compare the saved fixture with §4 before rerunning.
5. Capture output and status immediately, and record the corrected attempt separately.

### 9.3 Worked diagnostic case B — stale status

**ILLUSTRATIVE Bash transcript (not a recommended sequence):**

```text
$ ./.venv/bin/python failure.py
Synthetic failure
$ echo "Ready for review"
Ready for review
$ echo $?
0
```

The final `0` belongs to the intervening `echo` command, not `failure.py`. The original Python status has not been recorded. It would be dishonest to write `failure.py returned 0` based only on this transcript.

Correct procedure: run the known fixture again only after confirming it is safe, then immediately save `run_status=$?` or display `echo $?`. For PowerShell a similar loss can occur when another native program runs between the intended program and `$LASTEXITCODE`; a cmdlet may leave an old value instead. Identify the actual shell and use its appropriate semantics.

### 9.4 Worked diagnostic case C — semantic mismatch

**SUPPLIED scenario:** `wrong.py` outputs `Goodbye` and exits 0. The agreed product requirement is `Hello, Module 18!`. There is no reason to change the venv or reinstall Python. Compare source to the requirement, distinguish correct execution of instructions from satisfaction of intended behavior, and label the mismatch honestly. Because `wrong.py` is the deliberate negative fixture, leave it unchanged. Future programming lessons will teach how to correct a real program; this lesson teaches how to detect the mismatch.

### 9.5 When to stop

Stop if you cannot identify the executable or source, the command could modify unrelated data, an authorization or security warning appears, evidence contains sensitive information, or correcting the issue would require changing managed settings. Do not escalate privileges or disable controls. Record the blocker, relevant sanitized observation, plausible explanations and the next authorized action. Unresolved evidence is a legitimate learning result; it is not grounds for inventing a successful outcome.

## 10. Independent practice and evidence collection

### 10.1 Task A — reproduce without the guided transcript

Create a different new authorized root named `independent-run` under your private lesson practice parent (choose a unique name if it already exists). Use the same three supplied source texts, not a copy of the previously generated venv or output files. Keep independent evidence separate from the guided record. Use a fresh standard `.venv` if approved and feasible, or explicitly document an authorized existing environment and mark recreation pending if it cannot be done. Do not copy or rename a venv.

Without looking at the expected output table:

1. Explain which prerequisite tool and shell you need and why.
2. Identify the current directory and actual intended interpreter using the earlier lessons.
3. Predict each fixture's stdout, stderr, status and greeting contract result.
4. Run the three known fixtures through the verified executable. Capture the status immediately after each run, using the appropriate mechanism for your shell.
5. Record combined terminal observations or independently capture each stream in a fresh private directory using the safe procedure already studied. Distinguish source-based inference from measured stream contents.
6. Compare your observations to the expected contract. Identify the positive case, deliberate process failure and semantic mismatch.
7. Explain how a status-only verifier would misclassify one result. Do not write an automated verifier yet.

**Expected deliverable:** A fresh evidence table, a short explanation of each outcome, the sanitized runtime identity, and a statement of the limits of your test. The proof is the actual independent process, not a copied transcript.

### 10.2 Task B — distinguish error layers on paper

For each supplied scenario, identify the most likely failing layer, one alternative explanation, the smallest safe inspection and the condition that would justify retesting.

| Scenario | Your failing-layer hypothesis | Your inspection | Your next action |
|---|---|---|---|
| The shell cannot locate the explicit interpreter path | | | |
| Python reports it cannot open `hello.py` | | | |
| The editor and saved source display different text | | | |
| An intervening command runs before status capture | | | |
| The output is `Goodbye` but status is 0 | | | |
| Both output streams were redirected into the same file | | | |

These are reasoning exercises, not instructions to cause actual failures. Do not intentionally damage the environment, remove files, change permissions or overwrite evidence.

### 10.3 Task C — design a verification record

Create a concise README-style run instruction in your private notes. State the required environment, one shell-specific command pair, the expected output and status, how to distinguish actual observations from predictions, and what remains unverified. Have yourself or another authorized reviewer explain how to reproduce the check from these instructions. Do not publish private evidence or include real credentials.

For optional extra understanding, use the supplied `input_demo.py` from §4.6 in a dedicated authorized interactive shell. Predict what happens before you type `practice`, then run it, supply the synthetic input and record the result. Keep the input demonstration separate from the mandatory three-fixture assessment.

### 10.4 Independent evidence standard

| Evidence item | Minimum requirement |
|---|---|
| Context | Authorized project root, shell, platform, interpreter version and sanitized executable identity |
| Source | Verified saved content and intended filename for each fixture |
| Prediction | Original expected stdout, stderr and status recorded before execution |
| Execution | Each direct foreground command associated with an actual observation and immediate status |
| Stream distinction | Explain output destinations; mark whether separately captured or inferred from reviewed code |
| Contract evaluation | Correctly distinguish process report, greeting requirement and negative-test result |
| Troubleshooting | At least one accurate diagnostic explanation and a bounded corrective action |
| Limitations | Explicit PENDING items; no claim of execution on an unavailable platform |
| Safety | No unknown program execution, unauthorized system changes, unrelated data or real secrets |

If you cannot execute a required step, complete the applicable paper reasoning and label the live capability PENDING. Do not mark the practical step as passed based on the answer key.

## 11. Knowledge assessment — attempt before consulting the answers

### 11.1 Questions

1. What is the difference between a source file, a Python interpreter and a running Python process?
2. Why does opening `hello.py` in a text editor not execute it?
3. In `./.venv/bin/python hello.py`, which part names the executable and which part names the script? From where are the relative paths resolved?
4. Why is the PowerShell invocation syntax different from the Bash invocation syntax?
5. What are stdin, stdout and stderr? Explain their directions relative to the program.
6. Is process exit status another standard text stream? Explain the distinction.
7. Does seeing `Synthetic failure` in a combined terminal prove which stream contained it?
8. Why is `hello.py` not the same thing as a program's standard input?
9. What does the built-in `print()` function do by default, including the usual line ending?
10. What does `file=sys.stderr` change in the supplied failure fixture?
11. What does `raise SystemExit(3)` request? Is 3 a universal error code for all programs?
12. What are the expected stdout, stderr and exit status of `hello.py`?
13. What are the expected stdout, stderr and exit status of `failure.py`? Why can that negative test pass?
14. What are the expected stdout, stderr and exit status of `wrong.py`? Why does it fail the greeting contract?
15. Does exit status 0 prove the program has behaved correctly? Give the example from this lesson.
16. How do you display the previous command's status in Bash/zsh, and why must it be captured immediately?
17. Which PowerShell variable stores the last native exit code? How does it differ from PowerShell's `$?`?
18. Which mechanism displays error level in an ordinary interactive Command Prompt, and what is one relevant limitation?
19. Why could a nonzero result indicate a shell launch problem instead of a Python program failure?
20. Why should you inspect the actual Python executable and virtual environment rather than rely on a matching version number?
21. What is the danger of redirecting output with `>` to an existing filename? Why use separate new stdout and stderr files here?
22. What can happen if an unrelated command or pipeline runs before you record the program status?
23. How should a learner record expected results, observed results, inferred stream destinations and unavailable execution evidence?
24. A verified supplied program prints a different message than required. What should you inspect first, and why would reinstalling Python or changing system settings be inappropriate as the first response?

### 11.2 Answer key

1. The source file stores instructions; the interpreter is runnable software that understands them; a process is a live execution instance managed by the OS.
2. An editor displays or saves text. Execution requires a runtime invocation or other explicit execution action; a plain file-open operation does not start Python code.
3. `./.venv/bin/python` names the interpreter, and `hello.py` names the script argument. Both relative locations depend on the shell's current directory in this invocation.
4. Shells have their own syntax, and operating systems use different path layouts. PowerShell's leading `&` calls the specified executable; the Windows venv normally uses `Scripts/python.exe`, whereas Unix-like venvs normally use `bin/python`.
5. Stdin carries data into the process; stdout carries normal output away from it; stderr carries diagnostic output away from it. Their conventional POSIX descriptors are 0, 1 and 2.
6. No. Exit status is a termination outcome communicated through process-management mechanisms. A shell can print that number as text, but the printed representation is not a fourth standard I/O stream.
7. No. Both streams can share the same display. The supplied source specifies stderr; separate capture can independently establish the actual destination in a tested run.
8. It is an argument naming the source file for the interpreter to open. Program input is data read through stdin, such as an interactive line or redirected input; the required fixture does not read it.
9. It writes a textual representation to stdout by default and normally adds a newline.
10. It directs this print operation to the standard error stream rather than the default stdout. It does not by itself set a nonzero exit status.
11. It requests termination with status 3 in this controlled top-level script. The number is an exercise convention, not a universal meaning; interception or shutdown problems can affect termination.
12. Stdout contains one `Hello, Module 18!` line, stderr is empty and the expected status is 0 under the normal verified conditions.
13. Stdout is empty, stderr contains `Synthetic failure`, and status is 3. The negative test passes when those planned outcomes match, even though the process reports failure.
14. Stdout contains `Goodbye`, stderr is empty and status is 0. The expected Hello World message is missing, so the greeting requirement fails; the intentional negative demonstration succeeds if the predicted mismatch is observed.
15. No. Status 0 conventionally reports normal success, not semantic correctness. `wrong.py` demonstrates a mismatch despite status 0.
16. Use `echo $?` immediately after the direct foreground run, or save `$?` in a variable first. A subsequent command can replace that outcome.
17. `$LASTEXITCODE` records the most recent native exit code or applicable script outcome. `$?` is a Boolean success indicator, not the number. A failed launch can leave a stale numeric code, so verify that the intended process ran.
18. `echo %ERRORLEVEL%` on a separate interactive line with normal command extensions. An explicit environment variable with that name can shadow the dynamic value, and block expansion timing can differ.
19. The shell may not locate or be able to execute the interpreter at all, or redirection may fail before launch. Inspect the actual diagnostic and whether Python started before attributing a number to Python.
20. Different interpreters can report the same version while using different package state or locations. Check explicit path, reported executable and environment prefixes; version alone is insufficient.
21. `>` can overwrite an existing file before the program even starts. New known private paths protect prior evidence and separate destinations help identify stdout versus stderr.
22. It can replace or obscure the intended status. Pipeline status may represent another command, depending on shell rules; capture directly before other commands.
23. Label predictions EXPECTED, supplied text SUPPLIED, invented transcripts ILLUSTRATIVE, actual measurements OBSERVED and unavailable checks PENDING. Record inferred stream attribution as such, not as an independent capture. Preserve actual differences rather than substituting the answer key.
24. Verify the exact saved file, cwd, intended executable, captured status, and expected output requirement. The source may simply instruct a different result; an installation change is not supported by that evidence and may create unrelated problems.

**Suggested formative target:** At least 20 of 24 correct answers, with correct explanations for questions 6, 7, 11, 13–17, 19, 21 and 23. This is a lesson-level practice threshold, not a modification of the module's final project rubric. Revisit the relevant section and answer a similar scenario independently if a critical concept is misunderstood.

## 12. Mastery verification and curriculum transition

### 12.1 Teach back the execution architecture

Without consulting the diagram, draw the relationship between the editor, saved file, shell, explicit venv executable, OS process, stdin, stdout, stderr and termination status. Show which channels may share the terminal display and which information is delivered through process completion. Explain why a shell's status-display command is itself distinct from the program that has just ended.

Use all three supplied fixtures in your explanation. In particular, explain why the intentional nonzero failure can be a successful negative test and why an incorrect value with status 0 can violate the greeting requirement.

### 12.2 Practical mastery gates

| Capability | Required demonstration or evidence | Status |
|---|---|---|
| Authorized setup | Intended private directory, reviewed supplied files, approved tools | |
| Interpreter identity | Version, explicit invocation path, reported executable and normal venv prefix difference | |
| Positive run | Actual `hello.py` output and immediate status matching intended contract | |
| Deliberate failure | Actual diagnostic and immediately captured status 3; correctly classified | |
| Semantic mismatch | Actual `Goodbye` and immediate status 0; explain failed greeting contract | |
| Standard streams | Distinguish stdin/stdout/stderr; explain actual capture or clearly label source-based inference | |
| Status mechanics | Use the correct shell's status mechanism and explain timing / stale value risk | |
| Safe diagnosis | Identify the failing layer in a supplied mismatch, choose bounded observation before remediation | |
| Evidence integrity | Preserve predictions, actual observations, capture method, limitations and retest history | |
| Independent repetition | Repeat core workflow in a new authorized workspace or approved independently verified context; document limitations | |
| Safety | No unauthorized changes, unknown scripts, sensitive data or evidence overwrites | |

Use PASS when the required knowledge and actual applicable evidence satisfy the gate; REMEDIATE when a known gap can be addressed safely; PENDING when an operation cannot be performed or evidence is insufficient; STOP when an unsafe condition requires appropriate resolution. A conceptual pass does not replace actual execution evidence. If separate stream capture was unavailable, accurately record that limitation instead of declaring independent stream validation. Correctly inferred stream roles plus combined output and status can support the core conceptual exercise; separately measured stream contents are stronger evidence and must be distinguished.

### 12.3 Readiness and limitations

You should now be able to run known Python source through an identified project environment, interpret actual output and process status, and explain the difference between successful execution and satisfaction of intended behavior. These are foundational capabilities. They do not establish independent programming proficiency, correctness of arbitrary code, security isolation, universal cross-platform compatibility or readiness for production deployment.

The next workspace health check combines this execution evidence with the earlier editor, interpreter, dependencies, Git, credential safety, documentation and environment reconstruction checks. A successful three-fixture run does not on its own certify the Stage 1 handoff. Lesson 16 safe change recovery and the remaining labs, project, mastery assessment and integrated capstone must still be completed as applicable.

### 12.4 Next scheduled file

`15-workspace-health-check-and-stage-1-handoff.md`

Preserve your sanitized evidence privately. Proceed to the next file only upon explicit instruction.
