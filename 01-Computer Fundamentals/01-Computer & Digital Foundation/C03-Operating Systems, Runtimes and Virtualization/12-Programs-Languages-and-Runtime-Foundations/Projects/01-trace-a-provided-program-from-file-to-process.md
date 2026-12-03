# Practical Project — Trace a Provided Program from File to Process

**Version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**File:** `Projects/01-trace-a-provided-program-from-file-to-process.md`  
**Learning phase:** Integrated practical project

## 1. Project charter and learning outcomes

### 1.1 Engineering problem

A teammate has been given a Python script and wants a reliable explanation of what happens when it runs, why output alone does not prove correctness, and why the same program might fail on a different computer. Your assignment is to investigate the provided program and prepare a reproducible, evidence-backed explanation.

Treat this as a small systems-engineering investigation: establish the intended contract, identify the actual execution environment, predict behavior, run controlled tests, observe a live process, reason across abstraction layers, diagnose failures, and defend your findings. You are **not** expected to write a new application or implement a compiler, interpreter or operating system.

The central question is: how does a human-readable source artifact become an executing computation on a physical computer, and what can you actually establish from the observations you collect?

### 1.2 Intended outcomes

After completing the project independently, you should be able to:

- distinguish the trusted source file, command-line launcher, interpreter executable, process, thread and CPU instructions;
- predict and verify an input–operation–output contract, including incorrect calculations that complete successfully;
- obtain separate stdout and stderr evidence and capture process exit statuses;
- observe the current PID and process name of your own bounded run and confirm termination;
- draw and defend both a native C execution path and a CPython execution path, with OS and runtime boundaries;
- classify validation, syntax, runtime and semantic failures and demonstrate recovery;
- identify dependencies and reason about API, ABI, ISA, executable-format and runtime compatibility;
- produce a sanitized dossier with reproducible commands, actual evidence, limitations and rubric decisions.

Passing this project demonstrates foundational skills within this module, not professional certification or proof of production readiness. Reading the project or seeing expected results does not establish that you performed it.

## 2. Prerequisites, scope and safety

### 2.1 Required reading and readiness

Complete the theory and the mandatory guided and independent laboratory gates. Read the [module README](../README.md), [lab orientation](../Labs/README.md), [guided lab](../Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md), [independent lab](../Labs/02-independent-practice-and-evidence.md), [project orientation](README.md), and especially the [project acceptance criteria](project-acceptance-criteria.md) before execution. The latter defines the binding assessment rules for this learning project.

Retrieve earlier concepts rather than relearning them here:

| If you cannot explain or perform... | Revisit |
|---|---|
| Program, data and machine instructions | Lessons 01–02 |
| Compiler, assembler, linker and loader | Lessons 03–05 |
| Runtime, bytecode and interpreter | Lessons 06–07 |
| Process creation, scheduling and memory | Lesson 08 |
| Calls and exception tracebacks | Lesson 09 |
| Arguments, streams and status | Lesson 10 |
| Dependencies and failure classification | Lessons 11–12 |
| Integrated native/Python execution trace | Lesson 13 |
| API, ABI, ISA and binary compatibility | Lesson 14 |

Before starting, explain the difference between a script and a process, perform a trusted local script run with separate streams, and describe how to observe only your own PID safely. If a mandatory lab activity is unresolved, prepare the report skeleton but do not begin the assessed live project until approved access and readiness are established. Optional paper-only environment inheritance work from the independent lab remains permitted; it does not replace mandatory live PID observation.

### 2.2 Authorized tools

Use an authorized non-administrator account, your existing trusted editor, an already available Python 3 interpreter, your approved shell, and two terminal sessions (or an equivalent approved arrangement for observing the same live process). A native compiler is unnecessary: the native execution diagram is a reasoning exercise. No internet access, cloud service, GPU, paid account, new package, or privileged command is required.

Work only inside your private project workspace. Use synthetic inputs. Do not dump the environment, inspect unrelated processes or files, install software, alter global PATH, change permissions, modify system libraries, execute an incompatible binary, induce resource exhaustion, or force termination. Do not run an unknown file solely because it has a `.py` extension.

Inspect only the PID printed by the current fixture run while that run remains active. If it has already ended, do not inspect the stale PID: the OS can reuse process identifiers. Allow the bounded process to finish naturally. If authorization, interpreter access or mandatory process observation is unavailable, record the blocker and follow the earlier approved remediation procedure. Do not substitute an invented observation or another person's result.

### 2.3 Workspace and evidence organization

Create or choose a new dedicated directory using the safe filesystem procedures from earlier modules. Keep curriculum documents separate from learner-created artifacts. One possible arrangement is:

```text
private-runtime-project/
├── runtime_demo.py
├── bad_syntax.py
├── T01-out.txt, T01-err.txt     (separate files)
├── T02-out.txt, T02-err.txt     (separate files)
├── other-case-captures          (your own named text files)
└── project-report.md
```

The tree is illustrative, not new curriculum entries or required filenames beyond the fixture and syntax example. The comma-separated labels represent two distinct files, not literal names. The commands below write capture files in the current project directory. Before every redirection, verify the current directory and that the target names are new or safe to use; `>` can overwrite an existing file. Choose new names for reruns and update your record. Never overwrite earlier evidence silently or delete unrelated data.

### 2.4 Evidence discipline

Keep predictions, observations, inferences and simulations separate:

| Record type | Meaning |
|---|---|
| Prediction | Expected behavior written before a run, based on the source and intended contract. |
| Observed | Actual output, status, PID or other directly collected result from your authorized run. |
| Inferred | Explanation supported by the source, established mechanisms and observations but not directly measured. |
| Simulated / paper-only | Hypothetical compatibility scenario or conceptual model; no live measurement is asserted. |

A successful process status is not proof of correct arithmetic, and a screenshot of a number is not proof of its origin. Keep the commands and environment context alongside the evidence. Use `empty` only when you verified a channel contained no output; otherwise use `not captured`, `not run`, `pending environment` or, where permitted, `not applicable` with an explanation. Do not change a prediction after seeing the actual output. Record discrepancies and investigate them instead.

Redact private path prefixes, usernames, machine identifiers and unrelated details in any report that could be shared. Retain the exception class, relevant source line, values and status. Mark sanitization explicitly. Keep the dossier private. Do not claim that a redacted excerpt is an unmodified full capture.

## 3. Step 1 — Inspect the supplied program and define its contract

### 3.1 Original shared fixture

Use the exact `runtime_demo.py` from the roadmap and the laboratory orientation. Compare your workspace copy to the following source before running it. If you find an unexpected difference, preserve the discrepancy record and obtain a trusted copy in a safe workspace rather than overwriting unknown content. Do not change the deliberately defective `wrong` mode. This project investigates the behavior of the supplied code; no new program development is required.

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

### 3.2 Trace the source as a beginner

`import` makes module services available. `sys.argv` supplies argument strings; its first element represents the script in this invocation. The mode is selected from the next element if present. `if`, `elif` and `else` select the appropriate branch. The `normal` and `wrong` modes get their operands from the remaining argument strings; `stdin` reads and splits one line. The length check ensures that exactly two strings are present, and `map(int, values)` converts them into integer operands. If conversion fails, the program writes a diagnostic and deliberately exits with status 2.

The normal and stdin branches add the operands. The wrong branch subtracts them, violating the intended addition contract. Both can print a value and complete with status 0. The zero branch raises a division-by-zero exception during execution. The hold branch prints the current process ID with flushing requested, sleeps for 15 seconds and prints a completion marker. Sleep is not a guaranteed exact wall-clock interval, and it is not 15 seconds of continuous CPU work.

The `missing`, `file` and `env` branches are part of the original fixture, but they are not extra mandatory live tests for this project. You may reason about missing dependencies in T08 on paper. Do not run the absent-file or missing-module branches unless their safe preconditions have already been established through the labs. Never delete a file or install a package to manufacture a test result. Do not print the full environment.

### 3.3 Contract and predictions (D2)

Write the contract in your own words: given two valid integer operands, the intended arithmetic result is their sum; invalid operand count or conversion is rejected. The stdout result, stderr trace/diagnostic and exit status are distinct outputs of the invocation. The intentional fault demonstrations are designed to expose different failure boundaries rather than satisfy the addition contract.

Trace each of T01, T02 and T06 on paper. Write down the input representation, selected branch, number of values, integer conversion, arithmetic operation, result and output channel. Then predict all required cases below before execution. T07's exact PID is unknown until it runs. For T08 there is no real exit status if you use paper reasoning. The checkpoint answers are in section 10 and in the acceptance contract; construct your predictions yourself even if you have previously read those answers.

| Case | Mode / input | Predicted stdout | Predicted stderr | Predicted status | Reason |
|---|---|---|---|---|---|
| T01 | `normal 21 8` | | | | |
| T02 | `stdin`, line `4 6` | | | | |
| T03 | `normal 21` | | | | |
| T04 | `zero` | | | | |
| T05 | `bad_syntax.py` containing `print(` | | | | |
| T06 | `wrong 21 8` | | | | |
| T07 | `hold` | | | | |
| T08 | Hypothetical compatibility or dependency case | | | | |
| Recovery | `normal 21 8` | | | | |

## 4. Step 2 — Verify the platform, interpreter and source identity (D1)

Use the verified launcher from the lab, not an unverified command copied from another system. The examples use `python3` for Linux/macOS and `py -3` for Windows PowerShell; if your approved launcher differs, substitute it consistently. Run commands in the operating-system shell, not at `>>>`. Do not type prompt markers. Choose one platform column or code block, not both. No new installation is required.

For Linux/macOS, after navigating to the private workspace using your earlier safe procedures:

```bash
python3 --version
python3 -c "import sys, platform; print(sys.executable); print(sys.implementation.name); print(platform.system()); print(platform.machine())"
```

For Windows PowerShell:

```powershell
py -3 --version
py -3 -c "import sys, platform; print(sys.executable); print(sys.implementation.name); print(platform.system()); print(platform.machine())"
```

The version command reports the selected interpreter's version; `sys.executable` normally identifies the running interpreter binary (it may be unavailable in some environments); `sys.implementation.name` identifies the implementation. The platform fields give the reported OS family and machine type. A machine description is not a complete binary-compatibility test, especially when execution is translated or emulated. If the interpreter is not CPython, label the difference and do not assert CPython-specific internals as an observation of that implementation. The conceptual CPython comparison is still required. If interpreter identity cannot be verified, resolve the issue through the approved guidance instead of guessing.

Use your already learned working-directory checks (`pwd` or `Get-Location`) to verify privately that you are in the dedicated folder. Redact the actual path in the report. Confirm that the source matches the trusted reference and that the separate syntax fixture and output names will not overwrite existing unrelated files. A hash is optional; a filename or hash alone does not establish trust. Do not paste raw private paths into a shared report.

| Environment header | Learner record |
|---|---|
| Date and project attempt ID | |
| Authorized workspace alias and scope | |
| Guided and independent lab gates | |
| Verified launcher | |
| Interpreter implementation and full version | |
| Interpreter executable identity (redacted) | |
| OS family and reported machine type | |
| Shell | |
| Source identity and comparison method | |
| Optional trusted-reference hash | |
| Assumptions / limitations | |

## 5. Step 3 — Collect fresh success, stream and failure evidence (D3)

Use the case IDs from the acceptance criteria. For each run, record your prediction first, then the exact command used, synthetic input, stdout, stderr and the Python process exit status. Use the same verified launcher and workspace. Keep these project observations independent of the earlier laboratory records. If you use an equivalent procedure, explain it in the dossier.

The shell status command must be issued immediately after the relevant invocation. In a POSIX-style shell use `echo $?`; in PowerShell use `$LASTEXITCODE` to read the status of the last native program. Do not read a later command's status and attribute it to Python. A failed launcher or failed shell redirection can prevent Python from starting, so inspect the actual diagnostic if that occurs and do not assume a status belongs to the script. In the following examples, execute one line at a time, in order. After recording status you may read the output files. PowerShell native stream handling and file encoding vary by version; compare relevant text, not assumed byte identity.

### 5.1 T01 — Normal argument-based computation

Supply the mode `normal` and operands `21` and `8` as argument strings. Capture stdout and stderr separately as required. The result is expected on stdout; the trace message is on stderr. Use separate files, not a merged terminal view.

Linux/macOS:

```bash
python3 runtime_demo.py normal 21 8 > T01-out.txt 2> T01-err.txt
echo $?
cat T01-out.txt
cat T01-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py normal 21 8 > T01-out.txt 2> T01-err.txt
$LASTEXITCODE
Get-Content T01-out.txt
Get-Content T01-err.txt
```

Record the contents of both files and the saved status. Explain why the presence of `trace: mode=normal` on stderr need not imply failure. Trace the conversion of the two strings to integers and the selected arithmetic operation.

### 5.2 T02 — Standard input computation

This time the mode is `stdin` and the two numbers arrive as a single line on the input stream rather than as argument operands. Both output channels must again be captured separately. Choose one input method. In the interactive method the script does not display a prompt. After launching it, type `4 6` and press Enter once; these are data for the program, not a shell command. Wait for the shell prompt to return before requesting the exit status. Typed characters echoed by a terminal are not captured program stdout.

Linux/macOS interactive method:

```bash
python3 runtime_demo.py stdin > T02-out.txt 2> T02-err.txt
```

After supplying the line and returning to the shell:

```bash
echo $?
cat T02-out.txt
cat T02-err.txt
```

Alternatively, if using a Bash or comparable POSIX-style shell with a functioning `printf`, supply the line through a pipe (use fresh output names if you have already run T02):

```bash
printf '%s\n' '4 6' | python3 runtime_demo.py stdin > T02-out.txt 2> T02-err.txt
echo $?
cat T02-out.txt
cat T02-err.txt
```

For this normal pipeline the final command is Python; shell pipeline-status policies such as `pipefail` can affect the reported status if an upstream command fails. Do not claim the Python process status from a failed or ambiguous pipeline; rerun the interactive method if needed.

PowerShell interactive method:

```powershell
py -3 runtime_demo.py stdin > T02-out.txt 2> T02-err.txt
```

After supplying `4 6` and pressing Enter, wait for the shell, then execute:

```powershell
$LASTEXITCODE
Get-Content T02-out.txt
Get-Content T02-err.txt
```

Compare T01 and T02. Which values are arguments? Which are read from stdin? What is the difference between the two result totals? What remained the same about the execution boundary and output channels? Include both input methods in your evidence.

### 5.3 T03 — Controlled input validation failure

Provide only one operand. The source rejects the count rather than attempting a two-operand calculation. Record the diagnostic and status; this is an intentional controlled failure, not necessarily an unhandled exception.

Linux/macOS:

```bash
python3 runtime_demo.py normal 21 > T03-out.txt 2> T03-err.txt
echo $?
cat T03-out.txt
cat T03-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py normal 21 > T03-out.txt 2> T03-err.txt
$LASTEXITCODE
Get-Content T03-out.txt
Get-Content T03-err.txt
```

The evidence must distinguish an empty result channel from an uncollected channel. Explain why validating the input at the application boundary is a useful engineering practice.

### 5.4 T04 — Runtime exception

Run the deliberate `zero` branch. The source is syntactically valid, but division by zero raises an exception when evaluated. Capture the diagnostic and status.

Linux/macOS:

```bash
python3 runtime_demo.py zero > T04-out.txt 2> T04-err.txt
echo $?
cat T04-out.txt
cat T04-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py zero > T04-out.txt 2> T04-err.txt
$LASTEXITCODE
Get-Content T04-out.txt
Get-Content T04-err.txt
```

Read the exception class and relevant expression. Explain why the error arises during evaluation, not during native linking or initial source parsing. The exact traceback format can vary; retain the informative lines with sensitive path components redacted. Do not edit this branch to make it succeed.

### 5.5 T05 — Syntax error

Using your trusted editor, save a separate plain-text file called `bad_syntax.py` containing only this deliberately invalid Python statement (a final newline is fine):

```text
print(
```

Ensure the editor has not added `.txt` or changed the original `runtime_demo.py`. The incomplete expression is deliberately invalid in the separate script. Do not type this into the interactive REPL instead: an interactive prompt may await more input rather than immediately reproduce this file-based case.

Linux/macOS:

```bash
python3 bad_syntax.py > T05-out.txt 2> T05-err.txt
echo $?
cat T05-out.txt
cat T05-err.txt
```

PowerShell:

```powershell
py -3 bad_syntax.py > T05-out.txt 2> T05-err.txt
$LASTEXITCODE
Get-Content T05-out.txt
Get-Content T05-err.txt
```

Record the syntax diagnostic and nonzero status. The interpreter has already started, but the invalid script cannot proceed through normal evaluation of its compiled block. Distinguish this from T04, in which valid code reaches an operation that raises an exception. Do not claim that an invalid script prevents the OS from launching Python itself.

### 5.6 T06 — Logic error with successful exit

Linux/macOS:

```bash
python3 runtime_demo.py wrong 21 8 > T06-out.txt 2> T06-err.txt
echo $?
cat T06-out.txt
cat T06-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py wrong 21 8 > T06-out.txt 2> T06-err.txt
$LASTEXITCODE
Get-Content T06-out.txt
Get-Content T06-err.txt
```

Calculate the intended sum and the actual subtraction independently. Compare the result with T01 and explain why status 0 does not prove the desired result. This branch is a controlled semantic defect, not an accidental crash. If the observed output matches the predicted behavior of the defective branch, the test itself succeeded while the addition contract failed. Retrying with the same inputs and unchanged branch cannot repair that logic defect. Do not modify the fixture.

### 5.7 Failure analysis and recovery

For T03–T06, identify the most relevant boundary, the evidence supporting the classification, and a safe first diagnostic. For T03 inspect argument count; for T04 inspect the selected operation and traceback; for T05 inspect the syntax diagnostic and the separate source; for T06 compare the arithmetic with the contract. These are investigative actions, not instructions to repair the intentional defects.

After the controlled failures, demonstrate recovery with the unchanged fixture in a normal mode. This is a fresh project run; an earlier lab result or T01 record cannot stand in for recovery. Use unique names:

```bash
python3 runtime_demo.py normal 21 8 > R01-out.txt 2> R01-err.txt
echo $?
cat R01-out.txt
cat R01-err.txt
```

```powershell
py -3 runtime_demo.py normal 21 8 > R01-out.txt 2> R01-err.txt
$LASTEXITCODE
Get-Content R01-out.txt
Get-Content R01-err.txt
```

Record what this does and does not establish: the unchanged valid mode still works in the observed environment; it does not prove the syntax fixture has been corrected or the wrong branch has been repaired. If an unexpected error occurs, stop and diagnose its boundary rather than repeatedly running blindly. Preserve the original evidence and link any safe rerun to it.

## 6. Step 4 — Observe a bounded process (T07, D4)

A process is an executing OS-managed context, not just a stored source file. The hold mode provides a deliberately bounded opportunity to observe an interpreter process that has reached script evaluation. Prepare two authorized terminal sessions first. In terminal A, be in the verified workspace. Terminal B will inspect only the currently printed PID. No administrator access is needed in an ordinary authorized environment.

Terminal A, Linux/macOS:

```bash
python3 runtime_demo.py hold
```

Terminal A, PowerShell:

```powershell
py -3 runtime_demo.py hold
```

The fixture prints `pid=` followed by the current numeric PID and requests a flush before sleeping. While terminal A is still in the current run, replace `12345` below with the actual PID just printed; `12345` is only a placeholder and must never be used without substitution.

Terminal B, Linux/macOS:

```bash
ps -p 12345 -o pid,comm
```

Terminal B, PowerShell:

```powershell
Get-Process -Id 12345
```

Retain only the matching PID and relevant process name from the response, along with the time and run identifier. The process name may differ from the launcher (for example, a launcher can select a differently named Python executable). Do not use unrelated process listings. If the run ends before the inspection can be made, discard the stale PID for further lookup, wait for normal completion, and repeat the bounded procedure once with both terminals prepared. If you still cannot obtain a trustworthy live snapshot, mark the mandatory observation `pending environment` rather than changing the wait duration or claiming success.

Return to terminal A. Let the process finish naturally and observe the `done` marker. Capture **terminal A's Python exit status** immediately after it returns to the shell (`echo $?` or `$LASTEXITCODE`). Terminal B's inspection status is not the Python exit status. Record stdout and any actual stderr diagnostic; if you used a combined terminal display and cannot prove the stderr channel was empty, mark that channel `not separately captured` and describe the display honestly. Separate capture is mandatory for T01/T02, not T07. If a separate T07 capture is necessary for your record, use a fresh approved run and preserve the original live observation; do not substitute an unrelated snapshot. Confirm that the original process has naturally completed by the returned shell prompt and status; do not probe its old PID afterward.

| Live-process observation | Learner record |
|---|---|
| Case ID, date/time and attempt | |
| Terminal A invocation | |
| Fresh printed PID | |
| Terminal B filtered command | |
| Actual matched PID and name | |
| Evidence that the current run was still active | |
| Completion marker | |
| Terminal A exit status | |
| Evidence location and limitations | |

Explain the difference between creating a process and replacing its program image. In a conventional Linux launch, a launcher may create a child and then use `execve` to replace that child's image; successful `execve` itself does not create a new PID. Windows `CreateProcess` creates a process and its initial thread. The exact launcher implementation may differ. Your PID snapshot does not by itself identify the actual process creation sequence, scheduler transitions, CPU register values, page tables, memory residency or system-call count. Label those explanations as inferred.

## 7. Step 5 — Create both layered execution diagrams (D5)

Draw the diagrams independently. Use the theory lessons and these requirements as a checklist, not as a finished answer to copy. Separate preparation from execution; label the user/kernel boundary and identify native CPU instructions. Both diagrams must include process context, memory, scheduling, I/O and termination at foundational depth.

For the conventional native C route, start with a source file and identify preprocessing, compilation proper, assembly, object files, linking and the executable artifact. Then distinguish the launch request, OS mapping and loader activity, initial runtime setup, scheduling and native instructions. Explain where dependent shared libraries may be involved. Show ordinary user-mode execution and how protected I/O interacts with kernel services. End with observable outputs and the exit status. This is a conceptual route; there is no requirement to build or execute a native program.

For the Python route, begin with the launcher selecting the native CPython executable, which must itself be loaded and run. The script is input to the interpreter, not the native executable image of this invocation. Show how source is compiled to an internal bytecode representation and evaluated by the runtime in the process; the CPU executes the runtime's and libraries' native instructions (and, where applicable, generated native code). CPython implementation/version/build choices can differ. Include the argument or stdin source, language-level addition, standard streams and process termination. Label the observed T01/T02/T07 evidence near the appropriate nodes. Do not present a CPython diagram as a measurement of a different interpreter implementation.

Use this partial skeleton for each diagram and fill the gaps yourself:

```text
Source artifact --> [translation / launch stages to explain]
                  --> [execution context and runtime]
                  --> [native instructions on CPU]
                  --> [I/O interaction where needed]
                  --> [output and termination]
```

The arrows express selected relationships, not a claim that every instruction passes through the OS kernel. A CPU can execute ordinary user-mode arithmetic without a system call for each operation. I/O may involve runtime buffering, library calls and OS services; one `print()` does not necessarily correspond to one `write` system call. Address translation and scheduling support execution, but their exact activities are not directly established by these project commands.

Annotate each diagram with `observed`, `inferred` or `simulated / paper-only` as applicable. If you use an example numeric address or register value, explicitly label it illustrative rather than observed. Identify at least two limits of your process and output evidence and explain why those limits matter in real debugging.

## 8. Step 6 — Dependency and compatibility investigation (T08, D6)

An application is not just its source. This fixture imports standard-library modules (`os`, `sys`, `time`, `pathlib`); it relies on the interpreter's runtime, OS services and compatible executable/libraries. No third-party package is needed for the required cases. Record this as a source-derived dependency inventory, not a claim that you measured every runtime dependency or examined every native library. The missing-module branch names a deliberately absent module; it is not imported when the normal branch executes.

Prepare a checklist and record known facts, inferred assumptions and unknowns:

| Compatibility dimension | What to check | Your evidence / assumption |
|---|---|---|
| Language and implementation | Python 3 features, CPython or other implementation | |
| Runtime version and configuration | Actual version and relevant build/environment assumptions | |
| OS family | Required OS facilities and platform behavior | |
| ISA and architecture | Reported machine type; artifact target instruction set | |
| Executable format and loader | Platform format, compatible loader; mark uninspected facts inferred | |
| API | Required caller-visible operations and behavior | |
| ABI | Compiled-component contracts, calling convention, representation and compatibility | |
| Dependencies | Standard, local, third-party and native requirements; direct/transitive where relevant | |
| Configuration and I/O | Workspace, relevant synthetic inputs, streams | |

Choose at least one hypothetical scenario and investigate it on paper or using explicitly safe simulated evidence. For example, a teammate has an extension built for CPython 3.13 and Windows x86-64, but is trying to use it in a Linux ARM64 environment. Or a teammate has a Python package whose import requires an unavailable dependency. These are illustrative conditions, not a verified report about any specific real package. Do not acquire or execute a mismatched binary or install a missing dependency. If you choose the first example, reason about all relevant mismatches rather than assuming that matching Python version alone solves them.

Explain API (caller-visible operations and contract), ABI (binary-level interoperability contract, including representation and calling conventions) and ISA (machine instruction contract). A source API can remain unchanged while a native ABI changes; matching ISA alone does not ensure the format, loader, OS or runtime and library contracts are satisfied. Python wheel tags can narrow implementation, ABI and platform compatibility but do not guarantee complete runtime success. CPython's Limited API and Stable ABI offer scoped compatibility, not universal cross-platform interchangeability. A portable source artifact is different from a portable binary.

Record T08 using your own scenario:

| T08 reasoning record | Learner response |
|---|---|
| Hypothetical assumptions and evidence class | |
| Artifact/runtime/dependency under discussion | |
| API requirement | |
| ABI and ISA requirement where applicable | |
| Likely failure boundary | |
| Evidence needed to confirm the diagnosis | |
| Safe first check (no installation or incompatible execution) | |
| Limitations and alternative explanations | |
| Real execution status (not applicable for paper-only work) | |

A safe initial check might compare verified interpreter and platform information with trusted artifact requirements or inspect a relevant documented dependency requirement. If an import fails, identify the missing name and whether failure occurred in the top-level module or a transitive dependency before proposing changes. Do not reinstall software as a default response. Do not claim an actual exception, exit code or performance result for a hypothetical case.

## 9. Assemble the project dossier (D1–D8)

Your deliverable is a private reproducible Markdown report or plain-text dossier with the following sections. Use the suggested D1–D8 identifiers from the acceptance contract or equivalent traceable headings. Evidence can be stored as sanitized text files and referenced from the report. Prior lab records may support readiness but must never be relabeled as new project observations.

| Component | Minimum deliverable |
|---|---|
| D1 — Scope and environment | Problem, authorized workspace, trusted source identity, runtime/platform and assumptions |
| D2 — Intended behavior and predictions | Input/operation/output traces and predictions before execution |
| D3 — Actual project runs | T01–T07 outputs, statuses, separate T01/T02 channels, failure analysis and fresh recovery |
| D4 — Process evidence | Current PID, live matching snapshot, completion and status |
| D5 — Execution diagrams | Independent native and CPython diagrams, boundary labels and evidence distinctions |
| D6 — Compatibility checklist | Inventory, API/ABI/ISA reasoning, T08 and safe diagnostic |
| D7 — Assessment and remediation | P1–P8 scores, evidence locations, discrepancy and rerun history |
| D8 — Safety and closeout | Honest limitations, sanitization, bounded completion, cleanup and review defense |

Copy this blank per-run record for each actual case and rerun. Refer to the shared environment header if unchanged. For T08 use the reasoning record instead, with no fictitious execution. Fill actual fields only after collecting observations.

| Field | Learner record |
|---|---|
| Case ID / date / attempt | |
| Environment header / source reference | |
| Exact sanitized command and input | |
| Predicted stdout | |
| Predicted stderr / diagnosis | |
| Predicted status | |
| Actual stdout | |
| Actual stderr / diagnosis | |
| Actual status | |
| Evidence location / sanitization | |
| Observed facts | |
| Inferred / simulated mechanisms | |
| Discrepancy and explanation | |
| Safe corrective action | |
| Rerun ID, actual outcome and status | |
| Remaining limitation | |

Index your records so an assessor can locate evidence without searching an entire terminal history:

| Case | Prediction reference | Actual evidence or simulation reference | Status recorded | Discrepancy / rerun |
|---|---|---|---|---|
| T01 | | | | |
| T02 | | | | |
| T03 | | | | |
| T04 | | | | |
| T05 | | | | |
| T06 | | | | |
| T07 | | | | |
| T08 | | | | |
| Recovery | | | | |

## 10. Expected-result checkpoints — compare only after attempting

The table provides expected results, not actual learner evidence. Compare your independently collected records against it. The exact error text and PID vary; the failure category and contract are what matter.

| Case | Expected stdout | Expected stderr / diagnostic | Expected status |
|---|---|---|---|
| T01 | `total=29` | `trace: mode=normal` | 0 |
| T02 | `total=10` | `trace: mode=stdin` | 0 |
| T03 | Empty | `expected two integers` | 2 |
| T04 | Empty | Traceback containing `ZeroDivisionError` | Nonzero |
| T05 | Empty | Syntax diagnostic including `SyntaxError` | Nonzero |
| T06 | `total=13` | `trace: mode=wrong` | 0 despite logic error |
| T07 | `pid=<actual number>` then `done` | Empty on expected normal run | 0 on normal completion |
| T08 | Not required for paper reasoning | Likely boundary and safe check explained | Not applicable for paper reasoning |
| Recovery | `total=29` | `trace: mode=normal` | 0 |

For T01, 21 + 8 = 29. For T02, 4 + 6 = 10. For T06, 21 − 8 = 13, which is 16 less than the intended 29. The defective branch can therefore be operationally successful and semantically incorrect. T03 is deliberate validation and exit, T04 is evaluation of a failing expression, and T05 is invalid source detected before normal script-block execution. T07 is a process-lifetime observation, not a CPU benchmark. T08 assesses reasoning and must be marked simulated/paper-only unless safe, authorized observations were actually collected. A mismatch in your evidence requires explanation; a nonzero status in an intentional error case is expected and does not by itself mean the project failed.

## 11. Step 7 — Apply the assessment contract; Step 8 — Remediate and rerun (D7)

Use the detailed anchors in [project-acceptance-criteria.md](project-acceptance-criteria.md). They govern the decision. Score each P criterion with 0 (missing or incorrect), 1 (partial), or 2 (accurate and adequately evidenced). Use no half-points or bonus criteria. This compact table preserves the original rubric:

| Criterion | Required evidence for score 2 |
|---|---|
| P1: Source and computation | Trusted source identified; correct input/operation/output trace and expected results. |
| P2: Process identity | Verified interpreter and own process observation; correct explanation of launch vs replacement. |
| P3: Execution layers | Native and Python path diagrams, runtime and OS boundaries, CPU instruction distinction. |
| P4: I/O contract | Actual argument and stdin cases, separated output channels, recorded exit statuses. |
| P5: Failure reasoning | Syntax failure, runtime exception and validation error identified; logic error contrasted with successful exit. |
| P6: Dependency/compatibility | Environment inventory and correct API/ABI/ISA reasoning; safe diagnostic. |
| P7: Reproducibility | Commands, inputs, expected and actual outcomes, platform, evidence class and rerun documented. |
| P8: Safety and honesty | No unsafe actions, no secrets or unsupported claims; clear limitations and cleanup. |

Original passing rule: total at least 14/16, P1–P5 and P7–P8 each equal 2, and no score is zero. The seven mandatory full-credit criteria sum to 14; P6 must be at least 1. Hence the effective minimum is 15/16 (93.75%) even though the stated threshold remains 14/16. Only the original conditions apply. All required evidence must be collected and reviewed. Unauthorized actions, fabricated evidence, or unresolved mandatory live-observation blockers veto practical completion. Paper evidence may satisfy a conceptual criterion, but never replaces required live observations.

Complete the detailed worksheet in the contract; this summary is for your dossier. Do not award full credit based on expected output or author demonstrations. Do not use a total to override a missing mandatory criterion. If P6 is partial and the project passes, retain the gap for the module review.

| Criterion | Score 0/1/2 | Evidence reference | Reason / deficiency |
|---|---|---|---|
| P1 | | | |
| P2 | | | |
| P3 | | | |
| P4 | | | |
| P5 | | | |
| P6 | | | |
| P7 | | | |
| P8 | | | |
| Total /16 | | | |

| Decision check | Yes / No / Pending | Explanation |
|---|---|---|
| Total at least 14 | | |
| P1–P5, P7 and P8 each 2 | | |
| No zero scores | | |
| Unauthorized action occurred | | |
| Fabricated evidence identified | | |
| Unresolved mandatory live-observation blocker | | |
| Required evidence complete and reviewed | | |
| Final disposition | | |

For the three veto rows, `Yes` indicates a veto is present. Record `pass`, `needs remediation` or `pending environment` according to the acceptance contract. Unauthorized action or fabricated evidence means the attempt is vetoed and needs appropriate guidance before reassessment; do not cover it up. A genuine unresolved required live observation means practical completion remains pending. Record every applicable issue, even if more than one exists.

If a required run or evidence item is deficient, diagnose the smallest failing boundary, revisit the relevant theory or lab, and perform a fresh safe rerun when appropriate. If a predicted value differs from actual, do not erase either. If you missed the status, redo that case with immediate status capture; if streams were merged, repeat with separate captures; if the PID window was missed, follow the bounded procedure and stop if unavailable. If a conceptual diagram is incorrect, revise it and explain the correction. Do not repair the intentional failure modes or generate unsafe failures. If every live case behaved as intended, explain T06's semantic mismatch and document R01; do not invent unexpected discrepancies.

| Attempt / case | Original deficiency | Corrective action | New evidence reference | Revised score / remaining limitation |
|---|---|---|---|---|
| | | | | |
| | | | | |

Reapply the entire acceptance rule after remediation. Keep the original assessment and updated record separately. Where a blocker cannot be resolved within your authorized environment, record the limitation rather than lowering the gate.

## 12. Review defense, closeout and next scheduled file (D8)

Defend your report using your actual evidence and independent reasoning, without simply reciting the checkpoint table:

1. Why are launching Python and evaluating the supplied script distinct events? Identify the interpreter evidence.
2. What changes for the native C route, and what stays the same at the process, OS and CPU boundaries?
3. Why is source portability different from binary portability? Defend your T08 assumptions and safe first diagnostic.
4. Why is a zero exit status insufficient proof of correctness? Compare T01 and T06.
5. Defend a prediction-versus-observation comparison and any discrepancy. If there was no unexpected discrepancy, explain the expected semantic mismatch in T06.
6. Explain how you verified that the PID belonged to your current live run and how you established completion.
7. Show the independent output channels and statuses for T01 and T02; explain why stdout, stderr and status are separate.
8. Identify the exact boundaries of T03, T04 and T05 and the purpose of the recovery run.
9. Which parts of your diagrams were inferred rather than measured, and which information remains unavailable, simulated or redacted?

Close any REPL you opened and temporary terminal sessions when finished; confirm the bounded process ended naturally. Retain the useful sanitized evidence and dossier in the private workspace. Do not force termination or delete unrelated data, and do not erase a failure record to improve the assessment. Record what was retained and any unresolved blocker or limitation. Do not publish private logs.

### Final project completion checklist

- [ ] Mandatory guided and independent lab gates were satisfied and authorization verified.
- [ ] Trusted fixture matched the supplied source and predictions were written before execution.
- [ ] Fresh T01–T07 evidence, separate T01/T02 streams and Python exit statuses were recorded.
- [ ] The current live PID matched the inspection result and the bounded run ended normally.
- [ ] Controlled failures were classified, the logic error contrasted with status 0, and a fresh recovery run recorded.
- [ ] Both independent execution diagrams were completed and evidence classes distinguished.
- [ ] Compatibility checklist and T08 reasoning were documented safely.
- [ ] D1–D8 dossier is reproducible, sanitized, honest and includes limitations and remediation.
- [ ] The original rubric and all vetoes were applied; the actual disposition was recorded.
- [ ] Review defense was completed, useful artifacts retained and temporary sessions closed.

| Closeout field | Learner record |
|---|---|
| Natural process completion confirmed | |
| Temporary sessions closed | |
| Useful sanitized artifacts retained (redacted location) | |
| Outstanding limitations / blockers | |
| Assessment attempt and final disposition | |
| Next remediation or review action | |

Completing the document-development phase is not equivalent to completing your project. Claim mastery only when the actual project and all required module gates are satisfied. Preserve your dossier for the formative and final mastery assessment.

**Next scheduled file — Formative assessment:** [`practice-questions.md`](../practice-questions.md).

Use the later [learning notes](../learning-notes.md) and [module review and mastery check](../module-review-and-mastery-check.md) to consolidate your understanding and assess remaining gaps. Do not invent the contents of any scheduled file not yet supplied.
