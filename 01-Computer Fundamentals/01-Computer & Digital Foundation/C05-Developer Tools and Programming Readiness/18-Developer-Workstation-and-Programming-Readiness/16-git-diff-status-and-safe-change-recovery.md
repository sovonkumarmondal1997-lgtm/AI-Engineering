# Lesson 16 — Git diff, status and safe change recovery

## 1. Lesson orientation, learning objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `16-git-diff-status-and-safe-change-recovery.md`

**Learning position:** Final theoretical lesson, after Lesson 15 and before `Labs/README.md`. Lesson 10 established Git snapshots and local repository states; Lesson 12 established safe staging and secret exclusion; Lesson 13 established documentation and evidence practices; Lesson 15 established health gates H01–H12. This lesson supplies the recovery exercise for H09 and requires a repeat health check. The later independent laboratory and project still require their own evidence.

### 1.1 Engineering problem

Imagine that you edit a project's README, prepare the change for a commit, and then decide the change needs further review. You want to remove it from the proposed commit without losing your work. Later you discover that one experimental line should be returned to its previous value, but you also want to keep a copy for reference.

These are two different objectives. The first changes the proposed commit; the second changes the actual file. Treating both as a generic “undo” operation can destroy unique work. Git offers several mechanisms, but it cannot infer which version you want to preserve. A reliable engineer identifies the affected state, chooses a precise source and destination, preserves unique information, then verifies the result.

**Safe change recovery** is the controlled process of preserving needed work and restoring a specifically authorized state, supported by evidence of the before and after conditions. It is not a promise that every mistake is reversible.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Identify the working tree, index and HEAD commit as independent Git states.
- Read normal two-column short status and recognize when a state is outside this lesson's safe scope.
- Explain and inspect both default and staged diffs, including changes that coexist in both comparisons.
- Identify the source and destination of `git restore --staged -- README.md` and `git restore -- README.md`.
- Selectively unstage a known tracked file without removing its saved working-tree edit, in the ordinary clean-index/modified-file scenario taught here.
- Protect unique work by making a new external file copy, verifying it, and checking the exact scope before an authorized file restoration.
- Verify that the original baseline, other files and backup remain intact after a one-file recovery.
- Distinguish a filesystem backup, an unstage, a working-tree restore, a commit reversal and a history rewrite; understand when to stop rather than attempt recovery.
- Repeat Lesson 15's health checks, document recovery evidence honestly and identify the remaining module and stage requirements.

### 1.3 Prerequisite diagnostic

| Prior knowledge | Recall question | Revisit if uncertain |
|---|---|---|
| Files, directories and working directory | Does a relative filename resolve from the folder shown in the editor or the actual shell directory? | Modules 10–11; Lesson 02 |
| Shell and editor | Does an unsaved editor tab necessarily match the bytes stored on disk? | Lessons 01–02 |
| Local Git | What is the difference between the working tree, index and a commit? | Lesson 10 |
| Remote repository and trust | Does a local operation normally upload data? Why must unknown remotes not be used? | Lesson 11 |
| Secret protection | Does `.gitignore` remove a tracked file or erase history? | Lesson 12 |
| Backup and integrity | Why must a separate copy exist and be checked before a destructive action? | Modules 10, 14 |
| Evidence and documentation | How do expected results differ from observed results? | Lesson 13 |
| Execution contracts | Why do stdout, stderr and exit status need separate verification? | Lesson 14 |
| Integrated health checks | Which gate was deferred, and why does a preliminary pass not certify Stage 1 entry? | Lesson 15 |

If a prerequisite is missing, revise that concept before attempting a state-changing command. Do not use a real project to learn recovery through trial and error.

### 1.4 Progression and boundaries

Read-only inspection → predict state transitions → preserve the known edit → stage and inspect → selectively unstage → verify the preserved edit → explicitly authorize a scoped restoration → verify baseline and backup → repeat health checks → demonstrate independent mastery.

Only regular, known, tracked text files in an ordinary disposable repository with an existing baseline commit and no merge, rebase or conflict in progress are used. This lesson does not teach advanced history manipulation, stash workflows, conflict resolution, recovery of lost objects, reflog-based repair, secret removal from history, CI/CD, remote repair, or independent Python programming. No paid service, new hardware, account, network connection or administrative privilege is required.

## 2. Fundamental concepts — states, snapshots and recovery

### 2.1 Recall the three states

| State | What it represents | Where to observe it |
|---|---|---|
| Working tree | The saved files in the checked-out project | Editor after saving/reloading; filesystem |
| Index (staging area) | The content selected for the next ordinary commit | `git diff --staged`, `git ls-files`, `git show :README.md` |
| HEAD commit | The currently checked-out committed snapshot, normally through the current branch | `git log -1`, `git show HEAD:README.md` |

The index is not simply a list of file names. In a normal repository it identifies the content and relevant mode of each tracked path selected for the next snapshot. Staging a file records its content as it exists at that time; later editing the file does not automatically update the index. The working tree is not the editor's unsaved buffer. Git commands generally operate on saved filesystem content, not pending text in an editor tab.

HEAD is a reference to the currently checked-out state: in a normal branch checkout, it refers to the branch that names the current commit. In a detached state it can refer directly to a commit. An initialized repository with no commits has an unborn branch; a current commit cannot yet be resolved. This lesson requires an existing HEAD commit and an ordinary branch checkout. Do not attempt the recovery exercise in a detached or unborn state.

```text
                           Git repository
                  ┌──────────────────────────────────┐
                  │ HEAD → current commit → snapshot │
                  │                                  │
                  │ Index → proposed next snapshot   │
                  └──────────────────────────────────┘
                                    ↑
                                    │ git add (saved content)
                                    │
                            Working tree on disk
                                    ↑
                                    │ Save
                            Editor buffer (UI state)
```

The three representations may be identical or different. In the simplified diagrams in this lesson, only the contents of one regular file are shown; real Git also tracks modes and may apply filters or line-ending conversion. A commit ID identifies a Git object, not a whole workstation or every file on disk.

### 2.2 What recovery means in each state

| Intent | Action category | State changed | Preservation requirement |
|---|---|---|---|
| Understand what changed | Inspect status and diffs | No intentional content change | Protect private output |
| Preserve a unique saved edit | Make a file copy outside repo | New backup file | Verify source and destination; do not overwrite |
| Remove a change from the next commit | Selective unstage | Index for named path | Confirm saved work and any distinct staged content are preserved |
| Discard one known uncommitted edit | File-scoped restore | Working-tree path | Verified backup, inspected source, explicit decision |
| Reverse a previously committed change | Revert, concept only | A new commit in normal successful use | Review effects and coordinate with owner |
| Rewrite existing history | Advanced operation, out of scope | References and history may change | Specialist authorized procedure |

A backup adds a copy; a restoration replaces state. Unstaging is not a backup and does not mean “delete this file.” Revert and restore are different despite their similar names. History rewriting is not needed for ordinary review and recovery.

### 2.3 Tracked, staged, untracked and ignored are not synonyms

A path is tracked if it is represented in Git's tracking state, including a newly staged path. A tracked file can be unchanged, modified, staged, or simultaneously staged and modified again. A newly created untracked file is not included in a commit just because it exists inside the repository. Ignored files are normally excluded from ordinary discovery/staging of eligible untracked paths. A previously tracked file is not automatically untracked by a matching ignore rule.

For this lesson, `README.md` must already be in HEAD and in the ordinary index. Do not apply the demonstration to a new file, a deleted file, a symlink, a directory, a submodule, a conflict, or a file whose staged version contains unique work not present on disk. In general a restore can remove a tracked path when it is absent from the restore source; the exercise intentionally avoids that case.

## 3. Internal working mechanisms — comparisons and state transitions

### 3.1 Two different diffs

A diff describes differences between two representations. Git's default content comparisons are deliberately different:

```text
HEAD snapshot      Index snapshot       Working-tree file
     [A]    --------> [B]     ----------> [C]
        git diff --staged         git diff
        old A → new B             old B → new C
```

Read the arrows as comparisons, not file transfers. The patch direction is from the old state toward the new state shown in the labels. No restore or staging is performed by these inspection commands.

| Command | Old side | New side | Question |
|---|---|---|---|
| `git diff -- README.md` | Index | Working tree | What saved changes are not yet staged? |
| `git diff --staged -- README.md` | HEAD (ordinary existing commit) | Index | What changes are selected for the next commit? |
| `git diff HEAD -- README.md` | HEAD | Working tree, with tracked path considerations | How does this working version compare with the committed baseline? |
| `git status --short` | Summarizes index/HEAD and working/index relationships | Path state summary | Which paths require inspection? |

`--cached` is another name for `--staged` in `git diff`. If there is no HEAD and no explicit comparison commit, a staged diff shows the staged changes against an empty baseline. That does not make the unborn repository suitable for this exercise. Do not substitute another recovery command if HEAD is absent.

A path-limited diff is useful after the whole-repository inspection. It cannot establish that other paths are unchanged. Ordinary diffs also do not enumerate every untracked or ignored file and cannot display unsaved editor buffers. A staged diff can be empty even when an unstaged change exists; a default diff can be empty even when a staged change exists. Review both and status.

### 3.2 Read a patch without treating it as an error

ILLUSTRATIVE simplified diff (the actual blob IDs, line numbers, context and color may vary):

```diff
diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1,3 +1,3 @@
 # Module 18 workspace
 
-Purpose: practice
+Purpose: experiment
```

In an actual unified diff, the header lines identify the compared paths; `---` denotes the old side and `+++` the new side. The hunk header describes a region in both versions (starting line and count). A line beginning with `-` is removed from the old side in that comparison; `+` is added to the new side; unchanged context has a leading space. Those symbols do not mean an operation has already deleted or inserted text. A diff is evidence of a difference, not an instruction to run a recovery command. The displayed patch above is illustrative, not a file to apply.

Git may use a pager. If the configured pager displays `(END)`, press `q` to leave the pager (where supported) instead of typing another command into it. A read-only alternative for Git's own pager is `git --no-pager diff -- README.md`. Unknown external diff programs, text conversions, filters or configured helpers are outside this bounded lesson; stop if unexpected code or prompts appear.

### 3.3 Understand the short status columns

For ordinary non-conflicted paths, the first column describes the index relative to HEAD; the second describes the working tree relative to the index. A blank position means no reported change in that comparison. The examples below replace blanks with `·` only to make the positions visible. Real output contains spaces, not dots, in short-format status.

| Visible notation | Index vs HEAD | Working vs index | Interpretation |
|---|---|---|---|
| `·M README.md` | unchanged | modified | Saved edit is unstaged |
| `M· README.md` | modified | unchanged | Edit is staged; no further saved edit |
| `MM README.md` | modified | modified | The file has a staged version and a different working version |
| `A· notes.md` | added | unchanged | Newly added path is staged |
| `·D README.md` | unchanged | deleted | Tracked path missing on disk |
| `D· README.md` | deleted | unchanged relative to index | Removal selected for commit |
| `?? note.txt` | special code | special code | Untracked path |
| `!! .venv/` | special code | special code | Ignored path when requested |
| No line for README | no reported change | no reported change | In the normal exercise, the tracked file matches the selected baseline |

Unmerged entries such as `UU` are conflict codes, not ordinary independent X/Y comparisons. Stop if any unmerged state or operation in progress exists. Do not apply the lesson's recipe to conflicts. Similarly, do not infer safety solely from an empty status: ignored files, external state, configuration, unsaved buffers and some special tracking settings can be outside that report.

### 3.4 Why a normal unstage preserves the working file

```text
Before unstage:           HEAD A | index B | working B
                                └─── A → index
Command:                  git restore --staged -- README.md
After unstage:            HEAD A | index A | working B
```

With `--staged` and no `--source`, Git normally restores the named index entry from HEAD. The working file is not the destination. HEAD and its branch are not moved by this operation. For our exercise the index B and working B represent the same experimental edit, and the external backup preserves B. The default diff now shows A→B, while the staged diff is empty for that file.

The term “unstage” is useful but incomplete without the source. If HEAD is A, index B and working C, an unstage changes the index to A and leaves working C. The separately staged B may no longer be readily available through the index. Do not assume every unstage preserves every unique representation. If `MM` appears, review both diffs and preserve both versions using an approved process before any write; in this beginner lesson stop instead of acting on that state. A filesystem copy of C alone does not capture B.

### 3.5 Why a plain restore can discard work

```text
Before restore:           HEAD A | index A | working B
                                           ↑
                                           └─ index A → working file
Command:                  git restore -- README.md
After restore:            HEAD A | index A | working A
Outside repo:             verified backup B remains unchanged
```

With neither `--staged` nor an explicit source, the normal destination is the working tree and the default source is the index. If the index is B rather than A, a plain restore uses B; it does not inherently mean “return to the last commit.” The exercise verifies index=HEAD before the restore. This operation can overwrite the current saved file and lose unique uncommitted work. Git offers no general undo guarantee for this loss. The independent external copy, not an assumed internal Git object, is the recovery safeguard.

`--` separates options/revision arguments from the path argument; it is not a confirmation prompt, a wildcard guard, or a guarantee that the named path is safe. Here the exact existing regular filename `README.md` is deliberately used from the verified project root. Do not broaden the path to a directory, wildcard or all files. `git restore` can act on both index and working tree when additional flags are used; those combinations are outside our practical scope.

## 4. Worked examples — predict before acting

### 4.1 The required four-stage exercise

Let A = `Purpose: practice`, B = `Purpose: experiment`. The values below represent one line; the other lines must be unchanged. Start after a verified baseline commit containing A.

| Step | Working | Index | HEAD | Short status (visible blanks) | Default diff | Staged diff |
|---|---|---|---|---|---|---|
| Baseline | A | A | A | no line | empty | empty |
| Save edit | B | A | A | `·M` | A→B | empty |
| Stage edit | B | B | A | `M·` | empty | A→B |
| Unstage edit | B | A | A | `·M` | A→B | empty |
| Back up B, verify and explicitly restore | A | A | A | no line | empty | empty |

At all these stages HEAD refers to the same baseline commit. The backup outside the repo is not a Git object or a stage, and should remain B. Notice that stages 2 and 4 look identical in the table; the difference is that a staging/unstaging sequence has been verified, not that a commit was created.

### 4.2 A second saved edit after staging (conceptual)

Suppose A = practice, B = experiment and C = review. You saved B, staged it, then saved C without staging again.

```text
HEAD:           Purpose: practice
Index:          Purpose: experiment
Working tree:   Purpose: review

Status: MM README.md
Staged diff:    practice → experiment
Default diff:   experiment → review
```

If a normal commit were made now, it would record B, not C. If only the index were reset to A, working C would remain, but the independent staged B would no longer be selected. If only the working file were restored using the default source, B would replace C. Neither is automatically a safe choice. The correct beginner decision is to inspect and stop; do not execute the destructive action on this mixed state. In real work, preserving the distinct index version as well as the saved working version may require an experienced reviewer and approved tooling.

### 4.3 A new note and an unsaved editor buffer

An untracked `note.txt` contains a unique note. It is not in HEAD; the normal staged/default diffs do not establish its contents. Git cannot reliably reconstruct arbitrary untracked data from a commit that never contained it. The same is true of unsaved text that never reached the filesystem. An editor's local history, filesystem snapshot or backup may help in some situations, but availability and retention vary. Do not test recovery by deliberately deleting that note. Save and copy unique work first.

### 4.4 Why a diff is not a complete backup

A patch describes a change relative to a particular base. Its applicability can depend on context, file modes, normalization and options. A normal diff may omit untracked/ignored files or contain a binary-change indicator rather than the complete file contents. A patch can also contain sensitive data. A verified file copy is a simpler preservation method for this exercise because it contains the actual saved bytes of the known regular text file. It is still only a copy of that one file, not a complete disaster-recovery system.

## 5. Engineering safeguards and recovery decision process

### 5.1 Choose the least destructive action

```text
Need to understand a change?
    → Inspect whole status and both diffs (no write intended).
Need to change only the next commit?
    → Verify existing HEAD, exact file and state; preserve unique versions.
    → If simple known staged edit: selective unstage; verify disk unchanged.
Need to discard a saved edit?
    → Confirm ordinary tracked file, known index source, authorization.
    → Create new external backup; verify bytes and readability.
    → Check for unexpected changes again; explicitly decide to discard.
    → Restore one file only; verify source, destination, backup and HEAD.
Unknown state / real secret / missing backup / conflicts?
    → STOP; protect evidence and consult the owner.
```

A failed or incomplete check is a reason to investigate, not permission to broaden the command. Stop if another process or collaborator changes the target, if a symlink or unexpected path is involved, if a permission prompt occurs, if a backup destination exists, if the disk has insufficient space, or if the repository contains real credentials or unique work. Keep the file closed in any other editor and suspend autosave for the specific synthetic file if necessary using a safe authorized workflow; do not modify global editor settings. Reload the file after restore before editing so stale buffers cannot accidentally overwrite it.

### 5.2 What to preserve and where

For this lesson, create a private sibling evidence directory outside the repository and any other Git root. Use a new filename that does not exist. Preserve the full edited README, not only the changed line. Keep a baseline commit ID and record the expected target line. Inspect the copy and compare it with the actual saved source before modifying the source again. A matching byte comparison is stronger than comparing a single displayed line. Two equal SHA-256 hashes are strong evidence of matching bytes, not proof that a backup is durable, authorized, recoverable across disasters or safe to share. This exercise uses a direct byte comparison plus a manual read-back.

```text
module18-recovery-practice/        # new private parent, not a Git repo
├── recovery-guided/               # disposable Git root
│   ├── README.md
│   ├── hello.py
│   ├── failure.py
│   ├── wrong.py
│   ├── .gitignore
│   ├── .env.example
│   ├── .env                       # ignored synthetic marker
│   ├── .venv/                     # generated, ignored
│   └── .git/                      # generated local Git metadata
├── evidence-private/              # outside Git root
│   └── README-before-restore.md   # new verified copy of B
└── recovery-replay/               # separate fresh reconstruction later
```

This tree is a practice design, not an addition to the original curriculum tree. Do not copy a whole repository or `.venv` to preserve one line. Do not store a real `.env`, private key, full environment dump or sensitive diff in evidence. Gitignore is not an access control or encryption mechanism. Keep evidence local, with the authorization and retention requirements of your learning environment.

### 5.3 Tools and access tracks

| Track | Available environment | What can be achieved |
|---|---|---|
| A | Approved editor, Git 2.28+ and Python with venv/pip | Full local exercise and health replay; VS Code checks if available |
| B | Plain editor, terminal, Git and Python | Equivalent local behavior; VS Code GUI evidence remains pending |
| C | Git but Python or venv/pip unavailable | Actual local Git recovery with manual copy/read-back; byte comparison and affected health gates pending if no approved comparison tool |
| D | No approved Git or no writable authorized directory | Paper state tables and supplied scenarios; H09 live evidence remains PENDING |

`git restore` is available in Git 2.23 and later; this lesson uses the higher minimum because the fresh setup uses `git init --initial-branch=main`, available from 2.28. Verify `git --version`. On restricted systems use the approved existing tools; do not install or upgrade without permission. The Git subcommands in the lesson work in normal Bash/zsh and PowerShell environments; paths and status inspection differ. Command Prompt is awareness only: use the previously approved shell track rather than mix syntax. macOS and Linux can have different Git packaging and filesystem case/line-ending behavior; follow the existing version and authorization guidance. WSL, if already available, is a separate Linux environment; do not use a Windows venv from WSL.

### 5.4 Actions excluded from this exercise

Repository-wide destructive reset, untracked-file cleaning, forced remote updates and history rewriting are not part of this lesson. Specifically, do not execute `git reset --hard`, `git clean -fd` or force-push. These can discard saved changes, remove untracked files or overwrite shared references. A normal revert is conceptually different: it records a new change intended to reverse a prior commit, preserving the earlier history. It can have conflicts or other consequences, and is not needed here. Do not run it to solve an unstaged-file problem. No actual commit reversal or history rewriting is required.

## 6. Tools, commands and cross-platform reference

### 6.1 Preflight and read-only observations

Execute commands individually in the verified root of the synthetic practice repository. Verify the shell's working directory using `pwd` on Bash/zsh or `Get-Location` in PowerShell. Review the actual results at every boundary. Git commands below use common syntax in both shells. Read-only means no intentional change to file content or committed history; Git may refresh metadata such as index stat information during inspection.

| Command | Meaning and expected behavior | Scope and safety |
|---|---|---|
| `git --version` | Displays installed Git version | No repository required |
| `git rev-parse --show-toplevel` | Displays ordinary working-tree root; fails outside one | Compare with exact authorized directory, not merely its final name |
| `git rev-parse --verify HEAD` | Resolves current commit ID in the normal practice repo; errors if missing | Stop on missing HEAD; no history change |
| `git branch --show-current` | Shows current branch; can be empty when detached | Require `main` for fresh exercise |
| `git status` | Long summary, including ordinary in-progress operation information | Stop on unexpected changes, conflict, merge/rebase or unknown state |
| `git status --short --untracked-files=all` | Compact summary including untracked paths individually | Check whole repository first; ignored files need separate inspection |
| `git status --ignored --short` | Includes ignored paths in summary | Redact private names; confirm expected generated state |
| `git ls-files -- README.md` | Lists indexed path if present | Verify the intended tracked file, not its exact bytes |
| `git show HEAD:README.md` | Reads README contents from HEAD | Only for known synthetic content; colon syntax identifies committed path |
| `git show :README.md` | Reads ordinary stage-zero index entry | Conflicts may have no stage-zero entry; stop |
| `git diff` | Working tree vs index | Inspect all reported tracked changes; private output |
| `git diff --staged` | Index vs HEAD for existing commit | Inspect all proposed changes |
| `git diff -- README.md` | Limits default comparison to named path | No write; does not inspect other paths |
| `git diff --staged -- README.md` | Limits staged comparison to named path | No write; not proof of repository-wide state |
| `git log -1 --oneline` | Latest committed ID abbreviation and message | Record full ID separately for exact comparison |
| `git remote -v` | Displays remote configuration | No contact; no remote expected; do not disclose real URLs |

An error is not equivalent to an empty diff. Check command success before interpreting output. If a diff has no output with normal options and succeeds, no difference was reported by that comparison. Do not treat that as a universal absence of unique data.

### 6.2 Controlled writes

| Command | Source → destination | Preconditions | Verify afterward |
|---|---|---|---|
| `git add -- README.md` | Saved working file → index entry | Known ordinary tracked file, inspected diff, intended staging | Default diff empty for this file; staged diff shows intended edit |
| `git restore --staged -- README.md` | HEAD → index entry | Existing commit, expected staged edit, working file matches staged content for this exercise, verified copy | Working file retains B; staged diff empty; default diff A→B; HEAD unchanged |
| `git restore -- README.md` | Index → working file | Existing tracked file, index matches HEAD, only known synthetic edit, backup verified, explicit consent | Working file A; both diffs empty; backup B intact; HEAD unchanged |

The last command is a destructive write to the named working file. Do not put it in a batch of commands that runs without reviewing each preceding observation. Staging can also replace a distinct index representation, so inspect first. A successful status code alone does not prove content preservation.

### 6.3 Backup verification commands (optional exact byte check)

Use the file manager to copy `README.md` to `../evidence-private/README-before-restore.md` as a new file, without overwriting. Verify that both are ordinary files, no symlinks, in the intended locations; open the copy and read the edited line. The following supplied one-line Python command compares both files' actual bytes and prints a Boolean. No third-party packages are involved. It reads but does not modify the files. It uses the `pathlib` standard library and the previously verified venv interpreter. Run from `recovery-guided/` (or the chosen equivalent practice root with the same sibling layout).

Bash/zsh on Linux/macOS:

```bash
./.venv/bin/python -c "from pathlib import Path; print(Path('README.md').read_bytes() == Path('../evidence-private/README-before-restore.md').read_bytes())"
echo $?
```

PowerShell on Windows:

```powershell
& .\.venv\Scripts\python.exe -c "from pathlib import Path; print(Path('README.md').read_bytes() == Path('../evidence-private/README-before-restore.md').read_bytes())"
$LASTEXITCODE
```

`-c` runs the supplied expression; `Path(...)` identifies a relative path; `read_bytes()` reads the complete file; `==` checks equality; `print` displays the result. Expect `True` and exit status 0 before restoration. `False` with exit status 0 means comparison completed but contents differ; do not continue. A missing file or permission problem can produce an exception and nonzero status; diagnose before any recovery action. This is a small-text-file exercise, not a tool for large files.

An optional Linux check is `sha256sum README.md ../evidence-private/README-before-restore.md`. On PowerShell, use `Get-FileHash -Algorithm SHA256 -LiteralPath .\README.md` and `Get-FileHash -Algorithm SHA256 -LiteralPath ..\evidence-private\README-before-restore.md`. Compare the hash fields, not filenames. `-LiteralPath` avoids wildcard interpretation for these cmdlets. These are read-only file-content checks; no signature, metadata or access-control validation is implied. If the commands are unavailable, do not install tools just to perform this check; use the approved byte-comparison method or record exact verification as pending. A visual line match alone is weaker evidence.

### 6.4 Status variables and evidence integrity

Bash/zsh: `echo $?` immediately after the Git or Python command. PowerShell: `$LASTEXITCODE` immediately after the native Git or Python command. For PowerShell cmdlets, `$?` and error records describe success differently; do not use `$LASTEXITCODE` to certify a file-manager or cmdlet copy. Inspect the actual destination. If you run another command first, you may no longer be measuring the intended process status. Follow Lesson 14 for standard stream capture and interpretation. An intentional failure fixture has status 3 and still meets its own negative-test contract. No unknown command should be run solely to obtain an exit code.

## 7. Guided practical activity — safe selective recovery

**Purpose:** Demonstrate the four required states and preserve the experimental README edit before restoring the committed baseline. Then repeat the preliminary workspace health check from Lesson 15. This is a lesson-level exercise, not the later integrated lab or assessed project.

**Resources:** Approved local Git, a plain editor or VS Code, a file manager, a private disposable workspace, and an approved Python interpreter with venv/pip for the integrated checks. Use no real credentials, external remotes, package downloads or elevated privileges. Budget enough disk space for the text files, local Git metadata and two small virtual environments. Read all steps before starting. Run only the indicated command for the current state; do not paste the entire procedure into a terminal at once.

### 7.1 Establish a known baseline

Prefer a fresh `recovery-guided` workspace inside the private `module18-recovery-practice` parent described in section 5.2. Alternatively use the exact authorized Lesson 15 preliminary workspace **only** if it is disposable, its baseline is verified, it has no unique work, and you adapt the external backup path to its actual private sibling directory. Do not change an earlier frozen educational file or a real project. Keep the Lesson 15 preliminary report separately. The following instructions assume the fresh layout.

Create the new private parent, `recovery-guided` and `evidence-private` using the file manager. Confirm that neither directory contains existing work, is a symlink, or belongs to another Git repository. Open the guided directory in the editor and shell. Run `pwd` or `Get-Location` and `git rev-parse --show-toplevel` before initialization. A not-a-repository error is the expected result for this new location; if a parent repository is discovered, choose another authorized location. If the command fails for a different reason, investigate instead of assuming the location is safe.

Create the following supplied files using the editor. Save and inspect each. These fixtures are identical to the module roadmap's execution contracts. If you need more explanation of their code, revisit Lesson 14.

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

`.env.example`:

```text
DUMMY=
```

`.env` (synthetic marker, never a real credential):

```text
DUMMY=NOT_A_SECRET
```

Do not load `.env` into a shell or program. The marker exists solely to verify ignore and tracking behavior.

Create `README.md` using the sample below. It is a minimal reconstructable description, not the educational module README. If only Git is available, keep the Python portion as documented requirements and mark the relevant health gates pending rather than inventing runtime results.

````markdown
# Module 18 — Recovery workspace

Purpose: practice

## Scope and prerequisites

Local synthetic practice only; approved private directory, plain editor,
Git 2.28+ and a verified compatible Python with venv and pip. No external
application dependencies, remote service, real credential or administrator
access required. Actual tested platform and versions belong in the private
health report. The commands below assume the verified project root.

## Inputs

Recreate these six reviewed files from the lesson or a verified local clone:
README.md, .gitignore, .env.example, hello.py, failure.py, wrong.py.
Create a separate ignored .env containing only DUMMY=NOT_A_SECRET.
Do not copy .venv, .git, private evidence or actual credentials from an
existing workspace. A clone legitimately creates its own .git metadata.

## Setup — Bash/zsh

Use a previously verified base python3 (not an activated project venv).
Confirm that .venv does not already exist before creating it.

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
```

## Setup — PowerShell

Use the previously verified base Python command (here python). If the
approved base command differs, use that verified command instead. Do not
invoke an unverified launcher that might install a runtime automatically.
Confirm that .venv does not already exist before creating it.

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
```

## Run — Bash/zsh

```bash
./.venv/bin/python hello.py
echo $?
./.venv/bin/python failure.py
echo $?
./.venv/bin/python wrong.py
echo $?
```

## Run — PowerShell

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

Expected contracts: hello.py prints Hello, Module 18! to stdout, stderr
empty, status 0. failure.py prints Synthetic failure to stderr, stdout
empty, status 3. wrong.py prints Goodbye to stdout, stderr empty, status 0;
it intentionally fails the Hello World output requirement. Use the separate
stream capture method in Lesson 14 if verifying the streams independently.

## Local version control

For a new non-repository directory only, confirm the intended root and
absence of a parent repository, initialize Git with branch main, configure
synthetic repository-local identity, inspect ignore rules, stage only the
six named reviewed files, inspect the staged diff, and commit the baseline.
For an existing verified clone, inspect the existing commit and root instead
of initializing or committing again. No remote connection is required.

## Verification and limitations

Expected: intended project venv, correct output contracts, no broken
declared requirements, reviewed local commit, ignored untracked dummy .env.
Record actual observations separately. A clean tracked status does not
prove absence of ignored files, and a venv is not a security boundary.
Windows/macOS behavior depends on the installed tools. If the required
software is unavailable, stop and record the affected practical gate pending.
````

Check the README includes exactly one `Purpose: practice` line and no real credential. Confirm the base interpreter is an approved base installation (the prefix equality should be `True` in the expected normal base case); if not, follow Lesson 05's inspection process. Use the README's setup commands for your shell, one at a time. Confirm expected venv path and package association. The intentional program failures will be checked again after recovery. Do not attempt to repair a missing Python distribution or install packages merely to finish this Git exercise.

Initialize only a newly verified non-repository directory. In an already verified disposable Lesson 15 repo, do **not** run init again; inspect its existing commit and substitute the appropriate baseline line only if the original procedure and exact intended state are known. If in doubt, use a new repo.

```bash
git init --initial-branch=main
git rev-parse --show-toplevel
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git check-ignore -v -- .env
git ls-files -- .env
git status --ignored --short
```

`--local` explicitly writes the current repository configuration, not the global user configuration. Confirm the actual root and dummy exclusion. Then stage the six reviewed files:

```bash
git add -- README.md hello.py failure.py wrong.py .gitignore .env.example
git diff --staged
git status --short
git ls-files
```

Review all staged contents, including the template. The literal marker in README's instructions is fictional; the actual `.env` must not be in the index. If any unknown path or real data appears, stop without committing. If the review succeeds and no unexpected hook/signing policy intervenes, commit:

```bash
git commit -m "Add recovery practice baseline"
git rev-parse --verify HEAD
git branch --show-current
git status
git status --short --untracked-files=all
git diff
git diff --staged
git show HEAD:README.md
git show :README.md
git remote -v
```

**EXPECTED:** branch `main`, nonempty HEAD identifier, no ordinary tracked or untracked changes, both diffs empty, and `Purpose: practice` in both stored representations. No configured remote. The ignored dummy and venv may still exist. Record the full HEAD ID as `baseline_id` in private notes. Do not assume an ID or copy someone else's result. Verify the index inventory contains only the six named files; keep the original README's other text unchanged during the exercise.

### 7.2 Predict and save the first edit

Before changing the file, complete the first three rows of your prediction table. In the editor, modify **only** the known line `Purpose: practice` to `Purpose: experiment`. Save. Verify the disk file (reopen or reload it), close other editing instances and check repository root again. Run:

```bash
git status --short --untracked-files=all
git diff
git diff --staged
git diff -- README.md
git show HEAD:README.md
git show :README.md
```

**EXPECTED:** short status begins with a blank followed by `M` for `README.md`. The default diff shows the single substitution, the staged diff is empty, HEAD and index still contain `practice`, and the working file contains `experiment`. If another change exists or either comparison differs from the prediction, stop and inspect. Do not stage anything yet.

### 7.3 Create and verify the external copy

Use the file manager to copy the saved README to `evidence-private/README-before-restore.md` in the sibling directory (not inside `recovery-guided`). Ensure that destination does not already exist; never overwrite a prior backup. Check both exact locations and that both are ordinary files. Open the backup and verify the full text and `Purpose: experiment`. Use the byte comparison in section 6.3 or an approved equivalent exact content check. Expect `True` and status 0. Record actual result and the date. Keep the backup unchanged. If exact verification is unavailable, the theory and read-only inspection remain available, but do not proceed with file restoration until the backup is adequately verified.

This copy is created early to protect the edited bytes before index operations, and will be reverified immediately before restoration. It is not a complete backup of the computer or Git metadata.

### 7.4 Stage the one known edit

Only when the whole-repository status and both diffs show the expected simple state:

```bash
git add -- README.md
git status --short --untracked-files=all
git diff
git diff --staged
git diff --staged -- README.md
git show :README.md
git rev-parse --verify HEAD
```

**EXPECTED:** `M` then a blank for README, an empty default diff, exactly the planned staged diff, index B, working B and HEAD A. Compare the HEAD ID with `baseline_id`. Do not make a commit; this stage intentionally represents an edit you have not yet decided to include. If default diff is not empty, do not perform the next step: a separate staged version may contain unique work. Verify the backup still matches the saved file.

### 7.5 Selectively unstage while preserving the edit

Confirm the index and working representations are equivalent in the normal practice comparison, only README is staged, HEAD is the known baseline, and the copy has been verified. This is a change to the index, not a deletion of the working file.

```bash
git restore --staged -- README.md
```

Inspect success and then:

```bash
git status --short --untracked-files=all
git diff
git diff --staged
git diff -- README.md
git show :README.md
git show HEAD:README.md
git rev-parse --verify HEAD
```

**EXPECTED:** the README modification is now unstaged, staged diff empty, default diff still shows `practice` → `experiment`, index and HEAD are A and the HEAD ID is unchanged. Open the saved working file; confirm B. Repeat the exact byte comparison with the backup; expect `True`. This proves that the specific saved edit was not removed by selective unstaging. Do not assume it proves preservation of a distinct staged edit in another scenario.

### 7.6 Decision gate before restoring the working file

This is the first command in the exercise intended to discard a saved edit. The command is optional until you have verified the safeguards and explicitly chosen to perform the synthetic discard. If you decline, retain your file and mark H09's restoration component PENDING; do not misreport a pass.

Check every item before executing:

- [ ] This is the authorized disposable practice repository and the shell root matches it exactly.
- [ ] HEAD resolves to `baseline_id`, ordinary branch is expected, no conflict or operation in progress.
- [ ] Whole-repository status contains only the known unstaged README change (ignored practice state is separately checked).
- [ ] Both diffs were reviewed: staged diff empty, default diff only changes the intended line.
- [ ] Index and committed README contain the baseline text; working file contains the experimental text.
- [ ] External backup exists as a regular separate file, readable and byte-identical to the current saved edited README; exact location and filename verified.
- [ ] No other process or unsaved editor buffer can overwrite the target; no unknown data, credential or other edit is present.
- [ ] You explicitly intend to replace **only this synthetic README edit** with the verified index version, and understand that Git does not guarantee an undo.

If any check fails, do not run the following command. Consult the owner if this is not your authorized environment.

Only after the decision above, execute this single command from the verified root:

```bash
git restore -- README.md
```

It overwrites the saved README with the index version. `--` introduces the exact path; do not substitute `.` or a wildcard. No commit, branch move or remote operation is needed.

### 7.7 Verify restoration and backup preservation

Immediately inspect the exit status of the preceding native command. Reopen/reload README from disk. Run:

```bash
git status --short --untracked-files=all
git diff
git diff --staged
git show HEAD:README.md
git show :README.md
git rev-parse --verify HEAD
git ls-files
git status --ignored --short
git ls-files -- .env
git check-ignore -v -- .env
```

**EXPECTED:** working README now contains `Purpose: practice`; index and HEAD also contain that value. Both diffs and ordinary status are empty. HEAD is unchanged and the tracked inventory remains six approved paths. The dummy remains ignored and untracked. Read the external copy independently: it must still contain `Purpose: experiment` and the rest of the original edited document. Use the section 6.3 comparison again; it should now print `False` and return status 0 because the working file and preserved edited copy intentionally differ. A false comparison alone does not prove successful preservation: separately compare the copy to its earlier recorded content/hash and verify readability.

For exact before/after evidence you may record the backup's SHA-256 before and after (section 6.3) or retain a separate private copy and compare bytes. Do not expose private paths or evidence to public repositories. In an ordinary fresh lab with no content transformations, the working README after restore matches the committed content; Git may apply line-ending conversions on checkout, so use the expected text and empty Git comparisons as well as appropriate disk-level evidence rather than assume blob bytes and on-disk bytes must match on every platform.

If any result is unexpected, stop. Do not run another restore blindly or overwrite the backup. Record the current state and seek appropriate assistance. Optionally after all post-recovery checks, manually reapply the desired line from the external copy to the disposable README, inspect the new diff and decide whether to keep/stage it intentionally; record that the repository state has changed again. Reapplication is not required and must not be confused with the restored-baseline evidence.

### 7.8 Repeat Lesson 15 health gates

Do not reuse preliminary PASS entries as evidence of current state. Run the checks again in the restored workspace, using the following matrix and Lesson 15's procedures. Use the exact README setup commands only to create a **fresh** environment; never recreate or overwrite an existing `.venv` in the same directory. Inspect the existing venv directly in the original workspace. The Lesson 15 supporting knowledge checks (tool roles, remote/SSH trust, lockfile distinctions) still apply.

| Gate | Repeat after recovery | Expected result or handling |
|---|---|---|
| H01 | Verify permission, approved tools, versions and OS/architecture | Same authorized scope; record any changed condition |
| H02 | Inspect editor/file manager, shell cwd and Git root | Intended guided root |
| H03 | Inspect base and venv version and `sys.executable`; editor selection if available | Intended interpreter; record actual path privately |
| H04 | Inspect `sys.prefix != sys.base_prefix` and interpreter-bound pip | True for intended venv; correct pip target |
| H05 | Inspect `pip list` and `pip check`; explain declaration vs lock | No broken declared requirements; actual inventory recorded |
| H06 | Execute all three unchanged fixtures, capturing stdout/stderr and immediate status | Matches table below; semantic failure distinguished |
| H07 | Verify HEAD, tracked inventory, ordinary status, both diffs and remote config | Same local commit; known restored state; no unexpected remote |
| H08 | Check dummy ignore rule and empty dummy index listing; review template | Synthetic `.env` remains excluded and untracked |
| H09 | Verify predictions, saved edit after unstage, external backup, scoped restore and unchanged HEAD | Actual evidence required; pending if any mandatory recovery step not demonstrated |
| H10 | Reconstruct from reviewed README and same fixture inputs in fresh directory | New venv; matching program contracts; limitations recorded |
| H11 | Review README, private learning notes and evidence | Reconstructable instructions; sanitized evidence; no invented observations |
| H12 | Reconcile blockers, limitations, actual vs expected results and next actions | Explicit status for every gate; no premature module or stage approval |

For H03–H05, Bash/zsh (with verified base `python3`):

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
```

PowerShell (verified base `python`, substitute only the known approved base command if different):

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
```

Check success and inspect exact environment identity; a True prefix comparison alone is insufficient. Do not assume a particular pip version. The dependencies are intentionally absent from the application contract, not necessarily every installed bootstrapping tool.

For H06, run the README's three programs using the explicit venv interpreter and capture each status immediately. For separate-stream verification, use newly named files in `evidence-private` according to Lesson 14 (no overwrite of earlier evidence). The following Bash/zsh example is for a fresh capture set only, after verifying all six destination paths do not exist and the evidence directory is correct. The PowerShell example has the same preconditions; choose only your shell's block. Run individually, including the immediate status expression; an intentional nonzero return is expected for the failure fixture.

```bash
./.venv/bin/python hello.py > ../evidence-private/post-hello.out 2> ../evidence-private/post-hello.err
echo $?
./.venv/bin/python failure.py > ../evidence-private/post-failure.out 2> ../evidence-private/post-failure.err
echo $?
./.venv/bin/python wrong.py > ../evidence-private/post-wrong.out 2> ../evidence-private/post-wrong.err
echo $?
```

```powershell
& .\.venv\Scripts\python.exe hello.py > ..\evidence-private\post-hello.out 2> ..\evidence-private\post-hello.err
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py > ..\evidence-private\post-failure.out 2> ..\evidence-private\post-failure.err
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py > ..\evidence-private\post-wrong.out 2> ..\evidence-private\post-wrong.err
$LASTEXITCODE
```

The redirections may create or overwrite destination files; the preconditions above are mandatory. PowerShell versions can differ in how native output is represented or encoded, especially stderr. Inspect the text and actual status; do not assume raw-byte equality across shells. If exact stream bytes are required, use the supplied Python subprocess capture approach from Lesson 14. No actual secrets appear in these programs.

| Fixture | EXPECTED stdout | EXPECTED stderr | EXPECTED status | Interpretation |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | empty | 0 | Correct behavior |
| `failure.py` | empty | `Synthetic failure` | 3 | Intentional negative test |
| `wrong.py` | `Goodbye` | empty | 0 | Process succeeded by status, but Hello World contract failed |

For H10, create a new sibling `recovery-replay` directory outside any Git repository. Reconstruct only the six reviewed input files and the synthetic ignored `.env` from the restored README and supplied fixtures; do not copy `.venv` or `.git`. Repeat the appropriate README setup, Git baseline workflow (if creating a new local repository), and three output checks. Verify the new venv path differs and the selected base version and fixture contents agree with the documented requirements. A newly initialized repository may have a different commit ID even with identical tracked content; compare inputs and behavior, not arbitrary commit-ID equality. Record that this is a same-machine dependency-free replay, not arbitrary cross-platform reproducibility. The later independent lab and project require their own actual evidence.

If you already completed the optional uv exercise in Lesson 08, you may repeat the documented `uv lock --check --offline` in that separate approved uv project with its applicable offline safeguards; do not create a new dependency workflow in this pip practice repo. It is not mandatory for this local core. Keep any missing live VS Code, remote, SSH or uv check appropriately classified, without treating a local simulation as live network authentication.

### 7.9 Evidence record and stop conditions

Complete the following table with actual results. The example entries in the expectation column are predictions, not records of your machine.

| Checkpoint | EXPECTED | OBSERVED (fill in) | Evidence and status |
|---|---|---|---|
| Initial HEAD | baseline ID captured | | |
| Initial README | A in all three states | | |
| After save | working B, index A, HEAD A | | |
| External backup | B; exact bytes verified | | |
| After stage | working B, index B, HEAD A | | |
| After unstage | working B, index A, HEAD A | | |
| Backup recheck before restore | still B, equal to saved file | | |
| Authorized restore decision | explicit and scoped | | |
| After restore | working A, index A, HEAD A | | |
| Backup after restore | still B, readable and unchanged | | |
| Other tracked paths, dummy and HEAD | unchanged as intended | | |
| H01–H12 repeat | actual gate-specific results | | |

Record dates, tool versions, operation, expected and observed outputs, interpretation, evidence class and next safe action. Use Lesson 13's labels OBSERVED, EXPECTED, ILLUSTRATIVE, SUPPLIED and PENDING. Gate results use PASS, REMEDIATE, PENDING and STOP. If H09 was not demonstrated completely, keep its readiness status pending or remediation as appropriate; an actual safety incident requires STOP and owner-approved remediation. Never claim readiness by averaging away a failed or pending critical gate.

Keep the external backup until the assessment/evidence retention period ends and the owner authorizes cleanup. Do not run repository-wide cleanup commands. If no longer needed, remove only your known disposable resources after verifying paths, contents and required retained evidence; no cleanup is required for mastery today.

## 8. Engineering applications, best practices and technical trade-offs

### 8.1 Transfer to real engineering work

| Domain | Example | Transferable principle |
|---|---|---|
| Software engineering | A developer accidentally includes a documentation edit alongside a bug fix | Review both differences, selectively remove a known change from the proposed commit |
| Data engineering | A pipeline configuration contains an experimental setting | Preserve the unique configuration, inspect exactly which version would be recorded, review before recovery |
| DevOps / platform engineering | An engineer prepares a local change to an infrastructure description | Identify the repository and approved change scope; never assume Git restore reverses live infrastructure |
| Backend engineering | A local service README contains a temporary endpoint note | Separate source changes from running service configuration and external state |
| Machine learning / MLOps | A training experiment edits a parameter file | Track source revision, preserve experiment configuration and data/model identifiers separately; Git alone does not recover weights or datasets |
| AI engineering | A prompt/configuration change is staged but a later revision is still only on disk | Distinguish selected snapshot, local experiment and any actual deployment; protect credentials and review changes |

These examples explain the engineering use of the concept, not production recovery procedures. A Git commit or restoration does not automatically change a remote, deploy a service, restore a database, or undo an external operation. Later modules teach deployment and incident recovery controls.

### 8.2 Best practices and trade-offs

| Practice | Benefit | Trade-off or limitation |
|---|---|---|
| Inspect root, whole status and both diffs | Detects wrong scope and mixed state before writes | Adds a small review step; essential when data matters |
| Operate on a single explicit path | Minimizes unintended scope | More commands for several files; do not broaden casually |
| Preserve a separate copy before restoration | Protects known saved bytes against deliberate discard | Requires storage, access control and retention; not full backup |
| Prefer selective unstaging over file restoration for review | Retains the working edit in the normal scenario | Distinct index-only content may be lost; inspect before acting |
| Make small reviewed commits | Clearer checkpoints and diffs | Commits do not protect all untracked, ignored or external data |
| Verify actual source and destination | Avoids assuming restore uses HEAD | Requires understanding index state and platform conversions |
| Keep private evidence outside Git | Reduces accidental staging | Must still protect, retain and back up appropriately |
| Use a normal revert only when appropriate (awareness) | Preserves recorded history while reversing a committed change | May conflict or need coordination; not suitable for every change |
| Repeat health checks after a change | Verifies intended behavior and integrated state | Costs time; choose relevant repeated checks, never skip mandatory gates |

Local history is useful for committed source snapshots but not a substitute for an independent backup and tested restore process. A local copy on the same disk helps with a file-scoped mistake, not hardware failure. Production repositories may have protected branches, access controls, hooks, custom filters, binary assets and collaboration policies; those require separate approved procedures.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic sequence

1. State the intended outcome: understand, unstage, preserve or restore one known file.
2. Confirm authorization, cwd, repository root, normal branch, HEAD, and whether any operation is in progress.
3. Inspect whole status and both diffs, then named path content in HEAD, index and working tree.
4. Classify the actual state. If it differs from the expected simple practice state, stop before writing.
5. Preserve needed versions and verify any backup; avoid exposing real data.
6. Choose the smallest authorized action; never bypass a guard because a command failed.
7. Verify source and destination, remaining state, baseline commit and backup; repeat health checks and record evidence.

### 9.2 Common mistakes and safe responses

| Symptom | Plausible explanation | First evidence / smallest safe response |
|---|---|---|
| Not a Git repository | Wrong directory, absent metadata or environment configuration | Inspect cwd, authorized project location and Git root; do not initialize an unknown directory |
| Wrong repository root | Shell inside an unrelated or parent repo | Stop; open the exact approved practice root |
| HEAD cannot be resolved | No baseline commit or unusual repository state | Inspect status/log; in a fresh authorized repo establish the baseline using the earlier procedure; do not attempt unstaging recipe prematurely |
| Empty staged diff after edit | Edit is only on disk or not saved | Inspect default diff and saved file; do not stage unsaved/unknown work |
| Empty default diff after staging | Working and index match in normal comparison | Inspect staged diff before deciding the next action |
| `MM` status | Separate staged and working changes | Inspect both; protect distinct versions; do not unstage or restore using simple exercise recipe |
| Unmerged/conflicted entry | Merge or other operation in progress | Stop; consult the authorized owner; no conflict-resolution experiment here |
| `git restore` unavailable | Older Git or unexpected executable | Verify version; use conceptual alternative or approved update process; do not substitute destructive commands |
| Backup missing, unreadable or different | Wrong location, unsaved edit, copy failure or new edit | Stop; identify correct saved file; create new verified copy without overwriting previous evidence |
| Index differs from intended baseline | Staged edit still present | Inspect staged diff and intended source; plain restore would use index, not necessarily HEAD |
| README looks unchanged after restore | Editor buffer is stale, command failed or wrong source | Inspect status, saved file and actual return code; reload the known file; do not repeat blindly |
| Unexpected extra changes after restore | Concurrent write, configuration/filter or incorrect target | Stop; preserve evidence and consult owner; do not broaden restoration |
| Ordinary status empty but dummy file exists | Ignored files not included by default | Verify `git status --ignored --short`, `git check-ignore -v -- .env`, and `git ls-files -- .env` |
| Real credential appears in diff/history | Actual security incident | Stop sharing; notify owner; arrange revocation/rotation and authorized remediation as in Lesson 12 |
| Python health check fails after recovery | Wrong interpreter, changed inputs, environment issue or unrelated cause | Inspect actual interpreter, root and fixture contract; compare prior evidence; do not assume Git caused failure |
| Replay cannot run | Missing prerequisite or README assumption | Record exact gap and remediate instructions in authorized scope; repeat verification |

### 9.3 Worked diagnostic example (ILLUSTRATIVE)

A learner sees `MM README.md`, remembers the unstage command, and wants to run it immediately. The staged diff shows `practice`→`experiment`; the default diff shows `experiment`→`review`. A backup of the disk file would contain `review`, not the distinct staged `experiment` version. The learner should not execute either recovery command until the needed versions are preserved and the intended result is clear. For this lesson, stop and use a new simple practice repo rather than attempting to rescue the mixed state. The evidence explains the decision without requiring any destructive experiment.

A second learner has `·M README.md`, an empty staged diff, baseline HEAD and a verified copy, but notices an unsaved editor tab. This is also a stop condition: the backup only represents saved bytes, not the unsaved text. Save the intended synthetic work carefully, recheck the entire state, create a new verified backup and reassess. Do not use Git as the mechanism for recovering unsaved editor memory.

## 10. Independent practice and evidence collection

Use a fresh authorized sibling directory `recovery-independent` and a separate new private backup location (for example `evidence-independent/`). Adapt the comparison path explicitly to that location. Do not copy `.git`, `.venv`, prior backups or earlier results. Reuse the supplied dependency-free programs and reviewed configuration, but create your own README using Lesson 13's structure. Include a single line `Purpose: practice`.

### 10.1 Challenge — explain and recover a different known edit

1. Establish the approved root, interpreter and local repository with an initial reviewed commit. Record baseline ID and track only intended files.
2. Predict what status and both diffs should show after changing only the README line to `Purpose: independent review`. Save the edit and verify the predictions.
3. Create a separate new verified copy of the full saved README. Record its location and comparison result. If any unexpected change exists, stop.
4. Stage only README and inspect both diffs; explain what is currently selected for the next commit.
5. Selectively unstage the file, confirm the disk edit still exists and the backup remains equal. Explain why HEAD has not changed.
6. Decide whether to discard the synthetic edit only after independently rechecking the safeguards in section 7.6. If authorized and explicitly intended, restore just README from the index.
7. Verify the baseline line, backup's independent-review line, HEAD, index, both diffs and unchanged other paths. Repeat health gates from Lesson 15, including a fresh reconstruction for H10.
8. Answer the conceptual mixed-state challenge: A = practice, B = experiment, C = review; give both diffs and explain why a working copy alone does not preserve B. Do not create a destructive mixed-state exercise.
9. Explain how you would protect an untracked note and why Git cannot promise to recover it. Do not delete a note to prove the limitation.

Do this from reasoning, not by copying previous observations. If you need to revisit the guided exercise, record what required help and repeat independently from a new state. For Git-only access, record actual local recovery evidence separately from pending Python health gates. For paper-only access, predict all transitions and identify safety checks, but leave H09 live demonstration pending.

### 10.2 Evidence portfolio

Submit privately a sanitized state-transition table; initial and final commit IDs; full-repository status and both diffs at each intended checkpoint; confirmation of the exact backup path (redacted for external sharing); byte comparison or equivalent verified copy evidence; the explicit restoration decision; post-restore file and backup checks; H01–H12 current gate statuses; and a short explanation of the recovery limits. Do not include real secret values, full system paths, tokens or unrelated files. Record expected and actual observations separately. The later module project criteria, not this exercise alone, determine formal practical readiness.

## 11. Knowledge assessment — attempt before reading answers

Answer in your own words. The questions are formative, not a replacement for the module assessment contract.

1. What do HEAD, index and working tree represent?
2. Does Git ordinarily inspect unsaved editor buffers? Why?
3. What two states does `git diff` compare by default?
4. What two states does `git diff --staged` compare after a baseline commit?
5. What does a staged diff compare against when a repository has no commit and no comparison commit is specified? Is the repository ready for this lesson's recovery procedure?
6. Interpret `·M README.md` and `M· README.md` (dots stand for spaces).
7. Interpret `MM README.md` and explain why it warrants extra care.
8. If default diff is empty but staged diff is nonempty, where is the reported change?
9. Can ordinary diff output establish the contents of every untracked or ignored file?
10. What do `-` and `+` lines mean in a unified diff?
11. After staging B on HEAD A, what version would a normal commit record if you saved C without restaging?
12. What is the default source and destination of `git restore --staged -- README.md`?
13. Given HEAD A, index B and working B, predict all three states after selective unstaging.
14. Given HEAD A, index B and working C, predict what an unstage would do and explain the risk of relying on a copy of C alone.
15. What is the default source and destination of `git restore -- README.md`?
16. If HEAD is A, index B and working C, which version would a plain restore normally put on disk? Should you run it in this exercise?
17. Why must the backup be a new verified copy outside the repository?
18. Why is a patch not necessarily a full backup of a file or workspace?
19. What does `--` mean in the scoped Git commands? Does it guarantee the operation is safe?
20. List the critical checks before deliberately discarding the known saved edit.
21. Can Git reliably recover a new untracked note that was never recorded, or unsaved text? What should you do instead?
22. How does the concept of reverting a committed change differ from file restoration and rewriting history?
23. After the restore, how do you establish that the working file is back to A, the backup remains B and the baseline commit is unchanged?
24. Why must Lesson 15's health check be repeated, and what does a missing H09 demonstration mean for Module 18 and Stage 1 readiness?

### Answer key

1. HEAD identifies the current committed snapshot in the ordinary checkout; index selects next snapshot content; working tree contains saved files on disk.
2. No. Unsaved editor state may exist only in application memory; Git's ordinary file operations read saved data.
3. Index (old) and working tree (new).
4. HEAD (old) and index (new).
5. An empty baseline. This lesson still requires a valid HEAD and verified initial commit before selective recovery.
6. `·M` is a working-tree modification not staged; `M·` is a staged modification with no further reported working change for the path.
7. Both comparisons show modifications. The index may contain unique B while the disk contains C; inspect and preserve needed versions before any write.
8. In the index relative to HEAD; working tree matches the index in that normal comparison.
9. No. Status and separate file inspection are needed, and ignored/unsaved/external content can be outside the report.
10. They identify removed/added lines relative to the old/new sides of the comparison; viewing a diff does not itself change the file.
11. B, assuming an ordinary commit of the existing index without other staging operations.
12. HEAD is the default source and the named index entry is the destination; the working file is not changed in the normal case.
13. HEAD A, index A, working B. The working edit becomes unstaged.
14. HEAD A, index A, working C; the selected B is no longer in the index. C alone does not preserve the distinct B. Stop and protect both if needed.
15. The index is the normal default source; the named working-tree path is the destination.
16. B. No: the lesson's discard exercise requires index=HEAD, a known single unstaged edit and a verified backup plus explicit consent.
17. It protects the actual saved bytes from the intended repository-scoped operation and avoids overwriting prior evidence. Verify the full copy, not merely its existence; it is not a complete disaster backup.
18. A patch is relative to a base, may omit untracked/ignored paths or full binary data, and can fail to apply or expose sensitive content.
19. It separates options/revisions from path arguments. It does not authorize the action, restrict wildcards automatically, verify the path, or preserve unique work.
20. Authorized disposable root, known normal HEAD/branch, no conflicting state, whole status and both diffs, exact regular file, index equals desired baseline, saved edit and external backup verified, no concurrent/unsaved edits, explicit decision and safe scope.
21. No general guarantee. Save and protect needed data in an authorized copy or approved backup before changing it. Do not deliberately delete unique notes.
22. Revert normally records a new commit reversing an earlier committed change. File restore changes selected working/index content; history rewriting changes references/history and is deferred.
23. Inspect saved file, index and HEAD, verify both diffs and expected status, compare full HEAD ID, verify the external backup's content and its before/after evidence; check other paths and ignore policy.
24. Recovery can change integrated state and earlier evidence can become stale. H09 and other mandatory live gates must be demonstrated; if missing, final practical readiness is pending. Later lab/project/mastery and Module 19 capstone remain required before Stage 1 entry.

**Formative target (lesson-level):** at least 20 of 24 correct, with correct answers to safety-critical questions 7, 12–17, 19–21, 23–24. Review the missed concepts and explain them again using a different simple example. The target is a learning aid, not a new official module/project threshold.

## 12. Mastery verification and transition to the laboratory phase

### 12.1 Teach-back checklist

Without reading the command sequence, explain the three states, draw the comparison arrows and describe the source/destination of each recovery command. Predict the four stages before execution. Explain why an `MM` state differs from the simple staged case, why a backup is necessary and why a scoped restore is not a complete backup or secret-removal strategy. Identify when to stop and ask for authorized help.

### 12.2 Practical mastery and status

| Capability | Required evidence |
|---|---|
| Identify correct repository | Verified root, baseline HEAD, normal branch, expected whole status |
| Interpret state transitions | Accurate predictions and observations for modified, staged, unstaged, restored |
| Preserve saved edit | New external backup, exact verification and proof of unchanged content after unstaging |
| Restore safely | Explicit authorized single-file decision; restored expected baseline; backup retained |
| Verify other state | HEAD unchanged, expected index, both diffs, tracked inventory, ignored dummy and no unexpected changes |
| Repeat health check | Current H01–H12 evidence, including replay, actual execution contracts and documented limitations |
| Explain limits | Mixed-state risk, untracked/unsaved work, revert vs restore, no broad destructive command |

Use PASS for demonstrated knowledge and required actual practical evidence, REMEDIATE for a specific gap requiring safe retest, PENDING when required access/evidence is missing, and STOP for a safety issue that requires resolution. A conceptual pass alone is not a practical pass. If you decline the optional destructive step, preserve the file and mark the required scoped restoration evidence pending rather than treating theory as execution. The project acceptance criteria and module review will determine final module mastery; no new readiness claim is established by completing the document.

### 12.3 Curriculum handoff

This is the final numbered theoretical lesson of Module 18, not the end of the module. The recovery evidence completes the lesson's contribution to H09; repeat the health checks, then demonstrate integrated capability during the guided and independent labs and project, complete practice questions and module mastery review, and submit the handoff packet. The final module readiness decision must be evidence-based and does not authorize skipping Module 19 integrated Stage 0 capstone or other applicable Stage 1 entry criteria.

```text
Lesson 15: preliminary health baseline
          ↓
Lesson 16: scoped recovery and repeat health check
          ↓
Labs and project: integrated and independent evidence
          ↓
Practice questions + module mastery review
          ↓
Module 18 readiness decision
          ↓
Module 19 and applicable Stage 0 completion gates
          ↓
Stage 1 — Linux Fundamentals
          ↓
Later formal Python Programming & DSA discipline
```

### 12.4 Next scheduled file — Laboratory phase

`Labs/README.md`

Begin the next file only when instructed. Preserve the verified baseline, backup and private evidence; do not use the lesson's temporary repositories as a substitute for fresh independent laboratory work.
