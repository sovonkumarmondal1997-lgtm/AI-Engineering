# Stage 1 Overview — Linux Fundamentals

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Previous stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Module:** `00-Stage-1-Overview/`  
**Version:** 1.0

## 1. Start here: purpose and scope

This module prepares you to learn Linux safely and systematically. Stage 0 established how computers represent information, execute programs, manage memory and storage, communicate over networks and provide computing environments. Stage 1 turns that knowledge into practical operating skills. This overview establishes the plan, prerequisite bridge, laboratory admission, command and documentation references, safety policy, progress records and role-specific priorities that support all subsequent Linux modules.

A Linux kernel manages computing resources and provides interfaces to programs. A Linux distribution combines a kernel with user-space software, package management and other components. Bash is a shell that interprets commands; a terminal provides an interface for interacting with programs such as a shell. These are distinct layers. Knowing which layer you are working with helps you select the correct documentation and avoid changing the wrong system.

You do not need to master system administration before beginning this module. You do need to understand the applicable Stage 0 prerequisites, know when to stop, and demonstrate that your practical environment is authorized and appropriate for the task. Advanced work in this overview means disciplined planning, reference verification, safety reasoning and evidence-based decisions, not production administration.

### Learning outcomes

After completing the applicable orientation requirements, you should be able to:

- Explain the relationship between Stage 0, this overview, the remaining Linux modules and subsequent programming and engineering disciplines.
- Locate every original overview file, explain its purpose and identify the correct document for a particular learning decision.
- Verify prerequisite knowledge, identify blocking gaps and plan targeted remediation without redoing unrelated lessons.
- Select an appropriate, supported and authorized Linux laboratory and record its capabilities, isolation boundaries, resources and recovery plan.
- Distinguish shell builtins, external utilities, installed command identity and runtime capabilities; locate version-appropriate documentation before execution.
- Classify the full command invocation and apply appropriate safeguards, authorization and independent outcome verification.
- Maintain a realistic study plan, tool inventory, reference register, progress record and competency evidence.
- Map Linux competencies to your primary and adjacent engineering roles without skipping the common core.
- Make an evidence-based decision about whether you may begin bounded live Module 01 activities.

This overview is neither a command encyclopedia nor a substitute for Modules 01–06, their laboratories, project acceptance criteria or mastery assessments. It contains no separate Labs or Projects directory. Integrated orientation exercises belong to the existing supporting files and approved learning workspace.

## 2. Original project tree and navigation

```text
00-Stage-1-Overview/
├── SC01-Learning-Planning-Prerequisites-and-Stage-Transition/
│   ├── learning-plan.md
│   ├── prerequisites-and-linux-lab-setup.md
│   └── stage-0-to-stage-1-transition.md
├── SC02-Command-References-and-Safe-Execution/
│   ├── command-reference-and-installation-matrix.md
│   ├── official-linux-reference-and-documentation-register.md
│   └── safe-command-execution-policy.md
├── SC03-Progress-Mastery-and-Role-Readiness/
│   ├── progress-tracker-and-mastery-gates.md
│   └── role-wise-linux-skill-map.md
└── README.md
```

The tree is the original inventory; folder order is not the study order. The nine entries have distinct responsibilities. Use the following links in the original repository layout. A downstream link may point to a declared file not yet available in your local copy; record it as pending rather than inventing its content.

### SC01 — Learning Planning, Prerequisites, and Stage Transition

| File | What it owns | Output to retain |
|---|---|---|
| [learning-plan.md](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md) | Stage-wide sequence, learning methodology, milestones, planning estimates, revision and capstone preparation | Personalized schedule, study budget and review plan |
| [prerequisites-and-linux-lab-setup.md](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) | Environment selection, safe setup, resource and tool checks, recovery, A1–A11 lab admission | Actual environment inventory and admission decision |
| [stage-0-to-stage-1-transition.md](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) | Upstream evidence, Stage 0 concept transfer, P1–P12 diagnostics, S1–S10 safety scenarios and remediation | Prerequisite diagnostic, safety decisions and bridge replay evidence |

### SC02 — Command References and Safe Execution

| File | What it owns | Output to retain |
|---|---|---|
| [command-reference-and-installation-matrix.md](SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) | Command families, candidate package providers, availability and implementation checks, installation decision routes | Five core and two conditional tool inventory records; no unnecessary installation |
| [official-linux-reference-and-documentation-register.md](SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) | Official sources, manual navigation, source authority, implementation and version matching | Two independent references and discrepancy record |
| [safe-command-execution-policy.md](SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) | A–D risk classes, authorization, preflight, safe execution, recovery, resource limits, evidence protection and safety assessment | Completed safety decisions, stop rules and applicable mastery evidence |

### SC03 — Progress, Mastery, and Role Readiness

| File | What it owns | Output to retain |
|---|---|---|
| [progress-tracker-and-mastery-gates.md](SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) | Complete stage file tracker, status model, evidence records, G1–G8, dependency decisions and remediation | Reviewed learning records and progression decision |
| [role-wise-linux-skill-map.md](SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) | Common core, fourteen engineering profiles, role-specific practice priorities and professional readiness boundaries | Personal role map with primary and adjacent role, representative tasks and limitations |

### Module root

[README.md](README.md) (this file) owns navigation, orientation, learning order and the final handoff checklist. It does not establish new assessment criteria, certify package availability or supersede the detailed files above.

## 3. Recommended file-by-file study order

The teaching order below is deliberately different from the order in which the files were authored. Read the safety policy before performing any live exercise or setup that changes state. If you encounter a practical exercise in the transition guide before reading the policy, defer the execution and return to it after safety review and environment admission.

| Step | Study activity | Result |
|---:|---|---|
| 1 | [README.md](README.md) | Explain scope and identify the remaining files |
| 2 | [Stage 0 to Stage 1 transition](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) | Retrieve prior evidence; complete paper diagnostics first |
| 3 | [Safe command execution policy](SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) | Learn risk classification, stop rules and scenario decisions |
| 4 | [Learning plan](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md) | Define schedule, milestones, review and resource budget |
| 5 | [Prerequisites and Linux lab setup](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) | Evaluate and admit the environment; complete deferred bounded checks only if authorized |
| 6 | [Official Linux reference and documentation register](SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) | Locate matching manuals; independently record references |
| 7 | [Command reference and installation matrix](SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) | Inventory seven representative tools and check actual identity and provider |
| 8 | [Progress tracker and mastery gates](SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) | Consolidate evidence and review G1–G8 |
| 9 | [Role-wise Linux skill map](SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) | Complete personal role map and finish G7 evidence |
| 10 | Revisit [README.md](README.md) | Perform final teach-back, independent replay and documented progression decision |

The roadmap suggests roughly 6–10 active study hours for this orientation. Setup delays, revisions and remediation may add time. Study hours are planning estimates, not acceptance conditions. A learner who needs extra time should address gaps rather than rush to the next module.

You may consult the tracker from the first session rather than wait until step 8. Record evidence as you work. Reading a guide is not the same as passing its practical criteria.

## 4. Prerequisite and Stage 0 transition

Stage 0 is the `01-Computer & Digital Foundation/` stage. Reuse its conceptual and practical work instead of repeating the entire curriculum. The transition guide maps all twenty original Stage 0 modules, including its overview, to Linux learning responsibilities.

| Prerequisite area | Why it matters in Linux |
|---|---|
| Hardware, CPU and architecture | Distinguish machine resources, supported software builds and devices |
| Digital representation and data units | Interpret byte counts, text encoding and resource measurements |
| OS, programs, processes and memory | Understand what commands start, inspect and manage |
| Storage, filesystems, permissions and paths | Select the correct file and avoid unauthorized modifications |
| Terminal, shell, streams and runtime | Interpret command arguments, outputs, failures and dependencies |
| Networks and security | Identify authorized endpoints, protect credentials and recognize layers of failure |
| Virtualization and workstation readiness | Choose an appropriate lab, distinguish host/guest boundaries and manage dependencies |
| Performance and troubleshooting | Establish a baseline, test a hypothesis and verify an outcome |

Retrieve the actual Stage 0 final knowledge assessment, practical assessment, capstone acceptance and Stage 1 entry requirements via the transition guide. Do not infer passing scores or successful assessments from filenames. Its P1–P12 diagnostic is a bridge, not a replacement for the original criteria. Record missing evidence as unverified; remediate blocking gaps before dependent live work. Nonblocking gaps may be planned for later only if the owning assessment and intended activity permit it.

For example, if you cannot explain the difference between a file on disk and a running process, revise the corresponding Stage 0 operating-system and storage material. Then answer a fresh question and demonstrate the relevant bounded observation when admitted. If you cannot establish who owns the target machine or files, stop the practical activity; that is an authorization problem, not a command-syntax problem.

## 5. Prepare your laboratory and learning plan

Use the [laboratory setup guide](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) for exact setup steps, compatibility and A1–A11 admission checks. Select an environment by intended task, not merely by convenience.

| Environment | Appropriate use | Boundary to verify |
|---|---|---|
| Supported Ubuntu LTS guest VM with Bash and GNU utilities | Recommended general-purpose teaching environment; separately admitted system administration and recovery exercises | Host resources, virtual disk identity, network isolation, normal user, backup and recovery |
| Ubuntu on WSL 2 | Early command-line, shell and data-processing practice on supported Windows | Managed VM, host mounts and integration, systemd/version support; not equivalent to standalone boot or physical storage labs |
| Existing authorized native Linux | Read-only observations and bounded user-owned workspace practice | Existing data/services must remain protected; no experimental system-wide changes |
| Container | Specific approved userspace exercises | Shared kernel, namespace and mount boundaries; not a general replacement for VM boot, device or privileged labs |
| Recorded or simulated route | Preparation or an expressly accepted alternative when access is unavailable | Label simulated evidence; do not claim live competence |

Ubuntu LTS is a recommended teaching default, not a mandatory distribution. WSL 2 uses a Linux kernel in a managed VM; its capabilities and host integration must be evaluated for the specific task. Use only supported, authorized software sources and the setup guide's version-aware procedures. No GPU purchase or paid cloud instance is required for orientation. Keep a zero paid-spend default unless a specific approved learning need justifies a different budget.

Before live practice, establish identity and authority, distribution and kernel, shell, actual available resources, private workspace boundary, tool availability, permitted network scope, recovery mechanism and stop limits. Use a normal non-root account. A successful bounded shell admission does not grant permission for storage, service, firewall, remote-host, benchmark or GPU administration; each later task may need a separate admission.

In the [learning plan](SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md), schedule prerequisite revision, theory, worked examples, guided work, independent practice, projects, assessment and reassessment. Predict outcomes before running commands, verify independently afterward and explain discrepancies. Revisit previously learned concepts through retrieval practice and fresh tasks instead of repeatedly rereading the same solution.

## 6. How to use command and documentation references

The [command matrix](SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) is a lookup and planning reference. The [documentation register](SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) helps you select the correct sources for actual behavior. Neither is a script, a universal installation manifest or an authorization to execute commands.

For each needed capability:

1. Identify the owning module, task and actual environment.
2. Determine whether the command is a shell builtin, external program or another shell construct. Shell lookup alone does not prove that the executable is the intended implementation.
3. Check the installed identity, version, matching local help/manual and upstream implementation documentation. Consult distribution package documentation for packaging and OS integration.
4. If a required command is absent, verify the binary provider for the actual distribution, release, architecture and repository. Treat unverified candidate mappings as pending. Check installation requirements and transaction impact before any approved change.
5. Apply the safety policy to the exact invocation and target. Predict and independently verify the result.
6. Record the actual evidence, any version or compatibility discrepancy, and the next permitted action.

For example, `cd` is normally a Bash builtin, whereas GNU `ls` is an external utility (a shell alias or function can also affect what the name resolves to). A local builtin help page and an implementation-specific external manual answer different questions. If a reference is unavailable, use a matching installed manual or another authoritative source and explicitly record the limitation. Do not assume options from one implementation apply to another.

For G5 retain two independently located references, one builtin and one external, including context/version and one resolved or explicitly flagged discrepancy. An unresolved discrepancy that affects safety or required behavior blocks the affected activity. For G6 retain five core and two conditional tool inventory rows. An optional missing tool may be documented as not required; missing required capability blocks its task. Do not install every utility merely because it appears in the matrix.

## 7. Safety is a prerequisite and a continuing rule

Read and use the [safe command execution policy](SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) before all live demonstrations, laboratory work, projects and assessments. The controlling policy defines the complete ten-step preflight and recovery workflow.

| Class | Meaning and orientation decision |
|---|---|
| A | Observational operation: permitted only in authorized scope with sensitive output protected |
| B | Bounded state-changing operation: allowed only inside an admitted private workspace with verified target and recovery/cleanup |
| C | Privileged or system-wide operation: separate authorization, suitable environment and safeguards; defer to owning later lab |
| D | High-impact or untrusted operation: no live execution during orientation; later work requires the policy and actual lab to permit the precise task |

Classify the complete invocation, not just the command name. Even inspection can disclose sensitive information or consume resources. Administrative privileges are not a generic fix for failure. Never use a production system for course experiments, run unreviewed downloaded scripts, expose credentials, or blindly modify disks, firewall rules or service configuration.

Before execution ask: What is the objective? Which exact host, user, shell, command implementation and target are involved? Is the operation authorized? What may change, how much resource may be consumed, and how will I verify and recover? If any safety-critical condition is unknown, do not execute. Stop on an unexpected result, preserve necessary redacted evidence, inspect actual state and use the approved recovery route. Do not blindly retry or escalate permissions.

The policy's 20 independent scenarios and six safety mastery criteria supplement the transition guide's S1–S10 scenarios. Correct paper decisions establish theory, not live operational performance. G3 and G4 are veto gates: no average score, role preference or completed reading can compensate for an unresolved safety or live-admission blocker.

## 8. Progress, evidence and role priorities

Use the [progress tracker](SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) as the central learning record. Its Appendix A indexes all 334 declared Stage 1 Markdown entries, including the stage-root README. File counts measure curriculum inventory; they do not measure your competence.

Keep theory, guided activity, independent practical work, project acceptance, knowledge and practical assessment, safety and mastery records separate. Record expected or illustrative results as predictions, actual live results as observed, independent live results only when you performed the task under its rules, and simulated results as simulated. Missing evidence stays pending or unverified. Preserve relevant context, actual output/state, exit status where applicable, acceptance checks, negative cases, cleanup and limitations. Redact sensitive identifiers and secrets before sharing.

Use the [role-wise skill map](SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) to relate the shared core to software, data, DevOps, SRE, platform, ML, deep learning, MLOps, GenAI, agentic AI, AI infrastructure, backend/distributed systems, full-stack AI and solution architecture work. Choose a primary and an adjacent role, map three representative tasks and identify evidence and skills you still need. Extra emphasis is a practice priority, not a waiver of common modules or assessments.

Foundational knowledge, practical proficiency, role-specific competency, advanced expertise and production experience are distinct. Completing Stage 1 supports further engineering learning; it does not grant production access or establish full professional readiness in any role.

## 9. Downstream modules and progression

Follow the original numbered sequence; revisit earlier concepts where prerequisites require it. Read each owning README and acceptance criteria before starting its practical activities. These links refer to the original tree rather than asserting that the corresponding content has been completed.

| Module | Main learning scope | Handoff |
|---|---|---|
| [01-Linux-Fundamentals-and-Command-Line/](../01-Linux-Fundamentals-and-Command-Line/README.md) | Architecture, navigation, commands, quoting, streams, environment, jobs, Bash | Safe shell and automation evidence |
| [02-Linux-Filesystem-and-System-Administration/](../02-Linux-Filesystem-and-System-Administration/README.md) | Filesystem, identity, permissions, storage, packages, services, scheduling, recovery | Safe file and system-operation evidence; separate privileged admission |
| [03-Linux-Text-and-Data-Processing/](../03-Linux-Text-and-Data-Processing/README.md) | Text, patterns, structured data, safe pipelines and log processing | Reproducible data transformation and validation evidence |
| [04-Linux-Networking-and-Remote-Server-Management/](../04-Linux-Networking-and-Remote-Server-Management/README.md) | Network layers, sockets, HTTP/TLS, SSH, transfers, firewalls and authorized diagnosis | Connectivity, secure remote-operation and recovery evidence |
| [05-Linux-Performance-Monitoring-and-Troubleshooting/](../05-Linux-Performance-Monitoring-and-Troubleshooting/README.md) | Baselines, CPU, memory, I/O, tracing, GPU awareness and incident diagnosis | Resource measurements, bounded workload and troubleshooting evidence |
| [06-Integrated-Capstone-and-Linux-Readiness/](../06-Integrated-Capstone-and-Linux-Readiness/README.md) | Integrated capstone, examinations, incident review, portfolio and readiness | Stage completion and subsequent programming transition decision |

Modules 01–05 include named laboratories, projects, supporting notes, command recall/troubleshooting drills and mastery assessments. Use their actual `mastery-assessment.md` and `Projects/project-acceptance-criteria.md`; this overview does not assign new scores or replace their rubrics.

The integrated Module 06 combines earlier skills. Its two capstone activities, command-line and Bash practical examinations, incident diagnosis, portfolio evidence, role readiness and transition plan are governed by their original requirements. Read the [capstone acceptance rubric](../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md) before implementation. No actual capstone or exam is passed simply by completing this overview. Stage completion supports transition toward `02-Python Programming & DSA/` subject to the next discipline's actual entry requirements.

## 10. Module completion: evidence-based orientation gates

The following are the existing orientation gates. Use the full acceptance checks in the tracker and owning files; these are navigation summaries, not a separate scoring rubric.

| Gate | Required evidence | Controlling file(s) |
|---|---|---|
| G1 — Scope | All nine entries located; explain purpose and boundary | README |
| G2 — Prerequisites | Critical Stage 0 concepts explained; applicable original entry requirements respected; blocking gaps resolved | Transition guide |
| G3 — Safety (veto) | Safety-critical decisions correct; no unresolved unsafe execution or secret disclosure; applicable mastery evidence | Transition and safety policy |
| G4 — Lab (live veto) | Authorized environment, normal user, private workspace, recovery boundary and actual identification; applicable A1–A11 | Lab setup and safety policy |
| G5 — References | Two independent references, context/version and discrepancy handling | Documentation register |
| G6 — Tooling | Five core and two conditional inventory rows; no unapproved installs | Command matrix |
| G7 — Plan and tracking | Reviewed plan, role map, evidence status and remediation plan | Learning plan, tracker and role map |
| G8 — Review | Independent teach-back and practical replay in admitted lab; no unresolved live blockers | Transition, lab setup, safety policy and tracker |

A gate is not passed because its row exists. Record actual evidence and outcomes in the tracker. No numerical pass percentage is prescribed here. If the original owning acceptance criteria specify additional requirements, apply those requirements and record discrepancies for review.

### Final orientation activity

1. Without copying, explain why this overview precedes Module 01; identify the owner of setup, package lookup, safety, role mapping and mastery decisions.
2. Retrieve the prerequisite and safety diagnostics. Explain unresolved gaps and resolve any blocking issue. Check that the laboratory admission decision still matches the planned activity.
3. If admitted, independently repeat the bounded environment-identification and synthetic-workspace checks using the lab and transition guides. Demonstrate the expected exit-status behavior using the policy's approved example; retain actual relevant evidence. Do not execute a new or risky command solely to complete this checklist.
4. Independently locate the two references and complete the seven-row tool inventory. Check implementation/version differences and any missing capabilities. Do not install optional tools merely to pass this activity.
5. Review the schedule, role map and tracker. Perform a fresh teach-back and applicable independent replay, without copying a prepared solution.
6. Review G1–G8 and record a decision, restrictions, evidence references and remediation tasks. If live practice is unavailable, record that limitation instead of simulating a successful actual run.

### Decision outcomes

| Decision | Condition | Next permitted activity |
|---|---|---|
| Ready for bounded live Module 01 work | Applicable prerequisite, safety, lab and orientation gates passed with actual evidence | Begin Module 01 under the admitted shell profile; recheck admission for new operations |
| Theory ready, live blocked | Applicable theoretical requirements established; live admission or practical replay not established | Safe theoretical study and remediation; no dependent live exercise |
| Remediation required | Blocking prerequisite, safety or mandatory criterion unmet | Targeted revision, correction and reassessment; do not proceed to affected dependent activity |
| Not assessed / unverified | Evidence or applicable criteria missing | Retrieve requirements and evidence before making a readiness claim |

### Handoff checklist (complete from actual evidence)

- [ ] Scope summary and original file navigation reviewed.
- [ ] Stage 0 entry requirements, P1–P12 diagnostic and remediation record reviewed.
- [ ] Safety scenarios, practical safety criteria, authorization and stop rules reviewed.
- [ ] Study plan, review schedule and resource budget recorded.
- [ ] Actual environment inventory, applicable A1–A11 and recovery boundary recorded.
- [ ] Version-aware builtin and external documentation references recorded.
- [ ] Seven representative inventory rows and missing-capability decisions recorded.
- [ ] Progress tracker, personal role map and independent evidence reviewed.
- [ ] G1–G8 outcomes, restrictions and next permitted activity recorded.

Keep these records in the existing learning records or approved private workspace; no new curriculum directory is required. An unchecked item is not proof of failure, and a checked item without evidence is not proof of mastery. If a later task changes the host, permissions, tools, target, network, storage, workload or recovery boundary, revisit the appropriate admission and safety decision.

**Next learning module:** [01-Linux-Fundamentals-and-Command-Line/](../01-Linux-Fundamentals-and-Command-Line/README.md). Advance only within the scope permitted by your actual readiness decision.
