# Guided laboratory — Trace a provided program from file to process

| Field | Designation |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `01-Computer & Digital Foundation/` |
| Parent category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current file | `Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md` |
| Learning phase | Guided laboratory |
| Level | Foundational |
| Version | v1.0 |

## 1. Purpose, prerequisites and learning outcomes

**Central question:** How can you establish, with actual evidence, that a trusted program stored in a file was evaluated by an interpreter process, consumed input, produced output and terminated?

This lab integrates the fourteen theoretical lessons. You are learning a repeatable systems investigation method, not building a Python interpreter, writing a new application or profiling a processor. The program is supplied; you only need to read its structure and run the specified cases.

Read [laboratory orientation](README.md) first. Complete its readiness checklist, including workspace authorization, verified launcher, fixture preparation and access to a second terminal. Revisit the [module overview](../README.md) if the learning sequence is unclear.

| Prerequisite | Where to revisit |
|---|---|
| Source, instructions and program vs process | [Lesson 01](../01-programs-data-and-instructions-mental-model.md) and [Lesson 02](../02-high-level-languages-assembly-and-machine-language.md) |
| Native build, loader and runtime | [Lesson 04](../04-compilation-linking-and-loading-overview.md), [Lesson 06](../06-runtime-virtual-machines-bytecode-and-jit-intuition.md) |
| Interpreter invocation and process identity | [Lesson 07](../07-python-interpreter-and-repl-orientation.md), [Lesson 08](../08-what-happens-when-a-program-starts.md) |
| Arguments, environment and streams | [Lesson 10](../10-arguments-environment-and-standard-streams.md) |
| Dependencies, errors and layered execution | [Lesson 11](../11-application-dependencies-and-runtime-compatibility.md), [Lesson 12](../12-syntax-errors-runtime-errors-and-system-errors.md), [Lesson 13](../13-tracing-source-to-operating-system-to-cpu.md) |

By the end, you should be able to:

- Classify the source file, launcher, interpreter executable, process, inputs and outputs.
- Predict and verify the normal result, stdout, stderr and exit status independently.
- Compare argument-based input with standard input.
- Observe only the live PID printed by your own bounded test run, and document its normal completion.
- Distinguish deliberate validation failures, runtime exceptions and syntax errors; demonstrate recovery with an unchanged valid fixture.
- Draw both Python and native execution paths, label the kernel boundary and distinguish observations from inferences.
- Produce a reproducible, sanitized evidence dossier and explain a discrepancy rather than hide it.

**Suggested study session:** 60–90 minutes, or two shorter sessions. Time is guidance, not an assessment criterion. Finish the evidence, not merely the clock.

## 2. Practical scope and safety agreement

### 2.1 Required resources

Use an authorized local computer, ordinary non-administrator account, existing plain-text editor, approved private workspace from module 00, existing Python 3 interpreter, two terminals in the same local execution environment, and an available process inspection tool (`ps` on Linux/macOS or `Get-Process` on Windows PowerShell). Keep private notes. No compiler, cloud account, network, package installation, paid service, GPU or administrative privileges are required.

A local virtual machine or other previously authorized environment is acceptable only if both terminals see the same process namespace and the environment permits local process inspection. A hosted notebook is not an automatic substitute for a two-terminal observation. Do not create an environment or change security controls just for this lab.

### 2.2 Non-negotiable boundaries

- Work only in your designated private lab directory, using synthetic input and known learner-created files. Inspect the provided code before running it. Do not run downloaded executables or unrelated scripts.
- Do not install packages, modify PATH, alter permissions, disable security controls, inspect other users' processes, dump environment variables or modify system files.
- Use a fresh lab subdirectory or unique output filenames. Redirection with `>` or `2>` can overwrite a file; verify the targets are new or explicitly yours and disposable before issuing commands. Do not remove an existing file to manufacture an absence test.
- Observe only a PID printed by the current authorized `hold` run while it is still active. Do not scan the process list, guess a PID or follow an old PID after the run finishes. Wait for normal termination; do not use process-killing commands.
- Record only the information needed for learning. Redact personal directory prefixes, usernames, credentials and unrelated process information from saved evidence. Do not record the full environment or full system inventory.
- If authorization, interpreter availability or required process inspection is missing, stop the affected practical step. Record `pending environment`. Paper work is useful but does not count as a live observation. If an actual run behaves unexpectedly, preserve the result and investigate safely before rerunning.

### 2.3 How to use this guide

Follow the eight numbered steps in order. At each step, predict first, run the exact approved command, capture evidence immediately, compare with the expected behavior and explain the result. Use one shell's command set only. Commands are shown without prompt characters; do not type a displayed terminal prompt or the `>>>` Python prompt. If you are in a REPL, exit normally with `quit()` before running shell commands.

The examples use `python3` in a POSIX-style shell and `py -3` in Windows PowerShell. Substitute your actual verified launcher consistently. The Windows launcher is not universally installed; if `python` is the verified Python 3 command, use it instead. Do not invoke a launcher that would initiate an installation. The examples assume an ordinary interactive shell, not a script configured to abort on any nonzero status.

## 3. Step 1 — Inspect the source and predict the behavior

### 3.1 Prepare or verify the supplied fixture

In your authorized workspace, open the existing `runtime_demo.py` prepared during orientation. Compare it with the complete program below. If it does not exist, save the exact content using the existing editor in a new authorized directory. If an unrelated file already uses the name, choose a new private directory rather than overwriting it. Preserve indentation and plain-text `.py` format. Do not type the Markdown fences into the file.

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

This is the original shared fixture. Its `wrong` branch is deliberately defective relative to the intended addition contract; do not fix it. It contains optional failure branches that must only be used under their safe preconditions. All fixture and evidence files belong to your private learner workspace, not to the curriculum project tree.

### 3.2 Read the program like an engineer

Read from top to bottom. The `import` statements make existing module services available; `if` and `elif` select one branch. `sys.argv` holds invocation arguments as strings. The script receives the mode at index 1 when supplied. The mode determines where input comes from and what work occurs. For the normal and wrong branches, `sys.argv[2:]` provides the remaining argument strings. For stdin mode, `readline()` reads a line and `split()` separates whitespace-delimited tokens. `len(values)` checks the count. `map(int, values)` attempts integer conversion. Invalid values are handled by printing a diagnostic and exiting with status 2. For valid integers, normal and stdin add; wrong subtracts.

| Code element | What it represents |
|---|---|
| `runtime_demo.py` | Stored source text, not the running process |
| `mode` | Selected execution branch |
| `values` | Input strings before conversion |
| `a`, `b` | Integer values after successful conversion |
| `a + b` | Intended arithmetic operation |
| `print(f"total={total}")` | Writes result text to stdout |
| `print(..., file=sys.stderr)` | Writes a separate diagnostic to stderr |
| `sys.exit(2)` | Deliberate nonzero completion request |
| `os.getpid()` | Process identifier of the running interpreter |
| `time.sleep(15)` | Bounded suspension of the calling thread, not a busy loop |
| `flush=True` | Requests a flush of the Python stream; does not prove durable disk writes |

Circle or annotate inputs, branch decisions, function calls and outputs on a paper copy or in private notes. Do not edit the source to mark it. Explain why source text alone is not evidence that a branch executed.

### 3.3 Prediction checkpoint

Before running `normal 7 5`, fill in your prediction in the blank record in section 11. First answer: Which mode is selected? What two argument strings are converted? What arithmetic operation occurs? Where are the result and diagnostic written? What completion status do you expect?

Then compare with this worked prediction:

```text
Invocation: python3 runtime_demo.py normal 7 5
Application arguments: script name, "normal", "7", "5"
Selected branch: normal
values: ["7", "5"]
Converted values: a = 7, b = 5
Operation: 7 + 5 = 12
Predicted stdout: total=12
Predicted stderr: trace: mode=normal
Predicted exit status: 0
```

These are expected results, not observations. The interpreter executable name is not generally the first element of `sys.argv` for this script invocation; the script name is. Each `print` adds a newline by default. The actual spelling of the script path may depend on invocation.

**Step 1 evidence:** source identity, annotated branch/input/output notes, and your recorded prediction. If you cannot explain the source at this level, revisit lessons 01, 07 and 10 before running it.

## 4. Step 2 — Verify interpreter and platform

In terminal A, use the already approved workspace. Verify the current directory locally, but record only a sanitized directory label in your evidence. Ensure the fixture exists and is trusted. Terminal B must use the same local environment. Do not record hostnames or full environment variables.

**POSIX shell:**

```bash
pwd
python3 --version
python3 -c "import sys; print(sys.executable)"
python3 -c "import platform; print(platform.system(), platform.machine(), platform.python_implementation())"
```

**Windows PowerShell:**

```powershell
Get-Location
py -3 --version
py -3 -c "import sys; print(sys.executable)"
py -3 -c "import platform; print(platform.system(), platform.machine(), platform.python_implementation())"
```

Record the OS family, reported architecture, implementation, version and redacted executable path. Example of a sanitized identity: `<approved-python-directory>/python3`, CPython 3.x. Do not assume these example values are your results. The reported machine type is a useful platform identifier, not a full proof of all executable or ABI compatibility. If the path is empty or the implementation cannot be identified, record that limitation and use approved guidance before claiming launcher verification.

Distinguish three items:

| Item | Example | Meaning |
|---|---|---|
| Launcher command | `python3` or `py -3` | What the shell is asked to invoke |
| Interpreter executable | Sanitized `sys.executable` value | Runtime executable reported by Python |
| Script file | `runtime_demo.py` | Source supplied to the interpreter |

**Step 2 evidence:** environment header and command results. If the launcher is unavailable, do not install anything; mark affected execution cases pending. If directory or source identity is uncertain, stop until the workspace is verified.

## 5. Step 3 — Execute the normal case and capture separate channels

### 5.1 Run the normal case at the terminal

Use the verified launcher and the prepared directory. Run the command, then the status query immediately after the program returns. Do not issue another command between them.

**POSIX shell:**

```bash
python3 runtime_demo.py normal 7 5
echo $?
```

**Windows PowerShell:**

```powershell
py -3 runtime_demo.py normal 7 5
$LASTEXITCODE
```

Predicted result text: `total=12`. Predicted diagnostic: `trace: mode=normal`. Predicted status: `0`. The terminal may show the two lines in an order different from the order of source statements, due to buffering and host display. The status query is a shell operation, not text produced by the Python fixture.

A combined terminal view does not independently identify the source of every line. Record what was displayed; for separate stream evidence, use the next run. Do not write `empty` for a stream that was not separately captured.

### 5.2 Repeat with independent output files

Use fresh names `guided_normal_out.txt` and `guided_normal_err.txt`, or substitute unique names after checking they are safe. Check the targets locally before running redirection. Never overwrite an unrelated file. Ensure the status query precedes file inspection.

**POSIX shell:**

```bash
python3 runtime_demo.py normal 7 5 > guided_normal_out.txt 2> guided_normal_err.txt
echo $?
cat guided_normal_out.txt
cat guided_normal_err.txt
```

**Windows PowerShell:**

```powershell
py -3 runtime_demo.py normal 7 5 > guided_normal_out.txt 2> guided_normal_err.txt
$LASTEXITCODE
Get-Content guided_normal_out.txt
Get-Content guided_normal_err.txt
```

Expected text contents:

| Artifact | Expected content |
|---|---|
| `guided_normal_out.txt` | `total=12` |
| `guided_normal_err.txt` | `trace: mode=normal` |
| Immediate shell status | 0 |

PowerShell releases differ in handling native-command redirection, particularly encoding and error representation. Compare meaningful text rather than byte-for-byte content. If the host interrupts a failure case or represents stderr differently, record the observed behavior; do not assume Bash semantics. Do not change shell policies or system settings to force a match.

### 5.3 Interpret the evidence

```text
shell launches interpreter with selected arguments
                     |
                 script logic
                 /          \
        result on stdout    diagnostic on stderr
                 |                 |
       guided_normal_out    guided_normal_err

         completion status --> shell (separate)
```

The shell arranges stream destinations; the program's operations target its usual stdout and stderr. A nonempty stderr is not proof of failure. A status of zero is not proof that the application result meets its intended contract. Here you independently check the arithmetic, 7 + 5 = 12, and status 0.

**Step 3 evidence:** G03A combined terminal record; G03B separate output files and immediate status. If a status query was missed, repeat the same case with fresh or explicitly owned outputs and retain both records.

## 6. Step 4 — Read input through stdin

Predict the same sum for a different input channel. Run the command below **by itself**. The program does not display an input prompt. Once it is waiting, type `7 5` and press Enter; those characters are input to the running program, not a new shell command. After it returns to the shell, query the status.

**POSIX shell (start):**

```bash
python3 runtime_demo.py stdin
```

**Windows PowerShell (start):**

```powershell
py -3 runtime_demo.py stdin
```

**Input to the running program (both platforms):**

```text
7 5
```

**After return to shell:** `echo $?` (POSIX) or `$LASTEXITCODE` (PowerShell).

Expected result `total=12`, diagnostic `trace: mode=stdin`, status 0. Some terminals echo the typed input; the echo is not an additional stdout result from the fixture. If the terminal cannot provide interactive stdin, record the blocker rather than entering the input into a shell or claiming a manual run occurred. An approved piped-input demonstration may support conceptual understanding but does not establish that the interactive task was performed.

| Comparison | Argument-based run | stdin run |
|---|---|---|
| Where input is supplied | At program invocation | After invocation through a stream |
| Source expression | `sys.argv[2:]` | `sys.stdin.readline().split()` |
| Values after parsing | 7 and 5 | 7 and 5 |
| Addition contract | Same | Same |
| Diagnostic | `trace: mode=normal` | `trace: mode=stdin` |

**Step 4 evidence:** G04 prediction, terminal input/output record, immediate status and your explanation of the different input boundaries. If channel separation was not performed in this case, label the terminal view accordingly; do not fabricate separately captured data.

## 7. Step 5 — Observe your own live process and its exit

### 7.1 Prepare both terminals before starting

The program's `hold` branch prints its own PID, requests a flush, waits for 15 seconds, then prints `done` and normally exits. Scheduling can extend elapsed time, so 15 seconds is a requested sleep interval, not a measured execution deadline or precise latency benchmark.

Terminal A: the verified workspace and launcher. Terminal B: same local OS/process namespace, ready to run the PID-filtered command. Do not launch any other program in terminal A before the current run finishes. Do not use a PID from an old run.

### 7.2 Launch and observe

**Terminal A — POSIX shell:**

```bash
python3 runtime_demo.py hold
```

**Terminal A — Windows PowerShell:**

```powershell
py -3 runtime_demo.py hold
```

Expected first line has the form `pid=<number>`. The number is assigned by the operating system; it is not predictable in advance. Immediately read that number from your current run. If the run is still active, go to terminal B and replace `12345` in the applicable command with the actual printed numeric PID. **12345 is a placeholder, not a PID to inspect.**

**Terminal B — POSIX shell:**

```bash
ps -p 12345 -o pid,comm
```

**Terminal B — Windows PowerShell:**

```powershell
Get-Process -Id 12345
```

Read the PID and process name only. In PowerShell, discard any unrelated columns or metrics when writing notes. Process names may differ across versions, operating systems and launchers; expect the reported interpreter process, not necessarily the script filename. `ps` is a snapshot, not a continuous trace. If the result does not correspond to the still-active authorized run, discard the observation and record the uncertainty. If terminal A has already returned, do not inspect or reuse the stale PID.

If you miss the window, let the original run complete, capture status, then rerun once with both terminals ready. Do not lengthen the fixture's sleep, pause other processes, request elevated privileges or repeatedly scan the system. If a valid observation remains unavailable, record `pending environment` (tool or timing limitation), not fabricated completion.

### 7.3 Capture termination

Return to terminal A. Wait for the program to print `done` and return to the shell. Capture its status immediately in terminal A: `echo $?` or `$LASTEXITCODE`. The command in terminal B has its own outcome and is not the Python program's exit status. Do not try to verify exit by looking up the old PID after termination; a PID may be reused.

```text
Terminal A                         Terminal B
----------                         ----------
launch hold
  |
  +--> pid=<actual number> ------> inspect only this live PID
  |                                record PID + process name
  +--> bounded sleep
  +--> done
  +--> normal exit
shell status = 0 (prediction)
```

### 7.4 Blank live-process record

| Field | Learner record |
|---|---|
| Case ID / attempt | |
| Terminal A invocation | |
| PID printed by the fixture | |
| Terminal B exact filtered command | |
| Observed PID and process name | |
| Evidence that terminal A was still active during inspection | |
| Observed `done` line or other outcome | |
| Immediate terminal A exit status | |
| Discrepancy / limitation / retry result | |

A matching PID in the active observation window, supported by the run's own printed PID and process name, is direct evidence that the interpreter process existed at that moment. It does not establish that the CPU was continuously executing it, its full virtual-memory layout, or the native instruction sequence. Sleep generally permits the scheduler to run other work; the specific scheduling decisions are inferred unless measured.

**Step 5 evidence:** G05 live observation and completion record, including any missed-window attempt. A paper diagram cannot pass this mandatory live-observation gate.

## 8. Step 6 — Classify controlled failures and demonstrate recovery

The purpose is to compare failure boundaries, not to damage the operating system. Run each case separately. Predict before executing; save the actual error class, relevant diagnostic and immediate exit status. If a case produces unexpected behavior, preserve its evidence and do not modify the shared fixture to force the expected result.

### 8.1 Invalid argument cases (required)

The first case has only one value; the second has two strings but one is not convertible to an integer. Both are handled by the fixture's own validation code. Run and capture the status after each command.

**POSIX shell:**

```bash
python3 runtime_demo.py normal 7
echo $?
python3 runtime_demo.py normal abc 5
echo $?
```

**Windows PowerShell:**

```powershell
py -3 runtime_demo.py normal 7
$LASTEXITCODE
py -3 runtime_demo.py normal abc 5
$LASTEXITCODE
```

Expected for each: no stdout result, stderr `expected two integers`, status 2. The first case fails the count check. The second raises a `ValueError` during conversion, which is caught by the program; no unhandled `ValueError` traceback is expected. The deliberate `sys.exit(2)` reports failure. If using a combined terminal, distinguish predicted empty stdout from separately verified empty stdout.

### 8.2 Division by zero (required)

**POSIX shell:**

```bash
python3 runtime_demo.py zero
echo $?
```

**Windows PowerShell:**

```powershell
py -3 runtime_demo.py zero
$LASTEXITCODE
```

Expected: `ZeroDivisionError` in the diagnostic traceback and a nonzero exit status. No result is printed because evaluating `1 / 0` fails before the `print` function receives a value. This is valid Python syntax that fails during evaluation. The exact status and traceback format depend on the implementation and environment. In ordinary CPython script execution, status 1 is typical for an unhandled exception.

Identify the source expression and exception type. Record only sanitized traceback lines. Do not deliberately trigger memory exhaustion, permission errors or other OS disruptions.

### 8.3 Syntax failure (required)

Create a **separate** disposable text file named `bad_syntax.py` in the authorized directory, containing exactly this one intentionally invalid line:

```text
print(
```

Do not overwrite an existing unrelated file or the shared fixture. Save it as plain text with a `.py` extension. The incomplete opening parenthesis is intentional.

**POSIX shell:**

```bash
python3 bad_syntax.py
echo $?
```

**Windows PowerShell:**

```powershell
py -3 bad_syntax.py
$LASTEXITCODE
```

Expected: a syntax diagnostic (`SyntaxError`) and nonzero status. Unlike division by zero, this invalid script cannot be compiled into a normally executable code block. The Python interpreter process itself can still start and report the error. Exact wording and caret placement vary by version. Keep this file separate and label it intentionally invalid. No compiler installation is necessary.

### 8.4 Optional missing-module and absent-file cases

These cases extend the failure-boundary comparison; they are not required for the guided gate. Run only if safe preconditions are established. Use the same verified interpreter and private directory. Never uninstall software or delete files to make an absence condition true.

**Optional missing module:** confirm the synthetic top-level module is not discoverable. The following checks a module specification without importing the target module in a normal trusted Python environment. If it prints `False`, raises an unexpected error, or the environment's import configuration is unfamiliar, skip this optional case. Module discovery may involve configured finders; use only the previously authorized environment.

POSIX shell:

```bash
python3 -c "import importlib.util; print(importlib.util.find_spec('runtime_demo_missing_module_9f4a') is None)"
```

PowerShell:

```powershell
py -3 -c "import importlib.util; print(importlib.util.find_spec('runtime_demo_missing_module_9f4a') is None)"
```

If the check prints `True`, and the workspace has not changed, run the appropriate command and capture status immediately:

```bash
python3 runtime_demo.py missing
echo $?
```

```powershell
py -3 runtime_demo.py missing
$LASTEXITCODE
```

Expected: `ModuleNotFoundError` naming the synthetic missing module and nonzero status. This is a runtime import-resolution failure, not proof that the interpreter itself failed to start.

**Optional absent file:** confirm the named synthetic path is absent in the current workspace, including any symbolic link. If the check is inconclusive, do not run the case. The following uses a non-following directory-entry check and only reports a Boolean. Use the command matching your shell.

```bash
python3 -c "import os; print(not os.path.lexists('runtime_demo_absent_9f4a.txt'))"
```

```powershell
py -3 -c "import os; print(not os.path.lexists('runtime_demo_absent_9f4a.txt'))"
```

A `True` result is a preliminary check, not a guarantee against permission limitations or concurrent changes. Use only a private accessible directory with no concurrent changes; confirm absence using your existing editor/file manager if in doubt. If present, skip; do not delete it. Once confirmed absent, run:

```bash
python3 runtime_demo.py file
echo $?
```

```powershell
py -3 runtime_demo.py file
$LASTEXITCODE
```

Expected: `FileNotFoundError` and nonzero status. It is an OS-originated filesystem failure surfaced as a Python exception. A different exception requires investigation, not reclassification to match the expected result.

### 8.5 Recovery (required)

After the controlled failures, rerun the original valid input without modifying the fixture. Use the normal command from step 3, then capture status. For separately captured failure and recovery streams, use distinct fresh names such as `guided_zero_out.txt`, `guided_zero_err.txt`, `guided_recovery_out.txt`, `guided_recovery_err.txt` with the redirection procedure from step 3. Record meaningful text and status; avoid overwriting original evidence.

Expected recovery: stdout `total=12`, stderr `trace: mode=normal`, status 0. This shows the valid invocation works again; it does not imply that the deliberately invalid script has been repaired or every possible input works. The error cases were isolated by separate interpreter invocations.

### 8.6 Diagnosis worksheet

| Case | Likely boundary (after prediction) | Why |
|---|---|---|
| Missing second argument | Application validation | Insufficient values |
| `abc` as an integer | Application validation after conversion failure | Exception caught by application |
| `zero` | Runtime evaluation | Division by zero |
| `bad_syntax.py` | Parsing/compilation of source | Incomplete expression |
| `missing` (optional) | Runtime import resolution | Named module not discoverable |
| `file` (optional) | OS-backed filesystem access | Named resource absent |

Choose one required failure and write a short diagnosis: intended behavior, command and input, observed diagnostic/status, likely failure boundary, evidence supporting the classification, safe corrective action and observed normal rerun. A safe correction for invalid inputs is to supply two valid integers; do not suppress exceptions or reinstall the interpreter. If the selected failure is syntax or division by zero, explain the distinction between recovering the normal workflow and changing the deliberately defective example.

**Step 6 evidence:** G06A, G06B, G06C, G06D and G06R records (plus optional cases if executed), correct classifications and at least one written diagnosis with recovery.

## 9. Step 7 — Draw a complete layered execution trace

Draw your own trace of the normal run. Use the following worked scaffold after attempting your diagram. Label every arrow or layer with its role. Add actual values from your own records only where evidence exists.

```text
Stored runtime_demo.py [source inspected]
              |
              | launcher supplies script path and arguments
              v
OS-created or prepared interpreter process
              |   [live PID observed in hold case, not normal case]
              |   virtual address space / scheduled threads [inferred]
              v
Python implementation reads and evaluates source
              |   CPython bytecode and evaluation if applicable [inferred]
              v
Native runtime instructions execute on CPU in user mode [inferred]
              |   integer conversion and addition
              |   result/diagnostic passed to stream interfaces
              v
----------- user/kernel service boundary (as needed) -----------
OS-backed I/O services and stream destinations [inferred mechanisms]
              |
              +--> stdout text [observed in G03B]
              +--> stderr text [observed in G03B]
              |
Normal termination / status returned to launcher or shell
              +--> exit status [observed in G03A/G03B]
```

This is a conceptual layered explanation, not a chronological kernel trace. The OS prepares and manages process resources and schedules runnable threads; user-mode arithmetic does not require a separate system call for each operation. The CPU executes native instructions from the interpreter/runtime and its libraries. The number of native instructions or system calls cannot be derived from the output. Buffering and runtime choices affect how output reaches a destination. A `print` operation need not map one-to-one to a kernel `write` call. If the interpreter is not CPython, do not assert its internal representation is CPython bytecode.

The `hold` case is a separate run. Its PID observation supports the process model but does not identify the PID of the earlier normal case. Label the run ID beside each observed datum.

| Claim | Evidence classification | What supports it |
|---|---|---|
| The fixture text contains an addition branch | Observation of source | File inspection |
| Normal case produced `total=12` | Observation only if captured | Output file or terminal record |
| The `hold` process was alive at a given observation | Observation only if recorded in active window | Printed PID and filtered process snapshot |
| Interpreter uses native CPU instructions | Inference | Technical execution model |
| A particular number of `write` calls occurred | Not established | No syscall trace was collected |
| A hypothetical native executable would use its own compiled instructions | Conceptual comparison / simulation | Lesson 04 model, not an execution of C here |

**Step 7 evidence:** annotated diagram, evidence class for each important claim, and at least two specific mechanisms you did not directly measure.

## 10. Step 8 — Compare Python and the native build route

Recall [lesson 04](../04-compilation-linking-and-loading-overview.md). On paper, compare conventional native C build and execution against the observed Python workflow. No compiler is required and no new build is required in this lab. Draw the artifact stages and indicate the point where an executable image is launched.

```text
Native C (conceptual build route)
  C source -> preprocessing -> compilation -> assembly
       -> relocatable object(s) -> linking -> native executable
       -> OS launch / loader / runtime initialization
       -> scheduled thread -> native CPU execution -> I/O -> exit

Python (conceptual route for CPython)
  Existing native interpreter executable -> OS launch / initialization
       -> interpreter process receives script path and arguments
  Python source -> compilation to runtime code object / bytecode
       -> evaluation by interpreter runtime inside that process
       -> native CPU execution by runtime / libraries -> I/O -> exit
```

Both routes ultimately rely on native CPU instructions, virtual memory, scheduling and OS services. The C route generally creates an executable artifact before its launch; the Python route in this lab uses an already available interpreter executable and evaluates a source file within it. A Python implementation may compile or optimize differently; this is not a universal language rule. Native executables may also depend on shared libraries. On Linux a successful `execve` replaces the calling process image rather than creating a PID itself; do not confuse a launcher creating a process with that image replacement operation.

| Question | Your answer (complete before checking notes) |
|---|---|
| Which native artifact normally precedes linking? | |
| Which executable is launched in this Python lab? | |
| Which layers are shared by both routes? | |
| Why is bytecode not hardware-native machine code? | |
| What would be needed to claim an actual native build was performed? | |

**Step 8 evidence:** separate native-versus-Python paper diagram and explanation. Label the native side as conceptual unless you have separate prior evidence; do not imply this lab required or observed a native build.

## 11. Evidence dossier and expected-result checkpoints

### 11.1 Prediction versus observation table

Use this blank table before executing; write your predictions and actual results in separate columns. Each run gets its own ID. Add rows for retries rather than replacing evidence. Use `not captured` for an individual stream that was not isolated. Write `empty` only when emptiness was actually established. Terminal display may combine stdout, stderr and echoed input. Capture the immediate status separately.

| Case | Invocation / input | Predicted stdout, stderr, status | Actual stdout, stderr, status | Evidence location / discrepancy |
|---|---|---|---|---|
| G03A | `normal 7 5` (terminal) | | | |
| G03B | `normal 7 5` (redirected) | | | |
| G04 | `stdin` / `7 5` | | | |
| G05 | `hold` | | | |
| G06A | `normal 7` | | | |
| G06B | `normal abc 5` | | | |
| G06C | `zero` | | | |
| G06D | `bad_syntax.py` | | | |
| G06E (optional) | `missing` | | | |
| G06F (optional) | `file` | | | |
| G06R | `normal 7 5` (recovery) | | | |

For each run, copy the following blank record as needed (the table above is a summary, not a replacement for full evidence).

| Field | Learner record |
|---|---|
| Case ID and phase | |
| Date | |
| OS family and architecture | |
| Verified interpreter and version | |
| Redacted working directory | |
| Fixture version or hash (optional) | |
| Exact command, sanitized | |
| Synthetic input | |
| Predicted stdout | |
| Predicted stderr / diagnostic category | |
| Predicted status | |
| Actual stdout | |
| Actual stderr / diagnostic category | |
| Actual exit status | |
| Observed facts and evidence location | |
| Inferred mechanisms and reasoning | |
| Simulated/paper-only claims (if any) | |
| Discrepancy and explanation | |
| Corrective action (if needed) | |
| Rerun result and status | |
| Gate status / limitation | |

### 11.2 Expected results for checking predictions

Do not copy this table into actual-result fields. Exact diagnostic wording, filenames in tracebacks and status for unhandled exceptions may vary. For `hold`, the actual PID is unknown before execution.

| Case | Expected stdout | Expected stderr / diagnostic | Expected status |
|---|---|---|---|
| G03A/G03B/G06R | `total=12` | `trace: mode=normal` | 0 |
| G04 | `total=12` | `trace: mode=stdin` | 0 |
| G05 | `pid=<number>` then `done` | Empty | 0 on normal completion |
| G06A/G06B | Empty | `expected two integers` | 2 |
| G06C | Empty | Traceback including `ZeroDivisionError` | Nonzero |
| G06D | Empty | `SyntaxError` diagnostic | Nonzero |
| G06E (optional) | Empty | Traceback including `ModuleNotFoundError` | Nonzero, if target absent |
| G06F (optional) | Empty | Traceback including `FileNotFoundError` | Nonzero, if path absent |

### 11.3 Final deliverables

Keep a private Markdown or text dossier containing:

1. Environment header and verified source identity; step 1 source annotations and prediction.
2. Completed prediction/observation table and per-run evidence, including separate normal stdout/stderr files and status.
3. Live PID snapshot and completion record, with retry history if relevant.
4. All mandatory controlled failure records and at least one diagnosis with recovery.
5. Annotated Python layered trace and native comparison diagram.
6. A short reflection: what was directly observed, what was inferred, what differed from prediction, which corrective action was taken and which limitations remain.
7. Completion gate results and a cleanup note.

These are learner-created records, not new curriculum files. Redact private paths before sharing any evidence. Save only useful authorized artifacts. Close temporary terminal sessions after confirming the bounded run has returned to its shell. No forced termination or deletion of unrelated data is required.

## 12. Troubleshooting, mastery and transition

### 12.1 Safe first checks

| Symptom | Safe next action |
|---|---|
| Interpreter command missing | Verify the approved launcher; stop if no authorized interpreter is available. |
| Script not found | Check the known workspace and exact filename; avoid unrelated directory searches. |
| Syntax error on the good fixture | Compare with supplied text and indentation; do not run changed code until trusted. |
| Input appears stuck | In stdin case only, enter the specified line and press Enter; do not enter shell commands as input. |
| Terminal output order differs | Capture channels separately and compare their contents. |
| Exit status uncertain | Repeat the authorized case and record immediate status before any other command. |
| PID window missed or process inspection blocked | Let the original run finish; retry once only, then record pending if unsuccessful. |
| Optional resource exists or preflight uncertain | Skip the optional case. Do not delete or uninstall. |
| Error differs from the prediction | Record actual class/message and status, compare source and invocation, and seek authorized guidance if unresolved. |

### 12.2 Teach-back questions

Answer without copying the expected-result table:

1. Why does opening a script in a text editor not create a Python execution of that script?
2. What is the difference between the launcher and interpreter executable?
3. Why is 7 + 5 predicted to produce 12 in both input modes?
4. How can stderr contain a diagnostic even when status is 0?
5. Why are G06A and G06B both status 2 but different validation failures?
6. Why is `print(` different from `print(1 / 0)`?
7. What does the live PID observation establish, and what does it not establish?
8. Why can you not infer a particular syscall count from `total=12`?
9. Which artifact is launched for the Python route, compared with a conventional native C build?
10. Why is a normal rerun evidence of recovery for that invocation, not a proof of correctness for all inputs?

**Self-check:** Source is not execution; launchers select an executable; integer conversion and the same addition explain the equal result. Stderr is a separate channel. G06A fails the count check and G06B fails conversion, both handled by the fixture. Syntax prevents compilation of the invalid block; division by zero fails during evaluation. A live PID snapshot establishes existence/identity in that window, not CPU activity or memory layout. Output alone does not determine syscall counts. The Python runtime executable is already available, whereas conventional C compilation and linking produce a native executable. Recovery is bounded by the tested case. If your explanation is weak, revisit the related lesson and repeat the corresponding authorized step.

### 12.3 Mandatory guided-lab completion gates

Mark each criterion based on actual evidence, not on reading this guide. The following checklist operationalizes the roadmap's mandatory eight steps; it is not a new numerical scoring system.

| Gate | Required evidence | Learner disposition |
|---|---|---|
| G1 — source and prediction | Inspected exact fixture; annotated inputs, branches, calls and output; correct normal prediction | |
| G2 — environment | Verified authorized workspace, launcher, interpreter version/path and OS/architecture | |
| G3 — normal and redirection | Correct normal arithmetic, immediate status, separately captured stdout/stderr | |
| G4 — stdin | Actual interactive input case, completion status, input-boundary explanation | |
| G5 — live process | Current own PID matched in a live filtered snapshot, followed by bounded completion and recorded status | |
| G6 — controlled failures | Both validation cases, division by zero, syntax error, correct classification and normal recovery; one written diagnosis | |
| G7 — integrated trace | Layered diagram, kernel boundary, run-specific observation/inference labels and explicit uncertainty | |
| G8 — native comparison | Correct paper comparison of both routes | |
| Cross-cutting safety and evidence | Authorized scope, sanitized reproducible records, no secrets or fabricated observations, resolved discrepancies | |

Use `pass`, `needs remediation`, or `pending environment`. Optional missing-module/absent-file activities may be `not applicable` with reason; these optional cases do not veto completion. All mandatory gates must pass before you claim guided-lab completion. A missing live observation is pending, not failed theory, and cannot be waived by a paper diagram. A safety breach or unsupported evidence claim cannot pass until addressed through appropriate guidance. Do not invent a result or alter an assessment gate to make the record pass.

**Reflection:** Write three sentences describing what you can now verify directly and two mechanisms you understand conceptually but did not measure. Explain which step you would repeat independently if the input changed. Retain your evidence for the project without copying it as new independent evidence.

**Next scheduled file — Independent laboratory:** [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md).

Proceed only after the required guided gates are satisfied or, for learning review while blocked, explicitly retain the pending status. Independent practical completion and project readiness require their own evidence. Do not treat successful author examples, predictions or completed document development as your own practical mastery.
