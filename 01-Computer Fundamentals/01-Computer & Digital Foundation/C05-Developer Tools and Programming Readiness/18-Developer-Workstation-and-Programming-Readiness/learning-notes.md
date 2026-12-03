# Module 18 — Learning Notes and Technical Learning Record

**Parent stage:** `01-Computer & Digital Foundation/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**Purpose:** Ongoing technical learning record, conceptual consolidation and evidence-linked reflection.  
**Use:** Begin alongside Lesson 01; revisit after each lesson, laboratory and project. This is not a completed learner report, a substitute for the lesson files or a new scoring contract.

## 1. How to use this record

A reliable engineer records not only which commands worked but why they were chosen, what state was expected, what actually happened and which conclusions remain justified. These notes connect the theory to your own evidence. They are useful later when reconstructing an environment, diagnosing an interpreter mismatch, reviewing a Git change or explaining a handoff.

Keep the curriculum copy unchanged. Make a personal working copy in an authorized private learning directory **outside all project repositories** if it will contain raw observations. Keep unique backups and evidence separately from the project; share only a sanitized copy when authorized. Never paste actual credentials into any learning record, even one kept locally. A local file is not automatically confidential.

Use an existing approved plain-text editor or VS Code, file manager and terminal. Use the approved Python/Git already available when performing the original exercises. No new packages, cloud account, GPU, administrator privileges or paid tooling are required to write these notes. Do not run commands merely to fill empty fields: consult the originating lesson, verify scope and follow its safeguards. Use only supplied code and synthetic values; do not start independent Python programming here.

### 1.1 The learning loop

```text
Read concept and verify prerequisites
                |
                v
Predict result and identify the tool/state boundary
                |
                v
Check authorization, root, interpreter, and operation scope
                |
                v
Perform the authorized action (or mark it pending)
                |
                v
Record observation and evidence identity
                |
                v
Compare -> explain -> correct assumption -> retest if needed
                |
                v
Assess mastery for this specific revision and environment
```

1. Use one primary entry per lesson in Section 3. Append dated attempts under that entry; do not replace earlier observations.
2. Before execution, state the expected outcome and reason. A copied textbook result is not an observation.
3. Record the exact command or action, shell, intended working directory, tool version, date/time with timezone and safe evidence reference. Use redacted paths in shareable notes; identify the actual paths privately as necessary without collecting secrets.
4. Compare the actual result with the prediction. Explain the mechanism and at least one limitation of the evidence.
5. Correct your mental model when warranted. Retain the original assumption and observed mismatch; add a new dated correction rather than silently rewriting history.
6. Determine whether you have conceptual understanding, actual practical evidence or both. If something is unavailable, document the missing capability and next authorized action.
7. Revisit the notes after the guided lab, independent lab and project. Cross-reference their existing evidence identifiers; never reuse a guided observation as proof of independent execution.

### 1.2 Access tracks and boundaries

| Track | Conditions | How to use the record |
|---|---|---|
| A | Full authorized local workspace | Record actual local checks and separately approved optional activities. |
| B | Restricted device with approved Python and Git | Record equivalent core behavior using the permitted editor and shell; label unavailable GUI checks PENDING. |
| C | Missing tools, read-only device or no permission | Complete conceptual predictions and supplied diagnostic analysis on paper; actual mandatory gates remain PENDING. |
| D | Optional approved uv or GitHub/SSH access | Record supplementary demonstrations separately; do not substitute them for core evidence. |

Track D supplements a suitable local track. If a mandatory operation is not authorized, withhold it; do not bypass policies, replace system Python, install globally or borrow accounts. An optional omission with a truthful explanation does not automatically fail a mandatory local gate.

## 2. Evidence language, provenance and privacy

### 2.1 Evidence classes are different from assessment decisions

| Evidence class | Meaning | Example (not a learner observation) |
|---|---|---|
| OBSERVED | Directly inspected or executed in a specified authorized environment | Record the actual prefix comparison after running the intended interpreter. |
| EXPECTED | Prediction or required contract written before inspection | `failure.py` should return status 3. |
| ILLUSTRATIVE | Constructed explanation or hypothetical example | Diagram showing an index containing a different README version. |
| SUPPLIED | Given code or diagnostic material | The provided `wrong.py` source. |
| PENDING | No actual observation yet or missing access/tool | No approved debugger available. |

The project files may use **ACTUAL** for directly observed evidence; it is equivalent to OBSERVED here. **SIMULATED** describes a modeled scenario, not necessarily imaginary execution: a real local bare-repository push is OBSERVED local behavior in a SIMULATED remote-hosting scenario. It does not prove actual GitHub access or SSH authentication. Label the observation and the scenario separately.

| Decision | Meaning | Next action |
|---|---|---|
| PASS | The relevant knowledge and required actual evidence satisfy the stated criterion | Preserve evidence and continue within the authorized sequence. |
| REMEDIATE | A demonstrated deficiency or wrong interpretation remains | Diagnose the smallest cause, fix safely and repeat affected checks. |
| PENDING | Required evidence, tool or authorization is absent | Identify what is missing; do not claim a pass. |
| STOP | Safety or integrity incident, or unsafe situation requiring resolution | Stop the affected activity, protect evidence, contact the appropriate owner and resolve before retesting. |

A correctly observed expected negative test can pass its verification exercise. A program returning 0 with the wrong output fails the required application contract even if you correctly identify the failure. Missing authorization before an operation is a reason to withhold it and record pending access, not proof that an actual safety incident occurred.

### 2.2 Provenance and revision identity

Record the source title and URL or local filename **you personally consulted**, applicable version, date accessed, and the claim you checked. Leave unknown fields blank or PENDING. A source can support a prediction, but it cannot certify a local observation. These are learner-populated fields, not a precompiled bibliography. Prefer official documentation for the installed version; newer syntax may not apply to older software. An approved installer or publisher signature provides useful provenance, not a complete safety guarantee.

Use identifiers such as `N06-01` for Lesson 06, first attempt. For a retest create `N06-02`, referencing the earlier attempt. For each observation record the source revision (commit ID or pre-commit state), platform/architecture, shell, approved tool version, logical root label, and date/time with timezone. Record differences rather than treating a new environment as the old one.

### 2.3 Data minimization

| Data | Handling |
|---|---|
| Usernames, emails, personal paths and device identifiers | Redact in shareable records; use stable placeholders such as `[PROJECT_ROOT]` and `[BASE_PYTHON]`. |
| Remote URLs | Remove credentials, account identifiers or private host details when sharing; inspect only approved harmless repositories. |
| Passwords, tokens, API keys, private SSH keys, customer data | Never collect, reproduce, hash for disclosure, screenshot or insert into notes. |
| Terminal output | Capture only relevant synthetic output. Preserve actual outcomes; label deliberate redactions. Do not dump all environment variables or configuration. |
| File hash | Optional for a specific non-sensitive byte-integrity claim; does not prove authorization, semantic correctness or secrecy. |
| Screenshot | Optional only if a specific visual claim needs it. Inspect for unrelated open tabs, paths, notifications and secrets before retention/sharing. A text record usually suffices. |

If a real secret is suspected in a file, stop sharing and avoid printing its value. If actual exposure or unauthorized modification occurred, stop the exercise, notify the appropriate owner through approved channels and arrange revocation/rotation and incident remediation as appropriate. Do not attempt destructive Git history rewriting in this module. An ignore rule does not undo past exposure.

### 2.4 Reusable detailed observation record

Copy this template for each distinct operation when a lesson needs more than one observation. The fields intentionally contain no observed values.

```text
Record ID:
Lesson / lab / project milestone:
Date and time (timezone):
Platform / architecture / shell:
Approved tool and version:
Source title / URL or local filename:
Source version / access date / relevant claim:
Workspace / interpreter / revision (safe identifiers):
Authorization and safety prerequisites:
Prediction (EXPECTED) and reason:
Command or action (redacted where necessary):
Actual observation: PENDING
Observed stdout / stderr / native status (if applicable):
Evidence class: PENDING
Evidence location / ID (private, or sanitized reference):
Interpretation and comparison with prediction:
Uncertainty / limits of this evidence:
Original assumption and corrected mental model:
Mastery status: PENDING
Next authorized action and evidence needed:
Previous attempt / retest reference:
```

For a multi-command sequence record each relevant status immediately; a successful later inspection must not be mistaken for success of the preceding process. Record an empty stream explicitly as empty only when observed; blank fields mean unknown.

## 3. One learning entry per theoretical lesson

Each entry contains a concise concept anchor, a prediction prompt, a safe evidence target and a misconception to check. These prompts are not your answers. Fill the blank personal record in your own words. Refer to the named lesson for detailed steps and restrictions. The initial mastery state of each entry is PENDING, not an assessment of your ability.

### 3.1 Lesson 01 — Editor, IDE, VS Code and integrated terminal

**Lesson file:** `01-editor-ide-vscode-and-integrated-terminal.md`

**Concept anchor:** An editor edits saved source; an IDE combines editing with tooling. VS Code can start a shell or launch an interpreter through an extension. Neither the editor nor its terminal is itself Python. An integrated terminal is a terminal session hosted within the editor; its cwd and environment may differ from an external terminal.

**Prediction prompt:** Map the editor, saved source, terminal, shell and interpreter in a single execution path. Predict which root and interpreter each launch route will use.

**Evidence target:** Inspect the open folder and terminal cwd with `pwd` or `Get-Location`; compare a separate approved terminal. Record the chosen shell and actual Python executable if available. Observe a harmless saved file, not an untrusted script.

**Mental-model checkpoint:** A file visible in the editor need not be saved, and the terminal does not necessarily run from that file’s directory.

**Mastery target:** Explain why a file open in VS Code is not proof of a particular runtime; reconcile the observed contexts.

**Personal learning record — N01**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.2 Lesson 02 — File tree, workspaces and project structure

**Lesson file:** `02-file-tree-workspaces-and-project-structure.md`

**Concept anchor:** A filesystem directory is a location; a workspace groups editor context and settings; a Git repository adds version-control metadata. Relative paths depend on cwd. A clean project separates source, documentation, generated state and private evidence.

**Prediction prompt:** Predict the absolute path represented by a relative filename in two different working directories.

**Evidence target:** Inspect hidden and ordinary entries in the authorized practice root. Sketch the source tree and separate private evidence location; compare cwd with the root. Before initialization, inspect whether the directory is already inside a Git repository.

**Mental-model checkpoint:** An editor workspace and Git root can overlap but are not synonymous. An empty visible listing may omit hidden files.

**Mastery target:** Identify the correct project root and explain why launching from the wrong directory can fail despite correct code.

**Personal learning record — N02**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.3 Lesson 03 — Extensions and trusted editor configuration

**Lesson file:** `03-extensions-and-trusted-editor-configuration.md`

**Concept anchor:** Extensions can execute code and access workspace data. User settings and workspace settings have different scopes; an approved workspace configuration can alter execution. Workspace Trust limits selected features in untrusted folders, not every possible threat.

**Prediction prompt:** Predict whether an installed extension, selected interpreter or setting changes the packages available to a Python process.

**Evidence target:** Inspect the approved extension identity, publisher, installed version, permissions/trust and relevant settings without installing or changing them. If unavailable, analyze a supplied configuration and label it SUPPLIED.

**Mental-model checkpoint:** A verified publisher or signed distribution does not guarantee safe behavior; a Python package is not an editor extension.

**Mastery target:** Explain the trust decision, configuration scope and how to review changes without disabling protections.

**Personal learning record — N03**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.4 Lesson 04 — Install and verify Python interpreter from trusted source

**Lesson file:** `04-install-and-verify-python-interpreter-from-trusted-source.md`

**Concept anchor:** Python is a runtime executable, not the editor. Select a compatible supported release using the operating system, CPU architecture, curriculum and approved software route. Installer availability does not itself authorize installation.

**Prediction prompt:** Predict how to distinguish an existing approved base interpreter from a missing tool or a different architecture.

**Evidence target:** Record OS/architecture, approved source and installed version. Inspect command discovery and `sys.executable` using the verified candidate. If installation is needed, follow the lesson only with permission; otherwise mark pending.

**Mental-model checkpoint:** A version banner does not establish the executable path, provenance or environment. Do not replace the Linux system Python to upgrade one project.

**Mastery target:** Identify an approved base runtime and explain why it is suitable; record any unresolved compatibility or permission gap.

**Personal learning record — N04**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.5 Lesson 05 — Python versions, interpreter selection and PATH

**Lesson file:** `05-python-versions-interpreter-selection-and-path.md`

**Concept anchor:** Shell lookup resolves commands through shell-specific rules and PATH; Python imports use `sys.path`, which is a different mechanism. Multiple interpreters may report the same version and still have different packages. Editor selection and shell resolution must be reconciled.

**Prediction prompt:** Predict what happens when two Python executables report identical versions but different prefixes.

**Evidence target:** Use shell command discovery and the exact interpreter identity probe in Section 4. Compare actual editor selection where approved, terminal lookup and direct execution.

**Mental-model checkpoint:** Changing PATH does not directly select a Python import directory; an activated terminal is not proof of the editor’s selected interpreter.

**Mastery target:** Explain the differences among cwd, executable path, PATH, sys.path and environment prefix; diagnose a mismatch without changing global settings.

**Personal learning record — N05**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.6 Lesson 06 — Virtual environments and dependency isolation

**Lesson file:** `06-virtual-environments-and-dependency-isolation.md`

**Concept anchor:** A venv provides a separate Python package environment built from a base interpreter. Normally `sys.prefix` differs from `sys.base_prefix` inside a venv. Activation adjusts shell context; the direct venv executable works without activation. A venv is not a VM, container or security sandbox.

**Prediction prompt:** Predict that the direct venv interpreter reports a project prefix and a different base prefix; predict what a fresh shell changes.

**Evidence target:** In the lesson’s authorized new environment, inspect executable and both prefixes, and interpreter-bound pip. Repeat from a new shell using the same direct executable. Do not copy an existing venv or change execution policy.

**Mental-model checkpoint:** An activated prompt is neither necessary nor sufficient evidence of correct interpreter identity. Prefix difference alone does not establish the intended path or safety.

**Mastery target:** Verify the intended environment, base relationship and package target; explain why isolation is dependency isolation.

**Personal learning record — N06**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.7 Lesson 07 — pip, uv and package manager roles

**Lesson file:** `07-pip-uv-and-package-manager-roles.md`

**Concept anchor:** pip manages Python packages for a target interpreter; `python -m pip` associates pip with that executable. uv provides package and project environment workflows. OS package managers manage system-level software, not the same scope as a project package manager.

**Prediction prompt:** Predict where a package inspection runs when using a base interpreter versus the project executable.

**Evidence target:** Run interpreter-bound pip version, list and check in the approved venv. Inspect uv version only if installed and authorized. Do not install anything to demonstrate these roles.

**Mental-model checkpoint:** A successful pip check does not establish security, absence of bugs or reproducibility; `uv` and `pip` do not have identical project semantics.

**Mastery target:** Explain installer versus resolver versus environment manager; identify the actual package target and dependency consistency.

**Personal learning record — N07**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.8 Lesson 08 — Reproducible environment and lockfile awareness

**Lesson file:** `08-reproducible-environment-and-lockfile-awareness.md`

**Concept anchor:** A dependency declaration describes requirements; an installed-state snapshot reports a particular environment; a lockfile captures resolved dependency choices and applicable metadata. A lockfile does not guarantee all artifacts are available or every OS is compatible.

**Prediction prompt:** Predict what a dependency-free fresh venv needs to reproduce the supplied programs, and what version/platform differences could remain.

**Evidence target:** Compare pip inventory and declared inputs between fresh environments. Optional approved uv exercise: lock freshness, synchronization and unchanged lockfile check in a separate project. Record optional unavailable steps as PENDING.

**Mental-model checkpoint:** `pip freeze` reports installed distributions; it is not inherently a solver-generated lockfile. Matching package lists alone do not prove equal behavior.

**Mastery target:** Explain declaration, snapshot and lock; compare two independently created environments and actual output contracts.

**Personal learning record — N08**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.9 Lesson 09 — Formatter, linter and debugger purpose

**Lesson file:** `09-formatter-linter-and-debugger-purpose.md`

**Concept anchor:** A formatter rewrites layout; a linter detects selected source issues; type checking analyzes type constraints; a debugger observes and controls a running process; tests compare behavior with expectations. Each provides a different kind of evidence.

**Prediction prompt:** Predict the output of the supplied `quality_demo.py` and identify which tool could inspect an unused local variable or unexpected runtime value.

**Evidence target:** Use the supplied format comparison, a configured diagnostic if available, and an approved debugger or `pdb` at the print line. Inspect `message` and `unused` without altering them. Preserve original source and label unavailable tools.

**Mental-model checkpoint:** Formatting, clean lint and a successful run do not prove correctness; static diagnostics depend on enabled rules. Debug inspection can reveal private data.

**Mastery target:** Distinguish the tool roles and explain one diagnostic or supplied example; record what was actually observed versus conceptual.

**Personal learning record — N09**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.10 Lesson 10 — Git, local repositories, commits and working tree

**Lesson file:** `10-git-local-repositories-commits-and-working-tree.md`

**Concept anchor:** The working tree contains saved files; the index is the proposed next snapshot; HEAD normally identifies the current commit through the checked-out branch. A commit records the index, not every latest working-tree edit. Git can operate entirely locally.

**Prediction prompt:** Predict the difference between the index and working tree after staging a file and editing it again.

**Evidence target:** Use the lesson’s disposable repository; inspect both diffs, explicit staged paths, branch, commit and history. Record repository-local identity without exposing private email.

**Mental-model checkpoint:** Saving or staging is not committing; a commit is not uploading. A clean ordinary status does not report all ignored files.

**Mastery target:** Draw the three-state model and explain how staged and unstaged edits can coexist.

**Personal learning record — N10**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.11 Lesson 11 — GitHub, remote repositories and SSH keys basics

**Lesson file:** `11-github-remote-repositories-and-ssh-keys-basics.md`

**Concept anchor:** Git is a version-control tool; GitHub hosts repositories. A remote is a configured destination; fetch updates local remote-tracking information without normally integrating it into checked-out files; push requests remote updates. SSH host verification, user authentication and repository authorization are distinct.

**Prediction prompt:** Predict the reader’s local branch and remote-tracking reference after the writer pushes a newer commit and the reader fetches it.

**Evidence target:** Use the optional local bare repository simulation only within approved separate directories. Record observed push/fetch/clone effects separately from conceptual SSH. Do not generate or display private keys for these notes.

**Mental-model checkpoint:** A remote-tracking reference may be stale; local transfer does not verify network trust. The private key stays protected; a host key identifies the server, not the user.

**Mastery target:** Explain local vs remote state and the trust chain. Label live network authentication pending if not actually authorized/tested.

**Personal learning record — N11**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.12 Lesson 12 — Gitignore, secrets and safe version control

**Lesson file:** `12-gitignore-secrets-and-safe-version-control.md`

**Concept anchor:** Ignore patterns affect normally untracked candidates; they do not automatically untrack existing paths or remove historical content. Negation may re-include a path unless its parent is excluded. A harmless value-free template can be tracked after review.

**Prediction prompt:** Predict whether the synthetic `.env` and `.env.example` are eligible for ordinary staging under the supplied rules.

**Evidence target:** In the disposable repo inspect quiet and verbose `git check-ignore`, ignored status, the exact index and committed paths. Use only supplied dummy values; never inspect a suspected real secret by printing it.

**Mental-model checkpoint:** An ignored file is not encrypted. A verbose negated rule can be printed for an eligible path; ignore output is not enough to prove non-tracking.

**Mastery target:** Verify actual ignore and non-tracking evidence; explain safe incident response without history rewriting.

**Personal learning record — N12**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.13 Lesson 13 — README documentation and learning notes

**Lesson file:** `13-readme-documentation-and-learning-notes.md`

**Concept anchor:** A project README explains purpose, prerequisites, inputs, exact setup/run/verification and limitations. Learning notes capture individual predictions, observations and corrections. A reproducible README enables a fresh independent replay without hidden setup.

**Prediction prompt:** Predict whether a reader with the documented approved base Python and supplied files can reconstruct the environment without your current venv.

**Evidence target:** Review your README for platform assumptions and relative paths; replay from a fresh directory with a new environment. Record what is observed and where the documentation needed correction.

**Mental-model checkpoint:** A readable README is not automatically reproducible; a copied expected result is not practical evidence. Private notes do not belong in the repository by default.

**Mastery target:** Produce clear documented inputs and record at least one reasoned improvement; demonstrate actual replay when required.

**Personal learning record — N13**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.14 Lesson 14 — Run a provided Hello World and inspect exit status

**Lesson file:** `14-run-a-provided-hello-world-and-inspect-exit-status.md`

**Concept anchor:** A shell launches an interpreter process using saved source. stdout, stderr and process termination status are separate observations. Status zero is conventional process success, not proof of correct output.

**Prediction prompt:** Predict all three fixed fixture contracts before execution using Section 5. Explain why the wrong-but-zero case is important.

**Evidence target:** Execute only reviewed supplied fixtures using the intended direct interpreter. Capture each native status immediately and, where required, stdout and stderr separately in new private files.

**Mental-model checkpoint:** A later command can overwrite the shell status. Terminal display may combine streams. An intentional nonzero status is not necessarily a failed verification exercise.

**Mastery target:** Correctly classify all three observed contracts and explain the difference between execution success and semantic correctness.

**Personal learning record — N14**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.15 Lesson 15 — Workspace health check and Stage 1 handoff

**Lesson file:** `15-workspace-health-check-and-stage-1-handoff.md`

**Concept anchor:** A health check is a set of evidence-backed assertions, not an installation checklist. Lesson 15 is preliminary; H09 requires Lesson 16, and final readiness also requires independently repeated local core and formal assessment.

**Prediction prompt:** Predict which health gates are supportable now, which are pending and what evidence would change each result.

**Evidence target:** Populate the preliminary H01–H12 record; document approvals, environment identity, execution, Git and security evidence. Keep recovery pending until demonstrated. Repeat after Lesson 16 and project replay.

**Mental-model checkpoint:** A successful program or high numerical score does not authorize skipping a required gate or Module 19. Stage 1 here means Linux Fundamentals, not Python & DSA.

**Mastery target:** Explain each gate, evidence class and blocker; prepare the correct handoff without claiming premature readiness.

**Personal learning record — N15**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

### 3.16 Lesson 16 — Git diff, status and safe change recovery

**Lesson file:** `16-git-diff-status-and-safe-change-recovery.md`

**Concept anchor:** Unstaging restores the index from HEAD by default; plain restore replaces the specified working-tree path from the index. Both diffs reveal distinct differences. A verified external backup is necessary before discarding the known synthetic edit.

**Prediction prompt:** Predict the README value in HEAD, index, working tree and backup before and after selective unstaging and restoration.

**Evidence target:** Use only the designated disposable committed README. Follow all Lesson 16 preconditions: confirm root, saved file, intended index/HEAD baseline, exact diffs, backup bytes and scope. Record each state and invariants; repeat health check.

**Mental-model checkpoint:** Unstaging does not undo a working edit. Git is not a universal backup for uncommitted/untracked content. A clean final status alone does not show safe recovery.

**Mastery target:** Demonstrate preserved edit after unstaging, verified backup retention, intended scoped restoration and unchanged unrelated files/HEAD.

**Personal learning record — N16**

| Field | Your entry |
|---|---|
| Date / time / platform / tool version / revision | |
| Source title / URL or local file / version / access date | |
| Prediction and reason (EXPECTED) | |
| Command or action / authorized scope | |
| Actual observed result and evidence ID | PENDING |
| Evidence class | PENDING |
| Interpretation / comparison | |
| Uncertainty / limitation | |
| Original assumption / corrected mental model | |
| Mastery status and reason | PENDING |
| Next evidence / retest action | |

## 4. Consolidated technical reference — inspect before changing

The following is a recall aid, not a script to execute from top to bottom. Use the original lesson for prerequisites, shell syntax, safety checks and full procedures. All output descriptions below are EXPECTED or ILLUSTRATIVE; enter actual results separately.

### 4.1 Execution and dependency architecture

```text
Approved base Python (version + architecture + provenance)
         |
         +-- creates project-specific .venv
                     |
Editor workspace     |        Shell (cwd, command resolution, PATH)
  |                  |              |
  +-- saved source --+--------------+--> intended Python executable
                                            |
                                   runtime + import search paths
                                            |
                                  stdout / stderr / exit status
                                            |
                                      evidence record

Dependency declaration --> resolver --> lock (where used)
                                         |
                                  synchronize/install
                                         |
                               project package environment
                                         |
                         installed-state inspection / pip check
```

These arrows are conceptual. The editor may start Python directly rather than through a shell. Git maintains versioned inputs independently of execution. An installed-state snapshot does not necessarily specify every reconstruction input.

The three independent identities to reconcile are the working directory, the selected/executed interpreter and the repository root. A fourth important fact is the revision of the saved source. Never infer one identity from another without inspecting it.

### 4.2 Platform-specific command reminders

Run only in the verified authorized learning workspace. For base discovery, use the command that actually resolves to an approved base interpreter (not merely a launcher, alias, unexpected application or active venv). The examples use `python3` on Bash/zsh and `py` on PowerShell when available. If the latter is not available, use the verified `python` command instead; inspect it first. A path or version shown in an observation may need redaction. No command below changes execution policy or installs a package.

| Inspection | Bash/zsh | Windows PowerShell | Meaning / limit |
|---|---|---|---|
| Current directory | `pwd` | `Get-Location` | Shell context, not editor or Git identity by itself |
| Ordinary and hidden files | `ls -a` | `Get-ChildItem -Force` | Inspect actual entries; do not delete unexpected ones |
| Base command discovery | `command -v python3` | `Get-Command py -All` | Lookup result; verify executable and prefix next |
| Base version | `python3 --version` | `py --version` | Release information, not full runtime identity |
| Base identity | `python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"` | `py -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"` | Compare expected base location and prefixes |
| Project identity | `./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"` | `& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"` | Verify intended location and isolation; not a sandbox proof |
| pip version/target | `./.venv/bin/python -m pip --version` | `& .\.venv\Scripts\python.exe -m pip --version` | Version and associated package location |
| Installed packages | `./.venv/bin/python -m pip list` | `& .\.venv\Scripts\python.exe -m pip list` | Inventory of the chosen environment |
| Declared dependency health | `./.venv/bin/python -m pip check` | `& .\.venv\Scripts\python.exe -m pip check` | Detects missing/incompatible declared requirements, not all faults |
| Installed-state snapshot | `./.venv/bin/python -m pip freeze --all` | `& .\.venv\Scripts\python.exe -m pip freeze --all` | Reports installed distributions; review for sensitive direct URLs before sharing |
| Git version | `git --version` | `git --version` | Verify compatible installed Git |

The `-c` argument runs the quoted, supplied Python inspection statement. It prints only runtime identity fields. Read the source before running it. `-m pip` starts pip using the given interpreter. Avoid unnecessary output such as a complete environment-variable dump. For a local inventory, an approved policy may require disabling pip's version check; follow the lab's shell-specific procedure. If pip is absent, record that fact; do not install globally.

For environment creation, follow Lesson 06 or the lab: select the verified base first, check the intended `.venv` is absent, then use its `-m venv .venv` command only inside the approved root. The direct executable paths above assume that creation succeeded. Do not rerun creation into an existing environment as a diagnostic shortcut. Reconstruct from inputs in a new directory when testing reproducibility.

### 4.3 Git read-only inspections and controlled state changes

These Git commands apply to the approved ordinary local repository and compatible Git version. Before any repository operation confirm the physical workspace, absence of unexpected Git routing overrides and intended root. A new directory inside a parent repository is not a safe independent root. Do not inspect unrelated private repositories.

| Command | What it compares or reports | Limitation / precondition |
|---|---|---|
| `git rev-parse --show-toplevel` | Actual repository root | Before initialization, a not-a-repository failure is expected only in a confirmed standalone directory; investigate other errors. |
| `git status --short` | Staged and unstaged state plus eligible untracked paths | Ordinary clean status omits ignored paths. |
| `git status --ignored --short` | Adds ignored-path reporting | Inspect only a synthetic project. |
| `git diff -- README.md` | Index versus working-tree README | Does not show staged-only changes or untracked file contents. |
| `git diff --staged -- README.md` | HEAD versus index README | Does not show later unstaged edits. |
| `git ls-files` | Indexed paths | Inspect actual committed snapshot separately. |
| `git ls-files -- .env` | Whether the dummy path is indexed | Empty result supports non-tracking, not historical erasure. |
| `git check-ignore -q -- .env` | Quiet check of ignore status for one path | Capture exit status immediately; 0 means ignored, 1 not ignored, errors need investigation. Tracked paths need separate inspection. |
| `git check-ignore -v -- .env.example` | Reports matching pattern details | A displayed negated rule can mean eligibility, not exclusion. |
| `git log -1 --oneline` | Most recent commit summary | Requires a commit; not evidence of its content by itself. |
| `git rev-parse HEAD` | Full current commit ID | Requires valid HEAD. |
| `git ls-tree -r --name-only HEAD` | Paths in the committed snapshot | Does not show all previous commits. |

Git's short status columns: the first describes index vs HEAD, the second working tree vs index in ordinary tracked-file cases. ` M` means unstaged modification, `M ` staged modification, `MM` both, `??` untracked, `!!` ignored when displayed. Merge conflicts and other special cases are outside the recovery exercise. Keep the exact spaces when recording the observation.

```text
Working tree -- git add (explicit path) --> Index -- commit --> HEAD
Working tree <-- git restore (path) ------ Index
                                          Index <-- git restore --staged -- path -- HEAD
```

**Do not execute the state-changing commands from this diagram.** Section 5.2 recalls the designated one-file recovery and its mandatory safeguards. No blanket stage/restore, forced checkout, hard reset, clean, history rewrite or hook/policy bypass is needed.

### 4.4 Dependency and quality-tool distinctions

| Item | Question it answers | Does not establish |
|---|---|---|
| Dependency declaration | What inputs/constraints does the project request? | Exactly what is installed everywhere |
| Resolved lockfile | What choices were resolved for the relevant constraints/platform markers? | Artifact availability, security, universal compatibility |
| Installed-state snapshot | What distributions were observed in this environment? | The complete resolution process or portability |
| Formatter | How should source layout be normalized? | Correct semantics |
| Linter | Which enabled diagnostics apply to the source? | Absence of every defect |
| Debugger | What state does the running process have at a selected stop? | All possible execution paths |
| Behavioral test | Did this selected case match its expected contract? | Correctness for every possible case |

For optional uv work use only the designated separate dependency-free project and approved installed uv release, with the lab's offline and no-Python-download controls. `uv lock --check` checks freshness; it does not establish that the environment has been synchronized. `uv sync --locked` refuses a stale/missing lock and can change the target environment (including removing packages by default). Verify target, offline requirements and preserved lock bytes before/after; do not use it in the core pip workspace. If uv is unavailable, explain the supplied lock description without claiming observed synchronization.

## 5. Worked learning records and state tables

### 5.1 Supplied execution contracts (Lesson 14)

The following are the original SUPPLIED fixtures, not generated solutions. They require no third-party packages.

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

| Fixture | EXPECTED stdout | EXPECTED stderr | EXPECTED native status | Meaning |
|---|---|---|---:|---|
| `hello.py` | Hello, Module 18! | Empty | 0 | Hello World contract satisfied if observed |
| `failure.py` | Empty | Synthetic failure | 3 | Expected process failure; the negative test succeeds when the requirement is correctly verified |
| `wrong.py` | Goodbye | Empty | 0 | Successful process completion, incorrect Hello World output |

The displayed line values omit the trailing newline; when testing, compare the documented line/stream contract and account for platform encoding and line-ending differences. Never edit the fixture to make a negative test appear positive.

**Bash/zsh status example** (only after fixture review and project identity verification):

```bash
./.venv/bin/python failure.py
status=$?
printf 'Exit status: %s\n' "$status"
```

**PowerShell native status example:**

```powershell
& .\.venv\Scripts\python.exe failure.py
$status = $LASTEXITCODE
Write-Output "Exit status: $status"
```

These examples assume an ordinary interactive shell where the intentional nonzero process status does not terminate the sequence. If your shell policy stops on errors, follow the approved lab capture procedure instead of changing global settings. `status` stores the previous command's exit status before a new inspection changes it. `$?` in PowerShell is a Boolean success indicator, not the same as `$LASTEXITCODE`. Terminal display can combine streams; use the original lab's separate capture procedure into new private evidence files to prove each stream independently.

| Actual observation (fill after execution) | stdout | stderr | Native status | Evidence ID / interpretation |
|---|---|---|---|---|
| `hello.py` | PENDING | PENDING | PENDING | |
| `failure.py` | PENDING | PENDING | PENDING | |
| `wrong.py` | PENDING | PENDING | PENDING | |

### 5.2 Recovery state model (Lessons 10 and 16)

The following is an ILLUSTRATIVE model of the supplied one-file recovery procedure. It assumes a clean ordinary disposable repository with a reviewed baseline, a known synthetic README edit and no other changes. Values refer to the `Purpose:` line. HEAD remains fixed.

| State | Working tree | Index | HEAD | External backup |
|---|---|---|---|---|
| Baseline | practice | practice | practice | Not yet created |
| Save known edit and verify backup | experiment | practice | practice | experiment |
| Stage named README | experiment | experiment | practice | experiment |
| Selectively unstage | experiment | practice | practice | experiment |
| Authorized scoped restore | practice | practice | practice | experiment |

The ordinary statuses expected for the README are clean, ` M`, `M `, ` M`, clean respectively. In the staged state, the staged diff shows the change and the unstaged diff is empty. After unstaging the inverse holds. If both kinds of diff contain edits, the situation differs from this model; stop this recovery sequence and investigate rather than applying an assumed restore.

Use only the Lesson 16 controlled commands after reviewing the exact target. Confirm the root, committed HEAD, saved file, index state, both diffs and known edit. Make a new private backup outside the repository and verify exact bytes, then retain it. `git restore --staged -- README.md` changes the index, not the working file. Before `git restore -- README.md`, verify again that the index contains the intended baseline, the backup matches the current saved edit and you explicitly intend to discard only that edit. Do not use either command against unknown or unique work. After restore, verify backup retention, baseline commit ID, both diffs, other files and runtime health. The command is not a general backup recovery mechanism.

| Actual step | Evidence ID | Working / index / HEAD values | Backup verified? | Status and interpretation |
|---|---|---|---|---|
| Baseline | | PENDING | Not yet recorded | |
| Known edit / copy | | PENDING | PENDING | |
| Stage | | PENDING | PENDING | |
| Unstage | | PENDING | PENDING | |
| Before discard authorization | | PENDING | PENDING | |
| Scoped restore and invariants | | PENDING | PENDING | |

### 5.3 Example of a corrected mental model (not learner evidence)

| Field | ILLUSTRATIVE entry |
|---|---|
| Lesson | 06 — virtual environment |
| Original assumption | Activation is required for every venv execution. |
| Prediction (EXPECTED) | A direct venv executable reports distinct environment and base prefixes even in a fresh shell. |
| Observation | PENDING until an authorized direct invocation is performed. |
| Interpretation | If the prefix and executable checks agree with the intended venv, they support its identification; they do not establish a security boundary. |
| Corrected model | Activation is a shell convenience; direct invocation selects the interpreter without activation. |
| Uncertainty | A new shell may resolve a bare command differently; the direct executable could still be the wrong project path if chosen incorrectly. |
| Next evidence | Compare direct executable identity in a newly opened shell, then verify interpreter-bound pip. |
| Mastery | PENDING — this constructed explanation is not an actual learner demonstration. |

## 6. Integrated lab and project reflection records

These records complement, rather than replace, the evidence portfolios in the lab and project files. Do not duplicate or publish raw logs. Use the evidence references already assigned by the relevant file. Each reference needs a phase, revision, environment and actual observation date; E, I and P records refer to different activities.

| Phase | Existing evidence groups | Reflection requirement | Actual reference / status |
|---|---|---|---|
| Guided lab | E01–E10 | Which steps could you explain, predict and verify rather than just copy? | PENDING |
| Independent lab | I01–I08 | Which commands did you choose yourself? What mismatch did you diagnose? | PENDING |
| Final project | P01–P10 / D01–D08 | Can the documented local core be replayed in a fresh workspace without hidden steps? | PENDING |

### 6.1 Guided-to-independent comparison

| Concept or operation | Guided evidence reference | New independent evidence reference | Difference observed / corrected approach |
|---|---|---|---|
| Root, runtime and dependency identity | | | |
| Three program contracts | | | |
| Git index and secret exclusion | | | |
| Backup, unstage and restore | | | |
| Reconstruction and limitations | | | |

### 6.2 Troubleshooting journal

Start with non-destructive inspection. Change one known factor at a time where authorized, then repeat the smallest relevant check. Stop the operation if scope is unexpected, the backup is missing, a real secret is suspected or unique work could be lost. Never invent an incident to complete the journal.

| Symptom (ILLUSTRATIVE) | First distinction to inspect | Safe next decision |
|---|---|---|
| Python version matches but imports differ | Actual executable, prefix and package target | Reconcile the selected interpreter; do not install globally |
| Script is not found | Shell cwd and saved file location | Navigate to the verified root or use the intended explicit path |
| `pip check` passes but program output is wrong | Package metadata health versus behavior | Compare the supplied output contract; do not conclude all code is correct |
| Git shows an unexpected parent root | Filesystem root versus repository discovery | Stop writes and choose a new authorized standalone directory |
| `.env` is still tracked | Ignore rule versus index/history | Stop staging/sharing, inspect only safe synthetic metadata; seek approved remediation for real data |
| Unstaging leaves the README modified | Index versus working tree | Expected for the designated edit; inspect and preserve it |
| SSH host identity changed unexpectedly | Server trust versus account authentication | Stop connection; verify with approved authoritative host information/owner |
| Replay fails despite the original environment working | README assumptions, versions, dependencies, paths | Record the mismatch; correct documentation or setup and repeat in a fresh approved environment |

| Attempt ID / date | Symptom and context | Prediction / hypothesis | Non-destructive check and actual result | Interpretation | Authorized change / retest | Remaining uncertainty / status |
|---|---|---|---|---|---|---|
| | | | PENDING | | | PENDING |
| | | | PENDING | | | PENDING |

### 6.3 Reproduction comparison

A repeat in the same venv is not a fresh environment. A copied venv or hidden manual step is not an independent README-only reconstruction. For the final project, replay the entire required local core under the existing assessment contract, not just Hello World. Record the original and replay evidence separately.

| Comparison | Original workspace evidence | Fresh replay evidence | Difference / reason / decision |
|---|---|---|---|
| Authorized root and platform | | | |
| Approved base runtime and project prefix | | | |
| Declared dependency inputs and actual package state | | | |
| Source contents and three execution contracts | | | |
| Git reviewed paths, index/history and ignore state | | | |
| Recovery proof and invariant checks | | | |
| Documentation assumptions, optional omissions | | | |

Different absolute paths and independently created commit IDs can be legitimate. Compare the approved inputs, relevant tracked content, behavior and safety checks rather than assuming every metadata byte should match. If output differs, record it; do not modify the observation to match the contract.

## 7. Readiness and handoff notes

The following is a reference tracker for existing H gates, not a new scoring rubric. Record PENDING for missing mandatory evidence, and retain actual failures even if another field remains pending. Repeat the preliminary Lesson 15 check after Lesson 16, integrated practical work, independent replay and relevant remediation. The final assessment uses the existing project contract.

| Gate | Existing verification requirement | Evidence IDs | Status / limitation / next action |
|---|---|---|---|
| H01 | Authorization and software provenance | | PENDING |
| H02 | Intended workspace and Git root identity | | PENDING |
| H03 | Intended base and actual interpreter identity | | PENDING |
| H04 | Venv isolation and interpreter-bound pip | | PENDING |
| H05 | Dependency inventory and consistency | | PENDING |
| H06 | All three execution contracts and interpretation | | PENDING |
| H07 | Reviewed Git state and local history | | PENDING |
| H08 | Synthetic credential exclusion and protection | | PENDING |
| H09 | Verified backup, unstage and scoped restoration | | PENDING |
| H10 | Independently repeated local core | | PENDING |
| H11 | Reproducible README and sanitized evidence | | PENDING |
| H12 | Truthful limitations and next authorized actions | | PENDING |

For formal project acceptance, refer to `Projects/project-acceptance-criteria.md`: 100 points, minimum 85, C01–C07 critical gates, L01–L08 mandatory local-core evidence and applicable mandatory H01–H12 checks. All are required; a numerical score cannot override missing evidence, an unmet gate or a safety incident. Do not compute a competing score from this note file. Record the actual assessed score only after the separate rubric is completed. Optional GUI, uv and live remote work can remain transparently pending without automatically blocking equivalent mandatory local core evidence. An unresolved mandatory practical task cannot be converted into a pass by writing a conceptual explanation.

### 7.1 Handoff summary template

```text
Learner record / date / timezone:
Assessed workspace revision:
Access track and authorized scope:
OS / architecture / approved tool versions and provenance:
Verified workspace and interpreter identities (redacted):
README and approved reconstruction inputs:
Local commit identifier and reviewed state:
Three execution-contract evidence references:
Dependency and credential-protection evidence:
Recovery and independent replay evidence:
Guided / independent / project evidence locations:
Final H01-H12 record reference:
Formal rubric and C01-C07 / L01-L08 record reference:
Practical score (from rubric only): PENDING
Acceptance decision: PENDING
Optional demonstrations not performed / reason:
Mandatory blockers, risks and remediation:
Next authorized action:
```

This is a programming-workstation readiness handoff, not authorization to skip prerequisite modules. The next curriculum step after Module 18 completion is Module 19 integrated capstone. After the applicable Stage 0 gates, Stage 1 is `02-Linux_Fundamentals/`; later Python Programming & DSA is a separate discipline. This file alone certifies neither workstation readiness nor mastery.

## 8. Consolidation review and next learning action

Use the following self-review before attempting the separate practice questions. Explain each topic without copying its concept anchor. Revisit the indicated lesson if the explanation is incomplete; only perform practical retests in the approved workspace.

- [ ] I have recorded one entry for each of the sixteen lessons, including dates/versions where applicable and my own consulted source details.
- [ ] I can draw the editor → saved source → shell/runtime → environment → output/status chain, and keep Git separate from execution.
- [ ] I can reconcile the three independent locations: cwd, intended interpreter and Git root.
- [ ] I can explain declarations, installed-state snapshots and locks, and the distinct roles of quality tools.
- [ ] I have explained all three fixture outcomes, including wrong output with zero status.
- [ ] I can explain HEAD, index and working-tree states and show evidence of protected recovery where required.
- [ ] I understand SSH host verification, user authentication and authorization, and why a local remote simulation does not prove live SSH access.
- [ ] I have linked fresh independent practical evidence rather than reusing guided observations as independent proof.
- [ ] I have retained at least one genuine corrected assumption and the corresponding evidence or reasoned source check; no fictional example is claimed as my own correction.
- [ ] My notes distinguish OBSERVED, EXPECTED, ILLUSTRATIVE, SUPPLIED and PENDING, and clearly describe any simulations.
- [ ] I have retained failed attempts and recorded limitations and next actions without editing observations to fit predictions.
- [ ] I reviewed privacy, safety, evidence provenance and the relationship between claimed mastery and evidence.

### 8.1 Correction and revision ledger

| Date / record | My original mental model | Evidence or explanation that challenged it | Corrected model | Retest or next evidence | Status |
|---|---|---|---|---|---|
| | | | | | PENDING |
| | | | | | PENDING |

A correction need not require an actual failure or unsafe operation: a conceptual misconception may be corrected by a supplied counterexample or a verified source, labeled appropriately. Do not change a genuine observation retrospectively. If an output was transcribed incorrectly, preserve the earlier entry, identify the transcription error and add the corrected transcription with its actual evidence reference. Never manufacture a mistake merely to fill the ledger.

### 8.2 Final personal reflection

- Strongest concept I can explain in my own words:
- Most important remaining conceptual gap:
- Most important remaining practical gap:
- One safe, measurable next action:
- Evidence supporting my current mastery status:
- Current consolidation status: PENDING

Proceed to `practice-questions.md` for the separate formative assessment when the learning record has been reviewed. Then use `module-review-and-mastery-check.md` for the module-wide mastery decision. Continue updating your private record as new evidence becomes available; do not treat a completed document or pre-populated notes as proof of learning.
