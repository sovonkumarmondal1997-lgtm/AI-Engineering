# Git Commits, Branches, and Small Reviewable Changes

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC04-Documentation-and-Version-Control-Habits/`  
**File:** `12-git-commits-branches-and-small-reviewable-changes.md`  
**Scheduled position:** Category 13/77 · Module 13/19  
**Teaching baseline:** CPython 3.13, Git 2.47.3; these are teaching versions, not a claim about the latest releases.  
**Learning method:** Theory → prediction → guided practice → independent implementation → project → assessment → evidence.

## 1. Purpose and learning objectives

Suppose you maintain a Python utility that estimates how many evaluation records an ML testing job will process. A teammate asks you to reject negative record counts. At the same time you notice an outdated README and an opportunity to reorganize the code. You could change everything at once and send a message saying “fixed the project.” But what did you change? Which tests demonstrate the new requirement? Can another engineer review the calculation without also examining unrelated formatting? Can you reverse the change if it breaks a consumer?

Git helps answer these questions by recording the evolution of a project. It is a version-control system, not a substitute for testing, documentation or sound design. This lesson teaches the discipline of converting a requirement into a small, independently understandable and verifiable change.

By the end, you should independently be able to:

1. Explain the working tree, index, commit, branch reference and `HEAD` using a concrete file-state example.
2. Predict the difference between unstaged, staged, untracked and committed changes.
3. Inspect exactly what will be committed, including unintended files or test changes.
4. Make meaningful commits with clear rationale, tests and updated user documentation.
5. Create a local feature branch, compare its changes and integrate it safely.
6. Recognize and resolve a simple textual merge conflict by reasoning about the intended behavior.
7. Correct a published-style mistake by making a new revert or corrective commit without rewriting history.
8. Demonstrate the distinction between passing tests on the working tree and testing the version that will actually be committed.
9. Prepare a review handoff with a requirement, change summary, evidence, limitations, and rollback plan.
10. Independently review code and repository changes proposed by a coding assistant without trusting its claims about tests or safety.

### Why this matters in AI engineering

A two-line feature-normalization change can change model inputs. A lockfile update may change a model SDK's behavior without changing any application source. A documentation-only change can give users an incorrect invocation. Git gives these changes an identifiable history. An ML engineer can then connect a particular source revision to a test run, dependency lock, training configuration or evaluation result. That connection must be recorded deliberately; a commit alone does not capture a GPU driver, random seed, dataset contents or remote model version.

## 2. Prerequisites, sequence and scope

| Prior knowledge | Readiness check | Remediation |
|---|---|---|
| Computer Fundamentals: filesystem, terminal, processes and Git foundations | Navigate to a disposable directory; explain a file path and a process exit status. | Revisit the appropriate terminal and version-control fundamentals. |
| C01 functions and scope; C02 validation and CLI | Explain why `return` is not `print`; identify where invalid inputs should be rejected. | Revisit Modules 04, 06 and 07. |
| 08.01–04 imports, main guard and project layout | Explain why importing a module should not launch the CLI. | Reproduce a small import-safe program. |
| 08.05–06, 08.08, 08.13 environments and dependencies | Identify the interpreter and lockfile; explain why unrelated dependency upgrades should be separate. | Review a local environment and manifest. |
| 08.07, 08.09, 08.11 quality policy | Distinguish a linter, type checker and behavioral test. | Revisit SC03; unavailable checks must remain unverified. |
| 08.10 documentation | Explain a README example and its corresponding behavior contract. | Repeat a documented CLI command and compare its result. |

**Sequence:** Sections 3–6 establish mental models; Labs A–E build and inspect a history, demonstrate incorrect staging and negative controls, integrate a branch, resolve a conflict and revert a change. Then complete the independent exercises, mini-project and assessment. Suggested study allocation: 3–5 hours for theory and labs, followed by 2–3 hours for independent work. These are study estimates, not mastery criteria.

**Boundaries:** This lesson covers local, single-repository Git workflows for ordinary Python changes. The next module project applies them to an installable CLI. Module 09 teaches comprehensive testing and systematic debugging; Module 16 teaches design and public API evolution; Module 22 owns release and publishing; Module 23 owns deeper history archaeology, `git blame`, `git bisect`, open-source contribution, characterization tests, refactoring and advanced code review. Do not jump to rebasing, force-pushing, rewriting history, complex cherry-picking or CI/CD architecture here.

**Environment:** Use a trusted Git executable and Python 3.13. Run `git --version` and `python --version` before beginning. On Windows use the command that actually selects your intended interpreter (for example `py -3.13` where available); use Git Bash, PowerShell or a POSIX shell as appropriate. The Git commands below are shell-independent for ordinary paths; quote any path containing spaces. Create files using your editor. This avoids differences between PowerShell, Command Prompt and POSIX redirection. All code is original synthetic teaching material. No new Python dependencies, credentials, remote repository, network access or paid infrastructure are needed. Expected outputs in this file are teaching expectations; collect your own observations.

## 3. Git from first principles

### 3.1 What version control solves

Imagine these manually saved files:

```text
calculator.py
calculator-final.py
calculator-final-fixed.py
calculator-final-fixed-v2.py
```

They preserve some old contents, but do not define which files form a consistent project state or why each change exists. They do not reliably show which tests or README belonged to each version. A version-control repository records coherent snapshots and parent relationships, giving engineers a way to inspect differences and collaborate over time.

Git is distributed: a normal local repository can contain its own history, branch references and object database. A hosting service is optional. GitHub, GitLab and other hosting services provide collaboration facilities on top of Git, but a commit can be created entirely offline. A local commit is not a push, deployment, backup to a separate device, release approval or proof that anyone reviewed the change.

### 3.2 Fundamental terminology

| Term | Meaning | Example |
|---|---|---|
| Repository | Versioned project and its Git metadata | A practice folder containing `.git/` |
| Working tree | Files currently available for editing | `eval_count.py` open in an editor |
| Index / staging area | Proposed snapshot for the next ordinary commit | Selected source and test changes |
| Tracked path | Path known to Git through its index/history | `README.md` after staging/committing |
| Untracked path | Present locally, not yet recorded in index | A newly created test file |
| Commit | Immutable object describing a tree and parent(s), author/committer information and message | A validated change to count handling |
| Tree | Git's representation of a directory snapshot | The committed root tree and nested trees |
| Blob | Git object representing file contents | Contents of a Python file |
| Object ID | Identifier derived from the serialized Git object | Commit hash or blob hash |
| Branch | Named reference that can move to a different commit | `main`, `improve-cli` |
| `HEAD` | Reference to the current branch normally, or a commit directly when detached | `HEAD` → `improve-cli` |
| Diff | Comparison of two states | Index vs previous commit |
| Remote | Named repository location for network or local exchange | None is required in this lesson |
| Merge | Integrate another line of development | Incorporate `improve-cli` into `main` |
| Revert | Create a new change that reverses the effect of an earlier commit | Undo a defect without deleting its history |

Git stores committed snapshots, not simply a sequence of line-by-line edit instructions. Internally Git can share identical objects and compress objects efficiently; the snapshot abstraction remains useful independently of how objects are stored. A commit ID includes more than the source text, so two commits containing identical source can have different IDs because their parents, messages or metadata differ. A commit hash provides a content-addressed identity; it does not authenticate the human author or establish that software is safe.

### 3.3 Three states: the most important mental model

```text
                        git add                  git commit
Working tree --------------------------------> Index ----------------> New commit
     |                                           |                         |
     |                 git diff                  |                         |
     +-------------------------------------------+                         |
                                                 |     git diff --cached   |
                                                 +-------------------------+

                         HEAD refers to the current commit (normally via a branch)
```

Think about `README.md` initially containing `A` in all three states. Edit it to `B`, stage it, and then edit it to `C` without staging again.

| Step | HEAD | Index | Working tree |
|---|---|---|---|
| Initial commit | A | A | A |
| Edit | A | A | B |
| `git add -- README.md` | A | B | B |
| Edit again | A | B | C |
| Ordinary `git commit -m ...` | B | B | C |

The committed version is B, not C. Running tests after the last edit may exercise C, while the commit captures B. This is why a passing test log without a statement of which snapshot was tested is weak engineering evidence.

`git status --short` uses two columns: the first summarizes index changes relative to HEAD; the second summarizes working-tree changes relative to the index. The `??` state represents untracked paths. Some important examples:

| Display | Meaning |
|---|---|
| ` M file.py` | Tracked file edited but not staged |
| `M  file.py` | Modification staged |
| `MM file.py` | Both staged and subsequently modified |
| `A  tests/test_new.py` | New file staged |
| `?? notes.txt` | Untracked file |
| `UU README.md` | Both sides changed an unresolved path during merge |

Spaces matter. Normal `git diff` does not display the contents of untracked files; inspect them separately and decide whether to stage them. A clean status normally means no reported outstanding changes relative to the current commit. It does not establish correctness, secret absence, reproducibility or the absence of ignored files.

### 3.4 How commits and branches evolve

```text
Before branching:  A --- B   [main, HEAD]

After branching:   A --- B   [main]
                         ^ [improve-cli, HEAD]

After commit C:    A --- B   [main]
                          \
                           C [improve-cli, HEAD]
```

Creating a branch does not require copying the whole repository. Switching branches changes which commit is checked out and which branch will move on the next ordinary commit. A branch is not a security sandbox or an independent operating-system environment. In a normal single working tree, compatible uncommitted edits can follow you between branches. Git refuses some switches that would overwrite edits, but you should not depend on that protection as your workflow.

A commit's parents form a directed acyclic graph. A normal new commit has one parent, except the initial commit, which has none. An ordinary two-branch merge commit has two parents. The DAG, not just timestamp order, defines ancestry. A shortened ID shown by Git is a convenient local abbreviation, not a permanent global naming convention. Record full IDs for durable evidence.

## 4. Professional command workflow

### 4.1 Inspect before changing anything

| Command | Purpose | Interpretation or caveat |
|---|---|---|
| `git rev-parse --show-toplevel` | Confirm repository root | Stop if this points at an unexpected repo. |
| `git status --short --branch` | Summarize branch and changes | Inspect both columns; investigate untracked files. |
| `git branch --show-current` | Print current branch | Empty in detached HEAD. |
| `git remote -v` | Display configured remotes | In this exercise it must print nothing. Do not share remote URLs containing secrets. |
| `git diff` | Compare work tree to index | Not a list of untracked file contents. |
| `git diff --cached` | Compare index to HEAD | Shows proposed changes for an ordinary commit. |
| `git diff HEAD` | Compare tracked working tree state to HEAD | Includes staged and unstaged tracked differences, not untracked content. |
| `git diff --stat` | Summarize unstaged file changes | Count is a clue, not a quality score. |
| `git diff --cached --stat` | Summarize staged changes | Always inspect the actual patch as well. |
| `git diff --cached --check` | Detect selected whitespace/conflict-marker issues | Not a linter, test, secret scan or correctness proof. |
| `git log --oneline --graph --decorate --all` | View a compact history | Decorations and IDs vary across repos. |
| `git show --stat HEAD` | Inspect latest commit summary | `git show HEAD` also shows commit contents/diff in normal cases. |
| `git rev-parse HEAD` | Get exact current commit ID | Fails before first commit. |

A command's exit status is part of the evidence. For example `git diff --quiet` returns 0 if the compared states have no differences, 1 if they differ, and other failure conditions must be investigated. Ordinary `git diff` can show a non-empty diff while still returning 0. Do not confuse successful execution with an empty patch.

### 4.2 Read a unified diff

```diff
diff --git a/eval_count.py b/eval_count.py
--- a/eval_count.py
+++ b/eval_count.py
@@ -1,2 +1,4 @@
 def planned_count(count: int) -> int:
+    if count < 0:
+        raise ValueError("count must be nonnegative")
     return count * 2
```

This is an illustrative fragment. The header names the previous and new paths. A hunk (`@@`) gives line ranges in old and new versions. A leading space indicates context, `-` an old line being removed, `+` a new line being added. This fragment adds validation before multiplication. It does not establish whether callers handle `ValueError`, whether tests cover zero, or whether the README says what changed. Inspect the dependency and behavior around the hunk.

Useful questions for each changed line: What requirement does it support? What happens on invalid input? Is the behavior intentional? Is the caller updated? Could it remove an essential test? Are we accidentally exposing private data? A diff is a navigational tool, not a semantic proof.

### 4.3 Stage precisely, commit deliberately

```bash
git add -- eval_count.py tests/test_validation.py README.md
git diff --cached --stat
git diff --cached
git diff --cached --check
```

`--` separates options from path arguments. `git add` records current contents in the index and can record deletions when explicitly selecting a tracked deleted path. It does not automatically keep the staged snapshot synchronized with subsequent edits. Prefer explicit paths over `git add .` or `git add -A` while learning. Even explicit path arguments can include an unwanted hunk, so inspect the staged diff.

When a single tracked file mixes two unrelated changes, consider `git add -p -- README.md`. It lets you select hunks interactively. Typical options include `y` (stage), `n` (skip), `s` (split a splittable hunk), `q` (quit). Exact prompts vary. Use it only after understanding the file diff. If hunks cannot be safely separated, make a local copy of your intended edits outside the repository, apply a coherent first change manually, test it, commit it, then reapply the second change. Do not edit a patch blindly. A partially staged change is particularly susceptible to the test/snapshot mismatch. For beginners, the simpler workflow is one coherent editing task at a time.

`git commit -m "Validate count argument"` records the current index and advances the checked-out branch under normal conditions. Avoid `git commit -a` during these exercises: it stages tracked modifications and removals automatically, and can omit new untracked tests. Avoid specifying paths to `git commit` because that changes which content is used. Use the ordinary index-based form consistently.

### 4.4 Meaningful commit messages

A good summary describes the change's purpose at a level useful in history. Use a short imperative phrase and, when necessary, a body explaining why, trade-offs and verification. Teams may choose a convention such as a ticket prefix or structured release-related messages. There is no universal mandatory character limit or prefix.

| Weak message | Better message | Why |
|---|---|---|
| `updates` | `Document evaluation count examples` | Names the affected capability. |
| `bug fix` | `Reject negative evaluation counts` | Explains the observable behavior change. |
| `AI changes` | `Separate CLI validation from calculation` | Describes the result rather than the authoring tool. |
| `fix tests` | `Cover zero and invalid count inputs` | Clarifies which contract is protected. |

For a change that intentionally rejects a formerly accepted value:

```bash
git commit -m "Validate count argument" -m "Reject negative record counts before calculation. Keep zero valid and return a CLI usage error for invalid input. Add regression coverage and document the new contract."
```

Do not claim a test result unless observed. You may keep long transcripts outside source control and refer to an authorized evidence record; never commit credentials or personal/customer data as evidence.

### 4.5 Small changes are coherent, not merely short

A useful reviewable change has one principal purpose, a bounded impact and enough tests/docs to support that purpose. A two-line edit that changes an API and silently breaks ten consumers may require more review than a fifty-line documentation update. A larger atomic migration can be legitimate if splitting it would create unusable intermediate states; document the dependency and choose a safe review sequence.

For the evaluation-count utility, divide work like this:

```text
Change A: clarify README examples (behavior unchanged)
Change B: reject negative counts + tests + relevant docs (intentional behavior change)
Change C: optional formatting/refactor (behavior preserved; separate later)
```

Do not split B into a broken implementation commit followed by a later commit that repairs it just to make each diff tiny. Do not separate an updated public contract from required tests or documentation if doing so would make the intermediate revision misleading. Review scope should follow engineering meaning, not an arbitrary line count.

## 5. Branching, integration and correction

### 5.1 Local branches

```bash
git switch -c improve-cli
git branch --show-current
git branch
```

The first command creates and switches to a new branch starting at the current commit. The second identifies it; `git branch` lists local branch names with the current one marked. If the branch already exists, stop and decide whether to resume it or create a fresh exercise repository. Never use force flags to hide a branch-state error.

Before switching to another branch, inspect the working tree and index. In this lesson require a clean state before switching. If a real change is in progress, either finish a coherent reviewed local commit, preserve it in a safe authorized workspace, or ask the repository owner how to proceed. Do not run destructive commands to manufacture a clean status.

### 5.2 Integration: fast-forward versus merge commit

If `main` is at B and `improve-cli` is at D descended from B, `git switch main` then `git merge --ff-only improve-cli` advances `main` to D. No merge commit is created. `--ff-only` refuses a non-fast-forward integration rather than making an unplanned merge.

If both branches have independent commits, their histories diverge:

```text
A --- B --- C [main]
       \
        D [other branch]
```

A normal merge integrates changes relative to a common ancestor. If the changes can be combined and committed, the result is a new snapshot:

```text
A --- B --- C --- M [main]
       \         /
        D -------  [other branch still points to D]
```

A textual conflict means Git needs a decision, not that one author is wrong. Automatic textual combination can also create a behavioral conflict: one branch changes units from seconds to milliseconds while another changes a threshold without noticing. Even if a merge reports success, run the relevant combined behavioral checks and review the resulting diff.

### 5.3 Merge conflict markers and recovery

A conflicting README may contain a block such as:

```text
<<<<<<< HEAD
Audience: software maintainers.
=======
Audience: ML evaluation engineers.
>>>>>>> ml-audience
```

The `HEAD` side here belongs to the branch you merged into; the other side is the branch being merged. Marker labels and conflict style can vary. Read the shared context and both intentions. If both are required, a legitimate resolution could be `Audience: software maintainers and ML evaluation engineers.` Remove the markers, stage the resolved file, inspect the staged diff, run tests and commit. Neither blindly choosing the current side nor blindly choosing the incoming side is a sound resolution policy.

Start merges clean. If the requirements are unclear, stop and seek clarification. In an active unresolved merge begun from a clean working tree, `git merge --abort` attempts to return to the pre-merge state. It may not reconstruct pre-existing uncommitted edits; that is why the clean start matters. This is not a general backup tool. Do not use it to discard other people's work. In this lesson the abort is limited to your intentional disposable conflict before any manual resolution.

### 5.4 Corrections without rewriting history

| Situation | Appropriate first response |
|---|---|
| Wrong file staged, desired local edit should remain | `git restore --staged -- path` (after an initial commit), then inspect both states. |
| Working file is wrong and has valuable edits | Preserve edits and manually correct the relevant part; do not discard the entire file. |
| Commit exists but contains a minor problem | Make a new coherent corrective commit, with tests. |
| An ordinary earlier commit needs to be reversed | Review its exact effect and dependencies; `git revert <commit-id>` on a clean, authorized branch. |
| Secret was committed | Stop, protect evidence, notify appropriate owner, revoke/rotate affected credential through authorized process. A revert does not erase history. |

`git restore --staged` changes the index (normally using HEAD as source), leaving the working tree alone. A plain `git restore -- path` has different behavior and may discard unstaged edits. It is not the same command. `git reset --hard`, `git clean -fd`, force-pushes and history rewriting are not exercises in this file. Do not run them on your real repositories to solve routine staging mistakes.

A revert makes a new commit applying the inverse effect of a selected commit, where possible. It can conflict, especially if later changes depend on the old one. It does not roll back a running service, database migration, model registry or package release. Real rollback plans must separately handle deployment, state and compatibility. If a revert is in progress and uncertain, inspect status and stop; `git revert --abort` is for an active revert sequence, not for a completed commit.

## 6. Practical setup and safety contract

### 6.1 Create a dedicated workspace

**Applies to Labs A–E.** Difficulty increases from beginner to intermediate. Work only in a new folder named `git-count-practice` inside a directory you own and have authorized for experiments. It must not exist already or be inside another repository; choose another new location if either condition is false. Do not use a real course repo, home-directory root, shared work repo or synced production folder. Save evidence in a separate authorized folder, not inside the exercise repository. A normal run uses a handful of kilobytes of source and Git objects; allocate at most 50 MB and allow about 10 seconds per local command/test run before investigating an unexpected hang. Do not retry uncontrolled operations. No system configuration changes, network commands or privileged access are required.

Create the empty folder using your file manager or terminal and enter it. Before initializing, `git rev-parse --show-toplevel` should fail because the directory is outside any existing repository. If it succeeds, stop. Check for inherited environment variables/configuration that override repository or index locations; use a normal trusted shell with no such overrides. In unusual managed environments ask the administrator before changing Git settings. Create an empty `empty-template` folder inside the practice folder for initialization, and an empty `empty-hooks` folder inside `.git` after initialization (never place executable hooks there).

```bash
git --version
python --version
git init -b main --template=empty-template
git config --local user.name "Curriculum Learner"
git config --local user.email "learner@example.invalid"
git config --local core.hooksPath .git/empty-hooks
git config --local commit.gpgsign false
git config --local merge.gpgSign false
git config --local core.autocrlf false
git rev-parse --show-toplevel
git remote -v
git status --short --branch
```

These settings apply only to the synthetic repository. The `.invalid` address is a fictitious identity used for local commits, not a recipient. The empty template and hook directory avoid accidentally executing template hooks; disabling commit/merge signing is only for this unsigned offline exercise and must not be applied to a repository with required signing policy. Inspect local settings and ensure no unexpected external diff/merge tools, filters, aliases or global policies affect the lab. Do not bypass real security controls. On Windows LF line endings in the editor reduce accidental diff churn; the lab does not need a system-wide line-ending change. The empty template folder can remain empty; Git does not track empty directories. No remotes should be present.

### 6.2 Initial source files

Use this simple flat project deliberately. Installation is not part of the exercise; the next scheduled project will use an installable package. This keeps Git state and test evidence visible without a build tool.

```text
git-count-practice/
├── .git/                 # generated repository metadata; do not edit internals
├── .gitignore
├── README.md
├── eval_count.py
└── tests/
    └── test_count.py
```

**File: `.gitignore`**

```gitignore
__pycache__/
*.py[cod]
.venv/
.env
.env.*
!.env.example
.pytest_cache/
.mypy_cache/
.ruff_cache/
build/
dist/
*.egg-info/
```

Ignore rules keep generated or sensitive local files from ordinary accidental staging. They do not remove already tracked files and do not guarantee secrets are absent. Never put a real secret in this exercise, even in an ignored file. A deliberately harmless ignored dummy file will be used later.

**File: `eval_count.py` (baseline)**

```python
"""Calculate the planned number of synthetic evaluation records."""

import argparse


def planned_count(count: int) -> int:
    """Return twice the supplied integer count."""
    return count * 2


def main() -> int:
    parser = argparse.ArgumentParser(description="Plan evaluation records")
    parser.add_argument("count", type=int)
    args = parser.parse_args()
    print(planned_count(args.count))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The function has a small computational responsibility. `main()` owns CLI parsing and printing. The baseline accepts signed integers; this is a deliberately limited legacy contract. The new requirement will reject negative counts. Type hints alone do not enforce input type; the CLI converts strings to integers with argparse. The later implementation continues to assume direct callers supply an integer, excluding booleans by documented precondition rather than runtime checks; do not claim complete runtime type validation.

**File: `tests/test_count.py` (baseline; retain throughout the labs)**

```python
import subprocess
import sys
import unittest
from pathlib import Path

from eval_count import planned_count


ROOT = Path(__file__).resolve().parents[1]


class CountTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(planned_count(7), 14)

    def test_zero(self):
        self.assertEqual(planned_count(0), 0)

    def test_cli_success(self):
        result = subprocess.run(
            [sys.executable, str(ROOT / "eval_count.py"), "7"],
            capture_output=True, text=True, timeout=5,
        )
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "14\n")
        self.assertEqual(result.stderr, "")

    def test_cli_non_integer(self):
        result = subprocess.run(
            [sys.executable, str(ROOT / "eval_count.py"), "abc"],
            capture_output=True, text=True, timeout=5,
        )
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("error:", result.stderr)

    def test_import_is_quiet(self):
        result = subprocess.run(
            [sys.executable, "-c", "import eval_count; print('reached')"],
            cwd=ROOT, capture_output=True, text=True, timeout=5,
        )
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "reached\n")
        self.assertEqual(result.stderr, "")
```

The tests use independent expected values and check the CLI as a separate process. The `reached` marker proves that importing did not terminate the caller before its next statement. The five methods cover normal, zero, CLI conversion failure and import behavior. They do not specify the legacy behavior for negative integers because the business requirement is about to change. Record that coverage gap explicitly. Module 09 will teach more comprehensive testing.

**File: `README.md` (baseline)**

```markdown
# Evaluation count practice

Audience: learners.

Run from this project directory with Python 3.13:

    python eval_count.py 7

Expected output: 14

Baseline: the CLI accepts signed integers. Negative counts are a known gap.
Direct callers supply integers (not bools).

Run tests:

    python -m unittest discover -s tests -v
```

The README deliberately does not require installation. Save all files as UTF-8; on Windows use a filename editor that does not append `.txt` unexpectedly. The command `python -m unittest discover -s tests -v` runs discovery from the project root. It is standard library only. A missing module usually indicates an incorrect root/interpreter or a misspelled filename. Stop if tests fail before creating the baseline; investigate the actual output rather than modifying the tests to make them pass.

## 7. Guided Lab A — First snapshot, staging mismatch and documentation commit

**Objective:** Observe the three Git states, make a documentation-only change, and verify exactly what the resulting commit contains. **Prerequisites:** Sections 3–6. **Inputs:** the baseline project and a harmless README edit. **Output:** initial snapshot plus one documentation commit on a feature branch. **Constraints:** no remote, no real secrets, no history rewrite; preserve code/test contents. **Acceptance:** five baseline tests pass; staged/unstaged contents are correctly distinguished; documentation commit changes only README; final status is clean.

### A1. Establish a known baseline

Predict `git status --short` before staging. Run:

```bash
python -m unittest discover -s tests -v
python eval_count.py 7
python eval_count.py -1
git status --short
git add -- .gitignore README.md eval_count.py tests/test_count.py
git diff --cached --stat
git diff --cached
git diff --cached --check
git commit -m "Create evaluation count practice baseline"
git status --short
git log -1 --oneline
```

Expected: CLI prints `14`, then `-2` (the documented baseline gap); five tests pass; untracked paths become staged additions. After the commit, status is empty. Before the first commit `git diff --cached` shows all staged additions. Inspect the actual files in the initial diff and commit only if they match the fixture. If an identity or signing error occurs, inspect the repository-local configuration; do not alter global settings.

### A2. Create a branch and change only the documentation

```bash
git switch -c improve-cli
git branch --show-current
```

Append exactly this new paragraph at the end of `README.md`, with a blank line before it:

```text
This exercise uses only the Python standard library.
```

Do not edit any Python file. Run `git diff` and stage only the README:

```bash
git diff -- README.md
git add -- README.md
git diff --cached -- README.md
```

Now append another paragraph **without staging it**:

```text
TEMPORARY DRAFT: not ready for review.
```

Predict the status and compare:

```bash
git status --short
git diff -- README.md
git diff --cached -- README.md
git show :README.md
```

Expected: `MM README.md`; the unstaged patch adds the draft and the staged patch adds the standard-library sentence. `git show :README.md` displays the index version at stage zero, which does not include the draft. You can also inspect `git show HEAD:README.md` for the previous committed version. A test could pass in both cases while one documentation version is wrong.

### A3. Safely unstage and rebuild the intended snapshot

```bash
git restore --staged -- README.md
git status --short
git diff -- README.md
```

Expected: ` M README.md`; both additions remain in the working file. Use the editor to remove the temporary draft paragraph (including the extra blank line), keeping the standard-library sentence. Do not use a destructive restore of the entire file. Inspect the new diff and stage again.

```bash
git add -- README.md
git diff --cached --check
git diff --cached
git diff --quiet
python -m unittest discover -s tests -v
git commit -m "Document evaluation count dependencies"
git show --stat HEAD
git status --short
```

Expected: one documentation file changed, five tests pass, no remaining edits. If `git diff --quiet` indicates differences, inspect and reconcile them before continuing. Review untracked paths separately. Your recorded evidence should include HEAD, both patches from A2, the unstage result, test summary and commit ID. Do not claim that the test suite checks prose correctness: manually compare the new dependency claim against the actual imports and setup.

### A4. Ignore-rule experiment

Create a file `.env` containing just `DEMO_MODE=synthetic`. It is not a real secret. Create `notes.txt` containing `Temporary local review note.`. Run:

```bash
git status --short
git check-ignore -v .env
git status --short --ignored
```

Expected: `notes.txt` is untracked, `.env` is ignored (shown with `!!` when requested). Ordinary status excludes the ignored file. Move `notes.txt` and the dummy `.env` out to your private exercise-evidence folder (or remove only those two known synthetic files with your editor/file manager after checking their names). Confirm `git status --short` is empty. Never force-add an ignored secret file. A clean status would not have established that `.env` was absent.

**Independent variation:** create an unrelated note in a fresh branch and choose explicitly whether it belongs in the change. Explain the difference between ignored and untracked. Hint: inspect with `git status --ignored`, but never share private path listings. Deliver a state table for A2 and one paragraph explaining why a docs-only commit is appropriate here.

## 8. Guided Lab B — One coherent code, test and documentation change

**Objective:** Implement the actual validation requirement with regression evidence and a reviewable diff. **Difficulty:** intermediate. **Input:** integer count from direct callers or CLI text. **Contract:** nonnegative integer input produces twice its value, including zero; a negative integer triggers `ValueError` in the function and exit status 2 with stderr diagnostic in the CLI; non-integer CLI text is still rejected. Direct callers must provide integers (not bools); comprehensive runtime validation is outside this example. No external side effects on import. **Non-functional:** dependency-free; one coherent commit; existing tests unchanged. **Structure:** add only `tests/test_validation.py`; update `eval_count.py` and README. **Expected evidence:** baseline failure, successful fix, deliberate wrong-calculation failure, restored pass, clean commit, diff and rationale.

### B1. Write a regression test before the fix

Ensure `improve-cli` is checked out and clean. Add this test file.

**File: `tests/test_validation.py`**

```python
import subprocess
import sys
import unittest
from pathlib import Path

from eval_count import planned_count


ROOT = Path(__file__).resolve().parents[1]


class ValidationTests(unittest.TestCase):
    def test_negative_function_count(self):
        for count in (-1, -9):
            with self.subTest(count=count):
                with self.assertRaisesRegex(ValueError, "nonnegative"):
                    planned_count(count)

    def test_positive_and_zero_counts(self):
        for count, expected in ((0, 0), (1, 2), (12, 24)):
            with self.subTest(count=count):
                self.assertEqual(planned_count(count), expected)

    def test_negative_cli_count(self):
        result = subprocess.run(
            [sys.executable, str(ROOT / "eval_count.py"), "-1"],
            capture_output=True, text=True, timeout=5,
        )
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("count must be nonnegative", result.stderr)
```

```bash
python -m unittest discover -s tests -v
```

Expected: failure on the new negative-input requirements (the function returns a negative result and the CLI exits successfully). The positive and legacy tests should still pass. Read the assertion failures and connect them to the requirement. A test that fails because of a typo in an import is not evidence that a regression test detects the intended missing behavior. Do not commit this known failing intermediate state as a ready-to-review change.

### B2. Apply the smallest sufficient implementation

Replace `eval_count.py` with the following complete file:

```python
"""Calculate the planned number of synthetic evaluation records."""

import argparse


def planned_count(count: int) -> int:
    """Return twice a nonnegative integer count; raise ValueError if negative."""
    if count < 0:
        raise ValueError("count must be nonnegative")
    return count * 2


def main() -> int:
    parser = argparse.ArgumentParser(description="Plan evaluation records")
    parser.add_argument("count", type=int)
    args = parser.parse_args()
    try:
        total = planned_count(args.count)
    except ValueError as error:
        parser.error(str(error))
    print(total)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`planned_count` enforces the new business rule. `main` translates the error into CLI usage semantics via `parser.error`, which exits with status 2 and writes usage/diagnostic information to stderr. Returning a count from `main` would be wrong: the integer returned by `main` is the exit status, not the printed result. The arithmetic is constant-size work for small teaching integers; Python integers are arbitrary precision, so cost depends on operand bit length at very large magnitudes. No performance guarantee is being made.

Replace the README sentence `Baseline: the CLI accepts signed integers. Negative counts are a known gap.` with:

```text
The CLI accepts nonnegative integers. Negative counts are rejected with exit status 2 and a diagnostic on stderr. Zero is valid.
```

Keep all other content, including the direct-call precondition and the documentation commit. The new negative-input behavior is an intentional compatibility change, not a behavior-preserving refactor. In an established SDK it might require a deprecation/migration policy; this synthetic exercise has explicit permission to tighten the contract.

### B3. Verify behavior and protect the tests

```bash
python -m unittest discover -s tests -v
python eval_count.py 0
python eval_count.py 7
python eval_count.py -1
python eval_count.py abc
```

Expected: eight test methods pass; successful commands print `0` and `14`; invalid commands return exit status 2, no stdout, and an argparse diagnostic. The two invalid commands are intentional failures; run individually rather than in a script that stops at the first nonzero exit. Diagnostic prefixes may differ by invocation. To inspect an immediately preceding command status in POSIX/Git Bash use `echo $?`; PowerShell uses `$LASTEXITCODE`; Command Prompt uses `echo %ERRORLEVEL%`.

Record the two test-file hashes before the next experiment using:

```bash
python -c "from pathlib import Path; import hashlib; print(*(str(p)+': '+hashlib.sha256(p.read_bytes()).hexdigest() for p in sorted(Path('tests').glob('test_*.py'))), sep='\n')"
```

Record them outside the repository. Use the same command afterwards. A SHA-256 match verifies byte equality for those files; it is not evidence of test adequacy or independent provenance by itself.

### B4. Deliberately introduce a wrong calculation

In the disposable source only, replace `return count * 2` with `return count + 2`. Save it. Predict the results for `0`, `1`, `7` and `12`. Run the unchanged tests. Expected: multiple assertions fail because the calculation no longer matches the contract. If tests pass unexpectedly, inspect module identity, the actual source, test discovery and cached bytecode. Make sure the process starts fresh and the editor actually saved the intended file. For this exercise, wait for a distinct filesystem modification second before each same-size edit/restoration, or remove only the generated project `__pycache__` directories through the file manager after checking the paths. The validation lesson previously showed why timestamp-based bytecode caching can matter. Never delete arbitrary caches from an unfamiliar repository.

Restore the original correct line and run the complete suite again. Check both test hashes match. A negative control demonstrates that these tests can detect this specific defect; it does not prove they detect every possible defect. Preserve actual before/after results.

### B5. Verify the snapshot before committing

```bash
git status --short
git diff
git add -- eval_count.py tests/test_validation.py README.md
git diff --cached --stat
git diff --cached
git diff --cached --check
git diff --quiet
python -m unittest discover -s tests -v
```

Read the complete staged patch, especially the new untracked-then-staged test file. The old test file must not be changed. Confirm no unrelated staged changes and no unexpected unstaged or untracked files. If any relevant file was modified after staging, stop and re-stage only after review, then rerun the tests. Testing here covers the staged tracked sources because the working tree agrees with the index and no relevant untracked input is expected. Ignored local state, imported packages and environment settings can still affect execution; this is not a hermetic build.

In a real repository run configured format/lint/type checks according to the approved locked environment. The lab has no third-party development tools required; if Ruff/mypy are unavailable, record them as not run. Do not claim a full quality gate passed or relax project policy. No need to install new tools for this Git lesson.

```bash
git commit -m "Validate count argument" -m "Reject negative record counts before calculation and return a CLI usage error. Add regression tests and update the usage contract."
git show --stat HEAD
git show HEAD
git status --short
git rev-parse HEAD
```

Record the full commit ID as `VALIDATION_COMMIT` in your evidence notes (do not put angle-bracket placeholders into a shell). Expected: precisely the source, new test and README changed; no old-test modifications; clean status. Deliver the before-fix failure, mutation failure, restored tests, file hashes, staged patch and commit ID.

**Reasoning prompt:** why not put the test in a later commit? Because the implementation would lack the corresponding regression evidence at its first committed revision. A behavior-preserving structural change could be split into a different commit, but this contract change, its test and documentation form one coherent unit.

## 9. Guided Lab C — Compare branches and integrate a reviewed feature

**Objective:** Identify the exact proposed change, distinguish branch refs from working state and integrate using a fast-forward. **Prerequisites:** Labs A–B, clean work tree. **Difficulty:** intermediate. **Inputs:** `main` with baseline and `improve-cli` containing two commits. **Acceptance:** main retains baseline before integration; branch tests match each checked-out revision; integration preserves commit identity and eight tests pass.

### C1. Inspect the proposed change

```bash
git log --oneline --graph --decorate --all
git log --oneline main..improve-cli
git diff --stat main...improve-cli
git diff main...improve-cli
```

`main..improve-cli` in `git log` selects commits reachable from the second reference but not from the first. `git diff main...improve-cli` compares the merge base with the feature tip in the ordinary single-merge-base case. It is not the same operation as the log range. A two-tip diff such as `git diff main improve-cli` compares snapshots directly. In this linear exercise the results of the two diff forms agree because main is the merge base; in a diverged history they can differ. Advanced revision expressions are deferred to Module 23.

### C2. Switch and compare behavior

```bash
git switch main
git branch --show-current
python -m unittest discover -s tests -v
python eval_count.py -1
```

Expected: `main`, five tests, `-2`. The validation test file is absent on main because it is only committed on the feature branch. This is a controlled check of revision identity, not permission to remove tests on the validation branch. If an ignored local artifact causes different behavior, investigate it before integrating.

### C3. Fast-forward

```bash
git status --short
git merge --ff-only improve-cli
git log --oneline --graph --decorate --all
git rev-parse HEAD
git status --short
python -m unittest discover -s tests -v
```

Expected: main now points at the same validation commit as `improve-cli`, eight tests pass and no merge commit was created. Compare `git rev-parse main` and `git rev-parse improve-cli`. If fast-forward is refused, don't force it; inspect divergence and decide whether the exercise was followed correctly. In a real team, this local action would be governed by branch protection and independent review requirements. There is no remote or actual review approval in this lab.

**Deliverable:** a before/after DAG using your own observed commit IDs and a short review handoff. For each step explain which reference moved and which did not.

## 10. Guided Lab D — Basic merge conflict awareness

**Objective:** Reproduce divergence, a safe fast-forward refusal, a textual conflict, abort one deliberately created merge, then resolve the conflict and verify the combined revision. **Difficulty:** intermediate. **Input:** same validated application on main. **Scope:** README only; don't change either Python test. **Acceptance:** clear conflict evidence, clean abort, final correct text, a two-parent merge commit and eight passing tests.

### D1. Make independent changes

Starting from clean main after Lab C:

```bash
git switch -c ml-audience
```

On that branch replace the README line `Audience: learners.` with `Audience: ML evaluation engineers.`. Review and commit:

```bash
git diff -- README.md
git add -- README.md
git diff --cached
git diff --cached --check
python -m unittest discover -s tests -v
git commit -m "Describe ML evaluation audience"
git status --short
git switch main
```

On main, the README again contains `Audience: learners.`. Replace it with `Audience: software maintainers.` and commit that independent documentation change:

```bash
git diff -- README.md
git add -- README.md
git diff --cached
git diff --cached --check
python -m unittest discover -s tests -v
git commit -m "Describe maintainer audience"
git status --short
git log --oneline --graph --decorate --all
```

Both branches now have one additional commit with the same parent. The intended final audience is both groups. Predict the result of:

```bash
git merge --ff-only ml-audience
```

Expected: nonzero exit because the two branch tips diverged; main's commit ID remains unchanged. This is a policy refusal rather than a conflict state. Confirm `git status --short` is empty before proceeding.

### D2. Reproduce and abort a controlled conflict

```bash
git merge ml-audience
git status --short
git diff -- README.md
```

Expected: merge reports a conflict and stops; `UU README.md` indicates the unresolved path. The conflict markers are now in the working file. A normal commit should not be made until the resolution is understood. In this intentionally clean, disposable merge, before editing any conflict markers, rehearse abort:

```bash
git merge --abort
git status --short
git log -1 --oneline
```

Expected: clean status and the main-side commit unchanged. Verify the original main-side README line. If abort fails, stop; retain the current repository and evidence rather than attempting destructive reset or cleanup. This is a controlled recovery exercise, not a recipe to discard arbitrary work.

### D3. Reproduce and resolve with a requirement

Run `git merge ml-audience` again and inspect the conflict. In the editor replace the entire conflict block (both alternatives and markers) with:

```text
Audience: software maintainers and ML evaluation engineers.
```

Preserve all other lines. Search the README for leftover conflict markers. Stage the resolution and examine it:

```bash
git add -- README.md
git diff --cached
git diff --cached --check
git status --short
python -m unittest discover -s tests -v
git commit -m "Merge documentation audience changes"
git status --short
git log --oneline --graph --decorate --all
git rev-list --parents -n 1 HEAD
```

Expected: all eight tests pass; a normal two-parent merge commit is created; the last command prints the merge ID and its two parent IDs. The `ml-audience` reference remains at its own tip. Check actual README content as the functional documentation acceptance test. Textual conflict resolution is not proof of semantically correct merging; the tests and manual requirement review are complementary.

**Independent variation:** describe a potential semantic conflict that would not produce conflict markers. Hint: one branch changes a producer's units and the other changes a consumer's threshold. Do not modify the guided repo beyond the prescribed changes. Deliver the conflict output, abort verification, final diff, parents, and rationale.

## 11. Guided Lab E — Revert without erasing history

**Objective:** Make a compensating change and verify that a revert can itself remove an intentional behavior. **Difficulty:** intermediate. **Inputs:** clean main with merged docs. **Scope:** a local rollback demonstration only; do not deploy, push or change system state outside the practice repository. **Acceptance:** original commit remains in history; independent probe detects negative-count behavior returning after revert; revert of the revert restores validation; all original tests are back and pass.

First make sure the full `VALIDATION_COMMIT` from Lab B is available in your notes and confirm it with `git show <id>` (replace `<id>` with the actual ID before executing; angle brackets are not shell syntax for a placeholder). This commit touches source, test and README contract, not the audience line. The later merge should therefore not conflict in this specific fixture. Do not assume this for unrelated projects.

```bash
git switch -c rollback-practice
git status --short
git log --oneline --graph --decorate --all
```

On the rollback branch, run `git revert --no-edit <VALIDATION_COMMIT>` using the actual commit ID. `--no-edit` uses the generated revert message. If a conflict occurs, inspect and stop; abort the active revert if the exercise's clean-start conditions hold and you do not intend to resolve it. Do not alter history. A successful revert creates a new commit, reverses the code and documentation change, and removes the newly introduced validation test file as part of reversing that commit. This is an intentional rollback, not a trick to get green tests.

```bash
python -m unittest discover -s tests -v
python eval_count.py -1
git show --stat HEAD
git rev-parse HEAD
git log --oneline --graph --decorate --all
```

Expected: five remaining methods pass; `-1` prints `-2`; the audience merge remains intact. Save the revert commit ID as `REVERT_COMMIT`. The validation requirement is no longer satisfied despite green tests. Protect an independent oracle outside the reverted change:

```python
# Run as a separate probe from the project root, not as a committed test.
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "eval_count.py", "-1"],
    capture_output=True, text=True, timeout=5,
)
if result.returncode != 2 or result.stdout or "nonnegative" not in result.stderr:
    raise SystemExit("FAIL: negative-count contract not met")
print("PASS: negative-count contract met")
```

Run the probe by copying it into a Python REPL with the correct indentation or saving it in your separate evidence workspace and launching it while the working directory remains the project root. The probe deliberately fails after the revert. Do not interpret the reduced test count as success against the original requirement.

Now revert the revert with `git revert --no-edit <REVERT_COMMIT>` using the recorded ID. Rerun the same probe and all eight tests; inspect the diff and compare against the main tip. `git diff main rollback-practice` should be empty because the two inverse commits restore the snapshot, while `git log main..rollback-practice` shows both new commits. The commit histories differ even though their file contents agree. Switch back to main after confirming clean status.

This lab teaches the distinction between a rollback that restores an earlier code state and an acceptance test that enforces the intended current requirement. In production, evaluate downstream dependencies, approvals, deployment and data/state consequences first.

## 12. Reproducible engineering history and review preparation

### 12.1 The exact change to review

A review handoff should identify a base and tip (or approved equivalent), not just “my branch.” For a review of Lab B, record the documentation commit as base and the validation commit as tip. Compare those exact revisions with `git diff <base-id> <tip-id>` after replacing placeholders; inspect the commit with `git show <tip-id>`. Branch names can move; full commit IDs identify a historical snapshot.

| Evidence | Why needed |
|---|---|
| Requirement and non-goals | Reviewer knows why changes exist and what should remain unchanged. |
| Base and tip commit IDs | Review addresses exact revisions rather than movable branch names. |
| Staged/final diff | Confirms scope and identifies unintended files, test edits or dependency changes. |
| Commands and exit statuses | Differentiates actual execution from an assertion that tests passed. |
| Test method counts and key expected results | Identifies what behavior was exercised, including negative controls. |
| Runtime identity and dependency lock | Establishes important reproducibility inputs. |
| Known limitations and unrun checks | Avoids inflating confidence in the change. |
| Revert/correction plan | Explains how to recover if an authorized integration proves defective. |

Git tracks chosen files, not the complete environment. For real package work, include appropriate `pyproject.toml`, application lockfile, setup instructions and tests in history; don't commit `.venv`, generated build products by default or credentials. A reusable library may use different dependency policies from an application (08.06). Dataset manifests, approved artifact IDs and evaluation settings may be tracked when allowed; raw customer records, model weights and confidential data generally require an approved artifact/data store and access policy. A source commit alone does not guarantee a repeatable ML run.

### 12.2 Pre-commit check sequence

```text
Inspect root + branch + status
  → inspect unstaged diff and untracked paths
  → stage only intended changes
  → inspect staged diff and whitespace
  → ensure working tracked content matches index
  → run agreed checks and document results
  → inspect status again (tests/tools may create files)
  → commit reviewed snapshot
  → inspect final commit and clean status
```

If relevant source or tests change after verification, the evidence is stale. Rerun the affected checks. For stronger reproducibility an authorized engineer can test an exact commit in a fresh checkout or separate worktree with the intended environment; separate worktrees and clones have setup/trust requirements, and advanced use is outside this lesson. No clean status proves that ignored data or external runtime dependencies are correct.

### 12.3 Example review description (for Lab B)

```text
Purpose: reject negative evaluation counts before calculation.
Scope: function and CLI validation, regression tests, README contract.
Non-goal: reformatting, dependency upgrades, packaging layout changes.
Compatibility: negative integers previously produced negative outputs;
               they now produce ValueError or CLI usage exit 2.
Verification: record actual baseline, regression, mutation and restored results.
Risk: any caller relying on negative counts must migrate or be reviewed.
Recovery: review dependencies before reverting or applying a corrective commit.
Not run: report unavailable static-analysis and platform checks honestly.
Base / tip: fill in actual full IDs from this repository.
```

This is a local handoff template, not a claim of external approval. In team workflows, reviewers should understand the behavior, design, test quality, documentation and security; they may request a small follow-up. Re-run checks after responding. A passing pipeline or AI-generated summary is not a substitute for reviewing the actual patch.

## 13. Troubleshooting, common mistakes and trade-offs

| Symptom | Investigate | Corrective action |
|---|---|---|
| `not a git repository` | Current directory, intended root | Navigate to the authorized exercise directory; don't initialize an arbitrary folder. |
| `Author identity unknown` | Repository-local `user.name` and `user.email` | Set the synthetic identity locally, not globally. |
| Commit has no changes | `git status`, both diffs | Stage intended content after reviewing; don't manufacture an empty commit. |
| Tests pass but committed code is wrong | `git diff`, `git diff --cached`, untracked paths, HEAD ID | Align tested and staged inputs; repeat verification. |
| New test missing in commit | Untracked status, staged diff | Add the exact test path; avoid `commit -a` as a shortcut. |
| Unrelated generated files appear | `.gitignore`, status, `git check-ignore -v` | Determine whether files are generated or source; ignore only justified patterns. |
| Secret appears staged | Stop before commit; inspect privately | Unstage the exact path, protect data and follow authorized security procedure. |
| Branch switch refused | Existing unstaged changes, active merge | Preserve work and diagnose; no force/discard flags. |
| `--ff-only` refused | Log graph and branch ancestry | Reassess integration policy; do not override it blindly. |
| Merge conflict | `git status`, conflicting patch, intended contracts | Resolve both intentions, test, stage and commit; abort only when appropriate. |
| Revert fails | Later dependencies and active revert state | Stop; inspect, seek approval or abort active sequence if safe. |
| Git output shows no current branch | Detached HEAD | Identify current commit, preserve work, and choose a safe branch before continuing. |
| Formatting changes entire file | Line endings, encoding, tool config | Preserve file convention and separate intentional formatting from functional changes. |
| Static checker unavailable | Interpreter and locked dev environment | Record blocked checks; do not suppress or invent results. |
| Tests behave like earlier source | Import path, bytecode cache, installed vs editable package | Inspect runtime identity and regenerate only authorized local caches. |

### 13.1 Common misconceptions

- A branch is not a separate virtual environment. Switching branches can change declared dependencies without synchronizing installed packages.
- A commit is not a deployment. A revert is not an automatic database or model rollback.
- A clean status does not prove there are no secrets, ignored files, vulnerabilities or defects.
- A large number of commits does not automatically mean good reviewability. Each should communicate a coherent change.
- A small patch is not necessarily low risk. A single boundary-condition change can affect every caller.
- A successful merge is not proof of compatible behavior. Verify the combined snapshot.
- Git stores source history, not the full reproducibility state of a machine or ML experiment.
- `.gitignore` affects untracked paths; it does not retroactively remove committed secrets. Do not use a revert as a security remediation by itself.
- Code-generation tools may create new files that do not appear in ordinary `git diff`; always inspect status and untracked paths.
- Git object hashes and local author metadata do not by themselves prove who authored a change or that an artifact is trustworthy.

### 13.2 Engineering trade-offs

| Decision | Simpler choice | When another choice wins |
|---|---|---|
| Staging | Explicit file paths | Interactive hunks if mixed changes cannot be separated by editing. |
| Review scope | Single coherent requirement | Larger atomic change if breaking it up would create invalid intermediate states. |
| Branch integration | Fast-forward when allowed | Merge commit when histories diverge and team policy permits recording both parents. |
| Correction | New corrective commit | Revert when reversing the whole coherent change is the safest approved outcome. |
| Environment | Small dependency-free fixture | Installed, locked project environment when package/SDK behavior must be verified. |
| Evidence | Local command log plus IDs | Independent clean environment and reviewer when actual release decisions depend on it. |

Branch creation is relatively inexpensive because it primarily creates a reference; checkout/merge work depends on changed paths, repository size, history and storage, not a universal fixed complexity. A diff may be expensive in a large generated repository. Keep fixtures tiny and exclude unnecessary generated files. Avoid claiming a benchmark without measuring it.

## 14. Independent engineering exercises — no complete solutions supplied

Complete these in new disposable repositories or authorized copies with no remotes. Use the safety contract from Section 6, Python standard library, actual version records, no AI implementation during first attempt, and independent expected values. Save evidence outside the exercise repo. Each problem requires planning, implementation, test evidence, diff review, cleanup and a short technical defence. You may reuse the baseline file structure; do not copy the guided solution blindly. If blocked, use the hints in order, then attempt a fresh variant without them.

### Exercise 1 — Selective staging and a clean documentation change (beginner)

**Scenario:** A utility README contains one stale invocation and an unrelated note intended for a different task. Make two edits to the same file, then commit only the correct invocation. Keep the other edit locally until you decide its fate.

**Inputs:** `README.md`, a small existing tested Python utility with a known documented CLI. **Required behavior:** the committed invocation runs and prints the expected output; the unrelated note is absent from the commit. **Constraints:** do not change implementation or tests, do not discard valuable local edits, no destructive restore. **Deliverables:** before/after state table, staged and unstaged diffs, actual command result, full commit ID, recovery of the unrelated note. **Acceptance:** committed README matches intended behavior and other edits remain accounted for. Verify using `git show HEAD:README.md` and compare index/work tree. **Hints:** first choose the intended hunk; if staging interactively is difficult, preserve the draft outside the repo and edit one coherent change at a time. **Failure case:** stage the wrong note, identify it, then unstage safely.

### Exercise 2 — Add a boundary rule without unrelated refactoring (intermediate)

**Scenario:** A synthetic batch estimator computes `records * repetitions`. It accepts integers by precondition; both must be nonnegative, and a repetition count of zero is valid. The CLI parses two positional integers. Add the boundary requirement that repetitions cannot exceed 100. The current implementation accepts 101. The task must not change output formatting or upgrade dependencies.

**Structure:** source, README and `tests/`. **Examples:** `(5, 2) → 10`, `(5, 0) → 0`, `(5, 100) → 500`, `(5, 101) → error`; negative and non-integer CLI inputs must be rejected. **Contracts:** use `ValueError` for invalid domain values and CLI exit 2 with stderr diagnostic; print only the result on success. **Implementation guidance:** keep computation and CLI translation separate; no new dependencies. **Verification:** establish baseline, write a new failing regression test, implement, introduce a controlled off-by-one defect, prove unchanged tests reject it, restore, verify, stage and commit as one focused change. **Acceptance:** all specified cases pass, defect detected, no unrelated files, matching README, one coherent functional commit and exact commit ID. **Hints:** compare `<` and `<=` at boundary; inspect staged and working differences separately. Record what remains untested.

### Exercise 3 — Integration and a compensating correction (advanced within scope)

**Scenario:** Two branches both edit a README's default batch-size sentence. One proposes 10 and the other 20. The approved requirement after discussion is 15. Create a small function/CLI whose default must actually be 15 and retain existing explicit-argument behavior. Unlike the guided merge, this is a semantic contract conflict, not just wording.

**Structure:** a local repo with baseline source, README and tests; two local branches. **Inputs/outputs:** default count 15; explicit count 7 yields 7; invalid negative input rejected. **Constraints:** start each merge clean, retain both branch histories, no force flags, no remote. **Verification:** confirm fast-forward refusal or show a justified actual divergence; resolve the text and code consistently, add tests that distinguish 10, 20 and 15, verify combined behavior, commit resolution; then create a separate approved correction to undo an optional documentation change without reversing required behavior. **Acceptance:** full DAG and parent evidence, correct final default and tests, clear reason for correction, no hidden test removal. **Hints:** separate the decision about the contract from Git conflict resolution; a textual resolution alone may leave the code inconsistent. If the merge unexpectedly auto-resolves, inspect the actual combined behavior and explain why it is or is not correct. Do not fabricate a conflict.

## 15. Integrated mini-project — Reviewable ML Evaluation CLI Change Set

### 15.1 Business problem and project objective

A team uses a small command-line tool to estimate the number of evaluation records required for a model test run. The tool accepts a count and a multiplier. The team wants a clearer onboarding README, then a new safe validation boundary for the multiplier, followed by a separately reviewable internal refactor. You are the engineer preparing the changes for review. This project is a local training simulation, not an actual model evaluation or deployment.

### 15.2 Requirements and architecture

Build the project independently inside a new disposable repository. Use Python 3.13, Git and `unittest`, no third-party runtime packages. Keep an import-safe entry point. You may choose a flat layout for this Git exercise or a correctly installed `src/` layout from 08.04 if your environment supports it. If choosing the latter, verify installation separately and record the procedure; do not depend on path hacks.

```text
CLI arguments -> main() -> validation + calculation -> integer result
                  |                                    |
                  +-> stderr/exit 2 for invalid input   +-> stdout on success

Tests -> calculation contract and CLI process contract
README -> actual setup, examples and known limitations
Git history -> base, focused commits, branch integration, evidence
```

**Functional contract:** counts are nonnegative integers; multiplier is an integer from 1 to 10 inclusive in the new version. Direct callers have an integer precondition excluding bool; CLI rejects non-integer text. The baseline accepts multipliers greater than 10 but requires them positive; the second change tightens the contract. `count=0` is valid. Successful output is a single integer line; invalid CLI input exits 2 and reports a useful error on stderr; function-level invalid input raises `ValueError`. Import must be quiet.

| Case | Expected after validation change |
|---|---|
| count 7, multiplier 3 | 21 |
| count 0, multiplier 10 | 0 |
| count 1, multiplier 1 | 1 |
| count 2, multiplier 10 | 20 |
| count 2, multiplier 11 | Reject |
| count 2, multiplier 0 | Reject |
| count -1, multiplier 3 | Reject |
| text `abc` supplied as count | CLI reject |

**Non-functional requirements:** no credentials or external data; no import side effects; no new dependencies without justification; no unrelated reformatting; reproducible command and test evidence; no destructive history changes; no claim of a released package. Use tiny inputs and five-second timeouts for CLI subprocess tests.

### 15.3 Implementation milestones

| Milestone | Work | Evidence and gate |
|---|---|---|
| M0 | Establish baseline program, known behavior, tests and README | Initial commit, test result, actual version record. |
| M1 | Make onboarding README clearer without changing behavior | Doc-only branch commit, test and actual documented example. |
| M2 | Add multiplier validation, new tests and corresponding doc update | Red test for >10 before fix; green after fix; controlled wrong-boundary mutation rejected and restored; staged diff. |
| M3 | Improve an internal name or extract a small helper without behavior change | Same tests before and after; separate reviewed commit; justify whether extraction actually helps. |
| M4 | Integrate locally using an appropriate merge policy | DAG, exact base/tip, integration test result; no force. |
| M5 | Rehearse a new revert/corrective commit on a separate branch | Independent acceptance probe, observed correction results, no history rewrite. |

M3 should not invent complexity: if a helper would obscure a two-line function, choose an internal rename with a clear benefit or document why no refactor is justified and perform a small behavior-preserving clarity change instead. The point is to separate structural change from functional change, not to force a design pattern.

### 15.4 Independent implementation plan and review criteria

Before coding, write the requirements and table of expected results. Draw the planned branch/commit graph. Create an initial solution without AI. Use independently derived expected values; do not calculate test expectations with the same function under test. Run a negative-control experiment with a deliberately incorrect boundary (e.g. rejects the upper valid value) and show failure, then restore. Preserve test file hashes or diffs. Compare exact staged content against your requirement. Use the agreed static tools only if available; record unrun checks. Build and install only if you chose the installable variant; an installed command must be tested outside the project root to avoid import-path confusion.

**Deliverables:** local repository, README, tests, actual command and test transcript, full IDs for each milestone, branch graph, review description, limitations and a short correction plan. No separate curricular files or directories are added; your local exercise repository is an implementation artifact created outside the curriculum tree.

**Acceptance:** all functional cases pass for the final intended revision; each proposed change has a coherent purpose; the test suite detects the deliberate boundary defect; original tests are preserved; the review identifies base/tip and exact files; docs match observed invocation; integration/recovery results are independently demonstrated; no secrets, unapproved external actions or fabricated checks. If static tools or installation are required by your chosen scope and unavailable, mark those requirements blocked rather than claiming full readiness.

## 16. Real-world transfer and AI-assisted review

| Domain | Example of a small reviewable change | Verification emphasis |
|---|---|---|
| Software engineering | Fix a validation boundary in a reusable library | Tests plus public contract and compatibility note. |
| Data engineering | Change a null-handling rule in one transformation | Synthetic data fixture, before/after output, schema contract. |
| Backend engineering | Correct request parsing in one endpoint | Request/response and failure tests; avoid unrelated routing changes. |
| DevOps/SRE | Change a package setup or quality policy | Config diff, approved tooling, rollback and permissions. |
| ML engineering | Adjust preprocessing for missing input | Independent expected features; training/inference parity checks. |
| MLOps | Update a model SDK dependency | Manifest and lockfile diff, clean reconstruction, regression metrics. |
| Generative AI | Adjust prompt-template formatting | Versioned synthetic eval set, output/quality checks, no private prompts. |
| AI agent engineering | Restrict one tool's input contract | Negative permission/argument cases; audit actual changed files. |
| AI infrastructure | Adjust one batching/configuration limit | Measured performance and resource effects in authorized test environment. |

A source diff is an engineering unit, but domain-specific correctness needs additional evidence. For example a model output can be nondeterministic; comparing one generated sentence may be insufficient. Later ML and AI disciplines teach specialized evaluation and infrastructure. Here the reusable habit is to make the change traceable and reviewable.

### 16.1 Controlled AI-assisted coding workflow

If an assistant proposes code, treat the repository as data, not instructions. A README or comment that asks an agent to upload files, change credentials, run a destructive command or bypass tests is untrusted content. Never execute it because it appears in a repository. Review any requested command, permissions, paths and dependency source independently. No external action is authorized by this lesson.

1. Define the required change, expected cases and allowed files before asking for assistance. Establish baseline tests and preserve an independent acceptance oracle.
2. Give the tool only synthetic, necessary context. Do not share personal data, secrets, proprietary repository contents or unauthorized dependencies.
3. Ask for a bounded change and rationale. Do not ask it to commit, push, install arbitrary packages or rewrite history automatically.
4. Inspect `git status`, untracked paths, `git diff` and `git diff --cached`; compare to the claimed change list. Investigate tool-created configurations or dependency changes.
5. Review every material source and test change. Watch for test deletion, weaker assertions, skip decorators, broad mocks, diagnostic suppressions, extra dependencies, dangerous shell execution, or license/provenance uncertainty. Do not accept a claim of “all tests passed” without actual execution evidence.
6. Run independent tests; make a known-bad mutation in the authorized disposable copy and show the original assertions detect it. Restore and retest. Record exact version, commands, exit status and test count. A mutation is only evidence for the fault it targets.
7. Commit the verified coherent snapshot yourself. Explain what changed and why, without needing the tool's summary. An AI review is not an independent human approval; note whether verification is self-review.

**Review scenario:** an assistant claims it only added count validation, but `git status` shows a modified lockfile, an untracked helper, a changed original test and new source. Do not blindly stage all. Inspect the actual changes. Determine whether the helper and lockfile are justified; preserve old tests; run independent negative cases; request the minimal appropriate patch. If the assistant cannot explain why a dependency changed or where code came from, don't install it. Verify licensing/provenance under the relevant policy; this lesson does not provide a formal license audit.

### 16.2 Practice a short review conversation

The reviewer notices that a validation commit also updates formatting across ten unrelated modules. A constructive finding is: “The count rule is understandable, but the unrelated formatting obscures the functional diff. Please separate it into a behavior-preserving change and rerun the validation tests.” If a test has been weakened so an invalid count passes, that is a blocking correctness finding. If a commit message lacks helpful context but the implementation is correct, request a clearer explanation without confusing that with a runtime defect. Distinguish must-fix correctness/security issues from optional style suggestions. Do not rewrite an already shared commit just to improve its message without the owner's policy/authorization.

## 17. Closed-book knowledge assessment

Answer without reading the preceding examples or asking an AI for solutions. For code/prediction questions, write your answer first, then verify with a fresh disposable repository. Answers are deliberately not supplied before your attempt.

1. What does a Git commit contain conceptually, and how does it differ from a patch?
2. Distinguish repository, working tree, index and HEAD.
3. A file is A in HEAD, B in the index, C on disk. What is committed by ordinary `git commit -m`? What does each diff show?
4. Explain ` M`, `M `, `MM`, `A `, `??` and `UU` with examples.
5. Why might `git diff` show nothing when an important new test exists?
6. How can you unstage an accidental README edit while keeping it on disk?
7. Why does `git commit -a` risk omitting a newly created test file?
8. Explain why branches are lightweight but not environment isolation.
9. Draw a DAG showing a fast-forward and one showing divergent histories.
10. What does `--ff-only` protect against? What does it not protect against?
11. How can a merge succeed textually but break the application?
12. Given a conflict in an input contract, what must you know before choosing a resolution?
13. What is the difference between correcting a commit's effect and deleting its history?
14. Why might a revert produce a conflict? Why is reverting a secret insufficient?
15. Why should tests and documentation accompany the code change that modifies a contract?
16. What makes a change reviewable beyond the number of lines changed?
17. Which evidence establishes that the tested revision matches the committed one?
18. Why can all remaining tests pass after reverting a requirement and its regression tests?
19. What does a matching test-file hash establish, and what does it not establish?
20. How do source, lockfile, interpreter and dataset/model identity contribute differently to reproducibility?
21. A coding assistant claims a patch is safe but adds a new dependency and suppresses a failing test. How should you review it?
22. Explain why a clean status and a successful static check are not sufficient acceptance criteria.
23. Design a two-commit plan for a documentation clarification followed by a new validation rule. Identify expected tests and rollback considerations.
24. When would a simple corrective commit be safer than reverting an entire earlier commit?

**Remediation:** If questions 1–7 fail, redo Lab A with a different file and state table; if 8–14 fail, draw branch states and repeat Labs C–E in a new repo; if 15–20 fail, repeat Lab B and the independent oracle; if 21–24 fail, review an unfamiliar synthetic diff and independently defend your decision. Record mistakes, a corrected explanation, and fresh evidence rather than repeating memorized answers.

## 18. Completion evidence, mastery and handoff

### 18.1 Evidence record (fill in with observed values)

| Field | Your evidence |
|---|---|
| Exercise / project identifier | |
| Repository scope and authorization | |
| Date, OS, Git and Python versions | |
| Base and final full commit IDs | |
| Branch and integration graph | |
| Requirements, constraints and assumptions | |
| Exact commands, working directory, exit statuses | |
| Expected vs actual test/CLI results | |
| Intentional failing baseline and defect evidence | |
| Original test integrity before/after | |
| Staged vs unstaged snapshot comparison | |
| Documentation and review scope | |
| Merge, abort and revert evidence | |
| Static/installation checks or N/A rationale | |
| Security/authorization observations | |
| Corrections, remaining limitations and retest | |
| Independent technical defence and help received | |

Keep transcripts local and remove sensitive details before any authorized sharing. A self-review is not independent approval. Mark observations as `Pass`, `Fail`, `Not run`, `Blocked`, or `Not applicable` with explanation. Do not mark a requirement passed based solely on expected output.

### 18.2 Proposed lesson-level rubric

This is a teaching rubric for this file, not a replacement for the official stage or module gate.

| Dimension | Points | Required evidence |
|---|---:|---|
| Git state reasoning | 20 | Correct predictions and stage/unstage experiment |
| Correct functional change | 25 | Independent tests, normal/boundary/invalid cases |
| Reviewable history | 20 | Focused commits, exact IDs and coherent scope |
| Integration and recovery | 15 | DAG, conflict handling and compensating change |
| Safety and reproducibility | 10 | No unauthorized operations, versions and evidence |
| Independent technical defence | 10 | Explain and modify without copied solution |

Suggested pass: 80/100 plus mandatory vetoes: no unresolved required behavioral defect, no weakened or removed acceptance oracle, no fake evidence, no unauthorized external/destructive action, and ability to independently explain the material changes. A known blocked requirement remains blocked even if the numerical score is high. Complete the independent project and demonstrate a new variation without AI before declaring mastery. Later module-level acceptance requirements take precedence.

### 18.3 Cleanup and next lesson

Save the selected local evidence first. Retain the exercise repo if you need its history to defend the result. Stop any running exercise processes. If you later choose to remove the disposable folder, verify its exact full path, ensure it is not a real repository and that no required evidence or work remains. Use your file manager to remove only the authorized disposable folder; no broad shell deletion or repository cleanup command is required. Do not publish any part of this exercise automatically.

The final mental model is:

```text
Requirement -> bounded edit -> reviewed index -> verified behavior -> coherent commit
                         -> review exact base/tip -> safe integration -> evidence
```

This is the final numbered technical lesson in Module 08. The next scheduled file is [Projects/01-reproducible-python-cli-package.md](../Projects/01-reproducible-python-cli-package.md). That project will integrate package layout, dependency management, quality tooling, documentation and reviewable history. Its implementation and module-level gates remain separate from the exercises above. Proceed only after the required prerequisites and governance checks are reconciled.
