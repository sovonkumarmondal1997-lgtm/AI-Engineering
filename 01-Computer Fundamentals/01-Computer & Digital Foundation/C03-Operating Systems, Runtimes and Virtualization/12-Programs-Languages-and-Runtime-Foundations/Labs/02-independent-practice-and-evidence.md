# Independent laboratory — Practice and evidence

| Field | Designation |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `01-Computer & Digital Foundation/` |
| Parent category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current file | `Labs/02-independent-practice-and-evidence.md` |
| Learning phase | Independent laboratory |
| Level | Foundational — independent transfer and evidence |
| Version | v1.0 |

## 1. Purpose and learning outcomes

The guided laboratory taught you a procedure. This laboratory tests whether you can apply that procedure to unfamiliar inputs without copying its answers. You are not expected to write a new interpreter, modify the provided program or perform low-level profiling. Your task is to reason about trusted code, execute it safely, inspect your own process, and defend your conclusions using evidence.

By the end, you should be able to:

- Predict the behavior of the same program for changed argument and standard-input values.
- Independently invoke the verified interpreter and distinguish the launcher, interpreter executable and script.
- Capture stdout, stderr and exit status separately, including a handled validation failure.
- Explain why successful termination does not prove correctness against the intended addition contract.
- Observe the current PID and name of your own bounded process and record its completion.
- Explain synthetic environment inheritance through a child process, using actual or explicitly paper-only evidence.
- Construct a new source-to-runtime-to-CPU-to-I/O diagram and distinguish observations from inferences.
- Diagnose a failure, propose a safe first action, repeat an authorized case and explain any discrepancies.
- Produce an independent evidence dossier suitable for the next project phase.

The unit of success is a defensible observation or explanation, not the number of commands entered. A document that describes expected outputs is not evidence that you have obtained them.

## 2. Prerequisites and independent working agreement

Complete the [laboratory orientation](README.md) and the [guided laboratory](01-trace-a-provided-program-from-file-to-process-guided-lab.md) first. Use the [module README](../README.md) to locate any lesson you need to revisit. In particular, review process startup (lesson 08), arguments and streams (lesson 10), error classification (lesson 12) and integrated execution traces (lesson 13) if a prerequisite is weak.

Before starting, close the guided answers and explain from memory:

1. How a launcher differs from a Python interpreter and a Python source file.
2. How arguments differ from stdin, and why stderr differs from exit status.
3. Why a PID is temporary and cannot identify a process permanently.
4. Why an arithmetic operation need not enter the kernel for each instruction.
5. How to distinguish an observed result from an inferred mechanism.
6. How to capture an exit status before another command changes it.

If you cannot explain one of these, revisit the relevant lesson, then return with a fresh example. Record any help you receive. A case you complete by following a worked solution may be good practice, but it does not count as independent reproduction. At least one normal and one failure case must be reproduced without guidance.

**Independent method:** inspect → predict → execute → capture → compare → diagnose → rerun → reflect. Complete all four initial predictions before executing any of the four cases. Do not read section 9 (self-check) until you have recorded your own attempts. If blocked, preserve your prediction and mark the actual result pending rather than looking up an output and presenting it as an observation.

## 3. Authorized environment and safety boundaries

Use the private sandbox established through module 00 and the previous laboratory. A new empty subdirectory within that workspace is recommended for independent artifacts, so guided output files remain unchanged. Use an ordinary non-administrator account, a trusted existing Python 3 installation, an existing plain-text editor and two terminals in the same local execution environment. No package installation, cloud account, API, network access, compiler or system configuration change is necessary.

Stop if you cannot confirm the workspace or interpreter is authorized. Do not run untrusted code, inspect unrelated processes, terminate system processes, print complete environment mappings, expose real credentials or modify global PATH. Do not change permissions or security settings to obtain a result. Do not delete any file to manufacture a missing-resource test. Use synthetic inputs only. Treat absolute paths and tracebacks as potentially private; redact personal prefixes when retaining or sharing evidence.

Before any redirection, confirm the destination is a new learner-owned file or an explicitly designated disposable file. Shell redirection with `>` and `2>` can overwrite existing content. Choose fresh names for reruns. If a command or file is not available, record the blocker and use approved earlier guidance rather than improvising a risky repair.

### 3.1 Environment header — complete before execution

Verify the launcher again; do not assume the interpreter used in the guided lab is still the interpreter selected today. Use the appropriate commands from the orientation guide. The examples in this file use `python3` for a POSIX shell and `py -3` for Windows PowerShell. Substitute your actual verified launcher, including in all later commands. `python` is acceptable if it resolves to your authorized Python 3 interpreter. Do not use a shell command inside the Python REPL.

| Field | Independent learner record |
|---|---|
| Date and session identifier | |
| OS family and architecture | |
| Shell | |
| Verified launcher and version | |
| Interpreter executable (redacted path) | |
| Private working directory (redacted) | |
| Fixture version or optional hash | |
| Prior guided gate status | |
| Authorization and tool readiness | |
| Assistance used, if any | |

If a mandatory observation is unavailable, mark `pending environment`. Paper reasoning remains useful but does not replace mandatory real execution or live PID evidence.

## 4. Trusted shared fixture

Reuse the exact `runtime_demo.py` from the guided laboratory. The complete reference is reproduced below so you can compare your own file before running it. If there is a mismatch, resolve it using a fresh trusted copy in the private workspace; do not silently alter the program to make an expected result pass. These are learner-workspace files, not additional curriculum files.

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

Read the source without running it. Identify the branch selection, argument count check, integer conversion, arithmetic, stream destinations, explicit exit status and bounded wait. Explain in your own words which statements determine the intended input/output contract and which statements intentionally violate it. You may annotate a separate notes file, but keep the original fixture unchanged.

The `normal` and `stdin` modes are intended to add two integers. The `wrong` mode is a deliberately defective implementation of that addition contract. Other modes are retained to preserve the shared fixture; only the cases requested in this lab need to be executed. Do not run the `missing` or `file` branch merely for curiosity: the prior safety preconditions still apply.

## 5. Independent challenge — four changed-input cases

### 5.1 Prediction worksheet

For every case, trace the selected branch and predict stdout, stderr and status independently. Show the arithmetic on paper. Remember that command-line arguments are initially strings, and that an input line read from stdin is split into strings before conversion. Do not infer a result simply from the mode name.

| Case | Requested input | Predicted stdout | Predicted stderr | Predicted exit status | Reasoning |
|---|---|---|---|---|---|
| I01 | `normal 13 -4` | | | | |
| I02 | `stdin`, line `9 6` | | | | |
| I03 | `normal x 3` | | | | |
| I04 | `wrong 13 -4` | | | | |

Commit these predictions to your private notes before the first run. Keep your original predictions even if later observations contradict them. If you revise a prediction, record the reason and the time of revision separately.

### 5.2 Invocation reference — use only if needed

Try to construct the commands from memory using the known launcher, script name and arguments. The table provides a fallback reference for syntax; record whether you used it. If you need the reference for every run, repeat a normal and failure case later without it to demonstrate independent performance.

| Case | POSIX shell (Linux/macOS) | Windows PowerShell |
|---|---|---|
| I01 | `python3 runtime_demo.py normal 13 -4` | `py -3 runtime_demo.py normal 13 -4` |
| I02 | `python3 runtime_demo.py stdin` | `py -3 runtime_demo.py stdin` |
| I03 | `python3 runtime_demo.py normal x 3` | `py -3 runtime_demo.py normal x 3` |
| I04 | `python3 runtime_demo.py wrong 13 -4` | `py -3 runtime_demo.py wrong 13 -4` |

For I02, type `9 6` and press Enter after starting the program. The fixture does not print an input prompt. The line typed by the learner (or echoed by a terminal) is not itself program stdout. Do not type the line as a shell command after the program has exited.

Capture the status immediately after each program returns: `echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell. A subsequent command may replace the relevant status. A shell command that failed before starting Python is not evidence of the script's own exit status; record the failure boundary.

### 5.3 Capture and analyze channels

Obtain separate stdout and stderr evidence for at least I01 and I03. If the other runs show both streams on one terminal, distinguish predicted channels from actual captured channels; use additional separate capture runs as needed to establish their contents. Do not label a channel as empty simply because you did not see it. Where practical, independently repeat I02 and I04 with separate redirection, using the same interactive input for I02.

For reference, the following commands capture the two required cases. Use fresh output names if the listed files already exist. Run the status command immediately after each invocation, before reading the files.

POSIX shell:

```bash
python3 runtime_demo.py normal 13 -4 > i01-out.txt 2> i01-err.txt
echo $?
cat i01-out.txt i01-err.txt
python3 runtime_demo.py normal x 3 > i03-out.txt 2> i03-err.txt
echo $?
cat i03-out.txt i03-err.txt
```

Windows PowerShell:

```powershell
py -3 runtime_demo.py normal 13 -4 > i01-out.txt 2> i01-err.txt
$LASTEXITCODE
Get-Content i01-out.txt, i01-err.txt
py -3 runtime_demo.py normal x 3 > i03-out.txt 2> i03-err.txt
$LASTEXITCODE
Get-Content i03-out.txt, i03-err.txt
```

The separate files identify each channel even when the inspection command prints their contents consecutively. If needed, inspect each file individually after capturing the status. PowerShell versions differ in text redirection and native stderr representation; compare logical text content and record any version-specific formatting. Do not infer byte-for-byte equivalence across shells.

### 5.4 Independent reasoning tasks

For I01 and I02, explain why the two input mechanisms converge on integer conversion and arithmetic. For I03, identify the specific validation boundary, the error category and whether the failure is handled by the script. For I04, compute the intended addition separately from the actual implemented operation. Decide whether status, output or both establish correctness. Explain why a diagnostic on stderr can occur in a successful run.

Record all four observations using section 8, then compare your predictions with actual evidence. Reproduce at least I01 and I03 without relying on the worked command reference; record a fresh case ID for each repeat. A repeated case is a new run, not a copied record. For recovery, use an authorized valid input and explain what changed; do not change the fixture.

## 6. Independent live-process observation

Repeat the live PID activity from memory. Unlike the guided observation, this must be a fresh invocation and a new evidence record. Prepare two local terminals on the same authorized host or isolated execution environment. Confirm terminal A is in the correct sandbox and terminal B can run the previously verified process inspection command.

Before launching, predict the sequence of output events, the nature of the PID, whether an exact PID can be known in advance, and the expected completion status. Plan how you will avoid inspecting a stale or reused identifier.

Run `hold` in terminal A. In terminal B, use only the numeric PID printed by that currently running invocation. If you need a syntax reminder, consult this reference:

| Operation | POSIX shell | Windows PowerShell |
|---|---|---|
| Start bounded run (A) | `python3 runtime_demo.py hold` | `py -3 runtime_demo.py hold` |
| Observe current known PID (B) | `ps -p 12345 -o pid,comm` | `Get-Process -Id 12345` |
| Capture program status (A, after exit) | `echo $?` | `$LASTEXITCODE` |

The number `12345` is a placeholder, not a process to inspect. Replace it with the freshly printed numeric PID. Do not run the observation command with the example number. `flush=True` helps the PID become visible promptly; the sleep requests a bounded 15-second wait, but scheduling may make the actual elapsed time longer. A process name is not necessarily the script filename, and a Windows launcher may not be the same process as the interpreter. Use the fixture's PID, not the shell or launcher PID.

Inspect only during the current run, compare the printed PID with the reported PID, and record the process name and observation time. Let the run complete naturally. Capture the status in terminal A, not the status of the inspection command in B. If the observation window was missed, wait for normal completion and retry once with the fresh PID. Never inspect a stale identifier or force termination. If the observation cannot be completed, record `pending environment` for the live gate.

| Live observation field | Learner record |
|---|---|
| Run ID, date and observation time | |
| Predicted event order and status | |
| Exact invocation | |
| Actual printed PID | |
| Exact PID-filtered inspection command | |
| Actual reported PID and process name | |
| Evidence that observation occurred during the current run | |
| Actual final output | |
| Actual terminal A exit status | |
| Retry history or blocker | |
| What the snapshot establishes | |
| What it cannot establish | |

A successful snapshot establishes that a process with the observed identity existed at that instant in the authorized run. It does not reveal its full machine instruction sequence, exact physical memory consumption, or precise system-call count.

## 7. Configuration and independent architectural reasoning

### 7.1 Synthetic environment inheritance — actual or paper-only

Choose one permitted route. The purpose is to explain inheritance, not to change the workstation's persistent environment.

**Actual route:** reuse the following exact optional helper from the roadmap. Inspect it and save it as `demo_env.py` in the same private directory as `runtime_demo.py`. Predict the child's selected output, whether the parent environment is altered, and what happens if the child fails. Run it with the verified launcher (`python3 demo_env.py` or `py -3 demo_env.py`), record the selected output and immediate exit status. Do not print the mapping copied by the helper.

```python
import os
import subprocess
import sys

child_env = os.environ.copy()
child_env["RUNTIME_DEMO_MODE"] = "training"
subprocess.run([sys.executable, "runtime_demo.py", "env"],
               env=child_env, check=True)
```

The helper copies the parent's environment, changes one synthetic key in the copy, and starts a child using a fixed argument list and the current interpreter executable. `check=True` makes a nonzero child status an exception in the helper. No shell is requested. The parent environment is not modified by changing the copied mapping. The working directory matters because the child receives a relative script filename. Do not introduce credentials or actual service configuration.

**Paper-only route:** if you choose not to run this sub-activity, mark it `paper-only` and draw the parent, copied mapping, changed synthetic key and child. Predict the selected output from the source and explain why the parent remains unchanged. Leave actual stdout, stderr and status blank or mark them `not run`. This alternative is permitted for this sub-activity only; it does not waive the live PID or mandatory input cases.

| Environment sub-activity field | Learner record |
|---|---|
| Actual or paper-only route | |
| Prediction and reasoning | |
| Command (if run) | |
| Actual stdout / stderr / status (if run) | |
| Parent-versus-child explanation | |
| Evidence class and limitations | |

### 7.2 Draw a new execution trace without copying

On a blank page, select one independent case and create your own diagram. Do not copy the guided diagram or use a previously drawn figure as new evidence. Label the input path, source file, launcher, interpreter executable, running process, language evaluation, native CPU execution, OS services, output streams and exit. Show where the user/kernel boundary is relevant. Draw arrows according to actual relationships, not merely a sequence of boxes. The operating system manages resources and schedules threads; ordinary user-mode computation does not cross into the kernel for every arithmetic instruction.

Mark directly captured values with `O` (observation), technically justified explanations with `I` (inference), and hypothetical or paper-only events with `S` (simulation). Predictions may be labeled `P`. Include at least two things the commands did not directly measure, with reasons. If you include the PID from I05 (the live run), clearly label that separate run; do not attach its PID to I01 or I02. Explain which component evaluates the Python code and which component executes native instructions. Contrast the diagram in two or three sentences with the conventional native build route from lesson 04.

### 7.3 Diagnose one selected failure

Choose I03 or I04. State the intended contract, input, actual outcome, failure category and most relevant evidence. Propose a safe first step (e.g., inspect the argument value and validation path, or compare the implemented operation to the intended one). Explain why reinstalling software would not address the evidenced failure. If the diagnosis is uncertain, name the missing evidence instead of guessing. Repeat a normal case as a recovery check and retain both records. Do not repair the intentional `wrong` branch: the fixture is a controlled teaching artifact, not a production CLI.

## 8. Independent evidence dossier and reflection

### 8.1 Blank run summary

Complete this from your own records, not from the self-check. Use a distinct case ID for every rerun. Add rows as needed.

| Case | Actual stdout | Actual stderr / diagnostic | Actual exit status | Evidence location | Discrepancy / gate |
|---|---|---|---|---|---|
| I01 | | | | | |
| I02 | | | | | |
| I03 | | | | | |
| I04 | | | | | |
| I05 (hold) | | | | | |
| I06 (environment, actual or paper-only) | | | | | |
| I01-R (independent normal repeat) | | | | | |
| I03-R (independent failure repeat) | | | | | |

Copy the full record below for each actual run (and note any paper-only case). The date, platform and verified interpreter may reference the environment header when unchanged. Keep the original prediction and actual evidence separately. Record `empty` only when emptiness is established; otherwise use `not captured`, `not run`, `not applicable` or `pending environment` as appropriate.

| Field | Learner record |
|---|---|
| Case ID, phase and date | |
| OS family and architecture | |
| Verified interpreter and version | |
| Redacted working directory | |
| Fixture version or hash (optional) | |
| Exact command (redacted as needed) | |
| Synthetic input | |
| Predicted stdout | |
| Predicted stderr / error category | |
| Predicted exit status | |
| Actual stdout | |
| Actual stderr / diagnostic category | |
| Actual exit status | |
| Own PID and process name (where applicable) | |
| Observed facts and evidence location | |
| Inferred mechanisms and reasoning | |
| Simulated/paper-only claims | |
| Discrepancy and explanation | |
| Corrective action (if needed) | |
| Rerun result and status | |
| Assistance used | |
| Gate status / limitation | |

### 8.2 Reflection prompts

Write a short reflection after your independent attempts and comparison with section 9. Answer in your own words:

- Which predictions matched? Which differed, and why?
- What evidence distinguishes the validation failure from a logic failure?
- Which components did you actually observe? Which two mechanisms did you not measure directly?
- How did you verify that the process snapshot belonged to your current run?
- What was the safest first diagnostic action, and what did the recovery run establish?
- Which tasks required help? Which normal and failure cases did you reproduce independently?
- What remains uncertain, blocked or worth revisiting before the project?

If there were no discrepancies, record that fact with supporting observations, then explain at least one plausible reason a different environment might behave differently. Do not manufacture a discrepancy or successful outcome.

## 9. Delayed self-check — open only after attempting

The following are expected results derived from the trusted fixture. They are not your observed results. Exact terminal formatting may differ. Compare each prediction and captured channel independently.

| Case | Expected stdout | Expected stderr | Expected status |
|---|---|---|---|
| I01 | `total=9` | `trace: mode=normal` | 0 |
| I02 | `total=15` | `trace: mode=stdin` | 0 |
| I03 | Empty | `expected two integers` | 2 |
| I04 | `total=17` | `trace: mode=wrong` | 0 |
| I05 | `pid=<actual number>` followed by `done` | Empty | 0 on normal completion |
| I06 actual helper | `training` | Empty | 0 on normal completion |
| I01-R | Same expected behavior as I01 | Same as I01 | 0 |
| I03-R | Empty | Same as I03 | 2 |

I01 adds 13 and −4 to obtain 9. I02 splits the input line into two values and adds 9 and 6 to obtain 15. I03 passes the argument-count check but fails conversion of `x` to an integer; the fixture catches `ValueError`, emits a validation message on stderr and deliberately exits with status 2. It is not an unhandled traceback. I04 subtracts −4 from 13, producing 17, even though the intended addition result is 9. The difference is 8. A status of zero means the invocation reported success, not that its answer satisfied the contract. A successful stderr trace in I01 or I02 is simply diagnostic output.

The live PID cannot be predicted numerically from the source. A filtered snapshot and subsequent completion establish run-specific evidence, not proof of every internal mechanism. The environment helper supplies `training` only to its child through a copied mapping; the paper-only route earns conceptual evidence, not execution evidence. A valid recovery run shows correct behavior for that tested input, not a universal correctness guarantee.

If any observation differs, retain it. Check the exact input, launcher, source, current directory, output capture and immediate status. Explain the discrepancy or mark it unresolved. If you relied on the answer key, repeat the normal and failure cases without it using new evidence records. Do not overwrite original records to make them agree with the key.

## 10. Completion gates and transition to the project

The following operational checklist implements the roadmap's independent gate without introducing a numerical score. Every mandatory row must be supported by your own evidence. A paper-only environment exercise is allowed with a correct explanation; paper-only mandatory process evidence is not.

| Gate | Required evidence | Learner disposition |
|---|---|---|
| I-G1 — readiness and predictions | Authorized environment, verified interpreter, trusted fixture, four predictions made before execution | |
| I-G2 — changed-input execution | Actual four cases, separate stream/status evidence, correct reasoning and arithmetic | |
| I-G3 — independent reproduction | At least one normal and one failure case reproduced without guidance, fresh records | |
| I-G4 — live observation | Fresh own PID matched in a live filtered snapshot; normal completion and status | |
| I-G5 — environment | Actual synthetic helper evidence OR explicitly paper-only inheritance explanation | |
| I-G6 — independent trace | Newly drawn diagram, launcher/interpreter/script distinction, kernel boundary, two unmeasured mechanisms, evidence labels | |
| I-G7 — diagnosis and reflection | Correct failure classification, safe first action, recovery evidence, discrepancies explained and limitations recorded | |
| I-G8 — safety and integrity | No secrets, unauthorized actions, system changes, copied or fabricated observations; original fixture preserved | |

Use `pass`, `needs remediation`, or `pending environment`. Optional activities may be marked `not applicable` only when their alternatives and reasons are recorded. A missing required real observation blocks practical completion but is not proof of failed conceptual understanding. An unresolved discrepancy or unsafe action cannot be silently waived. Revisit the matching lesson, correct the reasoning or procedure safely, and collect fresh evidence before reassessing.

Retain the independent dossier in your private workspace: environment header, predictions, actual per-run evidence, PID record, new trace, environment explanation, selected diagnosis, recovery record, reflection and gate results. Close temporary terminals after confirming the bounded invocation returned normally. Keep useful sanitized artifacts; do not delete unrelated files or change settings. Record the cleanup action and remaining limitations.

After all mandatory guided and independent gates pass, proceed to [Projects/README.md](../Projects/README.md). Read the project orientation and then the [project acceptance criteria](../Projects/project-acceptance-criteria.md) before attempting the project. The project documents are the next curriculum phase; if not yet supplied, do not invent their requirements. The project will require new integrated evidence rather than copied lab records.

**Next scheduled file:** `Projects/README.md`.

Completion of this instructional document is not evidence of your personal laboratory completion. Claim readiness only after your own gates pass.
