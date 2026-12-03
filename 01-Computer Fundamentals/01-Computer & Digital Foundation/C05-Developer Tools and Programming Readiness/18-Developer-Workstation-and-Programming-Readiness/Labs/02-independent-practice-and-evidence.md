# Independent Laboratory 02 — Practice and Evidence

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `Labs/02-independent-practice-and-evidence.md`

## 1. Purpose and learning outcomes

You have completed the sixteen theoretical lessons and the guided laboratory. In this laboratory, you must apply those concepts independently to construct and verify a clean Python workspace. The engineering problem is not to write a Python application. It is to demonstrate that you can establish the correct execution environment, verify program behavior, maintain a safe local repository, recover a known change and communicate what the evidence actually establishes.

A guided laboratory asks you to follow a procedure. An independent laboratory asks you to choose a procedure, predict the results, explain the choices, and check whether those results satisfy the objective. You may reuse the supplied source text and documentation structure, but not a previously created environment, Git metadata or evidence report. Do not copy a complete command sequence from the guided laboratory as your first attempt.

By the end, you should be able to:

- Identify an approved base interpreter and create a project-specific environment from scratch.
- Prove which Python executable is running and which environment a package inspection targets.
- Interpret stdout, stderr and process exit status as separate observations.
- Prevent synthetic sensitive configuration and generated state from entering Git; review the actual index before committing.
- Preserve a known edit while unstaging and demonstrate controlled, file-scoped restoration with a verified backup.
- Diagnose an editor–terminal mismatch without modifying global PATH or weakening security.
- Explain dependency declarations, installed inventory and lockfiles; rebuild the minimal environment and verify it.
- Produce a reproducible README, learning notes and a truthful H01–H12 health report.

### 1.1 Where this laboratory belongs

Read `Labs/README.md` and complete or honestly record blockers from `01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md` first. Review the relevant lesson when a prerequisite gap is identified. This file is an independent practical assessment, not the final project rubric.

| Prior knowledge | Applied here |
|---|---|
| Lessons 01–03 | Editor, workspaces, shell context, trusted configuration |
| Lessons 04–06 | Approved interpreter, version and executable identity, virtual environment |
| Lessons 07–08 | pip and uv roles, dependency declaration, lock and reconstruction |
| Lesson 09 | Quality-tool responsibilities and limits |
| Lessons 10–12 | Local Git, remote concepts, safe staging and credential protection |
| Lessons 13–14 | Documentation, evidence and supplied program execution |
| Lessons 15–16 | Health gates, both diffs, safe recovery and handoff |

The next phase is the Module 18 project. The project assessment contract and final module mastery check still apply. Module 19 is the integrated capstone; Stage 1 is Linux Fundamentals, not the subsequent Python Programming & DSA discipline. Passing this laboratory alone does not establish readiness to skip any of them.

## 2. Entry conditions, resources and safety

### 2.1 Select an access track

Use the same tracks defined in the laboratory orientation.

| Track | Available capability | Evidence boundary |
|---|---|---|
| A | Approved VS Code or equivalent tools, Python with venv and pip, Git | Complete real local core; inspect editor selection where available |
| B | Restricted device with approved plain editor, terminal, Python and Git | Complete equivalent local core; document VS Code-specific checks as pending |
| C | Missing mandatory tools, read-only or unavailable authorized environment | Complete conceptual predictions and command plans; actual unavailable gates remain PENDING |
| D | Existing approved uv and/or optional authorized remote capability | Supplement A or B, not a replacement for local core; offline uv only in this laboratory |

Required for the live core: one approved computer, an approved editor and shell, a compatible base Python with `venv` and pip bootstrapping available, Git supporting the taught commands (including `restore`), and sufficient measured storage for two environments plus small local evidence files. Git 2.28+ supports the guided initial-branch option. A graphical debugger, formatter, linter, uv, GitHub account, GPU, cloud resource and paid software are not mandatory. Do not obtain a new tool simply to increase a completion score.

Use PowerShell on Windows or Bash/zsh on Linux/macOS, as in the guided lab. Windows Command Prompt users should use their approved PowerShell environment or the already taught CMD equivalents; do not paste PowerShell syntax into CMD. If only another shell is available, use its documented equivalents and record the difference. For Windows, a launcher or install-manager command must already be verified to select an installed approved runtime without triggering an unauthorized download. Prefer the exact verified executable. Do not assume `python3`, `python` or `py` exists on all platforms. If the OS-managed interpreter lacks `venv` or pip, request an approved setup rather than bypassing system protections.

### 2.2 Workspace boundary

Use the empty `module18-independent` folder prepared in the laboratory orientation. If it contains anything from an earlier attempt, do not overwrite or clean it: preserve the attempt and obtain an approved fresh location with a distinct attempt identifier. Record any such local naming variation; it does not change the educational file tree.

```text
module18-practice/                      # authorized private parent
├── module18-guided/                    # preserve; do not work here
├── module18-independent/               # independent exercise only
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   ├── README.md
│   ├── .gitignore
│   ├── .env.example
│   ├── .env                           # synthetic only, ignored
│   ├── .venv/                         # generated locally, ignored
│   ├── .venv-rebuild/                 # generated later, ignored
│   └── .git/                          # generated local metadata
├── evidence-private/
│   ├── guided/                        # preserve earlier evidence
│   └── independent/                   # new private observations and backup
├── module18-independent-uv/            # optional; create only if used
└── module18-project/                   # future project; leave untouched
```

This is an intended *practice* layout after the tasks, not the original educational project tree and not evidence of files already existing. Do not create `.git`, `.venv` or `.venv-rebuild` manually. Private evidence must remain outside every practice repository and any shared/synchronized location that is not approved. A private folder name is not encryption.

### 2.3 Non-negotiable preflight

Before any write or execution task, independently establish and record:

- Authorization, location, OS, architecture, shell and free storage (including quotas if applicable). Confirm tool provenance and version; do not collect identifying paths in the shareable report.
- The intended folder is empty including hidden entries, has no unrelated files or links to unrelated locations, and is not a parent or child repository. Inspect the actual location and ancestors. An existing repository, unusual Git error or inaccessible ancestor requires investigation, not initialization.
- Git routing variables such as `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE` are absent; inspect presence without displaying values. If any is set or if unusual routing/configuration exists, stop and ask the environment owner for a clean approved shell. Do not unset enterprise controls or change global settings.
- The installed base Python is the expected executable and version; its normal base prefix equals its environment prefix. A command lookup alone does not establish installation provenance. Check the availability of `venv`, Git and the required shell without altering system configuration.
- The backup and evidence location is separate, writable, private and has fresh filenames. You may create new practice files only within the authorized boundary.

Choose the appropriate inspection commands from Lessons 02, 04–06, 10 and `Labs/README.md`. Do not initialize Git until the intended repository location is confirmed. Do not use system-wide installs, administrator/root escalation, `sudo pip`, global PATH edits, unknown extensions or untrusted scripts. Do not use repository-wide destructive commands or remote pushes. Never introduce real credentials, even for a demonstration. If unexpected personal data, a security warning, loss of work, a storage shortage, a wrong repository, an unexplained tool configuration or unauthorized access appears, STOP the affected operation, preserve evidence securely and seek approved remediation.

## 3. How to work independently

Use this reasoning loop for each task:

```text
Requirement → predict outcome → choose a bounded operation
    → verify prerequisites and scope → execute or inspect
    → record actual observation → compare with prediction
    → explain discrepancy → safe retry if necessary
    → update health gate and remaining limitations
```

Before acting, write your predicted result and intended command or graphical action. For each command, explain its purpose, relevant arguments, target and expected effect; distinguish read-only inspection from actions that change files, environment state or Git metadata. Run one action at a time, not an entire unreviewed block. Record the actual output, immediate exit status when relevant, and interpretation. If your observation differs, keep it; do not replace it with the predicted answer.

First try without opening the guided solution. You may consult your own lesson notes and local command help. If stuck, use the task's hints, then revisit the cited *internal lesson or lab section*; record which assistance was needed and why. Safety is more important than independence: do not guess a destructive command. If you needed a complete guided walkthrough, repeat that task later from an approved fresh state without the walkthrough and record both attempts.

### 3.1 Supplied fixtures (not programming assignments)

Create the following exact programs using the approved editor. Save as plain text, confirm the filenames and inspect the contents before execution. No independent Python syntax or third-party library is required.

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

`.env.example` (template without a value):

```text
DUMMY=
```

`.env` (fictional marker, never replace with a real credential):

```text
DUMMY=NOT_A_SECRET
```

Start your README with a heading of your choice and the exact line `Purpose: practice`. Expand it independently with prerequisites, setup, execution, verification, limitations and troubleshooting before your baseline commit. Keep that exact purpose line available for the recovery exercise. Do not copy an earlier README verbatim. Derive `.gitignore` yourself from the exclusion requirements in Task 4. Do not execute any code other than the supplied programs and understood inspection commands. Save all actual observations separately.

## 4. Eight independent tasks

### Task 1 — Identify the base Python and build an isolated environment

**Challenge:** Starting from the verified empty folder and the supplied source files, create a fresh `.venv` from your approved base interpreter. Before creation, predict the base and virtual prefix comparison, version relationship and executable location. Do not copy an environment or use an existing project's environment.

**Deliverable I01:** platform/tool inventory, approved base identity, preflight result, actual venv identity, version and both prefixes. If VS Code is approved and its Python tooling is available, select the new interpreter and inspect the integrated terminal independently. Otherwise record equivalent editor/terminal workflow and the specific graphical capability not checked.

**Acceptance checks:** the intended folder is verified, the new environment is inside it, the normal base prefixes agree before creation, the venv prefix differs from its base prefix, and the executing interpreter's identity corresponds to the new environment. Explain why the base and venv version may be identical, why activation is optional and why the venv is not a security sandbox. A version string alone is insufficient. Use direct interpreter invocation if activation is unavailable or restricted.

**Hints (only after attempting):** Lesson 05 distinguishes command discovery from runtime identity. Lesson 06 explains the `venv` module, `sys.executable`, `sys.prefix`, `sys.base_prefix` and direct interpreter paths. Windows and Unix-like venv directory layouts differ. Revisit guided Steps 1–2 only if needed.

### Task 2 — Inspect package state using the intended interpreter

**Challenge:** Explain why the bare command `pip` may target an environment other than the selected Python. Choose interpreter-bound pip inspection commands to record its version and location, installed package inventory and declared dependency consistency. Predict which application dependencies are required by the three supplied programs. Do not install or upgrade anything. Prefer pip's `--disable-pip-version-check` option for inventory in this offline exercise; inspect only the new environment, not a shared one.

**Deliverable I02:** the exact interpreter used, pip location, inventory and consistency-check result, plus a short explanation of why an empty default freeze output is possible and why a successful dependency check is not a security audit.

**Acceptance checks:** pip is invoked through the verified environment executable, observed package locations correspond to the intended environment, the required dependency check succeeds, and the application requires no third-party package. The environment may contain bootstrapping packages such as pip; do not assume every version/platform has the same inventory. If pip is absent, do not download a bootstrap script; record PENDING and request approved help.

**Hints:** Lessons 06–08. `-m` invokes a module using the selected interpreter. The relevant pip subcommands inspect installed distributions and declared requirement consistency. An installed inventory does not encode the whole dependency-resolution process. Guided Step 2 is the fallback.

### Task 3 — Verify the three execution contracts

**Challenge:** Before running the supplied programs, predict stdout, stderr and numeric exit status for each. Execute them using the verified environment's actual executable. Capture the status immediately after each native process invocation; record stdout and stderr independently. Choose new evidence filenames outside the repo if using redirection, inspect their locations, and do not overwrite earlier observations. A terminal displaying two streams in one pane is not proof that the streams have been captured separately. Use separate capture where supported, or explain what was not independently observed. Do not alter the programs to make them pass.

| Fixture | Predicted stdout | Predicted stderr | Predicted status | Observed evidence ID | Interpretation |
|---|---|---|---|---|---|
| `hello.py` | | | | | |
| `failure.py` | | | | | |
| `wrong.py` | | | | | |

**Deliverable I03:** three completed rows with actual stdout/stderr/status evidence and a comparison to the original Hello World output requirement. Explain why an intentional negative test can pass its own test contract, while a zero process status can fail an application contract.

**Acceptance checks:** correct interpreter, unchanged fixture source, all three actual contracts observed and correctly interpreted. Record line-ending differences where relevant; expected text comparison concerns the supplied single line, not a guarantee of byte-identical cross-platform output. If a fixture produces an unexpected result, investigate rather than silently accepting or editing it.

**Hints:** Lesson 14 describes immediate `$?` in Bash/zsh and `$LASTEXITCODE` in PowerShell for native processes; these are not the same as PowerShell's Boolean `$?`. Capture before another command changes the status. See guided Step 3 if needed. The supplied source itself explains which stream the message is written to, but only actual capture proves the observed stream.

**Short reasoning check:** Which tool would help normalize the layout of `hello.py`, inspect a static warning about an unused variable, or stop a supplied program and inspect a value? Explain why none substitutes for verifying stdout and status. If an approved tool was unavailable during the guided lab, mark that live capability pending rather than inventing diagnostics.

### Task 4 — Establish safe local version control

**Challenge:** Construct a `.gitignore` that excludes `.venv/`, `.venv-rebuild/`, Python cache directories and bytecode, `.env` and `.env.*` variants except the value-free `.env.example`, and the illustrative `evidence/private/` location. The actual private evidence stays outside the repository. Predict which paths should be eligible for tracking; do not use real secrets. The template exception makes a file eligible, not automatically safe. Verify the exclusion rules rather than assuming they work.

Initialize Git only in the verified new independent root after preflight. Use a synthetic repository-local identity (`Module18 Learner`, `learner@example.invalid`) and the actual branch name; `main` is the guided lab convention. Do not modify global identity, hooks, signing policies or organization settings. If a policy blocks the commit, record it and request assistance. Do not configure a remote.

Before committing, write and verify your README, including the exact `Purpose: practice` line. Stage **only** these six reviewed paths: `hello.py`, `failure.py`, `wrong.py`, `README.md`, `.gitignore`, `.env.example`. Inspect the staged content, exact staged names and current repository state; stop for unexpected data. Verify the dummy `.env` is ignored and absent from the index. Do not stage everything or force-add an ignored path. Create a meaningful baseline commit and record the actual commit ID and branch. Inspect both diffs and confirm the intended clean non-ignored state.

**Deliverable I04:** root, local identity (synthetic only), ignore-rule evidence, explicit staged path inventory, reviewed staged diff evidence, commit identifier, branch, tracked-file inventory and final status. Redact unrelated paths and do not include real credential values in reports.

**Acceptance checks:** exactly the six authorized files are tracked, synthetic `.env` remains on disk and is not tracked, generated environments and private evidence are absent from the index, HEAD exists, and both diffs are empty after the intended baseline commit. A clean status is not by itself proof of no sensitive information. Explain why an already-tracked file is not untracked by adding an ignore rule, and why a local commit is not a remote upload or independent backup.

**Hints:** Lessons 10 and 12. Choose a root-discovery command, ignore inspection, explicit path staging, staged diff, index listing and history inspection. `git check-ignore` has distinct exit semantics; do not interpret empty output alone as proof of safety. The index is the proposed snapshot, not the whole working directory. Guided Step 5 is the fallback.

### Task 5 — Preserve and recover one known README edit

**Challenge:** In the verified independent repository, demonstrate the transition from a clean committed baseline to a modified file, to staged, to unstaged, and then to a restored baseline. Change only `Purpose: practice` to `Purpose: independent experiment`. Predict the contents of the working tree, index and HEAD at each transition. Record the original HEAD ID and inspect both staged and unstaged changes. Save the edit before inspecting the file; Git does not see unsaved editor buffers.

**Safety contract — mandatory even during independent work:**

1. Confirm the exact independent repository root and a valid baseline commit. Before editing, both diffs and the non-ignored working state must be clean as intended. No unknown work, conflicts, ongoing merge/rebase or external concurrent editor writes may be present.
2. Make the single synthetic edit and save it. Before staging or recovery, copy the modified saved README to a new uniquely named private file outside the repository; compare the saved source and backup byte-for-byte (Lesson 16). Do not overwrite an existing backup. Record the evidence ID and verify that the private backup is not a Git path.
3. Inspect both diffs. Stage only the known README, inspect both diffs again, then choose the selective unstaging operation that changes only the index. Verify the working file still contains `Purpose: independent experiment`, the index has the baseline, and HEAD is unchanged. If the state is mixed with other edits, STOP rather than discarding anything.
4. Immediately before working-tree restoration, verify the root, baseline, empty staged diff, exact one-file unstaged diff, backup existence and exact bytes again. Confirm that you intentionally agree to discard only this synthetic working-tree edit. If any condition fails, preserve work and record PENDING/REMEDIATE (STOP for safety breach). Do not restore.
5. Only after those safeguards may you use the known single-file restore from Lesson 16, scoped to `README.md`. Verify the restored contents, both diffs, unchanged HEAD, unchanged other tracked files, ignored synthetic configuration and retained external backup. No repository-wide restore, reset, clean, forced checkout or history rewrite is permitted.

Predict before acting:

| State | Working README purpose | Index purpose | HEAD purpose | Actual evidence ID |
|---|---|---|---|---|
| Baseline | | | | |
| Modified | | | | |
| Staged | | | | |
| Unstaged | | | | |
| Restored | | | | |

**Deliverable I05:** prediction table, actual status and both diff observations at each stage, exact backup integrity comparison before restore, preserved edit after unstaging, restored baseline and retained backup, baseline ID before/after and other-file preservation check. Keep the backup private; share a sanitized description of its verification.

**Acceptance checks:** unstaging preserves the edit; restoration occurs only after verified backup and explicit decision; HEAD does not change; other files remain intact; backup still contains the edit; both final diffs are empty. A working-tree restore can discard uncommitted content; an untracked file or earlier staged-only content is not generally recoverable from HEAD. In a mixed state (`MM`), the staged version can contain unique work; do not apply this single-edit recipe to that state. Preserve both versions with approved assistance instead.

**Hints:** Lesson 16 and guided Step 6. The two diff comparisons have different endpoints. The operation with `--staged` defaults to reading HEAD; the plain file-scoped restore normally reads the index. Consult local help and the guided safety procedure before any uncertain write operation. If byte verification is not available, do not substitute a visual comparison and claim exact integrity; leave restore pending.

### Task 6 — Diagnose an interpreter mismatch

**Challenge:** Use the following SUPPLIED fictional diagnostic record. The paths are illustrative Unix-style paths, not commands to execute or actual results from your device. A Windows equivalent would have different executable locations.

| Observation | SUPPLIED value |
|---|---|
| Intended project root | `/practice/module18-independent` |
| Editor selected interpreter | `/practice/module18-independent/.venv/bin/python` |
| Editor-selected runtime version | `3.13.5` |
| Terminal Python executable | `/opt/approved-python/bin/python3` |
| Terminal runtime version | `3.13.5` |
| Terminal `sys.prefix` | `/opt/approved-python` |
| Terminal `sys.base_prefix` | `/opt/approved-python` |
| Terminal pip association | Base installation, not project `.venv` |
| Project symptom | A package lookup or execution would use the wrong environment if the bare terminal command is used |

Explain what is established by the evidence, why the identical versions do not establish alignment, and what is still unknown about the cause. Propose the smallest safe corrective action, including exactly how you would verify it. Do not intentionally change global PATH, remove an interpreter, install a package, or fabricate a failure on your real system.

In your real workspace, inspect the current shell command resolution and actual interpreter; then inspect the intended environment executable directly. If the editor is available, compare its selection with the terminal. If already aligned, record that observation; no configuration change is needed. If misaligned, prefer direct invocation of the known `.venv` executable, or a newly configured approved terminal, then repeat identity and pip checks. If an editor is not available, record the real terminal/direct invocation evidence and keep editor-specific validation pending.

**Deliverable I06:** a concise incident record: supplied symptom, observations, at least two plausible causes, selected corrective action, predicted result, actual observed local checks or PENDING, and residual uncertainty. Label the fictional record SUPPLIED and do not merge it into your observed output.

**Acceptance checks:** correctly identify the terminal's base runtime, explain why editor selection and shell lookup are independent, choose a safe scoped correction and verify the actual executable and environment prefix afterwards. Examples of plausible causes include an existing terminal opened before interpreter selection or terminal activation being unavailable/disabled. The supplied record cannot prove which cause occurred. No global environment changes are required.

**Hints:** Lessons 01, 05, 06 and 15. Inspect first, change only the smallest relevant context, then verify rather than relying on a prompt label. `sys.path` is Python's import search path; it is not the shell PATH.

### Task 7 — Compare dependency records and reconstruct the workspace

**Challenge A (core):** Inspect the package inventory and freeze snapshot of your independent `.venv`. Compare it against this SUPPLIED conceptual project declaration and lock description:

```toml
[project]
name = "module18-independent-demo"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[tool.uv]
package = false
```

The version floor is an illustrative project constraint, not a recommendation to install a particular version. The lock description says: this is a non-package project with no third-party application requirements; a compatible Python is required, and a tool-specific resolution record reflects that declaration. This description is SUPPLIED, not a real generated lockfile. Explain how a declaration differs from a resolved record and an installed snapshot. Explain why pip's bootstrapping packages can be present without being application dependencies.

Using the same verified base interpreter and your own README instructions, create a new `.venv-rebuild` without copying `.venv` or `.git`. Verify the new environment's identity, version, pip association and dependency consistency; compare package inventories and repeat the three supplied execution contracts. If the package inventory differs, record why if known, not a false equality claim. Compare the same required behavior with distinct environment paths. Verify the rebuild directory remains ignored and untracked; do not stage it. This is reconstruction on the current platform, not cross-platform proof.

**Challenge B (optional uv):** Only if uv already exists, is authorized and supports the relevant options, create the separate new `module18-independent-uv` folder outside every practice Git repo. Use the supplied TOML declaration after verifying compatible installed Python. From Lesson 08 and guided Step 9, plan the offline lock generation, freshness check and locked sync. Confirm the base interpreter path, no active venv, effective project/environment path and no inherited settings that route uv to another environment or workspace. Prevent network and Python downloads with supported offline/download-prevention controls; keep any cache use within approved scope. Do not run a placeholder path literally. Inspect the actual lock and verify it remains unchanged across a freshness check and locked sync. Record uv version and the actual interpreter used, not merely the requested one. Stop if any required asset is unavailable offline or a target is unexpected. Never synchronize the pip-managed core workspace, install uv without permission, or weaken restrictions. If uv is unavailable, complete the conceptual comparison and mark the live optional check PENDING.

**Deliverable I07:** the declaration/inventory/lock comparison; actual rebuild evidence and execution contracts; optional uv evidence or precise limitation. Explain that neither a lockfile nor `pip freeze` alone guarantees security, complete reproducibility or identical behavior across operating systems, architectures and external libraries.

**Acceptance checks:** independent fresh environment, same intended base version, distinct prefix/executable context, healthy dependency check, equivalent required program behavior, no copied environment, no ignored artifact committed. Optional uv evidence is separate and cannot replace the mandatory core rebuild.

**Hints:** Lessons 07–08, 13, 15–16. For uv, the documentation-based steps involve a fresh project, an offline lock, a freshness check, and a locked sync; synchronization may add or remove environment packages. Revisit guided Steps 7 and 9 only as required. Do not use an existing guided uv directory.

### Task 8 — Repeat the health check and prepare the evidence package

**Challenge:** Reinspect the actual current state rather than repeating old results. Use the H01–H12 matrix from Lessons 15–16 and the orientation. Confirm the intended root, interpreter identities, package health, execution contracts, reviewed local baseline, both diffs, ignore behavior, retained recovery backup and the documented reconstruction. Confirm your README can be followed from a fresh location without relying on hidden machine-specific state. If you update a tracked README after the baseline/recovery exercise, review the intended change and commit it separately; identify the original recovery baseline and the new final ID, never rewrite history. Do not claim that HEAD changed during recovery if it did not. Keep the original observations intact.

**Deliverable I08:** health matrix, sanitized evidence summary, completed learning notes, actual final commit ID and a short handoff paragraph naming what remains unverified. Distinguish readiness for the next project from final module/stage readiness.

**Acceptance checks:** every mandatory local gate has sufficient evidence or an honest non-PASS status; optional and graphical capabilities are separately classified; all unresolved issues have an authorized next action. Explain one corrected assumption and one actual observation that supports a conclusion. A local Git remote simulation is not live SSH authentication; if asked to explain SSH, distinguish user public/private key from server host key, and authentication from repository authorization. No remote exercise or real account is required here.

**Hints:** Lesson 15, Lesson 16 and guided Step 10. If the final check contradicts a prior observation, investigate the current state; do not copy the prior status. Use the templates below.

## 5. Evidence portfolio and reporting

### 5.1 Evidence categories and status

| Evidence class | Meaning |
|---|---|
| OBSERVED | Personally executed or inspected, with date/time, scope, tool version and actual result |
| EXPECTED | Predicted behavior, not execution proof |
| ILLUSTRATIVE | Invented explanatory example |
| SUPPLIED | Provided fixture text or diagnostic record |
| PENDING | Actual operation is unavailable, blocked or not yet performed |

Do not conflate evidence class with gate status. PASS means the defined requirement is met with sufficient applicable observed evidence and understanding. REMEDIATE means a deficiency has a safe corrective path. PENDING means required evidence or access is missing. STOP means a safety breach or unacceptable risk requires authorized resolution. A conceptual explanation may be correct even while the actual practical gate remains PENDING.

### 5.2 Required observation table

Keep one row per significant action, not merely one row per task if multiple observations are required. Include an evidence identifier and date/time, relevant tool and shell version, and actual scope. Record exact status where applicable. The following table is a blank template; the initial PENDING statuses are not observed results.

| Task / evidence ID | Predicted state | Command or action / scope | Actual observed result / class | Interpretation | Safety check | Result / next action |
|---|---|---|---|---|---|---|
| I01 / [date] | | | PENDING | | | |
| I02 / [date] | | | PENDING | | | |
| I03 / [date] | | | PENDING | | | |
| I04 / [date] | | | PENDING | | | |
| I05 / [date] | | | PENDING | | | |
| I06 / [date] | | | PENDING | | | |
| I07 / [date] | | | PENDING | | | |
| I08 / [date] | | | PENDING | | | |

For a failed or blocked attempt add: original symptom, original observation, plausible cause, chosen safe correction, prerequisite verification, retry observation, residual uncertainty and final decision. Keep both attempts. If you needed help, record its source (e.g., Lesson 06 or guided Step 2), why it was needed and what you can now explain without help. Do not record credentials, full shell histories, complete environment dumps or unrelated file listings.

### 5.3 Suggested private evidence structure

```text
evidence-private/independent/
├── preflight.md
├── observation-record.md
├── execution/                          # new stdout/stderr captures per attempt
├── repository-observations.md
├── README-before-restore.md            # unique verified copy; never overwrite
├── mismatch-analysis.md
├── reconstruction.md
├── learning-notes.md
└── health-check.md
```

These are suggested learner-generated records, not additional curriculum files. Keep raw evidence in the authorized private area; share only a sanitized summary. Redact usernames, home paths, private remote URLs, email, host identifiers and other personal information. Never collect or share real credential values. Screenshots are optional; prefer focused text observations that can be safely redacted. Preserve the meaning of the evidence; if redaction obscures a key fact, explain what is omitted without disclosing it. Avoid uploading private Git metadata or environment folders.

### 5.4 README and learning-note quality contract

Your own README should include purpose, scope, approved prerequisites and actual tested versions/platform, instructions to reconstruct a fresh dependency-free workspace from the supplied files, run instructions for the applicable shell, expected results of all three fixtures, status interpretation, dependency and ignore checks, troubleshooting and limits. Document platform-specific commands as such. Record actual tests separately from expected results. A reviewer should not need your absolute home path, old venv, private evidence, remote account or undocumented manual action. The supplied fixture text may be embedded in the README so it is self-contained, or the README can specify the exact included files; in the latter case the reviewer must receive the reviewed tracked files.

Learning notes: for each task record the concept, your prediction, actual observation, interpretation, mistake or corrected mental model, remaining uncertainty and next learning action. Keep raw private details out of the repo. If you use internal lesson references, they are learning-navigation pointers, not a substitute for an explanation.

### 5.5 Final H01–H12 matrix

| Gate | Minimum local-core evidence | Status / evidence ID / next action |
|---|---|---|
| H01 — Authority and provenance | Approved scope, tools, platform/version record, no unauthorized operations (I01) | |
| H02 — Project root | Editor or file manager, shell and Git root reconciled (I01, I04) | |
| H03 — Interpreter identity | Actual approved base and venv version/path, editor selection where available (I01, I06) | |
| H04 — Isolation | Prefix difference, intended environment path and venv-bound pip (I01, I02) | |
| H05 — Dependencies | No external application dependencies, package inventory and successful pip check; declaration vs lock explanation (I02, I07) | |
| H06 — Execution | All three actual stdout/stderr/status contracts correctly interpreted (I03, I07) | |
| H07 — Repository | Exact approved tracked paths, reviewed staged content, local commit, both diffs and intended state (I04, I05, I08) | |
| H08 — Secrets | Dummy `.env` ignored and absent from index; template reviewed; no real credentials (I04, I08) | |
| H09 — Recovery | Known baseline, both diffs, verified external backup, edit retained on unstaging and scoped restore verified (I05) | |
| H10 — Reproduction | Newly constructed environment with documented inputs and matching required behavior (I07) | |
| H11 — Documentation | Reconstructable README, notes, sanitized observations and assumptions (I04, I08) | |
| H12 — Limitations | Separate observed, simulated, expected, optional and pending capabilities; next action (I06, I08) | |

Recheck these after recovery and reconstruction. In Track B, equivalent observed core behavior can satisfy a local gate while the specific VS Code feature remains pending. Missing mandatory practical evidence under Track C does not certify live readiness. Do not substitute an optional tool for a mandatory local check.

### 5.6 Handoff summary template

```text
Access track and approved scope:
Platform, shell and tool versions:
Intended project root (redacted):
Base and project interpreter identity (redacted):
Required program contracts:
Local branch and final commit ID:
Recovery baseline and backup integrity evidence ID:
Fresh environment replay result:
H01–H12 status summary:
One corrected mental model:
Unverified or optional capabilities:
Remediation / next authorized action:
Independent laboratory decision:
```

## 6. Troubleshooting, alternative access and resource management

| Symptom | First observation to collect | Smallest safe next action |
|---|---|---|
| New directory appears inside a repository | Actual root, ancestors, routing variable presence | Stop; choose an authorized empty directory outside it |
| Python version looks correct but runtime is wrong | Executable and both prefixes | Use verified direct executable; check editor/terminal independently |
| venv creation or pip check fails | Exact error, base version, target, resource state | Investigate approved tooling or compatibility; no global install |
| Exit status looks inconsistent | Was the native status captured immediately? Which stream was captured? | Rerun only the known fixture with fresh evidence targets |
| Dummy `.env` is visible in normal Git status | Ignore pattern, file state, index listing | Inspect before staging; correct rule only in disposable repo |
| A real secret appears | Exposure scope without copying the value | STOP, notify owner, revoke/rotate as appropriate, follow authorized remediation |
| Commit rejected | Correct root, identity, policy and error | Request approved assistance; never bypass security hooks or signing |
| Backup or diff does not match | Exact bytes, current file states, baseline | Do not restore; preserve work and inspect with approved assistance |
| Rebuild behavior differs | Base version, prefixes, files, package inventory, exact output | Isolate smallest difference and retry in a new environment if needed |
| uv cannot lock/sync offline | Version, project target, compatible interpreter and available artifacts | Stop optional task; record pending rather than enable downloads |

If you cannot execute the core (Track C), write for each task the exact platform-appropriate commands you would use, their intended effects, predicted results and safety prerequisites. Complete the supplied mismatch analysis, Git state table, contract predictions and dependency comparison on paper. Label those results EXPECTED/SUPPLIED/ILLUSTRATIVE, not OBSERVED. Mark every missing actual gate PENDING and request the minimum authorized access needed. Do not compensate by using a production device, another person's account or a paid service.

Close any optional debugger session and deactivate an activated lab environment or close its dedicated shell. Keep evidence and the verified backup until assessment and owner-approved retention allow cleanup. Do not delete prior work, unknown files, another lab's environment or system caches. If space is limited, obtain approval for file-manager cleanup of specifically identified generated artifacts only after confirming their scope and that required evidence is preserved. Do not remove the baseline repository or backup before review. No cleanup is required to demonstrate mastery.

## 7. Mastery verification and completion decision

Before reading any fallback material, explain aloud or in your notes:

1. How does a normal virtual environment use the base interpreter while isolating dependencies? Why is activation optional?
2. Why can two commands report the same Python version but target different package locations?
3. Why is the intentionally failing program a successful negative test, and why is the wrong-but-zero program not a successful Hello World test?
4. Which three Git states did you compare, and what does a local commit capture?
5. Why does an ignore rule not remove a previously tracked secret? What would you do if a real credential were exposed?
6. What exactly did unstaging change? Why was the external backup necessary before the working-tree restore?
7. What does your package inventory establish that the lock description does not, and vice versa?
8. Which local observations justify your smallest correction to the interpreter mismatch? Which details remain unknown?
9. What did your fresh rebuild demonstrate, and what can it not establish about other platforms or dependencies?
10. Which health gates are still pending, and what is the smallest authorized action to address each?

Use task acceptance checks as the review criteria rather than a new numeric project score. A mentor or self-reviewer should be able to trace each claimed capability to an observation, explanation and scope. The formal project rubric belongs in `Projects/project-acceptance-criteria.md` and is not replaced by these criteria.

**Independent laboratory PASS:** all mandatory local tasks have been completed independently with required practical evidence; the mismatch is correctly diagnosed; the required health gates are supported; recovery safeguards were observed; no credential exposure or unauthorized/destructive operations occurred; and the evidence/report is honest. Optional unavailable features are explicitly recorded, not falsely claimed. If any local core evidence is missing, the laboratory is PENDING for live completion, even if conceptual reasoning is correct. A known non-safety deficiency with a safe correction is REMEDIATE; repeat the affected task and final health check. A safety breach requires STOP and authorized resolution before further assessment. If you depended on a full guided walkthrough, the affected independent skill remains pending until demonstrated independently.

Review your evidence, not the number of commands executed. If your conclusions and observations disagree, revise the explanation or repeat an authorized check; do not change the original record to fit the answer. This laboratory is preparation for, not a substitute for, the assessed project and later integrated capstone.

**Next scheduled file — Project phase:** `Projects/README.md`. Proceed only after the independent laboratory decision and the next explicit learning instruction.
