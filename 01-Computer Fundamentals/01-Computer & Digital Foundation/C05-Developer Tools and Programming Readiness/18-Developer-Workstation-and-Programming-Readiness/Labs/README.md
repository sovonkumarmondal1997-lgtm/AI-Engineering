# Module 18 — Laboratory orientation and practical setup contract

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `Labs/README.md`

## 1. Purpose and learning outcomes

Read this document before beginning either laboratory. It establishes the conditions under which the practical work may be performed, how to prepare the workspace, what tools are necessary, what evidence to retain, and when to stop. It is a setup contract, not the integrated guided laboratory itself.

You have studied developer tooling in Lessons 01–16. The laboratory phase now connects those concepts into a single workflow: organize files, identify a runtime, isolate dependencies, execute provided programs, record evidence, version safe files, recover a known change, and reconstruct the environment. You are not expected to design an application, write an independent algorithm or deploy a service.

After completing the orientation and the two laboratories, you should be able to:

- Establish a private, authorized and correctly identified project location.
- Choose a compatible editor, shell, base Python interpreter and Git installation without unnecessary system changes.
- Create and verify a project-specific virtual environment and inspect its package state.
- Explain dependency declarations and lockfiles, and reconstruct a minimal environment without copying an existing environment.
- Run the provided Python programs and distinguish standard output, standard error, exit status and behavioral correctness.
- Create a local repository, review both staged and unstaged changes, exclude synthetic sensitive files and recover a known edit safely.
- Document the process in a reproducible README, keep structured learning notes, and classify evidence honestly.
- Distinguish local Git transport simulation from live GitHub/SSH authentication and distinguish conceptual exercises from actual practical capabilities.
- Repeat the workspace health check from Lesson 15 after applying Lesson 16 and identify remaining blockers before project assessment.

Completion of this orientation alone does not establish any of those practical capabilities. Complete the actual demonstrations and record the results in the designated laboratories.

## 2. Laboratory structure and learning sequence

The original module structure contains the following laboratory files (the displayed order is the original tree, not the study order):

```text
Labs/
├── 01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

Study them in this order:

| Order | File | Responsibility | Expected output |
|---|---|---|---|
| 1 | `Labs/README.md` | Readiness, safety, environment preparation and evidence contract | Completed preflight record and selected access track |
| 2 | `Labs/01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md` | Guided end-to-end practice using supplied fixtures | Verified local workspace, Git baseline, recovery and reconstruction evidence |
| 3 | `Labs/02-independent-practice-and-evidence.md` | Reconstruct the workflow in a fresh directory using your own reasoning | Independent evidence, troubleshooting record and repeat health check |

After these laboratories, follow the module's project phase (`Projects/README.md`, `Projects/project-acceptance-criteria.md`, and `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md`) and remaining formative assessment and mastery files. Read the acceptance criteria before implementing the project. The practice and project locations must be separate.

The learning progression is:

```text
Lessons 01–16
       |
       v
Authorization + compatibility + preflight (this file)
       |
       v
Guided laboratory --> reviewed observations and corrections
       |
       v
Independent laboratory --> independently collected evidence
       |
       v
Project brief + acceptance criteria --> new project workspace
       |
       v
Module review and mastery verification
       |
       v
Module 19 integrated capstone --> applicable Stage 1 entry criteria
```

Stage 1 is Linux Fundamentals (`02-Linux_Fundamentals/`), not the later Python Programming & DSA discipline. A healthy Python workspace does not permit skipping the integrated capstone, other prerequisites, or required assessments. Neither does completing the laboratory grant permission to administer a remote server or production environment.

## 3. Prerequisites and entry diagnostic

Review your own notes and demonstrations from the theoretical lessons. The laboratory assumes the foundational concepts below, not independent programming experience.

| Knowledge area | Review before practice | Explain or predict without copying |
|---|---|---|
| Editor, terminal and project structure | Lessons 01–03 | Which component saves source, which interprets a shell command, and which folder is active? |
| Interpreter and command resolution | Lessons 04–05 | Why can two commands reporting the same Python version use different environments? |
| Environment and packages | Lessons 06–08 | Why is activation optional? Why is a lock different from an installed-state snapshot? |
| Quality tooling | Lesson 09 | Which tool changes layout, reports static diagnostics, or examines a running process? |
| Local and remote Git | Lessons 10–11 | What is staged? What is committed? Does a local commit upload anything? Which key verifies the server? |
| Credential protection | Lesson 12 | Why does an ignore rule not erase a previously committed credential? |
| Documentation | Lesson 13 | Could someone rebuild the workspace from its README alone? |
| Execution | Lesson 14 | Can a program return zero and still produce incorrect output? |
| Health and handoff | Lesson 15 | Which observations demonstrate health and which only suggest it? |
| Recovery | Lesson 16 | Does unstaging discard a working edit? What safeguards precede file restoration? |

Upstream foundations include operating systems and processes, filesystems, terminals and shells, runtime behavior, networking, security, privacy, and evidence-based troubleshooting. Review the relevant earlier material if you cannot explain paths, processes, shell status, permissions, or the distinction between an application and its runtime.

**Entry decision:** if knowledge is incomplete, revisit the relevant lesson and attempt its mastery check. If an actual tool or permission is missing, use the access track below instead of trying an unauthorized workaround. A conceptual diagnostic pass does not substitute for practical performance. Do not treat your previous lesson results as automatically valid in a different directory, shell or interpreter.

## 4. Access tracks and tool requirements

### 4.1 Select the appropriate track

| Track | Conditions | Authorized work | Limitations and status |
|---|---|---|---|
| A — Full local workspace | Approved editor with required capabilities, base Python with `venv` and pip support, Git, writable private location | Complete local core, actual editor checks, both labs and the later project | Record optional tools separately; no live network needed |
| B — Restricted but Python and Git available | Approved plain editor and separate terminal; Python, venv, pip and Git available; installation restricted | Complete equivalent local editing, execution, versioning, recovery and rebuild | Mark VS Code-specific live operations PENDING; do not claim a specific GUI capability from equivalent plain-editor practice |
| C — Missing Python or Git / read-only device | Required local execution or write capability unavailable | Study diagrams, supplied outputs and Git state tables on paper or another permitted medium; predict results | Actual setup, execution, repository, recovery and recreation evidence remains PENDING; partially available tools may support separate observed checks |
| D — Optional uv/GitHub | Already available approved uv and/or separately authorized GitHub account and SSH capability | Optional separate offline uv exercise and, if explicitly authorized, live remote authentication | Supplements A or B; not a substitute for core local evidence; record each separately |

Track C can be a productive learning path without changing a restricted computer. Record the specific missing capability and the smallest authorized next action. A device owner, administrator or mentor may provide an approved environment later; the learner must not bypass the restriction.

### 4.2 Inventory required resources

| Resource | Minimum functional requirement | Verification or limitation |
|---|---|---|
| Computer | Authorized Windows, Linux or macOS workstation or existing approved equivalent | Identify OS and architecture; no GPU required |
| Storage | Enough free space for supplied files, repositories, multiple independent venvs, and small evidence files | Measure available space at intended location; follow local quotas; no fixed universal minimum |
| Memory and CPU | Can run the selected editor, shell, Python and Git comfortably | Use an approved plain editor if resources are constrained |
| Editor | Existing approved VS Code or plain-text editor | Verify saving a file in the intended directory; no unknown extension required |
| Shell | PowerShell on Windows or Bash/zsh on Unix-like systems for provided command tracks | Identify actual shell; Windows Terminal is a terminal application, not a shell |
| Python | Existing compatible, supported base interpreter with standard-library `venv` functionality | Verify actual version and executable; avoid choosing a version merely because it is latest |
| pip | Available inside newly created venv for required dependency inspection | Verify using the venv executable in the lab; no package download required |
| Git | Compatible approved Git with `git restore` and the lab's `git init --initial-branch` option (Git 2.28 or newer for the latter) | Check version and command availability; do not upgrade without authorization |
| Optional quality tools | Existing approved formatter, linter and debugger, or built-in `pdb` for a compatible Python | Live tool checks recorded separately; supplied comparisons support conceptual learning only |
| Optional uv | Existing approved version with applicable offline and lock options | Inspect version and help before use; no automatic tool installation |
| Optional SSH | Approved client, verified host identity and separately authorized account | Not necessary for local bare repository simulation |

**Cost and resource contract:** no paid software, subscription, cloud account, GPU, new VM, WSL setup, or administrator access is required for the intended core. Python and Git setup may require approval or a different approved environment if tools are missing. Do not spend money or consume organizational computing resources without permission. Do not run multiple large workloads just to measure readiness.

### 4.3 Platform and trusted installation decisions

Prefer reusing approved installed tools. If something is missing, first revisit Lesson 04 or the relevant earlier tool lesson, check release-specific compatibility and approved distribution sources, and obtain permission. An employer or school may require its own managed package channel. The following links are practical download entry points only; do not download automatically:

- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads
- VS Code: https://code.visualstudio.com/

| Environment | Setup considerations |
|---|---|
| Windows | Identify x64, ARM64 or other supported architecture and PowerShell version. Python install manager, legacy launcher and application aliases are distinct. An invocation may prompt for or automatically obtain a runtime if none is installed; verify an existing approved runtime before launching. Use its explicit executable if ambiguous. Do not weaken execution policy to activate a venv. |
| Linux | Prefer distro-approved Python and Git; `venv` or bundled pip support may require an approved distro package. Do not replace a system-managed interpreter, use `sudo pip`, or override externally-managed protections. |
| macOS | Verify installed architecture and approved Python source. Some command-line tool invocations can prompt to install developer tools; stop if not authorized. Bash or zsh syntax may differ from PowerShell. |
| Existing approved WSL | Treat Linux inside WSL as a separate OS runtime context. Keep its Python, Git and venv consistent with that context; do not execute Windows venv binaries inside Linux or vice versa. |

Record product, source/channel, version, architecture, authorization and any publisher-provided integrity result. A familiar publisher or signed distribution does not establish that every extension or dependency is harmless. Do not bypass warnings or use untrusted installer scripts. No install is required solely to satisfy this orientation if approved alternatives exist.

## 5. Authorization, scope and safety boundaries

### 5.1 Define the authorized practice scope

Before any write, identify who owns the device, who grants permission, which folder you may use, which tools are approved, whether local execution and Git commits are allowed, and whether network access is allowed. Use a private learner-owned directory within the approved learning workspace from Module 00. Do not use the home directory itself, an existing repository, a shared or synchronized folder, a system directory, a production environment, or another person's files.

Only these bounded writes are within the lab design:

- Creating new synthetic project files and documentation.
- Creating fresh project-local virtual environments with approved Python.
- Initializing a new local Git repository and setting its local identity.
- Creating an optional local bare repository and a fresh local clone.
- Creating private copies of known synthetic edits and evidence.
- Creating optional isolated uv project state in a separate location.

These are permissions to request and verify, not authority to write on any machine. Keep normal user privileges. Never modify global Git identity, shell startup files, system PATH, registry, OS security settings, system-managed Python, or a production service for the exercises. Do not copy private evidence into public repositories or synchronized folders. Do not turn off antivirus, Workspace Trust, signature checks, Git hooks, required signing, SSH host checking or endpoint security.

### 5.2 Stop conditions

| Observation | Required response |
|---|---|
| Permission denied, policy block or security prompt | Stop the affected operation; ask the environment owner for approved guidance. Do not elevate privileges or bypass controls. |
| Unknown tool, file, repository or executable | Stop and identify provenance and ownership; do not execute or delete it. |
| Target resolves outside intended practice folder | Stop and re-identify location; choose a verified new folder. |
| Directory unexpectedly belongs to a parent repository | Choose another authorized location; never remove the existing repository metadata. |
| Available disk space becomes low, quota exceeded, or device becomes unstable | Stop writes and record the blocker; seek approved capacity or cleanup guidance. |
| Unexpected network connection, download, extension execution or installer prompt | Stop; do not authorize it merely to complete a lab. |
| Secret, private key, token or sensitive data appears in a diff or log | Stop sharing; protect the evidence, notify the owner and follow authorized credential revocation/rotation and incident procedures. |
| Unexpected staged changes or unverified backup during recovery | Stop before restoration; preserve work and re-evaluate the state. |

A virtual environment isolates dependencies, not malicious code or OS permissions. Workspace Trust restricts certain automatic editor features but is not a complete security sandbox. Local Git history is not an independent backup. Ignoring a path is not encryption and does not remove earlier commits. Apply all boundaries together.

## 6. Workspace layout and preflight procedures

### 6.1 Create an isolated practice area

The following is a **learner practice layout**, not a modification of the original educational project tree. Use a file manager or approved editor to create `module18-practice` as a new directory inside your authorized learning area. Create fresh `module18-guided` and `module18-independent` child directories. Create `module18-project` later, before the project phase. Create a sibling private evidence location outside all practice repositories. Do not create the optional remote, clone or uv project until instructed in the guided lab.

```text
<approved learning area>/
└── module18-practice/
    ├── module18-guided/           # initially empty; guided lab only
    ├── module18-independent/      # initially empty; independent lab only
    ├── evidence-private/          # private records and verified backups
    ├── module18-project/          # create later for the assessed project
    ├── module18-remote.git/       # optional, create later
    ├── module18-clone/            # optional, create later
    └── module18-uv/               # optional, create later
```

Angle brackets describe the approved location; they are not a literal command or required directory name. Never reuse an existing path just because its name matches. A linked folder, junction, mounted share or synchronized directory may lead elsewhere: inspect its actual destination and owner before use. If uncertain, choose a different known local directory. Each practice repository must remain a sibling, not a nested repository inside another exercise.

Later the guided workspace will contain `hello.py`, `failure.py`, `wrong.py`, `README.md`, `.gitignore`, `.env.example` and a harmless ignored `.env`, plus generated `.venv/`, `.venv-rebuild/` and `.git/`. Do not pre-create these files now; the next laboratory supplies their exact contents and sequence. If using an optional quality-tool fixture, keep it separate or review it explicitly before tracking it.

### 6.2 Confirm shell, platform, available space and actual location

Open the intended empty guided folder using your approved editor or file manager. Open a terminal for that folder and verify its location. Inspect before entering any command, and run one command at a time. Expected results are predictions, not observations of your machine.

**Bash/zsh (Linux/macOS):**

```bash
pwd
ls -a
uname -s -m
df -h .
command -v python3
command -v git
```

**PowerShell (Windows):**

```powershell
Get-Location
Get-ChildItem -Force
[System.Runtime.InteropServices.RuntimeInformation]::OSDescription
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
Get-PSDrive -PSProvider FileSystem
Get-Command python -All
Get-Command py -All
Get-Command git -All
```

If a runtime-information property is unavailable in an older PowerShell/.NET combination, inspect system information through the approved OS interface instead. A PowerShell command-not-found message for `py` does not establish that no Python is installed; inspect the other known approved executable. Do not run an alias that opens an installer. `Get-PSDrive` reports available storage for applicable filesystem drives; confirm the actual volume or quota for the workspace. Some drive providers do not supply usable free-space values. Use approved OS storage information if needed. Do not publish the full drive inventory.

| Command or operation | Meaning and expected behavior | Safety and verification |
|---|---|---|
| `pwd` / `Get-Location` | Reports current directory/location; compare with approved root | Read-only; ensure PowerShell is in the filesystem provider |
| `ls -a` / `Get-ChildItem -Force` | Includes normally hidden entries; Bash lists `.` and `..` too | No unexpected files or directories should be present; neither command bypasses access controls |
| `uname -s -m` / runtime information | Reports OS/kernel name and machine architecture, or OS description and architecture | These observations are not a complete compatibility certification; record OS release separately from approved system settings |
| `df -h .` | Reports filesystem space for the current location in human-readable units | Check available space and applicable quotas; avoid filling the disk |
| `Get-PSDrive -PSProvider FileSystem` | Lists filesystem drives and applicable space information | Use only the intended drive's result, not unrelated personal paths |
| `command -v` / `Get-Command ... -All` | Inspects command resolution; may report aliases, functions, launchers or executables | Discovery is not proof that a trusted runtime exists; resolve ambiguity before invocation |

For a Windows Command Prompt user, `cd`, `dir /a` and `where python` provide initial location/listing/lookup awareness, but the laboratory's Windows command blocks are **PowerShell**, not Command Prompt. Use an authorized PowerShell session or a suitable alternative environment; do not paste PowerShell syntax into `cmd.exe`. Shell behavior can also be influenced by custom startup configuration. Do not change it just for this lab.

### 6.3 Verify a base interpreter and Git without installing anything

Only after verifying a known, approved command resolves to the intended runtime or launcher, use the corresponding inventory commands. If Windows uses the modern Python install manager, inspect its installed-runtime list with the version-appropriate `py list` procedure from Lesson 04 before invoking Python; a legacy launcher uses different listing options. If no installed runtime is confirmed, stop rather than risk an automatic download. When multiple versions exist, prefer the verified explicit base executable; record it for later venv creation. Start a fresh ordinary shell without an active project environment where possible.

**Bash/zsh — only if `python3` is verified as the intended approved base:**

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python3 -m venv --help
git --version
```

**PowerShell — only if `python` is verified as the intended approved base:**

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python -m venv --help
git --version
```

If the approved Windows base is selected through `py`, use that verified command consistently, or use PowerShell's call operator (`&`) with the quoted actual executable path. Do not type illustrative placeholder paths literally. The `-c` option executes the supplied short inspection statement; `sys.executable` identifies the running executable and the prefixes help distinguish a normal venv from its base. For a standard base installation, `sys.prefix` and `sys.base_prefix` normally match. If they differ, investigate whether you have selected a venv rather than the intended base. `-m venv --help` displays creation options; it does not create an environment or prove pip bootstrapping will succeed. `git --version` reports Git's version; it does not prove a repository is initialized or commits are permitted.

Do not install or upgrade pip globally to resolve a missing module. Actual creation, prefix verification, pip association and `pip check` are performed in the guided lab. `pip check` checks installed distributions' declared requirements; it is not a security scanner or a correctness test. Record unsupported or unavailable functionality as PENDING.

### 6.4 Confirm that the new folder is not inside a repository

Use the verified Git command in the empty guided directory. First check for unusual inherited repository routing variables. In an ordinary lab shell these should not be set:

**Bash/zsh:**

```bash
printf 'GIT_DIR=%s\n' "${GIT_DIR:+set}"
printf 'GIT_WORK_TREE=%s\n' "${GIT_WORK_TREE:+set}"
printf 'GIT_INDEX_FILE=%s\n' "${GIT_INDEX_FILE:+set}"
```

**PowerShell:**

```powershell
Test-Path Env:GIT_DIR
Test-Path Env:GIT_WORK_TREE
Test-Path Env:GIT_INDEX_FILE
```

The Bash inspection prints `set` for a nonempty value and nothing after `=` for unset or empty values; PowerShell reports whether each environment entry exists. These are targeted observations, not a complete Git environment audit. If any is set, or an unusual Git configuration redirects repository data, stop and obtain an approved ordinary shell rather than changing managed environment settings. Avoid displaying actual variable values. Inspect the authorized location and its ancestors for unexpected repository markers; unusual Git discovery settings or inaccessible parent directories can affect results.

**Bash/zsh:**

```bash
git rev-parse --show-toplevel
echo $?
```

**PowerShell:**

```powershell
git rev-parse --show-toplevel
$LASTEXITCODE
```

Run the status command immediately after Git. In a normal empty directory outside any repository, Git should report that it is not in a repository and return a nonzero status. This is an intentional negative preflight, not a reason to repair Git. A printed parent root means the directory is already part of a repository: choose another permitted location. A different error (for example access denied or Git unavailable) is not evidence of an empty repository-free location. Do not proceed until the cause is resolved. Never use repository-wide cleanup to make a folder look empty.

Repeat the empty-directory and parent-repository checks when beginning the independent lab and later project. After initialization, the same command must report the intended new repository root; a successful status alone is insufficient without comparing the returned path.

### 6.5 Preflight record and decision

Fill this record using actual observations. Redact personal path components and usernames in any shareable copy. Keep exact authorized paths locally where needed for safe navigation.

| Item | Your record |
|---|---|
| Date/time and access track | |
| Authorization and device ownership scope | |
| Approved parent and guided root (redacted) | |
| Independent root reserved and empty | |
| Private evidence location outside repository | |
| OS release, architecture and shell/version | |
| Storage available and applicable quota | |
| Editor/version and Workspace Trust status | |
| Base Python/version/executable and prefix observations | |
| `venv` help availability | |
| Git version and repository discovery result/status | |
| Optional tools available/approved | |
| Restrictions, blockers and next authorized action | |

A learner using Track C may complete the planned scope and conceptual predictions but must mark unavailable practical observations PENDING. If a mandatory local preflight is unresolved, do not run the write or execution steps. The next lab starts only after you can identify its intended root, tool identity and permission boundaries.

## 7. Practical workflow and safeguards

Use the guided lab as the authoritative step-by-step procedure. The following map explains why the phases occur in this order and what must be verified before progressing. Do not run additional operations simply because the diagram describes them.

```text
Authorized workspace + verified base tools
                    |
                    v
           Supplied project files
                    |
      +-------------+-------------+
      |                           |
      v                           v
 .venv (local runtime)       .gitignore (before staging)
      |                           |
      v                           v
 run supplied programs       new local Git repository
      |                           |
      v                           v
 output + error + status     reviewed index --> commit
      |                           |
      +-------------+-------------+
                    |
                    v
         backup --> unstage --> restore
                    |
                    v
      fresh venv / fresh workspace replay
                    |
                    v
      evidence --> repeat health check
```

The editor and shell are interfaces; the OS launches processes and handles filesystem access. Python executes source. Git records selected file snapshots; it does not execute Python as part of ordinary snapshot storage. Git hooks and other configured integrations can execute code, so trusted tool configuration and explicit review still matter. The diagram represents the exercise workflow, not an exact process or storage architecture.

| Phase | Required check before advancing | Common mistake |
|---|---|---|
| Setup | Authorized empty root and tool inventory | Using the module's educational folder as a Git practice repository |
| Environment | Intended base version, project-local venv, prefix difference, venv-bound pip and package check | Trusting an activation prompt or assuming a venv is a sandbox |
| Execution | Saved supplied code, correct interpreter, stdout/stderr/status independently assessed | Treating zero as proof of correct behavior |
| Quality tools | Trusted tool and disposable sample; preserve original before formatting | Automatically applying fixes to unrelated files |
| Local history | Ignore rules and explicit staged paths reviewed, local identity and root verified | Staging every file indiscriminately |
| Recovery | Known baseline commit, exact target, both diffs, external verified backup and explicit intent | Confusing unstaging with discarding changes |
| Reconstruction | Fresh target and base interpreter, same supplied inputs, expected behavior comparison | Copying the old environment or its evidence |
| Handoff | All mandatory core evidence, limitations and repeat health checks | Marking a pending check as observed |

### 7.1 Minimal Python environment and execution contract

The core exercise creates `.venv` in the guided workspace, then a separate fresh `.venv-rebuild` for reproduction. These paths must not exist before their respective creation steps. Use the same verified base interpreter for both. Direct invocation works without shell activation: the normal paths are `.venv/bin/python` on Unix-like platforms and `.venv\Scripts\python.exe` on Windows. The exact layout depends on the Python implementation and platform. Reconstruct, do not copy, a venv. Activation is optional and is not a universal indicator of interpreter identity.

The supplied programs have no third-party application dependencies. Do not install packages to make them run. Check `pip` through the environment executable, not by guessing which standalone `pip` command the shell resolves. In the core lab, a missing required pip capability is a blocker to the relevant actual inspection, not permission to download arbitrary code. Keep dependency-free practice separate from optional package installation or uv workflows.

The following are **EXPECTED** contracts, not actual learner observations:

| Program | Expected stdout (one line unless empty) | Expected stderr (one line unless empty) | Expected exit status | Interpretation |
|---|---|---|---:|---|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Satisfies Hello World contract |
| `failure.py` | Empty | `Synthetic failure` | 3 | Intentional process failure; the negative demonstration passes if it matches this contract |
| `wrong.py` | `Goodbye` | Empty | 0 | Process reports success, but the Hello World behavioral contract fails |

The next lab supplies the exact script text. Read it before execution. Standard input is not required for these three programs. Record the native process exit status immediately after each execution (`$?` in Bash/zsh or `$LASTEXITCODE` in PowerShell). PowerShell's `$?` is not the same numeric status variable. Ensure the executable actually launched; a failed shell lookup does not establish a Python exit status. If shell policy terminates a script or command sequence on a nonzero result, record the observation and use the authorized interactive, one-command-at-a-time approach. Do not weaken the policy. Terminal display can combine the two streams. Use the separate-stream procedure from Lesson 14 when actual separation is needed; write only to fresh private evidence paths, not existing files. Do not infer empty stderr merely from a clean-looking terminal display.

### 7.2 Version control and credential protection contract

The initial Git baseline should include only reviewed supplied source, documentation, the ignore file and the synthetic configuration template. The guide specifies the six baseline tracked files. Keep the `.env` fixture synthetic (`DUMMY=NOT_A_SECRET`) and the template value-free (`DUMMY=`). Do not repurpose a real application configuration for the exercise. Use a local synthetic name and email as directed in the disposable repository only. Local commits require no GitHub account.

Review these checks after the lab creates the repository (do not execute them now in an empty non-repository):

| Read-only inspection | Verification purpose |
|---|---|
| `git rev-parse --show-toplevel` | Confirm intended repository root |
| `git status --short` | Inspect ordinary staged, unstaged and untracked states |
| `git status --ignored --short` | Observe ignored paths as well as ordinary states |
| `git check-ignore -v -- .env` | Identify the effective exclusion of the untracked dummy file |
| `git ls-files -- .env` | Verify the dummy is not in the index (expected empty output after successful inspection) |
| `git ls-files` | Compare tracked inventory against explicitly approved paths |
| `git diff` | Inspect unstaged changes relative to the index |
| `git diff --staged` | Inspect staged changes relative to the baseline commit, or initial staged additions before the first commit |
| `git log -1 --oneline` | Identify the current committed revision and message after a successful commit |

Inspect the actual outputs and the command success/failure before interpreting them. A clean ordinary status does not mean the disk contains no ignored files; an ignored path may still be tracked if it was previously added. Do not stage environment folders, private backups, generated caches or actual credentials. Use explicitly named file paths and review staged content before committing. Do not publish repository contents as an assessment requirement.

### 7.3 Safe recovery contract

The recovery exercise uses one known synthetic README edit, a valid baseline commit, and a backup outside the repository. Follow the Lesson 16 safeguards and the upcoming guided lab. Before any operation that replaces a file:

1. Verify the repository root, target path, HEAD and both diffs. Ensure the target is the known tracked practice file and there are no unexpected changes.
2. Save the intended edit and copy the full file to a new private backup path outside the repository. Confirm the backup contains the edit; use exact byte comparison or a suitable integrity check from Lesson 16 when available.
3. Stage and inspect the known change; selectively unstage it and confirm the edit remains in the working file. Unstaging normally changes only the index when used as taught in Lesson 16.
4. Confirm the index contains the desired baseline, reverify the backup and explicitly decide whether to discard the single working-tree edit. If uncertain or the backup does not match, stop.
5. Only then perform the guide's file-scoped restore. Compare the restored file with the baseline and verify that the backup retains the edit. Check other files and the commit identity again.

Do not use repository-wide reset, clean, forced updates, history rewriting, or arbitrary recursive deletion as recovery methods. Git cannot reliably restore work it never recorded. A staged diff is not a full backup of the working tree. Recovery of a known synthetic edit does not prove general disaster recovery capability.

### 7.4 Optional exercises and boundaries

**Local bare remote simulation:** The upcoming lab may create a bare repository and clone as siblings of the guided directory. Inspect actual resolved fetch/push locations; ensure both are local, approved, newly created practice destinations. A remote name such as `origin` does not itself establish a trusted destination. Stop if URL rewriting, custom Git configuration or a network destination is unexpected. Local push/fetch/clone proves selected Git transport and reference behavior, not SSH encryption, host identity, GitHub account access or repository authorization. Follow the provided branch names and do not force-push.

**Offline uv:** Use only an existing approved uv release and a separate disposable project, with no active venv and no redirected project environment. Verify version and help; use the guide's offline and Python download-prevention settings, and explicitly select an existing interpreter. Inspect any cache/configuration policy and actual environment target. Offline mode prevents network use by uv; it is not a process sandbox or proof that every possible project is safe. Keep the project dependency-free. Lock generation and synchronization can write files or change the project environment, so do not target a system or existing pip-managed environment. If a required artifact is unavailable, mark the optional exercise PENDING and stop; do not enable downloads to make the demonstration pass.

**Live GitHub/SSH:** Not required for either core lab. Separate authorization is mandatory. Follow Lesson 11 and current approved service guidance, protect the private key, register only the public key and verify the server host key fingerprint before accepting it. Do not accept a mismatch or disable verification. A successful authentication message and repository permission are separate facts; GitHub's no-shell test can report exit status 1 even on successful authentication. No real key, passphrase, token, username or account evidence belongs in the shareable report. Do not use a real account if the optional procedure is not authorized.

## 8. Evidence, learning notes and health gates

### 8.1 Evidence categories

Use the same evidence terminology as the module roadmap and Lessons 13–16.

| Category | Meaning | Example |
|---|---|---|
| OBSERVED | Personally executed or inspected, with time, scope and relevant environment recorded | Actual venv prefix and program status from your own lab |
| EXPECTED | Predicted from the supplied contract or verified technical behavior | `failure.py` should exit with status 3 |
| ILLUSTRATIVE | Invented example that explains a concept | Fictional paths and package conflict diagram |
| SUPPLIED | Fixture text or diagnostic evidence provided to you | The supplied `hello.py` source |
| PENDING | Operation unavailable, blocked or not yet performed | No approved Git client on the device |

A simulation can be OBSERVED for the operations actually carried out: for example, a local fetch really performed is observed local Git behavior. It remains a simulation of remote collaboration, not observed live GitHub/SSH authentication. Do not use simulated configurations, expected outputs or copied guide answers as proof of actual setup. Record observations even when they contradict predictions. Do not edit original evidence to make a check look successful.

### 8.2 Private evidence portfolio

Store evidence outside the practice repositories under `evidence-private/`. Use distinct guided, independent and later project records, and unique filenames for backups and captures; do not overwrite an earlier attempt. A local private folder is an organizational boundary, not an encryption or access-control mechanism. Keep it within the owner-approved access and retention policy. Record only the minimum useful evidence. Do not collect actual secret values, full environment dumps, shell history, private SSH keys or unrelated file listings.

Example evidence organization (illustrative, not a required curriculum tree):

```text
evidence-private/
├── guided/
│   ├── preflight.md
│   ├── execution-observations.md
│   ├── git-state-observations.md
│   ├── health-check.md
│   └── README-before-restore.md
└── independent/
    ├── preflight.md
    ├── learning-notes.md
    └── health-check.md
```

The guided lab may specify a direct sibling backup path instead of a subfolder. Use the chosen authorized unique path consistently and record it. Do not create duplicate backup files unless a specific preservation need exists. Do not copy raw evidence into README documentation or Git. Prepare a redacted summary for review. Replace personal names, private directory components, account names, emails, host identifiers, access tokens and confidential URLs with descriptive placeholders; never share a credential even in a partially masked form. Screenshots are optional and should be cropped or redacted safely before sharing. If redaction could change the meaning of an observation, state what was omitted and preserve the original securely according to policy.

### 8.3 Practical observation template

Use one row per important check. Separate predicted and actual outcomes; record shell and interpreter identity where relevant. Record exact exit codes rather than writing only “works”.

| Check ID / timestamp | Action and scope | EXPECTED | Actual result / evidence class | Interpretation | Status | Next action |
|---|---|---|---|---|---|---|
| H02 / [date] | Check actual root | Intended guided folder | PENDING — not yet inspected | No evidence yet | PENDING | Inspect approved folder |
| H06 / [date] | Run supplied `failure.py` | stderr line and status 3 | PENDING — not yet executed | Intentional failure must be interpreted against contract | PENDING | Run in verified venv |

The example rows are templates, not claims about your machine. Use an actual timestamp and observations when the activity occurs. For a failed attempt, record the original symptom, relevant hypothesis, safe corrective action, second observation and residual uncertainty. A command log alone is not proof of understanding. Explain why the operation was relevant and what the observation does not prove.

### 8.4 Repeat the 12 health gates from Lessons 15–16

Use these same gate identifiers, not a separate competing scoring system. During orientation, evidence that has not been collected in the new workspace remains pending. The guided and independent labs supply the actual demonstrations. Recheck after recovery and after reconstruction; a changed interpreter, directory or repository may invalidate earlier observations.

| Gate | Required evidence for the local core |
|---|---|
| H01 — Authority and provenance | Approved location and tools, platform/version record, no unauthorized operations |
| H02 — Project root | Editor or file manager, shell and initialized Git root reconciled |
| H03 — Interpreter identity | Actual approved base and venv version/path, editor selection where available |
| H04 — Isolation | Prefix difference, intended environment path and venv-bound pip |
| H05 — Dependencies | No external application dependencies, package inventory and successful pip consistency check; explain declaration vs lock |
| H06 — Execution | All three supplied fixture stdout/stderr/status contracts observed and correctly interpreted |
| H07 — Repository | Correct root, reviewed explicit tracked paths, local commit, both diffs and intended state |
| H08 — Secrets | Synthetic `.env` ignored and absent from index; template reviewed; no real secrets |
| H09 — Recovery | Known baseline, both diffs, verified external backup, edit retained on unstaging and intended file-scoped restore verified |
| H10 — Reproduction | Newly constructed environment or fresh clone/rebuild using documented inputs and matching required behavior |
| H11 — Documentation | Reconstructable README, learning notes and sanitized evidence, with assumptions and limitations |
| H12 — Limitations | Honest separation of observations, simulations, expected results and optional/pending capabilities; documented next action |

**Gate statuses:**

- **PASS:** the required understanding and applicable observed evidence meet the stated gate. The status pertains to the defined scope and time, not all future environments.
- **REMEDIATE:** an observed deficiency has an identified safe corrective path. Record the reason and repeat the relevant check, followed by the final health review.
- **PENDING:** missing tool, permission, capability or actual evidence. Do not assign PASS solely on theoretical knowledge.
- **STOP:** safety or authorization breach or unacceptable risk. Stop the relevant work, preserve evidence securely and obtain authorized resolution before resuming.

An optional unavailable feature is recorded separately and is not automatically a failed core local gate. For Track B, document equivalent observed core behavior and the pending VS Code-specific check. Track C does not certify actual local readiness. The formal project rubric belongs in `Projects/project-acceptance-criteria.md`, not here. Do not calculate a substitute project score from these orientation checks.

## 9. Troubleshooting, resource protection and cleanup

### 9.1 Evidence-first troubleshooting

Follow this sequence: identify intended operation and target; observe actual tool, path and status; compare with the contract; formulate one plausible cause; choose the smallest authorized corrective action; reobserve; document. Stop instead of guessing if the scope, permission or risk is unclear.

| Symptom | First observation | Smallest safe next action |
|---|---|---|
| Python command resolves to an alias or another interpreter | Shell command discovery, executable identity and prefix | Select the verified existing base; stop if a download prompt appears |
| Venv creation fails or pip is missing | Base interpreter, exact error, path, free space and approved distro support | Record blocker; use approved support route; no global pip changes |
| Activation blocked | Shell and policy, existence of venv executable | Invoke verified venv executable directly where authorized |
| Editor and terminal disagree | Editor selection, shell cwd and actual Python executable | Reconcile explicitly or use an approved separate terminal |
| Repository discovery finds a parent | Actual reported root | Choose a new permitted location; do not delete parent `.git` |
| Commit fails because of identity, hooks or signing | Exact error and repository-local configuration | Check approved local identity or obtain policy guidance; never bypass controls |
| Dummy ignored but unexpectedly tracked | `git ls-files -- .env` and both diffs | Stop staging; inspect history and use the authorized remediation process if a real secret is involved |
| Zero status but incorrect output | Exact saved program, interpreter and expected output | Classify behavioral failure; investigate source and execution context |
| Backup does not match intended edit | Actual file and backup comparison, both diffs | Preserve both, make a new verified copy; do not restore yet |
| Offline optional uv step cannot resolve inputs | Version, local interpreter, cache and target | Record optional blocker and stop; continue only with permitted core work |

Do not solve a problem by changing several unrelated settings. That makes it harder to know what corrected it and can introduce new failures. A useful diagnosis states what evidence supports it and which alternative causes remain possible.

### 9.2 End-of-session and cleanup contract

At the end of each session, save the intended documents, review the repository status, and record any incomplete changes, gate statuses and next actions. If you activated a venv, use its normal deactivation command or close the lab shell; this does not uninstall Python or remove the environment. Stop any local process you intentionally started and verify it ended. No long-running service is required.

Keep the guided and independent workspaces, their commits, and verified backups until their intended evidence has been reviewed. A venv is generated state and normally reconstructable; do not store source or unique notes inside it. If storage is constrained after review, first identify exactly which lab-owned generated directories may be retired. Obtain authorization if the device is managed, verify actual paths and backup/retention requirements, close processes using those files, and use the approved file-manager method only on that confirmed disposable item. Do not delete an unknown `.venv`, `.git`, cache, existing project, shared directory or system file. Do not delete the only evidence of an unresolved issue. Do not use broad recursive deletion commands, clear global caches, remove approved tools, or change security policies for cleanup. Record what was retained, retired or deferred. A later assessed project must be created in a fresh project directory, not by deleting or repurposing the guided lab.

## 10. Orientation completion and transition

Before the guided lab, complete this checklist. Mark an item pending rather than checking it off without evidence.

- [ ] I have studied Lessons 01–16 and can explain the prerequisite distinctions in Section 3.
- [ ] I have selected access track A, B or C, and identified optional D activities separately.
- [ ] My computing environment, tools, write scope and any network permissions are authorized.
- [ ] I have identified my OS, architecture and shell, and checked storage availability.
- [ ] I have created or planned the new private parent, guided and independent directories; no existing repository or personal files will be reused.
- [ ] I have inspected the empty guided location and ruled out an unexpected parent repository before any initialization, or marked this capability pending.
- [ ] I have verified the actual base Python and Git availability and versions, or recorded the relevant blocker.
- [ ] I can explain why virtual environment creation, pip association and runtime verification must still be demonstrated in the new lab.
- [ ] I understand which operations are allowed to write and which are inspection-only; I can identify stop conditions.
- [ ] I know the three supplied output/status contracts and can explain why `wrong.py` fails the intended behavior despite status zero.
- [ ] I understand synthetic credential protection, explicit staging, selective unstaging and the external backup requirement before restore.
- [ ] I have a private evidence location outside the repositories and a plan to produce sanitized observations.
- [ ] I will use the H01–H12 health gates and distinguish actual evidence from conceptual practice.
- [ ] I understand that optional uv and live GitHub/SSH operations are not required for the core local lab.

**Teach-back:** Explain the intended project root, approved interpreter, allowed write boundary, what you expect Git discovery to report before initialization, how you will avoid committing sensitive files, and when you must stop. Explain the difference between completing this orientation and completing actual lab readiness. If you cannot explain a point, revisit the relevant lesson and record the revised understanding.

**Entry outcome:** An authorized and adequately prepared A/B learner may proceed to the guided instructions. A C learner may follow the conceptual track only and record practical evidence as pending. Any unresolved safety condition blocks the affected action. Entry to the lab is not a PASS for the full module; the later independent lab, project and mastery assessment remain required.

**Next scheduled file:** `Labs/01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md`.

**End of laboratory orientation.**
