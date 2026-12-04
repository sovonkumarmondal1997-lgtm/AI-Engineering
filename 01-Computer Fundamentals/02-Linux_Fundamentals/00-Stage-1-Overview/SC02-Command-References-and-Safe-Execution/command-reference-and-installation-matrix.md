# Command Reference and Installation Matrix

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC02-Command-References-and-Safe-Execution/`  
**Version:** 1.0 review candidate — release-specific provider verification required before installation; see the separate review report for authoring status.

## 1. Purpose and how to use this file

Linux engineering is not about memorizing hundreds of commands or installing every tool. It is about selecting a tool that meets a specific requirement, understanding what the local implementation actually does, and proving the result without exceeding the permitted boundary. This is the stage-wide lookup reference. It is not a shell command script, an installation manifest, or permission to execute all listed commands. The numbered lessons, labs and project acceptance criteria remain the authority for practical work.

After using this file you should be able to identify the command appropriate to a task, distinguish a Bash builtin from an external executable, find its package and documentation, evaluate its version and environment constraints, classify its operation, and independently verify its availability. You should be able to decide whether a missing tool actually blocks a lab and whether a permitted alternative is adequate. This contributes to G5 (references) and G6 (tooling); it does not by itself pass the safety, lab admission or final replay gates.

**Prerequisites:** [learning plan](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md), [lab setup and admission](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md), [Stage 0 transition](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) and [safe-command execution policy](safe-command-execution-policy.md). The policy is a required reference before actions; if not yet available, follow the already established safety classes in the lab setup guide and do not proceed with unapproved changes. See the [official documentation register](official-linux-reference-and-documentation-register.md) for deeper source navigation and the [mastery tracker](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) for evidence recording.

Use the matrix in this order:

1. Locate the task's original module/lesson number. Read that lesson before practical execution.
2. Inspect the local shell, distribution, release, architecture, account and available command. Do not invoke an unknown command just to check it exists.
3. Confirm the provider and implementation; compare the installed version and documentation with the flags required by the lesson.
4. Check the row's environment and operation classifications. Classify the actual invocation, arguments, input, target, output and downstream side effects, not merely the command name.
5. If missing, determine whether the tool is needed now. If yes, check the exact package and release metadata, authorization, transaction scope, cost and recovery. Install only the minimal approved package through the distribution-supported route in §4.
6. Verify availability and, where admitted, an independent bounded test with synthetic data. Record actual observations and limitations. Stop on unexpected behavior rather than escalating privileges or retrying blindly.

### 1.1 Curriculum map

| ID | Exact module | Matrix responsibility |
|---|---|---|
| 00 | `00-Stage-1-Overview/` | Basic identity, shell lookup, help and environment inventory; no bulk installation. |
| 01 | `01-Linux-Fundamentals-and-Command-Line/` | Shell, navigation, streams, file operations, sessions, editing and reliable Bash. |
| 02 | `02-Linux-Filesystem-and-System-Administration/` | Filesystems, users, permissions, packages, services, backups, recovery and storage. |
| 03 | `03-Linux-Text-and-Data-Processing/` | Text, structured data, safe pipelines, formats and integrity. |
| 04 | `04-Linux-Networking-and-Remote-Server-Management/` | Network diagnostics, HTTP/TLS, SSH, transfers, private connectivity and firewalls. |
| 05 | `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Process, CPU, RAM, I/O, tracing, devices, accelerator metrics and incident work. |
| 06 | `06-Integrated-Capstone-and-Linux-Readiness/` | Reuse selected commands from 01–05 for integrated exercises; no independent package bundle. |

A reference like `03:28-30` means the numbered lessons 28 through 30 inside Module 03, regardless of subcategory listing order. Semicolons separate modules; commas separate lesson numbers. Supporting commands not explicitly named in a filename are practical reference candidates, not additional compulsory lessons. The inventory in §11 preserves original subcategory names and numbering.

## 2. Understand the command execution model

```text
Terminal / TTY
    -> Bash parses input, expansions, redirections and operators
       -> alias / reserved word / function / builtin, as applicable
       -> external program resolved through PATH or an explicit path
          -> libraries, kernel interfaces, files, services, devices or remote endpoints
       -> output, exit status, and possible state changes
```

A builtin is implemented inside the shell. For example, `cd` must change the current shell's working directory; an external child normally cannot change its parent's working directory. `printf`, `pwd`, `test`, `kill`, `true` and `false` can have both builtin and external implementations. `time` may be a shell keyword or an external timing program. Keywords and shell syntax (`if`, `[[`, `|`, `>`, `&&`, `$(...)`, arrays, expansions) are not standalone packages. `which` is not an authoritative description of every shell's resolution: aliases, functions and cached paths matter. Consult `type -a` and `command -v` first.

A binary on disk may not be runnable: it can lack execute permission, a compatible architecture, interpreter, dynamic library, device, service or permission. The package database may also report an installed package whose executable is shadowed by another implementation in PATH. A valid version or help response proves only a limited capability, not operational correctness.

### 2.1 Inspect without installing

Run in your already admitted Bash environment, line by line. Do not copy a terminal prompt. Record privately and redact identifiers before sharing.

```bash
id -u
uname -srm
cat /etc/os-release
bash --version
type -a cd printf ls
command -v jq
```

If UID is 0, stop before live practice and use the approved normal account. `command -v jq` may return nonzero if missing; that is a lookup result, not an instruction to install. `type -a` can reveal paths or function definitions; redact sensitive values. The distribution release and Bash version are distinct. To compare implementations, inspect `help printf` for the Bash builtin and `man 1 printf` for the external program if available. For known trusted GNU tools, `ls --version` and `ls --help` are appropriate; do not assume every command accepts `--version` or `--help`. Use the documented section, for example `man 1 systemctl` where installed.

```bash
help cd
command -v ls
ls --version
```

Press `q` to leave the usual man/less pager. Manual section 1 generally covers user commands, 5 file formats, 8 administration, 2 system calls and 3 library functions; other sections exist. A manual may be absent or from a different installed version. Match the installed implementation before relying on upstream flags.

## 3. Matrix conventions, environment and safety

The baseline is a supported Ubuntu LTS with Bash and GNU utilities; Ubuntu 24.04 LTS (Noble) is a concrete package-catalog reference, not a requirement to downgrade or a claim it is the newest release. Debian and Fedora are alternative routes. Fedora column names are lookup candidates for the supported release in use; Debian commonly shares Ubuntu package families but splits and names can differ. Do not transfer package names across distributions without validation. Entries identify likely providers, not guarantees that every binary is preinstalled, available for your architecture, or in enabled repositories. A package candidate becomes approved only after the exact command-to-file mapping, release, architecture, repository and version are verified locally or in the release's authoritative package file list. For vendor-specific tools the provider remains conditional; never guess a package suffix or driver version.

| Field | Meaning |
|---|---|
| Type B / E / M | Bash builtin / external executable / multiple or keyword+external; check actual resolution. |
| Availability K / O / H | Common base or core capability (not guaranteed present) / install only when needed / conditional system, device, advanced or environment-specific tool. Mixed rows have mixed status. |
| Privilege | Normal = ordinary authorized user; read = access to approved input; owner = authorized owner of target; admin = explicit policy and administrator approval; capability = depends on kernel/service/security policy. No implied authority. |
| A | Observation: inspect approved state, avoid secret disclosure and bound resource use. |
| B | Bounded mutation: shell/session or approved synthetic workspace changes, with exact target and recovery. |
| C | Privileged/system-wide or service/remote changes: defer to specifically admitted activity, explicit authorization and recovery. |
| D | High impact, arbitrary execution, destructive, untrusted, or potentially broad actions: prohibited in orientation; later exercises require their own explicit safeguards or simulation. |

Multiple safety classes mean the **operation** selects the class. For example `find` with a bounded name predicate may be A; a deletion action may be D. Even observation can generate network traffic, update a cache, reveal sensitive information or consume resources. Treat uncertainty as a stop condition. A command with a redirection, pipeline or substitution inherits the hazards of all stages, including destination overwrite. No untrusted scripts, privilege escalation to fix unknown errors, or risky commands just to demonstrate availability.

| Env code | Compatible environment and limitation |
|---|---|
| L | Basic Linux user space: native approved Linux, Ubuntu VM, WSL 2 or compatible container, subject to installed implementation and workspace policy. |
| T | Interactive terminal/session required; terminal emulation and TTY features vary. |
| V | Prefer disposable independent VM for system-wide or recovery operations; observation on approved native Linux may be allowed. WSL/container not equivalent. |
| S | Requires actual running service manager/daemon, systemd and/or journal where relevant; WSL support depends on version/configuration, containers may lack them. |
| N | Authorized network and specific peer/interface required for network actions; offline fixture if blocked; local lookup may be possible without peer. |
| H | Hardware, kernel feature, driver, capabilities or virtual device required; use recorded data if not available. |

All matrix rows inherit the verification and installation workflows in §4–5. For a row with multiple commands, verify each individually; the provider names correspond in order where separated by semicolons, and alternatives are not exact substitutes unless explicitly established. Entries with two providers joined by `+` or `or` require implementation selection. `not native` means do not install the other distribution's manager merely for a lesson. `provider check` or conditional vendor route means the exact binary package must be confirmed before use. Alternatives preserve the learning objective only if the owning lesson permits them.

## 4. Safe package discovery and installation routes

### 4.1 Before any transaction

Use the official release-specific package search and local metadata. For Ubuntu, [Ubuntu Packages](https://packages.ubuntu.com/) supports searching by package name and contents. For Debian, [Debian Packages](https://packages.debian.org/) is the analogous catalog. For Fedora use [Fedora Packages](https://packages.fedoraproject.org/). These are functional package discovery links, not third-party download instructions. Check the actual distribution, architecture, repository component and support lifecycle. Do not add repositories or mix distributions merely because a command is missing. Repositories may be disabled by policy; accept a recorded limitation. Inspect package dependencies, download and installed size, available disk, service activation, privilege and rollback plan. A package install can start a service even when you only wanted its executable. Repository authentication is a trust check, not a proof every package is harmless. Never bypass signature verification.

### 4.2 Ubuntu/Debian (APT and dpkg)

The example uses `jq` only to show the workflow. This is not a requirement to install it in orientation. Run these metadata checks only on the admitted Debian-family environment; local metadata can be stale or absent. `dpkg-query` reports installed state; `apt-cache` reports the package metadata currently cached. An installed package and a repository candidate are different.

```bash
command -v jq
apt-cache policy jq
apt-cache show jq
dpkg-query -W jq
```

If present, inspect the package's file list and the real command path; compare resolved path and provider (merged `/usr` aliases can complicate exact matches):

```bash
dpkg-query -L jq
command -v jq
```

For a missing tool, use the official package contents search to establish which binary package actually provides the executable. If `apt-file` is already available, its search can help; refreshing its indexes is a separate network/cache operation. Do not install it just for this reference. A named source package is not necessarily the binary package to install.

**Transaction rehearsal, only for a needed and authorized package:** APT's simulation option displays an intended dependency transaction without installing. It does not guarantee the final transaction will succeed or remain identical. Run under the normal user; simulation may miss configuration inaccessible to that user.

```bash
apt-get -s install jq
```

If the index is stale or missing, ask for permission to refresh it first. The following commands are **Class C, later authorized lab only**. They are examples of the package-manager route, not an orientation exercise. Run separately, recheck the plan after refresh, review prompts and decline unexpected changes. Do not use `-y`, `--allow-unauthenticated`, forced downgrades or unattended broad upgrades. Stop on signature, disk or dependency errors.

```bash
sudo apt update
```

Re-run `apt-cache policy jq` and `apt-get -s install jq` before any installation. Only if the exact candidate, size, dependencies and rollback plan have been approved:

```bash
sudo apt install jq
```

Afterwards verify `command -v jq`, `jq --version`, `dpkg-query -W jq` and the smallest approved functional test. Do not assume removing the package undoes dependency changes, created data or running services. If an update or installation fails, preserve the error and consult the distribution's official recovery procedure; do not delete lock files or manually edit the package database.

### 4.3 Fedora (DNF and RPM)

Use the installed version of DNF, not blindly DNF4 or DNF5 syntax from another release. `dnf --version` identifies the local interface. For DNF5, `dnf5 provides` can find an executable's owning candidate package. On systems exposing DNF5 via `dnf`, use that version's documented interface. The following queries can fetch repository metadata and write cache data, so network/cache authorization is needed. RPM queries inspect installed packages, not the available repository. Do not use `sudo` for discovery.

```bash
dnf --version
dnf provides jq
dnf info jq
rpm -q jq
```

For a known installed package, `rpm -ql jq` lists package files. Use `rpm -qf /usr/bin/jq` only if the actual executable is at that path; adjust to the locally verified path. Use a documented transaction preview, or review the proposed transaction and answer no. DNF5 supports `--assumeno`; verify it with installed help first. A negative response or unavailable package is not proof the command is unsafe or nonexistent. The following is an optional approved preview, not an installation:

```bash
dnf --assumeno install jq
```

Only after authorization and review, in the disposable approved guest:

```bash
sudo dnf install jq
```

Confirm actual package and executable versions, check dependencies and smallest safe functional behavior. Do not use `--allowerasing`, `--nogpgcheck`, arbitrary RPM downloads or automatic approvals to bypass a problem. DNF transaction history is useful evidence, but undo is not guaranteed to restore data or all prior versions. Use a proper recovery point.

### 4.4 Other environments and version requirements

- On WSL 2, install Linux user-space packages **inside the intended distribution**, not into Windows by pasting Linux commands into PowerShell. Host integration, mounts, networking, GPU and systemd capabilities need separate verification. Do not install Linux GPU kernel drivers in WSL merely to obtain telemetry; use the supported vendor/host route.
- In an approved container, the image may have no package manager, shell, man pages or init system. Do not mutate a production image or start privileged containers to obtain tools. Use a purpose-built local lab image or recorded outputs according to the owning lesson.
- For an offline learner, record absent tools and study the corresponding reference and synthetic output. If a command is mandatory to the live acceptance gate, mark that gate blocked until it can be demonstrated independently.
- No blanket tool-version minimum is imposed by the original tree. Use supported versions from trusted repositories; record exact installed version and flags needed for each lesson. Bash associative arrays require Bash 4 or later; Bash arrays, `[[` and `pipefail` are not portable POSIX shell syntax. GNU-specific flags such as `sort -V` and GNU `find`/`xargs` behavior are not universal. `awk` may resolve to mawk, gawk or another implementation; select gawk when a lesson needs GNU extensions. The two `yq` implementations are not interchangeable. Netcat variants have incompatible options; check help/manual. `perf` depends on the kernel and available counters; GPU tools depend on driver/runtime, device visibility and permissions. Modern SCP uses SFTP by default in OpenSSH 9.0+; verify your installed release and server compatibility. No unnecessary upgrades or driver installations to chase a version number.

## 5. Standard verification workflow for every row

1. Identify exact command token (for example `jq`, not `jq --version`), local environment, account and required capability.
2. In the admitted shell, use `type -a` and `command -v` with the name. For builtin/keyword use `help` and Bash manual. For external utility use its installed manual and documented version option if available. Do not run arbitrary `--help` on an unknown executable. Check the resolved executable's trusted provider and path before invocation; lookup alone does not establish authenticity.
3. For installed external commands, establish package ownership using `dpkg-query -S` or `rpm -qf` with the actual executable path (account for symlinks and merged `/usr`); cross-check against the package file list. If unmanaged, use its approved provenance register or mark it unverified. Compare installed version and candidate metadata. Never install a similarly named package by guesswork.
4. Verify runtime prerequisites: shell implementation, service state, kernel feature, permissions, file formats, device availability and network authorization. Check the expected exit status and output for the exact version. Use only an approved observational or bounded synthetic test. For C/D commands, availability is established by lookup, package metadata and docs; do not exercise risky modes in overview.
5. Record actual outcome with timestamp, source version, evidence class and blockers. If missing optional, defer. If missing required, document alternative or mark live activity blocked. A dry run or version string is not a successful functional test.

### 5.1 Safe sample inventory (no installation)

Run in Bash after admission. This only looks up names; it does not invoke any listed utility other than shell builtins. This is an illustration of a seven-row inventory, not observed results from your computer.

```bash
for tool in cd ls uname id mkdir jq rg; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: resolved\n' "$tool"
    else
        printf '%s: not resolved\n' "$tool"
    fi
done
```

Use `type -a` individually to distinguish builtins and external executables. `mkdir` is looked up only; no directory is created by the loop. Five core capabilities plus two conditional tools are representative, as in the roadmap. `jq` and `rg` missing is not a failure of orientation. A resolved alias, function or wrapper requires inspection; do not assume it is the intended binary.

## 6. Stage-wide command matrices

Each table below is a searchable reference, not a list of commands to run in order. Use §4 for installation by verified provider and §5 for per-command availability, version and provider verification. `K`, `O`, `H`, environment codes and A–D refer to §3. Package names are release-dependent provider candidates unless independently confirmed for your exact environment. For Class C/D entries, use lookup/docs only in this module.

### 6.1 Shell and command line — Module 01

| Lesson | Command(s) | Purpose | Ubuntu / Debian-family candidate | Fedora candidate | Availability / type | Class / privilege | Environment | Alternative | Caveat |
|---|---|---|---|---|---|---|---|---|---|
| 01:03,04,30,40 | `bash` | Bash interpreter; syntax checks and script execution | bash | bash | K / E | A/B/D / normal | L | sh (POSIX scripts only) | Executing a script runs its commands; -n checks syntax, not behavior; -x may expose secrets. |
| 01:03 | `sh` | POSIX-style shell invocation | dash (usual provider) | bash (usual provider) | K / E | A/B/D / normal | L | bash --posix (not identical) | Check actual symlink/provider; do not assume Bash features. |
| 01:05,13 | `help`; `type`; `command`; `hash` | Builtin help; resolve command type; lookup/invoke; cache executable paths | bash | bash | K / B | A/B/D / normal | L | type -a; command -v | Lookup is observational; invocation executes a command; hash changes shell cache. |
| 01:05 | `man`; `apropos`; `whatis` | Manual page reader; keyword search; short descriptions | man-db | man-db | O / E | A / normal | L | official online manual | Manual indexes and pages may be missing; exit pager with q. |
| 01:05 | `info` | GNU Info reader | info | info | O / E | A / normal | L | man or official manual | Info documents may be packaged separately. |
| 00;01:06;02:04 | `whoami`; `id`; `uname` | Effective user; user/group IDs; kernel and machine information | coreutils | coreutils | K / E | A / normal | L | /proc or OS metadata where applicable | Redact identifiers; kernel version is not distribution version. |
| 01:06;04:03 | `hostname` | Show hostname; changing it affects host configuration | hostname | hostname | K / E | A/C / normal/admin | L/V | hostnamectl where supported | No hostname changes in orientation. |
| 01:07 | `pwd`; `cd` | Current directory; change shell working directory | bash + coreutils (pwd) | bash + coreutils (pwd) | K / M | A/B / normal | L | pwd -P | cd affects current shell; external pwd can differ in logical path behavior. |
| 01:07 | `ls` | List directory entries and metadata | coreutils | coreutils | K / E | A / normal | L | find on approved directory | Do not parse ls output as a filename protocol. |
| 01:09 | `mkdir`; `rmdir`; `touch`; `mktemp` | Create directory; remove empty directory; update timestamps/create file; create unique temporary object | coreutils | coreutils | K / E | B/D / owner | L | existing admitted workspace | rmdir removes entries; touch can alter existing files; mktemp -u does not create safely. |
| 01:10;02:38;03:37 | `cp`; `mv`; `ln`; `rm` | Copy; move/rename; link; remove | coreutils | coreutils | K / E | B/D / owner | L/V | manual approved restore or staging | Overwrite, symlink and recursive deletion hazards; mv across filesystems is not atomic. |
| 01:11;03:03 | `cat`; `tac`; `head`; `tail` | Read/concatenate; reverse line order; first/last records | coreutils | coreutils | K / E | A / read | L | less for preview | Avoid binary/secret dumps and unbounded tail follow; redirection changes state. |
| 01:11 | `less` | Interactive pager | less | less | O / E | A/D / read | L | head, tail | Pager can invoke shell/editor or output files; no untrusted input or shell escapes in restricted contexts. |
| 01:11 | `more` | Basic pager | util-linux | util-linux | K / E | A/D / read | L | less | Implementation and escape capabilities vary. |
| 01:12;03:01 | `file` | Identify likely file format | file | file | O / E | A / read | L | od for byte inspection | Heuristic result, not proof of safety; use synthetic files. |
| 01:12;02:03 | `stat`; `readlink`; `realpath` | File metadata; symlink target; canonical path | coreutils | coreutils | K / E | A / read | L | pwd -P for current directory | Canonical path does not by itself prove mount or authorization boundary. |
| 01:13 | `which` | External PATH lookup | debianutils | which | O / E | A / normal | L | command -v; type -a | Not reliable for all shell aliases/functions; package provider varies. |
| 01:13 | `whereis` | Locate binary/source/manual paths | util-linux | util-linux | K / E | A / normal | L | type -a | Not equivalent to actual shell resolution. |
| 01:18;03:20 | `tee` | Copy stream to stdout and file(s) | coreutils | coreutils | K / E | B/D / owner | L | redirect to new file | Default truncates existing target; no sudo pipelines in orientation. |
| 01:19,32,35 | `true`; `false`; `test`; `[`; `exit`; `return` | Success/failure status; conditions; end shell/script or function | bash + coreutils (true,false,test,[) | bash + coreutils (true,false,test,[) | K / M | A/B / normal | L | Bash [[ for Bash-only conditions | Exit terminates context; nonzero can mean ordinary false result. |
| 01:20,21 | `export`; `unset`; `set`; `declare`; `local` | Export variables; unset names; change options/parameters; declare variables; function scope | bash | bash | K / B | B/D / normal | L | subshell for temporary state | set with no arguments can reveal secrets; exported variables inherited by children. |
| 01:20,21 | `env`; `printenv` | Inspect environment or run with modified environment; print variables | coreutils | coreutils | K / E | A/D / normal | L | printf selected nonsecret variable | Avoid dumping full environments; env can execute arbitrary program. |
| 01:21;03:01 | `locale`; `localedef` | Inspect locale; generate locale definitions | libc-bin | glibc-common (provider varies) | K / E | A/C / normal/admin | L/V | LC_ALL=C for approved byte-oriented task | Do not alter host locale to fix a single pipeline. |
| 01:22,23,30 | `source`; `.`; `history`; `alias`; `unalias`; `bind`; `complete` | Execute sourced script; shell history; define/remove aliases; key bindings/completion | bash | bash | K / B | A/B/D / normal | L | fresh shell; type -a | Sourcing executes in current shell; history may hold secrets; never source unknown file. |
| 01:25 | `jobs`; `bg`; `fg`; `disown`; `wait` | List jobs; resume background/foreground; remove job from job table; wait for child | bash | bash | K / B | A/B/D / own job | L | ps for process observation | Job control needs suitable shell/TTY; background jobs still consume resources. |
| 01:25 | `nohup` | Run program with hangup handling | coreutils | coreutils | K / E | B/D / normal | L | tmux or screen | May write nohup.out; not service supervision or guaranteed persistence. |
| 01:26;04:26 | `screen`; `tmux` | Persistent interactive sessions | screen; tmux | screen; tmux | O / E | B/D / own session | T | one approved foreground session | Separate packages; detached workloads can remain alive; avoid shared sockets. |
| 01:27;02:33 | `date` | Read time or set system clock | coreutils | coreutils | K / E | A/C / normal/admin | L/V | timedatectl for service-aware time status | Use read-only date; clock changes disrupt logs and TLS. |
| 01:27 | `cal` | Calendar display | ncal | util-linux (provider check) | O / E | A / normal | L | date for date display | Package split and options differ. |
| 01:28 | `printf`; `echo`; `read` | Formatted output; simple output; read input into shell variables | bash + coreutils (printf,echo) | bash + coreutils (printf,echo) | K / M | A/B / normal | L | printf for predictable formatting | Use literal format with arguments; read -r for raw backslashes; no secrets in output. |
| 01:29 | `clear`; `reset` | Clear terminal display; restore terminal mode | ncurses-bin | ncurses | O / E | B / own TTY | T | new terminal session | Not a secure erase of scrollback or history. |
| 01:29 | `stty`; `tty` | Inspect/change terminal settings; identify terminal | coreutils | coreutils | K / E | A/B / own TTY | T | new terminal; stty -a | Do not change other users' terminals. |
| 01:43 | `nano`; `vim` | Interactive text editors | nano; vim (vim-tiny alternative) | nano; vim-enhanced | O / E | B/D / owner | T | one available editor | Use synthetic copy; editor plugins and shell escapes can execute code. |
| 01:31,34,35,36,37,38,39 | `shift`; `break`; `continue`; `getopts`; `trap`; `shopt` | Advance args; loop control; parse options; signal cleanup; Bash options | bash | bash | K / B | B/D / normal | L | POSIX subset for portability | Trap cleanup must validate target; set options are not a full error-handling strategy. |
| 01:40 | `shellcheck` | Static shell script analysis | shellcheck | ShellCheck (case/provider check) | O / E | A / read | L | bash -n plus independent review (not equivalent) | Static lint cannot prove safe execution or correctness. |
| 01:42;03:26;04:08-10 | `python3` | Optional alternative for structured processing or a local demo service | python3 | python3 | O / E | B/D / normal | L | shell for simple tasks; recorded service | Not a Python course; code executes with caller authority; no pip install by default. |

### 6.2 Filesystem and administration — Module 02

| Lesson | Command(s) | Purpose | Ubuntu / Debian-family candidate | Fedora candidate | Availability / type | Class / privilege | Environment | Alternative | Caveat |
|---|---|---|---|---|---|---|---|---|---|
| 02:11;03:19 | `find` | Traverse and select filesystem entries | findutils | findutils | K / E | A/D / read/owner | L | approved directory listing | Only bounded search; -delete and -exec can mutate; NUL-delimited filenames for bulk work. |
| 02:12 | `locate`; `updatedb` | Query search index; rebuild index | plocate | plocate | O / E | A/C / normal/admin | V | find in approved subtree | Index can be stale or disclose paths; no global reindex during orientation. |
| 02:04;04:07 | `getent` | Query configured name-service databases | libc-bin | glibc-common (provider check) | K / E | A / normal | L/N | id or dig for different questions | May invoke external NSS services; don't dump user records. |
| 02:04 | `groups` | Display group memberships | coreutils | coreutils | K / E | A / normal | L | id | Current session may not reflect recent group changes. |
| 02:05 | `passwd` | Change password or inspect allowed status | passwd | passwd | K / E | A/C / own account/admin | V | approved account UI | Account changes only in later admitted VM; never record password. |
| 02:05 | `useradd`; `usermod`; `userdel`; `groupadd`; `groupmod`; `groupdel`; `gpasswd` | Manage local users/groups and memberships | passwd | shadow-utils | K / E | C/D / admin | V | inspect id/getent | User deletion and group changes can remove data/access; recovery and console required. |
| 02:06-08 | `chown`; `chgrp`; `chmod` | Change ownership, group, mode bits | coreutils | coreutils | K / E | B/C/D / owner/admin | L/V | stat, ls -l for inspection | Ownership changes may require admin; never broad recursive changes or 777 as fix. |
| 02:07 | `umask` | Show/set file creation mask | bash | bash | K / B | A/B / normal | L | stat on newly created file | Affects future creation, not existing permissions. |
| 02:09 | `getfacl`; `setfacl` | Read/write POSIX ACLs | acl | acl | O / E | A/B/C / read/owner/admin | L/V | stat (not equivalent) | Filesystem/mount must support ACLs; preserve original ACL before edit. |
| 02:10 | `sudo`; `visudo` | Execute permitted commands as another user; safely edit sudoers | sudo | sudo | K / E | C/D / explicit admin authorization | V | ordinary user observation | Policy and credentials required; visudo syntax check is not proof of safe policy. |
| 02:10 | `su` | Switch identity/session | util-linux | util-linux | K / E | C/D / authorized credentials | V | ordinary user | Do not enter root shell for beginner practice. |
| 02:13;05:36 | `df`; `du` | Filesystem free space/inodes; file tree space usage | coreutils | coreutils | K / E | A / read | L | stat for specific files | du can be expensive; df and du measure different things. |
| 02:14;05:17 | `lsblk`; `findmnt`; `blkid` | Block inventory; mount mapping; filesystem identifiers | util-linux | util-linux | K / E | A / normal/restricted metadata | V | /proc/self/mountinfo; df | blkid can be incomplete without privileges; no raw disk writes. |
| 02:15 | `mount`; `umount` | Attach/detach filesystem | mount | util-linux | K / E | A/C/D / admin or configured user | V | findmnt | Only approved virtual disk; read-only mount may still replay journal depending on filesystem. |
| 02:16,44 | `fdisk`; `lsblk`; `parted` | Partition inspection and editing | fdisk; util-linux; parted | util-linux; util-linux; parted | H / E | A/D / admin for device access | V | lsblk, recorded image | Install only selected utility; no physical disk edits; lsblk is observational. |
| 02:16,44 | `pvs`; `vgs`; `lvs`; `pvcreate`; `vgcreate`; `lvcreate` | LVM inventory and provisioning | lvm2 | lvm2 | H / E | A/D / admin | V | recorded LVM metadata | Only disposable virtual disks; creation changes metadata. |
| 02:16 | `mdadm` | Software RAID inspection/management | mdadm | mdadm | H / E | A/D / admin | V | recorded RAID output | Awareness only unless approved lab; RAID is not backup. |
| 02:17,44 | `fsck`; `mkfs` | Dispatch filesystem check/creation tools | util-linux (fsck/mkfs dispatchers) | util-linux | H / E | D / admin | V | recorded offline recovery | Actual checker/formatter depends on FS; never repair mounted filesystem blindly. |
| 02:17,44 | `e2fsck`; `mkfs.ext4` | Ext filesystem checking and creation | e2fsprogs | e2fsprogs | H / E | D / admin | V | recorded ext4 recovery | Offline disposable virtual disk only; verify identity and backup. |
| 02:18 | `sync` | Request buffered write synchronization | coreutils | coreutils | K / E | B/C / normal | L/V | application-specific durability discussion | May trigger I/O; not a universal guarantee of application durability. |
| 02:19 | `tar` | Create, list or extract archives | tar | tar | K / E | A/B/D / read/owner | L | zip for ZIP archives | List first; reject untrusted paths/links; extract into unique directory with quotas. |
| 02:20;03:32 | `gzip`; `gunzip`; `zcat`; `zgrep` | Compress/decompress; read/search gzip streams | gzip | gzip | K / E | A/B/D / read/owner | L | gzip -cd for approved input | Compression/decompression can replace files; bound expansion and output. |
| 02:20 | `bzip2`; `bzcat`; `bunzip2` | Bzip2 compression and stream reads | bzip2 | bzip2 | O / E | A/B/D / read/owner | L | gzip (different format) | Do not assume in-place changes preserve source. |
| 02:20 | `xz`; `xzcat`; `unxz` | XZ compression and stream reads | xz-utils | xz | O / E | A/B/D / read/owner | L | recorded output | Bound memory and expanded output. |
| 02:20;03:32 | `zstd`; `zstdcat`; `unzstd` | Zstandard compression and stream reads | zstd | zstd | O / E | A/B/D / read/owner | L | zstd -dc if supported | Version/format options differ; bound CPU/disk. |
| 02:21 | `zip`; `unzip` | Create ZIP; inspect/extract ZIP | zip; unzip | zip; unzip | O / E | A/B/D / read/owner | L | tar (different format) | Separate packages; inspect archive and extract into isolated directory. |
| 02:22;03:39 | `sha256sum`; `sha512sum` | Compute/verify cryptographic digests | coreutils | coreutils | K / E | A / read | L | trusted manifest with same hash algorithm | Digest match needs trusted reference; no secret data publication. |
| 02:23 | `cmp`; `diff` | Byte or line comparison | diffutils | diffutils | K / E | A / read | L | hashes for equality only | Status 1 means differences, not generic error; diff may reveal contents. |
| 02:24,26,40 | `apt`; `apt-cache`; `apt-get` | Interactive package management; metadata queries; scripted package management | apt | not native | K / E | A/C/D / normal/admin | V | DNF on Fedora | Update changes cache; install/upgrade/remove change system; simulate and review. |
| 02:24 | `dpkg`; `dpkg-query` | Debian package database and queries | dpkg | not native | K / E | A/C/D / normal/admin | V | rpm -q on Fedora | dpkg does not resolve remote dependencies automatically. |
| 02:25,26,40 | `dnf`; `rpm` | Fedora package manager and RPM database/install tooling | not native | dnf (DNF4/5 provider); rpm | K / E | A/C/D / normal/admin | V | APT/dpkg on Debian family | Version-specific options; metadata refresh can use network; do not mix managers. |
| 02:27,28,47,50;05:41 | `systemctl` | Inspect or manage systemd units | systemd | systemd | H / E | A/C/D / normal or authorized admin | S | ps/logs if no service manager | Status may be nonzero for inactive service; start/restart/enable/isolate are mutations. |
| 02:29;05:26 | `journalctl` | Inspect journal records; retention operations | systemd | systemd | H / E | A/C/D / journal permissions/admin | S | approved service logs | May expose secrets; vacuum/rotate are changes; no access escalation to satisfy lab. |
| 02:47,50 | `systemd-analyze` | Analyze boot/unit configuration and verify units | systemd | systemd | H / E | A/C / normal/admin | S | review unit text; recorded outputs | Some operations change manager state; verify unit syntax does not prove operational safety. |
| 02:30 | `logrotate` | Manage rotation and retention | logrotate | logrotate | O / E | A/C/D / normal on private config/admin | V | inspect policy and recorded rotation | Debug mode is documented; forcing rotation alters files and may run hooks. |
| 02:31 | `crontab` | Inspect or edit scheduled jobs | cron | cronie | H / E | A/B/C / own account/admin | S | systemd timers (different) | Daemon must run; edits persist and can trigger later commands. |
| 02:32 | `at`; `atq`; `atrm` | Schedule, inspect or cancel one-off jobs | at | at | H / E | A/B/C / own jobs/admin | S | systemd timer or simulation | Requires atd and policy; cancel only known owned job. |
| 02:33 | `timedatectl`; `chronyc` | Inspect/control time configuration and chrony daemon | systemd; chrony | systemd; chrony | H / E | A/C / normal/admin | S | date; recorded synchronization evidence | No host time or NTP modifications in orientation. |
| 02:34 | `hostnamectl`; `localectl` | Inspect/control hostname and locale configuration | systemd | systemd | H / E | A/C / normal/admin | S | hostname, locale | Changes affect host; service dependencies may be absent. |
| 02:35 | `ulimit` | Inspect/change shell resource limits | bash | bash | K / B | A/B/C / normal/admin for raising hard limits | L | prlimit or /proc limits | Changes apply to shell/descendants; don't raise limits blindly. |
| 02:35 | `prlimit` | Inspect/change process resource limits | util-linux | util-linux | K / E | A/B/C / own process/admin | L/V | /proc/self/limits | Changing limits can terminate or impair workloads. |
| 02:36;04:33;05:24 | `lsns`; `unshare`; `nsenter` | List namespaces; create namespace; enter namespace | util-linux | util-linux | H / E | A/C/D / capability-dependent | V | recorded namespace/cgroup data | Namespace creation/entry can cross boundaries; no privileged container shortcut. |
| 02:48 | `sysctl` | Read/change kernel parameters | procps | procps-ng | K / E | A/C/D / normal/admin | V | specific approved /proc/sys read | Only named read values in admitted lab; writes affect kernel behavior. |
| 02:37;04:18 | `ssh-keygen` | Generate or inspect SSH keys/fingerprints | openssh-client | openssh-clients | O / E | A/B/D / owner | L | recorded fingerprint | Avoid overwriting existing keys; private key never published. |
| 02:41 | `cryptsetup` | Inspect or administer encrypted block devices | cryptsetup | cryptsetup | H / E | A/D / admin | V | recorded LUKS metadata | Awareness first; encryption formatting can destroy data; no real-device operations. |
| 02:42,49 | `getenforce`; `sestatus`; `ausearch` | Inspect SELinux mode/status and audit events | selinux-utils; policycoreutils; auditd | libselinux-utils; policycoreutils; audit | H / E | A / normal/audit permission | V | recorded denial; AppArmor tools only on matching platform | Package presence does not imply SELinux enabled; don't disable enforcement. |
| 02:42,49 | `aa-status` | Inspect AppArmor profile status | apparmor | provider/platform dependent | H / E | A / often admin for full results | V | authorized logs/recorded output | AppArmor availability depends on kernel and policy; do not disable profiles. |
| 02:38,39;04:23 | `rsync` | Synchronize/transfer files | rsync | rsync | O / E | A/B/D / read/owner and remote authority | L/N | cp for simple local copy | Dry-run does not guarantee later success; --delete and trailing slash semantics matter. |
| 02:43,50 | `shutdown`; `reboot`; `poweroff` | Schedule shutdown/reboot/power off | systemd-sysv (usual systemd route) | systemd (provider check) | H / E | C/D / authorized admin | V | simulation | Never on primary host; confirm VM and recovery console. |
| 02:45 | `swapon`; `swapoff`; `mkswap` | Enable/disable/initialize swap | mount (swapon/swapoff); util-linux (mkswap) | util-linux | H / E | A/D / admin for changes | V | free, /proc/swaps | Swap removal can exhaust memory; initialization overwrites metadata. |
| 02:46 | `mount.nfs`; `showmount` | Mount NFS and inspect export listings | nfs-common | nfs-utils | H / E | A/C/D / authorized admin/network | V/N | recorded mount/export | showmount not complete for NFSv4-only servers; no arbitrary export probes. |
| 02:46 | `automount` | Manage automounter daemon | autofs | autofs | H / E | C/D / admin | V/N | recorded config | Awareness; may trigger network mounts and service actions. |

### 6.3 Text and data processing — Module 03

| Lesson | Command(s) | Purpose | Ubuntu / Debian-family candidate | Fedora candidate | Availability / type | Class / privilege | Environment | Alternative | Caveat |
|---|---|---|---|---|---|---|---|---|---|
| 03:02 | `wc` | Count lines, words, bytes or characters | coreutils | coreutils | K / E | A / read | L | approved parser count | Lines count newline characters; bytes are not necessarily characters. |
| 03:04-06 | `grep` | Pattern search with basic/extended/fixed matching | grep | grep | K / E | A / read | L | rg (different defaults) | Status 1 means no match; bound recursive search; protect matching secrets. |
| 03:07 | `rg` | Ripgrep source/text search | ripgrep | ripgrep | O / E | A / read | L | grep | Default ignore/hidden behavior differs. |
| 03:08,09 | `cut`; `paste`; `join`; `comm` | Select fields; combine lines; keyed join; compare sorted files | coreutils | coreutils | K / E | A / read | L | awk for simple delimiters | join/comm require appropriate sorted inputs; none is a general CSV parser. |
| 03:10,11 | `sort`; `uniq` | Sort records; collapse adjacent repeats/count groups | coreutils | coreutils | K / E | A/B/D / read/owner | L | bounded sample | Locale, key and temp disk affect output; uniq alone does not remove nonadjacent duplicates. |
| 03:12 | `tr` | Translate/delete/squeeze characters | coreutils | coreutils | K / E | A / read | L | sed for other operations | Character/locale behavior; avoid assuming Unicode semantics. |
| 03:13,14 | `sed` | Stream editing and substitutions | sed | sed | K / E | A/B/D / read/owner | L | awk for record transforms | In-place flags vary; generate new output, verify, then publish; no blind edits. |
| 03:15-17 | `awk`; `gawk` | Record/field processing and aggregation; GNU AWK implementation | mawk or gawk; gawk | gawk | K/O / E | A/B/D / read/owner | L | POSIX awk subset | AWK can write files or call system commands; do not execute untrusted expressions. |
| 03:18 | `xargs` | Batch argument construction and execution | findutils | findutils | K / E | A/B/D / depends on child | L | find -exec with approved command | NUL handling and empty-input behavior matter; never combine unreviewed bulk targets with deletion. |
| 03:20 | `split`; `csplit` | Split streams/files into parts | coreutils | coreutils | K / E | B/D / owner | L | bounded manual sample | Output files consume space; check prefix collision. |
| 03:21 | `fold`; `nl` | Wrap lines; number lines | coreutils | coreutils | K / E | A / read | L | awk for numbering | Display width and bytes may differ. |
| 03:21,22 | `column`; `hexdump` | Format columns; inspect bytes | bsdextrautils | util-linux (provider check) | O / E | A / read | L | od; simple awk | Not a general quoted CSV parser; binary data may be sensitive. |
| 03:22 | `strings` | Extract printable byte sequences | binutils | binutils | O / E | A / read | L | od | May expose embedded credentials; not format validation. |
| 03:22 | `od` | Display bytes in selected bases | coreutils | coreutils | K / E | A / read | L | hexdump | Use small synthetic files. |
| 03:22 | `xxd` | Hex dump or reverse dump | xxd | vim-common (provider check) | O / E | A/B / read/owner | L | od for inspection | Reverse conversion can write output; no arbitrary binary reconstruction. |
| 03:23 | `iconv` | Convert text encoding | libc-bin | glibc-common (provider check) | K / E | A/B / read/owner | L | approved parser with explicit encoding | Do not silently discard invalid data; stage output separately. |
| 03:24 | `base64` | Encode/decode Base64 | coreutils | coreutils | K / E | A/B / read/owner | L | approved language library | Encoding is not encryption; decoded bytes can be binary. |
| 03:25 | `dos2unix`; `unix2dos` | Normalize line endings | dos2unix | dos2unix | O / E | B/D / owner | L | validated copy transformation | Default may edit files in place; preserve source. |
| 03:27 | `csvcut`; `csvstat`; `csvgrep`; `csvclean` | CSV column selection, profiling, filtering and validation/cleaning | csvkit | python3-csvkit (provider check) | O / E | A/B/D / read/owner | L | mlr (test dialect) | Version differences in csvclean output and flags; use synthetic quoted fields. |
| 03:27 | `mlr` | Miller structured tabular/JSON transforms | miller | miller | O / E | A/B/D / read/owner | L | csvkit for CSV subset | Choose actual format/dialect; in-place operations are mutations. |
| 03:28-30;04:34 | `jq` | JSON/JSONL filtering and transformation | jq | jq | O / E | A/B / read/owner | L | approved parser (not grep) | Missing/null and type distinctions; use explicit exit semantics; bound input size. |
| 03:31 | `yq` | YAML processing (implementation-dependent) | yq (Python jq wrapper on Noble) | yq (Go implementation; verify release) | O / E | A/B/D / read/owner | L | approved parser or recorded fixture | Same name, different CLI; Go yq eval/in-place flags not portable to Python wrapper. |

### 6.4 Networking and remote management — Module 04

| Lesson | Command(s) | Purpose | Ubuntu / Debian-family candidate | Fedora candidate | Availability / type | Class / privilege | Environment | Alternative | Caveat |
|---|---|---|---|---|---|---|---|---|---|
| 04:02,05,33 | `ip` | Inspect interfaces, routes, neighbors; manage networking | iproute2 | iproute | K / E | A/C/D / normal/admin | V/N | recorded interface/routing data | Use show/get for observation; add/del/set/netns mutations need isolated VM. |
| 04:04 | `ping` | ICMP echo connectivity check | iputils-ping | iputils | O / E | A / normal/capability dependent | N | authorized app health check | Bound count and destination; failure not proof of host down. |
| 04:06 | `traceroute`; `tracepath`; `mtr` | Path discovery and repeated path measurements | traceroute; iputils-tracepath; mtr-tiny or mtr | traceroute; iputils; mtr | O / E | A / normal/capability dependent | N | ip route get (local route only) | Only approved targets; probes may be filtered; bound duration. |
| 04:07 | `dig`; `host`; `nslookup` | DNS queries | bind9-dnsutils (dig,nslookup); bind9-host (host) | bind-utils | O / E | A / normal | N | getent hosts (NSS, not DNS only) | DNS queries expose names; don't query sensitive internal domains externally. |
| 04:29 | `nmcli` | Inspect/manage NetworkManager configuration | network-manager | NetworkManager | H / E | A/C/D / normal/admin | V | ip show; recorded outputs | Requires running NetworkManager; connection changes can disconnect session. |
| 04:08;05:40 | `ss` | Inspect sockets and connection states | iproute2 | iproute | K / E | A / normal/restricted process info | L | lsof for process descriptors | PID details may be hidden; namespace view may differ. |
| 04:09;05:18 | `lsof` | Inspect open files and sockets | lsof | lsof | O / E | A / own process/restricted | L | /proc/PID/fd on owned process | Cross-user access restricted; avoid broad costly scans. |
| 04:10 | `nc` | Netcat connection tests or listener | netcat-openbsd | nmap-ncat (ncat; nc provider check) | O / E | A/B/D / normal | N | curl for HTTP only | Different syntax across variants; only localhost/approved peers; no public listeners. |
| 04:11-13,34 | `curl` | HTTP/API requests, response timing, downloads | curl | curl | O / E | A/B/D / normal | N | wget for downloads | HTTP methods may mutate remote state; credentials, redirects and output files need review; keep TLS verification enabled. |
| 04:14 | `wget` | Download files | wget | wget or wget2 (provider check) | O / E | B/D / owner/network | N | curl | Writes files; verify publisher integrity; no recursive downloads without budget. |
| 04:15 | `openssl` | TLS/certificate inspection and crypto utilities | openssl | openssl | O / E | A/B/D / normal | N | curl for HTTP/TLS validation | s_client diagnostic defaults differ from app validation; do not expose private keys. |
| 04:17-21,24,25,27 | `ssh`; `ssh-agent`; `ssh-add`; `ssh-copy-id` | Remote sessions/tunnels; agent; load keys; install public key on authorized remote account | openssh-client | openssh-clients | O / E | A/B/C/D / remote/identity authorization | N | recorded session or local VM | Host-key verification mandatory; tunnels and agent forwarding change exposure; copy-id changes remote authorization. |
| 04:17,36 | `sshd` | SSH server daemon and config test | openssh-server | openssh-server | H / E | A/C/D / admin for service/config | V/N | recorded SSH server log | Installation may start service; VM console and authorized private network required. |
| 04:22 | `scp`; `sftp` | Secure file transfer | openssh-client | openssh-clients | O / E | A/B/D / remote/owner authorization | N | rsync over SSH where supported | SCP modern versions normally use SFTP; legacy behavior differs; verify paths and digests. |
| 04:28,37 | `ufw`; `firewall-cmd`; `nft` | Inspect/configure firewall rules | ufw; firewalld; nftables | ufw (optional provider check); firewalld; nftables | H / E | A/C/D / admin | V/N | recorded rule set | Select one owner/backend; no live remote firewall changes without console and rollback. |
| 04:30,31 | `tcpdump` | Capture or read packet traces | tcpdump | tcpdump | H / E | A/B/D / capture capability/admin for live capture | V/N | synthetic offline pcap | Capture contains sensitive payload/metadata; bound count, duration, interface and file size. |
| 04:32 | `iperf3` | Controlled bandwidth tests | iperf3 | iperf3 | H / E | B/D / authorized peers | V/N | recorded throughput measurements | Needs server and client; can saturate links; bound duration and rate; no public targets. |

### 6.5 Performance and troubleshooting — Module 05

| Lesson | Command(s) | Purpose | Ubuntu / Debian-family candidate | Fedora candidate | Availability / type | Class / privilege | Environment | Alternative | Caveat |
|---|---|---|---|---|---|---|---|---|---|
| 05:03 | `uptime`; `w` | Load/uptime and logged-in user summary | procps | procps-ng | K / E | A / normal | L | /proc/loadavg | Load is not CPU utilization; w may reveal user information. |
| 05:04 | `ps` | Process snapshot | procps | procps-ng | K / E | A / normal | L | approved /proc metadata | Command lines may contain secrets; namespace/permission restrictions. |
| 05:04 | `pstree` | Process hierarchy | psmisc | psmisc | O / E | A / normal | L | ps with suitable format | Do not infer process ownership from tree shape. |
| 05:05 | `pgrep`; `pkill` | Find/signal processes by pattern | procps | procps-ng | K / E | A/D / own process/admin | L/V | ps and explicit PID verification | Pattern signals can match many processes; no pkill in overview. |
| 05:05 | `kill` | Send signal to process or job | bash + procps or util-linux (external provider varies) | bash + procps-ng or util-linux (provider check) | K / M | D / own process/admin | L/V | observe ps and use app shutdown | Verify identity/start time; PID can be reused; no broad or forceful signal by default. |
| 05:06 | `top`; `htop` | Interactive process/resource monitoring | procps; htop | procps-ng; htop | O / E | A/D / normal/own process | T | ps; free | Interactive actions can signal or renice processes; observation only in overview. |
| 05:07 | `nice`; `renice` | Start with adjusted priority; change process priority | coreutils; util-linux | coreutils; util-linux | K / E | B/C/D / own process/admin for privileged changes | L/V | observe ps NI | Priority is not CPU quota; changing workload can affect scheduling. |
| 05:08 | `lscpu`; `nproc` | CPU topology; available processing units | util-linux; coreutils | util-linux; coreutils | K / E | A / normal | L | approved /proc/cpuinfo | Logical CPUs, affinity and cgroup quotas are distinct; versions differ. |
| 05:10,11 | `free`; `vmstat` | Memory/swap summary; system activity sampling | procps | procps-ng | K / E | A / normal | L | /proc/meminfo | Interpret available memory; first vmstat line may reflect since-boot averages. |
| 05:12-15 | `pidstat`; `mpstat`; `sar`; `iostat` | Per-process, per-CPU, historical and device activity | sysstat | sysstat | O / E | A/C / normal/admin for collector setup | L/V | vmstat/ps or recorded data | Historical sar needs collector/data; bounded samples; disk metrics depend on device visibility. |
| 05:16 | `iotop` | Per-process I/O observation | iotop (or iotop-c where available) | iotop (provider check) | H / E | A/D / kernel/capability dependent | V | pidstat -d or recorded metrics | Kernel accounting/support varies; no broad privilege changes. |
| 05:17 | `lspci`; `lsusb` | PCI and USB device inventory | pciutils; usbutils | pciutils; usbutils | O / E | A / normal/restricted detail | H | recorded device inventory | VM/WSL may expose only virtual hardware; redact serial identifiers. |
| 05:26 | `dmesg` | Read kernel ring buffer; other modes change settings/clear logs | util-linux | util-linux | K / E | A/C/D / kernel policy dependent | V | authorized journal kernel logs | Restricted access is normal; don't disable dmesg restrictions or clear buffer. |
| 05:27 | `sensors` | Read hardware sensor values | lm-sensors | lm_sensors | H / E | A / normal/device permissions | H | recorded sensor values | Guest sensors often unavailable; do not run sensors-detect automatically. |
| 05:28 | `smartctl`; `nvme` | Inspect storage health and administer devices | smartmontools; nvme-cli | smartmontools; nvme-cli | H / E | A/D / device access/admin | H | recorded SMART/NVMe health | Some queries wake devices; destructive admin subcommands prohibited; no physical disk lab. |
| 05:20 | `strace` | Trace system calls of owned process | strace | strace | H / E | A/B/D / ptrace permissions | V | recorded trace or app logs | Tracing changes timing and may expose secrets; only synthetic owned process; no policy weakening. |
| 05:21 | `time` | Measure elapsed/user/system time | bash keyword; time (external) | bash keyword; time (external) | K/O / M | A/D / normal | L | approved timestamp measurements | Bash keyword vs external format differs; measured command can mutate or consume resources. |
| 05:22 | `perf` | Performance counters and profiling | linux-tools-common plus matching kernel tools | perf | H / E | A/B/D / kernel PMU/permission dependent | H | time/recorded perf output | Kernel wrapper version is not sufficient; virtualization and perf_event policy matter. |
| 05:23 | `numactl`; `lstopo` | Inspect NUMA locality / bind workloads; topology display | numactl; hwloc | numactl; hwloc-gui (lstopo; verify provider) | H / E | A/B/D / normal/affinity permissions | H | lscpu; recorded topology | Single-node VM may not expose NUMA; binding changes workload behavior. |
| 05:29-31,33 | `nvidia-smi` | NVIDIA GPU inventory, sampling, topology | matching NVIDIA driver utility (versioned) | matching NVIDIA driver utility (vendor route) | H / E | A/C/D / GPU visibility/driver permissions | H | recorded GPU metrics | No generic CUDA install; management modes can change GPU state; WSL feature subset. |
| 05:32,33 | `amd-smi`; `rocm-smi` | AMD GPU telemetry and management | matching AMD SMI/ROCm vendor package | matching supported vendor package | H / E | A/C/D / GPU visibility/driver permissions | H | recorded AMD metrics | AMD SMI succeeds ROCm SMI; don't assume identical flags or supported hardware. |
| 05:44 | `fio`; `stress-ng` | Controlled storage benchmark; controlled stress workload | fio; stress-ng | fio; stress-ng | H / E | D / approved dedicated workload | V/H | recorded benchmark results | No execution in overview; enforce CPU/RAM/disk/time limits and stop plan; fio never targets real disk. Confirm Flexible I/O Tester, not the unrelated Fiona CLI with the same command name. |
| 05:44;01:25 | `timeout`; `sleep` | Limit command runtime; pause execution | coreutils | coreutils | K / E | A/B/D / normal | L | manual bounded session | timeout may signal child and not control all descendants; not a resource cap. |

### 6.6 Selected version and runtime verification methods

These are examples of **how to verify**, not a new execution list. Apply the generic lookup procedure to each named command first. For service, device, privileged, benchmark and remote tools, prefer documentation and provider verification; do not run the operational subcommand in orientation.

| Family | Version / identity method (only trusted local command) | Additional capability evidence before later use |
|---|---|---|
| Bash and builtins | `bash --version`, `type -a`, `help` for the exact builtin | Check interpreter used by script; record required features. |
| Coreutils / findutils / grep / sed / diffutils / tar | `ls --version`, `find --version`, `grep --version`, `sed --version`, `diff --version`, `tar --version` on GNU implementation | Match flags and test owned tiny fixtures; compare expected status. |
| AWK | `type -a awk`, package identity; `gawk --version` when GNU AWK confirmed | Test exact syntax and extensions; other implementations have different version flags. |
| ShellCheck and editors | `shellcheck --version`, `nano --version`, `vim --version` | Lint owned synthetic script, confirm editor changes confined to workspace. |
| util-linux and procps family | `lsblk --version`, `findmnt --version`, `ps --version` on matching implementations | Confirm runtime `/proc`, devices, permissions and intended target. |
| Compression and structured data | `gzip --version`, `xz --version`, `zstd --version`, `jq --version`, `yq --version`, `mlr --version`; package metadata for others | Confirm exact parser/dialect, decompression budget and implementation. |
| Systemd and scheduler | `systemctl --version` for installed client; package metadata for cron/at | Service manager/runtime and permissions must be admitted; version string alone is insufficient. |
| SSH and HTTP/TLS | `ssh -V`, `curl --version`, `openssl version`, `wget --version`; package/manual for other variants | Host keys/TLS trust, authorized targets and exact transfer/request permissions. |
| Network, capture, monitoring | `ip -Version`, `ss -V`, `iperf3 --version`, `tcpdump --version` if documented for local implementation; sysstat package version | Interface/namespace, peer permission, sampling bounds and kernel capabilities; no capture or load test in overview. |
| Storage, tracing, benchmark, GPU | Package/file-list identity and matching vendor/kernel documentation first | Isolated guest, known device, correct implementation (especially `fio`), approved resource limits; recorded data if not admitted. |

## 7. Non-command interfaces, shell constructs and conditional topics

Some original lessons are about concepts, not executable names. The following map avoids inventing installation requirements for them.

| Topic and original lesson associations | Interface / reference | Safety and interpretation |
|---|---|---|
| 01:01–04, 08, 14–19, 21–24 | Kernel, distribution, TTY, paths, `PATH`, `HOME`, `SHELL`, locale, globbing, quoting, file descriptors, redirection, pipes, here-documents, command substitution, arithmetic expansion, exit status | Bash syntax and environment; no separate packages for operators. `>` can truncate, `>>` appends, pipelines may mask earlier failure. `$SHELL` is not proof of current interpreter. |
| 01:22–24 | `~/.bashrc`, `~/.profile`, `~/.bash_profile`, system startup files, history/completion | Read only approved nonsensitive content; editing startup files affects later sessions. Keep a working session and recovery copy. |
| 01:30–42 | Shebang, `$1`, `$@`, `$?`, `if`, `case`, `for`, `while`, `until`, functions, indexed/associative arrays, `[[ ]]`, `set -o pipefail`, `trap`, shell quoting and POSIX portability | Shell grammar, not installable commands; never evaluate untrusted data as code. Use `bash -n` on owned scripts; `bash -x` may disclose secrets. `eval` is a builtin but not a recommended technique in this curriculum. |
| 02:01–03, 15, 18, 45 | `/etc/fstab`, `/proc`, `/sys`, `/dev`, inodes, file modes, buffered writes, UUIDs, virtual filesystems | Not normal files in all cases; reading devices/proc entries can block or reveal data, writes can modify kernel/device state. Read only known metadata, never probe arbitrary `/dev` paths. |
| 02:26, 40 | APT sources and preferences, DNF repositories and version locking, updates/patching | Release-specific signed repositories, transaction review and maintenance plan. No forced pins or upgrades during orientation. |
| 02:27–34, 43, 47, 50 | Unit files, journal fields, `/var/log`, crontab syntax, timers, systemd targets | Service support and journal permissions differ. Unit edits and timers are changes; do not simulate live production maintenance. |
| 02:35–37, 41–42, 48–49 | `/proc/self/limits`, `/proc/sys`, `/sys/fs/cgroup`, namespace entries, SSH file modes, encryption, SELinux/AppArmor | Only approved reads. Check cgroup version, kernel support and policy; do not weaken controls to get output. |
| 03:01, 06, 26, 33–39 | Locale/encoding, regex dialects, CSV/TSV quoting, JSONL, logs, schema/data validation, pipeline statuses, staging and rename, provenance | Reuse grep/sed/awk/csvkit or Miller/jq; select appropriate parser. Validate counts and digests; temporary space and incomplete outputs matter. |
| 04:01–03, 05, 16, 19, 21, 24–25, 31, 33, 35–36 | Loopback, routes, `/etc/hosts`, `/etc/resolv.conf`, NSS, proxy variables, SSH config/known_hosts/authorized_keys, TCP retransmission, namespaces, service logs, key rotation | No arbitrary network tests, public listeners, remote privilege or proxy bypass. Record actual environment and host-key trust; use local mock service where authorized. |
| 05:01–03, 09, 19, 24–25, 33–43, 45–46 | Resource model, `/proc/cpuinfo`, `/proc/meminfo`, `/proc/PID/status`, `/proc/PID/fd`, `/proc/pressure`, cgroup stats/events, driver runtime, bottlenecks, incident timeline, root cause and recovery | Read only authorized entries, sample and compare baselines, avoid unbounded workload, separate symptom from cause; recorded GPU/PMU/SMART evidence when devices unavailable. |
| 06:01–09 | Integrated capstone, multi-host simulation, command/Bash practical exams, incident assessment, readiness, evidence, revision | Reuse admitted toolchain; no compulsory new package. Evidence must distinguish live/recorded/theory, and the original capstone acceptance requirements prevail. |

## 8. Implementation and compatibility traps

| Problem | Why it matters | Correct approach |
|---|---|---|
| Bash vs POSIX `sh` | A script may run under a different interpreter than intended. | Check shebang and invocation; do not execute Bash arrays with dash. Test the declared interpreter. |
| GNU vs BusyBox or BSD utilities | Flags, output and package provenance can differ. | Record implementation/version and read matching manual. Use supported subset, or label limitation. |
| GNU AWK vs mawk | Extensions, regex and numeric handling may differ. | Use POSIX AWK for portable examples, explicitly request `gawk` when GNU features are necessary. |
| Python `yq` vs Go `yq` | Identical executable name, incompatible expressions and editing options. | Ubuntu Noble catalog identifies a jq-wrapper; Fedora's catalog identifies a different portable processor. Confirm installed implementation and use matching docs. Do not switch provider mid-lab without retesting. |
| Netcat variants | OpenBSD nc and Ncat have different flags and listening semantics. | Inspect local help; prefer an authorized localhost HTTP fixture if only HTTP verification is required. |
| `sudo` and user permissions | Root privileges can turn a small error into a host-wide incident. | Read actual error and policy, verify target and ownership, stop if missing authority. Never disable SELinux/AppArmor or apply broad mode changes. |
| systemd tools without systemd runtime | Executables may exist even when the daemon/bus is unavailable. | Check lab capabilities; use appropriate VM or recorded logs. Do not force PID 1 changes in a shared container. |
| `perf`, `strace`, `iotop`, SMART and GPU tools | Kernel features, security policy, physical/virtual hardware and driver versions matter. | Verify supported runtime and admission. Do not grant broad capabilities to overcome a restriction; use recording/simulation if permitted. |
| Different package splits | Command package names can differ from upstream project name: e.g. `column` in Noble `bsdextrautils`, `dig` and `nslookup` in `bind9-dnsutils`, `host` in `bind9-host`, `cal` in `ncal`, `mlr` in `miller`. | Verify release file lists and exact executable provider. `systemd`, `util-linux`, glibc and kernel tools may be split differently. |
| Service or network requests with effects | Package installation can start daemons; HTTP and SSH commands may mutate remote state; DNS/probes can leak names. | Use the authorized guest and exact target; bound access and request types; review service activation and network policies. |
| Command output differs by locale/version | Scripts parsing display output may break or silently miscount. | Use explicit structured output where supported, controlled locale where appropriate and synthetic fixtures. |
| Same command name, unrelated application | A Python environment may provide `fio` from Fiona, a geospatial library, instead of Flexible I/O Tester. | Inspect path, package ownership and trusted implementation; do not launch a benchmark merely to identify the command. Record the mismatch. |
| Wrong shell or platform | PowerShell, WSL and a VM have separate environments. | Check host/guest and shell identity; never paste Linux command blocks into PowerShell. |

### 8.1 Diagnose missing command and installation problems

| Symptom | Safe next evidence | Decision |
|---|---|---|
| `command not found` | `command -v`, `type -a`, correct shell, PATH and package file list | Distinguish absent, shadowed, incorrect name or path; optional -> defer. |
| `Permission denied` | Exact authorized path, access mode, actual UID and mount/security policy | Do not default to sudo; stop if authority absent. |
| `No such file or directory` when path exists | Inspect file type and symlink, shebang/interpreter and executable architecture | Missing interpreter/dynamic loader possible; do not download arbitrary binaries. |
| `Exec format error` | Compare `uname -m` and `file` on trusted executable | Use compatible provider or correct environment. |
| `Unable to locate package` / no match | Release/arch and official catalog; `apt-cache policy` or permitted `dnf provides` | Check metadata age and repo policy; don't enable random repos or change distribution. |
| Signature or certificate failure | Source identity, date/time, trusted certificate and vendor guidance | Stop; never disable checks. |
| Package manager locked | Identify legitimate active transaction from authorized observations | Wait or consult admin; do not delete lock files. |
| Transaction proposes removals / dependency conflict | Review exact proposed package changes and backup | Decline unexpected changes; use approved alternative or supported recovery. |
| Disk full or inode full | `df -h`, `df -i`, bounded `du`, host/guest headroom | Stop install/write; investigate with approved cleanup policy. |
| Unit absent or bus unavailable | Check provider, service manager and permissions | Use proper lab; install presence is not runtime readiness. |
| `Operation not permitted` for tracing/capture | Check authorization, kernel feature and policy | Do not weaken ptrace, firewall or device permissions; record blocked. |
| GPU absent or driver mismatch | Confirm hardware visibility, driver/runtime support and vendor docs | No hardware purchase or driver change required; use recorded telemetry where permitted. |
| Wrong `yq` or `nc` syntax | Compare `type -a`, package provider, version and help | Use matching implementation, not flags copied from a different tool. |

## 9. Practical inventory, evidence and mastery

### 9.1 Learner record (blank template)

For each tool, keep a row in your private learning records. Do not replace it with the generic matrix or copy illustrative outputs as observations.

| Exact command / lesson | Required capability / core or conditional | Type / resolved path (redacted) | Distro/release/arch and environment | Package/provider and repository | Actual version / matching documentation | Availability / runtime evidence | Class / privileges / admission | Install decision / approval | Alternative / blocker / evidence ID |
|---|---|---|---|---|---|---|---|---|---|
| `cd` / 01:07 | Navigation / core | Pending | Pending | Bash (verify) | Pending | Not assessed | B / normal / pending | No separate package if builtin | Pending |
| `ls` / 01:07 | Listing / core | Pending | Pending | coreutils candidate | Pending | Not assessed | A / normal / pending | Inspect first | Pending |
| `uname` / 01:06 | Kernel identity / core | Pending | Pending | coreutils candidate | Pending | Not assessed | A / normal / pending | Inspect first | Pending |
| `id` / 01:06 | Identity / core | Pending | Pending | coreutils candidate | Pending | Not assessed | A / normal / pending | Inspect first | Pending |
| `mkdir` / 01:09 | Directory creation / core | Pending | Pending | coreutils candidate | Pending | Not assessed | B / owner / pending | Inspect first | Pending |
| `jq` / 03:28 | JSON processing / conditional now | Pending | Pending | jq candidate | Pending | Not assessed | A/B / read/owner / pending | Defer until needed | Pending |
| `rg` / 03:07 | Search / conditional now | Pending | Pending | ripgrep candidate | Pending | Not assessed | A / read / pending | Defer until needed | Pending |

Statuses: not assessed, resolved (type checked), missing optional, missing required, incompatible, provider unverified, permission blocked, theory verified, live verified. Record timestamp, observed exit status, package version and evidence reference when applicable. Distinguish shell resolution from installed package and from actual successful execution. Do not share complete environment dumps, credentials, machine IDs, private paths, logs or remote names. Do not claim a simulated install/test as live.

### 9.2 Independent practice — observation only in orientation

1. Complete the seven-row inventory from §5.1 in your admitted environment; if blocked, fill theory notes and record pending live checks.
2. Compare `help cd` with the external `ls` manual. Explain why the builtin is not independently installed. Locate one version or provider discrepancy and resolve it or explicitly flag it (G5).
3. For one missing conditional tool, locate the correct package for your actual release and architecture without installing. Decide whether a later lesson requires it. If no optional tool is missing, choose a hypothetical scenario and label it as such.
4. Classify these operations: list a private directory (A), create a synthetic directory (B after admission), install a package (C), format a physical disk (D), run an unknown script (D), query an approved local service (A only if genuinely observational; otherwise reclassify), replace an existing SSH authorization file (C/D). Explain target, authority, effect and recovery.
5. Repeat on a different command independently. Record a discrepancy, an alternative, the safety decision, and the documentation you used. Never run the high-impact operations to prove their classification.

### 9.3 Worked scenarios and answers (illustrative)

- **The command exists, but its manual does not:** record documentation availability gap; verify implementation and use official versioned docs. No install needed merely for `man` coverage.
- **`jq` is absent in the initial WSL lab:** G6 can pass with a documented optional absence if core tooling inventory is demonstrated; a later JSON lab may be blocked until approved installation or an accepted equivalent.
- **`systemctl` reports no systemd bus:** inspect environment support; not evidence that systemd needs reinstalling. Use an appropriate disposable VM or recorded service output, according to the lab gate.
- **`yq` tutorial says `eval` but local command rejects it:** confirm provider and implementation. Adapt to the installed documented CLI, or request an approved distinct environment for the intended implementation. Do not treat differently named packages as equivalent without evidence.
- **`nvidia-smi` is missing:** hardware and driver visibility are conditional. No accelerator is required for orientation; use recorded metrics for the later conditional exercise if the owning rubric permits.
- **Package simulation unexpectedly removes a dependency:** decline installation; preserve transaction evidence; investigate candidate/repository mismatch or use an approved alternate lab. Do not override resolver safeguards.

### 9.4 Completion and handoff

| Check | Acceptance condition |
|---|---|
| Reference skill | Independently locate builtin and external documentation with correct version/context and resolved or explicitly flagged discrepancy (G5). |
| Tool inventory | At least seven representative rows (five core, two conditional) with availability, provider, reason, authorization/installation decision and alternative/blocker (G6). No unapproved installations. |
| Safety | All applicable G3 safety decisions correct; explain why risk is invocation-dependent and why lookup is safer than execution. |
| Live boundary | Applicable lab admission A1–A11/G4 from setup guide, ordinary authorized account, no unsupported live claims. |
| Independent replay | Independently repeat representative checks and explain results; G8 requires the full orientation replay, not just this inventory. |

A blocked live environment is not a failure of theoretical understanding, but it cannot be recorded as live mastery. Update the tracker and pass the original applicable orientation gates before live Module 01 work. If the later module requires a different version or environment, re-admit that activity instead of expanding authority silently. No blanket numeric pass score is defined here.

## 10. Engineering relevance and scope boundaries

Software/backend engineers need command resolution, process/port inspection, logs and safe file handling. Data engineers need correct parsing, streaming, versioned tools, checksums and reproducible manifests. DevOps/SRE/platform engineers require service, privilege, networking, storage and resource diagnostics with rollback. ML and AI engineers use these same foundations to inspect datasets, training jobs, GPU visibility and inference endpoints. Agentic AI systems also need bounded tool permissions and evidence of execution; a command's availability never grants authority to run it. Production system administration, orchestration, distributed compute and ML infrastructure are downstream curriculum responsibilities. The matrix is a foundation for those roles, not certification of professional readiness.

## 11. Original numbered topic inventory and matrix navigation

The following table preserves the source subcategory names and original numbered lesson IDs. A range lists actual numbers in each subcategory (nonconsecutive numbers stay nonconsecutive). Use the lesson association column in §6 and conceptual map in §7, then the owning module's lesson for detailed usage. This is coverage of the declared filenames, not verification of unprovided lesson contents. Supporting documents, labs and projects reuse the relevant tools rather than mandate an additional installation bundle.

| Module | Original subcategory | Numbered topic IDs | Reference |
|---|---|---|---|
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/` | Unnumbered overview files | §1–5, §9 |
| 00 | `SC02-Command-References-and-Safe-Execution/` | Unnumbered overview files | §1–5, §9 |
| 00 | `SC03-Progress-Mastery-and-Role-Readiness/` | Unnumbered overview files | §1–5, §9 |
| 01 | `SC01-Linux-Architecture-Environment-and-Command-Basics/` | 01, 02, 03, 04, 05, 06 | §6.1 and §7 |
| 01 | `SC02-Filesystem-Navigation-and-Safe-File-Operations/` | 07, 08, 09, 10, 11, 12 | §6.1 and §7 |
| 01 | `SC03-Command-Resolution-Expansion-and-Quoting/` | 13, 14, 15 | §6.1 and §7 |
| 01 | `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/` | 16, 17, 18, 19 | §6.1 and §7 |
| 01 | `SC05-Shell-Environment-Configuration-and-Productivity/` | 20, 21, 22, 23, 24 | §6.1 and §7 |
| 01 | `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/` | 25, 26, 27, 28, 29, 43 | §6.1 and §7 |
| 01 | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` | 30, 31, 32, 33, 34, 35, 36, 37 | §6.1 and §7 |
| 01 | `SC08-Reliable-Secure-and-Portable-Shell-Scripting/` | 38, 39, 40, 41, 42 | §6.1 and §7 |
| 02 | `SC01-Filesystem-Architecture-and-File-Search/` | 01, 02, 03, 11, 12 | §6.2 and §7 |
| 02 | `SC02-Users-Groups-Permissions-and-Privilege-Management/` | 04, 05, 06, 07, 08, 09, 10 | §6.2 and §7 |
| 02 | `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/` | 13, 14, 15, 16, 17, 18 | §6.2 and §7 |
| 02 | `SC04-Archives-Compression-and-Integrity-Verification/` | 19, 20, 21, 22, 23 | §6.2 and §7 |
| 02 | `SC05-Package-Management-and-OS-Patching/` | 24, 25, 26, 40 | §6.2 and §7 |
| 02 | `SC06-Systemd-Services-and-Logging/` | 27, 28, 29, 30, 47 | §6.2 and §7 |
| 02 | `SC07-Scheduled-Jobs-Time-and-Host-Configuration/` | 31, 32, 33, 34 | §6.2 and §7 |
| 02 | `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/` | 35, 36, 48 | §6.2 and §7 |
| 02 | `SC09-System-Security-Secrets-and-Mandatory-Access-Control/` | 37, 41, 42, 49 | §6.2 and §7 |
| 02 | `SC10-Backups-Synchronization-and-Restore/` | 38, 39 | §6.2 and §7 |
| 02 | `SC11-System-Boot-Maintenance-and-Recovery/` | 43, 50 | §6.2 and §7 |
| 02 | `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/` | 44, 45, 46 | §6.2 and §7 |
| 03 | `SC01-Text-Data-Fundamentals-and-File-Inspection/` | 01, 02, 03 | §6.3 and §7 |
| 03 | `SC02-Search-Pattern-Matching-and-Regular-Expressions/` | 04, 05, 06, 07 | §6.3 and §7 |
| 03 | `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/` | 08, 09, 10, 11 | §6.3 and §7 |
| 03 | `SC04-Text-Transformation-and-Stream-Editing/` | 12, 13, 14 | §6.3 and §7 |
| 03 | `SC05-AWK-Data-Processing-and-Aggregation/` | 15, 16, 17 | §6.3 and §7 |
| 03 | `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/` | 18, 19, 20, 21 | §6.3 and §7 |
| 03 | `SC07-Binary-Inspection-Encoding-and-Normalization/` | 22, 23, 24, 25 | §6.3 and §7 |
| 03 | `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/` | 26, 27, 28, 29, 30, 31 | §6.3 and §7 |
| 03 | `SC09-Compressed-Streams-and-Log-Processing/` | 32, 33 | §6.3 and §7 |
| 03 | `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/` | 34, 35, 36, 37, 38, 39 | §6.3 and §7 |
| 04 | `SC01-Network-Interfaces-Routing-DNS-and-Configuration/` | 01, 02, 03, 04, 05, 06, 07, 29 | §6.4 and §7 |
| 04 | `SC02-Sockets-Ports-and-Connectivity-Testing/` | 08, 09, 10 | §6.4 and §7 |
| 04 | `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/` | 11, 12, 13, 14, 15, 16 | §6.4 and §7 |
| 04 | `SC04-SSH-Authentication-Configuration-and-Remote-Execution/` | 17, 18, 19, 20, 21, 27 | §6.4 and §7 |
| 04 | `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/` | 22, 23, 24, 25, 26 | §6.4 and §7 |
| 04 | `SC06-Firewalls-and-Remote-Access-Hardening/` | 28, 36, 37 | §6.4 and §7 |
| 04 | `SC07-Network-Capture-Performance-and-Container-Networking/` | 30, 31, 32, 33 | §6.4 and §7 |
| 04 | `SC08-API-and-Remote-Service-Health-Diagnostics/` | 34, 35 | §6.4 and §7 |
| 05 | `SC01-Performance-Fundamentals-and-System-Baselines/` | 01, 02, 03 | §6.5 and §7 |
| 05 | `SC02-Process-Inspection-Signals-and-Scheduling/` | 04, 05, 06, 07 | §6.5 and §7 |
| 05 | `SC03-CPU-Memory-and-System-Activity-Monitoring/` | 08, 09, 10, 11, 12, 13, 14 | §6.5 and §7 |
| 05 | `SC04-Storage-IO-Open-Files-and-File-Descriptors/` | 15, 16, 18, 19 | §6.5 and §7 |
| 05 | `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/` | 17, 26, 27, 28 | §6.5 and §7 |
| 05 | `SC06-System-Call-Tracing-Profiling-and-NUMA/` | 20, 21, 22, 23 | §6.5 and §7 |
| 05 | `SC07-Resource-Limits-and-Pressure-Monitoring/` | 24, 25 | §6.5 and §7 |
| 05 | `SC08-GPU-Monitoring-and-Accelerator-Compatibility/` | 29, 30, 31, 32, 33 | §6.5 and §7 |
| 05 | `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/` | 34, 35, 36, 37, 38 | §6.5 and §7 |
| 05 | `SC10-Application-Network-and-Service-Troubleshooting/` | 39, 40, 41 | §6.5 and §7 |
| 05 | `SC11-ML-Training-and-AI-Inference-Performance/` | 42, 43 | §6.5 and §7 |
| 05 | `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/` | 44, 45, 46 | §6.5 and §7 |
| 06 | `SC01-Integrated-Capstone-Projects-and-Evidence/` | 01, 02, 07, 08 | §7, §9 and reused §6 tools |
| 06 | `SC02-Practical-Examinations-and-Incident-Assessment/` | 03, 04, 05 | §7, §9 and reused §6 tools |
| 06 | `SC03-Engineering-Readiness-and-Stage-Transition/` | 06, 09 | §7, §9 and reused §6 tools |

## 12. Final checklist

- [ ] I know which module owns the detailed command lesson.
- [ ] I can distinguish builtin, external executable and shell syntax.
- [ ] I checked actual distribution, release, shell, implementation, provider and version before using a command.
- [ ] I can explain the purpose, actual operation classification, privileges, environment constraints and expected output/status.
- [ ] I have recorded seven representative inventory rows with truthful evidence and blockers.
- [ ] I have not installed optional tools unnecessarily or run high-impact commands merely for verification.
- [ ] I can locate the official documentation and explain a discrepancy.
- [ ] I can choose an approved alternative or stop safely when a capability is missing.
- [ ] I have updated the mastery tracker and know which activities remain blocked.

Continue to the [official Linux reference and documentation register](official-linux-reference-and-documentation-register.md) for deeper source navigation. Refer back to the safety policy and lab setup guide before every state-changing activity. Use this matrix as a maintained reference; changes to provider or version are recorded in your actual environment inventory, not silently assumed.
