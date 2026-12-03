# Lesson 11 — GitHub, remote repositories and SSH keys basics

## 1. Lesson orientation, objectives and prerequisites

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C05-Developer Tools and Programming Readiness/` → `18-Developer-Workstation-and-Programming-Readiness/`.

**File:** `11-github-remote-repositories-and-ssh-keys-basics.md`

**Learning position:** After Lesson 10 (local repositories, commits and working tree); before Lesson 12 (ignore rules, secrets and safe version control). This lesson extends the local Git model to communication with another repository. It does not require a GitHub account, a public repository, a real SSH key, an internet connection or independent Python programming.

### 1.1 Why this lesson matters

In Lesson 10 you created commits on one computer. A second engineer cannot automatically see those commits. The two computers need a controlled way to exchange versioned data. A shared repository is often used as a coordination point, but it does not replace either engineer's local repository.

Consider a future data engineering team. One engineer updates the ingestion documentation; another engineer checks the revised pipeline instructions. They must know which revision was shared, whether their local copy has received it and whether they are allowed to modify the shared branch. The ability to log in to a hosting service alone establishes none of these things.

This lesson develops that reasoning before formal programming begins.

### 1.2 Learning objectives

By the end you should be able to:

- Explain Git, GitHub, local repositories, remote repositories, remote names, URLs, bare repositories and remote-tracking references.
- Distinguish clone, fetch, pull and push, and predict the state changes of each operation.
- Understand how Git exchanges objects and references, and why uncommitted working files are not normally transmitted by a branch push.
- Explain the differences between SSH encryption, server host verification, user authentication and repository authorization.
- Distinguish a public user key, private user key, server host key, fingerprint, passphrase and SSH agent.
- Inspect the existing remote configuration and verify a local remote using only synthetic content.
- Demonstrate local clone, push and fetch; distinguish remote-tracking state from the checked-out branch.
- Describe a safe, optional GitHub SSH setup without exposing credentials or overwriting existing keys.
- Interpret authentication and repository errors using evidence rather than bypassing protections.
- Document what a local simulation establishes and what requires a separately authorized live test.

### 1.3 Prerequisite check

| Prerequisite | Recall task | Revisit if necessary |
|---|---|---|
| Files, directories and paths | Resolve `../remote.git` from a project root | Module 10 and Lesson 02 |
| Shell and processes | Identify cwd and explain an external command's exit status | Module 11 and Lesson 01 |
| Networking | Explain host, port, client and server | Module 13 |
| Security and privacy | Distinguish identity, permissions, encryption and sensitive information | Module 14 |
| Local Git | Explain working tree, index, commit and branch; review both diffs | Lesson 10 |
| Python runtime | Identify an approved interpreter if you choose to run a supplied script | Lessons 04–06 |

Before beginning, predict whether an uncommitted edit becomes part of a remote branch when you push a previous commit. If uncertain, revisit the three-state model in Lesson 10. No Python syntax proficiency is assumed.

### 1.4 Learning scope and progression

Study §§2–5 first, inspect the command reference in §6, complete the offline guided activity in §7, then attempt the independent tasks and assessment. The optional live SSH track is not a condition for the offline exercise. Do not configure an SSH server, generate production deploy keys, forward an agent, manage organizational identities, bypass branch rules, merge divergent histories or rewrite history in this lesson. These belong to later learning or an authorized operational process.

**Evidence labels:** EXPECTED = predicted behavior; ILLUSTRATIVE = invented example; SUPPLIED = given fixture; OBSERVED = your actual verified observation; PENDING = action not performed or unavailable. A local simulation is an actual local Git operation, not an actual SSH or GitHub authentication test. Record them separately.

## 2. Fundamental concepts — repositories and collaboration

### 2.1 Git versus GitHub

Git is a distributed version control system. It can create commits and examine local history without any hosting service. GitHub is a service that hosts Git repositories and provides additional collaboration, identity and policy features. Other services and self-managed servers can also host repositories.

| Aspect | Git | GitHub |
|---|---|---|
| Primary responsibility | Versioned objects, references, local state and repository exchange | Hosted repository access and collaboration services |
| Local commits | Supported without network access | Does not have to be contacted |
| Identity | Local commit metadata and transport-specific authentication | Account identity and service access policy |
| Branch permissions | Local filesystem rights and Git configuration matter | Service-side access rules and branch policies may apply |
| Cost | Local Git can be used without a paid service | No hosted service is required in this lesson |

A commit author name and email describe metadata recorded in a commit. They do not prove who authenticated to GitHub. An SSH login does not by itself sign a commit or establish the truth of its author metadata.

### 2.2 Local and remote repository

A local repository is the repository context from which you work. A remote repository is another repository to which your Git configuration or command refers. It can be on the same computer, another computer or a hosting service. “Remote” is a relationship, not a synonym for cloud.

```text
Developer A computer                 Shared repository                 Developer B computer
+---------------------+              +-------------------+             +---------------------+
| Working tree        |              | Objects and refs  |             | Working tree        |
| Index               |              | main -> commit B  |             | Index               |
| Local objects/refs  | -- push -->  |                   | -- fetch -> | Local objects/refs  |
| main -> commit B    | <-- fetch -- |                   | <- push --- | main -> commit A    |
+---------------------+              +-------------------+             +---------------------+
```

ILLUSTRATIVE: Developer B has fetched nothing since commit A. Their branch and working files may still represent A even though the shared branch is B. The diagram does not imply a permanent connection or automatic synchronization. Each arrow represents an explicit operation.

### 2.3 Ordinary versus bare repository

An ordinary repository typically has a working tree, an index and Git metadata stored under `.git/`. A bare repository typically stores repository metadata and objects directly at its root and has no normal checked-out working tree. It is commonly suitable as a sharing destination, unlike an ordinary repository with an actively checked-out branch that might reject an incoming update.

```text
Ordinary repository (illustrative)       Bare repository (illustrative)
writer/                                 shared.git/
├── hello.py                            ├── HEAD
├── README.md                           ├── config
├── .gitignore                          ├── objects/
└── .git/                               ├── refs/
    ├── HEAD                            └── ...
    ├── index
    ├── objects/
    └── refs/
```

These are conceptual layouts, not promises about every storage format or version. A `.git` suffix is a naming convention; it does not itself make a directory bare. Do not edit or remove repository internals manually. A hosted platform can use a more complex internal storage architecture; do not assume that GitHub's implementation is identical to this simple directory.

### 2.4 Remote name and location

A remote name is a local alias for configured repository access details. `origin` is the customary default name used by clone, not a reserved name for GitHub or a guarantee of trust. `git remote add origin ../shared.git` records configuration in the current repository. It does not create a GitHub repository, transfer commits or authenticate.

| Example (illustrative) | Meaning |
|---|---|
| `../shared.git` | Filesystem path, relative to the invocation context in this lab |
| `git@github.com:OWNER/REPO.git` | SSH scp-like GitHub repository address; placeholders are not literal values to run |
| `ssh://git@github.com/OWNER/REPO.git` | Explicit SSH URL syntax |
| `https://github.com/OWNER/REPO.git` | HTTPS GitHub repository URL |
| `origin` | Local alias, not a network address |

A Git remote may have different fetch and push URLs. URL rewriting or transport configuration can also affect the effective destination. Do not infer the actual destination from the alias. Inspect both effective URLs, check the repository root and verify authorization before any transfer. Never embed passwords or tokens in a URL. Remote listings can expose private names, local paths and credential-bearing URLs; inspect locally and redact before sharing.

### 2.5 Branches and remote-tracking references

Recall that a branch such as `main` points to a commit. With normal clone/fetch configuration, a local remote-tracking reference such as `origin/main` represents Git's locally recorded view of that remote branch. Its full name is usually `refs/remotes/origin/main`; `refs/heads/main` denotes a local branch. `origin/main` is not a live network lookup. It may be stale and can advance after fetch or a successful push when the relevant tracking reference is updated.

An upstream association tells Git which branch to compare against or use by default in supported workflows. It does not continuously synchronize the two branches. `git push -u origin main` sets upstream tracking for a branch successfully pushed or already up to date in the normal case. Cloning a nonempty repository with a valid default branch ordinarily sets up a checked-out local branch and its upstream automatically.

### 2.6 What each remote operation does

| Operation | Typical direction | State changed in the basic workflow | What it does not establish |
|---|---|---|---|
| `git remote add` | None | Local configuration | Connectivity or transfer |
| `git clone` | Source → new local repository | New directory, objects, references, ordinary checkout and remote configuration | Permission to push |
| `git fetch` | Remote → local repository | Objects, fetch bookkeeping, usually remote-tracking refs | Integration into current local branch or working tree |
| `git pull` | Remote → local, then integration | Fetch followed by integration according to options/configuration | A safe conflict-free update for every history |
| `git push` | Local → remote | Objects as needed and requested remote ref updates if accepted | Upload of arbitrary uncommitted files, or program correctness |

A normal push of `main` shares commits reachable from that branch as needed, not only the latest working file. Older committed content can be transmitted even if absent from the most recent snapshot. This matters for credential protection. Push rules, refspecs and configuration can change the selection; use explicit branch names in this lesson, never `--all`, `--mirror` or force options.

## 3. Internal working mechanisms — objects, references and synchronization

### 3.1 The object exchange model

Git records content as objects (blobs, trees, commits and other object types). A commit references a snapshot and usually its parent commit(s). A branch reference selects a history tip. A remote operation transfers repository data and, where requested, updates references. Network transports may exchange reference advertisements, negotiate needed objects and transmit compressed packs; local clone can optimize filesystem copying or sharing of object files. These are mechanisms, not separate steps the beginner must implement.

```text
Client repository                     Destination repository
refs/heads/main -> B                  refs/heads/main -> A
B -> parent A                         A
B snapshot -> tree -> blobs           A snapshot -> tree -> blobs

                     push main
             --------------------------->
             Send required objects;
             request main A -> B.
             Destination validates update.

                     accepted
Destination now has B and its required reachable history.
```

The destination might reject an update because of permissions, protected branches, policy checks, divergence or other errors. The presence of some objects on the destination is not by itself proof that the requested branch update succeeded. Check the command result and the actual expected reference.

### 3.2 Fetch versus pull — worked example

Let A represent the first commit and B its child. Both developers initially have A. Developer 1 commits B and successfully pushes it.

```text
A ---- B
       ^ shared main, developer 1 main
^
 developer 2 main and its last observed origin/main (before fetch)
```

Developer 2 executes `git fetch origin` with normal tracking configuration. Now developer 2 has B in its local object store, and `origin/main` points to B. Its checked-out branch and files still represent A in the clean exercise.

| Moment | Shared main | Developer 2 origin/main | Developer 2 main | Developer 2 README |
|---|---|---|---|---|
| Before push | A | A | A | Version A |
| After developer 1 push | B | A | A | Version A |
| After developer 2 fetch | B | B | A | Version A |
| After successful fast-forward integration | B | B | B | Version B |

This demonstrates four independent states. A fetch can update metadata and object storage; it is not a no-write operation even though it normally leaves the checked-out branch and working files unchanged. Do not generalize the example to unusual refspecs or custom Git configuration.

A fast-forward advances a branch from an ancestor to a descendant without creating a merge commit. `git pull --ff-only origin main` fetches and permits fast-forward integration (or an already-current/no-change result); it refuses divergent histories rather than automatically creating a merge. The command is optional in the guided activity and is used only on a verified clean disposable clone, with known linear history and intended upstream. Even a failed pull may already have fetched objects. Do not treat `--ff-only` as a guarantee that every local file is safe to overwrite.

### 3.3 Divergence awareness

```text
      B  <- shared main
     /
A --+
     \
      C  <- another developer's local main
```

ILLUSTRATIVE: B and C each descend from A. A normal push of C to a remote main at B is typically rejected as non-fast-forward. Forcing the update could remove B from that branch's visible history. The safe beginner response is to inspect and preserve local work, fetch only after confirming the destination, inspect the histories and ask the owner for the approved integration procedure. Do not force-push, reset or attempt complex merges as an experiment.

### 3.4 Local transport versus network transport

The same conceptual exchange of Git repository data can occur over local filesystem paths, SSH or HTTPS. SSH and HTTPS add network communication and transport-specific security and authentication. A local bare repository lets you practise the Git state transitions while eliminating account setup, network access and real credentials. Local filesystem permissions still matter. This is not a simulation of cryptographic authentication, a protected branch, GitHub's internal service or a network performance test.

## 4. SSH fundamentals — encryption, keys and identity

### 4.1 What SSH is and why Git uses it

SSH (Secure Shell) is a protocol family for secure remote communication. Git can use SSH as a transport to communicate with an authorized Git repository. The client connects to a server, establishes a cryptographically protected channel and authenticates according to the server's allowed mechanisms. The server can provide a restricted Git service rather than an interactive shell.

For GitHub.com, the SSH user in typical Git addresses is `git`; it is not your personal GitHub username. The registered authentication key identifies the corresponding account. The server's subsequent repository access checks determine what that account can do. Other SSH servers may have different usernames, ports, key types or authentication rules.

### 4.2 Three separate security questions

| Security concern | Question | Typical evidence | Failure example |
|---|---|---|---|
| Server identity | Am I connecting to the intended server? | Verified host key or approved host certificate trust | Unexpected host fingerprint |
| User authentication | Can I prove that I control an accepted identity? | Valid proof of possession of an authorized private key | Public-key authentication rejected |
| Repository authorization | Is this identity allowed to perform the requested action on this repository/branch? | Repository access and service-side policy permit the action | Push rejected due to branch protection |

Encryption helps protect transmitted data against interception and tampering when the secure channel is correctly established. It does not authorize an operation, establish the safety of local files or encrypt repository data at rest automatically. A connection to the wrong host can still be encrypted; host identity verification is essential.

### 4.3 Public and private user keys

An SSH key pair comprises a private key and its associated public key. In public-key authentication the client demonstrates control of the private key, normally through a digital signature over protocol data tied to the session. The server verifies the proof using the public key it accepts. The private key is not uploaded to the server in this process.

A public key may be registered with an authorized account. A private key is a credential and must remain protected. Public-key cryptography here is not simply “encrypt with one key and decrypt with the other”; authentication uses signature verification, while transport encryption uses negotiated session keys. The exact cryptographic algorithms and protocol messages are beyond this module.

| Item | Held or used by | Purpose | Handling rule |
|---|---|---|---|
| User private key | User's client or approved key provider | Prove control of user identity | Never upload, commit, paste or share |
| User public key | Client and authorized service | Verify user authentication proof | Register only the public half when authorized |
| Server private host key | Server | Prove server identity | Protected by server owner |
| Server public host key | Server and verifying client | Verify intended server | Compare to independent trusted reference |
| Fingerprint | Human/tool representation of a key digest | Identify a specific public key compactly | Compare exact algorithm and fingerprint |
| Passphrase | User or approved credential system | Protect a stored private key against use without unlocking | Never record in notes or shell arguments |

A user public key is not a password. It may nonetheless contain identifying comments and link identities, so do not publish it unnecessarily. A fingerprint is a digest representation, not a private key or the key itself. A user key fingerprint cannot validate the server host key; these are different identities.

### 4.4 SSH connection flow

```text
CLIENT                                      SSH SERVER / GITHUB SERVICE
  |--- connection and protocol negotiation ------------->|
  |<-- host key and cryptographic proof -----------------|
  |    verify server identity against trusted policy     |
  |<========= protected session established ==========>|
  |--- user authentication request and signed proof ---->|
  |    private user key stays with client/key provider   |
  |<-- authentication result ---------------------------|
  |--- request Git repository operation ---------------->|
  |    service checks repository/branch authorization    |
  |<-- accepted transfer or policy rejection -----------|
```

This is a conceptual sequence, not a packet trace. Host authentication is part of the key exchange establishing the protected transport. User authentication occurs within that transport; Git-specific operations follow successful authentication when required. Keys used to identify client and server are not interchangeable with the symmetric session keys that protect the traffic.

### 4.5 Host verification and known_hosts

OpenSSH commonly maintains trusted host-key records in a user `known_hosts` file, often under `~/.ssh/`. System-wide files, certificates and enterprise configuration may also participate. On first contact with an unfamiliar host, the client may ask whether a presented host key should be trusted. A prompt is not evidence that the key is correct.

Use a separate trusted source: for GitHub.com, navigate independently to the official GitHub Docs page titled **GitHub's SSH key fingerprints**. Compare the displayed algorithm and full fingerprint against the current official value before accepting any first-contact prompt. Do not use a fingerprint copied from an untrusted message, arbitrary webpage, or the same unverified server alone. A key rotation can occur, so this lesson intentionally contains no static fingerprint values.

If the comparison fails or the client reports a changed host key, stop and contact the appropriate owner. A legitimate rotation, configuration mismatch or an attack may explain the warning; it is not safe to assume which. Do not automatically remove host records, disable checking or accept every prompt. If an already-trusted host has no prompt, do not manufacture one or assume this proves your configured trust is correct; follow your organization's approved verification process.

### 4.6 Passphrases and SSH agents

A passphrase protects a stored private key using local encryption when supported by its key format and configuration. It differs from the account password. An SSH agent can keep unlocked key material or provide access to signing operations so the user need not repeatedly enter a passphrase. An agent is not a remote repository and does not grant permissions by itself. A process that can access the agent may be able to request signatures; the agent and its socket must be protected. Hardware-backed credentials can have different handling rules.

Use an existing approved agent if required and available, and use a strong passphrase for ordinary generated software keys. Do not start or reconfigure a machine-wide service, enable agent forwarding, or load production credentials merely to complete this beginner lesson. On Windows, Git for Windows and system OpenSSH may use different clients or agent mechanisms; inspect the actual tool rather than assuming they share keys. macOS may integrate with its credential storage; Linux may use a desktop/session agent. Follow the relevant approved OS-specific workflow rather than applying one platform's setup to another.

### 4.7 Authentication versus commit signing versus authorization

SSH authentication proves control of a key accepted by the service for a connection. Commit signing is a separate operation that signs commit data using a configured signing mechanism. Repository authorization is a service-side decision based on identity, repository permissions and branch policy. A valid authentication key might be allowed to fetch a repository yet denied write access. An organization may require SSO authorization of a key or additional checks. None of these controls guarantee that code is correct or contains no secrets.

## 5. Engineering safety and optional GitHub access

### 5.1 Default policy for this module

Use the offline activity in §7. No real account, key generation, live network activity or publishing is necessary. Work only inside a fresh private learning directory, on an authorized device, with existing approved Git. Use synthetic commit identity and content. Do not copy a real repository or reuse Lesson 10's repository. Do not place real secrets in any practice folder, including the bare repository, which stores history. Use no administrator privilege or paid resources.

Before any push, inspect the intended remote URL, current branch, tracked file list, staged changes, latest commit contents and the complete synthetic history you are sharing. A clean working tree does not prove that history is free of secrets. Ignore rules do not remove previously tracked data. If actual credentials enter a commit, stop sharing, notify the owner and promptly revoke or rotate the affected credentials according to policy. History remediation is a separate authorized process taught only at awareness level here.

### 5.2 Optional live SSH track — conditions

This is a conditional learning extension, not an instruction to perform account changes now. Proceed only with explicit permission for the device, account, key handling and network operation. Use an existing approved personal learning account or designated training account, never an employer or customer identity without permission. Confirm whether your organization mandates managed credentials, an approved key type or SSO. If the appropriate SSH client is missing or the policy is unclear, record PENDING. The offline track remains sufficient for the core Git demonstration.

The sequence is:

1. Identify the installed SSH client and current OS/shell. Check whether Git uses the intended SSH client if a later Git operation is authorized; configuration such as `core.sshCommand` or `GIT_SSH_COMMAND` can change it. Do not change configuration just to make the lesson work.
2. Inspect filenames in the approved SSH directory without reading private key contents. Existing key files may already serve important accounts. Do not overwrite, delete or reassign them. If the directory is absent, do not create it until an authorized setup is planned.
3. Decide with the owner whether an existing approved authentication key is suitable. If a new one is necessary, choose a supported algorithm and a unique destination outside all repositories. Ed25519 is a common option supported by GitHub; an older client or enterprise policy may require a different approved choice.
4. Generate only with the approved OS-specific procedure, check the destination is unused and protect the private key with a passphrase where applicable. Never supply a passphrase as a command-line argument. If asked to overwrite a file, cancel immediately. No actual generation is needed for this lesson.
5. Register only the associated public key as an authentication key with the intended authorized account. Navigate through GitHub account settings → SSH and GPG keys → New SSH key (UI wording may change). Verify account and key type, and follow the organization's SSO process if required. Never upload the private key.
6. Independently verify the server host-key trust policy before the connection test. Compare a first-contact fingerprint with the official current fingerprint list. Stop on any unexpected key or prompt.
7. If authorized, perform the SSH connection test in §6. Verify the returned identity and message without exposing personal identifiers. This test does not push repository data or verify write access to any specific repository.
8. Actual repository creation or transfer is not required here. A later live push requires separate authorization and inspection of destination, history, branch and permissions. Do not publish a practice repository merely to prove that Git works.

### 5.3 Safe key filename inspection and generation awareness

Typical user SSH filenames may include `id_ed25519` and `id_ed25519.pub`, but names vary. `.pub` is a convention, not a cryptographic validation of contents. The pair generated by the approved command has the designated private and public outputs. Never use a file just because its name looks familiar.

The following inspection examples list names only. Run them only on an authorized device, not to collect another user's files. Do not share raw results. If `~/.ssh` is a link, managed location or unexpected path, stop and ask the owner before using it.

Bash/zsh (Linux/macOS, if the path exists):

```bash
ls -a "$HOME/.ssh"
```

PowerShell (Windows, if the path exists):

```powershell
Get-ChildItem -Force -Name -LiteralPath (Join-Path $HOME '.ssh')
```

Command Prompt (Windows, awareness only):

```bat
dir /a /b "%USERPROFILE%\.ssh"
```

A missing directory is not proof that no credentials exist; managed keys, hardware tokens, custom paths or agents may be used. Listing names does not validate contents or permissions.

For an authorized future setup, a typical OpenSSH interactive generation command is `ssh-keygen -t ed25519 -C "module18-learning"`. `-t` selects the key type, and `-C` supplies a non-sensitive comment. At the save-path prompt, enter an explicitly verified, unused, private path outside any repository, not the default path blindly. The private path and corresponding `.pub` path must both be unused. Use a secure passphrase at the interactive prompt. If a prompt, option or policy is unfamiliar, cancel and follow the approved platform-specific setup. This is an explanation of the command, not a required exercise. Do not run it during the offline activity.

A public-key fingerprint can be inspected with `ssh-keygen -l -f` followed by the verified public-key path in a real approved setup. `-l` requests fingerprint display and `-f` supplies the file. Do not paste a placeholder literally or inspect another person's key. Key material, passphrase prompts, account names, local paths and credential configuration must not be included in shareable evidence.

### 5.4 What successful GitHub authentication means

GitHub.com provides a restricted service rather than a general login shell. Its documented `ssh -T git@github.com` authentication test can return exit status 1 along with a message indicating successful authentication and no shell access. Do not classify this as failed authentication merely because the status is nonzero. Do not classify arbitrary status 1 as success either: the verified host, expected account and documented success message are all relevant. Status 255 commonly indicates SSH errors, but inspect the specific error rather than inferring the cause from the number alone.

A successful SSH test does not establish that a particular remote URL points to the intended repository, that the account has access to it, or that a push is authorized. The live track should be marked separately from the local simulation; no actual SSH test is expected for core module completion.

## 6. Tools, commands and platform-specific verification

### 6.1 Required tools and operating conditions

| Track | Requirements | Restrictions |
|---|---|---|
| Core offline | Approved Git, recent enough to support `--initial-branch` (Git 2.28+), editor, shell, private filesystem location | No internet, account or SSH client required |
| Optional execution of supplied program | Existing verified Python interpreter | No external dependencies; no new Python installation for this lesson |
| Optional live SSH | Existing approved OpenSSH-compatible client, authorized account and network, approved key handling | No new account, key or machine-wide configuration unless separately approved |
| Restricted access | Paper or text editor and supplied states | Conceptual reasoning only; actual remote workflow remains pending |

Use the same filesystem environment for every local Git command. Windows Git, WSL and Linux tools may resolve paths and permissions differently. Do not mix them within one exercise. Use a directory with sufficient storage for two working repositories and a bare repository, and check the actual available space; no fixed hardware requirement is imposed. Do not install tools or change permissions merely to complete a check.

### 6.2 Shell inspection and navigation

The Git subcommands in this lesson use the same argument syntax in Bash, zsh, PowerShell and Command Prompt when the compatible native Git executable is available. Shell navigation and exit status syntax differ. Use one shell track consistently.

| Action | Bash/zsh | PowerShell | Command Prompt |
|---|---|---|---|
| Identify current location | `pwd` | `Get-Location` | `cd` |
| List directory entries | `ls -a` | `Get-ChildItem -Force` | `dir /a` |
| Discover Git | `command -v git` | `Get-Command git -All` | `where git` |
| Discover SSH, optional only | `command -v ssh` | `Get-Command ssh -All` | `where ssh` |
| Enter an existing child directory | `cd ./writer` | `Set-Location -LiteralPath .\writer` | `cd writer` |
| Move to parent | `cd ..` | `Set-Location ..` | `cd ..` |
| Inspect last Git exit status immediately | `echo $?` | `$LASTEXITCODE` | `echo %ERRORLEVEL%` |

`cd` and `Set-Location` change shell cwd, not the selected editor folder. Check the location after every move. In Command Prompt use an already verified location on the same drive; drive changes may require `cd /d` with the actual approved path. The exit-status examples apply to separate interactive commands immediately following Git or SSH, not to arbitrary combined command blocks. In PowerShell `$LASTEXITCODE` reports the last relevant native executable's code; a shell command's own success indication is different. Do not substitute an old value if a command could not launch.

Check `git --version` after verifying its executable. `ssh -V` is optional, reports the SSH client version (often on stderr), and does not contact a server. If a lookup returns an unexpected alias, function, wrapper, executable or managed tool, stop and verify before proceeding. Do not assume a discovered program is approved.

### 6.3 Git inspection reference

Run these commands in the intended working repository unless the explanation specifies otherwise. They are inspection commands in the normal configured lab; they do not request a branch update. Some commands can refresh internal bookkeeping. Outputs may contain private paths, identities or historical content; keep them local and use redacted summaries.

| Command | Meaning, prerequisites and expected result |
|---|---|
| `git rev-parse --show-toplevel` | Reports the ordinary working-tree root; before initialization a fresh non-repository directory normally produces an error. Do not interpret every error as permission to initialize. |
| `git rev-parse --is-bare-repository` | Reports `true` for the intended bare repository, `false` for an ordinary repository. Requires a repository context. |
| `git branch --show-current` | Reports the current branch name; blank is possible for detached HEAD. In this lab it must be `main`. |
| `git status --short` | Compact working-tree/index state; empty output in the clean synthetic case. |
| `git remote -v` | Lists configured remotes and their fetch/push locations, if any. It is not a connectivity test. |
| `git remote get-url --all origin` | Lists effective fetch URLs for the named remote, including applicable rewriting. |
| `git remote get-url --push --all origin` | Lists effective push URLs for the named remote. Stop if unexpected or multiple destinations appear in this lesson. |
| `git branch -vv` | Shows local branches, tip information and configured upstream information when available. `-vv` requests more verbose details. |
| `git branch -r` | Lists locally stored remote-tracking branches; no live network query. |
| `git rev-parse HEAD` | Resolves current committed tip to an object identifier. Requires an existing commit. |
| `git rev-parse origin/main` | Resolves a local remote-tracking ref in the lab; fails if the ref does not exist. |
| `git log -1 --oneline` | Displays one recent commit with abbreviated ID and subject. |
| `git log --oneline main` | Displays abbreviated history reachable from local `main` in the synthetic repository. |
| `git log --oneline main..origin/main` | Shows commits reachable from `origin/main` but not from `main`, under the normal branch/ref assumptions. The two-dot expression is a revision range, not a filesystem path. |
| `git show HEAD:README.md` | Displays committed README content at HEAD, not necessarily current working content. |
| `git show origin/main:README.md` | Displays README content at the locally known remote-tracking tip, after it exists. |
| `git ls-files` | Lists tracked index paths in this ordinary lab repository. |
| `git diff` | Compares tracked working changes to the index by default. |
| `git diff --staged` | Compares the index to HEAD (or an empty baseline before the first commit). |

If the configured remote is missing, inspect the actual repository and configuration rather than adding another remote immediately. If a command references a missing commit or branch, inspect available refs; do not reset or overwrite anything. Review content before sharing even abbreviated logs.

### 6.4 Local operations that create or modify repository state

| Command | Syntax and effect | Verification and safety |
|---|---|---|
| `git init --initial-branch=main` | Creates repository metadata in the current ordinary directory, selecting `main` initially. | Check new approved empty root before init; verify root and branch after. |
| `git init --bare --initial-branch=main ../shared.git` | Creates a new bare repository at a sibling path; `--bare` omits ordinary working checkout. | Confirm exact new destination, no existing directory or symlink, and matching branch intent. Verify bare status with `git -C ../shared.git rev-parse --is-bare-repository`. |
| `git remote add origin ../shared.git` | Records a named remote and normal fetch mapping in local Git configuration. | Verify no existing `origin`; inspect both effective URLs after addition. Do not replace an existing remote. |
| `git push -u origin main` | Requests transfer of needed committed data and update of remote `main`; `-u` sets upstream association on successful/up-to-date branch. | Review reachable history, check destination, branch and authority before pushing. Verify remote tip, exit status and upstream. |
| `git clone ../shared.git ../reader` | Creates an ordinary repository at a new sibling destination and checks out default branch in this lab. | Check source and unused destination. Inspect clone root, branch, origin, upstream and commit. Do not clone unknown sources or into existing work. |
| `git fetch origin` | Retrieves repository data and updates ordinary configured remote-tracking references. | Verify effective fetch URL. Inspect tracking tip and separately check local HEAD and working files. |
| `git pull --ff-only origin main` | Fetches from named source branch and integrates only when permitted by fast-forward-only behavior. | Optional, only clean disposable clone with expected linear ancestry and no unique changes. Stop on conflicts or divergence; verify HEAD and files. |

For local inspection of the bare repository, `git -C ../shared.git rev-parse refs/heads/main` resolves the bare repository's branch after the first accepted push. `-C` tells Git to operate from the supplied directory without changing your shell's cwd. This is possible because the simulation's repository is a local filesystem directory; it is not a command for inspecting the internals of a hosted GitHub server.

Use explicit named paths and branch names. Do not run `git push` on real work to test connectivity; the command can disclose entire reachable history and modify a shared branch. Do not run `git pull` merely to inspect what a remote contains, since it can change the checkout. A failed command can leave partial state (for example, fetched refs, a partially created directory, or transferred objects). Inspect actual state before attempting any retry.

### 6.5 Optional live SSH command reference

These commands are documentation-based examples for a separately authorized setup; they are not part of the local simulation. Inspect your approved client version first. No credential generation, agent modification or network connection is required in the core track.

| Operation | Command or procedure | Safety and interpretation |
|---|---|---|
| Client version | `ssh -V` | Local inspection; does not prove Git uses this same SSH client. |
| Inspect existing key filenames | OS-specific listing from §5.3 | No private key contents; do not publish names or paths. |
| Generate approved new key | Interactive `ssh-keygen -t ed25519 -C "module18-learning"` | Only if authorized and needed; unique verified destination outside repositories; use passphrase prompt; cancel overwrite. |
| Inspect a public-key fingerprint | `ssh-keygen -l -f` followed by the verified public file path | Verify exact path and approved key; compare only intended fingerprints. |
| Inspect available agent identities | `ssh-add -l` | If an approved agent is already available; shows fingerprint/identity information, not private material. Missing agent or no identities is not proof that no key files exist. |
| Load approved identity | `ssh-add` followed by the verified private-key path | Optional only in approved existing agent; adds signing access to agent. Never expose key or passphrase. Do not execute in shared or unknown sessions. |
| Test authenticated connection | `ssh -T git@github.com` | Network access and host-trust effects possible; only after separate authorization and host verification. `-T` disables pseudo-terminal allocation. GitHub's documented success/no-shell message may have status 1. |

The SSH test may create a trusted-host entry if you explicitly accept a verified first-contact key; an approved agent or keychain may prompt for a passphrase. Do not accept unexpected prompts or change security policy. For an account with multiple keys, selection can depend on SSH configuration and agent identities. Ask the owner how to select the correct key safely rather than trial-and-error against a live service. Avoid verbose diagnostic output in shared records; it can reveal usernames, hosts, key paths and configuration. Do not use `ssh-keyscan` output alone as proof of a host's identity.

## 7. Guided practical activity — exchange commits using a local bare repository

### 7.1 Objectives and setup contract

**Goal:** demonstrate an actual local Git push, clone and fetch, verify their effects on objects, refs and working files, and explain the difference from live SSH authentication. Optional fast-forward integration is provided only for the verified clean clone.

**Resources:** approved existing Git 2.28+, a plain-text editor or trusted VS Code, a private authorized local directory, and optionally an existing verified Python interpreter. No real SSH key, GitHub account, network connection, system configuration change or package installation is necessary. Do not use a synced/shared directory, existing project, production server or another person's account. Use synthetic identity only.

**Stop conditions:** unexpected Git root, an existing destination, path link/junction, unapproved tool/configuration, unexpected remote URL, real credential, unreviewed history, policy prompt or insufficient space. Do not proceed to writes when any condition is unresolved. No force push, destructive reset or cleanup command is part of the activity.

Use the file manager to create a fresh `module18-lesson11-guided` parent in your private learning workspace. Create only the empty `writer` directory inside it initially. Leave `shared.git` and `reader` nonexistent until their designated creation steps. Verify the parent and writer are not inside any existing repository. Do not place the module's actual educational files inside this exercise. The original curriculum structure remains unchanged.

```text
module18-lesson11-guided/       # newly created private practice parent
└── writer/                   # initially empty
```

Later state (EXPECTED):

```text
module18-lesson11-guided/
├── writer/                   # first ordinary working repository
│   ├── hello.py
│   ├── README.md
│   ├── .gitignore
│   ├── local-note.txt        # deliberately untracked synthetic note
│   └── .git/
├── shared.git/               # bare repository, created by Git
│   ├── HEAD
│   ├── config
│   ├── objects/
│   └── refs/
└── reader/                   # second ordinary working repository, created by clone
    ├── hello.py
    ├── README.md
    ├── .gitignore
    └── .git/
```

Keep private notes/evidence outside the two repositories. The exact metadata layout can vary. The synthetic note is not expected in the clone because it is never staged or committed.

### 7.2 Step 1 — verify the tool and new locations

Use one shell from §6.2. Enter the authorized practice parent and inspect its contents. Verify the Git executable and version. In the parent, and again in `writer`, run `git rev-parse --show-toplevel`. In the intended new non-repository directories, EXPECTED: nonzero exit status and a not-a-repository error. If a parent root is reported or the error indicates another issue, stop. Do not initialize inside existing history.

The following Git command blocks are shared across the supported shells. Run one line at a time; inspect output and status before advancing. In this lab no unusual `GIT_*` environment overrides, URL rewrites, hooks or configuration that redirect activity are intended. If your environment is managed or has unknown overrides, use an approved clean practice environment or ask the owner. Do not circumvent existing policies, disable hooks or modify global configuration.

In the verified empty `writer` folder:

```bash
git init --initial-branch=main
git rev-parse --show-toplevel
git rev-parse --is-bare-repository
git branch --show-current
git remote -v
```

EXPECTED: correct writer root, `false`, branch `main`, no remotes. Initial branch has no commit yet. If any result differs, do not continue with staging or remote operations. Set synthetic identity in this repository only:

```bash
git config --local user.name "Module18 Learner"
git config --local user.email "learner@example.invalid"
git config --local --get user.name
git config --local --get user.email
```

The reserved `.invalid` domain is used only for the fictional local identity. This is metadata, not authentication. Do not use it for actual publication or work attribution. If a commit policy requires another identity or signing, stop and follow approved guidance rather than bypassing it.

### 7.3 Step 2 — create and inspect the first snapshot

Use the editor in `writer` to create the following three files. Save exactly the supplied content. Do not overwrite existing files. No independent coding is needed.

`hello.py` (SUPPLIED):

```python
print("Hello, Module 18!")
```

`README.md` (SUPPLIED):

```markdown
# Module 18 local remote demonstration

Purpose: practice

This synthetic project contains a dependency-free provided program.
```

`.gitignore` (SUPPLIED):

```gitignore
.venv/
__pycache__/
*.pyc
.env
.env.*
!.env.example
```

The ignore rules exclude typical generated state and eligible untracked local environment files; they do not provide encryption or remove secrets already in history. This lesson does not create any real `.env` file. Lesson 12 covers ignore rules and credential incidents in detail.

Inspect all three saved files and the current repository root. Then:

```bash
git status --short
git add -- hello.py README.md .gitignore
git diff --staged
git status --short
```

Expected state before staging: three untracked paths. After staging: three added paths in the index. `--` separates options from path arguments; naming the intended files reduces the chance of accidentally staging other data. Review the entire staged diff and stop if unexpected content appears. Then:

```bash
git commit -m "Add local remote starter"
git log -1 --oneline
git rev-parse HEAD
git ls-files
git status --short
```

Record the full actual commit ID privately as **A**. Verify that exactly the three supplied paths are tracked and the ordinary working tree is clean. A commit ID is machine- and metadata-dependent; do not expect the letter A or a fixed hexadecimal string. If the commit fails, inspect the reason and respect local policy.

Optionally run `hello.py` using your verified interpreter from Lesson 05 or 06. Expected stdout is `Hello, Module 18!`, stderr empty and status 0. No Python run is required to establish the Git state. Do not execute code copied from a remote merely because clone succeeded.

### 7.4 Step 3 — create the bare local destination

Remain in `writer`; verify cwd and root again. Inspect its private parent via your file manager; `shared.git` and `reader` must not exist. Confirm the parent is authorized and not a linked location. The `../` prefix refers to the parent of `writer`. Use the following command only when that exact sibling destination is new.

```bash
git init --bare --initial-branch=main ../shared.git
git -C ../shared.git rev-parse --is-bare-repository
```

EXPECTED: successful creation; bare check `true`. The bare repository has no commit yet. No GitHub service, SSH, network connection or interactive server is involved. No ordinary `README.md` checkout is expected in the bare root; its committed content will be stored in Git objects after push.

Add the local remote:

```bash
git remote -v
git remote add origin ../shared.git
git remote -v
git remote get-url --all origin
git remote get-url --push --all origin
```

Before addition there must be no remote. After addition both effective destinations must be the intended single local sibling path. A rewritten URL, additional destination or unknown setting is a stop condition. The remote exists now as local configuration, but no commits have been sent yet.

### 7.5 Step 4 — push commit A and verify the bare branch

Before pushing, review the entire one-commit synthetic history using `git log --oneline main`, `git show HEAD` and `git ls-files`; confirm that it contains only the approved three files. Check root, branch `main`, remote fetch/push URLs and current status. No credential or real data is allowed. `git show HEAD` displays the commit and its patch; inspect before sending, do not share raw output.

When these checks pass:

```bash
git push -u origin main
```

Capture the exit status immediately using the shell-specific method in §6.2. EXPECTED: status 0 and a successful new-branch update. Output formatting varies. Now verify:

```bash
git -C ../shared.git rev-parse refs/heads/main
git rev-parse HEAD
git rev-parse origin/main
git branch -vv
```

EXPECTED: the first three IDs are A; upstream is `origin/main`. The destination branch now names A. The local origin tracking ref is updated in the ordinary configured workflow. Do not claim success if the remote branch has not been checked. A local bare directory is not a backup independent of the machine or disk.

### 7.6 Step 5 — clone the shared history as a second local developer

Remain in `writer`, check sibling `reader` is still nonexistent and the source is the verified `shared.git`. Clone the explicit local path, not a web URL:

```bash
git clone ../shared.git ../reader
```

Verify the result without changing cwd, using Git's `-C` option:

```bash
git -C ../reader rev-parse --show-toplevel
git -C ../reader branch --show-current
git -C ../reader remote -v
git -C ../reader remote get-url --all origin
git -C ../reader remote get-url --push --all origin
git -C ../reader rev-parse HEAD
git -C ../reader rev-parse origin/main
git -C ../reader ls-files
git -C ../reader status --short
```

EXPECTED: root is `reader`; checked-out branch `main`; the effective origin resolves to the same bare directory (Git may store an absolute path); HEAD and origin/main both A; the three tracked paths exist; status clean. Inspect the reader's saved README using the file manager/editor: `Purpose: practice`.

Ordinary local cloning can optimize object storage through hardlinks or copying. This does not invalidate the exercise's state demonstration, but it does mean a local clone is not necessarily an independently stored backup and does not demonstrate network transport. Git manages the objects; never edit them manually.

### 7.7 Step 6 — create and push commit B

Remain in `writer`. Verify cwd and repository root, branch and remote destinations. Edit only the existing synthetic README line `Purpose: practice` to `Purpose: experiment`, save it, and create a new `local-note.txt` containing `Synthetic untracked note` using the editor. Do not stage the note. It is a marker to demonstrate that an untracked file is not included in the branch push.

```bash
git status --short
git diff -- README.md
git add -- README.md
git diff --staged -- README.md
git diff --staged
git status --short
```

EXPECTED: the README edit is staged; the new note remains untracked. Review the complete staged diff and commit only the approved edit:

```bash
git commit -m "Update demonstration purpose"
git rev-parse HEAD
git log --oneline main
git ls-files
git status --short
```

Record full actual ID as **B**. It must differ from A; in this lab its parent is A. Inspect `git show HEAD` and the known original commit, ensuring all reachable history is synthetic. Verify the effective push destination again. Push the committed branch:

```bash
git push origin main
```

Capture status immediately. Verify `git -C ../shared.git rev-parse refs/heads/main` equals B. Verify `git -C ../reader rev-parse HEAD` and `git -C ../reader rev-parse origin/main` still equal A. Check that the writer's note remains untracked and present and the reader has no such file. A push transfers the committed history, not arbitrary working files. Never put a real secret into an untracked note to test this distinction.

### 7.8 Step 7 — fetch B without updating the reader's checkout

The following actions operate in `reader` while your shell remains in `writer`. Confirm reader root, clean status, branch `main`, effective fetch destination and upstream first. Record reader HEAD, origin/main and working README before fetch. Both IDs should be A and the README should still say `Purpose: practice`.

```bash
git -C ../reader fetch origin
```

Capture the immediate exit status. EXPECTED: success, with a tracking update from A to B. Then inspect:

```bash
git -C ../reader rev-parse HEAD
git -C ../reader rev-parse origin/main
git -C ../reader branch -vv
git -C ../reader log --oneline main..origin/main
git -C ../reader show HEAD:README.md
git -C ../reader show origin/main:README.md
git -C ../reader status --short
```

EXPECTED: HEAD = A; origin/main = B; the range lists commit B; the committed README at HEAD says `practice`, the README at origin/main says `experiment`. The working README in the editor/file manager remains `practice`; ordinary short status is clean. Fetch has changed the local repository's available history, not integrated B into the checked-out branch. Verify the working file directly; `git show` displays repository objects, not disk content.

**Core milestone:** You have demonstrated a local push, clone, and fetch with independently observed ref and file states. You may stop the practical activity here and keep the optional fast-forward exercise for later. Record any unmet check as PENDING or REMEDIATE rather than altering the evidence.

### 7.9 Step 8 — optional fast-forward update of the reader

This operation changes the reader's branch, index and working files. Perform it only if you explicitly intend the synthetic checkout to advance from A to B; reader is clean, has no unique or valuable files (including ignored or untracked files), and the verified upstream points to the same known local bare repository. Inspect `git -C ../reader status --short --untracked-files=all --ignored` and the actual directory. A clean ordinary status alone is insufficient. Do not perform this on real work.

Verify A is an ancestor of B with the read-only ancestry test:

```bash
git -C ../reader merge-base --is-ancestor main origin/main
```

`--is-ancestor` tests reachability in commit history. Expected status 0, usually no stdout. Status 1 means the relationship is not established; other nonzero values can indicate errors. Stop on any unexpected result. It does not check worktree safety or predict every possible pull result.

If all safety conditions pass:

```bash
git -C ../reader pull --ff-only origin main
```

Capture status immediately. Verify:

```bash
git -C ../reader rev-parse HEAD
git -C ../reader rev-parse origin/main
git -C ../reader show HEAD:README.md
git -C ../reader status --short
```

EXPECTED: both references B, README now `Purpose: experiment`, clean intended working tree. Verify actual saved file. The update is linear; no new merge commit is needed. If rejected, stop and inspect; do not force, discard changes or run another pull blindly. A failed pull can already have fetched changes; preserve actual state.

### 7.10 Expected state and evidence table

| Stage | Writer main | Bare main | Reader HEAD | Reader origin/main | Reader working README |
|---|---|---|---|---|---|
| First commit | A | Not created | Not created | Not created | Not created |
| Bare init | A | Unborn | Not created | Not created | Not created |
| First push | A | A | Not created | Not created | Not created |
| Clone | A | A | A | A | practice |
| Second local commit, before push | B | A | A | A | practice |
| Second push | B | B | A | A | practice |
| Reader fetch | B | B | A | B | practice |
| Optional fast-forward pull | B | B | B | B | experiment |

All entries above are EXPECTED. Record actual IDs and observations separately. The letters A and B are symbolic labels for the actual commits. An unchanged reader before fetch is an important expected result, not a defect.

| Evidence item | What to record privately | Interpretation |
|---|---|---|
| Scope | Authorized new root, Git version, OS, shell | Test context established |
| Repository type | writer/reader false; shared true | Ordinary and bare layouts differ |
| Remote | Both effective URLs resolve to same approved local path | Intended destination, not an SSH test |
| First push | Status, A, bare branch tip | A accepted by local destination |
| Clone | Root, A, files, branch | New local working repository |
| Second push | Status, B, bare tip | B accepted; note not included |
| Fetch | HEAD A, tracking B, working file still A | Retrieval without integration |
| Optional pull | Status, HEAD B and working file B | Fast-forward update within this fixture |
| SSH concepts | Your diagram and reasoned response to host mismatch | Conceptual understanding only |
| Live track | PENDING or separately authorized actual redacted result | Not inferred from local Git |

Retain sanitized evidence, not full paths or machine-wide configuration dumps. Do not record actual private keys, tokens or passphrases. Record unexpected results with their real status and a safe next action. If an actual credential or unauthorized change is encountered, stop, notify the owner, and follow the authorized incident procedure.

### 7.11 Cleanup and access alternatives

The exercise directories are deliberately isolated. Keep them for review if permitted. When finished, close editor/terminal contexts pointing into them. No destructive deletion command is required. If cleanup is authorized and desired, verify the exact disposable parent, preserve required evidence and confirm it contains only synthetic disposable files before using the OS file manager's approved deletion procedure. Do not delete `.git` inside real work or remove SSH configuration, keys or agents as part of cleanup. If space or permissions prevent this, ask the owner.

If Git is unavailable or local transport is restricted, draw the state table and solve the paper exercise. Mark push/clone/fetch demonstrations PENDING. If SSH is unavailable, core local completion remains possible; actual SSH authentication is not an obligatory learner gate. If GitHub access is unavailable or not authorized, do not create an account or weaken network controls. Record the conceptual result and the separate live-test limitation.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Real engineering contexts

| Discipline | Example | Why the distinction matters |
|---|---|---|
| Software engineering | Two developers exchange a reviewed application revision | Fetch allows inspection before integration; branch policies govern writes |
| Data engineering | Share a pipeline definition without local datasets | The source revision travels through Git, not necessarily the dataset or runtime state |
| DevOps | An authorized change to a deployment configuration enters a shared branch | A Git push is not proof of a successful deployment; deployment systems and policy are separate |
| Backend engineering | A team shares an API service's dependency declarations | Other engineers must reconstruct the environment; cloning does not recreate a venv automatically |
| ML engineering | Share training source and experiment documentation | A commit ID supports provenance but does not identify all model, data or hardware inputs |
| MLOps and AI engineering | Collaborators review evaluation code in a private repository | Account authentication, repository authorization and model evaluation are distinct evidence layers |

These are awareness-level examples. CI/CD, model artifact registries, distributed deployment and service credential management are subsequent topics. Do not put production datasets, model credentials or large generated artifacts into Git merely because a remote is available.

### 8.2 Engineering trade-offs

| Choice | Advantage | Cost or limitation | Appropriate decision at this stage |
|---|---|---|---|
| Local-only Git | Works offline; no hosting credentials | Collaboration and independent backup need separate arrangements | Master local state before networking |
| Local bare simulation | Low-risk practice of ref exchange | No real SSH, hosted policy or network behavior | Default practical track |
| Hosted repository | Collaboration and shared access controls | Network, account, authorization and confidentiality risks | Use only when separately authorized |
| SSH authentication | Key-based proof; no password sent for this mechanism | Key lifecycle, host verification and client/agent configuration | Learn concepts; use approved setup only |
| HTTPS transport | Familiar URL and TLS protection; credential helpers may simplify access | Credential and certificate trust management still required | Understand as alternative; do not configure tokens here |
| Passphrase-protected key | Reduces risk from theft of a stored key | Unlocking adds friction; agent access remains sensitive | Prefer approved passphrase/key protection |
| Fetch before integration | Separates retrieval and deliberate review | Requires reasoning about multiple refs and local state | Inspect first; integrate only when authorized |
| Small explicit commits | Easier review and attribution of intended changes | More deliberate staging and documentation | Prefer reviewed changes over bulk uploads |
| Public repository | Easy sharing and discovery | Public disclosure and persistent copies | Never required for this lesson |

A private repository is an access-controlled location, not a secret vault. Access policies, external copies and account compromise remain relevant. Local clones and a bare repository on the same drive are not an independent backup strategy. An upstream branch setting does not enforce access policy. A successful transfer does not prove semantic correctness, reproducibility or absence of confidential data.

### 8.3 Practical engineering checklist before transfer

1. Verify the device, repository root and intended branch.
2. Verify the full effective fetch and push destinations; do not trust a remote name alone.
3. Check the exact operation and authorization. For network operations, confirm expected server identity and account separately.
4. Review the committed content and history that will be shared, not merely the latest working directory.
5. Keep unique work protected; use inspection before integrating. Avoid destructive commands and stop on policy failures.
6. Capture the actual result and verify the relevant branch tip. Record uncertainty instead of claiming all security or compatibility properties.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic method

Identify the layer that failed: shell/tool discovery → directory/repository context → remote configuration → filesystem or network connection → server identity → user authentication → repository authorization → reference/history update → local integration. Not every operation uses every layer. The local simulation does not use the network or SSH layers.

```text
Observed failure
  |
  +-- Is the approved Git executable available?
  |      no -> record tool blocker, use approved installation guidance only
  |
  +-- Is the intended repository root and branch verified?
  |      no -> stop writes; correct context without altering unrelated repositories
  |
  +-- Is the effective destination correct and authorized?
  |      no -> stop transfer; ask owner to reconcile configuration
  |
  +-- Local path or network URL?
  |      local -> inspect exact directory, repository type, permissions
  |      network -> authorized network checks, host identity, authentication
  |
  +-- Does repository/branch policy permit requested operation?
  |      no/unknown -> stop; seek authorized workflow
  |
  +-- Is history update or integration compatible with intended state?
         no/unknown -> preserve changes; inspect refs; no force/discard
```

Record the actual error and command context before remediation. Prefer one small authorized change followed by a relevant verification; do not blindly repeat a failed write command. Never paste raw credential-bearing output into an AI assistant, issue tracker or shared documentation.

### 9.2 Common problems and safe next actions

| Symptom (illustrative) | Possible explanations | Smallest safe diagnostic or response |
|---|---|---|
| Git command unavailable | Missing executable, PATH mismatch, wrapper not approved | Check shell lookup/version; use approved setup or mark pending |
| Not a Git repository | Wrong cwd, missing repository, invalid override | Check location and root; distinguish expected pre-init error from an existing-project problem |
| `remote origin already exists` | Reused repo, previous run, wrong root | Inspect existing remote and effective URLs; use a new disposable directory instead of replacing it |
| Local path not found | Relative path resolved from different location, missing sibling | Check root and actual private parent; do not create random replacement directories |
| Repository access denied locally | Filesystem permissions, ownership, environment restriction | Ask owner; do not run as administrator or recursively change permissions |
| `src refspec main does not match any` | Unborn branch, different branch name, missing commit | Inspect `git branch --show-current` and log; establish intended committed branch only in the lab |
| Clone warns about remote HEAD | Default branch not pointing to an existing branch | Inspect bare HEAD/branch policy via owner; do not alter an unknown repository |
| Reader remains at A after writer push | No fetch/integration yet | This is expected. Compare reader HEAD and origin/main before any update |
| Reader still has old README after fetch | Fetch did not integrate new tip | Compare HEAD, origin/main and actual file; use optional update only under §7.9 safeguards |
| Push rejected as non-fast-forward | Destination has commits not contained in proposed history | Preserve local work, inspect/fetch authorized destination, ask owner for integration procedure; never force-push |
| SSH host verification failure | Host rotation, wrong server/configuration, interception | Stop and verify against independent official/organizational policy; do not remove records blindly |
| `Permission denied (publickey)` | Wrong accepted identity, unregistered key, missing agent, policy restriction | Confirm intended SSH client/account/key registration with owner; do not share private keys or disable checks |
| SSH authenticates but repository operation fails | Incorrect repository path, insufficient access, SSO or branch rule | Verify repository identity and access; follow owner-approved procedure |
| SSH test returns status 1 | Could be documented GitHub no-shell success or another failure | Check verified host, expected identity and explicit message; status alone is insufficient |
| Timeout or DNS failure | Network restriction, incorrect host, unavailable service | Record error; ask authorized network owner. No firewall, proxy or DNS bypass |
| GitHub key prompt asks to overwrite an existing file | Destination already exists or is misselected | Cancel. Preserve existing key; ask owner for unique approved path |
| Credential appears in a commit or remote URL | Accidental inclusion or insecure configuration | Stop sharing; notify owner, revoke/rotate affected credential promptly, coordinate remediation; do not publish logs |

### 9.3 Worked troubleshooting cases

**Case A — stale tracking reference (ILLUSTRATIVE).** Writer's push reports success. Reader's `git branch -vv` looks current because both its local `main` and last observed `origin/main` are A. This does not establish that the destination is at A. Verify authorized destination and fetch; then compare the refs. Do not change the reader's working file simply to make it look like B.

**Case B — authenticated but not authorized (ILLUSTRATIVE).** The expected account is successfully authenticated to the verified GitHub host, but its repository push is rejected. The evidence establishes the connection identity only; the rejection may relate to repository access, branch policy, SSO or history. Verify the authorized repository and owner policy. Creating another key or disabling host verification does not solve a repository authorization problem by itself.

**Case C — changed host key (ILLUSTRATIVE).** A previously trusted host now presents a different key. The actual cause is unknown. Stop connecting, verify the host and fingerprint through the official independent source and owner, and follow the approved rotation procedure only when confirmed. Do not accept the new key because the hostname looks familiar.

## 10. Independent practice and evidence collection

### 10.1 Fresh local repository exercise

Use a separate new private parent named `module18-lesson11-independent`. Do not reuse the guided `.git` directories, configuration, objects, keys or evidence. Create a new ordinary `writer` and plan new `shared.git` and `reader` sibling destinations. The same safe shell and authorization checks apply. Reuse only the supplied harmless fixture text.

Before consulting the guided activity, complete this plan in your own words:

1. Select a private directory, check the actual tool and verify no enclosing repository. Explain why the bare destination and clone must not already exist.
2. Create a reviewed initial commit from the supplied files using a synthetic local identity. Predict the initial remote listing.
3. Create a new bare repository and configure a local remote. Verify effective fetch and push destinations before transfer. Record why `origin` alone is insufficient evidence.
4. Push the initial branch and verify its full tip in both repositories. Clone into a fresh ordinary reader and compare actual HEAD, tracking ref, branch and tracked paths.
5. Change only the synthetic README purpose to `Purpose: independent review` in writer. Create a separate harmless untracked note. Predict tracked and untracked state before staging, after commit and after push; review explicit staged paths and history.
6. Verify reader still has the earlier commit and file; fetch the new commit and compare the three states (local tip, tracking tip, actual file). Do not integrate until you can explain the observations.
7. Optional: if the reader satisfies all safety checks in §7.9, perform the fast-forward update and compare the result. Otherwise stop after fetch and explain the limitation.
8. Draw the SSH connection model, identify which key each side controls, and explain the difference between the completed local exercise and live GitHub authentication.

Do not create real credentials or network remotes for independent practice. If tool access is unavailable, record the predicted state table and mark actual execution PENDING. Paper reasoning does not substitute for a live local demonstration when determining practical mastery.

### 10.2 Decision exercise — choose the correct operation

For each scenario identify the desired state transition, operation, prerequisites and verification. Do not execute these scenarios against real repositories.

| Scenario | Your decision and rationale |
|---|---|
| Start from an authorized known repository with no local checkout | |
| Inspect a new shared revision without changing the checked-out branch | |
| Advance a verified clean disposable branch to its known linear descendant | |
| Share one reviewed local commit with an authorized local bare destination | |
| A branch update is rejected because both histories changed | |
| A previously trusted host presents an unexpected key | |
| A real private key was mistakenly committed | |

Suggested reasoning after attempting: clone for the new checkout; fetch for inspection; optional fast-forward-only integration after verifying ancestry and no unique work; push after destination and history review; preserve state and seek owner-approved integration for divergence; stop on unexpected host key; stop sharing and notify/revoke/rotate under the incident process for credential exposure. None of the last three cases justifies forcing a change or weakening security.

### 10.3 Evidence template

| Field | Your record |
|---|---|
| Date, OS, shell and Git version | |
| Approved practice scope and tool identity | |
| Ordinary and bare repository identities (redacted paths) | |
| Expected versus actual effective destinations | |
| Commit A and commit B identifiers (synthetic history only) | |
| Before/after push, clone and fetch state table | |
| Actual reader file content before/after fetch | |
| Untracked note evidence | |
| Optional fast-forward result or reason not performed | |
| SSH server/user/authorization diagram | |
| Live SSH status (not performed unless separately authorized) | |
| Evidence labels, failures and safe next steps | |

Record exact results privately, including relevant exit statuses. A redacted summary is sufficient for sharing. If a check fails, record what happened, explain the smallest safe investigation and retry only within the authorized scope. Never fabricate a successful transfer or authentication message.

## 11. Knowledge assessment — 24 questions

### 11.1 Questions

1. How does Git differ from GitHub? Can a Git commit exist without any network service?
2. What makes another repository a remote, and must it be on another computer?
3. What is the difference between an ordinary and a bare repository? Does the `.git` suffix establish repository type?
4. What does `origin` identify, and does `git remote add` transfer commits?
5. Why inspect both effective fetch and push URLs before a transfer?
6. What information is represented by `main` and `origin/main` in a normal clone?
7. What happens to local references and working files when a new ordinary clone is created from a valid nonempty repository?
8. How do fetch and pull differ?
9. Which objects and reference updates are involved when a new child commit is pushed?
10. If a file has never been committed and remains untracked, does a normal branch push upload it? What if sensitive content was committed earlier?
11. Why might a destination reject a normal push when two histories have diverged?
12. What does `-u` do in `git push -u origin main`? Does it establish automatic synchronization?
13. After B is pushed by writer but reader has not fetched, what are reader HEAD and origin/main in the guided exercise?
14. After reader fetches B, what are reader HEAD, origin/main and working README in the guided exercise?
15. When is the optional `git pull --ff-only origin main` exercise appropriate, and what does it not guarantee?
16. What are the separate roles of SSH transport encryption, server host verification, user authentication and repository authorization?
17. Which user key is registered with an authorized GitHub account, and which must remain protected?
18. What is a host-key fingerprint? Why is a user's public-key fingerprint not sufficient to verify a server?
19. What is the role of a private-key passphrase and an SSH agent? Does an agent grant repository write access?
20. What should you do if a first-contact fingerprint differs from the official expected value, or a trusted host's key unexpectedly changes?
21. Why can GitHub's SSH authentication test return status 1 even after a successful authentication? How should you interpret that status?
22. If SSH authenticates successfully but a push is rejected, what separate checks are required?
23. Does the local bare simulation prove that GitHub, network SSH, SSO or protected branches work? What does it actually demonstrate?
24. What is the safe response when an existing private key might be overwritten or real credential material enters repository history?

### 11.2 Answer key

1. Git manages versioned objects, refs and repository exchange; GitHub hosts repositories and collaboration/access services. Local Git commits need neither network nor GitHub.
2. It is another repository referred to by the current repository or command. It may be another local directory.
3. An ordinary repository has a normal working checkout and metadata; a bare repository normally stores metadata at its root without a checked-out working tree. The suffix is conventional; inspect repository type.
4. A local alias for configured access details. Adding it changes configuration, not the remote branch or object history.
5. Fetch and push may differ or be rewritten; the alias is not proof of intended destination or authority.
6. `main` is a local branch ref; `origin/main` is the local recorded remote-tracking ref, possibly stale.
7. Git creates a new directory/repository, retrieves data and ordinarily checks out the source default branch and configures tracking; it does not grant push permission.
8. Fetch retrieves data and normally updates tracking refs without integrating into the current branch. Pull fetches and then integrates according to options/configuration.
9. The client supplies required objects and requests an update to the destination ref. The destination must accept the requested update; verify it independently.
10. The untracked file is not part of the pushed commit history. Previously committed content may still be reachable even after later deletion; stop sharing and handle real exposure properly.
11. A proposed branch tip may not contain the destination tip as an ancestor. Policy may reject this non-fast-forward update; preserve work and ask for approved integration guidance, not force-push.
12. It sets the upstream association for the successfully pushed/up-to-date branch. Synchronization still requires operations.
13. Both remain A in the specified exercise, because no reader retrieval has occurred.
14. HEAD remains A; origin/main advances to B; the working README still represents A. Verify actual file separately.
15. Only for the clean disposable reader with intended destination, no unique files and verified linear ancestry. It requests fast-forward-only integration, but does not guarantee protection of every file or success on every configuration.
16. Encryption protects traffic, host verification identifies the server, user authentication proves accepted user identity, authorization determines permitted repository actions.
17. The public user key is registered; the private user key must remain protected and never be uploaded or committed.
18. A compact digest representation of a public host key; user and host keys identify different entities. Compare the correct host algorithm and complete fingerprint against a trusted independent source.
19. A passphrase protects stored private key material; an approved agent facilitates signing with an unlocked key/provider. Agent access is sensitive; repository permissions remain service-side.
20. Stop and independently verify with the official/organizational authority. Do not accept the key or disable checking, remove trust records blindly or assume an attack or rotation without evidence.
21. GitHub does not provide a general shell; its documented success message may accompany status 1. Verify host, expected identity and actual message, not the status alone.
22. Verify exact repository and account access, applicable SSO, branch protections, history and other policy requirements. Authentication alone is not authorization.
23. No. It proves selected local Git operations and state transitions using filesystem transport; it does not test network encryption, host verification, account access or service policy.
24. Cancel any overwrite, preserve existing credentials and seek approved guidance. For actual exposure stop sharing, notify the owner, revoke/rotate promptly according to policy and coordinate authorized remediation; never share private keys or rewrite history independently.

**Suggested formative target:** 20 out of 24 correct, including all safety-critical questions 5, 10, 11, 15, 17, 20, 22, 24. This is a lesson-level practice target, not a change to the module's project rubric. Revisit missed concepts, explain corrections and attempt an equivalent question independently. A theoretical score alone cannot establish practical mastery.

## 12. Mastery verification and curriculum transition

### 12.1 Teach back the complete model

Draw writer, bare repository and reader, labelling working trees, local branches and remote-tracking refs. Use A and B to show the state before push, after push, after fetch and after optional integration. Explain why a clean reader may be behind and why a branch push excludes a never-committed untracked note.

Draw the separate live SSH path from the client to the server. Identify the server host key and its independent trust reference, the user public/private pair and authentication proof, encrypted session, and the subsequent repository authorization decision. Explain how the Git data exchange can be similar at a conceptual level while local filesystem transport does not perform the live SSH steps.

### 12.2 Practical mastery checklist

| Capability | Required evidence | Status |
|---|---|---|
| Safe scope and tool selection | Approved new private directories, correct Git executable and version | |
| Repository type | Ordinary writer/reader and bare destination confirmed | |
| Remote destination verification | Exact expected effective local URLs checked before operations | |
| First commit and push | Actual A ID and matching bare branch | |
| Clone | New reader with expected root, branch, A and tracked files | |
| Second commit and push | Actual B ID, reviewed history, matching destination and preserved note | |
| Fetch without integration | Reader HEAD A, tracking B, actual working README unchanged | |
| Optional fast-forward | If performed, safe prerequisites and verified B; otherwise not required | |
| SSH reasoning | Correct server/user key roles, fingerprint comparison and authentication/authorization distinction | |
| Safety troubleshooting | Correct response to unexpected host key, denied access and secret exposure | |
| Independent repeat | Fresh local simulation with original evidence, not copied repository metadata | |
| Evidence integrity | Live SSH separate, no sensitive data, limitations documented | |

Use PASS when the required understanding and actual core evidence meet the criterion; REMEDIATE for a specific skill/procedure gap; PENDING for unavailable access, tooling or authorization; STOP for an unsafe condition requiring resolution. The optional live track and optional fast-forward integration are not mandatory core gates. If required local Git execution is unavailable, conceptual mastery can be recorded separately but practical mastery remains pending. A safety-critical failure prevents practical completion until addressed.

### 12.3 Scope of readiness established

This lesson establishes foundational remote Git reasoning and safe local synchronization practice. It supports later software engineering, DevOps and AI project collaboration, but does not independently certify live GitHub access, secure SSH configuration, enterprise repository permissions, model provenance, backups or overall programming readiness. The remaining lessons, integrated lab, project, module mastery check and applicable capstone still matter.

### 12.4 Next scheduled file

`12-gitignore-secrets-and-safe-version-control.md`

The next lesson examines ignored and tracked files, credential protection and why removing a sensitive file from the working tree does not remove it from history. Do not perform live publishing or real secret exposure as preparation. Proceed only after the current lesson's required review and your mentor's explicit instruction.
