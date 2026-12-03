# Practice questions — Programs, Languages and Runtime Foundations

**Version:** v1.0 | **Module:** `12-Programs-Languages-and-Runtime-Foundations/` | **Purpose:** Formative assessment and independent transfer

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C03-Operating Systems, Runtimes and Virtualization/` → `12-Programs-Languages-and-Runtime-Foundations/` → `practice-questions.md`

## 1. Purpose and readiness

This is a learning assessment, not a timed examination, a programming-language certification or a substitute for the practical project. Its purpose is to find gaps in your mental model of how programs become running computations, and to correct those gaps before claiming module mastery.

By completing this file, you should be able to retrieve the essential concepts from all fourteen theory lessons without copying definitions, explain the mechanisms connecting them, apply them to unfamiliar examples, and distinguish actual observations from predictions or inferred mechanisms. You should also be able to select an appropriate earlier lesson when an answer is incomplete.

Read the [module overview](README.md) first. The theory lessons, [guided laboratory](Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md), [independent laboratory](Labs/02-independent-practice-and-evidence.md) and [integrated project](Projects/01-trace-a-provided-program-from-file-to-process.md) supply the concepts and evidence you need. The [project assessment contract](Projects/project-acceptance-criteria.md) remains a separate assessment; its P1–P8 scores are not converted into marks here.

If you have not completed a practical phase, do not manufacture evidence or label it complete. You can attempt paper questions while an authorized interpreter is unavailable. A practical blocker remains a practical blocker even when you understand the theory. Record it for the module review.

### How to work through the questions

1. Close your lesson notes and the answer section. Write your first attempt on paper or in private notes, including a diagram wherever requested.
2. For each answer, explain **what happens, why it happens, and where the boundary lies**. A memorized term alone is rarely sufficient.
3. Before running any practical example, record your prediction. Capture actual output and status separately after execution. Never turn an expected value into an observation.
4. Attempt the fourteen core questions, then the transfer cases. Only afterward open the self-check in section 5.
5. Assess your original attempt honestly. For every incorrect or incomplete answer, record the misconception, corrected mechanism and a changed example used for reassessment.
6. Explain the corrected answer aloud without notes. Revisit the matching lesson and micro-activity if you cannot explain why it works.

The suggested marking convention is one point per correct, adequately explained core answer and zero for a missing, incorrect or materially incomplete answer. There is no partial point in this formative count. This operationalizes the existing 12-of-14 gate; it does not modify the project's separate 0–2 rubric. Additional transfer cases are unscored practice, not a way to earn bonus points or compensate for critical misconceptions.

## 2. Core formative questions — attempt without notes

There are exactly fourteen core questions, one for each numbered lesson. Write answers before looking at section 5. A brief correct explanation with a meaningful example is better than a long answer that confuses two layers. Where a question asks for a drawing, include the drawing and explain its labels.

### Q01 — Same script launched twice: what is shared and what is separate?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q02 — Is `ADD R1, R2` high-level source, assembly or raw machine bytes?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q03 — Can a compiler produce bytecode instead of native instructions?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q04 — Which build phase can resolve references across object files?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q05 — Can renaming `file.o` to `file.exe` make it executable?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q06 — Why can JIT improve repeated execution yet cost startup work?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q07 — Why does `2+3` show 5 in REPL but may show nothing in a file?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q08 — Does `execve` create a new process by itself?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q09 — Draw three nested calls and their return order.

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q10 — Is stderr the same as exit status?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q11 — Why might a package import fail only on another host?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q12 — Classify invalid syntax, division by zero, missing file and incorrect arithmetic.

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q13 — Does every Python `print` correspond to exactly one syscall?

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

### Q14 — Explain API, ABI and ISA with one example each.

**Your first answer:**

> 

**Reasoning or diagram (where applicable):**

> 

## 3. Independent transfer cases — apply the mental models

These cases use the same foundations in a new context. They do not increase the Q01–Q14 score. Complete the paper reasoning before opening the answer key or running a program. In practical work, use only the trusted shared fixture and the safe environment established in the labs. No new installations, elevated permissions, system changes, external services or real personal data are needed.

### T1 — Draw both source-to-CPU execution routes

A teammate has a small C source file and a small Python script. Each calculates a total and displays it. Draw two paths, starting with the saved source files and ending with an observable result and process termination. Do not copy the diagrams from lesson 13.

For the native route, identify the preparation of native artifacts, launch, the runtime initialization boundary, machine instructions, the OS's resource services, and output. For the Python route, identify interpreter launch, script reading, translation into bytecode in CPython, execution by the runtime, and the equivalent hardware and I/O boundaries.

Mark where the CPU executes native instructions, where OS services may be requested, and which details would be inferences if you had only observed the output. Explain whether ordinary addition needs a system call for every operation. Explain why the two programs can produce the same result while taking different execution paths.

**Your diagrams and explanation:**

> 

### T2 — Compare two dependency failures

Consider two hypothetical reports:

- A trusted dynamically linked ELF executable cannot start its application logic because a required shared library is unavailable to the dynamic loader.
- An already-running Python interpreter begins evaluating a valid script, but an import raises `ModuleNotFoundError` for a needed module.

For each, identify the failing layer, what must have happened before the failure, what the error does and does not establish, and one safe diagnostic question. Explain why reinstalling everything, changing the global search path or repeatedly retrying is not a justified first action. If the missing module is a dependency of a module that was found, explain how the traceback can help distinguish these cases. Do not deliberately break a real library or install a replacement for this exercise.

**Your comparison:**

> 

### T3 — Predict unfamiliar inputs, then verify

Use the unchanged shared `runtime_demo.py` from the laboratory and project phases. The two inputs below are new formative examples. Both modes receive two valid integer strings. Your task is to work out what the fixture actually does and compare it with the intended addition contract, not to modify its implementation.

| Case | Invocation after the verified launcher | Prediction: stdout | Prediction: stderr | Prediction: exit status | Prediction: meets addition contract? |
|---|---|---|---|---|---|
| F01 | `runtime_demo.py normal -8 19` | | | | |
| F02 | `runtime_demo.py wrong -8 19` | | | | |

Explain which branch is chosen, how the argument strings become integer values, and which arithmetic operation occurs. Predict both streams independently. An empty stream is different from an unobserved stream. Do not assume that a diagnostic on stderr implies a nonzero exit status.

After recording the predictions, use the instructions in section 4. Compare each result with your prediction and the intended contract. An unexpectedly correct prediction is not proof of a correct implementation: test a changed example when the two calculations happen to coincide.

### T4 — Identify your own bounded process

Describe the minimum evidence you would need to establish that a PID reported by the fixture belongs to the current authorized run. Include the time relationship between launch, observation and exit, the printed PID, PID-filtered process information, the launcher/process name, and the reason a stale PID is insufficient.

If an approved local interpreter is available, collect a fresh observation using section 4. Otherwise write the paper explanation and mark the real observation pending. Do not select an arbitrary process after the fixture ends. A screenshot showing a number without the corresponding run context is insufficient evidence of identity.

**Your reasoning before observation:**

> 

### T5 — Compatibility triage

A teammate says: “Both computers have Python 3, and the extension file has the expected name, so the compiled extension must work on both.” Explain why the conclusion does not follow. List the checks for interpreter implementation and version, binary interface, OS, architecture, native-library dependencies and trusted artifact origin. Compare the illustrative tags `cp313-cp313-win_amd64` and `py3-none-any`; describe what each indicates and why neither is a proof of all runtime requirements being met. This is recognition-level reasoning, not an installation exercise.

**Your explanation:**

> 

## 4. Safe practical observation and blank evidence record

### 4.1 Preparation

Work in the private, authorized, non-administrator workspace already prepared in the labs. Use synthetic values only. Verify that the fixture matches the supplied source before executing it. If the existing file differs, stop and compare it with the original; do not overwrite unrelated files. The copy below is the same shared teaching fixture, not a new project-tree entry. It is intentionally not a production CLI.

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

Confirm the existing interpreter using the commands from lesson 07 and the [laboratory orientation](Labs/README.md). `python3` below represents your verified launcher; substitute `py -3` or `python` if appropriate. Use an authorized existing terminal and editor; do not install software, change PATH, print the entire environment, or inspect other users' processes. If the launcher does not resolve or the directory is not safe, stop and record the blocker.

| Check | POSIX shell (Linux/macOS) | Windows PowerShell |
|---|---|---|
| Interpreter version | `python3 --version` | `py -3 --version` |
| Interpreter identity | `python3 -c "import sys; print(sys.executable)"` | `py -3 -c "import sys; print(sys.executable)"` |
| Platform and architecture | `python3 -c "import platform; print(platform.system(), platform.machine())"` | `py -3 -c "import platform; print(platform.system(), platform.machine())"` |
| Working directory | `pwd` | `Get-Location` |

Record only the redacted executable path and working directory if retaining them. Confirm the current folder contains the trusted `runtime_demo.py`. Use a new dedicated evidence folder or choose fresh output filenames that do not already exist. Shell redirection with `>` can overwrite files. Never overwrite existing project or lab evidence. Use the redirection names below only if confirmed unused; otherwise substitute safe fresh names consistently. No network is required.

### 4.2 Execute F01 and F02

Perform the cases only after recording predictions in section 3. Run one command at a time. Capture exit status immediately following each native command, before inspection commands can change the status. The snippets below are separate platform alternatives, not commands to run in both environments.

POSIX shell:

```sh
python3 runtime_demo.py normal -8 19 > formative-f01-out.txt 2> formative-f01-err.txt
echo $?
cat formative-f01-out.txt formative-f01-err.txt
python3 runtime_demo.py wrong -8 19 > formative-f02-out.txt 2> formative-f02-err.txt
echo $?
cat formative-f02-out.txt formative-f02-err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py normal -8 19 > formative-f01-out.txt 2> formative-f01-err.txt
$LASTEXITCODE
Get-Content formative-f01-out.txt, formative-f01-err.txt
py -3 runtime_demo.py wrong -8 19 > formative-f02-out.txt 2> formative-f02-err.txt
$LASTEXITCODE
Get-Content formative-f02-out.txt, formative-f02-err.txt
```

Inspect the two files individually if needed to distinguish the output channels. PowerShell versions differ in native redirection representation and encoding; compare text content, not raw bytes. Do not assume a specific display order when separate streams are merged. Record actual values only after observing them. A displayed total that differs from your prediction requires examination of the inputs, selected branch and intended contract. Do not change the deliberately defective `wrong` branch.

### 4.3 Observe a live process for T4

In terminal A, run `python3 runtime_demo.py hold` (or your verified Windows launcher with the same script and argument). The fixture prints its PID, requests a flush of that stream, waits for approximately 15 seconds and prints `done` on normal completion. Scheduling and local conditions can affect elapsed time; this is not a timing benchmark.

In terminal B, use the number just printed in the current run. In the following commands, `12345` is a placeholder, not a PID to inspect literally. Substitute the current numeric PID. Inspect **only** your own known process while it is still running.

```sh
ps -p 12345 -o pid,comm
```

Windows PowerShell alternative:

```powershell
Get-Process -Id 12345
```

Record the actual time relationship, PID and reported name. A launcher may start a different executable; process names vary by platform. Return to terminal A, allow normal completion, and record `done` and the immediately reported status (`echo $?` or `$LASTEXITCODE`). If the process has already terminated, do not inspect that stale PID or select another process. Repeat the authorized fixture once and use its fresh PID. If observation is still unavailable, record it as pending. Do not force termination, increase sleep time or inspect unrelated processes.

This is a supplementary formative observation. It does not replace the mandatory independent laboratory or project evidence. You may refer to a genuine prior observation to explain the paper question, but do not call that a fresh formative run.

### 4.4 Record actual evidence

Fill this template in your personal notes; the instructional file is not a completed evidence record. No example value in the expected-results section should be copied into an actual-result field without observation.

| Environment field | Learner record |
|---|---|
| Date and local time | |
| OS family and architecture | |
| Interpreter implementation/version | |
| Verified launcher and redacted executable identity | |
| Redacted working directory | |
| Fixture identity/version or optional hash | |
| Authorization and scope confirmed | |

| Case | Command and input | Actual stdout | Actual stderr | Actual status | Discrepancy and explanation | Evidence location |
|---|---|---|---|---|---|---|
| F01 | | | | | | |
| F02 | | | | | | |
| Rerun (if needed) | | | | | | |

| Live process evidence | Learner record |
|---|---|
| Launch command and time | |
| PID printed in current run | |
| PID-filtered observation command and time | |
| Actual observed PID and process name | |
| Exit output and immediately captured status | |
| Reason for identity match or remaining uncertainty | |
| Evidence location or blocker | |

For each record, distinguish **observed** (captured values), **inferred** (mechanisms supported by prior knowledge but not directly measured), and **simulated/paper-only** (drawings, hypothetical scenarios or predictions). For example, an actual PID and output are observations; the specific page-table entries or number of underlying system calls are not established by those observations. Record any pending evidence. Retain only sanitized artifacts in your private workspace, and close the temporary terminals when finished. Do not delete unrelated data.

## 5. Core self-check and explanation guide

**Stop here until you have attempted sections 2–4.** Compare your own reasoning against the checkpoints below. The short checkpoints preserve the core assessment expectations; the explanations give you a way to diagnose why an answer was incomplete. Do not award yourself a point solely for recognizing an answer after reading it.

### Q01 — Self-check

**Checkpoint:** Source may be shared; process execution contexts are distinct.

**Explanation:** A saved script can be read by more than one process. Each ordinary launch starts a distinct execution context, typically with its own PID, virtual address space, local runtime state and input/output connections. Some read-only file-backed memory or external files may be shared; that does not make the processes identical. Closing one ordinary instance does not remove the source or necessarily stop another. A correct answer names both the potentially shared artifact and the separate running contexts.

**Revisit:** [01-programs-data-and-instructions-mental-model.md](01-programs-data-and-instructions-mental-model.md)

### Q02 — Self-check

**Checkpoint:** Assembly-like notation, ISA-dependent.

**Explanation:** `ADD` is a mnemonic and `R1` and `R2` look like register names. This is assembly-like text, not the encoded bytes executed by a CPU. Without an ISA and assembler syntax you cannot infer an exact encoding or even whether the expression is legal on a real processor. A high-level addition expression can be implemented by several machine instructions, optimized differently, or evaluated by a language runtime.

**Revisit:** [02-high-level-languages-assembly-and-machine-language.md](02-high-level-languages-assembly-and-machine-language.md)

### Q03 — Self-check

**Checkpoint:** Yes; CPython is a relevant example.

**Explanation:** Compilation is translation from one representation into another. In ordinary CPython execution, source is compiled into code objects containing bytecode, which the runtime evaluates. The runtime itself executes native instructions on the processor. Bytecode is an implementation detail and can change between CPython versions. Do not claim that every Python implementation uses the same bytecode or that interpreted languages never compile.

**Revisit:** [03-source-code-compiler-assembler-and-interpreter.md](03-source-code-compiler-assembler-and-interpreter.md)

### Q04 — Self-check

**Checkpoint:** Linking; distinguish later dynamic resolution.

**Explanation:** In a conventional native build, a linker combines object inputs and resolves applicable references between them. For example, a call to `add` in one object may refer to the definition in a second object. If the definition is missing, the link may fail. Relocation adjusts references as needed; dynamic loading and later binding can resolve additional references at runtime. Compilation and linking are different stages even if a compiler driver invokes both.

**Revisit:** [04-compilation-linking-and-loading-overview.md](04-compilation-linking-and-loading-overview.md)

### Q05 — Self-check

**Checkpoint:** No; format and metadata matter.

**Explanation:** A relocatable object is normally an input to linking; a launchable image contains the appropriate executable metadata and must meet loader and platform requirements. Renaming a file does not change its bytes, object format or missing link information. Suffixes are conventions, not verification. Do not try to execute unknown files to test their type.

**Revisit:** [05-executables-object-files-and-shared-libraries.md](05-executables-object-files-and-shared-libraries.md)

### Q06 — Self-check

**Checkpoint:** Runtime compilation/profiling trade-off; no universal speedup.

**Explanation:** A runtime may interpret code initially and profile frequently executed paths, then compile some hot code to native instructions. Profiling and compilation consume time and memory; optimized repeated execution can recover that cost when the workload is suitable. Some programs finish before warm-up pays off, and some optimizations never improve a particular workload. JIT is implementation-dependent; not all runtimes use it.

**Revisit:** [06-runtime-virtual-machines-bytecode-and-jit-intuition.md](06-runtime-virtual-machines-bytecode-and-jit-intuition.md)

### Q07 — Self-check

**Checkpoint:** REPL display behavior vs explicit output.

**Explanation:** An ordinary Python REPL sends the value of a non-None expression to interactive display machinery, so typing `2+3` displays 5. The same expression in a regular script evaluates without automatically displaying its result. `print(2+3)` explicitly writes output in either setting. Assignment also normally produces no automatic expression output. The script is not necessarily broken if it exits normally with no output.

**Revisit:** [07-python-interpreter-and-repl-orientation.md](07-python-interpreter-and-repl-orientation.md)

### Q08 — Self-check

**Checkpoint:** No; replaces calling process image on success.

**Explanation:** On Linux, successful `execve` replaces the calling process image with a new program, with new program memory and startup state. It does not create a new PID by itself and does not return to the old program on success. A launcher may create a child first and then arrange image replacement. Windows process creation follows a different API model. Do not generalize this Linux operation to every operating system.

**Revisit:** [08-what-happens-when-a-program-starts.md](08-what-happens-when-a-program-starts.md)

### Q09 — Self-check

**Checkpoint:** Innermost returns first in ordinary nested calls; storage varies.

**Explanation:** For the simple chain `main → double(4) → add(4,4)`, main is suspended while double calls add. Add returns 8 to double; double returns 8 to main. The innermost ordinary call returns first. Each invocation has conceptual execution state and continuation information. A language-level frame need not occupy a corresponding native stack frame; register use, inlining and runtime implementation affect physical layout.

**Revisit:** [09-function-calls-stack-frames-and-return-address-intuition.md](09-function-calls-stack-frames-and-return-address-intuition.md)

Conceptual active calls before the return (not a physical memory dump):

```text
TOP     add(4,4)    -> returns 8 to double
        double(4)   -> returns 8 to main
BOTTOM  main        -> continues with the result
```

After `add` returns, its invocation is no longer active and `double` is the innermost active call. After `double` returns, `main` continues. This shows logical return order, not the byte layout or address direction of a real machine stack.

### Q10 — Self-check

**Checkpoint:** No; separate output channel and process outcome.

**Explanation:** Stderr is an output channel commonly used for diagnostics; exit status is a separate process completion result reported to the parent. The shared fixture writes a trace to stderr even in a successful run. A program can fail without printing a diagnostic or produce incorrect results while exiting 0. Inspect streams, status and the intended result separately.

**Revisit:** [10-arguments-environment-and-standard-streams.md](10-arguments-environment-and-standard-streams.md)

### Q11 — Self-check

**Checkpoint:** Version, import path, missing dependency, platform or ABI mismatch.

**Explanation:** An import depends on discovery, loading and initialization. Check the actual interpreter and its version, the project/module search context, direct and transitive dependencies, OS/architecture and the requirements of native extensions. A module may be found but fail during initialization because another dependency is missing. Avoid assuming every import error means the top-level package is absent. Compare safe inventories and error messages before proposing a fix.

**Revisit:** [11-application-dependencies-and-runtime-compatibility.md](11-application-dependencies-and-runtime-compatibility.md)

### Q12 — Self-check

**Checkpoint:** Parse error; runtime exception; OS-originated error via runtime; logic error.

**Explanation:** Invalid syntax such as `print(` is a parse/compilation failure in the invalid code block; `1/0` is a runtime exception (`ZeroDivisionError`); reading a confirmed absent file through the fixture is an OS-originated filesystem failure surfaced as `FileNotFoundError`; subtracting when addition is required is a logic error. Categories can overlap: an OS-originated error is also a runtime exception in Python. A logic error need not produce any exception or nonzero status.

**Revisit:** [12-syntax-errors-runtime-errors-and-system-errors.md](12-syntax-errors-runtime-errors-and-system-errors.md)

### Q13 — Self-check

**Checkpoint:** No; buffering and runtime/OS implementation vary.

**Explanation:** `print()` is a language-level operation on a stream. Encoding, buffering, stream implementation and destination determine when lower-level I/O occurs. Several output operations can be buffered together, or a single high-level operation can involve multiple writes; a replaced stream might perform no OS write at all. A Linux `write` is one possible underlying interface. Without tracing, neither output text nor the number of print calls proves a syscall count.

**Revisit:** [13-tracing-source-to-operating-system-to-cpu.md](13-tracing-source-to-operating-system-to-cpu.md)

### Q14 — Self-check

**Checkpoint:** Source/interface contract, binary interoperability, CPU instruction contract.

**Explanation:** An API describes the programming interface and expected behavior, for example a function `add(a,b)` returning a sum. An ABI describes binary interoperability, for example how compiled caller and callee agree on argument registers, return-value representation or data alignment. An ISA describes a processor instruction contract, for example AArch64 versus x86-64 instruction encodings. Matching the ISA does not ensure ABI, OS loader or dependency compatibility.

**Revisit:** [14-api-abi-and-binary-compatibility-fundamentals.md](14-api-abi-and-binary-compatibility-fundamentals.md)

## 6. Transfer self-checks

### T1 — Native and Python routes

A correct native diagram can show the following conventional C path:

```text
C source
  -> preprocessing / compilation / assembly
  -> relocatable objects
  -> linking -> executable image
  -> OS launch / loading / runtime initialization
  -> scheduled thread executes native instructions in user mode
  -> library and OS-backed I/O as required
  -> output and termination status
```

The interpreter path can show:

```text
OS launches the native CPython executable
  -> interpreter initializes and reads Python source
  -> source is compiled to a code object with bytecode
  -> runtime evaluates bytecode using native runtime code
  -> scheduled thread executes native instructions in user mode
  -> library and OS-backed I/O as required
  -> output and termination status
```

Both paths depend on the OS for process setup, memory management and scheduling. A normal arithmetic instruction can run in user mode without entering the kernel for each operation. Hardware ultimately executes native instructions, not Python source text. In the CPython case, the evaluator or other runtime components implement language operations. An implementation may use different execution strategies. Output and status are observable; the exact CPU instruction sequence, mappings and syscall count are not established merely by a matching output. Draw your own version and defend it aloud. Revisit lessons 04, 06, 08 and 13 if the paths are confused.

### T2 — Dependency failure boundaries

| Question | Missing shared library at launch | Python import failure after launch |
|---|---|---|
| What is the likely boundary? | Dynamic loader preparing required native dependencies | Python module discovery or dependency import during evaluation |
| What has occurred? | Executable launch was attempted; the loader could report the missing dependency | Interpreter started and evaluated an import path |
| What is not proven? | That the executable has no other issues, or that a library is absent everywhere on the system | That the named top-level package is absent, or that every import failure has the same cause |
| Safe first check | Identify the missing library from the diagnostic and compare trusted deployment requirements | Confirm the interpreter and missing name in the traceback; compare the project's dependency inventory |

The two failures can have related causes, such as a native extension whose shared library cannot load, but the visible failure boundary matters. Do not change global loader paths or import paths just to suppress an error. Revisit lessons 04, 05, 11 and 12.

### T3 — Expected values, not actual observations

| Case | Calculation | Predicted stdout | Predicted stderr | Predicted status | Addition contract |
|---|---|---|---|---|---|
| F01 | -8 + 19 = 11 | `total=11` | `trace: mode=normal` | 0 | Satisfied for this input |
| F02 | -8 - 19 = -27 | `total=-27` | `trace: mode=wrong` | 0 | Not satisfied |

Both inputs pass the fixture's argument count and integer conversion checks. The chosen branch determines the calculation. Each displayed line is normally followed by a newline. Both modes can return 0 even though only the first result meets the addition contract for this input. This distinction is critical: process success and semantic correctness are independent. If your actual result differs, verify source identity, exact inputs and the recorded channels; investigate before assigning a cause. Revisit lessons 10 and 12.

### T4 — Minimum defensible PID evidence

The printed PID must come from the current `hold` run, not a copied previous run. Record the launch and timestamp, the printed PID, the targeted observation of that same PID while the run is still active, and the reported process name. Correlate these with the verified interpreter and subsequent natural completion. PIDs are reused over time, so the same number observed much later does not establish continuity. The process name alone is not proof of source identity; connect it to the known launch and fixture. The two terminals need not display identical names for launcher and actual interpreter. Record limitations if observation races with completion. Revisit lessons 07 and 08.

### T5 — Compatibility triage

The major version alone is insufficient. Check CPython versus another implementation, minor version and applicable ABI, OS/architecture, executable or shared-library format, loader dependencies, and package/runtime requirements. A native component built for one architecture generally requires the matching native instruction environment; an emulator or translation layer is a distinct execution arrangement, not evidence of direct native compatibility.

The illustrative `cp313-cp313-win_amd64` tag identifies a CPython 3.13-specific Python tag, a corresponding ABI tag and a Windows x86-64 platform tag. `py3-none-any` indicates a Python 3 tag with no specific ABI or platform requirement expressed by that tag. It does not establish compatibility with every Python 3 version or dependency. Other metadata and actual behavior still matter. The CPython Limited API and Stable ABI can reduce version coupling for suitably built extensions, but do not eliminate platform requirements. No installations or incompatible execution are required to explain this. Revisit lessons 11 and 14.

## 7. Formative assessment record and gate

Score the fourteen core questions using the criteria in section 5. A question with several required parts (Q09, Q12 or Q14, for example) counts as correct only when all essential parts are addressed without a material misconception. Do not score transfer cases or author-side verification as core points. For a reassessment, retain your first result and record a new result based on a changed example or unaided explanation; do not erase the learning history.

| ID | Initial score (0/1) | Misconception or missing detail | Reassessment evidence | Reassessed score (0/1) |
|---|---|---|---|---|
| Q01 | | | | |
| Q02 | | | | |
| Q03 | | | | |
| Q04 | | | | |
| Q05 | | | | |
| Q06 | | | | |
| Q07 | | | | |
| Q08 | | | | |
| Q09 | | | | |
| Q10 | | | | |
| Q11 | | | | |
| Q12 | | | | |
| Q13 | | | | |
| Q14 | | | | |

| Summary | Learner record |
|---|---|
| Initial core score out of 14 | |
| Reassessed core score out of 14 (if applicable) | |
| Q03 correct? | |
| Q08 correct? | |
| Q10 correct? | |
| Q13 correct? | |
| Q14 correct? | |
| Every correction explained? | |
| Remaining misconceptions or practical blockers | |
| Formative gate status | |

### Required formative gate

The roadmap requires **at least 12/14 correct core answers**, including **Q03, Q08, Q10, Q13 and Q14**, and an explanation of every correction. These five questions protect the essential translation, process, stream/status, kernel-boundary and binary-compatibility mental models. They are not bonus points. A total of 12, 13 or even a high percentage is not sufficient if a required critical answer is incorrect. Transfer cases provide additional learning evidence but do not change the denominator or gate.

| Illustrative outcome (not learner results) | Decision |
|---|---|
| 12 correct, all five critical correct, all corrections explained | Formative gate pass |
| 13 correct, Q08 incorrect | Needs remediation despite high score |
| 11 correct, all five critical correct | Needs remediation: below threshold |
| 14 correct, mandatory lab PID observation still unavailable | Formative gate can pass; practical gate remains pending |

Use `pass`, `needs remediation` or `pending environment` as appropriate when consolidating the module's four gates. Lack of an interpreter does not prevent an independent paper answer; do not mark an unresolved mandatory live observation as passed. The module's conceptual, practical and integration gates remain separate from this formative score. All four must pass before claiming foundational module mastery. The project acceptance score remains governed by its own contract.

## 8. Remediation, teach-back and retention

When a core answer is wrong, identify the exact missing mechanism, not merely the topic name. Revisit the corresponding linked lesson in section 5 and redo its relevant micro-activity with changed synthetic inputs. For example, if Q10 is wrong, use a case that writes to stderr with status 0 and a case that returns nonzero; explain why the two channels are independent. If Q08 is wrong, redraw launcher creation and image replacement separately. If Q13 is wrong, trace a buffered stream conceptually without asserting a syscall count. If Q14 is wrong, classify a source interface change, a changed struct layout and an ISA mismatch independently.

Write the original belief, the corrected explanation, one counterexample to the original belief, and the evidence or reasoning supporting the correction. Then close the notes and answer again in your own words. If the corrected answer still depends on memorizing the checkpoint, change the example and reattempt. Repeat only the necessary earlier work rather than restarting the whole module.

### Five-minute teach-back

Without notes, explain how a trusted source file becomes a running computation, how native and CPython paths differ, what happens during process startup and a nested function call, how inputs and outputs cross boundaries, how failure types differ, and why compatibility is more than matching filenames. Include a simple diagram and explicitly label at least one observed fact and one inferred mechanism. This is preparation for the final module review, not a substitute for it.

### Completion checklist

- [ ] All fourteen core questions attempted independently before consulting answers.
- [ ] Paper diagrams and transfer cases attempted and explained aloud.
- [ ] Practical predictions recorded separately from actual results or blockers.
- [ ] Actual learner evidence remains honest, sanitized and reproducible.
- [ ] Core score recorded; all five mandatory critical questions correct for a pass.
- [ ] Every correction explained and independently reassessed where needed.
- [ ] Remaining gaps and practical blockers carried forward rather than concealed.
- [ ] Formative result retained for the final module review.

Update your personal notes using [learning-notes.md](learning-notes.md) when available. It will consolidate your own explanations, diagrams, misconceptions, corrections and evidence links. Then use [module-review-and-mastery-check.md](module-review-and-mastery-check.md) to integrate the conceptual, formative, practical and project outcomes. These are separate scheduled supporting documents; do not assume their contents before they are supplied.

**Next scheduled file — Learning notes:** `learning-notes.md`.
