# Final project — Bootstrap and verify a clean Python workspace

**Module:** 18 — Developer Workstation and Programming Readiness  
**File:** `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md`  
**Mode:** Independent, assessed, local engineering project  
**Assessment contract:** `project-acceptance-criteria.md` (read before starting)

## 1. Project brief and learning outcomes

### 1.1 Engineering problem

A new learner must be able to open a project, run known code using the intended interpreter, understand failures, keep sensitive data out of history and recover a small mistake without damaging existing work. Imagine that you are preparing a workstation for a new engineering team member. Your responsibility is to deliver a small, verifiable development workspace that another person can reconstruct without asking you for missing instructions.

A successful terminal run alone does not establish that the correct Python executed, that dependencies are isolated, that Git contains the intended files, or that someone else can repeat the process. Your project must establish these facts through separate, traceable checks. This is a workstation-readiness project, not an application-development assignment. Do not write new algorithms, introduce application packages, create a web service or deploy to a cloud environment.

### 1.2 Learning outcomes

By completing the project, you should be able to:

- Establish an authorized, clean workspace and identify the editor, shell, operating system and interpreter involved in execution.
- Select a compatible installed base interpreter, create a fresh isolated environment, prove its identity and inspect its package state.
- Verify three supplied program contracts and distinguish process success from correct behavior.
- Explain the separate responsibilities of formatters, linters, debuggers and behavioral checks.
- Establish a reviewed local Git history, distinguish HEAD, index and working tree, and prevent synthetic sensitive configuration from being tracked.
- Preserve a known edit while unstaging, then restore only the authorized file with an independently verified backup.
- Reconstruct the core workspace using only documented inputs and instructions; distinguish dependency declarations, installed snapshots and lockfiles.
- Explain remote synchronization, authentication, host identity and repository authorization without needing a live account.
- Produce meaningful documentation, private evidence, a sanitized report, and an evidence-based readiness decision.

### 1.3 Prerequisite learning

Complete or honestly record unresolved blockers from the sixteen theoretical lessons, `../Labs/README.md`, the guided lab and the independent lab. Read `README.md` in this Projects directory and `project-acceptance-criteria.md` before starting. If a required skill is missing, revise the corresponding lesson and repeat the relevant practice safely. Do not simply copy your guided laboratory's environment, repository, README or observations.

| Lessons | Project application |
|---|---|
| 01–03 | Editor/terminal distinction, workspace root, trusted extensions and configuration |
| 04–06 | Approved installation, version and executable identity, venv isolation |
| 07–08 | Interpreter-bound pip, uv, dependency records and fresh reconstruction |
| 09 | Quality-tool selection, inspection and limitations |
| 10–12 | Local commits, remotes, SSH, ignore behavior and credential protection |
| 13–14 | README, learning notes, stdout/stderr/status and behavioral contracts |
| 15–16 | Health gates, safe change recovery and handoff |

The project assessment is not a substitute for the module review and mastery check, or Module 19's integrated Stage 0 capstone. Stage 1 is Linux Fundamentals (`02-Linux_Fundamentals/`), not the later Python Programming & DSA discipline.

## 2. Scope, resources and authorization

### 2.1 Select the access track

| Track | Approved capability | Required treatment |
|---|---|---|
| A | Local approved editor/IDE, shell, Python with venv/pip, Git | Perform the full local core. |
| B | Restricted workstation with sufficient approved Python, Git, terminal and plain editor | Perform equivalent local core; identify unavailable graphical features. |
| C | Read-only device, missing mandatory tools or no execution authorization | Complete plans and conceptual explanations; record actual core evidence as PENDING. Do not bypass restrictions. |
| D | Existing approved uv and/or remote tooling | Optional supplement to A/B; never a substitute for actual local core. This project's remote demonstration is local only. |

Use an ordinary approved computer with compatible OS and architecture, an approved editor, a supported compatible Python 3 interpreter with `venv` and bundled pip bootstrap available, Git with the required taught commands, and sufficient measured storage for at least two environments, small local repositories and evidence. Git 2.28+ supports `git init -b main`; `git restore` was introduced in Git 2.23. If an older installation lacks a required command, consult the approved alternative or seek an authorized upgrade; do not improvise destructive substitutes. No particular latest Python release, processor brand, GPU, internet connection, administrator privilege, paid subscription or cloud service is required for the core.

Measure free space and any applicable quota before creating environments. Estimate the cost of another environment using the actual size of one existing disposable practice environment, if authorized to inspect it. Reserve room for backups and evidence; stop before exhausting a volume. A small fixture is not a reliable estimate of interpreter/environment disk usage. Keep optional exercises disabled if capacity is insufficient.

### 2.2 Installation, compatibility and provenance decision

Prefer existing approved tools. If a required tool is missing, identify the missing component, OS release, CPU architecture, supported interpreter version, installer/package origin and authorization before changing anything. Use the official Python distribution or an approved OS/enterprise package source, the official Git distribution or approved package source, and approved editor/extension distribution channels. Check publisher, release compatibility and available integrity/signature information. A verified publisher alone is not a security guarantee. Do not install an extension merely to gain project points. Follow Lessons 03–05 for installation and verification only when explicitly permitted. Record actual installation separately from an expected outcome. No installation is necessary if the required capabilities already exist.

| Environment | Preferred approach | Important distinction |
|---|---|---|
| Windows / PowerShell | Verified installed base executable; `.venv\Scripts\python.exe` | Use `&` to invoke a quoted executable or path expression; `$LASTEXITCODE` is the native code, `$?` is Boolean. |
| Linux / Bash or zsh | Verified installed base executable; `.venv/bin/python` | Do not replace system-managed Python; `$?` is the most recent command status. |
| macOS / approved Bash or zsh | Verified compatible installed executable; `.venv/bin/python` | Check architecture, including whether a translated process is involved; do not assume a default interpreter. |
| Windows Command Prompt | Previously taught CMD equivalents or an approved PowerShell session | `%ERRORLEVEL%` is not PowerShell syntax; capture on a separate command line immediately, not inside an unreviewed parenthesized block. |

Command names such as `python`, `python3` or `py` are not universal. Verify actual command resolution and interpreter identity; do not trigger a launcher download or change global PATH. Use the approved executable directly. Activation is optional; do not change execution policy just to activate an environment. Do not use system-wide pip, administrator/root escalation, untrusted installers, `sudo pip`, or overrides of managed-environment protection. An isolated environment is not a permissions or security sandbox.

### 2.3 Non-negotiable safety rules

1. Work only in newly authorized practice locations; preserve earlier labs, existing repositories and their evidence. Do not run this project against a real company or personal application repository.
2. Before writes, confirm actual directory, hidden entries, parent repository boundaries, links/reparse points and authorization. An unexpected repository, unexpected Git routing/configuration, or ambiguous path is a stop condition for the operation.
3. Use only the supplied harmless scripts and synthetic configuration. Never enter passwords, API keys, access tokens, private SSH keys or other real credentials, even in an ignored file. Do not run unknown project tasks, extensions, shell scripts or hooks. If environment configuration is managed, ask the owner for a clean approved environment rather than disabling controls.
4. Inspect before staging. Do not use broad staging, force staging, repository-wide restores, hard resets, cleaning, forced pushes, history rewriting or global identity/configuration changes. No remote network transfer is required or authorized by this assignment.
5. Restoration is permitted only for the known saved README edit after all recovery prerequisites are satisfied, including a verified external backup and explicit scope authorization. Never discard unknown or concurrent work.
6. Keep raw evidence private, separate from all practice repositories and unapproved synchronization. Record only the information needed; redact sensitive paths and identifying details consistently. Never collect all environment variable values or dump unrelated files.
7. Stop the affected action if a precondition is missing. A missing authorization or tool is PENDING, not an incident by itself. If an actual safety or evidence-integrity incident occurs, STOP the practical assessment, preserve safe evidence, notify the appropriate owner and obtain authorized remediation before retesting.

If a real credential may have appeared, stop sharing, avoid printing the value, notify the authorized owner/security contact and arrange prompt revocation or rotation through the appropriate owner. Adding an ignore rule or deleting a file does not remove historical copies. Do not rewrite history or attempt live incident remediation in this exercise.

## 3. Architecture and fixed inputs

### 3.1 Engineering architecture

```text
Approved operating system / user / toolchain
    |-- editor saves reviewed source + README + ignore policy
    |-- shell resolves the intended interpreter
    |       `-- fresh project venv --> supplied Python process
    |                                 |-- stdout
    |                                 |-- stderr
    |                                 `-- native exit status
    |-- local Git: working tree --> index --> committed baseline
    |       `-- verified backup outside repository --> scoped recovery
    `-- independent reviewer reads README + reviewed input files
            `-- clean replay root --> fresh venv + local Git + recovery
                                      |
                         compare contracts and evidence
                                      |
                  private record --> sanitized report --> assessment
```

The editor does not become the interpreter. The venv isolates package context, not access to operating-system resources. Git records selected source and configuration, not the running interpreter or installed environment. Documentation connects recorded inputs to a reproducible process. The private evidence record is a distinct artifact, not a dependency of the project.

### 3.2 Intended practice layout

```text
module18-practice/                        # authorized private parent
├── module18-guided/                      # preserve
├── module18-independent/                 # preserve
├── module18-project/                     # new project root
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   ├── README.md
│   ├── .gitignore
│   ├── .env.example
│   ├── .env                              # synthetic; ignored
│   ├── .venv/                            # fresh generated; ignored
│   └── .git/                             # local metadata; generated by Git
├── module18-project-replay/              # independently created later
├── evidence-private/
│   ├── guided/                           # preserve
│   ├── independent/                      # preserve
│   └── project/                          # new evidence and backup
├── module18-project-remote.git/          # optional local bare repository
├── module18-project-clone/               # optional local clone
└── module18-project-uv/                  # optional separate offline project
```

This is an expected practice layout, not the educational project tree or a report of files on your machine. Create only needed locations, in order. If a location is occupied, preserve it and obtain a new approved sibling with a distinct attempt name. Record the actual names. Never copy an earlier `.git` directory or `.venv`. An approved clone reconstructs Git metadata from a reviewed repository; this is different from copying an old `.git` folder. Make private evidence inaccessible to unapproved users/services; a folder name alone does not provide privacy.

### 3.3 Supplied source and configuration fixtures

Create the following files using the approved editor. Preserve the source exactly, allowing ordinary platform line endings. These are supplied programs, not programming exercises.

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

`.env.example` (value-free template):

```text
DUMMY=
```

`.env` (harmless synthetic value only):

```text
DUMMY=NOT_A_SECRET
```

Author your own README with the exact baseline line `Purpose: practice`. Derive the ignore rules yourself from the requirements in Milestone 6. The six safe tracked paths are `.env.example`, `.gitignore`, `README.md`, `failure.py`, `hello.py`, `wrong.py`. Do not track generated environments, raw notes, backups or the dummy `.env`.

### 3.4 Expected execution contracts

| Fixture | stdout | stderr | Native exit status | Interpretation |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Expected correct behavior |
| `failure.py` | Empty | `Synthetic failure` | 3 | Expected negative-test success; process itself fails |
| `wrong.py` | `Goodbye` | Empty | 0 | Process terminates successfully; fails Hello World contract |

These are EXPECTED values, not observations. The printed strings normally end with a newline; compare line content allowing platform line endings, not arbitrary extra output. Report capture encoding limitations. Do not edit scripts to make them pass. A combined terminal view cannot independently prove which stream carried which text.

## 4. Independent execution method

For every milestone, use this loop:

```text
Requirement -> predict -> select operation -> verify preconditions
    -> execute or inspect -> collect actual evidence -> compare
    -> explain discrepancy -> safe remediation -> verify again
```

Record the command/action, tool and relevant arguments, what it targets, whether it modifies state, why you selected it, expected result, actual result and status, and interpretation. Inspect one operation at a time. Do not paste a full script of unfamiliar commands. Use your own notes, local command help and the relevant theoretical lesson; consult guided steps only when needed. Record what assistance was necessary. If you needed the complete guided sequence, repeat the task independently in a new safe location before claiming independent mastery. The safety-critical command semantics below are reference anchors, not a complete solution. Choose your own sequence within each milestone subject to dependencies and safety checks.

### Reference: read-only commands and invocation patterns

| Inspection | Bash/zsh | PowerShell | Why it matters |
|---|---|---|---|
| Current directory | `pwd -P` | `Get-Location` | Inspect the actual shell context; separately check link targets. |
| Hidden entries | `ls -la` | `Get-ChildItem -Force` | Detect an existing attempt or `.git`. |
| Architecture | `uname -m` | `[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture` | OS architecture; also inspect runtime architecture separately. |
| Free space | `df -h .` | `Get-PSDrive -PSProvider FileSystem` | Check the intended volume, quotas and available capacity. |
| Tool lookup | `command -v git` | `Get-Command git` | Identify candidate command; verify executable and provenance separately. |
| Repository discovery | `git rev-parse --show-toplevel` | Same | Detect existing repository including ancestor; a not-a-repository result is expected in a genuinely new non-repository folder, but other errors require investigation. |

Use these only in the intended authorized context; no filesystem-wide searches. Also check presence (not values) of Git routing variables such as `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, and `GIT_ALTERNATE_OBJECT_DIRECTORIES`. If set or if unexpected configuration includes custom hooks, filters, signing requirements or routing, ask the owner for a clean approved environment rather than changing policy. Check that all relevant paths are ordinary intended locations, not a symlink/junction into existing work. An empty visible folder alone does not establish safety.

The supplied interpreter inspection expression is safe to run with a verified executable:

```python
import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix)
```

Pass this expression as the quoted argument to `-c` (execute the provided short inspection text); do not create an additional tracked Python script. Use the same expression with the approved base and the new environment. Use `-m` to execute a module with the selected interpreter. Do not assume a shell alias is an executable path.

## 5. Ten project milestones

### Milestone 1 — Inventory authority, tools and resources

**Problem:** An unknown toolchain or destination may make every later observation misleading or unsafe.

**Work:** Choose A/B/C, and D only if available. Record authorization, restrictions, OS and release, OS and process architecture, shell/version, storage/quotas, expected tool origins, actual editor/Python/Git versions and paths or stable aliases. Distinguish provenance evidence from a command's printed version. Review the editor's trusted configuration and extension availability without installing or changing global settings. Estimate whether the full local core can run. Choose an authorized empty parent and separate evidence destination. Explain how you know the project is not modifying an existing repository or a managed interpreter.

**Exit evidence P01:** actual scope/inventory and access decision. H01/L01/C01 cannot pass on unsupported assumptions. Missing approval or required tools: plan only and record PENDING; an actual unauthorized action requires STOP.

**Hint:** Lessons 01–05 and lab orientation. Read-only inventory does not require administrator access. Do not collect unrelated tool settings.

### Milestone 2 — Create a clean project root and inspect supplied files

**Problem:** A correct script in the wrong directory is still the wrong workspace.

**Work:** After checking the authorized parent, create a new `module18-project` and a separate fresh private evidence location. Verify empty contents including hidden entries, repository discovery and parent boundaries before creating files. Create the supplied scripts/template/dummy configuration, inspect them as text in the approved editor and compare the names and content to Section 3. Show that the editor's opened root and terminal cwd agree (or explain their difference and correct it). Verify base Python executable, version and prefixes before creating a venv; the normal base prefix and environment prefix should match for this exercise. If they do not, identify why before proceeding. Check `venv` availability and the approved installation plan; do not silently switch interpreter versions. Save and review all changes. The intended project is not yet a repository; do not initialize Git before Milestone 6.

**Exit evidence P02:** location and inventory, reviewed source identity, base inspection, intended editor/terminal context, any graphical limitation. H02/H03 and L01/L02 must have actual evidence by project end.

**Hint:** A Python version string does not uniquely identify an installation. `PATH` resolves shell commands; `sys.path` governs Python import lookup. A symlink-resolved binary may be shared while runtime prefixes differ.

### Milestone 3 — Create and inspect a fresh isolated environment

**Problem:** Two Python installations can report the same version while using different package locations.

**Work:** Choose the approved base executable and use its `-m venv .venv` invocation to create a new environment within the verified root. Do not reuse an activated environment as the intended base or copy an old one. Inspect actual new Python executable, version, prefix and base prefix, and `pyvenv.cfg` (including system-site-packages setting). Verify the project prefix differs from the base and belongs to the project; the approved base corresponds to the expected runtime. Where supported, select that interpreter in the approved editor and verify actual terminal execution separately. Use direct invocation if activation is unavailable. Record interpreter-bound pip version, list or full installed snapshot and dependency consistency check. Avoid unnecessary network/version checks; use no third-party packages. Compare declared dependency inputs (none for the supplied application scripts) with installed inventory (bootstrap packages may be present). Do not upgrade pip for this task.

**Reference anchors:** using the verified venv executable in place of the placeholder `VENV_PYTHON` (not a literal command):

```text
VENV_PYTHON -m pip --disable-pip-version-check --version
VENV_PYTHON -m pip --disable-pip-version-check list
VENV_PYTHON -m pip --disable-pip-version-check freeze --all
VENV_PYTHON -m pip --disable-pip-version-check check
```

These inspect pip location/version, installed packages, a fuller freeze snapshot and declared dependency consistency. `pip check` does not prove package security, import behavior or universal reproducibility. A default freeze may omit bootstrap packages. Capture actual status for the consistency check. Use the equivalent approved invocation if your version differs; missing pip is a setup blocker, not an instruction to install globally.

**Exit evidence P03:** base/venv identity, prefix comparison, package inventory and pip association/check; H03–H05, L02. Explain why version equality is not isolation proof and why no package download is required.

### Milestone 4 — Verify the three execution contracts

**Problem:** A successful process termination can produce the wrong business result.

**Work:** Independently predict all three fixtures. Run each unchanged file with the verified venv interpreter from the intended root. Capture separate stdout and stderr into fresh private files outside the repository, and save the native status immediately. Use a fresh filename for every attempt; do not overwrite prior evidence. Confirm correct execution source and identity before interpreting output. Compare actual streams and code to Section 3.4. Explain why the intentional failure is an expected negative test and why `wrong.py` does not meet the Hello World contract. If a script cannot be found, check actual cwd and filename instead of editing its contents.

**Shell syntax anchors (single-fixture examples; choose actual fresh private destinations):**

```bash
.venv/bin/python hello.py > ../evidence-private/project/hello-first.stdout.txt 2> ../evidence-private/project/hello-first.stderr.txt
status=$?
printf '%s\n' "$status"
```

```powershell
& .\.venv\Scripts\python.exe .\hello.py > ..\evidence-private\project\hello-first.stdout.txt 2> ..\evidence-private\project\hello-first.stderr.txt
$status = $LASTEXITCODE
$status
```

The `>` and `2>` redirects create or overwrite destination files; check their separate authorized directory and nonexistence before invocation. `$?` in Bash/zsh must be saved before any intervening command. In PowerShell, use `$LASTEXITCODE` for these native processes, not the Boolean `$?`. PowerShell versions may represent native stderr and encoding differently; document the capture method and compare line content, or use an approved equivalent that separates native streams and retains their status. Do not infer a missing status from the next command. Use a normal interactive shell that permits intentional nonzero termination; do not change security policies or blindly run the negative fixture in an automation that aborts on errors. CMD users can follow the taught equivalents or choose approved PowerShell.

**Exit evidence P04:** three actual contracts, separate stream record references and native status values with explanations; H06/L03/C03. Preserve failed attempts and safely repeat after diagnosing them.

### Milestone 5 — Author README, learning notes and quality-tool explanations

**Problem:** A working environment that depends on its author's memory is not a reproducible deliverable.

**Work:** Write your own README based on the contract in Section 6, before the baseline commit. Include the exact line `Purpose: practice`. Describe how the reviewer will obtain the six reviewed inputs, verify the base, create a fresh venv, capture fixture results, establish/inspect Git and repeat the recovery safely. Specify which shell is tested and what is only documented for other shells. Keep output expectations distinct from your actual observations. Use stable path placeholders with replacement instructions instead of personal absolute paths. Keep learning notes and raw evidence outside the repository. Explain which tool would address a layout problem, a configured static diagnostic and an unexpected runtime value, and why none proves overall correctness.

If approved tools are already available, observe formatting preview, a linter diagnostic and a local breakpoint with the Lesson 09 supplied example in a separate disposable quality practice location, not in the six tracked files. Do not blanket auto-fix, enable remote debugging, install tooling or run untrusted editor tasks. If unavailable, explain the supplied example and mark actual use pending (optional); correct conceptual understanding remains required. A debugger may expose values and can affect execution: use only synthetic data and bounded inspection.

**Exit evidence P05:** authored README draft, private notes, quality-tool explanation and classification of optional observation; A05/A09, H11. Preview Markdown with an approved renderer if available, and inspect source if not. A rendered preview is not a replay test.

### Milestone 6 — Establish safe local Git history

**Problem:** Git should record only reviewed intended inputs, not runtime state or secrets.

**Work:** Recheck the fresh intended root, ancestor state, Git routing and configuration before initializing Git there only. Use an authorized local identity policy; synthetic exercise identity is acceptable when permitted, and no global identity or signing policy changes are needed. Choose the approved initial branch (the labs used `main`) and record the actual branch. Write `.gitignore` so `.env`, `.env.*` variants, `.venv/`, `.venv-rebuild/`, Python caches/bytecode and the illustrative private-evidence location are excluded; ensure `.env.example` is eligible through an appropriate exception after the broader rule. Explain why a negation cannot restore a file inside an entirely excluded parent directory. Include no real data. Test the pattern behavior on the harmless `.env` and value-free template, plus generated venv/cache paths (use only approved synthetic probes; do not add extra tracked files). Inspect the entire prospective staged set. Explicitly stage the six named safe files only, inspect the actual staged inventory and all staged content, and create a meaningful baseline commit only after review. Record branch, full commit ID, local history and final status. Verify `.env` absent in index and committed tree, not just ignored. Do not push or create a public repository.

**Inspection anchors:**

```bash
git rev-parse --show-toplevel
git check-ignore -v -- .env
git status --short --ignored
git diff --cached --name-only
git diff --cached
git ls-files
git rev-parse HEAD
git log -1 --oneline
git ls-tree -r --name-only HEAD
```

These commands inspect the location, matching ignore rule, state, staged paths and content, index, commit, history and committed tree. Some require an existing commit. `git check-ignore -q -- .env.example` checks one path quietly: status 1 is expected for the eligible untracked template, while status 0 indicates exclusion; investigate other errors. Capture the status immediately. With `-v`, a negated pattern such as `!.env.example` may be printed even though the template is not excluded; interpret the pattern rather than treating any printed rule as exclusion. A tracked path is normally not reported by this command. Verify eligibility before staging and inspect the actual index afterward. Inspect all staged content only after ensuring it is harmless; stop if sensitive data is suspected. An ignored file can already be tracked; ignore rules are not encryption or history erasure. Commit captures the index, not unsaved editor content. No local commit automatically transfers data to a remote.

**Exit evidence P06:** actual baseline hash/branch, six-path stage and commit inventories, reviewed diff, clean intended final state, dummy ignore/nontracking proof, safe template review and history; H07/H08, L04/L05, C04. Preserve the baseline and do not change it during recovery.

### Milestone 7 — Preserve, unstage and restore one known README edit

**Problem:** A developer must be able to reverse a small mistake without losing the only copy of useful work or changing unrelated history.

**Work:** In the new project only, demonstrate the state transitions below. First verify that HEAD exists, the root is correct, tracked files match the reviewed baseline, both diffs are empty, and no conflicts, concurrent edits or unintended work exist. Record the baseline commit ID and inventory plus the actual content/byte fingerprints of all other tracked files. Make exactly one saved edit to README: change `Purpose: practice` to `Purpose: experiment`. Confirm that this is the only change and that it is not already staged. Create a unique backup of the entire edited README outside every repository in the approved private evidence location. Do not overwrite an older backup. Compare exact bytes before staging and preserve the result. A SHA-256 comparison is also useful for later integrity checks; a visual comparison is insufficient. Save the expected state predictions before the operations.

| Expected state | Working README | Index | HEAD | External backup |
|---|---|---|---|---|
| Initial baseline | practice | practice | practice | Not yet created |
| Saved edit, backed up | experiment | practice | practice | experiment, verified |
| Stage only README | experiment | experiment | practice | retained |
| Unstage only README | experiment | practice | practice | retained |
| Restore only README | practice | practice | practice | experiment, retained and verified |

The table abbreviates the purpose value, not the entire file. Inspect `git status --short`, `git diff -- README.md` and `git diff --cached -- README.md` at each state. Use `git add -- README.md` only after inspecting the saved edit. After verifying the staged state, `git restore --staged -- README.md` normally replaces that index entry from HEAD, leaving the working file untouched. Verify that the staged diff is empty and the working edit is still intact. If the index and working file contain different edits (`MM`), if HEAD has changed or if another file is modified, do not proceed with the single-edit recovery exercise. Preserve every unique version and seek approved guidance.

**Exact backup check (read only):** after making the backup with the approved file manager or an understood exclusive-create copy method, substitute actual verified paths into the supplied inspection expression below. Run using the verified venv Python with `-c`; the two quoted paths are arguments to the expression. This compares bytes of the small synthetic files and prints a Boolean, not file contents. Verify it reports `True` and exits zero. If either path is missing or access fails, the check does not establish integrity.

```text
VENV_PYTHON -c "from pathlib import Path; import sys; print(Path(sys.argv[1]).read_bytes() == Path(sys.argv[2]).read_bytes())" "README.md" "../evidence-private/project/README-before-restore.md"
```

For a PowerShell path expression, use the call operator `&` with the actual executable. `VENV_PYTHON` is a placeholder, not a literal executable. The file argument after `README.md` must identify your actual unique external backup. The comparison's exit code alone is not a match: `False` can print with zero exit status. Record a backup digest or retain a second trusted comparison against the verified original edit for later integrity proof. Keep the backup private, not in Git. This inspection code is supplied; no independent programming is assessed.

**Authorization checkpoint immediately before restoration:** verify all of the following again, not merely from a previous screenshot:

- [ ] Intended repository root and original baseline HEAD are unchanged.
- [ ] Only the known README edit exists, saved and reviewed; no other tracked changes, conflicts or concurrent work. Any untracked or ignored entries are known synthetic/generated fixtures only.
- [ ] The index matches HEAD and both the full staged diff and the file's staged diff are empty.
- [ ] The working README still has exactly the intended edit, and the unique external backup matches it byte for byte.
- [ ] The external backup is accessible, outside the repository, and will not be overwritten or deleted by the operation.
- [ ] I explicitly authorize discarding this particular known working-file edit only, and understand that Git cannot guarantee recovery of an overwritten uncommitted version.

If any check is unverified, withhold restoration and mark the appropriate gate pending or requiring remediation. Only when all are satisfied, the single-file operation `git restore -- README.md` restores the working README from the index (now equal to HEAD). It replaces the working content. Do not use a wider pathspec, simultaneous staged/worktree restoration or a history-changing operation. Reinspect immediately after restoration: both full diffs empty, HEAD unchanged, README equals baseline, other tracked file fingerprints unchanged, expected ignored files still excluded, and the backup still contains the edit with the recorded digest. Rerun the program and environment health checks before proceeding. Never delete the backup merely because the working tree is clean.

**Exit evidence P07:** recorded before/edited/staged/unstaged/restored observations, verified external backup, authorization checkpoint, baseline ID and all invariant comparisons. H09, L06, C05. A claimed clean final state without recovery proof cannot establish this capability.

### Milestone 8 — Independently replay the documented core

**Problem:** The author's existing environment may hide a missing dependency, unstated manual action or configuration assumption.

**Work:** Preserve the original project and evidence. Select a fresh approved `module18-project-replay` sibling or approved local clone destination and separate evidence location; repeat preflight before writes. A second person with the prerequisite knowledge, or you independently, follows the submitted README only, using its referenced reviewed source files or self-contained fixture text. Record the assessed original revision and actual replay input inventory. Do not look at the author's existing `.venv`, `.git` directory or command transcript for a missing instruction. Do not provide an undocumented correction during the replay. A fresh local clone may obtain the recorded history; a new directory may initialize a new repository from the same safe files. In either case create a new environment and perform all core verification including Git and the guarded recovery exercise with a new separate backup. In a clone, inspect inherited history and remotes; no push, no network, no unreviewed hooks. Verify the baseline revision and intended local history; where the staged-review exercise needs repetition, use a fresh independently initialized repository from reviewed inputs rather than manufacturing a new unnecessary commit in the clone.

| Compare | Original observation reference | Replay observation reference | Interpretation required |
|---|---|---|---|
| Approved base/version/architecture | To complete | To complete | Same documented constraints or explained compatible differences |
| Source/configuration contents | To complete | To complete | All six reviewed inputs, compare bytes or document line-ending conversion |
| Runtime identity | To complete | To complete | Distinct fresh environment locations; correct prefix/base association |
| Package inputs and inventory | To complete | To complete | No application dependencies; compare bootstrap inventory and check results |
| Three execution contracts | To complete | To complete | Matching required line content, separate streams and status |
| Git baseline/state | To complete | To complete | Correct root, tracked paths, staged review and intended history; independent commit IDs may differ |
| Ignore and backup/recovery | To complete | To complete | Actual nontracking and verified safe state transitions in both roots |
| Documentation gaps and limits | To complete | To complete | No hidden instructions; document tested shell/platform and deviations |

If the reviewer encounters a missing instruction, incorrect output or safety blocker, stop the affected sequence and record the actual failure. Correct the README or procedure through reviewed changes in the original repository if needed, with a new meaningful commit and recorded reason. Repeat from a new approved blank location using only the updated README and reviewed inputs. Do not conceal a failed replay or silently change its evidence. Re-establish the recovery baseline if the assessed revision changes, repeat affected verification and the final health check. Reproduction does not require identical absolute paths or fresh commit IDs on separate independently initialized repositories. A same-machine replay establishes local reproducibility under the recorded conditions, not universal cross-platform equivalence.

**Exit evidence P08:** independent replay record with source revision, fresh identity, actual package/stream/status/Git/recovery observations, documentation gaps and differences; H10/L07/C06. A plan or old guided-lab screenshot is not a replay.

### Milestone 9 — Explain remote trust and dependency reproducibility

**Problem:** Local version control and reproducible packages are essential but often confused with hosted authentication and fully identical deployments.

**Required conceptual deliverable:** explain the difference between `clone`, `fetch` and `push`, between a remote branch and a local remote-tracking reference, and why a fetch does not normally update checked-out files. Draw the SSH trust path: server host key identifies the server, a trusted fingerprint verifies that identity, the user's private key stays protected and proves possession without transmitting the private key, the registered public key identifies the user's credential, and repository authorization separately controls actions. Unexpected host fingerprints require stopping and verifying with the authorized administrator/current official provider information, not blindly accepting the new key or disabling checks. An agent may hold a usable identity; it is not permission to share private keys. A local file-based Git transfer proves none of the network, host or account checks. No real key generation, account access or network login is required.

Explain the difference between declared dependencies (desired constraints), a `pip freeze` installed-state snapshot and a tool-managed lockfile (selected dependency resolution and metadata). pip can manage packages in an environment; uv can also manage project resolution, locking and synchronization. A lock does not guarantee identical OS, CPU, interpreter, external libraries, available artifacts or runtime behavior. No dependency beyond the standard library is required for the core.

**Optional A — actual local transfer in a simulated remote scenario:** only with separate authorization and sufficient space, prepare a fresh sibling `module18-project-remote.git` and optional `module18-project-clone`. Consult Lesson 11 and the guided lab. Initialize the bare repository locally, verify its default branch matches the source, and use a reviewed local filesystem destination only. Inspect all effective fetch/push URLs and configuration before transfer, including URL rewriting and unexpected remotes; stop if a target is not the exact approved local path for that operation. Prefer a disposable writer clone of the reviewed baseline to avoid changing the assessed repository configuration; its original local source is for reading only, and the newly named practice remote must target the approved bare repository for every push. Never push to the original project. Demonstrate named remote registration, pushing a reviewed local commit to the bare repository, cloning and fetching using only that path. A separate second reviewed synthetic documentation commit in the disposable writer can demonstrate changed remote-tracking state; do not change the assessed original baseline to demonstrate fetch. Compare actual commit IDs and working file states before/after fetch and explain why local transfer does not verify SSH. Do not push to GitHub, force push or connect to any network service. Record any omitted operation honestly. Keep the demonstration separate from mandatory replay; if a clone is used for replay, all Milestone 8 requirements still apply.

**Optional B — offline uv project:** only if an approved uv installation already exists and the interpreter is compatible, create a new sibling `module18-project-uv` with the supplied non-package declaration. It must not be the pip-managed environment or an existing project. Use fresh approved local paths and inspect uv environment/configuration routing, including `UV_PROJECT_ENVIRONMENT` and any active venv or workspace settings. Stop if target environment is ambiguous or outside the new project. No installs or downloads are authorized.

```toml
[project]
name = "module18-demo"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[tool.uv]
package = false
```

The Python floor is an illustrative project constraint, not a new minimum for all core tasks. Confirm installed uv supports the following flags via its local help. For each command use the verified installed base executable in place of the quoted placeholder (do not run the placeholder literally), from the separate project root:

```text
uv lock --offline --no-python-downloads --python "VERIFIED_BASE_EXECUTABLE"
uv lock --check --offline --no-python-downloads --python "VERIFIED_BASE_EXECUTABLE"
uv sync --locked --offline --no-python-downloads --python "VERIFIED_BASE_EXECUTABLE"
```

`--offline` prevents network access; `--no-python-downloads` prevents managed Python downloads; `--python` selects the approved existing runtime. `lock` writes a resolution record, `lock --check` checks freshness, and `sync --locked` verifies the lock and updates the intended environment without updating the lockfile. Sync may remove packages not declared by the project, so verify the fresh target and never use a global or core project environment. Save initial lock evidence before check and sync, verify exact bytes afterward, then inspect the new `.venv` identity and run a copy of the supplied Hello World in the isolated uv location. The uv environment need not contain pip by default. Do not install pip there merely to match the core. If a tool, artifact or compatible interpreter is unavailable, stop and record optional PENDING, with reason. This zero-dependency demonstration does not establish reproducibility of arbitrary third-party dependencies.

**Exit evidence P09:** mandatory conceptual explanation plus separately classified optional observations or reasons for omission. Optional live features add no points and are not mandatory practical gates. H05/H08/H12 should reflect actual core evidence and truthful limitations, not a claim of remote/uv execution that did not occur.

### Milestone 10 — Complete health verification, evidence and handoff

**Problem:** A successful isolated exercise is not an acceptance decision. Review the evidence together against the contract.

**Work:** Repeat H01–H12 after recovery and replay and after any relevant corrections. Verify the assessed root and revision, environment, dependency check, all three contracts, staged and unstaged state, ignored/nontracked dummy config, recovery and retained external backup, independent replay and README. Record exact actual limitations. Complete C01–C07 and L01–L08 independently of the numerical score. Use the 32 subcriteria and nine weights in `project-acceptance-criteria.md`; do not award points here using a second rubric. Preserve earlier failed observations and document remediation. Submit the D01–D08 deliverables with evidence references, local commit identifier, risks, blockers and the next authorized action. If the reviewer cannot reproduce the documented core, revise and replay from a blank approved environment. Do not declare acceptance on the basis of completion checkboxes or a provisional score.

**Exit evidence P10:** complete project-linked health, critical/core disposition, score sheet, sanitized handoff and reviewer decision. Follow the decision rules in Section 9 and the acceptance contract. No further curriculum phase is automatically authorized by the project result.

## 6. Author the README as a replay contract

### 6.1 Required sections (outline, not a finished solution)

Your README must let a reviewer reconstruct the exact local core without access to the original environment or these project instructions. Do not copy a complete earlier README or provide only links to prior labs. Use this outline to decide what the reader needs to know:

| README section | What the reviewer needs to be able to do |
|---|---|
| Title and purpose | Identify this workstation-readiness exercise and `Purpose: practice` baseline line. |
| Reviewed inputs | Identify the six tracked paths, supplied source text or included files, synthetic dummy/template requirements and no application dependencies. |
| Approved prerequisites | Check OS/architecture, shell, installed Python version/path selection, Git compatibility and authorizations; identify tested versus untested platforms. |
| Fresh location and scope | Choose empty non-repository root and separate private evidence, verify boundaries before writes. |
| Environment setup | Select verified base, create a fresh venv, inspect identity/prefix, verify pip association/inventory/check; no downloads required. |
| Execution | Run each supplied fixture with intended executable; capture separate streams and immediate native status; compare expected contracts. |
| Local Git | Verify ignore policy and dummy nontracking, explicit six-path staged inventory and content review, meaningful local baseline and actual history. |
| Safe recovery | Recreate one known edit only; make and verify unique external backup; stage, unstage, reverify and scoped restore; compare invariants. |
| Independent replay and verification | Repeat the documented core in a fresh directory or approved clone, capture evidence, compare and diagnose differences. |
| Troubleshooting and limits | Explain common failures, stop conditions, optional tooling, tested environment, no real credentials or remote access needed. |

Give actual commands for your tested shell in your authored README, with exact argument explanations and meaningful path substitutions. Include the safety checks for each state-changing operation. Explain how to create the harmless ignored `.env` separately without copying any private data. If the instructions use a supplied file, the file must be included in the reviewed input set. Do not require the reader to access private evidence to build the workspace. A path that works only on your machine is not portable documentation.

Do not attempt to embed the final commit's own hash into the README that is part of that same commit: changing tracked README text changes the snapshot and generally the resulting commit ID. Instead record the assessed revision in the separate evidence and handoff record; give the reviewer the reviewed source inputs linked to that revision. A later README correction gets a new reviewed commit and a new evidence linkage.

### 6.2 Documentation review questions

Before requesting replay, ask yourself: Can someone identify the required tools without an unspecified download? Is the difference between a base executable and the project's executable clear? Are exit codes and redirection described for the correct shell? Is the backup path clearly external and unique? Can the reviewer repeat the recovery without risking unknown work? Are expected results labeled as such? Are optional features separated from actual local-core requirements? Does the README specify how to stop if prerequisites fail? If any answer is no, improve the README and review it before the next replay.

## 7. Evidence portfolio and deliverables

### 7.1 Eight required deliverables

| ID | Deliverable | Minimum review material | Milestone evidence |
|---|---|---|---|
| D01 | Reviewed local repository | Six safe tracked files, stage/diff review, branch, commit ID, history and intended state | P02/P06/P07 |
| D02 | Fresh isolated environment | Approved base and venv identities, prefix comparison, package inventory and consistency | P01/P03 |
| D03 | Actual program execution evidence | Three separate stdout/stderr/status records and interpretations | P04/P08 |
| D04 | Verified safe recovery proof | Known edit, external backup, staged/unstaged/restored states, retained bytes/digest and unchanged baseline | P07/P08 |
| D05 | Independent reconstruction proof | Reviewed inputs/revision, independent README-only procedure, actual comparison and limits | P08 |
| D06 | Reproducible README | Complete author-written instructions and verified replay | P05/P08 |
| D07 | Learning notes and sanitized evidence report | Predictions, actual records, explanation, corrections, provenance and optional limits | P01–P10 |
| D08 | Health-check and handoff checklist | H01–H12, C01–C07, L01–L08, score/decision, risks and next action | P10 |

P01–P10 are suggested evidence-group labels, not new scoring items. D01–D08 are the same deliverables as the orientation and assessment contract. Preserve the local repository and fresh environment for authorized inspection; do not automatically deliver `.git`, `.venv`, raw logs, backups or the synthetic `.env`. Share only reviewed safe tracked inputs, sanitized reports and the authorized inspection route. If the owner specifically authorizes an alternative delivery method, inspect the contents and destination before sharing.

### 7.2 Suggested evidence layout

```text
evidence-private/project/                     # outside all repositories
├── inventory-and-scope.md                     # P01/P02
├── environment-and-packages.md                # P03
├── execution/                                # P04: fresh stream files per attempt
├── learning-notes.md                          # P05 and later corrections
├── repository-observations.md                 # P06
├── README-before-restore.md                   # P07: unique verified backup
├── recovery.md                               # P07: state observations
├── replay/                                    # P08: separate records, streams, backup
├── optional-tool-observations.md              # P09
├── health-check.md                            # P10
├── assessment-record.md                       # rubric template completed separately
└── sanitized-handoff.md                       # reviewed report for submission
```

This is a suggested learner-created evidence layout, not additional curriculum files or a completed submission. Use distinct attempt suffixes rather than overwriting records. Any backup used for replay must be distinct from the original backup. Keep original private evidence through review; sanitize a copy rather than destroying provenance. Do not collect unnecessary personal identifiers, secret values, unrelated configuration or complete environment dumps. A stable alias should preserve comparisons (e.g., `[project-python]` vs `[replay-python]`).

### 7.3 Blank observation template

Copy this template for each meaningful operation or evidence group. Do not pre-fill observations with the expected values.

```text
Observation ID / milestone:
Attempt ID / date and time with timezone:
Assessed revision or pre-commit phase:
Platform, shell, actual tool version:
Approved root / executable alias:
Classification (ACTUAL / EXPECTED / ILLUSTRATIVE / SUPPLIED / SIMULATED / PENDING):
Requirement / prediction:
Selected command or graphical action:
Arguments, target, read/write effect and reason:
Verified safety prerequisites:
Actual stdout/stderr or observation reference:
Immediate status if applicable:
Comparison and interpretation:
Evidence filename or approved inspection route:
Mismatch / remediation / assistance used:
Disposition and reviewer comment:
```

Use ACTUAL only for directly observed authorized operations, EXPECTED for the required contract, ILLUSTRATIVE or SUPPLIED for examples and given diagnostic evidence, SIMULATED for modeled external behavior, and PENDING when not observed. An actual local bare repository transfer can be recorded as ACTUAL local behavior inside a SIMULATED remote scenario; it cannot be labeled actual SSH authentication. Never use the example records to substitute for your own evidence.

### 7.4 Blank execution record (repeat for replay)

| Fixture | Source verified? | Actual stdout reference/content | Actual stderr reference/content | Actual native status | Expected vs actual / explanation |
|---|---|---|---|---|---|
| `hello.py` | | | | | |
| `failure.py` | | | | | |
| `wrong.py` | | | | | |

Record verified executable, root, capture shell/version and encoding, session time, source revision and attempt ID above the table. Keep evidence of both failed and corrected attempts. A captured status without source and runtime identity is insufficient to establish the contract.

### 7.5 Learning notes prompts

Describe one initially incorrect assumption about interpreter identity, one difference between status and behavior, one difference between staged and unstaged states, one reason for external backup and one limitation of reproducibility. For each, record your initial reasoning, actual evidence or supplied conceptual case, corrected mental model and what you will verify next time. If no mistake occurred, record a tested prediction and the evidence that supported it; do not invent an error. Explain what assistance was needed and how independence was re-established. Keep notes private and sanitized for review.

## 8. Troubleshooting and resource management

Diagnose from the nearest trustworthy observation. Do not change multiple components at once or retry a write without rechecking scope.

| Symptom | Likely boundary to inspect | Safe response and verification |
|---|---|---|
| Tool missing or unknown origin | Access/provenance | Record exact missing capability, request approved installation or use Track C; do not install globally. |
| Correct version but wrong prefix | Interpreter selection | Recheck actual executable and prefixes in editor and shell; invoke approved project executable directly and recheck pip. |
| Venv creation fails | Base capability, permissions, capacity | Inspect error without exposing unrelated paths; check supported installation/venv bootstrap and free space; use fresh attempt after authorized correction. |
| pip points outside project | Runtime/package association | Use verified project executable with `-m pip`; inspect prefix and pip path, do not repair global Python. |
| `pip check` fails | Declared dependency consistency | Record failure and inventory; investigate approved inputs and recreate minimal fresh environment if authorized; never install random packages to silence error. |
| Script not found | Cwd or filename | Inspect intended root and saved file; correct cwd or explicit path; rerun with verified executable. |
| Status changed before recording | Shell capture | Mark status missing; repeat the harmless fixture and capture immediately in new evidence files. |
| Negative test returns 3 | Expected supplied behavior | Compare stderr/stdout; if contract matches, negative test succeeds despite nonzero process status. |
| Zero status with wrong output | Behavioral contract | Compare actual stdout; explain mismatch; do not edit provided `wrong.py`. |
| Unexpected Git root or routing | Repository scope | Withhold initialization or write, preserve existing work, request clean approved context. |
| Dummy `.env` not ignored | Ignore policy | Review effective rule/precedence; correct before staging, then verify index and committed inventory. If it was already tracked, preserve evidence and obtain safe reviewed remediation. |
| Template ignored unexpectedly | Rule precedence/parent | Examine rule order and parent path; ensure safe value-free template and verify eligibility before staging. |
| Unknown file staged | Index review | Do not commit. Inspect exact scope and seek safe selective correction; do not discard working files. |
| `MM`, conflict or unexpected HEAD | Recovery preconditions | Stop restore, preserve distinct versions and obtain reviewed recovery plan; never apply the one-edit exercise. |
| Backup not equal or inaccessible | Evidence integrity | Do not restore. Preserve both copies and obtain a verified new backup; record failure. |
| Replay needs an undocumented action | README/input contract | Record failure, correct reviewed documentation and repeat from blank authorized location. |
| Optional tool unavailable offline | Access/compatibility | Record pending reason and conceptual explanation; no download or paid service. |
| Real credential suspected | Security boundary | Stop sharing and avoid disclosure; notify authorized owner, arrange rotation/revocation; actual incident requires STOP. |

Clean up only your explicitly identified disposable resources after review and according to authorized retention policy. Close temporary shells and local processes; retain the repository, replay and backup while assessment or recovery proof is needed. Do not remove the only copy of evidence. Before any later removal, verify exact path, scope, ownership, contents, retention approval and remaining copies using the approved file manager or other reviewed method. Do not use broad recursive deletion, repository cleanup or delete existing environments to recover storage. If space is low, stop optional work and request an approved cleanup plan. No costs beyond ordinary local workstation use are required.

## 9. Acceptance, mastery and curriculum handoff

### 9.1 Apply the existing scoring contract

Use `project-acceptance-criteria.md` as the sole project scoring authority. Its nine weighted areas total 100: authorization/provenance (10), editor/workspace identity (10), interpreter/venv (15), package management/reproducibility (10), quality tools/execution (10), Git/local history (15), remote/SSH/secrets (10), safe recovery (10), documentation/handoff (10). The 32 subcriteria use their specified binary point awards; no additional project points or alternate rubric apply here. Score conceptual alternatives separately; they cannot certify actual local readiness.

| Decision | Requirement |
|---|---|
| STOP | Actual unresolved safety/integrity incident or mandatory STOP disposition; suspend assessment and obtain authorized remediation. |
| PENDING | Missing mandatory evidence/gate or incomplete score sheet, even with a provisional score of 85 or more. Record known deficiencies too. |
| REMEDIATE | No unresolved STOP/pending item but failed mandatory verification or practical score below 85; correct and retest. |
| PASS | Complete practical score at least 85/100, all C01–C07 PASS, all L01–L08 COMPLETE and all mandatory H01–H12 requirements PASS. |

Apply in that order. Optional missing tools do not block core acceptance if mandatory evidence and conceptual explanations are satisfied. Do not assume a numerical score compensates for missing practical work. Any assessment pertains only to the recorded revision and environment, not to an unseen institutional assessment or a general production security certification.

### 9.2 Final health record (blank)

| Gate | Required verification | Disposition | Evidence ID / reason |
|---|---|---|---|
| H01 | Authority and provenance | | |
| H02 | Workspace identity | | |
| H03 | Interpreter identity | | |
| H04 | Isolation | | |
| H05 | Dependency consistency | | |
| H06 | Execution | | |
| H07 | Git integrity | | |
| H08 | Credential protection | | |
| H09 | Recovery | | |
| H10 | Reproduction | | |
| H11 | Documentation | | |
| H12 | Limitations and next actions | | |

Use PASS, REMEDIATE, PENDING or STOP. Fill actual evidence for the assessed revision, original and replay. In particular H12 can pass with truthful optional omissions; it does not turn a missing mandatory check into PASS. Record status of the other gates independently:

| Critical gate | Requirement | Disposition / evidence |
|---|---|---|
| C01 | Authorized scope | |
| C02 | Verified intended root and venv | |
| C03 | Correct execution contracts and negative-fixture interpretation | |
| C04 | No real credentials in evidence/repository | |
| C05 | No destructive recovery or unauthorized modification | |
| C06 | Independently repeated core workflow | |
| C07 | Truthful evidence classification | |

| Local-core item | Requirement | Disposition / evidence |
|---|---|---|
| L01 | Approved inventory and fresh root | |
| L02 | Base/venv identity and pip checks | |
| L03 | Actual three execution contracts | |
| L04 | Reviewed Git staging and history | |
| L05 | Synthetic configuration exclusion and safe evidence | |
| L06 | Verified actual recovery | |
| L07 | Independent README-only core replay | |
| L08 | Project evidence, notes, health and handoff | |

For L items use COMPLETE, REMEDIATE, PENDING or STOP. These tables are summaries, not substitutes for the detailed scoring/verification sheet in the acceptance contract. Resolve contradictory evidence before assigning PASS or COMPLETE. Repeat relevant failed tasks safely and repeat the final health check after remediation.

### 9.3 Final handoff packet (blank template)

```text
Project name: Bootstrap and Verify a Clean Python Workspace
Review date/time/timezone:
Authorized access track and scope:
Assessed revision / branch:
Approved input delivery and local inspection route:
Tested OS / architecture / shell / tools:
Base and project interpreter aliases:
Replay location / revision / interpreter alias:
D01-D08 delivery references:
P01-P10 evidence references:
Core execution contracts and recovery summary:
Independent replay outcome and differences:
H01-H12 / C01-C07 / L01-L08 dispositions and evidence:
Practical rubric score (or incomplete):
Separate conceptual score, if applicable:
Optional tool observations / omissions / limitations:
Known defects, risks, blockers and remediations:
Evidence sanitization review and backup retention:
Acceptance decision (PASS / REMEDIATE / PENDING / STOP):
Reviewer / self-review method and unresolved review items:
Next authorized action:
```

Do not put personal absolute paths or real credentials into the shared packet. A self-review should be explicitly identified as such, not represented as an independent human reviewer. A local commit ID identifies a recorded snapshot but is not an approval, signature or proof of remote transfer.

### 9.4 Formative defense (answer before reviewing the explanations)

Use these questions in addition to the rubric; they carry no extra numerical points. Demonstrate reasoning with your own evidence references.

1. Why is a command lookup and version string not sufficient proof of interpreter identity?
2. Why is a fresh venv not a security sandbox and why should it not be copied to replay?
3. What does an empty `pip freeze` or successful `pip check` actually establish?
4. Why does the `failure.py` negative test succeed even though its process exits nonzero? Why does `wrong.py` fail the Hello World contract?
5. Which tools address layout, configured static diagnostics and runtime variable inspection? Why are behavioral checks still needed?
6. Why does an ignore rule alone not prove the absence of a secret in Git history?
7. Which state does `git restore --staged -- README.md` change? What must you verify before restoring the working file?
8. How do you demonstrate unchanged HEAD, unchanged unrelated files and preserved backup after recovery?
9. What is the distinction between a user's public key, private key, host key verification and repository authorization?
10. What does a local remote simulation or zero-dependency uv lock prove, and what does it not prove?
11. How would you respond if the reviewer needs an undocumented command to complete the replay?
12. If the score is 91 but a mandatory replay is pending, can you claim project or Stage 1 readiness?

**Review explanations (after attempting):**

1. Command resolution, executable, runtime prefix, base prefix and actual package association are distinct observations. Equal versions can represent different environments.
2. A venv provides package-context isolation under the same OS permissions; it is not a security boundary. Generated paths and binaries may be platform/location dependent, so create a fresh environment from documented inputs.
3. Default freeze may omit bootstrap tools; it reports installed state, not resolution. `pip check` verifies declared installed-package dependency compatibility, not full security or all program behavior.
4. The intentional error meets its negative test's expected stderr and code 3; process success is false. `wrong.py` exits zero but emits the wrong output for the Hello World contract.
5. Formatter, linter and debugger address layout, selected static findings and runtime observation respectively. Their coverage is limited; verify the actual required behavior separately.
6. Ignore rules mainly affect untracked-path selection. Inspect the index, committed tree and reviewed history; protect credentials before staging. A genuinely exposed credential requires safe incident response, not just an ignore rule.
7. It normally updates the index from HEAD and preserves the working edit. Recheck scope, HEAD, known-only edit, empty staged diff, no concurrent/conflicting work, verified external backup and explicit approval before file-scoped restore.
8. Compare actual pre/post commit IDs, other tracked file fingerprints, full diffs/status, restored README baseline and retained backup digest/content. A clean status alone is not enough.
9. The public key can be registered with the provider; the private key remains protected. Verify the server host key against a trusted fingerprint. Successful authentication does not grant all repository permissions.
10. Local transfer verifies local Git state exchange only; no SSH/account proof. A zero-dependency lock exercise verifies that specific offline declaration/resolution/sync workflow, not arbitrary artifacts, platforms or identical behavior.
11. Preserve the failure, update reviewed documentation, record a new revision if needed and repeat the affected core from a fresh authorized location with README only.
12. No. Project readiness is PENDING regardless of the score. Even a project PASS does not by itself certify Stage 1 entry; the remaining module review and Stage 0 capstone criteria still apply.

### 9.5 Completion checklist and next curriculum file

- [ ] D01–D08 delivered or explicitly marked incomplete with reasons.
- [ ] Original and replay evidence generated independently; no copied environments or prior laboratory observations.
- [ ] Exact supplied fixtures unchanged; three contracts verified and interpreted.
- [ ] Recovery completed only under authorized safeguards, verified backup retained.
- [ ] README-only replay independently completed and documented, or pending with corrective plan.
- [ ] Assessment record scored using the existing contract; gates and decision are consistent with evidence.
- [ ] Private evidence retained safely; shareable report sanitized.
- [ ] Formative defense completed; remaining skill gaps mapped to lessons and relevant retests.

When the project work is ready for review, consolidate your learning in `../learning-notes.md`, then attempt `../practice-questions.md` and complete `../module-review-and-mastery-check.md` in the scheduled learning order. If project evidence remains pending, retain the blocker and remediation plan; conceptual study may continue within authorization but does not convert practical readiness to PASS. Complete the integrated Module 19 capstone and applicable Stage 0 exit/Stage 1 entry requirements before representing yourself as ready for Stage 1 Linux Fundamentals. Independent Python programming belongs to later learning, not this project.
