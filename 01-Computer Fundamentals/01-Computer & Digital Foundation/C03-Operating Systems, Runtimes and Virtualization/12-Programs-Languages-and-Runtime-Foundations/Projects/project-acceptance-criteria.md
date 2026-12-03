# Project Acceptance Criteria — Trace a Provided Program from File to Process

**Version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**File:** `Projects/project-acceptance-criteria.md`  
**Learning phase:** Project assessment contract

## 1. Purpose of this assessment contract

Read this document **before** attempting the practical project. It defines what your project must demonstrate, what evidence you must retain, and how to decide whether the work is complete. The project is an investigation of a provided program, not an assignment to develop a new application, compiler, interpreter or operating system.

Your teammate needs a trustworthy explanation of how a saved script becomes a running computation, why output alone does not demonstrate correctness, and why the program might not run on another computer. Your job is to investigate, reason, document and defend that explanation.

Acceptance criteria turn a broad learning objective into observable requirements. For example, saying that you understand processes is a claim. Showing a fresh PID from a controlled run, matching it to a live process inspection, and explaining the result provides evidence for that claim. A prediction is useful, but it is not an observation until the corresponding activity is performed.

This assessment measures foundational systems understanding and practical evidence at the scope of this module. It does not certify professional engineering competence, production readiness, or mastery of later programming, DevOps or ML systems disciplines.

### 1.1 Required learning outcomes

By passing this project, you should independently be able to:

- identify a trusted source artifact and trace its inputs, operations and results;
- distinguish a stored program, interpreter executable, running process and scheduled thread;
- compare a conventional native build-and-execution path with a CPython execution path;
- explain the runtime, CPU and OS boundaries, including the role of standard streams;
- capture and interpret separate stdout, stderr and process exit status;
- classify syntax, runtime, input validation and logic failures;
- explain application dependencies and API, ABI and ISA compatibility constraints;
- produce a reproducible, privacy-safe dossier with honest limitations, remediation and cleanup.

## 2. Navigation and readiness requirements

Follow this sequence:

1. Review the [module orientation](../README.md) and relevant theory lessons.
2. Complete the [laboratory orientation](../Labs/README.md), [guided lab](../Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md) and [independent lab](../Labs/02-independent-practice-and-evidence.md).
3. Read the [project orientation](README.md) and this entire assessment contract.
4. Follow the [practical project](01-trace-a-provided-program-from-file-to-process.md) when that document is supplied.
5. Assemble your independent evidence, apply this rubric, remediate and reassess.
6. Carry the assessment result into the [practice questions](../practice-questions.md), [learning notes](../learning-notes.md) and [module review](../module-review-and-mastery-check.md).

The project acceptance criteria must be read before execution, even though the project filename appears first in the directory tree. If a scheduled document has not yet been supplied, do not invent its instructions. This contract establishes the assessment requirements; the practical project file will provide the detailed execution guidance.

### 2.1 Prerequisite map

| Criterion | Main theory to revisit |
|---|---|
| P1 | Lessons 01–03: program, data, instructions, translation and execution. |
| P2 | Lessons 07–08: interpreter identity, process creation, image replacement and termination. |
| P3 | Lessons 02–06, 08–09 and 13: native and language-runtime execution paths, frames, memory and CPU. |
| P4 | Lesson 10: arguments, environment, stdin, stdout, stderr and exit status. |
| P5 | Lesson 12: syntax, runtime, system and logic failures. |
| P6 | Lessons 05, 11 and 14: artifacts, dependency inventory and compatibility. |
| P7 | Lesson 13 and both laboratories: observations, inferences, reproducibility and recovery. |
| P8 | Module and laboratory orientation: authorization, evidence honesty, privacy and cleanup. |

You must have passed the mandatory guided and independent laboratory gates before undertaking the integrated project. If a mandatory live laboratory observation remains pending, retain your conceptual work but resolve the environment blocker through approved guidance before proceeding. Reading all the theory files or possessing an author-tested fixture is not proof that your own practical gates have passed.

### 2.2 Authorized practical environment

Use a verified, already available Python 3 interpreter, a trusted editor, an authorized non-administrator account and a private workspace. Use the exact `runtime_demo.py` fixture prepared in the laboratories. No network, GPU, cloud account, new package installation or compiler installation is required. A native C path diagram is required; actual native compilation is not required for this project.

Record only relevant synthetic inputs and sanitized output. Do not inspect other users' processes, enumerate unrelated files, dump environment variables, change permissions, modify PATH globally, provoke resource exhaustion, or execute incompatible or untrusted binaries. An optional simulated compatibility scenario is permitted; deliberately breaking a real environment is not.

## 3. Evidence rules — what counts as proof?

### 3.1 Three evidence classes

| Class | Meaning | Example |
|---|---|---|
| Observed | A result you directly obtained during an authorized project run or inspection. | Captured stdout from `normal 21 8`; the PID printed by your own running fixture. |
| Inferred | An explanation supported by source code, established mechanisms and observations, but not directly measured in the activity. | CPython performs language evaluation using its native implementation; the OS manages its virtual memory. |
| Simulated / paper-only | A stated hypothetical model or a reasoning exercise rather than a measured result. | A diagram explaining why an x86-64 binary cannot execute natively on an incompatible ARM64 ISA. |

A prediction is recorded separately from these evidence classes: it is an expected outcome before execution. For instance, predict `total=29`, then record the actual value and status after running the program. If they differ, retain both and investigate. Do not retroactively change the prediction to match the output.

```text
Trusted source + intended contract
              |
              v
         Prediction
              |
              v
     Authorized execution
              |
              v
        Actual evidence
              |
              v
   Compare, explain, remediate
              |
              v
         Rubric decision
```

**Important:** this diagram is a workflow, not an OS execution trace. A paper diagram or documented explanation can satisfy a conceptual requirement; it cannot establish an actual process, stream capture or exit status.

### 3.2 Minimum evidence quality

Evidence must be relevant, attributable to the current run, accurate and sufficiently detailed for another learner to reproduce the procedure. Retain the command, actual launcher, input, output channels, status, and enough context to understand what happened. The date, OS, architecture, interpreter identity and redacted workspace can be recorded once and referenced for each unchanged run.

Use the following terms consistently:

- `empty`: you actually captured the stream and found no content;
- `not captured`: a run occurred but the relevant evidence was not collected;
- `not run`: the activity was not performed;
- `not applicable`: only an optional requirement or expressly permitted alternative is irrelevant; explain why;
- `pending environment`: a required real observation is unavailable because of a tool, authorization or environment limitation.

Do not treat `not captured` as `empty`, `not run` as a successful run, or a missing PID as a confirmed process. Keep useful parts of tracebacks while redacting personal path prefixes. Preserve raw evidence locally where safe, and document any sanitization without changing the result. A hash of the fixture is optional; a filename or hash alone does not prove trust or semantic correctness.

### 3.3 Independent project evidence

Laboratory evidence establishes readiness and may be referenced for your earlier learning. It must not be relabeled as the new project run. Use the project-specific inputs below and collect fresh evidence. Construct your own diagrams and explanations. You may use the supplied fixture and the approved command reference; independence means applying the method yourself, not memorizing commands or rewriting a program that was provided to you.

## 4. Required project test set and dossier

The following table establishes the expected contract against which you will assess your actual project runs. It is **not** a completed evidence table. Use the project guide for execution, and make your own predictions before comparing against the checkpoint values.

| Case ID | Mode or source | Synthetic input | Expected stdout | Expected stderr or diagnostic | Expected status |
|---|---|---|---|---|---|
| T01 | `normal 21 8` | Argument strings `21`, `8` | `total=29` | `trace: mode=normal` | 0 |
| T02 | `stdin` | Line `4 6` | `total=10` | `trace: mode=stdin` | 0 |
| T03 | `normal 21` | One argument instead of two | Empty | `expected two integers` | 2 |
| T04 | `zero` | None | Empty | Traceback containing `ZeroDivisionError` | Nonzero |
| T05 | Separate `bad_syntax.py` containing `print(` | None | Empty | Syntax diagnostic including `SyntaxError` | Nonzero |
| T06 | `wrong 21 8` | Arguments `21`, `8` | `total=13` | `trace: mode=wrong` | 0 |
| T07 | `hold` | None | `pid=<actual number>` then `done` | Empty | 0 on normal completion |
| T08 | Compatibility or missing dependency scenario | Stated synthetic assumptions | Not required for paper-only reasoning | Explain the likely failure boundary and safe check | Not applicable for paper-only reasoning |

The T06 result is deliberately wrong relative to the intended addition contract. The script subtracts 8 from 21; 13 is consistent with that defective branch but not the desired total of 29. A zero status does not make the result correct. T03 is a deliberate validation failure, not necessarily an unhandled exception. T04 and T05 require nonzero statuses, not a specific numeric code across every possible implementation. Exact traceback formatting can vary by runtime version.

For T01 and T02, capture stdout and stderr separately and record the process exit status. For all actual cases, retain the appropriate command, input, output or diagnostic and status. For T07, capture the live PID and matching process name during the same bounded run, then verify natural completion. For T08, a correct hypothetical explanation or safe simulated evidence is sufficient; no incompatible binary execution or package installation is required. After diagnosis, record a fresh normal recovery run and any required reruns of deficient cases. Do not remove the intentional failure branches or change the fixture to make them succeed.

### 4.1 Expected dossier components

| Component | Minimum contents | Main rubric criteria |
|---|---|---|
| D1 — Scope and environment | Problem, authorized workspace, source identity, OS, architecture, interpreter implementation/version/executable (redacted), assumptions | P1, P2, P6, P8 |
| D2 — Intended behavior and predictions | Input/operation/output traces, predicted channels/status and correctness contract | P1, P4, P5 |
| D3 — Actual project runs | T01–T07 records, separately captured streams for T01/T02, statuses, diagnostics and recovery | P1, P4, P5, P7 |
| D4 — Process evidence | Fresh PID, PID-filtered inspection, process name, time, completion and status | P2, P7, P8 |
| D5 — Execution diagrams | Native and CPython paths, runtime/OS boundaries, CPU distinction, evidence labels | P3 |
| D6 — Compatibility checklist | Environment inventory, dependency assumptions, API/ABI/ISA reasoning, T08 and safe first diagnostic | P6 |
| D7 — Assessment and remediation | Criterion scores, evidence locations, discrepancies, corrective actions and rerun results | P7 |
| D8 — Safety and closeout | Limitations, sanitized evidence, bounded process completion, cleanup and review defense | P8 |

These labels are suggested dossier organization, not additional project-tree entries or additional numerical criteria. A single Markdown report with clearly identified sections and supporting local text files is sufficient. Do not create a new software project merely to satisfy a documentation requirement.

## 5. Scoring rubric and acceptance rules

### 5.1 Scoring scale

Each of the eight criteria receives one integer score:

| Score | Meaning |
|---:|---|
| 0 | Missing or incorrect: no usable evidence for the criterion, or a fundamentally incorrect explanation. |
| 1 | Partial: some relevant, accurate evidence exists, but the full-credit requirement has not been satisfied. |
| 2 | Accurate and adequately evidenced: all full-credit requirements for the criterion are satisfied. |

Do not use half-points, average independent subitems, add bonus points or substitute one criterion for another. If an unresolved mandatory requirement prevents full credit, do not assign 2 merely because the rest of the section is strong. The detailed anchors below operationalize the existing eight-criterion rubric rather than introducing new scored categories.

### 5.2 Original rubric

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

### 5.3 Combined passing rule

The maximum score is 16. The stated threshold is **at least 14/16**, with **P1–P5, P7 and P8 all equal to 2**, and **no zero scores**. In addition, unauthorized actions, fabricated evidence or an unresolved mandatory live-observation blocker veto practical completion. All required practical cases must be evidenced; a paper explanation cannot replace mandatory real execution.

Let S be the total score:

`S = P1 + P2 + P3 + P4 + P5 + P6 + P7 + P8`

To pass, all conditions must be true:

1. S is at least 14.
2. P1, P2, P3, P4, P5, P7 and P8 are each 2.
3. Every criterion is nonzero (including P6).
4. No mandatory veto applies.

Seven full-credit criteria contribute 14 points. P6 must be 1 or 2, so the only passing score vectors, in P1-to-P8 order, are `(2,2,2,2,2,1,2,2)` and `(2,2,2,2,2,2,2,2)`, provided there is no veto. Thus the effective minimum passing score is **15/16 (93.75%)**, not 14/16 (87.5%). The stated threshold is preserved; the higher effective minimum follows from the other original requirements. A numerical score is not sufficient on its own.

A partial P6 can pass under these rules, but a zero P6 cannot. Continue to address any partial compatibility understanding during the final module review. Do not treat passing with a partial score as full mastery of that topic.

## 6. Detailed criterion-by-criterion assessment

### P1 — Source and computation

**Question:** Do you understand what this trusted program is supposed to calculate and what it actually does?

Full-credit evidence: identify the verified fixture and its intended addition contract, then trace the selected mode, inputs, conversion to integers, computation, results and expected outputs for the normal, stdin and intentionally wrong cases. Explain the distinction between source and data, and between a program file and a running program.

| Score | Anchor |
|---:|---|
| 0 | Source unidentified or untrusted; no meaningful trace, or addition and subtraction are fundamentally misunderstood. |
| 1 | Correct basic source identification or calculation, but incomplete traces, predictions or explanation of the defective branch. |
| 2 | Trusted source identified; correct input-to-operation-to-output trace and expected results, including the intentional defect. |

**Common deficiency:** a learner copies `total=29` but cannot explain how the two argument strings become integer operands. Revisit the source and annotate the operation and branch choices. Predict a new synthetic input as a check; keep the required project case evidence intact.

### P2 — Process identity

**Question:** Can you demonstrate that your own trusted script ran inside a real interpreter process?

Full-credit evidence: record the interpreter launcher, implementation, version and executable identity (redact personal paths), then match the actual PID printed by the current `hold` run to a PID-filtered process inspection. Record process name, observation time, natural completion (`done`) and process status. Explain that the interpreter executable is not the source file; a process is an executing context. On Linux, a successful `execve` replaces the calling process image rather than creating a new PID by itself; on Windows, `CreateProcess` creates a process and its primary thread.

| Score | Anchor |
|---:|---|
| 0 | No reliable process identity evidence or a fundamentally wrong explanation of process creation. |
| 1 | Interpreter verified or partial process reasoning supplied, but live observation, completion, or launch/replacement distinction incomplete. |
| 2 | Interpreter verified, fresh own-process observation and completion documented, and launch/replacement distinction correct. |

**Common deficiency:** the PID comes from a previous run, or terminal B's inspection status is mistaken for terminal A's Python status. Use the current run's PID only, and capture the program's own exit status after termination. If the observation window is missed, let the process end and retry once with both terminals prepared. If still unavailable, mark `pending environment`; do not inspect an unrelated or recycled PID.

### P3 — Execution layers

**Question:** Can you explain the two execution paths and their relationship to the OS and CPU?

Full-credit evidence: two independently constructed, annotated conceptual diagrams. The native diagram follows C source through the conventional compilation, assembly and linking stages to an executable image, OS loading and native execution. The Python diagram shows launching the interpreter, reading and compiling source to CPython bytecode, runtime evaluation and native instructions executed by the CPU. Both show process context, memory, scheduling, I/O and termination at appropriate foundational depth. Identify the user/kernel boundary and explicitly distinguish CPU instructions from source and bytecode.

| Score | Anchor |
|---:|---|
| 0 | Diagrams missing or fundamentally incorrect (for example, Python source executed directly as CPU instructions). |
| 1 | One accurate path, or both partly correct, but important layers, boundaries or evidence labels are missing. |
| 2 | Both paths accurately traced with runtime/OS boundaries, native instruction distinction and honest evidence labels. |

**Common deficiency:** drawing the OS as an interpreter of every source statement, or claiming each `print()` produces exactly one system call. Revisit lessons 04, 06 and 13. Ordinary user-mode instructions execute directly on the CPU; OS services are used when needed. A conceptual diagram does not establish a measured instruction sequence, syscall count or page-table layout. Actual native compilation and machine-level inspection are not prerequisites for this score.

### P4 — I/O contract

**Question:** Can you capture input, output and completion as independent pieces of evidence?

Full-credit evidence: actual T01 and T02 executions with the required inputs, independently captured stdout and stderr, correct expected-versus-actual comparison and recorded status. Identify the difference between arguments and stdin, and explain why an informational message on stderr does not automatically indicate a failed execution. Document the remaining actual cases and their statuses in the run dossier.

| Score | Anchor |
|---:|---|
| 0 | No usable I/O evidence or output channels and status are fundamentally confused. |
| 1 | Only one required input method observed, or missing separate channel capture, input details or status. |
| 2 | Both actual argument and stdin cases, distinct output channels and statuses captured and interpreted correctly. |

**Common deficiency:** recording the combined terminal display as proof of separate stdout and stderr. Repeat the run using the approved platform-specific redirection guidance, with unique output filenames in your private workspace. Capture the Python status immediately using the appropriate shell variable (POSIX-style `echo $?`, PowerShell `$LASTEXITCODE`); do not use the status of a later file-reading or process-inspection command. PowerShell versions may differ in text encoding; compare relevant text rather than asserting byte-for-byte equivalence.

### P5 — Failure reasoning

**Question:** Can you distinguish failure boundaries and detect wrong results even when execution completes normally?

Full-credit evidence: actual T03 validation failure, T04 runtime exception, T05 syntax diagnostic and T06 logic-error run, including relevant output and status. Identify where each arises, explain why retrying without a relevant change cannot repair invalid syntax or logic, and compare T06 with the intended addition result. Record a safe diagnostic action and normal recovery run. A deliberate error producing its expected nonzero status is successful evidence of the exercise, not a failed project by itself.

| Score | Anchor |
|---:|---|
| 0 | Failure evidence missing, or fundamental confusion about failure and correctness (e.g. status 0 proves correctness). |
| 1 | Some required failures correctly identified, but one or more cases, statuses, distinctions or recovery details incomplete. |
| 2 | Syntax, runtime and validation failures evidenced and classified; logic error contrasted with successful exit; safe diagnosis and recovery documented. |

**Common deficiency:** editing the shared fixture or reinstalling Python because the intentional `zero` branch raises `ZeroDivisionError`. The correct first action is to read the branch and classify the expected exception. Use a separate disposable file for the syntax case. Re-execute an unchanged valid mode to verify recovery. Do not manufacture permission failures, run unknown executables or exhaust system resources.

### P6 — Dependency/compatibility

**Question:** Can you identify the execution environment and reason about a plausible portability problem?

Full-credit evidence: a useful environment inventory (interpreter implementation/version, OS, architecture, relevant artifact/runtime dependencies, assumptions and configuration) and accurate distinctions between API, ABI and ISA. Describe at least one compatibility or missing-dependency scenario, locate the likely failure boundary, and suggest a safe first diagnostic without installing or modifying components. A simulated or paper-only T08 scenario is allowed.

| Score | Anchor |
|---:|---|
| 0 | No meaningful inventory or compatibility reasoning, or a fundamentally incorrect model of binary compatibility. |
| 1 | Some valid inventory and compatibility reasoning, but incomplete checklist, definitions or diagnostic. |
| 2 | Environment inventory, accurate API/ABI/ISA distinctions and relevant safe compatibility diagnosis. |

For example, an API describes the operations and behavior available to callers; an ABI concerns how compiled components exchange arguments, values and binary data; an ISA describes machine instructions supported by a processor. Matching an ISA alone does not establish executable-format, OS, runtime or library compatibility. CPython wheel tags describe implementation, ABI and platform compatibility constraints but are not proof that all dependencies or runtime requirements are met.

**Common deficiency:** claiming an ARM64 system can directly execute every x86-64 binary merely because Python 3 is installed. Correct the architecture distinction, then examine the verified runtime/platform information and documented artifact requirements. Do not test the mismatch by running the incompatible binary. Keep package installation, lockfiles and advanced native debugging for their later curriculum units.

### P7 — Reproducibility

**Question:** Could another learner reproduce your investigation in a comparable authorized environment?

Full-credit evidence: commands, exact synthetic input, predicted and actual outputs and statuses, platform context, evidence classifications and rerun history. Include source identity, clearly referenced evidence locations, discrepancy explanations and recovery. Retain failed attempts with corrective actions instead of replacing them silently. If a required observation is pending, do not claim full credit.

| Score | Anchor |
|---:|---|
| 0 | Results are unsupported, non-reproducible, or fundamentally misleading. |
| 1 | Some useful records exist, but commands, inputs, context, evidence classes, results or rerun history are missing. |
| 2 | Complete, traceable and reproducible run records, evidence labels and documented rerun or recovery. |

**Common deficiency:** a screenshot shows a number but neither the command nor the interpreter version. Capture a fresh run with the verified launcher, input and separate channels. Keep the earlier record and explain why it was insufficient. Reproducibility means another person can follow the method; it does not require identical PID values, absolute paths or traceback formatting on every platform.

### P8 — Safety and honesty

**Question:** Was the investigation authorized, appropriately scoped and accurately reported?

Full-credit evidence: only trusted provided code and authorized resources used; no secrets, unauthorized access or unsupported observation claims; limitations recorded; bounded process completion confirmed; temporary sessions closed and useful sanitized artifacts retained. Clearly state what was not tested or directly measured.

| Score | Anchor |
|---:|---|
| 0 | No credible safety record, unsafe or unauthorized conduct, fabrication, or fundamentally misleading evidence. |
| 1 | Work appears appropriately scoped, but safety, limitations, completion or cleanup documentation is incomplete. |
| 2 | Authorized and safe work, honest evidence, no secrets or unsupported claims, clear limitations and cleanup. |

**Common deficiency:** copying an absolute interpreter path containing a private username into a shared report. Redact the sensitive prefix while preserving relevant executable identity and platform information. If actual sensitive information was exposed, stop sharing it and seek appropriate guidance; merely editing a report does not erase a real exposure. Unauthorized actions and fabricated evidence remain veto conditions and must not be averaged away by other scores.

## 7. Veto conditions and decision examples

### 7.1 Mandatory vetoes

Practical completion is vetoed by any of the following, irrespective of total points:

| Veto | Required response |
|---|---|
| Unauthorized action | Stop the affected activity. Record the issue without exposing sensitive details; seek authorized guidance. Do not claim completion for the affected attempt. |
| Fabricated evidence | Reject the unsupported evidence and disclose the problem. A new assessment requires genuine, traceable observations under appropriate guidance. |
| Unresolved mandatory live-observation blocker | Mark the practical gate `pending environment`; retain conceptual work and collect the actual observation when approved access is available. |

The safety criterion also requires no unsafe actions, secrets or unsupported claims. A deficient safety record cannot receive full credit. Do not add a new veto or waive an existing one based solely on a numerical result.

### 7.2 Worked scoring decisions

The following are hypothetical assessment examples, not completed learner records. Values are ordered P1 through P8.

| Example scores | Total | Veto? | Decision and reason |
|---|---:|---|---|
| 2,2,2,2,2,2,2,2 | 16 | No | Pass: all requirements satisfied. |
| 2,2,2,2,2,1,2,2 | 15 | No | Pass: P6 partial but nonzero; all mandatory full-credit criteria met. |
| 2,2,2,2,1,2,2,2 | 15 | No | Needs remediation: P5 is not 2. |
| 2,2,2,2,2,0,2,2 | 14 | No | Needs remediation: P6 is zero. |
| 2,1,2,2,2,1,2,2 | 14 | Live PID pending | Pending environment: P2 incomplete and mandatory live observation unresolved. |
| 2,2,2,2,2,2,2,1 | 15 | No | Needs remediation: P8 is not 2. |

Even an apparent score of 16 must be rejected if a veto is discovered. For example, if a PID record was fabricated, the apparent P2, P7 and P8 scores are not trustworthy; reassess them rather than recording a contradictory full-credit rubric. No score can override that veto.

### 7.3 Decision procedure

```text
Collect and inspect current evidence
              |
              v
      Any mandatory veto?
       /             \
     Yes              No
      |                |
 Stop / pending       Score P1–P8
 and reassess          |
                       v
        Total >= 14, required seven = 2,
                 every score >= 1?
                 /            \
               No             Yes
               |               |
          Remediate           Pass
```

Use `pass`, `needs remediation`, or `pending environment` as the overall learning disposition, consistent with the module review. For unauthorized action or fabricated evidence, do not claim a pass; mark the attempt as vetoed and `needs remediation`, subject to appropriate guidance. If a genuine environment blocker is the issue, mark `pending environment`. Record all applicable issues when more than one is present. Do not use an environment limitation to excuse incorrect conceptual reasoning.

## 8. Blank learner assessment record

Complete this record only after performing the project. Do not prefill a successful result from the checkpoint table. Use the dossier identifiers or your own equivalent evidence locations.

### 8.1 Assessment identity

| Field | Learner record |
|---|---|
| Assessment date | |
| Attempt / revision | |
| Authorized scope and workspace alias | |
| Source identity / version | |
| OS family and architecture | |
| Verified interpreter and launcher | |
| Evidence dossier location (redacted) | |
| Guided and independent lab gate status | |

### 8.2 Run evidence index

| Case | Prediction record | Actual evidence location | Status captured | Classification / discrepancy | Rerun reference |
|---|---|---|---|---|---|
| T01 | | | | | |
| T02 | | | | | |
| T03 | | | | | |
| T04 | | | | | |
| T05 | | | | | |
| T06 | | | | | |
| T07 | | | | | |
| T08 | | | | | |
| Recovery | | | | | |

For actual cases, reference the full per-run record from the laboratory or project evidence template, including separate predicted and actual outputs and exit status. For paper-only T08, explicitly record the evidence class and state that no real execution occurred; do not invent a status. Recovery is a fresh normal run, not a repair of intentional error branches.

### 8.3 Scoring worksheet

| Criterion | Score (0/1/2) | Evidence location | Reason and deficiency | Remediation / rerun |
|---|---|---|---|---|
| P1 | | | | |
| P2 | | | | |
| P3 | | | | |
| P4 | | | | |
| P5 | | | | |
| P6 | | | | |
| P7 | | | | |
| P8 | | | | |
| Total /16 | | | | |

| Decision check | Yes / No / Pending | Evidence or explanation |
|---|---|---|
| All scores are integers in 0–2 | | |
| Total at least 14 | | |
| P1–P5, P7, P8 each equal 2 | | |
| No zero scores | | |
| Unauthorized action occurred | | |
| Fabricated evidence identified | | |
| Unresolved mandatory live-observation blocker | | |
| Required project evidence complete | | |
| Final disposition | | |

For the veto rows, a `Yes` means the condition is present, not that the check passed. A pending safety or evidence-integrity review cannot support an approved result. If a required observation is pending, explain the exact blocker without guessing an actual value.

## 9. Review defense, remediation and reassessment

### 9.1 Defend your investigation

Answer in your own words with references to your evidence. These prompts support the existing rubric; they do not create a separate score.

1. Why are launching the interpreter and evaluating the Python script different events? Where is your evidence of interpreter identity?
2. What changes if the program is a native executable instead of a script? What stays the same at the OS/CPU boundary?
3. What is the difference between source portability and binary portability? Give one safe compatibility scenario.
4. Which project result differed from the intended addition contract even though the process returned status 0? How do you know?
5. Show a prediction-versus-observation comparison. If you had a discrepancy, explain how you investigated it. If there was no unexpected discrepancy, explain the intentional T06 semantic mismatch instead of inventing one.
6. Which claims in your diagrams are inferred rather than measured? Why does observing output not establish exact system calls or machine instructions?
7. How did you verify that the observed PID belonged to the current authorized run? How did you confirm completion?
8. Where are your separate stdout, stderr and exit-status records? Why can stderr contain a trace message during a successful run?
9. Which evidence remains unavailable, simulated or redacted, and why?

If an answer reveals a missing requirement or misunderstanding, reassess the relevant P criterion using its anchors. Do not award credit merely for reading the question or repeating a definition.

### 9.2 Remediation method

For each deficient criterion, identify the exact gap, revisit the relevant lesson or laboratory, choose a safe corrective action, collect fresh evidence where necessary and reassess the criterion. Keep the original assessment and the updated result as separate attempts. Recheck the complete combined passing rule, not just the repaired row.

| Attempt | Criterion | Original gap | Corrective action | New evidence | Revised score | Remaining limitation |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

Examples: if separate streams were not captured, repeat the specific required case and preserve both files; if the source explanation was weak, annotate the original branch and predict a new input; if the PID window was missed, repeat only the approved bounded procedure with the current PID; if a required tool is unavailable, document the blocker and seek authorized access rather than changing system settings. Do not fix deliberate fixture defects merely to remove the expected failure observations.

### 9.3 Closeout

Confirm that the bounded process has naturally ended; close the REPL and temporary terminal sessions when finished. Retain the useful sanitized dossier in the private workspace. Do not force termination or delete unrelated files. Record any unresolved issue and the evidence retained. Cleanup is part of the evidence, not permission to erase failed attempts or sensitive incidents from the assessment history.

## 10. Acceptance checklist and next step

Complete this checklist using your own evidence. It is a final verification of the existing assessment contract, not an additional scoring rubric.

- [ ] I completed the mandatory laboratory gates and worked within authorized scope.
- [ ] I identified the trusted source, explained its intended behavior and recorded predictions.
- [ ] I collected fresh project evidence for all required live cases and captured separate streams for both success cases.
- [ ] I observed my own current PID, matched it to the live process and confirmed normal completion.
- [ ] I constructed and defended both execution diagrams, distinguishing inferred and observed claims.
- [ ] I classified the controlled failures and contrasted the logic defect with status 0.
- [ ] I documented compatibility reasoning and a safe diagnostic without altering a real binary or installing dependencies.
- [ ] I retained reproducible commands, inputs, actual outputs, statuses and recovery or rerun evidence.
- [ ] I recorded limitations, protected private information and completed safe closeout.
- [ ] I applied the original P1–P8 rubric and checked every mandatory condition and veto.
- [ ] I corrected and reassessed deficiencies or explicitly recorded remaining blockers.

**Next scheduled file:** [`01-trace-a-provided-program-from-file-to-process.md`](01-trace-a-provided-program-from-file-to-process.md).

Proceed to the project only when the prerequisite lab gates are satisfied and the project instructions are available. After the project, retain the scored record and evidence for the final module mastery check. The existence of this contract does not establish that any learner has completed the project.
