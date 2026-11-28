# Stage 0 — Prerequisites and Learning Objectives

| Curriculum field | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `00-Stage-0-Overview/` |
| File | `stage-prerequisites-and-learning-objectives.md` |
| Learning sequence | Session A — after `README.md` |
| Audience | Complete beginner |
| Version | 1.0 |

## 1. Introduction and purpose

Stage 0 establishes the computer-system knowledge on which later programming, data engineering, infrastructure engineering and AI engineering depend. You are not expected to build an AI model, administer a server or write a complex program at this point. You are learning how to reason about the computer that will eventually run those systems.

This file answers three questions:

1. What do I need before beginning Stage 0?
2. What must I demonstrate by the end of the overview module?
3. What must I be able to do by the end of the complete Stage 0 curriculum?

A **prerequisite** is a capability, resource or permission needed before a particular activity. A **learning objective** describes a capability you should acquire. An **assessment** is a task used to check that capability. **Evidence** is the inspectable result of an assessment, such as a diagram, calculation, observation or practice transcript. A **completion gate** is a set of conditions that must be satisfied before advancing.

For example, knowing how to find a file is a prerequisite for investigating a dataset. Explaining where the file is located is an objective; locating an unfamiliar practice file is an assessment; recording the correct path and explaining it provides evidence. These are different things. Reading an explanation is useful, but is not itself proof that you can perform the task independently.

## 2. Establish your entry baseline

### 2.1 What is required before starting?

The following checklist is an entry-readiness check, not the final overview examination. Mark each item only when it is true. If you cannot meet an item immediately, record the missing capability or resource and the corresponding remediation action.

- [ ] I can access a computer or an approved learning environment and a place to save private practice files.
- [ ] I can recognize a file and folder, or I am prepared to learn that first.
- [ ] I can read simple numerical expressions, or I will use the arithmetic refresher.
- [ ] I can identify whether the device is personal, shared or managed, and understand that authorization matters.
- [ ] I can read the roadmap and am able to use a source register, with accessibility support or guidance where necessary.

A **source register** is a record of where technical information came from. At entry, you only need to know its purpose and be able to record a source with guidance. You will learn to maintain and verify it later in the overview. You do not need to complete the entire register before beginning.

### 2.2 Minimum resources and access

| Requirement | What is sufficient | What to do if unavailable |
|---|---|---|
| Computing device | An existing computer or approved learning environment with ordinary file access | Use an authorized alternative; study diagrams and arithmetic offline while arranging practical access. |
| Workspace | Permission to create disposable files in a private practice location | Ask the device owner or administrator for an approved location; do not bypass restrictions. |
| Reading and writing | A text editor, file manager and access to learning materials; a notebook can support theory | Use accessible formats or approved assistive tools. |
| Mathematical readiness | Basic number reading and willingness to practice arithmetic | Complete the next file's diagnostic and remediation process. |
| Practice interface | One available OS and a supported, authorized shell for later labs | Begin with orientation; obtain approved shell access before the independent live-shell assessment. |

An **operating system (OS)** is the system software that manages computing resources and supports applications. A **shell** is an interface that interprets commands. You will learn their differences in later lessons. At this point, you do not need to know shell commands or install another operating system.

No specific CPU model, GPU, RAM capacity, paid software, cloud subscription or advanced development setup is required for this overview. Later activities can have their own resource requirements. Where the roadmap permits supplied evidence or simulation, use it honestly; never label a simulation as a live experiment.

### 2.3 Knowledge that is not an entry requirement

You do not need prior Python or other programming experience, data structures and algorithms, Linux administration, advanced mathematics, electronic circuit design, cloud infrastructure, machine learning or AI expertise. These topics have later owners. Lack of knowledge in them is not a reason to delay orientation.

However, unfamiliar arithmetic or digital literacy must be addressed at the appropriate learning gate rather than skipped permanently. A beginner who needs guided file navigation is eligible to begin; independent navigation becomes an assessed capability later in the overview.

### 2.4 Safety before hands-on activity

Before attempting practical file or shell exercises, complete the relevant readiness and authorization checks in `safe-lab-environment-and-tooling-guide.md`. During the current file, you may plan those exercises on paper without executing them.

Use a normal, non-elevated session and disposable practice data. An ordinary private folder limits the intended scope of your work but is not a security isolation mechanism. Administrator privileges can permit changes beyond the scope of a beginner lab; never obtain them just to overcome an error. Do not install software, change system settings, delete or overwrite existing personal files, expose a network service, or incur cloud charges for this readiness exercise. Do not include private paths, credentials or identifying system details in shared evidence.

If permission is uncertain, stop the affected practical activity and seek authorization. Continue with safe theory where possible. A permission or equipment limitation is an access blocker, not evidence of a knowledge failure; equally, it cannot be counted as a passed practical assessment.

## 3. Understand the three levels of readiness

```text
ENTRY BASELINE
  Access, authorization, basic literacy or a remediation plan
                    |
                    v
00-Stage-0-Overview/
  Orientation, arithmetic, safe practice, evidence and learning plan
                    |
        Overview exit gate must pass
                    |
                    v
Stage 0 modules 01–18
  Study, guided labs, independent practice and module assessments
                    |
                    v
Module 19: integrated capstone and Stage 0 exit assessment
                    |
                    v
02-Linux_Fundamentals/ (Stage 1)
  Its own entry prerequisites and practical assessments
```

The diagram represents progression through learning gates, not a new directory structure. The detailed study order is defined in `module-dependency-and-study-order.md`.

| Level | What a pass establishes | What a pass does not establish |
|---|---|---|
| Entry baseline | You can begin orientation, with any remediation and access constraints identified. | Mastery of computer fundamentals. |
| Overview exit | You can begin the next module with the required foundational habits, arithmetic, safety and basic operations. | Completion of Stage 0 or readiness to administer production systems. |
| Stage 0 exit | You have demonstrated the specified computer-system competencies and capstone outcomes. | Completion of Stage 1, professional certification or production AI engineering competence. |

## 4. Measurable learning objectives

### 4.1 Objectives for the current overview

By the end of `00-Stage-0-Overview/`, you should be able to:

1. **Navigate the curriculum:** identify both stages, the six Stage 0 categories, the next module and the purpose of subsequent modules using the dependency map.
2. **Explain basic computation:** describe input, processing, output and storage, and distinguish hardware, software, working memory (RAM) and persistent storage at an introductory level.
3. **Demonstrate arithmetic readiness:** complete the baseline diagnostic, correct misconceptions and pass a fresh assessment of arithmetic, powers, percentages, units and rates.
4. **Establish safe practice:** identify your OS and shell, prepare an authorized private workspace, recognize prohibited actions and explain when to stop.
5. **Perform basic operations:** independently navigate, list, read, create a directory and copy disposable files in one selected shell; recover safely from a missing-file error.
6. **Use learning artifacts:** maintain the lesson template, glossary, diagrams, reference register, depth matrix and progress tracker; separate predicted results from actual observations.
7. **Control learning scope:** explain which competencies must be mastered now, which are owned by later modules and how Stage 0 supports downstream engineering work.

These are targets to reach by the end of the overview, not skills you must already demonstrate while reading this file.

### 4.2 Overview objectives and eventual Stage 0 outcomes

Use the following matrix to connect introductory understanding with progressively stronger evidence. Module numbers refer to the original Stage 0 tree.

| Objective area | Overview evidence | Later Stage 0 evidence | Owner modules |
|---|---|---|---|
| Explain computer components and data | Basic system diagram and glossary; explain how information enters, is processed and is retained | Component map and representation exercises; interpret specifications and numerical representations | 01–02 |
| Reason about hardware and execution | Explain why instructions, a processor and memory are needed | Logic simulation, instruction trace, memory/storage and boot diagrams, accelerator capability analysis | 03–07, 16 |
| Understand OS, runtime and files | Explain basic terms and demonstrate workspace navigation | Process, memory, filesystem, shell and runtime investigations | 08–12 |
| Recognize connectivity, risk and isolation | Safety checklist and local/remote distinction | Request trace, security audit and comparison of compute/isolation environments | 13–15 |
| Measure and troubleshoot | Correct arithmetic and distinguish assumptions, predictions and observations | Resource baseline, bottleneck diagnosis and safe remediation | 17 |
| Prepare for programming | Environment record and organized learning evidence | Verified, clean, reproducible Python workspace | 18 |
| Integrate and communicate | Complete the overview gate and explain next steps | Capstone reports, final theoretical and practical assessments | 19 |

A **baseline** is a reference measurement or starting condition used for comparison. A **bottleneck** is a constraint that limits a system's performance under a given workload. A **reproducible** workspace is one whose relevant configuration and setup can be recreated and verified. You will investigate these ideas in detail in their owner modules.

### 4.3 Where Stage 0 develops each capability

| Original category | Intended capability |
|---|---|
| `C01-Computing and Digital Foundations/` | Recognize components, navigate foundational concepts and reason about numerical and digital representation. |
| `C02-Computer Hardware and Processor Architecture/` | Explain logic, instruction execution, memory hierarchy, storage, devices, boot and accelerators. |
| `C03-Operating Systems, Runtimes and Virtualization/` | Investigate processes, memory, files, program execution and virtualized environments. |
| `C04-Networking, Security and Reliability/` | Trace authorized communication and recognize security, privacy and reliability boundaries. |
| `C05-Developer Tools and Programming Readiness/` | Use safe shell workflows and prepare a verifiable development environment. |
| `C06-System Performance Engineering and Integrated Assessment/` | Interpret resource measurements, troubleshoot and integrate evidence through assessments and capstone work. |

These are curriculum outcomes, not assertions that every listed exercise is already implemented. The dependency map determines when you study them; folder classification and study order are not necessarily identical.

## 5. Turn objectives into testable engineering capabilities

An objective should specify an action, the conditions under which you perform it, and the evidence that demonstrates success.

```text
I can [observable action]
using / under [conditions or constraints]
and show [inspectable evidence].
```

| Weak objective | Stronger objective |
|---|---|
| Understand files | I can locate a test file inside an authorized workspace and show its relative path without modifying system files. |
| Learn arithmetic | I can calculate a transfer rate from supplied numbers and explain its units, with my written working as evidence. |
| Understand memory | I can distinguish RAM from persistent storage using a labeled diagram and an example of reopening a saved note. |
| Learn troubleshooting | I can compare a predicted and actual result, record the discrepancy and explain a safe next diagnostic step. |

### Worked example: the saved note

Imagine typing a note in an editor, saving it and reopening it later. The application accepts keyboard input; the OS provides services for interacting with files; the processor and working memory support the running application; the saved note is retained in persistent storage. This is a simplified conceptual model, not a detailed trace of the hardware, caching or filesystem implementation.

An appropriate introductory objective is: “I can explain the difference between the application while running and the saved note, using a labeled diagram and a later authorized file exercise as evidence.” Do not claim that reopening a file proves its durability under sudden power loss. Detailed storage and filesystem behavior belong to modules 06 and 10.

In engineering, the same habit of defining observable outcomes is used when teams specify whether a deployment works, whether a data pipeline delivers expected records, or whether a model-serving service meets its stated requirements. Stage 0 teaches the evidence-first reasoning underlying these practices, not those advanced implementations.

## 6. Guided practice — prepare a readiness declaration

Complete this exercise on paper or in your learning notes. Do not create an additional mandatory curriculum file. You can fill the template in your own working copy of this document and later transfer relevant evidence status to `progress-tracker-and-mastery-checklist.md`.

1. Locate your exact curriculum path using `README.md`.
2. Identify whether your available device is personal, shared, managed or an approved learning environment. If unknown, record that fact.
3. Record whether ordinary file access and a private practice location are available and authorized. Do not change the device to obtain access.
4. Assess whether basic file/folder terminology and simple arithmetic are familiar. If not, record the next remedial activity.
5. Write your current learning objective using the action–condition–evidence format.
6. Record the arithmetic and safety gates as pending until the actual assessments have been completed. Revisit this declaration after Sessions B and C and before module 01.

### Personal readiness declaration — fill in during study

| Field | My actual status / evidence |
|---|---|
| Date of assessment | |
| Device access and ownership/management | |
| Authorized practice location available? | |
| OS and shell, if known (otherwise pending) | |
| File and folder recognition | |
| Ability to read simple numerical expressions | |
| Roadmap and source-register access / accessibility needs | |
| Arithmetic diagnostic status, score and evidence | Not attempted yet / update after Session B |
| Safety readiness and evidence | Not assessed yet / update after Session C |
| Outstanding prerequisite or access blocker | |
| Remediation action and recheck date | |
| Entry decision | Ready for orientation / remediation required / practical access blocked |
| Next action | |

**Illustrative example, not a learner result:** A learner can use a managed computer to read lessons but has no approved shell access. They record the restriction, begin theory and arithmetic, and request an authorized practical environment. They do not mark the live-shell gate passed.

## 7. Independent practice — define your own objectives

Without copying the worked example, write one action–condition–evidence statement for each of the seven objective areas in section 4.2. Include the appropriate module owner and distinguish overview evidence from later evidence. Use these prompts:

| Area | Your task |
|---|---|
| Components and data | Describe the introductory diagram you will draw and what it must explain. |
| Hardware and execution | Specify what you will explain now and what an instruction trace will demonstrate later. |
| OS, runtime and files | Specify a safe file-navigation capability in one authorized environment. |
| Connectivity, risk and isolation | Specify how you will distinguish local and remote work and identify an unauthorized action. |
| Measurement and troubleshooting | Specify a calculation or comparison of expected and observed results. |
| Programming readiness | Specify what environment information you will record now and verify later. |
| Integration and communication | Specify how you will demonstrate overview completion and later capstone readiness. |

Check that each statement has an observable verb, realistic conditions, inspectable evidence and an owner. If it demands advanced implementation during the overview, move that implementation requirement to the existing owner module. Do not alter the curriculum tree.

## 8. Assessment gates and remediation

### 8.1 What must be completed at the overview exit?

The following conditions come from the overview learning design. They are curriculum-specific assessment thresholds, not external certifications. You do not take all of these tests in the current file.

| Gate | Required evidence | Where to complete |
|---|---|---|
| Arithmetic | At least 13/16 on a fresh equivalent diagnostic, with all designated core items correct; explain two answers independently | `beginner-diagnostic-and-basic-arithmetic-refresher.md` |
| Safety | Authorized non-elevated practice; disposable data; safe failed read and recovery; all safety criteria pass | `safe-lab-environment-and-tooling-guide.md` |
| Basic shell operations | Five independent operations, original and copy, safe missing-file recovery, and two explained cross-shell differences | `windows-linux-macos-command-equivalence-guide.md` |
| Conceptual knowledge | D00 diagram; at least eight correctly explained glossary terms including CPU, RAM, storage, OS, file and shell; final knowledge check at least 8/10 with units, safety and next-module items correct | `engineering-glossary-and-architecture-diagram-index.md`; `progress-tracker-and-mastery-checklist.md` |
| Learning readiness | All 14 overview deliverables addressed; dependency, depth, revisit, handoff, source, study and lesson records complete | Corresponding overview files |
| Independent practical check and evidence | Actual results recorded, sensitive details removed, independent practical assessment passed and all core overview competencies at score 2 | `progress-tracker-and-mastery-checklist.md` |

Designated core arithmetic items cover division by zero, order of operations, powers of two, bits/bytes, decimal/binary units, and time/rates. The tracker uses 0 (cannot explain or perform), 1 (can follow guided steps), and 2 (can independently perform and explain). Safety is a separate mandatory pass/fail gate. An average score must not conceal a safety failure.

### 8.2 If a prerequisite or objective is not met

```text
Identify the unmet requirement
        |
        v
Classify: knowledge gap / practical skill gap / access or safety blocker
        |
        v
Remediate within the authorized scope
        |
        v
Retest independently with a fresh example
        |
        +-- Pass: record evidence and proceed at the appropriate gate
        |
        +-- Not passed: record the gap and repeat targeted remediation
```

For example, if arithmetic is weak, use the next diagnostic file rather than trying to learn calculus. If you can only locate a file by copying someone else's instructions, practice with a different test filename in the authorized lab. If your device prevents a practical task, seek approved access rather than escalating privileges. Preserve the distinction between a failed skill assessment and an unavailable environment.

Before `01-Computer-Systems-and-Digital-Literacy/`, update your readiness declaration and confirm the consolidated overview exit gate. At each subsequent module gate, check the prerequisite skills, complete the relevant guided and independent assessments, and record outstanding dependencies. At Stage 0 exit, complete module 19's three capstone projects and final theoretical and practical evidence requirements. Then check the separate entry requirements of `02-Linux_Fundamentals/`.

## 9. Common mistakes and misconceptions

| Mistake | Correct approach |
|---|---|
| Requiring advanced mathematics before learning computer components | Learn basic arithmetic first; defer advanced mathematics to its designated owner. |
| Believing a high-specification AI workstation is mandatory | Use the available approved environment; assess later resource needs separately. |
| Treating a video or reading session as mastery | Demonstrate an independent task and explain the outcome. |
| Assuming permission because a command is technically possible | Verify authority, scope and safety before execution. |
| Treating expected output as an actual result | Record predictions and observations separately. |
| Treating an access limitation as a failed knowledge test | Record the blocker honestly and arrange appropriate access before a live assessment. |
| Claiming Stage 0 mastery after passing the overview | Complete the remaining modules, capstones and final assessments. |

## 10. Knowledge check and current-file completion

Answer these questions without referring to the explanations first:

1. What is the difference between a prerequisite, an objective and evidence?
2. Must you already know Python, Linux administration or calculus before starting this stage?
3. Why must an objective describe something observable?
4. If a managed computer blocks an exercise, what should you do?
5. Can you mark the arithmetic and safety gates passed before attempting their assessments?
6. What is the difference between the overview exit and the Stage 0 exit?
7. Which existing module owns the eventual reproducible Python workspace?
8. Which file comes next in the overview study sequence?

**Self-check guide:** (1) A prerequisite enables the activity; an objective states the target skill; evidence supports an assessment of that skill. (2) No. (3) An observable action allows a test of the target skill. (4) Stop the affected activity, seek authorized access, record the blocker and continue safe theory if possible. (5) No. (6) The overview establishes foundational readiness; Stage 0 requires the subsequent module and capstone outcomes. (7) Module 18, `18-Developer-Workstation-and-Programming-Readiness/`. (8) `beginner-diagnostic-and-basic-arithmetic-refresher.md`.

Correct any misunderstanding and explain the answer again in your own words. This self-check supports the current file; it does not replace the formal overview knowledge assessment.

### Current-file completion checklist

- [ ] I have addressed every entry-readiness item through actual readiness evidence or a specific remediation/access plan.
- [ ] I can distinguish entry readiness, overview completion and Stage 0 completion.
- [ ] I have written one measurable objective for each of the seven objective areas and assigned later dependencies to their existing owners.
- [ ] I have completed a personal readiness declaration, keeping unattempted arithmetic and safety assessments explicitly pending.
- [ ] I can explain why advanced mathematics, programming experience and expensive hardware are not prerequisites for the overview.
- [ ] I understand that hands-on activities require the relevant safety checks and that failed or unattempted gates cannot be recorded as passes.
- [ ] I have corrected the knowledge-check misunderstandings and identified my next learning action.

## 11. Next learning action

Proceed to `beginner-diagnostic-and-basic-arithmetic-refresher.md` for Session B once the orientation and this readiness declaration are addressed. The arithmetic diagnostic will establish the numerical baseline, identify gaps and provide a remediation and fresh-retest process. Keep the declaration current as the remaining overview assessments are completed.

Do not begin the next module, `01-Computer-Systems-and-Digital-Literacy/`, until the complete overview exit requirements are satisfied.
