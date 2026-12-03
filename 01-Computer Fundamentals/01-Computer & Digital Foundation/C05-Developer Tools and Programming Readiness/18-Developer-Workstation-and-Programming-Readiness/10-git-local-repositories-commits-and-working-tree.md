# Module 18 — Lesson 10: Git, Local Repositories, Commits and Working Tree

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `10-git-local-repositories-commits-and-working-tree.md`

## 1. Lesson orientation, learning objectives and prerequisites

### 1.1 The engineering problem

Suppose you have a Python project that works today. Tomorrow, you change a configuration file and a program, and the result no longer matches your expectation. Which files changed? Which version produced the earlier output? Can you explain precisely what you intended to change, rather than simply saying that the project was working yesterday?

A folder of files alone cannot answer these questions reliably. A disciplined version control workflow gives you identifiable, reviewable checkpoints of selected project content. It also enables you to separate changes you are still investigating from changes you intend to record.

Lessons 01–09 established the editor, workspace, trusted tools, interpreter, virtual environment, dependency management, reproducibility and quality tools. This lesson adds local version control. You will not write an independent Python program, open a GitHub account, upload files, or learn advanced branch management. You will use supplied files and a new, disposable repository.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Explain version control and the distributed repository model.
- Distinguish Git, GitHub, a project directory, a working tree and a local repository.
- Explain the roles of the working tree, index, commit, branch and HEAD.
- Describe the basic content-addressed storage model behind Git snapshots.
- Distinguish untracked, ignored, clean tracked, modified, staged and committed content.
- Identify the intended repository root before performing write operations.
- Initialize a new local repository and configure a synthetic identity only within it.
- Stage named files, inspect the staged diff and record a meaningful local commit.
- Demonstrate how a file can contain both staged and unstaged changes.
- Inspect the history and verify that a commit contains the intended content.
- Explain why a local commit is not an upload, a backup, a package lock or a correctness guarantee.
- Diagnose common Git failures safely using evidence rather than destructive operations.

### 1.3 Prerequisite checkpoint

| Earlier topic | Required understanding | Recall question |
|---|---|---|
| Module 10 — filesystems | Files, directories, paths, metadata | Can a file exist without appearing in a particular application's inventory? |
| Module 11 — terminal, shell and Linux fundamentals | Working directory, command execution, status | Can two terminals have different current directories? |
| Module 14 — security, privacy and reliability | Least privilege, secret handling, backups | Is a second copy on the same disk an independent disaster-recovery backup? |
| Lesson 02 | Project root, workspace and repository distinction | Must the editor root equal the Git root? |
| Lesson 06 | Project-specific virtual environments | Should you commit an entire generated virtual environment? |
| Lessons 07–08 | Dependencies, declarations and locks | Does a source snapshot alone reconstruct all runtime inputs? |
| Lesson 09 | Saving, inspecting and verifying changes | Does a successful program exit prove correct output? |

**Recall answers:** Yes; yes; no; no; no; no; no. Revisit gaps before starting. No formal Python syntax knowledge is needed.

### 1.4 Learning progression and scope

First learn the state model, then inspect worked examples, then initialize one local repository and record two deliberate snapshots. Finish with an independent exercise and a mastery check. Remote repositories and SSH authentication belong to Lesson 11; detailed ignore patterns and secret incidents belong to Lesson 12; documentation belongs to Lesson 13; program output and exit-status verification belong to Lesson 14; safe unstaging and restoration belong to Lesson 16. A brief ignore rule is introduced now as a safety prerequisite. Branches are introduced only as named references. Do not merge, rebase, reset, restore, force-push, publish, delete history or bypass hooks in this lesson.

## 2. Fundamental concepts — version control and local repositories

### 2.1 What version control is

Version control is a method for recording and examining selected revisions of files over time. It helps answer three different questions:

1. **What is the current content?** Look at the file on disk.
2. **What is different?** Compare two relevant versions.
3. **What was deliberately recorded?** Inspect a version-control snapshot and its metadata.

A useful analogy is a notebook with numbered checkpoints. You can continue working after checkpoint 1, prepare selected work for checkpoint 2 and then record it. The analogy has a limit: Git does not automatically record every keystroke, every intermediate save, or every file in the directory. A checkpoint is a selected snapshot, not a recording of everything that happened on the computer.

### 2.2 Git versus other ways to retain files

| Approach | What it preserves | Strength | Limitation |
|---|---|---|---|
| Editor Save | Current file contents | Immediate persistence | May replace previous contents; no guaranteed revision history |
| Manual copy | A separate copy at a particular moment | Simple, can include untracked files | Difficult to compare or organize many revisions |
| Git | Selected tracked snapshots and their relationships | Precise comparisons, commit identifiers and change history | Uncommitted work, secrets, generated data and external inputs need separate care |
| Independent backup | Recoverable copies under a backup policy | Protection against defined loss scenarios | Not necessarily convenient for line-by-line development reviews |

These approaches complement one another. A repository stored only on the same disk as the working files can be lost with that disk. Do not substitute Git for an independently verified backup strategy.

### 2.3 What Git is and why it is distributed

Git is a version control system that supports local history and distributed collaboration. A developer can create commits, inspect historical content and compare versions on a local repository without a network connection. Later, a developer can exchange objects and references with another repository.

```text
Developer A's local repository             Developer B's local repository
  working files + local history              working files + local history
                  \                             /
                   \   optional later exchange /
                    [ another repository ]
```

A typical full clone carries repository history, not only the latest files. Shallow and partial clones are exceptions that you will study later. Distributed does not mean that all repositories always contain identical history or that Git synchronizes automatically. Each repository can hold different references and objects.

### 2.4 Git is not GitHub

| Git | GitHub |
|---|---|
| Version control software | Hosted collaboration service with Git repository hosting |
| Can record history locally | Can receive and host repositories through authorized operations |
| No account is required for this local exercise | Account and appropriate authorization are needed for many hosted operations |
| Local commit creates a local history entry | A remote update is a separate operation |

You can use Git without GitHub, or with another hosting system. Installing an editor's Git integration is not the same as installing Git itself. VS Code can show Git state and issue Git operations, but the repository state is maintained by Git. For the core exercise use the explicit CLI commands, so every requested operation is visible.

### 2.5 Directory, project, workspace and repository

A directory groups filesystem entries. A project is a set of files and resources organized for a purpose. A workspace is the editor's operating context. A repository is Git's versioned data and metadata; a normal local repository is usually associated with a working tree.

```text
private-learning-area/
├── module18-lesson10-practice/       ← editor folder and Git root in this exercise
│   ├── .git/                        ← Git metadata; generated by git init
│   ├── .gitignore                   ← ordinary text file; ignore rules
│   ├── README.md                    ← project documentation
│   ├── hello.py                     ← supplied source file
│   └── local-notes.txt              ← later created; deliberately untracked
└── lesson10-evidence/               ← private evidence outside the repository
```

The diagram is an intended practice layout, not a claim about your workstation and not a modification to the curriculum tree. In real projects an editor can open a subdirectory or multiple repository folders. Git can discover a repository from a child directory, so the shell's current directory and repository root need not be the same. Always confirm the actual root. In this lesson keep all Git commands at the root.

A conventional `.git/` directory contains metadata and objects; other arrangements such as linked worktrees may use a `.git` file instead. Those arrangements are outside this lesson. Do not create, rename, edit or remove `.git` manually. The `.gitignore` file is different: it is human-authored project policy, not the object database.

### 2.6 A repository is not a runtime environment

A Git repository may record `hello.py`, a README and dependency declarations. It does not automatically contain the installed Python interpreter, installed package files, environment variables, OS state, all training data or GPU drivers. A `.venv/` directory is usually generated locally and reconstructed instead of committed. Combine an identified commit with environment declarations, software versions, data references, and observed execution evidence when reproducing an experiment.

## 3. Internal working mechanisms — Git's three-state architecture

### 3.1 Working tree, index and commit

Think of three logical content views. They may agree or differ independently.

```text
               EDITOR
                  |
                  | save
                  v
         +------------------+
         | Working tree     |    editable files on disk
         +------------------+
                  |
                  | git add -- named-file
                  v
         +------------------+
         | Index            |    selected next snapshot
         +------------------+
                  |
                  | git commit -m "message"
                  v
         +------------------+
         | Commit history   |    recorded project snapshots
         +------------------+
                  |
                  +-- current branch points to latest commit on that branch
```

The arrows represent deliberate operations, not automatic synchronization. The index (staging area) represents the proposed full tracked snapshot, not just a list of filenames or a folder of loose changed files. Unchanged tracked entries normally remain in the index. `git add` updates the index using the named file's content at that time. A later edit does not automatically update that index entry.

The normal pathless `git commit -m "message"` records the prepared index and advances the current branch. Other commit modes can select content differently; do not use those modes in this lesson. A commit can also execute configured hooks or signing procedures, so use approved tools and a known environment. If a hook changes files or refuses a commit, inspect the resulting state rather than assuming that the operation behaved as predicted.

### 3.2 The storage model: objects, trees and commits

At a foundational level, Git stores content as objects and connects those objects through references.

| Object or structure | Responsibility |
|---|---|
| Blob object | Stores file content in Git's object representation; it does not itself carry the filename |
| Tree object | Associates names and modes with object IDs; nested trees represent directories |
| Commit object | Refers to a root tree, zero or more parent commits, author and committer information, times and a message |
| Index | Contains path entries, modes, object identifiers and other bookkeeping for the next snapshot |
| Branch reference | Names a point in history, usually the tip of a line of development |
| HEAD | Identifies the checked-out reference in the ordinary branch-attached workflow; it can also identify a commit directly in other workflows |

```text
commit C2 ----------------> parent C1
   |                           |
   v                           v
root tree T2                 root tree T1
   |-- README.md -> blob R2    |-- README.md -> blob R1
   `-- hello.py  -> blob H     `-- hello.py  -> blob H
```

In this conceptual example, the second commit changes only README. Both trees can refer to the same `hello.py` content object. Git's logical model is snapshots, not merely a list of line edits. The physical storage may compress objects and use delta encoding in packfiles. Do not conclude that Git must write a full duplicate of every file at every commit.

Object identifiers are calculated from object data with the repository's configured hash format. A commit ID identifies a particular commit object, not just its message or a particular Python version. Different parents, timestamps, trees or metadata can produce different commit IDs. Traditional repositories commonly use SHA-1; SHA-256 repositories are also supported. Displayed short IDs are abbreviations; do not memorize a fixed length or use the illustrative IDs in this lesson as actual evidence.

A commit ID is useful provenance, but does not authenticate an author on its own, establish that content is safe, guarantee a tested result, or serve as a backup.

### 3.3 Typical repository metadata

```text
.git/
├── HEAD           # current reference information
├── config         # repository-specific configuration
├── objects/       # object database
├── refs/          # references in the usual files-based layout
└── index          # index file, commonly present after staging
```

This is a simplified typical layout, not an exact invariant. Git versions and storage formats can differ; files may not exist yet in a newly initialized empty repository. Packed references and other storage formats may organize metadata differently. Git manages these structures; use Git commands to observe them rather than manipulating them.

The editor and shell interact with files through the operating system. Git is another process launched by the shell or editor. It reads working files, configuration, index information and stored objects; it can write repository state in response to commands. It does not execute `hello.py` to decide whether to track it. A commit can succeed even if that file is syntactically invalid or produces an incorrect result.

### 3.4 Branch and HEAD awareness

A branch is a named reference to a commit. For a normal attached branch, a new commit advances that reference. The first commit has no parent; a typical subsequent commit in this exercise has one parent. Merge commits with multiple parents and advanced branch operations are deferred.

```text
After first commit:      C1 <- main <- HEAD (symbolic reference)
After second commit:    C1 <- C2 <- main <- HEAD (symbolic reference)
```

Arrows in this diagram point from the newer commit to its parent, and from the names to the objects or references they identify. A new repo can have an initial branch name before any commit exists (an unborn branch). Until the first commit, there is no HEAD commit to inspect. Do not interpret that expected condition as repository corruption.

The default initial branch name depends on Git version and configuration. To keep this exercise consistent, use `git init --initial-branch=main` with Git 2.28 or newer. You do not need to rename, switch or create additional branches.

### 3.5 Why both diffs are necessary

```text
   HEAD commit             Index               Working tree
       |                     |                      |
       +----- staged diff ---+                      |
                             +---- unstaged diff --+
```

- `git diff` compares the working tree with the index by default. It generally does not display the contents of ordinary untracked files.
- `git diff --staged` compares the index with HEAD by default. Before the first commit, it shows staged additions relative to an empty baseline. `--cached` is another name for this mode.
- `git status` summarizes states and names; it is not a full content review.

An empty unstaged diff does not prove that nothing has changed since the last commit, because the changes may be staged. An empty staged diff does not prove that the working files match history. Even both empty does not prove that there are no ignored or untracked files. Always combine status, relevant diffs and a direct review of new files.

## 4. Worked examples — tracking, staging and committing

### 4.1 Status vocabulary

| State | Meaning in this ordinary workflow |
|---|---|
| Untracked | A file exists but is not represented in the current index, and is not being suppressed as ignored |
| Ignored | An eligible untracked path matches an ignore rule; normal status generally omits it |
| Tracked and unchanged | The file is represented in the index and the relevant working and recorded content agree |
| Modified, unstaged | Working-tree content differs from its index entry |
| Staged addition | An initially untracked file has been added to the index |
| Staged modification | The index entry differs from the last commit's entry |
| Committed | The content is part of a recorded commit snapshot |

These are relationships, not mutually exclusive permanent labels on a file. A file may have a version in history, another in the index and another in the working tree. A tracked file may remain tracked even if a matching ignore rule is added later. A file staged for the first commit is tracked even before it has a committed version.

### 4.2 Reading `git status --short`

For normal non-conflict paths, the first status column describes index versus HEAD and the second describes working tree versus index. Untracked and ignored paths use special two-character codes. Git emits spaces in blank positions; in the table below `·` is a visible teaching symbol for a space, not actual terminal output.

| Teaching representation | Interpretation |
|---|---|
| `?? README.md` | Untracked file |
| `A· README.md` | New file staged, no further working change |
| `·M README.md` | Tracked file modified only in the working tree |
| `M· README.md` | Tracked modification staged, no further working change |
| `MM README.md` | Staged modification plus a further unstaged modification |
| `AM README.md` | New addition staged and subsequently modified in the working tree |
| `!! .venv/` | Ignored path shown only when ignored paths are requested, such as with `--ignored` |
| No line for a path | No reported change for that path; not proof of absence or a guarantee of completeness under all options |

Other states such as deletion, rename and merge conflicts exist. Do not attempt to resolve them using guesses. This exercise avoids them deliberately.

### 4.3 Example A — first commit

Imagine the following synthetic file contents:

```text
README.md: Purpose: practice
hello.py:  print("Hello, Module 18!")
```

Before staging, both files are untracked. After adding them, both are in the index. After the first successful commit, they are recorded in history and are clean if the working contents still match the index and no other changes remain. The commit message describes the intention; it is not a copy of the content.

| Moment | HEAD README | Index README | Working README | README status |
|---|---|---|---|---|
| New file | No commit | Absent | practice | `??` |
| Added | No commit | practice | practice | `A·` |
| First commit | practice | practice | practice | No line |

The actual exercise also includes `.gitignore` in the first commit. These simplified tables isolate README for clarity.

### 4.4 Example B — staged and unstaged at the same time

Assume the first commit contains `Purpose: practice`. Change the line to `Purpose: experiment` and stage it. Now change the working copy again to `Purpose: review`, without staging that newer edit.

| Moment | HEAD README | Index README | Working README | Status |
|---|---|---|---|---|
| Baseline | practice | practice | practice | No line |
| Edit | practice | practice | experiment | `·M` |
| Stage | practice | experiment | experiment | `M·` |
| Edit again | practice | experiment | review | `MM` |
| Normal commit of reviewed index | experiment | experiment | review | `·M` |

The last operation is intentional here: only the reviewed staged version is committed. In ordinary work, if a newly discovered unstaged edit is part of your intended commit, inspect it and stage it again before committing. If it is outside the intended commit, leave it as an explicit pending change. Never accidentally commit a stale staged version.

In the `MM` state, the expected comparison summaries are:

```diff
# git diff --staged -- README.md (illustrative excerpt)
-Purpose: practice
+Purpose: experiment
```

```diff
# git diff -- README.md (illustrative excerpt)
-Purpose: experiment
+Purpose: review
```

The `-` and `+` symbols mark removed and added lines in the comparison, not instructions to type into the file. Full output includes headers and context. After the commit, the remaining unstaged diff still compares `experiment` with `review`.

### 4.5 Example C — a new note and an edited tracked file

Create `local-notes.txt` containing a synthetic observation. It is not automatically tracked. If README is modified and the new note is untracked, ordinary short status can show:

```text
 M README.md
?? local-notes.txt
```

After `git add -- README.md` (assuming no additional edits), the README change is staged and the note remains untracked. The note must not appear in the next commit unless intentionally included. The normal unstaged diff does not show the note's contents. A full review should inspect the new file directly if it is being considered for tracking.

In this lesson, the note is only a demonstration. The real private evidence belongs outside the repository.

## 5. Safe repository design, identity and security boundaries

### 5.1 Select a safe workspace

Use a new learner-owned folder, `module18-lesson10-practice`, inside the approved private learning area. Use a fresh sibling `module18-lesson10-independent` for independent practice. Do not use an existing assignment, the curriculum source tree, a previous lesson directory, the final lab folder, your home directory or an organization repository.

Before writing any Git metadata, check the actual shell location, review the folder contents (including hidden entries), and run the root check in Section 6. If Git identifies any existing repository, including an enclosing repository, stop and choose a different approved location. A failed root check alone is not permission to initialize: distinguish the expected not-a-repository error from unsafe ownership, permission failures, tool absence or unexpected configuration.

Git-related environment variables such as `GIT_DIR`, `GIT_WORK_TREE` and `GIT_INDEX_FILE` can redirect commands to different storage or working trees. Use an ordinary fresh terminal without unexpected Git overrides. If you know custom Git configuration, environment variables, hooks or templates are present, ask the environment owner to confirm their scope before the exercise. Do not change global settings to make a demonstration work.

### 5.2 Commit only appropriate content

| Usually appropriate for this practice | Excluded from this practice |
|---|---|
| Supplied `hello.py` | Actual customer data or private files |
| Synthetic `README.md` | Real passwords, keys, tokens or environment values |
| Reviewed `.gitignore` | `.venv/`, interpreter caches and generated artifacts |
| Carefully reviewed non-sensitive dependency declarations in later projects | Unredacted logs, screenshots and private evidence |

Create `.gitignore` before adding files. Use these limited rules for this exercise:

```gitignore
.venv/
.venv-rebuild/
__pycache__/
*.pyc
.env
.env.*
!.env.example
```

The first two lines exclude typical named virtual environment directories, the next two exclude common generated Python bytecode, and the remaining rules exclude common environment files while allowing a specifically named example template. This example does not discover every secret file or exclude every possible environment name. No actual `.env` file is needed in this lesson. Detailed pattern behavior and safe secret incident handling are deferred to Lesson 12.

Ignoring applies to eligible untracked files; it is not encryption, access control, retroactive untracking or history erasure. Never stage real secrets, even temporarily. Staging may write content objects to local storage before any commit. If you discover sensitive content in an actual repository, stop sharing, notify the authorized owner, promptly revoke or rotate exposed credentials as appropriate, and follow the approved incident procedure. Do not attempt to erase history on your own.

### 5.3 Author identity versus authentication

A commit contains author and committer information, commonly derived from Git configuration, together with timestamps and a message. This information is part of the record and is not proof that a particular human authored the content. Cryptographic signing is a separate capability. A Git `user.email` value is not a login, a password or a permission to access a server.

Git supports system, global and repository-local configuration (as well as other scopes and overrides). A repository-local setting applies to the relevant repository. Here use explicit `--local` writes with a synthetic name and reserved example email:

```bash
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
```

These commands update the local repository configuration, usually `.git/config`, after the root is confirmed. They do not change your GitHub account or authenticate you. Do not set this fictional identity globally or use it for real work, shared attribution, or publishing. Higher-priority environment or command-level settings may override the selected identity, so inspect the recorded commit metadata too.

### 5.4 Hooks and configuration trust

Git can run configured hooks as part of some operations, and configuration can select external tools, filters and signing mechanisms. A new repo created from an approved standard template is the intended environment. A repository-local operation does not automatically mean no external executable can run. Keep the workspace trusted, inspect unexpected warnings, and do not invoke commands on an unfamiliar repository. If an organization requires signing or a commit hook rejects an operation, follow its approved process rather than disabling the control.

Do not use bulk staging (`git add .`, `git add -A`), automatic all-tracked-file commits, force-add, history rewriting, or repository-wide cleanup in this beginner exercise. These operations can have valid uses in later contexts, but are unnecessary here and obscure the state transitions you need to learn.

## 6. Tools, commands and platform-specific procedures

### 6.1 Tool and compatibility checklist

| Requirement | Safe approach |
|---|---|
| Operating system | Authorized Windows, Linux or macOS device |
| Shell | PowerShell on Windows, Bash/zsh on Unix-like systems; Command Prompt differences are noted below |
| Editor | Existing approved VS Code or plain-text editor |
| Git | Existing approved Git; Git 2.28+ for explicit initial branch option used in this lesson |
| Python | Not required to record supplied source; use an already verified interpreter only if choosing to run the supplied fixture |
| Filesystem | New empty writable private practice folder; check available disk space |
| Network/account | Not needed for this local exercise |
| Administrator or paid services | Not required when the tools are already approved and available |

If Git is unavailable, use the official Git download entry point, `https://git-scm.com/downloads`, or an approved OS/enterprise package channel if and only if installation is authorized. Select the correct OS and architecture. Do not install arbitrary binaries or change the system PATH blindly. You may complete the state tables on paper, but actual initialization, staging and commit evidence remains pending until you can use Git safely.

### 6.2 Inspect location and Git availability

Run only the block for your actual shell. Open a fresh terminal in the new empty practice folder. Do not paste prompts or output examples as commands.

**Windows PowerShell:**

```powershell
Get-Location
Get-ChildItem -Force
Get-Command git -All
git --version
```

**Linux/macOS Bash or zsh:**

```bash
pwd
ls -a
command -v git
git --version
```

**Windows Command Prompt (alternative):**

```bat
cd
dir /a
where git
git --version
```

| Command | Purpose and interpretation |
|---|---|
| `Get-Location`, `pwd`, bare `cd` in Command Prompt | Display current location; bare `cd` behaves differently in Bash, where it normally navigates home |
| `Get-ChildItem -Force`, `ls -a`, `dir /a` | Include hidden entries when examining directory contents; results and representation vary by shell and OS |
| `Get-Command git -All` | List matching commands in PowerShell; inspect command type and origin rather than assuming the first result is an approved executable |
| `command -v git` | Report how the shell resolves the command name, which may be an alias/function or executable |
| `where git` | Command Prompt executable-file search; in PowerShell use `Get-Command` instead of the ambiguous `where` alias |
| `git --version` | Ask the invoked Git program for its version; does not prove the installation's provenance |

All these commands are intended as inspection, not installation. If the selected Git is unexpected, stop. If there are existing files or unknown hidden entries, do not proceed. When moving between terminals, confirm the actual directory again.

### 6.3 Verify the repository boundary before initialization

```bash
git rev-parse --show-toplevel
```

This command asks Git for the top-level directory of the working tree it identifies from the current context. Before initialization, on a new folder outside any repo, the expected result is a not-a-Git-repository error and nonzero status. Exact wording varies. If it prints a path, stop and compare that path with the intended scope. If it fails for another reason, investigate first. After initialization, it should identify the new practice folder.

To inspect a native process's exit status immediately after the root check, use only the command for your shell:

| Shell | Status display command |
|---|---|
| PowerShell | `$LASTEXITCODE` |
| Bash/zsh | `echo $?` |
| Command Prompt | `echo %ERRORLEVEL%` on the next separate command line |

A nonzero result alone cannot distinguish the expected absence of a repository from an unrelated failure. Read the error and verify the folder before proceeding. Do not redirect or discard error messages.

### 6.4 Core Git command reference

The following Git CLI arguments work in the listed shells with a compatible Git installation. Code blocks labeled `bash` that contain only these Git commands are also suitable for PowerShell or Command Prompt; shell-specific syntax is labeled separately. Use them one operation at a time in the new repository. Double quotes delimit multiword identity values and commit messages; the shell removes those delimiters before passing arguments to Git.

| Command | Meaning, effect and verification |
|---|---|
| `git init --initial-branch=main` | Creates Git metadata for a normal local repository; sets the initial branch name. Requires Git 2.28+. Verify root and status afterward. Do not reinitialize an existing repo for this exercise. |
| `git rev-parse --show-toplevel` | Reports actual working-tree root; inspect before writes. Does not initialize a repo. |
| `git config --local user.name "Module18 Learner"` | Writes the lab identity name in the local configuration; verify by reading the key. |
| `git config --local user.email "learner@example.invalid"` | Writes the lab email in the local configuration; verify locally and in committed metadata. |
| `git config --local --get user.name` | Reads the specified local config value; a missing key can return nonzero. |
| `git config --local --get user.email` | Reads the specified local config value. Avoid dumping unrelated configuration. |
| `git status --short` | Summarizes index, working tree and untracked states in compact form. Read both columns. |
| `git status` | Human-readable state, including branch and suggestions; do not blindly execute suggested corrective commands. |
| `git branch --show-current` | Prints current branch name in the ordinary attached-branch case; no branch is created. |
| `git add -- hello.py README.md .gitignore` | Updates the index for exactly these named paths in the known root; inspect contents before and diff afterward. |
| `git diff --staged` | Shows changes from HEAD to index (or staged additions before the first commit). Does not stage or commit. |
| `git diff -- README.md` | Shows unstaged changes to this tracked path by comparing working copy with index. |
| `git diff --staged -- README.md` | Limits staged comparison to README; use full staged diff before every commit to catch other staged paths. |
| `git ls-files` | Lists tracked index paths in this ordinary repo; not a complete filesystem inventory or historical secret scan. |
| `git commit -m "Add starter workspace"` | Creates a commit of prepared index content and updates the attached branch; can invoke configured hooks/signing. Verify history and status afterward. |
| `git log -1 --oneline` | Displays the latest reachable commit on HEAD with an abbreviated ID and subject; fails before first commit. |
| `git log -2 --oneline` | Displays up to two latest reachable commits from HEAD. `-2` limits count, not a commit ID. |
| `git log -1 --format=fuller` | Shows latest commit metadata with author/committer information. Keep private details out of shared evidence. |
| `git show HEAD:README.md` | Displays README content from the latest checked-out commit, not the working copy; requires that path in the commit. |
| `git check-ignore -v -- .venv/` | Reports matching rule for an eligible hypothetical or existing path; verbose mode identifies source and rule. It is not a guarantee that every sensitive file is excluded. |
| `git status --ignored --short` | Includes reported ignored paths alongside other changes; may reveal private names, so inspect only this synthetic workspace. |

`--` separates options from path arguments for commands that accept this convention. At the root, `README.md` names that file, not every file in the directory. Do not copy literal angle-bracket placeholders from documentation. None are necessary in the core commands.

Inspection commands such as status and diff do not intentionally alter working content or create commits. Git may refresh index/stat bookkeeping, invoke configured tooling or use a pager depending on the environment. They are not a promise of absolutely zero filesystem side effects. Use only a known repository and tool configuration.

If a long output opens a pager, `q` commonly exits Git's usual terminal pager. If necessary and permitted, use `git --no-pager diff --staged` or `git --no-pager log -1 --oneline` to display directly. `--no-pager` is a Git-level option, placed before the subcommand; it does not bypass commit validation. Do not change global pager configuration.

### 6.5 Predict the affected state

| Operation | Working files | Index | Commit history / references |
|---|---|---|---|
| Save a synthetic text file in editor | Changed | Normally unchanged | Unchanged |
| Initialize an empty repository | Existing content retained in this intended setup | Pre-first-commit state | Creates metadata and initial branch selection; no commit yet |
| Write `git config --local` identity | Project content unchanged | Unchanged | Existing commits unchanged; local config updated |
| Stage named file | Normally retained | Updated for selected content | No new commit or branch advance; content objects may already be written |
| Inspect status/diff/log | No intended content change | No intended staged-content change | No new commit |
| Normal successful commit | Normally retains working edits | Prepared snapshot recorded | Creates commit and advances branch |

This table assumes the standard configuration and workflow used here. Hooks, filters, custom tools, failures and concurrent changes can complicate behavior. Verify rather than relying on the table alone.

## 7. Guided practical activity — create and verify a local repository

### 7.1 Objective and safety contract

Create a new ordinary repository, record the supplied source and README, then demonstrate a second reviewed commit while preserving a later unstaged edit. You will learn the state transitions by predicting them before each operation. Use a private, authorized device, an approved editor and Git. Allow approximately 60–90 minutes, adjusting to your own pace. No remote service, account, credential, package installation, administrator privilege or paid tool is required.

**Evidence vocabulary:** EXPECTED describes the result predicted from the workflow. OBSERVED describes what you personally saw, with relevant version and context. ILLUSTRATIVE is an explanatory invented example. SUPPLIED is provided exercise material. PENDING means a live check could not be performed. All terminal examples below are expected or illustrative, not a record of your own execution. Do not convert expected outputs into observed results.

Stop if the working directory is wrong, an unexpected file appears, Git selects a different repository, a security or signing prompt appears, or the requested operation would exceed authorization. Never stage credentials. Preserve unique work; do not use destructive operations to achieve a clean status.

### 7.2 Step 1 — establish the practice boundary

Create the new empty `module18-lesson10-practice` folder through the file manager in your authorized learning area. Create the separate private evidence folder beside it, not inside the repository. Open only the practice folder in your editor. Perform the platform-specific inventory in §6.2 and verify that Git is available and approved. Check that the folder is empty, not a link or unexpected mounted location, and writable within your authorization.

Run the root check:

```bash
git rev-parse --show-toplevel
```

**EXPECTED:** Git cannot find a repository, with a not-a-repository error and nonzero status. If a parent repo is found, stop. Do not create a nested repository for this lesson. If Git is not found, do not interpret the shell's failure as confirmation of the absence of a repository.

Record your shell, Git version, approved directory (redacted), and the root-check result. Recheck the current working directory before proceeding.

### 7.3 Step 2 — initialize and confirm the repository

```bash
git init --initial-branch=main
```

**EXPECTED:** a new local repository is initialized; a `.git` metadata directory typically appears. Initialization does not create the first commit. If Git does not recognize the option, stop and arrange an approved compatible installation or use a paper track; do not modify machine-level settings. If Git reports that it reinitialized an existing repository, stop and investigate the scope.

Run:

```bash
git rev-parse --show-toplevel
git branch --show-current
git status
```

**EXPECTED:** root equals the new folder; branch name `main`; status indicates no commits yet. Exact messages may vary. Git's root path may use slash or case conventions different from the file manager; compare actual locations, not merely spelling. If they do not refer to the same directory, do not perform writes.

Inspect `.git` in the file manager using hidden-file visibility if allowed. Observe that its contents are generated metadata; do not edit it. You may return to ordinary hidden-file display after inspection.

### 7.4 Step 3 — configure the repository-local lab identity

With the root verified, execute:

```bash
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git config --local --get user.name
git config --local --get user.email
```

**EXPECTED:** the two read commands report `Module18 Learner` and `learner@example.invalid`. A successful write commonly produces no text. This is synthetic metadata for local use; it must not replace your actual work identity. Do not use `--global` or `--system`.

If policy prohibits this identity or requires signing, record the blocker and seek authorized assistance. Do not turn off policy settings. Reading the local key verifies the local setting, not necessarily the identity finally selected at commit time; inspect the commit later.

### 7.5 Step 4 — create and inspect supplied files

Using the editor, create exactly these three new files in the verified root. Save each before inspecting status. Check the extension and avoid creating `hello.py.txt` or `.gitignore.txt`.

**`hello.py` — SUPPLIED:**

```python
print("Hello, Module 18!")
```

This single line requests a text output when Python executes it. Git does not execute it. You may recognize it from earlier lessons; do not need to write or modify Python code to complete this exercise.

**`README.md` — SUPPLIED:**

```markdown
# Module 18 local Git practice

Purpose: practice

This repository contains a supplied, dependency-free Python example.
```

**`.gitignore` — SUPPLIED:**

```gitignore
.venv/
.venv-rebuild/
__pycache__/
*.pyc
.env
.env.*
!.env.example
```

The practice repository should now contain these three authored files plus the Git metadata. You do not need to create a virtual environment, install packages, create real credentials, or generate any data. If an editor creates extra workspace files, identify them and leave them outside the intended staging set. Prefer an approved plain-text editor if unwanted automation makes the environment unpredictable.

Inspect all three files in the editor. Check for unintended contents, actual paths and saved state.

```bash
git status --short
git diff
git diff --staged
git check-ignore -v -- .venv/
```

**EXPECTED:** ordinary short status includes the three untracked names. For example:

```text
?? .gitignore
?? README.md
?? hello.py
```

Both diffs are empty in the intended new repo because nothing has been staged and the new files are not tracked. The ignore check should identify the `.venv/` rule, even though a directory need not have been created. The exact presentation may vary. The ignore rule check verifies pattern matching for that path, not the safety of arbitrary future content.

**Think before acting:** Why do two empty diffs not mean there is no work to record? Because new files are visible to status without yet being included in the index or its usual diffs.

### 7.6 Step 5 — prepare and review the first snapshot

Verify the repository root again and review all three files for safe synthetic content. Then stage only the approved paths:

```bash
git add -- hello.py README.md .gitignore
```

This changes the index. It does not yet create a commit or upload files. It can write local content objects, so inspect before staging as well as afterward. If any error or unexpected output appears, stop and inspect the state; do not assume the staging operation was all-or-nothing.

```bash
git status --short
git ls-files
git diff --staged
git diff
```

**EXPECTED short status:**

```text
A  .gitignore
A  README.md
A  hello.py
```

Read the first status column as the staged addition. The blank second column means no further working modification is reported for each path. `git ls-files` should list exactly the three intended paths. The staged diff should show the new file contents. The unstaged diff should be empty if you have not changed a file since staging. Review the entire staged diff, not only its summary or a single path.

**Commit readiness checkpoint:**

- Correct root and branch.
- Exactly the intended paths in the index.
- Staged contents reviewed and no secrets or unrelated material.
- No unexplained changes or security warnings.
- Correct synthetic identity configuration in this disposable repository.

If a gate fails, stop. Do not proceed by forcing the commit or blindly clearing the index. Preserve the evidence; targeted correction belongs to Lesson 16.

### 7.7 Step 6 — create and verify the first commit

Only after the previous review, execute:

```bash
git commit -m "Add starter workspace"
```

The `-m` option supplies a message. There is no path argument, so the ordinary commit mode records the prepared index. With a standard configuration and successful hooks, the branch advances to the first commit. If commit fails, read the error and recheck status; do not bypass signing or hook checks.

```bash
git log -1 --oneline
git log -1 --format=fuller
git show HEAD:README.md
git status --short
```

**EXPECTED:** one history entry with subject `Add starter workspace`, the recorded synthetic author/committer metadata in this intended environment, README containing `Purpose: practice`, and no short-status lines if there are no extra files or changes. Git generates the actual commit ID, timestamps and metadata. Do not reuse an example ID. Record a sanitized abbreviated or full commit ID from your own result, the reviewed path set, and the observed status. If identity differs unexpectedly, do not rewrite the commit; stop and report the discrepancy.

A clean status means no reported changes under the applicable options; it does not mean that all files are tracked, all dependencies are locked, the project is correct, or that a backup exists. The repository now has local history. You have not connected to a remote service.

### 7.8 Step 7 — observe an unstaged change

In the existing synthetic README, modify only this line:

```text
Purpose: practice
```

Change it to:

```text
Purpose: experiment
```

Save in the editor. Do not change any other file. Before running commands, predict what HEAD, index and working tree each contain.

```bash
git status --short
git diff -- README.md
git diff --staged -- README.md
git show HEAD:README.md
```

**EXPECTED:** short status contains ` M README.md` (a leading space followed by `M`). The unstaged diff shows practice → experiment. The staged diff for README is empty. HEAD still contains `Purpose: practice`. The editor save did not record a new Git commit.

### 7.9 Step 8 — stage the first change, then make a different unstaged change

Inspect the current working README and stage it explicitly:

```bash
git add -- README.md
git status --short
git diff --staged -- README.md
git diff -- README.md
```

**EXPECTED:** `M  README.md`, staged practice → experiment, empty unstaged diff.

Now edit the same line in the working file to `Purpose: review` and save. Do not stage the new change. Also create one new harmless note, `local-notes.txt`, containing exactly:

```text
This is a synthetic untracked note.
```

Do not place real evidence or secrets in this file. It is a deliberate untracked example.

```bash
git status --short
git diff -- README.md
git diff --staged
git ls-files
```

**EXPECTED short status:**

```text
MM README.md
?? local-notes.txt
```

The unstaged diff shows experiment → review, and the full staged diff shows practice → experiment. The note is not listed in `git ls-files`. Read the note directly to understand its contents; it is not included in the ordinary unstaged diff. Confirm that no other changes are staged.

| State | HEAD | Index | Working file |
|---|---|---|---|
| README | practice | experiment | review |
| Note | absent | absent | present |

This table is an expected model. Fill a separate evidence record with your actual observations before committing. The point is to deliberately record the reviewed experiment version while retaining the review version for future work. Do not stage again in this step; doing so would change the intended snapshot.

### 7.10 Step 9 — record the reviewed staged version only

Confirm you explicitly intend to record `Purpose: experiment`, not `Purpose: review`, and that the note remains outside the index. Review the full staged diff immediately before committing. If unexpected content appears, stop rather than commit. Execute:

```bash
git diff --staged
git commit -m "Document experiment purpose"
```

Then inspect:

```bash
git log -2 --oneline
git show HEAD:README.md
git status --short
git diff -- README.md
git diff --staged
git ls-files
```

**EXPECTED:** two commits, newest subject `Document experiment purpose`, then `Add starter workspace`. The latest recorded README contains `Purpose: experiment`. The working README still contains `Purpose: review`. Short status shows:

```text
 M README.md
?? local-notes.txt
```

The full staged diff is empty. The unstaged diff shows experiment → review. `git ls-files` lists only the three originally approved paths. The note remains outside the recorded snapshot.

You have demonstrated that a normal commit need not include every working change. This is an intentionally incomplete working tree, not a failed exercise. Do not discard the review edit or remove the note to make it clean. Preserve the directory as a demonstration, or arrange authorized cleanup later after preserving any needed evidence. Lesson 16 will explain safe selective recovery.

### 7.11 Optional — connect history to program execution

If a verified interpreter and authorized environment are available from Lessons 04–06, you may run the supplied `hello.py` with that interpreter using the previously established direct invocation method. No new interpreter or package is required. The expected output is `Hello, Module 18!`. Record execution as a separate check; the commit alone is not execution evidence. Formal stdout, stderr and exit-status interpretation belongs to Lesson 14. If Python is unavailable, this does not prevent the local Git activity.

### 7.12 Evidence record and alternative tracks

Use the following template in the private evidence folder outside the repo. Record actual dates and tool versions. Do not write real credentials, unnecessary personal paths or private configuration to shared records.

| Gate | Expected evidence | Your observed evidence / status |
|---|---|---|
| Authorized workspace | New approved folder outside other repositories | |
| Tool provenance and version | Approved Git, version compatible with command options | |
| Root precheck | Not a repository before initialization | |
| Root postcheck | Correct new root, `main` selected | |
| Local identity | Synthetic values; recorded identity matches | |
| Initial files | Three explicitly reviewed paths | |
| Initial staging | Three additions, staged diff reviewed | |
| First commit | Actual ID, intended subject and baseline README | |
| First modification | ` M` state and correct unstaged diff | |
| Staged modification | `M ` state and correct staged diff | |
| Mixed modification | `MM`, two different diffs and untracked note | |
| Second commit | New actual ID, experiment recorded, review retained | |
| Final state | Unstaged edit and untracked note intentionally retained | |
| Safety | No remote, credential exposure, global config change or destructive recovery | |

For each gate record OBSERVED, EXPECTED, SUPPLIED, ILLUSTRATIVE or PENDING as appropriate, followed by pass/fail/pending and the next safe step. A screenshot is optional, not mandatory; a short redacted transcript usually suffices. Do not upload the repository or copy the `.git` database merely to provide evidence.

**Track A:** existing approved Git; complete the full practical workflow in a fresh folder. **Track B:** no VS Code but approved Git and plain editor; use those instead, with the same Git objectives. **Track C:** Git absent, device read-only or permission denied; complete state tables, predict status and explain commands on paper. Mark live Git capabilities PENDING, not passed. When authorized access becomes available, perform the actual workflow. No paper alternative can certify successful commits that did not occur.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Where version control fits in real engineering

| Domain | Concrete application | Additional evidence needed |
|---|---|---|
| Software engineering | Record a small bug fix and the reviewed changed files | Behavior and regression-test results |
| Data engineering | Identify the code revision that transforms a synthetic dataset | Input dataset version, schema, parameters and pipeline logs |
| DevOps and platform engineering | Identify a reviewed service configuration change | Environment-specific deployment evidence and approvals |
| Backend engineering | Trace a change in a request handler or service configuration | Runtime logs, test results and dependency versions |
| Machine learning | Associate training code and non-sensitive configuration with an experiment | Dataset version, hyperparameters, seeds and compute/runtime information |
| MLOps | Identify code and configuration used for a model build | Model artifact identity, evaluation, environment and release evidence |
| AI engineering | Track revisions of a retrieval configuration or application prompt template | Model/provider version, evaluation data, costs and measured outcomes |

These examples motivate the lesson; they do not require implementing CI, deployments, model training, data platforms or production AI systems here. A Git commit is one provenance input, not a complete lineage record.

### 8.2 Design a meaningful commit

A useful commit groups changes that support a single understandable purpose. For example, `Document experiment purpose` is more informative than `updates`, because a reviewer can infer the intent and compare it against the diff. A misleading message can be worse than a vague one: a message that claims to fix a defect is not proof that it does so.

| Practice | Why it helps | Trade-off or limitation |
|---|---|---|
| Small coherent commits | Easier to review, compare and investigate | Too many arbitrary fragments can obscure one logical change |
| Stage named paths | Limits accidental inclusion and clarifies intent | Requires attention to every intended file and dependency between changes |
| Review both diffs | Detects stale staged versions and unrecorded edits | Takes time; still requires semantic reasoning and separate tests |
| Keep generated environments out of history | Reduces repository growth and machine-specific clutter | Requires environment reconstruction documentation |
| Store appropriate declarations and locks | Supports reproducibility with the source revision | Lock maintenance and platform constraints remain |
| Local repository-specific identity | Avoids altering unrelated repository attribution | Effective identity can still be overridden; verify recorded metadata |
| Keep private evidence separate | Reduces accidental disclosure | Requires an authorized storage and retention arrangement |
| Independent backups | Protects against defined loss scenarios beyond Git | Requires storage, access controls and restore verification |

### 8.3 A review checklist for an engineer

Before a commit, ask: What problem is being addressed? Which files are in scope? What did I actually stage? Is any staged content sensitive or generated? Are there unstaged changes that should or should not be included? Did I verify relevant behavior? After the commit, inspect the actual revision and remaining status. For this lesson, no automated tooling is necessary to answer these questions.

Avoid committing every intermediate edit without understanding it. Also avoid leaving all meaningful work unrecorded indefinitely. Save, review, stage, review again, commit, and verify. This deliberate workflow creates a habit you can later apply to more complex engineering environments.

## 9. Evidence-based troubleshooting

### 9.1 Diagnose before changing anything

Use the sequence: identify the intended tool and root → observe actual command/error/state → propose the smallest plausible explanation → choose a safe action → verify the result → record any remaining uncertainty. Do not use a destructive Git command as a generic solution. The same symptom can have different causes.

| Symptom | First evidence to collect | Plausible cause | Safe action and verification |
|---|---|---|---|
| `git` not recognized | Command lookup and approved installation inventory | Git absent or not discoverable | Use an approved tool/install route; recheck version and resolution; no blind PATH change |
| Not-a-repository error after intended init | Current location, root-check error, actual init result | Wrong directory or initialization failed | Return to intended authorized folder only after verifying it; inspect metadata without editing it |
| Unexpected repository root | Root path and current location | Opened parent repo, wrong terminal or overrides | Stop writes; move to a new verified folder or request owner assistance |
| Ownership/safety error | Exact redacted diagnostic and folder owner context | Git safety check or incorrect ownership | Consult owner/admin; do not set broad safe-directory exceptions |
| `git init` option rejected | `git --version` and command spelling | Older Git or invalid option | Use approved compatible Git or mark practical pending |
| File missing in short status | Saved filename, actual path, `git ls-files`, intended ignore rule | Unsaved file, different root, ignored path or unchanged tracked file | Inspect and explain; do not force-add unknown content |
| File absent from ordinary diff | Short status and staged diff | Untracked or already staged | Open untracked file directly; review both diffs |
| Status shows `MM` | Both full and path-scoped diffs | File edited after staging | Decide intended content; review and stage again only if intended, or preserve pending edit |
| Commit says there is nothing to commit | Status and staged diff | No staged changes; possibly only untracked/unstaged files | Stage explicit reviewed paths only if appropriate; do not force an empty commit |
| Commit reports unknown identity | Local key reads and error | Missing or overridden author/committer settings | Configure only approved local lab identity, then verify effective recorded metadata |
| Commit hook or signing fails | Exact diagnostic and owner-approved workflow | Policy, missing signer or validation failure | Stop and seek authorized resolution; no bypass |
| Unexpected staged file | Full staged diff, root and tracked paths | Earlier staging or unintended tool action | Do not commit; preserve work and seek scoped assistance; Lesson 16 teaches unstaging |
| Clean status despite local files | Actual file inventory and ignore status | Ignored files or no relevant tracked changes | Verify intended tracked paths and separate backups; don't infer all files are protected |
| Line-ending warning or unexpected diff | File contents, editor line-ending display, actual diff | Windows/Unix line-ending conversion or repository attributes/config | Inspect and record the difference; ask owner before changing global conversion rules |
| Commit ID differs from a tutorial | Actual history, metadata and staged tree | Different timestamps, content, parents or metadata | Verify your own recorded snapshot; IDs need not match an illustrative example |
| Suspected sensitive file staged | Local scope and safe metadata review; never display its contents in shared output | Incorrect file selection or policy failure | Stop commits/sharing; report to owner, rotate/revoke exposed credentials as appropriate, follow incident procedure |

If a Git command reports a failure, do not assume nothing happened. Inspect status and relevant state again. For example, a commit that is aborted by a hook may still leave staged work. A successful command exit similarly does not establish that the intended engineering objective was met. Verify snapshot content and history separately.

### 9.2 Worked troubleshooting case — empty diff but a visible change

**SUPPLIED scenario:** an engineer creates `notes.txt` and sees an empty `git diff`. They assume Git lost the file. `git status --short` reports `?? notes.txt`. The reasonable explanation is that the file is untracked, so the ordinary working-tree/index comparison does not include it. The safest investigation is to confirm the root, inspect the file directly and decide whether it belongs in the project. Stage it only after that review. No restore, deletion or reinitialization is necessary.

### 9.3 Worked troubleshooting case — wrong version committed

**SUPPLIED scenario:** a tracked README was changed to B, staged, then changed to C before commit. The recorded version is B, and short status still shows an unstaged modification. That is consistent with the ordinary index-based commit model. Inspect HEAD, staged diff and unstaged diff, and preserve C. Do not rewrite history or discard the file to make the state look clean. If C was the intended next change, review it as a new scoped change; a subsequent ordinary commit may be appropriate. Complex history correction is outside this lesson.

## 10. Independent practice and evidence collection

### 10.1 Reconstruct the workflow independently

Use a new empty `module18-lesson10-independent` directory, outside the guided repository and any other repo. Do not copy `.git` or the prior evidence report. Reuse the approved Git installation, synthetic local identity and ignore rules. Use this supplied variant of README:

```markdown
# Independent local Git practice

Purpose: baseline

This is a synthetic version-control exercise.
```

Reuse the supplied `hello.py` from §7.5. Complete the following tasks without copying the guided sequence verbatim. Use the command reference to recall options, then predict the relevant state before every command.

1. Inspect Git and verify that the intended location is not within any repository. Initialize the new local repo with the explicit initial branch, verify its root, and record local identity.
2. Save and inspect the three approved files, then stage only them. Before recording the first snapshot, demonstrate why the staged diff and normal diff differ.
3. Commit the baseline using an appropriate message and inspect history and the committed README.
4. Modify the README purpose to `measurement`, stage the intended change, then edit the working file to `validation` without staging it. Create an untracked `observation.txt` with synthetic text only.
5. Predict the mixed status and both diffs. Decide whether to commit the staged `measurement` version or include `validation` instead. For this exercise, record `measurement` while preserving `validation` and the new note.
6. Inspect the latest commit and final status; explain why the recorded snapshot, working tree and untracked note differ. No remote operation or recovery command is needed.
7. Write a short handoff note outside the repo describing scope, Git version, commits, outstanding edits, limitations and any pending verification.

### 10.2 Independent prediction worksheet

Complete this table from your own reasoning before comparing to §10.3. Use `·` to mark a blank status column only in your notes.

| State | Predicted HEAD purpose | Predicted index purpose | Predicted working purpose | Predicted README short status |
|---|---|---|---|---|
| First commit | | | | |
| Edit to measurement | | | | |
| Stage measurement | | | | |
| Edit to validation | | | | |
| Commit measurement | | | | |

### 10.3 Verification key (after attempting)

| State | HEAD | Index | Working | README status |
|---|---|---|---|---|
| First commit | baseline | baseline | baseline | No line |
| Edit to measurement | baseline | baseline | measurement | `·M` |
| Stage measurement | baseline | measurement | measurement | `M·` |
| Edit to validation | baseline | measurement | validation | `MM` |
| Commit measurement | measurement | measurement | validation | `·M` |

The additional note should be `??` after creation and remain untracked at the end. Any extra files, hook-induced modifications or differing state must be investigated and documented rather than forced to match the answer key. This table is expected, not observed evidence.

### 10.4 Independent troubleshooting and evidence task

For each of these supplied scenarios, identify the affected state, propose a safe first inspection and explain which action you would avoid:

- The terminal is inside a parent repository instead of your new directory.
- Your newly saved file is untracked but does not appear in `git diff`.
- A staged file changes again just before the commit.
- A hook rejects a commit because a policy check failed.
- A clean status appears although an ignored generated environment exists.

Do not manufacture these failure conditions on a real workstation. Analyze the supplied scenarios. Record task, prediction, actual observation (or supplied scenario), interpretation, safety check, status and next action. If the live workflow is unavailable, the conceptual tasks still build reasoning but do not count as live Git execution.

## 11. Knowledge assessment — 24 questions and answers

Attempt all questions without consulting the answer key. Explain the reason for each answer in your own words. For practical questions, distinguish expected behavior from your actual evidence.

### 11.1 Questions

| # | Question |
|---:|---|
| 1 | What problem does version control solve that a simple editor save does not? |
| 2 | Why is Git called distributed, and does it require GitHub to create a commit? |
| 3 | Distinguish directory, editor workspace, working tree and Git repository. |
| 4 | What must you verify before initializing a new local repository? |
| 5 | What is the role of `.git`, and should it be edited manually? |
| 6 | What is the index? Is it only a list of files changed since the last commit? |
| 7 | How do blob, tree and commit objects relate to a project snapshot? |
| 8 | What does a branch reference identify, and what happens to it during an ordinary attached-branch commit? |
| 9 | Can a new repository have a branch name without any commits? |
| 10 | Is a commit ID a guarantee of program correctness or author authenticity? |
| 11 | Why use a repository-local synthetic identity for this exercise rather than a global identity? |
| 12 | Does configuring `user.email` authenticate you to GitHub? |
| 13 | What do `??`, `A·`, `·M`, `M·` and `MM` represent? |
| 14 | Why can `git diff` be empty while there are untracked files? |
| 15 | What does `git diff --staged` compare before and after the first commit? |
| 16 | A tracked file is staged as B, then saved as C. What will an ordinary reviewed pathless commit record, assuming no hook changes it? |
| 17 | What happens to the working copy C after that commit in the intended workflow? |
| 18 | Why should you review the full staged diff before recording a commit? |
| 19 | Why should `.venv/` and actual secrets not be staged? Does `.gitignore` remove existing tracked secrets? |
| 20 | If a commit hook rejects an operation, should you bypass it to complete the lab? |
| 21 | What do `git status`, `git ls-files` and `git log -1 --oneline` each help establish? |
| 22 | Does a clean status prove every file is in history and backed up? |
| 23 | A local commit succeeds. What additional evidence is required to conclude that the supplied Python program behaves correctly? |
| 24 | What should you do if the repository root is wrong or a real credential may have been staged? |

### 11.2 Answer key

1. It preserves deliberately recorded content revisions and their relationships, making historical comparisons and provenance possible. Saving ordinarily updates the current file, not Git history.
2. Local repositories can maintain history and exchange repository data with others. Git can record a local commit offline without GitHub.
3. A directory is a filesystem container; a workspace is editor context; a working tree is the files being worked on in a Git context; a repository stores versioned objects, references and metadata. Their boundaries need not coincide.
4. Confirm authorization, an approved executable, a new empty directory, actual current location and the absence of an enclosing repository or unsafe override. Inspect the root-check error before init.
5. It is the typical metadata and object storage location in an ordinary repository. Git manages it; do not modify it manually.
6. The index represents the prepared tracked snapshot, including unchanged entries. It is not merely a list of filenames or changed lines.
7. Blobs hold content, trees relate names/modes to objects, and commits identify the root tree plus history relationships and metadata.
8. A branch is a named reference, typically to a commit at the tip of a development line. The ordinary new commit advances the current attached branch.
9. Yes. The initial branch may be selected but unborn until the first commit.
10. No. It identifies commit object data. Correct behavior and trusted attribution require separate evidence.
11. Local configuration limits the lab-specific identity to its intended repository rather than changing other projects. Inspect recorded metadata for overrides.
12. No. Commit identity metadata and remote authentication are different concerns.
13. Untracked; staged addition; unstaged tracked modification; staged tracked modification; staged and unstaged tracked modifications. The dot is a teaching representation of a blank.
14. The default diff compares tracked working content with the index; ordinary untracked files are not included in that comparison. Status or direct inspection is needed.
15. With no HEAD commit, it shows staged additions against an empty baseline; afterward it normally compares the index with HEAD.
16. B, the prepared index version, assuming the specified standard commit mode and no intervening changes to the index.
17. C remains on disk and appears as a remaining unstaged change. The commit does not ordinarily overwrite the working file.
18. To verify the complete selected content and paths, detect unintended changes, and ensure no sensitive or generated content enters history. A status summary alone does not reveal full content.
19. Generated environments are local reconstruction artifacts, while secrets require separate protection. Ignore rules primarily affect eligible untracked paths; they do not erase tracked content or history.
20. No. Inspect the error, preserve the state, and use the approved remediation process. Never bypass a policy check merely to pass an exercise.
21. Status summarizes current differences and untracked state; ls-files enumerates index paths in this workflow; log shows the latest commit identifier and subject. They answer distinct questions.
22. No. Ignored files, other unreported state and external data may exist. A repository on the same disk is not an independent backup.
23. Execute the intended supplied program with a verified interpreter, compare actual output with the expected output, inspect relevant errors and status, and record context. Git does not verify program behavior by committing it.
24. Stop writes and sharing, identify the correct authorized scope, and seek assistance. For actual credential exposure, notify the owner and promptly revoke/rotate as appropriate under the incident procedure; do not paste secrets or rewrite history independently.

**Suggested formative target:** 20 of 24 correct, including all safety-critical questions 4, 5, 11, 19, 20 and 24. This lesson-level target does not replace the module project rubric. If a target is missed, revisit the corresponding concept, explain the correction, and answer an equivalent question without the key. A conceptual score does not replace actual repository evidence.

## 12. Mastery verification and curriculum transition

### 12.1 Demonstrate understanding without notes

Draw the three-state model and explain each arrow. Describe the difference between the filesystem folder, editor workspace and Git root. Explain what a commit records, what it omits and why a local commit is not a remote update. Then teach back the `MM` state using three different values in HEAD, index and working tree. Include a new untracked file and predict whether it becomes part of the commit. Explain why ignored files and local history do not establish security or independent backup coverage.

### 12.2 Practical mastery checklist

| Capability | Required evidence | Your status |
|---|---|---|
| Safe initialization | Approved new directory, pre-init root error and correct post-init root | |
| Local identity | Synthetic local settings and matching recorded metadata, or explained blocker | |
| File selection | Reviewed explicit path set, no actual credentials or generated environments staged | |
| First snapshot | Actual commit ID, correct subject and committed baseline contents | |
| State reasoning | Correct predictions for untracked, staged, modified and mixed states | |
| Diff interpretation | Full staged review and independent unstaged comparison | |
| Second snapshot | Actual commit ID and intended staged content recorded | |
| Pending work preservation | Later working edit and untracked synthetic note retained | |
| Troubleshooting | Correct root and smallest safe action for supplied failures | |
| Evidence integrity | Actual results distinguished from examples; limitations recorded | |
| Independence | Fresh repository rebuilt without copying generated metadata | |

Use PASS only when the required knowledge and actual evidence are available and satisfy the criterion. Use REMEDIATE for a known skill or procedure gap; PENDING when tools, access or authorization are unavailable; STOP for a safety breach or unintended scope requiring appropriate assistance. Correct a failed step safely and reassess the relevant capability; do not alter evidence to match expected results. A safety-critical failure prevents practical mastery regardless of score.

### 12.3 What this lesson establishes and what it does not

You should now understand and be able to demonstrate how a local repository records reviewed content and how Git separates working edits, the next snapshot and committed history. You should be able to select explicit files, verify their state and preserve deliberate pending work. This supports later reproducible software projects, but does not certify that your entire programming workstation is ready or that every project is secure, backed up or reproducible.

No remote authentication, branch switching, merge, advanced Git recovery or independent application programming has been required. The final integrated laboratory and project will combine these capabilities with the remaining lessons, and the module review and capstone remain necessary before downstream readiness can be established.

### 12.4 Next scheduled file

`11-github-remote-repositories-and-ssh-keys-basics.md`

The next lesson extends this local state model to remote repositories, secure authentication and local remote simulation. Do not upload this practice repository or create actual keys as a prerequisite to Lesson 10. Proceed only after the current lesson's required review and your mentor's explicit instruction.
