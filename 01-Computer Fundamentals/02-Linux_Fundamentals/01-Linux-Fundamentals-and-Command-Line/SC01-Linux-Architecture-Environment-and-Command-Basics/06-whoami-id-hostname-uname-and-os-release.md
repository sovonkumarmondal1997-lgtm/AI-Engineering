# 06 — whoami, id, hostname, uname, and os-release

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

Before operating on a Linux system, establish **which execution environment you are in, which identity the process uses, and which operating environment it actually sees**. The appearance of a terminal prompt, a machine's name, or the fact that a command succeeds is insufficient evidence.

A developer may use Ubuntu on a laptop, Debian inside a container, or Ubuntu on WSL 2. A program can report Linux in all three cases even though the user-space packages, underlying kernel, privileges, and hardware exposure differ. Collecting a small, precise inventory reduces accidental operations against the wrong environment and makes troubleshooting reproducible.

After this lesson, you should be able to:

- Explain user IDs, group IDs, effective identity and execution context.
- Use `whoami` and `id` to identify the current command's credentials.
- Inspect the current hostname without changing it.
- Identify the running kernel name, release, build version and reported machine architecture using `uname`.
- Interpret distribution metadata from `/etc/os-release`, including the correct fallback to `/usr/lib/os-release`.
- Distinguish process identity, host label, kernel, architecture, distribution and shell version.
- Recognize uncertainty introduced by VM, WSL and container boundaries.
- Produce a minimal, sanitized, reproducible inventory and verify the results independently.
- Stop when identity, authorization or environment boundaries are uncertain.

The objective is environment inspection, not account administration, privilege escalation, network discovery or hardware benchmarking.

## 2. Prerequisites and study method

| Prior lesson | Knowledge to reuse |
|---|---|
| [01 — Linux distributions, kernel, user space and shell](01-linux-distributions-kernel-user-space-and-shell.md) | Kernel/user-space boundary, distribution and shell distinctions |
| [02 — Linux lab setup](02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Authorized environment, host/guest separation, normal-user admission and recovery |
| [03 — Terminal, shell, console and TTY](03-terminal-shell-console-and-tty.md) | Terminal and process are different objects; interactive vs non-interactive execution |
| [04 — Command syntax and exit status](04-command-syntax-options-arguments-and-exit-status.md) | Options, operands, status and resulting state |
| [05 — Help and documentation](05-help-man-info-apropos-whatis-and-command-help.md) | Identify the installed utility and verify its supported syntax |

Reuse the Stage 0 knowledge of CPU instruction-set architecture, operating systems, virtualization, and security. Revisit those prerequisites if the distinctions are unclear; do not relearn the full subjects here.

### 2.1 Admission and safety

- Use the admitted local Linux lab from lesson 02, under an authorized normal-user account. Do not inspect a customer machine, production server or unfamiliar remote session.
- Begin by running `id -u` in the intended shell. If it fails, prints `0`, or you cannot establish the lab's ownership and isolation, stop. A nonzero numeric UID is necessary for this lesson's normal-user exercises but does not by itself establish permission to act.
- Inspect privately. Commands such as `id` and `hostname` may reveal sensitive operational details. Do not stream them into shared logs or screenshots. Review and redact notes before sharing.
- All live commands in this lesson are read-only inspection or harmless error demonstrations. No `sudo`, account changes, hostname changes, package installation, edits to system metadata, or network queries are needed.
- Use the shell and utility implementations identified in lessons 01–05. Examples assume Bash on GNU/Linux; alternative implementations require their own documentation.
- Outputs marked **illustrative** are fictional examples, not measurements from your machine. Record your own actual outputs privately and share only a sanitized interpretation.

### 2.2 Learning cycle

For each command, predict which layer provides the answer, check its documentation, execute it, capture the immediate status if relevant, interpret its output, and identify what the result cannot establish. Compare related observations rather than memorizing example values.

## 3. The environment identity model

There is no single command that proves the complete identity of a system. The term *identity* has several meanings.

| Layer | Question | Inspection method |
|---|---|---|
| Process credentials | Which account and group IDs does this command run with? | `whoami`, `id` |
| Node label | What hostname is visible to this process? | `hostname`, `uname -n` |
| Running kernel | Which kernel name and release are reported? | `uname -s`, `uname -r` |
| Machine architecture | Which machine type does the environment report? | `uname -m` |
| Distribution/user space | What OS distribution does this filesystem describe? | `/etc/os-release` |
| Interpreter | Which Bash version is executing? | `printf '%s\n' "$BASH_VERSION"` |
| Environment boundary | Native Linux, guest VM, WSL, container, or unknown? | Reuse the independently established lab admission record |

Conceptual diagram:

```text
Physical computer / underlying infrastructure
    |
    +-- Execution boundary (native, VM, WSL 2, or container)
           |
           +-- Running kernel visible to the process
           |       +-- machine type, release, kernel build information
           |       +-- hostname in the relevant namespace
           |       +-- process credentials (numeric user/group IDs)
           |
           +-- Visible filesystem and user space
                   +-- os-release: distribution metadata
                   +-- shell, utility programs, libraries
                   +-- account/group name lookup services
```

This diagram represents logical relationships, not a universal physical topology. A VM typically runs a guest kernel; ordinary Linux containers typically share their host's kernel while exposing a distinct filesystem and namespace view. WSL 2 has a Linux kernel in a managed VM. The visible layers need not describe the physical host directly.

## 4. Users, groups and process credentials

### 4.1 What is a Linux user?

A user account represents an identity in the operating environment. Humans, services, automated jobs and applications can have different accounts. Linux uses numeric identifiers in its process credential and access-control mechanisms rather than depending on human-readable account names.

- **UID (user ID):** numeric user identifier.
- **GID (group ID):** numeric group identifier. A group enables multiple identities to share access according to configured policies.
- **Account name:** a readable label resolved from a UID or supplied to account lookup services. Names are not necessarily unique across different systems.
- **Process credentials:** the identity information attached to a running process and used in authorization decisions.

A UID is not a PID. Several processes can have the same UID, but each has its own process identity within its PID namespace.

### 4.2 Real and effective IDs

| Credential | Meaning at this stage |
|---|---|
| Real UID / real GID | The process's real user and group identity; usually inherited from the initiating context |
| Effective UID / effective GID | The identity used for many permission decisions at execution time |
| Supplementary groups | Additional group IDs considered in access checks |

In an ordinary normal-user shell, real and effective IDs are commonly equal. They can differ in specialized execution contexts. Linux also has saved IDs and filesystem IDs; the latter normally track effective IDs and are relevant to file access. Capabilities, ACLs, mandatory access control, namespaces and other controls can affect permissions. A UID alone is not a complete authorization model.

Do not create a privileged program or attempt to make these IDs differ in this lab. Later system administration lessons develop the detailed permission model.

### 4.3 UID 0 and least privilege

UID 0 conventionally denotes the root identity within the relevant user namespace. Root in a container is not automatically root on the physical host. Equally, a normal-user process may have access to sensitive files or interfaces, so a nonzero UID does not mean every action is safe.

For the learning environment, treat effective UID 0 as a stop condition. Return to the admitted normal-user shell rather than trying to bypass restrictions. A user's name, prompt symbol, or an environment variable is not a reliable substitute for the numeric check.

## 5. Inspect effective user identity with `whoami`

### 5.1 Purpose and mechanism

`whoami` displays the account name corresponding to the effective UID of its execution process. A typical implementation obtains the effective ID and resolves it through the configured account-name lookup mechanism. The result is not necessarily the original login name, a human's real name or a globally unique identifier.

Conceptual path:

```text
Bash invokes whoami
     -> utility obtains effective UID
     -> configured account lookup maps UID to name
     -> utility writes name (or reports lookup failure)
```

The name lookup may be unavailable even when the process has a valid numeric UID. This can occur in minimal images or unusual identity configurations. Never fabricate a username if the lookup fails.

### 5.2 Syntax

```text
whoami [OPTION]...
```

Use `whoami` with no operands. GNU implementations generally provide `--help` and `--version`. The successful status is zero; a nonzero status denotes failure. Verify the local utility before assuming GNU options.

### 5.3 Guided experiment A — effective name

After admission, execute privately:

```bash
whoami
printf 'status=%s\n' "$?"
id -un
```

Illustrative output:

```text
learner
status=0
learner
```

The last command should yield the same name when both commands execute with equivalent credentials and name lookup is stable. If either fails, record it independently; do not assume that a later successful command fixes the earlier failure. Your actual account name will usually differ from the example.

## 6. Inspect numeric user and group IDs with `id`

### 6.1 Syntax and selection

```text
id [OPTION]... [USER]...
```

This GNU synopsis allows named-user lookup. For this lesson, **omit the user operand** to inspect the current execution credentials. Querying a named account instead consults configured account/group information and may not describe the groups of an already-running process. Do not enumerate other accounts.

| Command | Result |
|---|---|
| `id` | Summary of real IDs, effective IDs when different, groups and possibly additional context |
| `id -u` | Effective UID as a number |
| `id -ur` | Real UID as a number |
| `id -un` | Effective user name |
| `id -g` | Effective GID as a number |
| `id -gr` | Real GID as a number |
| `id -gn` | Effective group name |
| `id -G` | Group-ID list including applicable primary and supplementary IDs |
| `id -Gn` | Corresponding group names |

In GNU `id`, `-n` selects names and `-r` selects real rather than effective IDs when used with appropriate selection options. Capital `-G` is not lowercase `-g`. `id -G` is not a count and must not be used as one.

### 6.2 Guided experiment B — credential summary

```bash
id
id -u
id -ur
id -g
id -gr
```

Illustrative output for an ordinary account:

```text
uid=1001(learner) gid=1001(learners) groups=1001(learners),2000(dataset-readers)
1001
1001
1001
1001
```

Interpretation:

- The numeric UID 1001 represents the account labeled `learner` in this fictional system.
- The primary GID here is 1001, labeled `learners`. UID and GID are separate identifier spaces even when the numbers match.
- Group 2000 is an additional group in this example. Its label suggests a purpose, but the name alone does not prove access to a dataset.
- In this example the real and effective IDs match; that is not a universal rule.

### 6.3 Guided experiment C — group and name views

```bash
id -un
id -gn
id -G
id -Gn
```

Compare the number view with the name view. Do not publish the raw group list: group names can disclose organizational roles or sensitive infrastructure access. Group order and values vary. If a name is unresolved, the numeric result may still be available; preserve the diagnostic and status rather than assuming every identifier can be translated.

### 6.4 Guided experiment D — controlled option failure

After confirming this is GNU `id`, use a deliberately unsupported option. This does not query another account or change credentials.

```bash
id --lesson06-invalid-option
printf 'status=%s\n' "$?"
```

Expected: a diagnostic and a nonzero status. The exact message may differ by language or version. This is an intentional negative test; it does not mean the current UID is invalid. A following `printf` reports the saved status as text but has its own exit status, as explained in lesson 04.

## 7. Inspect the current hostname

### 7.1 What a hostname represents

A hostname is a configurable label of the system or node as seen by the current execution context. Linux isolates hostname information through UTS namespaces, which are a kernel mechanism for presenting distinct system names to different sets of processes. You do not need to create or modify namespaces here.

The same machine can host containers with different hostnames. Distinct machines can use the same hostname. A hostname may be a short name or contain dots, but neither appearance proves DNS resolution, ownership, physical location, or uniqueness.

### 7.2 Safe use and command syntax

Use only the no-argument form of `hostname` for inspection. Some implementations accept an operand or special flags to change system identity; this is not part of this lesson. Never provide a new name, edit `/etc/hostname`, or try a privileged change. The installed `hostname` program may come from a package other than GNU Coreutils.

`uname -n` is a useful alternative for reading the current node name. If `hostname` is unavailable, use this alternative without installing software merely for the exercise.

### 7.3 Guided experiment E — compare node names

```bash
hostname
printf 'status=%s\n' "$?"
uname -n
```

Illustrative output:

```text
lab-node-a
status=0
lab-node-a
```

Run `hostname` only when the utility is available. If missing, execute `uname -n` separately and mark the comparison pending. For the usual Linux utilities running in the same UTS namespace without concurrent hostname changes, the two observations agree. If they disagree, confirm command resolution, implementation, current environment and individual statuses. Do not rename anything to force agreement.

Do not use network-address or FQDN discovery flags here; those are outside the required task and can involve additional resolver or interface information. The networking module owns the detailed subject.

## 8. Inspect the running kernel and reported architecture with `uname`

### 8.1 Mechanism and syntax

The Linux kernel exposes system information through the `uname` system-call interface. The command-line utility uses operating-system interfaces and formats selected fields for display. This is a report of the current execution environment, not a comprehensive physical-machine inventory.

```text
uname [OPTION]...
```

| GNU option | Meaning | Illustrative value |
|---|---|---|
| `-s` | Kernel name (also default with no options) | `Linux` |
| `-n` | Node name | `lab-node-a` |
| `-r` | Kernel release | `6.8.0-40-generic` |
| `-v` | Kernel build/version information | build string, varies |
| `-m` | Reported machine hardware name | `x86_64` |
| `-o` | Operating-system designation, GNU option | `GNU/Linux` |
| `-a` | Combined information; may expose hostname and build details | several fields |

GNU `-p` and `-i` are nonportable and may return `unknown`; they are not needed in this lesson. Do not rely on `-o` or GNU long options in every implementation. Use the individual flags for controlled inspection instead of treating `uname -a` as a structured inventory format.

### 8.2 Guided experiment F — distinguish kernel name, release and architecture

```bash
uname
uname -s
uname -r
uname -m
uname -srm
```

Illustrative output:

```text
Linux
Linux
6.8.0-40-generic
x86_64
Linux 6.8.0-40-generic x86_64
```

For GNU `uname`, the output fields are selected in its documented fixed order, not in the order in which options were typed. Inspect the separate fields when precision matters. Use the combined form as a compact summary for a human, not a general-purpose parser.

### 8.3 Guided experiment G — version is not release

```bash
uname -r
uname -v
uname --version
```

The first command reports the running kernel's release string. The second can contain build identifiers and build timestamps. The third, when supported by GNU `uname`, describes the utility program's own version, not the kernel. Do not infer a security patch status solely from the apparent kernel number: vendors may backport fixes or use custom release suffixes.

### 8.4 Machine architecture and executable compatibility

Common reported values include `x86_64` (64-bit x86 architecture) and `aarch64` (64-bit Arm architecture). Actual values vary by platform and compatibility/emulation settings. A download portal may use `amd64` or `arm64` as package labels; check that vendor's meaning rather than blindly rewriting strings.

Imagine a vendor provides two Linux executables: one for x86-64 and one for 64-bit Arm. Your lab reports `aarch64`. The Arm build is the initial candidate, but you still must verify the vendor's architecture mapping, executable ABI, user-space libraries, minimum kernel requirements, distribution support and provenance. An emulation layer can also change whether a different build runs.

`uname -m` alone does **not** establish CPU model, core count, memory capacity, GPU model, CUDA compatibility, instruction extensions or even every property of a process's userspace ABI. Detailed hardware and performance inspection is deferred. Do not download or execute an arbitrary binary for this exercise.

## 9. Identify the distribution using os-release

### 9.1 Why the kernel release is not the distribution release

A distribution bundles user-space components, package management and operating-system defaults. A kernel can be updated independently of user space. Multiple distributions can use kernels with similar release numbers. The filesystem visible to a container may describe Debian or Ubuntu while the underlying kernel is provided by a different host environment.

The `os-release` metadata file records distribution/OS identification supplied by the OS vendor or image builder. It is not a kernel query and is not a cryptographically attested identity.

### 9.2 Guided experiment H — inspect the standard file

If `/etc/os-release` exists in the admitted system and is a trusted regular file or normal symlink to the vendor file, read it privately:

```bash
cat /etc/os-release
printf 'status=%s\n' "$?"
```

Illustrative excerpt (not a current measurement):

```text
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
ID=ubuntu
ID_LIKE=debian
VERSION_CODENAME=noble
```

| Key | Interpretation |
|---|---|
| `PRETTY_NAME` | Human-readable display label |
| `NAME` | OS name, normally without version |
| `ID` | Machine-oriented distribution identifier |
| `VERSION_ID` | Release identifier for programmatic use, if present |
| `ID_LIKE` | Related distributions, if supplied; not an assertion of full compatibility |
| `VERSION` / `VERSION_CODENAME` | Descriptive release information, where supplied |

The file uses key/value syntax and can contain quoted values with spaces, comments and optional fields. Do not assume a fixed order or that every field is present. For a human inventory, select the fields by their keys rather than their line numbers. `VERSION_ID` can be absent, for example on some rolling-release distributions. Record absent fields as unknown; do not invent a version.

### 9.3 Correct fallback behavior

1. If `/etc/os-release` exists, use that file alone. If unreadable or malformed, record the issue; do not quietly substitute other data as though it came from the primary file.
2. Only if the primary file is missing, look for `/usr/lib/os-release`.
3. If the fallback exists and is trusted/readable, read it with `cat /usr/lib/os-release`.
4. If neither is available, record distribution metadata as unknown and consult the approved distribution documentation or image manifest.

A symlink from `/etc/os-release` to `/usr/lib/os-release` is normal. Do not concatenate the files, change the symlink, edit the content, or source an untrusted metadata file as shell code. Even though the format resembles shell variable assignments, a hostile file may not obey its specification. Manual inspection suffices now; robust parsing is deferred to later programming/data-processing lessons.

### 9.4 Worked reasoning: separate independent observations

Suppose a lab displays the following **illustrative** results:

| Observation | Result | Supported conclusion |
|---|---|---|
| `whoami` | `learner` | Effective UID resolved to that name in the current context |
| `uname -n` | `lab-node-a` | Node label visible to this command |
| `uname -r` | `6.8.0-40-generic` | Running kernel reports that release |
| `uname -m` | `x86_64` | Reported machine architecture |
| `os-release` → `ID`, `VERSION_ID` | `ubuntu`, `24.04` | Visible vendor metadata identifies Ubuntu 24.04 |

These observations are compatible with multiple deployment types. They do not prove a particular laptop model, ownership, remote host, or installation date. The independent admission record supplies the known boundary; if it is unavailable, leave it unknown.

## 10. Guided integration — a minimal environment inventory

### 10.1 Collect precise, local observations

Prerequisites: authorized normal-user Bash, lesson 02 admission record, known trusted standard metadata files and the documented command implementations. Start in the admitted lab; no fixture creation or file writes are necessary. Execute each line separately, stop on unexpected error, and keep the raw output private.

```bash
whoami
id -u
id -g
uname -srm
uname -n
cat /etc/os-release
```

This is the roadmap's core inspection sequence for the normal case where the primary metadata file exists. If it is absent, follow section 9.3 instead. If a UID is 0, stop as specified in section 2.1. Check group IDs and `hostname` separately using sections 6–7.

Confirm the current shell independently:

```bash
printf 'Bash version=%s\n' "$BASH_VERSION"
```

`BASH_VERSION` is a Bash variable; its value does not establish the distribution or kernel version. An empty value in another shell should not be interpreted as a missing Linux kernel.

### 10.2 Build a sanitized manifest

Use a manual table in your private learning notes. Share only the minimum needed for the exercise. A manifest describes the observed environment at collection time; it is not an attestation of all future executions.

| Field | Example sanitized entry | Verification method |
|---|---|---|
| Evidence type | illustrative | Replace with observed (learner lab) only after execution |
| Environment type | WSL 2 (admission record confirms) | Lesson 02; not inferred from a label |
| Effective identity | normal-user; name redacted | `whoami`, `id -u` |
| Group information | IDs checked; group names/values redacted | `id`, `id -g`, `id -G` |
| Node label | `[HOST-REDACTED]` | `hostname`, `uname -n` comparison |
| Kernel name / release | Linux / approved disclosure or redacted | `uname -s`, `uname -r` |
| Reported architecture | x86_64 | `uname -m` |
| Distribution | ubuntu / 24.04 | approved `ID` and `VERSION_ID` fields |
| Metadata source | `/etc/os-release` | record actual selected file |
| Shell | Bash; version checked | `$BASH_VERSION` |
| Execution statuses | each recorded separately | immediate `$?` or local evidence |
| Unknowns | physical host, GPU, full permissions | not measured by these commands |

All example entries are illustrative, including the WSL choice. For real incident reports, share exact versions only with authorized recipients who need them; build strings and patch levels can also reveal operational details. Redact username, group names, raw UIDs/GIDs where unnecessary, hostname, IP, private paths, organization labels, machine identifiers and credentials. Do not share a full shell history, environment dump, raw `/etc/passwd`, or unrelated terminal screen captures. A hash of a short hostname is not reliable anonymization. Use a neutral label instead.

### 10.3 Cross-check the inventory

- Effective name from `whoami` vs `id -un` (if both succeed).
- Real vs effective numeric IDs: explain equal or differing values; do not attempt to alter them.
- `hostname` vs `uname -n` when both available.
- Separate `uname -s`, `-r`, `-m` vs combined `uname -srm`.
- OS metadata source and field names: distinguish release value from kernel release.
- Verify the learner's own approved boundary independently. Neither the label nor a release suffix is conclusive proof.

A mismatch is a reason to investigate or stop, not to modify configuration. Use lesson 05's documentation workflow to confirm utility-specific behavior.

## 11. Environment compatibility and engineering trade-offs

| Environment | Kernel and architecture observation | Distribution and identity observation |
|---|---|---|
| Native Linux | Usually current host kernel; reported machine type | Local user-space distribution and current credentials |
| Linux guest VM | Guest kernel; guest-visible architecture | Guest filesystem, accounts and node label |
| WSL 2 | Linux kernel in managed VM; kernel suffix may indicate WSL | Installed distribution's user space and Linux account; Windows account is a different identity |
| Ordinary Linux container | Usually shared host kernel; compatibility settings may affect reports | Image filesystem and namespaces; UID and hostname can be mapped or isolated |
| Minimal/restricted image | Some utilities may be absent | Missing metadata or name mapping; record unknowns |

These are typical relationships, not identification tests. WSL 1 has a different implementation from WSL 2; do not apply the managed-VM model to WSL 1. If authorized to check WSL configuration, use the Windows-side procedure from lesson 02. It is not required to run a host-side command for this lesson. Do not create a VM, container or new installation just to compare outputs.

### Trade-offs

- Read-only inspection is inexpensive and useful for debugging, but information disclosure still matters.
- Human-readable summaries are convenient, yet selected individual fields make automation less ambiguous.
- An installed distribution label helps choose documentation, but does not guarantee particular package versions or kernel features.
- Numeric IDs remain informative when name services fail, but do not reveal all privileges.
- Collect only what is needed. Additional host and hardware inventory increases disclosure and operational complexity.

## 12. Real-world engineering applications

| Discipline | Example application | Appropriate conclusion |
|---|---|---|
| Software engineering / backend | A binary fails after deployment | Check machine type, kernel and distribution; then investigate executable format and dependencies |
| DevOps / SRE | A build job runs in an unexpected environment | Compare sanitized inventory against the approved CI runner manifest; stop unsafe changes |
| Data engineering | A pipeline cannot read its staging directory | Check the current process identity and groups; inspect permissions later, without escalating blindly |
| ML / MLOps | Training works in one image but fails in another | Record kernel and user-space release separately; verify Python, libraries and device compatibility independently |
| AI infrastructure | A GPU-enabled workload runs on a Linux node | Architecture and kernel are context only; GPU visibility, driver and runtime compatibility require separate checks |
| Solution delivery | A customer reports an environment mismatch | Request minimum authorized diagnostic fields, not raw full host inventories |

Example: A CI job displays Linux as its kernel name and Debian as its distribution. A developer expected Ubuntu because their laptop uses Ubuntu. Both are plausible observations: the CI image may be Debian. Confirm the runner and image configuration before changing installation commands. Do not treat the laptop's distribution as evidence about the runner.

## 13. Common mistakes and troubleshooting

| Symptom or misconception | Investigation | Safe response |
|---|---|---|
| `whoami` shows an unexpected name | Verify `id -u`, `id -un`, lab admission | Stop if wrong or privileged context; reopen the correct authorized shell |
| Numeric UID is shown but name lookup fails | Inspect numeric `id -u`; check statuses | Record unresolved mapping; do not edit account databases |
| `id -G` contains several values | Distinguish effective group and group list | Interpret as memberships, not guaranteed access or count |
| `hostname` missing | Check local documentation and command availability | Use `uname -n`; mark direct test pending |
| Hostname differs from a prompt or another session | Check current boundary, command resolution and labels | Verify authorization; never rename to match a prompt |
| `uname -r` looks unlike Ubuntu version | Compare with os-release separately | Treat kernel and distro release as independent |
| `uname --version` shows Coreutils | Identify the utility version | Use `uname -r` for running kernel release |
| `uname -m` says x86_64 | Architecture is not full hardware inventory | Verify executable requirements and device visibility separately |
| Primary os-release absent | Apply defined fallback | Use only fallback when primary missing; record source |
| os-release present but inaccessible | Record actual failure and context | Do not use privilege escalation or silently merge files |
| Unsupported GNU option | Consult local help/official implementation docs | Use a supported option or mark the exercise pending |

Troubleshooting order: stop changes → verify authorized boundary and account → identify the utility → verify syntax → inspect individual status and outputs → compare independent observations → document limitations or escalate to the authorized lab owner.

## 14. Independent practice and mastery gate

Complete these tasks after the guided work, using your own authorized environment. Do not copy the illustrative output into your results. No complete answer key is provided.

### 14.1 Knowledge reasoning

1. Explain why a username and a UID are not the same type of information. How can two unrelated systems use the same UID?
2. Explain the difference between a real UID and an effective UID. Why does an effective UID not describe every permission decision?
3. Explain why `uname -n` cannot prove physical host identity.
4. Explain why `uname -r`, `uname -v` and `uname --version` answer different questions.
5. Given a reported architecture of `aarch64`, identify the checks needed before selecting an executable. What remains unknown?
6. Explain how a Debian container can report a kernel provided by a different Linux distribution.
7. Explain what to do when the primary os-release file is missing versus present but unreadable.

### 14.2 Independent practical tasks

| Task | Evidence required |
|---|---|
| P1 — Verify current credentials using two methods | Sanitized effective identity, numeric root/non-root classification, real/effective interpretation and command statuses |
| P2 — Inspect group information | Effective GID vs group list distinction, sanitized record; no unrelated account lookups |
| P3 — Compare node names | Same/different or pending observation from both commands; explanation of namespace limitation |
| P4 — Inspect kernel and machine type | Separate fields, combined observation, and distinction between kernel release and utility version |
| P5 — Identify distribution | Selected metadata path, ID and VERSION_ID or explicitly unknown values; explain fallback on paper |
| P6 — Investigate a controlled failure | An unsupported read-only option verified against documentation, nonzero status and interpretation |
| P7 — Build a shareable manifest | Redacted inventory, independent boundary evidence, unknowns and no exposed identifiers |

For P5, simulate missing/permission-denied cases on paper. Never remove, rename or modify system os-release files to create a failure. For P6, use only a documented safe inspection utility after reviewing its syntax; do not experiment with hostname arguments or untrusted commands.

### 14.3 Evidence record and cleanup

For every practical activity, record the task, command, local utility version where applicable, predicted result, observed status and output interpretation, safety boundary, any limitation and remediation. Label actual learner results **observed (learner lab)**; keep illustrative, documented and simulated results distinct. A skipped or unavailable live test is pending, not a pass.

All inspection examples leave the lab's file contents and configuration unchanged by design. No exercise-generated temporary files require cleanup. If you independently saved notes, retain only sanitized notes in the approved workspace and follow lesson 02's exact cleanup policy. Do not delete system files, clear history to hide evidence, or modify credentials.

### 14.4 Proposed mastery checkpoint

This lesson-level checkpoint is a learning aid, not an additional numerical curriculum mandate.

| Mandatory capability | Pass evidence |
|---|---|
| Safe identity check | Admitted normal-user environment verified; no privileged or unauthorized operation |
| Conceptual understanding | All seven knowledge questions answered accurately in your own words |
| Command selection | Independently choose the correct inspection method for P1–P6, with actual statuses and interpretations |
| Inventory quality | P7 includes all required fields or explicit unknowns, with accurate scope and redaction |
| Failure reasoning | Explain why nonzero status or absent metadata does not justify escalation |
| Independence | Reproduce inspection using local/official documentation without copying the example answers |

If a tool is unavailable, use the documented alternative when appropriate and keep the tool-specific live competency pending. Remediate gaps with the corresponding prior lesson. A privacy breach, unknown execution boundary, root execution, or unsafe state change blocks practical progression until resolved. Do not claim mastery solely because you read this file or obtained status zero.

## 15. Key takeaways and next lesson

- `whoami` reports an effective account name; `id` provides numeric and named credential information. Names and numeric identifiers are local to their context.
- `hostname` without operands and `uname -n` inspect the visible node label, not a trusted physical host identity.
- `uname -s`, `uname -r` and `uname -m` report the kernel name, running release and machine type; they do not establish distribution release or GPU capabilities.
- `/etc/os-release` describes the visible operating environment; use `/usr/lib/os-release` only when the primary file is missing. Do not merge or execute metadata.
- Reproducible engineering requires accurate evidence, careful interpretation and privacy-aware documentation.

This concludes SC01. Next: [07 — pwd, ls, cd and directory navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md). Carry forward the environment admission and identity evidence; verify the working directory before any file operations. Apply your documentation and navigation skills in [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) after completing its prerequisites. Later [lesson 12](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) develops file/path inspection, and [lesson 13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) develops command resolution. Subsequent system-administration lessons own permissions and account administration; performance lessons own detailed hardware and resource diagnosis.
