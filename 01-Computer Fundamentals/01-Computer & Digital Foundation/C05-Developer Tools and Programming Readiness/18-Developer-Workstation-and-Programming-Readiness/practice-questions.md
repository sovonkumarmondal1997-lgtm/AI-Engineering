# Module 18 — Practice Questions

**Module:** Developer Workstation and Programming Readiness  
**Parent category:** C05-Developer Tools and Programming Readiness  
**Parent stage:** 01-Computer & Digital Foundation (Stage 0)  
**Purpose:** Module-wide formative knowledge assessment; not a practical certification or project grading sheet.

## 1. Assessment instructions

This assessment consolidates the sixteen theory files, two laboratories and the final project. There are exactly **32 scored questions**, two per theory file. Attempt them in order without opening the answer key. Explain your reasoning, not just a definition. Use diagrams, state tables or short written descriptions when they make your answer clearer. Do not write an independent Python algorithm; the module concerns verified workstation readiness.

**Before beginning:** Review prerequisite concepts (files, paths, processes, permissions, streams, networking and evidence) and complete the applicable module learning activities. Keep actual notes in your approved private study location. A conceptual response is valid on any access track; do not run commands merely to answer a knowledge question. Access track A permits the full approved local setup, B uses equivalent approved editor/terminal tools, C is conceptual-only until tools/access are authorized, and D adds optional uv or GitHub/SSH exercises. Missing live access does not make a conceptual answer incorrect; it cannot certify practical readiness.

### 1.1 Formative target and scoring

- Award **1 point per fully correct answer** (all essential concepts and reasoning in the marking criterion); otherwise 0. Equivalent accurate explanations earn credit. Record partial understanding as a revision note, not fractional marks. Incorrect or unsafe advice means that answer is not correct.
- Original formative target: **at least 27 of 32 correct (84.375%)**, including all seven designated safety questions **6, 8, 11, 21, 23, 24, 32**. Do not round 26 correct up to a pass. All questions have equal weight.
- The knowledge result is a formative learning signal, not the separate 100-point project assessment. The project requires at least 85 points plus all critical gates and actual local-core evidence; the final mastery file and Module 19 capstone remain separate requirements.
- The safety designations are identifiers for this quiz only, not replacements for C01–C07, L01–L08 or H01–H12.
- If fewer than 27 answers are correct, or even one designated safety question is incorrect, revise the associated lessons and answer equivalent prompts independently before progressing to the final module review. If a practical safety incident exists, STOP and follow authorized remediation rather than trying to compensate with knowledge scores.

### 1.2 Answer and evidence protocol

1. Read each question. Write your own answer and reasoning before checking Section 3.
2. Mark uncertain answers honestly. Predict any example outcomes before comparing with the model answer.
3. If referring to provided examples, use SUPPLIED for given fixtures, EXPECTED for required or predicted results, ILLUSTRATIVE for fictional examples, OBSERVED only for actual authorized inspection/execution, and PENDING for required evidence not yet collected.
4. Review each answer using the marking criterion. Record the score, misconception and source lesson to revisit in Section 4.
5. If a practical confirmation is useful, perform it only within an authorized disposable workspace, with known synthetic inputs and the precautions in `Labs/README.md`. Never install tools, access remotes, change machine policies, handle real credentials, overwrite files or discard edits merely to answer the questions. Stop if the root, scope, tool or file state is unexpected. Use supplied/paper examples when access is unavailable.

## 2. Questions — attempt before reading the answer key

**S** marks a designated safety question. The marking designation does not reveal its answer. The questions retain the original numbering and wording.

### 2.1 Lesson 01 — Editor ide vscode and integrated terminal

Review file: `01-editor-ide-vscode-and-integrated-terminal.md` (after attempting).

**Q01.** Is VS Code the Python interpreter? Describe the execution path.

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q02.** Why can an integrated terminal have a different cwd than a separate terminal?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.2 Lesson 02 — File tree workspaces and project structure

Review file: `02-file-tree-workspaces-and-project-structure.md` (after attempting).

**Q03.** How does a workspace differ from a repository?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q04.** Why does `hello.py` fail when invoked from the wrong folder?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.3 Lesson 03 — Extensions and trusted editor configuration

Review file: `03-extensions-and-trusted-editor-configuration.md` (after attempting).

**Q05.** What is the difference between an editor extension and a Python package?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q06 (S).** Does a verified publisher/signature prove an extension is safe?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.4 Lesson 04 — Install and verify python interpreter from trusted source

Review file: `04-install-and-verify-python-interpreter-from-trusted-source.md` (after attempting).

**Q07.** Which sources are appropriate for base Python installation?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q08 (S).** Why not replace the Linux system interpreter to upgrade a project?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.5 Lesson 05 — Python versions interpreter selection and path

Review file: `05-python-versions-interpreter-selection-and-path.md` (after attempting).

**Q09.** Why can two Python commands with identical versions import different libraries?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q10.** Is PATH the same as `sys.path`?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.6 Lesson 06 — Virtual environments and dependency isolation

Review file: `06-virtual-environments-and-dependency-isolation.md` (after attempting).

**Q11 (S).** What is the purpose of `.venv` and what does it not isolate?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q12.** Is activation required to run venv Python?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.7 Lesson 07 — Pip uv and package manager roles

Review file: `07-pip-uv-and-package-manager-roles.md` (after attempting).

**Q13.** What does `python -m pip --version` help verify?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q14.** Why is uv more than a pip replacement in project mode?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.8 Lesson 08 — Reproducible environment and lockfile awareness

Review file: `08-reproducible-environment-and-lockfile-awareness.md` (after attempting).

**Q15.** What differs between a declaration, a freeze snapshot and a lockfile?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q16.** Does a lock guarantee identical behavior on all machines?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.9 Lesson 09 — Formatter linter and debugger purpose

Review file: `09-formatter-linter-and-debugger-purpose.md` (after attempting).

**Q17.** Match formatter, linter and debugger to three different tasks.

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q18.** Why does an absent lint warning not establish correctness?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.10 Lesson 10 — Git local repositories commits and working tree

Review file: `10-git-local-repositories-commits-and-working-tree.md` (after attempting).

**Q19.** What are the working tree, index and commit?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q20.** Does a local commit automatically upload to GitHub?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.11 Lesson 11 — Github remote repositories and ssh keys basics

Review file: `11-github-remote-repositories-and-ssh-keys-basics.md` (after attempting).

**Q21 (S).** Which SSH key may be registered with GitHub? What verifies the server?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q22.** Does a local bare remote prove SSH authentication?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.12 Lesson 12 — Gitignore secrets and safe version control

Review file: `12-gitignore-secrets-and-safe-version-control.md` (after attempting).

**Q23 (S).** Why does `.gitignore` not remove a tracked secret from history?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q24 (S).** What is the first response to a genuinely exposed credential?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.13 Lesson 13 — Readme documentation and learning notes

Review file: `13-readme-documentation-and-learning-notes.md` (after attempting).

**Q25.** What should a minimal reproducible README contain?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q26.** How should hypothetical command output be labeled?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.14 Lesson 14 — Run a provided hello world and inspect exit status

Review file: `14-run-a-provided-hello-world-and-inspect-exit-status.md` (after attempting).

**Q27.** What is the difference between stdout, stderr and status?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q28.** Why does `wrong.py` fail the contract even with status 0?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.15 Lesson 15 — Workspace health check and stage 1 handoff

Review file: `15-workspace-health-check-and-stage-1-handoff.md` (after attempting).

**Q29.** Which checks belong to a complete workspace health report?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q30.** Does Module 18 alone certify Stage 1 readiness?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

### 2.16 Lesson 16 — Git diff status and safe change recovery

Review file: `16-git-diff-status-and-safe-change-recovery.md` (after attempting).

**Q31.** Which diff compares the index with HEAD, and which compares working tree with index?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

**Q32 (S).** Does `git restore --staged -- README.md` discard the working file edit after a baseline commit? What safeguards precede file restore?

Your answer and reasoning: ______________________________

Confidence (high / medium / low): ______________________________

---

## 3. Answer key — open only after attempting all questions

Each answer contains the expected concept, a worked example or evidence interpretation, a marking criterion and a misconception checkpoint. Command examples are reference snippets, not a single script to execute. Paths assume an existing verified disposable workspace; shell commands are not interchangeable across platforms. All example outcomes are EXPECTED or ILLUSTRATIVE, not observations from your workstation. Use the full lesson and lab safety procedures before any practical confirmation.

### 3.1 Lesson 01 — answers 01–02

Revision file: `01-editor-ide-vscode-and-integrated-terminal.md`

#### A01

**Model answer:** No. VS Code edits and saves source; it can request execution through an extension, task or integrated terminal. The shell resolves a command and the OS creates a process that runs the selected Python executable. Python interprets the supplied instructions and produces output and a termination status. Other editor launch paths may not involve an interactive shell.

**Example / reasoning:** A file containing `print("Hello, Module 18!")` does not run merely because it is open in an editor. In a verified terminal, `./.venv/bin/python hello.py` requests execution by the environment interpreter on Unix-like systems.

**Award 1 point if:** Identifies editor, shell, OS/process and interpreter as distinct; describes the execution chain and distinguishes saving from executing.

**Misconception to correct:** An installed Python extension is not the Python interpreter.

**Independent retry prompt (unscored):** Draw the execution path when an approved editor requests a run rather than typing a command.

#### A02

**Model answer:** Each shell process has its own current working directory (cwd) and environment. The integrated terminal may start in the workspace folder or another configured location, whereas an external terminal may start elsewhere. Navigating in one shell normally does not change the other shell.

**Example / reasoning:** Use `pwd` in Bash/zsh or `Get-Location` in PowerShell in each terminal. Inspect each actual result rather than assuming that the file open in the editor sets the shell cwd.

**Award 1 point if:** Explains independent cwd and shell environment, possible editor initialization and how to compare actual locations.

**Misconception to correct:** Opening a file is not equivalent to changing the terminal directory.

**Independent retry prompt (unscored):** Explain why two terminals in the same editor can point to different folders.

### 3.2 Lesson 02 — answers 03–04

Revision file: `02-file-tree-workspaces-and-project-structure.md`

#### A03

**Model answer:** A workspace is an editor context for opening files or folders and applying settings. A repository is a Git history and state boundary, including its metadata, index and commits. An ordinary folder can be a workspace without a repository; a workspace can include multiple repository roots.

**Example / reasoning:** An editor opens a practice parent containing project A and project B. Only A has an initialized repository. In the intended project directory, `git rev-parse --show-toplevel` identifies the actual working-tree root when Git can discover one.

**Award 1 point if:** Distinguishes editor context from Git boundary and gives an example showing neither implies the other.

**Misconception to correct:** The workspace name is not proof of repository identity.

**Independent retry prompt (unscored):** An editor displays a parent folder of a nested Git project. Identify the two boundaries.

#### A04

**Model answer:** A relative argument such as `hello.py` is resolved from the launched process's cwd. If the file is not there, Python may fail to open it; another file of the same name might instead be executed. This is a path problem, not necessarily a Python installation problem.

**Example / reasoning:** Compare the terminal cwd with the saved file location using `pwd` and `ls -a`, or `Get-Location` and `Get-ChildItem -Force`. Verify the intended file and interpreter before running again.

**Award 1 point if:** Explains relative path resolution and proposes safe inspection of cwd and filename before retry.

**Misconception to correct:** Do not reinstall Python because a relative script path fails.

**Independent retry prompt (unscored):** Explain why running the same command from a sibling folder can produce different behavior.

### 3.3 Lesson 03 — answers 05–06

Revision file: `03-extensions-and-trusted-editor-configuration.md`

#### A05

**Model answer:** An editor extension adds features to the editor or its extension host, such as syntax support or interpreter selection. A Python distribution package is installed into a Python environment and may provide importable modules or command-line tools. Some extensions use Python packages, but installing an extension does not guarantee a package is installed into the selected runtime.

**Example / reasoning:** A Python language-support extension may display completions while the project interpreter still lacks a particular library. Verify package state with the intended interpreter's `-m pip list`, not the editor extension list.

**Award 1 point if:** Explains the two installation scopes and why one does not prove the other.

**Misconception to correct:** Editor support for a library is not proof of runtime availability.

**Independent retry prompt (unscored):** Identify which environment must contain an importable package for the supplied program.

#### A06 — designated safety question

**Model answer:** No. Publisher verification and signatures are provenance and integrity signals, not guarantees of harmless behavior. Extensions may run code or access workspace resources within their permissions. Review the actual publisher identity, requested capabilities, necessity, version, update history, organizational policy and workspace trust. Stop at unexpected security prompts.

**Example / reasoning:** A signed extension that asks to access unrelated files or run unfamiliar commands still requires review. Use a minimal approved extension set, keep untrusted workspaces restricted, and do not bypass warnings or install solely because of a badge.

**Award 1 point if:** Explicitly rejects automatic trust; explains what provenance signals do and do not establish; requires authorization and behavior/scope review.

**Misconception to correct:** Verified publisher ≠ verified safety. Do not accept a badge as permission to execute unknown code.

**Independent retry prompt (unscored):** Explain what you would check before adding an unfamiliar extension on a managed workstation.

### 3.4 Lesson 04 — answers 07–08

Revision file: `04-install-and-verify-python-interpreter-from-trusted-source.md`

#### A07

**Model answer:** Choose an official Python distribution appropriate to the supported release, an authorized OS distribution package, or an approved enterprise software channel. Verify the intended platform, architecture, version compatibility and publisher integrity instructions. Prefer already approved compatible tools.

**Example / reasoning:** An approved Linux distribution package may be preferable to installing an unrelated executable; Windows and macOS installation procedures vary by release and architecture. After an authorized install, verify version and executable location in a fresh terminal.

**Award 1 point if:** Names trusted routes and includes compatibility, authorization and post-install identity checks.

**Misconception to correct:** A copied command or a top-ranked download result is not a provenance check.

**Independent retry prompt (unscored):** Choose a safe installation route for a restricted lab machine whose Python is missing.

#### A08 — designated safety question

**Model answer:** Distribution-managed Python may be used by OS tools and package-management components. Replacing the executable or changing its managed packages outside approved procedures can break those components. Use an approved alternate compatible interpreter and project-specific virtual environment instead.

**Example / reasoning:** If an approved system Python is older than a future project requires, record that compatibility constraint and seek an authorized alternative. A venv uses the chosen base Python; it does not independently upgrade it. Do not overwrite system files or bypass externally managed environment protection.

**Award 1 point if:** Explains OS dependency risk and a safe alternate interpreter/isolation strategy without bypassing system protections.

**Misconception to correct:** A new project does not authorize modification of a system interpreter.

**Independent retry prompt (unscored):** Describe the safe response when a future dependency requires a newer Python than the managed OS version.

### 3.5 Lesson 05 — answers 09–10

Revision file: `05-python-versions-interpreter-selection-and-path.md`

#### A09

**Model answer:** Version strings describe a release, not an installation identity. Two executables can have the same version but different prefixes, module search paths, installed distributions, architecture or environment configuration. Imports depend on the actual runtime and its search path.

**Example / reasoning:** In a normal venv, `sys.prefix` identifies that environment while `sys.base_prefix` identifies its base installation. Compare `sys.executable`, both prefixes, and interpreter-bound package inventory in the two approved shells.

**Award 1 point if:** Explains same-version/different-installation distinction and identifies useful runtime checks.

**Misconception to correct:** Matching `--version` alone does not establish matching installed packages.

**Independent retry prompt (unscored):** Two 3.x interpreters report the same release but different prefixes. Explain the possible import mismatch.

#### A10

**Model answer:** No. PATH is an OS/shell environment variable consulted for external command lookup (shell functions, aliases and other rules can also affect resolution). `sys.path` is the Python runtime list of locations searched for modules, subject to the import machinery and configuration.

**Example / reasoning:** A shell may find a different `python` after activation changes PATH. Python then initializes its own module search path. Inspect `sys.executable` and `sys.path` rather than assuming that editing PATH installs a library.

**Award 1 point if:** Distinguishes executable lookup from module lookup and gives an example of their relationship.

**Misconception to correct:** Adding a folder to PATH is not the same as adding a Python import location.

**Independent retry prompt (unscored):** Explain which lookup is involved when the shell cannot find Python versus when Python cannot import a module.

### 3.6 Lesson 06 — answers 11–12

Revision file: `06-virtual-environments-and-dependency-isolation.md`

#### A11 — designated safety question

**Model answer:** A standard project `.venv` gives Python an environment-specific prefix and, by default, separate installed third-party packages. It is based on an existing compatible interpreter. It does not isolate OS identity, files, network, devices, permissions, processes or malicious behavior; configuration such as system-site-packages can reduce dependency isolation.

**Example / reasoning:** In a verified venv the prefix comparison `sys.prefix != sys.base_prefix` is normally true. This helps identify a venv, not establish security isolation. Untrusted Python code can still act with the running user's permissions.

**Award 1 point if:** States dependency isolation, shared base/OS relationship, and explicitly rejects treating venv as a security sandbox.

**Misconception to correct:** A venv is not a VM, container security boundary or privilege restriction.

**Independent retry prompt (unscored):** Explain why an untrusted program is still unsafe inside an otherwise correctly isolated venv.

#### A12

**Model answer:** No. Activation is a convenience that typically adjusts PATH and shell state. Directly invoking the environment's Python executable runs it without activation. Identify the executable and prefixes to prove which environment is used.

**Example / reasoning:** Unix-like: `./.venv/bin/python --version`. Windows PowerShell: `& .\.venv\Scripts\python.exe --version`. These require an existing verified environment in the intended cwd. If activation is blocked, use direct invocation rather than weakening security policy.

**Award 1 point if:** Explains activation as shell convenience, direct invocation as sufficient and safe alternative when blocked.

**Misconception to correct:** An activated-looking prompt is not proof of interpreter identity.

**Independent retry prompt (unscored):** Describe how to run the approved venv Python from a new terminal without activation.

### 3.7 Lesson 07 — answers 13–14

Revision file: `07-pip-uv-and-package-manager-roles.md`

#### A13

**Model answer:** It invokes pip as a module using the selected Python command. The version output typically includes pip's installed location and associated Python version, which helps detect a wrong target. Check the executable and prefixes as well; the version text alone is not conclusive.

**Example / reasoning:** For an existing Unix-like project venv use `./.venv/bin/python -m pip --version`; on PowerShell use `& .\.venv\Scripts\python.exe -m pip --version`. Inspect the reported location, then `-m pip check` for declared dependency consistency.

**Award 1 point if:** Explains binding to the invoking runtime, output location/version and need to inspect actual identity.

**Misconception to correct:** A bare `pip` command may target a different environment. A successful dependency check is not a security or correctness audit.

**Independent retry prompt (unscored):** Explain how to distinguish two pip installations when both report the same version.

#### A14

**Model answer:** uv includes pip-style package operations, but in project mode it can manage project metadata, dependency resolution, lockfiles, synchronization, Python selection/management and virtual environments. It is not identical to pip, and commands may modify project files or environment state.

**Example / reasoning:** A project can declare dependencies in `pyproject.toml`, resolve them into `uv.lock`, and synchronize a project environment. `uv lock --check` tests lock freshness; `uv sync --locked` may install or remove packages and fails if the lock needs updating. Use an authorized separate project and offline restrictions when required.

**Award 1 point if:** Explains project-mode functions beyond installation, distinguishes resolution/locking/sync and identifies mutation implications.

**Misconception to correct:** Do not treat uv project commands as read-only pip commands or assume they are mandatory.

**Independent retry prompt (unscored):** Describe why a team may choose project-mode uv rather than a manual list of pip installations.

### 3.8 Lesson 08 — answers 15–16

Revision file: `08-reproducible-environment-and-lockfile-awareness.md`

#### A15

**Model answer:** A declaration states requested dependencies and constraints. A freeze snapshot reports installed distributions and versions in one environment (default omissions depend on pip version). A lockfile records a selected resolution, typically including transitive dependencies and tool-specific platform/artifact metadata. A pinned list alone is not necessarily a full lockfile.

**Example / reasoning:** Illustrative: a declaration may allow `example-lib>=1,<2`; a freeze may show `example-lib==1.4`; a tool-specific lock may record that resolution together with related dependency selections. No actual library installation or valid public package name is implied by this example.

**Award 1 point if:** Distinguishes all three artifacts by purpose and origin; explains freeze is not necessarily a resolution/lock.

**Misconception to correct:** A package inventory is not automatically a reproducible environment specification.

**Independent retry prompt (unscored):** Compare what happens to the three records if a newly allowed dependency version becomes available.

#### A16

**Model answer:** No. A lock constrains dependency resolution, but Python version, OS, architecture, selected dependency markers, compatible wheels/builds, native libraries, hardware, inputs, external services and runtime configuration may still differ. A portable lock can encode alternatives rather than a single identical artifact on every machine.

**Example / reasoning:** Two compatible systems might use different platform-specific artifacts from the same lock. Recreate the environment from reviewed inputs, verify interpreter/platform and run the same output contracts. Record differences instead of asserting bit-identical behavior.

**Award 1 point if:** Explains lock scope and at least two remaining environmental differences; proposes verification of reconstructed behavior.

**Misconception to correct:** Locked dependencies ≠ guaranteed identical execution or complete security.

**Independent retry prompt (unscored):** Explain why identical dependency versions may not make Linux and Windows executions equivalent.

### 3.9 Lesson 09 — answers 17–18

Revision file: `09-formatter-linter-and-debugger-purpose.md`

#### A17

**Model answer:** A formatter normalizes source layout; a linter inspects source for configured static diagnostics; a debugger controls a running program and inspects state at breakpoints or steps. Behavioral tests compare actual behavior with expectations, which is a separate purpose.

**Example / reasoning:** In the supplied function containing `message="Hello"`, `unused = 1`, and `print(message)`, a formatter may normalize spacing, a configured linter may report an unused local variable, and a debugger at the print line can inspect `message`. Use copies for formatting changes and synthetic inputs only.

**Award 1 point if:** Correctly maps all three roles to concrete tasks without claiming the tools prove correctness.

**Misconception to correct:** A debugger does not automatically repair code; a formatter is not a behavior test.

**Independent retry prompt (unscored):** Classify a spacing inconsistency, a static unused-variable diagnostic and a surprising runtime value.

#### A18

**Model answer:** A linter checks only the rules, files and conditions for which it is configured. It may miss runtime state, input-dependent failures, missing behavior requirements or logic errors. Even a successful lint run does not establish the intended output contract.

**Example / reasoning:** The supplied `wrong.py` is syntactically valid and may receive no lint warning; it prints `Goodbye` instead of the required greeting. Check actual output and exit status against expected behavior.

**Award 1 point if:** Explains limited static analysis coverage and gives a behavior verification example.

**Misconception to correct:** No warnings is not equivalent to proof of program correctness.

**Independent retry prompt (unscored):** Describe how a well-formatted program with no warnings can still fail an output contract.

### 3.10 Lesson 10 — answers 19–20

Revision file: `10-git-local-repositories-commits-and-working-tree.md`

#### A19

**Model answer:** Working tree: current checked-out files, including possible local changes. Index/staging area: proposed snapshot for the next ordinary commit. Commit: recorded snapshot with metadata and parent relationship(s); HEAD normally refers to the checked-out branch tip, or directly to a commit when detached.

**Example / reasoning:** If README is edited, staged, then edited again, the index can contain an intermediate version while the working tree contains the newest edit. A normal commit records the staged version, not every current file.

**Award 1 point if:** Defines all three states and recognizes that staged and saved contents may differ.

**Misconception to correct:** Git add does not commit; a commit does not necessarily record all working changes.

**Independent retry prompt (unscored):** Identify all three versions when README is staged and edited a second time.

#### A20

**Model answer:** No. Creating a local commit records a snapshot in the local repository. Sending objects and updating a remote reference is a separate operation, usually `git push` to an authorized destination. A repository can have no remote at all.

**Example / reasoning:** The module's local repository works offline. An optional local bare remote can demonstrate push without GitHub or SSH. Inspect intended remote destinations before any authorized transfer.

**Award 1 point if:** Separates local commit from remote transfer and recognizes that no remote is required.

**Misconception to correct:** A commit identifier does not prove the commit exists on GitHub.

**Independent retry prompt (unscored):** Explain how a local commit can be present on one machine but absent from a remote.

### 3.11 Lesson 11 — answers 21–22

Revision file: `11-github-remote-repositories-and-ssh-keys-basics.md`

#### A21 — designated safety question

**Model answer:** Register the user's public SSH key with the intended account; keep the private key protected and local. The client verifies the server's host key/fingerprint against trusted current values from the service or administrator. User authentication and repository authorization are separate from server verification.

**Example / reasoning:** For GitHub, compare the presented host fingerprint with its current official fingerprint information before trusting an unfamiliar host. If it is unexpected or changes, stop and investigate through an authorized channel; do not accept blindly. Never paste private keys or credentials into chat, documentation, terminals or evidence.

**Award 1 point if:** Identifies public vs private user key, host key as server identity, trusted verification and stop on mismatch; no secret sharing.

**Misconception to correct:** The user public key is not the server host key, and authentication does not automatically grant repository write permission.

**Independent retry prompt (unscored):** Explain what to do when a remote presents an unexpected host fingerprint.

#### A22

**Model answer:** No. A bare repository on the same machine can receive or provide Git commits through a local filesystem path. It validates selected Git data-transfer/reference operations, not an SSH handshake, host identity, user key authentication, GitHub account access or remote permissions.

**Example / reasoning:** A successful clone from a local bare repository can be recorded as an observed local Git operation and a simulation of remote collaboration. Live SSH evidence remains pending or not attempted if unavailable or unauthorized.

**Award 1 point if:** Distinguishes local transport proof from live SSH/GitHub authentication and labels the evidence correctly.

**Misconception to correct:** The label remote in Git does not require an internet host.

**Independent retry prompt (unscored):** Identify which claims are justified by a successful local filesystem push.

### 3.12 Lesson 12 — answers 23–24

Revision file: `12-gitignore-secrets-and-safe-version-control.md`

#### A23 — designated safety question

**Model answer:** Ignore rules are primarily used to exclude eligible untracked files from ordinary tracking operations. They do not automatically remove a tracked file from the index or erase a previously recorded object or commit. A later deletion also does not erase earlier snapshots.

**Example / reasoning:** Use only a harmless tracked text fixture for this demonstration. Inspect tracked paths with `git ls-files` and the ignore decision for synthetic untracked paths with `git check-ignore -q -- .env` (status 0 means ignored for that path; inspect other nonzero errors). A real exposure requires incident response, not an ignore rule.

**Award 1 point if:** Explains both tracked-file limitation and historical retention; recognizes ignore is not secret remediation.

**Misconception to correct:** A clean status or newly added ignore rule is not proof that a secret is absent from Git history.

**Independent retry prompt (unscored):** Explain why a previously committed non-sensitive text file is still retrievable after a later ignore rule.

#### A24 — designated safety question

**Model answer:** Stop further sharing or transmission, notify the authorized credential owner/security team, and promptly revoke or rotate the affected credential through approved procedures. Do not collect or reproduce the secret. Assess impact and coordinate authorized cleanup, including repository history, clones, logs and other copies where applicable.

**Example / reasoning:** If a real token is accidentally committed, making the repository private or deleting the latest file is not enough. Treat the credential as potentially exposed; follow the issuer's incident process. Do not independently rewrite shared history or test the exposed token.

**Award 1 point if:** Prioritizes containment and authorized notification/revocation or rotation; rejects relying on deletion/ignore; avoids further disclosure or unauthorized cleanup.

**Misconception to correct:** Do not wait for a perfect history cleanup before invalidating a genuinely exposed credential.

**Independent retry prompt (unscored):** State the immediate response to an accidental credential disclosure without repeating its value.

### 3.13 Lesson 13 — answers 25–26

Revision file: `13-readme-documentation-and-learning-notes.md`

#### A25

**Model answer:** A reproducible README describes purpose, prerequisites and versions, supported platform/shell, reviewed inputs, environment setup, dependency declarations or records, execution instructions, expected stdout/stderr/status, verification and safety boundaries, known limitations and troubleshooting. It should enable a fresh replay without hidden steps.

**Example / reasoning:** A dependency-free workspace README specifies where to create a fresh environment, how to run each supplied script with the verified executable and how to compare the three contracts. It does not include actual secrets or private raw logs.

**Award 1 point if:** Includes purpose, inputs/prerequisites, environment/setup/run instructions, expected outcomes, verification, limitations and safety.

**Misconception to correct:** An introduction and screenshot alone do not establish reproducibility.

**Independent retry prompt (unscored):** Identify what is missing from a README that only says “run Python”.

#### A26

**Model answer:** Label predicted outputs EXPECTED and constructed examples ILLUSTRATIVE. A provided fixture or scenario is SUPPLIED; OBSERVED is reserved for actual authorized execution or inspection. Required evidence not collected is PENDING.

**Example / reasoning:** A supplied table saying `hello.py` should print a greeting is an expected contract, not proof of execution. If a learner has no Python access, retain the expected outcome and mark execution evidence PENDING.

**Award 1 point if:** Distinguishes hypothetical from actual evidence and handles unperformed checks truthfully.

**Misconception to correct:** Do not edit an actual output record to match a prediction.

**Independent retry prompt (unscored):** Classify a fabricated example, a teacher-provided log and an actual personally collected result.

### 3.14 Lesson 14 — answers 27–28

Revision file: `14-run-a-provided-hello-world-and-inspect-exit-status.md`

#### A27

**Model answer:** stdout is the standard output stream, stderr the standard error/diagnostic stream, and exit status a termination value reported to the parent environment. A terminal can display both streams together. Nonzero commonly signals failure; zero commonly signals success by convention, but neither alone proves the behavior meets a requirement.

**Example / reasoning:** In Bash/zsh save `$?` immediately after the native command; in PowerShell save `$LASTEXITCODE` immediately after the native program. Separate stdout/stderr redirection provides stream evidence; it does not change the program's intended contract.

**Award 1 point if:** Defines all three, explains independent measurement and immediate shell-specific status capture.

**Misconception to correct:** A line printed to stderr is not itself an exit code, and visible output need not be stdout.

**Independent retry prompt (unscored):** Explain how a terminal can show text while a process returns nonzero status.

#### A28

**Model answer:** It returns 0 but produces `Goodbye` instead of the required `Hello, Module 18!`. Under the greeting requirement it is behaviorally incorrect despite normal process completion. As a supplied negative fixture, observing this mismatch correctly is the expected teaching result.

**Example / reasoning:** The fixture's observed contract should be compared with both its own specified behavior and the desired greeting behavior. Do not change the negative fixture to make it pass the greeting requirement.

**Award 1 point if:** Identifies wrong stdout, distinguishes process completion from semantic correctness and interprets the negative fixture correctly.

**Misconception to correct:** A zero status is not a correctness certificate.

**Independent retry prompt (unscored):** Explain why a program that prints a wrong prediction can still return 0.

### 3.15 Lesson 15 — answers 29–30

Revision file: `15-workspace-health-check-and-stage-1-handoff.md`

#### A29

**Model answer:** A complete report covers authorized scope and software provenance; workspace and repository identity; interpreter identity and venv isolation; package inventory and dependency consistency; outputs and exit statuses; reviewed local Git state; credential exclusion; safe backup/recovery; independent reconstruction; documentation, evidence limitations and next authorized actions. Use H01–H12 and repeat after Lesson 16.

**Example / reasoning:** Report each gate as PASS, REMEDIATE, PENDING or STOP according to actual evidence. A missing mandatory execution check remains pending even if all conceptual questions are answered correctly. Optional operations may be documented as not performed where equivalent mandatory evidence is satisfied.

**Award 1 point if:** Covers the health framework across authorization, root, runtime, dependencies, execution, Git, secrets, recovery, reproduction, documentation and blockers; distinguishes gate status from numerical score.

**Misconception to correct:** A clean Git status and working Python command do not constitute a complete health report.

**Independent retry prompt (unscored):** Group H01–H12 into identity, operation, integrity, reproduction and handoff checks.

#### A30

**Model answer:** No. Module 18 establishes developer workstation/programming readiness within Stage 0, subject to actual module evidence and assessment. Module 19 integrated Stage 0 capstone and applicable Stage 1 entry criteria still apply. Stage 1 in this discipline is Linux Fundamentals, not the later Python & DSA discipline.

**Example / reasoning:** A learner who passes the Module 18 project should provide the documented handoff and complete the integrated capstone; missing mandatory actual evidence is not overridden by formative marks.

**Award 1 point if:** Rejects automatic Stage 1 certification and names Module 19 plus applicable entry gates.

**Misconception to correct:** Completing a module file or answering the quiz does not establish stage mastery.

**Independent retry prompt (unscored):** Describe what remains after a successful Module 18 project.

### 3.16 Lesson 16 — answers 31–32

Revision file: `16-git-diff-status-and-safe-change-recovery.md`

#### A31

**Model answer:** With an existing baseline commit, `git diff --staged` (also `--cached`) compares the index against HEAD by default; `git diff` compares the working tree against the index. Neither ordinary comparison lists untracked file contents. Use status and reviewed path inventory as well.

**Example / reasoning:** If HEAD contains `practice`, index contains `experiment`, and working tree contains `review`, the staged comparison shows practice to experiment and the unstaged comparison shows experiment to review. This is an illustrative three-version state, not a recovery instruction.

**Award 1 point if:** Correctly identifies both pairs and interprets an example without confusing the comparisons.

**Misconception to correct:** A blank unstaged diff does not prove there are no staged or untracked changes.

**Independent retry prompt (unscored):** Predict both diffs when README has a staged edit and a later unstaged edit.

#### A32 — designated safety question

**Model answer:** No. In the ordinary committed, non-conflicted state, `git restore --staged -- README.md` restores that path in the index from HEAD, leaving the saved working-tree edit intact. A separate plain `git restore -- README.md` normally replaces the working-tree path from the index, potentially losing unique edits.

**Example / reasoning:** Only in the authorized disposable repository: verify cwd/root, existing baseline and exact path; inspect status and both diffs; stop for mixed/conflicted/unexpected state; preserve the known edit in a unique external backup and verify exact bytes immediately before any discard. Confirm intent and index source, then use only the named path if approved. Recheck backup, HEAD, both diffs, other tracked files and output contracts. If any safeguard fails, do not restore.

**Award 1 point if:** Explains unstaging does not discard working edits, identifies source/destination of both operations, requires root/state/diff review, verified backup, explicit authorized file scope and post-checks.

**Misconception to correct:** Never use broad destructive recovery, history rewriting or forced cleanup as a substitute for these safeguards.

**Independent retry prompt (unscored):** Explain why a backup is required before discarding a known README edit even after it has been unstaged.

## 4. Self-review and remediation record

### 4.1 Score sheet

Complete after the closed-notes attempt. Leave cells blank until assessed. A safety question must be correct even if the total score meets the target.

| Lesson | Question | Correct (0/1) | Question | Correct (0/1) | Gap / next action |
|---|---|---:|---|---:|---|

| 01 | Q01 | | Q02 | | |
| 02 | Q03 | | Q04 | | |
| 03 | Q05 | | Q06 (S) | | |
| 04 | Q07 | | Q08 (S) | | |
| 05 | Q09 | | Q10 | | |
| 06 | Q11 (S) | | Q12 | | |
| 07 | Q13 | | Q14 | | |
| 08 | Q15 | | Q16 | | |
| 09 | Q17 | | Q18 | | |
| 10 | Q19 | | Q20 | | |
| 11 | Q21 (S) | | Q22 | | |
| 12 | Q23 (S) | | Q24 (S) | | |
| 13 | Q25 | | Q26 | | |
| 14 | Q27 | | Q28 | | |
| 15 | Q29 | | Q30 | | |
| 16 | Q31 | | Q32 (S) | | |

**Score calculation:** correct answers ÷ 32 × 100 = percentage. Record the number of correct questions as well as the percentage.

| Worked example (ILLUSTRATIVE) | Correct answers | All safety answers correct? | Formative target |
|---|---:|---|---|
| A | 26/32 (81.25%) | Yes | Not met: revise knowledge gaps |
| B | 27/32 (84.375%) | Yes | Met |
| C | 31/32 (96.875%) | No | Not met: revise designated safety gap |
| D | 32/32 (100%) | Yes | Met; practical readiness still assessed separately |

### 4.2 Designated safety question review

| Question | Required understanding | Correct? | Revision evidence / next action |
|---|---|---|---|
| Q06 | Extension trust and provenance are not safety guarantees | | |
| Q08 | Preserve managed system Python | | |
| Q11 | Dependency isolation is not security isolation | | |
| Q21 | Public/private user key and host identity distinction | | |
| Q23 | Ignore rules do not erase tracked content/history | | |
| Q24 | Contain credential exposure and revoke/rotate through authorized process | | |
| Q32 | Distinguish unstaging from discarding; verified backup and scoped restoration | | |

### 4.3 Remediation method

For each missed answer, identify whether it is a vocabulary gap, a wrong mental model, a missing safeguard, incorrect state interpretation or a missing evidence distinction. Revisit the matching lesson and your `learning-notes.md`. Use the unscored retry prompt only after revision; write an independent explanation without copying the model answer. If necessary ask a mentor for an equivalent question with different synthetic inputs. Do not award additional points for these prompts or count them as new formal quiz questions. Record first-attempt and reassessment results separately.

```text
Attempt date:
Questions missed:
Designated safety questions missed:
Lesson(s) to revisit:
My original misconception:
Corrected reasoning:
Equivalent prompt used:
Independent response / reviewer feedback:
Evidence class (if applicable):
Retest result:
Remaining limitation and next authorized action:
```

### 4.4 Blank assessment summary

```text
Learner / private record identifier:
Attempt date:
Correct answers: ___ / 32
Percentage:
Safety questions 06, 08, 11, 21, 23, 24, 32 all correct? ___
Formative target (MET / NOT MET / PENDING assessment):
Topics to revise:
Reassessment date and score (if required):
Practical evidence status (separate record):
Unresolved safety concerns:
Next authorized action:
```

## 5. Integrated interpretation and transition

Use the following conceptual model to reconnect the answers to the module's architecture. The arrows describe relationships and workflow, not a claim that Git executes Python or that all editor launches use the same shell.

```text
Approved tool origins, versions, platform and scope
       |
       v
Editor workspace ---- saved source ---- shell / launch mechanism
       |                                    |
       |                                    v
       |                          verified Python process
       |                           project .venv + packages
       |                                    |
       |                                    v
       |                           stdout / stderr / status
       |                                    |
       v                                    v
Git working tree -> index -> commit     evidence + interpretation
       |                  |
       |                  +-- optional authorized remote
       v
Verified external backup / scoped recovery
       |
       v
README -> fresh replay -> health check -> handoff evidence
```

| If this is your current result | Appropriate next action |
|---|---|
| Fewer than 27 correct | Revise missed lessons; reassess equivalent questions independently. |
| At least 27 correct, but any designated safety answer wrong | Revise the safety gap and reassess; formative target not met. |
| At least 27 correct and all safety answers correct | Formative knowledge target met. Review practical gaps before the final mastery assessment. |
| Tools or authority unavailable | Use conceptual practice; record mandatory live evidence as PENDING. |
| Actual unauthorized action or credential exposure | STOP, report appropriately and obtain authorized remediation before any practical retry. |

The 32-question assessment does not replace the project acceptance criteria, the H01–H12 workspace health checks or actual recovery/reproduction evidence. Complete the final module review and mastery check next, then the integrated Stage 0 capstone (Module 19) and applicable Stage 1 entry requirements. There is no automatic Stage 1 approval from this score.

**Next scheduled curriculum file:** `module-review-and-mastery-check.md`.
