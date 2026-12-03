# 09 — Reproducible Python Workspace Verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`

## 1. Purpose and learning outcomes

Imagine that a supplied program runs successfully in your editor but fails when you open a terminal. You reinstall a package, yet nothing changes. A colleague runs the same file and obtains a different result. Before deciding that the program is defective, you need to know which file was executed, which Python interpreter was selected, which environment supplied its dependencies, and whether the observed result actually satisfies the expected behavior.

In this capstone lesson, you will verify an existing trusted Python installation, construct a clean project-local workspace, execute supplied programs, inspect positive and negative outcomes, rebuild the environment independently and document how another learner could repeat the procedure. You will connect the shell, filesystem, OS process, runtime, package environment and version control into a coherent engineering workflow.

By the end, you should be able to:

- Distinguish an editor, workspace, terminal, shell, Python installation, interpreter, process and virtual environment.
- Identify the base interpreter by its executable and version rather than relying on a command name or editor label.
- Explain how PATH, working directory, interpreter selection and dependency discovery affect execution.
- Create and verify two different local virtual environments from the same trusted base installation.
- Explain dependency isolation, its limits and why it is not a security boundary for untrusted programs.
- Declare the supplied workload's dependency policy and understand why a generated environment is not a portable source artifact.
- Predict and verify stdout, stderr and numeric exit status for correct, incorrect and intentionally failing programs.
- Compare reconstruction results against the original baseline; distinguish reproducible behavior from byte-identical files.
- Inspect Git's working tree and staging area, stage only named safe files and prevent accidental inclusion of generated environments or secrets, when Git is available.
- Record valid, redacted evidence, investigate mismatches systematically and identify unresolved blockers.
- Independently repeat the workspace setup and defend the result before later capstone assessments.

This lesson does not require you to write Python applications, learn package publishing, solve coding challenges, install a GPU framework or build CI/CD pipelines. The Python snippets are supplied fixtures: read, predict, run and explain them. Actual workspace verification is a required live capability; paper reasoning alone is not sufficient. This lesson prepares for Stage 1 `02-Linux_Fundamentals/` and later programming, not immediate progression to the Python discipline.

## 2. Prerequisite review and cross-module integration

| Upstream module | Focused recall | Application in this lesson |
|---|---|---|
| `00-Stage-0-Overview/` | Safe lab rules, authorized tools, mastery gates | Scope, stop conditions and evidence decisions |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, OS, application and input/output | Place Python and the editor within the system |
| `08-Operating-Systems-and-Process-Management/` | Program versus process, execution context, access permissions | Explain each interpreter invocation |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, metadata, bytes, integrity | Select exact source files and preserve fixtures |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Command resolution, quoting, relative paths, streams and exit status | Use platform-appropriate commands and capture outcomes |
| `12-Programs-Languages-and-Runtime-Foundations/` | Interpreter, runtime, libraries, dependencies and errors | Explain how a supplied program executes |
| `14-Computer-Security-Privacy-and-Reliability/` | Provenance, credentials, least privilege, recovery | Verify approved tools and protect private evidence |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest and isolation | Distinguish a venv from a VM or container |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Expected behavior, baseline, hypotheses and verification | Investigate wrong interpreter or wrong output |
| `18-Developer-Workstation-and-Programming-Readiness/` | Editor, Python, venv, package tools, Git and README | Reconstruct and verify a workspace independently |

### 2.1 Targeted revision within Module 18

Use these exact topic filenames under `18-Developer-Workstation-and-Programming-Readiness/` when a gap appears.

| Topic | What to bring to the capstone |
|---|---|
| `01-editor-ide-vscode-and-integrated-terminal.md` | Distinguish an editor action from a shell command |
| `02-file-tree-workspaces-and-project-structure.md` | Recognize the project root and exact filenames |
| `03-extensions-and-trusted-editor-configuration.md` | Use only authorized extensions and settings |
| `04-install-and-verify-python-interpreter-from-trusted-source.md` | Establish trusted installation provenance |
| `05-python-versions-interpreter-selection-and-path.md` | Resolve the intended interpreter |
| `06-virtual-environments-and-dependency-isolation.md` | Explain environment-local packages |
| `07-pip-uv-and-package-manager-roles.md` | Separate package tools from the interpreter |
| `08-reproducible-environment-and-lockfile-awareness.md` | Understand declarations and reconstruction |
| `09-formatter-linter-and-debugger-purpose.md` | Know why these tools are not functional tests |
| `10-git-local-repositories-commits-and-working-tree.md` | Explain local snapshots |
| `11-github-remote-repositories-and-ssh-keys-basics.md` | Distinguish local Git from remote hosting; no remote needed |
| `12-gitignore-secrets-and-safe-version-control.md` | Exclude generated files and avoid credentials |
| `13-readme-documentation-and-learning-notes.md` | Document a repeatable procedure |
| `14-run-a-provided-hello-world-and-inspect-exit-status.md` | Compare expected and actual output/status |
| `15-workspace-health-check-and-stage-1-handoff.md` | Record workspace readiness and limitations |
| `16-git-diff-status-and-safe-change-recovery.md` | Inspect staged versus unstaged changes |

In this module, component 01 supplies your investigation charter and evidence rules; 02 supplies system and environment scope; 03–04 explain instruction execution and the system layers; 05 supplies file integrity and process evidence; 06 supplies security-boundary reasoning; 07–08 supply hypothesis-driven diagnosis. This file integrates these capabilities; it does not repeat their full lessons.

### 2.2 Entry diagnostic

Before executing anything, answer without notes:

1. How does a terminal differ from a shell? What does a working directory affect?
2. Can two installed Python versions coexist? How would you find which one a shell runs?
3. How does a program file differ from an executing process?
4. What is the difference between an importable library and the tool used to install it?
5. Why is a zero exit status not sufficient to establish correctness?
6. Why is a project-local package environment not permission isolation?
7. What is the difference between a staged file and a committed file? Does ignoring a secret remove it from existing history?
8. Why should a generated environment be reconstructed rather than copied to another computer?

If you cannot explain an answer, revisit the mapped upstream topic and repeat with a new example. If you cannot establish permission, trusted interpreter provenance or a safe private directory, stop before live work. Record the reason. Missing Git is not a reason to abandon the Python portion; missing safe Python access does prevent the live workspace gate from passing.

## 3. Workspace and runtime architecture

### 3.1 What a workspace contains

A workspace is the organized set of source files, environment information, tools and documentation used for a task. The source describes behavior; the runtime supplies execution; the shell selects a command; the OS creates and manages its process. These are different responsibilities. A terminal displays interaction with a shell. An editor edits files and may launch tasks through its own selected interpreter. An IDE integrates more development functions, but is not itself the Python runtime.

A minimal example uses a text editor and one terminal. If an approved IDE is already installed, it can be used for convenience; no extension, installation or account is needed for this exercise.

```text
Learner
  | edits source                     | types a command
  v                                  v
Editor / IDE                      Terminal + shell
  | saves hello.py                   | resolves executable / arguments
  | optional Run action ------------>| (or IDE launches a process itself)
  |                                  v
  |                         OS creates Python process
  |                                  |
  +--------------------------> supplied source file
                                     |
                             Interpreter + libraries
                                     |
                             stdout / stderr / exit status
```

The diagram is a logical flow, not physical wiring or a claim that all editors use the same launch mechanism. A Python process runs as an OS process and uses memory, CPU and filesystem services. An editor may have a different working directory, shell environment or interpreter from a terminal. Always inspect the process actually running the program.

| Entity | Responsibility | What it cannot prove on its own |
|---|---|---|
| Editor | Save and display source | Which runtime executed it |
| Shell | Resolve commands and pass arguments | Whether source behavior is correct |
| Working directory | Starting location for relative paths | Which interpreter is selected |
| Python installation | Provide runtime and libraries | Whether the project is using it |
| Virtual environment | Provide project-associated package context | Whether untrusted code is safe |
| OS process | Run a program under a user and environment | Whether requirements are satisfied |
| Git | Track selected source snapshots | Whether the program passes tests |

### 3.2 Installation, selection and execution

Installation makes an interpreter available somewhere. Selection decides which executable runs. Execution starts a process using the chosen executable and the source file. A version label alone is insufficient because distinct installations can report the same version. A path alone is insufficient because the executable or underlying base can change. Record both, as well as the OS and host/guest scope.

PATH is an ordered set of directories consulted for executable lookup. Shells can also have aliases, functions and other resolution rules. Changing the current directory does not necessarily change which Python a command name selects. An explicit path such as `.venv/bin/python` instructs a Unix-like shell to launch that file relative to the current directory, avoiding ordinary PATH search for that invocation. PowerShell's call operator `&` explicitly invokes an executable expression; Windows venv executables normally live in `Scripts` rather than `bin`.

Consider this synthetic example, not output from your device:

| Launch route | Reported interpreter | Version | Prefix comparison |
|---|---|---|---|
| Terminal command `python3` | `[BASE]/bin/python3` | 3.13.5 | False |
| IDE run action | `[OTHER-PROJECT]/.venv/bin/python` | 3.13.5 | True |
| Explicit project executable | `[LAB]/.venv/bin/python` | 3.13.5 | True |

The second and third rows have the same version and both use a venv, yet are not the same environment. The correct choice for this exercise is the verified executable under `[LAB]`. A true prefix comparison establishes venv identity at a general level; the actual prefix location establishes which venv is selected. Neither establishes package safety or correct source output.

### 3.3 Shell PATH versus Python import search

The shell locates an executable. After launch, Python uses its own module search configuration to resolve imports. The two processes operate at different layers. An import error may be caused by a missing package, wrong interpreter, unexpected source filename, wrong working context or another runtime problem. Installing a package with a bare `pip` command may target a different environment. The form `chosen-python -m pip` explicitly selects the runtime that executes pip; it does not prove the package is trustworthy or necessary.

Do not modify PATH or import search settings to make an error disappear. First identify the actual executable, working directory, source file and dependency requirement. If there are unexplained environment variables, unexpected startup behavior or unmanaged changes, stop and investigate through the approved Module 18 workflow. Do not dump all environment variables: they may contain secrets.

### 3.4 What happens when a fixture runs

For this lesson, you execute `hello.py` with an explicit interpreter. The OS resolves the executable and file, creates a process and provides access according to the account's permissions. Python reads the source and executes its statements using its runtime implementation. CPython typically compiles source to an internal bytecode representation before executing it; other implementations can differ. The CPU ultimately executes machine instructions implementing the runtime. `print` writes text to the program's output stream. The process terminates and reports a status to its caller.

A successful run involves several independent questions: was the right file read, by the right runtime, in the right environment, with the right dependencies, and did it produce the required outcome? Do not infer all of those from one successful command.

## 4. Virtual environments and dependency isolation

### 4.1 Purpose and structure

A virtual environment (venv) is a Python execution context associated with a particular base installation, with its own normal location for installed third-party packages. It allows different projects to maintain different package sets without routinely modifying the base installation. It is not a complete independent operating system. It normally uses the base installation's standard library and may use copies, links or platform launchers for executables.

```text
Trusted base Python installation
   | provides runtime and standard library
   +---------------------+-----------------------+
                         |                       |
                    .venv/                 .venv-check/
                    pyvenv.cfg             pyvenv.cfg
                    bin/ or Scripts/      bin/ or Scripts/
                    package directory     package directory
                         |                       |
                    process A              process B
                         +---------+-------------+
                                   |
                     same supplied source and test contract

Both processes still execute under the operating system and the user's permissions.
```

`pyvenv.cfg` associates the environment with its base installation and configuration. The executable used to run the script is usually in `bin` on Linux/macOS or `Scripts` on Windows. Package-directory layouts differ across versions/platforms; do not hard-code a version-specific directory. The venv may contain pip or other tooling depending on the installation and Python version; it need not be completely empty to have no application dependencies.

### 4.2 Identity check

A supplied diagnostic command prints a small set of runtime identity fields:

```python
import sys
print(sys.executable)
print(sys.version)
print(sys.prefix)
print(sys.base_prefix)
print(sys.prefix != sys.base_prefix)
```

You do not need to write this program independently. `sys` is a standard-library module exposing interpreter-related information. `sys.executable` identifies the executable when available; `sys.version` describes the runtime version/build. In ordinary Python venv use, `sys.prefix` identifies the active environment and `sys.base_prefix` identifies the base installation. The last expression compares them; `True` indicates that the prefixes differ. For this exercise, additionally verify that the prefix matches the intended project directory. If the executable is not reported, mark it unknown and investigate rather than inventing a value.

A symlinked executable can resolve to the base binary on disk; that does not alone mean the environment is inactive. Do not use resolved binary identity as the only test. Check runtime prefix and configuration instead.

### 4.3 Activation is optional

Activation changes the shell session so environment-local commands are easier to invoke. It does not create the environment, install application dependencies, change the OS account or guarantee correct execution. A shell prompt displaying `(.venv)` is a convenience indicator, not reliable proof of interpreter identity. An IDE may also activate an environment for newly opened terminals. Existing terminals can retain earlier state.

This lesson uses explicit executable paths rather than activation. Benefits: no need to change PowerShell execution policy, no ambiguity from an activation prompt, and clearer reconstruction records. Trade-off: more typing and dependence on being in the correct project directory. On another machine the paths may differ, so document relative project paths and a verified base interpreter selection rather than copying personal absolute paths.

### 4.4 Dependency isolation is not security isolation

| Mechanism | What it normally separates | What it does not establish |
|---|---|---|
| Python venv | Project package installation context | OS permissions, network access or filesystem sandbox |
| Separate OS account | Account-level access according to policy | Perfect security or absence of vulnerabilities |
| VM | Guest OS and virtualized hardware boundary | Automatic safety of every guest operation |
| Container | Configured process/resource isolation | Full VM-like isolation in every configuration |

A Python process in a venv can still read or modify files accessible to the user, launch other processes or communicate over the network if permitted. A malicious package is not rendered harmless by installing it into `.venv`. Imports can execute code. Use only the supplied reviewed programs and approved tools. Do not import, install or run unknown packages for this exercise. Default venv package separation can also be affected by configuration or import-path customization; a prefix check is not a comprehensive dependency or security audit.

### 4.5 Why rebuild rather than copy

An environment is a generated artifact, often containing references to paths, platform-specific executables and binaries. Its relocation or cross-platform copy may fail. Rebuilding from a known base and documented requirements is a better verification method. This does not guarantee identical filesystem contents or identical performance: path names, platform, Python build, dependency artifacts, timestamps and OS behavior can differ.

In this exercise two environments use the same trusted base and run the same tiny fixtures. Comparing their behavior is a limited, measurable demonstration of repeatability, not universal portability or hermetic builds.

## 5. Dependencies, reproducibility and version control

### 5.1 Dependency declaration

A dependency is something needed by a program or its execution environment. Distinguish the following:

| Item | Role | Example for this lesson |
|---|---|---|
| Python runtime | Executes the source | Actual supported Python version/build |
| Standard library | Modules supplied by the runtime distribution | `sys` |
| Third-party package | Separately distributed application dependency | None required |
| Package manager/installer | Tool for obtaining or managing packages | pip; uv awareness from Module 18 |
| Dependency declaration | Describes what a project requires | Standard-library-only statement in notes |
| Resolved dependency record or lockfile | Records selected versions/artifacts according to its format | Not required for these fixtures |
| OS/runtime dependency | Platform capability or library needed for execution | Supported OS and trusted interpreter |

A requirements file can contain version constraints or pins; a tool-specific lockfile may record a more complete resolved dependency set and artifact information. Neither is automatically a security guarantee. Record platform assumptions and test the reconstructed result. A list of installed packages is not necessarily a clean statement of the application requirements; it can include unrelated tools or transitive packages.

For the provided fixtures, declare: **standard-library-only; no third-party application dependencies; no external package downloads; same verified base Python for both runs**. Record the real version. Do not create artificial requirements or install packages simply to make a package list non-empty. A pip-enabled venv may include pip as tooling; that does not contradict this declaration.

### 5.2 Workspace verification contract

A reproducible workspace needs a known source revision, intended runtime, dependency policy, execution instructions and measurable expected outcomes. The following are distinct checks:

| Check | Question | Failure example |
|---|---|---|
| Identity | Did the intended interpreter run? | Another project's venv |
| Isolation | Does each environment have its intended prefix and normal local package configuration? | Environment created with base packages exposed unexpectedly |
| Inputs | Did the intended supplied source run? | Unsaved editor buffer or wrong directory |
| Behavior | Did output and status match the contract? | Exit 0 with incorrect text |
| Reconstruction | Can a fresh environment repeat the result? | Second environment uses a different base version |
| Source history | Is the intended source staged/recorded safely? | Generated environment accidentally staged |
| Security | Were tools, permissions and evidence handled safely? | Unapproved installer or real credential in source |

Optional `python -m pip check` inspects installed package metadata for missing or incompatible declared dependencies. A successful result is not a functional test, does not assess package provenance, and does not check every OS library or import behavior. If pip is absent but the supplied programs run in an otherwise valid environment, document the optional check as unavailable. Do not install anything merely to satisfy this optional test.

### 5.3 Git and the working tree

Git records selected source changes locally. The working tree is the editable project state. Staging selects file contents for a potential next snapshot. A commit records a snapshot with history. Remote hosting is separate and not needed here. A diff shows differences between selected states; it is not an execution test.

```text
Working tree -- git add named files --> index / staged snapshot
     |                                      |
     | git diff (unstaged comparison)       | git diff --staged (vs HEAD)
     |                                      v
     +------------------------------- optional local commit
                                           |
                                      local history
```

A newly initialized repository has no commit yet. The staged diff can still show newly staged files. An empty ordinary diff does not prove there are no staged or untracked files. Inspect status and both comparisons as appropriate. An untracked file is not part of the next commit unless staged. A file already tracked may remain tracked even if a matching ignore rule is added.

Generated venv directories, caches and private evidence should normally stay out of the project's source snapshots. A local repository is not a backup or a credential vault. `.gitignore` is a selection convenience, not an access-control mechanism. It neither encrypts files nor removes existing tracked content or history. Never enter a real secret into any fixture. If a real credential has been exposed, stop, inform the authorized owner, arrange revocation/rotation through the approved procedure and follow incident guidance; do not attempt arbitrary history rewriting or remote pushes.

## 6. Practical safety, tools and preflight

### 6.1 Required and optional tools

| Tool/resource | Requirement | Safe alternative |
|---|---|---|
| Authorized local OS or approved guest | Required for live execution | Use an approved lab environment; paper only if unavailable |
| Trusted supported Python 3 with venv capability | Required for the core workspace gate | Revisit Module 18 or approved lab setup if missing |
| Text editor | Required for creating supplied fixtures | Existing basic plain-text editor |
| Terminal and compatible shell | Required for command and status evidence | Existing Bash/POSIX-like shell or Windows PowerShell |
| Git | Optional in guided fixture, inspect if installed | Conceptual Git analysis, record missing tool |
| pip | Optional check if bundled | No third-party dependencies required |
| GPU, network, cloud, IDE extension | Not required | Do not acquire or provision for this exercise |

Choose your existing approved environment. Windows native PowerShell, Linux, macOS, WSL and virtual machines are distinct contexts; run the matching command variant. In WSL use the Linux route for a Linux interpreter and record guest scope. Do not mix the Windows `Scripts` executable with a Linux venv. No administrator privileges, firmware changes, global package installation, execution-policy changes, paid services, external package downloads or global configuration edits are needed.

### 6.2 Admission and stop conditions

Before proceeding, confirm your charter from component 01 and record:

- Authorized system and account, OS, shell, host/guest context, and scope of permission.
- A fresh private project directory outside existing repositories and shared/synchronized directories, with no pre-existing files or symbolic links inside it. Choose a new name with your file manager. Do not reuse or overwrite a previous lab.
- Sufficient free space for two small environments, based on actual availability. Their sizes vary; do not fill disk or assume a universal size.
- Trusted interpreter installation already established through Module 18; no unexpected downloads, aliases or unfamiliar startup hooks.
- Known source contents, no real credentials, and a safe location for private evidence outside the repository or in the ignored private folder.
- No public server, remote Git service or cloud provisioning involved. Never serve a directory containing environments, `.git` or private evidence.

Stop if permission is denied, directories already exist, unexpected executable or base path appears, the installation is missing, the editor is configured to run untrusted tasks, a command asks for administrative access or a download, storage is constrained, or a secret is discovered. Report the precise blocker rather than bypassing safeguards. Do not use destructive cleanup, force flags, global PATH changes, `sudo`, global Git configuration or package upgrades. Close only your own terminals/editor session when finished and retain evidence privately as authorized. Remove disposable lab files only through an approved, narrowly scoped file-management procedure after checking the target and preserving required evidence.

## 7. Guided investigation — create and verify the first environment

Follow one OS branch, not both. Execute commands individually. Inspect each result before the next step; a nonzero setup command, missing file or unexpected prefix means stop and diagnose. Do not paste all commands as an unattended script. Examples use `python3` or `python` as names only after verifying that they resolve to the intended base. A placeholder in square brackets is explanatory, not a literal command to run.

### 7.1 Prepare a fresh workspace and fixtures

Open the new empty folder in your approved editor and terminal. Use the file manager to confirm the exact folder and that you are not inside another repository. If Git is already installed, an optional `git rev-parse --show-toplevel` check from the new folder can identify an enclosing repository; if it reports an existing root, stop and choose a different folder. A nonzero result indicating no repository is expected in a fresh non-repository folder. Other errors are blockers to interpret, not proof of safety.

Linux/macOS (POSIX-like shell):

```sh
pwd
command -v python3
```

Windows PowerShell:

```powershell
Get-Location
Get-Command python
```

Confirm location and command resolution. If an alias, application stub, Store prompt or unexpected executable appears, stop. In PowerShell `Get-Command python -All` can help examine precedence; do not execute candidates you do not trust. If you use a supported `py` launcher, first verify which base interpreter it chooses and record the actual `sys.executable` and version; use that verified executable consistently. Do not assume `py` is installed or selects the intended version. On POSIX systems, if `command -v` reports a function or alias rather than an approved executable, resolve it through Module 18 rather than proceeding.

Use your editor to create the following three files with exactly the supplied content, saving them as plain text with `.py` extensions (not `.py.txt`). Keep code indentation and quotes as shown. Save before executing. A conventional final newline in the source is acceptable; preserve the same source bytes between the two runs. Use the earlier file-integrity lesson to hash source files if needed to establish identity, but do not confuse a hash with correctness.

`hello.py`

```python
print("Hello, Stage 0!")
```

`wrong.py`

```python
print("Unexpected")
```

`failure.py`

```python
import sys
print("Synthetic failure", file=sys.stderr)
sys.exit(3)
```

These are deliberately tiny and have no third-party application dependencies. `wrong.py` is a controlled functional mismatch, not a Python crash. `failure.py` deliberately writes to stderr and exits with status 3; it does not change the system. Do not repair the negative fixtures, because their purpose is to verify that your investigation detects failures.

### 7.2 Verify the base interpreter

Linux/macOS:

```sh
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
```

Windows PowerShell:

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
```

These commands execute a small supplied introspection expression. `-c` tells Python to execute the argument as Python code; it is not a shell script. Confirm the executable belongs to the approved installation and version satisfies the curriculum's applicable policy. In the ordinary base installation for this exercise expect `False`; if `True`, you are already in a venv or another environment configuration. Do not create the new venv from that ambiguous selection. Identify and use the approved base executable path. Record it privately. Do not print a real private path in shared evidence.

If the approved interpreter is elsewhere, substitute its explicit path, including quoting for spaces. On PowerShell invoke a quoted executable path with `&`. On POSIX invoke the quoted executable directly. Do not hard-code a fictitious path. For the rest of this lesson, `python3`/`python` means that same verified base selection; substitute it in both creation commands if needed.

### 7.3 Create `.venv`

Confirm the destination does not exist, including hidden entries. Do not use `--clear`, `--upgrade`, `--upgrade-deps` or `--system-site-packages`.

Linux/macOS:

```sh
python3 -m venv .venv
echo $?
```

Windows PowerShell:

```powershell
python -m venv .venv
$LASTEXITCODE
```

`-m venv` runs Python's environment-creation module. `.venv` is a relative destination within the confirmed lab root. Normal successful creation may be quiet. Status 0 is necessary but the environment still needs verification. Standard creation normally bootstraps bundled pip when supported, without downloading packages; do not request upgrades or network operations. If creation fails because venv or its bundled tooling is unavailable, preserve the actual error, stop and revisit Module 18. With an approved base and explicit authorization for a pip-free route, `-m venv --without-pip .venv` is an alternative in a *different fresh workspace*, because these fixtures require no third-party packages. Do not reuse a partial directory. Record which route was used. If no safe venv creation succeeds, core practical evidence remains pending.

### 7.4 Verify `.venv` identity and package policy

Linux/macOS:

```sh
.venv/bin/python -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
echo $?
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
$LASTEXITCODE
```

Inspect the local `pyvenv.cfg` using your existing editor in read-only fashion, not by modifying it. For the default creation route expect `include-system-site-packages = false` (formatting may vary); if not, investigate configuration. This is a configuration check, not proof that every possible import is isolated. Check the following before proceeding:

| Identity field | Expected relationship |
|---|---|
| Executable | Invocation associated with `[LAB]/.venv` |
| Version | Same approved base version/build for this exercise |
| Prefix | Location of this `.venv` |
| Base prefix | Corresponds to the intended base installation |
| Prefix inequality | `True` |
| Configuration | No requested exposure of base system site-packages |
| Command status | 0 |

An expected `True` with an unexpected prefix fails identity verification. Do not run the tests until you resolve it. Do not compare only versions or prompts. Record actual observations as RUN/OBS with redacted paths; the table is EXP, not actual evidence.

Optional pip check (only if bundled/approved):

```sh
.venv/bin/python -m pip --version
echo $?
.venv/bin/python -m pip check
echo $?
```

```powershell
& .\.venv\Scripts\python.exe -m pip --version
$LASTEXITCODE
& .\.venv\Scripts\python.exe -m pip check
$LASTEXITCODE
```

First confirm that the version command succeeds and reports the expected environment before running `check`. If absent, do not run the second command or download pip. Record `not available`. A healthy check commonly reports no broken requirements; verify actual status and output. No application packages are needed. Do not attempt an automatic upgrade or repair if an unexpected dependency error occurs. Record it and diagnose using the base/environment identity and approved setup policy.

### 7.5 Optional editor alignment

If an approved VS Code installation and Python support are already available, open only the fresh lab folder. Use the existing interpreter-selection UI (typically `Python: Select Interpreter`) to choose this `.venv` executable. Do not install extensions or enable untrusted workspace tasks merely for the lesson. Other editors have different selection mechanisms. If no selection feature exists, use the editor just to save files and rely on the terminal.

Compare the editor's selected interpreter path to the verified terminal prefix. An editor status label is configuration evidence, not proof of an actual run. If desired, save the supplied identity snippet as a new `identity-check.py` in this lab and run it using the approved editor run action; compare its output with the explicit terminal command. Do not assume an editor run button uses the same shell or captures exit status in the same way. Record an unavailable editor execution check as optional. Do not stage the extra file unless a later activity explicitly authorizes it. If results differ, verify the editor's selected interpreter, actual working directory, saved file and launch settings before altering anything.

## 8. Guided investigation — verify program behavior

### 8.1 Predict the contract

The underlying operation is to execute a supplied program that is expected to produce the greeting `Hello, Stage 0!`, with no error text and normal status. We also have two controlled negative fixtures. They must demonstrate that a verifier can reject wrong output even when status is zero, and identify a deliberate failure even when an error message appears as expected.

| Fixture | Expected stdout (text line) | Expected stderr | Expected numeric status | Assessment of greeting requirement |
|---|---|---|---:|---|
| `hello.py` | `Hello, Stage 0!` | Empty | 0 | Pass |
| `wrong.py` | `Unexpected` | Empty | 0 | Fail: wrong output |
| `failure.py` | Empty | `Synthetic failure` | 3 | Fail: deliberate error |

The negative controls themselves pass their test-design expectations when the specified failures are correctly detected. Do not confuse that with the greeting operation passing. Output is a text-line contract; record newline conventions if comparing raw bytes across platforms. Do not compare only screenshots that combine streams.

### 8.2 Run each program and capture status immediately

Linux/macOS:

```sh
.venv/bin/python hello.py
echo $?
.venv/bin/python wrong.py
echo $?
.venv/bin/python failure.py
echo $?
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
```

Run one program then its status query before any other native command. `$?` in the POSIX shell is the previous command's status; PowerShell's `$?` is a success Boolean, whereas `$LASTEXITCODE` holds the most recent native executable's exit code. If an executable failed to launch, the previous numeric native status may be stale in PowerShell; record the launch error rather than treating it as a successful execution. A deliberate exit 3 is not a reason to repair or rerun the file. Unexpected failure is a reason to inspect context.

A terminal can display stdout and stderr together. To establish stream identity, run the following separate verification in the same lab. Confirm all six output filenames are unused, including hidden or linked paths, before redirection; output redirection can overwrite existing files. Choose new unique names if needed. The files contain only the synthetic program output. Keep them private and do not stage them.

Linux/macOS:

```sh
.venv/bin/python hello.py > hello-out.txt 2> hello-err.txt
echo $?
.venv/bin/python wrong.py > wrong-out.txt 2> wrong-err.txt
echo $?
.venv/bin/python failure.py > failure-out.txt 2> failure-err.txt
echo $?
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py > hello-out.txt 2> hello-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py > wrong-out.txt 2> wrong-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py > failure-out.txt 2> failure-err.txt
$LASTEXITCODE
```

Inspect the six files in your editor. PowerShell versions differ in native-output redirection and encoding behavior, so compare the decoded text and absence of error content, not exact cross-platform bytes or file sizes. If the shell reports an unexpected redirection error or handles native stderr differently, record the shell/version and use an authorized equivalent capture method from Module 11/12. Do not weaken execution policy or error handling globally. Capture status immediately after each launch.

### 8.3 Interpret, do not merely copy results

For example, if `wrong.py` produces `Unexpected` and status 0, the interpreter did execute normally, but the source does not meet the greeting specification. A status alone cannot evaluate the meaning of the text. Likewise, if `failure.py` writes the error line and exits 3, that is a deliberately unsuccessful operation and a successful negative-control demonstration. If all three fixtures print the greeting, you may be running the wrong file each time or have modified the inputs; investigate rather than calling it a perfect pass.

Record actual stdout/stderr and statuses, source identity, command, environment alias and test decision. Compare against the expected table independently. Use earlier byte integrity procedures if source differences are suspected; never overwrite the original fixture to make a test pass.

## 9. Guided investigation — reconstruct the workspace

### 9.1 Create an independent second environment

The purpose of reconstruction is to demonstrate that the first environment was not a lucky one-off. Keep `.venv` unchanged; create `.venv-check` from the same verified base, not by copying `.venv` and not by using a package installer from the first environment. Confirm `.venv-check` is absent. If you selected the approved pip-free route for the first environment, use that same route for the second. Run creation and identity checks separately.

Linux/macOS:

```sh
python3 -m venv .venv-check
echo $?
.venv-check/bin/python -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
echo $?
```

Windows PowerShell:

```powershell
python -m venv .venv-check
$LASTEXITCODE
& .\.venv-check\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
$LASTEXITCODE
```

Substitute the same approved base path used in Section 7. Verify the configuration as before. The two prefixes must identify different directories in this workspace; the base prefix and version should correspond to the same selected base. Compare optional pip checks in the second environment only if bundled. Do not assume pip versions must be identical on all systems, and do not upgrade either environment to force a match. An unexplained discrepancy is an investigation item.

### 9.2 Repeat the behavior checks

The roadmap requires the positive greeting to be reconstructed. This lesson also repeats both negative controls to strengthen evidence that the result was not accidental.

Linux/macOS:

```sh
.venv-check/bin/python hello.py
echo $?
.venv-check/bin/python wrong.py
echo $?
.venv-check/bin/python failure.py
echo $?
```

Windows PowerShell:

```powershell
& .\.venv-check\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv-check\Scripts\python.exe wrong.py
$LASTEXITCODE
& .\.venv-check\Scripts\python.exe failure.py
$LASTEXITCODE
```

Use the same stream-separation method from Section 8 if needed, choosing different unused output filenames (for example `check-hello-out.txt` and `check-hello-err.txt`). Preserve the first environment's records. Compare the same source file bytes and same expectations in both runs. Do not mistake two successful runs of the wrong script for a reproducible correct result.

### 9.3 Compare original and reconstructed environment

Complete a comparison table using your actual values. Below is a synthetic illustration only; `[BASE]` and `[LAB]` are redacted aliases, not literal paths or an installed version requirement.

| Field | Environment A (SYN) | Environment B (SYN) | Interpretation |
|---|---|---|---|
| Executable | `[LAB]/.venv/bin/python` | `[LAB]/.venv-check/bin/python` | Different invocation paths |
| Version | 3.13.5 | 3.13.5 | Same example version |
| Prefix | `[LAB]/.venv` | `[LAB]/.venv-check` | Two distinct environments |
| Base prefix | `[BASE]` | `[BASE]` | Same base |
| Prefix comparison | True | True | Both are venv contexts |
| Third-party application dependencies | None | None | Same declared policy |
| Greeting | Correct, status 0 | Correct, status 0 | Positive control repeats |
| Wrong output | Unexpected, status 0 | Unexpected, status 0 | Functional failure detected twice |
| Deliberate error | stderr, status 3 | stderr, status 3 | Negative control repeats |
| Source identity | Same saved fixture bytes | Same saved fixture bytes | Comparable inputs |

Do not record the synthetic values as your own. A successful reconstruction means the defined checks were repeatable with the documented source, base and platform. It does not mean another OS, CPU architecture, Python build or arbitrary third-party package set will work identically. It also does not prove production reliability, deterministic ML training or security isolation.

### 9.4 A limited numerical summary

A useful verification summary counts checks, not just successful process exits. Let N be the number of planned fixture executions and M be the number whose stdout, stderr and status match the fixture-specific expected contract. The observed contract-match fraction is M/N, with a nonzero N, expressed as a percentage by multiplying by 100. Suppose the three fixtures are executed in each of two environments: N = 3 × 2 = 6 executions. If all six match their specified outcomes, M = 6 and M/N × 100 = 100%. The two deliberate failures per pair are successful negative-control *tests*, not successful greeting operations.

If one reconstruction returns a different greeting, M = 5 and the fraction is 5/6 × 100 ≈ 83.33%. That does not pass the required reconstruction check. If you actually ran only four tests and the remaining two could not be executed, report four executed, two pending and the actual matching count among the four; do not call the six-test plan 100% complete. The fraction describes selected test observations, not a statistical estimate of reliability, learner score or proof that other programs work. Every mandatory identity and behavior criterion still needs evidence.

## 10. Guided investigation — local Git and secret exclusion

This stage applies when Git is already installed and authorized. No GitHub account, SSH key, credential, remote or network transfer is needed. If Git is missing, complete Python checks and document the Git portion as unavailable; review the concepts on paper. Do not silently claim Git execution. An independent assessment may require a local Git operation according to its applicable rules.

### 10.1 Repository scope and ignore rules

Confirm again that the fresh lab is not an existing repository and does not contain unrelated files or symlinks. Do not initialize Git in your home folder, an existing project, or a shared directory. Verify `git --version` before use. If unusual Git environment or configuration is known to redirect the repository, index or hooks elsewhere, stop and obtain approved assistance. Do not enumerate all Git config publicly because it may include private information.

Create a new file named `.gitignore` (not `.gitignore.txt`) in the lab root with the exact roadmap contents:

```gitignore
.venv/
.venv-check/
__pycache__/
.env
evidence-private/
```

These patterns exclude matching untracked generated environments, caches, the conventional `.env` file and the private evidence directory. They do not guarantee all sensitive files are excluded. Other generated files such as the stream captures may still appear as untracked; explicit staging prevents their inclusion. Prefer keeping those captures and private notes outside the repository or in `evidence-private/` through a safe, verified file-manager operation. Never put actual tokens into `.env` or a source file. If desired, create a new synthetic `.env` file containing only `DEMO_VALUE=synthetic-only` to demonstrate ignore behavior. Do not print its contents into reports or stage it.

### 10.2 Initialize and inspect

The following Git commands are the same in the supported shells. Run each independently from the confirmed new lab directory.

```sh
git --version
git init
git rev-parse --show-toplevel
git status --short
```

Check initialization status immediately in your shell and verify the reported root is the new lab. If a command fails, stop. A fresh repository may show `?? hello.py`, `?? wrong.py`, `?? failure.py`, `?? .gitignore` and other untracked lab files. Venv directories should be excluded by the ignore patterns. Git may report an initial branch name that differs from examples; this is not itself a failure. It may also generate platform-specific ignore files inside the venv; the outer rules still cover those directories.

Optional explicit ignore verification:

```sh
git check-ignore -- .venv/ .venv-check/ .env evidence-private/
```

Expected output is the matching path names; no secret contents are shown. `git check-ignore` normally does not report tracked files unless told otherwise, so a successful check on an untracked fake file does not establish that a previous secret has been removed from history. If ignore rules do not match as intended, inspect filename and repository root. Do not use `git add -f` to bypass the rules.

### 10.3 Stage only the supplied files

First review the exact contents of all four target files in the editor. Then use the roadmap's explicit selection:

```sh
git add -- hello.py wrong.py failure.py .gitignore
git diff --staged
git status --short
```

The `--` separates options from path arguments. Inspect each result and the numeric command status where applicable. The staged diff should contain only the three supplied programs and ignore rules. `A ` in the first two status columns (first column A, second blank) indicates a staged addition in the usual short format; `??` means untracked. If later edits appear, `git diff` shows unstaged changes to tracked/staged files, while `git diff --staged` shows the selected next snapshot. Read both if needed. A newly created untracked file does not appear in the ordinary diff merely because it exists.

As an additional read-only inventory of the staged/tracked file paths:

```sh
git ls-files
```

Expected four names for this specific new repository: `.gitignore`, `failure.py`, `hello.py`, `wrong.py` (order may vary). The generated environments, fake `.env`, stream outputs and private evidence should not be in the list. If unexpected paths appear, stop before any commit; confirm root, inspect status and revisit Module 18 safe change recovery. Do not use broad staging, forced deletion, reset or checkout commands to hide the issue. If real credentials are present, follow the approved security response, not an improvised Git repair.

### 10.4 Optional local commit and evidence review

A commit is optional in the guided fixture. The staged inspection is already useful evidence. If your approved environment permits a local commit and you have reviewed the staged snapshot, follow Module 18's local Git identity and commit workflow. For example, on this synthetic lab only, a repo-local illustrative identity can be configured if required by the applicable policy:

```sh
git config --local user.name "Stage 0 Learner"
git config --local user.email "learner@example.invalid"
git commit -m "Verify supplied Stage 0 fixtures"
git status --short
```

These are synthetic local identity values, not an account credential. Do not modify global identity or bypass configured hooks, signing or organizational policy. If commit is blocked by policy or unexpected hooks, omit it and record the actual state; do not disable controls. A commit can succeed while the working tree still contains untracked files; do not claim it is clean without inspecting status. Never push the repository or attach credentials to this exercise. The source history is traceability evidence, not proof of the Python checks.

## 11. Engineering reasoning, trade-offs and troubleshooting

### 11.1 Diagnose from the failing layer

Use the investigation method from component 08. Define the expected outcome, preserve the observed error, establish the environment and source identity, form competing hypotheses, choose a minimally invasive check, and verify after an authorized change. Avoid generic reinstall advice. Work from evidence, not the assumption that a missing import always means a package needs installation.

```text
Expected program result differs from actual result
                 |
         Did executable launch?
          /                 \
       No                     Yes
       |                       |
 inspect command/path      inspect runtime identity
 permissions/provenance       |
                         intended prefix and source?
                           /               \
                         No                 Yes
                         |                   |
                    correct selection    compare streams/status
                    within lab only          |
                                         evaluate source/input/
                                         declared dependencies
                                              |
                                    repeat targeted check safely
```

The diagram is a diagnostic guide, not a guarantee that these are the only causes. If an unexpected condition violates authorization or trust, stop before continuing the decision tree.

| Observation | Plausible explanations | Safe discriminating check | Avoid |
|---|---|---|---|
| `python3`/`python` not found | Missing approved installation; shell resolution issue | Inspect command lookup and Module 18 installation record | Random installer, changing global PATH |
| Python version looks right but prefix is wrong | Another project environment or base selected | Print actual executable and both prefixes | Reinstalling packages blindly |
| Editor works, terminal fails | Different interpreter, working directory or unsaved source | Compare actual run context and saved file | Changing all editor settings |
| `venv` creation fails | Missing support/tooling, storage, permissions | Preserve error; check authorization and base setup | Admin escalation or deleting unknown folders |
| `True` prefix check but import fails | Wrong venv, missing package, unexpected path/source | Confirm expected environment and declared dependencies | Installing undeclared packages |
| pip is missing | Approved pip-free environment or incomplete tooling | Check identity and documented creation route | Downloading arbitrary pip installers |
| pip check passes but greeting is wrong | Functional mismatch, wrong file | Compare source and stdout/status | Treating package health as correctness |
| `wrong.py` exits 0 | Normal process termination despite wrong behavior | Compare expected greeting and output | Counting status alone as acceptance |
| `failure.py` exits 3 | Expected deliberate negative fixture | Compare stderr and status to contract | Modifying the fixture to silence error |
| `.venv-check` matches version but not base prefix | Different base install or environment misselection | Compare base executable and prefix records | Forcing apparent version equality |
| Staged diff contains an unexpected file | Wrong root or broader staging | Inspect `git status`, `git ls-files`, staged diff | Committing or forcing cleanup |
| Fake `.env` appears in staged list | Already tracked/staged or ignore rule issue | Stop, inspect path and staging state | Assuming ignore automatically removes it |

### 11.2 Worked diagnostic example

Supplied synthetic scenario: the terminal reports Python 3.13.5, the editor also displays Python 3.13.5, and the editor run succeeds. The terminal command used bare `python`, whose actual prefix is `[OTHER]/.venv`; the intended project is `[LAB]/.venv`. The wrong output might result from a different interpreter, a different source file or a different working directory. The two version labels do not resolve these alternatives.

First verify the exact executable and prefix of the terminal run. Then compare the editor's actual run identity, not merely its status label. Inspect both working directories and saved source bytes. If the terminal selected the other environment, repeat using the verified explicit `[LAB]` executable path from the correct lab root. Do not install anything. If the expected output now appears, the evidence supports a selection/context problem; if it remains wrong, check source and arguments rather than declare the cause confirmed. Report what changed, what was held constant and what remains unknown. Avoid global changes, and repeat the same check in `.venv-check` before accepting reconstruction.

### 11.3 Engineering trade-offs and industry use

Explicit invocation is more verbose than activation but is valuable for reproducible scripts, training exercises and automation because it makes the selected executable more visible. Activation improves interactive convenience but increases reliance on shell state. Venvs are inexpensive ways to manage dependency context for local Python projects but do not provide permission or platform isolation. Containers or VMs may help with broader environment consistency in later stages, at the cost of additional tools, storage and complexity. Do not introduce them just to make this small exercise work.

A dependency-free fixture is intentionally easy to recreate; later AI applications may depend on libraries, binary extensions, device drivers, model artifacts and hardware capabilities. A documented dependency set is necessary for many such workloads, but pinning package versions alone does not reproduce a GPU runtime or guarantee model outputs. Those topics belong to later engineering stages. For now, understand the engineering pattern: specify inputs, choose a verified runtime, reconstruct the required environment, test behavior, preserve source history, and document constraints.

Tooling choices should satisfy the learning objective rather than maximize complexity. A basic editor plus explicit terminal commands can establish the core gate. A formatter or linter can help inspect source quality but is not a runtime test. A debugger can investigate execution in later lessons but is not required here. An IDE, cloud notebook or GPU subscription is not necessary to demonstrate this workspace. No cost is mandated.

## 12. Independent practice — attempt before reading the answer guide

Do not copy the guided results as independent evidence. The following exercises are formative, not the Stage 0 final practical assessment. Use approved documentation for syntax when needed. Predict results first and explain your reasoning. For live tasks, use a new authorized folder, not the guided directory. Do not read the answer guide until your first attempt is recorded.

### Exercise A — Identify the intended runtime (conceptual)

Supplied records from three launch methods show:

| Method | Version | Prefix | Base prefix | Greeting |
|---|---|---|---|---|
| Terminal command | 3.13.5 | `[BASE-A]` | `[BASE-A]` | correct |
| Editor run | 3.13.5 | `[OLD]/.venv` | `[BASE-A]` | correct |
| Explicit local executable | 3.13.5 | `[NEW]/.venv` | `[BASE-A]` | correct |

The intended lab is `[NEW]`. Identify which execution provides the intended environment evidence, which two use venv contexts, and why matching greetings do not prove that all three environments are equivalent. State two additional checks before claiming readiness.

### Exercise B — Interpret behavior rather than status (conceptual)

A new supplied greeting contract is `Workspace ready.` on stdout, empty stderr and status 0. The results are:

| Run | stdout | stderr | Status |
|---|---|---|---:|
| A | `Workspace ready.` | empty | 0 |
| B | `Ready?` | empty | 0 |
| C | empty | `Synthetic error` | 4 |
| D | `Workspace ready.` | `Unexpected warning` | 0 |

Classify each against the stated contract. If C is a deliberately designed negative control whose expected result is exactly that error and status, explain how its test can pass even though the greeting operation fails. No live output has been provided in this exercise.

### Exercise C — Rebuild independently (live)

In a different fresh authorized directory, recreate the original three supplied fixtures from Section 7. Do not copy either venv or reuse prior command output. From your approved base interpreter, create the first environment and a second one, verify distinct prefixes, compare source identity and execute all three programs in both environments. Capture stdout, stderr and status, using fresh output names. Write a short reconstruction README or private notes recording the exact OS/shell, approved base version, redacted interpreter paths, dependency policy, commands, expected outcomes and actual test decisions. Include at least one deliberately detected negative control. If the actual environment is unavailable, answer conceptually and mark execution-dependent evidence pending.

### Exercise D — Git and secret selection (live if available, otherwise conceptual)

Use a different synthetic local lab or the independent workspace in Exercise C only if it has not been initialized previously. With authorized Git, use the roadmap ignore rules, create a harmless fake `.env`, stage exactly the three fixture programs and `.gitignore`, inspect staged diff and verify the selected file list. Do not commit unless approved. Explain why adding `.env` to ignore rules after it has been committed is insufficient. If a simulated status record shows `.env` as staged, describe the immediate safe action without using a destructive command. For a paper-only route, clearly label every status as supplied or hypothetical.

### Exercise E — Evidence and reconstruction mismatch (conceptual)

Environment A and B both report `True` for prefix inequality and the same version. Their prefixes are different, but their base prefixes are `[BASE-A]` and `[BASE-B]`. All three tests match expectations in A; in B two match and one greeting differs. Calculate the selected contract-match fraction among all six executions. Can you accept the reconstruction? List two distinct hypotheses and checks, and explain why copying A to B or upgrading packages immediately is not a sound diagnosis.

### Exercise F — Missing tooling and scope (conceptual)

A learner has an approved interpreter, but pip is not bundled in an otherwise valid environment, Git is unavailable and the editor has no Python extension. The three supplied fixtures run correctly, and a second environment has not yet been created. Identify what is demonstrated, what is optional/unavailable, and what remains mandatory. A second learner has no approved interpreter and proposes using an unknown downloaded installer with administrator privileges. Describe the safe route for that learner and the effect on the readiness decision.

## 13. Practice answer guide

Read only after attempting the exercises. These are model interpretations, not actual learner results or a confidential assessment key.

**A.** The explicit local executable has the intended `[NEW]/.venv` prefix. The editor and explicit executable both have unequal prefixes, while the terminal command has equal base/active prefixes. Correct output can be obtained in more than one context; it does not demonstrate the required project selection or dependency isolation. Check actual executable and base relationship, configuration (`include-system-site-packages`), source identity and fresh reconstruction; any two of these are relevant, but all mandatory checks are needed for completion.

**B.** A meets all three conditions. B fails stdout despite status 0. C fails the greeting and deliberately reports an error. D fails the stated empty-stderr condition even though its greeting and numeric status match. If C's negative-control contract is the specified error and exit 4, C matches that test contract; it remains a failed greeting operation. Do not change the test to match an unexpected observation.

**C.** A valid submission has actual command/output records, two distinct prefixes with the intended base/version, the standard-library-only declaration, verified positive and negative outputs/statuses, and repeatable instructions. Any identity or required behavior discrepancy must be diagnosed and re-tested; copied output or hypothetical evidence is insufficient. There is no fixed absolute path or prescribed Python release in the exercise beyond the approved curriculum and local setup.

**D.** The four explicitly staged files are the three programs and `.gitignore`. Fake `.env` and generated environments remain untracked and ignored. An ignore pattern does not erase staged/tracked data or history; a real leaked credential must be reported and revoked/rotated through the owner. If `.env` is staged, stop before committing, inspect status and the affected scope privately, and follow the approved safe staging-recovery workflow from Module 18. Do not force-add or publish anything. If Git is unavailable, conceptual understanding can be reviewed but not claimed as actual Git execution.

**E.** M = 3 + 2 = 5; N = 6; M/N × 100 ≈ 83.33%. Reconstruction fails the same-base and behavior criteria even if the percentage looks high. Different base selection is supported by the reported prefixes; verify actual base executable, version/build and creation command. Source or working-directory mismatch is another hypothesis; inspect saved bytes and actual invocation. Other explanations remain possible. Rebuild from the approved base in a new path after identifying the issue, rather than copying generated artifacts or changing dependencies without evidence.

**F.** The first learner has demonstrated some runtime and behavior checks, provided actual evidence exists. Optional pip, Git and editor-extension checks are unavailable; no downloads are necessary to make them appear. Reconstruction, two distinct verified prefixes, documented identity and behavior comparison remain mandatory. The second learner must stop, consult Module 18 and obtain an approved trusted installation or authorized lab access. Paper explanation is useful but the live workspace gate stays pending. Do not override security controls to obtain a passing result.

## 14. Practical evidence and technical review

### 14.1 Evidence rules

Use the capstone's evidence classification from component 01: OBS for observed information, RUN for actual command execution, SUP for supplied diagnostic records, SYN for authored artificial cases, SIM for simulation, CALC for arithmetic, EST for estimates, EXP for expected results, REF for sourced specifications, and REV for reviewer-confirmed conclusions linked to evidence. A predicted table is not a RUN record. A copied example output, screenshot of a command without its result, or unverified editor label cannot establish actual execution. Do not label self-review as independent reviewer verification.

Record exact command and scope privately; redact private paths and account names in shared copies consistently using aliases like `[LAB-A]`, `[BASE]` and `[USER]`. Do not redact a diagnostic distinction out of existence: keep `.venv` and `.venv-check` visibly distinct and retain versions, status values and relevant outputs. No environment-variable dumps, real credentials, remote URLs, machine names, public IPs, SSH keys or tokens. Review both text and screenshots before sharing. If actual evidence is missing, say `pending` or `not observed`, not zero or success.

### 14.2 Evidence register template

The IDs below are suggested identifiers, not evidence of completion. Store actual artifacts in a private approved location and use separate redacted copies for review.

| ID | Required observation or artifact | Type | Actual result / status | Limitation / redaction |
|---|---|---|---|---|
| W-01 | Scope, permission, OS, shell, host/guest | OBS | ___ | ___ |
| W-02 | Approved base executable/version/prefix | RUN | ___ | ___ |
| W-03 | Source identity and dependency declaration | OBS / CALC / SYN as applicable | ___ | ___ |
| W-04 | First creation command, status and identity | RUN | ___ | ___ |
| W-05 | First configuration and optional pip state | OBS / RUN | ___ | ___ |
| W-06 | First positive output and status | RUN | ___ | ___ |
| W-07 | First wrong-output negative control | RUN | ___ | ___ |
| W-08 | First deliberate failure (stderr/status) | RUN | ___ | ___ |
| W-09 | Second creation command, status and identity | RUN | ___ | ___ |
| W-10 | Reconstruction and all repeated behavior checks | RUN | ___ | ___ |
| W-11 | Identity and behavior comparison | CALC / interpretation linked to RUN | ___ | ___ |
| W-12 | Git root, status, staged diff, path list if available | RUN | ___ | ___ |
| W-13 | Redaction and safe closure/cleanup | OBS / RUN | ___ | ___ |
| W-14 | Independent reconstruction notes and review | RUN / REV as applicable | ___ | ___ |

Each record should include date/time and timezone, tool version, working scope, exact procedure/input, expected result, actual result including status, interpretation, source artifact location, limitation and linked requirement. If a command did not launch, report that explicitly. If an optional step was unavailable, record the reason and conceptual alternative. Preserve failed attempts and corrections; don't overwrite them to make the report look successful.

### 14.3 Reproduction notes template

Create a small private Markdown note or README for the disposable workspace, not a new entry in the original curriculum tree. Fill in only verified observations.

```text
Purpose: Verify the supplied Stage 0 Python fixtures
Authorized environment: [OS / shell / host or guest / permission scope]
Base interpreter: [redacted executable path and actual version/build]
Source: [three filenames, identity/hash if recorded, revision if applicable]
Dependencies: standard-library-only; no third-party application dependencies
Creation route: [default venv or approved pip-free alternative]
First environment: [LAB]/.venv; actual prefix and base relationship
Reconstruction: [LAB]/.venv-check; actual prefix and base relationship
Commands: [exact verified platform commands, redacted consistently]
Expected: hello greeting/0; wrong output/0; failure stderr/3
Actual: [linked evidence IDs for each execution and stream]
Git: [available or unavailable; root/status/staged selection; optional commit]
Differences and limitations: [what is unknown or not tested]
Safety and privacy: [no real secrets, approved scope, safe closure]
Repeatability conclusion: [supported conclusion and remaining gaps]
```

The note should enable another authorized learner to repeat the procedure without assuming your private paths or relying on the generated venv. It is not a request to send someone your workspace, environment folder or raw diagnostics.

### 14.4 Review and technical defense

Ask a reviewer, where available, to select one identity record, one negative-control record and the reconstruction result. Explain how each supports its claim, and which claim it cannot establish. Demonstrate why a different prefix matters, why an exit code is not the same as behavior, and why a venv is not a sandbox. Reproduce one selected command or test in the authorized independent workspace without copying expected output. If a reviewer is unavailable, mark self-review as provisional. Review of the educational procedure by its author is not evidence of your actual execution.

## 15. Mastery verification and remediation

### 15.1 Mandatory formative checks for this lesson

The following checklist operationalizes the roadmap's intended workspace outcomes; it is not a new official scoring threshold. All core execution-dependent checks need actual evidence for the lesson's workspace capability to be demonstrated.

| Capability | Evidence required | Status |
|---|---|---|
| Safe scope | Approved local lab, no unrelated modifications, no credentials | ___ |
| Trusted base | Actual interpreter executable and version, intended base identified | ___ |
| First venv | Actual creation, correct environment prefix, base relationship and configuration | ___ |
| Positive control | Correct stdout, empty stderr, status 0 | ___ |
| Wrong-output detection | Actual `Unexpected`, status 0; rejected as greeting | ___ |
| Deliberate failure | Actual stderr and status 3; correctly classified | ___ |
| Fresh reconstruction | Independent `.venv-check` from same approved base, distinct prefix | ___ |
| Repeatable behavior | Repeated positive and negative results with same source | ___ |
| Dependency policy | Accurate standard-library-only declaration; pip status if available | ___ |
| Git awareness | Correct working tree/index/commit explanation and secret exclusion | ___ |
| Git inspection | Actual safe inspection if installed; otherwise limitation explicitly recorded | ___ |
| Reproduction notes | Commands, versions, evidence, expected/actual, limitations | ___ |
| Independent practice | Fresh workspace and actual results, not copied guided records | ___ |
| Technical defense | Explain selection mismatch, isolation limits and status/output difference | ___ |

Do not average away a failed critical identity, reconstruction, output or safety check. A valid pip-free environment can meet the no-dependency fixture objectives if approved; a missing interpreter cannot. A missing Git installation does not convert conceptual Git reasoning into execution evidence. Follow the actual applicable stage rules when available, and the capstone practical task P-G requirements later. This lesson is preparation, not a Stage 0 final practical score or stage-level certification.

### 15.2 Targeted remediation

| Gap | Revisit | New practice | Evidence for retest |
|---|---|---|---|
| Cannot identify actual interpreter | 11, 18/05 | Resolve approved base and a project executable | Actual paths, version, prefix comparison |
| Prefix is false or wrong project | 18/06, 18/15 | Recreate in a new authorized folder | Correct prefix and configuration, same base |
| Confuses package isolation with safety | 14, 15, 18/06 | Explain access boundary with a new hypothetical scenario | Correct mechanism and stop rule |
| Treats status zero as correct output | 05 in this module, 12, 18/14 | Re-run controlled wrong-output fixture | Actual stdout, status and rejection |
| Cannot reconstruct independently | 18/08, 18/13 | Rebuild from notes with same base, no copied venv | Two distinct environments and repeated results |
| Stages generated files or cannot explain ignore | 18/10, 18/12, 18/16 | Fresh local repository with fake files only | Status, staged diff, path selection |
| Tool access unavailable | 00, 18/04, 18/15 | Obtain approved access or use conceptual fallback | Actual execution when available; otherwise pending |
| Missing or private evidence | 14, this module 01 | Record minimal redacted evidence afresh | Correct type, scope, command, result, limitation |

For each failed criterion, identify the specific missing or incorrect evidence, review only the needed material, complete a new analogous task independently, and re-evaluate the same requirement. Preserve the prior attempt. Do not declare a successful retest merely because you can describe the correct answer.

### 15.3 Final self-check before moving on

You should be able to explain, without notes, how a shell selects an interpreter; why two venvs can have equal versions and different prefixes; why their packages may differ even with the same base; why activation is optional; why an environment must be reconstructed; how stdout, stderr and exit code jointly determine the fixture result; why `pip check` and Git status are limited; and how to protect secrets and distinguish observed from expected evidence. Then demonstrate the core checks independently in a new workspace. If blocked, document the exact limitation and remediation. The educational file being developed does not establish that you have passed the practical gate.

## 16. Connection to remaining capstone activities

Your verified workspace is used in Project 1's end-to-end system investigation, the portfolio in `10-capstone-evidence-portfolio-and-technical-review.md`, and the Stage 0 practical assessment, particularly the workspace verification task P-G. The incident and capacity projects use the same principles of known inputs, evidence, bounded conclusions and repeatability. Record any unresolved prerequisite or access issue for `13-stage-1-entry-criteria-and-remediation-plan.md`.

The immediate next curriculum stage is Linux Fundamentals (`02-Linux_Fundamentals/`), subject to the actual applicable stage policy and demonstrated mastery. A small verified Python workspace is useful preparation for later programming, data engineering, ML and AI engineering; it is not proof of independent programming proficiency or permission to bypass the Linux stage.
