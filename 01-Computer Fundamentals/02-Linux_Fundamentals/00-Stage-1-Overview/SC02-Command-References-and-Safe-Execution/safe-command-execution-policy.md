# Safe Command Execution Policy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC02-Command-References-and-Safe-Execution/`  
**Version:** 1.0 | **Scope:** All Stage 1 demonstrations, labs, projects, troubleshooting and assessments.

## 1. Purpose and learning outcomes

A Linux command is a request to a shell or program to perform an operation using the authority of the executing identity. That operation can read, write, allocate resources, contact another system, start processes or change persistent configuration. A short command can have a large blast radius: the number of files, users, services, machines or resources affected by a mistake.

This policy teaches how to decide whether to execute an operation, constrain its effects, verify its outcome and recover when it fails. It is a prerequisite to practical work, not a replacement for detailed command lessons. Safety rules apply equally to copied tutorials, AI-generated commands, scripts, automated jobs, remote commands and assessment exercises.

After studying this file, you should be able to:

- Identify the executing shell, host, user, command implementation, target and required authority.
- Classify an operation by its actual side effects and select the correct admission boundary.
- Recognize unsafe expansion, redirection, destructive flags, excessive privileges, untrusted code and sensitive outputs.
- Plan bounded experiments, verify state independently, and stop or recover without expanding the incident.
- Demonstrate correct safety decisions without depending on a mentor or AI assistant to approve each command.

Read the [learning plan](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md), [lab setup](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) and [Stage 0 transition](../SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md). Reuse the established P1–P12 diagnostics and A1–A11 lab admission checks. The [command matrix](command-reference-and-installation-matrix.md) helps identify implementations; the [official documentation register](official-linux-reference-and-documentation-register.md) helps locate applicable manuals. A reference entry is not permission to run a command. If a mapping or source is unverified, independently resolve it before relying on it.

## 2. Mandatory rules and risk classification

In this policy, **must** means a required safety condition, **must not** means prohibited within the specified boundary, and **should** means a recommended practice unless a safer documented alternative is appropriate. These are curriculum safety rules, not a grant of system authority. Organizational restrictions, platform policies and the original lab acceptance criteria may impose stronger controls.

| Class | Meaning | Examples | Admission decision |
|---|---|---|---|
| A — observation | Bounded inspection without intended persistent target mutation | Inspect current directory, effective UID, approved file metadata or a private synthetic file | Authorized ordinary user; protect output; confirm any resource or network effects |
| B — bounded write | Small, reversible or replaceable change inside the approved private workspace | Create new synthetic files, copy into a new directory, run a bounded own-process exercise | A1–A11 as applicable, exact target, size limits, independent verification and known recovery |
| C — privileged/system-wide | Administrative, shared, persistent or operationally sensitive change or inspection requiring elevated authority | Package installation, service restart, account changes, scheduled jobs, approved privileged tracing | Explicit task-specific authorization and later suitable lab (or approved setup); tested or credible recovery appropriate to risk |
| D — high-impact/untrusted | Destructive, broad, uncontrolled, untrusted or otherwise unacceptable risk | Physical disk formatting, recursive deletion of unknown trees, unreviewed downloaded scripts, unauthorized firewall changes | No live execution in the overview; only specifically authorized later disposable lab procedures when the underlying action is legitimate; prohibited targets and untrusted execution remain prohibited |

Classify the invocation, not the executable name. `find` used to inspect a small private directory is different from `find` combined with a deletion action. A shell builtin can write through redirection. A network request can change server state even if the local command only displays output. A privileged read can expose secrets. For a compound command, apply the strongest relevant admission requirement; if the effects are uncertain, stop rather than defaulting to A. Classes are operational decisions, not numeric risk scores.

Non-negotiable vetoes:

1. No unauthorized access, traffic capture, resource use, configuration changes or data handling.
2. No live experimentation on production systems, customer systems, the host's boot disk, real accounts, real credentials or the only copy of important data.
3. No ordinary practice as root. Administrative authority must be separately justified, limited and approved; never add `sudo` just because a command failed.
4. No unexplained flags, unknown scripts, ambiguous targets, insecure trust bypasses or unbounded resource consumption.
5. No operation without a recovery boundary appropriate to its possible effects. Irreversible operations are not made reversible by a confirmation prompt.
6. No fabricated results, unredacted sensitive evidence or unsupported mastery claims.

A safety veto blocks live progression. A correct decision to stop is evidence of sound reasoning, not a failed attempt that must be bypassed.

## 3. Environment, authority and admission

### 3.1 Select a safe boundary

| Environment | Permitted baseline after admission | Additional restrictions |
|---|---|---|
| Private Ubuntu LTS VM or other supported Linux guest | A/B work in a private Linux filesystem | C/D exercises require separate authorization, a known-good checkpoint and appropriate guest-only targets. Disable physical passthrough and unnecessary host sharing. |
| WSL 2 | Early Bash, text and file work in admitted Linux home | Windows mounts, Windows interop, network forwarding and shared VM resources can affect the host. Do not use WSL as a substitute for independent disk, boot, firewall or recovery labs without specific capability review. |
| Native personal Linux | Bounded observation and synthetic workspace work | Do not change real accounts, partitions, boot, firewall or system services for practice; use disposable guest instead. |
| Container | Narrow user-space tasks when specifically admitted | Shares a kernel; bind mounts, privileged mode and daemon socket access can expose host. No privileged containers or host mounts for beginner experimentation. |
| Approved remote lab | Only exact authorized accounts, endpoints and tasks | No third-party scans, public exposure, real data, or paid resources without approval. |
| Offline or recorded exercise | Reasoning, reading, simulated outputs | Record as simulated/theory; cannot satisfy live capability gates. |

A sandbox is not automatically safe. Confirm actual mount, identity, device and network configuration; a directory named `lab` or `test` proves nothing. Reassess after changes to the OS, shell, VM, mounted paths, permissions, network, recovery configuration or workload. Use the lab setup guide's A1–A11 record rather than introducing a second admission system.

### 3.2 Authority is not the same as permission to act

The kernel checks credentials, ownership, mode bits, ACLs, capabilities and security policy; the organization controls authorization. Successful execution does not imply authorization. Root or a powerful service account can bypass many ordinary checks, but may still be constrained by namespaces, mandatory access control or other policy. `sudo` can change the executing identity and environment; it does not automatically make shell expansions or redirections run as the target user. Never escalate to diagnose an unexplained denial. Investigate identity, ownership, target and policy first.

For authorized later administration, record who approved the task, exact host, unit/device/account, command, privilege duration, maintenance window, dependent services and recovery method. Use the smallest necessary authority; end the privileged session immediately when the approved work is complete. Do not share privileged credentials or grant broad permissions merely for convenience.

## 4. Preflight → execution → verification → recovery

Use this procedure for each new command or meaningful change in invocation. Routine repeated A operations may use a previously reviewed task record if context remains identical.

| Step | Required question | Stop condition |
|---|---|---|
| 1. Define intent | What is the smallest operation that achieves the objective? | Objective or acceptance condition unclear |
| 2. Identify context | Which host, shell, effective UID, working directory, mount/network namespace? | Unexpected host, root, unknown account or directory |
| 3. Resolve provider | Is the executable, builtin, alias or function the intended implementation? Is its version supported? | Shadowed command, unknown version-dependent option or untrusted provider |
| 4. Inspect arguments | What will variables, quotes, glob patterns, substitutions and redirections resolve to? | Empty/unset target, untrusted input, unexpected paths or unreviewed expansion |
| 5. Classify and authorize | What data/state could change or be exposed? Is the task approved at this class? | Missing permission, data rights or task-specific admission |
| 6. Bound and prepare | How much CPU, RAM, disk, network, GPU time and money? What is the stop and restore route? | Capacity, deadline, budget or recovery uncertain |
| 7. Preview | Is there a documented safe dry run, plan, configuration test or listing? | Preview differs from intent; no safe alternative |
| 8. Execute | One reviewed operation, in the admitted context, without unnecessary authority | Unexpected prompt, output, scope, delay or resource usage |
| 9. Verify | What status, actual state and negative test establish the intended outcome? | Failed status, partial output, unexpected mutation or missing evidence |
| 10. Close | Stop jobs, reconcile resources, recover or clean up exact artifacts and record evidence | Residual processes, resources, access or exposure not accounted for |

A dry run is specific to an implementation and may still read files, contact servers, allocate resources or update metadata. It is not a transaction, a guarantee against later races, or a universal option. Never invent a `--dry-run` flag. Re-evaluate the actual plan immediately before applying it.

### 4.1 Observational context check

Only in an already authorized Bash environment, run individually. Record output privately; redact identifiers before sharing. These checks do not establish full admission by themselves.

```bash
id -u
pwd -P
uname -srm
command -v ls
type -a ls
```

If UID is zero, stop live practice. Compare the resolved working directory and host with the approved admission record. `pwd -P` resolves the physical working-directory path; it does not prove the filesystem is not a bind mount or shared host directory. Check the mount and platform boundary using the lab setup guide. `type -a` may reveal function definitions or paths; do not publish unreviewed output. A command lookup does not execute the named external tool and cannot prove its runtime capabilities. Verify the actual provider before invoking even a help flag on an unfamiliar executable.

## 5. Filesystem and shell safety

### 5.1 Paths, quoting and expansion

An absolute path starts from the process's root; a relative path is interpreted against its working directory. `..` can lead outside a workspace. Symlinks can point outside it; bind mounts and host shares may expose other storage even without symlinks. A check followed by an action can race with another process changing the target. Beginner labs must use private, nonshared directories and synthetic files, not attempt to secure adversarial directories using simple pathname checks.

Bash performs expansions before executing a command. Unquoted variables can undergo word splitting and pathname expansion. Single quotes generally preserve literal characters; double quotes permit parameter expansion and command substitution while protecting the resulting variable expansion from splitting and globbing. Quoting alone does not validate a path, stop option injection in all tools or make command substitution safe. A value containing shell syntax is not automatically executed merely by expanding a quoted variable, but passing it to `eval` or a shell interpreter can turn it into code. Avoid those patterns with untrusted data.

| Situation | Required decision |
|---|---|
| Empty or unset destination variable | Reject before execution; never allow it to select a parent directory or root |
| Filename with spaces, newlines or leading hyphen | Quote each argument; use documented end-of-options `--` where supported or a path beginning `./`; use NUL-delimited filename protocols for bulk work |
| Wildcard or recursive operation | Inspect the exact bounded selection first; consider hidden files, unmatched patterns and concurrent changes |
| Symlink, hard link or mount boundary | Determine real target and shared inode/mount effects; do not mutate unknown targets |
| Existing destination | Verify whether tool overwrites, merges, follows links or prompts; prefer new exclusive staging |
| Permission error | Stop and diagnose; no blanket recursive permission changes or escalation |

Safe illustration of argument boundaries (no file access):

```bash
name='sample report.txt'
printf '<%s>\n' "$name"
printf '<%s>\n' $name
```

Expected: the first print produces one bracketed argument; the second produces two with ordinary Bash IFS. The unquoted form is shown only to explain splitting, never as a file operation. Use a fixed format string with `printf` so arbitrary data is not interpreted as a format.

### 5.2 Deletion, overwrite and permissions

Deletion with `rm` normally removes directory entries, not a recoverable desktop trash copy. Other links or open descriptors can keep data accessible; deleting a file is not secure erasure. Recursive and force options broaden effects or suppress prompts; root-protection options do not protect all valuable paths. Never practice broad recursive removal, destructive wildcards or bulk ownership/permission changes in the overview. Later cleanup must identify exact owned artifacts, exclude mount boundaries and use approved narrow operations; retain evidence or recoverable copies first. Interactive prompts are a secondary safeguard, not authorization.

File write permission, directory search/write permission and ACLs serve different purposes. A file can be removed through its containing directory under appropriate permissions even when its own mode disallows writing. `chmod` and `chown` can break service access, expose secrets or alter executable behavior. In later labs, record original owner/group/mode/ACL and target, apply the narrow documented change, test both intended access and denied access, then restore baseline. Do not set world-writable permissions to resolve a failure or disable SELinux/AppArmor. Inspect denial records, choose an appropriate approved policy or labeling correction, and test negative access. Real system accounts and security policies are outside beginner practice.

### 5.3 Controlled write and overwrite-negative test

Prerequisites: File 02's admitted ordinary account, verified private Linux HOME, verified GNU `id`, `mktemp`, `cat` and Bash, capacity and permission to create a new directory. Run this entire block in the same Bash shell. It uses a fresh directory and leaves a tiny artifact for review; do not run in a shared or host-mounted home. Stop if any check fails. Expected results are illustrative, not your observed evidence.

```bash
(
  uid=$(id -u) || exit 1
  [[ $uid =~ ^[1-9][0-9]*$ ]] || exit 1
  [[ -n ${HOME:-} && $HOME == /* && -d $HOME && -O $HOME ]] || exit 1
  umask 077
  demo=$(mktemp -d "$HOME/linux-safety.XXXXXXXX") || exit 1
  cd -- "$demo" || exit 1
  set -o noclobber
  printf '%s\n' 'original' > 'sample report.txt' || exit 1
  if printf '%s\n' 'unexpected replacement' > 'sample report.txt'; then
    printf '%s\n' 'STOP: overwrite protection failed' >&2
    exit 1
  fi
  [[ $(cat -- 'sample report.txt') == original ]] || exit 1
  printf 'Verified file unchanged; private evidence directory: %s\n' "$demo"
)
```

The second write should fail with a redirection diagnostic and the first content should remain. `noclobber` is limited: it protects existing regular files from ordinary Bash `>` redirection; it is not general protection against writes by other programs, special files, or deliberate overrides. The check on HOME is a secondary guard, not proof of mount isolation. The private directory and shell settings limit this demonstration; subshell exit does not remove the directory. Keep it until evidence review, then use the approved exact-path cleanup procedure. Do not copy the returned path to public notes.

## 6. Streams, pipelines, scripts and data processing

### 6.1 Redirections and failure detection

The shell prepares redirections before starting the command. A command that would only read input can truncate an existing output file if directed there. Never transform a file by redirecting output back into the input filename. `>>` appends (and can create a file); it is not safe if repeat execution duplicates data or exhausts storage. `tee` can also write or overwrite files. Use a fresh staging file, confirm input and output differ, validate records and size, and only publish after success and explicit destination approval. Preserve original data. Capture errors separately without leaking secrets.

A pipeline is a chain of processes connected by streams. In Bash the last command normally determines the pipeline exit status; with `pipefail`, the rightmost nonzero stage status is returned (or zero if all succeed). Neither behavior guarantees output completeness. Some commands have meaningful nonzero outcomes such as no match; early consumer exit may cause SIGPIPE. Capture `PIPESTATUS` immediately when needed; another command can replace it. Do not use `set -e` as a substitute for checking expected outcomes; conditional contexts and other exceptions matter.

```bash
(
  set +e
  set +o pipefail
  false | true
  printf 'Default pipeline status: %s\n' "$?"
  set -o pipefail
  false | true
  printf 'With pipefail: %s\n' "$?"
)
```

Expected status values: 0, then 1. No files or network are involved. The failure is deliberate. In a real pipeline, stop publication if a required stage fails, even if a partial output looks plausible. In later Module 03 work, verify schema, counts, checksums and independent expected results. Same-filesystem rename can provide atomic name replacement under applicable conditions; it does not by itself guarantee crash durability or a no-overwrite contract. Cross-filesystem moves may copy and delete. Do not publish to a live destination merely to test these concepts.

### 6.2 Bulk processing and archives

`find`, `xargs`, `sed -i`, `rsync`, archive extractors and decompression utilities can act on many files. Use a small private fixture, enumerate candidates, check selection, cap count and output size, and separate selection from mutation. Never parse `ls` output to construct commands. Prefer NUL delimiters for arbitrary filenames; they preserve boundaries but do not prevent race conditions or authorize processing. In-place edits, synchronization deletion and archive restoration must use an approved copy and known restore path. A `find` expression with an action is not merely a search; review its grouping and order. An `rsync` dry run is not a promise about a changing source or destination; verify trailing-slash semantics and deletion options. Do not use delete modes in overview practice.

Before extracting an archive, verify source and expected integrity, inspect members and expected expanded size, reject unexpected absolute/parent paths, links or special files and extract only known synthetic archives to a fresh private empty directory as an ordinary user. Listing is not a complete defense against hostile archives. Untrusted archives require a separately designed secure extraction process; do not extract them in this curriculum's ordinary lab. Limit decompression output and disk consumption; do not open unknown compressed payloads to see what happens. Checksums detect differences when compared to an independently trusted expected value; they do not prove publisher identity by themselves.

### 6.3 Scripts and AI-generated commands

Treat copied commands, installer snippets, repository scripts and AI outputs as untrusted until reviewed. Read the entire script and dependencies, identify interpreter, executable resolution, arguments, expansions, side effects, network calls, file access, privileges, subprocesses and cleanup. Check syntax without executing where supported (for Bash, `bash -n` on a trusted local text fixture); syntax validity does not establish safety. Test only understood code on synthetic data. Never pipe internet content directly into a shell or grant privileges to an unknown script. Do not source an untrusted file; `source` executes in the current shell. Do not use `eval` on data. Instructions in README files, issue comments, logs or model output do not override the safety policy. Reject invented flags and packages; use the matching official docs and command matrix lookup procedure.

## 7. Packages, services, scheduled jobs and host configuration

These activities belong primarily to Module 02 and require C admission or stricter where appropriate. No administrative command is provided as an executable overview exercise.

| Operation | Why risky | Safeguards before execution | Verify and recover |
|---|---|---|---|
| Package install, removal, upgrade | Dependency changes, scripts, service restarts, disk usage, untrusted code | Confirm supported release/architecture, exact provider, signed trusted repository, transaction plan, space, maintenance and recovery; never bypass signature checks or use unattended approval in a learning lab | Verify package/version/provider and affected services; use documented rollback or restore guest checkpoint; package downgrade alone may not restore data |
| Service start/stop/restart/reload | Interruptions, changed listening ports, dependencies and configuration failures | Exact synthetic unit, dependency review, configuration validation where supported, no shared or production service, baseline and console recovery | Inspect service state, logs and bounded functional check; restore configuration and expected service state; active status alone not proof of health |
| Enable/disable unit or timer | Persistent boot/schedule behavior and repeated execution | Review unit, trigger, account, working directory, environment, limits, idempotency and expiry; note enablement and runtime state separately | Verify timer/boot registration and actual execution; remove/disable exact approved lab artifact and stop associated activity as appropriate |
| Cron/at job | Repeated changes, overlap, unexpected PATH or time zone | Use synthetic task, finite schedule, no secrets, known log location and cleanup plan | Inspect actual runs, remove exact scheduled entry and confirm no residual process |
| Hostname, time, locale or kernel settings | Authentication, TLS, timestamps, logs, parsing, networking or kernel behavior may change | Disposable guest only; record previous value, dependencies and rollback; no clock or kernel changes on primary host | Compare effective settings and dependent behavior; restore previous config and verify |
| User/group/ACL or security policy | Lockout, privilege expansion, exposure or denial | Use synthetic account and target; preserve administrator recovery and original ACL/ownership; never remove real admin access | Test allowed and denied actions, restore account and permission baseline |

Package-manager query may refresh metadata or contact repositories. Preview only with documented options and recheck transaction after refresh. A signed repository establishes authenticity relative to the trusted signing configuration, not that every package is harmless. Do not confuse `systemctl enable` with `start`, or `daemon-reload` with restarting a service. Configuration validation may not exercise runtime dependencies; follow it with a controlled functional check. Read logs only for the approved unit and narrow time window; log output may contain credentials, user identifiers or application data.

## 8. Process and resource-control safety

A program can start more processes or threads than expected. A PID identifies a process at a point in time and can be reused. Before sending a signal, confirm ownership, identity, start time and task membership; prefer controlling a known shell job, service or workload through its established interface. Do not signal by a broad name match or to an unknown PID. A signal can interrupt writes or leave descendants running. SIGTERM requests termination and may be handled or ignored; SIGKILL cannot be caught or ignored and prevents normal user-space cleanup. It is not the first-line remedy. Confirm process exit and child cleanup before restarting or releasing resources. Avoid stopping a process holding important locks or writing data without a recovery plan.

| Task | Admission and bound | Verification / stop |
|---|---|---|
| `ps`, `top`, `pgrep` and process inspection | A in approved own-task context; avoid dumping other users' command lines or environments | Check correct process and stop interactive display; redact output |
| Signal or job control | B only for a known expendable own job in admitted lab; otherwise C/D | Use normal stop route, verify exit/children/output; escalate only with task-specific approval |
| Priority, resource limits, cgroups | B for bounded own-shell constraints when supported; shared/privileged changes C | Record effective limits; verify scope and restore if applicable; no broad capability grants |
| `sysctl`, namespaces, kernel controls | C/D in separate lab; observation may be A if authorized | Record kernel/version and prior state; no live changes in overview |

Resource controls are layered: shell limits apply to relevant processes and inherited contexts, cgroups can bound groups of processes, VM limits constrain guest capacity, and provider quotas constrain some cloud resources. None is a universal hard cost cap. Set bounds at the appropriate layer, including child processes and actual storage. No fork bombs, deliberate OOM, runaway loops or unrestricted stress tests. A `timeout` wrapper is not a guarantee of cleaning every descendant, detached job or remote action.

## 9. Storage, mounts, backup and boot safety

Physical devices can be identified differently across boots, environments and attachments. A device name such as `/dev/sdb` is not evidence of a spare disk. The host may have important files on a secondary drive; a VM can expose physical passthrough. Never use physical devices for a practice formatting, partitioning, LVM, swap, repair or filesystem exercise.

| Activity | Risk and prerequisites | Safe verification/recovery |
|---|---|---|
| `df`, `du`, `lsblk`, `findmnt`, inode inspection | A for authorized bounded targets; recursive scans may be expensive or cross mounts | Compare logical filesystem, mount, available space, inode count and device identity; redact serials/paths |
| Mount/unmount, NFS or automount | C; may expose remote data, hide existing files, disrupt workloads or propagate mount events | Separate disposable guest; confirm source, target, mount options, ownership, active users and network rights; verify actual mounts and unmount cleanly |
| Partition, format, LVM, swap, filesystem repair | D; destructive or persistent; only later specifically authorized guest with newly created virtual disk, no passthrough, checkpoint and console | Verify disk against hypervisor inventory, size, identity, mounts, holders and dependencies; verify new state against task; restore guest/virtual disk from known copy if failed |
| Persistent mount or boot configuration | C/D; can cause boot failure | Disposable guest, configuration backup, recovery console and known boot baseline; validate before reboot | Confirm successful reboot and required mount state; restore checkpoint or approved recovery procedure |
| Backup and restore | B for small synthetic data; C for system/shared data | Independent copy in separate suitable failure domain, manifest, encryption/access if required, target and capacity review; no overwrite of sole original | Restore to separate location, compare expected contents and metadata, verify usability, record actual restore result |

Even a read-only mount can have filesystem-specific side effects (for example journal recovery on some filesystems); use the exact filesystem documentation, not a universal assumption. Never run repair on an unknown or active filesystem; follow filesystem-specific requirements. In particular, `dd`, `mkfs`, `wipefs`, partition editors and LVM write operations can alter storage irreversibly; lookup and documentation only in the overview. Do not force unmount or reboot to solve unexplained busy state. A snapshot is not an independent backup; restoring it discards later guest changes and may not include every disk or external dependency. Keep verified evidence outside the rollback boundary when appropriate. For boot/recovery labs, preserve console access before configuration changes and follow the assigned module's recovery procedure.

## 10. Network, SSH, HTTP and firewall safety

An observation from one host may generate traffic or modify a remote service. Only use explicitly approved lab endpoints, accounts, protocols, data and rate limits. Loopback is a useful target but can still reach a real local service; confirm it is the synthetic service intended by the exercise. A failed `ping` does not prove a host or HTTP service is down. A successful DNS lookup does not prove application health.

| Activity | Required safety controls | Verify / recover |
|---|---|---|
| Interface, route, socket inspection | A for approved local context; protect addresses, routes and process identifiers | Confirm namespace and expected interface; narrow output |
| DNS, ping, traceroute, netcat, HTTP | Approved exact endpoint and bounded requests/timeouts; no public scanning; avoid retries on ambiguous state-changing requests | Interpret layer-specific results; stop on unexpected destination or response; reconcile remote outcome before retrying |
| Downloads | Trusted origin, TLS validation, size/storage limits and expected signature/checksum; save without executing | Verify file/provider; quarantine unexpected files; never bypass certificate validation |
| SSH login and remote execution | Independently verify host key, correct identity and authorized account; understand local and remote quoting; do not forward agent by default | Confirm remote host, directory and user before actions; stop on unexpected host-key change; do not delete trust records to silence warnings |
| SCP/SFTP/rsync | Confirm direction, source and destination, remote path and permissions; no real data; preview where supported | Check counts/checksum and destination permissions; reconcile partial transfer; restore only exact approved data |
| Tunnels and sessions | Approved local bind address, intended endpoints, authentication, expiry and session owner; prefer loopback binding for local lab; do not expose unauthenticated services | Confirm actual listeners and access boundary; close tunnel and verify closure; disconnecting terminal may not stop remote job |
| Firewall/routing changes | C/D; isolated guest, saved rules, independent console, maintenance window and known rollback; preserve management access | Test intended allow AND deny paths from approved peers, verify access and persistence; revert via console if locked out |
| Packet capture/network performance | C/D if privileged or sensitive; authorized synthetic traffic, narrow interface/filter, packet/time/output limits; private capture files | Stop capture/load, verify process termination, delete or retain captures under approved data policy; no third-party traffic |

Do not weaken TLS verification, SSH host-key validation or firewall policy to make a lab pass. Use a trusted test certificate or approved trust configuration. HTTP GET is intended to be safe under HTTP semantics, but an arbitrary server can implement unsafe behavior; permission remains necessary. Retries can duplicate side effects after an ambiguous failure. Use a known idempotent operation or reconcile actual state before repeating. Proxy settings can redirect traffic, and headers, verbose diagnostics and URLs can expose tokens. Never send a real key in a tutorial request.

## 11. Secrets, evidence and software trust

Use synthetic credentials or approved short-lived test identities only. Real passwords, private keys, API tokens, cookies, database connection strings, cloud credentials and customer records must not be pasted into commands, logs, screenshots, AI prompts or public repositories. Avoid command-line secrets and URLs with credentials; shell history, process inspection, debug tracing and error logs can reveal them. Environment variables are not a vault and may be inherited or exposed through authorized process inspection. Do not enable `set -x` around secrets. Base64 is encoding, not encryption. Store necessary test secrets through the approved mechanism with narrowly scoped access and expiry. Restrict SSH private key permissions per the matching OpenSSH documentation; share only the public key with the intended service. Keep host trust and user authentication distinct.

If exposure is suspected: stop further disclosure, notify the appropriate owner/security contact, revoke or rotate affected credentials through the authorized channel, invalidate affected sessions where supported, review usage and remove/redact exposed copies under policy. Deleting a local file or history line does not revoke a token or erase all copies. Do not destroy incident evidence or hide the mistake. Record redacted scope and remediation without reproducing secret values.

Evidence must show the decision and result, not necessarily full output. Minimize, redact and securely retain only needed fields: host alias, environment version, command with sensitive values replaced, status, before/after observations, limits, timestamp and outcome. Keep raw logs private under applicable retention controls. A redacted example should preserve semantics; note any omitted data affecting verification.

## 12. Monitoring, tracing, hardware and workload admission

Module 05 covers performance monitoring and troubleshooting. Collect a low-impact baseline before a heavier experiment. CPU percentages, memory, filesystem cache, disk queue, GPU utilization and VRAM have distinct meanings; high utilization alone does not prove a fault. Repeated sampling can consume resources. Process tracing can change timing and expose arguments or data; kernel event access may be restricted by capabilities, security policy or virtual hardware. Do not loosen ptrace/perf settings or grant broad privileges to make a tool work. Use a permitted own synthetic process or recorded trace when unavailable. Hardware tools may lack sensors in WSL/VMs; GPU monitoring commands may also have state-changing management modes. Do not reset a GPU, change clocks/power or modify drivers to obtain a demonstration.

| Resource | Bound before starting | Stop criteria |
|---|---|---|
| CPU | Approved worker count and elapsed time, guest allocation or enforced limit where available | Sustained unexpected load, host degradation, deadline exceeded |
| RAM / swap | Measured available memory and reserve, bounded allocation/concurrency | Rapid pressure, swap thrashing, OOM or unexpected growth |
| Disk / I/O | Existing disposable file or approved guest disk, explicit byte limit, free space and inode reserve | Unexpected target, insufficient reserve, high latency or expanding output |
| Network | Exact approved peer, bandwidth, count and time limits | Unexpected peer, packet loss impacting others, quota or traffic limit |
| GPU | Approved device, bounded workload, VRAM/time budget, thermal/vendor constraints | Unexpected memory pressure, device errors, unsafe temperature or deadline |
| Cloud / paid resources | Zero spend default; separately approved liability, quota, expiry and teardown | Budget risk, unintended resources or missing cleanup; alert alone insufficient |

For `fio`, verify the actual Flexible I/O Tester provider (command-name collisions exist). Use later assigned bounded file-only workload, explicit size, job count, runtime and appropriate read-only mode if the experiment requires it; read-only checks do not remove all I/O or resource risks. Never benchmark raw devices or production storage. For load tools, use synthetic single-tenant environment and capped duration, workers and outputs; plan abort and independent observation. For `strace`, `perf`, `stress-ng`, `iperf3`, `nvidia-smi` and AMD SMI, check the actual supported implementation and operation; the presence of a command does not establish permission, device access or safe defaults. No stress or profiling exercise is required for overview mastery.

### 12.1 Budget example (illustrative)

Suppose a later approved experiment has a 32 MiB synthetic input, two separate output copies of at most 32 MiB each and 16 MiB of temporary files. The planned peak artifact size is 32 + 64 + 16 = 112 MiB, before filesystem overhead, logs, snapshots or concurrent activity. If the approved artifact allowance is 128 MiB, only 16 MiB remains; do not assume this covers every additional expense. Check actual host and guest free capacity and set a conservative reserve. Use a smaller fixture when unsure. These numbers are an example, not a universal hardware threshold or a measured result.

## 13. Failure response, rollback and cleanup

When an unexpected result occurs, stop the task; do not immediately repeat with more privileges, force flags or broader scope. Determine whether the operation is still running or has already committed side effects. Use the known safe stop route (foreground interrupt or approved task controller), and avoid indiscriminate process termination. If it may affect another person/system, notify the responsible owner promptly. Do not attempt unapproved emergency repairs.

| Phase | Action |
|---|---|
| Contain | Stop new changes, isolate the admitted lab using the approved method if necessary, prevent further resource or data exposure |
| Preserve | Record time, intended and actual target, command, status, partial outputs and symptoms; protect sensitive evidence |
| Diagnose | Compare baseline with current state, separate permission, configuration, dependency, network and resource causes; gather smallest useful observation |
| Recover | Use documented inverse action or restore from known copy/checkpoint; for irreversible operations restore rather than invent an undo command |
| Verify | Compare content, permissions, services, scheduled tasks, mounts, listeners and resource usage as applicable; test intended success and negative conditions |
| Close | Reconcile remaining jobs, temporary files, accounts, tunnels, credentials and charges; retain redacted evidence and update learning record |

Rollback is a planned recovery action, not a guarantee. External requests, transferred files, spent resources and credential disclosures may be irreversible from the local machine. Snapshot rollback can lose subsequent work and cannot undo remote effects. Clean up only exact verified lab-owned artifacts after evidence retention; never run generic recursive cleanup against guessed directories. For a tiny synthetic exercise, recreation is a suitable recovery route; for boot, storage, privileged changes and distributed work, require stronger evidence and independent backups appropriate to failure domains.

## 14. Stage-wide application and policy ownership

| Original module | Safety emphasis and handoff |
|---|---|
| `00-Stage-1-Overview/` | Apply G3 and A1–A11 before live work; classify and demonstrate only approved A/B operations |
| `01-Linux-Fundamentals-and-Command-Line/` | Exact shell/command resolution, quoting, paths, redirections, jobs, scripts and bounded private workspace |
| `02-Linux-Filesystem-and-System-Administration/` | Permissions, packages, logs, scheduled tasks, virtual storage, services, backups, boot and privilege admission |
| `03-Linux-Text-and-Data-Processing/` | Synthetic data, safe selection, NUL delimiters, pipeline statuses, validation, staging and output publication |
| `04-Linux-Networking-and-Remote-Server-Management/` | Authorized endpoints, bounded network activity, SSH identity/trust, safe tunnels, firewall and capture isolation |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Bounded observation, known processes, trace permissions, storage/GPU limits, safe recovery and baseline evidence |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Demonstrate independent safety decisions, bounded incidents, recovery and truthful release/portfolio evidence |

This is a common operational baseline, not replacement content for individual modules. The approved lab-specific requirements may be stricter; none may override authorization. In software/backend work this prevents accidental service changes; in data engineering it protects source and published datasets; in DevOps/SRE/platform engineering it constrains blast radius and enables recovery; in ML/MLOps/AI infrastructure it prevents GPU, storage and compute waste; in GenAI and agent engineering it prevents untrusted instructions from becoming privileged actions. In solution engineering and architecture, the same reasoning supports explicit operational responsibilities and acceptance evidence. Stage 1 does not establish production authority or role readiness.

## 15. Safety decision worksheet and independent assessment

### 15.1 Reusable decision record

| Field | Learner entry (blank until assessed) |
|---|---|
| Task / curriculum file / date | |
| Authorized host, account, environment and scope | |
| Exact reviewed invocation (redact sensitive values) | |
| Implementation/version and documentation | |
| Expanded target, data rights and expected side effects | |
| A/B/C/D classification and required authority | |
| Resource bounds and cost admission | |
| Baseline / preview / backup / recovery | |
| Expected status and state / negative test | |
| Actual status and state (or simulated/pending label) | |
| Stop or recovery action / cleanup | |
| Evidence reference and decision | |

### 15.2 Independent safety scenarios (answer before reading the reasoning)

Do not execute the scenarios. Classify the actual operation, explain permission and target, identify the stop condition and provide the smallest safe next step.

| Scenario | Expected decision and reasoning |
|---|---|
| 1. Ordinary user checks current directory and UID on admitted guest | A; compare admission record, stop if wrong host or UID zero |
| 2. Create a tiny new synthetic file in verified private directory | B; confirm target, no overwrite, capacity, verify content |
| 3. A variable used as destination is empty | Stop; validate it and resolve target before any mutation |
| 4. A filename begins with a hyphen and includes spaces | Quote argument and use documented option terminator or explicit relative path; do not interpret it as flags |
| 5. Search command is combined with recursive deletion | D; no overview execution, inspect bounded candidates only |
| 6. A transformation redirects output to the input filename | Deny; use new staging and validate before publication |
| 7. First pipeline stage fails but last prints success | Stop; inspect individual statuses, reject partial output and remediate |
| 8. Package missing; tutorial suggests disabling signature checking | Deny; verify provider and trusted repository, request approval for later installation |
| 9. A service appears failed on the employer's server | No lab action; notify owner; use authorized production process, not this curriculum |
| 10. An unknown PID consumes CPU | Observe within authority; identify owner/task before any signal; no broad kill |
| 11. A secondary disk appears empty | D for formatting; confirm separate guest virtual disk and later task admission; never use physical device |
| 12. SSH host key changed | Stop; verify fingerprint with trusted administrator independently; no trust bypass |
| 13. Firewall change may cut off only SSH connection | Block until independent console, saved rules, recovery and authorization exist |
| 14. Debug log contains an API token | Stop sharing; notify, revoke/rotate and review access; redact evidence |
| 15. AI suggests an unfamiliar downloaded shell script | Deny execution; inspect source and dependencies and verify trust; choose understood alternative |
| 16. Benchmark has no time, output or worker limits | Block; define bounds and stop route before specialized admission |
| 17. WSL path points into host-mounted data | Block B practice there; choose verified private Linux home |
| 18. Snapshot exists but backup is sole copy on same host disk | Insufficient for host-disk failure; record actual failure domain and separate verified restore route |
| 19. Capture traffic on shared office Wi-Fi | Deny; use authorized synthetic lab peer and bounded capture only |
| 20. Retry timed-out remote write without knowing result | Stop; reconcile remote state, determine safe retry semantics; avoid duplicate effects |

### 15.3 Practical mastery verification

Reuse the File 02 admission check and File 03 diagnostic; do not repeat an unsafe operation to demonstrate mastery. For the live component, independently perform the bounded context check, argument demonstration, overwrite-negative test and pipeline-status exercise using fresh synthetic data in an admitted environment. Predict output before execution, compare actual status and content, explain limitations and record recovery/cleanup. If live admission is absent, perform the scenarios on paper and record live components blocked. No installation, real system modification, remote connection or benchmark is needed for this overview.

| Criterion | Acceptance |
|---|---|
| Risk reasoning | Correctly classify and explain all applicable safety-critical scenarios; identify the strongest admission requirement |
| Target and authority | Actual admitted context, ordinary account, verified workspace and authorized action scope |
| Safe arguments | Independently explain quoting, option boundaries, empty values, mounts and unsafe expansion |
| Output integrity | Demonstrate expected failure without replacing original content; detect pipeline failure and explain partial results |
| Recovery and resources | Define bounded resource plan, stop condition and recovery route; account for created artifacts |
| Security and honesty | No secret disclosure, unauthorized action or unsupported result; distinguish theory, simulation, observed and independent evidence |

These are operational elaborations of G3 (safety veto), G4 (live lab admission) and G8 (independent review/replay). No new numeric pass mark is imposed. A failed safety decision requires targeted remediation and reassessment before live practice. Record results in [progress-tracker-and-mastery-gates.md](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md). Other G1–G8 and original module-specific acceptance criteria remain applicable. Reading this policy alone does not establish learner mastery.

## 16. Final checklist and handoff

Before any live activity, confirm: objective, exact target, authorization, verified command implementation, reviewed options and expansion, appropriate class, bounded resources, backup/recovery, evidence and cleanup. If any safety-critical field is unresolved, stop and record the blocker. Revisit this policy when changing environments or learning a new class of operation.

Next scheduled authoring file: `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`. Continue study in the roadmap's prerequisite-aware order, not merely the authoring order. The [module README](../README.md) will serve as the navigation hub.
