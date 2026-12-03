# Projects — Bootstrap and Verify a Clean Python Workspace

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `Projects/README.md`

## 1. Project brief and learning outcomes

### 1.1 The engineering problem

Imagine that a colleague receives three tiny Python programs and a set of setup instructions. The colleague must be able to create an isolated development environment, identify the interpreter that actually runs each program, determine whether each result satisfies its intended behavior, maintain a trustworthy local history, and recover a known mistake without losing unrelated work. The colleague should not need your existing computer configuration, account, absolute home directory, old virtual environment or undocumented knowledge to repeat the essential workflow.

Your final Module 18 project is to prepare and deliver that workspace. You are **not building a Python application**. You are demonstrating that you can establish, inspect, reproduce, protect and hand over a clean development workspace before formal programming studies. Use the provided program text unchanged; do not invent algorithms or add application dependencies.

A clean workspace is one with a known boundary, reviewed files, deliberate configuration and an explained repository state. A secure workspace in this exercise means that you followed authorized, bounded procedures and kept real sensitive information out of the repository and reports. It does not mean that a comprehensive security assessment has been performed. A reproducible workspace is one whose documented inputs and steps allow a fresh reconstruction to satisfy the required execution contract; it does not imply byte-identical environments on all operating systems.

### 1.2 Learning objectives

By completing the project, you should be able to:

- Plan a workstation setup within a defined authorization, resource and tool-provenance boundary.
- Reconcile the editor, shell current working directory, project root and Git root; explain the roles of the editor, shell, OS and interpreter.
- Identify the approved base Python, create and verify an isolated project environment and inspect its package state without changing global configuration.
- Demonstrate the three supplied program contracts, including an expected nonzero failure and an incorrect result with a zero exit status.
- Explain formatter, linter and debugger responsibilities and limitations; use approved tools where available or reason from supplied examples.
- Establish a reviewed local Git history, prove synthetic configuration is not tracked, and demonstrate safe selective recovery of a known change.
- Explain the difference between dependency declarations, installed inventories and lockfiles; reconstruct the workspace using documented inputs rather than copying generated state.
- Explain remote Git operations and SSH user authentication, server identity and repository authorization separately.
- Deliver a reproducible README, sanitized evidence report, learning notes, local commit identifier and a handoff checklist, including blockers and the next authorized action.

### 1.3 Why this matters in engineering

The same discipline prevents wrong-interpreter errors in backend services, notebook/kernel mismatches in ML experiments, dependency drift in data-processing jobs and accidental credential commits in AI applications. A team can review a known source revision, reconstruct its environment and compare behavior before making a change. This project models that basic engineering practice using harmless local fixtures, not a production deployment. A successful local project is a foundation, not evidence of production security, distributed-system reliability or advanced programming mastery.

## 2. Curriculum position and project sequence

### 2.1 Relationship to the previous learning phases

| Phase | What it establishes | What it does not establish by itself |
|---|---|---|
| Lessons 01–16 | Conceptual models and targeted exercises | Independent integrated capability |
| Guided laboratory | Ability to follow a safe integrated workflow | Independent problem-solving and delivery |
| Independent laboratory | Ability to choose commands, predict and explain observations | Final project acceptance |
| Final project | A fresh, documented workspace and reviewable evidence | Completion of the entire Stage 0 curriculum |
| Module review and mastery check | Module-level synthesis and readiness assessment | Automatic admission to later stages |

Use these three project files in the following order, not alphabetical order:

| Order | File | Responsibility |
|---:|---|---|
| 1 | `Projects/README.md` (this file) | Understand the problem, scope, deliverables, safety and review process. |
| 2 | `Projects/project-acceptance-criteria.md` | Read the assessment contract, scoring, critical gates and evidence requirements **before building**. |
| 3 | `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md` | Execute the assessed practical project and prepare the delivery packet. |

The project does not replace `learning-notes.md`, `practice-questions.md` or `module-review-and-mastery-check.md`. The private project learning notes you create are your observations, not edits to the curriculum's `learning-notes.md` file.

### 2.2 Prerequisite readiness

Use the previously completed material as a reference. Revisit a gap rather than guessing an unfamiliar write command.

| Lessons | Required prior capability | Project application |
|---|---|---|
| 01–03 | Editor/IDE, terminal, workspaces, trusted extensions | Open and verify the correct folder and inspect saved files. |
| 04–06 | Trusted interpreter, executable selection, PATH and venv | Select and prove the intended Python environment. |
| 07–08 | pip, uv, declarations, inventory, lock and rebuild | Inspect package state and independently reproduce the environment. |
| 09 | Formatter, linter, debugger and behavioral checks | Explain distinct tool responsibilities using a known example. |
| 10–12 | Git states, remotes, SSH and credential protection | Maintain a reviewed local history without real credentials. |
| 13–14 | README, notes, streams and exit status | Document an executable setup and evaluate all three fixtures. |
| 15–16 | H01–H12, both diffs, external backup and recovery | Verify readiness, restore one known change and recheck health. |

Complete the guided and independent laboratories, or record blockers accurately. A missing practical prerequisite remains pending; conceptual preparation may continue, but it cannot certify live readiness. A previous safety incident must be resolved through the authorized escalation and remediation process before retesting.

## 3. Project scope, access tracks and constraints

### 3.1 Select the access track

Retain the four tracks in `Labs/README.md`. The track records the actual available capability, not a different standard of honesty.

| Track | Available resources | Appropriate work |
|---|---|---|
| A | Authorized local computer, approved editor (e.g. VS Code), shell, Python with venv and pip, Git | Complete the live local core; observe editor selection and approved quality tools when available. |
| B | Restricted device with approved editor, terminal, Python and Git | Equivalent core with explicit executable paths; record unavailable graphical checks separately. |
| C | Read-only environment, missing mandatory tools or no authorized execution access | Prepare design, predictions, command plan and simulated reasoning; leave all unobserved local gates pending. |
| D | Already approved uv and/or optional remote capability | Supplement A or B using a separate offline uv exercise or local bare remote; never replace the mandatory local core. |

A GitHub account, live SSH connection, GUI debugger, formatter, linter, uv, GPU, container, VM, administrator account, cloud service or paid subscription is not a mandatory local-core dependency. Quality-tool and remote concepts remain required even when their live demonstrations are unavailable. An approved terminal and plain-text editor are sufficient for the equivalent core if all local execution and Git capabilities are present.

### 3.2 Tool and platform compatibility

| Component | Requirement and verification |
|---|---|
| OS / hardware | Supported desktop or equivalent authorized environment; record actual OS, architecture and shell. Do not assume all platforms behave identically. |
| Storage | Measure available capacity and any quota for the fresh project, replay environment and small evidence files. Optional clone and uv may consume additional storage. Do not assume a fixed environment size. |
| Python | Existing approved compatible Python 3 with `venv` and pip bootstrap support. Record the full version and base executable. Some OS-managed distributions require an approved venv component; do not replace system Python. |
| Git | Installed Git supporting `restore`; use Git 2.28+ if following the taught `git init -b main` form. Record actual version, local identity policy and any enforced signing/hooks. |
| Shell | PowerShell on Windows, Bash/zsh on Linux/macOS, or a verified equivalent. Use the appropriate syntax; do not paste one shell's commands into another. |
| Editor | Approved editor; inspect the actual selected interpreter if supported. Avoid unapproved extensions and unreviewed workspace tasks. |
| Package manager | pip associated with the selected project interpreter. Optional uv must already be approved, with offline/no-download behavior verified for its installed version. |

The core fixtures need no third-party application packages. The environment may still contain bootstrapped tools such as pip; inventory depends on the base runtime and its version. A venv normally separates packages, not filesystem permissions, network access or operating-system privileges. It is not a security sandbox.

### 3.3 Authorization and safety contract

Before beginning any project work, confirm permission for the exact private practice directory and tools. Read the acceptance criteria first. Use existing approved installations where possible. Do not install or upgrade software, modify global PATH, change global Git configuration, bypass OS-managed Python protections, weaken security controls, change signing or hook policies, use elevated privileges, connect to a remote service or incur costs without the relevant authorization. If required access is missing, record the blocker and stop at the permitted design stage.

Use only the supplied programs and previously taught, understood inspection commands. Inspect source and saved files before executing or staging. Never use real API tokens, passwords, private keys, personal records or customer data. The `.env` fixture is only a fictional marker. Do not run unrelated code from a repository, extension, README or generated task. Restricted Mode in VS Code is a protective mechanism, not a substitute for source review.

Only the known README edit in the recovery task may be deliberately discarded, and only after verifying its separate backup and all preconditions in Section 6. Do not use broad staging, force-add, repository-wide restore, hard reset, clean, forced checkout or history rewriting as shortcuts. Do not disable enterprise policies to make a test pass. An unexpected repository, mixed staged/unstaged state, unknown change, conflict, missing backup or unexpected remote destination requires stopping and investigating.

If a real credential is exposed, stop sharing and further Git operations, notify the authorized owner/security contact and arrange revocation or rotation through the appropriate process. Adding an ignore rule does not erase tracked content or existing history. Do not attempt unsupervised history rewriting or include the credential in the incident report.

## 4. Expected project architecture and workspace boundaries

### 4.1 Logical components

```text
Approved OS and tools
    |
    +-- editor / file manager --> reviewed, saved project files
    |
    +-- shell at project root --> explicit .venv interpreter
    |                                 |
    |                                 +-- supplied scripts
    |                                 +-- stdout / stderr / exit status
    |                                 +-- interpreter-bound pip inspection
    |
    +-- Git repository --> working tree --> index --> local commit
    |                         |                         |
    |                         |                         +-- reviewed file history
    |                         +-- verified external README backup
    |
    +-- private evidence outside repositories --> sanitized handoff
    |
    +-- fresh replay location --> reconstruct from documented inputs
    |
    +-- optional local bare remote / clone and separate offline uv project
```

The shell launches the actual interpreter; selecting an interpreter in the editor does not prove that the terminal is using it. Git records reviewed source content, not running processes or the entire machine. Evidence records explain observations and are not substitutes for the source revision. The reconstruction tests the documentation and input contract, not whether an existing environment can be moved.

### 4.2 Learner-generated practice layout (illustrative)

```text
module18-practice/                            # approved private parent
├── module18-guided/                          # preserve; do not reuse
├── module18-independent/                     # preserve; do not reuse
├── module18-project/                         # new final project repository
│   ├── hello.py                              # reviewed supplied source
│   ├── failure.py                            # reviewed supplied source
│   ├── wrong.py                              # reviewed supplied source
│   ├── README.md                             # learner-authored setup contract
│   ├── .gitignore                            # reviewed exclusion rules
│   ├── .env.example                          # value-free template
│   ├── .env                                  # synthetic only; ignored
│   ├── .venv/                                # new generated environment; ignored
│   └── .git/                                 # new local repository metadata
├── module18-project-replay/                  # new reconstruction, not old state
├── evidence-private/
│   ├── guided/                               # earlier evidence; preserve
│   ├── independent/                          # earlier evidence; preserve
│   └── project/                              # new private records and backup
├── module18-project-remote.git/              # optional bare repo (local only)
├── module18-project-clone/                    # optional clone (local only)
└── module18-project-uv/                       # optional separate uv project
```

This diagram is the intended practice arrangement, not the educational project tree and not a report of existing directories. A separately created `.venv-rebuild/` inside a verified new replay location is also acceptable when documented; ignore generated environments in any repository. The core project should track exactly the six reviewed source/documentation/template files shown above. The evidence report and learning notes are separate deliverables, kept private and sanitized for review rather than added to Git automatically. Never create `.git` or a venv directory by copying existing generated metadata. The optional bare repo, clone and uv project must be separate from the core project. These names are local practice conventions, not extra curriculum files.

### 4.3 Preflight checklist before writes

- [ ] Read `project-acceptance-criteria.md` and the project execution brief before building.
- [ ] Verify authorization, tool provenance, OS, architecture, shell, versions, storage and any restrictions.
- [ ] Confirm `module18-project` and replay are fresh empty directories (including hidden entries), with no links to unrelated locations or existing work. Inspect their actual paths and ancestors. If already used, preserve the old attempt and select an approved uniquely named fresh location; record the change.
- [ ] Establish that no existing repository owns the new directory or any ancestor. Check unusual Git routing/configuration, including presence of `GIT_DIR`, `GIT_WORK_TREE` and `GIT_INDEX_FILE`, without printing sensitive values. Stop for unexpected routing, errors or unverified ancestors; do not unset security controls.
- [ ] Identify the actual approved base interpreter; verify its version and normal base prefixes, and confirm venv capability. A version string alone does not identify an environment.
- [ ] Confirm the separate evidence directory is private, writable and outside every repository. A folder name alone does not protect data; consider permissions, sharing and synchronization.
- [ ] Confirm the prior guided and independent workspaces and reports are not inputs to be copied wholesale. Reuse only supplied fixture text and the learned documentation structure.

#### Representative read-only inspection commands

These are reminders for preflight and later review, not a complete project solution. Run commands one at a time in the appropriate authorized shell; resolve each failure before proceeding. The lab orientation and numbered lessons give full platform-specific procedures. Before using a launcher, confirm it selects an installed approved runtime without triggering downloads. Below, `python` stands for the already verified executable or command; substitute the actual one on your device.

| Inspection | Command or action | Interpretation and boundary |
|---|---|---|
| Current folder | Bash/zsh: `pwd`; PowerShell: `Get-Location` | Compare with intended physical project path and inspect any links. A prompt or directory basename is insufficient. |
| Hidden entries | Bash/zsh: `ls -la`; PowerShell: `Get-ChildItem -Force` | Inspect only the new authorized directory; `-a` / `-Force` include hidden entries. Do not remove unexpected files. |
| Git availability | `git --version` | Record installed version; does not prove correct repository routing. |
| Existing repository | `git rev-parse --show-toplevel` | If successful in a new folder, it reports a repository root: stop and investigate. The expected no-repository failure is evidence only with other preflight checks; not every error means absence of Git. |
| Base identity | `python --version` and `python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"` | `-c` executes the supplied short inspection; normal base prefix equality is expected for the chosen base runtime. Verify actual path and provenance separately. |
| venv availability | `python -m venv --help` | `-m` selects the module, `--help` requests usage. Does not create an environment or prove that pip bootstrapping will succeed. |
| Environment identity (after creation) | Run the same prefix inspection through `.venv/bin/python` (Bash/zsh) or `& .\.venv\Scripts\python.exe` (PowerShell) | Intended project interpreter and prefix should correspond to the fresh environment; its base prefix identifies the base installation. No activation required. |
| Package consistency (after creation) | `.venv/bin/python -m pip --disable-pip-version-check check` or `& .\.venv\Scripts\python.exe -m pip --disable-pip-version-check check` | `check` verifies installed distributions' declared dependencies; status 0 indicates that check passed, not universal security or reproducibility. `--disable-pip-version-check` disables periodic version checks. No installation requested. |
| Git review (after initialization) | `git status --short`, `git diff`, `git diff --cached`, `git ls-files` | Inspect non-ignored state, working tree vs index, index vs HEAD (or new staged contents before first commit), and index paths. No staging or restore is requested. |
| Known commit (after commit) | `git rev-parse --verify HEAD` | Resolve the current commit reference. A valid ID identifies a snapshot; it is not proof of safety or a remote upload. |

Use `df -h .` on Bash/zsh for filesystem capacity or `Get-PSDrive -PSProvider FileSystem` in PowerShell for available filesystem drives; measure the intended location, not another drive. Quotas and policy restrictions may further limit capacity. Use the file-manager or approved equivalent when command availability differs. Record unsupported checks as pending or verify using an equivalent approved method; do not fabricate a successful result.

## 5. Project deliverables and execution milestones

### 5.1 Minimum deliverables

| Deliverable | Required content | Review evidence |
|---|---|---|
| D01 — Local repository | Six reviewed files: three supplied scripts, README, `.gitignore`, `.env.example` | Root, exact tracked/staged paths, reviewed diff, branch, commit identifier and final state |
| D02 — Fresh isolated environment | Project-specific `.venv`, ignored and not copied from earlier work | Approved base version/path, actual environment prefix/executable, interpreter-bound pip inventory and check |
| D03 — Execution evidence | Actual stdout, stderr and immediate exit status for the three unchanged fixtures | Separate stream records and interpretation of each expected contract |
| D04 — Safe recovery proof | Known saved README edit, verified external backup, staged/unstaged/restored states | Both diffs, exact backup verification, HEAD unchanged, other files unchanged, retained backup |
| D05 — Reconstruction proof | New environment in a clean replay directory or fresh authorized local clone | Documented input revision, commands, actual runtime identities and matching core execution contracts |
| D06 — README | Shareable project purpose, prerequisites, complete setup/run/verification and troubleshooting | A second person or independent self-review can follow it without hidden manual actions |
| D07 — Learning notes and sanitized evidence report | Predictions, observed results, explanations, failed attempts, evidence IDs and limitations | Traceable observations; no real secrets or unrelated private information |
| D08 — Handoff checklist | All H01–H12, critical-gate disposition, commit ID, blockers, risks and next authorized action | Clear review decision, including remaining pending work |
| Optional — Remote/uv records | Local bare remote/clone simulation and separate offline uv exercise if available; otherwise reason for not performing | Explicit simulation/observed/optional classification; no claim of live GitHub or cross-platform locking proof |

A commit identifier is not a substitute for the repository, and a screenshot is not a substitute for reproducible instructions. Do not deliver `.venv`, `.git`, private backup or raw private evidence by default. Retain the local repository for authorized review and share only the reviewed tracked content or a specifically authorized local inspection, along with the sanitized report.

### 5.2 Ten project milestones

Use the detailed project file for execution. This table is a planning map, not an alternate command-by-command solution or grading rubric.

| Milestone | Work to complete | Exit evidence |
|---:|---|---|
| 1 | Inventory authorization, provenance, platform, architecture, storage and access track. | Written scope, restrictions and tool versions. |
| 2 | Create the new project root, copy provided text, inspect editor and shell contexts, verify interpreter. | Fresh root and reviewed fixture inventory, with correct base identity. |
| 3 | Create and inspect the fresh environment; verify pip association and dependency consistency. | Distinct environment prefix and actual package inspection. |
| 4 | Execute all fixtures and separate stdout, stderr and status; explain why zero can mislead. | Three actual contract comparisons. |
| 5 | Write README and learning notes; explain quality tools using observations or supplied examples. | Reproducible instructions and explanation of formatter/linter/debugger roles. |
| 6 | Initialize Git in the verified root only; verify exclusions; stage named files, inspect and commit. | Exact safe tracked inventory, branch, commit and reviewed diff. |
| 7 | Make one known README edit; back up, stage, unstage and restore within the recovery safety contract. | Before/staged/unstaged/restored evidence with retained verified backup. |
| 8 | Reconstruct using a fresh environment or clean clone without copying generated venv. | Replay report against documented input and output contracts. |
| 9 | Explain SSH authentication/host verification and dependency declaration vs lock. Demonstrate optional local remote and uv only if available. | Conceptual explanations plus separately classified optional results or pending reasons. |
| 10 | Repeat health check, assemble handoff, record risks and request review. | H01–H12 and critical gates with traceable evidence; safe next action. |

### 5.3 Fixed execution contract

Reuse the exact `hello.py`, `failure.py` and `wrong.py` source text from the guided/independent lab and Lesson 14. Do not modify the scripts to make a result pass. The values below are **EXPECTED**, not observations from your computer. Compare line content, allowing for platform-specific line endings; record the actual encoding/stream capture limitations if relevant.

| Supplied fixture | Expected stdout | Expected stderr | Expected process status | Meaning |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Meets the Hello World contract. |
| `failure.py` | Empty | `Synthetic failure` | 3 | Intentional failure; the negative fixture passes its own expected test, not a successful process. |
| `wrong.py` | `Goodbye` | Empty | 0 | Successful process termination but fails the Hello World output contract. |

Capture the status immediately: Bash/zsh uses `$?`; PowerShell uses `$LASTEXITCODE` for these native processes (its `$?` is Boolean). Preserve the status before another command changes it. Separate stream files belong in fresh private evidence paths; a combined terminal pane does not establish stream separation. Verify interpreter identity before claiming any output. Explain a mismatch without editing the supplied program.

Use the harmless `.env` marker `DUMMY=NOT_A_SECRET` and value-free `.env.example` (`DUMMY=`) as in the labs. Verify `.env`, `.env.*` variants, virtual environments, Python caches/bytecode and the illustrative private-evidence location are excluded; `.env.example` remains eligible only after reviewing its content. The actual evidence remains outside all repositories. Ignore patterns affect normal untracked-file selection, not previously committed history. The verified index and committed snapshot—not an ignore rule alone—are the evidence of non-tracking in this exercise.

## 6. Non-negotiable recovery and reconstruction controls

### 6.1 Recovery is a state transition, not a deletion exercise

The expected model, using the known README purpose line, is:

| State | Working file | Index | HEAD | External backup |
|---|---|---|---|---|
| Committed baseline | `practice` | `practice` | `practice` | Not yet created |
| Saved known edit | `experiment` | `practice` | `practice` | Create and verify edited file copy |
| Stage known edit | `experiment` | `experiment` | `practice` | Preserved |
| Selectively unstage | `experiment` | `practice` | `practice` | Preserved |
| Restore known file | `practice` | `practice` | `practice` | Preserved, still contains edit |

The labels represent the value of the README purpose field, not entire files or actual observations. Use `Purpose: practice` as the baseline and the known synthetic change specified in the detailed project file. A normal selective unstage uses HEAD as its source and the index as its destination; a plain file-scoped restore normally uses the index to replace working-tree content. These are different operations. If staged and unstaged edits differ, both can contain unique work; this single-edit procedure is not suitable.

Before any deliberate restore: verify the exact new repository root, valid baseline commit, intended single-file change, absence of other work/conflicts/concurrent edits, empty staged diff after unstaging, retained working edit, and a separate uniquely named backup whose bytes match the saved edited file. Reverify backup immediately before restore and explicitly authorize discarding only that known edit. If any verification is unavailable, leave recovery pending. After restoration, verify both diffs, original HEAD, the other tracked files, synthetic ignore behavior and external backup contents. A visual comparison alone is not exact byte verification. Follow Lesson 16 and the detailed project file for the specific commands and safe comparison procedure. Git cannot guarantee recovery of an untracked file or an overwritten uncommitted version.

### 6.2 README-only replay is an independent test

The deliverable is not complete merely because the original `.venv` runs the program. Give the reviewer the reviewed source files and README (or a self-contained README containing exact fixture text), identify the final revision, and use an approved empty location. A second person or you independently from a clean directory should follow the README **without consulting the old workspace or a hidden walkthrough**. All necessary environment, execution, Git inspection/recovery and verification steps must be discoverable from that README; include safe prerequisites and recovery safeguards if the reviewer repeats the recovery demonstration. It is acceptable for the README to specify the included source files, but those inputs must be provided.

The replay creates a fresh environment using the documented approved base; it does not copy `.venv`, `.git` or previous evidence. An approved local clone can reconstruct Git metadata from the reviewed history; it does not reuse the original repository's generated state as a copied folder. A clean-directory replay that also demonstrates Git/recovery may initialize a new independent local repository following the README; its commit ID may differ even with identical file contents. Record the original revision and the replay's actual history separately. Preserve both workspaces and reports.

| Review dimension | Compare | Do not infer |
|---|---|---|
| Inputs | Reviewed file contents, base version, architecture, documented setup | Same executable path or binary identity across devices |
| Isolation | Intended fresh environment prefix and package association | A venv is a security sandbox |
| Packages | Inventory and declared dependency health | A freeze snapshot is a complete portable lock |
| Behavior | All three stdout/stderr/status contracts | Zero status proves correct output |
| Git | Root, reviewed files, ignore behavior, actual commit and final state | Independent new commits must have the same hash |
| Recovery | Separate backup and verified state transitions | Clean final status proves recovery occurred safely |
| Documentation | Actual commands followed, prerequisites, omissions and blockers | One same-machine replay proves universal reproducibility |

If replay fails, keep the first attempt, identify the missing instruction or environment assumption, fix the appropriate documentation/procedure within scope, and repeat from a blank authorized location as needed. Record the corrected README revision and rerun the final health check. Never silently substitute the original environment or a previous report.

### 6.3 Optional operations are distinct from core requirements

A separate local bare repository and clone can demonstrate commit transfer, remote references and fetch/push behavior without network or account authentication. Label the activity **local simulation of remote collaboration** even when the local Git commands actually ran. Verify all effective fetch and push destinations are within the approved practice parent before any transfer. Do not add a remote to the core repository unless the detailed procedure explicitly authorizes the verified local destination; no real GitHub connection is required. Explain the difference between public user key (may be registered when authorized), private user key (must remain private), server host key verification, and repository access rights. Never bypass a host-key warning or expose key material. A local bare repository does not prove any SSH authentication.

For uv, use a separate approved project with the taught dependency-free declaration and offline/no-Python-download workflow. A declaration specifies requirements, an inventory records an installed state, and a lock records a resolved dependency selection and metadata for supported targets. A lock freshness check and locked sync are not proof of identical runtime behavior across platforms. If uv or the required capability is unavailable, explain the concepts, mark execution not performed, and do not download packages or runtimes to obtain a higher score.

## 7. Evidence and handoff requirements

### 7.1 Evidence classification

| Label | Meaning |
|---|---|
| EXPECTED | Predicted or specified result before execution. |
| OBSERVED | Actually collected from a specified authorized attempt. Include date, context and evidence ID. |
| SUPPLIED / ILLUSTRATIVE | Provided fixture, hypothetical output or example for reasoning; not measured on your device. |
| SIMULATED | A model of another environment or remote workflow. Separately identify actual local operations, if any. |
| PENDING | Required or optional observation unavailable or not yet performed; state reason and next action. |

Never report expected output as actual output, reuse laboratory evidence as project evidence, or present an automated/local demonstration as an independently completed human assessment. Record failures and successful retries. Keep the source revision, environment and attempt identity associated with each observation.

### 7.2 Suggested private evidence portfolio

```text
evidence-private/project/
├── preflight.md
├── observations.md
├── execution/                       # distinct stdout/stderr records per run
├── repository-observations.md
├── README-before-restore.md         # unique verified backup; never overwrite
├── reconstruction.md
├── learning-notes.md
├── health-check.md
└── handoff-report.md
```

These are suggested learner-generated records, not additions to the curriculum tree. Allocate new unique attempt identifiers and filenames rather than overwrite. The report can reference private evidence by ID and contain a sanitized excerpt. Redact unrelated usernames, absolute personal paths, host identifiers, private URLs, account details and actual secret values; do not collect the latter in the first place. Preserve enough structure to show that roots and executable locations match the intended project, for example `<approved-root>/module18-project/.venv/bin/python`. Redaction must not make a base interpreter appear to be a venv interpreter. Do not share raw shell history, full environment dumps, key files, private backup, environment folders or repository metadata. Prefer focused text observations; screenshots are optional.

Use this blank observation record as a planning template, not completed evidence:

| Evidence ID / attempt / date | Predicted result | Action and target | Actual observation / immediate status | Interpretation | Safety verification | Result / next action |
|---|---|---|---|---|---|---|
| [fill] | | | | | | PENDING |

For an unsuccessful attempt add the symptom, plausible cause, evidence supporting the cause, smallest authorized correction, retry result and remaining uncertainty. Do not erase or relabel the original failure. Learning notes should explain your prediction, why it was right or wrong, what you now understand, a relevant tool distinction and what remains to be learned.

### 7.3 H01–H12 health report

Use the existing health-check framework from Lessons 15–16 and the laboratories. This table is the orientation mapping, not a new scoring scheme. Fill actual status and evidence IDs only after your own verification.

| Gate | Project verification | Status / evidence / next action |
|---|---|---|
| H01 — Authority and provenance | Approved scope, versions, tools and no unauthorized operations | |
| H02 — Workspace identity | Correct editor/file-manager, shell and Git root | |
| H03 — Interpreter identity | Approved base and actual project executable/version | |
| H04 — Isolation | Intended environment prefix distinct from base and correct pip association | |
| H05 — Dependency consistency | Inventory, pip check, no external application dependency; declaration/lock reasoning | |
| H06 — Execution | Actual three fixture contracts and correct interpretation | |
| H07 — Git integrity | Reviewed staged paths and content, local commit, history and final state | |
| H08 — Credential protection | Synthetic `.env` ignored/untracked, reviewed template and no real credentials | |
| H09 — Recovery | Verified external backup, unstaging preserves edit, scoped restore, other files and HEAD verified | |
| H10 — Reproduction | Independently reconstructed core with documented inputs and required behavior | |
| H11 — Documentation | Complete reproducible README, notes and sanitized evidence | |
| H12 — Limitations | Actual, expected, simulated, optional and pending work distinguished; next action | |

Use PASS for a satisfied gate with evidence; REMEDIATE for a known mismatch needing safe correction; PENDING for missing evidence; STOP for an unsafe or unauthorized situation requiring escalation. Record unavailable optional demonstrations separately. Passing an equivalent core check on Track B does not claim VS Code-specific verification. A pending mandatory gate prevents unconditional practical readiness.

### 7.4 Handoff checklist (blank template)

```text
Project / attempt identifier:
Access track, authorization and restrictions:
OS, architecture, shell, storage and approved tool versions:
Intended root and base/project interpreter identities (sanitized):
Source inventory and reviewed final branch / commit ID:
Three program contracts — actual evidence IDs and interpretations:
Package inventory and consistency result:
Synthetic configuration non-tracking proof:
Recovery and backup integrity proof:
README revision and independent replay result:
Quality-tool explanations and any observed diagnostics:
Remote/SSH explanation; optional local simulation outcome or pending reason:
Dependency declaration/lock explanation; optional uv outcome or pending reason:
H01–H12 disposition and critical-gate status:
Sanitized evidence index and learning-note summary:
Known risks, blockers and limitations:
Remediation and next authorized action:
Reviewer (role, not unnecessary personal details) / review date:
Project decision (pending until reviewed):
```

## 8. Assessment contract preview and review process

Read `project-acceptance-criteria.md` before beginning. The supplied roadmap proposes a 100-point rubric with a minimum pass score of 85, all critical gates satisfied, and actual local-core evidence. The detailed assessment file is the designated location for the implemented area weights and scoring rules; this orientation does not introduce a competing rubric or award points. No unseen original institutional assessment contract is assumed.

Critical requirements cannot be compensated for by a high score. The roadmap requires authorized scope, verified intended root and venv, correct Hello World output/status and correct interpretation of the negative fixtures, no real credentials in the repository/evidence, no destructive recovery or unauthorized modification, independently repeated core workflow, and truthful evidence classification. A pending critical gate means practical readiness is pending even at 85 or above. A conceptual alternative may demonstrate understanding and be scored separately under the assessment contract; it cannot certify live workstation readiness.

Review in this order: confirm scope and safety; inspect reviewed artifacts and evidence provenance; compare actual behavior to the expected contracts; verify recovery and independent reproduction; evaluate the designated rubric and critical gates; record deficiencies and next authorized action. If evidence is inconsistent, do not award credit on assumption. If an actual safety incident occurs, stop, escalate and remediate before retesting. Otherwise correct the relevant instructions/procedure, repeat failed relevant tasks safely, and rerun the final health check. No fabricated test results or retrospective replacement of actual failures with expected outputs.

## 9. Troubleshooting and resource-aware project delivery

| Symptom | First evidence to inspect | Safe next action |
|---|---|---|
| `python` resolves to an unexpected runtime | Actual executable, version, prefixes, shell and editor selection | Use verified explicit interpreter path or a new correctly configured terminal; no global PATH changes. |
| venv or pip creation fails | Installed runtime capability, permission, disk/quota, error text | Request approved venv support or fresh authorized location; no system Python replacement. |
| `pip check` fails | Interpreter association, actual inventory and reported requirements | Investigate the intended fresh environment and documented inputs; do not globally upgrade packages. |
| Wrong stdout with zero status | Saved source, exact interpreter, root and separate stream evidence | Compare to expected contract; diagnose before changing anything. |
| Git discovers a parent repository | Actual root, ancestors, Git routing presence | Stop and select a separately authorized new root; do not initialize over existing history. |
| `.env` appears in staged paths | Ignore rule and index inventory (do not display real secrets) | Stop commit and sharing; for synthetic-only case review taught selective unstaging after verifying scope. For real exposure escalate. |
| Mixed staged/unstaged README or invalid backup | Both diffs, exact root, baseline, backup bytes | Stop recovery; preserve all distinct versions with approved assistance. |
| Commit blocked by signing/hook policy | Actual error and authorized policy | Request approved support; never disable controls. |
| Reviewer cannot reconstruct | README version, missing input or documented platform assumption | Preserve attempt, revise relevant instructions and replay from a fresh authorized location. |
| Optional tool or remote unavailable | Actual installed capability, approved network restrictions | Explain concept and mark optional operation not performed; no purchase, unauthorized download or remote access. |

Measure storage before creating additional environments; use only the small supplied files, no unnecessary packages or network access. Keep both the original and reconstruction until the review and backup retention decision is complete. If cleanup is later authorized, identify the exact disposable directories, preserve required evidence and backups, inspect contents and confirm no unrelated files or nested repositories. Prefer a targeted file-manager action or approved procedure from `Labs/README.md`; this orientation does not instruct bulk deletion. Never remove an environment or repository simply because a test failed. Do not delete assessed evidence until the relevant retention requirement has been satisfied.

## 10. Project-entry knowledge check and next file

Before proceeding, try to answer the following without looking at the explanations. These checks are formative; they do not change the project rubric.

1. Why must a new project directory be used instead of copying `.venv` and `.git` from the independent lab?
2. How can two Python commands with the same version run with different package inventories?
3. Why does the negative fixture's nonzero status satisfy one test contract, while the wrong-output fixture's zero status fails another?
4. What evidence proves that the synthetic `.env` was not tracked in the committed project?
5. Why does unstaging not equal discarding a saved edit, and what must be verified before restoration?
6. What does a README-only replay establish, and what does a same-machine replay not establish?
7. Does local bare-remote push prove that GitHub accepted your SSH key? Can missing critical local evidence be offset by optional uv work?
8. Can a high numerical score alone certify practical readiness or permit skipping the Stage 0 capstone?

**Reasoning guide (after attempting):** (1) Generated environments can contain path-specific configuration; copied Git metadata carries previous history and does not demonstrate fresh initialization. (2) Executable identity, prefixes and import paths can differ despite equal version strings. (3) Compare actual output, error and status to the intended contract, not status alone. (4) Verify ignore behavior, index/committed inventory and reviewed content; ignore patterns alone are insufficient. (5) Unstaging changes the index; file restore can discard working content. Verify exact repository, baseline, single known edit, both diffs and separate matching backup, and deliberately authorize only that discard. (6) It tests whether documented inputs and steps produce the required observed behavior in a fresh environment; one same-machine run does not certify portability or independent human review. (7) No and no: local transfer is not SSH authentication, and optional work cannot substitute for mandatory evidence. (8) No: critical gates and local-core evidence are required, and the module review plus integrated capstone and applicable next-stage entry criteria still apply.

### 10.1 Entry decision

- [ ] I can explain the engineering problem and its limits without describing a new Python application.
- [ ] I can identify my permitted access track, tool constraints and fresh project boundary.
- [ ] I understand each deliverable, the ten milestones, the recovery contract and the required independent replay.
- [ ] I understand that actual evidence must be generated during this project and truthfully distinguished from expected, simulated and pending observations.
- [ ] I will read the designated acceptance criteria before building and will stop for unsafe or unauthorized conditions.

If a prerequisite is missing, record the blocker and continue only with authorized conceptual preparation. Completing this orientation is not project completion or authorization to begin write operations before reading the acceptance criteria.

**Next scheduled file:** `Projects/project-acceptance-criteria.md`. After reading that contract, proceed to `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md` when instructed. Following the assessed project, complete the supporting learning notes, practice questions and module mastery review. Module `19-Integrated-Capstone-and-Programming-Readiness/` is the subsequent Stage 0 capstone. Stage 1 is `02-Linux_Fundamentals/`; formal `02-Python Programming & DSA/` is a later discipline with its own entry requirements. Neither the project nor this orientation alone certifies completion of Stage 0 or unconditional Stage 1 readiness.
