# Lesson 47 — Custom systemd service unit configuration

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC06-Systemd-Services-and-Logging/`  
**Original lesson number:** 47 · **Scheduled development position:** 32/70  
**Suggested study time:** 3–4 hours, plus a separately authorized guest session. No cloud subscription, GPU, or package installation is required for the offline exercise.

## 1. Purpose and learning outcomes

You already know how to inspect a service, start or stop it, distinguish activation from enablement, investigate its journal, and reason about log retention. This lesson connects those skills into an engineering deliverable: a small, explicit service definition whose executable, environment, identity, lifecycle, failure policy and evidence can all be reviewed. A systemd unit is an operating-system integration contract, not an application implementation. You do not need to know web frameworks, Python application development, container orchestration or distributed deployment to complete the lesson.

Imagine a dataset preparation tool that works when you type a command in a terminal but fails when run unattended. Your interactive shell provides a working directory, environment, identity and possibly a terminal. A service manager is a different execution context. The unit makes those assumptions explicit so that an administrator can reproduce, inspect and recover the workload without relying on a developer's interactive session. It also defines when a process counts as started, how the manager should react to failure, and which resources and capabilities should be available. Good configuration reduces accidental privilege, ambiguity and incident diagnosis time, but cannot make a broken application correct.

By the end, independently:

- Write and explain a minimal non-privileged oneshot service, using the roadmap's exact `lab-example.service` marker example. Distinguish `[Unit]`, `[Service]` and optional `[Install]`.
- Select a service type based on the executable's behavior; interpret startup completion, exit status, retained state and actual readiness.
- Predict systemd command argument parsing, specifier and environment expansion; explain how they differ from Bash. Configure a reproducible working directory and non-secret environment.
- Explain system versus user service identity, protected executable paths, minimal permissions, restart rate limiting and foundational hardening. Choose resource budgets without treating configuration as proof of enforcement.
- Validate unit candidates and their drop-ins without executing them. Diagnose a missing executable and an incorrect list override. Verify an executable's behavior independently from the service manager.
- In an admitted disposable guest, install only the named owned test unit, reload the user manager, request activation, collect a fresh marker and status, perform a controlled nonzero exit, stop if appropriate and return to the recorded baseline.
- Produce a unit, validation evidence, status and log evidence, negative-test interpretation and cleanup record. Defend your configuration without AI assistance.

**Scope:** reuse service lifecycle, activation and logs rather than reteach Lessons 27–30. More detailed cgroup/resource limits, scheduling, secrets, mandatory access control and recovery are owned by their later lessons. Do not create a production daemon, provision a real system account, publish an inference endpoint or enable automatic boot activation in this exercise.

## 2. Prerequisites, progression and safety admission

| Reuse | Required skill |
|---|---|
| Stage 0 OS processes, memory, boot and virtualization | Process identity, inherited descriptors/environment, guest boundary, PID 1, resource units |
| Module 01 shell and script foundations | Quoting, shebang, arguments, explicit exit status, absolute paths, `printf`, conditional checks |
| [Lesson 10](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization and least privilege |
| [Lesson 06](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) and [Lesson 07](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Ownership, path traversal, file modes and masks |
| [Lesson 13](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Capacity and inode admission |
| [Lessons 22](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [23](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Baseline integrity and configuration diff |
| [Lesson 27](27-systemd-service-units-and-systemctl-status-start-stop.md) | Service types, jobs and dependency ordering |
| [Lesson 28](28-systemctl-enable-disable-restart-and-daemon-reload.md) | Disk vs loaded vs running generations; enablement vs activation |
| [Lesson 29](29-journalctl-filtering-boot-unit-time-and-priority.md) | Scope, invocation, boot, time, priority and output limits |
| [Lesson 30](30-var-log-logs-logrotate-and-retention.md) | Logging destinations and retention |
| [Lesson 40](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Maintenance admission and rollback |
| [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Preview: preserve original and verify recovery before actual configuration mutation |

Entry diagnostic: Which UID should run a user unit? Why is `After=` not a readiness probe? Why can a valid oneshot become inactive? What does `cmp -s` status 1 mean? Explain the difference between `systemctl --version` and an accessible manager. If unsure, revisit the appropriate prerequisite first. For live guest work complete the relevant recovery concepts from Lesson 38; the offline exercise is self-contained.

Study sequence: conceptual contract → annotated unit → predict parsing and failure cases → read the installed `man systemd.service`, `man systemd.exec`, `man systemd.unit`, `man systemd-analyze`, `man systemctl`, `man systemd.resource-control` where available → run the bounded offline investigation → independent practice → guest-only execution and evidence. The local lesson can be studied before the rest of the administrative module; live activation is gated separately.

Evidence labels: **D** documented behavior; **I** illustration or calculation; **S** synthetic model or fixture; **E** observation from actual execution; **P** pending. Offline parser execution (E) on synthetic configuration (S) does not mean the service ran. A direct invocation of `printf` or `false` is a payload test, not a systemd runtime test. Learner evidence must be collected independently.

Safety classifications: **R** bounded authorized read-only inspection; **F** a newly created private synthetic fixture; **V** a supervised disposable guest with explicit authorization; **H** prohibited in this curriculum context. Section 9 is R/F; Section 10 is V only. No root or `sudo`, no real service changes, no package installation, no `systemctl enable`, no lingering changes, no boot or reboot operation, no global policy, no changes to system directories, no real credentials, no unrestricted loops or third-party units. Do not start an alternative init system or grant a container privileges to make a test pass. Never run examples against a real production service. Do not copy a unit over an existing name, symlink, alias, vendor definition or drop-in. Do not remove a collision to make the lab work. The candidate directory and private runtime directory are not a sandbox, chroot or separate manager security boundary. Inspect only known synthetic files. No concurrent writer under the same account. If ownership, scope or recovery cannot be established, stop.

## 3. From application command to service contract

### 3.1 The manager's responsibilities

```text
reviewed executable + arguments + data + configuration
                       |
   unit source [Unit] [Service] optional [Install]
                       |
        offline parser / dependency verification
                       |      (no workload execution)
          approved placement and daemon-reload
                       |
           loaded manager unit + job graph
                       |
          execution context: UID/GID, cwd, env,
          descriptors, namespaces, cgroup policy
                       |
                 execve / process tree
                       |
          exit / readiness / timeout / signal
                       |
         result, lifecycle state and journal events
                       |
         independent workload acceptance / recovery
```

The unit is normally a regular text file ending in `.service`. It is read by the appropriate system or user manager. The manager resolves dependencies and schedules start jobs; where applicable it creates a cgroup, prepares credentials, filesystem and resource settings, connects standard streams and invokes the executable. The kernel enforces the available access and resource controls. Some policies require kernel features or manager privileges and can be unavailable or differently effective. A process does not gain privileges merely because it is described by a unit. Conversely a system manager may launch services with privileged identity unless explicitly configured otherwise. Do not confuse configuration validation with runtime enforcement.

The service manager supervises processes and records results. It is not an application scheduler for batches in the distributed-systems sense, a load balancer, a deployment orchestrator, a secrets vault or a complete health-check solution. Your application still needs a correct executable and appropriate independent acceptance tests.

### 3.2 Choose scope before authoring

| Dimension | User manager | System manager |
|---|---|---|
| Typical manager | Per-account systemd instance | Normally systemd PID 1 |
| Identity | Invoking account (ordinary non-root here) | Often root unless service identity is specified |
| Local author location | `$XDG_CONFIG_HOME/systemd/user/` (normally `~/.config/systemd/user/`) | `/etc/systemd/system/` |
| Vendor sources | Distribution user-unit directories | `/usr/lib/systemd/system/` or distribution equivalent |
| Client | `systemctl --user` | `systemctl --system` |
| Lifecycle | Depends on user-manager lifetime | System manager lifecycle |
| Lesson use | Guest-only synthetic workload | Offline comparison and later reviewed extension only |

`--user` is not a synonym for run-as-user on the system manager. It contacts the current account's manager; a unit there ordinarily runs with that account's credentials. Omit `User=` and `Group=` in the user example. An unprivileged manager cannot switch arbitrarily to other users. A system unit should use a specifically provisioned service account with minimal supplementary groups, protected binary/configuration, required writable directories and no unnecessary privileges. Account creation belongs to Lesson 05; no account mutations here. A user unit is not automatically available at machine boot; reuse Lesson 28's explanation of manager lifetime and activation. Never add `sudo` to a user-manager command to fix a bus error.

### 3.3 Exact roadmap example: `lab-example.service`

This is the original minimal candidate; it is not authorization to install it on the host.

```ini
[Unit]
Description=Bounded Linux administration lab marker

[Service]
Type=oneshot
ExecStart=/usr/bin/printf "LAB_MARKER\n"
NoNewPrivileges=yes
```

| Line | Meaning and expected effect |
|---|---|
| `[Unit]` | Common metadata and relationships |
| `Description=` | Human-readable purpose; no secret information |
| `[Service]` | Execution and supervision configuration |
| `Type=oneshot` | Start job waits for the configured startup command(s) to finish successfully |
| `ExecStart=` | Directly invoke the installed `printf` executable with the marker argument |
| `NoNewPrivileges=yes` | Requests a no-new-privileges execution policy; does not remove privileges already held |
| No `[Install]` | No ordinary installation/enablement instructions; use explicit activation only |

`printf` writes eleven bytes: ten ASCII characters plus LF. Successful execution ordinarily returns exit 0. With no retained active state, the oneshot normally ends inactive after completing. The service is not required to remain running. The default start timeout for oneshot can be disabled; the guest extension explicitly sets finite start and stop timeouts. The marker is synthetic evidence of reaching the payload; it is not a benchmark, health proof or persistent result store.

### 3.4 Section and directive guide

| Section/directive | Design question | Common error |
|---|---|---|
| `[Unit] Description=` | Can another operator identify the purpose? | Including secrets or confusing identity |
| `Wants=`, `Requires=` | What must be pulled into a job? | Assuming a weak requirement propagates failure |
| `After=`, `Before=` | What must be ordered if jobs are scheduled? | Expecting `After=` alone to start a dependency |
| `ConditionPathExists=` | Is a precondition satisfied? | Treating a skipped unit as executed |
| `StartLimitIntervalSec=`, `StartLimitBurst=` | How many starts are acceptable within a window? | Treating the burst as a lifetime retry counter |
| `[Service] Type=` | What is the startup completion contract? | Using oneshot for a forever-running worker |
| `ExecStart=` | What exact executable and arguments run? | Supposing pipes/redirection are shell syntax |
| `ExecStartPre=`, `ExecStartPost=` | What bounded pre/post work is truly needed? | Hiding complex workflows or starting long-lived processes in pre-hooks |
| `WorkingDirectory=` | Where are relative paths resolved? | Assuming the invoking terminal's cwd |
| `Environment=`, `EnvironmentFile=` | Which non-secret values are supplied? | Expecting Bash expansion or storing credentials |
| `User=`, `Group=` | Which approved account runs a system service? | Running as root to bypass a path error |
| `Restart=`, `RestartSec=` | What failure policy and delay apply? | Unbounded restart loops |
| `TimeoutStartSec=`, `TimeoutStopSec=` | What activation and stop budgets are acceptable? | Assuming the manager timeout equals application SLA |
| `RuntimeMaxSec=` | What runtime cap applies for a supported service type? | Using it as the timeout for oneshot startup |
| `StandardOutput=`, `StandardError=` | Where should diagnostic output go? | Unbounded or confidential logs |
| `[Install] WantedBy=` | Which target gets an enablement relationship? | Assuming it starts the unit immediately |

The table is a design reference, not a ready-to-deploy production unit. Each directive has version-specific syntax and defaults. Consult the local manual before adding it. Dependencies and conditions are not interchangeable; a failed assertion, false condition, failed dependency and executable failure have different effects. Reuse Lesson 27's ordering model; don't add `network-online.target` for a local marker with no network dependency. For a network worker, network initialization ordering still does not prove a remote service is reachable.

## 4. `ExecStart` and execution environment

### 4.1 Argument parsing is not Bash

Systemd parses unit syntax itself. The first command token identifies an executable (prefer an absolute verified path; supported releases can also search a fixed set of directories for a simple executable name). It does not normally invoke a shell. Quoting groups tokens and supports systemd's own escape rules. Shell redirection, glob expansion, pipelines, command substitution and shell variables should not be assumed. A newer implementation may support explicit shell-execution prefixes; do not use them here. If a real task genuinely needs a shell, write a small reviewed script with an explicit interpreter, known shebang, bounded behavior and documented status contract, rather than a complex inline expression. Never build shell code from untrusted arguments or embed credentials in command lines.

Illustrative argument comparison (not standalone operations):

| Unit command value | Predicted contract |
|---|---|
| `/usr/bin/printf "LAB_MARKER\n"` | One format argument; outputs marker and newline |
| `/usr/bin/printf "%%s\n" "two words"` | `%%` becomes literal `%` via specifier handling; two words passed as one data argument |
| `/usr/bin/printf "%%s\n" "*.csv"` | Literal glob pattern argument, not filename expansion |
| `/usr/bin/printf "%%s\n" "a" ">" "b"` | `>` is data in this quoted example, not output redirection |
| `/usr/bin/printf "%%s\n" ${LAB_LABEL}` | Environment value preserved as one argument under systemd expansion rules |
| `/usr/bin/printf "%%s\n" $LAB_LABEL` | Separate unbraced variable word is subject to systemd splitting; zero or more arguments |

The manager's `%` specifiers and `$` environment replacement are separate mechanisms. `%h` is the home-directory specifier (in user context the user manager's home); `%n` identifies the full unit name, `%i` is the instance component for a template. `%%` represents a literal percent, which matters for `printf` formats. In a direct shell invocation, `printf '%s\n' 'two words'` is correct; do not copy doubled `%` from a unit into a shell printf format. Likewise, systemd `${LAB_LABEL}` substitution is not equivalent to all Bash expansion forms. Environment substitution is not a way to choose an arbitrary executable path. Use a fixed path. No `+`/`!` privilege-changing prefixes, no `-` ignore-failure prefix in this lesson.

### 4.2 Environment and working directory

A service should not depend on a developer sourcing `.bashrc`, running from the repository, or activating a virtual environment interactively. In a system service the default working directory is normally `/`; in a user service it is generally the user's home. Explicitly select the required path, and verify it exists with appropriate traversal permission. A valid executable can still fail before it runs because its cwd is invalid. Dependencies on required mounts may be added automatically for working/data-directory directives. Reuse filesystem/mount knowledge; do not make storage changes.

The following candidate is for offline validation and a conceptual argument test. It uses non-secret data only:

```ini
[Unit]
Description=Synthetic argument contract
[Service]
Type=oneshot
WorkingDirectory=%h
Environment="LAB_LABEL=two words"
ExecStart=/usr/bin/printf "LABEL=%%s\n" ${LAB_LABEL}
TimeoutStartSec=5s
Restart=no
UMask=0077
NoNewPrivileges=yes
```

Predict `LABEL=two words` plus LF (16 bytes) with the braced substitution. The direct command in Section 9 corroborates expected payload behavior using explicit shell arguments; offline validation checks the unit, but neither proves the manager's actual argument construction. In a real guest compare the actual log marker with the prediction if this optional case is authorized; it is not required for the minimal marker lab.

`Environment=` is a list of assignments, not `export` syntax, and shell variable expansion does not happen in its assignments; specifier expansion may apply. `EnvironmentFile=` reads assignments using systemd's own grammar, not a shell script. Do not source such files as shell code; do not use a leading `-` to conceal absence of a required file. In a system service `PassEnvironment=` can select manager environment values; user-manager services normally inherit that manager's environment. Values from explicit directives may override inherited values. Do not dump an entire environment to debug. Inspect only named non-secret parameters and approved evidence. In Python deployments an absolute virtual environment interpreter such as a protected application-specific `.../venv/bin/python` can avoid dependence on shell activation. This is a design concept, not a backend programming requirement.

### 4.3 Secrets and privilege boundary

Passwords, tokens, database connection credentials and private keys must not be in unit files, `Environment=`, `ExecStart` arguments, examples, version control or diagnostic output. A restricted environment file does not magically prevent disclosure once values are passed into a process environment. Process inspection, children, crash dumps or management APIs can reveal them. Use an approved secret-delivery mechanism; systemd credential facilities such as `LoadCredential=` are available on supporting versions and allow applications to read a credential file from a unit-specific location. Such facilities do not independently solve key rotation, storage authorization or application handling. See Lessons 37 and 41 later; no real secrets here. Avoid collecting `systemctl show -p Environment` from real services.

Executable paths, configuration, parent directories and dependencies must not be writable by unintended identities. A privileged manager executing a user-writable program is a serious boundary violation. Use ordinary permission and ACL reasoning first; do not apply `chmod 777`, run as root, disable MAC or bypass safety checks to fix a startup error. Distinguish read access to a file, traversal access to all parent directories, execute permission, supported executable format and available interpreter. A script's shebang can be wrong even when the file itself exists. The exact marker uses a distribution-supplied regular executable checked at admission, not a user-downloaded script.

## 5. Service types, failure and restart policy

### 5.1 Select the smallest lifecycle contract

| Workload | Candidate type | Evidence of successful start | Additional evidence |
|---|---|---|---|
| Short deterministic marker or batch action | `oneshot` | Startup commands finish successfully | Output/content, result and exit status |
| Foreground worker | `exec` | Successful executable invocation | Readiness and representative work |
| Foreground worker using early start convention | `simple` | Early process launch | Exec success and application readiness |
| Application implementing notification protocol | `notify` | Expected notification | Independent health and functional check |
| Traditional daemon which forks | `forking` | Expected startup protocol completes | Reliable main PID and functionality |
| D-Bus service | `dbus` | Required bus name is acquired | Functionality and service contract |

Reuse Lesson 27 for service state definitions. `RemainAfterExit=yes` allows successful actions to remain logically active after they exit, e.g., an initialization action with a matching deactivation concept. It is not evidence that a process continues running. For our marker omit it so another explicit invocation can run the marker again. Multiple `ExecStart=` commands are permitted for oneshot; a non-oneshot service normally has one. `ExecStartPre` must finish before normal startup and must not launch long-running background workers; `ExecStartPost` has a service-type-dependent boundary. Do not use success hooks to hide application errors. A stop action must respect the application's shutdown contract; `ExecStop=` is not necessary for the marker. A normal stop can signal the managed processes and then apply timeout/termination rules; a graceful stop must be verified, not assumed. `ExecStopPost=` can run after unsuccessful startup; do not put destructive cleanup there.

### 5.2 Restart decisions

`Restart=` controls automatic restarts for eligible process outcomes. Choose `no` for an explicit educational oneshot; a real foreground worker may use `on-failure` with an appropriate delay and start-rate policy. `always` does not mean a manager should restart after an explicit stop; it also cannot be used with oneshot (`on-success` is disallowed there too). Restart policies consider more than exit codes: signals, timeouts, watchdogs, success-status overrides and restart-prevention options can alter decisions. Consult the exact type and policy table. Never hide failure by treating all nonzero statuses as accepted.

| Ordinary process exit (no overrides, long-running service) | `no` | `on-failure` | `always` |
|---|---|---|---|
| Exit 0 | No | No | Yes |
| Exit 1 | No | Yes | Yes |

The six cells are a synthetic model checked in the local lab. They are not live service restart observations. Restart delays reduce churn, but `StartLimitIntervalSec` and `StartLimitBurst` limit starts within a time interval, not total lifetime attempts; after the interval or other documented resets, starts can be possible again. External activation can request further jobs. An explicit stop normally suppresses automatic restart for that operation. A runtime limit may itself cause a failure and eligible restart; it is not a total job-series budget. Never use the worker candidate below as an instruction to create a failure loop.

Offline-only foreground candidate:

```ini
[Unit]
Description=Bounded foreground worker candidate
StartLimitIntervalSec=30s
StartLimitBurst=3
[Service]
Type=exec
ExecStart=/usr/bin/sleep 5
Restart=on-failure
RestartSec=2s
RuntimeMaxSec=10s
TimeoutStartSec=5s
TimeoutStopSec=5s
NoNewPrivileges=yes
```

This has no workload logic or network requirement. It serves to study the parser and override mechanism. The normal payload would exit 0 after roughly five seconds, subject to scheduling and manager behavior. `RuntimeMaxSec` does not apply to oneshot in the same way; for a bounded oneshot use `TimeoutStartSec`. No automatic boot policy is present. A real batch retry policy must also consider whether operations are idempotent and whether repeated writes, job submissions or billed requests are safe. A systemd restart is not an application transaction rollback.

### 5.3 Negative runtime case

```ini
[Unit]
Description=Bounded controlled failure
[Service]
Type=oneshot
ExecStart=/usr/bin/false
Restart=no
TimeoutStartSec=5s
NoNewPrivileges=yes
```

`false` is a valid executable returning nonzero (the verified GNU utility returns 1). The unit should pass offline validation. In an admitted guest a start job is expected to fail, the unit to report an unsuccessful result, and the main executable status to be 1; verify rather than assuming a specific systemctl return code. Distinguish the client status from the process status (`ExecMainStatus`) and from `Result`. The utility does not need to print a failure marker: the manager's status/log evidence is the appropriate source. No automatic retry and no deliberate resource exhaustion are required.

## 6. Logging, hardening and resource awareness

### 6.1 Output contracts

Services can connect standard streams to the journal, a file, a socket, or another configured destination. The typical default stdout destination is the journal and stderr inherits stdout, but manager policy can differ. For the guest candidate set `StandardOutput=journal` and `StandardError=journal` explicitly and verify that the authorized user can retrieve the fresh record. `journalctl --user-unit=lab-example.service` is different from system `-u`; use a bounded current-boot, time and record count as in Lesson 29. Do not assume `-p warning` includes a normal marker. Preserve separate application output, systemctl command status and actual service result. A log message may be delayed, filtered, dropped or retained only briefly; a missing marker requires investigation, not a success assumption. A line containing `READY` is not inherently application readiness. Traditional file logs need the writer reopen/rotation contract from Lesson 30; don't use shell redirection in `ExecStart` to route logs.

### 6.2 Layered hardening

```text
ordinary service identity + protected executable/configuration
          + narrowly granted access to data directories
          + execution privilege controls
          + optional filesystem / namespace restrictions
          + optional cgroup resource budgets
          + mandatory access controls, application validation, observability
```

A single directive is not a sandbox certificate. Start with an ordinary account and minimal code. Add restrictions one at a time in an authorized environment, validate, test expected functionality and expected denial, observe diagnostic evidence, and restore the approved baseline if incompatibility occurs. Some directives rely on namespaces or delegation unavailable to user managers, containers or certain kernels. A parser may accept options which do not take effect at runtime. Do not weaken a security policy merely to achieve a passing test. Inspect policy and requirements with the responsible owner.

| Setting (awareness only except as used in synthetic candidates) | Design purpose | Limitation / verification |
|---|---|---|
| `NoNewPrivileges=yes` | Prevent acquiring new privileges via execution of privileged files | Does not revoke existing rights or stop all IPC; inspect the actual process status where authorized |
| `UMask=0077` | Restrict ordinary creation modes | Doesn't repair existing files; ACLs and explicit mode changes can affect resulting permissions |
| `ProtectSystem=strict` | Make much of filesystem read-only within applicable namespace | Must explicitly admit required writes; some user-manager/kernel contexts cannot provide the restriction |
| `ProtectHome=` | Restrict access to home-related paths | May hide required input; not a substitute for correct ownership |
| `PrivateTmp=yes` | Separate service's temporary view where supported | Shared temporary-file coordination may break; not complete filesystem isolation |
| `ReadWritePaths=` | Specify exceptions to applicable read-only mount restrictions | Does not grant DAC/MAC permission or make underlying read-only filesystems writable |
| `CapabilityBoundingSet=` | Restrict capabilities available to the service | Requires correct manager context and capability design; no added capability here |
| `PrivateDevices=yes` | Restrict available device view | Can break GPU/device-dependent workers; do not disable blindly or expose all devices |
| `RestrictAddressFamilies=` | Limit creation of applicable socket families | Not a general network egress policy; existing descriptors and implementation limitations matter |
| `StateDirectory=`, `RuntimeDirectory=` | Request manager-created state/runtime paths | Scope, ownership and lifetime differ; do not confuse runtime with durable data |
| `MemoryHigh=`, `MemoryMax=` | Reclaim/throttling pressure and hard memory boundary under applicable cgroups | May cause OOM; not equivalent to GPU memory or RSS limit |
| `CPUQuota=` | Constrain aggregate CPU time relative to one CPU | Not a core reservation or latency guarantee |
| `TasksMax=` | Limit applicable cgroup task count (threads count) | Can cause worker/thread creation failure; verify workload needs |
| `LimitNOFILE=` | Per-process descriptor limit | Not total service file count or cgroup capacity |

No actual resource controller changes, namespace restrictions or hardening enforcement are exercised in the local lab. Deeper Linux resource isolation belongs to [Lesson 35](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) and [Lesson 36](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md); secrets and MAC to [Lesson 37](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [Lesson 41](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) and [Lesson 42](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md). Do not use `systemd-analyze security` scores as proof of security; it can be a review aid in a matching version/scope with a reviewed candidate. A score is not an adversarial assessment or functional test.

### 6.3 Later system-unit extension: design record, not install instructions

For a future service managed by the system manager, identify a dedicated provisioned account and group, root/administrator-controlled executable and unit, only the minimum approved writable state and required read paths, bounded restart and resource policy, appropriate logging and a tested stop contract. Review actual identity via authorized `systemctl show` properties and process identity, not merely `User=` text. Account provisioning, security policy, deployment and rollback require separate approval. A user service in this lesson deliberately needs no system-account change. A unit with `User=root` or a missing `User=` under the system manager must not be mistaken for our safe user case. Do not install a system unit with the same name as the guest test.

## 7. Placement, configuration overrides and validation

### 7.1 Source layout and precedence

```text
vendor/path/worker.service              (packaged definition)
/etc/systemd/system/worker.service      (full local system replacement if needed)
/etc/systemd/system/worker.service.d/
    10-local.conf                       (reviewed override)
    20-resources.conf                   (reviewed override)
```

For system units, local `/etc` overrides generally take precedence over `/run` and vendor locations for same-named definitions; user units have distinct paths. Use `systemd-analyze --user unit-paths` and installed manuals in the admitted guest rather than guessing search order. Drop-ins are merged after the main file, with same-name precedence rules and lexicographic ordering for different names. Prefix/template/alias/type-wide drop-ins can also apply; therefore reviewing only the visible main file may miss effective configuration. Avoid touching vendor files. Use a minimal reviewed drop-in where possible; a complete replacement can obscure vendor improvements. Some list directives accumulate, while scalar directives commonly replace earlier values. Consult individual semantics; dependencies cannot in general be removed by blank assignment in a drop-in.

### 7.2 Actual parser experiment: replace rather than append

For the `Type=exec` worker, suppose the base unit uses `ExecStart=/usr/bin/sleep 5`. This candidate drop-in is deliberately invalid because it adds another startup command:

```ini
[Service]
ExecStart=/usr/bin/sleep 3
```

The corrected candidate resets the list before adding the replacement:

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/sleep 3
```

In Section 9, the actual verifier rejects the first variant and accepts the second. This is a useful concrete example of why an override should be checked against the effective combination, not only validated as an isolated fragment. `systemctl edit` writes overrides in a real manager scope; `systemctl revert` can remove multiple overrides and should not be used as a casual cleanup mechanism. We use neither in the local lab. Preserve exact original bytes and metadata; restore only the authorized changed file. Reconcile installation links if they changed (Lesson 28); this exercise uses no enablement.

### 7.3 Verification and publication sequence

| Interface | Classification | Use and limitation |
|---|---|---|
| `systemd-analyze --version`, `systemctl --version` | R | Client version, not live reachability |
| `systemd-analyze --user verify FILE` | F | Offline user-scope checking where supported; inspect stderr and status |
| `systemd-analyze verify FILE` | F | System-scope fallback; not user-scope evidence |
| `--man=no --generators=no --recursive-errors=yes` | F | Suppress man checks/generator execution, make applicable warnings contribute to failure; version-dependent |
| `systemctl --user cat UNIT` | V/R in guest | Inspect known source and drop-ins |
| `systemctl --user daemon-reload` | V | Manager re-reads configuration; may affect dependency graph and other units; not a workload restart |
| `systemctl --user start UNIT` | V | Start named reviewed candidate; capture client status immediately |
| `systemctl --user show UNIT -p LoadState -p ActiveState -p SubState -p Result -p ExecMainStatus` | V/R | Inspect explicit state properties; not automatic acceptance |
| `journalctl --user-unit=UNIT -b -n 20 --no-pager` | V/R | Bounded relevant records; add a fresh time boundary |
| `systemctl --user stop UNIT` | V | Request controlled stop if needed |

`systemd-analyze verify` can detect malformed directives, missing executables, conflicting command configuration and some dependency problems. Not all warnings necessarily make its default status nonzero. Even with strict diagnostic checks it cannot establish accessible data at runtime, command side effects, successful initialization, effective UID, enforcement of sandboxing, journal delivery, or correctness. `--generators=no` intentionally omits generator-created dependencies; some real services depend on them. Never disable real generators system-wide. A nonzero parser result is not a service runtime status. A passed configuration must still be validated on its actual manager and followed by a real functional test.

Workflow: save → diff → validate → verify destination absent (or separately authorized replacement and backup) → place candidate → daemon-reload → inspect loaded definition → start → gather exact result and fresh evidence → stop if needed → remove only owned test definitions → daemon-reload → confirm restoration. No live enablement, automatic reboot or uncontrolled restarts. If cleanup or rollback fails, stop and report; do not hide residual state.

## 8. Engineering mathematics and troubleshooting

### 8.1 Seven worked examples (I unless specified)

**1. Output contract.** `LAB_MARKER` has ten ASCII characters; LF is one byte. Expected output = 10 + 1 = **11 bytes**. `LABEL=` is six bytes, `two words` nine bytes, LF one byte → **16 bytes**. The local direct executable experiment checks both byte sequences. The manager's journal may serialize extra metadata, so its disk use is not 11 bytes.

**2. Creation mask.** Assume a regular file creation request of octal `0666` and no inherited default ACL. Apply mask `0077`: `0666 & ~0077 = 0600`. Owner can read/write; group and others have no ordinary permission. Existing modes remain unchanged; directory creation, ACL inheritance and explicit chmod require separate reasoning. `UMask=` affects the launched process under the configured manager, not the offline verifier's own behavior.

**3. Memory budgeting.** An illustrative 128 MiB service budget = `128 × 1,048,576 = 134,217,728 bytes`. Two independent workers each budgeted 128 MiB have a nominal sum of 256 MiB. From a hypothetical 512 MiB available allocation, the nominal remaining budget is 256 MiB. Do not allocate all memory from this subtraction: kernel, shared services, cache, parent limits, workload peaks and swap semantics matter. `MemoryMax=128M` in systemd uses a binary suffix. Model GPU VRAM separately; no GPU is required here.

**4. CPU quota.** `CPUQuota=50%` is half of one CPU's time budget, not half of a 16-core machine. Over a modeled 100 ms period this permits 50 ms of aggregate CPU time for the quota. Three services with `CPUQuota=20%` each have a nominal sum of 60% of one CPU; parent cgroups and contention may reduce realized capacity. CPU time limits do not establish wall-clock completion, throughput or a guaranteed minimum allocation.

**5. Restart timeline.** In an illustrative policy with three starts, each consuming five seconds before failure, and two delays of two seconds, serial elapsed time is `5+2+5+2+5 = 19 seconds`. This is a time-budget calculation, not a guarantee of exactly three total starts from `StartLimitBurst=3`. The start-rate interval is separate and actual jobs can be delayed, fail differently or be triggered again.

**6. Rolling restart capacity.** Suppose six independent inference workers each have validated capacity of 120 requests/s. Required serving capacity including reserve is 480 requests/s. Minimum serving count = `ceil(480/120)=4`; nominal concurrent restart batch = `6−4=2`. Allowing for an additional unexpected failure reduces the batch to one. This reuses Lesson 40; it is not advice to deploy an inference system before learning application engineering. Actual model warm-up, traffic distribution, GPU health and latency matter.

**7. Acceptance gate.** Four required Boolean checks are unit validation (V), successful execution (E), correct fresh output (O), restored baseline after lab (R). Acceptance is `V AND E AND O AND R`. There are `2^4=16` combinations; only one satisfies all four. Passing 3/4 = 75% coverage, but the missing mandatory check blocks acceptance. The local model verifies the Boolean structure only. A learner's actual guest evidence remains required.

### 8.2 Diagnose the boundary before changing anything

| Symptom | Likely boundary | Safe next investigation |
|---|---|---|
| Cannot connect to user bus | Wrong environment or unavailable user manager | Check identity, guest/session prerequisites and client version; don't switch to root |
| Unit not found | Placement, name, scope or manager reload | Confirm exact candidate, admitted search path, loaded state; don't overwrite collisions |
| Bad setting / unknown directive | Typo, section, unsupported version | Read installed manual, check offline diagnostics; remove only incorrect authorized candidate setting |
| More than one `ExecStart=` | List merge on non-oneshot | Inspect all relevant drop-ins; reset list before approved replacement |
| `203/EXEC` | Manager could not invoke executable | Check path, mode, parent traversal, interpreter, format, applicable MAC; do not chmod broadly |
| `200/CHDIR` | Working-directory preparation failed | Verify intended cwd exists and is accessible to service identity |
| `217/USER` | Identity/user namespace preparation problem | Review account and scope; do not introduce root or create accounts ad hoc |
| `Result=exit-code`, `ExecMainStatus=1` | Actual command returned an unaccepted status (if normal exit) | Inspect fresh scoped diagnostics and payload contract; differentiate manager-defined exit statuses |
| Success but inactive | Expected non-retained oneshot or exited process | Compare service type, status, fresh marker, workload-specific contract |
| Active but no output/health | Different layer of evidence | Check collection destination, time, unit scope, permissions and independent application test |
| Start-limit hit | Repeated failures or rapid requests | Stop repeated attempts, identify cause and review recovery; no blind reset/restart loop |
| Permission denied under hardening | DAC, MAC or namespace constraint | Inspect precise path/identity, compare approved access policy; preserve security controls |
| Resource limit or OOM | Memory/task/CPU constraints or workload need | Inspect approved metrics and actual manager properties; no deliberate exhaustion |
| File edited but behavior unchanged | Stale manager-loaded or running generation | Compare source/loaded/runtime evidence; approved reload/restart only |

Do not treat symbolic status values as universal across manager versions; consult `systemd.exec` and actual status output. `systemctl status` can report inactive with a nonzero client status; do not convert that to an executable failure. Use `ExecMainCode`, `ExecMainStatus` and `Result` together, accounting for whether the main process was invoked and exited or was signaled. A failed service can retain failure state until explicitly reset or collected; a successful unit may be garbage-collected, so record evidence promptly and correlate the journal. Never run `reset-failed` broadly. Preserve the evidence before any authorized recovery.

### 8.3 Compatibility and remediation

| Environment | Appropriate pathway |
|---|---|
| Full Linux guest with systemd user session | Complete offline exercise then authorized guest workflow |
| WSL with systemd and functioning user manager | Use only if separately authorized as disposable guest; do not alter WSL boot config here |
| Container with a non-systemd PID 1 | Offline verifier and direct payload/model only; no privileged container or nested init setup |
| Older systemd | Read installed version's manuals; flags such as strict verification or newer service types may differ; mark unavailable tests P |
| OpenRC, runit, other init system | Recognize different service contracts; use matching disposable systemd guest for this module |
| No verifier or Python | Perform paper config review and expected results; stop executable exercise, record P, use an existing suitable environment later |

No paid VM or new hardware is necessary for the paper and offline work. Use a course-provided or existing disposable guest for the remaining competencies. Do not claim that changing the scope to system validation proves user execution; do not remove security restrictions or run as root to resolve missing tooling. Actual production orchestration remains outside this lesson.

## 9. Guided bounded practical — offline unit validation and payload tests (R/F)

**Goal:** produce five private candidates, verify them with the installed systemd parser, examine two controlled invalid configurations, corroborate two marker payloads and a nonzero utility status, check a small decision model, then prove cleanup. Use Bash in a trusted ordinary non-root Linux account. Confirm the required utilities, installed parser options and a private home with a simple canonical absolute path (ASCII letters/digits/underscore/dot/hyphen/slashes, no spaces). The script stops if prerequisites do not hold. It is supplied reference code; predict outcomes before running and read the comments. Do not copy it into a privileged shell. Local time budget: seconds under the tested environment, bounded per command; not a guarantee. 16 MiB free and 100 free inodes are conservative admission thresholds for this small fixture, not a quota. Set per-file and per-process limits in a subshell; no global settings. A private runtime directory can be used for offline user-scope verifier initialization; it is not a real user session or a launched service manager.

**Checkpoints and predicted results**

| Checkpoint | Expected evidence | Classification |
|---|---|---|
| CP1 | Non-root, zero effective/permitted capabilities, supported tools, bounded private space | R/F |
| CP2 | Five unit files, baseline digests | F |
| CP3 | Original roadmap marker passes offline user validation where possible | E on S |
| CP4 | Failure payload, argument example and worker unit pass offline validation | E on S |
| CP5 | Missing executable candidate rejected by verifier | E on S |
| CP6 | Duplicate start command rejected; reset and replacement accepted | E on S |
| CP7 | Direct marker 11 bytes, label 16 bytes, false status 1 | E on S (not a service) |
| CP8 | Six restart cases, sixteen gate combinations and arithmetic | S executed |
| CP9 | Five original unit hashes unchanged, exact inventory and cleanup | E on S |

**Execution block** (single Bash subshell; no live manager operations):

```bash
(
set -Eeuo pipefail
umask 077
export LC_ALL=C PATH=/usr/bin:/bin
[[ $(id -u) != 0 ]]
awk '/^Cap(Prm|Eff):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
for tool in systemd-analyze systemctl timeout stat sha256sum cmp chmod mktemp mkdir rmdir df awk grep ps head cat /usr/bin/printf /usr/bin/false /usr/bin/sleep /usr/bin/python3; do command -v "$tool" >/dev/null; done
cd -- "$HOME"
[[ -O . && -d . && $(pwd -P) = "$HOME" && $HOME =~ ^/[a-zA-Z0-9_./-]+$ ]]
read -r avail < <(df -Pk . | awk 'NR==2 {print $4}')
read -r inodes < <(df -Pi . | awk 'NR==2 {print $4}')
[[ $avail =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]]
(( avail >= 16384 && inodes >= 100 ))
lab=$(mktemp -d -- "$PWD/lesson47.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i' -- "$lab")
printf 'fixture=%s identity=%s\n' "$lab" "$identity"
cd -- "$lab"
[[ $(stat -c %a .) = 700 && -O . ]]
trap 'printf "STOP: retain private fixture %s (%s); inspect exact inventory before cleanup\n" "$lab" "$identity" >&2' ERR
ulimit -f 1024
ulimit -v 524288
unset SYSTEMD_UNIT_PATH SYSTEMD_BUS_ADDRESS SYSTEMD_LOG_TARGET SYSTEMD_LOG_LEVEL DBUS_SESSION_BUS_ADDRESS DBUS_SYSTEM_BUS_ADDRESS XDG_RUNTIME_DIR
export SYSTEMD_LOG_COLOR=0 SYSTEMD_LOG_LOCATION=0
printf 'CP1 non-root admission; PID1=%s\n' "$(ps -p 1 -o comm=)"
systemd-analyze --version | head -n 1
mkdir -- runtime units
chmod 00700 -- runtime units
cat > units/lab-example.service <<'UNIT'
[Unit]
Description=Bounded Linux administration lab marker

[Service]
Type=oneshot
ExecStart=/usr/bin/printf "LAB_MARKER\n"
NoNewPrivileges=yes
UNIT
cat > units/lesson47-failure.service <<'UNIT'
[Unit]
Description=Bounded controlled failure
[Service]
Type=oneshot
ExecStart=/usr/bin/false
Restart=no
TimeoutStartSec=5s
NoNewPrivileges=yes
UNIT
cat > units/lesson47-env.service <<'UNIT'
[Unit]
Description=Synthetic argument contract
[Service]
Type=oneshot
WorkingDirectory=%h
Environment="LAB_LABEL=two words"
ExecStart=/usr/bin/printf "LABEL=%%s\n" ${LAB_LABEL}
TimeoutStartSec=5s
Restart=no
UMask=0077
NoNewPrivileges=yes
UNIT
cat > units/lesson47-override.service <<'UNIT'
[Unit]
Description=Bounded foreground worker candidate
StartLimitIntervalSec=30s
StartLimitBurst=3
[Service]
Type=exec
ExecStart=/usr/bin/sleep 5
Restart=on-failure
RestartSec=2s
RuntimeMaxSec=10s
TimeoutStartSec=5s
TimeoutStopSec=5s
NoNewPrivileges=yes
UNIT
cat > units/lesson47-invalid.service <<UNIT
[Unit]
Description=Missing private executable
[Service]
Type=oneshot
ExecStart=$lab/absent-executable
UNIT
[[ ! -e $lab/absent-executable && ! -L $lab/absent-executable ]]
sha256sum units/*.service > baseline.sha
printf 'CP2 five candidates prepared\n'
# A private XDG runtime directory allows offline user scope without a live bus.
verify() {
  XDG_RUNTIME_DIR="$lab/runtime" SYSTEMD_UNIT_PATH="$lab/units:" \
    timeout 10s systemd-analyze "$@" --man=no --generators=no --recursive-errors=yes verify "$candidate"
}
candidate="$lab/units/lab-example.service"
# Distinguish scope initialization failure from candidate rejection. Do not
# fall back on arbitrary parser errors; inspect diagnostics and stop if unclear.
if verify --user > user.out 2> user.err; then
  [[ ! -s user.err && ! -s user.out ]]
  scope=(--user)
  printf 'CP3 user-scope offline verification accepted\n'
else
  rc=$?
  if ! [[ $rc = 1 ]] || ! grep -Eq 'Failed to (lookup RuntimeDirectory path|initialize manager|start manager|lookup user runtime directory)' user.err; then
    printf "Unexpected user verification failure; inspect diagnostics.\n" >&2; exit 1
  fi
  scope=()
  verify > system.out 2> system.err
  [[ ! -s system.err && ! -s system.out ]]
  printf 'CP3 user initialization unavailable; system-scope fallback accepted\n'
fi
# Reuse the chosen scope, never contact the live manager.
check() {
  local expected=$1 label=$2 rc=0
  verify "${scope[@]}" > "$label.out" 2> "$label.err" || rc=$?
  [[ $rc = "$expected" ]]
  if [[ $expected = 0 ]]; then [[ ! -s $label.err && ! -s $label.out ]]; fi
  printf '%s status=%s\n' "$label" "$rc"
}
candidate="$lab/units/lesson47-failure.service"; check 0 failure
candidate="$lab/units/lesson47-env.service"; check 0 env
candidate="$lab/units/lesson47-override.service"; check 0 worker
printf 'CP4 three additional valid unit files\n'
candidate="$lab/units/lesson47-invalid.service"; check 1 invalid
grep -F 'absent-executable' invalid.err >/dev/null
printf 'CP5 missing executable rejected\n'
candidate="$lab/units/lesson47-override.service"
mkdir -- units/lesson47-override.service.d
chmod 00700 -- units/lesson47-override.service.d
cat > units/lesson47-override.service.d/10-lab.conf <<'UNIT'
[Service]
ExecStart=/usr/bin/sleep 3
UNIT
check 1 duplicate
grep -Ei 'more than one ExecStart|multiple ExecStart' duplicate.err >/dev/null
cat > units/lesson47-override.service.d/10-lab.conf <<'UNIT'
[Service]
ExecStart=
ExecStart=/usr/bin/sleep 3
UNIT
check 0 reset
printf 'CP6 drop-in list reset accepted; duplicate rejected\n'
# Direct payload execution only: no manager, no unit parsing, no hardening.
timeout 5s /usr/bin/printf 'LAB_MARKER\n' > marker.out
printf 'LAB_MARKER\n' > expected.out
cmp -s marker.out expected.out
rc=0; timeout 5s /usr/bin/false || rc=$?
[[ $rc = 1 ]]
LAB_LABEL='two words'
timeout 5s /usr/bin/printf 'LABEL=%s\n' "$LAB_LABEL" > label.out
printf 'LABEL=two words\n' > label.expected
cmp -s label.out label.expected
printf 'CP7 direct payload: marker=%s bytes; false=%s; label=%s bytes\n' "$(stat -c %s marker.out)" "$rc" "$(stat -c %s label.out)"
timeout 10s /usr/bin/python3 -I - <<'PY'
from itertools import product
from math import ceil
# Model only: restart decision for ordinary exit codes, without overrides.
cases=[('no',0,False),('no',1,False),('on-failure',0,False),('on-failure',1,True),('always',0,True),('always',1,True)]
for policy,status,expected in cases:
    actual=policy=='always' or (policy=='on-failure' and status!=0)
    assert actual==expected
assert sum(all(v) for v in product((False,True),repeat=4))==1
assert 128*1024**2==134217728
assert 2*128==256 and 512-256==256
assert ceil(480/120)==4 and 6-4==2
assert 5+2+5+2+5==19
assert 0o666 & ~0o077==0o600
assert 3*20==60
print('CP8 six modeled restart cases; 16 acceptance combinations; arithmetic verified')
PY
sha256sum -c baseline.sha
[[ $(stat -c '%d:%i' -- "$lab") = "$identity" && $(pwd -P) = "$lab" && -O . ]]
# Exact inventory and deletion: reject unexpected files/links/directories.
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import stat
root=Path('.')
files={'baseline.sha','user.out','user.err','failure.out','failure.err','env.out','env.err','worker.out','worker.err','invalid.out','invalid.err','duplicate.out','duplicate.err','reset.out','reset.err','marker.out','expected.out','label.out','label.expected','units/lesson47-override.service.d/10-lab.conf'}
files |= {'units/'+s+'.service' for s in ['lab-example','lesson47-failure','lesson47-env','lesson47-override','lesson47-invalid']}
if Path('system.out').exists(): files|={'system.out','system.err'}
dirs={'runtime','units','units/lesson47-override.service.d'}
if Path('runtime/systemd').exists(): dirs.add('runtime/systemd')
actual={str(p) for p in root.rglob('*')}
assert actual==files|dirs, (actual-(files|dirs),(files|dirs)-actual)
import os
assert all(stat.S_ISREG(Path(p).lstat().st_mode) and Path(p).lstat().st_uid==os.getuid() for p in files)
assert all(stat.S_ISDIR(Path(p).lstat().st_mode) and Path(p).lstat().st_uid==os.getuid() for p in dirs)
for p in sorted(files): Path(p).unlink()
for p in sorted(dirs,key=lambda x:-x.count('/')): Path(p).rmdir()
PY
cd -- "$HOME"
[[ $(stat -c '%d:%i' -- "$lab") = "$identity" && -O $lab && ! -L $lab ]]
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]]
trap - ERR
printf 'CP9 baseline matched and cleanup verified\n'
)
```

**Interpreting the result.** Expect `CP1` through `CP9` and successful completion. Record actual version/scope, candidate acceptance, rejection statuses and sanitized diagnostics; record the direct utility statuses separately. In the verified implementation, `--user verify` succeeds with a private runtime directory, and may create an empty `runtime/systemd` directory. A supported system-scope fallback is permitted only for the recognized initialization problem, not arbitrary configuration errors. If the diagnostic or status is unexpected, stop and keep it P. Positive validation requires no diagnostics in this lab; the negative tests require both a nonzero code and expected diagnostic meaning. Do not weaken verification or omit a failed check simply because your environment is different. The `--recursive-errors=yes` option and output labels are version-dependent. For a missing option, consult the installed manual, record the incompatibility and use the paper case; do not silently switch to a less strict procedure.

Representative expected record (I; compare with your own execution):

```text
CP3 user-scope offline verification accepted
failure status=0
invalid status=1
duplicate status=1
reset status=0
CP7 direct payload: marker=11 bytes; false=1; label=16 bytes
CP9 baseline matched and cleanup verified
```

The failure unit passes validation because the executable is valid; the separate `false` direct invocation returns 1. There is no contradiction. `check` uses the actual verifier exit status; statuses 1 for two controlled rejections are deliberate. The Python model tests only ordinary exit codes and simple logic. It is supplied to avoid requiring programming beyond the learner's prerequisites. The exact list cleanup refuses unexpected names, links and object types rather than performing recursive deletion. If interrupted, note fixture pathname and device/inode printed at admission, inspect exact inventory without following links, confirm ownership and unchanged root identity. Remove only known created files and then empty directories in reverse order after review; leave unexpected objects untouched and escalate. No broad recursive cleanup. Never reuse an old fixture. If a candidate has to be retained for guest work, save the reviewed textual configuration separately before the local exercise or reconstruct it from Sections 3 and 5; do not skip cleanup just to carry runtime files forward.

**Local mastery check:** explain without notes why the successful verifier result for `lesson47-failure.service` does not contradict a failed runtime; explain why the corrected drop-in is accepted; compare 11-byte marker output with expected bytes; explain what has not been demonstrated. If any local checkpoint failed, record the issue and remediation instead of marking it passed.

## 10. Supervised disposable guest workflow and engineering applications (V only)

### 10.1 Guest admission and bounded candidate

Do not execute this section on your daily-use PC, primary WSL environment, shared VM, host, company system or production account. An explicitly authorized disposable VM with a functioning ordinary user manager, known journal access and a reviewed guest baseline is required. Use the existing dedicated non-root training user; no `sudo`, root service, login-linger modification or enabling at boot. Snapshot/recovery planning is required before this workflow and must include external state; reuse the relevant full Lesson 38 material before undertaking it. If the guest manager or journal is unavailable, record P; do not try to install an init system or change permissions on the journal. The guest administrator must confirm that daemon-reload is acceptable for this isolated manager and no unrelated jobs or units are affected.

Recreate the exact roadmap candidate in a fresh private workspace using Section 3.3. For the actual guest run append the following bounded controls to its `[Service]` section; this is a separate reviewed guest variant of the original marker:

```ini
TimeoutStartSec=5s
TimeoutStopSec=5s
Restart=no
StandardOutput=journal
StandardError=journal
UMask=0077
```

Keep the exact failure candidate from Section 5.3 as `lesson47-failure.service`, adding the same explicit journal destinations and `TimeoutStopSec=5s` if needed. Do not add `[Install]`. Verify both variants in the actual guest before publication. The marker and failure units contain only distribution-provided `printf`/`false`. Verify their paths and execution permissions, the current guest UID and the local manuals. No custom shell code is necessary. Reserve enough time for cleanup and recovery; stop at the first failed admission gate.

### 10.2 Eight gated guest checkpoints

Each row is a separate review step, not an automatically executable script. Commands below are **only** for the authorized named user-manager guest. Record client exit status immediately (e.g., use `if command; then rc=0; else rc=$?; fi` for expected failures), and maintain a private evidence record. For potentially hanging client calls use a locally supported bounded wrapper such as `timeout 15s`; timeout limits the client, not necessarily an already submitted manager job. Inspect actual state on timeout; do not assume cancellation or repeatedly submit jobs. Do not proceed automatically after a mismatch.

| Checkpoint | Action and evidence | Acceptance / stop condition |
|---|---|---|
| G1 — admission | Record ordinary UID, PID 1, installed version, explicit guest authorization and rollback baseline. Verify `systemctl --user list-units --type=service --no-pager` can contact the dedicated manager; inspect only synthetic names in evidence. Verify `journalctl --user-unit=lab-example.service -b -n 1 --no-pager` is accessible (an empty result is not proof of collection). | No real units changed; if manager or required journal unavailable, pending. |
| G2 — name and source admission | Use `systemd-analyze --user unit-paths` and `systemctl --user show lab-example.service -p LoadState -p FragmentPath -p DropInPaths` and same for failure unit. Check all relevant user-unit search paths, aliases, prefix/type drop-ins and installation links. Confirm both names and paths unused, no previously loaded object requiring cleanup, no timer or other unit referring to them, and candidate source ordinary owned files. Verify the selected per-user directory exists, is canonical, has trusted parent components and is writable only by authorized identity. | Any collision, ambiguous ownership, preexisting relationship, unexpected drop-in or unverified path → STOP. Don't remove or overwrite an existing unit to satisfy admission. |
| G3 — candidate validation | Inspect exact guest variants and expected hashes in private candidate directory. Run `systemd-analyze --user --man=no --generators=no --recursive-errors=yes verify` with both exact candidate filenames; use installed supported syntax. Confirm no unexpected diagnostics, review dependency graph and source differences. | Both positive validations required. Candidate bytes and ownership recorded. No publication on lint failure. |
| G4 — controlled placement and reload | In the verified unused user-unit directory, copy only the two admitted candidate files, using no-clobber semantics and explicit verification (copy returning zero is insufficient if it skipped); verify their digests, type, ownership, mode (e.g., 0600), and absence of unintended drop-ins. Run `systemctl --user daemon-reload`. Compare `systemctl --user cat lab-example.service` and loaded `show` properties against the exact approved candidate; same for failure unit. Record the exact paths and identities of the files created. | Candidate equals installed source; expected manager scope and effective settings. No enablement, no unrelated mutation. On failure restore baseline before further work. |
| G5 — positive start | Record a fresh UTC time boundary immediately before request (guest clock must be stable), capture previous journal record cursor if available. Run `systemctl --user start lab-example.service`, then `systemctl --user status lab-example.service --no-pager -n 5` and `systemctl --user show lab-example.service -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus -p InvocationID`. | Start success; main status 0 and result success if available. Inactive after completion is normal. Do not mistake a vanished unit or absent default values for actual execution. Record limitations if state has already been collected. |
| G6 — independent fresh marker | Query `journalctl --user-unit=lab-example.service -b --since "$started_utc" -n 20 --no-pager -o short-iso-precise` with `$started_utc` set to the exact UTC string recorded in G5 (e.g., `2026-01-15 10:00:00 UTC`, illustration only). Inspect actual `LAB_MARKER`, correlate scope, unit name, timestamp and invocation/cursor where present. Verify absence of unexpected extra executions within that interval. | Fresh expected marker required, not merely old log text. If journal filtering or collection fails, mark journal evidence P; an independently approved dedicated output-file variant can show payload execution but does not satisfy the journal gate. |
| G7 — controlled negative run | Start `lesson47-failure.service` once, capture client return code, then inspect its status and `show` result/status/code as above plus bounded current-boot fresh failure records (`--user-unit=lesson47-failure.service`). | Expected nonzero client status, `Result=exit-code` and main exit status 1 where recorded; no restart loop. Diagnose discrepant evidence without weakening policy. |
| G8 — stop, remove and restore | If any admitted test remains running or retained-active, request `systemctl --user stop` for that exact unit; verify no ongoing/pending work or unexpected children. After recording failure evidence, clear only that test's failed state via `systemctl --user reset-failed lesson47-failure.service` if it is still failed and authorized. Recheck exact file identities, hashes and ownership before removing only the two files created in G4. Do not remove existing directories, links or other units. Run `systemctl --user daemon-reload`; verify both units absent from search paths, no links, no ongoing jobs/active state, and original baseline intact. | Restore the recorded baseline, not just a missing source file. Historical journal evidence remains; do not delete or vacuum it. If manager state or filesystem restoration cannot be confirmed, stop/escalate and use authorized guest recovery. |

For G4, use the previously checked absolute source and target paths, not blindly `~/.config/systemd/user`. Example of a reviewed copy **pattern** (not runnable without admitted variables): `cp --no-clobber -- "$source" "$destination"`. GNU implementations may return status zero when skipping. Require destination absence immediately before copying, no same-account concurrent writers, check content and recorded identity immediately after copying, then set/check restrictive permissions if needed. For cleanup, `rm -- "$destination"` only after exact identity, name, type, owner and digest checks on the created file. If any check fails, do not delete. Never run `systemctl revert`, wildcard `rm`, recursive deletion or `reset-failed` on all units to restore this lab. A dedicated VM snapshot can be the approved fallback if the whole guest must be restored, but restoring external state requires its own plan.

Record status and log evidence at the time of each action; manager jobs are asynchronous at the system level even if a client waits for job completion. Query time may be later than a short oneshot's lifetime. If failure evidence is incomplete, a separately authorized repeat may be needed with better evidence capture; do not automatically repeat. A successful direct payload in Section 9 is not G5/G6. The lab is not complete until the guest gates and cleanup are independently observed.

### 10.3 Engineering case studies

| Case | Configuration reasoning | Acceptance and trade-offs |
|---|---|---|
| Data engineering batch preparation | One finite reviewed executable, explicit working directory and input identity, oneshot with finite startup timeout; no automatic retry unless output is idempotent | Exact dataset manifest and count verification; failed execution must not publish partial outputs. Retry can duplicate work or spend compute; reuse integrity lessons and later scheduling. |
| Backend service / software engineering | Foreground process using `Type=exec` or supported notification contract; protected program path and non-secret config; separate dependency ordering from service readiness | Test representative request and log evidence, not only active state. Reload may leave existing code running. |
| DevOps, SRE and platform operations | Version-controlled unit/drop-in review, least privilege, restart budget, clear timeout and recovery owner; stage updates one workload at a time | Compare effective configuration and runtime generation, gate on independent health, preserve prior unit and logs. A static lint success cannot certify production rollout. |
| ML / MLOps / GenAI infrastructure | Worker uses absolute interpreter/model references, read-only model artifacts where feasible, approved writable cache and logs, CPU/memory budget and device requirements | Verify expected model/version, successful synthetic inference, readiness and performance under representative load. GPU memory and device access are separate from host memory controls. No inference service or billed API calls here. |

Cloud and distributed workloads introduce separate identity, network and orchestration boundaries; this lesson prepares you to reason about the host service contract, not to build the entire platform. Keep unit files small, reviewed, reproducible and understandable to another engineer. A local unit cannot guarantee distributed exactly-once execution or recovery from lost external state.

## 11. Independent exercises — attempt without supplied solutions

Use only paper reasoning, a new private fixture, or the explicitly admitted guest described above. Do not run new service operations on the host. Do not ask for an AI-generated answer before completing your own attempt; explain your design and compare with manuals afterward. No additional infrastructure required.

1. Explain the lifecycle from saved `.service` file to actual process and application acceptance. Draw your own diagram with manager, kernel and log boundaries.
2. Annotate every directive in the original roadmap unit. Explain why a successful oneshot may become inactive and why it has no ordinary enablement policy.
3. Predict the argv and output for a non-secret value `three red apples` using both `${LAB_LABEL}` and `$LAB_LABEL`; explain why a literal `%` requires special care in unit command formats.
4. Identify four incorrect assumptions in a hypothetical unit that expects a terminal cwd, `PATH` from `.bashrc`, a shell pipe and a real token in `Environment=`. Propose safer design without actual secret material.
5. Choose appropriate service type for a finite hash calculation, a foreground worker and a notification-aware service. State what successful startup proves for each.
6. Design an offline candidate with a bounded marker, explicit timeout and no restart. Verify locally using the private workspace pattern, and record exact diagnostics without installing it.
7. Predict and verify a missing-executable rejection and a valid `false` candidate. Explain the different failure layers; do not start the failure unit outside the admitted guest.
8. Create an offline-only drop-in for an approved single-command foreground candidate. Demonstrate the difference between appending and replacing the startup list. Restore the original fixture and verify hashes.
9. Model six starts of four-second duration with a three-second delay between them. Calculate elapsed time under that explicit assumption; explain why a start-rate limit is not a six-attempt total budget.
10. Calculate nominal memory allowance for three 96 MiB workers under a 512 MiB aggregate budget; identify additional capacity reservations and what actual evidence is required. Calculate a regular-file mode for a requested `0666` with `UMask=0027` under ordinary no-ACL assumptions.
11. Build a troubleshooting table for missing unit, invalid cwd, failed executable invocation, nonzero payload, rate-limit hit and missing journal marker. Name evidence and a safe next step, not a blanket fix.
12. In the admitted guest only, complete G1–G8; submit the actual marker and actual controlled nonzero exit, exact source hashes, scope, status, failure classification and restoration evidence. If no guest is available, produce an evidence plan and mark all live checks P, not passed.
13. Write a one-page service operations handoff for a hypothetical ML batch worker: executable identity, approved user, cwd, non-secret config, timeout/retry, logging, minimum privileges, functional acceptance, rollback and unavailable evidence. Defend it orally without AI and without referring to your notes.

## 12. Evidence, mastery verification and curriculum handoff

### 12.1 Evidence record template

| Field | Learner record |
|---|---|
| Environment, manager scope, version, PID 1 | Actual observation |
| Authorization and guest recovery baseline | Exact scope and approved rollback plan; no secrets |
| Source filename, content digest, ownership/mode | Exact reviewed candidate and any drop-in |
| Prediction | Expected parser status, payload result, service state, marker and reason |
| Offline verifier command/status/diagnostics | E, S or P; distinguish system vs user scope |
| Direct payload command/status and content check | E on S, not service execution |
| Actual guest start/client status and result | E if observed, otherwise P |
| Current-boot marker / time / invocation and journal result | Fresh sanitized evidence; P if unavailable |
| Negative guest start, result and exit status | Actual outcome or P |
| Backup, cleanup and baseline restoration | Exact paths, identity and hashes, no unrelated changes |
| Explanation and unresolved limitations | Why each check is necessary; what remains unverified |

Keep actual evidence outside the learner file. A supplied example is not your own observation. The author-side offline checks do not establish your competence. A zero status is insufficient without correct scope and expected output. If the negative case unexpectedly passes, it has not met the acceptance criteria. Do not submit system logs containing credentials or unrelated user data.

### 12.2 Proposed individual assessment (20 points)

| Competency | Points | Evidence of mastery |
|---|---:|---|
| Unit structure, manager scope and type | 4 | Correct annotated config and explanation without notes |
| Parsing, identity, environment and hardening | 4 | Accurate argument prediction and least-privilege decisions |
| Offline validation and override diagnosis | 4 | Exact positive/negative evidence and corrected list override |
| Actual guest start/failure/log verification | 4 | Fresh marker, actual process result, correct failure diagnosis |
| Recovery, cleanup and independent judgment | 4 | Baseline restored and justified safety gates |

Suggested threshold: 16/20 **and** every mandatory safety and practical evidence gate. Score alone cannot waive an unsafe operation, missing live evidence or unverified cleanup. Offline understanding can be recorded separately from guest practical mastery. Do not mark the lesson fully mastered if G1–G8 remain pending. The module's official [mastery assessment](../mastery-assessment.md) and [practice questions](../practice-questions.md) will provide broader checks. Revise any weak area and independently repeat a new safe fixture, not the same copied answer.

### 12.3 Handoff

SC06 concept coverage now connects service inspection (27), activation and reload (28), journal diagnosis (29), log retention (30) and custom unit configuration (47). Revisit [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md) and the [local service operations and log retention project](../Projects/02-local-service-operations-and-log-retention-runbook.md) when available; do not claim completion merely because those paths appear here. The next scheduled lesson is [31 — cron, crontab and scheduling syntax](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md). The following [Lesson 32](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) reuses the same marker unit as a candidate timer target. Do not enable or start timers until its own authorization, isolation, stop and cleanup gates are met. Keep the marker unit's conceptual contract; never leave it installed as preparation for a future lesson. Stop here and complete your review before moving on.
