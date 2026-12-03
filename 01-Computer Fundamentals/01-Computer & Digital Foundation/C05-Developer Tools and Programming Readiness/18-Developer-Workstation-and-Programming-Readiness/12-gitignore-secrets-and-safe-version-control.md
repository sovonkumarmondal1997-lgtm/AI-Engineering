# Lesson 12 — `.gitignore`, secrets and safe version control

## 1. Lesson orientation, objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `12-gitignore-secrets-and-safe-version-control.md`

**Learning position:** After Lesson 11 (remote repositories and SSH keys); before Lesson 13 (README documentation and learning notes). This lesson uses the local Git model from Lesson 10 and the virtual environment model from Lessons 06–08. It establishes safe file selection before the integrated workspace laboratory. It requires no independent Python programming, real credential, network service, cloud account or paid tool.

### 1.1 The engineering problem

Suppose a future AI application contains a Python script, dependency declarations, a local virtual environment and a configuration file containing an API credential. The source and dependency declarations may be useful to collaborators. The virtual environment is generally reconstructed for each developer. The actual credential authorizes access to a service and must not be distributed with ordinary source code.

A repository is not simply a copy of your entire computer. You decide which artifacts belong in its history. A careless commit can record information that remains accessible even after the original file is edited or deleted. Sharing that commit may distribute the information to machines you cannot directly control.

This lesson teaches prevention first, inspection second, and authorized response when prevention fails.

### 1.2 Learning objectives

By the end, you should be able to:

- Distinguish source, configuration templates, generated artifacts, local environment state, sensitive data and authentication credentials.
- Explain how `.gitignore` filters eligible untracked paths and how ignore rules are evaluated.
- Read and construct common Git ignore patterns, including directory rules, wildcards, root-relative rules and negation.
- Distinguish untracked, ignored, tracked, modified, staged and committed paths using independent observations.
- Create an ignore policy before staging, verify that a synthetic `.env` is ignored, and confirm that a value-free `.env.example` is eligible to be tracked.
- Stage named safe paths, inspect the index and verify a commit's file inventory.
- Explain why an ignore rule cannot retroactively untrack a file, encrypt it, remove historical objects or guarantee confidentiality.
- Explain how real credentials should be supplied through an approved mechanism and protected against unintended disclosure.
- Describe a safe response to suspected exposure, including revocation or rotation, escalation, coordinated remediation and verification.
- Record sanitized evidence without copying private configuration or real credentials into learning notes, screenshots or chat.

### 1.3 Prerequisite diagnostic

| Knowledge | Recall task | Revisit if needed |
|---|---|---|
| Paths, hidden files and directories | Distinguish `.env` from `.env.txt`; explain `evidence/private/` | Module 10 and Lesson 02 |
| Shell and command status | Identify the active shell and explain a nonzero command exit status | Module 11 and Lesson 01 |
| Security and privacy | Distinguish authentication, authorization, confidentiality and least privilege | Module 14 |
| Local Python environments | Explain why `.venv/` is generated and not a security sandbox | Lessons 06–08 |
| Git states | Draw working tree, index and HEAD; explain both diffs | Lesson 10 |
| Remote exchange | Explain why pushed commits may be copied elsewhere; distinguish SSH private and public keys | Lesson 11 |

Before starting, answer: if a tracked file is added to `.gitignore`, will Git forget it? Make a prediction rather than memorizing a command. Return to this question in §7.

### 1.4 Learning sequence, evidence and scope

Study §§2–5, inspect the command reference in §6, complete the guided activity, attempt independent practice, then assess mastery. Build understanding of ordinary ignore rules before considering a simulated exposure. A later lesson covers selective unstaging and recovery in detail; actual history rewriting, production incident handling, scanning automation, complex ignore inheritance and enterprise secret platform implementation are outside this lesson.

Use these evidence labels throughout:

| Label | Meaning |
|---|---|
| SUPPLIED | A fixture or scenario provided by this lesson |
| EXPECTED | Predicted result before execution |
| ILLUSTRATIVE | Constructed example, not a real observation |
| OBSERVED | Result you actually inspected or executed, in a stated environment |
| PENDING | A required observation unavailable because of access, authorization or tooling |

Do not label a paper exercise as actual Git execution. Do not record even a partially revealed real secret. No actual breach is required to learn the response sequence.

## 2. Fundamental concepts — artifacts, secrets and Git state

### 2.1 What belongs in version control?

A project's files have different lifecycles. A human-authored source file may express the intended behavior; a generated cache can often be recreated; a credential may be issued and revoked independently of a code release. These differences determine whether and how each artifact should be shared.

| Artifact | Example | Typical treatment | Reason or limitation |
|---|---|---|---|
| Source code | `hello.py` | Track after review | Needed to reconstruct program behavior |
| Documentation | `README.md` | Track after review | Explains the project without private details |
| Dependency declaration | `pyproject.toml` | Usually track | Records intended requirements; check for credential-bearing URLs |
| Tool-specific lockfile | `uv.lock` | Usually track for an application using that workflow | Records dependency resolution; review sensitive metadata and project policy |
| Virtual environment | `.venv/` | Usually exclude | Local generated state, often machine-dependent |
| Bytecode cache | `__pycache__/`, `*.pyc` | Usually exclude | Generated runtime artifacts |
| Configuration template | `.env.example` | Track only after review | Documents variable names without real values |
| Local secret-bearing configuration | `.env` | Exclude if local workflow uses it; protect separately | May contain credentials or private settings |
| SSH private key | User's private key file | Keep in approved secure storage outside the repository | Enables proof of identity; an ignore rule is not sufficient protection |
| Dataset or trained model | Customer data or weights | Follow approved data and artifact policy | May be sensitive, licensed, large or subject to access controls |
| Evidence and logs | Local troubleshooting transcript | Review; keep private evidence outside repository | May reveal secrets, identities, paths or customer information |

These are common defaults, not universal laws. Some repositories intentionally version generated assets, fixtures or non-sensitive configuration. The project owner defines the policy. Never ignore all configuration indiscriminately: collaborators may need safe declarations and templates to rebuild the project.

### 2.2 What is a secret?

A secret is information whose confidentiality is required to protect access or another security property. In developer tooling the most common examples are passwords, API keys, personal access tokens, private cryptographic keys and database credentials.

A credential is information used in an authentication process. Some credentials, such as passwords and bearer tokens, must remain secret; some identity-related material, such as an SSH public key, is designed to be shared with the appropriate service. The public key is not interchangeable with the private key. It may still contain identifying comments or metadata that should not be distributed indiscriminately.

Sensitive information is broader than credentials. A private customer record, confidential source code, internal hostname, unpublished product design or proprietary dataset might not authenticate anyone, yet still require protection. A rule that matches common token formats cannot detect all of these.

| Type | What it may enable or disclose | Appropriate response if exposed |
|---|---|---|
| API key or bearer token | Calls to a service under its assigned scope; possible billing impact | Notify owner; revoke or rotate through issuer and assess usage |
| Password | Account access, sometimes reused elsewhere | Authorized reset, invalidation and account review |
| SSH private key | Authentication proof where corresponding public key is trusted | Coordinate removal of trust, replacement and access review |
| Database credential | Data access or modification under granted permissions | Owner-led invalidation, replacement and audit |
| Customer dataset | Confidential personal or business information | Contain sharing and escalate under applicable data-handling policy |

The access granted by a credential depends on its issuer, scope, lifetime and service-side policy. Do not try a discovered credential to find out whether it works.

### 2.3 `.env` files and configuration templates

A `.env` file is an ordinary file that some applications and tooling use to hold configuration in a key/value-like syntax. It is not inherently encrypted. The operating system, Python and Git do not universally load `.env` files by their filename. A particular application, library or launcher must implement that behavior; syntax and precedence can differ.

For this lesson the supplied `.env` is plain text only:

```text
DUMMY=NOT_A_SECRET
```

The value is a fictional marker. It is not an API token, password, key, endpoint or usable credential. Do not replace it with a real value. We will not load it into the shell or execute it as code.

The supplied `.env.example` contains:

```text
DUMMY=
```

The template tells a reader the name of a setting. It deliberately contains no value. In a real project, a template can include non-sensitive example values if policy allows them, but the name `.env.example` is not a guarantee of safety. Review its entire content before staging. No dotenv package or configuration loader is required here.

### 2.4 Three independent questions about a file

Recall the Git model:

```text
Working tree                 Index                     HEAD commit
(on-disk project files)       (proposed snapshot)       (last recorded snapshot)
          |                           |                         |
          +---- selective add ------->+------ commit ---------->+
```

For any path ask separately:

1. Does the file exist on disk? (Filesystem question.)
2. Is it represented in the index, or is there a staged change involving its path? (Git state question.)
3. Is the path or its content present in earlier commits or another copy? (History and distribution question.)

An ignore match is a fourth, independent question about how Git treats eligible untracked paths. The following table assumes an ordinary repository without merges in progress or special index states.

| State | Meaning | Example short status | Ignore rule effect |
|---|---|---|---|
| Untracked, eligible | On disk, not in index, not excluded | `?? note.txt` | Matching exclusion can hide it from ordinary untracked listing |
| Ignored, untracked | Excluded by effective rules | `!! .env` with ignored listing enabled | Normally not selected for ordinary addition |
| Newly staged | Added to index, absent in HEAD | `A  hello.py` | Already indexed; a later rule does not remove it |
| Tracked, unchanged | Index and working file agree with HEAD | No ordinary status line | Rule does not make it untracked |
| Tracked, unstaged edit | Working file differs from index | ` M README.md` | Still a tracked edit |
| Tracked, staged edit | Index differs from HEAD | `M  README.md` | Still a staged edit |
| Staged and unstaged edits | Both comparisons differ | `MM README.md` | Neither comparison is canceled by ignore rules |
| Staged removal | Path removed from index relative to HEAD | `D  old.txt` | Earlier commit may still contain it |

The first two columns in short status describe the index and working tree comparisons for ordinary tracked changes. `??` and `!!` are special codes for untracked and ignored paths, not two independent modification flags. The existence of `!!` is not proof the file has never been recorded in earlier history.

## 3. Internal working mechanisms — ignore rules and path matching

### 3.1 What `.gitignore` actually does

`.gitignore` is a plain-text pattern file. Each effective pattern describes a class of paths that ordinary Git operations should treat as excluded or included when considering untracked files. The file itself can be tracked and shared, making project-level exclusions reproducible.

A simplified model of ordinary discovery:

```text
Git inspects working tree and index
                 |
         Is the path tracked?
           /               \
         yes               no
          |                 |
 Compare tracked state   Evaluate applicable exclusion rules
          |                  /                 \
 Report changes           excluded           eligible
 as appropriate              |                 |
                      Usually hidden     Report untracked;
                      from normal        can be selected
                      untracked list    by ordinary add
```

This diagram describes normal status and add behavior, not every Git plumbing operation or index feature. Git can skip traversal of excluded directories; it does not need to inspect every individual ignored descendant. Lower-level operations, explicit options and already tracked paths may behave differently.

The rule file does not modify file contents, alter operating system permissions, encrypt the ignored path, or prevent a program from reading it. It also does not remove old commits or prevent other applications from copying it.

### 3.2 Rule syntax: common patterns

Patterns in `.gitignore` are not shell commands. Edit the file as plain text and save it. Do not type its lines at a shell prompt. Use `/` as the path separator in these patterns on Windows as well as Linux and macOS.

| Pattern | Meaning (relative to the containing `.gitignore` where appropriate) | Example matches | Example nonmatch |
|---|---|---|---|
| `# explanation` | Comment line | No path | All paths |
| `.env` | Name `.env` at any depth below the rule file | `.env`, `sub/.env` | `.env.example` |
| `.env.*` | Name starting `.env.` | `.env.local`, `.env.production` | `.env` |
| `!.env.example` | Negation: make matching path eligible again if traversal and other rules allow | `.env.example`, `sub/.env.example` | `.env.local` |
| `.venv/` | Directory named `.venv` at any depth, including its contents | `.venv/pyvenv.cfg` | File named `.venv` |
| `__pycache__/` | Directory named `__pycache__` | `src/__pycache__/demo.pyc` | `src/cache/demo.py` |
| `*.pyc` | Basename ending `.pyc` | `demo.pyc`, `src/demo.pyc` | `demo.py` |
| `/local.txt` | `local.txt` directly in directory containing this rule file | `local.txt` at root if rule file at root | `sub/local.txt` |
| `evidence/private/` | Directory at this relative path | `evidence/private/notes.txt` | `sub/evidence/private/notes.txt` when rule file at root |
| `logs/*.log` | `.log` path directly under `logs` | `logs/run.log` | `logs/old/run.log` |
| `logs/**/*.log` | `.log` names under `logs` at any depth | `logs/run.log`, `logs/old/run.log` | `other/run.log` |
| `file?.txt` | A single non-slash character between `file` and `.txt` | `file1.txt` | `file12.txt` |
| `file[12].txt` | One of the listed characters | `file1.txt`, `file2.txt` | `file3.txt` |

A `*` in ordinary matching does not consume `/`. The special `**` form can match multiple directory levels in the applicable positions. Blank lines are skipped. A leading literal `#` or `!` needs escaping if it is part of the intended filename. Trailing unescaped spaces are ignored; avoid them. The examples do not require advanced glob expressions. Prefer explicit, readable patterns that can be tested.

### 3.3 Rule ordering and exceptions

For this sequence in one rule file:

```gitignore
.env
.env.*
!.env.example
```

Evaluate `.env` and `.env.example` independently:

| Candidate | First rule | Second rule | Third rule | Effective result if untracked |
|---|---|---|---|---|
| `.env` | Match, exclude | No match | No match | Ignored |
| `.env.local` | No match | Match, exclude | No match | Ignored |
| `.env.example` | No match | Match, exclude | Match, include | Eligible |
| `settings.py` | No match | No match | No match | Eligible, absent other rules |

The later applicable rule at the same precedence level wins. If you reverse the last two rules, the broad exclusion may override the exception. Being eligible only means the ignore rule does not exclude that path; it says nothing about whether the file should be shared.

An important exception: if the parent directory is excluded, Git generally does not traverse it to discover individual re-included children. A child-only negation is therefore insufficient to rescue a path inside an excluded parent.

ILLUSTRATIVE, not the lab policy:

```gitignore
private/
!private/template.txt
```

Here `private/template.txt` remains excluded because `private/` is excluded. If an approved project really needs one safe file while excluding other direct children, an alternative policy can keep the parent eligible and exclude its children, then re-include the single file:

```gitignore
/private/*
!/private/template.txt
```

The second example is a different policy with a different exposure surface. Do not change an existing private directory's policy merely to make a file show up. Confirm all paths and test on synthetic fixtures first. For the core lab, keep private evidence outside the repo altogether.

### 3.4 Ignore rule sources and precedence

Git may consult multiple sources. In the ordinary model, the higher-priority source can override lower-priority sources; within a given precedence level, a later matching pattern takes precedence.

| Priority (high to low) | Source | Appropriate use |
|---|---|---|
| 1 | Command-supplied exclusions, for commands that support them | Specialized inspection or tooling |
| 2 | `.gitignore` files in the path's directory and its ancestors in the working tree | Shared project conventions; deeper applicable files can override higher-level files |
| 3 | `.git/info/exclude` | Local repository-specific preferences not committed with project source |
| 4 | User exclusion file configured via `core.excludesFile` (or the applicable default) | Personal editor artifacts or other user-wide preferences |

There is no need to modify global exclusions or internal `.git` files in this lesson. Use a root `.gitignore` in a new private practice repository. When observed behavior differs from the root file, `git check-ignore -v` can identify the contributing rule source; its output may contain a personal absolute path, so redact it before sharing.

### 3.5 How to reason about a tracked path

Imagine a harmless text file already in the index and in commit A. You now add a matching ignore rule. The rule can apply to the path as a pattern, but Git continues tracking it. If you edit the file and save it, ordinary status still reports the change. If you stage and commit the modification, the newer snapshot includes the change. Commit A is not modified by that new commit.

```text
Commit A: file exists with old value
    |
    +-- add matching .gitignore rule (working-tree change)
    +-- file remains tracked in the index
    |
Commit B: new rule and a revised file value
    |
    +-- A is still part of history; old value may remain accessible
```

Git stores versioned content independently of the ignore file's current contents. The new commit references its parent. A history examination may still retrieve an older version, even when the current file has no sensitive value. Objects can also exist outside current reachable history; seeing no path in the current branch is not a guarantee of absence everywhere.

For conceptual awareness: `git rm --cached` can stage removal of a path from the index while ordinarily leaving its working file present, subject to Git's safety checks. If committed, that removes it from the new snapshot, not from older commits. It is a state-changing operation and may cause the file to be removed in other checkouts when they integrate that commit. Do not execute it as a secret-removal shortcut; no such removal is required in this lesson. Selective recovery is studied in Lesson 16. Real exposure requires the response in §5.

## 4. Designing a safe Python repository

### 4.1 A small source and environment layout

The following is an illustrative version of a future learning workspace after Git and Python setup. It is not a change to the original curriculum project tree.

```text
private-learning-area/
├── workspace/
│   ├── .git/                   # local repository metadata
│   ├── .gitignore              # shared rule file, after review
│   ├── .env                    # local, normally excluded and separately protected
│   ├── .env.example            # value-free template, reviewed and tracked
│   ├── hello.py                # reviewed source
│   ├── README.md               # reviewed documentation
│   ├── .venv/                  # generated environment, excluded
│   ├── .venv-rebuild/          # generated second environment, excluded
│   └── __pycache__/            # generated cache, excluded
└── private-evidence/           # outside repository; access still controlled
```

`.git/` normally belongs to Git's own metadata, not project source. Do not edit it or copy it into a different repository. A separate evidence directory reduces accidental staging risk but does not itself enforce permissions or protect against cloud synchronization.

### 4.2 Recommended lab rule file

Create the following rules before staging. The guided activity uses exactly these eight pattern lines, without a real `.venv` or real credential. The extra `.venv-rebuild/` rule is consistent with the later integrated workspace lab.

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

| Rule group | Intended purpose | Limitation |
|---|---|---|
| First two lines | Exclude the two known generated environment names | A differently named environment is not automatically covered |
| Cache lines | Exclude common generated Python bytecode | Other generated files may require separate policy |
| `.env`, `.env.*` | Exclude the common local configuration filenames | Credentials can appear under arbitrary names and inside source |
| `!.env.example` | Keep the documented template eligible | Every template still needs content review |
| `evidence/private/` | Exclude a known relative evidence directory | Prefer storing private evidence outside the repo; the pattern does not cover every evidence location |

Do not ignore all `.toml`, `.json`, `.yaml`, `.txt` or `.md` files. They can contain required declarations, examples or documentation. Conversely, do not assume a specific file extension is safe. Make choices based on content, lifecycle and ownership.

### 4.3 Layered prevention model

```text
Credential owner / approved secret store
                  |
           limited access grant
                  |
       application runtime receives credential
                  |
       approved service verifies permission

Separate path for source sharing:
 reviewed code + value-free templates
                  |
 project ignore policy + explicit staging
                  |
 staged-content review + approved security checks
                  |
         local commit -> authorized remote
```

The two paths serve different purposes. The source-sharing path should not carry the actual credential. The application may receive credentials through a protected operating system facility, a service-managed secret store or a policy-approved local configuration mechanism. The specific integration belongs to later programming and deployment modules.

| Control | What it helps with | What it does not prove |
|---|---|---|
| File exclusions | Reduce accidental staging of common local paths | All secrets absent |
| OS permissions | Limit access to files or processes under a security model | All users, backups and authorized processes are safe |
| Secret management | Centralized storage, controlled provisioning, expiration, audit and rotation when supported | Application cannot leak the secret at runtime |
| Environment variables | Avoid putting values directly into source; provide process configuration | Encryption or confidentiality from processes, logs or privileged inspection |
| Explicit staging | Limits the selected path set in normal Git usage | Selected contents are benign |
| Staged review | Detects unexpected proposed content | Complete historical or binary-content coverage |
| Secret scanning and push protection | Detects supported secret patterns and may block sharing | Detection of every secret type, every destination or every exposure path |
| Private repository | Limits access based on repository controls | No collaborators, integrations, clones or backups can access the contents |

No single control is a substitute for the others. Keep actual credentials outside learning exercises. Do not place a value directly in a command-line argument or a shell command copied from notes: it may be retained by shell history, logs or process inspection. Do not dump environment variables to prove that they exist. The existence of a variable can be verified later by a suitable value-free check.

### 4.4 Why excluding generated environments helps reproducibility

The virtual environment directory can contain installation paths, platform-specific binaries, caches and package metadata. Sharing that directory is usually a poor reconstruction strategy. The source and approved dependency declarations or lockfile, plus interpreter and platform information, are more appropriate inputs to environment recreation.

This is the lesson 08 distinction: a lockfile can record dependency resolution, but does not itself guarantee identical behavior across machines. Review declarations and locks before sharing, especially direct dependency URLs, private registry identifiers and metadata. Do not insert credentials into them. Follow the approved package source and authentication mechanism; a recognized repository is not a guarantee that every artifact is safe.

## 5. Credential exposure and safe incident reasoning

### 5.1 Distinguish prevention from response

A real credential can be exposed without a commit: a screenshot, terminal history, application log, pasted prompt, editor extension, untrusted program, local shared directory or backup can disclose it. Git introduces additional surfaces because historical content may be copied to other repositories.

| Situation | Immediate reasoning |
|---|---|
| Intended local credential never staged | Confirm approved storage and ignore policy without printing value; assess other exposure surfaces |
| Suspected secret staged but not committed | Stop commit and sharing; inform responsible owner; assess access and retained objects; use approved scoped remediation |
| Secret recorded in local commit | Stop sharing; consider it potentially compromised; involve owner and revoke/rotate as appropriate |
| Secret pushed to shared remote | Treat as an exposure requiring prompt owner-led containment and review; copies may exist |
| Secret in screenshot, logs or chat | Stop distributing the artifact; follow the same exposure process, independent of Git |

Staging can write content to Git's object database, even before a commit. Removing a staged path later is not a secure erasure mechanism. A private local repository is not a reason to declare a suspected exposed credential harmless. The owner must evaluate the circumstances.

### 5.2 A safe response sequence (conceptual, no real incident required)

1. Stop the risky operation. Do not commit, push, share the diff, paste the value into chat, or run an unknown credential. Do not destroy evidence or make additional copies.
2. Notify the responsible credential owner, repository owner or designated security contact through an approved channel. Provide the type of incident, affected system, approximate time and relevant sanitized path or revision identifiers as permitted; never send the value itself in ordinary messages.
3. Prioritize invalidating the exposed credential. The authorized owner revokes or rotates it at the issuer, ensures the old credential is no longer valid and manages dependent applications to minimize disruption. If a password or private key is involved, follow the relevant owner-approved replacement and access-removal process. Do not delay containment merely to clean Git history.
4. Assess the scope. Determine which branches, repositories, logs, backups, collaborators, automation and external systems may be affected; check authorized audit and usage records. Do not indiscriminately print historical file contents. For non-credential confidential data, use the applicable security/privacy response rather than inventing a rotation operation.
5. Correct the current source and configuration through an authorized, reviewed change. Use value-free templates, appropriate ignore rules and an approved secret-delivery mechanism. Review the proposed change in a controlled environment.
6. Decide whether historical data removal is needed. The repository and security owners coordinate any approved history remediation, affected clones, forks, cached views, references and dependent systems. A repository-history rewrite changes commit IDs and can disrupt collaborators. Do not attempt it independently in this beginner module.
7. Verify remediation through the issuer and authorized owners: old access invalidated, replacement configuration functioning if applicable, intended code state corrected, scope investigated and residual risks documented. Preserve the evidence required by policy without exposing the value again.
8. Prevent recurrence: adjust the configuration policy, review workflow, approved scanning and access scope; document a sanitized lesson learned.

Rotation is not simply generating a new value. The old value must be disabled or otherwise rendered unusable as required by the issuer and incident owner. For a service with dependent applications, coordination matters. You do not need to own or operate such a service to learn this sequence.

### 5.3 Why deleting a secret in a later commit is insufficient

Consider an ILLUSTRATIVE timeline with no actual credential:

```text
A: configuration contains a hypothetical credential
B: configuration edited to remove credential
C: .gitignore rule added

A <--- B <--- C (current branch)
 ^
 earlier snapshot may still be retrievable
```

B and C do not change A. A remote branch, clone, fork, backup or cached view may contain the old data. Revoking the credential addresses its ability to grant access; it does not erase copies of its string. Historical remediation addresses retained information but cannot revoke an active credential. Both concerns may need attention, depending on the incident. Never guarantee complete removal from all copies.

### 5.4 Security features and human review

Hosted repositories may offer secret scanning, alerts and push protection, depending on configuration and entitlement. They are defense-in-depth tools, not an instruction to stage a real secret and see if protection works. Detectors cover supported patterns and may miss arbitrary credentials, encrypted archives, private data or unusual encodings. Do not bypass a protection warning. If a finding seems false, follow the repository's authorized review process. No scanner installation, hosted account or automated pipeline is required in this lesson.

## 6. Tools, commands and cross-platform procedures

### 6.1 Requirements and safe command context

Use an existing approved Git installation, a text editor, and a private learner-owned directory. A Git version supporting the demonstrated options is required; the initial-branch option was introduced in Git 2.28. Use the shell already established in earlier lessons. Do not install software merely for this exercise; if Git is missing, record the blocker and complete the conceptual track.

The Git commands below use the same arguments in PowerShell, Bash, zsh and Windows Command Prompt when the corresponding Git executable is available. The surrounding shell commands differ. Run one command at a time, review output before the next step and stop if the root, tool, content or permissions are unexpected.

| Operation | PowerShell | Bash/zsh | Command Prompt |
|---|---|---|---|
| Discover Git | `Get-Command git -All` | `command -v git` | `where git` |
| Display current directory | `Get-Location` | `pwd` | `cd` (no arguments) |
| Inspect including hidden entries | `Get-ChildItem -Force` | `ls -a` | `dir /a` |
| Display immediately preceding Git exit status | `$LASTEXITCODE` | `echo $?` | `echo %ERRORLEVEL%` (standalone next line in interactive shell) |

`Get-Command` may report aliases, functions or applications; `command -v` reports shell resolution and `where` searches Windows locations for matches. These are discovery aids. If an unexpected wrapper or program is selected, stop and resolve it with approved help. Check `git --version` only once the executable is trusted. Do not confuse exit status 1 from a documented negative query with a failure that requires system changes.

Use the editor or file manager to create and save the synthetic files. Verify exact extensions: an editor may append `.txt` when saving `.gitignore` or `.env`. On Windows, enable filename extension display if permitted, or inspect actual names using the command above without changing system-wide security settings. A leading dot does not automatically set the Windows hidden attribute.

### 6.2 Command reference — scope and interpretation

All commands below are for a verified synthetic repository. Diff output can disclose actual file values; do not run a content-displaying command against suspected secrets simply to collect evidence. Prefer filename/state checks for the initial diagnosis.

| Command | Purpose and arguments | Expected result / effect |
|---|---|---|
| `git --version` | Report installed Git version | No project change |
| `git rev-parse --show-toplevel` | Report top of current working tree | Absolute root if inside ordinary repo; nonzero outside; does not initialize Git |
| `git init --initial-branch=main` | Initialize fresh repo; name initial branch `main` | Creates `.git` metadata in intended empty/non-repo workspace; no commit yet |
| `git config --local user.name "Module18 Learner"` | Set synthetic author name in repo-local configuration | Changes only that repo's config in normal context |
| `git config --local user.email "learner@example.invalid"` | Set synthetic email | Local lab only; not a real address for publishing |
| `git status --short` | Compact index/working-tree status | Shows eligible untracked and tracked changes, normally not ignored paths |
| `git status --ignored --short --untracked-files=all` | Also report ignored paths; list individual untracked files | May display sensitive filenames; output grouping depends on options/configuration |
| `git check-ignore -v -- .env` | Explain applicable rule (`-v` verbose; `--` terminates option parsing) | Source, line, pattern and path if matched; not file content |
| `git check-ignore -q -- .env` | Quiet yes/no exclusion query for one path | 0 if ignored, 1 if not; fatal errors can return 128 |
| `git check-ignore -v -- .env.example` | Inspect template rule match before staging | May print negated rule; `!` means inclusion, not exclusion |
| `git check-ignore -q -- .env.example` | Test template exclusion without relying on verbose output | Expected 1 when eligible in this lab |
| `git ls-files -- .env` | List index paths matching the explicit path | Empty when not indexed; success with empty output is possible |
| `git ls-files --stage -- .env` | Inspect index metadata for that path | May show mode, object ID, stage and name if present; no file contents |
| `git add -- hello.py README.md .gitignore .env.example` | Stage precisely these reviewed paths | Writes selected content to index/object storage; not a commit |
| `git diff --staged --name-only` | List paths changed between index and HEAD (or initial empty baseline) | Names only; does not validate contents |
| `git diff --staged` | Inspect proposed snapshot differences | May show actual contents; only use on known safe synthetic content here |
| `git diff -- README.md` | Inspect unstaged changes to named synthetic file | Working tree vs index, not history audit |
| `git commit -m "Add reviewed workspace"` | Commit current index with message | Local history change; does not automatically publish |
| `git log -1 --oneline` | Inspect latest commit | Abbreviated commit ID and message, which itself may be sensitive in real work |
| `git ls-tree -r --name-only HEAD` | List recursively recorded paths in current commit | Names only, not prior history or file contents |
| `git log --all --oneline -- .env` | Inspect selected path history across refs visible to this repository | Empty output is not proof of no exposure; path renames, other refs/objects and external copies may be missed |
| `git remote` | List configured remote names without URLs | Expected empty for this lab; does not make network contact |

Inspection commands do not deliberately modify project content; some Git commands may refresh index metadata internally. Avoid running any command against unknown repositories or untrusted configuration. `git add`, `git init`, `git config` and `git commit` change repository state and require deliberate review. If a command would affect an existing project or security policy, stop.

### 6.3 Understanding `check-ignore` output

For the core eight-line rule file, ILLUSTRATIVE output before staging:

```text
.gitignore:5:.env       .env
.gitignore:7:!.env.example       .env.example
```

Actual Git output separates the matching rule from the queried path with a tab. Each line has source, line number, pattern and queried path. The `!` on the second pattern tells you it is an inclusion exception. A verbose line alone does not mean ignored. For a yes/no decision, run `git check-ignore -q --` with exactly one path and capture its exit status immediately. Do not use the verbose command's exit status to classify negation.

If a path is already tracked, the normal `check-ignore` query skips it. The optional diagnostic `git check-ignore -v --no-index -- legacy-note.txt` (used later only on a harmless file) checks pattern behavior without consulting the index. Its answer is hypothetical with respect to current tracking: it does not untrack anything. Combine it with `git ls-files` and status.

Do not use `git add -f`, blanket staging, blanket cleanup, hard reset, force push or history rewriting to resolve unexpected ignore behavior. A missing output may be the correct result of a query; check the command status and the other state evidence.

## 7. Guided practical activity — verify a safe staging policy

### 7.1 Objective, prerequisites and boundaries

Create an entirely synthetic repository, verify the exclusion policy before the first commit, and prove independently that the selected paths entered the snapshot while the local dummy configuration did not. Then use a separate non-sensitive repository to test the tracked-file and historical-retention limitations.

**Tools:** An approved editor/file manager, an approved Git executable with support for the listed commands, and an existing authorized shell. Python is not needed to complete the activity. If you already have a verified interpreter, you may run the supplied program as an optional check, using the safe procedure from Lesson 06; no new interpreter or environment is required. Save the provided script exactly as written; understanding its output is sufficient at this stage.

**Resources and costs:** A few small text files and two small local repositories. No remote, packages, network access, GPU, administrator/root access or paid service. The `.venv` and cache directories in this exercise contain simulated marker text, not actual installed environments or executable bytecode.

**Safety conditions:** Start with an authorized private parent directory that is not inside an existing repository. Do not use the actual integrated lab directory or any work repository. Do not connect the exercise to GitHub. Do not copy actual `.env` files, key files, environment dumps or logs into the practice directory. Use only the exact supplied harmless values. If an unexpected repository, symlink, existing file, hook, signing policy, permission error or actual secret appears, stop and seek approved assistance. Do not disable protections to make an exercise succeed.

### 7.2 Create and verify the scope

Use the file manager to create a new `module18-lesson12-practice/` directory under your authorized learning area, then create three new empty child directories: `guided-policy/`, `tracked-history-demo/`, and `private-evidence/`. Reserve the second for §7.7. If any name already exists, choose a new uniquely named parent; do not overwrite an old exercise.

Open only `guided-policy/` in the editor. In a fresh shell, navigate to it using the established safe navigation procedure. Use the platform-specific discovery and location commands from §6.1. Check Git's version and the current repository boundary:

```text
git --version
git rev-parse --show-toplevel
```

Enter each command separately. EXPECTED: the second command reports that the directory is not a repository, with a nonzero exit status. Capture the status immediately if needed. If it instead identifies an existing repository, stop and choose another approved location. If the failure is for another reason, investigate it rather than assuming the directory is safe.

Initialize only after verifying the intended root:

```bash
git init --initial-branch=main
git rev-parse --show-toplevel
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git remote
```

These are Git commands, also usable individually in PowerShell and Command Prompt. The synthetic identity is appropriate only for this disposable lab. Do not set global identity, bypass commit signing or hooks, or modify system settings. Expected root is `guided-policy`, and `git remote` produces no names. If Git lacks the initial-branch option, seek approved guidance for a compatible installation or mark practical work pending. A particular branch name is not a prerequisite to ignore behavior.

### 7.3 Create the supplied fixtures and predict their state

Use the editor and file manager, not redirection into existing files. Save `.gitignore` first. Confirm its exact filename and content against §4.2. Create the following structure. The root `.git/` already exists and is omitted from the tree to keep it readable; never edit its contents directly.

```text
module18-lesson12-practice/
├── guided-policy/
│   ├── .gitignore
│   ├── .env
│   ├── .env.example
│   ├── .env.local
│   ├── hello.py
│   ├── README.md
│   ├── .venv/
│   │   └── marker.txt
│   ├── .venv-rebuild/
│   │   └── marker.txt
│   ├── __pycache__/
│   │   └── marker.txt
│   ├── scratch.pyc
│   └── evidence/
│       └── private/
│           └── marker.txt
├── tracked-history-demo/    # initially empty
└── private-evidence/        # outside both repositories
```

**SUPPLIED file contents:**

`.gitignore` — the eight lines in §4.2, in exactly that order.

`.env`:

```text
DUMMY=NOT_A_SECRET
```

`.env.example`:

```text
DUMMY=
```

`.env.local`:

```text
DUMMY=LOCAL_DEMONSTRATION_ONLY
```

`hello.py`:

```python
print("Hello, Module 18!")
```

`README.md`:

```markdown
# Lesson 12 workspace

Purpose: practise safe file selection with synthetic content.

The configuration template contains no credential values.
The local demonstration files and generated-state markers are excluded.
No remote or application configuration loader is required.
```

Use the text `SYNTHETIC MARKER ONLY` for each `marker.txt` and for `scratch.pyc`. `scratch.pyc` is deliberately a plain-text file with a bytecode-like name; it is not actual bytecode, must not be executed and is used only to test path matching. Do not activate the simulated `.venv` directories. They are not working Python environments.

Predict the effective exclusion for every fixture before issuing inspection commands. Distinguish the existence of a file from eligibility for staging. Record expected results in your private evidence notes.

### 7.4 Verify the ignore policy before staging

Run:

```bash
git status --short
git status --ignored --short --untracked-files=all
git check-ignore -v -- .env
git check-ignore -v -- .env.example
git check-ignore -q -- .env
```

Capture the last command's status immediately using your shell's syntax. EXPECTED: 0. Then separately run:

```bash
git check-ignore -q -- .env.example
```

Capture its status immediately. EXPECTED: 1. This is an intended negative result, not a command failure that requires changing the machine. In automated shells with fail-on-error behavior, use an interactive authorized session or approved method to handle the expected status; do not blindly run the whole block as a script.

Now query the remaining synthetic paths:

```bash
git check-ignore -v -- .env.local .venv/marker.txt .venv-rebuild/marker.txt __pycache__/marker.txt scratch.pyc evidence/private/marker.txt
git ls-files -- .env
git ls-files -- .env.example
git ls-files
```

Before any staging, the index should have no file paths. The normal status should list the four eligible files, ordinarily in an order like this:

```text
?? .env.example
?? .gitignore
?? README.md
?? hello.py
```

With ignored listing enabled, EXPECTED observations additionally include the seven ignored fixture paths:

```text
!! .env
!! .env.local
!! .venv-rebuild/marker.txt
!! .venv/marker.txt
!! __pycache__/marker.txt
!! evidence/private/marker.txt
!! scratch.pyc
```

Treat ordering, formatting and directory grouping as presentation details; compare path sets and state, not screen order. If any expected eligible file is excluded by other configuration, inspect the rule source and stop if you cannot safely reconcile it. If `.env` is unexpectedly tracked, stop and recheck your repository root and index. Do not stage until the rule and inventory observations agree.

| Path or set | Predicted state | Your actual status / observation |
|---|---|---|
| `.env` | Ignored, not indexed | |
| `.env.local` | Ignored, not indexed | |
| `.env.example` | Eligible, not indexed yet | |
| `.venv/marker.txt` | Ignored, not indexed | |
| `.venv-rebuild/marker.txt` | Ignored, not indexed | |
| `__pycache__/marker.txt` | Ignored, not indexed | |
| `scratch.pyc` | Ignored, not indexed | |
| `evidence/private/marker.txt` | Ignored, not indexed | |
| `hello.py`, `README.md`, `.gitignore` | Eligible, not indexed yet | |

An ordinary `git status --short` with no ignored lines cannot prove that `.env` does not exist or is confidential. The explicit `check-ignore`, index inventory and filesystem observation establish separate facts.

### 7.5 Stage the approved files and inspect the proposed snapshot

Before running `git add`, inspect the exact four intended files in the editor. Confirm `.env.example` contains no value, the script is the supplied one, and the README and ignore rules contain only synthetic information. Ensure the correct root again. Then:

```bash
git add -- hello.py README.md .gitignore .env.example
git status --short
git diff --staged --name-only
git ls-files -- .env
git ls-files -- .env.example
```

EXPECTED: four staged additions, no `.env` in the index, `.env.example` in the index. Compare the name-only diff to the intended allowlist. If anything unexpected appears, stop without committing. In this synthetic repo only, after verifying that all staged paths contain the known harmless fixtures, review the staged contents:

```bash
git diff --staged
```

Verify that the added template line is `DUMMY=` and there is no added actual credential. The `.gitignore` diff will naturally mention the excluded filenames; that does not mean the contents of those files are staged. Do not use a text search for the substring `.env` as the only check. Check both filenames and contents. A content diff can miss binary details, so never assume it alone is sufficient for arbitrary projects.

When the entire index contains the intended reviewed paths, create a local commit:

```bash
git commit -m "Add reviewed workspace"
git log -1 --oneline
git ls-tree -r --name-only HEAD
git ls-files
git status --short
git status --ignored --short --untracked-files=all
git remote
```

EXPECTED: one local commit whose file list consists exactly of `.env.example`, `.gitignore`, `README.md` and `hello.py`. Ordinary status should be empty if no additional modifications occurred. The ignored files should still exist and appear in the explicit ignored listing. No remote is configured. Never bypass a hook, signing policy or security warning if committing fails.

### 7.6 Verify exclusion versus deletion and document the evidence

Inspect `.env` in the file explorer, without printing or copying its content into evidence. Here it is a synthetic file, but practise the safer observation method. Confirm it still exists. Run:

```bash
git ls-files -- .env
git log --all --oneline -- .env
git check-ignore -v -- .env
```

The first two commands should produce empty output in this known fresh history, and the third should identify the ignore rule. These are three separate facts: no current index path, no visible matching path history in this bounded repository, and an applicable exclusion. They are not a universal proof that no data was ever exposed anywhere. The template is tracked now, so a default `check-ignore` query for it may produce no output; inspect its current state using `git ls-files` rather than interpreting that silence as a pattern decision.

**Optional program check:** If a verified Python interpreter already exists, use its explicit executable path as in Lessons 05–06 to run the supplied `hello.py`. Capture stdout and exit status. EXPECTED: `Hello, Module 18!` and status 0. Do not invoke the simulated environment markers. This check does not load `.env` and does not establish that any actual secret-management integration works.

### 7.7 Separate demonstration — matching a tracked harmless file does not untrack it

This exercise deliberately tracks an ordinary text file named `legacy-note.txt`. It is not a credential, a substitute for a credential, or a file from any real project. The purpose is to observe retention using innocuous text. Never reproduce this sequence with a real secret or a real sensitive file.

Open the initially empty `tracked-history-demo/` directory. Verify the current directory and no ancestor repository as in §7.2, then initialize and configure the same synthetic local identity. Verify the new root and that no remote exists. Create `legacy-note.txt` with the single line:

```text
Sample note: version one
```

Inspect its content; stage only that file, review the staged diff and commit:

```bash
git add -- legacy-note.txt
git diff --staged
git commit -m "Record harmless note"
git ls-files -- legacy-note.txt
git log -1 --oneline
```

Record the commit ID privately. It is commit A in the diagram; your actual ID will differ from other learners'. Now create `.gitignore` in this repository only with the following single line:

```gitignore
legacy-note.txt
```

Change the note to:

```text
Sample note: version two
```

Save both files. Predict whether the edit still appears in ordinary status. Run:

```bash
git status --short
git ls-files -- legacy-note.txt
git check-ignore -v -- legacy-note.txt
git check-ignore -v --no-index -- legacy-note.txt
git diff -- legacy-note.txt
```

EXPECTED: a modified tracked note, an untracked `.gitignore`, the note listed by `ls-files`, no normal verbose ignore output for the tracked note, and the `--no-index` query showing the matching pattern. The last diff displays the two harmless versions. This proves that rule matching and tracking are different conditions.

After inspecting both synthetic files, stage them explicitly and review the staged diff:

```bash
git add -- .gitignore legacy-note.txt
git diff --staged
git commit -m "Document pattern and update harmless note"
git ls-files -- legacy-note.txt
git log --oneline -- legacy-note.txt
git show HEAD:legacy-note.txt
git show HEAD~1:legacy-note.txt
```

The two `git show` commands retrieve the file contents from the current commit and its first parent. `HEAD~1` refers to the first parent in this two-commit linear history. These commands intentionally display only this known non-sensitive text; do not apply them to real or suspected secret-bearing files. EXPECTED: current commit contains `Sample note: version two`, parent contains `Sample note: version one`, and the file remains tracked despite the matching ignore rule. The newer commit did not erase the prior version.

Record the observed path, rule and two ordinary note values as safe evidence. Explain why the analogous situation involving a real secret would require a separate response, not simply another commit. No actual secret has been introduced, so no credential rotation is performed.

### 7.8 Paper-only incident response exercise

SUPPLIED scenario: an engineer discovers a real service token was committed yesterday, then removed from the current file today. The first commit was pushed to a team remote. No real token or repository is supplied.

Write a response plan that answers:

- What should stop immediately, and whom should the engineer notify?
- Who is authorized to invalidate the old token? How should replacement and service continuity be coordinated?
- Why is the current file's absence of the token insufficient?
- Which copies, branches, automation and logs may require owner-led scope assessment?
- Which preventative changes can be reviewed safely?
- What is the difference between credential invalidation and historical data remediation?
- Which evidence should remain private and which sanitized findings may be shared?

Use §5 only after writing your first attempt. Do not access any live repository, real token, account or secret-scanning service for this exercise. Mark the scenario as SUPPLIED and your response as a conceptual plan, not a completed incident response.

### 7.9 Evidence, verification and cleanup

Keep a private learning record outside both repositories. Include date, shell, Git version, redacted workspace identity, expected result, observed status, selected file inventory, commit identifiers only if safe to share, interpretation and limitations. Do not collect actual values from an unrelated `.env`, credentials, full machine paths or screenshots with private content.

| Evidence item | Acceptance condition |
|---|---|
| Scope | Both repositories new and independent; no configured remote |
| Rule file | Eight intended policy lines in guided repo; exact filename verified |
| Dummy exclusion | `.env` and additional markers observed ignored; `.env` absent from index |
| Template eligibility | Negative exclusion query before staging; value-free template reviewed |
| Staged state | Exact four approved paths, staged content reviewed before commit |
| Committed state | Exact four approved paths in HEAD; dummy remains on disk, outside current index |
| Tracked limitation | Harmless note remains tracked despite matching rule; both historical values verified |
| Response plan | Correct containment, owner notification, revocation/rotation and coordinated remediation reasoning |
| Evidence integrity | Actual output separate from predictions; no real credentials or unapproved operations |

If a tool is unavailable, trace the supplied trees and states on paper, explain the commands and mark actual execution PENDING. A paper trace is not a practical pass. Keep the exercises private until reviewed. For cleanup, close their editor windows and shells, preserve only approved sanitized notes, and if authorized use the file manager to remove the exact disposable directories after confirming no unique work or required evidence will be lost. Do not use Git cleanup or recursive shell deletion commands. Do not treat ordinary deletion as secure erasure.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Transfer to future AI engineering work

| Discipline | Example problem | Lesson 12 principle |
|---|---|---|
| Software/backend engineering | A service needs a database credential | Version its interface and safe template; supply secret at runtime under policy |
| Data engineering | Pipeline configuration contains access to a private warehouse | Separate connection secrets and private data from reviewed pipeline source |
| DevOps/platform engineering | Multiple developers need consistent repository exclusions | Share reviewed project rules; layer approved checks rather than relying on personal excludes |
| Machine learning | Experiments generate caches, environments and large artifacts | Recreate environments from reviewed declarations; use approved artifact storage and data controls |
| MLOps | A model release needs credentials to access a registry | Manage short-lived, scoped access separately from versioned release configuration |
| Generative AI engineering | An application uses a model API credential | Avoid hardcoding or logging it; use scoped credentials, access monitoring and issuer-led rotation if exposed |
| AI agent engineering | A tool integration has access to external systems | Do not place credentials in prompts, tool transcripts or learning evidence; use approved integration controls |

You are not implementing these systems now. The common foundation is to decide which artifacts are shareable, control credentials independently, review proposed changes and verify actual state.

### 8.2 Trade-offs to understand

| Decision | Benefit | Limitation / responsible choice |
|---|---|---|
| Broad exclusion versus narrow patterns | Broad rules reduce noise; narrow rules are easier to audit | Broad rules can hide required files. Test examples and nonexamples. |
| Shared ignore versus personal exclude | Shared rules make team behavior more consistent; personal rules avoid editor-specific noise | Personal preferences are not automatically shared. Project security rules should not depend only on them. |
| Explicit staging versus bulk staging | Explicit selection reduces accidental inclusion | Requires more attention; still review selected contents. |
| Local config versus managed secret delivery | Local config can be convenient in approved development | Plain text needs independent protection; later production use requires appropriate policy. |
| Exact template names versus blanket exceptions | Specific exceptions document necessary configuration keys | An exception can admit unsafe content; inspect every revision. |
| Local commit versus shared publication | Local commits support development history | Sharing distributes copies; authentication does not imply approval to publish. |
| Quick cleanup versus coordinated response | Correcting current source helps prevent repeated exposure | It cannot invalidate access or erase history; owner-led response takes priority. |
| Manual review versus automated checks | Humans interpret context; automation can detect many known patterns | Both miss cases. Use layered controls and do not bypass warnings. |

### 8.3 A reusable pre-commit mental checklist

1. Confirm the intended project root and scope.
2. Identify the precise files you intend to change and share.
3. Review the exclusion rules for generated and local artifacts; verify specific candidates.
4. Inspect selected content before staging, with no real secrets displayed or copied into an insecure environment.
5. Stage named approved files only; verify the staged name list and reviewed contents.
6. Stop if unexpected content, a secret, a policy warning or an unrecognized executable is present.
7. Verify the resulting local commit and working-tree state. A clean status is not a security certificate.
8. Treat publication as a separate decision requiring appropriate authorization and destination verification.

## 9. Evidence-based troubleshooting

### 9.1 Diagnose by layer

Begin with the smallest read-only observation. First establish which repository you are in, then inspect the exact filename and the index. Only after determining whether the path is tracked should you investigate pattern precedence. Finally assess history and distribution when sensitive information is involved. Do not treat a pattern mismatch as justification for global reconfiguration.

```text
Unexpected path state
        |
 correct root and exact filename?
        |
 present in index? ---- yes ----> tracked-state reasoning
        |                          ignore does not untrack
        no
        |
 effective ignore rule? ---- yes ----> verify expected exclusion
        |
        no / unexpected exception
        |
 inspect rule source, order, parent directory and scope
        |
 safe correction in authorized synthetic repo; re-check
```

If any stage reveals a suspected real secret, stop this ordinary troubleshooting sequence and use §5.

### 9.2 Common cases and safe actions

| Observation | Plausible explanation | First verification | Safe next action |
|---|---|---|---|
| `.env` appears as `??` | Wrong name, wrong rule file, wrong root, later exception | Exact filename, root, `check-ignore -v` | Correct only known lab rule; recheck before staging |
| `.gitignore` has no effect | Saved as `.gitignore.txt` or located in wrong subtree | Hidden-file inventory and editor path | Save correct new file in intended lab root, preserve any existing file |
| `.env` appears as ` M` | It is already tracked | `git ls-files -- .env` | Stop if real credential; do not just add another rule |
| `.env` is staged | It entered index before rule was applied | `git diff --staged --name-only`, `git ls-files --stage -- .env` | Stop commit; seek approved scoped index remediation; assess exposure |
| `check-ignore -v` prints `!.env.example` | Inclusion exception matched | Quiet one-path query plus index/status inspection | Review value-free template before staging |
| Template not visible in status | Already tracked, excluded parent, deeper rule, or not saved | Filesystem, index, effective rule source | Correct only the actual known cause |
| Directory is listed as one ignored entry | Git summarized its descendants | Add `--untracked-files=all` to inspection command | Compare intended path set; do not unignore just to list it |
| `git ls-files -- .env` returns no text | No current matching indexed path | Verify root and command status | Check rule and filesystem separately; no historical guarantee |
| Clean status but local file exists | File ignored or unchanged tracked | Index plus explicit ignored listing | Interpret clean status narrowly |
| `.env.example` has a real value | Unsafe content despite allowed name | Stop without copying/displaying value | Notify owner and use approved remediation |
| Commit rejected by hook or signing policy | Repository policy or tool problem | Read non-sensitive error information | Respect policy; ask authorized maintainer |
| Remote push blocked by secret protection | Supported detector flagged a potential secret | Review via approved security workflow | Do not bypass; address actual exposure or authorized false-positive review |
| Credential removed from latest file | Older snapshot or external copy may persist | Owner-led scope assessment; do not dump history | Prioritize invalidation and approved remediation |
| Unexpected tool error | Wrong executable, permission, unsupported option | Tool identity, version and exact command | Use compatible approved tool; avoid privilege escalation |

### 9.3 Worked reasoning case

SUPPLIED status from an imaginary repository:

```text
 M .env
A  .env.example
 M .gitignore
```

Do not assume the `.env` is safe simply because `.gitignore` exists. ` M .env` ordinarily indicates a tracked file modified relative to its index version. `A  .env.example` indicates a new staged addition. `.gitignore` has an unstaged modification. The correct reasoning is to stop and determine whether `.env` contains sensitive information through an authorized process. Do not print its contents, stage it or commit the current index automatically. If actual exposure is suspected, involve the owner and follow the incident process. The status by itself neither proves a credential leak nor disproves one.

### 9.4 When to stop rather than continue

Stop immediately for real or suspected credentials, unauthorized repository access, unexpected data, unknown hooks, a security warning, an unintended remote destination, or any operation that would discard unique work or alter security controls. Record a sanitized symptom and ask the responsible owner. Escalation is a successful safety decision, not a failure of learning.

## 10. Independent practice and evidence collection

Use a new `independent-policy/` directory under a new approved private parent. Do not copy the guided repository's `.git` directory or evidence report. Create only supplied harmless fixtures. Work without following the guided command sequence line by line; consult the command reference if needed.

### 10.1 Design and verify an exclusion policy

Required paths and desired states:

| Path | Desired state | Content |
|---|---|---|
| `README.md` | Eligible | One sentence about synthetic practice |
| `.gitignore` | Eligible | Your own rules for the stated policy |
| `.env` | Ignored | `DUMMY=NOT_A_SECRET` |
| `.env.dev` | Ignored | `DUMMY=DEMO_ONLY` |
| `.env.example` | Eligible | `DUMMY=` |
| `src/__pycache__/marker.txt` | Ignored | `SYNTHETIC MARKER ONLY` |
| `notes.pyc` | Ignored | `SYNTHETIC MARKER ONLY` (plain text; never execute) |
| `.venv/marker.txt` | Ignored | `SYNTHETIC MARKER ONLY` |
| `local/notes.txt` | Ignored | `SYNTHETIC MARKER ONLY` |
| `src/README.md` | Eligible | `Synthetic source folder documentation.` |

Predict rules and outcomes on paper before creating the repo. Include a directory rule for `local/` relative to the root if that is your chosen policy. Verify the root, create the ignore file, inspect effective rules and compare the predicted states with actual ones. Review and stage only the four intended safe paths (`README.md`, `.gitignore`, `.env.example`, `src/README.md`), commit after review and verify exact HEAD and index path lists. No remote or Python execution is needed.

### 10.2 Reason about a parent exclusion

On paper only, evaluate the following rule sequence:

```gitignore
/local/
!/local/template.txt
```

Is `local/template.txt` ordinarily discoverable for staging? Explain why or why not. Design an alternative hypothetical policy that permits one safe direct child while excluding other direct children. Explain why you would review the existing directory, its contents and the implications before any real policy change. Do not change a real directory's protection.

### 10.3 Explain the tracked-file limitation independently

Given a harmless tracked file that matches a newly added ignore rule, predict ordinary status after a saved edit and the results of `git ls-files` and `git check-ignore --no-index -v`. Explain why the rule matching result is not proof of untracking. Describe what a new commit changes and what the prior commit retains. Use your actual guided observations as evidence but write the explanation in your own words.

### 10.4 Respond to a simulated exposure

SUPPLIED scenario: a teammate discovers a private SSH key was copied into a shared repository and removed in a subsequent commit. No key, account or repository is provided. Explain how the response differs from an API token exposure: who owns the key, which services trust the corresponding public key, how authorized replacement and removal of trust would be coordinated, and why old repository copies still matter. No key generation, network connection, account changes or history rewriting are required.

### 10.5 Independent evidence record

| Task | Prediction | Actual observation or PENDING | Interpretation | Safety verification | Result |
|---|---|---|---|---|---|
| Root and identity | | | | | |
| Pattern policy | | | | | |
| Ignored dummy file | | | | | |
| Template eligibility | | | | | |
| Stage allowlist | | | | | |
| Commit inventory | | | | | |
| Tracked-file explanation | | | | | |
| Incident reasoning | | | | | |

If actual results differ from predictions, write the smallest plausible cause and verify it safely. Reassess the rule, not the evidence. Mark missing execution pending. Do not fabricate successful results or copy a guided transcript as your own observation.

## 11. Knowledge assessment — 24 questions

Answer before consulting the explanations. Questions 5, 8, 11, 14, 17, 19, 21 and 24 are safety-critical.

| # | Question |
|---:|---|
| 1 | Why are `.venv/` and source files usually treated differently by version control? |
| 2 | What is the difference between a credential and other sensitive information? |
| 3 | Does the filename `.env` automatically load variables into Python? |
| 4 | What does `.gitignore` do during ordinary untracked-file discovery? |
| 5 | Does `.gitignore` encrypt or restrict access to a file? |
| 6 | Under the lab rules, why is `.env.local` ignored but `.env.example` eligible? |
| 7 | How do `.venv/` and `*.pyc` differ as patterns? |
| 8 | Why can a template that is eligible for staging still be unsafe? |
| 9 | What happens if an inclusion rule precedes a later applicable exclusion in the same file? |
| 10 | Why does a child-only negation not normally rescue a file in an excluded parent? |
| 11 | Does adding a matching ignore rule untrack a file already in the index? |
| 12 | What do `??` and `!!` mean in the appropriate short status listing? |
| 13 | What does a verbose `check-ignore` line with a leading `!` pattern mean? |
| 14 | Why must you inspect both selected filenames and the staged contents before a commit? |
| 15 | What does `git ls-files -- .env` establish if its output is empty and the correct root was verified? |
| 16 | What does `--no-index` change for an ignore diagnostic? |
| 17 | Why should you not print a real secret-bearing diff to collect assessment evidence? |
| 18 | Does a clean working tree prove ignored files are absent? |
| 19 | Why does deleting a credential from a later commit not remove the earlier risk? |
| 20 | Is a private remote repository a sufficient secret-storage mechanism? |
| 21 | What are the first actions after discovering a suspected leaked credential? |
| 22 | How do secret scanning and push protection complement human review? |
| 23 | What is the difference between credential invalidation and historical remediation? |
| 24 | Why must you not force-add an ignored real secret or rewrite history independently? |

### 11.1 Answer explanations

1. Source defines intended behavior; a generated environment is generally rebuilt for a chosen interpreter/platform. It can contain local paths, binaries and metadata. Share reviewed reconstruction inputs, not arbitrary generated state.
2. Credentials participate in authentication. Confidential data can be sensitive without granting access. Not all identity-related material is secret; for example the user public key is designed for registration with the appropriate service.
3. No. A particular loader, application or tool must interpret that file. It is plain text in this lesson.
4. It supplies exclusion/inclusion patterns for eligible untracked paths; ordinary status and add respect those rules. It is not a history or permission mechanism.
5. No. It does not encrypt files, restrict OS permissions, stop other processes, or control external copies.
6. `.env.*` excludes both names initially, but the later `!.env.example` exception makes the template eligible, assuming no excluded parent or overriding rule. `.env.local` has no such exception.
7. `.venv/` applies to directories named `.venv`; `*.pyc` matches names ending `.pyc` at relevant depths, irrespective of their actual contents.
8. It could contain a real value, private endpoint, identifying metadata or other confidential content. Eligibility is a path-policy property, not content approval.
9. The later matching exclusion generally wins at the same precedence level, so the path is excluded if otherwise eligible for rule evaluation.
10. Git can omit traversal of the excluded parent; the parent must not be excluded for the child exception to take effect in ordinary discovery.
11. No. The existing index entry remains. Tracked edits and staged content continue to be tracked until an appropriate explicit state change.
12. `??` identifies an eligible untracked path; `!!` identifies an ignored path when ignored listing is requested. They are not ordinary two-column change flags.
13. It indicates a matching negated pattern, so the path is re-included at that rule outcome; do not classify every verbose line as exclusion. Check effective status and index separately.
14. A safe filename can contain unsafe content, and an unexpected filename can be staged even when its contents appear ordinary. Both path allowlist and content review are necessary, with additional controls for real projects.
15. No matching entry exists in the current index for that path in the inspected repository. It says nothing conclusive about historical or external copies, or even whether the file exists on disk.
16. It bypasses the index lookup for the pattern diagnostic, allowing examination of a rule even for a tracked path. It does not modify the index or tracking state.
17. The diff can repeat credential values into terminal logs, screenshots, chat or notes. Stop and use an approved owner-led process; record only permitted sanitized evidence.
18. No. Ignored files can still exist and ordinary clean status concerns a narrower set of tracked and eligible untracked changes.
19. A new commit records a new snapshot without altering the prior snapshot. Other repositories and retained objects may contain the old value, which may still authorize access until invalidated.
20. No. It restricts access but does not eliminate collaborators, integrations, backups or future exposure. Use approved secret-delivery mechanisms and access controls.
21. Stop sharing and the risky operation, notify the responsible owner/security contact safely, prioritize authorized revocation or rotation at the issuer, then assess scope and coordinate remediation without reproducing the value.
22. Scanning can detect supported patterns and protection can block some pushes. They supplement explicit selection and contextual review but cannot guarantee all secrets or confidential data are detected.
23. Invalidation removes or disables the credential's ability to grant access; historical remediation reduces retained copies under an authorized plan. One does not automatically accomplish the other.
24. Force-add bypasses ordinary ignore protection and can record sensitive content. Independent rewriting can destroy work or fail to address distributed copies. Use owner-led incident response instead.

**Suggested formative target:** 20 of 24 correct, including all eight safety-critical questions. This is a proposed lesson-level target, not a change to the module project rubric. Revisit incorrect answers and retest with equivalent examples. Theoretical success does not replace actual local evidence.

## 12. Mastery verification and curriculum transition

### 12.1 Teach back the mental model

Without notes, draw a source-sharing path and a separate credential-delivery path. Show the working tree, index, HEAD, ignore-rule evaluation and optional remote. Explain at which stage you verify filenames, where you review content, and why a matching ignore rule affects untracked eligibility rather than removing committed history.

Then explain a suspected credential exposure to a colleague in your own words, without stating a value. Distinguish stopping exposure, notifying the owner, invalidating access, correcting the current project and deciding whether historical remediation is needed.

### 12.2 Practical mastery checklist

| Capability | Required evidence | Status |
|---|---|---|
| Authorized scope | Verified new private root, trusted Git and no remote | |
| Pattern understanding | Predict matches, negation, directory rules and parent exclusion | |
| Exclusion verification | Synthetic `.env` observed ignored and absent from index | |
| Template handling | Value-free `.env.example` reviewed, eligible before stage and tracked after stage | |
| Explicit safe staging | Four intended paths only and reviewed staged diff | |
| Commit inventory | Actual matching HEAD file list, ignored dummy remains on disk | |
| Tracked limitation | Separate harmless note remains tracked and historical retention demonstrated | |
| Security reasoning | Explain ignore versus access control, and correct response to credential exposure | |
| Independent practice | Fresh repo and independently derived policy, with actual evidence | |
| Evidence integrity | Sanitized observations, no real secrets, no unauthorized or destructive operation | |

Use PASS when required understanding and practical evidence meet the criterion; REMEDIATE for a skill or procedure gap; PENDING for missing access or actual execution; STOP for an unsafe condition requiring appropriate resolution. If Git is unavailable, record conceptual results separately and keep practical completion pending. A real exposure or unauthorized operation is a stop condition, not an ordinary failed quiz answer.

### 12.3 Readiness and limits

This lesson establishes safe introductory Git file selection, ignore verification and credential incident reasoning. It does not certify the security of an actual repository, implement a secret manager, establish complete historical erasure or verify live secret-scanning capabilities. A reproducible and secure development workflow requires the remaining documentation, program execution, health check and recovery lessons, integrated lab and project, and the appropriate capstone assessment.

### 12.4 Next scheduled file

`13-readme-documentation-and-learning-notes.md`

The next lesson connects verified workspace behavior to reproducible README instructions, structured learning notes and sanitized evidence. Preserve the current lesson's evidence privately. Proceed only after the required current-file review and your mentor's explicit instruction.
