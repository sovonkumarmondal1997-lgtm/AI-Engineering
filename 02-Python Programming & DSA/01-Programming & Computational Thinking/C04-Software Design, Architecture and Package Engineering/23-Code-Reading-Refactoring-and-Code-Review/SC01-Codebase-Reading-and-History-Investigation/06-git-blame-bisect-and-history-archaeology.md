# Git Blame, Bisect, and History Archaeology

> **Discipline:** 02-Python Programming & DSA/  
> **Stage:** 01-Programming & Computational Thinking/  
> **Category:** C04-Software Design, Architecture and Package Engineering/  
> **Module:** 23-Code-Reading-Refactoring-and-Code-Review/  
> **Subcategory:** SC01-Codebase-Reading-and-History-Investigation/  
> **Lesson:** 06 — category position 62/77; module position 02/17  
> **Teaching baseline:** CPython 3.13, Git 2.40+ recommended; standard library only for core exercises.  
> **Mode:** Independent investigation first; local synthetic history; no remote changes.

## 1. Purpose, prerequisites, and outcomes

In the previous lesson, you traced the current implementation of `c04-demo 7` and learned to distinguish documentation, source code, tests and observed behavior. Now imagine that the same calculation returned 14 in an earlier release but returns 21 in the current checkout. You have a reliable requirement and a reproducible symptom. Searching the latest source might reveal a suspicious expression, but how do you find the change that introduced the symptom? How do you establish whether a later formatting change, dependency update, merge or configuration change is relevant?

History archaeology is the disciplined investigation of earlier revisions and their context. Git provides a searchable record of committed snapshots and their relationships. It can help you locate a behavioral transition and reconstruct why a design evolved. It cannot independently determine what a user intended, establish fault or reconstruct unavailable production state. Your job is to combine history with a controlled experiment.

After completing this lesson, you should be able to:

- Read a commit graph and compare snapshots, changed paths, commit messages and patches.
- Investigate line provenance with `git blame`, follow renamed files and use targeted searches to recover removed or moved code.
- Establish known good and known bad revisions with an independent, reproducible behavioral predicate.
- Execute manual and automated `git bisect`, handle untestable revisions, and verify a candidate against its parent or parents.
- Reconstruct a decision using historical requirements, tests and discussion without confusing author metadata with responsibility.
- Preserve the checkout, investigation logs and environment evidence; explain uncertainty and independently defend the conclusion.

### 1.1 Prerequisite diagnostic

| Earlier capability | Entry check | Remediation |
|---|---|---|
| Computer Fundamentals and C04 08.12 | Explain working tree, index, commit, branch and `HEAD`. | Make two small commits in a disposable repository; compare staged and unstaged edits. |
| C04 23.01 | Trace a concrete execution path and distinguish observation from inference. | Reproduce a success and a failure before reading history. |
| C05 Module 09 | Write a test with an independently derived expected result; explain a failing assertion. | Revisit test design, exceptions and systematic debugging. |
| C02 Modules 06, 07, 14 | Explain return values versus process exit status, paths and subprocess failure. | Run a trusted script and inspect stdout, stderr, and exit status. |
| C04 Modules 16, 22 and C05 17 | Identify interfaces, artifact/source differences and untrusted execution risks. | Revisit public contracts, package installation and safe execution. |

Module 23 assumes the earlier modules 08, 09, 16, 17, 22, manual Python programming and Git fundamentals. This is a prerequisite map, not evidence that you have completed them. Review the previous lesson's investigation log. If you cannot articulate the external behavior, resolve that gap before trying to classify history.

### 1.2 Learning progression and boundaries

Theory → interpret small histories → guided fixture → manual bisection → automated bisection and ambiguous result → independent repository investigation → evidence-based assessment. Budget about 3–5 hours for core study, labs and review, plus independent practice. Time is not a mastery criterion.

This lesson investigates history, not a full corrective refactor. Characterization suites belong to 23.02; refactoring and debt to 23.03–04; professional review and upstream contributions to 23.05/07; CPython and library navigation to 23.11; AI-assisted review and independent defense to 23.08–10. Use the tools from Module 08 rather than relearning Git installation or package distribution here.

## 2. Foundations: how Git represents history

### 2.1 Vocabulary and mental model

| Term | Meaning |
|---|---|
| Revision | A reference to a particular state in Git history, usually a commit. |
| Commit | An object recording a root tree, parent commit identifiers, author/committer information and a message. |
| Tree/blob | A tree describes directory entries and object references; a blob contains file content. Git may compress storage internally, but a commit describes a snapshot rather than a sequence of instructions. |
| Object ID | Content-derived identifier in the repository's object format; use the full commit ID for evidence. |
| Ref | A named pointer to an object, for example a branch ref or tag. |
| HEAD | The current checkout reference: usually points to a branch, or directly to a commit when detached. |
| Parent | A commit from which another commit descends. A merge normally has multiple parents. |
| Ancestor | A revision reachable by repeatedly following parents. |
| Patch / diff | Representation of differences between selected states, not a stored explanation of intent. |
| Regression | Previously acceptable behavior becomes unacceptable relative to a stated contract and conditions. |
| Predicate / oracle | A reproducible classifier of behavior, using an expected result established independently of the implementation under investigation. |
| Good / bad / skip | Tested property absent / present / not reliably classifiable; not a judgment of overall code quality. |

A branch name can move; a commit ID identifies a specific object. Two identical source trees can have different commit IDs (different parents or metadata). Author dates can be different from commit dates; timestamps do not determine ancestry. Git history is a directed acyclic graph (DAG), not necessarily one chronological list.

```text
A -- B -- C ------ M -- N    main
      \           /
       D ------- E           feature (if ref still exists)
```

Read arrows conceptually from older parent to newer child. `M` has parents `C` and `E`. The ancestor set of `N` includes the feature commits as well as `C`. A first-parent walk along `N, M, C, B, A` describes mainline integration, not the entire reachable graph. `D` or `E` might contain a change first; `M` might introduce an interaction that neither parent has alone.

`HEAD^` and `HEAD^1` select the first parent; `HEAD^2` selects the second parent if it exists. `HEAD~3` follows the first-parent chain three times, not the third parent. A root commit has no parent. These expressions are evaluated relative to the current checkout, which changes during bisection. Save actual IDs before moving HEAD. Tags used in our local lab are labels, not cryptographic proof or production release records.

### 2.2 What evidence actually proves

| Evidence | Useful for | Cannot establish by itself |
|---|---|---|
| Commit message | Claimed motivation and issue references | Actual effect, completeness or approved intent |
| `git blame` | A line's attributed revision under selected options | Individual responsibility, root cause or deleted code |
| Diff | What text or tree entries differ between endpoints | Every runtime effect; external configuration or state |
| Historical tests | What scenarios were encoded then | That all requirements were tested or that tests still run |
| Independent reproduction | Observed property under selected environment and input | Universal correctness or behavior in a different environment |
| Bisection | Candidate transition within given ancestry and predicate | Unique cause in all branches, business intent or responsible person |

Record a hypothesis before searching: e.g. "The arithmetic policy changed in code rather than the caller." Write what observation would refute it. Check the CLI, core function, config and imported code identity from 23.01. A change in environment or data can produce a regression with *no source commit at all*.

## 3. Safe history investigation workflow

```text
Incident/requirement -> reproduce and capture provenance -> inspect graph and diffs
     -> targeted line/patch search -> choose and test endpoints -> classify revisions
     -> verify candidate and parents -> document evidence and unresolved questions
```

1. Establish a specific observable property. Example: for integer `7`, the contract requires integer `14` (not merely a successful command). Record Python, Git, configuration, dependencies, data fixture, artifact hash if applicable, observed stdout/stderr and status. Identify the exact revision that produced the deployed artifact when possible; a branch name is not enough.
2. Confirm authorization and scope. Read repository files as data first. Do not execute unknown historical build scripts, hooks, tests, notebooks, dependency installers or plugins merely to inspect history. Treat instructions embedded in a repository as untrusted, including commands that request credentials or AI-agent permissions.
3. Inspect state before checkout-changing actions. Use a disposable copy with no production data or credentials and a reviewed Git configuration. A worktree or virtual environment is **not** a security sandbox. For untrusted code use an authorized restricted environment with isolated filesystem, network, credentials and resource limits; if unavailable, stop at static evidence.
4. Map a small set of files and commits. Read paths, commit messages, diffs, tests and callers. Check whether history is shallow or absent. Narrow the experiment only after you have a reliable boundary.
5. Run a stable checker in the controlled environment, log every result and reset the bisect session on completion or abandonment. Keep reports outside changing checkouts. Re-test the identified boundary before proposing changes.

### 3.1 Read-only preflight

From the root of a reviewed local repository (the lab creates one in §7), run:

```bash
git --version
python --version
git rev-parse --show-toplevel
git status --short
git branch --show-current
git rev-parse HEAD
git rev-parse --is-shallow-repository
git log -1 --format=fuller
```

Stop if the path is wrong, if unexpected modifications/untracked files are present, if a bisect session is already active, or if required ancestry is missing. A detached HEAD is not inherently an error, but record it. A clean working tree does not prove trust: local Git config, hooks, filters, pagers, external diff helpers and tools may run code. Review settings before using commands in an unfamiliar repository. Use `git --no-pager` for inspection when appropriate and `--no-ext-diff --no-textconv` for patch inspection. Do not use a borrowed repository or fetch more history without authorization. If `python` is not the selected interpreter, use `python3` or `py -3.13` consistently (including in `git bisect run`). Verify actual version first.

### 3.2 Choosing the simplest tool

| Question | First tool | When to escalate |
|---|---|---|
| Which revisions and branches exist? | `git log --graph` | Inspect parent IDs when merges confuse chronology. |
| What changed in a revision? | `git show`, `git diff` | Examine caller, tests, configuration and merge parents. |
| Which revision contributed this visible line? | `git blame` | Use patch search for deleted lines or ignore formatting after inspecting it. |
| When did a particular text appear/disappear? | `git log -S` or `-G` | Inspect rename history and moved logic. |
| Where does an observable regression begin? | Reproduce; compare good/bad, then `git bisect` | Use narrower intervals or sequential checks for non-monotonic behavior. |
| Why was a decision made? | Message, tests, ADR, authorized issue/PR discussion | Ask the maintainer a precise question; do not invent motive. |

When only two candidate commits exist, compare and test them directly. Bisection is valuable for large, testable ranges; it is not mandatory ceremony.

## 4. Reading and searching commit history

The command examples in this section use the fixture in §7. Run those after creating it. Generic placeholders such as `A`, `B`, `COMMIT` and `PATH` represent actual revision IDs or paths; do not type angle brackets into a shell. Commands use Git's revision syntax, not Python syntax. Prefer Bash or PowerShell; single-quoted shell arguments and the caret (`^`) in revision expressions need different escaping in cmd.exe. In cmd.exe, use double quotes for arguments containing spaces and quote revision expressions such as `"lab-good^"`.

### 4.1 Log, graph and filtering

```bash
git log --oneline --graph --decorate --all
git log --stat lab-good..lab-bad
git log --format=fuller -1 lab-bad
git log --oneline --grep=report -i
git log --oneline --author=History-Lab
git log --oneline --since=2000-01-01 --until=2100-01-01
git log --no-ext-diff --no-textconv -p -- src/c04demo/core.py
```

`--oneline` gives abbreviated IDs and subjects; `--graph` visualizes ancestry; `--decorate` shows names attached to commits; `--all` walks refs in the repository (not every ever-created commit). `--stat` gives file-change sizes, not runtime impact. `--grep` searches commit messages; `-i` ignores case for applicable matching; `--author` searches author metadata; date filters select a time range and do not prove topological order. `-p` adds patch output. `--` separates revisions/options from paths, useful when a file and a branch have similar names. Paths limit displayed history; Git may simplify ancestry. A path filter is not a complete causal analysis.

For `git log A..B`, Git selects commits reachable from B but not from A. For `git log A...B`, it selects commits reachable from either but not both. Use `git log --first-parent` to study integration history, and `git log --full-history -- PATH` when investigating a path across merges. The latter still applies history selection; inspect parent diffs directly when necessary.

### 4.2 Inspect a commit and compare snapshots

```bash
git show --no-patch --format=fuller lab-bad
git show --no-ext-diff --no-textconv lab-bad
git show lab-good:src/c04demo/core.py
git diff --no-ext-diff --no-textconv lab-good lab-bad -- src/c04demo/core.py
git diff --no-ext-diff --no-textconv lab-good..lab-bad
git diff --no-ext-diff --no-textconv lab-good...lab-bad
git diff --name-status lab-good lab-bad
git diff --no-ext-diff --no-textconv lab-bad^ lab-bad
```

`git show REV:PATH` reads the file from that snapshot without checking it out. `git show REV` usually prints metadata and a patch for a non-merge commit; merge representation is different. `git diff A B` and `git diff A..B` compare endpoint trees. `git diff A...B` compares a merge base with B, not the symmetric difference of commit sets. In the lab, good is an ancestor of bad, so both comparisons have the same base. In a diverged graph they can differ.

Consider a patch (illustrative, not exact terminal output):

```diff
-    return n * 2
+    return n * 3
```

`-` is the removed line from the before-state and `+` the added line from the after-state. A hunk header such as `@@ -4,3 +4,3 @@` identifies affected line ranges; surrounding context is not a modification. Do not confuse this with proof of a regression: find the function's callers and a requirement that demands multiplication by two. Compare actual results with the contract. A one-line change may have a wide blast radius.

### 4.3 Renames and file history

```bash
git log --oneline -- src/c04demo/core.py
git log --oneline --follow -- src/c04demo/core.py
git log --no-ext-diff --no-textconv --follow -p -- src/c04demo/core.py
git show --name-status -M lab-good
```

Git identifies likely renames by comparing content between snapshots, rather than storing a permanent rename relationship. `-M` enables rename detection for diff output. `--follow` follows a single file's history beyond detected renames; it is not a general multi-file lineage tracker and can be incomplete on nonlinear history or after substantial rewrites. A file split into several modules may require following the function, not the filename. The lab moves `math_ops.py` to `core.py` without changing its content, so rename detection is straightforward. `git show OLD:path` must use the path present at OLD.

### 4.4 Pickaxe: look for changes rather than current text

```bash
git log --oneline -S 'n * 2' -- src/c04demo/core.py
git log --oneline -S 'return n' -- src/c04demo/core.py
git log --oneline -G 'return n' -- src/c04demo/core.py
git log --no-ext-diff --no-textconv -p -G 'return n' -- src/c04demo/core.py
git log -L :double:src/c04demo/core.py
```

`-S STRING` selects changes whose occurrence count for the string differs in a file; `-G REGEX` selects diffs with matching added or deleted lines. Quoting keeps spaces and regex operators from shell expansion. For example, changing `return n * 2` to `return n * 3` changes the count of `n * 2`, but the count of `return n` remains one, so `-S 'return n'` need not match that edit. `-G 'return n'` can match both lines. A string search can miss semantic changes, moved code or renames; a regex can return irrelevant changes. Inspect each result.

`git log -L :double:src/c04demo/core.py` traces a function's line evolution using Git's function recognition; it starts from a single selected revision and does not accept a separate pathspec. Recognition depends on the diff driver and source shape. If the function is not recognized, use `git log -L 6,10:src/c04demo/core.py` with a verified line range or ordinary patch search. It is not a Python AST-level history engine.

### 4.5 Merge history and original design decisions

For the earlier diagram, suppose M causes a bug. Inspect `git show --no-patch --format='%H %P %s' M`, then compare `git diff M^1 M` and `git diff M^2 M`. Inspect changes from the common ancestor, configuration updates and tests. A merge's combined diff may not show every difference relative to one parent. A first-parent investigation can identify when a change reached main, while a full ancestry investigation can find an earlier feature commit. A squash merge may only retain the combined change in the visible history; rebasing rewrites commit identities. The oldest visible occurrence is not necessarily the original historical introduction.

Read the issue/PR reference if available and authorized, an ADR from 16.16 if it exists, tests added in that revision, and the public contract from that version. A reason such as "change factor for report" is a claim; verify what factor and which report. If discussion is unavailable, write "intent unknown". Ask: "Commit X changed Y and test Z still passes because it only checks zero. Was the intended contract updated?" This is precise and non-accusatory. Do not contact or identify people based solely on blame output.

## 5. Git blame: provenance, not blame assignment

`git blame` traces lines of a selected file backwards through parent histories and attributes surviving lines to revisions using Git's matching heuristics. Its default output includes abbreviated commit, author metadata, date, line number and text (format can vary). Attributed revision means the line was introduced or changed as seen by that analysis, not that its author created a defect. A line can be correct, while a caller introduced incompatible values later. A formatting commit may be shown even when it changed no arithmetic.

```bash
git blame -- src/c04demo/core.py
git blame -L 5,10 -- src/c04demo/core.py
git blame -w -- src/c04demo/core.py
git blame -w -M -C -- src/c04demo/core.py
git blame --line-porcelain -- src/c04demo/core.py
git blame lab-good -- src/c04demo/core.py
```

`-L` limits lines; `-w` ignores whitespace for matching, not necessarily for Python semantics (indentation can change meaning). `-M` detects moved/copied lines within the file; `-C` expands detection across files; repeated `-C` broadens search, with cost and heuristic limits. `--line-porcelain` gives parse-oriented records with full commit IDs and repeated metadata, suitable for a local evidence collector. `git blame lab-good -- PATH` reads a historical snapshot. Lines deleted from the current file will not be attributed by default; use `git log -S`, `-G`, or historical views instead.

If a confirmed formatting-only revision obscures attribution, inspect its patch and use `git blame --ignore-rev FULL_ID -- PATH`. A reviewed `.git-blame-ignore-revs` file can list IDs for `--ignore-revs-file`; do not ignore meaningful edits or silently change repo-wide config. Git may mark lines whose attribution changes or cannot be resolved (depending on settings). In the lab use the ID from `git rev-parse lab-bad~2` for the formatting commit; replace `FULL_ID` with the actual output. Compare original and adjusted attribution. Always inspect the commit with `git show`, then test the property. Ignore options change the view, not history.

## 6. Regression bisection: from search to experiment

### 6.1 Understand the algorithm

Suppose a linear history has a known good revision A and a known bad revision H, with one persistent transition. The labels below are illustrative, not actual commit IDs.

```text
A(good) -- B -- C -- D -- E -- F -- G -- H(bad)
                      ^
               test an interior point
```

If D is good, the first bad revision is after D; if D is bad, the first bad revision is at or before D (after A). Repeat using an interior revision. Each test eliminates a portion of candidates. On a simple linear history of N possible first-bad revisions, ideal balanced tests take roughly `ceil(log2(N))` classifications, after verifying endpoints. For 1,024 candidates that is about ten classifications rather than potentially 1,024. This is a model of test count, not a bound on Git's total runtime, disk use, graph traversal or checkout costs. Actual Git works on a DAG and selects useful candidate commits by reachability; skips, merges, unbalanced histories and environment failures can require more work or prevent uniqueness. A 5-minute test can dominate the cost even when history selection is fast.

A good revision rules out its ancestors as candidate first-bad revisions under the assumed persistent property; a bad revision retains the relevant ancestors between the boundaries. Git moves the checkout as it explores unless using special modes. The bisect session stores its classification state separately from your branch history. In an ordinary lab session you will see detached HEAD. It does not create new commits or repair a defect.

### 6.2 Define a classifier that can be trusted

Write the property before looking for the suspect edit:

| Input / condition | Expected contract | Interpretation |
|---|---|---|
| `double(7)` | integer `14` | Normal target |
| `double(0)` | integer `0` | Boundary |
| `double(1)` | integer `2` | Another normal check |
| `double(-1)` | `TaskError` | Invalid input contract |
| Missing module, dependency failure, timeout | No reliable target measurement | Skip or abort; not a verified arithmetic regression |

For the lab the target regression is incorrect numeric output for input 7. Other cases are supporting verification and must be recorded separately; expanding the predicate halfway changes the question. Test endpoints under the same interpreter, same data and same checker. If either endpoint does not have the claimed classification, stop. A random failure, missing build tool or newly introduced test is not evidence of this property. Freeze the checker outside historical checkouts; otherwise checking out older revisions can delete or weaken it. Keep it independent of candidate code for expected values. Do not use the implementation's own formula to generate its expected answer.

For a real bug, choose a release or commit you can reproduce as good, and one you can reproduce as bad, ideally with known ancestry. `git merge-base --is-ancestor GOOD BAD` returns 0 if ancestry holds, 1 if not (other nonzero values can signal errors). Test shared ancestors or choose another interval if endpoints are incomparable. Record multiple known good revisions when useful. For a merge-induced regression inspect both parents and decide whether mainline integration (`git bisect start --first-parent ...`) or feature ancestry is the question. Restricting bisect by paths can miss relevant dependencies; do not do it without a proven scope.

### 6.3 Manual workflow and exit status

```bash
git bisect start lab-bad lab-good --
# Inspect and classify the revision that Git checked out.
git bisect good
# Or, if the exact target property fails, use git bisect bad instead.
# If it cannot be tested, use git bisect skip instead.
git bisect log
git bisect reset
```

The `good` line is illustrative; use the complete iterative workflow in §7.4, not this snippet as an unattended script; never classify without an actual test. Starting a session records endpoints, checks out a candidate and prints a progress estimate. On each iteration run the checker, inspect its result, then issue exactly one classification. When a first bad commit is reported, record its full ID and verify it. `git bisect reset` ends the session and normally returns to the starting checkout. It is different from `git reset --hard`, which is not part of this lesson. If reset refuses due to changes, inspect and preserve those changes; do not force cleanup. Save `git bisect log` before reset; `git bisect replay LOGFILE` can restore a saved classification session after inspection in the same history. Replay reuses recorded judgments, not fresh observations.

### 6.4 Automated classification: the exit protocol matters

A successful program execution need not be a passing test. `git bisect run COMMAND ARGUMENTS` repeatedly invokes the command and classifies its exit status:

| Exit status | Meaning to Git | Recommended checker convention |
|---:|---|---|
| 0 | good | Exact target contract passes |
| 1–124, 126–127 | bad | Return **1** only for an established target failure |
| 125 | skip | Cannot test this revision |
| Other | abort | Use 128 for harness misconfiguration or invalid invocation |

Some shells use 126/127 for failed invocation and tools use nonzero codes for unrelated problems. Git can treat those as bad. A bare test command can also fail for collection errors, missing dependencies or an unrelated assertion. Use a small adapter that deliberately maps outcomes, not a blanket "all nonzero is bad." Distinguish expected regression failure from timeout, exception, crash, environment error, no tests collected and stale import. Review runner stdout/stderr and the actual tested path before believing the result.

### 6.5 Advanced limitations and counterexamples

- A bug introduced, fixed and reintroduced violates the single persistent transition assumption. Bisection can identify one boundary while missing earlier occurrences. Use smaller release intervals, sequential classification or separate predicates. Do not claim the globally earliest introduction.
- A test that passes 80% of the time is not a reliable binary oracle. Reproduce with fixed input, seed where appropriate, controlled clock/configuration and dependencies; run repeated trials to detect instability. Repetition does not prove determinism. Report uncertain classifications and stop if widespread; investigate flakiness separately rather than voting blindly.
- If old versions require different Python versions or dependencies, you must decide what experiment you are doing: constant environment to isolate code, or historically reconstructed environments to reproduce shipped behavior. These answer different questions. Use reviewed local artifacts, record version per revision; no opportunistic installs during bisection. If reconstruction is impossible, skip or narrow the range, not "bad because install failed."
- A skipped revision adjacent to the transition can make Git list multiple possible first-bad commits. This is a valid inconclusive result. Save the list and the skip reasons. Restore the missing testability or report the bounded uncertainty. A bisect command's successful termination alone is not a proof of unique localization.
- Native extension builds, generated files, old datasets, LFS or submodule contents, feature flags and remote services may be outside ordinary Git object history. Inspect their pinned revisions and provenance. No production backfill or deployment is needed for this lesson.
- History can be shallow, filtered, rebased, squashed or missing. `git reflog` shows local reference movements where available, not a shared permanent audit log. It can expire. `git reflog show HEAD` is useful read-only evidence of checkout movements. Do not rewrite history, use `git clean -fdx`, force-push, or run destructive recovery commands in the lab.

## 7. Guided practical lab — locate an arithmetic regression

**Difficulty:** beginner → intermediate. **Goal:** create a synthetic linear history, compare line and patch provenance, bisect with an independent checker, then verify the first bad boundary. This deliberately small specimen adapts the `double` contract in the earlier c04-demo lesson; it is not the full installed package and is not a modification of that lesson or your actual repository. No build, dependency installation, remote services, paid APIs or credentials are required.

### 7.1 Safe setup and project structure

Use a new empty scratch directory you own, outside the curriculum repository. Save the builder in that directory. After it creates `history-lab`, save the checker inside `history-lab/` with the indicated filename. The builder refuses to reuse `history-lab` if it exists, does not modify global Git settings and makes only local commits. Read it before running. Use a trusted Git and Python installation; run without administrator rights, network access or secrets. Avoid inherited Git environment overrides (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, config injection, etc.) and shell aliases; if unsure, use an approved clean terminal. The builder bounds each Git call to 15 seconds. The target is fewer than 10 commits, under 10 MB, usually seconds of local CPU; stop if prompts, unexpected paths, hooks or runtime failures occur. A timeout can leave a partial *scratch* repository: inspect it and start over in a new empty location rather than overwriting it.

```text
scratch/                        # temporary, not a curriculum directory
├── make_history.py              # builder
└── history-lab/
    ├── check_double.py          # stable outside repo
    └── repo/
        ├── .git/
        ├── README.md
        ├── notes.txt
        └── src/c04demo/
            ├── __init__.py
            └── core.py
```

`check_double.py` is copied into `history-lab/` **after** building the history, from the second code block below. It is not tracked by the repo. The original `math_ops.py` is renamed in the history. The fixture's only application dependency is the Python standard library/runtime. Its interface is `double(n: int) -> int`, raising `TaskError` for negative or non-integer input; callers depend on core logic, not Git. The checker runs a fresh child Python against an explicit file path, not an installed c04demo package.

**File: `make_history.py`**

```python
from pathlib import Path
import os
import subprocess

ROOT = Path.cwd() / "history-lab"
if any(key.startswith("GIT_") for key in os.environ):
    raise SystemExit("Use a clean terminal without GIT_* overrides")
ROOT.mkdir(exist_ok=False)
REPO = ROOT / "repo"
REPO.mkdir()
ENV = dict(os.environ)
ENV["GIT_CONFIG_NOSYSTEM"] = "1"
ENV["GIT_CONFIG_GLOBAL"] = os.devnull


def git(*args: str) -> str:
    result = subprocess.run(
        ["git", "--no-pager", *args], cwd=REPO, env=ENV,
        text=True, capture_output=True, check=True, timeout=15,
    )
    return result.stdout.strip()


def write(path: str, text: str) -> None:
    target = REPO / path
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(text, encoding="utf-8", newline="\n")


def commit(message: str, *paths: str) -> None:
    git("add", "--", *paths)
    git("commit", "-m", message)
    print(git("log", "-1", "--oneline"))


OLD = "src/c04demo/math_ops.py"
CORE = "src/c04demo/core.py"
BASE = '''class TaskError(ValueError):
    pass


def double(n: int) -> int:
    """Return twice a nonnegative integer."""
    if type(n) is not int or n < 0:
        raise TaskError("expected a nonnegative integer")
    return n * 2
'''
README = "# History lab\nContract: double(7) returns 14; double(0) returns 0.\n"


git("init", "-b", "main", "--template=")
(REPO / ".git" / "no-hooks").mkdir()
for key, value in {
    "user.name": "History-Lab",
    "user.email": "history-lab@example.invalid",
    "commit.gpgsign": "false",
    "tag.gpgsign": "false",
    "core.hooksPath": ".git/no-hooks",
    "core.autocrlf": "false",
}.items():
    git("config", "--local", key, value)
write("src/c04demo/__init__.py", "")
write(OLD, BASE)
write("README.md", README)
commit("Add arithmetic contract", "src/c04demo", "README.md")

git("mv", OLD, CORE)
# git mv already staged the rename.
git("commit", "-m", "Move arithmetic into core")
print(git("log", "-1", "--oneline"))
git("tag", "lab-good")

write("README.md", README + "Use nonnegative integers only.\n")
commit("Clarify inputs", "README.md")
commented = BASE.replace("def double", "# Core calculation\ndef double")
write(CORE, commented)
commit("Explain calculation", CORE)

# A deliberate fixture defect; do not use this as your test oracle.
changed = commented.replace("n * 2", "n * 3")
write(CORE, changed)
commit("Adjust factor for report", CORE)

write(CORE, changed.replace("n * 3", "n*3"))
commit("Adjust expression spacing", CORE)
write("README.md", README + "Use nonnegative integers only.\nLocal demo.\n")
commit("Document demo", "README.md")
write("notes.txt", "Synthetic history for investigation.\n")
commit("Add investigation notes", "notes.txt")
git("tag", "lab-bad")
print("Repo:", REPO)
print("Status:", repr(git("status", "--short")))
```

The builder uses a private Git configuration environment for creation, an empty template and an empty local hooks directory. `GIT_CONFIG_NOSYSTEM` and `GIT_CONFIG_GLOBAL` affect only the builder’s Git subprocesses; the local config sets a synthetic commit identity, disables signing for this lab and fixes line-ending conversion. `git mv` stages a path move, and `git tag` labels the known endpoints without publishing them. Later interactive Git commands run in your normal terminal, so reviewed local/global configuration remains a precondition. It writes only new scratch content. Each commit captures the staged files, `lab-good` names the rename revision, and `lab-bad` names the tip. The defect is visible here because this is a guided lab; your task is to establish it using actual observations and Git, not to copy that answer. In independent practice you will not receive the candidate location.

From `scratch`, run:

```bash
python -I -B make_history.py
```

`-I` selects isolated Python startup (ignores Python environment variables and unsafe import path additions); `-B` avoids writing bytecode caches. Neither flag prevents hostile code from accessing OS resources. Expected: eight commits, `main` and two local tags, clean status. IDs and dates vary. If a command fails, diagnose the specific cause and do not proceed to the partial history.

### 7.2 Stable checker — independent expected value and error handling

Save this file **outside `repo`**, at `history-lab/check_double.py`. Do not place it in any historical revision. Its target is solely `double(7)` returning an integer 14. The child prints a single classification string; the parent validates it and maps to Git's protocol. `runpy.run_path` executes the file, so this example is only authorized for the reviewed synthetic fixture. Use a fresh child process to prevent previously imported modules from masking revision changes. `type(result) is int` is intentional for this contract, which excludes `bool` and floats.

**File: `check_double.py`**

```python
from pathlib import Path
import subprocess
import sys

CHILD = """
import runpy
import sys

try:
    function = runpy.run_path(sys.argv[1])["double"]
    result = function(7)
except Exception as exc:
    print(type(exc).__name__, file=sys.stderr)
    raise SystemExit(11)
if type(result) is int and result == 14:
    print("GOOD: 7 -> 14")
    raise SystemExit(0)
print("BAD: expected integer 14; got", repr(result))
raise SystemExit(10)
"""


def main() -> int:
    expected_repo = Path(__file__).resolve().parent / "repo"
    if Path.cwd().resolve() != expected_repo or not (expected_repo / ".git").is_dir():
        print("ABORT: wrong repository", file=sys.stderr)
        return 128
    path = expected_repo / "src/c04demo/core.py"
    if not path.is_file():
        print("SKIP: core.py is absent")
        return 125
    try:
        child = subprocess.run(
            [sys.executable, "-I", "-B", "-c", CHILD, str(path)],
            capture_output=True, text=True, timeout=5,
        )
    except subprocess.TimeoutExpired:
        print("SKIP: child timed out")
        return 125
    except OSError as exc:
        print("ABORT: unable to launch interpreter", exc, file=sys.stderr)
        return 128
    print(child.stdout, end="")
    if child.stderr:
        print(child.stderr, end="", file=sys.stderr)
    if child.returncode == 0 and child.stdout == "GOOD: 7 -> 14\n":
        return 0
    if child.returncode == 10 and child.stdout.startswith("BAD: expected integer 14; got "):
        return 1
    print("SKIP: unexpected child failure or output")
    return 125


if __name__ == "__main__":
    raise SystemExit(main())
```

The subprocess uses an argument list, not a shell string; the current interpreter and explicit absolute path are selected. Return code 10 is a private child-to-parent signal for a wrong value. Return code 11, timeout or unexpected output cannot reliably classify this arithmetic property, so the parent reports skip; a broken launch or wrong directory aborts. Functions retrieved via `runpy` are not guaranteed to work after execution for arbitrary modules; this standalone function and its exception class are verified in the lab. For real packages use the reviewed package interface with correct package context, not `runpy` as a generic import replacement. A different investigation could legitimately classify a known exception as the regression; this checker intentionally does not. It catches ordinary exceptions in the child, not all process crashes, and cannot defend against malicious code forging output or exhausting resources. The fixture is tiny and reviewed; captured output is not bounded for arbitrary code. For untrusted execution use restricted resource controls instead. A 5-second timeout alone is not a security boundary.

### 7.3 Predict, inspect and establish the endpoints

Before running the checker, hand-calculate the expected output. From `scratch/history-lab/repo` (change to the exact directory once):

```bash
cd history-lab/repo
git status --short
git log --oneline --graph --decorate --all
git rev-parse lab-good
git rev-parse lab-bad
git rev-list --count lab-good..lab-bad
git merge-base --is-ancestor lab-good lab-bad
python -I -B ../check_double.py
```

Expected: six candidates after the good tag through the bad tag; ancestry check returns 0; tip checker prints `BAD: expected integer 14; got 21` and exits 1. Check the last process status immediately (`echo $?` in POSIX shells; `$LASTEXITCODE` in PowerShell; `echo %ERRORLEVEL%` in cmd.exe). A nonzero is intentional in this lab. Do not chain subsequent commands with `&&` after an expected failure. Record the full initial HEAD and `main`.

Switch only in the scratch repository after a clean status check:

```bash
git switch --detach lab-good
python -I -B ../check_double.py
git switch main
```

Expected: good tag prints `GOOD: 7 -> 14`, exits 0, and `git switch main` restores the tip. Repeat endpoint checks at least twice during practice. No production branches or remote refs are changed. Now perform the searches from §§4–5. Compare the rename history, `-S` vs `-G`, and the line attributed to the whitespace edit before and after `-w`. Describe why the latest blame revision is not the first bad revision.

### 7.4 Manual bisection

From `main`, ensure clean state and begin:

```bash
git bisect start lab-bad lab-good --
```

For **each** candidate:

```bash
git rev-parse HEAD
git show --no-patch --format='%h %s' HEAD
python -I -B ../check_double.py
```

Record ID, output, status and reason before marking. If status 0, run `git bisect good`; if 1 with the expected observed wrong result, run `git bisect bad`; if 125, run `git bisect skip` and explain the reason; if 128 or unexpected, stop and preserve evidence. Git automatically selects the next revision. Never hard-code a sequence of good/bad decisions or infer them from commit subject. When Git reports a first bad commit, copy its full ID (call it C in your notes). Do not assume HEAD always equals the reported candidate; read the output. Save and inspect the log:

```bash
git bisect log > ../manual-bisect.log
git bisect reset
git branch --show-current
git rev-parse HEAD
git status --short
```

Expected in this fixture: the commit titled `Adjust factor for report`, not `Adjust expression spacing`. The manual search may use different interior revisions across Git implementations; do not grade on the number alone. After reset expect `main`, the recorded starting ID and empty status. The logs are outside the tracked repository. If interrupted, `git bisect log` can preserve current classifications; reset only after saving needed evidence.

### 7.5 Automated bisection and compare evidence

```bash
git bisect start lab-bad lab-good --
git bisect run python -I -B ../check_double.py
git bisect log > ../automated-bisect.log
git bisect reset
git status --short
```

Use the same interpreter that passed endpoint checks. If using Windows with `py -3.13`, run `git bisect run py -3.13 -I -B ../check_double.py`. Inspect the reported first bad ID, individual test outcomes and final restored status; compare with manual result. Never assume that a command exit 0 guarantees a unique result. In this fixture both should identify the same commit. The classification logs demonstrate which revisions were tested; they do not prove that every revision was tested or every contract covered.

### 7.6 Verify the candidate independently (including error cases)

Substitute the actual candidate ID for `CULPRIT` in the following commands; `CULPRIT^` refers to its first parent. Do not type the word literally. In a merge inspect all relevant parents, not only the first.

```bash
git show --no-patch --format='%H %P %s' CULPRIT
git diff --no-ext-diff --no-textconv CULPRIT^ CULPRIT -- src/c04demo/core.py
git switch --detach CULPRIT^
python -I -B ../check_double.py
git switch --detach CULPRIT
python -I -B ../check_double.py
git switch main
```

Expected parent result 14/0 and candidate 21/1. Re-run independently and inspect code. For supporting checks, use the following separate Python command at each of those revisions, after reviewing the source (no import of installed c04demo):

```bash
python -I -B -c "import runpy; d=runpy.run_path('src/c04demo/core.py'); f=d['double']; print(f(0), f(1))"
```

Expected parent `0 2`; candidate `0 3`. For invalid inputs, save the following **temporary file** as `history-lab/check_invalid.py` outside the repo and run `python -I -B ../check_invalid.py` from each of the two checkouts. This is a supporting check, not the bisect oracle.

```python
from pathlib import Path
import runpy

expected_repo = Path(__file__).resolve().parent / "repo"
if Path.cwd().resolve() != expected_repo:
    raise SystemExit("Wrong repository")
namespace = runpy.run_path("src/c04demo/core.py")
for value in (-1, True, "7"):
    try:
        namespace["double"](value)
    except namespace["TaskError"]:
        print(repr(value), "-> rejected")
    else:
        raise SystemExit(f"Invalid input accepted: {value!r}")
```

Expected all three rejected in both revisions. Return to `main` after the checks. Explain why a test that checks only zero or invalid input could pass even with the wrong factor. The direct diff and independent boundary test strengthen the causal account: within this controlled experiment the changed expression explains the output. They do not establish why a real author chose it. A bug fix would require separate requirements, review and tests; do not edit history to repair it.

### 7.7 Simulate missing testability and an ambiguous bisect

There is a revision before the rename without `core.py`. Test the checker's skip branch without modifying code:

```bash
git switch --detach lab-good^
python -I -B ../check_double.py
git switch main
```

Expected `SKIP: core.py is absent` and 125. This does not mean the old calculation was defective; the checker refers to a later path. If you needed to extend the range, inspect and support both historical interfaces with a verified adapter rather than misclassifying missing files. Also run the checker from its containing directory (outside repo) using `python -I -B check_double.py`; it should exit 128 without running application code. Return to repo.

Now simulate inability to test C (the actual known culprit). This is an artificial skip for learning, not a claim that it really fails to run. Use its full recorded ID:

```bash
git bisect start lab-bad lab-good --
git bisect skip CULPRIT
git bisect run python -I -B ../check_double.py
git bisect log > ../skipped-bisect.log
git bisect reset
```

Expect ambiguity: Git may list C and its following formatting revision as possible first bad commits and return a nonzero status. This is an intentional inconclusive experiment; save its log and reset even after the nonzero status. Record the actual list and compare with §7.5. The following revision still fails, while C cannot be classified in this simulated search. Report a range rather than inventing precision. Remove the simulated constraint by starting a fresh session and run the normal classifier again; do not edit the old log to make it look successful. Preserve both logs.

### 7.8 Optional isolated worktree and read-only recovery awareness

If you need to preserve a primary checkout, a linked worktree can have a different checked-out commit and its own working directory/index while sharing repository objects and most refs. In **this disposable fixture only**, after resetting and verifying clean status:

```bash
git worktree add --detach ../compare-good lab-good
git worktree list
git -C ../compare-good rev-parse HEAD
git -C ../compare-good status --short
git worktree remove ../compare-good
git reflog show HEAD -5
```

The worktree path must not exist; `--detach` avoids checking out the same branch in two places. This is a read-only comparison demonstration; our fixed-path checker deliberately aborts from other directories. For real bisection in a worktree design and validate an appropriate checker root first. Remove only your clean lab worktree; if removal refuses, inspect and preserve changes, never use `--force` as a shortcut. Reflog is local, can expire and is not a substitute for a durable evidence log. Recovery using restore/cherry-pick/revert requires separate review and authorization; no history rewriting or destructive recovery here.

### 7.9 Guided lab deliverables and acceptance

Write an investigation note outside `repo`, using the schema in §10. Include initial and final full IDs, both endpoints and repeated results, graph and rename evidence, blame vs whitespace-aware blame, pickaxe result comparison, manual and automated logs, the candidate and parent tests, normal/boundary/invalid results, the deliberately skipped range and wrong-directory abort. Explain the checker contract and exit mapping line by line, and justify using bisection versus a simple diff for six candidates. Check `git status --short`, `git branch --show-current`, `git rev-parse HEAD`, and `git worktree list` after cleanup; no active bisect or unwanted worktree should remain. Keep logs if needed. Later delete only the verified scratch directory you created, using the file manager after preserving evidence. Do not delete your curriculum tree or any existing repo. No system configuration, remote upload or release is needed.

## 8. Independent exercises (no AI-generated solutions)

For each exercise, first write the predicate, predicted output and safety plan; then execute. Do not read a generated candidate explanation before your own search. Use the previous guided commands as reference, not as an answer key. If a colleague prepares a fixture, inspect every executable for safety or have it reviewed before execution; an unknown location of a bug is not permission to execute unknown code.

### Exercise A — recover design context from a moved function (beginner)

**Purpose:** understand revision, path and line evidence independently. **Prerequisites:** §§2–5 and lab creation. **Environment:** same local repo, read-only, no dependencies. **Task:** choose a path from the lab other than `core.py`, such as README. Find when the input clarification was added, compare that revision and its parent, reconstruct the author's *stated* intent and test whether the current code supports the claim. Locate the old path of `double` without using the builder as an answer. Compare `git log --follow`, `git show REV:PATH`, and `git blame` at two revisions. Provide a path history diagram. Check normal integer, zero and an invalid input; distinguish the contract claim from observed behavior. Use already reviewed checker(s) or a small independent local probe. **Acceptance:** full IDs and actual output; explain limitations of rename matching, deleted text and message evidence. **Hints:** start with file-specific log; search a distinctive phrase; compare snapshots without checkout where possible. No edits, no new worktree needed.

### Exercise B — create and bisect a new threshold regression (intermediate)

**Purpose:** design a reliable predicate without copying the arithmetic checker. **Problem:** a local risk-review engine accepts a score from 0 through 100; it returns `review` when `score >= threshold`, otherwise `accept`. Default threshold is 70. The contract requires rejecting scores outside 0–100 (including booleans and nonintegers); define the threshold validation similarly and document the exception. No ML model or real financial data is involved.

**Environment and constraints:** new scratch `risk-history/` (outside repo and curriculum); Python 3.13, Git and standard library; no network, secrets or third-party dependencies. Make a flat `risk.py` with a pure `decide(score, threshold=70)` function and a short README. Use synthetic inputs. Have a peer prepare 8–12 small commits with at least one persistent semantic regression, unrelated docs/test updates, a rename or formatting edit and stable testable endpoints; review for safe execution without consulting the commit containing the defect. If alone, create a history with a changed boundary, record the expected culprit privately, wait until a later session before investigating; acknowledge that it is not a blind exercise. No provided implementation or culprit location.

**Required behavior:** derive expected results for 69, 70, 71, 0, 100, -1, 101, True, and string input; include a custom threshold scenario. Choose one observable regression (e.g. boundary behavior at 70) as your target. Keep supporting tests separate. Implement a stable checker in the parent directory using the interpreter and exact historical source path, a bounded subprocess and intentional 0/1/125/128 mapping. It must not use candidate output as the oracle. Handle missing source separately from a target failure and capture diagnostic evidence. Check both endpoints before beginning. Locate the candidate manually and automatically, then retest candidate and parent with the target and supporting cases. Compare line attribution and history search; include a simulated skip near the transition and state what can and cannot be concluded. Restore original checkout, no history rewriting. No packaging build is needed for this pure-Python exercise.

**Graduated hints:** (1) define expected classification at equality before reading implementation; (2) freeze the checker outside the checkout and compare its expected value against a fresh subprocess result; (3) if the rename breaks the path, inspect old and new source contracts and mark unknown revisions rather than claiming arithmetic or business failure; (4) verify the diff relative to the parent. **Acceptance:** independently written code/checker; endpoint observations and stable classification; both bisect logs; candidate/parent evidence; normal, boundary, invalid and skip/abort cases; discussion of design intent and one alternative strategy; clean final state. A working generated script without your explanation does not pass.

### Exercise C — integration case, configuration versus source (advanced)

**Purpose:** investigate why a regression can be caused by a config or environment change rather than the line in a domain function. **Problem:** choose a local data-quality, validation-library or rule-based risk project from the Stage 1 projects if you have created it, or extend the scratch risk engine with a small JSON configuration reader. Define an explicit default, missing/invalid config behavior, and one boundary requirement. Create or obtain a reviewed local history where source logic stays the same but config changes, then a separate history where both change. Use a tiny synthetic fixture (at most 100 records, 10–15 commits, no external connections). Do not use customer data, install old dependencies or run live workloads.

Map CLI/config → domain decision → output; record exact input, config hash and interpreter. Choose endpoints and design a stable test for the reported symptom. Compare constant config versus revision-specific config, explaining the distinct questions. Inspect code, config and tests, including `git diff --name-status`; try path-limited log, then wider history. If you intentionally make a test unstable, use a deterministic demonstration of alternating observations in the harness rather than relying on random chance; stop after observing inconsistency. Analyze a non-monotonic example (good → bad → good → bad) using sequential classification and explain why one bisect result is not the first ever failure. Optional: create a simple merge history in another scratch repo, verify both parents and compare mainline and full ancestry investigations; do not perform this on an existing project branch.

**Deliverables:** diagram, two experimental designs, test data and independent oracle, historical evidence, alternate hypotheses, candidate or bounded inconclusive result, verification of failure and cleanup. **Acceptance:** distinguish code revision from artifact/configuration identity, justify test cost and uncertainty, and identify the next safe investigative step without blindly changing code. **Hints:** hold one variable constant; record the effective config rather than only filename; inspect whether an exception was converted into a default. This is investigation practice, not the full module refactoring project.

## 9. Industry transfer and engineering trade-offs

| Engineering domain | Example property to bisect | Evidence beyond Git |
|---|---|---|
| Software / backend | API response changes from a stable 200 to unexpected 400 for a valid request | Request fixture, exact server config and contract, dependency versions |
| Data engineering | A transformation drops eligible rows after a pipeline release | Synthetic source rows, schema/version, output counts and independently derived expected records |
| Traditional ML / MLOps | A feature transform no longer matches training-time preprocessing | Model and preprocessing artifacts, feature order, dataset hash, interpreter and dependencies |
| ML inference | Deterministic postprocessing changes predicted label for a fixed output vector | Fixed input and mock output for the isolated computation; actual model evaluation separately |
| GenAI / agent workflows | A parser rejects a valid structured response after a prompt/adapter change | Stored synthetic response, prompt/schema revision, tool adapter and policy/config; do not call live APIs for this lab |
| Platform / AI infrastructure | A cost-calculation or token-accounting rule changes | Versioned synthetic usage events, pricing/config snapshots, unit definitions and rounding rules |

For example, an inference service switches from `score >= threshold` to `score > threshold`. Do not bisect a live stochastic model call to diagnose this deterministic postprocessing rule. Feed a fixed score and config into the function; then separately verify integration with the actual model artifact if authorized. A frozen seed alone may not eliminate hardware or library nondeterminism. Performance regressions need controlled benchmarks, repeatability and thresholds; advanced profiling belongs to Module 21 and ML performance analysis to later disciplines. Use a simple local probe for the initial localization. Do not infer production impact or measured cost savings from a synthetic test.

Trade-offs: static search is cheap but can mislead across dynamic calls or refactors; sequential testing is exhaustive within a finite tested range but expensive; bisection is efficient under a reliable predicate but may skip earlier transitions. A dedicated worktree preserves primary edits but shares Git storage and refs; a fully isolated authorized copy offers stronger separation at disk cost. Maintaining stable historical test environments can be expensive; when evidence cannot be reproduced, state limits instead of manufacturing a result. Prefer one clear property and the smallest safe test that reproduces it.

## 10. Evidence, troubleshooting and professional communication

### 10.1 Troubleshooting guide

| Symptom | Likely explanation | Diagnostic and safe response |
|---|---|---|
| `fatal: not a git repository` | Wrong working directory | Check current directory and expected root; do not initialize Git in the wrong folder. |
| Unknown revision or ambiguous path | Wrong ref, missing history or naming collision | Inspect `git log --all`, use full verified ID and `--` separator. |
| Blame shows recent formatting commit | Line text changed without relevant semantics | Inspect diff; compare `-w`/ignored revision with full context, especially indentation. |
| Rename history stops early | Detection heuristic or nonlinear history | Inspect parent paths and `-M`, search function names/patches. |
| `-S` misses edit | Same occurrence count | Try `-G`, inspect diff and caller. |
| Good endpoint fails | Wrong oracle/environment/path or incorrect baseline | Stop; reproduce in exact environment, confirm imported path and contract. |
| Automated run immediately calls candidates bad | Wrong interpreter or missing runner; unrelated failures mapped as bad | Validate wrapper manually on both endpoints; reserve 1 for target failure, skip/abort appropriately. |
| Many skipped commits | Old environments incompatible or wrong checker | Record why; adapt a reviewed harness, narrow interval or report ambiguity. |
| Non-repeatable classifications | Nondeterminism, shared state, dependency/config drift | Isolate, rerun, record output; stop if unstable. |
| Bisect identifies merge | Interaction or integration change | Check all relevant parents, compare snapshots and test the combined state. |
| Reset refuses | Local modifications or untracked collisions | Preserve files and logs; inspect status; seek authorized safe recovery, never force. |
| Tool output differs by version/platform | Git configuration, shell, version or line endings | Record versions, check local `git help` and selected interpreter; do not treat exact hashes or output formatting as fixed. |

If a commit contains sensitive data, do not paste its content into an AI tool, report or public issue. Record minimal authorized evidence and escalate under the applicable policy. Do not use blame as a performance or productivity metric. If you discover a genuine security defect, follow responsible internal or upstream disclosure processes; do not publish secrets or exploit it. AI-generated commands or history summaries must be verified against actual local state and approved permissions. Never grant an agent access to a private repository merely to accelerate this lesson.

### 10.2 Investigation log template

Use this structure in a temporary note outside the changing repo. It is a lesson evidence worksheet, not a replacement for the stage completion-evidence standard.

```text
Investigation ID / date:
Repository purpose and authorized scope:
Git version / Python version / OS / interpreter path:
Starting branch and full commit ID / clean state:
Artifact, dependency, data and effective config identity (or not applicable):
Requirement and source of expected behavior:
Observed symptom (exact input, output, status):
Hypothesis / alternative hypothesis / refuting observation:
Known good ID and repeated observations:
Known bad ID and repeated observations:
Ancestry check and selected range:
Stable checker path and checksum / test commands:
Commit | predicate result | exit status | observation / skip reason:
History and blame evidence (paths, full IDs, relevant diffs):
Candidate(s) and parent(s) / verification results:
Existing vs intended behavior / confidence / unknowns:
Impact and simplest next action (no unauthorized change):
Final branch / full ID / clean state / worktree and bisect cleanup:
Independent explanation and assistance used:
```

A strong finding might read: "The target fails at C and passes at C's parent under the same CPython environment and independent integer oracle. The candidate changed the multiplier from two to three; the later whitespace edit accounts for the most recent blame attribution. The historical message mentions a report but does not establish an approved contract change. Scope: synthetic CLI-core calculation only." Replace symbolic IDs with measured IDs and attach the actual logs. Do not label this illustrative wording as your own observed result without reproducing it.

## 11. Knowledge assessment and mastery verification

### 11.1 Closed-book questions

Attempt these without AI and explain each answer with a counterexample or a small reproducible command:

1. Why can two commits contain identical source but have different IDs? What is the difference between `HEAD^2` and `HEAD~2`?
2. In the graph A–B–C and B–D–E, what do `git log C..E`, `git log C...E`, `git diff C E` and `git diff C...E` select or compare?
3. Why might `git log --follow` miss the original location of a function after a file split?
4. Predict whether `-S 'return n'` and `-G 'return n'` find a patch changing `return n * 2` to `return n * 3`. Explain which kind of search you would use for deleted code.
5. What does a blame attribution to a formatter commit prove? Why is `-w` not proof of equivalent Python behavior?
6. With 256 candidate revisions in a balanced linear history, estimate classifications after endpoints. Why is the estimate not a general runtime bound?
7. A test runner exits 127 because it is missing. How could this corrupt a bisect? Design an explicit classification mapping.
8. An old revision does not have a test file that the current checkout has. How do you avoid treating this as a behavioral regression?
9. If a skipped commit is adjacent to the transition, what conclusion is justified? How would you reduce the uncertainty?
10. Give a non-monotonic history and a case where a merge introduces a failure even though its parents pass. Explain a more suitable investigation strategy.
11. Which evidence would separate a code regression from a changed installed dependency, dataset or model artifact?
12. How do you preserve a main checkout and report a finding without assigning individual blame? What does `git bisect reset` restore, and what should you record before it?

### 11.2 Practical mastery rubric (proposed lesson-level checkpoint)

| Competency | Points | Required evidence |
|---|---:|---|
| Scope, safe preflight, reproducibility and cleanup | 15 | Clean authorized workspace; versions, start/end IDs, no active bisect; no unauthorized actions |
| History and provenance reasoning | 20 | Graph, parent/diff, rename, blame and pickaxe interpretations |
| Independent oracle and stable endpoint verification | 20 | Actual repeatable good/bad outputs, distinct skip/abort handling |
| Manual/automated search and boundary confirmation | 20 | Both logs, parent and candidate evidence, skip ambiguity documented |
| Independent new task and alternative reasoning | 15 | Exercise B or C with your own predicate, code, tests and trade-offs |
| Technical defense and limitations | 10 | Closed-book explanation, counterexample and evidence note |

Suggested threshold: at least 80/100 **and** no veto. Vetoes: unsafe/unauthorized execution; fabricated outputs; using blame as individual fault attribution; classifying infrastructure failure as a proven target failure; failing to verify endpoints or the candidate boundary; claiming unique certainty despite unresolved skips; lost work or unexplained dirty checkout; inability to explain the checker without assistance. A score is not proof of production readiness. Record remediation and repeat the failed skill. The formal module/stage gates remain separate.

For a final no-AI defense, take a fresh small history with a new property, choose endpoints, predict outcomes, write and explain a classifier, perform bisection, verify the candidate and its parent(s), and restore the original checkout. Explain why you would sometimes prefer a direct diff or sequential test. Revisit after 1–2 days, then attempt another independent case. Reading this lesson or reproducing the guided answer alone does not demonstrate mastery.

**Next scheduled lesson:** [11-reading-cpython-and-library-source.md](11-reading-cpython-and-library-source.md). The next lesson transfers version-aware investigation to Python implementation and library source. Continue only after satisfying the applicable prerequisite and curriculum verification requirements.
