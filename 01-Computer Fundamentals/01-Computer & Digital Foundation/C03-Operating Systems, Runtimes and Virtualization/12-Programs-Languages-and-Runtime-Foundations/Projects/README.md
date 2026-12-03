# Practical Project — Orientation and Readiness

**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**File:** `Projects/README.md`  
**Version:** 1.0

## 1. Purpose and project charter

You have studied the individual layers of program execution and practised examining them in the guided and independent laboratories. This project brings those layers together into a coherent, reproducible explanation of a real program running on a computer.

### 1.1 Business and engineering problem

Imagine a teammate has been given a short Python script. The script prints a number, but the teammate needs more than the number itself. They want to understand what happens when the script starts, which interpreter runs it, how its inputs reach the computation, how outputs and errors are reported, and why the same program might fail on another machine. They also want to know whether a successful execution necessarily means the calculation is correct.

Your role is to investigate the supplied program and communicate evidence that answers those questions. Your final deliverable is a **program execution dossier**: a small, organized report containing source identity, observations, diagrams, reasoning, reproducible commands, failure analysis, compatibility considerations and a self-assessment against the project criteria.

This is a foundational systems investigation, not a requirement to build a new application. The engineering skill is understanding the boundaries between code, runtime, operating system and hardware, then defending conclusions using trustworthy evidence.

### 1.2 Why the project matters

| Engineering situation | How this project develops a relevant skill |
|---|---|
| A data-processing job produces an unexpected total | Separate successful execution from correctness of the transformation. |
| A service fails during startup | Locate the likely failure boundary: source, interpreter, dependency, executable loading or application execution. |
| A Python tool works on one workstation but not another | Compare runtime identity, platform and dependency assumptions. |
| An inference service emits diagnostic messages | Distinguish output data, diagnostic streams and process status. |
| A teammate reports an unexplained failure | Preserve the command, input, observed error, environment and reproduction steps. |

The project does not make you a production runtime engineer. It establishes a mental model and evidence discipline you will reuse when learning programming, Linux administration, deployment, data engineering and AI infrastructure.

### 1.3 Learning outcomes

After completing the project and meeting its acceptance criteria, you should be able to:

- Identify a trusted source artifact and describe its intended computation.
- Explain how a launcher starts an interpreter and how the interpreter evaluates a script.
- Observe your own live process and distinguish process creation from program-image replacement.
- Trace the input, runtime, virtual memory, CPU, OS-backed I/O and exit boundaries without claiming measurements you did not make.
- Demonstrate both command-line and standard-input invocation, capturing output and status separately.
- Classify syntax, validation, runtime and logic failures and propose safe first diagnostic actions.
- Compare native and interpreted execution paths and explain API, ABI and ISA compatibility at foundational depth.
- Deliver sanitized, independently collected evidence that another authorized learner could use to reproduce your investigation.

## 2. Project navigation and required order

The original project directory is:

```text
Projects/
├── 01-trace-a-provided-program-from-file-to-process.md
├── README.md
└── project-acceptance-criteria.md
```

The directory listing is not the execution order. Read the files in the following learning order.

| Order | File | Responsibility |
|---:|---|---|
| 1 | `README.md` (this document) | Understand the charter, boundaries, prerequisites, deliverables and preparation. |
| 2 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Understand the assessment contract, evidence requirements and conditions for passing. |
| 3 | [01-trace-a-provided-program-from-file-to-process.md](01-trace-a-provided-program-from-file-to-process.md) | Follow the project instructions, collect new evidence, prepare the report and evaluate the result. |

Read both the charter and the acceptance criteria before executing the project. If the acceptance or project file is not yet supplied, mark that stage pending; do not invent procedures or award yourself a score. This orientation summarizes the roadmap's assessment contract; the dedicated acceptance criteria will govern detailed assessment.

### 2.1 Position within the module

```text
14 theory lessons + lesson mastery checks
                  |
                  v
           Guided laboratory
                  |
                  v
         Independent laboratory
                  |
                  v
     Project orientation (this file)
                  |
                  v
        Read acceptance criteria
                  |
                  v
      Execute and document project
                  |
                  v
      Evaluate, remediate, reassess
                  |
                  v
  Formative questions and module review
```

The project is not a substitute for the laboratories. The guided lab teaches the procedure; the independent lab checks whether you can transfer that procedure; the project evaluates whether you can integrate the evidence and explain the system as a whole.

## 3. Prerequisites and readiness diagnostic

Use the [module README](../README.md), [laboratory orientation](../Labs/README.md), [guided laboratory](../Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md) and [independent laboratory](../Labs/02-independent-practice-and-evidence.md) to locate prior learning records. The module's foundational scope assumes the upstream computing, CPU, memory, process, filesystem and shell modules have been studied at their intended depth.

### 3.1 Relevant theory to revisit

Do not reread every lesson mechanically. Identify the weak link in your understanding and revisit the corresponding material.

| Concepts to retrieve | Lesson or lessons |
|---|---|
| Program, data, instructions, source versus process | [01](../01-programs-data-and-instructions-mental-model.md) |
| Source, assembly, native instructions and ISA | [02](../02-high-level-languages-assembly-and-machine-language.md) |
| Translators and interpreters | [03](../03-source-code-compiler-assembler-and-interpreter.md) |
| Build, linking, loading and artifact roles | [04](../04-compilation-linking-and-loading-overview.md), [05](../05-executables-object-files-and-shared-libraries.md) |
| Bytecode, virtual machines and execution strategies | [06](../06-runtime-virtual-machines-bytecode-and-jit-intuition.md) |
| Interpreter identity and script execution | [07](../07-python-interpreter-and-repl-orientation.md) |
| Program startup, memory and process lifetime | [08](../08-what-happens-when-a-program-starts.md) |
| Function calls, frames and tracebacks | [09](../09-function-calls-stack-frames-and-return-address-intuition.md) |
| Arguments, environment, streams and exit status | [10](../10-arguments-environment-and-standard-streams.md) |
| Dependencies and error classification | [11](../11-application-dependencies-and-runtime-compatibility.md), [12](../12-syntax-errors-runtime-errors-and-system-errors.md) |
| Integrated execution trace and compatibility | [13](../13-tracing-source-to-operating-system-to-cpu.md), [14](../14-api-abi-and-binary-compatibility-fundamentals.md) |

### 3.2 Readiness questions

Answer in your own words before starting the assessed runs.

1. How does a stored script differ from its executing process?
2. What is the difference between the shell command that launches Python and the interpreter executable?
3. What does the CPU execute while CPython evaluates Python code?
4. Why does successful Linux `execve` replace a process image rather than create a new PID by itself? How does this differ from Windows process creation through `CreateProcess`?
5. How do command-line arguments differ from stdin? How do stdout, stderr and exit status differ?
6. What does a live, PID-filtered process snapshot establish, and what does it not establish?
7. How would you distinguish a syntax error, a runtime exception and a correct-looking but semantically wrong result?
8. Why are matching Python major versions or matching CPU architectures not sufficient to establish complete binary compatibility?
9. What is the difference between predicted, observed, inferred and simulated evidence?
10. Why must project observations be collected independently rather than copied from earlier labs?

Use the theory and laboratory files to resolve weak answers. If you cannot safely run a trusted local script, identify its interpreter, capture both output channels and record a status, return to the relevant lab. An unavailable practical environment is a blocker, not a reason to fabricate results.

### 3.3 Required laboratory readiness

All mandatory guided and independent laboratory gates must pass before beginning the assessed project. The optional paper-only environment activity remains permitted when its explanation and evidence classification are complete. Mandatory live process observation cannot be replaced with paper work.

You may read this orientation and prepare the report structure while a practical blocker is unresolved, but do not claim readiness to execute or complete the project until the blocker is resolved through the authorized learning environment.

## 4. Project scope and safety agreement

### 4.1 In scope and out of scope

| In scope | Outside this project's scope |
|---|---|
| Read and explain the supplied Python fixture | Write a compiler, interpreter or new production application |
| Execute trusted local code using an existing verified launcher | Install packages, change global PATH or upgrade runtimes |
| Compare native and CPython execution paths using diagrams | Build or execute incompatible native binaries |
| Observe your own bounded process | Inspect unrelated processes, terminate other tasks or elevate privileges |
| Diagnose intentionally controlled failures | Deliberately cause permission failures, resource exhaustion or system disruption |
| Explain or safely simulate compatibility constraints | Modify real system libraries or experiment with unsafe native interoperability |
| Prepare a private report with sanitized evidence | Publish sensitive logs or send local information to external services |

No paid services, cloud accounts, GPUs, network requests, administrator rights or new package installations are required. The core project needs an authorized local Python 3 environment, a suitable shell, a text editor and a way to inspect a known own PID. A native compiler is not required: the native path is a conceptual comparison.

### 4.2 Prepare a private workspace

Use the authorized private workspace established in the earlier curriculum. Create or choose a dedicated project working folder with no unrelated files, using the previously learned safe filesystem procedures. Keep the curriculum documents separate from your working evidence. A possible organization is shown below; these are learner-created artifacts, not additions to the curriculum project tree or required filenames.

```text
private-runtime-project/       (learner workspace)
├── runtime_demo.py            (trusted unchanged fixture)
├── bad_syntax.py              (separate disposable syntax case)
├── evidence/                 (sanitized run records)
└── project-report.md          (your dossier; example name)
```

Choose a private output location, either a simple Markdown report or plain-text notes with clearly identified sections. Use distinct filenames or case identifiers for each capture so that a later run does not overwrite earlier evidence. Verify that output paths point inside your workspace and will not overwrite anything important. Never remove an existing file just to force a missing-file test to succeed.

### 4.3 Protect information and resources

Use only synthetic inputs. Do not print the complete process environment, disclose credentials, capture other users' information, or include unnecessary absolute paths, hostnames or account identifiers in your report. If a traceback contains private path components, redact those components consistently while retaining the exception class and relevant failing line. Label redaction rather than pretending the sanitized output is byte-for-byte original.

Inspect only the PID printed by your current bounded fixture run while it is still active. If the process has already ended, do not investigate the old PID: identifiers may be reused. Follow the lab's safe rerun procedure, and allow the fixture to terminate naturally. Do not extend its sleep, induce resource pressure, or force termination as part of the project. Stop if the environment is unauthorized or a required procedure cannot be performed safely.

## 5. Trusted fixture and environment preparation

### 5.1 Source identity

The project reuses the original `runtime_demo.py` supplied in the roadmap and reproduced in the [laboratory orientation](../Labs/README.md). Do not rewrite it for this project. In particular, the `wrong` branch is intentionally defective relative to the addition contract: changing it before the investigation would remove the evidence you are meant to analyze.

Read the entire trusted source again before execution. Verify that the workspace copy matches the supplied text, not just its filename. You may use a recorded hash to identify a version, but a hash is only useful for matching against an independently trusted reference; it does not establish that unknown code is safe. Record how you established source identity and whether any local discrepancy remains. Obtain a fresh copy in the private workspace from the supplied learning material if required; retain evidence of any discrepancy rather than silently overwriting an unexpected file.

The separate syntax-error example will use a disposable file containing `print(`. Never replace the shared fixture with this example. The detailed creation and execution procedure belongs in the project file.

### 5.2 Verify the environment

Use the same already-approved interpreter discovery procedure from lesson 07 and the labs. Confirm the actual runtime rather than assuming the command name tells you its implementation or version.

The following read-only examples use the verified launcher. Replace `python3` or `py -3` if the approved launcher on your system differs. Run commands in a shell, not at a Python interactive prompt; do not type the prompt markers. Do not install Python just to complete this orientation.

| Purpose | Linux/macOS shell | Windows PowerShell |
|---|---|---|
| Check version | `python3 --version` | `py -3 --version` |
| Check interpreter identity | `python3 -c "import sys; print(sys.executable)"` | `py -3 -c "import sys; print(sys.executable)"` |
| Identify implementation, OS family and machine description | `python3 -c "import platform; print(platform.python_implementation(), platform.system(), platform.machine())"` | `py -3 -c "import platform; print(platform.python_implementation(), platform.system(), platform.machine())"` |

The machine description is environment-reported; it is not proof of every hardware capability or of the architecture of every binary installed on the system. Record relevant limitations, for example if the interpreter runs in an emulated environment. Redact private path components in your report.

Do not run project-specific assessed cases during orientation. Once you have checked the environment, read the acceptance criteria and project instructions, then record fresh observations as directed there.

### 5.3 Environment and assumptions header

Prepare this blank record now and populate it from your own environment. An empty field does not mean a check passed.

| Field | Your record |
|---|---|
| Project date and run identifier | |
| OS family and machine architecture description | |
| Python implementation and version | |
| Verified launcher and sanitized executable identity | |
| Shell and relevant version if known | |
| Redacted project working directory | |
| Trusted fixture origin and identity check | |
| Fixture hash/version (optional) | |
| Required local modules and environment assumptions | |
| Authorized PID observation method | |
| Known limitations or readiness blockers | |

## 6. Project workflow and independent evidence

The detailed executable procedure will be provided in the project file. This section describes the engineering workflow so that you understand why each stage exists before you begin.

| Stage | Objective | Expected type of deliverable |
|---:|---|---|
| 1 | Inspect the trusted source and define its intended addition behavior | Source identity and input/operation/output contract |
| 2 | Identify the local execution environment | Sanitized environment and assumptions header |
| 3 | Perform independent success, input-stream and controlled failure runs | Predictions, commands, actual stdout/stderr/status and discrepancy notes |
| 4 | Observe the bounded process | Fresh PID snapshot, completion evidence and limitations |
| 5 | Construct native and Python execution-path diagrams | Two annotated conceptual diagrams and explanation of the OS boundary |
| 6 | Evaluate dependencies and compatibility | Checklist and at least one reasoned or simulated compatibility/missing-dependency scenario |
| 7 | Assess the complete dossier | Evidence-linked acceptance rubric and disposition |
| 8 | Remediate and rerun where needed | New evidence, explanation, updated assessment and cleanup note |

### 6.1 Reuse knowledge, not observations

You may consult prior lessons, your notes, the lab command reference and your earlier diagrams to recall the system model. The project must still contain new runs with the project-specific inputs. The guided lab's result for `normal 7 5` and the independent lab's changed-input result do not satisfy the project normal-run requirement.

For orientation, the project will require a normal argument-based invocation, a stdin-based invocation, an invalid-argument invocation, a division-by-zero exception, a separate syntax failure, an intentional logic error and a bounded `hold` invocation. The project file will provide the exact required test set and evidence procedures. The first two cases require separate stdout and stderr capture. At least one compatibility or missing-dependency scenario must be explained or safely simulated, not tested by changing a real binary.

Make predictions before performing each assessed run, retain them even if incorrect, and capture the actual results independently. Do not copy example results into the actual columns. If you need help, record the assistance and demonstrate the required independent understanding before claiming completion.

### 6.2 Capture different kinds of evidence

| Evidence class | Meaning | Example of a suitable statement |
|---|---|---|
| Predicted | Your expectation recorded before execution | I expect the two integers to be added. |
| Observed | Something you directly recorded during an authorized run | The output file contained a particular total; the launcher reported a particular status. |
| Inferred | A conclusion based on the system model and available evidence | The CPU executed the interpreter's native instructions during evaluation. |
| Simulated or paper-only | A conceptual example rather than a live measurement | A binary built for a different ISA may require a compatible execution mechanism. |

A PID snapshot does not prove which exact machine instructions executed. A printed value does not prove how many system calls occurred. A correct output for one input does not establish correctness for every input. A successful status is separate from semantic correctness. These limitations belong in the report, not hidden in a footnote.

### 6.3 Command reference for later project execution

Use the detailed project file when performing assessed runs. These are familiar command forms, not a substitute for its procedures. Substitute actual verified inputs and workspace paths; `12345` is an example PID only and must never be used literally to inspect an unrelated process.

| Task | Linux/macOS shell | Windows PowerShell |
|---|---|---|
| Capture status immediately after native command | `echo $?` | `$LASTEXITCODE` |
| Read separate capture files | `cat out.txt err.txt` | `Get-Content out.txt, err.txt` |
| Inspect current own printed PID | `ps -p 12345 -o pid,comm` | `Get-Process -Id 12345` |

Capture the script's status before running another native command. A process listing's status is not the script's status. Record the bounded script's completion in the terminal that launched it. Platform and shell versions can differ in redirection encoding and error presentation; compare the relevant textual content and actual status, not an assumed byte-for-byte transcript. Where the shell cannot provide the required evidence, use only an authorized alternative explained in the project or laboratory materials, or record the blocker.

## 7. Expected project dossier

The dossier should be concise enough for a teammate to follow, but complete enough to reproduce the investigation. A suggested report organization follows the roadmap. The numbered headings describe content, not additional required files.

| Report section | Include |
|---|---|
| 1. Problem and scope | Intended behavior, boundaries, trusted source identity, environment and assumptions. |
| 2. Expected behavior and execution paths | Input/operation/output contract, native and Python diagrams, predicted outcomes. |
| 3. Actual commands and results | Separate channels and statuses, success and failure evidence, logic error and comparison with predictions. |
| 4. Process observation and limitations | Own live PID, filtered process name, completion/status, direct observations and inferred mechanisms. |
| 5. Dependency and compatibility checklist | Implementation/version, OS, ISA, ABI, executable format, loader, required modules/libraries, relevant configuration and a safe scenario. |
| 6. Assessment and closeout | Rubric results, evidence references, remediation, rerun, unresolved limitations and cleanup. |

### 7.1 Blank per-run record

Copy the following template for each project case and each rerun. Use the environment header as a reference if its details are unchanged. Fill in expected fields before execution and actual fields afterward. Keep the original record when you rerun.

| Field | Your record |
|---|---|
| Case ID, date and phase | |
| Environment header reference | |
| Sanitized command and synthetic input | |
| Predicted stdout | |
| Predicted stderr / diagnostic category | |
| Predicted exit status | |
| Actual stdout | |
| Actual stderr / diagnostic | |
| Actual exit status | |
| Evidence location | |
| Observed facts | |
| Inferred or simulated mechanisms | |
| Discrepancy and explanation | |
| Safe corrective action | |
| Rerun case ID, result and status | |
| Remaining limitation | |

Use `empty` only if you actually verified no output in that channel. Use `not captured`, `not run`, `not applicable` or `pending environment` where appropriate. A screenshot is optional: sanitized text output is sufficient when it accurately represents the relevant observation. Do not collect unnecessary information merely to make the report appear more detailed.

### 7.2 Diagram expectations

Produce your own native and CPython diagrams. The native route should distinguish build stages and artifacts from execution. The CPython route should distinguish the script from the interpreter executable and the interpreter's internal representation. Both routes should account for process context, memory, scheduling, native CPU execution, I/O and termination. Mark the user/kernel boundary and clearly explain that not every ordinary instruction invokes the kernel.

Use arrows with labels to distinguish preparation, execution and resource interaction. A diagram is an explanatory model, not an actual instruction trace. Annotate any nodes supported by direct evidence, and label the other mechanisms as inferred. Do not claim the OS interprets every source statement, that Python bytecode is a CPU ISA, or that one `print` always produces one system call.

### 7.3 Compatibility reasoning

In your checklist, distinguish an API contract used by callers, an ABI contract for compiled components and the instruction-set contract of a processor. Consider runtime version and implementation, platform, object format, native dependency availability and relevant configuration. Matching one requirement does not prove the others are met.

Choose a hypothetical missing dependency or incompatible platform scenario. Explain the likely failure boundary, the evidence you would need to confirm it and a safe initial check. Do not install missing packages, deliberately link mismatched components or execute an incompatible binary for the sake of the report. If a scenario is simulated, label it explicitly; it can demonstrate reasoning, not actual compatibility testing.

## 8. Acceptance criteria preview

The supplied roadmap proposes an eight-criterion assessment contract for this learning project; it is not an independently verified external or professional assessment standard. The detailed scoring guidance belongs to [project-acceptance-criteria.md](project-acceptance-criteria.md), which must be read before project execution. This orientation preserves the roadmap's contract rather than introducing a different pass threshold.

| ID | Criterion | Evidence expected for full credit |
|---|---|---|
| P1 | Source and computation | Trusted source and correct input/operation/output trace with expected results |
| P2 | Process identity | Verified interpreter, own live process observation and correct launch/replacement distinction |
| P3 | Execution layers | Native and Python diagrams, runtime/OS boundaries and native instruction distinction |
| P4 | I/O contract | Actual argument and stdin cases, separated output channels and recorded statuses |
| P5 | Failure reasoning | Syntax, runtime and validation failures; logic error contrasted with successful status |
| P6 | Dependency/compatibility | Environment inventory, correct API/ABI/ISA reasoning and safe diagnostic |
| P7 | Reproducibility | Commands, inputs, predictions, observations, platform, evidence classes and rerun documented |
| P8 | Safety and honesty | No unauthorized actions, secrets or unsupported claims; limitations and cleanup recorded |

Each criterion is scored 0 (missing or incorrect), 1 (partial) or 2 (accurate and adequately evidenced). The maximum is 8 × 2 = 16. The roadmap specifies at least 14/16, with P1–P5, P7 and P8 all at score 2 and no zero scores. Those seven mandatory full-credit criteria already sum to 14 points; because P6 may not be zero, the effective lowest passing score is **15/16**. This is an implication of the existing conditions, not a replacement rubric. A score of 14/16 alone cannot pass.

Unauthorized actions, fabricated evidence or an unresolved mandatory live-observation blocker veto practical completion, regardless of the score. Paper evidence may satisfy conceptual reasoning where permitted but cannot establish mandatory live execution. These are local learning gates, not a professional certification.

Do not score the project during orientation. During the later assessment, link each criterion to actual evidence and explain partial or missing coverage. Remediate safely and reassess rather than rounding up scores or silently waiving mandatory gates.

## 9. Review defense, troubleshooting and closeout

### 9.1 Prepare to defend your report

A project is more than a collection of command outputs. Be able to explain the following from your own diagrams and observations, without simply reading a prepared answer:

- Why are launching Python and evaluating a Python script distinct events?
- Which steps would differ if the program were a native executable?
- Why is source portability not equivalent to binary portability?
- Which facts did you directly observe and which details did you infer?
- What was a prediction-versus-observation discrepancy, and how did you investigate it? If none occurred, explain how you checked that the observations matched predictions, and identify one hypothetical discrepancy and its diagnostic approach.
- Why does a zero status not establish that the computation meets its intended contract?

### 9.2 Handle blockers honestly

| Situation | First safe action |
|---|---|
| The approved Python launcher is unavailable | Record the environment blocker; revisit the approved tooling guidance. Do not change global settings or install packages as part of the project. |
| Fixture differs from supplied text | Stop before execution and re-establish source identity from the trusted learning material. |
| A command produces an unexpected result | Retain the original record, check input, source, launcher, working directory and status capture, then repeat safely if appropriate. |
| Live process finishes before inspection | Record the incomplete observation and repeat the bounded run as allowed by the lab procedure; never inspect a stale PID. |
| A shell behaves differently from the example | Record shell/version and actual text/status; revisit the platform-specific lab guidance. |
| An assessment file is unavailable | Pause assessed execution until its requirements are available; prepare only the orientation records. |
| Evidence contains private information | Keep it private, prepare a labeled sanitized representation and record the limitation. |

Use `pass`, `needs remediation` or `pending environment` when recording readiness and later gate dispositions. If you cannot safely collect mandatory evidence, the project is pending rather than complete. If an error in your reasoning is identified, revisit the relevant lesson, correct the explanation and perform a fresh independent check.

### 9.3 Closeout and retention

After project execution and assessment, close temporary REPL and terminal sessions when no longer needed, confirm the bounded invocation has ended, and retain only useful sanitized artifacts in the authorized private workspace. Do not delete unrelated files or use forced process termination. Record what you retained, your cleanup action and any unresolved limitation. Preserve original predictions and evidence alongside corrected reruns so your reasoning remains auditable.

The completed project dossier contributes to the module's integration mastery gate. The [practice questions](../practice-questions.md), [learning notes](../learning-notes.md) and [module review and mastery check](../module-review-and-mastery-check.md) remain separate requirements. Authoring or reading this project orientation does not demonstrate personal practical mastery.

## 10. Orientation completion checklist and next file

Before attempting the assessed project, confirm:

- [ ] I understand the charter, intended outcomes and project scope.
- [ ] I have met the mandatory guided and independent laboratory gates.
- [ ] I can answer the readiness questions and identify the lessons to revisit if needed.
- [ ] I have an authorized private workspace and a private report location.
- [ ] I can identify the verified launcher, interpreter version and platform, or have recorded a blocker.
- [ ] I have access to the original trusted fixture and know how to check my copy without modifying it.
- [ ] I understand that project-specific runs must produce new evidence.
- [ ] I have prepared a blank environment header and evidence template.
- [ ] I understand the difference between observed, predicted, inferred and simulated claims.
- [ ] I understand the eight assessment criteria and mandatory veto conditions.
- [ ] I know how to stop safely, record limitations and remediate discrepancies.
- [ ] I will read the dedicated acceptance criteria and project instructions before executing assessed cases.

Record your orientation disposition as `pass`, `needs remediation` or `pending environment`, along with any outstanding issue. The last checklist item is a commitment to the required sequence, not proof that you have already read a future file.

**Next scheduled file:** [project-acceptance-criteria.md](project-acceptance-criteria.md).

Read the assessment contract next. Do not begin the assessed project until its required instructions are available and your practical readiness is established.
