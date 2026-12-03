# Laboratory orientation — Programs, Languages and Runtime Foundations

| Field | Designation |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `01-Computer & Digital Foundation/` |
| Parent category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current file | `Labs/README.md` |
| Learning phase | Laboratory orientation and readiness |
| Level | Foundational |
| Version | v1.0 |

## 1. Purpose and learning outcomes

You have studied the difference between a program stored as a file and a running computation. The laboratory phase connects those mental models to real, small, repeatable observations on an authorized computer. You will follow a trusted Python program from source text to a running interpreter process, observe its input and output, and explain its completion or failure.

This README is the entry point for practical work. Its purpose is to prepare the environment, understand the two laboratory phases and establish an evidence protocol. It is not the guided lab, the independent lab or the final project. Complete its readiness check before proceeding.

By the end of orientation, you should be able to:

- Explain what the labs demonstrate and what they cannot directly prove.
- Identify the approved workspace, operating system, shell and Python launcher.
- Prepare the supplied program without modifying its intended behavior.
- Identify a safe way to observe only your own short-lived process.
- Predict the separate standard output, standard error and exit status of a simple run.
- Prepare a blank evidence record that separates prediction, observation, inference and simulation.
- Explain the different purposes and completion gates of guided and independent work.
- Recognize when to stop, record a blocker and revisit prerequisite material.

The aim is systems reasoning, not proficiency in writing Python, building interpreters, reverse engineering binaries or measuring hardware performance.

## 2. Laboratory navigation and sequence

The original laboratory directory is:

```text
Labs/
├── 01-trace-a-provided-program-from-file-to-process-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

The filenames and directory structure are unchanged. Read in the following learning order, not alphabetical order.

| Order | Document | Purpose | Evidence expected |
|---:|---|---|---|
| 1 | `README.md` (this file) | Orientation, safety and readiness | Environment readiness record, prepared fixture and blank evidence template |
| 2 | [01-trace-a-provided-program-from-file-to-process-guided-lab.md](01-trace-a-provided-program-from-file-to-process-guided-lab.md) | Learn the observation procedure with guidance | Guided predictions, observations, diagrams, failure diagnosis and recovery |
| 3 | [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md) | Apply the procedure with changed inputs and less guidance | Independent evidence, trace, explanation and reflection |

Return to the [module README](../README.md) for the complete learning sequence. After laboratory gates are satisfied, use the [project orientation](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) before attempting the project. A navigation link describes an original curriculum path; if the corresponding document has not yet been supplied, wait for that document rather than inventing its requirements.

The distinction between phases matters: guided success shows that you can follow a method; independent success shows that you can transfer the method to a different case. Neither is automatically a completed project or final module mastery.

## 3. Prerequisites and readiness diagnostic

The laboratory phase follows all fourteen theoretical lessons. Use these checkpoints to identify gaps, not to claim mastery by reading alone.

| Knowledge needed | Revisit if uncertain |
|---|---|
| Program, data, instructions, native machine code | [Lesson 01](../01-programs-data-and-instructions-mental-model.md), [Lesson 02](../02-high-level-languages-assembly-and-machine-language.md) |
| Translation, build artifacts, linking, loading | [Lesson 03](../03-source-code-compiler-assembler-and-interpreter.md), [Lesson 04](../04-compilation-linking-and-loading-overview.md), [Lesson 05](../05-executables-object-files-and-shared-libraries.md) |
| Runtime, bytecode and interpreter invocation | [Lesson 06](../06-runtime-virtual-machines-bytecode-and-jit-intuition.md), [Lesson 07](../07-python-interpreter-and-repl-orientation.md) |
| Process identity, scheduling, frames | [Lesson 08](../08-what-happens-when-a-program-starts.md), [Lesson 09](../09-function-calls-stack-frames-and-return-address-intuition.md) |
| Arguments, environment, streams and status | [Lesson 10](../10-arguments-environment-and-standard-streams.md) |
| Dependencies, errors and compatibility | [Lesson 11](../11-application-dependencies-and-runtime-compatibility.md), [Lesson 12](../12-syntax-errors-runtime-errors-and-system-errors.md), [Lesson 14](../14-api-abi-and-binary-compatibility-fundamentals.md) |
| Integrated execution trace and evidence classification | [Lesson 13](../13-tracing-source-to-operating-system-to-cpu.md) |

Recall upstream modules on CPU organization, memory, operating-system processes and memory management, filesystems, and shell fundamentals (modules 04, 05, 08, 09, 10 and 11 of the parent stage). You should already know how to save a plain-text file, navigate to a known private directory and distinguish a shell prompt from Python's interactive prompt.

Answer these questions before opening the guided lab:

1. Is a saved `.py` file itself a process? What changes when the interpreter starts?
2. Which component evaluates Python source, and what instructions does the physical CPU execute?
3. What distinguishes an argument string from a line read from stdin?
4. Can a correct program write a diagnostic message to stderr and still exit successfully?
5. Why can an incorrect arithmetic result have exit status zero?
6. Why is a PID a temporary identifier rather than permanent proof of identity?
7. Can the output of `print()` prove how many system calls occurred?
8. Why must a deliberately missing file be confirmed absent instead of deleting an existing file?

**Self-check:** A file is stored data, whereas a process is an executing context. Python's implementation evaluates the script; the processor executes native instructions. Arguments are supplied at invocation; stdin is a stream. Stderr and status are separate, and status does not prove semantic correctness. PIDs can be reused. Buffered output does not reveal exact kernel call counts. Deleting files to manufacture a test condition is unsafe and unnecessary. If these explanations are unfamiliar, revisit the corresponding lesson before practical work.

## 4. Practical scope and safety agreement

### 4.1 Required tools

| Required resource | Why it is needed |
|---|---|
| Authorized local desktop or laptop, ordinary non-administrator account | Execute trusted local code and inspect your own process |
| Dedicated private workspace from module 00 | Separate learning artifacts from unrelated data |
| Existing plain-text editor | Inspect and save the fixture |
| Existing Python 3 interpreter | Execute the trusted program |
| Local terminal and shell | Invoke the program and capture its status |
| A second terminal on the same local execution environment | Observe the known PID while the first terminal runs the bounded wait |
| Existing process inspection command (`ps` or `Get-Process`) | Capture a narrowly scoped process snapshot |
| Private notes or Markdown editor | Record predictions, observations and limitations |

No compiler, GPU, cloud service, paid API, external packages, downloads or administrator privileges are required. Use the approved environment established earlier in the curriculum. A notebook or browser sandbox may not expose normal shell or process observation facilities; do not assume that it satisfies the live-process requirement.

### 4.2 Non-negotiable boundaries

- Execute only the supplied, inspected source and trusted helpers. Do not run arbitrary downloaded executables or pasted commands that you do not understand.
- Work only in your authorized private directory. Do not use system directories, shared production folders, real customer data or confidential inputs.
- Do not install packages or change global PATH, shell profiles, registry, permissions, security software or system settings to satisfy a lab.
- Do not print the full environment, credentials, real tokens, unrelated paths or other users' process details. Use synthetic values and redact private path prefixes in retained notes.
- Observe only the PID emitted by the currently running trusted fixture. Do not scan all processes, inspect unrelated process memory or force termination.
- Do not create resource exhaustion, permission failures, deliberate native ABI mismatches or uncontrolled loops. The approved failure cases are small and intentional.
- Before writing a file or redirecting output, confirm the target is a new disposable lab file or an explicitly approved existing lab artifact. Redirection with `>` can overwrite content.
- If the environment is unauthorized, stop practical activity. If an approved interpreter or observation tool is unavailable, record the relevant practical gate as pending. Do not work around access controls.

The workspace is an organizational boundary, not a security sandbox enforced by the operating system. The script still runs with your account's permissions. Safety comes from authorization, trusted code and limited operations.

## 5. Prepare the workspace and verify the launcher

### 5.1 Select the working directory

Using the existing file manager or previously learned shell commands, create a fresh private subdirectory under your approved learning workspace, for example `module12-runtime-labs`. Do not add learner-generated artifacts to the curriculum tree. If the suggested folder already exists, choose a new unused name or verify that all reused files belong to this exercise; do not delete old files to make room.

Navigate to that folder in the shell. Check the current directory locally with `pwd` on Linux/macOS or `Get-Location` in PowerShell. Record only a sanitized representation such as `[private-workspace]/module12-runtime-labs`. Use the same execution environment for both terminals; a Windows host and a WSL session are not interchangeable PID environments.

### 5.2 Verify the interpreter

Choose one supported launcher and retain it for the entire lab. These examples are commands, not shell prompts. Do not enter them at `>>>`.

| Check | Linux/macOS shell | Windows PowerShell |
|---|---|---|
| Version | `python3 --version` | `py -3 --version` |
| Interpreter identity | `python3 -c "import sys; print(sys.executable)"` | `py -3 -c "import sys; print(sys.executable)"` |
| Implementation | `python3 -c "import sys; print(sys.implementation.name)"` | `py -3 -c "import sys; print(sys.implementation.name)"` |
| OS family and machine architecture | `python3 -c "import platform; print(platform.system(), platform.machine())"` | `py -3 -c "import platform; print(platform.system(), platform.machine())"` |

Use `python` or another already-approved Python 3 launcher if the example launcher is not available. Substitute the whole launcher consistently in all later commands. On Windows, `py -3` is an example when the Python launcher is installed; it is not guaranteed to exist. If a command opens an installation prompt, cancel it rather than installing software for this lab.

Confirm the version output identifies Python 3, the executable is the expected trusted interpreter, and the implementation is recorded. CPython is the lesson reference implementation; do not label another implementation as CPython. `platform.machine()` reports the machine type as seen by the environment; it is not a comprehensive audit of hardware or binary compatibility. Keep the full path private and record a sanitized version. If `sys.executable` is unavailable or empty, note that limitation and resolve interpreter identity using approved tooling before claiming readiness.

No particular minor release is mandated. Record the actual one. Traceback formatting, stream encoding and other details may vary by runtime version and shell.

### 5.3 Empty environment readiness record

Copy this into your private notes and fill it only with actual information.

| Field | Learner record |
|---|---|
| Date and case/session identifier | |
| Authorization confirmed | |
| Sanitized workspace path | |
| OS family and architecture | |
| Shell and version (if known) | |
| Verified Python launcher | |
| Python implementation and version | |
| Sanitized interpreter executable | |
| Two local terminals available | |
| Appropriate PID inspection tool available | |
| Fixture prepared and inspected | |
| Blank evidence template prepared | |
| Blockers and next safe action | |

## 6. Prepare the trusted shared fixture

The fixture is a small, supplied program, not a production CLI. A fixture is a controlled input artifact used repeatedly during learning or testing. By keeping the program unchanged, you can compare results across different inputs and avoid confusing code changes with environment differences.

Save the following exact source as `runtime_demo.py` using the existing plain-text editor inside the private workspace. If you already have the fixture from lessons 08–13, compare its text with this version and use the unchanged version. Do not overwrite a different file. Do not copy the Markdown fence markers into the Python file. Ensure the extension is `.py`, not `.py.txt`.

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

Read the complete program before launching it. You do not need to be able to write it from memory.

| Element | Meaning in this fixture |
|---|---|
| `import` | Make module services available; the deliberate missing import is a failure experiment |
| `sys.argv` | Argument strings supplied to the interpreter's script |
| `mode` and `if/elif/else` | Select one execution path |
| `sys.stdin.readline().split()` | Read a line from standard input and split it into tokens |
| `map(int, values)` | Convert the two tokens to integers, or raise a conversion exception |
| `print(...)` | Write to stdout by default or to the explicitly selected stderr |
| `sys.exit(2)` | Request termination with status 2 for invalid input |
| `os.getpid()` | Return the current process identifier |
| `time.sleep(15)` | Suspend execution of the calling thread for a requested fifteen-second interval |
| `flush=True` | Request flushing of the Python stream after printing the PID; not a durability guarantee |
| `Path(...).read_text(...)` | Attempt to read the named file in the current directory |
| `os.environ.get(...)` | Read one named configuration key, with a fallback if absent |

The default mode is `normal`, but a successful addition still requires two numeric arguments after the mode. Supply the mode explicitly throughout the labs. `wrong` deliberately subtracts instead of adding. It is not a defect to repair in the fixture; it is an experiment that separates successful execution from correct computation.

### 6.1 Which modes are used?

| Mode | Learning purpose | Boundary |
|---|---|---|
| `normal` | Argument-based success or controlled validation failure | Application input/output |
| `stdin` | Stream-based input | Runtime I/O |
| `hold` | Own-process observation | Process lifecycle |
| `zero` | Deliberate arithmetic exception | Runtime failure |
| `wrong` | Deliberately incorrect arithmetic result | Logic correctness |
| `missing` | Optional import failure | Dependency resolution |
| `file` | Optional missing-file failure | OS-backed file access |
| `env` | Optional synthetic child configuration | Process environment |

The guided lab specifies the actual order of runs. Do not execute all modes during this orientation. For `stdin`, the program waits for a line (or end of input); it does not print an input prompt. For `hold`, prepare the second terminal before launching it. The requested sleep is bounded; actual elapsed time can be longer due to scheduling. Let the process finish normally.

Before the optional `file` case, verify locally that `runtime_demo_absent_9f4a.txt` does not exist in the chosen workspace. If it exists or its status is uncertain, skip the optional case or use a fresh authorized workspace; never delete an existing file to force failure. Before the optional `missing` case, use the approved missing-module preflight from lesson 11; if that name is discoverable or the check is inconclusive, do not import it or change the installation. Record the optional case as skipped. For the syntax experiment later, the guided lab uses a separate disposable `bad_syntax.py` containing only `print(`. Do not replace the valid fixture.

### 6.2 Optional environment helper

The independent lab may use a synthetic environment key. Prepare this helper only if needed. Save it as `demo_env.py` in the same private directory, preserving the original source.

```python
import os
import subprocess
import sys

child_env = os.environ.copy()
child_env["RUNTIME_DEMO_MODE"] = "training"
subprocess.run([sys.executable, "runtime_demo.py", "env"],
               env=child_env, check=True)
```

This makes a copy of the process environment, changes only one synthetic key in the copy, and passes it to a child process using the same interpreter executable. It does not change the parent's environment or persistent settings. Do not display the environment copy. The expected child output is `training`; this is a prediction until observed. Run the helper only from the directory containing the inspected fixture. If the helper cannot run, the optional environment sub-activity may be explained on paper and explicitly labeled as such.

## 7. Command reference and orientation smoke check

The commands below are a reference for later lab use. The only execution exercise required for this README is the readiness smoke check in section 7.2; full guided evidence belongs in the next document. Run commands one at a time, and use your verified launcher rather than blindly copying a different one.

### 7.1 Platform equivalence reference

| Operation | Linux/macOS shell | Windows PowerShell |
|---|---|---|
| Normal invocation | `python3 runtime_demo.py normal 7 5` | `py -3 runtime_demo.py normal 7 5` |
| Immediately read native exit status | `echo $?` | `$LASTEXITCODE` |
| Redirect channels separately | `python3 runtime_demo.py normal 7 5 > out.txt 2> err.txt` | `py -3 runtime_demo.py normal 7 5 > out.txt 2> err.txt` |
| Inspect own captured files | `cat out.txt err.txt` | `Get-Content out.txt, err.txt` |
| Run bounded process | `python3 runtime_demo.py hold` | `py -3 runtime_demo.py hold` |
| Inspect the current fixture PID | `ps -p 12345 -o pid,comm` | `Get-Process -Id 12345` |
| Optional environment helper | `python3 demo_env.py` | `py -3 demo_env.py` |

`12345` is a placeholder, not a target. Replace it only with the actual PID printed by your currently running fixture, while it is still within its observation window. If the fixture has already exited or identity is uncertain, do not query that stale PID. During the guided lab, repeat the bounded run once if needed and mark unresolved observation as pending. The process name may differ from the script name because it is the interpreter that is running. The snapshot cannot establish exact instructions, memory mappings or system calls.

Read the program's exit status immediately in the same shell, before running other commands (including file inspection). Bash `$?` is the preceding command's status; PowerShell `$LASTEXITCODE` records the last native program's exit code. A missing launcher is not a script failure, so do not attribute its shell status to Python. PowerShell versions handle native redirection differently; compare the meaning of text, not raw bytes. Do not substitute PowerShell syntax into Bash or vice versa.

### 7.2 Readiness smoke check — not the guided lab

After confirming authorization, the directory, launcher and source, predict the result of one normal run. Use `normal 7 5` as shown in the command reference. The intended calculation is 7 + 5 = 12. The expected stdout is `total=12`, the expected stderr is `trace: mode=normal`, and the expected status is 0. When both streams go to one terminal, their relative display order can vary; a combined terminal display does not independently verify stream routing.

Run the normal invocation once, then immediately read the status. Record the observed combined terminal text and actual status in the readiness record or a separate orientation note. Mark separate channel capture as not yet performed if you did not redirect. If the expected result is not produced, stop and identify whether the launcher, path, source or input is responsible before proceeding. Do not edit the fixture to conceal a discrepancy. A successful smoke check demonstrates readiness to begin the lab; it does not satisfy the guided lab's required independent stream capture, live PID observation or failure diagnosis.

If Python is unavailable, perform the prediction on paper, label it simulated and mark practical readiness pending. A predicted 12 is not evidence that a program ran.

## 8. Evidence protocol — how to record what you learn

An engineering observation is a result actually obtained from an authorized run. A prediction is a result you expect before the run. An inference is an explanation supported by observations and a technical model; it is not a direct measurement of the mechanism. A simulation or paper exercise illustrates behavior without obtaining that behavior from the real execution environment.

| Claim | Evidence class | Reason |
|---|---|---|
| “I expect the total to be 12.” | Prediction | Arithmetic and source reasoning before execution |
| “My run printed `total=12`.” | Observation, only if actually captured | Terminal or output file evidence |
| “The process used native instructions to evaluate the addition.” | Inference | Established runtime and CPU model; instructions not directly recorded |
| “The program might fail if a library is absent.” | Simulation or hypothetical analysis | No such failure has necessarily occurred |
| “The CPU executed exactly 25 instructions.” | Unsupported unless separately measured | Neither the output nor a PID establishes an instruction count |

Keep the four evidence classes separate. A conceptual diagram may contain inferred layers and directly observed labels; annotate each accordingly.

### 8.1 Blank per-run evidence record

Copy this template for each guided, independent or project case. Leave actual fields empty until execution. Record failures too. Store only sanitized evidence.

| Field | Learner record |
|---|---|
| Case ID and phase | |
| Date | |
| OS family and architecture | |
| Verified interpreter and version | |
| Sanitized working directory | |
| Fixture version or hash (optional) | |
| Exact command (redact private path prefixes) | |
| Synthetic input | |
| Predicted stdout | |
| Predicted stderr / error category | |
| Predicted exit status | |
| Actual stdout | |
| Actual stderr / diagnostic category | |
| Actual exit status | |
| Own PID and observed process name (if applicable) | |
| Directly observed claims and evidence location | |
| Inferred claims and reasoning | |
| Simulated/paper-only claims (if applicable) | |
| Discrepancy and explanation | |
| Corrective action (if needed) | |
| Rerun result and status | |
| Gate status and remaining limitation | |

Use `empty` only when a separately observed stream is truly empty. Use `not captured`, `not run`, `not applicable` or `pending environment` where appropriate; they mean different things. A traceback can contain absolute paths: retain the exception class, relevant synthetic filename and useful lines while redacting personal prefixes. Do not fabricate a PID, status, traceback or output. If a rerun differs, retain both records instead of replacing the earlier one.

### 8.2 Layered diagram conventions

Use a simple conceptual diagram in the next two labs. This scaffold is a notation guide, not the final independent diagram.

```text
Source file (trusted text)
        |
        v
Launcher and OS process context
        |
        v
Python implementation / language evaluation
        |
        v
Native CPU execution within the process
        |
        | as required: OS-backed I/O and other services
        v
Observable streams and completion status
```

The kernel manages process resources, memory and scheduling; ordinary user-mode computation does not invoke the kernel for each arithmetic operation. The diagram is a simplified dependency and execution model, not a literal timestamped trace. In the guided and independent labs, mark which parts were observed and which were inferred. Compare it with the native build route from lesson 04; no compiler is required for that paper comparison.

## 9. Laboratory phase gates and deliverables

### 9.1 Guided laboratory

Use the guided lab's own step-by-step instructions. It teaches source inspection, prediction, actual invocation, separate channel capture, stdin comparison, PID observation, controlled failure diagnosis, recovery, and native-versus-Python diagrams.

Required evidence includes the prediction/observation table, separate captured streams and status, live own-process observation, annotated execution paths, at least one failure diagnosis and recovery note. The guide requires its specified validation, division-by-zero and syntax-error cases; optional missing-module and absent-file cases depend on safe preconditions. The normal result and error classifications must be correct, scope safe, uncertainty explicit and mandatory steps evidenced.

### 9.2 Independent laboratory

Use the same fixture with changed synthetic inputs specified in the independent lab. Make predictions before looking at its self-check results. Produce a new evidence table, repeat the live PID observation, create an independent trace, classify failures and compare observed outcomes with predictions. Explain the environment inheritance sub-activity using actual evidence or explicitly paper-only reasoning as allowed by that lab.

The independent gate requires you to explain discrepancies, reproduce at least one normal and one failure case without guidance, repeat the required process observation, and maintain the no-secrets/no-system-changes boundary. Copying the guided evidence is not independent performance.

### 9.3 Status meanings

| Status | Meaning |
|---|---|
| `pass` | Required activity demonstrated correctly and safely with adequate evidence |
| `needs remediation` | A conceptual error, incorrect procedure or unresolved discrepancy requires further work |
| `pending environment` | A required real observation or tool is unavailable; no completion claim |
| `not applicable` | A specifically optional or inapplicable item is identified and its reason recorded |

A paper exercise can demonstrate conceptual understanding but cannot substitute for required live PID, stream or process-status observations. Do not treat an environment blocker as proof of failed theory. Do not continue to project execution with an unresolved mandatory lab gate.

## 10. Troubleshooting and stop conditions

| Symptom | First safe check | Action boundary |
|---|---|---|
| Python command unavailable | Verify the approved launcher from lesson 07 | Do not install or change PATH; mark pending if unavailable |
| Prompt is `>>>` | Recognize the Python REPL | Exit normally with `quit()` before issuing shell commands |
| Cannot open `runtime_demo.py` | Verify directory and filename in the private workspace | Do not search unrelated directories |
| Unexpected traceback in smoke check | Compare source, command and input with the provided fixture | Preserve the evidence; do not silently edit the program |
| Output file already exists | Check its identity and intended ownership | Choose fresh lab filenames rather than overwriting unknown data |
| PID observation window missed | Confirm the original run finished | Rerun once during the actual lab; never inspect a stale or guessed PID |
| `stdin` mode appears to wait | Recognize that no prompt is printed | Enter only the specified synthetic line and press Enter |
| Status was not captured immediately | Identify that the recorded status may be stale | Repeat the same authorized case and capture immediately |
| Optional absent resource is present | Recognize that the failure precondition is not met | Skip; do not delete files or uninstall packages |
| No permitted local process inspection | Document the restriction | Paper trace is allowed; live observation stays pending |

If a command requests elevated privileges or access outside the workspace, stop. If unexpected behavior remains unresolved, record the exact case, sanitized diagnostic, what you checked and the safe next step. Seek approved guidance rather than weakening controls.

## 11. Orientation completion and handoff

Complete this checklist before opening the guided lab. It assesses preparation, not the entire laboratory phase.

- [ ] I can distinguish source file, interpreter, process, runtime, CPU and OS services.
- [ ] I can explain the purpose and boundaries of both lab phases.
- [ ] My local execution environment and private workspace are authorized.
- [ ] I verified the Python 3 launcher, implementation, version and executable identity.
- [ ] I saved or verified the exact shared fixture and inspected its code.
- [ ] I understand the permitted failure cases and optional resource preconditions.
- [ ] I can identify the appropriate PID-filtered tool and have two local terminals available.
- [ ] I prepared a blank per-run evidence record and know how to redact sensitive information.
- [ ] I predicted and performed the readiness smoke check, or recorded the precise blocker.
- [ ] I can explain the difference between observed, inferred and simulated claims.
- [ ] I have not changed system settings, installed packages or accessed unrelated resources.

Record your orientation disposition as `pass` if all applicable readiness requirements are demonstrated, `needs remediation` if understanding or procedure is incomplete, or `pending environment` if required tools or authorization are unavailable. If the environment itself is unauthorized, perform no practical actions. When ready, proceed to the next scheduled document; otherwise revisit the matching prerequisite or resolve the blocker through approved guidance.

**Next scheduled file — Guided laboratory:** [01-trace-a-provided-program-from-file-to-process-guided-lab.md](01-trace-a-provided-program-from-file-to-process-guided-lab.md)

Do not count orientation as completed guided or independent lab evidence. Keep the fixture unchanged and retain your sanitized readiness record for the next phase.
