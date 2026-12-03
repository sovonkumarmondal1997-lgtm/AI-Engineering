# Lesson 13 — README documentation and learning notes

## 1. Lesson orientation, objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `13-readme-documentation-and-learning-notes.md`

**Learning position:** After Lesson 12 (`.gitignore`, secrets and safe version control); before Lesson 14 (running a supplied Hello World program and inspecting exit status). This lesson connects the editor, workspace, interpreter, environment, dependency and local Git knowledge already introduced. It does not require you to write an independent program, install a new package, contact a remote repository or purchase a tool.

### 1.1 The engineering problem

Imagine that a colleague gives you a folder containing a small Python program. The colleague says, “It works on my computer. Just run it.” You have a different shell, perhaps more than one Python interpreter, and no explanation of the expected result. The program might work, but you cannot yet distinguish a correctly reconstructed environment from an accidental success caused by software already present on your computer.

A development workspace is useful when its important assumptions can be communicated, its setup can be repeated safely, and its behavior can be checked. Documentation is therefore part of engineering work, not decoration added after the code is finished.

This lesson teaches how to transform an undocumented setup into a small, explicit learning contract. Your goal is to enable another authorized learner, or yourself in a fresh directory, to reproduce the intended behavior without depending on undocumented machine state.

### 1.2 Learning objectives

By the end of this lesson you should be able to:

- Explain the purpose and audience of a project README, and distinguish it from lesson notes, configuration files and practical evidence.
- Read and write the basic Markdown constructs necessary for a technical document, including headings, paragraphs, lists, inline code, fenced blocks, tables and relative links.
- Explain the relationship between project files, README instructions, Git revisions, runtime identity and reproducibility evidence.
- Specify prerequisites, supported or intended platforms, interpreter identity, setup commands, run instructions, expected output, verification, troubleshooting and known limitations.
- Distinguish an instruction, an assumption, a decision, an expected result, an observed result and an unresolved issue.
- Produce dated learning notes that record predictions, observations, reasoning, corrected mental models and next actions.
- Inspect changes to a tracked README using `git diff -- README.md`, and inspect repository state using `git status --short`.
- Protect real credentials, personal paths, private configuration and raw diagnostic evidence while preparing a useful shareable document.
- Reconstruct a dependency-free supplied project in a fresh directory by following only its README and the stated prerequisites.
- Explain what a successful reconstruction proves, what it does not prove and which additional checks remain pending.

### 1.3 Prerequisite diagnostic

| Prior knowledge | Recall or explain before proceeding | Revisit if needed |
|---|---|---|
| Digital literacy and evidence | Distinguish a file's actual contents from a displayed representation | Module 01 |
| Files and paths | Explain a project root, relative path and shell current directory | Module 10 and Lesson 02 |
| Shell and runtime | Explain command execution and the difference between output and status | Modules 11–12; Lesson 01 |
| Security and privacy | Explain why an API key or personal path should not enter a shared document | Module 14 and Lesson 12 |
| Troubleshooting | Distinguish a prediction, a measurement and a causal explanation | Module 17 |
| Interpreter selection | Identify actual Python executable and version; explain why version alone is insufficient | Lessons 04–05 |
| Environment and packages | Explain `venv`, interpreter-bound pip, declarations, lockfiles and reconstruction | Lessons 06–08 |
| Quality tooling | Explain why a successful tool check cannot establish every aspect of correctness | Lesson 09 |
| Git and remotes | Distinguish working tree, index, commit and remote | Lessons 10–11 |

Do not begin by installing software. If an existing approved editor, Python installation or Git is missing, use the alternative learning track in §7.8 and record the missing capability. Revisit the appropriate prerequisite rather than concealing a gap.

### 1.4 Learning sequence and scope

Study the document types in §2, learn Markdown and rendering in §3, design a README in §4, and learn evidence and privacy practices in §5. Then inspect the command reference, perform the guided activity, complete an independent documentation task, and check mastery.

This is an introductory developer documentation lesson. API documentation generation, documentation websites, formal architecture decision records, documentation automation, CI/CD, advanced release engineering, independent Python programming and enterprise data-retention policy implementation belong to later curriculum components. A short decision entry in a learning note is not a formal architecture decision record.

## 2. Fundamental concepts — technical documentation and its responsibilities

### 2.1 What is technical documentation?

Technical documentation is information that helps an intended reader understand, use, operate, investigate or maintain a technical artifact. The artifact might be a script, a data pipeline, an API, a development environment or a model-serving system.

A computer executes a program according to the runtime's rules. A human uses documentation to understand what to execute, why, under which conditions, and how to judge the result. Documentation is not automatically enforced by the runtime. A written requirement such as “use Python 3.13” does not select that interpreter. A command in a Markdown code block is not executed merely because the document is rendered.

A useful document answers questions that the code alone cannot reliably answer: what problem is being solved, which inputs are required, which tools are trusted, what behavior counts as success, and what remains outside the scope of verification.

### 2.2 What is a README?

A README is an entry-point document that explains the project to its intended reader. A conventional filename is `README.md`, where `.md` indicates Markdown. A repository may contain several README files at different levels, each serving its local purpose. This module's root README describes the module; its Labs and Projects README files describe different practical phases. The practice project's README describes the supplied program and how to run it. They are not interchangeable.

Many repository viewers, including GitHub, can automatically display a README in recognized locations. That is viewer-specific behavior, not a filesystem property. A local directory can contain a README without any Git repository or online hosting service. A plain-text editor can read the same file even if Markdown rendering is unavailable.

A README is not the program itself, an installer, a dependency resolver or a backup. It describes the intended usage of the artifacts and the conditions needed to reproduce that usage.

### 2.3 Distinguish the artifacts

| Artifact | Main audience and purpose | Example | Important limitation |
|---|---|---|---|
| Project README | A learner or collaborator getting started | `README.md` | Instructions may be stale; must be verified |
| Source code | Interpreter and engineers | `hello.py` | Code alone may not reveal prerequisites or intended usage |
| Dependency declaration | Package tools and engineers | `pyproject.toml` | Describes requirements; not necessarily exact resolved state |
| Lockfile | Compatible package tool and engineers | `uv.lock` | Does not guarantee all platform or runtime behavior |
| Ignore policy | Git and engineers | `.gitignore` | Not access control or historical erasure |
| Learning notes | Learner and authorized mentor | `learning-notes.md` | Personal observations may require private storage |
| Evidence record | Reviewer verifying a specific claim | Sanitized test result table | Must distinguish real observations from predictions |
| Raw diagnostic artifact | Authorized investigator | Private terminal transcript | May expose identifiers, paths or secrets; do not share by default |

Avoid recording a dependency version in multiple documents if a tool-managed declaration already expresses it. The README can explain which file is authoritative for dependency requirements and how to apply it. Duplicate manual lists can drift. For the dependency-free fixture in this lesson, no package declaration or lockfile is necessary to demonstrate the basic workflow; this does not make lockfiles unnecessary for projects that actually have dependencies.

### 2.4 Audience and the minimum useful document

The intended reader is an authorized learner with the curriculum prerequisites. They know how to save a file and inspect a shell, but should not have to guess which directory to open, which Python to use, or what success looks like. The writer's knowledge of their own workstation is not a substitute for explicit instructions.

A short README can be more useful than a long one when the project is small. Explain what the reader must know to complete the intended task; separate optional details and avoid reproducing entire manuals. A missing critical prerequisite is more damaging than an absent optional background paragraph.

### 2.5 A worked example — weak versus actionable documentation

**ILLUSTRATIVE weak instruction:** “Install Python, run hello, check it works.”

This fails to specify:

- The authorized environment and compatible runtime.
- The expected filename and current working directory.
- Whether a new installation is required at all.
- Whether a virtual environment is needed.
- The exact command for the active shell.
- The intended output and verification method.

**ILLUSTRATIVE actionable instruction:** “In a new private project directory containing the supplied `hello.py`, use an already verified compatible base Python to create `.venv`. Invoke the environment's interpreter directly using the command for your shell. Expect the single output line `Hello, Module 18!` and a process exit status of 0. Record actual output and status separately; report a mismatch instead of marking the procedure complete.”

This second description still needs concrete command blocks and prerequisites to be a complete README, but it identifies the necessary execution contract.

## 3. Markdown and the internal document workflow

### 3.1 Plain text versus rendered presentation

Markdown uses plain-text characters to describe document structure and formatting. The Markdown source remains a text file. A compatible renderer interprets that source and displays a formatted view, often as HTML or an application-specific representation. A syntax-highlighted code block, for example, remains text; syntax highlighting does not prove that its content is correct.

```text
Author types text in editor
          |
          v
Saved README.md (bytes on disk)
          |                         |
          v                         v
Markdown parser/renderer       Git reads saved file
          |                         |
          v                         v
Formatted document             Index / commit snapshot
          |
          v
Human reads instructions and chooses an action
          |
          v
Shell launches verified tool -> actual result -> evidence
```

These are separate mechanisms. Git stores content, not the rendered screenshot of a README. The shell does not parse the whole README as a script. The human chooses the correct command block after checking its scope. The runtime has no automatic guarantee that a document accurately describes it.

### 3.2 Markdown building blocks

The following examples are Markdown source, not terminal commands. Type them in a disposable `.md` file if practising.

| Construct | Markdown source | Purpose |
|---|---|---|
| Title | `# Project title` | Main document topic |
| Section | `## Setup` | Logical second-level section |
| Subsection | `### Windows` | Subdivision of a section |
| Paragraph | Ordinary text separated by blank lines | Explanation |
| Emphasis | `**Important**` | Highlight critical terms sparingly |
| Inline code | `` `hello.py` `` | Literal filenames and short commands |
| Unordered list | `- Verify the interpreter` | Unordered items |
| Ordered list | `1. Open the root` | Procedure sequence |
| Relative link | `[Program](hello.py)` | Navigate to an artifact within the project |
| Table | Header row, separator row and body rows using pipes | Compact comparison |
| Fenced block | Triple backticks, optionally a language name | Preserve code or command text |

A title hierarchy communicates structure, not merely font size. Use one main title for this small document and choose nested levels logically. Do not use headings just to make a word large. Separate paragraphs with blank lines and leave blank lines around fenced blocks for readability.

### 3.3 Fenced commands and expected outputs

The example below shows a Markdown source fragment containing two different fenced blocks. The outer fence is longer so that its inner triple-backtick fences are displayed literally.

````markdown
## Run on Linux with Bash

From the project root, use the verified local environment:

```bash
./.venv/bin/python hello.py
```

Expected stdout:

```text
Hello, Module 18!
```
````

The first inner block contains a command for an applicable shell. The second contains expected output; it must not be pasted into a terminal. Language names such as `bash`, `powershell`, `python` and `text` help readers and compatible renderers distinguish the content. They do not determine which shell runs a command or guarantee that it is safe.

When documenting an interactive sequence, omit prompt prefixes such as `$` or `PS>` from copyable commands. Do not mix shell prompts, command lines and resulting output inside a block intended to be executed. Use a separately labeled illustrative transcript if you need to show the prompts.

### 3.4 Tables, task lists and renderer differences

Example source:

```markdown
| Check | Expected |
|---|---|
| Interpreter | Project-local Python |
| Program output | Hello, Module 18! |

- [ ] Verify the root
- [ ] Record the actual result
```

Tables and task-list markers are supported by many Markdown viewers, including GitHub's Markdown implementation, but not necessarily by every parser. A checked Markdown box is only recorded text or viewer state; it does not prove that the underlying task was performed. A plain text version should remain understandable even if a table or task marker does not render as expected.

Avoid unnecessary HTML, remote images and custom viewer extensions. External content can introduce privacy and availability problems. The exercises need no image download or network access.

### 3.5 Relative links and project portability

If a root README and `hello.py` are in the same directory, `[Program](hello.py)` expresses a relative link to the supplied source file. A README in a `docs/` subdirectory would typically need `../hello.py` to reach that file. Check the actual directory layout and the viewer's relative link behavior. Do not embed a link to a personal absolute path such as your home directory, a machine-specific drive letter or a private network share.

Relative documentation links are not the same as shell-relative command arguments. A Markdown viewer normally interprets a relative file link using the document's location or repository context; a shell command normally interprets `hello.py` using its process's current working directory. A correct Markdown link does not establish that the terminal is at the correct root.

Example tree:

```text
sample-project/
├── README.md            [Program](hello.py)
├── hello.py
└── docs/
    └── usage.md         [Program](../hello.py)
```

### 3.6 Preview and verification

If VS Code is already approved and available, open the saved Markdown file and use the command palette to select **Markdown: Open Preview** or **Markdown: Open Preview to the Side**. Exact interface placement may vary by version. Review the source and preview together. Confirm that headings are nested logically, blocks have matching fences, command languages are labeled and links target intended local files. No additional Markdown extension is necessary for ordinary built-in preview functionality.

If VS Code is unavailable, inspect the document in an approved plain-text editor. Read every command and verify fence balance manually. Mark graphical preview pending rather than claiming it was tested. Do not enable unsafe preview settings, execute active content or follow unknown links to resolve a display issue.

## 4. Designing a reproducible README

### 4.1 A documentation contract

A README for a small development project should answer a sequence of engineering questions. Treat it as a human-readable contract connecting an intended setup to an observable result.

| Section | Question it answers | Typical information |
|---|---|---|
| Purpose | What is this project and why should I use it? | One-sentence objective, supplied behavior, scope |
| Supported or intended environment | Where is it expected to work? | OS, shell, Python implementation/version constraint; tested combinations distinguished |
| Prerequisites | What must already exist? | Approved editor, compatible base Python, `venv`, pip if used, permissions |
| Project structure | Which files and directories matter? | Root, source, documentation, generated state |
| Setup | How is the environment constructed? | New directory, verified interpreter, isolated environment, dependency workflow |
| Run | How do I execute the intended program? | Correct working directory, exact shell-specific invocation |
| Expected behavior | What does success look like? | stdout, stderr and exit status or another measurable contract |
| Verify | How do I establish that it worked? | Interpreter identity, dependency check, actual result comparison |
| Troubleshooting | What should I inspect if it fails? | Common symptoms, safe diagnostics, stop conditions |
| Known limitations | What is not established? | Untested platforms, optional features, incomplete verification |

Use a project-specific structure instead of copying an oversized template. For a future service, additional sections may be appropriate, but the supplied one-line program does not need a deployment architecture or an API reference.

### 4.2 Prerequisites versus setup versus verification

A prerequisite is a condition that must already be satisfied before a procedure can be followed safely. A setup step creates or configures state. Verification checks whether the resulting state matches the requirement. These are not interchangeable.

For this project:

- Prerequisite: an authorized and previously verified compatible base Python with `venv` and available pip bootstrapping support.
- Setup: create a new `.venv` using that Python in the intended project root.
- Verification: check actual runtime version, prefix identity and pip association; execute the supplied script and compare its behavior with the expected contract.

Do not write “install succeeded, therefore environment verified.” A successful environment creation command could still be followed by invoking the wrong interpreter. A README should show how to identify the environment actually used.

### 4.3 Version, platform and provenance

A version requirement describes allowed input; a tested environment record describes a specific observation. These should be recorded separately. Do not claim to have verified Windows, Linux and macOS merely because commands are documented for them.

A minimal reproducibility record includes:

| Item | Useful detail | Do not include in a shareable record |
|---|---|---|
| Platform | OS family, relevant version, architecture | Hostname, machine serial number, exact user location |
| Shell | Bash, PowerShell, or other chosen shell and relevant version | Full shell configuration or history |
| Runtime | Python implementation, exact version, environment-local path classification | Personal absolute executable path if it identifies a user |
| Environment | `venv` creation method, prefix distinction, package workflow | Copies of `.venv`, raw environment-variable dump |
| Dependencies | Declared requirements/lock identity where applicable; actual package check | Credential-bearing index URLs or private package identifiers unnecessarily |
| Source state | Reviewed commit ID in an authorized repository, or documented fixture revision | Private remote URL or inaccessible repository details |
| Test scope | Command, expected/observed result, date, status, exclusions | Raw screenshots containing unrelated personal information |

For a future project using uv, the README would name the applicable project declaration, lockfile and supported locked synchronization procedure; for a pip-based project it would describe the intended requirements or installation workflow. Do not mix tool-managed synchronization and ad hoc package installation without understanding the resulting state. In this exercise, the supplied program imports no third-party package, so the README explicitly says no dependency installation is needed.

### 4.4 Why the fresh directory matters

A repeat on the same directory can accidentally rely on existing files, a cached environment or undocumented changes. A fresh directory reduces that risk by forcing the instructions to construct the necessary state again. It is not a perfect clean room: the same operating system, base interpreter, global configuration and user permissions may still influence the result.

```text
Original workspace A                   Fresh workspace B
+-------------------------+            +-------------------------+
| README + supplied source| -- copy -->| README only             |
| .venv A (generated)     |    README  | create supplied source  |
| local Git metadata      |   not venv | create new .venv B      |
| private evidence        |   not Git  | verify independently    |
+-------------------------+            +-------------------------+
       |                                           |
       v                                           v
  observed result A                         observed result B
       +---------------- compare -----------------+
```

In the exercise, the README includes the exact supplied fixture text so that a learner can create the source in B without hidden instructions. In a normal repository, cloning or receiving the approved source revision may supply the files directly. The documentation must explain which model is being used. Do not ask a reader to guess where a required file comes from.

A successful replay supports the specific documented behavior in the tested environment; it does not establish universal portability, security or full functional correctness. A difference in machine-specific paths or pip versions may be legitimate; the required checks must define which values need to match and why.

### 4.5 Command blocks as small procedures

For each procedure, name the platform and shell, state the current directory and prerequisite executable, explain the effect of any state-changing command, and define the stop condition. Distinguish commands to inspect state from commands to change it. Avoid a long chain of commands that continues after a failed prerequisite. In this lesson, run one line at a time and inspect the result before moving on.

Use direct invocation of the virtual environment's interpreter. This avoids relying on activation, permanent PATH changes or changes to PowerShell execution policy. The documented base interpreter command must have been verified in Lessons 04–05; do not assume that a Windows alias or install manager will always launch an already installed runtime.

### 4.6 Documentation maintenance and Git

Documentation can be versioned alongside the program. When behavior, setup or requirements change, update the corresponding instructions in the same reviewed change where practical. A documentation-only commit is reasonable when correcting wording without changing behavior. A Git commit provides a useful association with content and history, not proof that the instructions were executed.

```text
Change in program or environment requirement
                   |
                   v
    Review corresponding README sections
                   |
                   v
       Update expected contract if justified
                   |
                   v
     Re-run relevant safe verification steps
                   |
                   v
       Inspect README diff and stage paths
                   |
                   v
    Commit code + documentation as appropriate
```

Do not silently change the expected result after a failed execution just to make a check pass. First identify whether the program, environment, procedure or stated requirement is incorrect. Correct the right artifact, preserve the earlier observation, and record the rationale for any revised contract.

## 5. Structured learning notes, evidence integrity and privacy

### 5.1 The purpose of learning notes

A README tells a reader how to use a project; learning notes record how a learner understands and verifies it. Good notes make reasoning inspectable. They do not need to repeat the entire lesson. Capture the prediction you made, the observation, the interpretation, a corrected mental model and a concrete next step.

For example, “I used Python” is too broad to diagnose a problem later. “I predicted the editor and shell selected the same runtime; the shell's observed executable was outside the intended venv; I invoked the verified venv executable directly; the prefix check then returned True” is more useful, provided the observation actually occurred. It connects a claim to evidence and a corrective action.

The module's separate `learning-notes.md` supporting file will organize notes across lessons. In this lesson, practise with an entry in your private learning record; do not overwrite the module-wide file or create an additional mandatory curriculum file.

### 5.2 Distinguish types of information

| Information type | Meaning | ILLUSTRATIVE example |
|---|---|---|
| Instruction | Action a reader should perform | Open the project root |
| Assumption | Condition relied upon but not established by this statement | A compatible base Python is already approved and available |
| Decision | Selected approach and reason | Use direct venv invocation to avoid shell-policy changes |
| Expected result | Prediction from the intended contract | `Hello, Module 18!`, status 0 |
| Observation | An actual scoped measurement or inspection | After a real run, record output, status and environment |
| Interpretation | Explanation supported by observations | The tested executable used a distinct environment prefix |
| Open issue | Unresolved question or blocker | PowerShell procedure not yet executed |
| Next action | Smallest justified step to close a gap | Verify on an approved PowerShell system when available |

These are roles within a document. Evidence labels describe how the underlying content was obtained. Do not treat a decision as a measurement or an interpretation as an independently verified cause.

### 5.3 Evidence classification

| Label | Use |
|---|---|
| SUPPLIED | Program text, fixture, or scenario provided by the lesson |
| EXPECTED | Predicted behavior or acceptance contract |
| ILLUSTRATIVE | Constructed example, not claimed as actual execution |
| OBSERVED | Personally executed or inspected result, with relevant scope and date |
| PENDING | Required observation not available because of access, tool, permission or another blocker |

A statement can be true in general and still be unverified for your particular workstation. A documented expected result is not an observed result. A successful Linux execution does not imply a successful Windows execution. If you studied a simulated output, classify it as SUPPLIED or ILLUSTRATIVE and leave the actual execution gate PENDING.

### 5.4 An evidence record is a claim with boundaries

Record a meaningful identifier for the check, the context, the procedure, the expected result, the actual result, the interpretation and the next action. Record a timestamp or date and relevant tool versions so that another learner can understand which state was measured. A screenshot or hash can support a specific claim, but neither is automatically necessary. A screenshot showing a terminal output cannot establish which commands were run earlier or whether hidden prerequisites were satisfied.

| Field | Template |
|---|---|
| Check ID | L13-A-RUN |
| Date and local time/offset | Fill after actual run |
| Context | Workspace A, approved shell and Python version |
| Operation | Exact invocation, using a safe relative path |
| EXPECTED | One stdout line, no stderr, status 0 |
| OBSERVED | PENDING until performed; record actual values |
| Interpretation | Does evidence match the contract? What remains untested? |
| Result | PASS / REMEDIATE / PENDING / STOP |
| Next action | Appropriate verification or correction |

If stdout and stderr are visually combined by the terminal, do not claim you separately captured both merely because you saw one line. Record what was visible and how the stream identity was established, if at all. A separate stream-capture method is introduced in more detail in Lesson 14. No fabricated output is acceptable.

### 5.5 Corrected mental models and troubleshooting records

Use a chronological sequence. Do not overwrite an original prediction with the correct answer after testing. A mistake, honestly recorded and corrected, is valuable evidence of learning.

**ILLUSTRATIVE note (no actual run claimed):**

| Field | Example |
|---|---|
| Concept | Current directory versus interpreter identity |
| Prediction | Selecting the venv in the editor automatically changes every existing shell |
| Evidence | PENDING — hypothetical scenario only |
| Proposed diagnostic | Check the current shell's executable and prefix, then the editor selection |
| Corrected model | Editor selection and shell environment may differ; explicit invocation is independent of activation |
| Decision | Document the direct local interpreter command for the active shell |
| Next question | How do the actual values compare in a fresh workspace? |

When a real observation contradicts your expectation, record the mismatch first. List plausible causes, then choose the smallest safe diagnostic. Do not assert a cause merely because a change made the symptom disappear. If more than one variable changed at once, acknowledge that the explanation is uncertain.

### 5.6 Separate private raw evidence from shareable content

Keep private evidence in an authorized location outside the practice repository. Share only the minimum sanitized information necessary to support the relevant claim. A private directory name is not a security boundary: actual access permissions, device policy, storage location and sharing settings still matter.

```text
Actual terminal / editor observation
                |
                v
  Private authorized evidence record
                |
                v
Select relevant result + redact identifying data
                |
                v
 Review sanitized text and destination permissions
                |
                v
 Shareable README or evidence summary (only if authorized)
```

Examples of material to omit include real tokens, passwords, private SSH keys, credential-bearing URLs, usernames, home-directory paths, customer identifiers, machine names, unrelated file listings and complete environment dumps. Do not copy real secret values even into private learning notes. A secret's presence can be documented without reproducing the value.

Use stable neutral aliases such as `WORKSPACE_A`, `<redacted-user>` and `project/.venv/bin/python` in sanitized records. Preserve the technical distinction being demonstrated: replacing two different paths with the same alias would conceal a runtime mismatch. Mark redaction explicitly; do not modify a result's meaning to make it agree with an expected value.

Before sharing or staging a document, read the actual saved content, not just the rendered preview. Review the staged diff if it is tracked by Git. A `.gitignore` pattern is not a substitute for content review, and an ignored directory does not protect already tracked or copied information.

If a genuine credential is exposed, stop the sharing operation, notify the responsible owner, and arrange prompt authorized revocation or rotation before coordinated remediation. Do not paste the credential into chat, notes or a diff report. Do not attempt destructive history rewriting as a beginner exercise.

### 5.7 A concise dated note template

The following is an empty template for your private record, not an example observation:

```markdown
## YYYY-MM-DD — Lesson 13 — Check ID

- Concept:
- Question or goal:
- Prediction (EXPECTED):
- Context: OS, shell, Python version, workspace alias
- Procedure:
- Actual result (OBSERVED or PENDING):
- Interpretation and uncertainty:
- Mistake or corrected mental model:
- Decision and reason:
- Next diagnostic or practice task:
- Status: PASS / REMEDIATE / PENDING / STOP
```

If your study process records the origin and version of technical information, maintain that provenance in your authorized private study record. This lesson is not asking you to put research references into the practice README. A technical provenance record for software (which approved executable, version and environment was used) is different from a research bibliography.

## 6. Tools, command reference and compatibility

### 6.1 Tool inventory and authorization

Use a private, authorized learning workspace. You need a plain-text editor (approved VS Code is optional), a compatible existing Python with `venv` and pip bootstrapping support, and Git for the local documentation-history activity. A graphical Markdown preview is optional. No third-party Python package, uv installation, cloud account, GPU, network access, administrator access or remote repository is required. Check available disk space before creating two environments; the exact space required depends on the base interpreter and platform. Reuse approved tools when available.

Do not conduct this exercise in a production project, a shared folder, your home directory itself or an existing repository. Create named fresh subdirectories under the private learning location established in Module 00. If a school or employer manages the device, follow its policy and stop when an operation is not authorized. Do not install a new tool merely to satisfy a conceptual demonstration. Missing practical evidence remains pending.

### 6.2 Inspect the working context before writing anything

Choose **one** shell track. Run these commands individually from the proposed practice directory. The working-directory and listing commands inspect files; they do not select an interpreter or prove authorization. Redact any personal paths before sharing.

PowerShell (Windows):

```powershell
Get-Location
Get-ChildItem -Force
Get-Command python -All
```

Bash or zsh (Linux/macOS):

```bash
pwd
ls -a
command -v python3
```

| Command or option | What it does | Result and limitation |
|---|---|---|
| `Get-Location` / `pwd` | Reports current location / working directory | Compare with the intended filesystem root; PowerShell also has non-filesystem providers, so use a filesystem location here |
| `Get-ChildItem -Force` / `ls -a` | Lists children, including normally hidden entries | `-Force` does not grant access; `-a` includes dot entries on Unix-like systems |
| `Get-Command python -All` | Shows matching PowerShell commands | Includes functions, aliases and applications; not proof that a discovered alias points to a usable runtime |
| `command -v python3` | Reports the shell's command resolution | Does not necessarily name a final executable if a shell wrapper is involved |

If `python` is unavailable or resolves to an unexpected alias/launcher, stop and use the previously approved executable or the applicable verification procedure from Lessons 04–05. On Windows, distinguish an installed runtime from a manager that can provision one automatically. Do not invoke an unknown Windows alias just to test whether it will download Python. The example below uses `python` only when it already resolves to the intended approved runtime. If you use a verified installed-runtime launcher instead, document the actual command and its selection behavior, then retest. Do not change machine-wide PATH.

Inspect the chosen base runtime before environment creation. Windows PowerShell, if the command is already verified:

```powershell
python --version
python -c "import sys; print(sys.executable)"
```

Linux/macOS Bash or zsh, if the command is already verified:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

`--version` displays the interpreter's version. `-c` executes the supplied Python statement and exits. The standard-library `sys` module exposes runtime attributes, including `sys.executable`; the supplied expression prints it. No source editing or third-party package is involved. `sys.executable` is normally a path for the interpreter, but some unusual environments can report an empty value; if identity cannot be established, do not proceed on the basis of version alone. Ensure the base interpreter is not another project's active environment. Use the exact approved base executable if command resolution is ambiguous.

### 6.3 Documented creation and verification commands

The following examples are applicable only inside a fresh authorized project root where `.venv` does not exist. They will create that directory. Do not reuse or clear a pre-existing environment. The base Python must have been verified above. On a restricted device, do not attempt to fix missing `venv` or pip using elevated privileges or downloaded scripts.

PowerShell:

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip check
```

Bash/zsh:

```bash
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip check
```

| Syntax | Meaning and affected state | Expected verification / failure handling |
|---|---|---|
| `-m venv .venv` | Run the built-in `venv` module to create the named project environment; normally bootstraps pip from bundled resources | Command succeeds; local interpreter exists; if unavailable, stop and record the prerequisite gap |
| `& .\.venv\Scripts\python.exe` | PowerShell call operator invokes the explicit Windows environment executable | No activation required; verify the file exists before invoking it |
| `./.venv/bin/python` | Unix-like relative executable path; `./` refers to the current directory | No activation required; run from the intended project root |
| `sys.prefix != sys.base_prefix` | Compare environment and base prefixes | `True` for the conventional venv created in this exercise; not proof of security isolation |
| `-m pip --version` | Invoke pip through the explicitly selected interpreter and report version/location | pip path should be associated with the environment; a missing pip is a blocker for this track |
| `-m pip check` | Inspect installed distribution requirements | Expect no broken declared requirements; nonzero status or conflicting metadata requires investigation |

These inspection commands execute approved tools and do not install project packages. They may read configuration and installed metadata. Do not collect a complete configuration dump. A package check does not scan source code, authenticate every artifact or prove a program's expected behavior.

### 6.4 Document the supplied program invocation

After creating the supplied `hello.py` from §7, run it through the local environment. In an interactive shell, display the native process status immediately after the invocation, before other commands. Make sure the executable actually started; a shell launch failure is not an observed Python program result.

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

Bash/zsh:

```bash
./.venv/bin/python hello.py
echo $?
```

`hello.py` is a relative script path. Python executes the saved file. `$LASTEXITCODE` reports the exit code of the last relevant native executable in PowerShell; `echo $?` expands the shell's status for the preceding command in Bash/zsh. Do not confuse PowerShell's Boolean `$?` with Bash's numeric `$?`. Do not run these sequences through an unknown shell wrapper or paste PowerShell syntax into Bash. In an interactive Command Prompt, a corresponding direct invocation is `.venv\Scripts\python.exe hello.py`, followed on its own line by `echo %ERRORLEVEL%`. Command Prompt is awareness only here; the guided README uses PowerShell and Bash/zsh tracks to avoid mixing syntaxes. Lesson 14 expands on stream and status verification.

### 6.5 Inspect and version documentation with Git

The Git commands below apply to an approved compatible Git installation in any of the stated shell tracks. They do not require a GitHub account or internet connection. Before initializing, inspect the directory with `git rev-parse --show-toplevel` and confirm it is not part of any existing repository. A normal not-a-repository error is expected when outside a repository. An unrelated error is not evidence that it is safe to initialize.

| Command | Purpose and state effect | Interpretation or safety consideration |
|---|---|---|
| `git --version` | Reports Git version | Does not establish repository identity |
| `git rev-parse --show-toplevel` | Reports the root of the working tree when applicable | Compare with the intended directory |
| `git status --short` | Inspects index and working-tree state | `??` indicates untracked; ` M` unstaged; `M ` staged; `MM` both in ordinary cases |
| `git diff -- README.md` | Shows unstaged tracked changes for the named path | Compares working tree to index; empty output is not proof that an untracked README is empty |
| `git diff --staged -- README.md` | Shows staged changes for the named path | Compares index to HEAD (or empty baseline before first commit) |
| `git diff --staged` | Reviews all staged changes | Check for unrelated files or sensitive text before committing |
| `git add -- README.md` | Stages saved content of the named file | Modifies the index, not the commit history; only after reviewing content |
| `git commit -m "Clarify README verification"` | Records staged snapshot with supplied message | Writes local history; does not upload; require reviewed staged content only |
| `git log -1 --oneline` | Displays latest commit summary | Useful revision reference; a commit ID is not proof of a successful run |
| `git ls-files` | Lists tracked index paths by default | Inspect names only; does not establish absence of secrets in contents or historical objects |

The `--` separator distinguishes options from path arguments. The `--staged` option selects the index-to-HEAD comparison. `--short` requests compact status. `-m` supplies a commit message and `-1` limits log output. Git diff output can expose sensitive text; inspect only your synthetic practice content and do not copy a real repository diff indiscriminately. Never stage private raw evidence or use broad staging commands for this lesson. If Git's configured hooks, signing or other policies prevent a commit, preserve the error privately and seek the authorized workflow instead of disabling the control.

## 7. Guided practical activity — write, verify and reconstruct a documented workspace

### 7.1 Objective and setup contract

Create a small reproducible project with a README, a supplied program, a minimal ignore policy and a private evidence record. Then recreate the project in another fresh directory using only the README. Finally, inspect and record a justified documentation change in a local Git repository.

Use the same approved tools throughout unless a deliberate, recorded compatibility experiment requires a change. No new packages or real secrets are needed. The `hello.py` fixture is provided; you do not need to design a program. Do not execute unknown scripts. The exact text must be inspected and saved before running it.

Use the file manager to create a fresh private parent named `module18-lesson13-practice`, with empty sibling directories `author-workspace`, `replay-workspace` and `evidence-private`. If any exists, choose a new uniquely named authorized parent. Do not overwrite, rename or remove existing folders. Confirm that the practice parent is not inside an existing repository or a shared/synced location that would violate policy. The private evidence directory is outside both project roots; verify actual permissions, not merely its name.

```text
module18-lesson13-practice/
├── author-workspace/
├── replay-workspace/
└── evidence-private/
```

After reconstruction each workspace will have the following intended shape (generated directories may have additional files):

```text
author-workspace/              replay-workspace/
├── README.md                  ├── README.md
├── hello.py                   ├── hello.py
├── .gitignore                 ├── .gitignore
├── .venv/   generated         └── .venv/   independently generated
└── .git/    later, optional for replay
```

The author repository will be initialized only after the first reconstruction. The replay workspace does not need Git metadata for program reconstruction. Nothing in this practice tree changes the curriculum's original module project tree.

### 7.2 Step 1 — draft the README before creating the source

Open `author-workspace` as a single folder in the approved editor. Confirm the current terminal location matches it. Write a README in your own words following the contract in §4; as a beginner, you may first use the complete model below and then adapt it to your verified environment. Do not add software installation instructions unless authorization and actual necessity have been established. The model deliberately labels untested environments as candidates, and leaves the actual tested record unfilled.

The four-backtick outer block below contains a complete sample README. Copy only the contents between the outer delimiters into `README.md` (not the outer fence). The inner fences are part of the document. Replace the tested-environment record only after recording actual evidence. Do not write an actual observation before running the procedure.

````markdown
# Module 18 — documented Hello World workspace

## Purpose

Reconstruct a dependency-free Python development workspace and verify the
supplied Hello World program. This is a local learning fixture, not a service.

## Prerequisites and intended environment

- An authorized, fresh private directory outside any existing Git repository.
- An approved text editor and filesystem shell.
- An already approved compatible CPython with working `venv` and pip bootstrapping.
- Sufficient disk space for a local environment.
- No third-party Python packages, remote access, GPU or paid service required.

Candidate procedures: Windows PowerShell and Linux/macOS Bash or zsh.
Use only the procedure matching your active shell and approved base runtime.
Do not launch an unverified Windows alias or installer, change PATH globally,
replace system Python, or change execution policy. If an approved runtime is
missing, stop and record the prerequisite gap.

Tested environment: PENDING until actual execution. Record OS, architecture,
shell, Python and pip versions, date and scope separately; do not imply that
all candidate procedures have been executed.

## Project files

Work from the directory containing this README. Create these two files in
that directory using the editor. Do not overwrite existing files. Show file
extensions and confirm that `hello.py` is not `hello.py.txt`.

[Program](hello.py) (create `hello.py` with this exact supplied text):

```python
print("Hello, Module 18!")
```

Create `.gitignore` with these lines:

```gitignore
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
```

The ignore rules are preventive; do not create or share actual credentials.
Keep private evidence outside the project. No `.env` is required.

## Setup and run — Windows PowerShell

Use a fresh PowerShell terminal in the directory containing this README.
Inspect the location and confirm the expected files. Ensure `.venv` is absent.
The example assumes `python` was already verified as the intended installed
base interpreter, not an alias that can provision a runtime. If that is not
true, stop; establish the approved executable using your prior tool inventory
and adapt and verify the procedure before using it.

```powershell
Get-Location
Get-ChildItem -Force
Get-Command python -All
python --version
python -c "import sys; print(sys.executable)"
```

After checking authorization, compatibility and identity, execute each line
individually. `-m venv` creates local generated files; subsequent commands
inspect that environment. Stop on failure instead of continuing blindly.

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip check
```

Run the supplied script. Confirm the interpreter launched, and display its
exit status immediately on the next line.

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

## Setup and run — Linux/macOS Bash or zsh

Use a fresh shell in the directory containing this README. Inspect the
location and confirm the expected files. Ensure `.venv` is absent. Use the
following commands only if `python3` resolves to the approved base Python.

```bash
pwd
ls -a
command -v python3
python3 --version
python3 -c "import sys; print(sys.executable)"
```

Verify authorization, compatibility and identity, then execute each line
individually. Stop if any prerequisite or command fails. The first command
creates local generated files; the remaining commands inspect them.

```bash
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip check
```

Run the supplied script. Confirm the interpreter launched, and display its
exit status immediately on the next line.

```bash
./.venv/bin/python hello.py
echo $?
```

## Expected result and verification

EXPECTED stdout (not an observed result):

```text
Hello, Module 18!
```

Expected stderr: empty. Expected process exit status: 0.

- Verify the environment version matches the selected base Python.
- Verify that its executable is associated with `.venv` and the prefix
  comparison prints `True`.
- Verify that pip is associated with the intended environment and reports
  no broken declared requirements.
- Compare the exact program output and immediate process status with the
  contract. Record only observations actually obtained. A terminal may
  display stdout and stderr together; do not claim separate capture without
  separate evidence.
- For a fresh replay, copy only this README to a new empty authorized
  directory, create the supplied files again, and repeat the matching track.
  Do not copy `.venv`, `.git`, raw evidence or machine-specific caches.

## Troubleshooting

- Missing script: verify current directory, saved filename and extension.
- Missing or wrong interpreter: verify the approved base executable and
  local environment path. Do not alter global PATH to resolve the problem.
- Missing `venv` or pip: stop and use the approved tool-support route;
  do not install random packages or bypass system protections.
- Unexpected output or nonzero status: preserve the actual observation,
  inspect saved fixture text and runtime identity, and diagnose safely.
- Unexpected security or permission prompt: stop and seek authorization.

## Known limitations

This exercise demonstrates reconstruction of a dependency-free supplied
program under the specific tested conditions. It does not guarantee
cross-platform portability, security isolation, third-party dependency
reproducibility or complete programming readiness. No activation is required.
````

### 7.3 Step 2 — inspect the document itself

Check the saved source, file extension and Markdown preview where available. Confirm there are no broken fences, wrong shell labels or output blocks that appear to be commands. The relative program link may be unresolved until `hello.py` is created; verify it after creating the supplied files. Check that prerequisites are explicit and that tested status remains PENDING until a real run. Ask yourself whether a reader could start with an empty directory containing only this README.

### 7.4 Step 3 — execute the author workspace contract

Follow your README from its beginning, creating the exact supplied `hello.py` and `.gitignore`. Use one platform track only. Do not paste the entire Markdown file into a terminal. Confirm the location, verify the approved interpreter, create `.venv`, inspect it, then execute the program and capture the status. Compare the observed line and status with the contract.

Record actual versions and a private sanitized evidence entry (workspace alias A, date, operation, predicted and observed result, interpretation, limitations). If a step fails, record the failure and correct the appropriate instruction or environment condition only after diagnosing it. If a compatible interpreter or pip is missing, keep the relevant check pending rather than substituting a predicted output.

Complete the tested-environment record in the README only for the actual combination you used. For example, record “Tested: Linux, Bash, CPython [actual version], pip [actual version], [date]; separate PowerShell execution not performed.” Replace the bracketed descriptive fields in prose with actual values. This is an illustrative format, not a claim about your machine. Do not include your username or full personal paths.

### 7.5 Step 4 — replay from only the README

Have an authorized reviewer, or yourself without relying on undocumented prior steps, read the README in a newly created `replay-workspace`.

1. Use the file manager to copy only the current reviewed `README.md` into the empty replay directory. Verify its contents are the intended version. Do not copy `.venv`, `.git`, source files, cache files or private evidence; this sample explicitly supplies source text in the README.
2. Open the replay folder, use a new shell, verify the root, then follow the README from the beginning. Record any question that the README cannot answer. Do not silently fix a missing prerequisite by borrowing files from the author workspace.
3. Verify the independently created `.venv`, source file, pip target/check, program output and immediate exit status. Record actual observations under workspace alias B.
4. Compare the two records. A and B should have distinct environment locations and use the intended compatible base interpreter. For the same base runtime and same supplied code, require the specified output contract to match. If tools differ, record their versions and explain what the comparison does and does not establish.
5. If a missing or ambiguous instruction is discovered, preserve the original report, correct the README and repeat the affected reconstruction in a new authorized empty directory. Do not overwrite previous evidence or delete a directory simply to hide a failed attempt.

| Comparison | EXPECTED | Actual A | Actual B |
|---|---|---|---|
| Project root | Two distinct authorized roots | | |
| Python version | Same intended base version for this exercise | | |
| Environment location | Two independently created `.venv` paths | | |
| Prefix comparison | True | | |
| pip target | Associated with each respective environment | | |
| Dependency check | No broken declared requirements | | |
| Program output | Hello, Module 18! | | |
| Native process status | 0 | | |
| Separate stdout/stderr evidence | Record method or limitation | | |
| Undocumented steps | None required; log any discovered | | |

A same-machine replay is evidence of repeatability under the recorded conditions. It is not independent verification across machines or operating systems. If the same learner authored and executed the instructions, record that limitation honestly.

### 7.6 Step 5 — version and inspect documentation changes

Return to `author-workspace` explicitly and verify the working directory. If Git is unavailable, practise the comparison using two saved text versions and mark Git execution pending. If available, confirm the directory is not already a repository or nested within one. Review saved `README.md`, `hello.py` and `.gitignore` for safety. Confirm that no actual secret exists in the practice project and that evidence remains outside it.

Run `git --version`, then `git rev-parse --show-toplevel`. Expect a not-a-repository error on a new non-repository directory. If the result instead identifies an existing repository, stop. If Git is compatible (2.28+ for the explicit initial branch option) and authorization is established, initialize only this practice root:

```bash
git init --initial-branch=main
git rev-parse --show-toplevel
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git status --ignored --short
```

The commands apply in both PowerShell and Bash/zsh; the fence label here is for readability. `git init` writes `.git` metadata. The two `git config --local` commands set synthetic identity in the disposable repository only, never globally. This identity is for practice, not publication or professional attribution. A recent Git that supports `--initial-branch` is assumed; if it does not, use the approved earlier-lesson procedure and record the actual branch or mark pending. Respect organizational hooks and signing policies. Inspect the reported root, confirm `.venv` is ignored, and review all proposed source files.

```bash
git add -- README.md hello.py .gitignore
git diff --staged
git status --short
```

Expected staged paths: precisely the three named files. Review their actual content and status before committing; stop if anything unexpected or sensitive appears. After review:

```bash
git commit -m "Add documented Hello World workspace"
git log -1 --oneline
git status --short
git ls-files
```

The commit is local; it performs no upload. The tracked paths should be the three expected files. The intended non-ignored working tree is clean after commit if no extra files were created. A clean short status alone does not prove that no ignored data exists.

### 7.7 Step 6 — make one documentation-only improvement and verify it

Inspect the replay observations and identify a real ambiguity or choose a clearly labeled editorial improvement. Do not invent a discovered failure. As a safe demonstration, add this sentence to the verification section of the author README, if the existing text does not already express it sufficiently: “Record the actual program output and process status for each workspace separately before comparing them.” This clarifies evidence collection without changing the program or acceptance contract.

Save the README and run:

```bash
git status --short
git diff -- README.md
```

The ordinary expected short status for this controlled edit is ` M README.md`. Inspect the added text, verify that no other tracked file was changed, and compare the updated instruction with the actual replay. If the edit changes the procedure rather than merely clarifying it, repeat the applicable execution steps from a new directory before approval. For this editorial example, confirm the existing observations satisfy the clarification or collect separate new observations if needed.

Then stage only the README:

```bash
git add -- README.md
git diff -- README.md
git diff --staged -- README.md
git status --short
```

Expected: the unstaged README diff is empty, staged diff contains the intended text and status is ordinarily `M  README.md`. Review all staged paths and content before recording the documentation-only commit:

```bash
git diff --staged
git commit -m "Clarify README verification"
git log -1 --oneline
git status --short
```

Keep the replayed README's version distinct from the revised version in your notes. Do not claim the final revision was independently replayed unless it actually was. The documented clarification changes evidence instructions rather than program behavior; a reviewer can still request a final-revision replay. Do not rewrite history or perform restore commands in this lesson.

### 7.8 Alternative learning track and cleanup

If only a text editor is available, write the README and private notes, manually inspect command blocks, and ask an authorized reviewer to identify missing prerequisites. Use the EXPECTED contract without treating it as actual execution. If Python is available but Git is not, complete reconstruction, record real execution evidence and use two ordinary text copies for the documentation comparison; Git verification remains pending. If PowerShell or a different OS is unavailable, label that platform's execution pending rather than switching or purchasing equipment.

Do not alter security policies, install dependencies or access a remote service to remove an exercise blocker. Stop on unexpected prompts, permission errors, low disk space or incorrect target paths. Close unused terminals when finished. Preserve private evidence for review. If generated environments are no longer needed, cleanup is optional and must be restricted to the verified disposable directories after confirming there is no unique work, with permission and appropriate backup; use the file manager rather than broad deletion commands. Keeping a practice directory temporarily is acceptable. Do not remove the base Python installation or any existing repository.

## 8. Engineering applications, best practices and technical trade-offs

### 8.1 How documentation scales to professional engineering

| Discipline | Practical use of the same principle | Example of a bounded verification claim |
|---|---|---|
| Software engineering | Onboard a developer to a local service | Supplied example started on the recorded runtime and produced expected output |
| Data engineering | Document pipeline inputs, schema assumptions and local execution | Synthetic dataset produces expected record count under specified version |
| DevOps/SRE | Make an operational procedure understandable and reproducible | Authorized sandbox check matched a defined readiness criterion |
| Backend engineering | Specify service configuration, dependencies and execution prerequisites | Local request/response example passed under recorded conditions |
| Machine learning | Record code, environment and data-version assumptions | A specific experiment replay used the documented inputs; metric variation remains possible |
| MLOps and AI engineering | Connect model/SDK/runtime requirements to a measurable validation contract | A specified model test used a documented runtime and input; no universal quality claim |

These examples describe later applications, not additional tasks for this lesson. A future ML experiment may also need dataset version, model revision, random seed, hardware, numerical library versions and other inputs; a README alone will not guarantee identical model results. Here, focus on the dependency-free project and honest evidence boundaries.

### 8.2 Trade-offs

| Decision | Benefit | Cost / limitation | Appropriate choice for this exercise |
|---|---|---|---|
| Concise README versus exhaustive manual | Easier navigation and maintenance versus complete background | Missing prerequisites can make concise text unusable; excessive detail can obscure the run path | Short self-contained contract with focused troubleshooting |
| Relative paths versus absolute paths | Relocatable instructions versus explicit machine identity | Relative commands require correct cwd; absolute paths can expose personal data and break portability | Relative project commands, private runtime identity verification |
| Activation versus explicit interpreter | Convenient short commands versus more explicit targeting | Activation can be shell-specific and stateful | Direct project executable |
| Broad platform claims versus tested matrix | Attractive simplicity versus accurate support boundaries | Cross-platform verification requires actual environments | Separate candidate tracks from observed combinations |
| Copy an environment versus recreate it | Apparent speed versus reproducibility | Copied venv may contain machine-specific references | Fresh creation from documented base |
| Full transcript versus sanitized summary | More context versus privacy risk and clutter | Redaction can remove useful distinctions; raw logs may disclose credentials | Private minimal raw evidence where allowed; reviewed summary |
| Documentation in history versus private notes | Shared version traceability versus unintended persistent disclosure | Committed private information may survive later deletion | Version safe README; keep raw personal evidence separate |
| One successful test versus repeated verification | Lower immediate effort versus stronger reproducibility evidence | Repeat tests consume time/storage but still do not prove universality | Two fresh environments for this small fixture |

### 8.3 Practical maintenance rules

- Document the minimum approved inputs and exact tested context; do not assume every reader has your machine's state.
- Label command blocks by shell, output blocks as output, and examples as supplied or illustrative.
- Keep expected behavior stable unless an intentional, justified contract change is made.
- Record observed failures before remediation, and retain a dated correction record.
- Check source and preview, then verify actual execution independently of rendering.
- Make small, reviewed documentation changes that align with the associated code revision.
- Avoid sharing raw configuration and private evidence; never include real credentials.
- Do not overstate the scope of testing, and avoid unnecessary tools, purchases and installations.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic sequence

First identify the failure: unreadable documentation, missing prerequisite, command-resolution problem, environment mismatch, incorrect program behavior or incomplete evidence. Then identify the current root, file, shell, selected runtime and document revision. Compare expected and observed behavior. Select one small, safe diagnostic and record it. If you change the README, verify the corrected instructions from a fresh location where applicable. Escalate unsafe or unauthorized conditions rather than improvising.

### 9.2 Worked troubleshooting cases

| Symptom | Plausible cause / first observation | Safe response | Do not conclude |
|---|---|---|---|
| Markdown preview shows a whole section as code | Unclosed or mismatched fence | Inspect saved source and fence delimiters; re-preview | The shell executed code |
| README link fails | Wrong relative target, source not yet created, viewer-specific path resolution | Check actual target and location of README | The entire project is broken |
| `hello.py` is not found | Wrong cwd, unsaved file, hidden extension | Inspect root and exact filename | Python installation is necessarily faulty |
| `python` launches unexpected software | Alias/manager or PATH mismatch | Stop; use previously verified base executable | Installing more software will fix it |
| Environment creation fails | Missing `venv` support, disk or permission issue | Inspect exact error and approved requirements; record blocker | Administrative privileges are automatically needed |
| Version matches but prefix/paths differ | Two separate runtime contexts | Verify executable and prefix; use direct venv command | Same version means same environment |
| pip check fails | Broken declared dependency, inherited configuration or wrong interpreter | Verify target, inspect relevant metadata safely; do not install blindly | Program necessarily has no usable behavior |
| Program status is 0 but text differs | Wrong fixture or semantic mismatch | Compare exact expected/observed output and saved file | Status 0 proves correctness |
| Author works but replay fails | Hidden prerequisite, prior environment state, incomplete README | Record where instructions stop; revise and retest in a new location | Reader is necessarily at fault |
| `git diff -- README.md` is empty | Untracked file, staged change, saved content unchanged or wrong root | Inspect short status, index diff and actual saved file | No documentation changes exist |
| README shows sensitive path or token | Raw diagnostic evidence copied into shareable file | Stop sharing/staging; remove identifying details from shareable copy; handle actual credential exposure through owner | Deleting one line repairs every historical copy |
| Review claims all OS tracks passed | Observations do not support generalization | Restrict the claim to actual environment; mark others pending | Candidate commands are proof of execution |

### 9.3 Worked reasoning example

**ILLUSTRATIVE scenario:** The author uses `python hello.py` after activating a venv. The replay reader starts a fresh terminal without activation. Both report the same Python version, but their executable paths differ. The reader's program prints the required line because the fixture has no dependencies.

The output matches, yet the environment requirement may not. Diagnose by comparing the runtime's executable and prefix values. Do not declare reproduction simply because the program prints correctly. Revise the README to invoke the project environment executable explicitly and verify both the prefix and behavior. Repeat the replay; preserve the original record of the mismatch. A matching output is evidence for the output contract, not for the interpreter identity contract.

## 10. Independent practice and evidence collection

### 10.1 Paper exercise — diagnose an incomplete README

Read this intentionally incomplete, ILLUSTRATIVE document fragment. It is not a procedure to execute.

```text
# Python project
Install Python. Run hello.py. It works everywhere.
```

Without looking at the model README, identify at least eight missing or unsupported elements. Explain why “works everywhere” is not an evidence-backed statement. Write a revised structure that includes scope, prerequisites, source acquisition, shell-specific setup, execution, expected output, verification, privacy and limitations. Classify each statement you write as an instruction, assumption, decision, expected result or observation as appropriate.

### 10.2 Practical task — document a fresh supplied program

Create a new authorized private parent with two empty sibling workspaces and a separate private evidence location. Do not reuse the guided project or its generated environment. Write a README from your own reasoning, then use this SUPPLIED fixture exactly:

```python
print("Documentation replay verified!")
```

The expected stdout is the single line `Documentation replay verified!`, expected stderr is empty and expected status is 0. No third-party dependencies are required. Choose a clear filename, such as `hello.py`, document the exact file content in the README, and create an appropriate ignore policy. Use a verified base interpreter and the matching shell track from prior lessons. Do not introduce independent programming requirements.

Construct the first workspace by following your own documentation. In the second workspace, reconstruct using the README only, without borrowing generated files. Record actual versions and evidence; note differences and any undocumented steps. Ask a reviewer to identify one missing assumption, or independently inspect your own instructions as if you were unfamiliar with the project. If possible, use local Git to inspect one reviewed documentation-only change with both diff comparisons. Do not copy real credentials, raw logs or a complete environment dump.

Your deliverables are the safe README, the supplied script, the ignore policy, a private learning-note entry and a sanitized comparison record. They are practice artifacts outside the curriculum tree. No remote repository is required. Do not treat guided example text as your independent reasoning.

### 10.3 Independent evidence template

| Check | Prediction | Actual observation or pending reason | Interpretation | Next action |
|---|---|---|---|---|
| README completeness | | | | |
| Source and preview agreement | | | | |
| Author workspace identity | | | | |
| Replay workspace identity | | | | |
| Runtime and pip association | | | | |
| Output and native status | | | | |
| Undocumented step audit | | | | |
| Git README changes | | | | |
| Sensitive information review | | | | |

Attach a dated private note with one explicit assumption, one decision, one actual observation if available, one limitation and one corrected mental model. If actual execution is unavailable, classify the conceptual work separately and leave the live gates pending. A correctly written expected result does not satisfy an actual output gate.

## 11. Knowledge assessment — attempt before reviewing answers

### 11.1 Questions

1. What problem does a project README solve that source code alone may not solve?
2. Is `README.md` an executable script? Explain the source-to-preview workflow.
3. Why might the module README, lab README and project README have different purposes?
4. What does the Markdown `.md` extension indicate? Does it guarantee identical rendering everywhere?
5. Explain headings, inline code and fenced code blocks using examples.
6. Why should command blocks and expected output blocks be separate?
7. What is a relative documentation link, and how does it differ from a shell-relative script path?
8. Distinguish a prerequisite, a setup action and a verification action.
9. What belongs in the supported or intended environment section of a README?
10. Why is a tested platform record different from a platform candidate procedure?
11. Does a correct Python version alone establish the environment's identity?
12. Why use an explicit virtual environment executable instead of assuming activation?
13. Why should a fresh replay reconstruct `.venv` rather than copy it?
14. Does `pip check` establish that a program is secure or behaves correctly?
15. Why compare program output and process status separately?
16. What does `git diff -- README.md` compare? What might empty output mean?
17. What does `git diff --staged -- README.md` compare, and why review it?
18. Does a local commit demonstrate that README instructions were successfully executed?
19. Distinguish an assumption, decision, expected result, observation and unresolved issue.
20. How should an illustrative transcript be labeled? What if a practical observation is unavailable?
21. Why preserve an original failed observation when revising the instructions?
22. Which kinds of information should be excluded from shareable documentation and why?
23. Why does a successful same-machine replay not establish universal reproducibility?
24. If a real credential appears in a documentation diff, what is the safe first response?

### 11.2 Answers and reasoning

1. It communicates intent, prerequisites, setup, usage, expected behavior, limitations and verification to a reader who may lack the author's implicit knowledge.
2. No. It is plain text that a Markdown renderer interprets for presentation. A human chooses whether to execute an appropriate command; preview does not execute the instructions.
3. Each describes a different scope and audience: module learning sequence, laboratory contract, or project usage and deliverables. A common filename does not imply identical content.
4. It conventionally identifies Markdown text. Renderers and extensions differ, so plain source and rendered appearance should both be understandable.
5. `# Title` and `## Setup` structure the document; inline backticks distinguish literal names; fenced blocks preserve multiline code, commands or outputs.
6. A reader must know which lines to execute and which are predicted results. A text output is not a shell command, and a highlighted command is not automatically safe.
7. A relative link targets a file relative to the document or viewer context. A relative command argument normally resolves from the running process's current directory. Neither establishes the other context.
8. A prerequisite must exist before execution; a setup action creates/configures state; a verification action checks whether the state or behavior meets a stated requirement.
9. OS and shell candidates, approved tool/runtime requirements, version or compatibility conditions, permissions, dependencies and any supported limitations. Actual tested combinations should be recorded distinctly.
10. A candidate procedure may be documentation-based. A tested record requires actual execution and scoped evidence for the specific combination.
11. No. Equal version strings can belong to different interpreters or environment locations with different packages and prefixes.
12. Direct invocation targets the documented project executable without relying on a shell activation state or changing security policy.
13. Environments can contain machine-specific paths and references to a base interpreter; creating a new environment tests the documented reconstruction rather than reusing hidden state.
14. No. It checks installed distributions' declared dependency requirements; it does not establish security, output behavior or complete compatibility.
15. Status reports process completion conventionally, while the output contract describes intended behavior. A program can report zero and print the wrong text.
16. It compares the tracked working-tree content against the index for that path. Empty output may mean no unstaged tracked difference, an already staged edit or an untracked file not represented by that diff; inspect status and staged diff.
17. It compares the index with HEAD (or an empty baseline before the first commit). Review the proposed content, ensure it is intended and contains no private information.
18. No. It records content and history. Actual execution evidence is a separate requirement.
19. An assumption is a relied-on condition; a decision selects an approach; an expected result is a prediction; an observation is an actual measured or inspected result; an unresolved issue is an open question or blocker.
20. Label a constructed transcript ILLUSTRATIVE or a provided fixture SUPPLIED. Mark an unavailable live observation PENDING, rather than inventing an observation.
21. The original record preserves evidence and allows diagnosis. Updating instructions or expectations should not rewrite what happened; a corrected result is a separate dated observation.
22. Real credentials, private keys, identifying paths/usernames, customer data, credential-bearing URLs and unrelated raw configuration should not be shared. Historical copies and unauthorized access can persist; disclose only necessary sanitized information.
23. The same OS, base runtime and global configuration may influence both runs. The result supports only the documented behavior under the actual tested conditions, not every hardware, runtime, OS or dependency combination.
24. Stop sharing/staging and do not reproduce the credential. Notify the responsible owner and arrange prompt authorized revocation or rotation; coordinate further remediation based on the actual exposure and preserve only safe evidence.

**Suggested formative target:** at least 20 of 24 correct answers, including correct reasoning on questions 10, 13, 14, 15, 20, 22 and 24. This is a lesson-level practice threshold, not a change to the module's final project acceptance criteria. Review incorrect answers and attempt equivalent tasks before marking conceptual mastery.

## 12. Mastery verification and curriculum transition

### 12.1 Teach back the architecture

Explain without notes how a saved README is rendered, how a human selects the applicable procedure, how the verified shell launches a local Python executable, and how a reviewer compares actual results to expected behavior. Add Git's working tree, index and commit relationship to your diagram. Explain why private learning evidence stays outside the ordinary shareable source path.

### 12.2 Practical mastery gates

| Capability | Minimum evidence | Status |
|---|---|---|
| Documentation purpose | Explain README versus private notes versus actual evidence | |
| Markdown literacy | Readable source with headings, fences, relative paths and clear command/output distinction | |
| Reproduction contract | Explicit prerequisite, file acquisition, setup, run, verify and limitations sections | |
| Author execution | Actual runtime identity, environment checks, output and status in first authorized root | |
| Fresh replay | Second independently created environment, same intended contract, no undocumented steps or documented correction/retest | |
| Git documentation review | Reviewed unstaged and staged README diffs and local documentation change if Git is available | |
| Reasoning and notes | Dated prediction, observation, assumption, decision, interpretation and limitation | |
| Security and privacy | Reviewed saved files, private evidence outside repository, no real credentials or unauthorized action | |
| Independent practice | New documentation contract applied to the second supplied fixture | |
| Honest verification | Distinguish candidate platforms, actual observed context and pending gates | |

Use PASS only when required understanding and relevant actual evidence satisfy the criterion. Use REMEDIATE when a gap can be corrected and safely retested, PENDING when required tools or permission are unavailable, and STOP for an unsafe condition requiring appropriate resolution. A paper exercise can establish conceptual understanding but cannot certify actual reconstruction or Git capability. Do not claim cross-platform testing unless the corresponding execution was performed.

### 12.3 Readiness and limitations

You should now be able to write a compact, testable README, maintain useful learning notes and inspect documentation changes without exposing private information. The ability to reconstruct a supplied dependency-free project is a foundation for later software engineering and AI engineering, not evidence of readiness to write independent Python applications or deploy production services. The module still requires program-output and status interpretation, workspace health checks, safe change recovery, labs, project evidence, mastery assessment and the integrated capstone as applicable.

### 12.4 Next scheduled file

`14-run-a-provided-hello-world-and-inspect-exit-status.md`

The next lesson deepens the distinction between supplied source, interpreter execution, standard streams, process exit status and correctness of observed behavior. Preserve your current learning evidence privately. Proceed only upon explicit instruction.
