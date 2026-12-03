# 10 — Arguments, environment and standard streams

**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Level:** Foundational | **Version:** v1.0

## 1. Lesson identity, prerequisites and learning objectives

In lesson 07 you launched a Python interpreter and ran a saved script. In lesson 08 you learned how a process acquires an execution context. In lesson 09 you traced how functions receive arguments and return values. Here we zoom out from individual function calls to the boundary between an entire running application and its launching environment.

**Central question:** How does a running program receive instructions about what to do, obtain its input data, deliver its results and communicate whether it succeeded?

### 1.1 Prerequisite check

Recall lessons 07–09 and the terminal, quoting, files, redirection and pipeline concepts in lessons 09–12 of `11-Terminal-Shell-and-Linux-Fundamentals/`. Before continuing, explain:

- What is the difference between a shell and a Python interpreter?
- What is the difference between a source file and a process executing that source?
- What is a current working directory, and how do relative and absolute paths differ?
- What is an argument to a function, and why does an invocation have its own execution context?
- Why might a process wait for input rather than continually execute on the CPU?

If any answer is unclear, revisit the relevant earlier lesson. You need to read a few short Python expressions and run trusted local commands, not write a complete program independently.

### 1.2 Learning objectives

By the end of this lesson you should be able to:

1. Distinguish launch arguments, process environment, current working directory, stdin, stdout, stderr and exit status.
2. Predict the exact argument list received by the shared Python fixture in ordinary invocations.
3. Explain why quotes and redirection operators are generally interpreted by the shell rather than received unchanged by the application.
4. Explain environment inheritance and how to provide a synthetic configuration value to a single child process safely.
5. Describe how input and output can be attached to terminals, files and pipes.
6. Explain buffering, end-of-file and the distinction between flushing and durable storage.
7. Run successful and failing cases, capture each output channel separately, record the status immediately and verify the result against an intended contract.
8. Apply these principles to command-line services, batch processing, CI jobs and AI workloads.

**Scope:** learn the application-facing mental model and safe local observation. Advanced shell scripting, process supervision, asynchronous I/O, pipe capacity tuning, credential management systems and production argument-parsing libraries belong to later modules. Do not install a new runtime, change global settings or explore other users' processes for this lesson.

## 2. Fundamental mental model — a program has an external contract

Imagine a small calculation service. You ask it to add two numbers, it produces a result, and it tells the caller whether it completed normally. You could ask for 7 and 5 today and 13 and -4 tomorrow without changing the program's source file.

The source describes reusable behavior. The execution context supplies details for a particular run. An application may also receive input while it runs. These details do not all travel through the same channel.

```text
                    Launcher / parent
            arguments   environment   cwd
                      \      |      /
                       v     v     v
Input producer ---> [ running process ] ---> output consumer
         stdin             |                     stdout
                           +---------------> diagnostic consumer
                           |                     stderr
                           +---------------> waiting parent
                                                 exit status
```

This is a logical diagram, not a physical wiring diagram. The launcher can arrange which files, terminals or pipes the streams refer to. The operating system manages the process and resources; the runtime exposes convenient programming interfaces to them. The application implements the intended computation.

| Component | Question answered | Example |
|---|---|---|
| Arguments | What operation or options were requested at launch? | `normal 7 5` |
| Environment | What named configuration is available to the process? | `RUNTIME_DEMO_MODE=training` |
| Working directory (cwd) | From which directory are ordinary relative filesystem paths resolved? | A private lesson workspace |
| Standard input | What input data can the program read? | A line containing `7 5` |
| Standard output | What normal result should the consumer receive? | `total=12` |
| Standard error | What diagnostics should a separate consumer receive? | `trace: mode=normal` |
| Exit status | What completion outcome did the process report? | `0` |

A program does not have to use all these interfaces. A graphical application may rarely use a terminal; a server may obtain requests over a network. These interfaces are especially useful for local command-line programs and automation. A program can also open additional files and streams; the three standard streams are not the only possible I/O.

**Important:** the word *argument* has two contexts. A function argument is passed inside program execution, whereas a command-line argument is supplied at program invocation. The application may subsequently turn command-line arguments into function arguments, but those are distinct boundaries.

## 3. Command-line arguments — from shell text to application strings

### 3.1 Command text is not the same thing as the argument list

Consider this command entered at the shell, not inside the Python REPL:

```bash
python3 runtime_demo.py normal 7 5
```

The shell resolves `python3` to a launcher or executable. It interprets the command text, identifies arguments and arranges an invocation. CPython recognizes the script name and exposes the application-facing arguments through `sys.argv`.

For this exact ordinary script invocation, the expected list is:

```text
Index    Value               Meaning in our fixture
0        'runtime_demo.py'   script name as supplied
1        'normal'            requested mode
2        '7'                 first number, as text
3        '5'                 second number, as text
```

`python3` is the command that launches the interpreter, not `sys.argv[0]` in this case. Interpreter options such as `-u` before a script are handled by the interpreter rather than appearing in the application's ordinary script argument list. Other invocation forms (`-c`, `-m`, an interactive session) have different rules for the first element. Do not assume that element zero is always a full path or always the name of the native executable.

### 3.2 How argument values become numbers

The shell does not need to know that the final two strings are integers. The program decides their meaning. In our fixture:

```text
sys.argv[2:]       -> ['7', '5']    take arguments from index 2 onward
len(values)       -> 2             verify count
map(int, values)  -> integer conversion of each string
 a, b              -> 7, 5         two integer values
 a + b             -> 12           calculation
```

The bracket notation `[2:]` means the portion of a sequence starting at position 2 and continuing to its end. The function `int` interprets a valid integer string as an integer value. Without conversion, adding the strings `'7'` and `'5'` would concatenate them to produce `'75'`, not the numeric value 12.

If one argument is missing, the length check fails. If the count is correct but one value is `abc`, conversion fails. The fixture reports the same validation message for both conditions and exits with status 2. An engineer should distinguish count validation from value validation even when the public diagnostic is the same.

### 3.3 Quoting preserves an argument boundary

In an ordinary POSIX shell command, unquoted spaces separate words. Quotes allow a value containing spaces to be passed as one argument. Quotes are shell syntax in these examples; they are not part of the delivered argument value.

```text
Command suffix                 Expected application arguments after script name
normal 7 5                     ['normal', '7', '5']
normal "7" "5"                 ['normal', '7', '5']
normal "7 5"                   ['normal', '7 5']
normal 13 -4                   ['normal', '13', '-4']
```

The third invocation has only one numeric candidate. It fails the fixture's count check; the normal branch does not split a single argument on its internal space. The fourth succeeds because the fixture converts `-4` to a negative integer. Not every CLI accepts negative values in the same way; other parsers may interpret some hyphen-prefixed strings as options.

Simple quoted arguments above are suitable for ordinary PowerShell native invocation too. Do not extend this equivalence to every case involving embedded quotes, backslashes, empty arguments, expansion or special characters. Windows process creation accepts a command-line string that is parsed by the receiving runtime or application; Unix-style `execve` instead accepts an argument vector. Different shells and Windows applications can have different parsing rules.

### 3.4 Arguments are an interface, not a security boundary

Applications should validate arguments even if the caller appears trusted. A malformed argument can be accidental or malicious. Never put real secrets into examples: command lines may be visible through process inspection, job logs or shell history. Do not construct shell command text by concatenating untrusted inputs. Later engineering work will teach robust parsing, structured invocation and authorization.

**Checkpoint:** Predict the list for `python3 runtime_demo.py normal 13 -4`. Identify the string that becomes a negative integer. Explain why `normal "13 -4"` is not equivalent.

## 4. Process environment and current working directory

### 4.1 Environment: named configuration available to a process

The process environment is a collection of named values, normally represented as strings. For this lesson the only key we use is `RUNTIME_DEMO_MODE`, a deliberately synthetic setting. It is separate from the program's source code and separate from its command-line arguments.

```text
Parent environment (conceptual, only synthetic key shown)
    RUNTIME_DEMO_MODE = training
                   |
                   | child launched with inherited or explicitly supplied environment
                   v
Child environment
    RUNTIME_DEMO_MODE = training
                   |
                   v
os.environ.get("RUNTIME_DEMO_MODE", "unset")
                   |
                   v
                training
```

`os.environ` is Python's mapping interface to the process environment. A mapping associates a key with a value. Calling `.get(key, default)` returns the stored value when the key is present and the supplied default when absent. An empty string is a present value, not an absent key. In the fixture, `unset` is just a fallback string chosen by the author, not a special OS value.

A newly launched process commonly inherits an environment from its parent, unless the launcher supplies another one. An ordinary change within the child does not rewrite the parent's existing environment. An already-running sibling process does not automatically acquire new settings from another child. A launcher can prepare a distinct environment for each child before it starts.

On POSIX systems environment names are case-sensitive; Python normalizes environment keys to uppercase on Windows. Use the exact uppercase synthetic key on both platforms. Do not assume environment values are typed booleans or integers: if a program expects such values, it should parse and validate them.

### 4.2 Shell variables versus exported environment

A shell may maintain local variables that are not automatically inherited by launched programs. Exporting a shell variable makes it available to subsequently launched children under the usual shell rules. In Bash and conventional POSIX shells, a variable assignment before a simple external command can supply that value to that command without permanently changing the shell's prior setting.

```bash
RUNTIME_DEMO_MODE=training python3 runtime_demo.py env
```

Expected stdout: `training`. The assignment is interpreted by the shell, not passed as a script argument. The application receives `env` as its mode argument and the synthetic value through the environment.

That command is not PowerShell syntax. For a portable, temporary child configuration, use the `demo_env.py` launcher in section 9. It copies the current environment, modifies only the synthetic key in the copy, and supplies the copy to a trusted child process. Copying preserves ordinary runtime prerequisites; passing only one key in a replacement environment could accidentally remove required settings. Do not print the copy. The child might inherit sensitive values from your parent environment, so run only the supplied trusted code.

### 4.3 Why use configuration instead of changing source?

A batch worker could run with one synthetic mode for testing and another for demonstration. A service may select a logging level or a deployment mode from its environment. Keeping configuration separate from computation supports consistent builds, but does not guarantee reproducibility: runtime versions, dependencies, working directory and input files also matter.

| Approach | Useful for | Trade-off |
|---|---|---|
| Argument | Run-specific mode, named input path or option | Visible in command histories and possibly process metadata; do not pass secrets |
| Environment | Named process configuration inherited or injected by launcher | Hidden dependency if undocumented; not inherently confidential |
| Input stream | Payload or sequence of records | Requires a defined input format and handling of end-of-file |
| Source constant | Behavior that is intentionally fixed in the code | Requires code modification when the value changes |

Environment variables are not a virtual environment: the former are configuration values, whereas a Python virtual environment primarily controls interpreter/package context. Neither is a security sandbox by itself. Production secret handling is deferred; never dump `os.environ`, `env`, `printenv` or PowerShell's entire environment in these exercises.

### 4.4 Current working directory (cwd)

A working directory is part of process context. For ordinary relative filesystem paths it provides a starting point for resolution. It is not necessarily the directory containing the source file or the interpreter executable.

```text
Illustrative workspace/
    runtime_demo.py
    input.txt
    subfolder/
```

If the cwd is `workspace/`, the relative path `input.txt` normally refers to the file immediately inside `workspace/`. If the cwd is `workspace/subfolder/`, the same relative path refers to `subfolder/input.txt`, which may not exist. This is independent of where the script is located. The fixture's `file` mode attempts to open a relative path and therefore depends on cwd; we will not deliberately run it in this lesson. Later error-handling lessons will use it under controlled conditions.

The shell normally supplies the cwd when launching an external program. A process can change its own cwd, and a launcher can explicitly choose a child's cwd. A child changing its cwd does not normally change the parent's. In Python, `os.getcwd()` returns the cwd as a string. Use it only within your authorized workspace and redact personal paths in shared evidence. The lesson does not require changing cwd inside Python.

**Checkpoint:** Why can the same script run successfully in one working directory and fail in another? Why does setting a synthetic value in one child not update every running process?

## 5. Standard streams — three independent I/O interfaces

### 5.1 What is a stream?

A stream is an interface through which a program reads or writes data. Think of data traveling in sequence, rather than a variable holding the complete contents at once. Some streams permit repositioning, while pipes typically provide sequential access. A stream is not necessarily a physical file or a network connection.

Programs may interact with standard input, standard output and standard error through language-level stream objects. In Python, these are typically text stream objects in `sys`. They convert between strings and underlying bytes where appropriate. Text encoding and newline conventions can differ across platforms.

| Interface | Direction relative to process | Typical Python operation | Usual POSIX descriptor |
|---|---|---|---:|
| stdin | Into process | `sys.stdin.readline()` | 0 |
| stdout | Out of process | `print("total=12")` | 1 |
| stderr | Out of process | `print("trace: mode=normal", file=sys.stderr)` | 2 |

The descriptor numbers are the conventional Unix/POSIX standard descriptors, not universal native Windows handle numbers. Windows uses its own standard handle and runtime mechanisms; a runtime can present familiar stream abstractions. Standard streams are normally available for ordinary terminal programs, but may be closed, replaced or unavailable in some execution environments. We assume the verified terminal launch used in this module.

### 5.2 Standard input — data supplied during execution

The fixture's `stdin` mode uses:

```python
values = sys.stdin.readline().split()
```

Read it in two steps:

1. `readline()` reads a line from the standard input stream (or returns at end-of-file).
2. `split()` separates the resulting text into whitespace-delimited strings.

When the user types `7 5` and presses Enter, the line typically includes a newline character. Splitting yields `['7', '5']`. The subsequent conversion and arithmetic are the same as the argument-based normal branch. Unlike the argument branch, the program can receive the line after startup. There is **no printed prompt** in this fixture, so a quiet terminal waiting for input is expected.

A blank line typically contains a newline, while end-of-file with no remaining characters returns an empty string from a normal text stream's `readline()`. Both lead to an empty list after `split()` here, but they are not the same input condition. A program reading from a pipe might wait for data or for the writer to close its end. It does not need to busy-loop while it waits. This connects to blocked/waiting thread states in lesson 08.

### 5.3 Standard output — the normal result channel

A CLI should establish an output contract: the format and meaning of the results expected by its consumer. For the fixture, `total=12` is a result line, written to stdout by `print`. A downstream program could parse this simple format without having to understand diagnostics.

The terminal is merely one destination. If stdout is redirected to a file, the same `print` call writes through the configured stream to that file. The script does not need to know the filename chosen by the shell.

### 5.4 Standard error — a diagnostic channel, not a failure flag

The fixture writes `trace: mode=normal` to stderr even when the computation succeeds. That is deliberate: stderr can carry progress messages, warnings or diagnostics without changing whether a program succeeds.

Conversely, a program can report failure with a nonzero status without writing any diagnostic text. The channel and the completion outcome are independent. Many tools reserve stdout for results and stderr for logs; this is an engineering convention, not an OS requirement to put only errors there.

### 5.5 Stream plumbing beneath the language interface

```text
Python program:   print(result)          sys.stdin.readline()
                         |                         ^
Runtime:          text encoding / buffer   decoding / buffer
                         |                         ^
OS interfaces:    stream-backed handle    stream-backed handle
                         |                         ^
Destination:       terminal/file/pipe       terminal/file/pipe
```

This is a simplified conceptual path. The runtime may perform buffering and library operations before requesting OS I/O. The OS manages the underlying resources and interactions with devices or other processes. Do not infer that every Python `print` causes exactly one kernel write or that every `readline` causes exactly one kernel read. Direct system-call tracing is not part of this activity.

## 6. Shell redirection, pipes and buffering

### 6.1 Redirection changes the connection, not the result contract

The shell typically arranges the stream destinations before the launched application executes. In a POSIX shell:

```bash
python3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
```

- `>` sends stdout to `out.txt`.
- `2>` sends stderr to `err.txt`.
- The script still receives only `runtime_demo.py`, `normal`, `7` and `5` in `sys.argv` for the ordinary invocation.
- A successful run does not print either result line directly to the terminal because both channels have been redirected.

```text
                        +-- stdout --> out.txt : total=12
runtime_demo.py --------+
                        +-- stderr --> err.txt : trace: mode=normal
                        +-- status --> parent : 0
```

In this lesson use only disposable filenames inside a new dedicated workspace. Output redirection with `>` or `2>` can create or truncate files; it is not safe to test against a valuable existing file. A shell redirection failure may prevent the program from running at all. Always check the correct workspace and file names before a command.

| Operator (ordinary POSIX shell) | Meaning |
|---|---|
| `>` or `1>` | Redirect stdout to a file, generally replacing existing content |
| `2>` | Redirect stderr to a file, generally replacing existing content |
| `>>` | Append stdout to a file |
| `<` | Read stdin from a file |
| `\|` | Connect one command's stdout to the next command's stdin |
| `> combined.txt 2>&1` | Route both output streams to a single destination |

The merge example is for recognition, not required practice. In Bash the order of redirections matters. Merging diagnostics and result data makes it harder to recover each channel independently. Do not compare the order of merged messages as proof of source-level execution order, because different streams can flush at different times.

### 6.2 Pipes — connecting producers and consumers

A pipe creates a producer/consumer relationship between commands. For example, the POSIX shell exercise below sends one synthetic line into the fixture:

```bash
printf '%s\n' '7 5' | python3 runtime_demo.py stdin
```

The first command produces text on its stdout. The shell connects that stream to the Python process's stdin. The second program reads the line, calculates the result and writes its own stdout and stderr. The pipe does not automatically connect the producer's stderr to the consumer. Pipes have finite buffering capacity; a writer may wait when the pipe is full and a reader may wait when it is empty. We only use a tiny, finite input.

PowerShell's pipeline can carry objects between PowerShell commands; native command connections have their own conversions and version-dependent behavior. The simple native stdout/stderr file redirection examples in section 9 work as text-oriented exercises, but do not assume that POSIX and PowerShell pipeline or file encoding behavior is identical. POSIX `<` is not a general PowerShell stdin redirection operator. Use the manual keyboard-input exercise on Windows; no PowerShell pipeline is required here.

### 6.3 Buffering — output can be produced before it becomes visible

Buffering means temporarily accumulating data before transferring it to the next layer. It can reduce overhead and improve throughput, at the cost of delayed visibility. For ordinary CPython text streams, interactive stdout is usually line-buffered, non-interactive stdout usually block-buffered, and stderr line-buffered. These are defaults, not guarantees for custom streams or every runtime.

Consider this hypothetical example, not a benchmark: a program produces 100 messages of 20 bytes each. The total payload is 2,000 bytes (excluding any extra separators or encoding effects). If a simplified layer transmits batches of 10 messages, it makes 10 transfers of 200 bytes instead of 100 transfers of 20 bytes. This illustrates batching, not the actual buffer size or system-call count of Python. Both transfer strategies carry the same payload; the batching strategy may delay the first visible message.

The fixture's `hold` branch uses `flush=True` when printing its PID so that the observation in lesson 08 can begin promptly. Flushing requests that the stream push buffered data onward; it does not guarantee that data has reached physical storage, another process has consumed it, or the operating system has performed a particular write call. CPython's `-u` option can change standard output/error buffering when needed, but we do not need to modify the environment or perform timing tests.

**Checkpoint:** If stdout is redirected, why might stderr still be visible? Why can terminal output appear in a different order than two `print` calls written to separate streams?

## 7. Exit status — a separate completion signal

### 7.1 How the parent learns the outcome

When a simple foreground program finishes, its waiting parent can obtain information about its termination. Shells expose a status derived from that outcome. The ordinary convention is zero for success and nonzero for failure or another exceptional outcome. Exact nonzero meanings depend on the application and platform. For abnormal termination, the shell may encode a signal-related status rather than reporting a normal application exit code. Do not interpret every nonzero value as the same kind of error.

Python's `sys.exit(2)` raises `SystemExit` with the specified status. In our simple main script, if not caught and cleanup succeeds, the interpreter terminates with status 2. Ordinary completion of the fixture yields zero. A nonzero status can also result from an unhandled exception or launch/cleanup error. This is different from `return` in a function: returning from a nested function normally continues the caller instead of terminating the whole program.

### 7.2 Capture status immediately

In Bash or a comparable POSIX shell, run the command, then immediately inspect `$?`:

```bash
python3 runtime_demo.py normal 7 5
echo $?
```

Expected printed status: `0`. The `echo` command is executed by the shell; its output is not from the original Python program. For later inspection you can first save the status with `result_status=$?` (immediately after the program), then print it with `printf '%s\n' "$result_status"`. The next command can replace the shell's latest status.

In Windows PowerShell, after invoking the verified native Python launcher, inspect `$LASTEXITCODE`:

```powershell
py -3 runtime_demo.py normal 7 5
$LASTEXITCODE
```

Use the actual verified launcher (which may be `python`). `$LASTEXITCODE` is the relevant numeric value for the last native invocation, unlike PowerShell's `$?`, which is a Boolean success indicator. If the shell could not launch the requested executable, do not treat an old `$LASTEXITCODE` as proof that a new Python process ran. PowerShell versions, profiles and error-handling options can affect execution and redirection. Record actual behavior rather than forcing it to match the example.

### 7.3 Four separate correctness questions

| Run | Result on stdout | Diagnostic on stderr | Status | Intended behavior |
|---|---|---|---:|---|
| `normal 7 5` | `total=12` | `trace: mode=normal` | 0 | Correct addition |
| `normal 7` | Empty | `expected two integers` | 2 | Correct rejection |
| `normal abc 5` | Empty | `expected two integers` | 2 | Correct rejection |
| `wrong 7 5` | `total=2` | `trace: mode=wrong` | 0 | Wrong result if addition was required |

A successful validation-error test is one that correctly rejects the invalid input, even though the tested application returns nonzero. The testing process can mark the case as passed while the application correctly reports a validation failure.

The `wrong` branch is intentionally incorrect relative to an addition contract. Seven minus five equals two, so its subtraction is internally consistent, but it does not meet the intended result of adding seven and five. Checking only the status would miss this logic error. Later lessons develop error classification and testing further.

A shell pipeline's overall status can also hide individual failures. For ordinary Bash defaults it is the status of the last command, unless options such as `pipefail` change that rule. In this lesson record single-command statuses first; do not change shell settings. Production automation must define which process outcome it checks and how it validates data.

## 8. Worked execution trace and engineering applications

### 8.1 Trace `normal 7 5` end to end

| Stage | What happens | Evidence category |
|---|---|---|
| Invocation | Shell resolves launcher and prepares arguments and stream connections | Conceptual unless observed with a suitable tool |
| Runtime | Interpreter reads script and supplies `sys.argv` | Model; inspect argument list with a separate probe |
| Selection | Mode equals `normal` | Inferred from source and diagnostic |
| Validation | Two strings are present and convertible to integers | Inferred from source and successful behavior |
| Computation | 7 + 5 = 12 | Expected; compare with result |
| Output | Result and trace are emitted on separate channels | Direct observation after capture |
| Termination | Program completes normally | Direct observation of shell status |

Expected outputs below are predictions, not your observations:

```text
stdout: total=12
stderr: trace: mode=normal
status: 0
```

For `stdin`, the input source changes from `sys.argv[2:]` to a line read through `sys.stdin`; the argument list now contains only the script name and `stdin` mode. The computation remains the same. For `env`, the program reads a single named environment value and prints it without performing addition.

### 8.2 Industry relevance and trade-offs

- **Command-line service:** a document-processing CLI takes an input path and an output option; normal results can be passed to another application while progress diagnostics remain separate.
- **Data pipeline:** a batch task receives a run date as an argument, a configuration value through its environment and data from a file. Relative paths may fail under a scheduler that chooses a different cwd. A meaningful status allows the scheduler to recognize failure, while checking the output schema and record counts protects against silent incorrect results.
- **CI/CD:** a test runner returns a status so the automation can decide whether a stage passed. Diagnostics explain the cause. A runner with a defective test assertion might still return zero, so test quality matters in addition to the process result.
- **AI engineering:** a model evaluation CLI might accept a synthetic dataset identifier, obtain an approved configuration through its environment, produce machine-readable metrics on stdout and send progress logs to stderr. Completion status alone cannot establish model quality, latency requirements or safety. Those require independent validation against the intended evaluation contract.

Keeping channels separate improves composability and diagnostics. However, some applications use structured logging systems, files or network protocols instead of standard streams. A production system must document its own contract, avoid leaking secrets, validate input and choose deliberate retry behavior. None of these examples requires a model, paid API or cloud account for the foundational activity.

## 9. Guided practical activity — trace arguments, configuration, streams and status

**Purpose:** Observe how a trusted application receives data and configuration and reports its results. This is a lesson-level exercise, not the later formal lab or project.

### 9.1 Prepare a safe environment

Use the existing authorized non-administrator account and private workspace from module 00. Create a fresh lesson-10 subfolder using the file manager or your known safe workflow. Work inside it using an approved terminal. If the original fixture already exists elsewhere, reuse an exact trusted copy, not a modified version. Do not overwrite another lesson's files. All filenames in the exercise refer to disposable lesson-10 artifacts only. Check that each output filename is unused before first creation; if an exercise file exists from your own earlier run, either preserve it and use a new filename or intentionally overwrite only that disposable file after recording its contents. Never delete unrelated files or change system-wide environment settings.

Use `python3 --version` on Linux/macOS or `py -3 --version` in Windows PowerShell if that launcher is installed. Substitute your verified `python` or other launcher as appropriate. Record implementation/version and OS family. If no approved interpreter exists, do the paper predictions and mark actual execution pending. Do not install Python for this activity. Run each command in the shell, not at `>>>`. Do not copy prompt symbols. Record only synthetic data, not full paths or environment dumps.

### 9.2 Save the exact shared program

Save the following text as `runtime_demo.py` in the new subfolder. It is the shared roadmap fixture; do not change it. You are learning to observe an existing program, not being assessed on writing Python. The `zero`, `missing`, `file` and `hold` modes are retained for continuity but not required here. Only run the specific modes given in the procedures.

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

Read the program once. Identify the branch selected by `mode`, the arguments or stdin selected by `values`, the validation checks, the two `print` destinations and the explicit `sys.exit(2)`. In `env` mode the program reads only the synthetic key. `time.sleep(15)` belongs to the earlier bounded process observation. Do not use this fixture as a production-ready CLI.

### 9.3 Prepare a small argument and cwd probe

Save the following as `lesson10_args.py` in the same workspace. This separate helper leaves the shared fixture unchanged. It prints only synthetic arguments and a check of the current directory's last component, not the entire path. You do not need to understand imports or path objects beyond their purpose here.

```python
import os
import sys
from pathlib import Path

print(sys.argv)
print("cwd leaf:", Path(os.getcwd()).name)
```

On POSIX:

```bash
python3 lesson10_args.py normal 7 5
python3 lesson10_args.py normal "7 5"
```

On PowerShell:

```powershell
py -3 lesson10_args.py normal 7 5
py -3 lesson10_args.py normal "7 5"
```

Predicted first output line in the first run: `['lesson10_args.py', 'normal', '7', '5']`. In the second: `['lesson10_args.py', 'normal', '7 5']`. The cwd leaf depends on your folder name; redact it if personal. This helper demonstrates argument boundaries directly. It is not proof of the exact internal argument list in a separate fixture run, which you predict from the same invocation conventions. Do not pass real file paths, tokens or credentials to this probe.

### 9.4 Run the successful argument case

Before executing, write down the expected argv, stdout, stderr and status. Run one command at a time.

POSIX:

```bash
python3 runtime_demo.py normal 7 5
echo $?
```

PowerShell:

```powershell
py -3 runtime_demo.py normal 7 5
$LASTEXITCODE
```

Expected stdout `total=12`, stderr `trace: mode=normal`, status `0`. Both lines may appear in the terminal; do not use their screen position to infer which stream produced each. Record status immediately. This is a successful application invocation and a correct calculation.

### 9.5 Separate the two output channels

POSIX:

```bash
python3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
echo $?
cat out.txt
cat err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
$LASTEXITCODE
Get-Content out.txt
Get-Content err.txt
```

Expected file text: `out.txt` contains `total=12`; `err.txt` contains `trace: mode=normal`. Expected status is 0. Record the actual status before inspecting files. PowerShell versions may encode redirected native streams differently; compare readable text, not byte-identical output. If the shell reports a redirection or invocation failure, inspect the message and correct only your own workspace/launcher choices. Do not change permissions or system settings.

### 9.6 Compare command-line arguments with standard input

POSIX:

```bash
python3 runtime_demo.py stdin
```

PowerShell:

```powershell
py -3 runtime_demo.py stdin
```

After the program starts, type the following single line at the terminal and press Enter:

```text
7 5
```

The fixture does not print a prompt before reading. Do not type this line as a separate shell command after the script has already exited. The expected result is `total=12` on stdout and `trace: mode=stdin` on stderr. Capture the status as in section 9.4. This example proves that data can be supplied after program startup. If a terminal cannot accept interactive input, use the controlled portable capture example below or mark interactive evidence pending.

Optional POSIX-only input redirection: create `input.txt` with exactly the line `7 5` and a newline using your editor. Then run:

```bash
python3 runtime_demo.py stdin < input.txt > stdin-out.txt 2> stdin-err.txt
echo $?
cat stdin-out.txt
cat stdin-err.txt
```

You may also run `printf '%s\n' '7 5' | python3 runtime_demo.py stdin`. For the pipeline, check `$?` immediately and remember it reports the pipeline status, not necessarily every component's status. No Windows equivalent using `<` is needed.

### 9.7 Observe one synthetic environment value

First predict what `env` mode does if the key is absent. The fallback is `unset`. Because the actual parent environment might already define this synthetic key, do not blindly assume it is absent. Avoid printing its prior value: use the controlled child launcher below. Save this exact roadmap helper as `demo_env.py` in the lesson workspace:

```python
import os
import subprocess
import sys

child_env = os.environ.copy()
child_env["RUNTIME_DEMO_MODE"] = "training"
subprocess.run([sys.executable, "runtime_demo.py", "env"],
               env=child_env, check=True)
```

Run `python3 demo_env.py` or `py -3 demo_env.py` using the verified launcher. Expected stdout is `training`, stderr empty and status 0. The helper uses `sys.executable` to launch the current interpreter again, supplies the fixed argument list, passes its prepared environment copy and waits for successful completion. The default invocation does not use a shell. `check=True` makes a nonzero child result an exception in this helper. No permanent environment configuration is made. Do not print `child_env` or the parent environment.

Optional Bash/POSIX exercise: `RUNTIME_DEMO_MODE=training python3 runtime_demo.py env`. The effect is limited to this command's environment in the stated shell context. Do not use that assignment syntax in PowerShell. Use the portable helper instead.

### 9.8 Observe a validation failure and a quoted argument failure

Predict the three outputs (stdout, stderr, status) before each run. For POSIX:

```bash
python3 runtime_demo.py normal 7 > count-out.txt 2> count-err.txt
echo $?
cat count-out.txt
cat count-err.txt
python3 runtime_demo.py normal abc 5 > value-out.txt 2> value-err.txt
echo $?
cat value-out.txt
cat value-err.txt
python3 runtime_demo.py normal "7 5" > quote-out.txt 2> quote-err.txt
echo $?
cat quote-out.txt
cat quote-err.txt
```

For PowerShell:

```powershell
py -3 runtime_demo.py normal 7 > count-out.txt 2> count-err.txt
$LASTEXITCODE
Get-Content count-out.txt, count-err.txt
py -3 runtime_demo.py normal abc 5 > value-out.txt 2> value-err.txt
$LASTEXITCODE
Get-Content value-out.txt, value-err.txt
py -3 runtime_demo.py normal "7 5" > quote-out.txt 2> quote-err.txt
$LASTEXITCODE
Get-Content quote-out.txt, quote-err.txt
```

All three expected results: empty stdout, `expected two integers` on stderr, status 2. Check each file individually if the combined display is unclear. The first and third cases fail argument count; the second fails conversion. A nonzero status is expected, not a reason to reinstall software. If PowerShell is configured to stop on native errors, record that behavior and use the portable capture helper for the cases rather than changing settings.

### 9.9 Observe a logical failure despite successful termination

POSIX:

```bash
python3 runtime_demo.py wrong 7 5 > wrong-out.txt 2> wrong-err.txt
echo $?
cat wrong-out.txt
cat wrong-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py wrong 7 5 > wrong-out.txt 2> wrong-err.txt
$LASTEXITCODE
Get-Content wrong-out.txt, wrong-err.txt
```

Expected stdout is `total=2`, stderr `trace: mode=wrong`, status 0. The intended addition result is 12. Explain why a successful termination signal is insufficient to claim that the addition contract was met. Rerun the normal invocation to demonstrate the expected behavior without modifying the source.

### 9.10 Portable optional capture helper — structured observations

This is a small supplied helper for learners whose shell has different redirection behavior or cannot accept interactive input. It also illustrates a programmatic caller of another program. Save as `lesson10_capture.py` in the workspace. It uses only trusted commands, a finite synthetic input, and no shell or network. It does not modify the fixture. The child environment is copied; the synthetic key is removed only from that copy for the absent-key test and set only in the copy for the present-key test. The parent remains unchanged. Do not print the environment mapping.

```python
import os
import subprocess
import sys

cases = [
    ("normal", ["normal", "7", "5"], None, None),
    ("stdin", ["stdin"], "7 5\n", None),
    ("invalid", ["normal", "abc", "5"], None, None),
    ("wrong", ["wrong", "7", "5"], None, None),
    ("env absent", ["env"], None, "absent"),
    ("env present", ["env"], None, "present"),
]

for label, args, input_text, env_mode in cases:
    child_env = os.environ.copy()
    if env_mode == "absent":
        child_env.pop("RUNTIME_DEMO_MODE", None)
    elif env_mode == "present":
        child_env["RUNTIME_DEMO_MODE"] = "training"
    result = subprocess.run(
        [sys.executable, "runtime_demo.py", *args],
        input=input_text,
        env=child_env,
        text=True,
        capture_output=True,
        timeout=10,
        check=False,
    )
    print(label)
    print("  stdout:", repr(result.stdout))
    print("  stderr:", repr(result.stderr))
    print("  status:", result.returncode)
```

Run the helper with your verified launcher. `repr` makes newline characters and empty strings visible. `capture_output=True` asks Python to collect both child output streams separately; `check=False` allows the intentional nonzero case to be recorded instead of raising solely for that status. The helper prints child statuses as data. The helper's own status is separate from each recorded child's status. A timeout or launch error is a blocker to record, not a reason to extend the activity indefinitely. This helper supplies input through a pipe; it does not demonstrate actual keyboard input or shell file redirection. Label the evidence accordingly.

| Case | Expected captured stdout text | Expected captured stderr text | Child status |
|---|---|---|---:|
| normal | `total=12\n` | `trace: mode=normal\n` | 0 |
| stdin | `total=12\n` | `trace: mode=stdin\n` | 0 |
| invalid | Empty | `expected two integers\n` | 2 |
| wrong | `total=2\n` | `trace: mode=wrong\n` | 0 |
| env absent | `unset\n` | Empty | 0 |
| env present | `training\n` | Empty | 0 |

Here `\n` denotes a newline in the decoded text, not two literal output characters. The helper normalizes text newline handling as part of its text mode. Actual shell files may use different encodings or newline representations.

### 9.11 Evidence record and completion gate

For every mandatory case create a record before running it, then fill in the actual columns afterward. A sample blank table:

| Case | Command / synthetic input | Predicted stdout / stderr / status | Actual stdout / stderr / status | Evidence class / discrepancy |
|---|---|---|---|---|
| Normal | `normal 7 5` | `total=12` / trace / 0 | Pending | Pending |
| Separate capture | `normal 7 5` redirected | Same result, separate files, 0 | Pending | Pending |
| Input line | `stdin`, line `7 5` | `total=12` / stdin trace / 0 | Pending | Pending |
| Configuration | `demo_env.py` | `training` / empty / 0 | Pending | Pending |
| Count error | `normal 7` | empty / validation / 2 | Pending | Pending |
| Value error | `normal abc 5` | empty / validation / 2 | Pending | Pending |
| Quoting error | `normal "7 5"` | empty / validation / 2 | Pending | Pending |
| Logic error | `wrong 7 5` | `total=2` / trace / 0 | Pending | Pending |

Also record date, OS family, architecture if known, verified interpreter/version, redacted cwd, actual command, input, evidence type (observed, inferred or simulated), any discrepancy, corrective action and rerun result. Include the argument probe results. Never capture or share secrets, entire environments, real user data or unrelated filesystem paths. The prediction table is not proof of execution. If you used the capture helper instead of direct shell redirection, record the exact alternative and leave any unperformed shell-specific activity pending.

**Completion:** you can independently explain which channel delivered each value; you have actual captured success and error results, immediate statuses and a controlled environment observation, or explicitly documented which evidence remains pending. Preserve only useful sanitized notes. Close your own sessions when finished. Do not delete or alter other curriculum files.

## 10. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| All values on the command line are numbers when they look numeric. | Applications ordinarily receive argument strings and decide how to interpret them. |
| The interpreter command is always `sys.argv[0]`. | For an ordinary script invocation, index zero represents the script as supplied. Other invocation modes differ. |
| Quotes are always part of the argument. | In the simple shell examples, syntactic quotes preserve boundaries and are removed before delivery. |
| `normal "7 5"` supplies two integer arguments. | It supplies one candidate string containing a space, so the fixture rejects its count. |
| Arguments and standard input are the same. | Arguments arrive as invocation context; stdin is a stream read during execution. |
| Environment variables are shared live across all processes. | Ordinary child environments are inherited or supplied at launch; changes in one do not automatically update the others. |
| An absent environment key and an empty value are identical. | The fixture's default applies to an absent key, not a present empty string. |
| Environment variables are inherently private. | They can leak via process inspection, logs or child inheritance. Use only synthetic values here. |
| The working directory is the script's directory. | They can differ; relative paths depend on cwd under normal filesystem rules. |
| `print` always writes to the terminal. | Its default stream may lead to a file, pipe or another destination. |
| Stderr output means failure. | Diagnostics may be emitted during successful runs. |
| Exit status 0 proves the program was correct. | It reports success according to the program's completion convention, not the validity of its results. |
| Redirecting stdout automatically redirects stderr. | They are distinct channels unless explicitly combined. |
| A pipe passes every argument from one program to another. | An ordinary pipe connects an output stream to an input stream, not argument lists. |
| A silent terminal always indicates a frozen application. | It may be waiting for input or buffering output; investigate before intervening. |
| Flushing proves data reached persistent storage. | Flushing a runtime buffer is not a guarantee of durable storage. |
| Every `print` is exactly one system call. | Buffering and runtime implementation can change underlying operations. |
| Bash and PowerShell interpret every command identically. | Shell parsing, pipelines, native arguments, status and encoding can differ. |

## 11. Independent practice, knowledge assessment and mastery verification

Do the exercises without copying the guided answers. Predict first, then perform safe observations in your private workspace using distinct disposable output filenames. Use the unchanged shared fixture. If execution is blocked, complete the paper trace and mark actual evidence pending.

### 11.1 Exercise A — argument boundaries and validation

Predict the application argument lists for these suffixes: `normal 13 -4`, `normal "13" "-4"`, `normal "13 -4"`. Identify the mode, count of numeric candidates, conversion outcome and result. Use the argument probe with the synthetic inputs and run the fixture separately. Explain whether the quote characters are delivered to Python in these examples.

Self-check after attempting: the first two supply the separate strings `13` and `-4`, giving 9 and status 0. The third supplies one candidate, so stdout is empty, stderr is the validation message and status is 2.

### 11.2 Exercise B — same calculation, different input channel

Run `normal 9 6`, then run `stdin` and supply the line `9 6`. Draw separate invocation and stream diagrams. Capture each result and status, and explain why the argument lists differ despite equal numerical results.

Self-check: both computations produce `total=15`, with traces identifying `normal` and `stdin`, respectively; both return 0. In stdin mode the numeric strings come from splitting the input line, not from arguments after the mode.

### 11.3 Exercise C — environment and working directory reasoning

Using paper, describe a parent with no synthetic key, a child supplied `RUNTIME_DEMO_MODE=practice`, and another child launched with the parent's original environment. Predict the two child values and whether the parent changes. Then predict the relative file location if the working directory is `workspace/` versus `workspace/subfolder/`. Use the portable capture helper's absent/present tests to observe two child configurations without modifying the real parent. Do not create or remove a real environment setting. You may locally change only the synthetic value in a **new copy of the helper**, not the shared fixture, to test `practice`.

Self-check: first child reads `practice`, second reads the fixture default `unset`, and the parent stays unchanged. Relative `input.txt` resolves inside the corresponding cwd. The controlled helper's unmodified present case returns `training`; it is not evidence of a `practice` run unless you ran the changed copy.

### 11.4 Exercise D — distinguish execution status from correctness

Predict and capture `normal 13 -4`, `normal x 3`, and `wrong 13 -4`. For each, record the expected result or diagnostic, actual channels, status, and whether the addition or input-validation contract is met. Do not confuse a deliberately rejected input with a defect in the validation behavior.

Self-check: normal produces 9 and status 0; invalid input is correctly rejected with status 2; wrong produces 17 and status 0 but violates the intended addition result of 9. Explain the difference of 8 between the two computed numeric results: 17 − 9 = 8.

### 11.5 Exercise E — channel separation and buffering

Draw a producer writing one line to a pipe, a consumer reading that line through stdin, and two independent output destinations. Explain where the status travels. In a hypothetical batch of 60 messages of 30 bytes each, calculate total payload and transfer counts for one message per transfer versus six messages per transfer. State why this is not a prediction of actual system calls. Explain a benefit and cost of batching and why a flush is not a durable-storage guarantee.

Self-check: 60 × 30 = 1,800 bytes; 60 individual transfers or 10 batches of six messages (180 bytes each) in the simplified model. The pipe carries data, not the producer's exit status; the parent obtains termination information separately. Buffering may reduce overhead but delay visibility.

### 11.6 Knowledge assessment

Answer before consulting the checkpoints. Use your own words and one concrete example for each mechanism.

| ID | Question | Checkpoint after answering |
|---|---|---|
| Q01 | What does `sys.argv` contain for the normal invocation with 7 and 5? | Script name, mode, and two numeric strings. |
| Q02 | Why is `normal "7 5"` rejected? | One candidate argument instead of two. |
| Q03 | How does the fixture turn textual arguments into integers? | Count check followed by `int` conversion and error handling. |
| Q04 | How does an environment value reach a child? | Inherited or explicitly supplied by its launcher; application reads it. |
| Q05 | Why does a missing key differ from an empty value? | Default lookup applies only when key is absent. |
| Q06 | What determines the meaning of an ordinary relative path? | The process cwd, not necessarily the source directory. |
| Q07 | Name the three standard streams and their directions. | stdin in, stdout and stderr out. |
| Q08 | Why does the `stdin` case wait quietly? | It reads a line and has no prompt; input may not yet be available. |
| Q09 | What does `> out.txt 2> err.txt` do? | Separately configures output destinations; not ordinary script arguments. |
| Q10 | Why might stdout appear late, and does a flush prove durability? | Buffering can delay visibility; flush is not persistence proof. |
| Q11 | How do you obtain the just-completed program's status in each shell? | Immediately use `$?` in POSIX shell or `$LASTEXITCODE` after a native command in PowerShell. |
| Q12 | How can stderr be nonempty on success and status 0 accompany a wrong result? | Diagnostics, termination outcome and semantic correctness are separate. |

### 11.7 Mastery verification and remediation

For this lesson use a formative self-check: at least 10/12 accurate answers, with Q01, Q04, Q07, Q09, Q11 and Q12 correct; correct every missed answer and repeat with a different example. This is a lesson-level learning checkpoint, not a replacement for the later module review, lab gates or project acceptance criteria.

- [ ] I can identify command-line arguments and explain shell quoting with a new example.
- [ ] I can distinguish process configuration, cwd and standard input without inspecting a real environment dump.
- [ ] I can draw standard stream connections and identify what happens when stdout and stderr are redirected separately.
- [ ] I can distinguish waiting for a line, buffering and completion without guessing a system-call sequence.
- [ ] I can capture the just-completed program's status using my verified shell.
- [ ] I recorded successful and rejected inputs, a logic-error example and synthetic environment evidence, or marked the unavailable observations pending.
- [ ] I understand why zero status and the presence or absence of stderr cannot establish semantic correctness.
- [ ] I can apply the model to a batch job or an AI evaluation CLI and describe at least one safety consideration.

Use `pass`, `needs remediation` or `pending environment` for conceptual and practical status separately. Paper exercises can establish conceptual understanding but do not establish live shell or process evidence. If a command fails unexpectedly, check launcher identity, cwd, fixture integrity, argument boundaries, stream destination and input source. Do not reinstall software, alter global configuration or access unrelated resources as a shortcut. Retry one controlled case and record what changed.

## 12. Learning notes, retention and next lesson

Update `learning-notes.md` with your own diagram of the process contract, a predicted and observed argument list, the distinction between inherited environment and cwd, examples of both separate output channels, a corrected misconception about exit status, sanitized evidence and any pending activity. Include an AI engineering example in which a technically successful process delivers an incorrect output.

Retain the following mental models:

```text
Invocation context : arguments + environment + working directory
Data exchange      : stdin -> application -> stdout / stderr
Completion         : process termination -> parent status
Correctness        : intended behavior compared with actual evidence
```

These are related but not interchangeable. The next lesson extends the execution context into library dependencies, runtime version compatibility and platform constraints. A correct invocation does not guarantee that a required library is installed or compatible. Later error handling, full execution tracing and API/ABI study build on the distinctions made here.

**Next scheduled lesson (do not begin until instructed):** `11-application-dependencies-and-runtime-compatibility.md`.
