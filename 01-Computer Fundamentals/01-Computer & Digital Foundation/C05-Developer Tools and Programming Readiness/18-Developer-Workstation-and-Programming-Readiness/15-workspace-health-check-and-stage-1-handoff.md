# Lesson 15 — Workspace health check and Stage 1 handoff

## 1. Lesson orientation, objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `15-workspace-health-check-and-stage-1-handoff.md`

**Learning position:** After Lesson 14, before Lesson 16. This lesson consolidates the preceding fourteen lessons into a preliminary workspace health check. You will repeat the check after learning safe change recovery in Lesson 16, and again as part of the independent laboratory and project. A preliminary pass is not a final Module 18 pass or a Stage 1 entry decision.

### 1.1 The engineering problem

Imagine that a new engineer says, “Python is installed, VS Code opens, and I can print Hello World. My workstation is ready.” A teammate opens the same project and cannot run it. The editor selects a different Python interpreter, a terminal is operating in the wrong directory, the README omits a prerequisite, and a generated environment directory is accidentally tracked by Git.

Every individual tool may appear to work, yet the workspace as an integrated system is unreliable. The problem is not solved by installing more tools. It is solved by defining what readiness means, gathering relevant evidence, comparing it against explicit requirements, addressing the smallest verified gap, and repeating the checks.

A **workspace health check** is a bounded assessment of whether the intended development workspace satisfies an explicit set of operational, security, documentation and reproducibility requirements at a particular time. It is not a complete security audit, a performance benchmark, a hardware certification, or a guarantee that all future programs will run.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Explain the purpose, scope and limitations of a workspace health check and a curriculum handoff.
- Identify authorized tools, the actual project directory, shell, editor, interpreter, virtual environment and Git repository.
- Establish which observations are necessary to support each claim about readiness.
- Inspect the actual Python runtime, environment isolation and pip association without changing machine-wide settings.
- Compare the supplied programs' stdout, stderr and exit statuses against an explicit behavior contract.
- Inspect Git history, working and staged states, ignore rules and the absence of a synthetic credential file from the index.
- Explain the roles and limitations of pip, uv, lockfiles, formatters, linters, debuggers and remote repositories in a minimal workspace.
- Reconstruct a dependency-free workspace from reviewed instructions and known inputs, without copying a virtual environment.
- Record actual results, expected results, pending checks, scope limitations and safe next actions in a health report.
- Distinguish preliminary check completion, final Module 18 readiness, Stage 0 capstone completion and Stage 1 entry.

### 1.3 Prerequisite diagnostic

| Prerequisite | Recall question | Revisit if uncertain |
|---|---|---|
| Terminal, paths and streams | How do you identify the shell, current directory and previous command's exit status? | Module 11; Lessons 01–02, 14 |
| Runtime and processes | How does a saved program become a running process? | Module 12; Lessons 01, 04–05 |
| Networking and security | Why are trusted software, verified server identity and least privilege important? | Modules 13–14; Lessons 03, 11–12 |
| System performance and diagnosis | How do observations differ from hypotheses? Why check available disk space? | Module 17 |
| Python environments | Which evidence distinguishes a base Python from a project venv? | Lessons 04–06 |
| Dependencies and reconstruction | What differs between a declaration, installed-state snapshot and lockfile? | Lessons 07–08 |
| Code quality tools | Which tool addresses formatting, static warnings and runtime inspection? | Lesson 09 |
| Version control | What do the working tree, index, HEAD and remote represent? | Lessons 10–12 |
| Documentation | What should a README and a private evidence record contain? | Lesson 13 |
| Output verification | Why can a program returning status zero violate its output requirement? | Lesson 14 |

If you cannot answer a prerequisite question, revisit the relevant lesson before executing the dependent procedure. Do not infer competence from having downloaded or read a file. Lesson 16 is a forward dependency for the final recovery gate, not for this lesson's preliminary check.

### 1.4 Learning sequence and scope

Understand the workspace model → establish the health contract → inspect existing state → execute only known fixtures → check repository and dependency evidence → reconstruct independently → document results → identify unresolved gates → complete Lesson 16 → repeat and assess the integrated work.

This lesson does not introduce independent Python programming, automatic environment repair, CI/CD implementation, full security auditing, system tuning, GPU configuration or production deployment. No paid tools, cloud compute, GitHub account, real credential or new hardware is needed. Use the supplied dependency-free programs and the skills from earlier lessons. Do not perform the change-discarding recovery exercise before Lesson 16.

## 2. Fundamental concepts — health, readiness and handoff

### 2.1 Health is a relationship between a requirement and evidence

A health check asks a concrete question about a specific target. For example, “Does the Python executable in the intended project `.venv` produce the specified output using the supplied file?” is testable. “Is my computer good?” is not specific enough.

| Element | Meaning | Example |
|---|---|---|
| Target | The bounded system being evaluated | The project `module18-health-preliminary` |
| Requirement | The property that must hold | `hello.py` produces the expected line |
| Method | How the property will be observed | Run the known file with the explicit venv executable |
| Expected result | The behavior specified before execution | stdout: `Hello, Module 18!`; stderr empty; status 0 |
| Observation | The result actually obtained | Fill this in after executing |
| Interpretation | What the observation establishes and does not establish | One fixture met its output contract in this environment |
| Gate | A requirement whose result affects a decision | Correct output and verified interpreter required |
| Next action | The smallest safe follow-up | Investigate mismatch or repeat after a change |

Do not confuse an instruction (what to do), a prediction (what should happen), an observation (what happened) and a decision (whether the evidence satisfies a requirement).

### 2.2 Health check versus related activities

| Activity | Question answered | Example | Limitation |
|---|---|---|---|
| Inventory | What exists? | Python, Git and editor versions | Availability is not successful integration |
| Configuration verification | Is the intended setting active? | Selected Python executable matches the project | A setting may be overridden elsewhere |
| Functional check | Does a known operation behave as expected? | Run the supplied Hello World | One example does not establish all behavior |
| Dependency check | Are installed declared requirements compatible? | `python -m pip check` | Does not prove absence of vulnerabilities or successful imports |
| Reproduction check | Can a known workspace be recreated? | Fresh venv in a separate directory | Same-machine repeat is not universal portability |
| Security-oriented check | Are selected protections in place? | Dummy `.env` ignored and not tracked | Not a comprehensive secret or malware scan |
| Readiness assessment | Has the learner satisfied knowledge and practical gates? | Module project and review | A working tool alone cannot establish mastery |
| Handoff | Can the next learner or reviewer understand and use the evidence? | README, version inventory, blockers and results | Documentation alone cannot prove execution |

A health check may combine all these activities. The combined decision still has a limited scope and date.

### 2.3 Preliminary, final and stage-level readiness

The curriculum is organized into disciplines, stages, categories, modules and files. Its stage numbers are not the same as the leading folder number of every path.

```text
01-Computer Fundamentals/
  01-Computer & Digital Foundation/          (Stage 0)
    C05-Developer Tools and Programming Readiness/
      18-Developer-Workstation-and-Programming-Readiness/
        Lessons 01–14: foundational capabilities
        Lesson 15: preliminary health check
        Lesson 16: safe change recovery
        Repeat health check + Labs + Projects + mastery
    C06-System Performance Engineering and Integrated Assessment/
      19-Integrated-Capstone-and-Programming-Readiness/
        09-reproducible-python-workspace-verification.md
        10-capstone-evidence-portfolio-and-technical-review.md
        11-stage-0-final-knowledge-assessment.md
        12-stage-0-practical-assessment.md
        13-stage-1-entry-criteria-and-remediation-plan.md
  02-Linux_Fundamentals/                     (Stage 1)
    00-Stage-1-Overview/
      SC01-Learning-Planning-Prerequisites-and-Stage-Transition/
        stage-0-to-stage-1-transition.md

Later discipline: 02-Python Programming & DSA/
```

This is a selective map, not the complete project tree. Stage 1 here means the Linux Fundamentals stage of Computer Fundamentals. Formal Python programming is a later discipline. Module 18 prepares for both, but it does not replace Stage 1 or authorize skipping the Stage 0 integrated capstone. Module 17 also remains part of the Stage 0 curriculum; the map highlights the Module 18 handoff rather than suggesting that any omitted module may be skipped.

| Decision level | Required basis | What can be concluded |
|---|---|---|
| Lesson 15 preliminary check | Applicable observations, explanations and documented outstanding gates | A preliminary baseline is established; recovery and final assessment remain |
| Module 18 final practical readiness | Repeat after Lesson 16, independent reconstruction, project, evidence and mastery requirements | The module's defined workstation capabilities have been demonstrated, if all gates pass |
| Stage 0 completion | Module 19 and all other applicable Stage 0 requirements | Integrated foundational readiness, according to the capstone's criteria |
| Stage 1 entry | Stage 0 entry decision plus applicable Stage 1 prerequisites and lab setup | Readiness to begin the authorized Linux learning environment |
| Later Python programming | Applicable preceding discipline and programming prerequisites | Readiness for formal programming according to that curriculum |

A handoff packet travels across these boundaries; it does not grant approval independently.

## 3. Internal working mechanisms — how the checks fit together

### 3.1 Workspace architecture

```text
        Authorized machine, user account and tool provenance
                            |
                 OS / filesystem / processes
                            |
   +------------------------+-----------------------+
   |                                                |
   | Editor workspace                             Shell
   | (selected interpreter)                       (cwd, PATH)
   |       |                                        |
   |       +------ compare actual executable -------+
   |                         |
   |  saved source ------> Python process in project .venv
   |                         |              |
   |                     stdlib        site-packages / pip
   |                         |              |
   |                  stdout / stderr / exit status
   |                         |
   +--------- output contract and observations ------+
                            |
    Git working tree <--> index <--> recorded commit
                  |         |         |
            ignore rules    |     optional local remote
                            |
               README / private evidence / backup
                            |
            fresh independent reconstruction + review
                            |
          preliminary baseline or final readiness decision
```

The arrows represent relationships and observation paths, not one mandatory software execution sequence. Git does not execute Python as part of normal commits, and a virtual environment is not an OS security sandbox. An editor may launch a process through a different mechanism from its integrated shell. Check each context separately.

### 3.2 Identity checks: three paths, three different questions

| Identity | Question | Observation | Failure example |
|---|---|---|---|
| Shell cwd | Where are relative filenames resolved for this command? | `pwd` or `Get-Location` | Running `hello.py` from a sibling directory |
| Interpreter | Which Python actually executes the program? | `sys.executable`, version and prefixes | Shell uses base Python, editor selects `.venv` |
| Repository root | Which Git working tree is this command inspecting? | `git rev-parse --show-toplevel` | A parent repository is selected accidentally |

An editor workspace is an additional context. Opening a folder does not guarantee that every terminal is in that folder. A shell cwd may legitimately be a subdirectory of the repo. For this exercise, all project checks run from the verified root to avoid ambiguity.

`PATH` helps the shell select executables by name; aliases, functions and launchers may affect that selection. An explicit path to a verified venv executable reduces ambiguity without requiring activation or a global PATH edit. `sys.path`, by contrast, concerns Python module lookup, not shell command discovery.

### 3.3 Environment and package checks

Python uses the environment's runtime configuration to distinguish the venv prefix from its underlying base prefix. In a normal venv created for this lesson, `sys.prefix != sys.base_prefix` is expected to be `True`. The executable path and prefixes must also correspond to the intended project, because a true comparison could describe an entirely different venv.

```text
Base Python installation
  ├── interpreter and standard library
  └── project .venv
      ├── pyvenv.cfg (base configuration)
      ├── environment executable / link / redirector
      └── environment package directory
          └── pip, if provisioned
```

`python -m pip --version` identifies the pip invoked by that Python; inspect its reported location. `pip list` inventories installed distributions, and `pip check` checks declared installed dependency relationships. An environment may be consistent but wrong for the project, lack an undeclared required package, contain vulnerable software or use a different interpreter. A version string, activation prompt or successful dependency check alone does not establish all of these properties.

For this lesson the dependency contract is deliberately small: no application-level third-party dependencies are required. Environment bootstrapping tools such as pip may still be present. The exact inventory depends on Python distribution and tool versions. Do not remove necessary bootstrapping tools to make the list empty.

An optional uv-managed project has a distinct workflow. A lock freshness check compares the project's declarations and its lock according to uv's rules. It does not prove the environment has been synchronized or that arbitrary runtime results match. Do not run uv in an ordinary pip-only practice project merely to create a lock; preserve the project's declared management approach.

### 3.4 Execution and version-control checks

An operating system starts the selected Python process. The program's output streams and the returned termination status are distinct observations. Capture the status immediately in the correct shell. An intentional nonzero status may be the correct result of a negative test. A status of zero may still accompany incorrect output.

Git records a different dimension of the system. The working tree contains current files; the index represents staged content; HEAD identifies the checked-out commit (once an initial commit exists). A normal status check describes differences among these and untracked files. It does not describe the contents of every ignored file, remote server, external backup, Python dependency or old commit. Inspect named paths and both diffs; verify that the dummy `.env` is absent from the index, not merely absent from ordinary status.

A clean intended Git state is useful as a reproducible baseline. It is not proof that the repository is secure or that the program works. Conversely, a known, reviewed unstaged change is not necessarily a defect. Its acceptability depends on the health contract. In the baseline exercise below, a clean non-ignored working tree is required after the planned commit.

### 3.5 Why checks must be independent

Consider these illustrative counterexamples:

| Observation | Counterexample | Additional check needed |
|---|---|---|
| Python reports the expected version | Two environments use the same version | Actual executable and prefixes |
| Prefix comparison is true | A different project's venv is active | Compare prefix with intended root |
| pip check succeeds | The program uses the wrong source file | Inspect cwd and execution contract |
| Program status is zero | `wrong.py` prints `Goodbye` | Compare stdout with requirement |
| Git status is empty | An ignored file is present or an old commit contains a secret | Check ignore and tracking policy; assess history and incident context separately |
| README is well formatted | It omits a prerequisite | Fresh reconstruction from documented inputs |
| Local Git clone succeeds | No SSH connection occurred | Separate SSH/host/authorization evidence if required |

The engineering principle is to validate the precise claim with relevant evidence, not infer a stronger claim from an unrelated success.

## 4. Health contract, readiness gates and evidence requirements

### 4.1 Define the scope first

A check is meaningful only if the target is clear. Record date/time with timezone, operating system and version, hardware architecture, shell, authorized directory, approved software sources and actual tool versions. Note whether the environment is local Windows, macOS, Linux or an authorized existing WSL environment. Windows and WSL are separate runtime environments; do not mix their virtual environments or executables.

Use the smallest sufficient environment. Existing approved tools are preferable. No universal memory or storage minimum is imposed by this lesson; inspect available space through the OS file manager or approved disk inventory, and make sure the practice directories and two venvs fit without impacting existing work.

### 4.2 Evidence classes and gate results

Use the evidence classes established in Lessons 13–14. The class describes the origin of evidence; the result describes whether a requirement is met.

| Evidence class | Meaning |
|---|---|
| OBSERVED | Directly inspected or executed on a specified environment at a recorded time |
| EXPECTED | Predicted behavior defined before execution |
| ILLUSTRATIVE | Constructed explanation or fictional example |
| SUPPLIED | Provided fixture or diagnostic information, not automatically an actual result |
| PENDING | Required observation not yet performed or unavailable |

| Gate status | Meaning | Appropriate response |
|---|---|---|
| PASS | Required knowledge and applicable actual evidence meet the stated gate | Preserve evidence and continue within scope |
| REMEDIATE | Evidence identifies an unmet requirement | Correct the smallest cause safely and repeat affected checks |
| PENDING | Evidence, authorization, tooling or a scheduled prerequisite is missing | Identify blocker and next authorized action; do not count as a pass |
| STOP | Safety breach or unsafe situation requiring resolution | Stop relevant activity, preserve privacy, notify appropriate owner and resolve before retesting |

An expected negative test (e.g., `failure.py` returning 3) can receive PASS when the required failure is correctly observed and interpreted. `wrong.py` must fail the Hello World application contract; the **verification exercise** passes if you correctly identify and explain that mismatch. Do not report `wrong.py` itself as a correct Hello World program.

Use these statuses for individual gates and state clearly whether the check is preliminary or final. Optional unavailable capabilities may be marked PENDING with scope explicitly optional; they do not block core local readiness unless a later authorized assessment specifically requires them. Mandatory missing evidence does block readiness. A STOP overrides a favorable score or other passed gates.

### 4.3 Integrated gate matrix

This matrix is the lesson's operational checklist. Its final recovery and mastery rows cannot be certified by a preliminary check alone.

| ID | Gate | Required basis for PASS | Preliminary treatment |
|---|---|---|---|
| H01 | Authority and provenance | Approved workspace/tools, OS/architecture and version record, no unauthorized access or changes | Inspect before all operations |
| H02 | Project root | Editor/file manager and shell root verified; Git root matches after initialization | Check actual context |
| H03 | Interpreter identity | Approved base and intended venv paths/versions reconciled; editor selection checked if available | Observe or mark unavailable |
| H04 | Isolation | Project prefix differs from base and matches intended environment; pip target verified where required | Direct executable inspection |
| H05 | Dependencies | Minimal application dependency contract, package inventory, successful pip check; explain declaration/lock distinction | Inspect local state |
| H06 | Execution | Correct separate stream/status results for all supplied fixtures and correct interpretation | Execute supplied code |
| H07 | Repository | Correct root, explicit reviewed tracked files, valid local commit and intended state; both diffs understood | Create/inspect disposable baseline |
| H08 | Secrets | Dummy `.env` ignored and untracked; value-free template only tracked; no real credentials | Verify actual index and rules |
| H09 | Recovery | Inspect both diffs, demonstrate selective unstaging, verify external backup and authorized single-file restoration | PENDING — Lesson 16 and later assessed practice |
| H10 | Reproduction | Fresh environment or clone/rebuild from reviewed instructions and inputs; behavior compared | Perform initial replay; repeat independently for final assessment |
| H11 | Documentation | Reconstructable README, accurate notes, sanitized evidence, documented assumptions | Review and replay |
| H12 | Limitations | Distinguish live from conceptual/optional evidence; document blockers, risks and next actions | Always record, even if checks pass |

Supporting knowledge requirements: explain quality tooling (Lesson 09), remote/SSH trust (Lesson 11), package management and locking (Lessons 07–08), and safe troubleshooting. Live editor or optional service checks must be recorded separately when unavailable. A restricted plain-editor track can demonstrate equivalent local workspace behavior while keeping VS Code-specific observations pending. Lack of Python or Git prevents core live execution evidence. Do not invent alternate gate criteria to turn missing core evidence into a pass.

### 4.4 A reproducible evidence record

Use one entry per operation, not one blanket screenshot for the entire lesson. Keep original private evidence outside the repository; share only redacted summaries. Preserve observations even when they disagree with expectations.

| Field | Illustrative example — not an actual test result |
|---|---|
| Check ID | H04 |
| Date/time/timezone | To be recorded at execution |
| Platform / shell / version | To be recorded from the authorized environment |
| Scope | `<LAB_ROOT>/.venv` (redacted label) |
| Action | Explicit environment executable, prefix comparison |
| Expected | `True` and the intended prefix |
| Observed | PENDING until measured |
| Evidence class | PENDING |
| Gate result | PENDING |
| Interpretation | A true result alone does not identify the project |
| Next authorized action | Compare actual prefix with the intended root |

Never paste a full environment dump, raw credentials, private SSH key, personal home directory path, account name or credential-bearing remote URL into evidence. Redaction should preserve technical relationships: use `<LAB_ROOT>`, `<BASE_PYTHON>` and `<VENV_PYTHON>` consistently rather than altering the meaning of the observation. A screenshot is not required if a minimal sanitized record is sufficient.

## 5. Engineering decisions, safety and compatibility

### 5.1 Choose an appropriate access track

| Track | Available resources | What to do | Readiness consequence |
|---|---|---|---|
| A | Approved editor, Python with venv/pip and Git | Complete actual local exercise and editor identity inspection | Can gather all preliminary core evidence |
| B | Approved plain editor and terminal, Python and Git | Use equivalent local file and runtime checks | Core operations can be observed; VS Code-specific checks remain pending |
| C | Missing Python/Git, read-only device or no authorized workspace | Complete paper predictions, diagrams and supplied scenario analysis | Core live evidence pending |
| D (optional) | Approved existing uv or separately authorized GitHub/SSH | Inspect the relevant separate project or explain prior demonstration | Optional evidence only; do not substitute for core checks |

The tracks reflect the module's safety policy. Do not change security policy, install untrusted software or use an administrator account to make a check pass. If tool installation is necessary, return to Lessons 03–04 and the approved installation process. A supported tool release should be chosen for the actual learning environment; this lesson does not impose a specific minor version.

### 5.2 Read-only inspection versus controlled writes

The initial inspection uses directory listings, version queries and identity checks. Executing a known script starts a process; Git status can update internal metadata or caches, even though it is not intended to change source contents. Environment creation, Git initialization, staging, committing and stream capture are controlled writes inside a new private workspace. None is permission to operate on an arbitrary repo or shared system.

| Action | Affected state | Safety rule |
|---|---|---|
| Inspect root, tool versions, prefixes | Observational output; ordinary runtime activity | Use verified commands in the intended context |
| Create `.venv` | New files and directories; bundled package bootstrap | New empty destination only; no global install |
| Initialize Git | `.git` metadata | Confirm root is not in another repo |
| Stage named files | Index | Review exact contents and paths first |
| Commit | Local objects, branch reference, metadata | Synthetic repo-local identity; respect existing signing/hook policies |
| Capture stdout/stderr | New evidence files | Private new filenames; never overwrite evidence |
| Recreate | New sibling project and fresh environment | No copying `.venv` or old `.git` |
| Restore a tracked file | May discard working-tree changes | Deferred to Lesson 16; external backup and explicit consent required |

Stop if you discover unexpected repository ancestry, real credentials, unknown code, unapproved network activity, a security prompt, low disk space or a path that escapes the authorized scope. Ask the environment owner for assistance instead of bypassing a restriction. Do not disable extension trust, execution policy, commit signing or corporate security controls. Avoid editing the registry, system PATH, system Python, SSH configuration or global Git settings for this exercise.

### 5.3 Platform considerations

Use the matching shell, not a mixture of syntax. The main tracks are PowerShell on Windows and Bash/zsh on Linux/macOS. On an approved existing WSL installation, use Linux instructions within the Linux environment. Windows Command Prompt equivalences are included in the reference; select one track for the practical exercise.

| Platform | Common executable location inside the project | Base interpreter consideration |
|---|---|---|
| Windows PowerShell | `.\.venv\Scripts\python.exe` | Verify actual existing Python; modern install managers may download a runtime if invoked without one |
| Linux Bash/zsh | `./.venv/bin/python` | Approved distro Python may require the separately provided venv support package |
| macOS Bash/zsh | `./.venv/bin/python` | Check installed interpreter and architecture; do not assume system Python |
| WSL (existing authorized installation) | `./.venv/bin/python` | Linux runtime distinct from Windows runtime |

No activation is required. Use the direct executable path if PowerShell activation is disallowed. The examples assume the shell is already at the verified project root. Commands must be executed individually and checked before continuing; the blocks are not an automatic repair script. If a shell is configured to terminate after any nonzero status, use an approved interactive workflow to observe the expected negative tests rather than changing its security settings or blindly continuing a script.

## 6. Tools, commands and verification reference

### 6.1 Inventory and location

| Purpose | Bash/zsh | PowerShell | Meaning / verification |
|---|---|---|---|
| Current directory | `pwd` | `Get-Location` | Compare with intended workspace, not just final folder name |
| Directory entries | `ls -a` | `Get-ChildItem -Force` | Show dot/hidden entries where applicable; does not prove every file accessible |
| Python discovery | `command -v python3` | `Get-Command python -All` | Discover candidate command; not proof of actual runtime |
| Git discovery | `command -v git` | `Get-Command git -All` | Confirm approved command before invoking |
| Git version | `git --version` | `git --version` | Record actual version; Git 2.28+ for explicit initial branch option below |
| Editor identity | GUI About / workspace folder | GUI About / workspace folder | Record version and selected interpreter if approved extension available |

On Windows, inspect `Get-Command py -All` if `py` is the approved launcher instead. Only invoke `python` or `py` once the intended already-installed runtime is established; a Store alias or install-manager auto-install is not a harmless version check. Use the verified existing interpreter path if command resolution is ambiguous. No installation is required merely to inventory a restricted environment.

### 6.2 Runtime and dependency commands

From the verified root, with an existing approved base interpreter, create `.venv` only if it does not exist and you intend to create a new disposable environment. Verify the base version and identity before creation.

**Bash/zsh** (use `python3` only after verifying it is the intended base):

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
echo $?
```

**PowerShell** (use `python` only after verifying the existing base; substitute a previously verified explicit executable or appropriate `py` invocation if necessary):

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
$LASTEXITCODE
```

`--version` reports the invoked tool's version. `-c` executes the supplied short Python inspection statement; `import sys` accesses the interpreter's system information, `print` displays each requested property. `!=` compares two values for inequality. `-m` runs a named Python module as a program using that interpreter. `venv .venv` creates the specified environment directory; `pip --version` reports pip's identity, `list` inventories installed distributions, and `check` verifies declared installed dependency compatibility. The PowerShell call operator `&` invokes the specified command. None of these commands installs application-level third-party packages; standard venv creation ordinarily bootstraps bundled pip unless unavailable or configured otherwise. Do not request pip upgrades or additional packages for this activity.

Expected for the new ordinary venv: Python version matches selected base, environment executable and prefix identify the intended `.venv`, prefix comparison is `True`, pip belongs to that environment if present, and dependency check returns zero without reported conflicts. If the base command itself identifies a venv, reconcile the underlying approved base and document the actual creation inputs; do not falsely call an existing unrelated environment the system interpreter. If pip is unavailable, record the mandatory check as pending and consult approved installation guidance.

A version match and prefix difference are not sufficient unless the paths and actual package association are also correct. Do not change PATH or PYTHONPATH permanently to correct an observation.

### 6.3 Repository inspection commands

Use these only in the authorized synthetic repository after confirming that Git is available. The common syntax works in the named shells when compatible Git is installed.

| Command | Purpose / arguments | Expected interpretation and limitations |
|---|---|---|
| `git rev-parse --show-toplevel` | Discover current working-tree root | Before init, expected nonzero outside a repo; after init, must identify the intended root |
| `git status --short` | Compact working/index status | Empty after a planned clean commit, but does not list ordinary ignored files |
| `git status --ignored --short` | Include ignored entries | `!!` denotes an ignored path reported by status; may collapse directories |
| `git check-ignore -v -- .env` | Show matching rule and source for named dummy path | A positive exclusion rule and status 0 expected for this untracked dummy; no match or tracked file needs investigation |
| `git ls-files -- .env` | List matching tracked/index entries | Empty output expected; zero exit alone does not prove absence |
| `git ls-files` | List indexed paths | Compare complete names against approved file list |
| `git diff` | Compare working files against index | Empty if no tracked unstaged differences; untracked files not shown |
| `git diff --staged` | Compare index against HEAD (empty tree if unborn) | Review content before commit; does not show later unstaged edit |
| `git log -1 --oneline` | Show latest reachable commit on current HEAD | Verify message and commit identity after first commit |
| `git rev-parse HEAD` | Resolve full current commit ID | Requires a valid commit; record it privately or share only if appropriate |
| `git remote -v` | Inspect configured remote URLs | No remote needed; redact URL before sharing, never connect for this check |

`--` terminates option interpretation for a named path. Do not run diffs of a real suspicious secret file in a shared terminal or include them in evidence. Stop and escalate if actual sensitive material is found. `git diff` may use configured helpers in some environments; inspect only the trusted disposable project. If unusual config, hooks or external tools appear, ask the owner rather than disabling security controls.

### 6.4 Program status capture

Run one known script at a time. In Bash/zsh, `echo $?` reports the previous command status; in PowerShell, `$LASTEXITCODE` reports the exit code of the last relevant native executable. PowerShell's `$?` is a Boolean success indicator, not the same numeric code. A failed launch may not update `$LASTEXITCODE` as expected, so first establish that the native process actually ran. Capture immediately, not after inspecting another file or command. On Command Prompt, use `echo %ERRORLEVEL%` on a separate interactive line immediately after the native executable; do not use stale values from a parenthesized batch block.

If using Command Prompt instead of PowerShell, `cd` alone displays cwd, `dir /a` lists entries including hidden files, `where python` locates candidate executables, and `.venv\Scripts\python.exe` invokes the verified environment. Use the same Python arguments, and the same Git commands, provided the approved executable is available. No `&` or `$LASTEXITCODE` syntax in Command Prompt. Use the correct shell reference from Lesson 14 if additional stream capture is needed.

### 6.5 Optional uv check

Only for an existing authorized, separate uv project with known `pyproject.toml`, `uv.lock`, appropriate interpreter and supported uv options. Verify that no environment override targets another project. The ordinary pip-managed workspace does not require this command.

Bash/zsh, in a separate temporary shell:

```bash
uv --version
uv help lock
export UV_PYTHON_DOWNLOADS=never
uv lock --check --offline
echo $?
```

PowerShell, in a separate temporary shell:

```powershell
uv --version
uv help lock
$env:UV_PYTHON_DOWNLOADS = "never"
uv lock --check --offline
$LASTEXITCODE
```

`--check` requests a lock freshness check rather than an update; `--offline` disables network access; `UV_PYTHON_DOWNLOADS=never` prevents uv-managed Python downloads on versions supporting this setting. These environment assignments affect the current shell and inherited processes; close that dedicated shell when done. Check the installed tool's help and existing project settings first. If required information or artifacts are missing, mark the optional check pending; do not regenerate a lock or synchronize a different environment to force success. A successful lock check is not proof of synchronization, package security or application correctness. Use Lesson 08 for the separate controlled lock/sync exercise.

## 7. Guided practical activity — establish a preliminary health baseline

**Goal:** Establish a minimal, trustworthy baseline that can be independently reconstructed and checked again after Lesson 16. This is a lesson-level exercise, not the integrated guided laboratory or assessed project. Do not reuse the curriculum folder as a practice repository.

**Tools:** Existing approved editor or plain-text editor, file manager, terminal, Python with venv and pip, Git (2.28+ for `--initial-branch`), sufficient disk space and ordinary user permissions. Use no third-party application dependencies. No network connection or remote service is required. Use the matching shell commands in §6 and below. If Python/Git or an authorized writable directory is unavailable, perform the conceptual version on paper, and mark actual checks PENDING. Do not invent command output.

### 7.1 Prepare the bounded workspace (H01–H02)

Create a new empty parent folder with a name such as `module18-lesson15-practice` in your authorized private learning area. Using the file manager, create the preliminary project and a separate private evidence folder. Reserve a new sibling name for the replay, but do not create an environment there until the reproduction step.

```text
module18-lesson15-practice/
  module18-health-preliminary/
    hello.py
    failure.py
    wrong.py
    README.md
    .gitignore
    .env.example
    .env                  # synthetic dummy only, never track
    .venv/                # generated in step 7.3
    .git/                 # generated in step 7.5
  module18-health-replay/  # fresh reconstruction in step 7.7
  evidence-private/       # private reports and captures, outside both repositories
```

This is a practice directory tree, not a change to the original curriculum tree. Use new names if these directories exist; never overwrite a previous exercise. Keep both repositories outside any existing Git working tree and away from sensitive or synchronized folders. Use the OS file manager to inspect disk availability and permission boundaries.

1. Open only `module18-health-preliminary` in the approved editor. Confirm the displayed root. In restricted mode, use only approved features; alternatively use the plain-editor track.
2. Open a terminal at that root and run the inventory commands in §6.1. Verify actual cwd and tool discovery. Compare the root with the editor/file manager.
3. Run `git rev-parse --show-toplevel` and capture its status immediately using the appropriate shell. Expected here: nonzero and a not-a-repository diagnostic because no repository has been created. If it identifies a parent or another repository, stop and select a different location. Another error (such as permission denied) is not equivalent to a verified empty location; investigate safely.
4. Record the approved source, version, architecture and scope of each available tool. Confirm the base Python using §6.2, without blindly invoking an unknown alias. If any mandatory tool is unavailable, record the blocker and stop the dependent operations.

**Evidence:** authorization statement, redacted absolute root, OS/version/architecture, editor and shell identity, base Python and Git versions, and result of the pre-initialization repository check. Gate H02 is initially provisional until the actual Git root is verified.

### 7.2 Create and inspect the supplied fixtures (H06, H08, H11)

Use a plain-text editor to create new files at the root. Save each one with the exact filename, confirm it does not have an unexpected `.txt` suffix, and read it back. The following source programs reproduce the roadmap's three contracts exactly.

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

The first prints a line to standard output. The second uses the supplied `sys.stderr` stream and requests exit status 3. The third executes normally but deliberately violates the Hello World requirement. You are not asked to design a program or fix the third fixture. Predict outcomes before running them.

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

The first rules exclude generated environment and cache state. `.env` and `.env.*` exclude eligible untracked configuration paths; the later `!.env.example` exception makes the template eligible for tracking when no other applicable exclusion prevents it. `evidence/private/` provides an additional exclusion but private evidence will actually be outside the repo. Ignore rules do not remove existing tracked content or historical objects.

`.env.example` (template, no actual value):

```text
DUMMY=
```

`.env` (fictional marker only; do not use real data):

```text
DUMMY=NOT_A_SECRET
```

Review every intended tracked file for safety. Do not source `.env`, pass it to an application, enter real credentials or display existing environment variables. The fixtures do not need to read this file. Its purpose is only to verify the exclusion policy.

#### Sample project README

Create `README.md` with the following content, adapting only actual environment and approved command details. The inner code blocks are part of the README, not additional instructions to execute immediately. Record actual results separately from expected outcomes. The README and reviewed supplied files together form the reconstruction inputs.

````markdown
# Module 18 — Workspace health practice

Purpose: practice

## Purpose and scope

Verify a minimal dependency-free Python workspace and a local Git baseline.
The failure and wrong-output programs are intentional negative examples.
No real credentials, network services or application-level packages are needed.

## Prerequisites

An authorized private project root, approved installed Python with venv and pip,
Git 2.28 or later for the explicit main-branch option, a text editor and terminal.
Record the actual tested OS, architecture, shell and Python/Git/pip versions
in your private report. Reuse the verified existing base interpreter; do not
install software automatically. Commands below assume the project root and a
fresh directory, and each command is checked before the next is run.

## Project inputs

Copy the reviewed supplied `hello.py`, `failure.py`, `wrong.py`, `.gitignore`,
`.env.example` and this README from the approved source into the new root.
Create a new `.env` containing only the literal `DUMMY=NOT_A_SECRET`.
Never copy a virtual environment, `.git`, raw evidence or any real secrets.
Verify that `.env.example` has only `DUMMY=` and review all source before running.
The dummy `.env` must be ignored and untracked.

## Setup and run — Linux/macOS Bash or zsh

Use `python3` only if it is the verified intended existing base.
Before creation, use `git rev-parse --show-toplevel` to check that the folder
is outside any existing Git repository. If `.venv` exists or the directory
is inside another Git repo, stop. Investigate any unexpected error.

```bash
pwd
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
echo $?
./.venv/bin/python hello.py
echo $?
./.venv/bin/python failure.py
echo $?
./.venv/bin/python wrong.py
echo $?
```

## Setup and run — Windows PowerShell

Use `python` only if it selects the verified installed base; substitute the
approved existing executable or launcher invocation as needed. Do not trigger
an install-manager download. Before creation, use `git rev-parse --show-toplevel`
to verify the folder is outside any existing repo. If `.venv` exists or the
directory is inside another Git repo, stop. Investigate any unexpected error.

```powershell
Get-Location
python --version
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
$LASTEXITCODE
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

## Expected behavior

The environment prefix comparison is True and the executable identifies the
new project. Pip should be associated with the environment and its dependency
check should return zero with no broken declared requirements.

| File | stdout (line) | stderr (line) | Exit status |
|---|---|---|---:|
| hello.py | Hello, Module 18! | empty | 0 |
| failure.py | empty | Synthetic failure | 3 |
| wrong.py | Goodbye | empty | 0 |

Capture statuses immediately. Terminal text may combine streams, so separate
stream evidence is required for the health report. Create a private sibling
`evidence-private/` folder if one does not already exist in the authorized
parent. Verify all six output filenames are new before using `>` or `2>`;
choose different names if existing evidence would be overwritten. On Bash/zsh:

```bash
./.venv/bin/python hello.py > ../evidence-private/replay-hello-out.txt 2> ../evidence-private/replay-hello-err.txt
echo $?
./.venv/bin/python failure.py > ../evidence-private/replay-failure-out.txt 2> ../evidence-private/replay-failure-err.txt
echo $?
./.venv/bin/python wrong.py > ../evidence-private/replay-wrong-out.txt 2> ../evidence-private/replay-wrong-err.txt
echo $?
```

On PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py > ..\evidence-private\replay-hello-out.txt 2> ..\evidence-private\replay-hello-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py > ..\evidence-private\replay-failure-out.txt 2> ..\evidence-private\replay-failure-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py > ..\evidence-private\replay-wrong-out.txt 2> ..\evidence-private\replay-wrong-err.txt
$LASTEXITCODE
```

Read each file locally and record the actual text and captured status. A shell
may add formatting or use different newline/encoding conventions; report such
limitations honestly. If redirection fails, the observation is not sufficient.
The last fixture violates the Hello World output requirement despite status 0.

## Local Git baseline

Check `git rev-parse --show-toplevel` before initialization; it must fail because
this is not inside a repository. Investigate other errors rather than ignoring
all failures. Inspect actual files, then run in the verified new root:

```text
 git init --initial-branch=main
 git rev-parse --show-toplevel
 git config user.name "Module18 Learner"
 git config user.email "learner@example.invalid"
 git check-ignore -v -- .env
 git ls-files -- .env
```

Proceed only if the actual root matches, `.env` is excluded, and its index
listing is empty. Review the six permitted files, and run:

```text
 git add -- hello.py failure.py wrong.py README.md .gitignore .env.example
 git diff --staged
 git status --short
```

Review all staged content; no generated environment, dummy `.env` or private
records may be staged. Only after that review:

```text
 git commit -m "Add workspace health baseline"
 git log -1 --oneline
 git ls-files
 git status --short
 git status --ignored --short
```

The six named files must be tracked, and `.env` and `.venv/` excluded. A clean
ordinary status is expected after the commit. Use synthetic local identity only
in the disposable repo; never override organizational hooks/signing policies.
No remote is needed.

## Troubleshooting and limitations

Check cwd, actual executable, prefix, pip location, Git root, reviewed source
and output contract before attempting a change. Do not alter system PATH,
execution policies or system Python. Record missing tools and permissions as
pending. Repeat the run in a fresh environment. This demonstrates a minimal
local workspace, not security certification, cross-platform reproducibility,
SSH access, safe change recovery or Stage 1 approval.
````

The sample uses the original `Purpose: practice` line so a later disposable recovery demonstration can modify a known line. Do not modify it to simulate recovery yet. A README is useful only if the supplied inputs and actual environment are identified; it is not an installation guarantee.

### 7.3 Verify the interpreter, venv and dependencies (H03–H05)

Follow §6.2 for your shell. Use the already approved base interpreter; do not create `.venv` if the destination exists. After creation, inspect the generated `pyvenv.cfg` through the editor if safe; verify `include-system-site-packages = false` for this ordinary venv. Do not edit this file to correct the environment. Record interpreter identity and actual prefix separately; some executables are links or redirectors, so inspect runtime-reported paths rather than demanding physically separate executable bytes.

Check the reported pip location, installed package list, and `pip check` result. The application requires no third-party package. Unexpected installed distributions require investigation, not indiscriminate deletion. If an approved Python extension is available, use the interpreter-selection UI (commonly `Python: Select Interpreter`) and visually compare its chosen path with the direct invocation. Open a new terminal if appropriate and verify its runtime separately. A selected interpreter and terminal activation are related but independent checks; a fresh terminal can behave differently depending on configuration. Do not force activation or trust an unknown workspace.

If using an approved plain editor, record editor/shell root and the explicit environment invocation, and mark the VS Code-specific check pending. A known base-interpreter command may legitimately remain available even when the project venv is selected in the editor. Record which invocation is used for this exercise.

**Expected:** The project-specific executable runs, its prefix identifies the intended `.venv`, the base prefix refers to the approved underlying installation, and `pip check` has no declared conflicts. Record actual observed results and the limits of those claims.

### 7.4 Check the execution contracts (H06)

Before executing, verify all three saved source files match the provided code. Use the explicit venv executable; capture each status immediately.

Bash/zsh:

```bash
./.venv/bin/python hello.py
echo $?
./.venv/bin/python failure.py
echo $?
./.venv/bin/python wrong.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py
$LASTEXITCODE
```

The following table is EXPECTED, not your result. A line normally ends in the platform's newline representation; compare the specified text and stream, not platform-dependent newline bytes alone.

| Fixture | stdout | stderr | Status | Interpretation |
|---|---|---|---:|---|
| `hello.py` | Hello, Module 18! | Empty | 0 | Meets Hello World contract |
| `failure.py` | Empty | Synthetic failure | 3 | Intentional process failure; negative verification passes if observed |
| `wrong.py` | Goodbye | Empty | 0 | Violates Hello World output contract; classification exercise passes if identified |

To establish actual separate stream evidence, repeat the supplied programs once using private capture files. The parent `evidence-private/` must exist, must belong to this lesson, and the six filenames below must not already exist. Check in the file manager first; if any exist choose new unique filenames rather than overwriting. Execute from the verified project root; `../` refers to the authorized private parent. If redirection fails, do not treat a stale status as program evidence.

Bash/zsh (use `>` only with verified new paths):

```bash
./.venv/bin/python hello.py > ../evidence-private/initial-hello-out.txt 2> ../evidence-private/initial-hello-err.txt
echo $?
./.venv/bin/python failure.py > ../evidence-private/initial-failure-out.txt 2> ../evidence-private/initial-failure-err.txt
echo $?
./.venv/bin/python wrong.py > ../evidence-private/initial-wrong-out.txt 2> ../evidence-private/initial-wrong-err.txt
echo $?
```

PowerShell (use only verified new paths):

```powershell
& .\.venv\Scripts\python.exe hello.py > ..\evidence-private\initial-hello-out.txt 2> ..\evidence-private\initial-hello-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe failure.py > ..\evidence-private\initial-failure-out.txt 2> ..\evidence-private\initial-failure-err.txt
$LASTEXITCODE
& .\.venv\Scripts\python.exe wrong.py > ..\evidence-private\initial-wrong-out.txt 2> ..\evidence-private\initial-wrong-err.txt
$LASTEXITCODE
```

Here `>` directs standard output into a file and `2>` directs the error stream into a different file in the indicated shell. Existing files may be truncated, hence the new-file prerequisite. PowerShell versions can differ in how native stderr and redirected text are represented; inspect actual text and report any shell-added formatting rather than asserting byte identity. Use the separate-stream techniques from Lesson 14 if a shell represents the expected error differently. Read the six files locally using the editor; empty means no program text, not necessarily a particular byte length under all encodings. If stream separation cannot be obtained safely, report that evidence as pending rather than guessing from display order.

| Fixture | Actual stdout | Actual stderr | Actual status | Verification result and explanation |
|---|---|---|---|---|
| hello | | | | |
| failure | | | | |
| wrong | | | | |

Do not run additional unknown code to investigate a mismatch. Check the smallest relevant cause: path, executable, file contents, output destination or status-capture method.

### 7.5 Establish and inspect a local Git baseline (H07–H08)

Before initializing, repeat the root/parent check. Confirm the intended `.gitignore` exists before staging anything. Use only the synthetic files and approved local Git. If an unexpected hook, signing prompt, configured template or external helper appears, stop; do not disable controls.

The following commands use common Git syntax in Bash/zsh and PowerShell:

```bash
 git init --initial-branch=main
 git rev-parse --show-toplevel
 git config user.name "Module18 Learner"
 git config user.email "learner@example.invalid"
 git check-ignore -v -- .env
 git status --ignored --short
 git ls-files -- .env
```

The local identity belongs only to this practice repository. It is not a GitHub login or appropriate attribution for public work. `git init` creates repository metadata; `--initial-branch=main` names the initial branch. `git config` without `--global` or `--system` writes the repository-local configuration in this context. `git check-ignore -v` reports the matching rule; confirm it is an exclusion for `.env`, not a negated exception. `git ls-files -- .env` should have no output. Check the actual root and each observation before proceeding.

Stage only the six reviewed names. `git add` records their current content in the index. This does not execute Python or upload files.

```bash
 git add -- hello.py failure.py wrong.py README.md .gitignore .env.example
 git status --short
 git diff --staged
 git ls-files
```

Check the entire staged diff against the supplied content, not only the list of names. If an unexpected path or actual sensitive data appears, stop and protect privacy. Do not commit or share that diff. Follow the incident guidance from Lesson 12 for genuine credential exposure: notify the owner, coordinate prompt revocation or rotation as appropriate, and use authorized remediation. Do not attempt destructive history rewriting in this lesson.

Only after reviewing the index and confirming authorization:

```bash
 git commit -m "Add workspace health baseline"
 git log -1 --oneline
 git rev-parse HEAD
 git status --short
 git status --ignored --short
 git ls-files
 git ls-files -- .env
 git diff
 git diff --staged
 git remote -v
```

`git commit -m` records the staged snapshot and the supplied message; `git log -1 --oneline` displays the latest commit's abbreviated identifier and subject; `git rev-parse HEAD` identifies the full commit. Both diffs should be empty for tracked files in this intended baseline. Ordinary status should be empty, ignored status should show the dummy and generated environment, and the index should contain only `.env.example`, `.gitignore`, `README.md`, `failure.py`, `hello.py`, `wrong.py` (order not a requirement). No remote is needed, and an unexpected remote requires investigation rather than a push. Record the actual local commit identifier and status. Do not disclose private paths or actual credentials.

**H07/H08 evidence:** root, reviewed staged paths and content before commit, commit identifier, both diff observations after commit, ordinary and ignored statuses, positive ignore rule, empty dummy index listing, and exact tracked-file inventory. An empty ordinary status alone does not meet either gate.

### 7.6 Integrate earlier conceptual and practical capabilities

Using your existing lesson evidence, explain the following without installing anything new:

| Capability | What to demonstrate or explain | What not to claim |
|---|---|---|
| Formatter | Layout comparison in a supplied example or prior approved tool execution | Formatting proves correctness |
| Linter | A configured diagnostic can identify a selected issue | All defects are found |
| Debugger | Breakpoint, step and variable inspection; prior evidence or available approved tool | A debugger proves all runtime paths correct |
| pip / uv / lock | Installer/resolver versus uv's project workflow; declaration versus resolution versus installed snapshot | A lock guarantees identical behavior everywhere |
| Remote / SSH | Local simulation versus encrypted SSH transport, server host key, user authentication and repository authorization | Local clone proves GitHub access |
| Safe recovery | Explain why backups and exact paths are needed; point to Lesson 16 | Recovery competence has already been assessed |

Record whether the prior practical capability was actually observed and in which environment. If prior evidence is unavailable, label it pending or conceptual. Optional `uv lock --check` may be performed only in the separate approved uv project using §6.5. Do not install quality tools or connect to a remote merely to make a checklist look complete.

### 7.7 Reconstruct a fresh environment (H10–H11)

A recreation test should reveal missing instructions rather than conceal them. Use a new sibling `module18-health-replay` directory. Do not copy the old venv, `.git`, caches, `.env`, evidence or an old observation report. Use the reviewed README and the five other intended tracked source/configuration files as inputs. Verify the contents of those six files before copying them; create a new dummy `.env` from the README's literal synthetic marker. Use the file manager, not a recursive copy of the entire original directory.

A second person may follow the README, or you may independently repeat it from a fresh directory. In the latter case, set aside the guided steps and use only the documented instructions and reviewed inputs. Record which kind of replay occurred; self-replay is not independent human review.

1. Open the new root. Confirm it is not already a repository and `.venv` is absent. Verify the intended base interpreter and platform.
2. Follow the README's appropriate setup/run track. Capture actual interpreter identity, version, prefix, pip target and dependency check. Capture separate stdout and stderr using the README’s private-file procedure and new evidence filenames; do not overwrite the initial evidence.
3. Recheck the three supplied program contracts. Compare stdout, stderr and status with the initial workspace, keeping negative tests correctly classified.
4. Follow the local Git baseline instructions. Check the new root, ignore behavior, tracked inventory and reviewed local commit. This is a new repository; its commit ID may differ because commit metadata can differ, even when file contents match. Matching commit IDs are not required for independent reconstruction here.
5. If the README omits a prerequisite or leads to a mismatch, record the failure before correcting documentation. Update only the authorized preliminary documentation after reviewing the necessary change; preserve the original version and original observation. Repeat the affected reconstruction from another fresh directory rather than modifying observations retroactively.

| Comparison | Preliminary workspace | Replay workspace | Required interpretation |
|---|---|---|---|
| Base Python version | | | Same approved version for the controlled comparison, or document a justified variation separately |
| Environment path/prefix | | | Distinct project-specific prefixes |
| Pip location and version | | | Correct target in each; record differences |
| Dependency state | | | No external application dependencies required, no broken declared requirements |
| Three output contracts | | | All expected observations correctly classified |
| Tracked path inventory | | | Same six permitted files |
| Commit ID | | | Record each; identical hashes not required |
| Dummy `.env` | | | Excluded and untracked in each |
| Documentation gaps | | | Explicitly document and correct relevant gaps |

Same-machine reconstruction of a dependency-free workspace supports the defined minimal reproducibility claim. It does not prove arbitrary third-party dependency resolution, GPU/runtime compatibility, network availability, security, or identical behavior across all operating systems. The final independent repetition remains part of later assessment.

### 7.8 Complete the preliminary report (H12)

Use the template below. Fill in actual results rather than copying the expected values as observations. Keep this report private or share a redacted version with a reviewer. Do not edit the educational lesson file to record local results.

```text
MODULE 18 — WORKSPACE HEALTH REPORT
Phase: PRELIMINARY (Lesson 15)
Date/time/timezone:
Platform/OS version/architecture:
Approved tool inventory and provenance:
Editor / shell / redacted root:
Approved base interpreter/version:
Environment executable and prefixes:
Pip version/association:
Evidence storage and redaction policy:
Local commit(s):
Dependency contract and actual consistency result:
Program output/status results (attach separate table):
Repository status / ignore / index evidence:
Prior quality-tool and remote/SSH evidence or conceptual limitations:
Independent replay scope and result:
Open issues and impact:
Recovery gate H09: PENDING — scheduled Lesson 16
Next authorized action:
Overall preliminary status:
Explicit limitation: not final Module 18 or Stage 1 approval.
```

For each gate H01–H12, create a row with the following fields. If several actions support one gate, keep a separate observation for each action and reference those records in the summary row.

| Gate ID | Required result | Actual evidence ID / observation | Evidence class | PASS / REMEDIATE / PENDING / STOP | Next action |
|---|---|---|---|---|---|
| H01 | Authorized tools and workspace | | | | |
| H02 | Intended root verified | | | | |
| H03 | Base and venv identity | | | | |
| H04 | Isolation and pip association | | | | |
| H05 | Dependency consistency and explanation | | | | |
| H06 | All three fixture behaviors classified | | | | |
| H07 | Reviewed local baseline | | | | |
| H08 | Ignored, untracked dummy; no real credentials | | | | |
| H09 | Safe recovery | Not yet assessed in this lesson | PENDING | PENDING | Lesson 16 |
| H10 | Preliminary independent replay | | | | |
| H11 | Documentation and evidence | | | | |
| H12 | Limitations and next authorized steps | | | | |

A valid preliminary outcome may be: “All applicable initial local checks passed within the recorded scope. The recovery gate and final module assessment remain pending.” If Python/Git is unavailable, state that the conceptual work is complete only if actually completed and live core verification remains pending. If a mandatory applicable gate fails, record REMEDIATE or STOP as appropriate rather than giving overall approval. A completed report is not sufficient without supporting evidence.

### 7.9 Repeat after Lesson 16 — final handoff protocol

Do not execute recovery commands now. After Lesson 16, use its verified backup and selective recovery procedure in an authorized disposable repository, then repeat this health check. Reconcile all H01–H12 results against the intended final state, not blindly against outdated observations. Reuse the checklist, not the old reported outcomes. If tools, interpreter, source revision, repository state or OS change, repeat affected checks and record the new context. Complete the integrated guided laboratory, independent laboratory and project according to their own files. Final Module 18 readiness is assessed only when the actual mandatory evidence, knowledge and project/mastery requirements have been satisfied.

## 8. Engineering applications, best practices and technical trade-offs

### 8.1 How the pattern transfers to industry

| Discipline | Example of later health/readiness check | Principle carried from this lesson |
|---|---|---|
| Software engineering | New developer runs an approved starter repository | Verify actual runtime, intended root and documented setup |
| Data engineering | A pipeline runs a small synthetic dataset | Check inputs, runtime, dependencies and result contract separately |
| DevOps/SRE | An approved deployment preflight detects missing configuration | Define scoped gates; collect evidence before changing systems |
| Backend engineering | A service startup check returns a status | Check application behavior and dependencies, not just process existence |
| ML/MLOps | Training or inference environment compatibility | Record interpreter, framework, data and runtime constraints |
| GenAI/AI engineering | A known model integration fixture returns an expected structured result | Treat transport/status, output validity, credentials and cost as distinct concerns |
| Solution engineering | Customer environment onboarding or handoff | Communicate verified scope, unresolved blockers and ownership |

These are later examples of the engineering pattern, not tasks to perform now. GPU drivers, model artifacts, container runtimes, service probes, production telemetry and data access policies require additional discipline-specific verification. No such resources are needed for this lesson.

### 8.2 Best practices and trade-offs

| Decision | Benefit | Limitation or trade-off | Choice for this lesson |
|---|---|---|---|
| Minimal dependency-free project | Lower cost and fewer failure sources | Does not exercise arbitrary packages | Use supplied programs only |
| Explicit interpreter path | Deterministic invocation relative to verified root | Path differs across platforms | Separate platform tracks |
| Project-local environment | Dependency isolation and reproducible setup | Not a security sandbox; disk overhead | Fresh environment per replay |
| Local Git baseline | Inspectable versioned snapshot | Not an independent backup | Explicit staging, local commits, external private evidence |
| Fresh reconstruction | Reveals hidden local assumptions | Additional time and disk | Two small workspaces rather than reusing `.venv` |
| Manual checklist | Teaches causality and limits | More effort; human errors possible | Predict and observe one action at a time |
| Optional tool checks | Allows broader exploration | More dependencies and trust surfaces | Only existing approved tooling |
| Evidence redaction | Protects personal and sensitive information | May remove diagnostic detail if done poorly | Preserve relationships using consistent aliases |
| Stop on unsafe operation | Prevents damage and unauthorized changes | May leave a gate pending | Pending is preferable to unsafe success |

Do not optimize a pass rate by ignoring failed or pending gates. Do not automate remediation at this learning stage. A short trustworthy report is more useful than a long report that contains unverifiable or fabricated evidence.

## 9. Evidence-based troubleshooting and remediation

### 9.1 Diagnose one layer at a time

```text
Observed symptom → confirm target and authorization → collect minimal evidence
                 → compare with required behavior → propose plausible cause
                 → choose safe, scoped corrective action (if authorized)
                 → recheck affected gate → repeat relevant integrated checks
                 → document actual result and remaining limitations

Unsafe condition or insufficient authority → STOP / escalate, not bypass
Missing tool or unavailable evidence       → PENDING / record next action
```

A symptom can have multiple causes. A command not found may mean an absent installation, wrong shell, missing PATH entry, or blocked executable; inspect before modifying anything. A mismatched output may be due to the wrong source file, stale content, unexpected interpreter or a genuinely incorrect program. Record hypotheses separately from observations.

### 9.2 Decision table

| Symptom | First observations | Smallest safe next action | Gate / unsupported inference |
|---|---|---|---|
| Editor displays correct files but terminal is elsewhere | Editor root, cwd, file listing | Open correct authorized root in terminal and verify | H02; opening an editor is not cwd verification |
| Correct Python version, wrong executable | `sys.executable`, prefixes, editor selection | Use the intended explicit venv path | H03; version alone is insufficient |
| Prefix difference true for another project's venv | Actual prefix versus authorized root | Stop that invocation; select the correct environment | H04; `True` does not identify which environment |
| Pip path outside intended venv | Interpreter identity and `-m pip --version` | Review environment creation; rebuild a new one if authorized | H04/H05; do not globally reinstall pip |
| `pip check` reports conflict | Actual version, inventory and requirements | Revisit Lessons 07–08; verify constraints; use new scoped environment | H05; do not force install or bypass protections |
| `pip check` succeeds but output is wrong | Source file, cwd, expected/actual output | Compare the supplied code and correct context | H06; dependency consistency is not correctness |
| `failure.py` returns 3 | Exact expected stderr and source, immediate capture | Classify as expected negative result | H06; not automatically a failing verification |
| `wrong.py` returns 0 | Actual stdout versus contract | Classify semantic mismatch; retain negative fixture | H06; do not fix it to make every output match |
| Status seems inconsistent | Shell syntax and intervening commands | Repeat known fixture and capture immediately | H06; do not reuse stale status |
| Repository root is a parent directory | `git rev-parse --show-toplevel`, cwd | Stop; create a fresh folder outside existing repo | H02/H07; do not initialize nested repo as workaround |
| `git status --short` is empty but `.env` exists | Ignored status, effective ignore and index listing | Check intended dummy only; document allowed ignored state | H08; empty status does not mean empty directory |
| Dummy is tracked | `git ls-files -- .env` | Stop staging/committing; identify practice-only cause and seek safe correction | H08; adding ignore cannot untrack it |
| Real credential discovered | Do not display or copy its value | STOP, protect evidence, notify owner, coordinate revocation/rotation and authorized remediation | H08; deleting it from a file is not enough |
| Git commit blocked by policy | Error, repo-local identity, authorized policy | Ask owner; record pending | H07; do not disable hooks or signing |
| README works only in original root | Documented commands, hidden assumptions, actual paths | Record discrepancy; correct README, recreate in new location | H10/H11; one success does not prove reproduction |
| Optional uv lock missing or stale | Separate project identity and declaration/lock state | Record pending or remediate only in authorized separate exercise | H12; no automatic sync to fix a check |
| No editor extension or no GitHub access | Tool inventory and prior evidence | Use allowed alternative; label optional live capability pending | H12; simulation does not establish live access |
| No recovery evidence yet | Lesson 16 and later practice status | Keep H09 pending | Final readiness cannot pass yet |

### 9.3 Worked diagnostic scenario (ILLUSTRATIVE)

A learner reports the following fictional observations:

- Editor workspace: project A, selected `.venv` under project A.
- Terminal cwd: project B.
- Terminal command `python` reports the same version as project A's environment.
- Direct identity inspection shows project B's Python executable and prefix.
- `pip check` in B reports no broken requirements.
- `hello.py` in B prints the expected text.

**Reasoning:** The execution may have succeeded in B, but the target was A. H02 and H03 are unmet; H04–H06 observations from B cannot be used as evidence for A. The smallest safe correction is to open the authorized A root, verify its explicit executable and repeat the affected observations. Do not modify global PATH or delete B. If B was unauthorized, stop and follow the environment owner's guidance before continuing. Record the original result honestly and the later corrected observations separately.

A second fictional scenario: H01–H08, H10–H12 have sufficient local evidence, but no scoped restore and backup proof exist. The correct conclusion is preliminary baseline completion only; H09 and final assessment remain pending. Do not compute a percentage and use it to override this gate.

## 10. Independent practice, evidence portfolio and handoff

### 10.1 Independent challenge

Use a new authorized sibling workspace, not the preliminary or replay directory. Use the supplied fixtures and README structure, but do not copy the `.venv`, `.git` or earlier evidence. Attempt the following tasks from memory, using the command reference only when needed.

1. Identify all four execution contexts: editor root, shell cwd, Python executable/prefix and Git working-tree root. Explain why they need not be identical.
2. Define the preliminary health contract and predict the three program outcomes before executing them.
3. Verify approved base Python; create and inspect a fresh environment. Record version, executable, both prefixes, package inventory and pip check.
4. Execute the three known programs with immediate status capture and separate stream evidence. Explain why both negative examples are useful.
5. Create ignore rules, verify the synthetic dummy is ignored and untracked, inspect explicit staged paths, make a local baseline commit, then inspect both diffs and status.
6. Use the README to reconstruct again or have an authorized reviewer repeat it. Compare relevant results and record any missing prerequisite or environmental assumption.
7. Explain the boundaries of quality tools, pip/uv lock workflows and local remote simulation. Record any unavailable optional demonstration honestly.
8. Analyze the following supplied case on paper: a report states `PASS` for all gates, but the interpreter prefix points outside the intended project and no backup or restore evidence is attached. Identify the invalid claims, safe next actions and final gate status. Do not actually create an unsafe state to demonstrate the case.

The independent task is a lesson-level application, not a substitute for the assessed project. Do not perform a destructive recovery command before Lesson 16. If actual access is missing, perform the conceptual explanation and predictions, mark live gates pending and identify the minimum approved next step.

### 10.2 Stage 1 handoff packet — prepare now, finalize later

Prepare the following packet in private or redacted form. The final assessed version follows Lesson 16 and the module laboratories/project. It is transferred to Module 19 as supporting evidence, not used in place of Module 19's entry criteria.

| Packet item | Required content |
|---|---|
| Scope and platform | Date/time, OS/version/architecture, authorized environment and limitations |
| Tool inventory | Approved sources and actual versions of editor, shell, Python, pip, Git; uv if relevant |
| Workspace identity | Redacted intended root, actual interpreter/executable and prefixes, editor selection evidence if available |
| Reconstruction contract | Reviewed README, supplied source revision/inputs, dependency declarations or minimal dependency statement, tested setup/run instructions |
| Local version control | Reviewed tracked file list, local commit identifier, status and both diff checks |
| Execution report | Actual stdout/stderr/status for all three fixtures, expectations, interpretations |
| Security evidence | Dummy ignored/untracked, value-free template, no real credentials in shared files, permission and provenance limits |
| Quality tools and remote trust | Actual earlier observations where available; conceptual explanation and optional pending checks |
| Recovery evidence | Verified external backup, safe selective unstaging and authorized file-scoped restore after Lesson 16 |
| Reproduction evidence | Fresh replay, versions, inputs, output comparison and remaining portability limits |
| Open issues | Impact, blocker, required evidence, responsible owner or reviewer, next authorized action |
| Assessment status | Preliminary/final phase, rubric score only when assessed, mandatory gate status, review and remediation outcome |

Do not issue a readiness approval on behalf of the learner or reviewer. The roadmap's final project rubric is 100 points, with a minimum of 85 plus all critical gates and actual core evidence. A score alone is insufficient. This lesson does not assess the project score. The project assessment contract and final module mastery file govern final assessment; the Stage 0 capstone has its own criteria. If a gate is blocked, document it rather than claiming the learner is unready in every respect.

**Example of a concise handoff statement (ILLUSTRATIVE):** “Preliminary minimal workspace checked on the recorded platform. Interpreter identity, dependency check, execution contracts and local Git baseline were verified for the documented inputs. Fresh same-machine replay succeeded. Live editor integration is pending because the approved extension is unavailable. Recovery and final project assessment are pending. Next: Lesson 16, then repeat the health check and complete the integrated module assessment. Stage 0 capstone and Stage 1 entry remain separate.” Adapt this only to actual observations; never copy it as a completed report without evidence.

### 10.3 Evidence integrity and retention

Keep private evidence and unique work until review and any remediation are complete. Avoid accumulating unnecessary screenshots and redundant raw logs. Use the file manager to remove only your own confirmed temporary artifacts after authorization and retention needs are resolved; do not use recursive deletion, broad Git cleanup or history-rewriting commands. If unsure whether a file is valuable, preserve it. Keep the lesson's preliminary repository available if it is intentionally selected for the later authorized recovery exercise; otherwise use a new verified disposable repository at that time.

## 11. Knowledge assessment — attempt before reading answers

Answer without executing commands unless the question explicitly calls for an observation. Explain the reasoning behind each answer.

1. What is a workspace health check, and why must its scope be defined?
2. Why does a successful Hello World run not establish overall workstation readiness?
3. What are the distinctions among editor root, shell cwd, interpreter location and repository root?
4. Which two additional observations are needed when Python's version matches the expected version?
5. Does `sys.prefix != sys.base_prefix` identify the intended project's environment on its own?
6. Why is a venv not a security sandbox?
7. How do you determine that pip belongs to the intended interpreter?
8. What does `pip check` establish, and what does it not establish?
9. Explain a declaration, an installed-state snapshot and a lockfile. Does a successful uv lock check prove the installed environment is synchronized?
10. What are the expected stdout, stderr and status of `hello.py`?
11. Why can `failure.py` return 3 while the verification exercise passes?
12. Why must `wrong.py` be classified as violating the Hello World contract despite status 0?
13. How do Bash and PowerShell capture the numeric native process status? Why capture it immediately?
14. Which Git command identifies the working-tree root, and what should happen before initialization in the new practice folder?
15. What do `git diff` and `git diff --staged` compare?
16. Why is an empty `git status --short` insufficient evidence of secret protection?
17. Which two named Git checks establish the dummy `.env` is ignored and absent from the index?
18. What should you do if a real credential is discovered in a diff or history?
19. Why reconstruct the project in a new directory rather than copying `.venv`?
20. Does an offline local Git remote exercise prove SSH authentication or GitHub authorization?
21. Distinguish OBSERVED, EXPECTED, SUPPLIED, ILLUSTRATIVE and PENDING evidence.
22. Distinguish PASS, REMEDIATE, PENDING and STOP. What happens if a critical gate is pending despite a high project score?
23. Why must the recovery gate remain pending during the preliminary check, and when is the health check repeated?
24. Which stage follows Stage 0 in Computer Fundamentals? What must happen after Module 18 before claiming Stage 1 entry, and why is this not the same as starting formal Python programming?

### Answer key

1. A scoped assessment comparing specific requirements with observations in a defined workspace/time. Scope prevents an observation from being generalized to other systems or capabilities.
2. It checks one program's behavior, not authorization, interpreter identity, dependencies, repository state, credential handling, reconstruction or learner mastery.
3. Editor root is the opened workspace context; cwd controls relative paths; the interpreter location identifies the executing runtime; repository root bounds Git's working tree. Inspect them independently.
4. Inspect the actual executable and runtime prefix/base prefix (and compare them with the intended environment). A version alone is shared by many installations/environments.
5. No. It supports venv identity in the normal setup, but the actual prefix/executable may belong to another project.
6. It primarily separates project dependencies by default; it does not independently enforce OS permission, process or filesystem security boundaries.
7. Invoke the verified environment executable with `-m pip --version` and inspect the reported pip location; check that it corresponds to the intended project.
8. It tests consistency of declared dependencies among installed distributions. It does not establish correct application behavior, security, complete declarations, universal compatibility or correct project identity.
9. Declaration expresses requested/allowed requirements; snapshot describes installed state; lock records a tool-specific resolved dependency selection. uv's freshness check does not by itself demonstrate synchronization or runtime correctness.
10. `Hello, Module 18!` on stdout; no stderr text; status 0 under normal execution.
11. It is a deliberate negative test: expected stderr is `Synthetic failure`, stdout empty, status 3. Correct observation and interpretation satisfy the negative verification contract.
12. `Goodbye` differs from the required text; process-reported success does not establish semantic correctness. Do not alter the negative fixture to hide the mismatch.
13. Bash/zsh: `echo $?` immediately; PowerShell: `$LASTEXITCODE` immediately after the native executable actually runs. Later commands can change or obscure the relevant status.
14. `git rev-parse --show-toplevel`. Before initialization the fresh folder must be outside all existing repos; expect a not-a-repository diagnostic and nonzero status. Other errors need investigation.
15. Default diff compares working tree against index; staged diff compares index against HEAD (empty tree before the first commit). Neither is a comprehensive untracked-file or secret inventory.
16. Ordinary status can omit ignored files; an old commit may contain sensitive content; a clean state only describes selected current repository differences.
17. `git check-ignore -v -- .env` with an actual exclusion rule, and `git ls-files -- .env` with an empty listing in the intended repository. Inspect the tracked inventory and staged contents too.
18. Stop sharing and relevant operations, protect evidence, notify the owner, coordinate revocation/rotation and authorized remediation. Do not expose values or undertake destructive history rewriting as a beginner exercise.
19. Venvs depend on the base installation and local paths. Fresh reconstruction exercises the actual instructions and dependencies; copying can preserve undocumented assumptions. Same-machine success is limited evidence.
20. No. It exercises local Git transport and ref/object behavior, not remote host verification, user authentication or repository authorization on GitHub.
21. OBSERVED is directly obtained evidence with scope/time; EXPECTED is prediction; SUPPLIED is provided input or scenario; ILLUSTRATIVE is invented explanation; PENDING is unavailable/unperformed evidence. Never relabel hypothetical output as observed.
22. PASS means requirements met with evidence; REMEDIATE means an identified gap needs correction; PENDING means a necessary observation/tool/permission/prerequisite is missing; STOP means a safety condition requires resolution. A pending critical gate prevents final readiness regardless of score.
23. Safe change recovery is taught in Lesson 16. Repeat the full applicable health check after that exercise and as part of independent laboratory/project assessment, using current actual evidence.
24. Stage 1 is `02-Linux_Fundamentals/`. Complete Module 18's final requirements, Module 19 and applicable Stage 0 gates, then satisfy Stage 1 prerequisites/setup. Formal Python programming is a later discipline; neither a health report nor one module authorizes skipping curriculum gates.

**Formative target:** At least 20 of 24 answers correct, with questions 5, 6, 12, 16, 18, 21, 22, 23 and 24 correctly explained. This lesson-level target is separate from the roadmap's project rubric and 32-question module assessment. Correct gaps by revisiting the corresponding section and answer equivalent questions independently. A high conceptual score does not substitute for live practical evidence.

## 12. Mastery verification and curriculum transition

### 12.1 Teach-back and practical demonstration

Without relying on the architecture diagram, explain how a saved file becomes a Python process in the intended environment, where package state resides, how output and status differ, how Git state is inspected, and why documentation and a fresh replay complete the baseline. Draw your own diagram containing the OS, editor, shell, actual interpreter, venv, packages, source files, Git index/commit, evidence and replay workspace. Explain the arrow relationships rather than treating them as a single execution pipeline.

| Mastery check | Evidence required |
|---|---|
| Scope and safety | Identify authorized boundaries and stop conditions before operations |
| Workspace identity | Distinguish and verify root, shell, executable and repository |
| Environment identity | Correctly explain and inspect prefix, base and pip target |
| Dependency and lock understanding | Interpret pip consistency and optional uv check without overclaiming |
| Execution verification | Observe and correctly classify all three supplied outputs and statuses |
| Git and credential protection | Inspect root, status, both diffs, tracked files and dummy exclusion; avoid real credentials |
| Reproduction | Independently repeat documented setup in a fresh location; compare inputs and outputs |
| Documentation | Provide a truthful, reproducible, redacted report with evidence classes and limitations |
| Troubleshooting | Explain a mismatch, propose safe scoped remediation and appropriate recheck |
| Readiness distinction | Keep recovery/final assessment pending and identify Module 19 and Stage 1 requirements |

### 12.2 Preliminary completion criteria

The lesson's preliminary learning objective is met when you can explain all the above and have performed the applicable authorized checks, correctly recorded results and limitations, and completed the knowledge assessment target. If core tools or execution are unavailable, record conceptual achievement separately and mark practical readiness PENDING. If there is a specific gap, record REMEDIATE and the next assessment. An unresolved safety issue is STOP. Do not issue a final module PASS merely because the preliminary baseline passes its applicable checks.

### 12.3 Final readiness and Stage 1 transition

```text
Lesson 15 initial health baseline
         ↓
Lesson 16 scoped change recovery (external backup + verified outcome)
         ↓
Repeat current health gates; independent lab and project; module review
         ↓
Module 18 readiness evidence + assessment decision
         ↓
Module 19 integrated capstone + applicable Stage 0 requirements
         ↓
Stage 1 entry criteria / remediation + authorized Linux learning setup
         ↓
Later formal programming study according to the curriculum
```

The final handoff requires actual critical gate evidence, not only a written checklist. The recovery gate, independent replay, project acceptance and mastery assessment must be completed according to their own files. Retest relevant checks after any correction and repeat the final health check. Keep the handoff packet current, accurately scoped and available for the integrated capstone. Do not proceed to a subsequent curriculum stage based solely on this lesson.

### 12.4 Next scheduled file

`16-git-diff-status-and-safe-change-recovery.md`

This next lesson explains Git status/diff interpretation, selective unstaging, external backup verification and safe file-scoped restoration. Preserve your preliminary report and approved baseline. Begin the next lesson only when instructed; repeat Lesson 15's health check after the recovery exercise and before final readiness assessment.
