# Stage 0 — Orientation and Navigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `README.md`  
**Version:** 1.0 | **Audience:** Complete beginner

## 1. Start here

Welcome to Stage 0. This stage builds the computer-system knowledge you will need to understand software, data pipelines, machine learning and AI infrastructure. You do not need to know how to program before starting.

A README is an introductory document that explains what a body of work is for, how to navigate it, where to begin and how to determine completion. This README is your navigation guide for the entire stage, not a substitute for its individual lessons.

### What you will be able to do after reading this file

- Identify your discipline, stage, category, module and current file.
- Read a directory tree and trace a path from its root to a particular file or folder.
- Describe the purpose of the six Stage 0 categories and distinguish Stage 0 from the later Linux stage.
- Distinguish theoretical lessons, guided labs, independent practice, projects, acceptance criteria and mastery checks.
- Identify your next file and the next module, and know where to record progress or seek help.

There are no technical knowledge prerequisites for this README. You can complete its navigation exercises on paper or in a text editor. Do not install software, change system settings or run administrative commands to complete it.

## 2. How to understand the curriculum hierarchy

A **file** is a named unit of information, such as a text document. A **directory** (also called a folder) organizes files and other directories. A **parent directory** contains a **child** file or directory; directories with the same parent are siblings. A **path** identifies a location in a directory structure.

The curriculum organizes learning into these five levels:

| Level | Meaning | Your current location |
|---|---|---|
| Discipline | Broad engineering field | `01-Computer Fundamentals/` |
| Stage | Major progression of learning | `01-Computer & Digital Foundation/` |
| Category | Related technical subject areas | `C01-Computing and Digital Foundations/` |
| Module | A bounded unit of study | `00-Stage-0-Overview/` |
| Topic or file | Individual lesson or learning artifact | `README.md` |

A directory tree shows these relationships through indentation and connecting lines. A trailing `/` denotes a directory in this curriculum's notation. The `.md` extension denotes a Markdown document. Markdown is a plain-text format that uses conventions such as `#` for a heading and backticks to distinguish literal filenames or technical terms. For example, `README.md` is a filename, not a command to execute.

Here is a navigation excerpt; the omitted portions are not removed from the curriculum.

```text
01-Computer Fundamentals/
├── 01-Computer & Digital Foundation/
│   ├── C01-Computing and Digital Foundations/
│   │   ├── 00-Stage-0-Overview/
│   │   │   ├── README.md
│   │   │   └── ... (13 other files)
│   │   ├── 01-Computer-Systems-and-Digital-Literacy/
│   │   └── 02-Number-Systems-and-Digital-Data-Representation/
│   └── ... (five other categories)
├── 02-Linux_Fundamentals/
├── Computer_Fundamentals.md
└── README.md
```

`├──` indicates an entry followed by another entry at the same level; `└──` marks the last displayed entry at that level. Vertical lines and indentation connect an entry to its parent. The ellipses above are explanatory placeholders, not real directory names.

Your current file's curriculum path is:

```text
01-Computer Fundamentals/01-Computer & Digital Foundation/C01-Computing and Digital Foundations/00-Stage-0-Overview/README.md
```

The next module's curriculum path is:

```text
01-Computer Fundamentals/01-Computer & Digital Foundation/C01-Computing and Digital Foundations/01-Computer-Systems-and-Digital-Literacy/
```

These are curriculum-relative paths written with `/` separators; they are not absolute paths on your device. Preserve the names, spaces, underscores, ampersand and numbering when navigating the actual tree.

## 3. What Stage 0 teaches

A computer receives or retrieves information, performs operations on it, and produces results. It may also store information for later use. This simple mental model will become more precise as you study each category.

```text
Input / existing data
         |
         v
 Processing (instructions acting on data)
         |
         v
 Output / results

 Storage can supply input and retain results.
```

For example, when you type and save a note, an application accepts your input, the operating system helps manage access to resources, and storage retains the saved file. You will study the individual mechanisms in later modules. You do not need to explain every internal step today.

### The six categories

| Exact category | What you will learn | Why it matters later |
|---|---|---|
| `C01-Computing and Digital Foundations/` | Computer components, digital literacy, number systems and data representation. | Understand what data and computing resources are before writing programs. |
| `C02-Computer Hardware and Processor Architecture/` | Digital logic, CPU, memory, storage, buses, boot and GPU/AI accelerator architecture. | Reason about computation, memory capacity and hardware constraints. |
| `C03-Operating Systems, Runtimes and Virtualization/` | Processes, operating-system memory, filesystems, program execution and isolated compute environments. | Understand how applications run and use system resources. |
| `C04-Networking, Security and Reliability/` | Communication between computers, access boundaries, privacy and safe operation. | Build and operate systems that communicate and protect information. |
| `C05-Developer Tools and Programming Readiness/` | Terminal, shell, Linux fundamentals and developer workstation preparation. | Prepare to execute, inspect and troubleshoot software. |
| `C06-System Performance Engineering and Integrated Assessment/` | Resource measurement, troubleshooting and integrated capstone assessments. | Learn to diagnose problems using observable evidence rather than guesses. |

The category order groups related subjects. The recommended learning order can interleave categories when one module requires knowledge from another. Follow the [module dependency and study order](module-dependency-and-study-order.md) rather than assuming tree indentation or category order is the complete study sequence.

### Stage 0 versus the later Linux stage

| Stage | Main purpose |
|---|---|
| Stage 0 — `01-Computer & Digital Foundation/` | Learn how computer systems represent information, execute programs, use resources, communicate and fail. Develop safe basic operating and troubleshooting skills. |
| Stage 1 — `02-Linux_Fundamentals/` | Develop deeper practical Linux command-line, filesystem, administration, data-processing, networking and operational skills in authorized environments. |

Stage 0 provides the mental models and initial skills. Stage 1 develops more operational depth. Neither the overview nor Stage 0 alone establishes advanced Linux administration competence.

## 4. How the overview fits into Stage 0

Your current category contains three modules:

1. `00-Stage-0-Overview/` — establish readiness, safety rules, learning methods and assessment expectations.
2. `01-Computer-Systems-and-Digital-Literacy/` — identify computer components, understand their roles and interpret basic system specifications.
3. `02-Number-Systems-and-Digital-Data-Representation/` — learn how information and numbers are represented digitally.

Orientation comes first because you need to know how to navigate the material, work safely, identify gaps in your knowledge and verify what you learn. Digital literacy gives you concrete system examples; data representation then develops the numerical foundations needed to reason about those systems.

The overview is not where you master hardware architecture, program in Python, configure servers or train AI models.

## 5. How to study the overview

Use the sequence below. The rows group files by study session; within each row, follow the indicated order. Links are relative to this README and refer to the existing curriculum filenames. A linked file may still be awaiting instructional development.

| Session | Files to study in order | Purpose |
|---|---|---|
| A | `README.md` → [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md) | Orientation and readiness |
| B | [beginner-diagnostic-and-basic-arithmetic-refresher.md](beginner-diagnostic-and-basic-arithmetic-refresher.md) | Diagnose and remediate arithmetic gaps |
| C | [safe-lab-environment-and-tooling-guide.md](safe-lab-environment-and-tooling-guide.md) → [windows-linux-macos-command-equivalence-guide.md](windows-linux-macos-command-equivalence-guide.md) | Establish safe practice before executing commands |
| D | [module-dependency-and-study-order.md](module-dependency-and-study-order.md) → [core-prerequisite-vs-deferred-depth-mastery-matrix.md](core-prerequisite-vs-deferred-depth-mastery-matrix.md) → [optional-depth-and-revisit-guide.md](optional-depth-and-revisit-guide.md) | Determine study order and depth |
| E | [engineering-glossary-and-architecture-diagram-index.md](engineering-glossary-and-architecture-diagram-index.md) → [authoritative-learning-resources-and-reference-register.md](authoritative-learning-resources-and-reference-register.md) | Develop vocabulary, diagrams and reliable source records |
| F | [lesson-template-and-learning-method.md](lesson-template-and-learning-method.md) → [learning-plan.md](learning-plan.md) → [downstream-roadmap-handoff-map.md](downstream-roadmap-handoff-map.md) | Establish a repeatable learning method and downstream connections |
| G | [progress-tracker-and-mastery-checklist.md](progress-tracker-and-mastery-checklist.md) | Review evidence, remediate gaps and complete the overview gate |

Start recording your progress and source questions from the beginning; formalize those records when their corresponding files are studied. The overview is estimated to take 8–12 focused hours, with extra time if remediation is needed. This is a planning estimate, not a deadline.

For each lesson, follow the learning loop:

```text
Theory → Conceptual understanding → Technical explanation
   → Worked example → Guided practice → Independent practice
   → Assessment → Mastery verification
```

If you cannot explain or independently repeat a task, revisit the relevant material before marking it as mastered.

## 6. Understand the learning artifacts

| Artifact | Function | Example from computer fundamentals |
|---|---|---|
| Theoretical topic | Explains a concept and its underlying mechanism. | Understand the difference between RAM and persistent storage. |
| Guided lab | Investigates a bounded problem with instructions and expected observations. | Follow instructions to identify memory and storage information in your system settings. |
| Independent practice | Tests whether you can apply a skill without copying instructions. | Locate the same kinds of information independently and explain what you found. |
| Project | Integrates several skills to produce a coherent deliverable. | Create a component map of your computer using recorded observations. |
| Acceptance criteria | Specify observable conditions the deliverable must satisfy. | The map identifies major components and distinguishes memory from storage. |
| Mastery check | Evaluates your ability to explain, perform and verify the skill independently. | Explain the map without notes and correct a mistaken component label. |

These are illustrative examples, not additional mandatory projects. Use the actual module instructions when they are available.

In an engineering environment, a project is not considered complete merely because its directory exists or its expected output looks plausible. Teams need evidence that requirements are met. For your learning, distinguish an **expected result** (what you predict will happen) from an **observed result** (what you actually inspect). Do not claim you completed a lab that you only read about.

## 7. Guided practice: navigate the curriculum

Use the excerpt in section 2 or the full curriculum index. No terminal or software installation is required.

1. Locate the discipline root `01-Computer Fundamentals/`.
2. Find `01-Computer & Digital Foundation/` inside it.
3. Locate `C01-Computing and Digital Foundations/`.
4. Trace the path through `00-Stage-0-Overview/` to `README.md`.
5. Return conceptually to the parent category and locate `01-Computer-Systems-and-Digital-Literacy/`.
6. Find `02-Number-Systems-and-Digital-Data-Representation/` and explain why it follows digital literacy.
7. Return to the discipline root and identify `02-Linux_Fundamentals/`.

**Expected understanding:** `README.md` is a child of the overview directory. The overview and the next two modules are siblings within C01. The Linux stage and the digital foundation stage are siblings under the discipline root.

### Independent practice: produce a navigation guide

Without copying the guided steps, write a six-to-ten-line navigation guide in your personal study notes or the existing progress record. It must contain:

- The exact discipline, stage, category and module names.
- The path from the discipline root to this README.
- The path from the discipline root to the digital literacy module.
- Your next file, the next module and one topic you will defer.
- A brief description of how you will record completion and request help.

Compare your result with the index only after attempting it. Correct any spelling, indentation or hierarchy error and repeat the exercise independently. Do not create a new mandatory curriculum file for this exercise.

## 8. Scope limits, common mistakes and help

| Common mistake | Correct approach |
|---|---|
| Assuming every listed file must be studied immediately. | Follow the dependency map and distinguish core requirements from deferred depth. |
| Confusing a directory-tree index with a completed lesson or working implementation. | Open and study the actual file when it is available; record missing content as a blocker. |
| Starting with GPU programming, cloud accounts or software installations. | Complete orientation, readiness and safety first. Advanced topics have later owners. |
| Confusing a stage, category, module and file. | Trace parent-child relationships and keep original names unchanged. |
| Counting reading or copying as mastery. | Demonstrate independent understanding and record actual evidence. |

If you get stuck, identify the exact curriculum path, describe the task, state what you expected and what you observed, and list what you have tried. If a file is absent, say so instead of inventing its contents. Share only information necessary for troubleshooting; omit credentials, personal paths and private data. Never escalate permissions or change system configuration simply to overcome a learning blocker.

## 9. README completion gate

Answer these questions without referring to the worked examples:

1. What are the two stages in Computer Fundamentals, and how do their purposes differ?
2. What are the six Stage 0 categories, and what does each teach at a high level?
3. What is the parent directory of `README.md`, and what is the parent category of that directory?
4. What are the exact paths to this overview and the next module?
5. Why must orientation precede the other two C01 modules?
6. How do a guided lab, independent practice, project, acceptance criteria and mastery check differ?
7. Why does a listed project filename not prove that the project has been implemented?

Check your answers against sections 2–6 after attempting them. Correct misunderstandings and retest without notes.

- [ ] I can locate the correct stage and trace the current path independently.
- [ ] I can identify the next file and next module without notes.
- [ ] I can describe all six categories and the Linux-stage distinction.
- [ ] I can distinguish lessons, labs, independent practice, projects and assessments.
- [ ] I have completed the six-to-ten-line navigation guide.
- [ ] I know where my dependency and progress records belong and what to do if blocked.

Record your result in [progress-tracker-and-mastery-checklist.md](progress-tracker-and-mastery-checklist.md) when available. Consult [module-dependency-and-study-order.md](module-dependency-and-study-order.md) for the full stage sequence. Until those files are available, retain your observations in personal notes and leave the corresponding gates pending.

Passing this gate completes only the README orientation. It does not complete the entire overview or Stage 0. The overview requires all 14 deliverables, readiness assessments and practical evidence; the stage requires its subsequent module and capstone gates.

## 10. Next action

**Next file:** [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md).

**Next module after passing the entire overview gate:** `01-Computer-Systems-and-Digital-Literacy/`.

Complete the README assessment and proceed to the next file only when instructed. Do not skip ahead into the next module.
