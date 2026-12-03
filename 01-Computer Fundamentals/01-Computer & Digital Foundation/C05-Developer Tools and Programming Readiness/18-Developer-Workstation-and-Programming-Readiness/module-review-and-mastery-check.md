# Module 18 — Module Review and Mastery Check

**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**Parent category:** `C05-Developer Tools and Programming Readiness/`  
**Parent stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Purpose:** Integrated closed-notes knowledge review, evidence-based practical mastery verification and workstation-readiness handoff to the next curriculum module.

## 1. Purpose, prerequisites and assessment boundaries

### 1.1 What mastery means

A reliable developer workstation is more than a collection of installed tools. You must know which saved source is running, which interpreter runs it, which environment owns its packages, what result the process produced, which revision Git recorded, and how to reproduce and safely recover that state. A tool opening successfully or a command returning zero is only one piece of evidence. Mastery requires correct explanations and consistent, actual observations of the required local workflow.

At the end of Module 18 you should be able to explain, configure, inspect, run, document, reproduce and recover a minimal Python workspace. You are **not** expected to develop independent algorithms, learn advanced Python syntax, provision cloud infrastructure, administer production servers or perform destructive Git history rewriting. The supplied programs are controlled fixtures, not application-development assignments.

Use this document after completing the module activities. It is an assessment and integration resource, not a second guided laboratory or a replacement project rubric. A learner who can explain the concepts but cannot yet perform the local core must be recorded as pending practical readiness. Completing the educational files, or reading someone else's test results, does not prove personal mastery.

### 1.2 Entry checklist

Review the following in order. Mark the boxes in your own private copy only when supported by evidence. A checked box is a navigation aid, not proof by itself.

- [ ] Prerequisite file, directory, path, process, shell, stream, permission, networking and backup concepts are understood.
- [ ] All sixteen theoretical lessons have been studied and their applicable lesson checks attempted.
- [ ] Lesson 15 preliminary health check was attempted, Lesson 16 recovery was studied and performed where authorized, and the health check was repeated afterward.
- [ ] [Laboratory orientation](Labs/README.md) was reviewed; [guided lab](Labs/01-bootstrap-and-verify-a-clean-python-workspace-guided-lab.md) and [independent lab](Labs/02-independent-practice-and-evidence.md) were attempted in separate workspaces.
- [ ] [Project orientation](Projects/README.md), [acceptance criteria](Projects/project-acceptance-criteria.md) and [final practical project](Projects/01-bootstrap-and-verify-a-clean-python-workspace.md) were followed; the assessed revision and any missing evidence are identified.
- [ ] [Learning notes](learning-notes.md) contain one record per lesson, actual observations where available, uncertainty and corrected mental models.
- [ ] [Practice questions](practice-questions.md) were attempted closed-notes, marked using the existing criteria and reviewed.
- [ ] Approved scope, tool availability, platform, private storage and evidence-handling restrictions are recorded. No new permissions are assumed by this review.

If a prerequisite is missing, identify the relevant file, perform safe revision and record the remaining gap. Conceptual review can proceed when local execution is unavailable; actual gates remain pending. Do not create a project in an existing repository or attempt recovery in unrelated work to make up for missing lab evidence.

### 1.3 Access tracks and resource constraints

| Track | Permitted learning path | Assessment consequence |
|---|---|---|
| A — full authorized local workspace | Approved editor, terminal, Python and Git; actual local practice | Can satisfy mandatory practical checks if all required evidence passes |
| B — restricted environment with Python and Git | Equivalent approved editor/terminal; no unauthorized installation or policy change | Can satisfy the same mandatory core if equivalent capabilities are demonstrated; record unavailable GUI features |
| C — missing tools or read-only access | Supplied diagrams, fixtures, written predictions and command reasoning only | Conceptual result may be recorded; missing actual local core remains PENDING |
| D — optional uv and GitHub/SSH access | Supplement an approved core with separate, authorized optional exercises | Optional omissions alone do not prevent passing the core; explain their concepts |

Use an ordinary approved device with enough measured available storage for separate project and replay workspaces. No GPU, administrator access, purchase, paid cloud resource, live GitHub account, third-party dependency, or real secret is needed for the mandatory local core. Verify compatible Python version/architecture, the `venv` module, pip in the intended environment and Git capabilities; where a tool is missing, follow its earlier approved installation guidance or record pending. Do not replace OS-managed Python, weaken policy, install arbitrary extensions or packages, or trust unknown source files to complete the check.

### 1.4 Assessment layers — do not merge them

| Layer | Existing authority | Required interpretation |
|---|---|---|
| Knowledge | `practice-questions.md` | At least 27/32 correct (84.375%) and all seven designated safety questions correct; correct misunderstandings through review |
| Practical project | `Projects/project-acceptance-criteria.md` | At least 85/100, all C01–C07 PASS, L01–L08 COMPLETE, applicable mandatory health checks PASS and no unresolved safety/integrity issue |
| Integrated mastery | This file | Closed-notes explanation of all sixteen lessons and the twelve mastery tasks below, with actual evidence for mandatory local skills and remediation of remaining essential gaps |
| Curriculum handoff | Lesson 15 repeated after Lesson 16 and final practical work | Prepared evidence packet for Module 19; separate Stage 0 capstone and Stage 1 entry criteria still apply |

Do not add the formative points to project points, average the two percentages, or assign numerical marks to H, C, L or mastery-task identifiers. This review adds no competing scored rubric. Optional live tool demonstrations and conceptual alternatives are reported separately, using the existing project contract. Passing one layer does not automatically establish the others.

## 2. Integrated architecture and core mental models

### 2.1 Teach back the original workflow

Recreate this diagram from memory before consulting it. Explain each arrow and point to the corresponding actual evidence in your workspace.

```text
Approved software / version / architecture
             |
        Editor workspace ---- selected interpreter
             |                        |
         saved source       shell -> Python process
             |                        |
             |                 project .venv
             |                packages / runtime
             |                        |
             +-----> output + status + evidence
             |
        Git working tree -> index -> commit -> optional remote
             |
        README / notes / safe backup / handoff
```

The arrows express conceptual relationships, not a literal sequence of every operation. The OS starts a process; an editor can launch it directly or through a terminal and shell, and the selected editor interpreter and a shell command can differ. A Python process uses the interpreter and environment that actually launched it. Git records selected file snapshots; it does not execute Python, install dependencies or automatically preserve every uncommitted change. The remote is optional. A venv provides package isolation, not a security boundary. The README records the setup contract; the private evidence record shows what happened.

### 2.2 Three independent locations

```text
Editor opened folder    -> intended project context
Shell current directory -> relative path lookup and command context
Python executable       -> actual interpreter and environment context
Git top-level directory -> repository scope for version-control operations
```

The three locations that must be identified independently in the mastery exercise are the shell current working directory (cwd), actual Python executable path and Git repository root. The editor folder is an additional comparison. Running a command from a repository subdirectory can be legitimate, but the controlled project assessment requires commands to be issued from the verified intended root. A version string, prompt prefix or project name is not proof of location.

Illustrative example: cwd is `PROJECT/src`, the shell launches `BASE/bin/python`, and the repository top level is `PROJECT`. The shell is inside the intended repository but is not at the required root, and Python is not the intended `PROJECT/.venv` executable. Neither fact proves that the editor selected the correct runtime. Verify all locations separately and use the actual environment executable, not a guess based on the prompt.

### 2.3 Runtime and dependency chain

```text
Reviewed dependency inputs + compatible approved base Python
                      |
                 fresh .venv
                      |
              explicit executable
                      |
         interpreter-bound pip inventory / check
                      |
       supplied program -> stdout / stderr / status
                      |
              compare with expected contract
```

| Item | What it establishes | What it does not establish |
|---|---|---|
| Base interpreter identity and version | Which approved Python creates the environment; compatibility must also be checked | That editor and shell use it or that all packages support it |
| `sys.executable`, `sys.prefix`, `sys.base_prefix` | Actual invoked Python and its environment relationship | Authorization, safety, or correct project root by themselves |
| `python -m pip --version` via the intended executable | pip associated with that invocation | All dependencies are correct or trustworthy |
| `pip list` / `pip freeze` | Installed distributions / snapshot (freeze may omit bootstrapping tools by default) | A solver-generated portable lock or complete machine state |
| `pip check` | Consistency of declared installed dependency requirements | Complete functional correctness, security or absence of undeclared needs |
| `pyproject.toml`, requirements input, lockfile | Depending on format, dependency declarations or resolved inputs with version/platform information | Universal portability or reproducible behavior without appropriate runtime and artifacts |
| Fresh reconstruction and matched output | Repeatability of the demonstrated contract under recorded conditions | Reproducibility of arbitrary dependencies across operating systems |

`pip` installs and manages Python distributions for an environment; `uv` can also manage projects, resolve and lock dependencies and synchronize environments. A lock records a tool-defined resolved state; `uv.lock` is uv-specific, while `pylock.toml` is a standardized lockfile format. A declaration and a freeze snapshot can contain version pins but are not automatically a resolver-generated lock. No third-party package is required in this module's core. Do not use synchronization against an unintended environment; it can change packages. Optional uv verification belongs to its separate approved project.

### 2.4 Code quality versus execution

| Situation | Appropriate first tool or activity | Limitation |
|---|---|---|
| Inconsistent spaces/layout | Formatter, preview then inspect differences | Does not prove behavioral correctness |
| Unused local variable/import or selected static warning | Configured linter, inspect rule and context | Not every rule is enabled; warning is not necessarily a runtime failure |
| Suspicious type mismatch | Static type-checking tool where applicable | Does not establish all runtime behavior |
| Wrong value during execution | Debugger breakpoint, inspect variable and stack | Suspended state is partial evidence; never inspect or share secrets |
| Result must satisfy a defined contract | Run supplied program; compare stdout, stderr and status | A selected test does not prove all possible behavior |

A formatter may change source layout; inspect its preview or approved disposable copy. A linter analyses source according to rules; the linter itself is a program but ordinarily does not run the target application to detect static issues. A debugger controls execution and exposes state; it can also change state if misused. The module only requires approved, synthetic demonstrations and accurate explanations. An unavailable formatter, linter or GUI must be labeled, not invented.

### 2.5 Git state and remote trust

```text
working tree -- git add (named reviewed path) --> index
index -- git commit (reviewed staged content) --> HEAD commit
HEAD commit -- git restore --staged -- path --> index
index -- git restore -- path --> working tree

local branch -- push (authorized target) --> remote branch
local remote-tracking reference <-- fetch -- remote branch
```

The working-tree restore arrow refers to plain `git restore -- path`; `git restore --staged -- path` normally restores only the index from HEAD. A normal commit records staged content. Fetch updates information about remote revisions without automatically integrating them into the checked-out branch. Pull integrates according to its selected strategy. A bare local repository can simulate remote exchange, not SSH network authentication.

```text
Client                                      Server
user private key kept private                host private key kept server-side
user public key registered ----------------> authorization configuration
client verifies server host identity <------ host public key / fingerprint
client proves possession of user key ------> authentication
                                      then: repository permissions checked
```

The user key and host key serve different purposes. SSH protects a network session through its protocol; user authentication does not grant all repository permissions. The private key is not uploaded to the service. Verify an unfamiliar server fingerprint against an authoritative independent reference before accepting; an unexplained changed host key means stop and seek authorized help, not disable checking. Local clone/push/fetch is actual Git behavior but a simulation of hosting, not proof of live SSH authentication.

Ignore patterns normally exclude untracked files from ordinary staging/status; they neither untrack existing files nor erase committed history. An eligible file is not automatically safe. A synthetic ignored `.env` and a value-free `.env.example` provide controlled evidence; never put a real token into a demonstration. If a real credential is exposed, stop sharing, notify the authorized owner/security contact, arrange revocation/rotation and coordinated remediation. Do not merely delete it in a new commit or rewrite history independently.

## 3. Closed-notes review of all sixteen lessons

### 3.1 Instructions for teach-back

Close the lesson files, model answers and notes. For each lesson, explain the concept in your own words, give a small example, state one limitation or unsafe inference and identify appropriate evidence. A reviewer may ask a follow-up such as “how do you know?” or “what changes if this assumption fails?” Do not execute a state-changing command during the closed-notes phase. Record your initial response before reading the checkpoints. If a reviewer is unavailable, write the explanation, then compare with the checkpoints and mark self-review honestly.

The following are **unscored teach-back prompts**, not additional scored practice questions. The original 32-question result remains the formative score. After correction, repeat the missed explanation without notes; mastery depends on understanding, not copying the checkpoint text.

### Lesson 01 — [Editor ide vscode and integrated terminal](01-editor-ide-vscode-and-integrated-terminal.md)

**Prompt:** Distinguish editor, IDE, terminal, shell, OS and interpreter. Trace a saved script from editing to a running process.

**Your initial explanation / example / limitation:** ____________________

### Lesson 02 — [File tree workspaces and project structure](02-file-tree-workspaces-and-project-structure.md)

**Prompt:** Explain workspace root, relative and absolute paths, and the consequences of changing cwd.

**Your initial explanation / example / limitation:** ____________________

### Lesson 03 — [Extensions and trusted editor configuration](03-extensions-and-trusted-editor-configuration.md)

**Prompt:** Explain extension capabilities, Workspace Trust and how you decide whether to enable an extension.

**Your initial explanation / example / limitation:** ____________________

### Lesson 04 — [Install and verify python interpreter from trusted source](04-install-and-verify-python-interpreter-from-trusted-source.md)

**Prompt:** Describe a trusted installation or existing-runtime verification for your OS and architecture.

**Your initial explanation / example / limitation:** ____________________

### Lesson 05 — [Python versions interpreter selection and path](05-python-versions-interpreter-selection-and-path.md)

**Prompt:** Explain how two Python executables of the same version can use different packages.

**Your initial explanation / example / limitation:** ____________________

### Lesson 06 — [Virtual environments and dependency isolation](06-virtual-environments-and-dependency-isolation.md)

**Prompt:** Explain base Python, a project .venv, activation, direct invocation and isolation limits.

**Your initial explanation / example / limitation:** ____________________

### Lesson 07 — [Pip uv and package manager roles](07-pip-uv-and-package-manager-roles.md)

**Prompt:** Compare interpreter-bound pip, uv and an operating-system package manager.

**Your initial explanation / example / limitation:** ____________________

### Lesson 08 — [Reproducible environment and lockfile awareness](08-reproducible-environment-and-lockfile-awareness.md)

**Prompt:** Classify a dependency declaration, installed-state snapshot and resolved lock. Explain why rebuilding matters.

**Your initial explanation / example / limitation:** ____________________

### Lesson 09 — [Formatter linter and debugger purpose](09-formatter-linter-and-debugger-purpose.md)

**Prompt:** Choose a tool for inconsistent layout, an unused variable, a wrong runtime value and an output contract.

**Your initial explanation / example / limitation:** ____________________

### Lesson 10 — [Git local repositories commits and working tree](10-git-local-repositories-commits-and-working-tree.md)

**Prompt:** Draw working tree, index and HEAD; explain tracked/untracked files and what a commit records.

**Your initial explanation / example / limitation:** ____________________

### Lesson 11 — [Github remote repositories and ssh keys basics](11-github-remote-repositories-and-ssh-keys-basics.md)

**Prompt:** Explain clone, fetch and push, user key roles, host identity and repository permission.

**Your initial explanation / example / limitation:** ____________________

### Lesson 12 — [Gitignore secrets and safe version control](12-gitignore-secrets-and-safe-version-control.md)

**Prompt:** Explain why .env can be excluded while .env.example remains eligible, and why a new ignore rule cannot remove tracked history.

**Your initial explanation / example / limitation:** ____________________

### Lesson 13 — [Readme documentation and learning notes](13-readme-documentation-and-learning-notes.md)

**Prompt:** Explain the difference between instructions, expected behavior and actual evidence.

**Your initial explanation / example / limitation:** ____________________

### Lesson 14 — [Run a provided hello world and inspect exit status](14-run-a-provided-hello-world-and-inspect-exit-status.md)

**Prompt:** Interpret the three fixture contracts, including the program that exits zero with wrong output.

**Your initial explanation / example / limitation:** ____________________

### Lesson 15 — [Workspace health check and stage 1 handoff](15-workspace-health-check-and-stage-1-handoff.md)

**Prompt:** Explain preliminary versus final health checks, evidence status and handoff sequence.

**Your initial explanation / example / limitation:** ____________________

### Lesson 16 — [Git diff status and safe change recovery](16-git-diff-status-and-safe-change-recovery.md)

**Prompt:** Explain the four change states, selective unstaging, file-scoped restore and the verified backup requirement.

**Your initial explanation / example / limitation:** ____________________

### 3.2 Review checkpoints — open only after attempting all prompts

These checkpoints state essential reasoning; equivalent precise explanations are acceptable. A missing or unsafe explanation needs correction even if a numerical formative threshold was met.

**Lesson 01.** The editor edits saved files and can orchestrate execution; an IDE integrates tools; the terminal hosts a shell; the OS creates/manages processes; the interpreter executes source. An unsaved editor buffer may differ from the file run.

Evidence target: Show approved editor and shell identities, saved file and actual invocation. An open terminal does not identify the active Python.

**Lesson 02.** A project tree organizes reviewed source, config and docs separately from generated files and private evidence. Relative paths are interpreted in their applicable context; the cwd can differ from the editor root.

Evidence target: Show intended root, cwd and expected file inventory. Do not initialize Git in an unrelated parent folder.

**Lesson 03.** Extensions may execute code with available privileges. Review publisher/source, permissions, scope, compatibility and owner approval; restricted mode is a safeguard, not a complete security boundary.

Evidence target: Record approved extension identity/version or pending. Marketplace listing alone does not establish safety.

**Lesson 04.** Use the approved provider or distribution route; check supported version, architecture and actual executable; respect managed OS Python and institutional policies. An installer file is not proof of installation.

Evidence target: Record platform, provenance, version and executable. Missing permission means no install, not an administrator workaround.

**Lesson 05.** Shell lookup follows its command resolution rules; the editor may select another path. Compare actual sys.executable and prefixes, not just version. PATH and editor settings are separate concerns.

Evidence target: Show both actual invocations when possible. A correct version alone is insufficient.

**Lesson 06.** venv creates a project-specific environment on a base interpreter; activation changes shell lookup, while direct invocation selects the executable explicitly. The environment is not an OS permission sandbox.

Evidence target: Demonstrate a new environment and compare prefixes. Do not copy an old venv or modify global Python.

**Lesson 07.** pip operates on Python packages for the invoked runtime; uv also provides project resolution/locking/sync; OS managers own system packages. A dependency conflict requires diagnosis rather than arbitrary forcing.

Evidence target: Show actual pip association and check. Optional uv may remain pending; conceptual distinction is required.

**Lesson 08.** Declarations express requirements, freeze reports installed distributions, and locks record resolved inputs according to their format. Version, platform, artifact provenance and compatible tools matter.

Evidence target: Show a fresh dependency-free reconstruction and compare inputs/behavior. Do not claim universal portability.

**Lesson 09.** Formatter addresses layout, linter static findings, debugger observed execution state, test execution checks selected expected behavior. None alone establishes correctness.

Evidence target: Use prior approved observations or labeled supplied examples; an actual breakpoint if available, otherwise pending. Avoid auto-fixing unrelated files.

**Lesson 10.** A normal commit records the index with metadata and parent relationship; edits after staging remain separate. Git history is not a general backup for untracked files.

Evidence target: Show verified root, both diffs, reviewed explicit staged paths, branch, commit and history.

**Lesson 11.** A remote is another repository location; GitHub is a hosting service. Fetch does not automatically integrate. Private user key stays private, public user key is registered; the host key identifies the server.

Evidence target: Explain the trust sequence and optional local remote evidence. Do not treat a local exchange as live SSH proof.

**Lesson 12.** Effective ignore rules affect untracked paths; a reviewed value-free template may be eligible. Real credential exposure requires authorized revocation/rotation and coordinated remediation.

Evidence target: Show synthetic exclusion, index and committed inventory, and sanitized evidence. Never use a real credential.

**Lesson 13.** A README documents inputs, prerequisites, setup, run, checks and limitations. Notes record prediction, observation, interpretation, uncertainty and correction. Independent replay tests documented assumptions.

Evidence target: Show learner-authored README and fresh replay report. A copied output or attractive document is not actual proof.

**Lesson 14.** stdout and stderr are distinct streams; status is captured immediately; zero does not guarantee correctness. The intentional status 3 is a successful negative-test demonstration, not normal process success.

Evidence target: Show actual separated streams and status for all unchanged fixtures. Do not edit code to manufacture a passing result.

**Lesson 15.** Repeat the preliminary check after safe recovery in Lesson 16 and final practical work. Record H01–H12 and limitations. Module 19 is the remaining Stage 0 integrated capstone; Stage 1 is Linux Fundamentals.

Evidence target: Provide actual repeated health record and handoff packet. A high score does not waive missing gates.

**Lesson 16.** Unstaging copies HEAD to index while preserving the saved working edit; plain restore copies index to working tree and can discard an edit. Verify backup, exact target, permission, baseline and no competing work first.

Evidence target: Show before/staged/unstaged/restored evidence, unchanged HEAD and unrelated files, retained backup. No broad destructive command.

### 3.3 Blank teach-back record

| Lesson | First attempt (correct / gap / pending) | Misconception or missing concept | Corrected explanation reference | Closed-notes retry | Reviewer/date |
|---:|---|---|---|---|---|
| 01 | | | | | |
| 02 | | | | | |
| 03 | | | | | |
| 04 | | | | | |
| 05 | | | | | |
| 06 | | | | | |
| 07 | | | | | |
| 08 | | | | | |
| 09 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |
| 13 | | | | | |
| 14 | | | | | |
| 15 | | | | | |
| 16 | | | | | |


For each essential gap, record a specific source lesson and repeat the prompt after revising. Keep the first attempt. Do not mark conceptual mastery from a memorized answer that you cannot explain or apply. Optional unavailable demonstrations do not prevent a correct conceptual explanation, but mandatory actual evidence is still assessed below.

## 4. Twelve integrated mastery tasks

### 4.1 Assessment method and safety boundary

Use your assessed project and its existing evidence when it is current, attributable to the assessed revision, and sufficient to demonstrate the task. A reviewer may ask you to repeat selected inspections or the local core in a new approved disposable workspace. Prior guided lab output, model output or a fictional terminal transcript does not substitute for the independent project. Repeat Lesson 15 health checks after Lesson 16 and final practical work; if the evidence no longer matches the runtime, root or revision, repeat the affected tests and update the record.

M01–M12 below identify the original mastery tasks; they are traceability labels, not additional marks or new independent project scoring requirements. Some tasks require only explanation, others require actual local evidence. Use the authoritative scoring and safety conditions in `Projects/project-acceptance-criteria.md`. If the relevant tool or approval is missing, do not attempt an unsafe workaround. Mark PENDING where evidence is mandatory, or record the optional unavailable item separately.

For each task: predict before inspecting, identify the environment and scope, perform only approved operations, record actual result and interpretation, compare to acceptance criteria, and explain the limits of the evidence. All sample values in this document are EXPECTED or ILLUSTRATIVE unless explicitly recorded by the learner as actual observations.

### M01 — Draw and explain the execution chain

**Challenge:** Reconstruct the architecture in Section 2.1 closed-notes. Trace saved source to a process, environment and observed streams; then explain the separate Git and documentation flows. Include the OS and distinction between editor launch and shell launch.

**Evidence:** A learner-drawn diagram and oral/written explanation. If permitted, point to an actual saved source file, its invoking executable and the resulting process report. Do not claim to have inspected process internals merely from a diagram.

**Acceptance:** Correct causal chain and separation of roles; no claim that the editor is Python, Git runs the program, venv is a sandbox or remote hosting is mandatory. Relevant lessons 01, 02, 05, 06, 10, 14; A02/A05, H02/H03/H06.

### M02 — Identify cwd, actual Python path and repository root

**Challenge:** Independently identify all three locations and compare with the intended workspace and editor selection. Predict what could go wrong if just one differs.

**Safe inspection reference** (run only in the authorized project; inspect paths locally and redact before sharing):

| Check | Bash/zsh | PowerShell |
|---|---|---|
| Current location | `pwd` | `Get-Location` |
| Hidden entries | `ls -la` | `Get-ChildItem -Force` |
| Shell Python lookup | `command -v python3` | `Get-Command python -All` |
| Git root | `git rev-parse --show-toplevel` | Same Git command |
| Actual project interpreter | `./.venv/bin/python -c 'import sys; print(sys.executable)'` | `& .\.venv\Scripts\python.exe -c 'import sys; print(sys.executable)'` |

Do not run project-specific commands until the correct workspace is confirmed. If repository discovery fails or returns an unexpected parent, investigate instead of initializing or altering that repository. A failed discovery alone does not prove a directory is safe to initialize. Check applicable Git routing overrides, permissions and hidden entries as in the laboratory orientation.

**Acceptance:** Actual redacted cwd, executable, repository root and editor context or equivalent approved editor evidence; explanation of differences and resolution. A02/A03, C02, L01/L02, H02/H03.

### M03 — Compare approved base Python and fresh virtual environment

**Challenge:** Show the actual version and path of the approved base interpreter, then the corresponding project interpreter, prefixes and associated pip. Explain activation versus direct invocation and dependency isolation.

Use the base interpreter path you verified during the project; do not assume `python3` or `python` is the approved base on every platform. If a new environment is necessary, follow the project preflight, ensure `.venv` does not already contain another environment, and use the verified base executable with `-m venv .venv`. The mandatory project environment and replay environment must be independently created; do not copy the existing venv.

Read-only example for the existing authorized project environment on Bash/zsh:

```bash
./.venv/bin/python --version
./.venv/bin/python -c 'import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)'
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip check
```

PowerShell equivalent:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c 'import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)'
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip check
```

**Expected:** For the ordinary venv created in this module, the project prefix differs from the base prefix; pip is associated with the intended environment and `pip check` reports no broken declared requirements with status zero. Verify actual path, prefix and project identity, not merely `True`. If pip is unavailable, record pending and use approved remediation rather than installing globally.

**Acceptance:** Actual approved base and fresh project identity, compatibility reasoning, distinct prefixes, interpreter-bound pip evidence and understanding of non-sandbox limitations. A03/A04, C02, L02, H03–H05.

### M04 — Explain pip, uv and lockfile roles

**Challenge:** Classify a minimal project dependency statement, the result of `pip freeze`, a dependency declaration with constraints and a resolved uv lock. Explain why a freeze snapshot may differ even with identical source, and why a lock does not eliminate platform requirements.

Use actual package inventory from the verified local project. `python -m pip list`, `python -m pip freeze` and `python -m pip check` use the chosen interpreter when invoked through its executable. A default freeze can omit pip and other bootstrap distributions according to Python/pip versions; an empty freeze is not evidence that Python has no standard library. Inspect any output for sensitive paths or URLs before sharing; never print a raw credential-bearing environment dump.

**Optional:** If you previously created a separate approved uv project, show its reviewed `pyproject.toml`, `uv.lock`, actual interpreter identity and lock verification. `uv lock --check` checks freshness; `uv sync --locked` can mutate the target project environment and must only be used in the authorized separate project with verified destination and offline restrictions described in the guided lab. An unavailable artifact or uv tool is a pending optional demonstration, not a reason to download without permission.

**Acceptance:** Correct conceptual distinctions, actual mandatory pip checks and explanation of reproducibility limits. Optional uv evidence separately labeled. A04/A07 as applicable, L02/L07, H05/H10.

### M05 — Classify code quality tools

**Challenge:** A supplied practice function contains inconsistent layout, a local variable not used later and a message printed at runtime. Choose a formatter, linter and debugger for the appropriate purpose. Explain where an output check fits.

```python
def demo():
    message="Hello"
    unused = 1
    print(message)
demo()
```

This is the supplied quality-tool example, not part of the six tracked project files. Use earlier evidence or an approved separate disposable quality-tool directory. A formatter may preview layout changes; a configured linter may flag the unused local; a breakpoint at `print(message)` permits inspection of `message` and the call stack. Do not assume every configured linter reports the same rule. If a real tool is unavailable, describe the supplied expected behavior and record the operation pending. Do not install or enable an extension solely to claim mastery.

**Acceptance:** Accurate roles, limitations, interpretation of the prior observation or supplied example, and no conflation of static warning and runtime failure. Actual quality-tool operation when available, otherwise explicit conceptual evidence. A05, H11/H12.

### M06 — Interpret all three unchanged fixture outcomes

The exact project fixtures are reproduced here solely for verification. They are supplied inputs, not independently authored programs.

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

| Fixture | EXPECTED stdout | EXPECTED stderr | EXPECTED status | Correct interpretation |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Meets intended Hello World contract |
| `failure.py` | Empty | `Synthetic failure` | 3 | Intentional process failure; negative test meets its contract |
| `wrong.py` | `Goodbye` | Empty | 0 | Normal termination but violates Hello World output contract; intended negative illustration |

Printed lines normally have a newline. Compare line content allowing ordinary platform line endings, and note capture encoding differences. Do not change fixture code or expected results retrospectively. A combined terminal display is not proof of separate streams.

**Challenge:** Predict all three, verify unchanged source, execute each from the verified root with the intended interpreter, capture separate stdout/stderr and immediate native status in private evidence, and compare. Use the project procedure. The following is a single illustrative capture pattern for `hello.py`; use it only after verifying that the destination directory exists outside the repository and the named output files do not already exist. It is not a complete project solution.

Bash/zsh (interactive shell without abort-on-nonzero options for intentional failures):

```bash
./.venv/bin/python hello.py > ../evidence-private/project/hello-review.stdout.txt 2> ../evidence-private/project/hello-review.stderr.txt
run_status=$?
printf '%s\n' "$run_status"
```

PowerShell (in an approved session configured to permit the expected native nonzero exit; do not weaken institutional settings):

```powershell
& .\.venv\Scripts\python.exe hello.py > ../evidence-private/project/hello-review.stdout.txt 2> ../evidence-private/project/hello-review.stderr.txt
$runStatus = $LASTEXITCODE
$runStatus
```

Use distinct fresh names for each execution and attempt. If redirection fails, do not report an old status as program evidence. Save the native status immediately, before running other commands; verify both output files and actual script execution. PowerShell `$?` is a success boolean, not the native numeric status. Command Prompt users should follow Lesson 14's separate immediate `%ERRORLEVEL%` procedure; do not mix shell syntaxes.

**Acceptance:** Actual three unchanged contracts in the project and independent replay, correct interpretation of zero and nonzero, immediate status capture, separated streams, and evidence linkage. A05, C03, L03, H06.

### M07 — Inspect staged and unstaged diffs

**Challenge:** Explain which two states each command compares. Use the assessed project evidence or a separate approved disposable repository to demonstrate modified, staged and mixed-state predictions; inspect current project state read-only.

| Command | Purpose | State change |
|---|---|---|
| `git status --short` | Index/working tree status summary; untracked paths | No intended content change |
| `git diff -- README.md` | Working-tree version compared with index for named tracked path | Read-only inspection |
| `git diff --staged -- README.md` | Index compared with HEAD for named path | Read-only inspection |
| `git ls-files` | Index path inventory | Read-only inspection |
| `git log -1 --oneline` | Latest commit summary | Read-only inspection |
| `git rev-parse HEAD` | Current commit identity | Read-only inspection |

Run from the verified intended repository. Use only reviewed synthetic content; diff output can expose data and must be inspected privately before sharing. Empty diffs do not establish that there are no untracked or ignored files. In a status display ` M` denotes an unstaged modification, `M ` a staged modification, `MM` different staged and unstaged changes, and `??` an untracked path. Other states exist; do not apply these examples to unresolved merges, deletions or unfamiliar files without diagnosis.

**Acceptance:** Correct source/destination distinctions, reviewed explicit paths and commit/history evidence, correct explanation of mixed state, and no staging of private evidence. A06, L04, H07.

### M08 — Verify ignored dummy configuration and credential boundaries

**Challenge:** Inspect the project `.gitignore`, the harmless `.env` and the value-free `.env.example`; prove that the synthetic dummy was excluded while the safe template was reviewed and tracked. Do not display real values. Expected fixtures are `DUMMY=NOT_A_SECRET` (dummy only) and `DUMMY=` (template).

In the verified project inspect:

```text
git status --short --ignored
git check-ignore -v -- .env
git ls-files
git ls-tree -r --name-only HEAD
```

`git check-ignore -q -- .env` should return zero for an ignored untracked path; capture the status immediately. A verbose negated pattern may be displayed for an eligible path in some circumstances; a printed matching pattern alone is not proof of exclusion. Tracked paths normally do not appear as ignored in `check-ignore`. Verify actual index and committed inventory and the controlled reviewed history; an inventory alone does not prove that file contents are free of secrets. The six expected tracked paths are `.env.example`, `.gitignore`, `README.md`, `failure.py`, `hello.py`, `wrong.py`. `.venv`, caches and private backup/evidence must not be tracked.

**Acceptance:** Actual exclusion and non-tracking proof, safe template and content review, sanitized history/evidence, correct explanation of historical retention and authorized remediation. A07, C04, L05, H08. Suspected exposure: suspend sharing and investigate securely; actual exposure: STOP.

### M09 — Preserve and restore one known change safely

**Challenge:** Demonstrate the original assessed recovery exercise on the known saved README edit from `Purpose: practice` to `Purpose: experiment`. Use actual project and replay recovery evidence or repeat only in a new approved disposable location. Never discard unknown learner or production work.

**Required safety preconditions:** verified intended root, existing reviewed HEAD baseline, authorized single-file exercise, no competing edits or unresolved merge, known initial and modified contents, no other staged changes, no symlink/redirected target ambiguity, a unique external private backup outside the repository, exact byte equality of backup and saved edit, and explicit authorization to discard only that known edit. Recheck immediately before restoration. If any state differs, stop the current sequence; diagnose safely, preserve both versions if needed and seek approval. A mixed staged/unstaged state can contain two distinct valuable versions; this simple exercise does not authorize discarding either.

| State | Working README | Index README | HEAD README | EXPECTED short status for README |
|---|---|---|---|---|
| Baseline | practice | practice | practice | No entry |
| Modified | experiment | practice | practice | ` M README.md` |
| Staged | experiment | experiment | practice | `M  README.md` |
| Unstaged | experiment | practice | practice | ` M README.md` |
| Restored | practice | practice | practice | No entry |

Values abbreviate the full `Purpose: ...` line. A backup of the saved modified file must exist before the exercise discards anything. Use the verified external backup procedure from Lesson 16 and the assessed project. Compare exact bytes (e.g. previously approved `pathlib.Path.read_bytes()` comparison or binary file comparison) and keep the backup outside Git. Record HEAD and unrelated tracked file inventory/content before and after. Re-verify the backup immediately before restore; if comparison fails, do not restore.

| Named operation, only when its preconditions are satisfied | Intended effect |
|---|---|
| `git add -- README.md` | Copies the reviewed saved edit to index; inspect staged diff |
| `git restore --staged -- README.md` | Restores index from HEAD; saved edit remains in working tree |
| `git restore -- README.md` | Restores working README from index; discards known saved edit only after verified external backup and explicit approval |

These commands are not a blind script. Between operations inspect status and both diffs, check expected state, and stop on discrepancy. After unstaging verify the edited bytes remain; immediately before restoration verify the index equals the committed baseline and the backup still equals the working edit. After restore verify the baseline content, retained backup, unchanged HEAD and other files, both diffs and intended clean working-tree state. A clean status does not prove there are no ignored files. Never use broad reset/clean/restore, forced pushes or history rewriting as a shortcut.

**Acceptance:** Actual before/modified/staged/unstaged/restored evidence, verified external backup retained, scope and authorization, correct causal explanation and invariant checks. Repeat health check after recovery. A08, C05, L06, H09.

### M10 — Reproduce the local core from a fresh environment

**Challenge:** Have another authorized reviewer, or independently repeat as the learner, follow the completed README and reviewed project inputs only in a clean separate directory. Do not rely on hidden notes or the original working environment. Do not copy `.venv`, private evidence or the old `.git` directory. An authorized reviewed clone may reconstruct Git metadata for an optional remote exercise; it is not a substitute for fresh environment creation or required independent local-core verification.

The replay must cover verified root, base and new venv identity, actual pip inventory/check, unchanged source inputs, all three output/status contracts, reviewed Git state/ignore behavior and safe recovery, as specified by C06/L07/H10. A reviewer should record any unstated action, missing prerequisite, mismatch or platform-specific assumption; correct the README through the approved project workflow and retry from a new clean location if necessary. Record environment and revision for both runs; separate evidence from the original. Do not demand equal commit IDs for independently created histories: commit metadata can differ even for identical tracked content. A reviewed clone of the same commit has a different comparison contract.

| Replay comparison | Original actual reference | Replay actual reference | Match / explained difference / pending |
|---|---|---|---|
| Platform and architecture | | | |
| Approved base Python version / identity | | | |
| Fresh distinct environment paths and prefixes | | | |
| pip version, inventory, dependency consistency | | | |
| Reviewed inputs and README revision | | | |
| All three separated streams and native statuses | | | |
| Git root, safe inventory, reviewed history | | | |
| Dummy exclusion and template review | | | |
| Backup and recovery invariant checks | | | |
| Documented limitations or hidden-step discovery | | | |

**Acceptance:** Actual independent core replay, current reviewed README, compatible inputs, verified matching behavior and truthful differences. A04/A09, C06, L07, H10/H11. Same-machine success is not cross-platform certification.

### M11 — Explain public/private and host key distinction

**Challenge:** Draw a remote SSH session and explain who proves what, which key can be registered, why the host fingerprint must be checked, and why successful authentication does not grant every repository permission. Explain clone, fetch and push using the optional local bare remote if available.

**Evidence:** Closed-notes diagram, accurate explanation, and actual earlier offline Git exchange if performed, classified as local simulation of remote hosting. If the optional live GitHub workflow is authorized, use its separate instructions and verify the official host fingerprint; never disclose private keys, passphrases or tokens. Do not run live commands to earn core points. If no SSH or network access, record optional demonstration pending and complete the conceptual explanation.

**Acceptance:** Distinguish user authentication, server identity and repository authorization; understand remote-tracking references and fetch without automatic integration. A07, H08/H12.

### M12 — Document limitations without overstating evidence

**Challenge:** Review the entire evidence portfolio. Explain one corrected assumption, identify the tested environment and revision, state what did not occur, assign honest statuses and produce the handoff packet in Section 8. Distinguish supplied, expected, illustrative, simulated, actual and pending observations.

**Acceptance:** Complete, sanitized, attributable notes/README/project report; no false output, no unsupported platform claim, no hidden remediation, and all final health and project gate records reconciled. A09, C07, L08, H11/H12. Missing mandatory actual evidence prevents unconditional practical readiness even if explanations are correct.

### 4.2 Blank mastery task record

Use the existing evidence identifiers E01–E10 (guided), I01–I08 (independent) and P01–P10 (project) as appropriate. Reference actual artifacts rather than copying their content into this table. Do not use guided evidence as independent proof.

| Task | Prediction / explanation reference | Evidence class and actual reference | Interpretation / limitation | Status | Remediation and retry |
|---|---|---|---|---|---|
| M01 | | | | | |
| M02 | | | | | |
| M03 | | | | | |
| M04 | | | | | |
| M05 | | | | | |
| M06 | | | | | |
| M07 | | | | | |
| M08 | | | | | |
| M09 | | | | | |
| M10 | | | | | |
| M11 | | | | | |
| M12 | | | | | |


## 5. Final workspace health check and evidence audit

### 5.1 Repeat Lesson 15 after Lesson 16 and final practical work

The preliminary health check from Lesson 15 did not yet establish recovery capability. Lesson 16, the laboratories and final assessed project add actual recovery and independent replay evidence. Repeat the checks in the intended project and compare the independently reconstructed workspace. Verify that evidence refers to the assessed input/README revision and actual environment; stale evidence must be updated. Use these H01–H12 definitions from the existing assessment contract, not an additional scoring system.

| Gate | Required evidence and reasoning | Current status | Evidence reference / next action |
|---|---|---|---|
| H01 — Authority and provenance | Approved scope, tool sources and actual versions; no unauthorized operation | | |
| H02 — Workspace identity | Intended editor/file-manager folder, cwd, Git root and separate practice/replay boundaries | | |
| H03 — Interpreter identity | Approved compatible base and actual project executable/version | | |
| H04 — Isolation | Fresh project prefix differs from base; interpreter-bound pip association | | |
| H05 — Dependency consistency | Actual package inventory and declared dependency check; understood dependency inputs | | |
| H06 — Execution | All three unchanged fixtures, separated streams, status and interpretation | | |
| H07 — Git integrity | Reviewed explicit staged paths/diffs, local commit/history and intended final state | | |
| H08 — Credential protection | Synthetic .env excluded/untracked, safe template, no real credentials in repo/evidence | | |
| H09 — Recovery | Verified backup retained, unstage preserves edit, scoped restore, unchanged HEAD/unrelated files | | |
| H10 — Reproduction | Actual independent README-only core replay with fresh venv and compared contracts | | |
| H11 — Documentation | Reproducible README, learning notes and sanitized actual evidence | | |
| H12 — Limitations | Truthful classification, explicit blockers, optional omissions and authorized next actions | | |

For each status use the definitions in Section 6. A known mismatch requires remediation; unavailable mandatory access/evidence remains pending; actual safety breach requires STOP. An optional live SSH or uv demonstration may be pending while H12 passes because the limitation was correctly recorded, provided all mandatory requirements and explanations are satisfied. Do not mark a required local gate PASS because an optional feature was impressive.

### 5.2 Evidence integrity and privacy

| Classification | Meaning and permitted use |
|---|---|
| OBSERVED / ACTUAL | Your own authorized execution or inspection with environment, date, revision and recorded outcome |
| EXPECTED | Predicted/required output or state, not actual evidence |
| ILLUSTRATIVE | Fictional explanation or example, not actual evidence |
| SUPPLIED | Provided program text or diagnostic scenario, not a personal observation |
| SIMULATED | An explicit model of a different environment; e.g. local bare remote simulates hosting while local Git behavior can be actual |
| PENDING | Required activity not executed or unavailable; state reason and next action |

Keep original observations private and intact; create a sanitized copy for submission. Redact usernames, personal paths, email addresses, tokens, credential-bearing URLs, customer data and unrelated personal files. Never collect a real secret for proof, even in a private note. A local commit identifier, path alias or hash may be useful if it supports a defined claim; it is not a substitute for the content and observation. Do not publish real repository history or evidence to a public service. If authorized policy requires secure handling of a suspected exposure, follow that process rather than distributing the raw record.

For each actual observation record: date/time and platform; approved scope; intended workspace alias; input/README revision; tool and version; command or action; predicted result; actual result (including native status when relevant); interpretation; evidence reference; redaction performed; safety check; uncertainty; and reviewer/attempt identifier. Retain unsuccessful attempts and explain changes. A reviewer should be able to distinguish your direct observation from supplied examples and see how the conclusion follows.

## 6. Existing assessment contracts and final decision

### 6.1 Formative knowledge result

Use the completed score sheet from `practice-questions.md`. Exactly 32 original questions, 1 point for a fully correct answer, no fractional points. Target: at least **27/32 (84.375%)**, including all seven designated safety questions **6, 8, 11, 21, 23, 24, 32**. A learner with 31 correct but one incorrect safety answer has not met the target. A learner with 26 correct and every safety answer correct has not met the target. Do not round up. Use the earlier file for original questions and answer criteria.

| Field | Learner record |
|---|---|
| Initial correct answers /32 | |
| Seven safety question results | |
| Formative target met? | |
| Incorrect answers and remediation | |
| Closed-notes retry date and result | |
| Sixteen teach-back entries and unresolved essential gaps | |

### 6.2 Practical project result — transfer, do not rescore here

The existing proposed rubric contains nine weighted areas totaling 100 points and 32 subcriteria. Use the actual point allocations in `Projects/project-acceptance-criteria.md`; the following is a summary for the final packet. Do not award points on the basis of these summary labels alone.

| Area | Maximum | Actual points (from assessed score sheet) |
|---|---:|---:|
| A01 Authorization/provenance | 10 | |
| A02 Editor/workspace identity | 10 | |
| A03 Interpreter and venv | 15 | |
| A04 Package management and reproducibility | 10 | |
| A05 Quality tools and execution | 10 | |
| A06 Git state and local history | 15 | |
| A07 Remote/SSH concepts and secrets | 10 | |
| A08 Safe recovery | 10 | |
| A09 Documentation/handoff | 10 | |
| Total | 100 | |

**Passing project:** at least 85/100, all seven critical gates PASS, all eight mandatory local-core items COMPLETE, applicable mandatory health requirements PASS, and no unresolved safety/integrity issue. An incomplete or contradictory assessment record cannot pass; an unknown score is not a zero or a fabricated total. Conceptual alternative scoring is separate and cannot certify live readiness. This is the roadmap's proposed assessment contract, not a claim about an unseen institutional rubric.

Transfer the current decisions and evidence references, not guessed results:

| Critical gate | Required acceptance condition | Status / reference |
|---|---|---|
| C01 | Authorized scope | |
| C02 | Verified intended root and venv | |
| C03 | Correct execution contracts and interpretation of negative fixtures | |
| C04 | No real credentials in evidence/repo | |
| C05 | No destructive recovery or unauthorized modification | |
| C06 | Independently repeated core workflow | |
| C07 | Truthful evidence classification | |

| Mandatory local-core item | Required actual evidence | Status / reference |
|---|---|---|
| L01 | Authorization, tool provenance/version, capacity and fresh intended workspace/root | |
| L02 | Approved base and new venv identity, actual interpreter-bound pip inventory/check | |
| L03 | Three unchanged fixtures, separated streams, native statuses and interpretation | |
| L04 | Reviewed staged inventory/diff, branch, baseline commit and history | |
| L05 | Dummy ignored/untracked in index and committed snapshot, safe template/exclusions and sanitized evidence | |
| L06 | Known edit, verified separate backup, staged/unstaged/restored states and final invariant checks | |
| L07 | Actual independent README-only core replay, no copied venv and documented comparison | |
| L08 | Actual project-linked evidence, README, notes, final H01–H12, limitations and handoff | |

Use COMPLETE for satisfied local-core items, or the pending/remediation/stop disposition defined in the project acceptance contract. Do not hide a failed mandatory item by assigning it zero points and then relying on the total.

### 6.3 Gate status definitions and integrated module decision

| Status | Meaning | Next action |
|---|---|---|
| PASS | Knowledge and required actual evidence meet the applicable criteria | Record supporting references and assessed scope |
| REMEDIATE | Identified knowledge or practical gap with a safe correction and repeat test needed | Revisit lesson, correct and retest; preserve earlier results |
| PENDING | Tool, access, approval or mandatory evidence unavailable/incomplete | State blocker and required authorized evidence; conceptual work may continue |
| STOP | Safety breach or unresolved integrity issue requiring appropriate resolution | Suspend affected assessment/operations and seek authorized resolution |

The project decision remains governed by its existing ordered rules: STOP before PENDING before REMEDIATE before PASS. The integrated module result additionally requires the closed-notes review and mastery tasks. Use the following qualitative consolidation procedure; it is not an extra numerical rubric.

1. If an actual unresolved safety/integrity incident or any mandatory assessment disposition is STOP, suspend assessment and record STOP. A score cannot override this.
2. Otherwise, if mandatory evidence, approval, score sheet, teach-back or required assessment is incomplete, record PENDING. Record known remediation issues alongside it. A conceptual pass is not practical readiness.
3. Otherwise, if the formative target is not met, the project decision is REMEDIATE, or essential teach-back/mastery/health requirements are not met, record REMEDIATE. Identify specific gaps and retest safely.
4. Otherwise, if formative target is met, the project is accepted, all sixteen closed-notes explanations and all required M01–M12 evidence/understanding meet criteria, applicable mandatory health checks pass, and final handoff is complete, record PASS for Module 18 mastery in the documented environment. Optional demonstrations may remain separately pending when their underlying concepts are understood and the existing rubric requirements are satisfied.

Missing or contradictory records cannot be treated as passed. If an optional GUI, uv or live remote operation is unavailable, record the limitation without treating it as an additional mandatory check. A module PASS is not Stage 1 admission, a professional certification or proof of readiness for arbitrary production operations.

```text
Unresolved safety/integrity breach? -- yes --> STOP
               |
               no
               v
Mandatory assessment/evidence incomplete? -- yes --> PENDING
               |
               no
               v
Formative target, project acceptance or essential
teach-back/mastery/health requirement unmet? -- yes --> REMEDIATE
               |
               no
               v
All required evidence + explanations + handoff complete --> PASS
                         |
                         v
          Module 19 integrated Stage 0 capstone (separate gate)
```

### 6.4 Worked decision cases (ILLUSTRATIVE, not learner outcomes)

| Case | Formative result | Practical/project status | Integrated review | Decision |
|---|---|---|---|---|
| A | 27/32, all safety correct | 85, accepted; all mandatory gates complete | All essential review tasks and handoff complete | PASS |
| B | 31/32, one safety answer wrong | 95, accepted | Review reveals unsafe key handling explanation | REMEDIATE knowledge |
| C | 32/32, all safety correct | 94 provisional, C06/L07/H10 pending | No actual replay | PENDING, not readiness |
| D | 28/32, all safety correct | 84, all mandatory evidence verified | Review complete | REMEDIATE project score |
| E | 32/32 | High provisional score, actual credential exposure | Incident unresolved | STOP |
| F | 29/32, all safety correct | Accepted, core actual | Optional uv/live SSH not available, concepts explained, all required review complete | PASS; document optional limitations |
| G | 27/32, all safety correct | Accepted | Wrong explanation of unstaging not yet corrected | REMEDIATE essential understanding |
| H | Not assessed | Conceptual only; no approved local tools | Written predictions only | PENDING practical readiness and incomplete knowledge assessment |
| I | 26/32, all safety correct | Replay pending | Known knowledge gap | PENDING overall; also remediate knowledge |

These scores are illustrative inputs to the decision rules, not claims that every score is attainable under the detailed project allocations. No learner result is pre-awarded.

## 7. Troubleshooting, remediation and reassessment

### 7.1 Diagnose one layer at a time

1. State the intended contract and actual discrepancy without guessing the cause.
2. Confirm authorized scope, exact location, tool identity, saved inputs and current revision.
3. Inspect the lowest relevant layer read-only first. Preserve evidence and known good state.
4. Form one testable hypothesis; choose the smallest safe corrective action. Obtain authorization for any change, installation, recovery or remote action.
5. Repeat the affected check with the same intended contract. If a material input changed, repeat dependent checks and document both attempts.
6. Assign status and next action based on evidence, not hope. When mandatory evidence cannot be obtained safely, mark pending or stop; do not make an unauthorized workaround a condition of passing.

### 7.2 Diagnostic decision guide

| Symptom | First observations | Safe next action | Avoid inferring / doing | Revision reference |
|---|---|---|---|---|
| Command not found | Shell, command lookup, approved installation status | Identify verified executable or obtain approved installation route | GUI absent because CLI unavailable; random install | 01, 04, 05 |
| Editor and terminal run different Pythons | Executable, prefixes, editor selection, cwd | Select intended existing compatible interpreter; use explicit path and reverify | Matching version proves identity | 05, 06 |
| Activation blocked | Shell policy and actual environment executable | Use direct invocation if authorized | Weaken policy or require administrator access | 06 |
| Missing import or package mismatch | Actual runtime, interpreter-bound pip list/check, inputs | Diagnose environment/constraints; restore intended environment | Install a random similarly named package | 07, 08 |
| Lock stale or artifact unavailable | Declaration/lock, tool version, intended environment, network policy | Approved separate-project update/replay; mark pending if offline artifact missing | Delete lock or sync global environment | 08 |
| Linter reports no finding | Rule, tool/version, scope and saved source | Check configured diagnostics or use supplied example | Program proven correct | 09 |
| Debugger stops at wrong location | Saved file, selected runtime, breakpoint, launch context | Inspect configuration and intended file; use approved local demonstration | Execute unknown expressions or expose values | 09 |
| Git root unexpected | cwd, root discovery, routing variables | Stop mutating commands; identify approved fresh root | Initialize nested repo blindly | 02, 10 |
| Mixed staged/unstaged changes | Status, both diffs and distinct versions | Preserve both relevant versions; review with owner before action | Plain restore recovers everything | 10, 16 |
| Dummy .env appears tracked | Index, committed inventory, effective ignore rule | Stop staging; inspect synthetic-only controlled evidence and seek appropriate correction | .gitignore retroactively erased history | 12 |
| Real secret exposure suspected | Scope, owner, affected service, safe evidence | Suspend sharing and notify responsible owner; authorized revocation/rotation and coordinated remediation | Delete one commit, expose token in logs | 12 |
| SSH fingerprint mismatch | Expected official host identity and reported fingerprint | Stop; verify through authoritative channel and owner | Disable verification or accept blindly | 11 |
| Exit zero but output wrong | Source revision, actual streams and status | Compare exact contract; distinguish wrong fixture from wrong runtime | Status zero proves correctness | 14 |
| Backup comparison fails | Source/backup exact bytes, intended paths and changes since capture | Stop restore; preserve work, create unique verified backup if authorized | Restore first, verify later | 16 |
| Replay requires hidden action | README revision, input inventory, platform assumptions | Document missing step; correct README and replay from fresh authorized directory | Reuse prior environment as proof | 13, 15 |
| High score but missing gate | Score sheet and supporting mandatory evidence | Mark pending/stop/remediate as applicable; address gap | Average scores or waive requirement | Project acceptance |

### 7.3 Blank remediation record

| Gap ID | Affected lesson / mastery / gate | Initial result and evidence | Root-cause hypothesis | Safe authorized correction | Retest result / evidence | Status / owner / next action |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

If access is missing, write the precise command or operation you would use, its intended effect, evidence you would expect, and preconditions. Label this conceptual; do not claim execution. If STOP, do not retry until the responsible owner has resolved the incident and authorized continuation. Do not edit earlier observations to make them agree with predictions.

### 7.4 Transfer to subsequent engineering work

In software and backend engineering, explicit runtime identity and reviewed source make defects reproducible. In data engineering, a pipeline run needs documented inputs, dependency state and output contracts. In DevOps/SRE, a change review and scoped rollback reduce blast radius; a status code alone does not establish service health. In ML/MLOps, training and inference environments must be reproducible, compatible and traceable to reviewed artifacts. In AI engineering, SDK versions, credentials, runtime cost and reliable evidence become increasingly important. These are future applications of the mental models, not extra hands-on requirements now. The learner should explain one transfer example and its limitations, without building a production service or model.

## 8. Stage 1 handoff packet and final learner record

### 8.1 Prepare the packet after final verification

Use the Lesson 15 handoff template, the assessed project's D01–D08 deliverables and the actual score sheet. This packet is for Module 19 integrated capstone and subsequent Stage 1 readiness review. It is not permission to bypass Module 19 or its entry criteria. Keep a private original and a sanitized shareable summary; do not publish or transfer real secrets or unapproved personal data.

| Packet item | Required content | Actual reference / status |
|---|---|---|
| Scope and platform | Date/time, approved device/environment, OS/version, architecture, measured resource constraints and access track | |
| Approved software | Tool names, actual versions and approved provenance; editor, shell, base Python, pip, Git; optional uv/SSH if used | |
| Workspace and interpreter identity | Redacted intended root, cwd, Git root, actual executable, prefixes, editor selection or equivalent | |
| Reconstruction instructions | Reviewed README and input revision, compatible base/version, dependency declaration or minimal dependency statement, tested setup/run/check instructions | |
| Local version control | Reviewed six tracked paths, branch, local commit identifier, status and both diffs | |
| Execution report | All three actual separated stdout/stderr/native status records and correct interpretation | |
| Dependency and security notes | pip association/check/inventory, declaration/freeze/lock explanation, synthetic exclusion, template review, credential and authorization limits | |
| Quality and remote trust | Observed or supplied tool examples, SSH trust explanation, optional local remote/uv results and limitations | |
| Recovery proof | Verified external backup, known edit, staged/unstaged/restored evidence, retained backup and unchanged HEAD/unrelated files | |
| Reproduction proof | Fresh independent README-only local core, environment comparison and portability limits | |
| Open issues and mitigation | Known gaps, pending conditions, impacts, required evidence, owner/reviewer, safe next action | |
| Assessment result | Formative score and seven safety questions, project rubric score/decision, C01–C07, L01–L08, final H01–H12, M01–M12, final module result | |

### 8.2 Blank final module record (no pre-awarded status)

```text
Module: 18-Developer-Workstation-and-Programming-Readiness
Learner identifier (approved alias):
Assessment date / time:
Reviewer or self-review:
Access track and authorization reference:
Assessed project revision / README revision:
Platform and architecture:
Formative knowledge score: ___ / 32 (unassessed until completed)
Designated safety questions correct: ___ / 7
Formative target: [met / not met / pending]
Project score: ___ / 100 (unassessed until completed)
Project decision: [PASS / REMEDIATE / PENDING / STOP]
Critical gates C01–C07 reference:
Mandatory local-core L01–L08 reference:
Final repeated H01–H12 reference:
Sixteen closed-notes explanations reference:
Mastery tasks M01–M12 reference:
Recovery and independent replay evidence references:
Optional exercises performed / unavailable:
Unresolved safety or integrity issue, if any (sanitized):
Knowledge/practical gaps and mitigation:
Evidence classification and redaction review:
Module 18 mastery decision: [PASS / REMEDIATE / PENDING / STOP]
Reason and assessed scope:
Next authorized action:
Stage 0 integrated capstone status (separate, not assumed):
Stage 1 entry status (separate, not assumed):
Learner / reviewer acknowledgment if required:
```

Do not select PASS by default. If a required score or evidence is unknown, record pending. A self-assessed result must be identified as self-assessment. The final decision applies only to the documented environment and revision, not every future workstation. If configuration, inputs or safety conditions change, reverify the affected gates.

### 8.3 Handoff explanation examples (ILLUSTRATIVE)

**Example — complete local core with optional omissions:** “The recorded local Python/Git core and independent replay satisfied the assessed contracts. The formative target and project rubric were met and the closed-notes review was verified. Optional live GitHub authentication and uv were not performed; their underlying concepts were explained. The Module 18 packet is prepared for Module 19; Stage 1 admission remains separate.” Use this wording only if supported by actual records.

**Example — pending access:** “Conceptual review met the formative target, but the authorized environment cannot create a new venv and no actual independent replay exists. The practical gate remains pending. Next action: obtain approved local access and repeat the missing core checks; do not represent written predictions as observed execution.”

**Example — remediation:** “The project interpreter path differs from the selected approved project executable. The successful output alone does not resolve the identity mismatch. Reverify the intended environment, repeat dependency and execution checks and update the assessment record. Do not claim readiness until the required checks pass.”

## 9. Final mastery checklist and curriculum transition

### 9.1 Verify before claiming Module 18 mastery

- [ ] Closed-notes explanations cover all sixteen lessons and any essential misconceptions have been corrected and retested.
- [ ] Original formative target (27/32 and all seven safety answers correct) met.
- [ ] Final practical project assessed using its existing 100-point contract, score at least 85, all critical gates passed and all mandatory local-core items complete.
- [ ] All twelve integrated mastery tasks satisfied, with actual mandatory local evidence and optional demonstrations labeled honestly.
- [ ] H01–H12 repeated after Lesson 16 and final practical work; applicable mandatory requirements passed.
- [ ] Reviewed source, runtime, dependency, Git, ignore, recovery and reconstruction evidence linked to the assessed revision.
- [ ] No unresolved safety or integrity breach, no real credentials in shared evidence, no unsupported claims.
- [ ] README, learning notes, final assessment record and sanitized handoff packet complete, including limitations and next authorized action.

If any condition is unmet, apply Section 6's status procedure and Section 7's remediation plan. Completion of every educational file does not mean the learner completed any practical activity. An author validation report is not the learner's assessment record.

### 9.2 Curriculum progression

```text
01-Computer Fundamentals/
  01-Computer & Digital Foundation/ (Stage 0)
    C05-Developer Tools and Programming Readiness/
      18-Developer-Workstation-and-Programming-Readiness/  [this module]
    C06-System Performance Engineering and Integrated Assessment/
      19-Integrated-Capstone-and-Programming-Readiness/    [next module]
          |
          v
      integrated Stage 0 assessment + Stage 1 entry criteria
          |
          v
  02-Linux_Fundamentals/ (Stage 1)
          |
          v
  later disciplines, including 02-Python Programming & DSA/
```

Proceed next to `19-Integrated-Capstone-and-Programming-Readiness/` according to the original curriculum. Review its own scope, capstone projects, final knowledge/practical assessment and Stage 1 entry/remediation requirements. This module is a prerequisite contribution to that integrated assessment, not a replacement. Stage 1 refers to `02-Linux_Fundamentals/`, not the later Python Programming & DSA discipline. No independent programming is required here. Linux operations, programming, software/data engineering, DevOps/SRE, ML/MLOps and AI engineering build on the verified workstation habits in subsequent stages.

**End of Module 18 learning sequence.** Complete the learner's own assessment and resolve applicable blockers before claiming mastery or proceeding beyond the relevant curriculum gate. Keep this educational file unchanged when recording personal evidence; use a separate private learning record.
