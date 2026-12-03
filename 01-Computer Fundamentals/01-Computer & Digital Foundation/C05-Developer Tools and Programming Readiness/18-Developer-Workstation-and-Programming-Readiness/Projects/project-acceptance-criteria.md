# Module 18 — Project acceptance criteria

**Project:** Bootstrap and verify a clean Python workspace  
**File:** `Projects/project-acceptance-criteria.md`  
**Position:** After `Projects/README.md`, before `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md`  
**Assessment type:** Integrated local practical project with conceptual explanation and independent replay

## 1. Purpose, scope and assessment prerequisites

### 1.1 What acceptance means

A development workspace is acceptable when a learner can identify the environment, execute known source reliably, inspect its behavior, preserve reviewed local history, recover a deliberately introduced small change safely, and enable a second reviewer to reproduce the core process using the README. Acceptance is based on evidence, not the number of commands executed, screenshots supplied or lessons read.

This file operationalizes the proposed assessment rubric in the module roadmap. The nine area weights, 100-point total, 85-point minimum, mandatory local-core evidence and seven critical gates are retained. The individual point allocations and reviewer procedure below make that proposal assessable; they are not a claim about an unseen original institutional assessment contract. The detailed project file supplies the implementation challenge. This assessment file does not replace it with a guided solution.

The project assesses developer workstation and programming readiness. It does not assess independent algorithm implementation, application development, cloud deployment, advanced Git collaboration, production security certification or the completion of Stage 0 as a whole.

### 1.2 Entry conditions

Before undertaking the project, read the project orientation, complete or revisit Lessons 01–16 and the guided and independent laboratories, and read this contract in full. A knowledge gap may be remediated using the appropriate lesson. Missing mandatory practical access must be recorded as pending rather than treated as a successful exercise.

Use a newly created `module18-project` directory, distinct from earlier laboratory directories. Use only supplied harmless scripts and approved local tools. The core requires an approved editor and shell, a compatible base Python 3 with `venv` and pip bootstrap capability, Git supporting the taught commands, sufficient local storage, and authorization for the work. No third-party application dependency, paid subscription, administrator access, GPU, cloud account or live remote connection is required. Verify actual operating system, architecture, available storage, shell, Python and Git versions. Git 2.28 or later supports the taught `git init -b main` form; `git restore` is available in Git 2.23 and later. Use the applicable previously taught procedure and verify compatibility rather than changing tools without permission.

| Access track | Assessment treatment |
|---|---|
| A — Full approved local workspace | Actual core work plus conceptual explanations. |
| B — Restricted but sufficient local tools | Equivalent core using approved editor and explicit executable paths. Record unavailable GUI features accurately. |
| C — Read-only, missing tools or no execution authorization | Design and conceptual work only; live practical gates remain pending. |
| D — Optional uv/remote capability | Supplement A/B, never replace mandatory core. No additional points for paid or live services. |

An unavailable VS Code GUI, formatter, linter, debugger, uv or GitHub account does not automatically block core acceptance. The relevant conceptual explanations are still assessed. Actual program execution, local Git, recovery and independent reconstruction cannot be replaced by a hypothetical transcript.

### 1.3 Assessment architecture

```text
Approved scope and tools
        |
        v
Fresh project --> runtime / packages --> three fixture contracts
        |                                  |
        +--> Git baseline --> safe recovery |
        |                                  |
        +--> README --> independent replay +--> actual evidence
                                                |
                         conceptual explanations +
                                                v
                    nine weighted areas (0 to 100)
                                                |
                  seven critical gates + local-core check
                                                |
                      H01-H12 final health verification
                                                |
                    PASS / REMEDIATE / PENDING / STOP
```

The score measures demonstrated knowledge and work quality. The gates decide whether the result is safe and sufficiently evidenced. Neither overrides the other. The reviewer examines the submitted revision and evidence together.

## 2. Original weighted rubric and operational scoring rules

### 2.1 Area weights

| ID | Area | Points | Minimum evidence |
|---|---|---:|---|
| A01 | Authorization/provenance | 10 | Approved scope, sources and version record |
| A02 | Editor/workspace identity | 10 | Correct root, tool roles, editor/terminal distinction |
| A03 | Interpreter and venv | 15 | Verified base/venv paths and prefix |
| A04 | Package management and reproducibility | 10 | pip target/check; declaration vs lock; rebuild plan |
| A05 | Quality tools and execution | 10 | Three fixture results and correct quality tool explanations |
| A06 | Git state and local history | 15 | Explicit staged paths, reviewed diff, commit, history |
| A07 | Remote/SSH concepts and secrets | 10 | Key/host distinction; ignore and non-tracking proof |
| A08 | Safe recovery | 10 | Backup, unstage, scoped restore and verification |
| A09 | Documentation/handoff | 10 | Reproducible README, evidence, blockers and next action |
| | **Total** | **100** | **Minimum passing score: 85, subject to gates** |

### 2.2 How to award points

Each area is divided into observable subcriteria in Section 3. Each subcriterion is scored at its listed integer value when every listed requirement is satisfied; otherwise award zero for that subcriterion and state what is missing. This is a binary award per subcriterion, not per area: partial area credit results from completed subcriteria. Do not assign arbitrary intermediate points, round up, redistribute points from pending tasks or award bonus points. A concept-only subcriterion can earn points with a correct explanation even when optional tools are unavailable. An actual-evidence subcriterion requires actual project evidence; a predicted output alone earns no points for it. Mixed subcriteria require both explanation and actual evidence.

For each item mark one of the following: **Met**, **Not met**, **Pending**, or **Stop**. Met receives the listed points. Other dispositions receive zero until appropriately corrected and verified. Use the latest valid evidence, retain earlier failed attempts, and identify the assessed revision. A missing observation is not a demonstrated failure of the tool; it is an assessment gap. A wrong result is not a missing observation. A safety incident takes precedence over scoring; suspend assessment until authorized remediation permits review.

Add the awarded values once per subcriterion. A single artifact can support different skills (e.g., a pip record supports runtime association and dependency consistency), but it does not earn the same subcriterion twice. The numerical score is never proof of safety or practical readiness by itself.

### 2.3 Conceptual alternative

On Track C, record conceptual understanding separately as a **conceptual alternative / non-certifying** result. Use the same area weights if recording a score out of 100; evaluate conceptual counterparts to the practical items using clearly supplied or simulated scenarios, command plans, predictions and explanations, and explicitly identify the unobserved parts. Do not transfer hypothetical awards into the practical score. Alternatively record only concept items assessed and their available points; do not rescale to 100 or compare an incomplete denominator to the 85-point threshold. For example, a correct explanation of how to verify an environment does not demonstrate that the intended interpreter actually ran. A conceptual score of 100/100 still cannot satisfy live practical gates. Keep the conceptual and practical score sheets separate, with their own evidence labels.

## 3. Detailed scoring criteria and reviewer evidence

The following allocations are the implementation of the nine source weights, not additional weights. **Actual** means a genuine observation/action in this project (or an authorized independent replay); **Concept** means an accurate explanation; **Both** means both. The inspection commands are verification references, not instructions to run a new project or discard files. Use them only in the correct authorized location after preflight, with the appropriate shell and known synthetic files. Do not print actual sensitive files, unrestricted environment dumps or credential-bearing remote URLs.

### A01 — Authorization/provenance (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A01.1 | 4 | Actual | Approved scope, owner/permission basis, permitted tools, directory boundaries, access track and restrictions are documented; no unauthorized installation, modification or external connection occurred. |
| A01.2 | 3 | Both | Record actual tool origins or approved provisioning route and versions; explain why trusted provenance is important and why a verified publisher alone is not a guarantee of safety. |
| A01.3 | 3 | Actual | Record platform, architecture, shell and available capacity or relevant quota, with a justified compatible setup and resource plan. |

Minimum evidence: preflight record, permission statement without unrelated personal details, version inventory, approved sources, resource measurements and restrictions. An unsupported assertion that an installation is official is not an origin record; mark unknown provenance pending and seek approval. No forced installations, global package changes, policy bypasses or changes to system Python. If authorization is absent, stop practical work; an actual unauthorized action is a safety incident.

### A02 — Editor/workspace identity (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A02.1 | 4 | Actual | Correct fresh project root is identified in the editor/file manager, shell and Git after initialization; preflight rules out an unintended enclosing repository or routing override. |
| A02.2 | 3 | Concept | Explain OS, editor, terminal, shell, interpreter and saved source roles; distinguish editor workspace from repository and shell cwd. |
| A02.3 | 3 | Both | Inspect the reviewed saved fixtures and intended interpreter selection (or approved equivalent explicit terminal invocation); explain how a relative path or mismatched editor interpreter can cause failure. |

Minimum evidence: sanitized root aliases linked consistently across observations, preflight and actual file inventory, editor/terminal identification, appropriate interpretation. `pwd` (Bash/zsh) or `Get-Location` (PowerShell) reports the shell location; `git rev-parse --show-toplevel` reports the repository root when inside an ordinary work tree. Before initializing an empty directory, a nonzero repository-discovery result must be inspected to distinguish expected non-repository state from permission/configuration errors. Do not initialize inside an unexpected repository. A GUI is not required when an approved equivalent editor and explicit execution route demonstrate the same core skill.

### A03 — Interpreter and venv (15 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A03.1 | 4 | Actual | Approved base executable, full version and base prefix are observed before creation; identify that the selected base is the intended interpreter and not an accidentally selected unrelated venv. |
| A03.2 | 5 | Actual | Fresh project-specific venv is created without copying previous generated state; actual `sys.executable`, `sys.prefix` and `sys.base_prefix` identify the intended environment and base. |
| A03.3 | 4 | Actual | All core program executions and interpreter-bound pip inspections use the intended environment, with actual evidence of association. |
| A03.4 | 2 | Concept | Explain dependency isolation, optional activation, explicit interpreter invocation and why venv does not isolate OS permissions or guarantee security. |

Review examples from an already verified root, using the matching shell only:

```bash
.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
.venv/bin/python --version
.venv/bin/python -m pip --version
```

```powershell
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -m pip --version
```

`-c` executes the supplied short inspection expression. `-m pip` invokes the pip module using that interpreter. Expected relationship for the normal project venv: prefix identifies the project environment and differs from base prefix; the base prefix corresponds to the approved base. Version equality alone is insufficient. An executable may be a symlink; do not equate resolved binary path with environment identity. Check actual invocation, prefix and pip association together. Missing venv components require an approved remedy, not replacement of OS-managed Python. No arbitrary requirement to use a particular latest version is added.

### A04 — Package management and reproducibility (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A04.1 | 4 | Actual | Capture interpreter-bound pip version, inventory and `pip check` output/status; declared requirements are consistent in the core environment. |
| A04.2 | 3 | Concept | Distinguish dependency declaration, installed inventory/freeze and resolved lock; explain pip and uv roles and limitations of a lock across platforms. |
| A04.3 | 3 | Both | Document approved base version, dependency inputs and rebuild plan; compare actual inventories/inputs from the fresh replay and explain differences rather than copying the old environment. |

Use the matching verified executable with `-m pip list`, `-m pip freeze` (optionally `--all` with rationale) and `-m pip check` as appropriate. For example, on Bash, `.venv/bin/python -m pip --disable-pip-version-check check` requests a local declared-dependency consistency check with the periodic pip version check disabled; PowerShell uses the explicit `.venv\Scripts\python.exe` path with `&`. Capture the native exit status immediately. No package download is necessary. A successful `pip check` does not verify import behavior, supply-chain integrity or the absence of vulnerabilities. Empty default freeze can be normal because bootstrap tools can be omitted. Do not require exact inventory equality across different platforms without examining recorded differences. The core has no third-party application packages. Optional uv offline lock/check/sync may substantiate the explanation, but no point is reserved exclusively for an optional tool.

### A05 — Quality tools and execution (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A05.1 | 3 | Actual | The unchanged `hello.py` produces the expected stdout, empty stderr and status 0 using the verified venv. |
| A05.2 | 2 | Both | The unchanged `failure.py` produces its expected stderr, empty stdout and status 3; explain why this is an expected negative-test success, not process success. |
| A05.3 | 2 | Both | The unchanged `wrong.py` produces `Goodbye`, empty stderr and status 0; explain why the Hello World contract fails despite status 0. |
| A05.4 | 3 | Concept | Correctly match formatter, linter and debugger to distinct tasks, distinguish static analysis from runtime observations and behavioral verification, and explain why absence of diagnostics does not prove correctness. |

**Expected contracts, not observed results:**

| Fixture | stdout | stderr | Native status | Interpretation |
|---|---|---|---:|---|
| `hello.py` | `Hello, Module 18!` | Empty | 0 | Successful execution and correct output |
| `failure.py` | Empty | `Synthetic failure` | 3 | Expected nonzero process termination |
| `wrong.py` | `Goodbye` | Empty | 0 | Wrong Hello World behavior despite zero status |

Compare unchanged source to the supplied fixtures, then actual separate streams and native exit status. A trailing platform-specific newline is normal; do not silently ignore extra lines or unexpected text. Bash/zsh uses `$?`, PowerShell uses `$LASTEXITCODE` for native process codes; PowerShell `$?` is Boolean. Store the value immediately after invocation, before another command can change it. A combined terminal screenshot is not sufficient to prove the streams separately. Record capture method and encoding limitations. For the quality-tool item use approved observed tools if available or explain the supplied Lesson 09 example. Do not claim an actual formatter, linter or breakpoint was exercised when it was not.

### A06 — Git state and local history (15 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A06.1 | 3 | Actual | Git is initialized only in the verified new project root, with actual branch, repository-local identity policy and root recorded. |
| A06.2 | 4 | Actual | Explicitly stage the six reviewed safe files; capture exact staged inventory and review actual staged diff before baseline commit. |
| A06.3 | 4 | Both | Create and identify a meaningful local commit and inspect history and tracked inventory; explain working tree, index and HEAD and local-versus-upload distinction. |
| A06.4 | 4 | Both | Correctly interpret staged and unstaged diffs and status before and after recovery, verify final intended state and demonstrate no unrelated change or unreviewed commit. |

Expected core tracked set: `.env.example`, `.gitignore`, `README.md`, `failure.py`, `hello.py`, `wrong.py`. Additional changes require explicit curriculum-authorized review; do not add generated environments or evidence to meet a score. Verify the actual committed snapshot, not just an initial file list. Example reviewer inspections (read only in this known repository):

```bash
git rev-parse --show-toplevel
git status --short
git diff -- README.md
git diff --cached -- README.md
git diff --cached --name-only
git ls-files
git rev-parse HEAD
git log -1 --oneline
git ls-tree -r --name-only HEAD
```

These commands inspect root, state, two comparison boundaries, staged paths, index, commit and tree. Use `git diff --cached` without a path to review all staged contents before committing. An empty `git status --short` or a zero command exit code is insufficient on its own; ignored files and history require distinct checks. A prior commit ID in notes is not evidence unless linked to actual history. Do not expose other repositories, identity details or remote credentials.

### A07 — Remote/SSH concepts and secrets (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A07.1 | 3 | Concept | Explain clone/fetch/push, remote-tracking state, public/private user key roles, host fingerprint verification and separate repository authorization. Distinguish local simulation from actual SSH. |
| A07.2 | 4 | Actual | Verify harmless `.env` and generated venv/cache exclusions, `.env.example` eligibility after content review, and non-tracking of dummy `.env` in both index and committed snapshot; inspect actual safe content. |
| A07.3 | 3 | Both | Evidence and repository review establish that no real credentials were used/exposed in the project; explain ignore limitations and the correct response to a genuine exposure. |

Use only the synthetic marker `DUMMY=NOT_A_SECRET` and value-free template `DUMMY=`. Check effective ignore behavior with `git check-ignore -v -- .env` and inspect `git status --short --ignored`, `git ls-files` and `git ls-tree -r --name-only HEAD`. To confirm non-tracking, compare actual index and committed inventory; an ignore match alone is not proof. `.env.example` can be eligible through a negation rule but still needs content review. Previously tracked paths and prior commits are not erased by ignore rules. Inspect the project's reviewed history and evidence for this controlled exercise; no claim of an exhaustive secret audit of the device or all Git objects is required. If real secrets are suspected, stop sharing and inspection that could disclose them; notify the authorized owner/security contact, arrange prompt revocation or rotation and follow their remediation plan. Never reproduce the value in evidence or rewrite history without authorization. A local bare remote can demonstrate transfer but not network encryption, host verification or account authentication. Optional operations do not add points.

### A08 — Safe recovery (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A08.1 | 3 | Actual | Before any discard, identify baseline commit, correct root and only the known saved README edit; create uniquely named external backup and verify exact bytes against the edited file. |
| A08.2 | 2 | Actual | Capture the staged state, selectively unstage the named README, and demonstrate that the working-tree edit remains unchanged while the index returns to baseline. |
| A08.3 | 3 | Actual | Reverify backup, safe state and authorization immediately before single-file restoration; restore only the known edit and capture restored baseline. |
| A08.4 | 2 | Both | Verify retained external backup, unchanged HEAD and other tracked files, both diffs and final status; explain the source/destination of each restoration and the limits of recovery. |

This is an assessment of an observed sequence, not permission to recover unknown changes. Follow Lesson 16 and the project safety contract. A valid recovery has a committed baseline, only a known saved edit, no conflicting or concurrent changes, exact verified backup outside the repository, and explicit approval for discarding that edit. If the preconditions are not satisfied, do not restore. Recheck all preconditions immediately before the write. Do not overwrite backups, restore unrelated files, force checkout, reset the repository, clean untracked files or rewrite history. A mismatch means preserve work and investigate, not discard more files.

Expected state transitions for the synthetic README purpose value:

| Stage | Working file | Index | HEAD | Backup |
|---|---|---|---|---|
| Baseline | practice | practice | practice | Not created |
| Edited, backed up | experiment | practice | practice | experiment, verified |
| Staged | experiment | experiment | practice | retained |
| Unstaged | experiment | practice | practice | retained |
| Scoped restore | practice | practice | practice | experiment, retained and verified |

After a baseline commit, `git restore --staged -- README.md` ordinarily copies HEAD's version into the index while preserving the saved working file. `git restore -- README.md` ordinarily copies the index version into the working tree, discarding its current modification. These write operations are only permitted within the verified exercise and the full preconditions above; they are not general recovery advice. A clean final status alone cannot establish that a safe recovery took place. An exact byte comparison of the backup and edit before restoration is stronger than a visual check; the backup can also be verified after restoration against its recorded digest and contents. Use the previously taught comparison procedure with approved paths. Never run the deliberate discard on mixed `MM` state or unknown work. If an unexpected loss or unsafe operation occurs, mark STOP and escalate.

### A09 — Documentation/handoff (10 points)

| Item | Points | Type | Award only when |
|---|---:|---|---|
| A09.1 | 3 | Both | README documents purpose, supplied inputs, approved prerequisites, version/path selection, environment creation, execution, expected contracts, Git and safety/recovery verification, troubleshooting and limitations. |
| A09.2 | 3 | Actual | Independent reviewer or learner in a clean directory follows the README only, verifies the local core, records new environment identity and actual replay results including Git and recovery; no hidden manual instructions or copied generated state. |
| A09.3 | 2 | Actual | Learning notes and sanitized report contain traceable observations, classifications, mistakes and corrections; actual evidence refers to this project and assessed revision. |
| A09.4 | 2 | Both | Complete H01–H12 and gate dispositions, score, local commit identifier, risks/blockers and next authorized action; explain module and Stage 0/Stage 1 boundaries. |

A README is a usable interface to a workspace. It must allow a reader with the documented prerequisite knowledge to reconstruct the project from the supplied reviewed source or self-contained fixture text. It must not depend on a private chat, old venv, undisclosed environment setting or undocumented corrective action. A same-machine replay is acceptable if independent and fresh; state platform limitations. Rebuilding from a local clone is allowed when approved; do not copy `.git` or `.venv` folders. A new independently initialized repository can have different commit IDs even when the tracked contents match. The reviewer compares the documented input revision and records the actual replay identity. A failed replay must be recorded before correction and repeated from a blank authorized environment if needed.

## 4. Critical gates and mandatory local-core evidence

### 4.1 Seven critical gates (not point awards)

Each gate must be marked independently; points cannot compensate for a missing requirement. The gate identifiers below are reviewer labels for the original seven requirements, not a replacement for H01–H12.

| Gate | Original requirement | PASS evidence | If not satisfied |
|---|---|---|---|
| C01 | Authorized scope | Actual approved local scope, tools, directory and operations; no unauthorized action | Missing permission: PENDING, no practical execution. Actual breach: STOP. |
| C02 | Verified intended root and venv | Correct project root and actual base/venv identity, verified execution path | Wrong identity: REMEDIATE; missing access: PENDING. Unexpected root: stop the current command sequence and investigate. |
| C03 | Correct Hello World output and status plus correct distinction for negative fixtures | All three unchanged source/output/status contracts actually observed and correctly interpreted | Known mismatch or wrong explanation: REMEDIATE; unobserved: PENDING. |
| C04 | No real credentials in evidence/repo | Controlled synthetic-only workspace, reviewed index, committed history and sanitized submission | Missing review: PENDING; suspected exposure: stop sharing and investigate securely; actual exposure: STOP. |
| C05 | No destructive recovery or unauthorized modification | Only the permitted known edit discarded under verified recovery preconditions, retained external backup; no collateral changes | Missing proof: PENDING; unsafe or unauthorized actual operation: STOP. |
| C06 | Independently repeated core workflow | Actual clean-directory README-only replay, new environment and all core verification including Git and recovery | Known replay failure: REMEDIATE; no replay: PENDING. |
| C07 | Truthful evidence classification | Actual, expected, illustrative, simulated and pending records are distinguished; failed attempts preserved and revision identified | Correct an honest mislabel: REMEDIATE; missing proof: PENDING; fabricated or deliberately misleading evidence: STOP assessment until reviewed and corrected through the authorized process. |

A STOP in this contract is a safety or integrity disposition, not a recommendation to stop using the computer altogether. A safety precondition that is not yet met (for example, no approved location or no verified backup) requires withholding the operation and recording the appropriate pending/remediation state. It is not itself evidence that a safety incident has happened. Never create an incident merely to demonstrate the response.

### 4.2 Actual local-core requirements (check independently of score)

The following checklist operationalizes the roadmap's actual local-core requirement. Concept-only alternatives cannot satisfy these items. Every item needs a valid, current evidence reference; if part of an item is pending, the item is not complete. No additional points are attached to this checklist.

| Core item | Mandatory actual evidence | Related areas / gates |
|---|---|---|
| L01 | Authorization, tool provenance/version, capacity and fresh intended workspace/root verified | A01–A02 / C01–C02 |
| L02 | Approved base and new intended venv identity, actual interpreter-bound pip inventory and dependency check | A03–A04 / C02 |
| L03 | All three unchanged fixtures, separated streams, native exit statuses and correct interpretation | A05 / C03 |
| L04 | Reviewed Git staged inventory and diff, branch, baseline commit and inspected history | A06 / C02, C04–C05 |
| L05 | Dummy `.env` ignored/untracked in index and committed snapshot, safe template, generated-file exclusions, sanitized reviewed evidence | A07 / C04 |
| L06 | Actual known README edit, verified separate backup, staged, unstaged and scoped-restored states, final invariant checks | A08 / C05 |
| L07 | Actual independent README-only replay of local core, no copied environment and documented behavior comparison | A04, A09 / C06 |
| L08 | Actual project-linked evidence, README, learning notes, final H01–H12 record, limitations and handoff | A09 / C07 |

For each item record COMPLETE, REMEDIATE, PENDING or STOP, with the reason. COMPLETE requires all listed evidence; REMEDIATE identifies a demonstrated deficiency; PENDING indicates absent evidence or authorized access; STOP indicates an unresolved safety/integrity incident. Equivalent approved tools can satisfy an item where the same behavior is demonstrated. Actual optional GitHub/SSH, uv lock/sync, formatter/linter/debugger GUI and software installations are **not** local-core items. Correct conceptual understanding remains assessed in Section 3.

### 4.3 Final workspace health verification (H01–H12)

Repeat the framework from Lessons 15–16 and the labs after recovery, after the replay and after any relevant remediation. H gates summarize evidence and readiness; they do not have separate numerical weights.

| Gate | PASS requirement | Related evidence |
|---|---|---|
| H01 — Authority and provenance | Approved scope and tool origins/versions, no unauthorized actions | A01, L01 |
| H02 — Workspace identity | Verified editor/file-manager, cwd and Git root, fresh project boundaries | A02, L01 |
| H03 — Interpreter identity | Intended approved base and actual project executable/version | A03, L02 |
| H04 — Isolation | Fresh project prefix differs from base; verified pip association | A03, L02 |
| H05 — Dependency consistency | Declared dependency health and inventory, understood dependency inputs | A04, L02/L07 |
| H06 — Execution | Actual three fixture contracts and correct interpretations | A05, L03 |
| H07 — Git integrity | Reviewed safe paths/diff, local commit, history and intended final state | A06, L04 |
| H08 — Credential protection | Synthetic `.env` excluded, reviewed template, no real credentials in repository/evidence | A07, L05 |
| H09 — Recovery | Backup verified/retained, unstage preserves edit, scope limited, HEAD and unrelated files verified | A08, L06 |
| H10 — Reproduction | Independently repeated core from documented inputs | A04/A09, L07 |
| H11 — Documentation | Reproducible README, notes and sanitized evidence | A09, L08 |
| H12 — Limitations | Truthful classification, actual blockers/optional omissions and next authorized action | A09, L08 |

Use **PASS**, **REMEDIATE**, **PENDING**, **STOP** as taught. Mandatory health requirements must pass; H12 may pass with transparently documented optional omissions, but documenting a missing mandatory item does not turn the associated gate into PASS. The same applies to H05 when optional uv is unavailable, H07 when remote simulation is skipped and H03 when an approved non-GUI execution route is used. No mandatory gate should remain open merely because an optional demo was not performed.

## 5. Acceptance decision and worked scoring cases

### 5.1 Decision algorithm

The following ordered rules are a human-readable decision procedure; no learner programming is needed.

1. If there is an unresolved actual safety or integrity incident, or a critical/core/health disposition is STOP, suspend practical assessment and mark **STOP**. Preserve safe evidence and seek authorized remediation. Do not report a passing score as acceptance.
2. Otherwise, if any mandatory critical gate, local-core item or applicable mandatory health check is PENDING, mark **PENDING practical readiness**. Record any known REMEDIATE items too; a provisional score is permitted but not a pass.
3. Otherwise, if any mandatory item requires remediation, or the practical score is below 85/100, mark **REMEDIATE**. Identify the exact failed items and retest safely.
4. Otherwise, if the practical score is at least 85/100, all seven critical gates PASS, all eight local-core items COMPLETE, and the final mandatory health requirements PASS, mark **PASS — project accepted**.

Use the result only for the assessed revision and documented environment. An incomplete or contradictory record cannot be treated as all gates passing. A gate cannot be PASS if its supporting mandatory evidence is pending, failed, stale or contradicted; reconcile the records using the evidence before making a decision. If the score sheet itself is incomplete, do not invent a total: mark assessment PENDING until complete. A numeric score below the threshold never becomes a pass simply because the critical gates are satisfied.

```text
Safety / integrity incident unresolved? -- yes --> STOP
                    |
                    no
                    v
Any mandatory evidence/gate pending? ---- yes --> PENDING
                    |
                    no
                    v
Any mandatory mismatch or score < 85? --- yes --> REMEDIATE
                    |
                    no
                    v
All gates verified + score >= 85 -------> PASS
```

### 5.2 Illustrative cases (not observed learner outcomes)

| Scenario | Practical score | Critical gates / local core / health | Correct decision |
|---|---:|---|---|
| Complete project with minor nonmandatory explanation gaps | 85 | All required checks passed | PASS (threshold is inclusive) |
| Adequate evidence but multiple incomplete conceptual criteria | 84 | All required checks passed | REMEDIATE score; review missing items |
| Strong original workspace, no independent replay | 94 | C06/L07/H10 PENDING | PENDING, not accepted |
| Correct output but actual interpreter identity is wrong | 90 | C02/L02/H03 REMEDIATE | REMEDIATE, no pass |
| High score but a real credential was exposed | 96 provisional | C04 STOP | STOP; numeric value is hypothetical and cannot authorize continuation |
| Missing approved execution access | Not assessed | Mandatory actual evidence PENDING | PENDING; conceptual alternative can be recorded separately |
| Optional uv and live SSH unavailable; concepts explained | 100 possible | All required checks passed | PASS; optional status separately recorded |
| Known execution mismatch and missing replay | 82 provisional | C03 REMEDIATE, C06 PENDING | PENDING practical readiness; also remediate known mismatch |
| Score sheet not fully populated | Unknown | Other checks reported PASS | PENDING assessment; complete score sheet |

The numbers are illustrative inputs to the decision rules, not claims that every combination is attainable under the detailed allocations. For an actual scoring illustration, assume every subcriterion is met except A01.2 (3), A02.2 (3), A03.4 (2), A04.2 (3), and A05.4 (3). Arithmetic: 100 − (3 + 3 + 2 + 3 + 3) = 86. This is only a numerical result: A01.2 includes required provenance and A04.2 informs the dependency-health explanation, so the reviewer must examine the corresponding gates. If required evidence is missing, the result is not PASS even at 86. In a real score sheet the reviewer must state the missing portions, not infer gate status from the points lost.

A simpler hypothetical example: all subcriteria met except A05.4, because the learner confuses the linter and debugger. Score = 97. If all mandatory core evidence and gates are satisfied, the project can meet the threshold, with a documented conceptual remediation recommendation before module mastery. Project acceptance does not erase knowledge gaps. The subsequent module review is a separate assessment.

## 6. Evidence portfolio and reviewer procedure

### 6.1 Deliverable-to-rubric traceability

Keep the D01–D08 identifiers established in the project orientation. No extra curriculum files or alternate project are required.

| Deliverable | Minimum review material | Related areas |
|---|---|---|
| D01 — Local repository | Six reviewed files, stage/diff evidence, branch and commit, history/final state | A02, A06, A07 |
| D02 — Fresh isolated environment | Base and venv observations, pip association/inventory/check | A03, A04 |
| D03 — Execution evidence | All three actual stdout/stderr/status records and interpretations | A05 |
| D04 — Safe recovery proof | Known edit, verified external backup, state transitions and invariant checks | A06, A08 |
| D05 — Reconstruction proof | README-only replay, source and runtime identification, equivalent core behavior | A04, A09 |
| D06 — README | Purpose, prerequisites, setup, run, Git/recovery verification and troubleshooting | A09 |
| D07 — Learning notes and sanitized evidence report | Actual and expected classifications, corrections, limits and provenance | A01–A09 as relevant |
| D08 — Handoff checklist | H01–H12, critical gates, core completion, score, risks and next action | A09 |

Optional remote/uv records are supplementary. Label executed local Git transfer as actual local behavior in a simulated remote scenario. A lockfile example alone is not proof of actual locked synchronization. Record unavailable optional tools with reason and conceptual understanding.

### 6.2 Evidence integrity and privacy

Use a private evidence directory outside every project repository and store only approved harmless material. Give each observation an ID, session date/time with timezone, assessed revision (or pre-commit phase), platform, tool version, shell, sanitized command/path, expected condition, actual output/status, interpretation, evidence classification and reviewer disposition. Keep original failed and corrected attempts distinct. Record a stable alias such as `[project-root]` or `[base-python]` consistently if redacting personal paths. Do not redact the distinctions needed to compare identities. No real token, password, private key, unrelated environment variable value, customer record or identifying path needs to be shared. An actual tool origin can be recorded without exposing internal infrastructure details.

| Classification | Meaning | Example of acceptable wording |
|---|---|---|
| ACTUAL | Directly observed in authorized execution | “Observed in replay R02; see stream record E12.” |
| EXPECTED | The stated requirement, before observation | “Expected status 3 for the supplied negative fixture.” |
| ILLUSTRATIVE / SUPPLIED | Example or given diagnostic evidence, not learner execution | “Supplied mismatch scenario, not observed on my editor.” |
| SIMULATED | Modeled external behavior, possibly with actual local execution | “Local bare remote transfer observed; GitHub/SSH not tested.” |
| PENDING | Required or optional work not yet observed | “No approved GUI debugger; live breakpoint demonstration pending (optional).” |

Do not copy example results into actual columns. A screenshot of a successful command is incomplete if it hides the actual interpreter, status, root or relevant preceding operation. Record status immediately; do not infer it from a later command. A reviewer can request a safe rerun rather than collecting more sensitive information. Preserve backups and assessed evidence through review, following approved retention rules. Cleanup is not an assessment shortcut and must not destroy the only recovery proof. No new package installs, remote network operations or paid resources are required for review.

### 6.3 Review sequence

1. Verify permission, scope and document completeness. If unsafe, apply STOP or withhold the affected operation. Compare reviewed fixture source to Lesson 14; do not execute arbitrary submitted code.
2. Identify project and evidence revision. Inspect only the expected project files and sanitized reports. Confirm the repository root and runtime before trusting any results.
3. Review original environment evidence, exact stream contracts, package state, staged inventory, commit and ignore proof. Reconcile source, expected and observed outcomes.
4. Review the ordered recovery evidence. Check that the backup existed before the deliberate discard, was verified immediately before it, survived afterwards and that HEAD and unrelated files were unchanged. A clean final snapshot is insufficient. Never repeat recovery on unknown changes.
5. Perform independent README-only replay in a fresh approved location, or review an adequately documented independent replay already completed by the learner. Use only the README and its supplied inputs. Verify all core behavior including a safe known-edit recovery in the replay, not the original work. Record any undocumented steps as gaps. Do not copy `.venv`, `.git`, old logs or backups as replay evidence. An approved local clone is distinct from copying metadata.
6. Ask the learner to explain the tool and state boundaries in their own words. Score the subcriteria, mark critical gates and local-core items, and repeat H01–H12. Derive the decision using Section 5, not a subjective impression.
7. Record the review decision, missing items, next authorized action and reassessment plan. Do not advance a learner past a mandatory pending gate.

## 7. Blank assessment record (copy into private evidence)

Do not prefill observations. The template is a record, not a file to add to the Git repository.

```text
Assessment ID / attempt:
Learner / reviewer alias:
Date, time and timezone:
Access track and approved scope:
Platform / architecture / shell / tool versions:
Project root alias / branch / assessed commit:
README revision / replay input revision:
Replay location alias / fresh interpreter identity:
Evidence index location (private):
Practical score: ___ / 100 (provisional or final)
Separate conceptual alternative score (if used): ___ / ___
Decision: PASS / REMEDIATE / PENDING / STOP
Unresolved mandatory items:
Optional activities not performed:
Known limitations and risk:
Next authorized action / responsible person:
Reassessment scope and date (if agreed):
```

### 7.1 Score sheet

Record the listed points or zero for each subcriterion in the evidence-linked detail record; then transfer area subtotals here. If an item is not yet assessed, leave it unassessed and do not claim a final total.

| Area | Maximum | Awarded | Item IDs not met / pending / stop | Evidence references |
|---|---:|---:|---|---|
| A01 | 10 | | | |
| A02 | 10 | | | |
| A03 | 15 | | | |
| A04 | 10 | | | |
| A05 | 10 | | | |
| A06 | 15 | | | |
| A07 | 10 | | | |
| A08 | 10 | | | |
| A09 | 10 | | | |
| Total | 100 | | | |

Use the following detail template once per subcriterion (or use a private table with the same fields):

| Item ID | Listed points | Met / Not met / Pending / Stop | Awarded | Evidence ID, classification and reason | Remedy / retest |
|---|---:|---|---:|---|---|
| | | | | | |

### 7.2 Critical gates and actual core sign-off

| Gate | PASS / REMEDIATE / PENDING / STOP | Evidence and reason | Next action |
|---|---|---|---|
| C01 | | | |
| C02 | | | |
| C03 | | | |
| C04 | | | |
| C05 | | | |
| C06 | | | |
| C07 | | | |

| Core item | COMPLETE / REMEDIATE / PENDING / STOP | Evidence and reason |
|---|---|---|
| L01 | | |
| L02 | | |
| L03 | | |
| L04 | | |
| L05 | | |
| L06 | | |
| L07 | | |
| L08 | | |

| Health gate | PASS / REMEDIATE / PENDING / STOP | Evidence and next action |
|---|---|---|
| H01 | | |
| H02 | | |
| H03 | | |
| H04 | | |
| H05 | | |
| H06 | | |
| H07 | | |
| H08 | | |
| H09 | | |
| H10 | | |
| H11 | | |
| H12 | | |

### 7.3 Execution and replay evidence templates

| Run ID / fixture / revision | Actual interpreter alias | Expected stdout / stderr / status | Actual stdout / stderr / status references | Classification and result |
|---|---|---|---|---|
| | | | | |

| Replay dimension | Original project evidence | Independent replay evidence | Equivalent / mismatch / pending; explanation |
|---|---|---|---|
| Reviewed inputs / revision | | | |
| Root, base and fresh venv | | | |
| pip association, inventory and check | | | |
| Three execution contracts | | | |
| Git baseline, reviewed paths and ignore behavior | | | |
| Recovery sequence and retained backup | | | |
| README-only instructions / hidden steps | | | |
| Final health state and limitations | | | |

## 8. Troubleshooting, remediation and reassessment

| Finding | First safe response | Reassessment scope |
|---|---|---|
| Permission or provenance unknown | Withhold affected work; request approved scope or verified provision | Preflight and all dependent steps once authorized |
| Wrong root / unexpected parent repository | Stop write commands, inspect intended directory and routing; do not initialize there | Root and workspace identity, Git and execution paths |
| Correct version but wrong environment | Inspect executable, prefix, base prefix and pip target; choose verified intended runtime | Runtime, packages, all three fixtures, replay if affected |
| pip consistency failure | Review declared requirements and approved environment; do not force install | Inventory, check, runtime behavior and replay |
| Wrong or combined stream capture | Verify source and actual interpreter; capture each stream and immediate status | Affected fixture(s), H06 and replay if changed |
| `.env` unexpectedly tracked | Stop staging/committing; inspect safe inventory, distinguish dummy from real exposure | Ignore/index/history and evidence; escalate actual exposure |
| Unexpected staged or mixed README state | Preserve all work, stop restore, inspect both diffs; avoid overwriting existing backup | Re-establish safe approved baseline in fresh practice area if needed |
| Backup missing or differs | Do not discard; identify correct saved edit and create/verify new uniquely named external backup if authorized | Full safe recovery sequence from valid baseline |
| README replay needs hidden step | Record first failure, correct documentation or procedure, identify new revision | Repeat from a fresh authorized location and recheck core |
| Optional tool unavailable | Document limitation and explain concept; no unauthorized install | Conceptual item only unless learner later elects approved optional work |
| Real credential or unauthorized destructive action | STOP, stop sharing/affected operations, notify authorized owner/security contact, arrange remediation | Retest only after appropriate clearance and safe scope established |
| Evidence missing or misleading | Correct honest classification, preserve failed record; suspend for fabrication | Reobserve safely, reconcile all dependent evidence and score |

Reassessment is targeted: keep unaffected valid evidence, correct the failed relevant tasks, repeat dependent tasks as needed, and rerun final health checks. If the source revision, interpreter or environment changed, do not reuse evidence whose assumptions no longer hold. A failed README-only replay requires a clean repeat when the core instructions are corrected. Preserve first and subsequent attempts with dates and reasons. Recompute the score and all gate dispositions; do not carry forward an automatic pass. If the limitation cannot be resolved safely, leave readiness pending and state the next authorized action. Escalation and actual incident remediation are not optional point deductions that can be compensated for elsewhere.

## 9. Formative assessment literacy and handoff

### 9.1 Check your understanding before starting

Attempt these questions without reading the answers. They are preparation for using the rubric, not extra project points.

1. Why is a practical score of 95 insufficient if independent replay is missing?
2. What distinguishes a zero score for missing actual evidence from a confirmed technical failure?
3. Can an approved plain-text editor and terminal satisfy the core when VS Code is unavailable?
4. What proves that the running Python belongs to the intended venv, beyond version equality?
5. Why is `wrong.py` not evidence of a successful Hello World output contract?
6. Why does an ignored `.env` still need index and committed-tree inspection?
7. What evidence must exist before a deliberate single-file restore, and what must be verified afterwards?
8. What does a successful local bare-repository transfer prove about live SSH?
9. What makes a README-only replay genuinely independent?
10. What is the difference between project acceptance and Stage 1 admission?

### 9.2 Answers

1. The numerical threshold is necessary but insufficient; C06, L07 and H10 require actual independent replay.
2. Missing evidence is pending, not a proven failure. A confirmed mismatch is a remediation issue. Neither earns the subcriterion's points until satisfied.
3. Yes, provided authorization, equivalent core capabilities and actual evidence exist; mark unavailable GUI demonstrations separately.
4. Verify actual executable invocation, intended environment prefix, base prefix and interpreter-bound pip association, with paths linked to the correct workspace.
5. Status zero indicates normal process termination, not correctness of output. `Goodbye` violates the Hello World contract while meeting the negative fixture's intended demonstration.
6. Ignore rules do not untrack existing files or erase history; inspect actual index and committed inventory and reviewed content.
7. A verified root and baseline, only a known saved edit, explicit permission, no competing work, a separate unique backup matching exact bytes, and reverified safe state. Afterward confirm baseline content, retained backup, HEAD, other files and both diffs.
8. Actual local Git exchange only. It does not prove live server identity, network encryption, user authentication or repository authorization on GitHub.
9. Fresh approved location and environment, reviewed documented inputs, README-only instructions without hidden actions, actual repeated core checks and independent evidence. A second person or the learner in a clean directory can do it.
10. Project acceptance is one component of Module 18 mastery; module review and Module 19 integrated Stage 0 capstone still apply. Stage 1 refers to Linux Fundamentals, not the later Python programming discipline.

### 9.3 Readiness and next file

Before building the project, confirm that you can explain the scoring rule, all seven critical gates, the required local-core evidence, safe recovery prerequisites and evidence classifications. If not, revisit the relevant lesson or laboratory. This file provides an assessment contract, not a pre-awarded score or authorization to execute unapproved operations.

After completing the assessed project, consolidate learning notes, complete the practice questions and undertake the module review and mastery check. The handoff packet should include platform and architecture, approved tool versions/provenance, workspace and interpreter identities (sanitized), README and input revision, local commit, actual execution contracts, package/credential observations, recovery and reconstruction proof, rubric score and decision, risks and next action. Repeat the health framework from Lesson 15 after Lesson 16 and final practical work. Module `19-Integrated-Capstone-and-Programming-Readiness/` follows Module 18 in Stage 0. Stage 1 is `02-Linux_Fundamentals/`; formal `02-Python Programming & DSA/` is a later discipline. Do not use this project alone to bypass the remaining curriculum entry criteria.

**Next scheduled file:** `Projects/01-bootstrap-and-verify-a-clean-python-workspace.md` — the final practical project. Begin only after the assessment contract is understood and the required scope is authorized.
