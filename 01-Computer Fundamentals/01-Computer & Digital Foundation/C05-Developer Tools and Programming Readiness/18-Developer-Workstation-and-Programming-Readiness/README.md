# Module 18 — Developer Workstation and Programming Readiness

## 1. Module orientation

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C05-Developer Tools and Programming Readiness/` |
| Module | `18-Developer-Workstation-and-Programming-Readiness/` |
| Current file | `README.md` |
| Learning level | Foundational; before formal programming |

A **developer workstation** is a computing environment in which a developer can edit, execute, inspect, document and manage software safely. It includes the computer and operating system, development tools, project files and the configuration that connects them. It need not be a powerful computer or a dedicated commercial workstation.

Imagine receiving a small Python program from a colleague. You must know where to save it, which application edits it, which interpreter runs it, how to determine whether its output is correct and how to preserve or recover changes. Installing a code editor alone does not give you those capabilities.

This module teaches the foundations needed to establish and verify such a workspace. You will work with supplied programs rather than write independent algorithms. Your goal is to understand the tools, predict their behavior, observe actual results and explain what the evidence establishes.

### 1.1 Learning objectives

By the end of the module, you should be able to:

1. Distinguish a code editor, IDE, terminal, shell, operating system and Python interpreter.
2. Identify a project root, current working directory and actual interpreter executable; reconcile editor and terminal selection.
3. Select authorized tools from trusted sources and explain why installation alone is insufficient evidence of readiness.
4. Create and verify a project-local Python virtual environment; explain the difference between dependency isolation and security isolation.
5. Explain the roles of `pip`, `uv`, dependency declarations, installed-package inventories and lockfiles; reconstruct a dependency-free environment.
6. Distinguish formatting, linting, debugging and behavioral verification.
7. Inspect and maintain a local Git repository, understand remote repositories and SSH trust, and prevent sensitive information entering version control.
8. Run supplied programs and interpret their output, error stream and exit status separately.
9. Document setup, observations, limitations and safe recovery; independently repeat the core workflow and produce a workspace health-check handoff.

## 2. Curriculum position and prerequisite readiness

The module integrates earlier computer-system concepts into an actual development workflow. Use the following references to revisit knowledge gaps rather than treating every earlier lesson as a new subject.

| Earlier module | What you need here |
|---|---|
| `00-Stage-0-Overview/` | Authorized learning workspace, evidence discipline and study method. |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, software, applications and system components. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Data sizes, units and basic storage measurements. |
| `03-Digital-Logic-and-Computer-Building-Blocks/`, `04-CPU-Organization-and-Instruction-Execution/`, `05-Memory-Architecture-and-Hierarchy/`, `06-Storage-Devices-and-Data-Persistence/`, `07-Motherboard-Buses-Devices-and-System-Boot/` | Execution, CPU architecture, memory, persistent files and platform compatibility. |
| `08-Operating-Systems-and-Process-Management/`, `09-Operating-System-Memory-Management/` | Programs, running processes, permissions and memory/resource awareness. |
| `10-Filesystems-Files-and-Data-Formats/` | File trees, extensions, absolute and relative paths, configuration files. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Navigation, command lookup, streams, shell environment and exit status. |
| `12-Programs-Languages-and-Runtime-Foundations/` | Source files, executable programs, interpreters and runtimes. |
| `13-Computer-Networks-and-Internet-Fundamentals/`, `14-Computer-Security-Privacy-and-Reliability/` | Network hosts and ports, trusted communication, authorization, credentials, backups and recovery. |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`, `16-GPU-and-AI-Accelerator-Architecture/` | Distinguish dependency environments from virtual machines and containers; understand hardware compatibility. No GPU or virtual machine is required here. |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Observe before changing, isolate causes, measure resource usage and verify corrective actions. |

### 2.1 Prerequisite diagnostic

Answer these questions in your own words before starting the lessons:

- What is the difference between a file and a directory, and between an absolute path and a relative path?
- How does a program differ from a running process? What is the difference between source code and an executable?
- What are standard input, standard output, standard error and process exit status?
- What is the purpose of a shell and its `PATH` environment variable?
- Why should ordinary learning activities not require administrator or root access?
- What do a network host and port identify? What is the basic difference between a public and a private key?
- Why are a saved history and a separate backup not the same thing?

Demonstrate safe navigation to an authorized learning folder and open an existing harmless text file without executing it. Record each prerequisite as READY, REVISIT or PENDING. If you cannot explain a concept, revisit its earlier module. If access is missing, do not confuse an environmental blocker with a knowledge gap.

### 2.2 Scope and downstream handoff

This is not a Python syntax, package development, software architecture, cloud deployment or advanced Git course. Independent programming, package publishing, native extension compilation, complex branching and merging, destructive history rewriting, CI/CD implementation and production SSH administration are deferred.

After completing Module 18, proceed to `19-Integrated-Capstone-and-Programming-Readiness/` when its prerequisites are met. The following stage in this discipline is `02-Linux_Fundamentals/`, whose overview is `00-Stage-1-Overview/`. The Stage 1 handoff is therefore preparation for further curriculum work, not a declaration that all Linux or programming prerequisites have been passed. Formal Python studies belong to `02-Python Programming & DSA/`, which has its own programming-stage readiness requirements.

The environment practices learned here recur in data engineering, DevOps, backend engineering, ML experimentation and AI applications. Later disciplines extend them with automated tests, deployment, data/model provenance, infrastructure and operational controls.

## 3. Mental model of a development workspace

```text
                   Authorized computer and operating system
                                    |
            +-----------------------+------------------------+
            |                       |                        |
      Editor / IDE           Terminal interface           Git tool
            |                       |                        |
       saved files                 Shell                     |
            |                       |                        |
            |                launches a process              |
            |                       |                        |
            +----------> Python interpreter reads            |
                         a supplied source file              |
                                    |                        |
                           project environment          project files
                           + available packages              |
                                    |                 working tree
                          stdout / stderr / status          |
                                    |                    staging area
                              evidence record                |
                                                        local commits
                                                             |
                                                     optional remote
```

The diagram shows logical relationships, not a universal process hierarchy. An editor can launch a Python process directly or through an integrated terminal. Git manages selected project-file versions; it does not execute Python. A virtual environment provides a project-specific dependency context, not a separate operating system or a security sandbox.

| Component | Responsibility | Important distinction |
|---|---|---|
| Editor / IDE | Edit and organize source files; may integrate language tools | Not necessarily the runtime that executes code |
| Terminal | Interface for interacting with command-line programs | Not itself the command-language interpreter |
| Shell | Interpret commands and start programs | Not the Python interpreter |
| Python interpreter | Execute Python instructions | Version alone does not identify the executable or environment |
| Virtual environment | Maintain project-specific Python package context | Does not prevent code from accessing files permitted to your OS user |
| `pip` / `uv` | Install and resolve packages; uv also supports project/environment workflows | A tool must target the intended environment |
| Declaration / lockfile | Describe requested dependencies / record a tool-specific resolution | A lock does not guarantee identical behavior on all machines |
| Git | Record selected file snapshots locally | A commit is not a remote upload or an independent backup |
| Remote repository | Support shared repository history and collaboration | Local simulation is not proof of live SSH authentication |
| README / notes / evidence | Explain setup, observations and limitations | Expected output is not an actual result |

**Worked scenario (illustrative):** An editor selects one Python environment while an existing shell still launches another. Both interpreters might report the same version but use different package directories. Instead of reinstalling packages, identify the shell command, the actual executable and the editor selection. Later lessons teach how to reconcile these observations safely.

## 4. Original module project tree

The following is the curriculum inventory, not a directory that you must recreate for the practical exercise. Study each file in the designated sequence in Section 5.

```text
18-Developer-Workstation-and-Programming-Readiness/
├── 01-editor-ide-vscode-and-integrated-terminal.md
├── 02-file-tree-workspaces-and-project-structure.md
├── 03-extensions-and-trusted-editor-configuration.md
├── 04-install-and-verify-python-interpreter-from-trusted-source.md
├── 05-python-versions-interpreter-selection-and-path.md
├── 06-virtual-environments-and-dependency-isolation.md
├── 07-pip-uv-and-package-manager-roles.md
├── 08-reproducible-environment-and-lockfile-awareness.md
├── 09-formatter-linter-and-debugger-purpose.md
├── 10-git-local-repositories-commits-and-working-tree.md
├── 11-github-remote-repositories-and-ssh-keys-basics.md
├── 12-gitignore-secrets-and-safe-version-control.md
├── 13-readme-documentation-and-learning-notes.md
├── 14-run-a-provided-hello-world-and-inspect-exit-status.md
├── 15-workspace-health-check-and-stage-1-handoff.md
├── 16-git-diff-status-and-safe-change-recovery.md
├── Labs/
│   ├── 01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-bootstrap-and-verify-a-clean-python-workspace.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 5. Learning sequence and study method

Study the numbered theoretical files in numeric order, regardless of any future subject grouping. Keep `learning-notes.md` as an ongoing record from the beginning. Read the laboratory and project contracts before their activities, and read the project acceptance criteria before building the final project.

| Phase | Files or lesson numbers | Suggested study time |
|---|---|---:|
| Orientation | `README.md`, prerequisite diagnostic and learning contract | 1–2 h |
| Editor and workspace | 01–03 | 3–4 h |
| Python and environment | 04–08 | 6–9 h |
| Quality and version control | 09–12 | 5–7 h |
| Documentation and execution | 13–14 | 2–3 h |
| Health and recovery | 15–16; repeat the health check afterward | 3–4 h |
| Guided laboratory | `Labs/README.md`, guided lab | 3–4 h |
| Independent laboratory and project | Independent practice, `Projects/README.md`, acceptance criteria, final project | 5–7 h |
| Assessment | `practice-questions.md`, `module-review-and-mastery-check.md` | 2–3 h |
| **Total** | Flexible estimate, not a deadline | **30–43 h** |

### 5.1 Lesson-by-lesson map

| Lesson | Main question you should be able to answer |
|---|---|
| 01 | How do an editor, IDE, integrated terminal, shell and runtime work together? |
| 02 | How do the project root, editor workspace and current directory differ? |
| 03 | How do I evaluate extensions and trust configuration safely? |
| 04 | How do I choose and verify an authorized Python interpreter? |
| 05 | Which Python executable is actually running, and how does the shell find it? |
| 06 | How does a virtual environment isolate dependencies, and what does it not isolate? |
| 07 | What do pip and uv manage, and how do I identify the target environment? |
| 08 | What makes an environment reconstructable, and how does a lock differ from an inventory? |
| 09 | How do formatting, linting, debugging and behavioral verification differ? |
| 10 | How do Git's working tree, index and commits relate? |
| 11 | How do remote repositories and SSH trust work? |
| 12 | How can I avoid committing secrets or generated files? |
| 13 | What makes setup instructions and learning notes useful and trustworthy? |
| 14 | How do I distinguish program output from process exit status? |
| 15 | What evidence supports workstation readiness? |
| 16 | How can I inspect, unstage and safely restore a known change? |

Lesson 15 is an initial health check. Complete Lesson 16 and repeat the check for final sign-off. Apply credential protection and ignore rules before any staging, even though the detailed lesson on those topics is Lesson 12.

### 5.2 Study loop for every lesson

1. Recall its prerequisites and identify the learning objective.
2. Study the concept, purpose, internal working mechanism and relationships.
3. Predict what a supplied example or command should do before running it.
4. Perform only the authorized, scoped demonstration for your operating system and shell.
5. Compare expected behavior with observations and explain discrepancies.
6. Record sanitized evidence and correct misconceptions in `learning-notes.md`.
7. Attempt the independent exercise and mastery check without copying the guided solution.
8. Remediate an unmet prerequisite or failed gate before advancing.

## 6. Workstation preparation and safe tool inventory

### 6.1 Required and optional resources

| Resource | Core need and limitations |
|---|---|
| Authorized desktop or laptop | Windows, Linux or macOS with compatible, supported tools. No specific GPU or paid hardware upgrade is required. |
| Editor | Existing approved VS Code preferred; a plain text editor plus separate terminal can demonstrate equivalent core file operations if installation is restricted. VS Code-specific demonstrations remain pending. |
| Shell | PowerShell on Windows or Bash/zsh on Linux/macOS; use only the matching instructions. Command Prompt has different syntax. |
| Python | Compatible supported base interpreter with usable `venv` and `pip`; verify actual executable and version. |
| Git | Compatible local Git installation; the later lab uses `git restore` and explicit initial-branch selection (Git 2.28 or later for the latter). |
| Disk space | Inspect available storage for tools, two small environments and evidence. Actual requirements depend on OS and installations. Do not assume a universal minimum. |
| Optional tools | Approved Python editor support, quality tools, uv and authorized GitHub access. Local core execution requires no third-party Python packages or live remote account. |

Existing approved installations should be reused if compatible. If something is missing, record it rather than installing it during orientation. Lessons 03 and 04 address trusted extensions and interpreter installation. Use official publisher or authorized OS/enterprise channels and verify compatibility, product identity and provenance. No tool purchase, paid API, cloud resource, new VM or administrator access is required for the core activity when compatible tools are available.

### 6.2 Choose the environment track

| Track | Learning path |
|---|---|
| A — Full local workspace | Approved editor, Python with venv/pip and Git; complete the actual core workflow and editor demonstration. |
| B — Restricted local workspace | Use an approved plain editor and separate terminal with Python and Git; mark live VS Code-specific checks pending. |
| C — Missing required tools or read-only access | Study provided examples and state diagrams, predict outcomes and record missing capabilities; hands-on readiness remains pending. |
| D — Optional uv / GitHub | Separate approved project for uv; live GitHub/SSH only with separate authorization. These are extensions to A or B, not replacements for core evidence. |

On Windows, use a verified Windows interpreter in the Windows workspace. If using an already authorized WSL installation, treat it as a separate Linux environment and use its own interpreter and Git. Do not mix Windows and Linux virtual-environment executables. On Linux, preserve the distribution-managed Python; on macOS, follow applicable supported installation guidance. Never change global PATH or security policy just to make an example work.

### 6.3 Read-only orientation activity

**Purpose:** Establish which shell and existing development tools are available. This is an inventory, not the guided installation or environment-creation lab.

Open an authorized terminal in your private learning workspace. First identify the shell from the application's terminal profile or other known configuration. Do not type the following commands into a Python interactive prompt. Execute one command at a time, stop if an unexpected executable or security prompt appears, and only invoke software whose provenance and use are already approved.

**Windows PowerShell:**

```powershell
Get-Location
Get-Command python -All
Get-Command py -All
Get-Command git -All
```

If the inventory identifies an approved Python command, run its version check (`python --version` or `py --version`) and matching executable inspection (`python -c "import sys; print(sys.executable)"` or `py -c "import sys; print(sys.executable)"`). Run `git --version` only if the discovered Git is approved. A missing command is a finding, not an instruction to install software.

**Linux/macOS Bash or zsh:**

```bash
pwd
command -v python3
command -v git
```

If the discovered tools are approved, run:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
git --version
```

| Command or option | Purpose and interpretation |
|---|---|
| `Get-Location` / `pwd` | Report the current working location. In this exercise PowerShell should be in a filesystem location. Compare with the intended folder. |
| `Get-Command NAME -All` | Show matching PowerShell commands, including possible aliases or functions. `NAME` is explanatory notation; use the actual names above. |
| `command -v NAME` | Report how a Bash/zsh shell resolves a command name; no result with nonzero status may indicate no matching command. A reported name is not necessarily a trusted binary path. |
| `--version` | Ask an approved executable or launcher to report its version. Does not prove that an editor uses it. |
| `-c "import sys; print(sys.executable)"` | Ask Python to execute a supplied short statement and report its interpreter path. `-c` supplies code on the command line; no Python syntax knowledge is required here. |

These commands are intended to inspect rather than deliberately modify project files or configuration. Launching existing programs can still execute startup behavior, so only use trusted tools in an authorized environment. Do not paste raw paths, full environment dumps or screenshots containing private information into shared notes.

**Expected observations:** a current directory; available command identities or command-not-found messages; version text and interpreter path for approved installed Python; Git version for approved installed Git. Exact values depend on your workstation. A command resolving to an alias, wrapper or unexpected installation needs investigation before execution. An absent VS Code command-line launcher does not establish that its GUI is absent.

**Check your understanding:** Can you explain why the reported Python version is not enough to prove that the correct interpreter is selected? Which observation would you collect next? Full environment alignment belongs to Lessons 05–06.

## 7. Practical safety and troubleshooting contract

All later practical work takes place in a new learner-owned private directory. A suggested layout for the separate practical workspace is:

```text
module18-practice/
├── module18-guided/
├── module18-independent/
├── module18-project/
└── evidence-private/
```

This is an illustrative future lab layout, not an addition to the original curriculum tree. Do not create repositories at your home directory, in a parent repository, in a shared or production folder, or on systems where you lack permission. Detailed creation and verification belong to `Labs/README.md` and the guided lab.

Observe the following rules throughout the module:

- Keep editor security controls enabled. Do not trust unknown projects or install unfamiliar extensions, packages or scripts merely to resolve an error.
- Use synthetic files and dummy credentials only. Never disclose private keys, real API tokens, passwords or personal environment details.
- Do not modify system-managed Python, install packages globally, elevate privileges, bypass security warnings or weaken shell execution policy. Direct venv execution is an alternative to activation where appropriate.
- Use one small approved project environment at a time. Recreate environments rather than copying them across machines. Exclude generated environments, caches and sensitive files from Git; ignore rules do not remove previously tracked secrets.
- Inspect repository root and changes before writes; stage explicitly named safe files. Preserve a verified copy of unique work before any scoped restore. A local commit is not a substitute for a separate backup.
- Keep private raw evidence outside the practice repository. Share only necessary redacted results.
- No live SSH/GitHub connection, paid resource or external data is needed for core completion. A local bare Git repository may simulate remote operations without verifying SSH or account access.
- Stop if a command targets an unknown directory, an unexpected permission or trust warning appears, disk space is insufficient, a real credential is exposed, or a network or paid operation lacks authorization. Do not delete unknown files to free space. Preserve safe evidence and seek help from the environment owner.

When troubleshooting, follow this reasoning sequence:

```text
State the expected behavior
          |
Collect the smallest relevant observation
          |
Compare expected and observed state
          |
Form a plausible explanation
          |
Choose a safe, scoped correction (or stop)
          |
Repeat the relevant check and document the result
```

For example, if a terminal reports that Python is unavailable, first inspect the shell and command resolution. An absent command, an unexpected alias and an unapproved interpreter are different situations. Do not reinstall tools or globally modify PATH as a default response.

## 8. Evidence and completion standard

Use these evidence labels in all learning notes, labs and projects:

| Label | Meaning |
|---|---|
| OBSERVED | Personally inspected or executed; record date, environment, action, result and scope. |
| EXPECTED | Predicted behavior; not an execution result. |
| ILLUSTRATIVE | Invented explanatory example. |
| SUPPLIED | Provided fixture or diagnostic scenario; not necessarily observed on your workstation. |
| PENDING | A required observation is unavailable or has not been performed. |

A local remote simulation may be OBSERVED as a local operation but cannot establish live GitHub access. A zero exit status is not proof of correctness. A successful `pip check` is not a software security assessment. A clean Git status is not proof that no ignored or external sensitive files exist. Record what the evidence actually supports.

### 8.1 Final core readiness gates

| Gate | Required evidence or explanation |
|---|---|
| Authorization and provenance | Approved tools, workspace, platform and version inventory. |
| Workspace and interpreter | Correct root, actual base and virtual interpreter identity; editor selection checked when available. |
| Isolation and dependencies | Verified project venv, pip association and dependency consistency; explain pip/uv and lock distinctions. |
| Program execution | Correct supplied Hello World output and status; intentional failure and wrong-but-zero fixtures correctly interpreted. |
| Quality tooling | Explain formatter, linter and debugger; demonstrate when approved tools are available and label unavailable checks. |
| Local Git and privacy | Reviewed explicit staged paths, local commit, ignored synthetic `.env` and no real credentials. |
| Recovery | Both diffs inspected, unstaging preserves edit, verified external backup and authorized single-file restoration. |
| Reproduction | Independent repeat from a fresh directory/environment without copying a venv or prior repository state. |
| Remote trust | Explain user public/private keys, server host verification and the limits of local simulation. |
| Documentation and handoff | Reproducible README, notes, evidence, limitations and health-check report repeated after Lesson 16. |

The roadmap defines a 100-point project rubric with a threshold of at least 85 points **and all critical gates satisfied**. Practice questions have a separate formative target of at least 27 of 32 correct, with designated safety questions answered correctly. Consult the corresponding assessment files for detailed criteria rather than using a score alone to assert readiness.

Use PASS only when the applicable knowledge and actual required evidence are sufficient. REMEDIATE means a gap needs correction and reassessment. PENDING means evidence, tooling or authorization is unavailable. STOP means a safety breach requires resolution before retesting. Missing mandatory local execution evidence prevents unconditional practical readiness even if conceptual understanding is strong. Optional live services are not mandatory core gates.

## 9. Orientation learning contract — complete before Lesson 01

Write a one-page record in your private learning workspace or on paper. Keep it separate from this curriculum README. Use redacted paths and do not include real credentials.

| Field | Your entry |
|---|---|
| Date and operating system / version / architecture | |
| Intended private learning folder and permission owner | |
| Available disk space and resource constraints | |
| Editor, shell and current location | |
| Approved Python command, version and executable (redacted) | |
| Approved Git command and version | |
| Tool provenance / approval status and unresolved compatibility | |
| Chosen track (A, B or C; optional D if authorized) | |
| Prerequisite diagnostic: READY / REVISIT / PENDING | |
| Planned study sequence and flexible study budget | |
| Evidence storage, privacy and redaction plan | |
| Missing capabilities, blockers and next authorized action | |

If you cannot inspect a field safely, mark it PENDING. Do not invent results or install software just to complete this form. Review your contract with the mentor before undertaking configuration changes.

### 9.1 Orientation mastery check

Without referring to the diagram, explain:

1. Why this module is about verified programming readiness rather than learning Python syntax.
2. How a saved Python file reaches an interpreter and why editor, shell and runtime are distinct.
3. Why a working Python command and a local Git commit do not by themselves prove a complete development workspace.
4. What you will do if an installation is prohibited or a command points to an unexpected executable.
5. Why the Stage 0 integrated capstone and applicable Stage 1 gates still remain after this module.

**Orientation completion:** Correctly explain these distinctions, identify the authorized workspace and chosen environment track, record prerequisite status and blockers, and acknowledge the practical safety and evidence requirements. Revisit any unmet conceptual prerequisites. A completed learning contract does not certify actual workstation readiness; that assessment occurs after the lessons, labs and project.

## 10. Next scheduled file

`01-editor-ide-vscode-and-integrated-terminal.md`

Begin only after completing the orientation and resolving relevant prerequisite knowledge gaps. Continue maintaining `learning-notes.md` throughout the module.
