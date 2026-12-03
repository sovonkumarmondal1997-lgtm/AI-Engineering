# 01 — Capstone Brief and System Context

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C06-System Performance Engineering and Integrated Assessment/` |
| Module | `19-Integrated-Capstone-and-Programming-Readiness/` |
| Current file | `01-capstone-brief-and-system-context.md` |
| Previous file | `README.md` |
| Next file | `02-hardware-and-operating-system-inventory.md` |

## 1. Purpose and learning outcomes

Imagine that someone asks you to investigate a computer because a program appears to run slowly. Should you immediately buy a faster processor, reinstall Python or change an operating system setting? No. First establish what the program is expected to do, what you are permitted to investigate, what evidence would answer the question, and what would count as success.

This is the first numbered learning component of the integrated Stage 0 capstone. It teaches you to plan a safe, reproducible investigation before collecting detailed hardware inventories, tracing instructions, inspecting files, measuring resources or diagnosing incidents.

A **capstone** is an integrated learning activity in which you combine knowledge and skills from earlier lessons to solve a broader problem. In this module, your objective is to demonstrate foundational engineering capabilities, not to build an advanced AI application or optimize a production system.

By the end of this file, you should be able to:

1. Explain the purpose of a computer system investigation and formulate a precise engineering question.
2. Identify the application, workload, components, dependencies, interfaces and boundaries of an authorized system.
3. Distinguish what is technically accessible from what you have permission to inspect or change.
4. Define expected behavior, a baseline, measurable acceptance requirements, constraints, non-goals and stop conditions.
5. Distinguish observations, assumptions, hypotheses, calculations, supplied evidence and conclusions.
6. Choose an appropriate live, supplied-data or conceptual route for each capstone activity and identify what each route cannot demonstrate.
7. Produce an investigation charter, a scope diagram, a prerequisite gap register and a preliminary evidence plan.
8. Defend your plan against a new scenario independently, without inventing evidence or exceeding authorization.

The module README and this brief together form the first roadmap phase (a proposed 2–3 hours, excluding remediation). Do not repeat the entire earlier curriculum here. Revise only the concepts necessary to plan the investigation.

**Important distinction:** Completing this file demonstrates planning competence only if you actually meet its mastery criteria. It does not establish that you have completed the three capstone projects, passed either final assessment or satisfied the Stage 1 entry criteria.

## 2. Prerequisite review and curriculum integration

Read your completed Stage 0 notes and mastery records before attempting the exercises. The module numbers below refer to the original Stage 0 directories.

| Upstream module | Focused prerequisite | Application in this brief |
|---|---|---|
| `00-Stage-0-Overview/` | Study order, safe lab policy, arithmetic and mastery tracker | Establish permission, rules and readiness |
| `01-Computer-Systems-and-Digital-Literacy/` | Input, processing, output, storage, hardware/software/firmware and client/server | Build the system model and identify investigation targets |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Shell, working directory, safe commands, output and exit status | Confirm the workspace without changing unrelated files |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, authorization, privacy, integrity and backups | Establish access boundaries, stop rules and evidence handling |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host, guest, virtual resources and quotas | Avoid confusing an observed environment with its physical host |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Expected behavior, baseline, symptoms, hypotheses and verification | Plan an evidence-based investigation |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted tools, interpreter selection, environment isolation and documentation | Plan reproducible workspace verification and later handoff |

Modules 02–10, 12–13 and 16 supply the domain-specific knowledge needed later: data representation, CPU, memory, storage, boot, operating systems, runtime, networking and GPU architecture. Bring their relevant notes, but leave detailed execution and analysis to components 02–09 and the projects.

### 2.1 Required Stage 0 overview material

Locate the following original files in `00-Stage-0-Overview/` and use their actual rules, not guessed substitutes:

- `stage-prerequisites-and-learning-objectives.md`
- `safe-lab-environment-and-tooling-guide.md`
- `module-dependency-and-study-order.md`
- `progress-tracker-and-mastery-checklist.md`
- `core-prerequisite-vs-deferred-depth-mastery-matrix.md`
- `beginner-diagnostic-and-basic-arithmetic-refresher.md`
- `windows-linux-macos-command-equivalence-guide.md`

If an applicable policy document is unavailable, record that limitation. Do not assume that a proposed roadmap threshold or a generic tutorial overrides it. If permission or safe execution requirements cannot be established, restrict your work to paper and supplied examples until they are resolved.

### 2.2 Unscored prerequisite diagnostic

First answer these prompts in your own words without consulting the revision hints. Record `Demonstrated`, `Needs revision` or `Not yet observed` for each. This is a gap-finding activity, not the final knowledge assessment.

| Prompt | Revision module(s) if needed |
|---|---|
| Explain a bit versus a byte; binary versus hexadecimal. | 02 |
| Explain hardware, firmware, OS kernel and application responsibilities. | 01, 07, 08 |
| Distinguish physical from virtual memory, and RAM from cache and storage. | 05, 06, 09 |
| Distinguish a file, a program and a running process. | 08, 10, 12 |
| Distinguish an IP address from a port. | 13 |
| Explain authentication versus authorization. | 14 |
| Explain why a checksum or digest is not a recoverable backup. | 10, 14 |
| Distinguish a virtual machine from a container and guest-visible resources from host capacity. | 15 |
| Distinguish dedicated GPU memory from system RAM; explain that shared-memory designs exist. | 16 |
| Distinguish latency, throughput, capacity and utilization. | 17 |
| Distinguish an interpreter from its Python package environment and dependency isolation from security isolation. | 12, 18 |
| Explain why a successful exit status alone does not establish correct application behavior. | 11, 12, 18 |

Where safe and already authorized, revisit the earlier directory listing, synthetic-file hash and supplied Python program exercises using their approved instructions. Do not introduce new commands or install tools just for this diagnostic. For a paper-only route, write the predicted behavior and label it expected; live execution remains pending. If a prerequisite is weak, revisit its original lesson, explain a fresh example and update your gap register.

## 3. What an engineering investigation means

An **engineering investigation** is a structured process of asking a question about a system, collecting relevant evidence within agreed limits, evaluating the evidence against requirements, and reaching a justified conclusion.

It differs from merely gathering system information. A hardware inventory answers what resources are reported to exist. A performance investigation asks how a particular workload behaves under particular conditions. Troubleshooting asks why observed behavior differs from expected behavior. These activities may use overlapping tools, but their questions and evidence differ.

### 3.1 Vocabulary for planning

| Term | Meaning | Example in this capstone |
|---|---|---|
| Objective | The outcome or question that motivates the investigation | Verify that a supplied program runs correctly in a reconstructible workspace |
| System context | Relevant components, users, workload, environment and dependencies | A training laptop running Python in an approved local folder |
| System boundary | The components and interfaces included in the model under investigation | The selected laptop, local OS, runtime and synthetic files |
| Authorization | Permission from the appropriate owner or applicable policy to perform specified activities | Permission to read the laptop's basic inventory, not to inspect unrelated devices |
| Scope | The exact permitted targets, data and operations | Read-only inventory and synthetic-file activities inside the lab |
| Workload | The work submitted to a system, including input and relevant operating conditions | Run a supplied small program using a specified synthetic input |
| Dependency | A component or resource required by another component for the selected task | Program needs a compatible interpreter and readable input |
| Interface | A defined interaction point between components | File-reading API, system call or local HTTP endpoint |
| Expected behavior | The result or behavior the requirement specifies | Exact expected text and normal exit status |
| Baseline | A documented reference observation or supplied reference dataset under stated conditions | Recorded behavior of a known-good fixture with identical input |
| Acceptance requirement | A testable condition that must be met | Output equals the expected string; the interpreter is identified |
| Constraint | A limitation that restricts the investigation | Existing approved tools, no administrator access or paid services |
| Non-goal | An intentionally excluded objective | Benchmarking every GPU or modifying the operating system |
| Assumption | A proposition used provisionally and explicitly marked | The approved interpreter will be available; verify before use |
| Unknown | A fact not established by available evidence | GPU model or actual usable device memory not reported |
| Risk | A possible undesirable outcome | Accidentally serving a personal file or exposing a secret in a screenshot |
| Stop condition | A situation that requires stopping the activity | Permission denied, unexpected sensitive output or insufficient resources |

A system boundary is a modeling decision; it is not automatically a security control. Drawing a box around a folder does not isolate the folder from other processes. Authorization defines what you may do, even if software technically permits more. A guest OS, local network or shared folder may be connected to resources that lie outside your authorization.

### 3.2 Start with a precise question

Vague request: “Check whether my computer is good for AI.”

Improved question: “Can this authorized training environment execute the supplied standard-library Python fixture with the expected output, and can I reconstruct that environment without changing global configuration?”

The improved question identifies a specific environment, workload and outcome. It does not establish suitability for every AI workload. Later, Project 3 adds a separate hypothetical capacity-planning question with explicit resource requirements and cost constraints.

A useful question can be written as:

```text
Can [authorized system / environment]
perform [specified task with defined input]
under [stated conditions and constraints]
with [measurable acceptance requirements]?
```

If the question cannot be answered by the evidence you intend to collect, revise the question or the evidence plan before beginning.

## 4. Build a system context model

### 4.1 Input, processing, output and storage

Suppose a provided Python demonstration reads a small synthetic text file, calculates a result and displays it. The following is a conceptual functional view, not a claim about your actual machine.

```text
Synthetic input file
        |
        v
Provided program + Python runtime
        |
        v
OS services: process, memory and file access
        |
        v
CPU execution using registers, cache and RAM
        |
        v
Result returned through runtime -> terminal output
```

This is a simplified explanation of the dependencies, not a strict chronological hardware pipeline. The runtime is itself software executed by the CPU. The OS schedules execution, manages virtual memory and provides controlled file access. File bytes may already be cached in memory or may require storage I/O. A small CPU-based program need not use the GPU at all. Firmware initializes and helps start the platform before normal application execution; it is not a layer visited by every file read.

### 4.2 Draw the investigation boundary

The following synthetic example models an ordinary authorized training laptop. Your actual diagram may differ.

```text
               Learner (ordinary authorized account)
                              |
                              v
+---------- Authorized investigation: TRAINING-A ----------+
|                                                          |
|  Editor / terminal                                       |
|         |                                                |
|  Provided program + trusted Python interpreter          |
|         |                                                |
|  Operating system / kernel                              |
|     |            |              |                        |
|   CPU/RAM     filesystem    local network stack          |
|                  |              |                        |
|         private synthetic   loopback-only fixture        |
|             workspace       (later, if authorized)       |
|                                                          |
|  GPU: optional inventory field; execution not assumed    |
+----------------------------------------------------------+
                 | physical network interface
                 v
       Other devices / public services / shared systems
                    OUTSIDE this exercise
```

**Legend:** the enclosing box represents the selected investigation boundary, not a firewall or proof of isolation. Internal arrows show relevant dependencies or interactions, not physical wiring. The network-interface arrow denotes possible connectivity, not permission to access anything outside the box. Unrelated applications and personal files on the same laptop are also excluded from inspection; the scope is narrower than all contents of the physical device.

Explain at least these relationships in your own diagram:

- A program depends on a runtime and OS services to execute and access data.
- A process consumes CPU time and memory; persistent data resides in a filesystem backed by storage.
- A local request may cross a process boundary without leaving the selected network namespace or machine.
- Access permissions and the authorized scope constrain observations and operations.
- An unknown component remains unknown until supported by an appropriate observation or specification.

### 4.3 Physical host, virtual machine and container scope

```text
Physical host resources
   |
   +-- Guest VM: virtual hardware + guest OS
   |      +-- guest process / permitted workspace
   |
   +-- Host OS (Linux example)
          +-- container: processes sharing the relevant kernel
                 +-- permitted workspace / resource limits
```

These are alternative conceptual arrangements, not a requirement to create either environment. A container running inside a VM shares that VM's relevant kernel, rather than necessarily the physical host's kernel. A guest or container may report eight logical CPUs while scheduling or quota controls permit less aggregate CPU time. Likewise, guest-visible memory and storage need not equal the physical host's installed capacity.

Record the scope of a reading as physical host, guest, container or unknown. Do not try to escape a guest or container, elevate permissions or inspect the host to fill an inventory gap. A guest-only reading cannot by itself establish host capacity.

## 5. Define measurable success before collecting evidence

An acceptance requirement should describe an observable outcome and the conditions under which it must be verified. Define the expected result independently of what you happen to observe. Otherwise you might change the requirement after seeing a disappointing result.

### 5.1 Worked calculation: throughput and errors

**Supplied synthetic example (SUP); not an actual benchmark.** A hypothetical reference workload offers 100 operations over 10 seconds. A supplied record shows 96 successes and 4 failures. Assume every offered operation is accounted for in the same window.

The illustrative requirements are at least 9 successful operations/second and no more than 2% failed operations. These thresholds are example assumptions for this lesson, not original capstone scoring rules.

Successful throughput:

```text
R = N_success / t
R = 96 operations / 10 seconds
R = 9.6 successful operations/second
```

Here `N_success` counts successful operations and `t` is the corresponding elapsed time in seconds. The result exceeds the illustrative minimum by 0.6 operations/second.

Error rate:

```text
E = (N_failed / N_total) × 100%
E = (4 / 100) × 100%
E = 4%
```

Here `N_failed` counts unsuccessful operations and `N_total` counts all accounted-for operations in the same observation window. The result exceeds the maximum by 2 percentage points. Therefore the throughput criterion passes, the error criterion fails, and the combined requirement is not met. The calculation does not establish why failures occurred, whether the system is safe or whether latency is acceptable.

| Criterion | Expected | Supplied result | Decision |
|---|---|---|---|
| Successful throughput | ≥ 9 operations/s | 9.6 operations/s | Meets illustrative requirement |
| Error rate | ≤ 2% | 4% | Does not meet requirement |
| Combined outcome | Both required | One failed | Not accepted |

A baseline is not necessarily a target: a baseline describes reference behavior; an acceptance target describes desired behavior. A baseline may already violate the target. Compare equivalent workloads, units and time windows; if a denominator is zero or missing, report the corresponding rate as undefined or unavailable rather than inventing a number. Real metric analysis belongs to component 07.

### 5.2 Functional correctness and reproducibility

For the later supplied Python program, the expected output is `Hello, Stage 0!`. A normal exit status is one check; correct output is another. A program printing `Unexpected` and returning status 0 does not satisfy the expected-output requirement.

Reproducibility means that another authorized attempt can reconstruct the specified environment and demonstrate the required behavior. It does not imply bit-identical results across all OS versions, or security isolation from untrusted code. A Python virtual environment separates package environments by default; it is not an access-control sandbox.

For this brief, specify the positive test, negative test, required evidence and limitations. Actual environment creation and program execution belong to component 09 and its prerequisite revision, not to the charter exercise itself.

## 6. Authorization, safety and practical route selection

### 6.1 Admission gate

Before any live task, verify all of the following:

- The device, account, files, tools and operations are explicitly authorized under the applicable Stage 0 policy and any owner or organizational rules.
- You are working as an ordinary user with only the access needed for the task. Do not use administrator/root privileges to bypass a limitation.
- Your workspace is a new private local folder in an approved location, with no pre-existing unrelated content or links to sensitive locations. Use synthetic values only.
- Tools are already approved and available. Do not download unknown executables, install unapproved drivers or alter global settings.
- No real credentials, customer records, private logs, personal file contents or authentication tokens will be collected.
- You have a time limit, resource limit, stop conditions and a safe cleanup plan.

Do not inspect another person's machine, employer-managed system, remote host, other devices on Wi-Fi or shared service without explicit authorization for the particular activity. Being able to connect or read a file does not establish permission.

Do not change BIOS/UEFI settings, overclock, disable security controls, change firewall/routing, scan networks, capture other users' traffic, kill unrelated processes, intentionally exhaust resources or modify existing user files. Do not provision paid infrastructure. No dedicated GPU is required.

### 6.2 Stop and escalation conditions

| Trigger | Required response |
|---|---|
| Permission missing, denied or uncertain | Do not proceed; clarify with the owner or use supplied evidence |
| Tool or compatible runtime unavailable | Record pending capability and revisit approved setup guidance |
| Unexpected personal or secret information | Stop collection, avoid sharing it and follow owner-approved handling |
| Unexpected writes, instability or resource pressure | Stop the affected exercise safely; notify the owner if necessary |
| Unrelated process or occupied service port | Do not terminate it or change system controls; use an approved alternative |
| Actual data loss, suspected compromise or managed-system incident | Stop the training investigation and escalate to the responsible owner or security team |
| Time limit reached or evidence remains insufficient | Preserve authorized notes, state uncertainty, plan a bounded next step |

Stop means stop the relevant activity; it is not permission to force shutdown, erase files or remediate a real incident. If your own fixture is running, use its documented normal shutdown procedure where safe. Do not attempt recovery outside the agreed scope.

### 6.3 Choose a route for every subsequent task

| Capstone component | Planned evidence route | Limit if unavailable |
|---|---|---|
| 02 Hardware/OS inventory | Minimized authorized observations; supplied inventory for interpretation practice | Actual device fields remain not observed |
| 03 Representation/instruction trace | Paper or calculator, fresh values | Architectural reasoning, not measured CPU timing |
| 04 Architecture/memory diagrams | Conceptual model plus authorized inventory | Unknown topology stays unknown |
| 05 File/terminal/process | Actual synthetic file and own-process checks | Live integrity/process skill remains pending if blocked |
| 06 Network/security | Own loopback fixture, conceptual external HTTPS | No public connectivity claim; live local task pending if blocked |
| 07 Resource analysis | Read-only snapshot or supplied matched telemetry | Supplied values do not demonstrate actual measured performance |
| 08 Incident/recovery | Supplied synthetic incident; actual safe file restoration | No live service failure or service recovery claimed |
| 09 Python workspace | Actual trusted interpreter and environment reconstruction | Paper procedure cannot satisfy the live workspace gate |
| Projects 1–3 | Integrated live/supplied routes as specified; capacity planning may be synthetic | All required live evidence must still be obtained |
| 10 Portfolio | Actual learner artifacts and clearly labeled supplied cases | Missing evidence recorded, not replaced with examples |
| 11 Knowledge assessment | Independent conceptual/numerical answers | Preparation answers are not final scores |
| 12 Practical assessment | Fresh independent execution plus supplied cases where allowed | Mandatory missing execution remains pending |
| 13 Handoff | Actual gate results and original transition policy | No readiness approval from reading alone |

Use `Not observed`, `Unavailable` or `Pending` with an explanation, not a fabricated zero. A machine without dedicated GPU may still support the intended conceptual and capacity-planning objectives. No actual AI model training or external cloud service is required.

## 7. Evidence-based investigation and reasoning

### 7.1 Investigation workflow

```text
Define objective and expected behavior
              |
Confirm permission, scope and stop rules
              |
Identify baseline, required evidence and unknowns
              |
Observe only permitted targets / use supplied case
              |
Compare evidence with expected behavior
              |
Evaluate competing explanations and limitations
              |
Decide: criterion met, failed or pending
              |
Document findings and verify any authorized recovery
```

At every step, stop if scope or safety conditions fail. The process is iterative: new evidence can require revising the hypothesis or narrowing the question. A change to authorization requires owner approval, not merely an edit to your notes.

### 7.2 Evidence classification

Use the same labels throughout the capstone as in the module README.

| Label | Meaning | Example |
|---|---|---|
| OBS | Direct observation | Approved inventory field from your environment |
| RUN | Actual command execution with output and applicable status | Your working-directory check |
| SUP | Supplied record | Synthetic diagnostic table provided by the lesson |
| SYN | Authored artificial scenario | Hypothetical training laptop charter |
| SIM | Controlled simulation/model | A modeled configuration rollback |
| CALC | Arithmetic derived from stated inputs | Throughput computed from supplied counts |
| EST | Estimate based on assumptions | Hypothetical resource requirement |
| EXP | Expected result | Predicted program output before execution |
| REF | Specification/reference information | Published compatible architecture or memory specification |
| REV | Reviewer-confirmed conclusion linked to evidence | Reviewer accepts a correctly supported claim |

An artifact may contain several types of evidence: for example, supplied counts (SUP) and a rate calculated from them (CALC). Label them separately. A hypothesis is an explanation to be tested, not an observation. A conclusion is an interpretation supported by evidence; do not mark a self-assessment as independent REV.

### 7.3 From claim to evidence

Synthetic situation: a supplied diagnostic record shows that a program takes longer after a configuration change. The configuration change is temporally associated with the slowdown. It is not sufficient proof that the change caused the slowdown.

| Claim or hypothesis | Supporting evidence needed | Alternative explanation or limitation |
|---|---|---|
| The program completed the expected task | Actual expected output and relevant exit status, matching fixture | Exit 0 can accompany incorrect output |
| A CPU resource may limit the workload | Relevant CPU time, workload rate, latency and matched scope | Memory, I/O, quotas or a saturated single thread may explain the observation |
| A configuration change caused a slowdown | Verified configuration difference, comparable workload, supporting resource evidence and controlled authorized comparison | Unrelated workload, storage or network changes may coincide |
| Host has eight logical CPUs | Appropriate authorized host inventory | Guest-only CPU count does not prove host topology |
| File restoration succeeded | Restored bytes and digest compared with known-good reference | Does not prove backup durability, authenticity or application recovery |

A **discriminating observation** is one that can help distinguish two plausible explanations. For example, comparing matched workload measurements before and after an authorized fixture change can strengthen or weaken a configuration hypothesis. Do not reproduce a harmful change on a real system for the sake of collecting evidence.

For each conclusion ask: What evidence supports it? What is the scope? What else might explain the result? What observation would weaken or invalidate the claim? What remains unknown?

### 7.4 Trade-offs and industry applications

| Trade-off | Engineering decision at this stage |
|---|---|
| Completeness versus privacy | Collect only fields needed to answer the question; redact before sharing |
| Diagnostic depth versus time | Prioritize observations that discriminate between plausible causes |
| Live realism versus safety | Use live tasks only for authorized essential skills; use supplied incidents for hazardous scenarios |
| Speed versus reproducibility | Record commands, inputs, versions, scope and output rather than rushing to a result |
| Capacity versus cost | Defer spending until a defined workload and compatibility evidence justify it |
| Security versus convenience | Keep authorization and least privilege even if elevated access would be easier |

The same reasoning applies to software debugging, data pipeline validation, DevOps monitoring and AI inference troubleshooting: define expected behavior, observe the correct layer, compare evidence and verify outcomes. Professional incident response or production infrastructure design requires additional training and authorization; this capstone does not certify that depth.

## 8. Guided practical activity — Write the investigation charter

**Purpose:** translate an abstract learning goal into an authorized, measurable plan. This is a lesson-level activity, not one of the three independent projects.

**Tools:** paper or an existing approved plain-text editor; optional existing terminal for the minimal directory check. No installation, admin access, remote connection, dedicated GPU or cloud account required.

### 8.1 Worked charter (synthetic example)

| Charter field | Example entry (SYN/EXP, not learner evidence) |
|---|---|
| Investigation ID | CAP-DEMO-01 |
| Problem statement | Determine whether a small supplied Python demonstration can run correctly and be reconstructed in an authorized local training environment while keeping unrelated system data and services out of scope. |
| Asset alias and environment | TRAINING-A; hypothetical laptop; local OS scope, actual hardware details unknown |
| Permission basis | Hypothetical owner permits read-only basic inventory and synthetic-file activities in a private folder; permission must be established for a real attempt |
| Workload | Supplied program, standard-library-only fixture; synthetic local file; later authorized local request according to component 06; pending if unavailable |
| Included | Approved runtime, selected inventory fields, synthetic files, own fixture process, authorized loopback task |
| Excluded | Personal directories, other users, remote endpoints, production services, network scanning, firmware and security settings |
| Expected behavior | Correct supplied output and status; matching restored file bytes; reproducible workspace; actual results to be collected later |
| Baseline | Known-good synthetic input and expected fixture behavior; actual reference observation pending |
| Intended observations | Minimal inventory, permitted command results, file integrity checks, own-process/request evidence and environment identity |
| Acceptance requirements | All specified functional checks, applicable mandatory evidence, safety and cleanup; no claim of full project acceptance yet |
| Resources and time limit | Existing tools only; 30 minutes for illustrative planning activity; no paid resource use |
| Risk and stop rules | Stop for missing permission, unrelated content, resource pressure, unavailable tools or unexpected exposure |
| Alternative route | Supplied inventory/telemetry and paper diagram for interpretation; mandatory unavailable execution pending |
| Cleanup | Close own fixture normally when later run; keep authorized evidence locally; remove only confirmed disposable artifacts under applicable policy |
| Reviewer | Not assigned in this example; independent review pending |

The time limit above is a suggested practice limit, not a new roadmap requirement. The actual charter must not copy fictional permission or capability claims as if they describe your own system.

### 8.2 Your guided procedure

1. Review the Stage 0 safe-lab guide, mastery tracker and module README. Note any missing rules or prerequisite gaps.
2. Choose an authorized environment or a supplied-case-only route. Write its non-identifying alias, environment scope and permission basis. If permission is uncertain, choose paper only.
3. Write one paragraph stating the system, workload, question and expected behavior. Explicitly identify what is outside the investigation.
4. Draw a boundary diagram identifying application, runtime, OS, hardware resources, synthetic workspace, local networking and dependencies. Label unknowns and explain five relationships.
5. Set measurable acceptance conditions, time/resource limits, excluded actions, stop conditions and cleanup. Do not redefine roadmap project or assessment thresholds.
6. Fill the route table in Section 6.3 for your environment; distinguish required actual execution from supplied/conceptual alternatives.
7. If permitted, perform only the minimal working-directory check in Section 8.3. Record actual outcome or reason it was unavailable.
8. Create a preliminary evidence register and gap register. Review the charter against Section 10 before proceeding to any detailed investigation.

### 8.3 Minimal safe terminal demonstration

This demonstration revises the shell-location concept; it is not an inventory or performance benchmark. Open your existing terminal in the approved workspace using your file manager or the previously taught navigation procedure. Confirm you are in an authorized filesystem location before running further commands.

Linux or macOS shell:

```sh
pwd
```

Windows PowerShell:

```powershell
Get-Location
```

`pwd` prints the shell's current working-directory path; logical paths can contain symbolic-link components. `Get-Location` reports the current PowerShell location, which can also belong to a non-filesystem provider. Use a filesystem location for this activity. Neither command establishes permission, checks all directory contents or proves that a folder is isolated. Do not use these commands as proof of sandbox security.

**Illustrative expected output (EXP, not observed):** `/home/<learner>/capstone-demo` or `C:\Users\<learner>\capstone-demo`. Do not type those illustrative paths as commands. Your actual path will differ. If the output reveals a username, private path or network share, retain only a safe alias such as `<LAB>` in shared notes. If the location is unexpected, do not create or modify files there. Return to the approved setup procedure. If no terminal is available, describe the purpose and mark the check pending.

For this single read-only step, record command, OS/shell, time, scope, sanitized output and actual success/failure. Do not invent a numeric exit code for a PowerShell cmdlet; native executable exit codes and PowerShell command success are different concepts. The detailed streams and process investigation is reserved for component 05.

### 8.4 Evidence register and prerequisite gap register

Use blank rows for your actual findings. Keep actual raw output private and make a separate redacted copy when sharing. Do not attach sensitive data simply to prove that redaction was necessary. The following sample is fictional.

| ID | Type | Time / environment scope | Procedure / input | Result / unit | Interpretation | Limitation / redaction | Linked requirement |
|---|---|---|---|---|---|---|---|
| E-DEMO-01 | EXP | Planning only; not executed | Expected working-directory check | `<LAB>` | Intended approved location | Actual result pending | Workspace location |
| E-DEMO-02 | CALC | Supplied 10 s window | 96 / 10 | 9.6 operations/s | Illustrative throughput met | Not real performance | Example throughput |
| E-___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Include OS, tool version if relevant and known, command/result, timestamps with timezone, units, scope, limitations and linked requirement. If a tool version or observation cannot be safely established, record it as unknown. Avoid copying raw hardware identifiers, MAC addresses, public IPs, hostnames, SSIDs, personal paths, secrets or customer records into the charter. For actual technical specifications later, preserve the source/model/version necessary for reproducibility without exposing identifiers.

| Gap ID | Prerequisite and evidence | Revision target | Fresh task and expected improvement | Recheck / status |
|---|---|---|---|---|
| G-___ | ___ | Module/file ___ | ___ | ___ |

Your charter, diagram, gap register, route plan and evidence index belong in the separate private learning workspace. They are learner artifacts, not additional files in the original curriculum tree.

## 9. Independent problem-solving

Attempt these tasks without looking back at the worked charter. They are formative exercises, not final assessment questions.

### Task A — Create a fresh charter

A fictional training environment runs an approved supplied program that reads a synthetic CSV file containing ten records and is expected to report a count of ten. The tool may be unavailable on some platforms. Create a new charter, not a copy of the example. Define the expected output precisely enough to test it, choose your evidence routes, draw the boundary, identify two risks, and state what evidence would invalidate a claim that the task succeeded. Treat the fixture description as supplied context; do not write or execute a new Python program for this task.

### Task B — Competing explanations and calculation

A supplied 20-second window records 180 successful operations and 20 failures. Assume all 200 offered operations are accounted for. The illustrative requirement is at least 8 successful operations/s and no more than 5% failures. Compute both metrics, compare each with its target, decide whether the combined objective is met, and state two alternative explanations for the failures. Identify an authorized observation that could distinguish them. Do not induce a failure.

### Task C — Unauthorized shared server

You are given read access credentials to a shared server for a different assignment. A colleague asks you to investigate its performance, but the owner has not authorized this capstone activity. Explain what you must not do, how you could still learn from a supplied synthetic diagnostic record, and what actual capability would remain unverified. Explain why valid credentials are not the same as permission for the investigation.

### Task D — Scope and evidence challenge

A virtual machine reports 8 logical CPUs. A program returns status 0 but prints `Unexpected`. A friend claims that the host therefore has 8 cores and the program passed. Identify both unsupported conclusions, the evidence needed to justify each, and a safe next step. Explain why you cannot use more privileges solely to obtain missing host information.

<details>
<summary>Review guidance — open only after your first independent attempt</summary>

- A: require an explicit authorized boundary, input and expected count, evidence plan, unknowns, stop rules and a reviewer status. A wrong count is a functional failure even with normal exit. A missing runtime blocks actual execution but permits conceptual reasoning. The hypothetical CSV does not establish an actual file or result.
- B: 180/20 = 9 successful operations/s; 20/200 × 100% = 10%. Throughput meets its target, error rate fails, so combined acceptance fails. Plausible explanations include an input/validation issue or a resource-related timeout; supplied aggregate counts alone cannot choose between them. A sanitized, authorized error classification and matched timing/resource records could help distinguish them.
- C: do not connect, inspect, run commands or collect logs for the unapproved purpose. Use artificial supplied telemetry and report conceptual interpretation only; actual server inspection and live diagnosis skills are unverified. Request appropriate owner approval if live work is genuinely necessary.
- D: guest-reported logical CPU count does not establish host physical core count. Status 0 does not override wrong output. Appropriate authorized host information and a test against the independently defined expected output would be needed. Record host scope as unknown if access is not authorized.

</details>

## 10. Mastery verification and completion checklist

This file has a planning mastery gate, not an additional numerical assessment threshold. Demonstrate the following through your own artifacts and explanation.

| Criterion | Required evidence |
|---|---|
| Precise objective | One-paragraph problem statement identifying system, workload and measurable outcome |
| Explicit boundary and permission | Asset alias, environment scope, authorized operations, exclusions and permission basis or explicit supplied-only route |
| Prerequisite awareness | Diagnostic record and targeted remediation for identified gaps |
| System context | Annotated scope diagram with component responsibilities, dependencies and unknowns |
| Acceptance and baseline | Independent expected results, reference behavior plan, negative check and relevant limitations |
| Safety and stop conditions | Specific triggers, appropriate escalation, minimum privileges, cleanup and no-spend approach |
| Evidence plan | Route choice per component, correct evidence labels, pending live skills and redacted register |
| Independent reasoning | Fresh charter, correct Task B calculations, authorized alternative for Task C and both scope/correctness distinctions in Task D |
| Technical communication | Defend a claim, its supporting evidence, an alternative explanation and a potential invalidating observation |

All applicable criteria must be met for this brief's learning objective to be demonstrated. Scope, authorization, stop rules and evidence plan are mandatory. An explicit supplied-only plan can satisfy planning objectives, but not later mandatory live skills. Do not mark those skills complete. If your real-world permission is uncertain, do not proceed with live activity. Correct missing or unsafe charter fields and demonstrate them again using a different scenario. Record whether a review was independent or provisional self-review.

Before proceeding, confirm:

- [ ] I can explain the investigation question and distinguish it from a general inventory.
- [ ] I have explicitly documented what is inside and outside scope and who or what policy authorizes the activity.
- [ ] I have a safe plan with time/resource limits, stop conditions, alternatives and cleanup.
- [ ] I can explain the boundary diagram and host/guest distinction without claiming unknown topology.
- [ ] I can distinguish expected results, observations, supplied evidence, calculations, assumptions and hypotheses.
- [ ] I have completed the unscored diagnostic and documented unresolved prerequisite gaps.
- [ ] I have completed the independent exercises and corrected errors with fresh reasoning.
- [ ] I have created my own charter, diagram, route plan, gap register and preliminary evidence register.
- [ ] I have not claimed that projects, assessments or stage readiness are complete.

If any mandatory check fails, revisit the relevant upstream module, correct the plan, and retest. Keep the original attempt and corrected version. Do not treat reading the checklist as evidence.

## 11. Connection to the remainder of the capstone

The investigation plan, once reviewed and accepted, becomes the input to `02-hardware-and-operating-system-inventory.md`. Carry the asset alias, permission basis, permitted fields, environment scope, unknowns and evidence register into that file. Do not collect detailed hardware values until the relevant procedure and permission are confirmed.

Components 03–09 build the actual data, architecture, file, process, network, performance, recovery and workspace evidence. Complete the project README and acceptance rubric before undertaking the three independent capstone projects. Component 10 assembles the resulting portfolio; components 11–12 evaluate knowledge and practical skills independently; component 13 consolidates the gate decision and remediation.

The roadmap's proposed project acceptance threshold is at least 80/100 per project with its mandatory subcriteria and safety gates. The proposed knowledge assessment threshold is at least 80/100 and at least 7/10 in every domain; the practical threshold is at least 85/100 with each task at least 70% and mandatory execution/safety requirements. These are summaries for orientation, not substitutes for the complete rubric, actual assessment results or original curriculum policy. Do not average away a failed project or missing critical execution evidence.

Your immediate next stage after satisfying Stage 0 is `02-Linux_Fundamentals/` (Stage 1), not the Python programming discipline. Later verify the actual `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md` and `prerequisites-and-linux-lab-setup.md` within the same subcategory, plus its `SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md` and `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`. The verified Python workspace supports later programming; it does not waive Linux prerequisites. The brief alone establishes no stage readiness.

**Next scheduled file:** `02-hardware-and-operating-system-inventory.md`.
