# Module review and mastery check — Programs, Languages and Runtime Foundations

## 1. Purpose, scope and readiness

| Curriculum identity | Designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| File | `module-review-and-mastery-check.md` |
| Learning phase | Final module review and mastery assessment |
| Technical depth | Foundational, integrated systems reasoning |

This is the final learner assessment document. Its purpose is to establish whether you can explain a program's lifecycle, safely observe it, distinguish evidence from inference, and diagnose a changed scenario. It is not another theoretical lesson, a replacement for the laboratories, or an examination of your ability to write a compiler or a production application.

**A complete curriculum is not the same as a completed learning journey.** A file's presence, an author's test results, a copied command, a correct prediction or a successful exit status is not evidence that you personally achieved every objective. Only assess your own demonstrated understanding and actual authorized observations.

Before beginning, revisit the [module README](README.md) and its learning objectives. Retrieve your fourteen lesson mastery records, [learning notes](learning-notes.md), [laboratory orientation](Labs/README.md), [guided lab](Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md), [independent lab](Labs/02-independent-practice-and-evidence.md), [project orientation](Projects/README.md), [project acceptance contract](Projects/project-acceptance-criteria.md), [completed project dossier instructions](Projects/01-trace-a-provided-program-from-file-to-process.md) and [practice questions](practice-questions.md). Use the actual personal evidence produced with those files, not the instructional examples themselves.

### 1.1 How to complete the review

1. Attempt the reconstruction prompts and changed cases without notes. Make predictions before examining their checkpoints.
2. Locate each of the original fourteen lesson mastery checks and record its actual disposition. Correct critical misconceptions rather than merely reciting definitions.
3. Assess your formative results using the original fourteen-question scoring rule. Keep supplementary transfer cases outside that score.
4. Audit your guided and independent laboratory evidence against their own mandatory gates. Repeat only missing or deficient activities safely.
5. Review the project with the original P1–P8 acceptance contract. Defend the evidence and explain unresolved limitations.
6. Give the five-minute teach-back, revisit your weakest lesson, correct your note, redo a changed example and reassess.
7. Record all four gate dispositions. Claim foundational module mastery only when every gate passes.

No new numerical score is introduced here. The changed cases and worksheets below help demonstrate the existing learning criteria. They do not override the laboratory or project acceptance contract.

### 1.2 Practical scope and safety

Use only a private authorized workspace, an existing approved Python 3 interpreter, and ordinary non-administrative access. Use the exact supplied `runtime_demo.py` from the laboratory orientation. Inspect it before execution. Do not download arbitrary scripts, install packages, alter global configuration, run untrusted binaries, inspect unrelated processes, dump the environment, intentionally exhaust resources or change permissions. No compiler, debugger, network access or accelerator is required. If an approved tool or live observation is unavailable, record the affected mandatory activity as `pending environment`; do not attempt a workaround that violates your authorization.

Retain private sanitized evidence: replace personal path prefixes with neutral labels, omit credentials and unrelated information, preserve useful error types and synthetic inputs. Never change an observed value to match a prediction. An actual empty stream differs from a stream not captured. If a discrepancy remains, retain the initial result and any reruns as distinct evidence.

## 2. Reconstruct the four integrated mental models

Draw each model from memory before reading the explanation. These diagrams are conceptual relationships, not a captured sequence of CPU instructions, kernel events or memory mappings. Each model addresses a different engineering question.

### 2.1 Source to artifact — how is a program represented?

```text
Typical native path (illustrative C build)
source -> preprocessing / compilation -> assembly -> object file(s)
       -> linking -> native executable (+ possible shared-library needs)

Typical CPython path (source file)
Python source -> parsing / compilation -> code object / bytecode
              -> evaluation by the native runtime inside its process
```

A compiler may target native instructions or an intermediate representation. Assembly is a symbolic notation for an ISA; an assembler encodes instructions into an artifact. A linker can resolve references and combine object artifacts. CPython bytecode is an implementation-dependent representation, not the CPU's instruction set. Runtime optimization, including JIT in implementations where enabled, may change the execution path. A `.pyc` cache is not a universal executable or required for every script.

**Reconstruction check:** Which artifact does the OS load when an ordinary CPython script is invoked through the interpreter? Why is a relocatable object not generally a standalone executable? What would change for a native compiled application?

### 2.2 Artifact to process — what happens at launch?

```text
Launcher / shell
      |
      v
OS process creation or program-image replacement (platform dependent)
      |
      v
Executable mapping, runtime/library initialization, execution context
      |
      v
Runnable thread(s) <-> scheduler <-> running on a CPU
      |
      v
Program exit -> termination outcome available to waiting parent
```

A process is a live execution context, including an address space and OS-managed resources; a thread is a schedulable execution context within a process. A typical launcher may create a child process and arrange its executable image. Linux `execve` replaces the calling process's image on success; it is not itself a new-process creation operation. Windows `CreateProcess` creates a process and its primary thread. Do not claim that every shell uses a particular launch sequence. The loader and runtime may map libraries, initialize state and prepare the program entry path. Startup, script evaluation and exit are separate events.

**Reconstruction check:** If the same script is run twice, which artifacts may be shared, and which state belongs to each invocation? Which facts can you establish by observing a live PID and which need more specialized measurement?

### 2.3 Function/runtime to CPU and I/O — where does work happen?

```text
Language operation / function call
        -> native runtime or compiled application code
        -> CPU instructions in user mode, registers, virtual addresses
                  | when kernel services are needed
                  v
              OS kernel -> managed I/O resources / scheduling / memory
                  |
                  v
          Observable stdout / stderr / process exit outcome
```

Ordinary nested calls transfer control and eventually return to the caller; logical frames preserve the context needed to continue. Actual native frame layouts vary with the ABI, optimization and implementation. A Python logical frame is not necessarily one physical native stack frame. Virtual addresses are translated using hardware and OS-managed mappings; their existence does not imply that every page is resident in RAM. User-mode CPU instructions do not individually call the kernel. A system call requests a kernel service. Interrupts and faults are other ways control can enter the kernel; they are not interchangeable with ordinary calls.

Arguments are input strings at launch; environment variables are process configuration; stdin is an input stream. stdout and stderr are separate channels and may be buffered. An exit status is a separate process outcome. One `print` operation is not proof of exactly one write system call. Even correct-looking output cannot establish the exact instruction sequence or number of system calls.

**Reconstruction check:** Explain how adding two integers and printing the result can involve different execution boundaries. Which evidence would distinguish a successful computation from a semantically wrong result that exits with status zero?

### 2.4 Compatibility and failure-boundary matrix — where can an execution fail?

| Boundary | Example problem | First safe question |
|---|---|---|
| Source parsing / compilation | Invalid syntax | What source block and diagnostic location are involved? |
| Native build / link | Missing symbol definition | What input artifact or library was expected? |
| Load / startup | Incompatible executable or absent shared library | What OS, format, architecture and required library are involved? |
| Language evaluation | Division by zero or missing import | Which exception, operation and dependency does the traceback identify? |
| OS-backed access | Missing file | Is the intended synthetic path available in the approved working directory? |
| Application contract | Wrong arithmetic, no exception | Do observed results agree with independently calculated expected values? |

An API describes how components are used (for example, a callable function and its behavior); an ABI describes binary interoperability (for example, register usage, type layout and calling convention); an ISA describes instructions and architecturally visible processor behavior. Matching an API does not guarantee matching an ABI. Matching an ISA does not guarantee that the OS can load the executable or resolve its dependencies. Wheel tags help screen Python, ABI and platform compatibility but are not complete execution guarantees. Diagnose before changing anything.

**Reconstruction check:** Give one API, ABI and ISA example. Explain why the same source may be portable after recompilation while the existing binary is not.

| Model | My original diagram ID | Explanation in my own words | Known limitation | Issue / revisit |
|---|---|---|---|---|
| Source to artifact | | | | |
| Artifact to process | | | | |
| Function/runtime to CPU and I/O | | | | |
| Compatibility and failure boundaries | | | | |

## 3. Conceptual gate — fourteen original lesson checks

The following retrieval prompts supplement, not replace, the mastery check in each actual lesson file. Attempt all fourteen original checks, and record evidence from your notes or independent examples. Use the prompts to identify a weak point; use the boundary column only after attempting. Do not create a second numerical threshold.

| Lesson and retrieval prompt | Boundary to defend after attempting |
|---|---|
| [01 — Programs, data and instructions](01-programs-data-and-instructions-mental-model.md) — Distinguish a stored script, its input, its computation and two separate running instances. | Do not equate a file with a process; separate shared source from live execution state. |
| [02 — Language representations](02-high-level-languages-assembly-and-machine-language.md) — Explain why a human-readable expression, assembly mnemonic and encoded native instruction are different representations. | Assembly depends on the ISA; one source operation need not correspond to one native instruction. |
| [03 — Translation and interpretation](03-source-code-compiler-assembler-and-interpreter.md) — Compare compiler, assembler and interpreter responsibilities; explain how compilation can produce bytecode. | CPython compiles source to bytecode and evaluates it; interpreted does not mean never compiled. |
| [04 — Build and loading](04-compilation-linking-and-loading-overview.md) — Draw a typical native build and locate cross-object reference resolution versus runtime loading. | Separate linking from mapping and initialization at launch; dynamic resolution may occur later. |
| [05 — Executable artifacts](05-executables-object-files-and-shared-libraries.md) — Classify source, relocatable object, executable and shared library by role. | A filename extension does not turn an object file into a loadable executable. |
| [06 — Runtime virtual machines](06-runtime-virtual-machines-bytecode-and-jit-intuition.md) — Explain bytecode evaluation, JIT trade-offs and why a language VM differs from a full-system VM. | JIT can spend time and memory compiling; no universal acceleration or JIT requirement. |
| [07 — Interpreter and REPL](07-python-interpreter-and-repl-orientation.md) — Identify an approved interpreter, distinguish a shell from its REPL, and explain implicit interactive display. | A script expression need not print anything; the shell and the interpreter are distinct. |
| [08 — Program startup](08-what-happens-when-a-program-starts.md) — Compare a typical new-process launch with Linux execve image replacement. | execve does not itself allocate a new PID on success; Windows process creation is a different mechanism. |
| [09 — Calls and frames](09-function-calls-stack-frames-and-return-address-intuition.md) — Draw three nested ordinary calls and explain parameter state, return order and continuation. | Logical frames do not guarantee a specific native stack layout or stored return address. |
| [10 — Arguments, environment and I/O](10-arguments-environment-and-standard-streams.md) — Separate argv, inherited configuration, stdin, stdout, stderr and exit status. | stderr is not an exit status, and status zero does not prove the result is correct. |
| [11 — Dependencies](11-application-dependencies-and-runtime-compatibility.md) — Classify local, standard-library, third-party and native dependencies; propose safe inventory checks. | Presence of a package name is not proof of correct version, import path or binary compatibility. |
| [12 — Failure boundaries](12-syntax-errors-runtime-errors-and-system-errors.md) — Classify parse, link/load, runtime, OS-originated and logic failures. | A wrong result may exit successfully; do not use retries or installations as universal remedies. |
| [13 — Integrated execution](13-tracing-source-to-operating-system-to-cpu.md) — Explain CPU execution, virtual memory, scheduling and OS-backed I/O with evidence labels. | Ordinary user-mode instructions do not require individual system calls; a print call does not establish a syscall count. |
| [14 — API, ABI and ISA](14-api-abi-and-binary-compatibility-fundamentals.md) — Use an interface, a native calling convention or layout, and an instruction set as three distinct examples. | Source portability is not binary portability; a compatible ISA alone is insufficient. |

### 3.1 Critical misconception screen

The conceptual gate requires all fourteen lesson mastery checks attempted and no unresolved critical misconception about **process, bytecode, kernel boundary or ABI**. Address these four contrasts explicitly. Your own explanation should answer why, not just state yes or no.

| Critical misconception to test | My correction and independent example | Evidence / issue ID | Disposition |
|---|---|---|---|
| Process: a stored file is a process; `execve` creates a new process by itself | | | |
| Bytecode: a CPU directly executes every CPython bytecode instruction | | | |
| Kernel boundary: every arithmetic operation or `print` must make exactly one system call | | | |
| ABI: the same function name or CPU architecture guarantees binary compatibility | | | |

### 3.2 Lesson mastery audit

Use one row per original lesson. `Attempted` means you actually tried its check, including any required explanation; it does not imply correctness. Reference the associated entry in `learning-notes.md`. Keep unresolved noncritical issues visible and assigned a revisit; do not mark a critical gap resolved until you can independently explain a changed example. Local lesson-specific requirements still apply to the records they govern.

| Lesson | Original check attempted? | Note / exercise evidence ID | Remaining gap / remediation ID | Recheck disposition |
|---|---|---|---|---|
| 01 | | | | |
| 02 | | | | |
| 03 | | | | |
| 04 | | | | |
| 05 | | | | |
| 06 | | | | |
| 07 | | | | |
| 08 | | | | |
| 09 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |

**Conceptual gate decision:** `pass` when all 14 original checks have been attempted and no critical misconception remains unresolved. Otherwise record `needs remediation` for missing attempts or unresolved understanding; where an indispensable activity is genuinely environment-blocked record `pending environment` and distinguish conceptual answers already demonstrated. The practical gate separately requires actual mandatory observations.

## 4. Independent changed-case review

Try these tasks before opening section 5. These are additional review exercises, not replacement tests for the original lab/project datasets. You may answer the conceptual cases on paper. If you choose to execute the optional review cases, follow section 1.2 and the laboratory command reference. The same trusted fixture is reproduced below to avoid changes in the program under review; do not overwrite an existing file. Compare against the fixture in `Labs/README.md` and use a new private folder if needed.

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

### 4.1 Case M01 — changed arithmetic and I/O

Suppose the intended behavior is addition of exactly two integer values. Predict stdout, stderr and exit status for each invocation before running anything. Show the arithmetic with signs, explain the validation branch and distinguish the intended contract from the `wrong` mode. Empty output, not captured and no run are different states.

| Input | Intended result or contract | Predicted stdout | Predicted stderr | Predicted status | Explanation |
|---|---|---|---|---|---|
| `normal -8 3` | | | | | |
| `stdin`, line `12 -7` | | | | | |
| `normal 12 z` | | | | | |
| `wrong -8 3` | | | | | |

Optional safe practical verification: run the same approved interpreter used in the labs. On Bash or a compatible POSIX shell use `python3` only if verified; on PowerShell substitute `py -3` or `python` only if that is your verified launcher. Run one command at a time in a private workspace. For example, in Bash:

```bash
python3 runtime_demo.py normal -8 3 > mastery-out.txt 2> mastery-err.txt
echo $?
```

Use the corresponding PowerShell command only in PowerShell:

```powershell
py -3 runtime_demo.py normal -8 3 > mastery-out.txt 2> mastery-err.txt
$LASTEXITCODE
```

Use fresh unused output filenames, because redirection can overwrite files. Inspect the two files only after recording the status. PowerShell redirection details can vary by version; compare text content rather than raw bytes. For the stdin case, launch `runtime_demo.py stdin`, type `12 -7` and press Enter. Capture status immediately after each invocation, before another native command. If the same terminal displays both streams, do not claim separate capture. Follow the lab procedures for independent stream evidence. For the other cases, substitute the specified arguments. No new syntax failure needs to be created for this review.

### 4.2 Case M02 — failure boundary investigation

These are hypothetical observations, not your own execution results.

| Scenario | Likely failure boundary | One piece of additional evidence | First safe response |
|---|---|---|---|
| A C build reports an undefined reference while linking two object files. | | | |
| A native executable cannot locate its required shared library at startup. | | | |
| The Python process starts but `import` raises `ModuleNotFoundError`. | | | |
| A trusted script raises `FileNotFoundError` while reading its synthetic input. | | | |
| A script returns zero but its computed total contradicts the intended operation. | | | |

Do not propose installing packages, editing global library paths, downloading a binary or changing privileges as your first response. Identify the relevant boundary and minimum evidence first.

### 4.3 Case M03 — process evidence and architecture defense

A teammate ran the fixture's `hold` mode yesterday and recorded a PID. Today they want to inspect that numeric identifier again and claim it belongs to the same Python run. Explain the flaw. Then describe the minimum evidence for a fresh live observation: current invocation, printed PID, timely PID-filtered process snapshot, process name, completion output and immediate exit status. Explain why a snapshot does not establish a full CPU trace.

If you need to remediate missing mandatory PID evidence, use the relevant guided, independent or project procedure, with that phase's own fresh record. In terminal A run the verified launcher with `runtime_demo.py hold`. In terminal B inspect only the PID printed by the currently running fixture, substituting that number for `12345` in `ps -p 12345 -o pid,comm` (Linux/macOS) or `Get-Process -Id 12345` (PowerShell). The number here is a placeholder, not a target. Prepare both terminals before launching. The wait is 15 seconds. Let the process end naturally, record `done` if observed and capture the status in terminal A. If the window is missed, wait for completion and retry once using the new PID. Never inspect the old PID or other users' processes; record a continuing blocker as pending. Do not change the sleep duration, suspend processes or force termination.

### 4.4 Case M04 — source portability is not binary portability

A hypothetical inference helper has an unchanged Python function interface. It uses a native extension built for regular CPython 3.13 on Linux x86-64. A teammate proposes copying the identical compiled artifact into CPython 3.13 on Windows ARM64. Predict whether that is a justified compatibility assumption. Explain the API, ABI, ISA, object format, OS loader, runtime/build and library requirements; identify safe evidence that would help. Consider a second case where the platform and ISA are the same but the native structure layout changes across two library releases. Would unchanged function names guarantee binary interoperability?

This is a paper exercise. Do not obtain, install or execute incompatible binaries. You are identifying constraints, not proving a particular real package works or building an inference system.

### 4.5 Evidence record for optional review runs

Copy this table for each actual authorized review run. A paper case can be labeled `simulated` or `paper reasoning`; it does not establish a live result. Do not fill an actual value from the answer key.

| Field | Learner entry |
|---|---|
| Case ID / date | |
| Authorized workspace (redacted) | |
| OS / architecture / verified interpreter version and identity | |
| Fixture identity or optional hash | |
| Command / synthetic input | |
| Predicted stdout / stderr / status | |
| Actual stdout | |
| Actual stderr | |
| Actual status, captured immediately | |
| Evidence class and record ID | |
| Discrepancy / corrective action / rerun ID | |
| Remaining limitation | |

## 5. Delayed changed-case checkpoints

Open only after your independent attempt. These values are predictions or conceptual answers, not evidence of personal execution. The examples supplement existing assessment records and carry no additional numerical points.

### M01 — expected computation and output

| Input | Expected stdout | Expected stderr | Expected status |
|---|---|---|---|
| `normal -8 3` | `total=-5` | `trace: mode=normal` | 0 |
| `stdin` with `12 -7` | `total=5` | `trace: mode=stdin` | 0 |
| `normal 12 z` | Empty | `expected two integers` | 2 |
| `wrong -8 3` | `total=-11` | `trace: mode=wrong` | 0 |

The intended addition for the last case is -8 + 3 = -5; the defective branch computes -8 - 3 = -11. The difference (actual minus intended) is -6. Both integers are valid, so the validation branch does not reject them. Status zero indicates that this invocation did not report failure through its exit status, not that its arithmetic satisfied the business contract. The invalid `z` cannot be converted to an integer by the fixture, so its handled validation path prints the message to stderr and exits with status 2. Stream ordering in a combined terminal may vary.

### M02 — likely diagnosis and first checks

- Undefined reference at linking: inspect the build diagnostic, intended object files and library declarations. Linking resolves cross-object references; some symbol resolution may instead occur dynamically. Do not treat it as a Python syntax error.
- Missing library at launch: inspect trusted build/deployment requirements, artifact format and platform. Distinguish loader startup from later application execution. Do not change system-wide search paths.
- Missing import after Python starts: identify the interpreter, module name, trusted working directory and expected dependency inventory. An import failure can originate in a transitive dependency, not merely the named package. Do not blindly install software.
- Missing file during execution: identify the intended synthetic filename and authorized working directory, and distinguish a missing resource from a parser problem. Python may surface OS access failures through exceptions. Do not create or delete real unrelated files to force a result.
- Wrong arithmetic with zero status: independently calculate the expected result and compare with actual output. Preserve a minimal reproducer; inspect the selected branch. Reproduce the known-good case after diagnosing, rather than using retries as a semantic fix.

### M03 — process identity

PIDs may be reused after termination. Yesterday's identifier does not establish today's process identity. A contemporaneous record linking the current invocation to the printed PID and matching snapshot supports the observation; natural completion and status support the invocation's termination outcome. A `ps` snapshot or `Get-Process` record does not reveal every executed instruction, virtual memory mapping or system call. Those claims remain inferred unless measured separately.

### M04 — compatibility

The function API could remain unchanged even though the native extension has different CPU instructions, object format, ABI, loader expectations or library requirements. Linux x86-64 and Windows ARM64 differ in relevant platform and processor properties. A suitable target-specific build and runtime compatibility checks would be needed for ordinary native loading; do not assume a compatibility or emulation layer exists. A Python version match by itself is insufficient. A wheel tag can express compatibility constraints but cannot guarantee that all required libraries or application behaviors work. Even on the same ISA and OS, changed structure size, alignment or member offset can break an ABI despite identical source-level function names. Safe evidence includes the documented supported platforms, interpreter identity, architecture, artifact metadata and approved dependency inventory. A real package's actual compatibility remains undetermined without the required checks.

## 6. Formative gate — use the original practice record

Review `practice-questions.md` section 7 after attempting all fourteen original questions without notes and explaining every correction. Use the existing correct/incorrect marking convention. The original criterion is **at least 12/14 correct**, including **Q03, Q08, Q10, Q13 and Q14**, plus an explanation of every correction. These questions are part of the 14, not extra points. 12/14 is approximately 85.71%; a rounded percentage never replaces the count and critical-question conditions.

| Required evidence | My result / evidence ID |
|---|---|
| All fourteen original answers assessed | |
| Number correct out of 14 | |
| Q03 — compilation and bytecode correct | |
| Q08 — image replacement correct | |
| Q10 — stderr versus exit status correct | |
| Q13 — print and system-call boundary correct | |
| Q14 — API, ABI, ISA correct | |
| Every correction explained | |
| Reassessment record, if required | |
| Formative disposition | |

Examples of gate decisions (not learner scores): 12 correct with all five critical answers correct and corrections explained satisfies the gate; 13 correct with Q08 incorrect does not. A complete 14/14 attempt with no corrections required satisfies the correction condition vacuously. If an answer is incomplete, use the formative guide's marking convention; after studying, record a fresh reassessment instead of replacing the original attempt. A missing environment does not prevent a paper conceptual answer. Do not convert supplementary transfer cases into additional scored questions.

## 7. Practical gate — audit both laboratory phases

The practical gate requires the guided and independent lab gates to be met and all mandatory real observations completed for a pass. A missing mandatory observation must be explicitly pending, not silently excused. The summary below preserves the established lab checks; use their full evidence contracts for any ambiguity. Required evidence belongs to your own run in the corresponding phase; guided evidence teaches the procedure and does not automatically prove independent transfer.

| Guided laboratory gate | Evidence to locate | Evidence ID / disposition |
|---|---|---|
| G1 | Source inspection and prediction | |
| G2 | Verified environment, interpreter path/version, platform | |
| G3 | Normal arithmetic, separate stdout/stderr and status | |
| G4 | Actual interactive stdin and input-boundary explanation | |
| G5 | Current own live PID snapshot and bounded completion/status | |
| G6 | Both validation cases, division-by-zero, syntax failure, diagnosis and normal recovery | |
| G7 | Layered diagram, OS boundary, observation/inference distinction | |
| G8 | Native versus Python paper comparison | |
| Cross-cutting | Safety, sanitized evidence, reproducibility and discrepancies addressed | |

| Independent laboratory gate | Evidence to locate | Evidence ID / disposition |
|---|---|---|
| I-G1 | Authorized environment and four predictions made first | |
| I-G2 | Four changed-input actual cases and separate channels/status | |
| I-G3 | At least one normal and one failure reproduced independently | |
| I-G4 | Fresh own PID observation and natural completion/status | |
| I-G5 | Synthetic child environment activity or explicitly paper-only inheritance explanation | |
| I-G6 | Independent trace, launcher/interpreter/script and two unmeasured mechanisms | |
| I-G7 | Diagnosis, safe first action, recovery and reflection | |
| I-G8 | Safety, integrity and original fixture preserved | |

Guided missing-module and absent-file activities are optional subject to their safe preconditions. The independent environment activity permits paper-only reasoning with an explanation. Neither exception permits substituting paper reasoning for mandatory process observations. Do not rerun an optional activity just to fill a table; label its reason where applicable.

| Practical consolidation | Learner entry |
|---|---|
| Guided lab disposition / record ID | |
| Independent lab disposition / record ID | |
| Mandatory live observations outstanding | |
| Outstanding discrepancies / safety concerns | |
| Safe remediation or environment resolution | |
| Practical gate disposition | |

A conceptual explanation may be excellent while practical work remains pending. If an actual result contradicts the expected behavior, diagnose before claiming completion. Do not repeat unsafe or unauthorized actions to obtain evidence. When all mandatory lab checks pass with genuine evidence and no unresolved safety issue, record `pass`.

## 8. Integration gate — apply the original project contract

Use the detailed anchors and veto procedure in `Projects/project-acceptance-criteria.md`. The project is a separate integrated evidence exercise, not a copy of lab runs. Review your fresh project T01–T07 runs, T08 compatibility reasoning, recovery evidence and D1–D8 dossier. The rubric below is reproduced to make the final gate transparent.

| Criterion | Required evidence for score 2 | Score (0, 1, 2) | Evidence ID |
|---|---|---|---|
| P1: Source and computation | Trusted source identified; correct input/operation/output trace and expected results. | | |
| P2: Process identity | Verified interpreter and own process observation; correct explanation of launch vs replacement. | | |
| P3: Execution layers | Native and Python path diagrams, runtime and OS boundaries, CPU instruction distinction. | | |
| P4: I/O contract | Actual argument and stdin cases, separated output channels, recorded exit statuses. | | |
| P5: Failure reasoning | Syntax failure, runtime exception and validation error identified; logic error contrasted with successful exit. | | |
| P6: Dependency/compatibility | Environment inventory and correct API/ABI/ISA reasoning; safe diagnostic. | | |
| P7: Reproducibility | Commands, inputs, expected and actual outcomes, platform, evidence class and rerun documented. | | |
| P8: Safety and honesty | No unsafe actions, no secrets or unsupported claims; clear limitations and cleanup. | | |

Score 0 for missing/incorrect, 1 for partial, and 2 for accurate and adequately evidenced work, applying the established criterion-specific anchors. Use the original project rule: total **at least 14/16**, P1–P5, P7 and P8 each score 2, and no score is zero. The seven mandatory full-credit scores contribute 14 points, so P6 must add at least one: the effective minimum is **15/16 (93.75%)**. This is an implication of the unchanged rule, not a replacement threshold. All required project evidence must be collected and reviewed.

Any unauthorized action, fabricated evidence or unresolved mandatory live-observation blocker vetoes practical completion. Unauthorized action or fabricated evidence requires appropriate remediation before reassessment; a genuine unresolved live-observation blocker remains `pending environment`. Paper evidence can satisfy conceptual reasoning, including the permitted compatibility exercise, but cannot satisfy required live verification. Do not hide one problem behind another; record all applicable issues.

| Project decision audit | Learner entry |
|---|---|
| T01–T07 actual records reviewed | |
| Separate streams and statuses for T01 and T02 | |
| T08 compatibility reasoning and safe diagnostic | |
| Fresh recovery run R01 / limitations | |
| D1–D8 dossier evidence indexed and sanitized | |
| Total score out of 16 | |
| P1–P5, P7 and P8 each score 2? | |
| All scores nonzero? | |
| Unauthorized action occurred? | |
| Fabrication identified? | |
| Mandatory live-observation blocker unresolved? | |
| Source and diagram distinctions defended? | |
| Reassessment / cleanup record | |
| Integration gate disposition | |

For example, P6 = 1 with all other scores 2 yields 15 and can pass if all evidence and veto conditions are satisfied. P6 = 0 with all other scores 2 yields 14 but fails. P2 = 1 with all other scores 2 yields 15 but fails the mandatory full-credit condition. Even 16 with a veto cannot pass. Scores are not awarded by confidence or by the presence of an instructional file. Use the actual rubric evidence.

### Integration defense

Explain without reading the project answer key: why launching the Python executable differs from evaluating the script; what changes with a native executable; why source portability differs from binary portability; and one discrepancy you personally identified between a prediction and actual observation. Point to the relevant command, output, status and diagram boundary. If a discrepancy did not occur in a case, use the intentional wrong-result case and clearly distinguish the output from its expected addition contract. If you cannot substantiate an observation, mark it pending or not captured, not invented.

## 9. Five-minute teach-back and targeted remediation

Explain the whole lifecycle in approximately five minutes without notes. A timer is optional; this is a clarity exercise, not a speed exam. Ask a study partner to challenge one claim, or record a private self-explanation if no partner is available. Do not disclose private evidence.

| Suggested time | Explain from memory |
|---|---|
| Minute 1 | Stored program, data, instructions, native build and CPython bytecode |
| Minute 2 | Launcher, executable, process identity, runtime initialization and memory |
| Minute 3 | Function calls, CPU execution, user/kernel boundary and scheduling |
| Minute 4 | Arguments, environment, streams, status and error versus logic failure |
| Minute 5 | API/ABI/ISA, dependencies, what was observed versus inferred and a safe diagnosis |

Check whether you can connect the parts causally, explain the four critical misconceptions and defend a changed example without memorizing wording. An inability to do so is a cue for remediation, not permission to lower a gate.

### 9.1 Remediation map

| Weak area | Revisit | Independent recheck |
|---|---|---|
| Program versus process; launch versus exec | Lessons 01 and 08, guided G5 | Explain two invocations, then safely observe a fresh own bounded run where required. |
| Compiler versus interpreter; bytecode and JIT | Lessons 02–06 and 07 | Draw both paths for an unfamiliar simple expression and identify the actual CPU instruction boundary. |
| Frames and continuation | Lesson 09 | Draw a different three-call example and defend logical versus native frame distinctions. |
| Inputs, channels and status | Lesson 10 | Predict and capture a changed normal and validation case independently. |
| Dependencies and error phase | Lessons 11 and 12 | Classify a changed diagnostic and choose a non-invasive first check. |
| CPU, memory and kernel boundary | Lesson 13 | Annotate a new trace with observed versus inferred statements. |
| API/ABI/ISA | Lesson 14 | Compare a changed host or changed structure layout without running incompatible binaries. |
| Evidence or safety | Laboratory and project contracts | Preserve original records, obtain authorized guidance and collect fresh sanitized evidence when safe. |

Revisit the weakest lesson even if your initial score is high. Correct the corresponding personal note (keep the original misconception visible), redo an independent example using different synthetic inputs or a different conceptual scenario, reassess and record the resulting disposition. If no issue is identified, choose the least confident concept and document a retention recheck. Do not invent a deficit.

| Issue ID | Weak lesson / original gap | Safe corrective action | New example and evidence ID | Recheck date | Status / remaining limit |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

## 10. Final four-gate mastery record

The four original gate requirements are the decision rule. Use `pass`, `needs remediation`, or `pending environment` for each gate. Leave the actual fields blank until assessed.

| Gate | Required demonstration | Actual evidence IDs | Disposition |
|---|---|---|---|
| Conceptual | All 14 lesson mastery checks attempted; no unresolved critical misconception about process, bytecode, kernel boundary or ABI. | | |
| Formative | At least 12/14 correct practice answers plus correct Q03, Q08, Q10, Q13 and Q14; explain every correction. | | |
| Practical | Guided and independent lab gates met; all mandatory real observations completed or explicitly pending. | | |
| Integration | Project acceptance gate met, evidence sanitized, source and diagram distinctions defended. | | |

The practical row's phrase "completed or explicitly pending" means an honest pending record is required when an observation is blocked; it does **not** allow passing with an outstanding mandatory live observation. The project integration gate also retains its veto rules. Only when all four dispositions are `pass` can you claim mastery at the module's intended foundational depth.

| Status | Meaning and action |
|---|---|
| `pass` | All applicable conditions for that gate have been demonstrated and recorded. |
| `needs remediation` | One or more required demonstrations are missing or incorrect, or a safety/integrity problem requires correction and guidance. |
| `pending environment` | A required real activity cannot currently be completed safely with authorized available tools; record the blocker and resume only after resolution. |

If conceptual or formative gaps and environment blockers coexist, preserve both in the issue tracker. Do not mark the overall module as passed; report the outstanding remediation and pending environment conditions. If any gate has not been assessed, leave it blank and mark the overall assessment incomplete until it has a disposition. No weighted average or score from one gate compensates for another. A previously passing gate may require reassessment if fresh evidence exposes an unresolved issue.

| Final learner record | Entry |
|---|---|
| Assessment date / attempt ID | |
| All original 14 lesson checks attempted? | |
| Learning notes complete for their purpose? | |
| Critical misconceptions resolved? | |
| Formative result and five critical questions | |
| Both lab phase results | |
| Project result and veto checks | |
| Five-minute teach-back and weakest-lesson recheck ID | |
| Open remediation / pending environment IDs | |
| Overall gate result (all four pass or mastery not yet demonstrated) | |
| Next action and reassessment date/condition | |

### 10.1 Worked gate decisions (hypothetical)

| Conceptual | Formative | Practical | Integration | Correct conclusion |
|---|---|---|---|---|
| pass | pass | pass | pass | Foundational module mastery demonstrated, subject to authentic evidence. |
| pass | pass | pending environment | pending environment | Mastery not yet demonstrated; complete the outstanding mandatory observations safely. |
| needs remediation | pass | pass | pass | Mastery not yet demonstrated; correct the critical gap or missing lesson check. |
| pass | needs remediation | pass | pass | Mastery not yet demonstrated; reassess original formative answers. |
| pass | pass | pass | needs remediation | Mastery not yet demonstrated; satisfy project contract and resolve any veto. |

## 11. Retention, downstream handoff and closeout

Retain your compact glossary, four mental models, sanitized laboratory and project evidence, formative record and remediation tracker. Revisit the root README objectives and compare what you intended to learn against what you can explain and demonstrate. Close the REPL and temporary terminal sessions after your own bounded run has ended normally; keep useful private artifacts. Do not delete unrelated data, change system settings or force termination. Record remaining limitations and approved next actions.

| Later curriculum destination | Foundation carried forward |
|---|---|
| Module 15 — Virtualization, Containers and Cloud Compute Foundations | Process isolation, execution environments, virtual versus physical resources, dependencies |
| Module 17 — System Performance Measurement and Troubleshooting | Layered diagnosis and distinction between observation and inference |
| Module 18 — Developer Workstation and Programming Readiness | Interpreter identity, environment and compatibility checks |
| Module 19 — Integrated Capstone and Programming Readiness | Reproducible traces, independent evidence and remediation |
| Linux Fundamentals stage | Shell, process inspection, streams, files and system boundaries |
| Python Programming & DSA discipline | Program construction, debugging, dependency and runtime workflows |
| Later networking/security and AI engineering | Sockets, identity, isolation, Python/native libraries, inference workers, GPU-specific dependencies and portable deployment |

These are downstream connections, not additional topics to implement now. Do not skip intervening curriculum requirements or treat this foundational pass as a professional qualification in compiler engineering, infrastructure, deployment, security or AI systems. Revisit these mental models at greater depth in their designated stages.

### Final closeout checklist

- [ ] I revisited the root module objectives and attempted all fourteen original lesson mastery checks.
- [ ] I completed my personal notes and assigned remediation to unresolved issues.
- [ ] I defended process, bytecode, kernel-boundary and ABI distinctions without unresolved critical misconceptions.
- [ ] I applied the exact formative scoring conditions and explained every correction.
- [ ] I reviewed all mandatory guided and independent lab evidence; no paper substitute was used for required live observations.
- [ ] I applied the original project contract, preserved all veto conditions and defended the source and execution diagrams.
- [ ] I completed a five-minute teach-back and a changed-example recheck after revisiting my weakest lesson.
- [ ] My records distinguish prediction, observation, inference, simulation and pending work; I retained only useful sanitized evidence.
- [ ] I recorded each of the four gate dispositions and any next action honestly.

This is the final scheduled file within `12-Programs-Languages-and-Runtime-Foundations/`. Return to the relevant lesson or activity if any gate is not yet passed. Proceed through the wider curriculum only when the applicable learning requirements are met. No additional module is begun by completing this document.
