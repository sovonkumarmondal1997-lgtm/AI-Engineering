# 37 — SSH Key File Permissions and Local Secrets Hygiene

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC09-System-Security-Secrets-and-Mandatory-Access-Control/`  
**File:** `37-ssh-key-file-permissions-and-local-secrets-hygiene.md`  
**Scheduled position:** 40/70 (original lesson number 37)  
**Suggested active study:** 2–3 hours plus independent practice; proposed, not a mandatory curriculum threshold.

> **Safety boundary:** Use only the explicitly fabricated text fixtures in this lesson. Do not inspect the contents of real keys, credentials, environment dumps, shell histories, or private logs. Do not create usable SSH keys, change `~/.ssh`, edit `sshd` configuration, start an SSH server, connect to another host, install credentials, disable security controls, or use elevated privileges. All changes are confined to a fresh, authorized Linux-native private workspace owned by your non-root laboratory identity. No provider account, API call, network connection, paid service or GPU is required. Actual SSH key generation, connections and remote authentication configuration belong to Module 04.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 Why this matters

A developer can build a correct machine learning pipeline and still create a serious security incident by publishing the API token it uses. A system administrator can protect an SSH private key yet leave the server's authorization file writable by another user. An engineer can delete a credential from a project directory but leave it in old commits, job logs or backups. In all three cases the problem is not merely a wrong command: the engineer has misunderstood the credential's lifecycle and the relevant trust boundary.

This lesson connects Linux ownership, directory traversal, ordinary permissions, ACLs and process environments to the protection of local credentials. It is the first lesson in the system-security subcategory. You will learn to distinguish a safe-looking mode from actual access control, select an appropriate storage mechanism, and respond to a suspected leak without disclosing the credential again.

### 1.2 Prerequisite checkpoint

| Reuse | What to recall before continuing |
|---|---|
| Stage 0 operating systems and security foundations | Process identity, authentication versus authorization, trust boundaries, storage persistence |
| Stage 1 overview and Module 01 shell foundations | Quoting, variables, exit status, redirection, private workspaces, subshells and safe Bash scripts |
| [Inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Names, hard links and symbolic links do not necessarily identify independent stored bytes |
| [User and group identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Numeric UID and GID, supplementary groups, effective execution identity |
| [Ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Permission classes and directory search/write operations |
| [Octal modes and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Creation modes, bitwise masking and inherited defaults |
| [ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Access and default ACLs, masks and effective access |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Never escalate privilege simply to suppress a denial |
| [Journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Scoped diagnostic evidence and log redaction |
| [Custom service units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Service execution identity and environment |
| [Cgroups and namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Container visibility is not a complete security boundary |

Entry diagnostic: explain the difference between a file's `r` bit and a directory's `x` bit, calculate `0666 & ~0077`, identify which permission class applies to a file owner, and explain why `stat` can inspect metadata without printing the file. If you cannot explain these, revisit the relevant prerequisite and practice with harmless files first. Use the stage's admission and authorization policy before any live exercise.

### 1.3 What you will learn

By the end, you should be able to:

- Explain public/private key roles, signatures, server authorization and host identity without exposing key material.
- Describe SSH file organization and select reasonable owner, directory and file modes, recognizing implementation and policy differences.
- Calculate secure creation modes, interpret metadata, identify path and ACL risks, and independently verify a synthetic workspace.
- Explain passphrase protection and agent risks; distinguish encryption at rest from protection during use.
- Identify leaks through arguments, environment variables, shell history, debug traces, logs, version control, artifacts and backups.
- Choose appropriate local and managed storage options based on identity, threat model, operational constraints and recovery requirements.
- Design an exposure-response, rotation and revocation plan and distinguish successful replacement from successful invalidation.
- Recognize when to stop and escalate rather than weaken controls or investigate someone else's credentials.

### 1.4 How to learn and verify

Study in order: threat model → key roles → filesystem access → leakage surfaces → storage and lifecycle → guided experiment → independent troubleshooting. Predict expected results before running commands. Consult local manuals (`man ssh`, `man sshd`, `man sshd_config`, `man chmod`, `man stat`, `man 2 umask`, `man 5 acl` when installed); do not invoke SSH just to learn syntax. Record evidence separately from secret material. Evidence classes: **D** documented behavior; **I** illustrative example; **S** simulated scenario; **E** your actual observed result; **P** pending verification. All illustrative values below are invented, not observations of your machine. Completing a guided exercise is not independent mastery.

## 2. Foundations: credentials, identity and trust boundaries

### 2.1 What is a secret?

A credential is information or an authenticator used to prove identity or obtain access. A secret is information whose unauthorized disclosure would violate a security requirement. Some credentials are public (a public verification key, for example); others must remain confidential. An API token may be a bearer credential: whoever possesses a valid token may be able to use its granted privileges. A username, account ID or public key is not normally a secret authenticator, but may reveal sensitive operational information.

| Object | Role | Primary protection |
|---|---|---|
| Password | Prove knowledge to an authentication system | Confidentiality; protected verifier at provider |
| SSH private key | Create a proof of possession of a key | Confidentiality and integrity |
| SSH public key | Verify proofs created with corresponding private key | Integrity and provenance; distribute according to policy |
| API key or access token | Access an API or delegated resource | Confidentiality, scope, expiration and revocation |
| Refresh token | Obtain further access tokens where supported | Strong confidentiality; lifecycle and provider controls |
| Authorization policy | Decide permitted actions or identities | Integrity and authorized changes |
| Credential identifier/version | Locate a credential or its metadata | Controlled visibility; not the secret value |

Authentication answers **who or what is making the request?** Authorization answers **what may that identity do?** A valid SSH private key does not authorize login everywhere. A valid API token may permit read operations but not deletion, depending on its scope and the target service.

### 2.2 Threat model before choosing a control

A threat model identifies protected assets, likely attackers, access paths and consequences. Start by asking who owns the credential, which process needs it, which operations it grants, how long it is valid, where copies may exist, and how it is revoked. A local Linux file mode principally controls access by ordinary processes according to their credentials and the filesystem's rules. It does not protect against every attacker.

```text
Authorized workload identity
        |
        | requests narrowly scoped credential
        v
Secret storage ---- access policy / audit ---- administrator
        |
        | controlled delivery to process
        v
Application memory ---- intended request ---- authorized service
        |
        +-- unintended copies: logs / dumps / artifacts / backups
```

The control needed depends on the threat. An unrelated unprivileged user is different from a compromised application running under your UID, a privileged host operator, someone with an offline disk image, or an attacker holding a previously copied credential. A restrictive mode can mitigate the first threat, but cannot invalidate stolen bytes or ensure that a compromised authorized process will behave honestly.

### 2.3 Least privilege and blast radius

Blast radius is the scope of damage that a compromised identity or credential can cause. Prefer one narrowly scoped identity per workload or role, separate development/test/production credentials, and short lifetimes where supported. Shared credentials blur accountability and make rotation harder. A toy comparison (I): one shared token grants access to 6 jobs; if copied, all 6 jobs may need coordinated replacement. Six separately scoped credentials can restrict an incident to one job, assuming the scopes are really independent. This is a design comparison, not a numerical probability estimate. A secret manager cannot fix a token that grants excessive permissions at the target API.

## 3. SSH keys and the local file layout

### 3.1 Key pairs and signatures

SSH is a protocol for secure remote communication. In public-key user authentication, a client possesses a private signing key and the server has a way to recognize an authorized public key. The two are mathematically related. The public key can verify a signature without providing a practical way to derive the private key under the intended cryptographic assumptions. The private key should remain under its owner's control.

A signature proves possession in the context of the protocol; this is not the same as sending a password or encrypting the entire network connection using the user's private key. SSH transport negotiates its own session protection. A real authentication exchange includes protocol/session context, so the following diagram is deliberately conceptual rather than a packet-level transcript:

```text
Client                                      Server
private signing key                         authorized public key
       |                                          |
       |    authentication request / proof        |
       +----------------------------------------->|
       |                                          | verify signature
       |                                          | check authorization/policy
       |<-----------------------------------------+
       |             result                       |
```

The private key is not sent to the server during ordinary public-key authentication. The server can refuse a valid proof for account, key, certificate or other policy reasons. A key pair alone is neither a complete login policy nor a substitute for host verification.

### 3.2 User keys versus host keys

A **user key** helps a client prove the identity authorized for a server account. A **host key** helps the client authenticate the server it is talking to. The user's `known_hosts` information is part of server identity checking, whereas the server account's `authorized_keys` information is part of user authorization. These are opposite directions of trust. Do not accept an unexpected host identity change simply to make a connection work; investigate through an authenticated administrative channel. This lesson does not teach remote host verification procedures.

Key names often reflect an algorithm, for example Ed25519 or RSA. A suffix is a naming convention, not a cryptographic validation. A file with `.pub` appended is conventionally the public half of a key pair; renaming an arbitrary file does not make it public or safe. Which algorithms and formats are supported or approved is version- and organization-dependent. Do not select an algorithm or generate a real key during this lesson.

### 3.3 Common OpenSSH paths and modes (conceptual reference only)

The following tree shows conventional locations, not an instruction to inspect or modify your own files. Some accounts have no `.ssh` directory; some environments use certificates, centralized key services, custom identity paths, hardware-backed keys or different authorized-key locations.

```text
user home/                       (owner and safe path policy)
└── .ssh/                        (typically 0700)
    ├── id_ed25519               (private key, typically 0600)
    ├── id_ed25519.pub           (public key, 0644 if appropriate)
    ├── config                   (client policy, typically 0600)
    ├── known_hosts              (server trust records)
    └── authorized_keys          (server account authorization, typically 0600)

/etc/ssh/                        (administrator-managed, not a lab target)
    ├── ssh_config               (system client configuration)
    ├── sshd_config              (server policy)
    └── ssh_host_*_key           (server private host keys, restricted)
```

| Path/object | Why protect it | Conventional user-owned choice |
|---|---|---|
| `.ssh/` directory | Prevent unrelated users from listing, traversing or changing entries | `0700` |
| Private key | Prevent other ordinary users from reading or changing key data | `0600` (a read-only owner mode such as `0400` may also be appropriate) |
| Public key file | Avoid unauthorized modification; public bytes need not be confidential | `0644` if publication policy permits; `0600` is also possible |
| `authorized_keys` | Prevent others from adding/replacing authorizations; contents may reveal identities | `0600` recommended conservative default |
| `config` | Prevent unauthorized client-policy changes; can contain sensitive paths and options | `0600` conservative default |
| `known_hosts` | Prevent corruption of host trust records; hostname data can be sensitive | Owner writable only; `0600` or policy-approved readable mode |

The table is a conservative Unix convention, not a universal OpenSSH exact-mode contract. For example, `0644` public files still cannot be traversed by outsiders inside a `0700` directory. Conversely, a file readable only by the owner may be at risk if the directory containing it can be modified by an unauthorized principal. System-owned files have different ownership rules; never apply this table to `/etc/ssh` mechanically.

### 3.4 Client-side private-key checks versus server-side StrictModes

OpenSSH's client protects user private-key use by rejecting overly accessible private-key files in normal user-owned key scenarios. A warning about an unprotected private key usually points to local file mode or ownership/platform conditions. Do not solve it by relaxing permissions or copying the key to an uncontrolled location. In particular, a mode change is not retroactive protection: if a real key was exposed, consider revocation and replacement.

On the server, `StrictModes` normally checks ownership and modes of relevant user files and the home-directory path before accepting login. Its default is enabled in OpenSSH. The security purpose differs from client private-key confidentiality: even a public authorization list must not be replaceable by an unauthorized user. A server can use a different `AuthorizedKeysFile` location, a command-based lookup, or certificates. Exact checks depend on installed implementation, filesystem and policy. The customary `0700`/`0600` choices are not the only modes permitted in every configuration. Do not disable `StrictModes`; coordinate any server-side diagnosis with the authorized administrator in the later networking module.

Worked case (S): a public authorization file is owned by its account and mode `0600`, but an ancestor directory is writable by an untrusted user. That user may have a way to rename or replace entries, depending on directory permissions, sticky-bit restrictions and the path layout. The file mode alone does not establish trustworthy authorization. The correct investigation is to verify the path and policy, not assume that the contents are protected because `stat` prints `600`.

### 3.5 Passphrases, agents and hardware-backed keys

A private key can be stored in an encrypted format protected by a passphrase. The passphrase is used locally to unlock the key for use; it is not the remote account password. A passphrase adds a barrier against offline theft of the key file but does not prevent use by malware that can capture the passphrase, access decrypted material or request signatures through an unlocked agent. Choose strong, unique passphrases according to organizational policy; do not put passphrases in command arguments, files alongside the key or chat messages. Losing a passphrase can require a replacement key and an approved recovery path.

An SSH agent can hold keys or mediate signing so that the client need not ask for a passphrase for every authentication. The agent communicates over a local interface, commonly a Unix-domain socket. Access to that interface can permit signing requests even if the private bytes cannot be extracted directly. Agent forwarding extends that ability to other environments and therefore increases the trust requirements. Use scoped lifetimes and confirmation policies where supported; do not expose agent sockets to untrusted processes, shared containers or remote systems. An agent is not automatically an enterprise secret manager. No agent is started, queried or forwarded in this lesson.

Hardware-backed keys may keep private signing operations within a hardware authenticator and may require user presence, depending on type and policy. They reduce some extraction risks but do not eliminate unauthorized signing, phishing, endpoint compromise or recovery concerns. Do not buy hardware to complete this lesson.

## 4. Linux permissions as a credential-protection mechanism

### 4.1 Path lookup, identity and access

Reuse the DAC model from SC02. A process opens a named file; the kernel resolves the path, checks directory search permissions, and evaluates access using process credentials and the applicable filesystem and security policies. Mode bits are associated with an inode, not with the filename extension. On an ordinary local filesystem, owner/group/other classes and ACLs help determine effective rights. MAC controls, mount restrictions and other policies may impose additional restrictions. Privileged processes may bypass some DAC restrictions. A denial must be investigated rather than bypassed.

```text
Process credentials (UID, GIDs, capabilities)
            |
            v
Path components -- search / modification rights
            |
            v
Target inode -- owner, mode, ACL, file type
            |
            v
Additional policy / filesystem restrictions
            |
            v
Allowed or denied operation
```

Read access to a regular file is about bytes; write access to the parent directory can affect the names that refer to those bytes. A directory with no search (`x`) permission cannot normally be traversed by the affected user even if individual files have permissive modes. Do not assume a read-only file cannot be deleted or replaced: directory rights govern many name operations. A mode setting does not necessarily revoke an already-open descriptor. A program that copied bytes while it was authorized may retain those bytes after permission tightening.

### 4.2 Worked permission calculations

Each octal digit encodes read = 4, write = 2, execute/search = 1. Owner, group and other are distinct classes. A leading zero expresses octal notation in many contexts, and a separate leading digit can represent special permission bits.

| Mode | Owner calculation | Group | Other | Meaning for ordinary file |
|---|---|---|---|---|
| `0600` | 4+2=6 | 0 | 0 | Owner can read/write; no execute bits |
| `0400` | 4 | 0 | 0 | Owner can read; no write/execute bits |
| `0644` | 4+2=6 | 4 | 4 | Group and other may read if path permits |
| `0660` | 4+2=6 | 4+2=6 | 0 | Group may read/write if effective access permits |
| `0700` | 4+2+1=7 | 0 | 0 | As directory: owner can list, modify entries and search subject to other controls |

Worked example (I): a private credential file has mode `0644`. Convert `6 = 110`, `4 = 100`, `4 = 100` in binary. This sets group and other read bits. The desired mode `0600` has bits `110 000 000`. The transition removes two permission bits. It does not prove two people could read it; group memberships, directory traversal and other security controls determine actual access. Nor does it prove no one previously read the data.

### 4.3 Prevent unsafe creation with umask

Changing a newly created secret to a private mode after it was initially readable can leave an exposure interval. Instead choose restrictive defaults **before** creation and verify the result. In the common mode-bit-only case:

```text
result = requested creation mode & (~umask)   (within permission bits)

requested regular file: 0666
umask:                  0077
allowed bits:           0700
result:                 0600

requested directory:    0777
umask:                  0077
allowed bits:           0700
result:                 0700
```

`umask 027` with a `0666` request gives `0640` and with `0777` gives `0750`; the group retains some access. It is inappropriate for a user-private secret unless another verified policy justifies it. `umask 077` is not encryption, does not alter existing files and cannot give permissions the application did not request. Default ACLs on the parent can alter the creation rules; inspect the effective result rather than assume the formula applies. Use a dedicated shell or subshell to keep the setting scoped. A private lab folder reduces accidental access but is not a sandbox against malicious programs running as the owner.

### 4.4 ACLs, ownership, links and path integrity

Traditional permissions may coexist with ACL entries. On a POSIX ACL filesystem, named user/group permissions are constrained by the ACL mask; group-class bits often represent that mask. A mode of `0600` normally leaves a zero group-class mask, but named entries may still be recorded and can regain effective permissions after a later mode change. A `+` in GNU `ls -l` can indicate alternate access methods; do not treat absence of `+` as proof no platform-specific policy exists. Directory default ACLs can affect future files. `getfacl` where supported helps inspect those ACLs; do not clear ACLs indiscriminately on a real workspace.

Ownership is just as important as the numerical mode: `0600` owned by the wrong user may protect the file from its intended consumer while granting access to another. Test using the intended non-root identity, not root. For an approved multi-user test, use the separately specified disposable-VM exercise in Lab 02, not account creation or privilege escalation on the host.

Symlinks refer to a target path. GNU `chmod` with a symbolic link as a command-line operand generally changes the target, not the link; never blindly run it on untrusted pathnames. Hard links are additional names for the same inode, so changing one link's mode affects the others, and deleting one name may leave other names. File permissions also do not erase backup copies, open descriptors or cached plaintext. In our lab, reject symlinks and unexpected link counts before the metadata policy check. A check followed by a later mutation is not atomic and cannot defend against a concurrent attacker. A trusted, private workspace with no concurrent writers is a prerequisite, not a conclusion from a shell test.

### 4.5 Command reference (GNU/Linux)

Use the names in the table only for the fake fixture constructed in section 7; this is not a recipe to scan actual credential files. `--` terminates option parsing for these GNU commands. Quote paths to avoid unwanted expansion. All commands except scoped fixture operations are observational.

| Command | Purpose | Interpretation and limitations |
|---|---|---|
| `id -u` | Effective numeric user ID | Nonzero UID needed for lab; success not proof of authorization |
| `umask` | Show shell creation mask | Bash builtin; setting a mask changes current shell context |
| `stat -c '%a %A %u %g %h %F' -- FILE` | Mode, symbolic mode, UID/GID, link count, type | GNU formatting; default does not dereference symlink operands; no content read |
| `ls -ld -- PATH` | Directory/file entry metadata | Human-oriented; do not parse for security decisions |
| `chmod 600 -- FILE` | Change owned regular fixture mode | State-changing; verify type, ownership, links, scope first |
| `chmod 700 -- DIR` | Change owned fixture directory mode | State-changing; avoid recursion and unrelated directories |
| `getfacl -p -- PATH` | Inspect ACL when installed | Metadata may reveal identities; absence/denial is a limitation |
| `namei -l -- PATH` | Inspect path components when util-linux supports it | Review only known lab path; avoid following unknown symlinks or publishing actual paths |
| `findmnt --target . -o FSTYPE,OPTIONS` | Inspect containing mount | Review locally; visible type/options do not prove safe isolation |

Capture exit status immediately after a command if needed. For example, a missing synthetic file should cause `stat` to return nonzero; that indicates a failed observation, not proof of a secure policy. `test -r` refers to the current execution identity and is not a complete test of whether all other users are denied. A mode match proves only a selected metadata condition at the observation time.

## 5. How secrets leak outside the file

### 5.1 Follow the complete data path

Restricting one file is necessary in many designs but insufficient when an application copies the secret into other locations. Think about the moment the value enters the system, the processes that receive it, where they may persist it, the recipients of outputs, and how long the copies survive. Use a credential reference (a name, ID or location) in operational notes, not its value. Redact even public key comments, account identifiers and internal service names if their disclosure is unnecessary.

| Surface | Why exposure can happen | Safer design |
|---|---|---|
| Source code and configuration | Shared repository, packaged application, code review or copied config | Store references, inject at runtime; check artifacts before sharing |
| Command arguments | Process metadata, terminal history, job definitions and telemetry may record arguments | Use documented protected file/descriptor or prompt interfaces, not a literal secret argument |
| Environment | Inherited by child programs; diagnostic tools, dumps or service-manager interfaces may expose values | Prefer supported credential delivery mechanisms; minimize recipients and lifetime |
| Shell history and terminal capture | Interactive commands, scrollback, session recording and terminal synchronization can persist text | Never type a secret as a command literal; use a protected input method |
| Debug tracing | Shell xtrace, verbose HTTP clients and application diagnostics may display expanded values or headers | Avoid secret-bearing tracing; design redaction before logs leave the process |
| Logs, metrics and exceptions | Application may serialize headers, request bodies or configuration | Log allowlisted fields and credential identifiers, not credentials; limit access and retention |
| Temporary files, editor swap and crash dumps | Application/editor may write extra plaintext copies | Choose controlled paths, protected creation modes and approved diagnostic policies |
| Backups, snapshots, archives and sync | Copies can outlive the original, have different access controls or move to another failure domain | Exclude replaceable credentials when appropriate; encrypt and restrict required recovery copies |
| Container images and build cache | Build-time arguments, instructions or copied files may persist in image history/layers | Use supported ephemeral build/runtime delivery; never bake credential material into an image |
| AI tooling, notebooks and support tickets | Prompts, cells, outputs, screenshots and attachments may leave the machine | Use synthetic substitutes and review outbound content; follow approved data-handling policy |

Do not dump any real environment, process command line, shell history, service configuration, crash file or log to find a leak for this lesson. Even a well-intentioned diagnostic can create another copy. Authorized incident responders should use scoped evidence and approved secure channels.

### 5.2 Arguments versus environment variables

When Linux launches a program, arguments and environment are different inputs to the process. Many processes inherit environment variables from their parent. `/proc/<pid>/cmdline` commonly exposes process arguments as NUL-separated strings while the process is running. `/proc/<pid>/environ` typically represents the initial environment of the current executable, not necessarily later changes; access is subject to Linux process-inspection rules. Visibility varies with UID, namespaces, mount restrictions and other policy. Neither is guaranteed private. A process may itself expose values to children or in diagnostic output even when unrelated users cannot inspect procfs.

An environment variable containing a secret is often preferable to committing it to source code, but that is a comparison of two risks, not a security guarantee. Unsetting a variable in the parent does not revoke a token or remove a child's existing copy. An environment file containing plaintext also needs file and directory protection. A file format such as `.env` is not an encrypted vault. Different tools parse such files differently; do not blindly source a configuration file as shell code. Do not set real variables, read `/proc` process environments or print environment dumps for practice.

A service manager can expose configured environment values through interfaces or pass them down the process tree. On supported systemd versions, credential delivery facilities such as `LoadCredential=` can make credential data available to a service through a controlled file-based interface; this is not a guarantee against a compromised service or privileged host. Do not embed real secret values in unit files or `Environment=` assignments. Detailed service credential configuration, cloud identity and orchestration belong to later engineering work. For now understand why a path/reference and a secret value must be treated differently.

### 5.3 History, debugging and redaction

Interactive shells may store command lines on disk; history settings and session tools differ. A leading space or changing a history variable is not a reliable secret-protection strategy. Deleting a history entry is not revocation and may not remove logs, recordings or backups. Similarly, Bash xtrace (`set -x`) can print expanded commands to stderr or a configured trace file. Turning tracing off after a secret-bearing command does not undo what was emitted. The safe approach is to avoid secret literals and tracing of sensitive operations in the first place.

A well-designed log record should identify the event, timestamp, component, operation, status, request ID and, if appropriate, a non-secret credential version. Avoid full header dumps, token substrings, passwords and request bodies unless explicitly justified and safely handled. Redaction should occur before data leaves the trusted boundary. A denylist alone may miss unusual formats; prefer a schema that permits only necessary fields. Inspect synthetic output in section 7 instead of reading actual logs. If you discover a real secret in output, stop distributing that output, preserve evidence in an access-controlled manner and notify the responsible security owner.

### 5.4 Version control, artifacts and backups

A project may contain a committed example configuration with placeholders and an ignored local file. An ignore rule affects untracked files; it does not untrack files already committed or remove historical versions. Removing the current file, deleting a branch or changing its mode cannot invalidate a copied token. Copies can persist in clones, forks, pull requests, artifacts, caches and backups. Secret scanning and push protection help detect/prevent some disclosures but cannot prove a repository free of credentials. Treat them as additional controls, not permission to store secrets in source.

For a synthetic project, the conceptual ignore pattern `.env` can keep an untracked local file out of ordinary staging, while `.env.example` contains only variable names and deliberately invalid values. Do not create either in a real repository for this lesson. An example file that contains a real value is not safe because of its filename. If a credential was committed, revoke/rotate through the responsible provider first or coordinate immediate containment; assess copies and history through an authorized process. History rewriting is disruptive and does not erase external copies. Do not perform it as a learning exercise.

Backups present a trade-off: excluding a credential reduces copies but may require approved re-provisioning on recovery. Retaining credentials may be necessary for a recovery requirement but needs separate access control, encryption and key recovery planning. Do not add secret files to a general dataset archive. Verify restore policy as well as creation. On copy-on-write filesystems, SSDs, journals, snapshots and remote storage, deleting a file or overwriting it with a utility is not a universal guarantee of physical erasure. Do not practice secure deletion on any disk here. The next lesson covers encryption awareness and SC10 covers backup and restoration.

## 6. Choosing a storage and delivery strategy

### 6.1 Storage is not the same as delivery

Storage protects the credential between uses. Delivery authorizes a process to use it when required. Revocation invalidates it at the authority that accepts it. These are separate design problems. For instance, an encrypted file protects some offline threats, but an application that reads plaintext still has a runtime exposure boundary. An API provider can invalidate a token while a local file still contains old bytes. A manager may expire a lease while the backing service continues accepting a credential unless actual invalidation is integrated.

| Approach | Appropriate use | Important limitation |
|---|---|---|
| Private owner-only file | Small local tool, approved offline workflow, synthetic lab | Plaintext at rest unless separately encrypted; same-UID and privileged access risks; manual rotation |
| Passphrase-protected private key | Human-operated SSH identity | Unlocking and agent use introduce runtime risks; passphrase/key recovery needed |
| Environment injection | Existing application that only supports this interface | Child inheritance, logs/dumps/service manager visibility; not a vault |
| OS credential store or keyring | Supported desktop application or local credential helper | Session/unlock and integration policy; not automatically suitable for a headless service |
| Managed secrets service | Multi-service deployment with audited retrieval, scoped policies and rotation | Availability, bootstrap identity, integration, access policy and operating cost |
| Workload identity / short-lived token | Supported service-to-service authentication | Requires trust and expiration/renewal design; stolen valid token may work until invalidated/expired |
| Hardware-backed signing | High-assurance identity with supported hardware and recovery | Cost, availability, device loss and authorization of signing requests |

Choose the simplest mechanism that satisfies the threat model, not the one with the most features. A managed vault holding a powerful shared root credential may be worse than a narrowly scoped, short-lived token delivered to one identity. Avoid building a custom secret vault or custom cryptographic algorithm in a foundational lesson. Do not buy services or install new tools just to complete these activities.

### 6.2 Lifecycle and ownership

```text
Request / approve scope
          |
          v
Provision through trusted authority --> store in protected location
          |                                      |
          v                                      v
Grant intended identity --------------------> consume at runtime
          |                                      |
          +------------ audit metadata <---------+
                          |
                          v
             renew / rotate / revoke / retire
                          |
                          v
             verify old authorization is gone
```

A credential inventory can contain: non-secret credential ID, purpose, owner, consumer, granted scope, environment, issuance and expiration time, rotation responsibility, storage mechanism, recovery plan and revocation authority. Do not record the secret value. A planned rotation replaces a credential, updates approved consumers, checks functionality and invalidates the old credential. A compromise response prioritizes containment and may require immediate revocation before replacement even if service interruption follows. Never reuse a known compromised credential as rollback. For availability-sensitive systems, an approved overlap of independently scoped valid credentials may be used for planned non-compromise rotation only when policy permits. Always verify invalidation at the actual authority; changing a file or disabling a local shell variable is not enough.

For SSH, changing a private key passphrase protects the newly encrypted file; it does not revoke authorization of the original key pair or neutralize an earlier copied plaintext/unlocked key. Removing a local private key file does not remove the corresponding public authorization at remote systems. The authorized administrators must identify affected trust locations, remove/revoke old authorizations using the appropriate method and verify the replacement. Existing sessions and delegated credentials may require separate handling. This is an incident plan, not instructions to alter remote systems during the lab.

### 6.3 Worked lifecycle example (S)

A fictional data worker uses credential `DEMO-DATA-R1` to read one synthetic data source. The credential is accidentally pasted into a ticket. The owner restricts ticket visibility and notifies the security team; the provider invalidates the old credential. A replacement `DEMO-DATA-R2` is provisioned through an approved identity. The worker is updated and a harmless authorized operation verifies the new credential. The owner confirms old authorization is rejected by an approved test or provider evidence, reviews accessible audit records and closes the incident only after outstanding copies and affected consumers are accounted for. These labels are not usable tokens. A successful worker request alone does not prove the old token was revoked.

## 7. Guided practical work — synthetic files only

### 7.1 Admission, resource budget and preflight

Use a trusted dedicated non-root Bash shell, in a Linux-native private home on an admitted guest or normal-user fixture permitted by the roadmap. Verify that this is the approved environment and no host share, synchronized folder or production/customer directory is involved. Do not use Windows-mounted paths in WSL; Linux-home fixtures may be appropriate if authorized. In a container, require no privileged mode, no host credential mounts, no host socket and no real secrets passed in. If uncertain about the environment, use the paper alternative in section 9. Never test on actual `~/.ssh`.

Required: GNU Bash, GNU coreutils (`id`, `mktemp`, `mkdir`, `chmod`, `stat`, `ls`, `rm`, `rmdir`, `cat`), GNU grep, local filesystem supporting ordinary Unix modes. Optional: `getfacl`, `namei`, `findmnt`. No packages need to be installed in this exercise. Budget: one fresh directory, one child directory, fewer than ten small text files, a short script, no background jobs, no network, less than 64 KiB of logical payload for the example. Actual allocated storage can be larger because of filesystem metadata. If a command fails unexpectedly, stop; do not proceed blindly. Do not use a shell with `set -x` enabled. Use no actual credential values even in variables.

The blocks are sequential in one dedicated lab shell. Commands marked F modify only fresh owned fixture objects. R means observational. Before proceeding, visually confirm the physical home path and permission boundary. Do not share the path or full mount details.

```bash
# R — admission and inventory; no system modifications.
[[ $EUID -ne 0 ]] || { printf 'STOP: non-root shell required\n' >&2; exit 1; }
cd -- "$HOME" || exit 1
pwd -P
umask
command -v stat chmod mktemp mkdir ls rm rmdir cat grep || exit 1
# Optional observation: if installed, inspect only the current mount.
if command -v findmnt >/dev/null 2>&1; then
    findmnt --target . -o FSTYPE,OPTIONS || exit 1
fi
```

If the physical home or mount is unapproved, stop before creation. `command -v` checks availability rather than installation provenance; use trusted distribution packages and normal shell command resolution. Confirm GNU `stat` syntax with `stat --help` locally if needed. No actual SSH utility is necessary.

### 7.2 Create the private workspace and synthetic stand-ins

Class F. No existing file is overwritten: `mktemp -d` makes a new directory. Restrictive creation is applied first. The files are plain harmless text, **not keys** and **not authenticators**. The directory name `ssh-demo` deliberately differs from `.ssh`.

```bash
# F — fresh workspace only; do not substitute real key paths.
umask 077
LAB=$(mktemp -d -- "$HOME/linux-secret-lab.XXXXXXXX") || exit 1
cd -P -- "$LAB" || exit 1
LAB=$(pwd -P) || exit 1
mkdir -- ssh-demo || exit 1
chmod 700 -- ssh-demo || exit 1
printf 'SYNTHETIC ONLY - NOT AN SSH KEY\n' > ssh-demo/private-demo || exit 1
printf 'SYNTHETIC PUBLIC PLACEHOLDER\n' > ssh-demo/public-demo || exit 1
printf '# SYNTHETIC ONLY - NO AUTHORIZED KEY\n' > ssh-demo/authorized-demo || exit 1
chmod 600 -- ssh-demo/private-demo ssh-demo/authorized-demo || exit 1
chmod 644 -- ssh-demo/public-demo || exit 1
```

Explanation: the shell opens the three new files for redirection. Its current `umask` affects creation. `printf` writes only fixed synthetic strings. `chmod` sets exact intended ordinary modes on these fresh known regular files. The synthetic public file is `0644` solely to teach mode distinctions; the parent remains private. There is no key generation or remote authorization. A default ACL or unusual filesystem may affect effective access or the expected result; do not continue with real data if observations differ. The shell's changed umask is deliberate and applies only to this dedicated lab shell.

### 7.3 Predict, observe and independently compare

Before running the commands, write the expected owner UID (your effective UID) and the expected modes. Verify type, link count and ownership; the directory should be `700`, the private and authorization files `600`, and the public file `644`.

```bash
# R — selected metadata, not file contents.
stat -c '%a %A %u %g %h %F %n' -- . ssh-demo \
    ssh-demo/private-demo ssh-demo/public-demo ssh-demo/authorized-demo
ls -ld -- . ssh-demo ssh-demo/private-demo \
    ssh-demo/public-demo ssh-demo/authorized-demo
if command -v getfacl >/dev/null 2>&1; then
    getfacl -p -- . ssh-demo ssh-demo/private-demo \
        ssh-demo/public-demo ssh-demo/authorized-demo
else
    printf 'ACL tooling unavailable; record ACL inspection pending.\n'
fi
```

Illustrative output (I), with owner/group and path omitted to avoid confusing invented IDs with evidence:

```text
700 drwx------  ... directory .
700 drwx------  ... directory ssh-demo
600 -rw-------  ... regular file ssh-demo/private-demo
644 -rw-r--r--  ... regular file ssh-demo/public-demo
600 -rw-------  ... regular file ssh-demo/authorized-demo
```

Compare with `ls -ld` symbolically, independent of the `stat` numeric display. Both read filesystem metadata, not independent proofs of access; they corroborate representation of the same state. The number of directory links can vary. Each new regular fixture file should have link count one. Inspect any ACL output for named entries or defaults, not just the displayed mode; if ACL tools are missing or the interpretation is unclear, mark that portion pending. Do not install ACL tools on a primary host. Do not change any real ACLs. If there is an unexpected mode, owner, link, ACL or mount, stop and review the environment before using the policy script.

### 7.4 Create a bounded metadata-only checker

This reference script checks five known paths in the lab and refuses root, extra arguments and the wrong workspace. It is **not** an OpenSSH validator, a universal credential auditor, a complete ACL evaluator or a defense against concurrent malicious writers. It reads no credential content and never changes any permission. A PASS means the selected metadata matches our deliberately conservative lab policy. It does not prove that no other process has access or that no copy exists.

Save the following exact script using the guided here-document. This is an F operation on a fresh fixture filename. Do not use it in another directory. No execute bit is necessary because we run it with Bash.

```bash
# F — create a reference script only in the admitted lab.
cat > check-demo.sh <<'SCRIPT'
#!/usr/bin/env bash
# Fixed-scope metadata check for synthetic files only.
set -u
export LC_ALL=C
stop() { printf 'STOP: %s\n' "$1" >&2; exit 2; }
[[ $EUID -ne 0 ]] || stop 'non-root required'
[[ $# -eq 0 ]] || stop 'no arguments accepted'
command -v stat >/dev/null 2>&1 || stop 'GNU stat required'
base=$(pwd -P) || stop 'cannot resolve working directory'
[[ ${base##*/} == linux-secret-lab.???????? ]] || stop 'wrong lab directory'
owner=$(id -u) || stop 'cannot determine owner'
issues=0
check() {
    local path=$1 kind=$2 expected=$3 actual uid links
    if [[ -L $path ]]; then
        printf 'FAIL %s: symlink rejected\n' "$path"
        return 1
    fi
    if [[ $kind == dir ]]; then
        [[ -d $path ]] || { printf 'FAIL %s: not a directory\n' "$path"; return 1; }
    else
        [[ -f $path ]] || { printf 'FAIL %s: not a regular file\n' "$path"; return 1; }
    fi
    actual=$(stat -c '%a' -- "$path") || return 1
    uid=$(stat -c '%u' -- "$path") || return 1
    links=$(stat -c '%h' -- "$path") || return 1
    if [[ $uid != "$owner" || $actual != "$expected" ]]; then
        printf 'FAIL %s: owner or mode mismatch (mode=%s)\n' "$path" "$actual"
        return 1
    fi
    if [[ $kind == file && $links != 1 ]]; then
        printf 'FAIL %s: unexpected link count\n' "$path"
        return 1
    fi
    printf 'PASS %s: mode=%s\n' "$path" "$actual"
}
# Stop before traversing child paths if a directory fails the policy.
check . dir 700 || exit 1
check ssh-demo dir 700 || exit 1
check ssh-demo/private-demo file 600 || issues=$((issues+1))
check ssh-demo/public-demo file 644 || issues=$((issues+1))
check ssh-demo/authorized-demo file 600 || issues=$((issues+1))
printf 'file-policy-issues=%d\n' "$issues"
[[ $issues -eq 0 ]] || exit 1
exit 0
SCRIPT
```

Run from the same fixture. No `sudo` and no arguments. `bash -n` checks shell syntax only; a valid script may still implement an incorrect policy. The actual run checks modes, ownership, types and regular-file link counts. The script assumes an admitted workspace whose ancestors are already trusted. The name pattern is a guard against accidental scope, not a security boundary or proof of provenance.

```bash
# R — syntax and policy check.
bash -n check-demo.sh || exit 1
bash check-demo.sh
status=$?
printf 'checker status=%s\n' "$status"
```

Expected (I): five PASS rows, `file-policy-issues=0`, status 0. Status 1 signals policy/observation failure; status 2 signals rejected admission or argument. Any other unexpected status must be investigated. Review the independent `stat`/`ls` results from 7.3. The script does not print user IDs or file contents. Do not share even metadata from real credential paths.

### 7.5 Controlled negative test, recovery and a rejected input

Only the fabricated file may be deliberately given an unsuitable mode. The enclosing `0700` directory remains private; no actual secret exists and no unrelated user is invited to access it. This demonstrates detection, not real-world exploitation or actual SSH rejection. Before altering it, confirm current directory is your recorded `$LAB`, the checker passed, and there are no concurrent writers. If any guard fails, stop. The original expected state is `0600` and recovery is a single scoped `chmod` back to that mode.

```bash
# F and R — fake fixture only. Never run against ~/.ssh or an actual secret.
[[ $(pwd -P) == "$LAB" ]] || exit 1
bash check-demo.sh || exit 1
chmod 644 -- ssh-demo/private-demo || exit 1
bash check-demo.sh
bad_status=$?
stat -c '%a' -- ssh-demo/private-demo || exit 1
# Restore the fixture before evaluating the negative result.
chmod 600 -- ssh-demo/private-demo || exit 1
[[ $bad_status -eq 1 ]] || { printf 'Unexpected negative-test status\n' >&2; exit 1; }
bash check-demo.sh || exit 1
bash check-demo.sh unexpected-argument
argument_status=$?
[[ $argument_status -eq 2 ]] || exit 1
```

Expected: private-demo fails while its mode is 644, exit 1, then restored run succeeds with 600. The argument guard returns 2. No mode change is justified on real files by this exercise. If restoring the synthetic mode fails, preserve minimal diagnostic evidence, stop the exercise and discard the admitted lab environment as appropriate. Do not broaden permission or switch to root.

### 7.6 Demonstrate leakage without exposing any credentials

This small example demonstrates environment inheritance using a fixed, obviously invalid value, and shows an allowlisted log message that avoids dumping even the fixture value. It does not query the environment of another process. No `env`, `printenv`, `/proc` dump, history output or verbose tracing is required.

```bash
# R/F — synthetic child-only environment and synthetic log.
(
    export LAB_DEMO_VALUE='NOT_A_CREDENTIAL'
    bash -c '[[ $LAB_DEMO_VALUE == NOT_A_CREDENTIAL ]] && printf "child inherited fixture variable\n"'
) || exit 1
printf 'component=demo event=credential_read status=ok credential_id=DEMO-R1\n' > demo.log || exit 1
stat -c '%a %s' -- demo.log || exit 1
# The log contains only known synthetic metadata; check it, not a real log.
if grep -Fq -- 'NOT_A_CREDENTIAL' demo.log; then
    printf 'FAIL: synthetic value appeared in log\n' >&2
    exit 1
else
    s=$?
    [[ $s -eq 1 ]] || exit 1
    printf 'Synthetic log check: fixture value absent\n'
fi
```

`export` in the subshell makes the variable available to the child, without changing the parent shell's variable state. A real secret inherited by a child is a security decision; this example tests inheritance, not the visibility of other processes. `grep -Fq` checks for one literal string and suppresses matching output; status 0 = match, 1 = no match, other status = error in GNU grep. A negative result for one synthetic value is not evidence that an arbitrary log has no secrets. Production redaction requires deliberate schema design and broader validation, assigned to later data-processing and software-engineering work.

### 7.7 Evidence and cleanup

Record predicted versus observed mode/type/link count, checker exit statuses, recovery confirmation, optional ACL outcome, environment class and one explanation of remaining risks. Record the environment-inheritance result and synthetic log check without printing values. Do not treat file mode as a successful SSH authentication test. No actual secret, key fingerprint, host identity or private path belongs in your submitted evidence.

Class F cleanup: remove only exact known fixture objects. Verify `$LAB` and contents first; if an unexpected object or link exists, stop and inspect only its metadata locally. Do not delete unrelated paths. If you did not reach a step, its corresponding file may be absent; do not substitute arbitrary targets. The following is for the completed happy path, after the negative test has been restored. Exit the dedicated shell afterwards; the original interactive shell remains unchanged if this was a separate shell.

```bash
[[ $(pwd -P) == "$LAB" && ${LAB##*/} == linux-secret-lab.???????? ]] || exit 1
bash check-demo.sh || exit 1
ls -la -- . ssh-demo || exit 1
# Proceed only if entries match this lesson's known fixture inventory.
rm -- ssh-demo/private-demo ssh-demo/public-demo ssh-demo/authorized-demo \
    check-demo.sh demo.log || exit 1
rmdir -- ssh-demo || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
[[ ! -e $LAB && ! -L $LAB ]] || exit 1
printf 'Synthetic workspace removed\n'
```

`rm` unlinks exact names; `rmdir` fails on a nonempty directory. Neither guarantees physical data erasure. Cleanup is safe because this fixture contained no credentials. If an unexpected object blocks cleanup, stop rather than use recursive removal or force. In a disposable guest, discard it using the approved lab policy after preserving redacted evidence and confirming no external resources are affected.

## 8. Troubleshooting and engineering judgment

### 8.1 Diagnostic sequence

Start with authorization and scope. If this is a real incident, stop the learning exercise; obtain the service/credential owner's permission and follow their procedure. Identify which component reports the error (SSH client, SSH server, filesystem, secret manager or application). Use metadata and minimal redacted error details before considering sensitive content. Do not print a private key to see whether it is correct.

```text
Reported issue
  |
  +-- suspected disclosure? --> contain / notify / revoke or rotate
  |
  +-- access denied or key rejected?
       |
       +-- confirm intended identity and credential reference
       +-- confirm path, owner, mode, ACL and platform semantics
       +-- identify client check versus server authorization policy
       +-- inspect authorized redacted evidence; preserve controls
       +-- approved targeted correction, independent verification
```

| Symptom (S) | Possible cause | Evidence-driven next action |
|---|---|---|
| Private-key permission warning | Overly accessible user-owned file, unsuitable filesystem | Verify scoped metadata and path policy; treat possible exposure separately |
| Public-key authentication fails although mode looks correct | Wrong identity, incorrect public authorization, unsupported algorithm, certificate or server policy | Do not change unrelated files; coordinate authorized remote diagnosis in Module 04 |
| File access denied even with expected mode | Wrong effective identity, ancestor traversal, ACL, MAC, mount or platform difference | Identify the failed layer; do not disable MAC or grant blanket permission |
| Job works in an interactive shell but not a service | Different account, environment, credential delivery, working directory or lifecycle | Compare execution contexts without dumping secrets; revisit service and scheduler lessons |
| API request rejected after rotation | Old token still cached, replacement scope/expiry wrong, credential refresh failure | Review metadata/version and authorized error status; coordinate rollout with credential owner |
| Credential found in a log or commit | Accidental serialization, debug trace or hardcoded value | Restrict exposure, notify owner, revoke/rotate, investigate copies, correct leakage path |
| `stat` reports 600 but credential still leaked | Same-UID process, privileged access, copy, backup or application output | Reassess threat model and lifecycle; changing mode alone does not resolve disclosure |

Do not infer a specific SSH error from a fake file: our script checks metadata only. The full connection workflow, server logs, remote key configuration and recovery access are not tested here.

### 8.2 Incident drill (S): a token in a notebook

A fictional AI notebook calls a model API. The author accidentally puts the token in a cell, and the notebook is shared with a small team. Output has been cleared, but the source cell, checkpoints and notebook copies may remain. Identify the secret owner and API scope, stop further distribution and report exposure. The owner should revoke or rotate the token through the provider according to the incident urgency. Review access and usage logs through authorized channels, including unexpected costs if relevant. Provision a restricted replacement to the notebook runtime through an approved mechanism. Verify intended work succeeds and old authorization no longer works using provider-supported evidence. Fix the workflow so future notebook shares contain no secret values. Clearing outputs alone cannot undo disclosure.

### 8.3 Safe change and rollback planning (paper exercise)

For a legitimate local file-policy change, the authorized owner should document the intended consumer, existing ownership/modes/ACLs and path constraints, expected new access, a protected recovery mechanism and positive/negative verification. A privileged change, multi-user test or actual SSH recovery must be in the appropriate separately authorized guest or operating procedure. Keep independent recovery access before altering login-related configuration; do not learn by locking yourself out. Never restore a known-compromised credential or unsafe permission as a convenience. If the change could disrupt a critical workload or login path, escalate and schedule authorized maintenance. A configuration backup itself may contain secrets; record metadata or protected backup reference rather than making unnecessary plaintext copies.

## 9. Platform compatibility, alternatives and trade-offs

| Environment | Appropriate exercise | Boundary and limitation |
|---|---|---|
| Supported Linux VM | Preferred for native Unix mode and ACL observation | Separate authorized test identity; no real credentials or host shares |
| Existing native Linux | Private synthetic owner-only fixture and read-only metadata | No host configuration, account, login or real secret changes |
| WSL 2 Linux-home filesystem | Synthetic Linux-mode exercise if authorized | Windows interop and host access are additional trust boundaries |
| WSL Windows-mounted storage | Paper comparison only for this lesson | DrvFS metadata and Windows ACLs may differ; Linux bits are not a complete Windows access proof |
| Container | Non-root private fixture if no host credential mounts/socket | Namespace and capability restrictions differ; host/other mounts may expose data |
| NFS/network storage | Conceptual comparison | UID mapping, ACL implementation, root squashing and server policy may affect access; SC12 owns NFS |
| Missing GNU tools or approved environment | Paper mode matrix, synthetic checker-output interpretation, lifecycle drill | Mark live mode verification and cleanup pending; do not claim practical mastery |

OpenSSH portable releases, vendor patches and server policy can differ from the examples. Local manual pages and official release documentation are the correct authority for the installed implementation. Windows native OpenSSH uses platform ACLs rather than relying on Linux `chmod`; this course does not configure Windows key ACLs. A VM snapshot is not a guarantee that credential material never persists outside the VM. Do not transfer real keys into practice environments. Missing tools or permission to inspect are legitimate limitations. No blanket security-setting changes are required.

Trade-offs: more restrictive access reduces accidental disclosure but can complicate shared services and recovery; a dedicated identity or properly designed secret delivery is preferable to making a key group/world-readable. Short-lived credentials reduce the useful lifetime of stolen credentials but require reliable issuance and renewal. Strong passphrase protection improves offline resistance but creates a usability and recovery dependency. Central secret management improves inventory, policy and auditability but introduces availability and administrative dependencies. Choose controls based on evidence and the actual workload, not a generic permissions recipe.

## 10. Applications across engineering disciplines

| Discipline | Example of applying this lesson |
|---|---|
| Software/backend engineering | Keep database credentials outside source and logs; narrowly scoped service identity |
| Data engineering | Protect source-system credentials separately from dataset artifacts and job definitions |
| DevOps/SRE/platform engineering | Deliver service credentials through approved runtime mechanisms, inventory versions and coordinate revocation |
| ML/MLOps | Separate training, registry and inference credentials; never package tokens inside checkpoints or experiment notebooks |
| Generative AI engineering | Protect model-provider API keys, restrict scopes/usage, avoid logging authorization headers or exposing keys to model prompts |
| Agentic AI engineering | Give tools narrowly scoped access; do not pass unrelated secrets into prompts or unrestricted agent execution contexts |
| Cloud/AI infrastructure | Prefer workload identity and short-lived grants where supported; avoid long-lived static keys in images |
| Solution delivery | Demonstrate with invalid sample values; share only approved redacted diagnostics with customers |

These are conceptual application examples, not a requirement to deploy an AI model, create a cloud account, or implement advanced secret management now. The ability to reason about credential access is foundational for every later workload.

## 11. Independent exercises (solutions intentionally withheld)

Attempt these without copying the guided checker. Use synthetic fixtures or paper only. Any live variation must use a fresh admitted workspace and a separate exact cleanup plan. Do not use real credential values, permissions on existing files, network calls, account changes or privilege escalation.

### Beginner

1. Explain authentication, authorization and confidentiality with an SSH example.
2. Draw arrows showing the direction of user authentication and server identity verification; label the key types and trust records.
3. Convert `0400`, `0600`, `0640`, `0644` and `0700` into symbolic modes. Explain which apply to files and directories in the given lab policy.
4. Predict the result of a `0666` file request and `0777` directory request under `umask 0027` and `0077`; state assumptions about default ACLs.
5. Explain why a public key may be distributed but its corresponding authorization file must not be writable by untrusted users.
6. Explain why renaming a file with `.pub` does not make its contents public-key material.

### Intermediate

7. Design a small synthetic directory containing a fake API credential, public sample configuration and an authorization record. Specify exact owner and mode expectations, then use independently chosen metadata commands to verify them and clean up the fixture.
8. On paper, compare a private file with mode 600 owned by the wrong UID and a correctly owned file with mode 644 inside a private directory. Explain different risks and what additional evidence is needed.
9. In an admitted fresh fixture, design a negative metadata check for one harmless file with an unexpected link count or missing path. Do not alter actual credentials. Explain how the result differs from an access test.
10. Predict how a default ACL could alter your creation assumptions; inspect only the synthetic fixture if tools are available. Explain why an ACL mask can matter after mode changes.
11. Design an allowlisted log schema for a fictional inference API. Describe how to test it using invalid fixture values and how to preserve diagnostic usefulness.
12. Explain at least five leakage paths, including environment inheritance and history, and describe a preventive control for each.

### Advanced within foundational scope

13. Compare a passphrase-protected key, an agent, a protected file, workload identity and a managed secrets service for a human developer and an unattended batch service. Give trade-offs and threat assumptions.
14. Design a credential inventory for three fictional services without recording values. Include ownership, scope, expiry, rotation and revocation authority.
15. A service fails immediately after a credential rotation. Write a non-secret troubleshooting plan; distinguish successful replacement from invalidation of the old credential and do not use a compromised key as rollback.
16. A fictional SSH warning suggests a private key has overly broad mode. Design a response that distinguishes prospective permission repair from response to past exposure, and explain why disabling `StrictModes` is not the solution.
17. Design a recovery plan for loss of access to a passphrase-protected key. Identify legitimate alternate access and ownership; no live server operations.
18. Given a scenario where a token appears in a shared notebook, log and backup, write a containment and remediation runbook with explicit verification, communications, privacy and outstanding-risk criteria.

## 12. Practical evidence and mastery verification

### 12.1 Evidence template

Use a local record, with no sensitive data. Record only the minimum necessary and label each observation with its evidence class.

| Field | Your record |
|---|---|
| Lesson and scheduled position | 37 / 40 of 70 |
| Environment and utility versions | Distribution, filesystem class, Bash/stat version, non-root confirmation (redacted) |
| Admission | Authorized private Linux-native fixture; no host share; no credentials |
| Prediction | Expected mode, identity, type, link-count requirements |
| Observation | Mode, owner-match yes/no, type, link count, optional ACL status |
| Independent comparison | Symbolic/numeric consistency; exact checker status |
| Negative/recovery | Before, synthetic mismatch, captured status, restored status |
| Secret handling | Synthetic only; no actual keys/env dumps/logs; redacted evidence |
| Cleanup | Known fixture absent; no other targets changed |
| Limits | Untested platform, ACL tooling missing, pending independent access evidence |
| Judgment | Demonstrated, incomplete, blocked or pending; reason and remediation |

### 12.2 Proposed lesson-level acceptance gates

These are proposed competency gates, not mandatory numerical scoring in the source roadmap. Meet all applicable safety and correctness conditions before marking this lesson's learning complete. A safety violation requires remediation before reassessment.

- Explain key-pair roles, host keys, authorization file integrity and passphrase/agent limitations in your own words.
- Correctly calculate modes and creation-mask examples, including ACL assumptions; explain path and identity limitations.
- Independently create and verify a private synthetic workspace without root or real credentials. Demonstrate metadata success, a bounded negative test, recovery and cleanup with captured status. Do not equate a guided copy/paste with mastery.
- Explain five leakage paths and select reasonable preventive measures; distinguish storage, delivery and revocation.
- Produce a simulated exposure response with clear ownership, containment, replacement, invalidation verification and recovery considerations; avoid unsafe rollback.
- Identify at least two limitations of your observation and when to escalate; if tools or environment are unavailable, record pending practical gates rather than inventing evidence.

No real SSH connection or key generation is required to pass this lesson's intended local credential-hygiene scope. Distinct-account access testing belongs to the earlier authorized VM lab; if it is not available, do not assert proof of multi-user denial. A checker PASS is evidence of selected metadata only. Retrieve your prior access-control evidence and repeat a safe independent exercise if you cannot reason about access under a different identity. The module's mastery assessment will integrate these competencies later.

## 13. Consolidation and handoff

Remember the distinctions: private keys sign; public keys verify; `authorized_keys` controls user authorization while `known_hosts` records server trust information. Protect confidentiality **and** integrity. File modes, directory permissions, ACLs, execution identity and platform behavior interact. A private file cannot protect a value already disclosed through another channel. Passphrases, agents and managed stores have specific threat boundaries. Rotation and revocation require verification at the accepting authority. Never collect or transmit actual secrets simply to demonstrate troubleshooting.

Next, study [Filesystem encryption and secret storage awareness](41-filesystem-encryption-and-secret-storage-awareness.md) for at-rest threats and key recovery; then [Mandatory access control awareness](42-selinux-apparmor-and-mandatory-access-control-awareness.md) and [denial diagnosis](49-selinux-and-apparmor-denial-diagnosis.md) for additional access controls. Reuse the permission evidence in [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and the [secure shared data and model workspace project](../Projects/01-secure-shared-data-and-model-workspace.md). Later [backup and restoration](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) adds recovery verification and retention; Module 04 owns actual remote SSH access and key configuration. These links refer to the original curriculum inventory, not evidence of completion or current availability. Do not move to the next topic until you can explain the above mechanisms and record the relevant learning gaps.
