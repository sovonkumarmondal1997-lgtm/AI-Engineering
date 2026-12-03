# Guided Laboratory 01 — Bootstrap and Verify a Clean Python Workspace

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `Labs/01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md`

## 1. Laboratory purpose and learning outcomes

You have completed the sixteen theoretical lessons. This laboratory brings their individual concepts together into one repeatable workflow. You will act as a new developer who has been given three very small Python programs and needs to establish a trustworthy local working environment before being assigned programming tasks.

The task is **not to write an application**. It is to demonstrate that you can identify the actual tools, prepare an isolated project, execute supplied code, distinguish program behavior from process status, maintain a local history, protect private information, recover a known mistake, and reproduce the workspace from instructions. You will explain why each check matters instead of treating a successful command as proof of everything.

By the end you should be able to:

- Reconcile the editor folder, shell working directory and Git repository root.
- Identify a supported, approved base Python and the environment-specific executable; verify isolation and pip association.
- Run the three supplied fixtures, capture their separate standard streams and exit statuses, and evaluate their output contracts.
- Distinguish formatting, linting, debugging and behavioral verification; demonstrate available approved tools or explicitly record their absence.
- Establish reviewed local Git history, verify synthetic sensitive-file exclusions, and explain the limitations of ignore rules.
- Demonstrate a safe file-specific recovery with an independently verified backup, preserving the baseline commit and other files.
- Rebuild a fresh dependency-free environment and verify equivalent required behavior without copying generated state.
- Explain Git remotes and SSH trust boundaries; optionally demonstrate local Git exchange and uv lock/sync using separate authorized locations.
- Produce a sanitized evidence report and evaluate the twelve health gates without overstating readiness.

**Estimated study time:** 3–4 hours for the core, excluding time needed to resolve missing tools or authorization. Take additional time for explanation, evidence and optional tasks. Completion depends on evidence, not time spent.

### 1.1 Curriculum dependencies

Read [Laboratory orientation](README.md) and complete Lessons 01–16 before starting. In particular, Lessons 04–08 establish interpreter identity, virtual environments and package management; Lessons 10–12 establish Git state and secret protection; Lessons 13–14 establish documentation and output verification; Lessons 15–16 establish health gates and safe recovery. Review the relevant lesson if you cannot explain a command. The next independent lab will require you to reconstruct the workflow without relying on a step-by-step answer.

The project and formal mastery assessment remain separate. Completing this guided exercise does not certify Stage 0 completion or Stage 1 entry. Module 19 and applicable downstream gates still apply. Stage 1 is `02-Linux_Fundamentals/`; formal Python programming follows later in the separate programming discipline.

### 1.2 Mental model of the integrated workflow

```text
Approved software and private practice directory
                    |
          editor saves supplied files
                    |
          shell in intended project root
                    |
        verified base Python creates .venv
                    |
      .venv Python ---- pip inventory/check
                    |
       executes provided script (OS process)
                    |
        stdout / stderr / exit status
                    |
         compare with expected contract
                    |
         record sanitized observations

 Project files --> Git working tree --> index --> local commit
                         |               |             |
                    scoped edit       unstage       baseline
                         |               |             |
                  verified external backup --> scoped restore

 README + same approved inputs --> new environment --> replay
                    |
          H01–H12 verification and handoff
```

The arrows describe responsibilities, not a claim that Git runs Python or that the editor automatically controls every shell. The virtual environment isolates Python package locations by default, not permissions or security boundaries. A local commit is not a backup or an upload. A lock is not proof of identical behavior on every machine.

## 2. Before starting: access, resources and safety

Use the entry contract from `Labs/README.md`. Select Track A (full approved local tools), B (approved editor and terminal alternative), or C (conceptual only because practical access is missing). Track D adds optional uv and/or live GitHub capability to an appropriate local track. It does not replace the core.

| Resource | Required for local core | Verification or alternative |
|---|---|---|
| Authorized computer and private directory | Yes | Obtain permission; no production systems or existing work repositories |
| Approved text editor | Yes | VS Code if already available, otherwise an approved plain-text editor |
| Approved base Python | Yes | A supported CPython version compatible with your platform; actual executable and prefixes checked |
| `venv` and pip | Yes | Create a fresh environment and verify bundled pip; no global pip installation |
| Git | Yes | Version supporting `restore` and `init --initial-branch` (2.28+ for the latter); use approved version |
| PowerShell or Bash/zsh | Yes, one track | Choose the actual shell, not merely the OS; WSL uses its Linux tools |
| Formatter/linter/debugger | If available | Approved installed tools only; built-in pdb is a local debugger alternative |
| uv | Optional | Existing approved version supporting offline lock and sync |
| GitHub account, SSH client, network | Optional | Separately authorized; no account or network required for local simulation |
| Storage and quota | Yes | Measure available space before creation; reserve room for two venvs and optional copies |

Do not purchase a GPU, subscription, cloud instance or paid editor for this exercise. Use a compatible existing interpreter first. If a required tool is missing, use the authorized official distribution or approved package channel described in Lessons 03–04 and the lab orientation; stop pending authorization rather than changing system settings. Do not bypass managed Python restrictions, execution policy, Workspace Trust, endpoint protection, signing policies or Git hooks. No third-party package download is needed for the core.

**Stop immediately** if a directory is unexpected or nonempty, an inherited setting redirects tools outside the lab, a tool resolves to an unknown executable, a real credential or personal data appears, access is denied, disk space is insufficient, or an unexpected network/security prompt occurs. Record the issue without exposing sensitive values. Do not improvise privileged or destructive fixes.

### 2.1 How to use commands in this laboratory

- Each code block identifies its shell or file format. Copy only the contents of the applicable block, one command at a time, after reading its purpose and expected outcome.
- The Bash/zsh blocks assume the verified base is available as `python3`. The PowerShell blocks use `py` only if its installed runtime has been verified; otherwise substitute the approved `python` command or explicit approved executable consistently for base commands. Never invoke a Windows install manager before checking installed runtimes, because it may offer or initiate a download. If using an explicit path containing spaces, quote it; PowerShell invokes a quoted executable with `&`.
- Do not execute examples marked illustrative or placeholders. Record actual results separately from expectations. For a nonzero test, inspect the immediate exit status; do not assume every nonzero status is an unexpected error. Do not use a script configured to abort on every nonzero status for these interactive exercises.
- Commands with `--` before filenames separate options from path arguments. All write operations are limited to known synthetic files, environments, repositories, backups and optional isolated cache state.
- If using an activated environment, close or deactivate that shell before base-interpreter verification. Use a fresh ordinary authorized shell rather than editing machine-wide settings. For the core, direct venv executable invocation is sufficient.

### 2.2 Evidence method

Keep exact working paths locally to avoid mistakes, but redact identifying components in anything shared. Use the following evidence classes consistently:

| Class | Meaning |
|---|---|
| OBSERVED | You actually performed or inspected the operation, with time, scope and tool version |
| EXPECTED | Prediction or documented intended result, not yet observed |
| ILLUSTRATIVE | Invented explanatory example |
| SUPPLIED | Fixture or diagnostic scenario provided in this lesson |
| PENDING | Operation not performed or evidence unavailable |

For each step, record: date/time, step ID, tool/version, redacted location, command/action, prediction, observation, interpretation, evidence class, gate status, next action. Never paste private keys, real tokens, full environment dumps or sensitive diffs into evidence or an AI assistant. Capture only information needed for a specific claim. Store raw evidence outside repositories; review and redact before sharing. A screenshot is optional and does not prove an operation happened unless it actually shows the relevant observation.

## 3. Guided laboratory — ten-step procedure

### Step 1 — Establish and verify the workspace

**Objective:** Create a clean, authorized project root and verify tools and boundaries before writing any files.

#### 1A. Create the practice locations

Using your file manager, create a new private parent `module18-practice` in the authorized learning workspace. Do not use your home directory itself, a shared/synced folder, existing repository, or a production machine. If orientation already created the parent, inspect it and reuse only the designated empty guided directory; do not overwrite prior attempts. Reserve the independent directory for the next lab. Create `evidence-private` outside the repository. Open `module18-guided` via File > Open Folder in your approved editor; verify the actual location. Leave unknown workspace content restricted. Only trust the new folder after verifying that it contains solely your approved fixtures.

Initial target layout (after the files in 1C are created):

```text
module18-practice/
├── module18-guided/
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   ├── README.md
│   ├── .gitignore
│   ├── .env.example
│   └── .env
├── module18-independent/    # reserved; do not populate now
└── evidence-private/        # private, outside repositories
```

Only the six non-secret starter files are intended for the first commit. The `.env` file contains a fictional marker and must stay untracked. Do not create optional sibling locations until the corresponding step. This is a practice structure, not a change to the educational module tree.

#### 1B. Preflight before creating the fixtures

Open a new terminal in the guided root. Inspect the platform, architecture, location, hidden entries and available storage. Use the orientation's platform-specific checks. These example commands are read-only; they do not create directories or install tools.

Bash/zsh:

```bash
uname -s
uname -m
pwd
ls -a
df -h .
command -v python3
command -v git
```

PowerShell:

```powershell
Get-Location
Get-ChildItem -Force
[System.Runtime.InteropServices.RuntimeInformation]::OSDescription
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
Get-PSDrive -PSProvider FileSystem
Get-Command py -All
Get-Command git -All
```

If `py` is absent, inspect `Get-Command python -All`. OS architecture is not necessarily the selected runtime architecture. `df -h .` reports filesystem space, not all user-specific quotas; PowerShell drive information also does not establish a quota. Use applicable authorized quota checks if necessary. `ls -a` includes dot-prefixed entries; `Get-ChildItem -Force` includes normally hidden entries. `Get-Command` and `command -v` report command resolution, not trustworthiness. Stop if the actual location or tool is unexpected. If the directory has anything other than normal directory markers before file creation, stop and inspect; choose a new empty approved location rather than deleting files.

Once the approved base command is known and installed (including Windows launcher checks from Lesson 04), inspect:

Bash/zsh:

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python3 -m venv --help
git --version
```

PowerShell (verified `py` only):

```powershell
py --version
py -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
py -m venv --help
git --version
```

For a normal base interpreter, the two prefixes are equal. If not, identify the real approved base before proceeding. The help command confirms module availability, not successful environment creation. Record exact local base executable and version; use this same runtime throughout. Do not assume the newest Python is required. Check that Git supports the options used below; if unavailable, obtain an approved compatible version or mark pending.

Before any Git operation, check for inherited routing settings using the orientation. In Bash/zsh:

```bash
printf 'GIT_DIR=%s\n' "${GIT_DIR:+set}"
printf 'GIT_WORK_TREE=%s\n' "${GIT_WORK_TREE:+set}"
printf 'GIT_INDEX_FILE=%s\n' "${GIT_INDEX_FILE:+set}"
git rev-parse --show-toplevel
echo $?
```

PowerShell:

```powershell
Test-Path Env:GIT_DIR
Test-Path Env:GIT_WORK_TREE
Test-Path Env:GIT_INDEX_FILE
git rev-parse --show-toplevel
$LASTEXITCODE
```

If routing entries are present, stop before running the Git command. These are targeted checks, not a complete audit; unusual object directories, config, Git discovery overrides or inaccessible ancestors also require investigation. Verify the parent is outside a repository. The expected `rev-parse` result in the new directory is a not-a-repository error with nonzero status. A returned parent root means you must choose another location. Other failures do not prove the directory is safe. Inspect the actual path and ancestors; never initialize over existing work.

#### 1C. Create the supplied files

Create these files using the approved editor, after completing preflight. Save as plain text with the exact names, including leading dots. Verify Windows has not appended `.txt`. Use UTF-8; for these simple fixtures LF is convenient, but ordinary CRLF is acceptable for Python source. Git may normalize line endings according to configuration; use semantic comparison for committed text and exact byte comparison for backups of the same saved file.

`hello.py`:

```python
print("Hello, Module 18!")
```

`failure.py`:

```python
import sys
print("Synthetic failure", file=sys.stderr)
raise SystemExit(3)
```

`wrong.py`:

```python
print("Goodbye")
```

`README.md` initially:

```markdown
# Module 18 workspace

Purpose: practice

Dependency-free supplied programs. See environment and run instructions below.
```

`.gitignore`:

```gitignore
.venv/
.venv-rebuild/
__pycache__/
*.pyc
.env
.env.*
!.env.example
evidence/private/
```

`.env.example` (a value-free template):

```text
DUMMY=
```

`.env` (fictional marker only, NOT a real credential):

```text
DUMMY=NOT_A_SECRET
```

The ignore file covers generated environment directories, Python cache artifacts, local environment-style configuration and an example private-evidence directory. The negated rule makes the template eligible under these rules, not automatically safe. The actual private evidence folder is outside the repository; ignoring it inside a repo is not a substitute for separation. Git does not automatically load `.env`; none of the supplied programs reads that file. Do not use real tokens anywhere.

Inspect `pwd`/`Get-Location` and `ls -a`/`Get-ChildItem -Force` again. Compare the saved filenames and content with the supplied fixtures. Confirm that `.venv`, `.venv-rebuild` and `.git` do not exist yet. Keep raw observations in the private evidence directory, not in the repo.

**Evidence checkpoint E01:** authorization, approved tool versions and base executable, intended root, storage observation, repository discovery result, exact fixture names. **Expected:** H01/H02 preliminary evidence collected; Git root verification still pending initialization. Explain why a version string alone cannot establish executable identity.

### Step 2 — Create and verify an isolated Python environment

**Objective:** Build a project-specific environment with the verified base, without changing the OS-managed Python or installing third-party dependencies.

For an offline-capable core, disable pip’s optional version check in this dedicated lab shell before using pip: Bash/zsh `export PIP_DISABLE_PIP_VERSION_CHECK=1`; PowerShell `$env:PIP_DISABLE_PIP_VERSION_CHECK = "1"`. Repeat this session-only setting in any fresh lab shell used for reconstruction; close the shell afterward. This prevents pip’s version check, not every possible network operation. Do not run installation or upgrade commands.

Check that `.venv` does not exist. The following command creates an environment directory, configuration, executable/link or copy, and normally bundled pip; it does not create a security sandbox. Do not run it into an existing environment. A normal `venv` does not need a network download to bootstrap pip when the distribution provides `ensurepip`.

Bash/zsh:

```bash
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
```

PowerShell:

```powershell
py -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
```

Run the creation command first and stop if it fails. The other commands are inspections. `-m venv` runs the environment-creation module; `-m pip` runs pip in the interpreter you explicitly named. `-c` executes the supplied inspection statement. The prefix comparison should print `True`; verify that `sys.prefix` and `sys.executable` identify the intended `.venv` (an executable may be a symlink). The version should match the selected base. `pip --version` should show a location inside that environment; `pip list` may include bundled tools; `pip check` should report no broken declared requirements and exit zero in a healthy dependency-free environment. A missing pip/venv component is a blocker, not permission to install globally. Obtain an approved distro-specific venv component if required; no security bypass or system interpreter replacement.

Inspect `.venv/pyvenv.cfg` in the editor without changing it. Locate the base reference and `include-system-site-packages` setting (normally `false`). On Unix-like systems the executable lives under `bin`; Windows uses `Scripts`. The standard library can be shared with the base and the environment has its own default package location. Newer Python versions may generate extra files, including ignore rules; do not assume an identical directory inventory across versions.

In VS Code, if the approved Python extension is available, use **Python: Select Interpreter** and choose this environment. Compare the selected path with the terminal result. A new terminal may activate the environment, depending on settings; explicitly check instead of assuming. Track B: use the approved editor and direct shell invocation; record VS Code-specific observations pending. Avoid unreviewed workspace configuration or installing an extension just for this lab.

Activation is optional. To demonstrate it in Bash/zsh, use `source .venv/bin/activate`, then `command -v python`, `python -c "import sys; print(sys.executable)"`, and `deactivate` in that same shell. In PowerShell, use `.\.venv\Scripts\Activate.ps1` only if permitted, then inspect `Get-Command python` and the runtime path, and `deactivate`. If blocked by policy, skip activation and use the direct executable. Do not change execution policy. Activation changes the current shell's command lookup; it neither changes every editor nor prevents untrusted code from accessing your files.

**Evidence checkpoint E02:** base/venv version and prefixes, executable location, pip association, package inventory, dependency check and editor alignment where available. **Expected:** H03–H05 supported by observed results. Explain why a normal venv can have the same Python version as the base and a different package directory.

### Step 3 — Execute the supplied programs and interpret the evidence

**Objective:** Distinguish stdout, stderr and process-reported exit status from correctness. Predict the result of each fixture before executing.

| Fixture | EXPECTED stdout | EXPECTED stderr | EXPECTED exit | Interpretation |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Positive output contract passes |
| `failure.py` | Empty | `Synthetic failure` | 3 | Intentional failure contract passes |
| `wrong.py` | `Goodbye` | Empty | 0 | Execution reports success, Hello World output contract fails |

`print` writes a line (normally to stdout); `file=sys.stderr` directs the second program's message to the error stream; `raise SystemExit(3)` terminates it with the supplied status. `wrong.py` is a deliberate negative example, not a malfunctioning interpreter. None of these programs requires independent code writing or external dependencies.

Bash/zsh (capture immediately after each invocation):

```bash
./.venv/bin/python hello.py
echo $?
./.venv/bin/python failure.py
echo $?
./.venv/bin/python wrong.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

The status is associated with the preceding native command. In Bash, running another command before inspecting `$?` replaces the relevant status. In PowerShell `$LASTEXITCODE` is not the same as the Boolean `$?`; a failed executable launch may not give a useful fresh native status. Verify the interpreter actually started. Do not treat the final status of a whole block as all three program outcomes.

#### 3A. Separate stream capture

The terminal may display both streams together. To obtain actual separate-stream evidence, create a new empty subfolder `guided-streams` inside the sibling `evidence-private` using the file manager. Verify it and all six target filenames do not exist before executing the following commands. If repeating, create a differently named fresh subfolder and adjust the paths intentionally. Redirection can overwrite existing files; these commands are only for new evidence destinations in the verified sibling directory. Run in the guided root.

Bash/zsh:

```bash
./.venv/bin/python hello.py > ../evidence-private/guided-streams/hello.stdout.txt 2> ../evidence-private/guided-streams/hello.stderr.txt
hello_status=$?
printf '%s\n' "$hello_status"
./.venv/bin/python failure.py > ../evidence-private/guided-streams/failure.stdout.txt 2> ../evidence-private/guided-streams/failure.stderr.txt
failure_status=$?
printf '%s\n' "$failure_status"
./.venv/bin/python wrong.py > ../evidence-private/guided-streams/wrong.stdout.txt 2> ../evidence-private/guided-streams/wrong.stderr.txt
wrong_status=$?
printf '%s\n' "$wrong_status"
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py > ..\evidence-private\guided-streams\hello.stdout.txt 2> ..\evidence-private\guided-streams\hello.stderr.txt
$helloStatus = $LASTEXITCODE
$helloStatus
& .\.venv\Scripts\python.exe failure.py > ..\evidence-private\guided-streams\failure.stdout.txt 2> ..\evidence-private\guided-streams\failure.stderr.txt
$failureStatus = $LASTEXITCODE
$failureStatus
& .\.venv\Scripts\python.exe wrong.py > ..\evidence-private\guided-streams\wrong.stdout.txt 2> ..\evidence-private\guided-streams\wrong.stderr.txt
$wrongStatus = $LASTEXITCODE
$wrongStatus
```

`>` directs standard output to the named file and `2>` directs the error stream separately. Shell versions can differ in encoding, newline and native stderr handling; compare logical text and absence of messages, not raw byte equivalence across shells. Use the approved editor to inspect each new file. If redirection or a shell error changes behavior, investigate and report rather than manufacturing the expected output. Keep the recorded numeric statuses with the matching filenames. No output on the terminal during capture is expected; it does not prove an empty stream.

| Program | Actual stdout | Actual stderr | Actual status | Contract evaluation | Evidence location (private) |
|---|---|---|---|---|---|
| hello | | | | | |
| failure | | | | | |
| wrong | | | | | |

**Evidence checkpoint E03:** actual observed results of all three, separate streams where practical, correct interpretation. **Expected:** H06 passes only if all three expected cases are observed and the intentionally wrong output is recognized. A zero exit status by itself is insufficient.

### Step 4 — Inspect quality tools safely

**Objective:** Distinguish a layout change, a static diagnostic and runtime inspection. Keep the quality fixture outside the core repo so it cannot accidentally enter the first commit. In the private parent create an empty sibling `module18-quality` and a file `quality_demo.py` in it. This is an additional disposable exercise location, not a curriculum file. Save only the following supplied five-line program (no leading blank line):

```python
def demo():
    message="Hello"
    unused = 1
    print(message)
demo()
```

The function groups the three statements; the final line calls it. The variable `unused` has a value but is not subsequently read in this example. No independent programming is required. From the **guided root**, invoke the verified environment on the sibling fixture:

```bash
./.venv/bin/python ../module18-quality/quality_demo.py
echo $?
```

```powershell
& .\.venv\Scripts\python.exe ..\module18-quality\quality_demo.py
$LASTEXITCODE
```

Expected `Hello`, status 0. Copy the original to a new private backup before any formatting. If an approved formatter is already available, use its preview or format only a disposable copy of this file, inspect the differences, then run the copy with the same interpreter. An illustrative formatted version is:

```python
def demo():
    message = "Hello"
    unused = 1
    print(message)


demo()
```

This supplied example is not claimed as output of any particular formatter. It demonstrates whitespace changes while the observed simple program result should remain the same. If an approved linter is available, inspect its diagnostics (for example it may flag the unused local variable, depending on enabled rules). Record tool, version, settings/rule, actual observation. Do not automatically fix or install tools. An absent warning is not proof of correctness.

If approved VS Code debugger support is available, open the quality folder, select the guided environment explicitly, set a breakpoint at line 4 (`print(message)` in the original), run **Python Debugger: Debug Python File**, verify the paused location, inspect `message` and `unused`, step over and continue. Do not create unreviewed debug configurations, attach to other processes or expose real variables. Ensure the quality file and interpreter are the ones you intended; restore the original editor context afterward. If GUI debugging is unavailable, the built-in Python debugger is a safe alternative on the synthetic program:

Bash/zsh, from guided root:

```bash
./.venv/bin/python -m pdb ../module18-quality/quality_demo.py
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe -m pdb ..\module18-quality\quality_demo.py
```

At the `(Pdb)` prompt, not at the shell, enter these commands one at a time for the original five-line file:

```text
break 4
continue
p message
p unused
where
next
continue
quit
```

Expected: pause at print, `message` is `'Hello'`, `unused` is `1`, and the stack identifies the function. `next` executes the current line while stepping within the frame, printing `Hello`. On completion the CLI debugger may restart the program; quit at the next prompt without running it again. If the source line numbering differs, inspect `list` and set a breakpoint on the actual print line before proceeding. If your approved environment has unexpected debugger initialization or policy restrictions, stop and record pending. Debugger output and exit status are not the same contract as a plain interpreter run. Re-run the plain script for behavioral evidence.

**Evidence checkpoint E04:** original/copy comparison, actual diagnostic or pending, actual debugger observation or pending, and plain output. Explain which tool helps with layout, unused variables and incorrect runtime values. If unavailable, use supplied examples for conceptual practice only. The core Git baseline remains untouched.

### Step 5 — Establish local history safely

**Objective:** Initialize the intended repo, prevent accidental inclusion of generated or private files, document the program, and commit exactly the reviewed files.

Return to `module18-guided` in your editor and terminal. Verify current location, Git routing settings, and that repository discovery still gives the expected not-a-repository error. Check the six intended files and ignored synthetic `.env`; do not create a repo at the private parent. Use Git 2.28+ and confirm `restore` availability. These commands apply to both shell tracks, run individually:

```bash
git init --initial-branch=main
git rev-parse --show-toplevel
git branch --show-current
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git check-ignore -v -- .env
git status --ignored --short
git ls-files -- .env
```

`init` creates `.git` metadata, `--initial-branch=main` selects the unborn branch name, and `rev-parse` reports the repository root (compare exactly with the guided root). The local configuration records a fictional author identity for a private practice repo only. It does not configure authentication or change global identity. Verify with `git config --local --get user.name` and `git config --local --get user.email`; do not use these synthetic values for real work attribution. Inherited Git configuration, signing, filters or hooks can affect behavior; if an unexpected policy or command executes, stop and seek authorized help instead of disabling it.

`git check-ignore -v -- .env` should identify an excluding pattern. `git status --ignored --short` should show ignored paths with `!!`, possibly collapsing directories. `git ls-files -- .env` should be empty, because the index does not contain it. Check `.env.example` with `git check-ignore -- .env.example` (expected nonzero if not ignored in this context; interpret the actual result). Do not infer safety from the pattern alone. The ignore rules do not remove previously tracked secrets or erase history. A real exposure requires stopping sharing, notifying the owner and promptly revoking/rotating the credential through the approved procedure.

#### 5A. Write a reproducible README before staging

Replace the **initial lab README only** in the editor with a concise document based on the following model. Keep `Purpose: practice` unchanged for Step 6. The sample below uses both tracks; fill the version/platform placeholder with your actual observations, and replace `python3`/`py` with the verified base command if needed. Remove unused platform instructions or explicitly mark them untested. Keep exact private paths in the private evidence, not in the commit. A reviewer will have the three supplied files, `.gitignore` and template from the repository or provided fixtures; the dummy `.env` is recreated locally only.

````markdown
# Module 18 workspace

Purpose: practice

## Scope and prerequisites

Dependency-free supplied Python programs. Approved local Python with venv and pip,
Git, and an editor. Use a new private folder outside existing repositories for the
initial setup. Base runtime and shell tested: [fill actual version/platform].
No third-party package or live remote account required.

## Reconstruct

Place the supplied hello.py, failure.py, wrong.py, .gitignore, and .env.example
beside this README. Create a local .env containing only DUMMY=NOT_A_SECRET if
performing the ignore exercise. Never put real credentials in this lab.
Verify the current folder, installed base Python and its executable first.
Do not reuse or copy an existing .venv. Use the applicable shell only.

Bash/zsh:

```bash
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
./.venv/bin/python hello.py
echo $?
./.venv/bin/python failure.py
echo $?
./.venv/bin/python wrong.py
echo $?
```

PowerShell (verified installed py runtime):

```powershell
py -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

Expected stdout/stderr/status:
- hello.py: Hello, Module 18! / empty / 0.
- failure.py: empty / Synthetic failure / 3 (intentional).
- wrong.py: Goodbye / empty / 0 (fails the Hello World output contract).

## Verify and troubleshoot

Expect a venv prefix difference of True and pip located in that venv. Inspect
both streams independently in new private evidence files if needed. If a path,
version, package check or program contract differs, stop and investigate the
actual root and interpreter. Do not change system Python or execution policy.
If the folder is a clone, verify its existing Git root; do not initialize again.
For a new local repository, use the authorized lab initialization procedure.

## Limitations

This verifies a minimal dependency-free workflow only. Actual tested environment,
observations, recovery proof and pending checks are recorded separately in a
private evidence report. A lockfile or successful exit alone cannot establish
cross-platform compatibility, program correctness or security.
````

Read the sample as documentation, not a command to paste all at once. Replace the test record placeholder only with actual evidence. A future reviewer must be able to reproduce the programs from tracked files and instructions; record any remaining assumptions. Preserve the initial purpose line for the recovery exercise. Do not put machine-specific raw logs, credentials or absolute personal paths into the README.

#### 5B. Stage only approved files and inspect the index

```bash
git add -- hello.py failure.py wrong.py README.md .gitignore .env.example
git diff --staged
git status --short
git ls-files
git ls-files -- .env
```

`git add` records the current saved version of the six named files in the index. `git diff --staged` compares index with HEAD (the empty tree before the first commit). Verify every line of staged content and the exact inventory. Expected six tracked paths; `.env`, environments, private evidence and quality fixture are absent. Stop if anything unexpected appears. Do not use `git add .`, force-add, or a commit option that stages other changes. A file eligible for staging is not automatically safe. If a real secret appears, do not copy or display it further; stop and use the authorized response process.

Only after review:

```bash
git commit -m "Add starter workspace"
git log -1 --oneline
git rev-parse HEAD
git status --short
git diff
git diff --staged
git ls-files
```

A normal commit records the staged snapshot. Record the full commit ID privately as your baseline and a redacted or non-sensitive identifier in the evidence summary. Expect both diffs empty and no non-ignored changes; a clean status is not proof that there are no ignored files, secrets, or external state. If a commit fails due to identity, signing, hooks, permissions or policy, resolve appropriately; never bypass controls. No network push is made here.

**Evidence checkpoint E05:** exact root and branch, ignore results, six tracked paths, reviewed diff, commit ID, clean intended state. **Expected:** H07/H08 supported. Explain why a local commit is neither a remote transfer nor a backup.

### Step 6 — Demonstrate selective change recovery

**Objective:** Demonstrate the difference between removing a change from the index and discarding a saved working-tree modification. Preserve unique work before any restore.

Only perform this on the synthetic `README.md` in the disposable guided repo. First confirm the original commit exists, the current HEAD matches the recorded baseline, the repo root is correct, both diffs are empty and no unrelated modifications are present. Do not use this procedure on unknown or real work. In the editor, change exactly `Purpose: practice` to `Purpose: experiment`, save, and inspect:

```bash
git status --short
git diff -- README.md
git diff --staged -- README.md
```

Expected ` M README.md` (a leading space then M); the unstaged diff shows just the purpose change, and staged diff is empty. If both columns are modified (`MM`) or a different path appears, stop; do not assume a simple restore is safe. Lesson 16 explains why index and working-tree versions may both contain unique work.

#### 6A. Make and verify a new private backup

Use the file manager to copy the saved README into `../evidence-private/README-before-restore.md`, a new filename outside the repository. Do not overwrite an older backup. Open the copy and verify it contains `Purpose: experiment` and all intended content. Ensure both files are saved and remain unchanged during verification. Verify exact bytes using the supplied read-only Python statement from the guided root:

Bash/zsh:

```bash
./.venv/bin/python -c "from pathlib import Path; print(Path('README.md').read_bytes() == Path('../evidence-private/README-before-restore.md').read_bytes())"
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe -c "from pathlib import Path; print(Path('README.md').read_bytes() == Path('../evidence-private/README-before-restore.md').read_bytes())"
```

Expected `True`. This compares current saved bytes, not the identity of the files or their future durability; it does not compare unsaved editor buffers. If either path is missing, unexpected or comparison false, stop. This is a scoped practice copy, not a complete backup strategy. A patch alone may not retain untracked, binary or unstaged content. Keep the backup separate and private.

#### 6B. Stage and selectively unstage

```bash
git add -- README.md
git status --short
git diff --staged -- README.md
git diff -- README.md
git restore --staged -- README.md
git status --short
git diff --staged -- README.md
git diff -- README.md
```

Run each operation after inspecting the preceding state. After staging, expected `M  README.md` with staged purpose change and empty unstaged diff. With the baseline HEAD verified, `git restore --staged -- README.md` replaces that index entry from HEAD without changing the saved working file. After unstaging, expect ` M README.md`, empty staged diff and the same unstaged purpose change. Open the actual file and verify `Purpose: experiment` remains. Repeat the exact backup comparison above; expect `True`. The command can discard unique staged content if staged and working versions differ; this lab deliberately uses only a known single edit.

#### 6C. Decision gate before working-tree restore

Check all of the following immediately before restoration:

- The intended root and recorded HEAD match; the target is the known tracked synthetic file.
- Both full diffs were reviewed and only the known README edit remains unstaged; no staged changes exist.
- The saved working file and new private copy match exactly; the copy is outside the repo.
- There are no unsaved or concurrent edits, unknown paths or real information.
- You explicitly intend to discard this particular synthetic working-tree edit and retain the backup.

If any condition fails, stop and record H09 pending/remediate. If all conditions hold and you choose to proceed:

```bash
git restore -- README.md
git diff -- README.md
git diff --staged -- README.md
git status --short
git rev-parse HEAD
```

The plain file-scoped restore copies index content to the working tree. It discards the known unstaged edit; there is no general undo for uncommitted changes. Verify `Purpose: practice` in the saved README, `Purpose: experiment` in the external backup, empty full diffs and unchanged HEAD. Inspect other tracked files to confirm they remain the supplied versions. For the core leave the original baseline restored. If you choose to reapply a desired change later, use the backup manually after review and document a new intended state; do not silently alter the baseline. Never use repository-wide destructive operations, force pushes or history rewriting for this lab.

| State | EXPECTED working README | EXPECTED index | EXPECTED HEAD | Actual status/diff observation |
|---|---|---|---|---|
| Baseline | practice | practice | practice | |
| Modified | experiment | practice | practice | |
| Staged | experiment | experiment | practice | |
| Unstaged | experiment | practice | practice | |
| Restored | practice | practice | practice | |

The backup retains `experiment` after the restoration. Record its local path, verification outcome and final contents (synthetic line only). If you do not authorize the restore, preserve the edit and record that the practical restoration gate remains pending. Do not mark recovery complete solely because unstaging worked.

**Evidence checkpoint E06:** baseline ID before/after, both diffs at each state, verified copy, saved edit after unstaging, deliberate restore result, backup retention and preservation of other files. **Expected:** H09 supported. Explain how `git diff`, `git diff --staged`, unstaging and restore relate to the three states.

### Step 7 — Reproduce the dependency-free workspace

**Objective:** Recreate the environment from approved inputs instead of copying `.venv`. Compare actual behavior, not just filenames.

Return to the guided root and verify the baseline remains restored. Use a fresh terminal without an active virtual environment; recheck the approved base version and prefixes. Verify `.venv-rebuild` does not exist and sufficient storage remains. Do not copy `.venv`, change its configuration or delete it to make this exercise work.

Bash/zsh:

```bash
python3 -m venv .venv-rebuild
./.venv-rebuild/bin/python --version
./.venv-rebuild/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv-rebuild/bin/python -m pip --version
./.venv-rebuild/bin/python -m pip list
./.venv-rebuild/bin/python -m pip check
./.venv-rebuild/bin/python hello.py
echo $?
./.venv-rebuild/bin/python failure.py
echo $?
./.venv-rebuild/bin/python wrong.py
echo $?
```

PowerShell:

```powershell
py -m venv .venv-rebuild
& .\.venv-rebuild\Scripts\python.exe --version
& .\.venv-rebuild\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv-rebuild\Scripts\python.exe -m pip --version
& .\.venv-rebuild\Scripts\python.exe -m pip list
& .\.venv-rebuild\Scripts\python.exe -m pip check
& .\.venv-rebuild\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv-rebuild\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv-rebuild\Scripts\python.exe wrong.py
$LASTEXITCODE
```

Verify separate environment paths, matching selected base version, expected prefix difference, pip in the new environment, and no broken declared requirements. Use a new `rebuild-streams` directory in `evidence-private` for separate stream capture as in Step 3A, substituting `.venv-rebuild` for `.venv` and `rebuild-streams` for `guided-streams`. Do not overwrite earlier evidence. Compare the three contracts with Step 3 and the documented expectations. Check `git check-ignore -v -- .venv-rebuild/` and `git status --short` in the guided repository to establish that rebuilding did not introduce a tracked environment.

| Input or result | Original `.venv` observation | Fresh `.venv-rebuild` observation | Interpretation |
|---|---|---|---|
| Base interpreter/version | | | Same intended base |
| Environment executable/prefix | | | Distinct environment paths |
| pip version/location | | | Actual association checked |
| Installed distribution inventory | | | Compare rather than assume identical |
| `pip check` | | | Dependency consistency only |
| hello stdout/stderr/status | | | Matching contract |
| failure stdout/stderr/status | | | Matching intentional failure |
| wrong stdout/stderr/status | | | Matching semantic mismatch |
| Git intended state | | | Generated environments excluded |

If versions or inventories differ, document why before making a claim of reproducibility. A matching output in two environments on the same machine does not establish identical behavior across machines or for arbitrary third-party packages. A freeze output is an installed-state report, not a complete portable lock. You can inspect `-m pip freeze` in each environment without writing a requirements file or downloading packages; bundled tools may be omitted by default. The environment is recreated from a verified base and the absence of external application dependencies, not from a copied venv.

For stronger reconstruction, use the tracked files in a separate fresh clone (Step 8) and follow the README in that clone. Do not copy `.venv`, `.git` metadata manually, or raw evidence. The independent lab and final project will require a fresh workspace rather than merely a second environment in the original folder.

**Evidence checkpoint E07:** base identity, separate environment paths, package inventories, all three output contracts and Git exclusions. **Expected:** H10 supported for a minimal dependency-free rebuild. Document what has not been established.

### Step 8 — Optional local remote simulation (no internet or GitHub required)

**Objective:** Observe Git exchange using a local bare repository, and distinguish this from live network authentication. This is optional for the core lab; the underlying concepts remain required.

A bare repository stores Git objects and references without a normal checked-out working tree. A remote is a configured destination/source, not automatically GitHub. A local path can be used for Git exchange without an SSH server. `push` transfers eligible objects and updates remote references; `fetch` obtains refs and objects without integrating them into your checked-out files; `clone` creates a new repository and normally checks out the default branch. Local clone may optimize copying/linking objects; it is not evidence of network transport.

Preflight: verify the guided root, restored baseline, branch `main`, no configured remote, and sibling target names `module18-remote.git` and `module18-clone` absent. Confirm inherited Git configuration does not rewrite the local path to a network URL, redirect repository paths, or invoke unexpected commands. If a destination or policy is uncertain, skip. Do not use a real remote URL. Run the following in either shell from `module18-guided`, one command at a time:

```bash
git branch --show-current
git remote -v
git init --bare --initial-branch=main ../module18-remote.git
git remote add origin ../module18-remote.git
git remote -v
git remote get-url --all origin
git remote get-url --push --all origin
```

Confirm the effective fetch and push destination lists each contain only the intended local sibling repository before continuing. `--bare` creates repository metadata at the named directory rather than a normal project tree; `remote add` records the name `origin` and its URL in the current repository configuration. `origin` is a convention, not a reserved server. If the initial branch or path is wrong, stop and reconcile; never force push.

```bash
git push -u origin main
git fetch origin
git clone ../module18-remote.git ../module18-clone
git log -1 --oneline
git rev-parse HEAD
git -C ../module18-remote.git rev-parse refs/heads/main
git -C ../module18-clone rev-parse HEAD
git -C ../module18-clone ls-files
```

`-u` establishes upstream tracking on a successful push; `-C` runs Git as though it were started in the specified directory. These relative paths resolve from the verified guided root. Compare full commit IDs, not just abbreviated display. Expect all three IDs equal, the clone containing six tracked files, and no `.env`, original `.venv`, `.venv-rebuild` or private evidence. Check the clone in the file manager; do not manually copy ignored files into it unless a later exercise requires a new synthetic fixture. In the clone, verify the root and use its README to create a fresh environment if performing the stronger replay. Do not run `git init` again. Return to the guided root explicitly before any further command. The clone's remote configuration may refer to an absolute local source path; redact paths in shared evidence.

```text
Guided repo main ---- push ----> local bare repo main
       |                              |
       +------- fetch <---------------+
                                      |
                                    clone
                                      v
                              separate working tree
```

A successful exchange proves local Git behavior for these fixtures, not SSH host identity, GitHub access, authentication or repository permissions on a server. Record optional local remote evidence separately. Do not classify a local clone as a live GitHub observation.

#### Optional actual GitHub/SSH awareness (separate explicit authorization)

The core lab never requires credentials or a connection to GitHub. If separately authorized and appropriate for your device, use the official current GitHub SSH setup instructions and Lesson 11 for your actual OS. The following is a decision workflow, not a mandatory install or key-generation sequence:

1. Confirm the account, device and network use are authorized; verify that the SSH client is installed and approved. Do not use another person's account or keys. Inspect existing key filenames only, not private key contents. Never overwrite an existing key.
2. If a new key is approved and necessary, use the official platform-specific key-generation procedure, choose a new unique path and protect the private key with a passphrase where supported. Follow approved agent procedures; do not use agent forwarding for the lab. Do not paste a private key into any chat, file in a repository, or terminal transcript.
3. Register only the public user key with the authorized account. The server host key is a different key: it identifies the server, not the account. Compare the presented server fingerprint with the current official GitHub fingerprint list through an independently trusted source before accepting it. Do not bypass host verification or ignore a mismatch; escalate it.
4. If the above requirements are met and the live connection itself is authorized, `ssh -T git@github.com` requests authentication without allocating a pseudo-terminal. GitHub can report successful authentication and no shell access while exiting with status 1. Inspect the documented success message and account identity, not just numeric status. Redact identifiers. If the client or permission is missing, do not run the command; mark pending.
5. Authentication does not establish permission to push a repository or branch. Repository authorization and organizational policies are separate. No real push, public repository, security-setting change, or account operation is required in this exercise.

Record conceptual explanation separately from actual live evidence. Do not store real keys or tokens in the workspace. Optional live verification remains PENDING if not performed.

**Evidence checkpoint E08 (optional):** local remote destination, commit equivalence, clone inventory, and clear distinction from SSH. Separately record live SSH as observed, pending or not attempted. Explain private user key versus public user key versus host key.

### Step 9 — Optional uv project and lockfile demonstration

**Objective:** Compare a declared dependency set with a tool-produced lock and synchronized environment. Keep this separate from the pip-managed core; do not install uv to satisfy the core.

Use an existing approved uv version supporting the commands. In the file manager create a new empty sibling `module18-uv` outside existing repositories and unrelated uv workspaces. Verify the root, absence of `.venv`, `uv.lock` and unexpected project/config files in relevant ancestors, and storage availability. Open a fresh ordinary shell without an activated environment. Inspect `uv --version`, `uv help lock`, and `uv help sync`. Check for environment/config settings that redirect the project environment, Python installations, or cache; in particular `UV_PROJECT_ENVIRONMENT` must not point to another environment. If configuration is uncertain, skip rather than modifying managed settings. Use a new private cache directory named `uv-cache` under `evidence-private` if permitted; it is disposable tool state outside the repository. Do not delete existing caches. Use only the approved base interpreter selected earlier (Python >=3.10 for this optional example).

Create `pyproject.toml` in the new uv folder using the editor:

```toml
[project]
name = "module18-demo"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[tool.uv]
package = false
```

`[project]` declares the project name, version, permitted Python versions and dependencies. Here there are no application dependencies. `[tool.uv] package = false` tells uv not to treat the project itself as a package to install. This is a dependency-free illustration, not a package-publishing tutorial. The Python floor is a constraint, not a claim that all future releases or platforms will be compatible. Copy only the supplied `hello.py` text into this new project using the editor. Do not copy the pip-managed environment.

Use the actual absolute path of the verified base executable. In the following blocks `VERIFIED_BASE_PATH` is an illustrative placeholder: replace it with your actual local path before executing any uv command; quote paths. Do not paste the placeholder literally. The `--offline` flag prohibits network access, and `UV_PYTHON_DOWNLOADS=never` prevents automatic Python downloads in the supported version. `UV_CACHE_DIR` directs cache state to the new private directory. Verify each flag in your installed tool help. If a flag or required artifact is unavailable, mark pending; do not remove the offline safeguards to make the example succeed.

Bash/zsh (run from the new `module18-uv` root):

```bash
export UV_PYTHON_DOWNLOADS=never
export UV_CACHE_DIR=../evidence-private/uv-cache
uv lock --offline --python "VERIFIED_BASE_PATH"
```

PowerShell (run from the new `module18-uv` root):

```powershell
$env:UV_PYTHON_DOWNLOADS = "never"
$env:UV_CACHE_DIR = "../evidence-private/uv-cache"
uv lock --offline --python "VERIFIED_BASE_PATH"
```

Inspect the generated `uv.lock` in the editor. If no lock is produced or an unexpected download is requested, stop. The lock records resolution data in uv's own format; exact fields may vary by uv version. Do not hand-write a lockfile. Before proceeding, use the file manager to copy it to a new private file `../evidence-private/uv-lock-before-sync.toml`, verify the copy, and do not overwrite an earlier backup. Verify the project has no external application dependencies. A lock can contain URLs or sensitive local paths in other projects; never share such information without review.

Both shells, after substitution of the verified path:

```bash
uv lock --check --offline --python "VERIFIED_BASE_PATH"
uv sync --locked --offline --python "VERIFIED_BASE_PATH"
```

The check verifies that an existing lock is current for the project inputs. `--locked` requires a current lock rather than allowing automatic update; `sync` reconciles the environment with the lock, possibly removing extraneous packages. This is why the experiment is kept in a separate new project. Stop if the target environment is not the intended new `.venv`. These commands need not install pip into the uv-created environment, and pip presence is not a requirement of this optional project. Record the actual tool and selected interpreter. Verify the environment directly:

Bash/zsh:

```bash
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -c "from pathlib import Path; print(Path('uv.lock').read_bytes() == Path('../evidence-private/uv-lock-before-sync.toml').read_bytes())"
./.venv/bin/python hello.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -c "from pathlib import Path; print(Path('uv.lock').read_bytes() == Path('../evidence-private/uv-lock-before-sync.toml').read_bytes())"
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

Expected prefix difference and unchanged lock comparison `True`, expected Hello World output and status 0. Close the dedicated lab shell when finished; do not persist temporary environment settings. Return explicitly to the guided workspace for the final health check.

| Artifact | Purpose | What it does not establish |
|---|---|---|
| `pyproject.toml` | Declared project requirements | Actual installed state or final selected versions |
| `uv.lock` | Tool-specific resolved dependency record | Guaranteed behavior on every platform |
| `pip freeze` output | Snapshot of installed distribution versions, with tool-specific omissions | Complete portable resolution and artifact guarantees |
| `.venv/` | Generated local runtime environment | Portable source artifact or security sandbox |

**Evidence checkpoint E09 (optional):** uv version, approved path, declaration, generated lock, freshness and sync observations, comparison result, direct interpreter identity and execution result. If skipped, record PENDING/not attempted and explain these artifact distinctions using the supplied example. Do not substitute optional uv evidence for the core pip checks.

### Step 10 — Repeat the workspace health check and prepare evidence

**Objective:** Integrate the observations into the H01–H12 readiness framework used in Lessons 15–16 and `Labs/README.md`. Reinspect rather than relying on earlier state.

Return to the guided root. Confirm authorized location, editor folder and interpreter selection where available, base and environment versions, and the repository root. Repeat the direct interpreter and pip checks from Step 2, all three program contracts from Step 3, both Git diffs, intended branch, commit ID, tracked inventory and synthetic ignore checks. Inspect the restored README and private backup again; compare the saved backup with its recorded contents and baseline ID. Do not repeat a restore unnecessarily. Recheck the distinct rebuild environment using Step 7. If a change is intentional, document it; unexpected changes require investigation. The optional local remote may add local Git configuration and references but should not alter the core working-tree baseline. A clean working tree does not mean there are no ignored files or local configuration changes.

Suggested read-only Git summary from the verified guided root:

```bash
git rev-parse --show-toplevel
git branch --show-current
git rev-parse HEAD
git log -1 --oneline
git status --short
git diff
git diff --staged
git ls-files
git ls-files -- .env
git check-ignore -v -- .env
git status --ignored --short
```

Do not export raw diffs if real or unexpected information appears. Check intended contents locally; preserve evidence securely and stop if necessary. Repeat actual stream capture in fresh private filenames if earlier evidence no longer reflects the current state. If a gate fails, identify the smallest safe correction, repeat the relevant test and then repeat the integrated review.

| Gate | Required evidence for local core | Your status/evidence ID |
|---|---|---|
| H01 — Authority and provenance | Approved scope, versions, architecture, authorization, no unsafe operations | |
| H02 — Project root | Editor/file manager, shell and initialized Git root reconciled | |
| H03 — Interpreter identity | Approved base and actual venv identity, editor selection where available | |
| H04 — Isolation | Prefix difference, intended executable and pip in venv | |
| H05 — Dependencies | No external application dependencies, inventory and successful pip check; explain declaration vs lock | |
| H06 — Execution | All three actual stdout/stderr/status contracts with correct interpretation | |
| H07 — Repository | Exact approved paths, reviewed staged content, commit, both diffs and intended state | |
| H08 — Secrets | Synthetic `.env` excluded and not tracked, template reviewed, no real credentials | |
| H09 — Recovery | Known baseline, both diffs, verified external backup, unstaging preserves edit, scoped restore verified | |
| H10 — Reproduction | Newly created environment with documented inputs and equivalent required behavior | |
| H11 — Documentation | Reconstructable README, notes and sanitized evidence with limitations | |
| H12 — Limitations | Correct evidence classification; separate optional/pending features and next action | |

Use the established statuses:

- **PASS** — required understanding and applicable actual evidence satisfy the gate for this scope.
- **REMEDIATE** — observed deficiency with a safe correction and reassessment path.
- **PENDING** — required tool, permission, capability or actual evidence is unavailable.
- **STOP** — safety breach or unacceptable risk; obtain appropriate resolution before proceeding.

Optional uv/GitHub/live editor capabilities must be recorded separately, not treated as observed simply because a local simulation passed. Track B can demonstrate equivalent core behavior with an approved editor and shell, marking VS Code-specific checks pending. Track C can demonstrate conceptual understanding but not local practical readiness. A gate with missing mandatory evidence remains pending, regardless of how many other gates pass. No alternative point score is introduced here; the project rubric is separate.

**Evidence checkpoint E10:** completed gate table, post-recovery/rebuild checks, documented blockers and next authorized action. A successful guided exercise is preparation for independent practice, not a certificate of programming or stage readiness.

## 4. Evidence portfolio and submission template

Keep this portfolio in `evidence-private`, not inside the Git repository. The exact filenames below are suggested for practice only. Do not overwrite previous evidence. Keep the backup until the exercise and review are complete; cleanup only with authorization and after preserving necessary work.

```text
module18-practice/
├── module18-guided/
│   ├── .git/                 # generated local history
│   ├── .gitignore
│   ├── .env                  # synthetic, ignored
│   ├── .env.example          # reviewed template
│   ├── .venv/                # generated, ignored
│   ├── .venv-rebuild/        # generated, ignored
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   └── README.md
├── module18-independent/     # reserved for next lab
├── module18-quality/         # separate quality fixture, if performed
├── evidence-private/
│   ├── guided-streams/
│   ├── rebuild-streams/
│   ├── README-before-restore.md
│   ├── observations.md       # private raw observations
│   └── guided-summary.md     # sanitized summary after review
├── module18-remote.git/       # optional
├── module18-clone/            # optional
└── module18-uv/               # optional
```

Optional lock backup and cache also stay in the private evidence area. Share only a sanitized summary; do not publish the private directory, raw logs, paths, or actual credential values. An exact commit ID is useful for a local synthetic repository but assess privacy before sharing. Do not include the educational source material as though it were actual execution evidence.

### 4.1 Observation record (one per significant check)

| Field | Learner entry |
|---|---|
| Step/evidence ID and time | |
| Authorized scope/access track | |
| OS, architecture, shell, tool and version | |
| Redacted project location | |
| Command or action performed | |
| Expected result and reason | |
| Actual result (sanitized) | |
| Evidence class | |
| Interpretation and limitation | |
| Gate status and next action | |

Illustrative entry: E03/failure; EXPECTED stderr `Synthetic failure`, status 3; observation PENDING until actually run; interpretation: a nonzero status can be the required negative-test outcome. This example is not an observation. Do not copy it as a result.

### 4.2 Minimum guided-lab deliverables

| Artifact | Acceptance for guided practice |
|---|---|
| Local starter workspace | Six explicitly reviewed tracked files; generated environments and dummy `.env` excluded |
| Tool and scope inventory | Actual versions, approved root, base interpreter and limitations |
| Runtime evidence | Venv and pip association; dependency check; three output/status contracts |
| Git evidence | Baseline ID, both diffs, tracked file inventory, ignore proof |
| Recovery evidence | External verified copy, stage/unstage proof, restore and unchanged baseline |
| Rebuild evidence | Independently created second environment, comparison and interpretation |
| Documentation | Reconstructable README and structured learning notes |
| Health summary | All H01–H12 statuses with evidence IDs and next actions |
| Optional exercises | Separate observed or pending status; no implication of live SSH from local exchange |

Keep the independent workspace untouched. The next lab will test whether you can apply the same concepts with less guidance, not just reproduce this evidence report.

## 5. Evidence-based troubleshooting and stop decisions

| Symptom | First evidence to inspect | Safe next action | Avoid |
|---|---|---|---|
| Editor and shell show different folders | Saved path, current directory | Reopen intended folder/new terminal | Moving system directories |
| `python3` or `py` unavailable | Actual shell, command lookup, approved installed runtimes | Use verified explicit base or authorized installation | Random scripts or automatic downloads |
| Base prefix differs unexpectedly | Executable and both prefixes | Fresh ordinary shell, explicit base | Global PATH or Python replacement |
| venv creation fails | Error, storage, venv availability | Approved distribution component or pending | Global pip, admin bypass |
| Activation denied | Policy and direct venv executable | Direct invocation | Weakening execution policy |
| pip points outside venv | `sys.executable`, prefix, pip version | Use explicit environment `-m pip` | Installing arbitrary dependencies |
| `pip check` fails | Declared requirements and actual package inventory | Investigate approved environment provenance | Force installation |
| Script not found | cwd, actual saved filename/extension | Correct location or exact filename | Running unrelated files |
| Expected status 3 but observed 0 | Immediate status capture, actual script | Re-run supplied file with immediate capture | Changing fixture to match guess |
| Output wrong with status zero | Compare output contract, exact script | Identify semantic mismatch | Declaring success from exit alone |
| Formatter/linter unavailable | Approved tool inventory | Supplied conceptual comparison, pending live check | Unapproved extensions or packages |
| Git reports parent repository | Actual returned root and ancestor markers | Choose new authorized empty folder | Initializing over existing work |
| `.env` unexpectedly tracked | Index inventory and scope | Stop, inspect safely, follow authorized remediation | Assuming ignore erases history |
| Unexpected staged content | Both diffs, file inventory | Stop and preserve work before any action | Broad staging or blind restore |
| Backup comparison false | Saved files, actual copy paths | Make new verified copy and recheck | Discarding before verification |
| Commit fails | Actual error, policy and local identity | Resolve via approved guidance | Disabling hooks/signing controls |
| Remote destination unexpected | Effective fetch/push URLs and root | Stop before transfer | Force push or bypassing policies |
| SSH host mismatch | Trusted current fingerprint guidance | Stop and escalate | Disabling host checks |
| uv offline resolution fails | Tool version, verified interpreter, cache and project scope | Record pending, use conceptual example | Removing offline protection |
| Rebuild differs from original | Version, inputs, package inventory and output | Document difference and isolate cause | Claiming universal reproducibility |

For every failure: observe → formulate a plausible explanation → identify the smallest authorized check → make a scoped correction if appropriate → verify → document. Do not modify actual evidence to match the expected result. A real credential exposure, unauthorized modification or loss of unique work is a STOP condition, not an ordinary learner mistake to conceal.

### 5.1 End-of-session resource management

Close optional dedicated shells and stop debugging. Deactivate only if activated. Leave the original and rebuild environments, baseline repository, private backup and evidence available until reviewed; never delete an unknown directory to save space. If permitted to clean up after assessment, inspect the exact disposable paths, preserve required evidence and use the approved file-manager procedure. Do not delete parent folders containing other projects, alter system Python, remove existing keys, clear global caches, or perform repository-wide destructive commands. Document what was retained or removed. Optional local remote and uv cache consume storage; skip them if quotas are tight. No cloud or paid resource is necessary.

## 6. Knowledge review and mastery verification

Attempt these checks without copying the answers. Explain your reasoning and use actual evidence for the practical questions.

1. Why are the editor folder, shell cwd and Git root three independent observations?
2. How can the base and venv report the same version but be different runtime environments?
3. Why is `python -m pip` through the direct environment executable preferable to an unverified `pip` command?
4. What does a normal venv isolate, and what does it not isolate?
5. Why does the deliberate failure fixture count as a successful negative test?
6. Why does the wrong-output fixture not pass the Hello World contract?
7. What can a formatter, linter and debugger each establish, and what can none of them establish alone?
8. Why are `.env.example` eligibility and `.env` exclusion distinct from credential safety?
9. What are the source and destination of `git restore --staged -- README.md` and `git restore -- README.md` in this lab?
10. Why is a verified external backup required even if the repository has a commit?
11. What does a matching rebuild demonstrate, and what remains unverified?
12. Does a successful local bare remote push establish GitHub SSH authentication? Identify the three key roles and the separate authorization check.
13. What distinguishes a dependency declaration, a freeze snapshot and a lock?
14. Why can a completed guided lab still leave practical or optional gates pending? Which curriculum steps remain?

**Answer guide (after attempting):**

1. Editor context, process working directory and Git discovery are separate mechanisms; compare actual paths.
2. They may share the same base version but have different executable paths, prefixes and package locations.
3. It binds pip execution to the selected Python; a bare command may resolve to another environment.
4. Default Python package locations and dependency state; it does not enforce filesystem, network, OS user or security isolation.
5. Its specified stderr and status 3 match the negative-test contract.
6. It returns 0 but prints `Goodbye` instead of the required line; process status is not semantic correctness.
7. Formatting addresses layout, linting configured static findings, debugging observed runtime state; none alone establishes all program behavior or safety.
8. Ignore rules affect eligible untracked paths; a template can still contain a secret, and tracked secrets remain tracked and may persist in history.
9. Unstaging copies HEAD to the index; plain restore copies index to working tree, which discards the known unstaged edit.
10. A commit does not contain every uncommitted edit; a verified copy preserves the unique saved version before discard.
11. The documented minimal behavior can be repeated with fresh environment inputs on the tested platform; arbitrary packages, portability, broader correctness and security remain unproven.
12. No. The public user key may be registered, the private user key stays protected, and the server host key verifies server identity; repository/branch authorization is separate from authentication.
13. A declaration states allowed/requested inputs, freeze reports installed state, a lock records a tool-specific resolution.
14. Missing access or observations cannot be converted into practical evidence. Independent lab, project and mastery assessment, Module 19 capstone and applicable Stage 1 entry requirements remain.

### 6.1 Completion decision

Complete the guided lab only when you can explain the workflow and supply the required local evidence for the core scope. If you used Track C, record conceptual practice and pending practical gates. If an optional tool is unavailable, explain the concept and report its actual status separately. If you cannot reproduce the core checks without blindly copying, revisit the relevant theoretical lesson, repeat the smallest failed task safely and complete the integrated review again. Do not assign unconditional readiness on the basis of a checklist alone.

Before advancing, prepare a private learning note containing one misconception corrected, one actual observation, one limitation and one question for independent practice. Retain the original baseline and backup. The next file is `02-independent-practice-and-evidence.md`; it uses a fresh workspace and new evidence, not copied generated state.
