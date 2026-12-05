# Lesson 27 — Systemd Service Units and `systemctl status`, `start`, `stop`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC06-Systemd-Services-and-Logging/`  
**Scheduled file:** 28/70 · original lesson 27 · technical lesson and bounded practical investigation  
**Suggested study time:** 3–4 hours; separate supervised guest exercise after prerequisite completion.

## 1. Purpose and learning outcomes

Suppose an inference worker has an executable, model weights and configuration on disk. Starting it from your terminal works, but closing the terminal or rebooting the machine leaves no reliable way to manage its lifecycle. Another process can exist but still be unable to serve predictions: it might be loading weights, waiting for a dependency, running with an incorrect account, or returning errors. Linux service management gives the operating team a consistent way to describe, activate, observe and stop workloads. It does not eliminate the need to validate application behavior.

This lesson introduces the systemd manager and its unit model, concentrating on service inspection and the runtime lifecycle. By the end, you should be able to:

- Explain the role of an init system, PID 1, a user manager, units, jobs, services, processes and control groups (cgroups).
- Identify common unit types and distinguish a unit definition on disk from loaded configuration, runtime state and application health.
- Interpret `[Unit]`, `[Service]` and optional `[Install]` sections in a small service definition without modifying system configuration.
- Compare `Type=simple`, `exec`, `oneshot`, `notify`, `forking` and `dbus` at awareness level; predict successful oneshot completion with and without `RemainAfterExit`.
- Distinguish pull-in dependencies (`Wants`, `Requires`) from ordering (`After`, `Before`) and explain why ordering alone is not application readiness.
- Select an appropriate manager scope; use status, `is-active`, `is-failed` and selected `show` properties, interpret exit statuses and avoid false health decisions.
- Explain authorized start and stop, their possible indirect effects, shutdown and timeout behavior, and why a service must not be stopped by guessing a PID.
- Identify environment and privilege boundaries, particularly on WSL, containers and systems without an accessible manager.
- Independently inspect and validate a trusted candidate offline, and later demonstrate one authorized bounded test-service lifecycle with actual output, status and cleanup evidence.

The next lesson owns enablement, disabling, restart, reload and daemon-reload. Lessons 29–30 own log investigation and retention; Lesson 47 owns creation and safe installation of custom units. Do not treat a candidate file as an installed service or a completed simulation as an executed service operation.

## 2. Prerequisites, progression and safe admission

| Prior material | Reuse |
|---|---|
| Stage 0 operating-system processes, boot and runtime foundations | PID, parent/child relationships, exit status, signals, startup and persistent configuration |
| Stage 0 virtualization, security and reliability | Host/guest boundaries, snapshots, least privilege |
| Stage 1 overview and Module 01 shell/job-control lessons | Quoting, jobs vs services, `ps`, conditional execution, exit status, streams |
| [Lesson 04 — identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Effective UID/GID and execution identity |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization, no improvised privilege escalation |
| [Lesson 02 — virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Process and kernel observations |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Space and inode preflight |
| [Lesson 22 — trusted digests](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [Lesson 23 — comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Validate candidate identity, configuration differences and bytes |
| [Lesson 40 — patch planning](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Installed/running/healthy distinction and maintenance approval |

Entry diagnostic: explain what PID 1 means in your current PID namespace; distinguish a shell job from an independently managed service; predict `if command; then ...; else rc=$?; fi`; explain why a service account may not be able to read a file that your login can read. If you cannot, revise upstream knowledge before proceeding. Retrieve your own prior lab evidence rather than redoing every earlier lesson.

Study sequence: read the model → predict the examples → consult local `man systemctl`, `man systemd.service`, `man systemd.unit`, `man systemd.exec`, `man systemd-analyze` where installed → complete §9 → attempt the independent exercises → return for the live guest work in §10 after Lesson 47 and applicable safety prerequisites. No paid VM, GPU, network endpoint or package installation is required for the offline track. If a tool is absent, record the gap and complete paper reasoning; use an already provisioned appropriate guest later rather than changing the host.

**Evidence labels:** D = documented behavior; I = illustrative output/calculation; S = synthetic input or executed model; E = actual observed result in the specified environment; P = pending. The offline verifier can perform a real parse/validation (E) on synthetic candidates (S); that is not a live unit state. An executed Python model is still S with respect to systemd. Author testing does not establish learner mastery.

**Safety classes:** R = authorized bounded read-only observation; F = bounded private synthetic fixtures; V = explicitly authorized disposable VM only; H = prohibited here. Section 9 is R/F; §10 is V. Do not run `sudo systemctl`, edit `/etc/systemd`, use `systemctl isolate`, enable or mask a unit, change manager defaults, set linger, reboot, alter WSL configuration or stop existing services for this lesson. Do not install tools, start a nested manager or bypass D-Bus permissions to make a test pass. Do not launch a test service on a primary machine or shared server. In a guest use only an owned, independently reviewed service, with no privileged actions, listeners, network I/O, valuable state or external dependencies. Stop if the manager is unavailable, the exact unit is unexpected, a dependency points outside approved scope, or the output contradicts your prediction.

Evidence protection: status can show command-line arguments, paths, unit descriptions, PIDs and recent log entries. They can expose secrets or infrastructure details. Inspect locally with permission; use synthetic labels in shared evidence, omit real environment variables, credentials, paths to secrets and raw logs. Do not enumerate unrelated service configurations or dump `systemctl show` without a selected property list. Never embed credentials in service command lines.

## 3. Init systems and manager architecture

### 3.1 Boot and the first userspace process

The kernel initializes hardware and core subsystems, then starts userspace initialization in a normal Linux boot (possibly with an initramfs stage first). An init system coordinates bringing the system into a usable state, starting services, supervising them and organizing shutdown. PID 1 is the first process in the relevant PID namespace; its responsibilities and signal handling differ from those of a typical process. PID 1 in a container can be a minimal init, supervisor, application or systemd. A process name alone is an indicator, not proof of access to a particular manager. A WSL instance, container and physical host are distinct environments even if all expose a Linux shell.

Systemd is a suite of components; its system manager normally runs as PID 1 on a systemd-based Linux system. It coordinates units through a dependency graph, schedules jobs, spawns processes with defined execution context, tracks them using cgroups and receives state changes. Other components include the journal and associated device/session facilities. The command-line utility `systemctl` is a client, not the service manager itself. Merely having it installed does not mean a manager is available or authorized to serve your requests.

```text
firmware / bootloader -> kernel -> initramfs (if used) -> userspace init
                                                        |
                                                system manager (PID 1)
                                                        |
        unit definitions + drop-ins + generators -> loaded unit graph
                                                        |
  systemctl client -- manager IPC / authorization --> jobs and state machine
                                                        |
                             process launch, credentials, cgroup membership
                                                        |
                             application initialization and workload output
                                                        |
                                    separate readiness and functional tests
```

A service manager may start multiple independent jobs concurrently when the dependency and ordering graph permits it. This improves startup time, but can also expose application assumptions about dependency readiness. A service unit may represent a running daemon, a short batch action, a setup/teardown state or a group of processes. It is not synonymous with a single process, a package, or an OS thread.

### 3.2 System and user manager scope

| Scope | Typical unit locations (not exhaustive) | Client | Identity and risk |
|---|---|---|---|
| System manager | `/usr/lib/systemd/system/` (some systems `/lib/systemd/system/`), `/run/systemd/system/`, `/etc/systemd/system/` | `systemctl` | System services may run as root unless configured otherwise; mutation requires appropriate authorization |
| User manager | `~/.config/systemd/user/` (or XDG equivalent), `/etc/systemd/user/`, `/usr/lib/systemd/user/` | `systemctl --user` | Services generally execute with the user's identity; still able to affect that user's data |
| Offline candidate | New private directory, not a unit search-path installation | `systemd-analyze verify FILE` | No start/stop request; validates definitions against local environment |

There may be one user manager for a logged-in user rather than one per shell; user-manager lifetime depends on session policy. A user-manager request is not the same as a system-manager request with the same unit name. Do not infer root privileges from the unit's name. User services do not become harmless just because they are non-root. No enabling linger or setting a system-wide unit is needed here.

### 3.3 Unit types at foundation level

| Suffix | Represents | Example (illustrative) |
|---|---|---|
| `.service` | Managed service/process or action | `lab-example.service` |
| `.socket` | IPC or network socket, possibly activation trigger | `demo.socket` |
| `.target` | Grouping and synchronization point | `multi-user.target` |
| `.timer` | Time-based activation | `demo.timer` |
| `.path` | Filesystem path activation | `demo.path` |
| `.mount` | Mounted filesystem | `data.mount` |
| `.automount` | On-demand mount | `data.automount` |
| `.swap` | Swap resource | `demo.swap` |
| `.device` | Kernel device availability | a generated device unit |
| `.slice` | Cgroup hierarchy resource grouping | `system.slice` |
| `.scope` | Externally created process group managed by systemd | a session scope |

Not all types start an executable. Targets may group services without containing a process; sockets can trigger services; scopes group externally started processes rather than directly executing a service's `ExecStart`. Unit names encode type; specialized units such as mount units have naming constraints. Templates (`worker@.service`) and instances (`worker@one.service`) are awareness only. Timers, boot targets and resource controls are covered later. No manipulation of any real unit type is required in the local lab.

## 4. Service-unit anatomy and execution context

A unit file is declarative text interpreted by the manager. A candidate definition on disk is not necessarily loaded or valid. Loaded configuration may combine the vendor file, administrator overrides and drop-ins; runtime state reflects what the manager has actually loaded and done. Do not assume that a file you have edited is already in effect. The next lesson explains manager reload and Lesson 47 covers precedence and controlled changes.

**Minimal candidate (D/I; not an instruction to install):**

```ini
[Unit]
Description=Lesson 27 bounded example

[Service]
Type=exec
ExecStart=/usr/bin/sleep 30
ExecStartPost=/usr/bin/printf LESSON27_STARTED\n
TimeoutStartSec=5s
TimeoutStopSec=5s
RuntimeMaxSec=30s
Restart=no
```

`Type=exec` is supported on modern systemd versions; validate installed support. The `sleep` executable represents a foreground workload with a bounded lifetime, not a real API. `ExecStartPost` supplies a synthetic output marker, not a readiness probe. The limits are illustrative controls for this simple workload, not hard guarantees of resource isolation or of external process termination. No `[Install]` section is required for manually starting an eligible unit. Do not run this file directly or make it executable. In §9 it stays outside standard unit-install locations and is not started. §10 uses a reviewed copy in a disposable user's manager after Lesson 47.

| Directive | Meaning and engineering consequence |
|---|---|
| `Description=` | Human-readable identification; no credentials or private identifiers |
| `Type=` | Determines how the manager judges startup completion |
| `ExecStart=` | Executable and argument list; paths must be accessible in the service context |
| `ExecStartPost=` | Additional startup action after type-specific startup condition; can delay start-job completion |
| `ExecStop=` | Optional controlled stop action; ordinary foreground services may not need one |
| `User=`, `Group=` | System-service credential selection; a dedicated user rather than root where appropriate |
| `WorkingDirectory=` | Service working directory; not necessarily your terminal's current directory |
| `Environment=`, `EnvironmentFile=` | Service configuration inputs; not suitable for embedding secrets in unprotected unit files |
| `TimeoutStartSec=`, `TimeoutStopSec=` | Start/stop timeout policies, with type/version-dependent details |
| `RuntimeMaxSec=` | Limits the runtime of applicable running services; not a universal execution deadline for all service types |
| `Restart=` | Automatic restart policy; `no` deliberately avoids automatic retry in this lab |
| `[Install]` | Optional unit installation/activation relationships, not a command to run during start |

The manager does not automatically interpret `ExecStart` as an ordinary Bash command line. Unit syntax has its own quoting, specifier and environment handling. Shell operators such as `|`, `>`, `&&` are not general shell syntax in `ExecStart`. Use a reviewed dedicated script when shell logic is genuinely required; never paste unreviewed shell strings or secrets into a unit. Full command parsing and unit hardening are downstream in Lesson 47.

### 4.1 Execution context and privileges

A service may fail to find an executable, read model files, open a log directory or bind a socket even though an interactive shell can do so. The service's UID, supplementary groups, working directory, environment, file permissions, mounts, sandbox policy, cgroups and mandatory-access-control rules all matter. The system manager is highly privileged; service credentials and isolation are defined by its unit policy. The user manager typically starts units with the user's privileges. Setting `User=` to root in a user service does not grant root access.

```text
Login shell (UID A, cwd ~/project, activated virtual environment)
   -> manual program can read ~/project/model.bin
System service (UID B, configured cwd, independent environment)
   -> same executable may fail to read model.bin
```

First verify the expected identity and reviewed path configuration; consult Lessons 04, 06, 09 and 10 for DAC/ACL and least privilege. A blanket `chmod 777`, running as root, turning off SELinux/AppArmor or copying your interactive environment is not an acceptable fix. Don't inspect `/proc/PID/environ` or share secret-bearing `show` properties. Additional service resource controls and mandatory access control are downstream; no changes to kernel controls here.

## 5. Lifecycle, service types and health

### 5.1 Type-specific startup contracts

| Type | Manager's startup boundary (simplified) | Typical use / limitation |
|---|---|---|
| `simple` | Starts considering the unit started very early after launching the process, before successful `execve` is assured | Basic foreground daemons; startup success does not imply binary executed successfully |
| `exec` | Waits for successful execution of the service binary (not application initialization) | Foreground applications; clearer executable-launch error reporting |
| `oneshot` | Waits for the configured startup action(s) to finish successfully | Short setup or batch task; no long-running process required |
| `notify` | Waits for an authorized readiness notification from the service | Software that implements the notification protocol; bad integration can time out |
| `forking` | Startup parent exits according to traditional daemon protocol | Legacy daemonizing software; main-process tracking may require PID-file support |
| `dbus` | Waits for the declared bus name to be acquired | Bus-activated or bus-based services; name ownership alone is not functional health |

`ExecStartPost` can extend the start job beyond the basic boundary. Other types and detailed restart policy are out of scope. Do not choose `notify` for a program that never sends the notification. In modern systems a foreground process and appropriate type are generally easier to manage than forcing background daemonization. Do not wrap the process in `nohup`, append `&` to ExecStart, or use arbitrary sleeps as a substitute for correct readiness.

### 5.2 State is multidimensional

```text
                 start requested                 stop requested
inactive (dead) ----------------> activating ---> active (running)
      ^                              |              |      |
      | successful oneshot           | failure      |      | reload (supported)
      | with no retained state       v              |      v
      +--------------------------  failed <---------+    reloading
      |                                             |
      +-------------------- deactivating <----------+
```

This is a simplified teaching graph, not an exhaustive implementation state machine. States depend on unit type, configuration, jobs and failures; additional active states can exist. A failed unit may be inspected before recovery. It may leave the failed state through authorized recovery; do not clear failure history just to make monitoring green.

| Dimension | Representative values | Question answered |
|---|---|---|
| LoadState | `loaded`, `not-found`, `masked`, `error`, `bad-setting` (version/context-dependent) | Is a unit definition available and usable by the selected manager? |
| ActiveState | `inactive`, `activating`, `active`, `deactivating`, `failed`, `reloading` | What broad runtime state is reported? |
| SubState | `dead`, `running`, `exited`, `start`, `failed`, etc. | What finer type-specific state is reported? |
| UnitFileState | `enabled`, `disabled`, `static`, `masked`, others | What installation/activation policy is recorded? |
| Service Result | `success`, `exit-code`, `signal`, `timeout`, etc. | What service outcome is recorded? |
| MainPID | positive PID or 0 | What main process, if any, does the manager currently identify? |
| Application readiness | pending, ready, failed, unknown | Can the workload accept its intended traffic or jobs? |
| Functional health | pass, fail, unknown | Does independent application behavior meet its contract? |

These fields are snapshots; they may change between queries. A positive `MainPID` is neither the only process in a service nor an enduring identity; PIDs can be reused. A zero value alone does not establish failure or absence of every child process. `ExecMainStatus` needs `ExecMainCode` and context (exit versus signal); the recorded value may refer to the last activation or be a default. Correlate with timestamps and actual markers. `LoadState=loaded` does not establish that the workload started. `UnitFileState=enabled` does not establish that it is running, and `disabled` does not prove it cannot be activated. Full activation policy belongs to Lesson 28.

### 5.3 Successful oneshot and retained state

**Worked example 1 (D/I):** a `Type=oneshot`, `ExecStart=/usr/bin/true`, `RemainAfterExit=no` unit is expected to complete successfully and settle in `inactive (dead)`. It need not pass through a lasting `active` state. With `RemainAfterExit=yes` it is expected to settle in `active (exited)` even though the start process has finished. With an unaccepted nonzero exit it may enter `failed`. Here assume normal success rules, no restart, no other commands, no pending jobs or dependency failures. A successful `start` request for the non-retained oneshot and a subsequent nonzero `is-active` can both be correct. Conversely, a retained oneshot has no continuing application server merely because it is active.

```text
oneshot: start -> activating -> action completes successfully
                                  | RemainAfterExit=no  -> inactive/dead
                                  | RemainAfterExit=yes -> active/exited
                                  | failure              -> failed (ordinary policy)
```

For a one-shot dataset preparation action, validate the expected output artifact and exit result. For a long-running service, check readiness, response correctness and resource/latency/error thresholds. Successful batch completion and ongoing service health have different acceptance contracts.

## 6. Dependency graphs, process supervision and stopping

### 6.1 Activation is not ordering

| Relation in A.service | Pulls B into start transaction? | Orders A relative to B? | Notes |
|---|---|---|---|
| `Wants=B.service` | Normally yes | No | Weaker requirement; B failure alone need not prevent A |
| `Requires=B.service` | Normally yes | No | Stronger requirement; with `After=B.service`, failed B activation prevents A start; not a universal health guarantee |
| `After=B.service` | No, by itself | A starts after B's start job if both scheduled | Does not force B to start |
| `Before=B.service` | No, by itself | A starts before B if both scheduled | Reverse shutdown ordering applies when both stop |
| `Conflicts=B.service` | Not a pull-in requirement | No implicit ordering | Can cause another unit to be stopped; out of scope for live test |

`Requires=` does not mean B must continuously stay active under every circumstance. Condition skips, ordinary successful deactivation, and other situations differ from a failed activation; stronger coupling such as `BindsTo=` has its own semantics. Starting a unit can also enqueue other jobs, including implicit dependencies. Stopping can propagate to other units. This is why even an apparently simple command must be scoped and dependency-reviewed.

**Worked example 2 (I):** a preparation action needs 4 seconds and an independent worker needs 6 seconds, both with no contention or overhead. When both are started in parallel, elapsed time is `max(4,6) = 6 s`; when the worker is ordered after the preparation start job, elapsed time is `4+6 = 10 s`. If preparation is a successful oneshot, start-job completion can mean its action finished; if it is `simple`, completion may precede actual application initialization. Real startup times depend on dependencies, resource contention, service type, scheduling and `ExecStartPost`. This arithmetic is not a measured boot-time prediction.

```ini
[Unit]
Requires=lesson27-prep.service
After=lesson27-prep.service
[Service]
Type=oneshot
ExecStart=/usr/bin/true
```

The dependent example in §9 is parsed together with its known synthetic prerequisite through a private unit search path. No dependency job is executed. Do not start this example in the guest; the only live exercise is the separately reviewed standalone `lab-example.service`.

A model API may require mounted weights and a network or database dependency. Local manager ordering cannot establish remote DB availability or valid model files. `network-online.target` is a local boot/network-management coordination point, not a guarantee that a remote API works. Choose appropriate independent checks, bounded application retry and explicit failure handling later in the deployment curriculum.

### 6.2 Stop semantics

For an ordinary service `systemctl stop` asks the selected manager to stop the unit according to its configured lifecycle policy. If appropriate, an `ExecStop` action may run; the manager then handles remaining processes using its signal and cgroup policy (often SIGTERM first, followed by escalation if needed). Behavior depends on `KillMode`, stop timeout, signal configuration and process state. It can wait or fail; success is not a proof of durable data or application drain. An explicit stop usually suppresses automatic restart of that unit for the stop operation, but independent triggers or other authorized activation can start it later. Do not infer that all descendants have exited from `MainPID=0` alone, or that a completed stop is a verified database flush. Reuse Lesson 18 for durability and Lesson 40 for maintenance.

Do not use `kill -9` as the normal service-management interface. It can bypass shutdown code and leave dependent processes, locks or incomplete state; PID reuse can target a different process. If the manager cannot stop the test unit, retain evidence and use the guest's approved recovery path, not host-wide killing or forced reboot. A production workload may need connection draining, cancellation, checkpointing and compatibility verification before stop.

## 7. `systemctl` inspection, exit statuses and scoped operations

### 7.1 Check what is installed and which manager is reachable

`ps -p 1 -o comm=` identifies the name exposed for PID 1. `systemctl --version` reports the client build, not bus availability or the identity of the running manager. On a supported authorized guest, check the intended manager with a bounded read query. For a user manager, use `systemctl --user list-units --type=service --no-pager` only if authorized to see the returned inventory; prefer an exact known unit for sharing. For the system manager, omit `--user` only when that separate scope is explicitly approved for inspection. A connection error is not a unit's failed state. No live manager query is performed in §9.

| Command (D, exact authorized guest unit only) | Purpose |
|---|---|
| `systemctl --user status lab-example.service --no-pager --lines=0` | Human-oriented snapshot, reduced journal lines |
| `systemctl --user is-active lab-example.service` | Broad active-state query |
| `systemctl --user is-failed lab-example.service` | Failed-state predicate |
| `systemctl --user show lab-example.service -p LoadState -p ActiveState -p SubState -p MainPID -p Result` | Selected machine-oriented key=value properties |
| `systemctl --user cat lab-example.service` | Inspect unit sources and drop-ins on disk; do not assume loaded state matches |
| `systemctl --user list-dependencies lab-example.service` | Inspect forward dependency relationships; not complete transaction or reverse dependency proof |
| `systemctl --user start lab-example.service` | Request activation in the selected user manager (V only) |
| `systemctl --user stop lab-example.service` | Request deactivation in the selected user manager (V only) |

These forms are scoped to a user unit; actual manager selection is essential. `status` may implicitly load a unit for inspection; that is not a start request, but do not equate it with a completely side-effect-free parser. `list-units` shows units currently in manager memory (default filters apply), not all installed unit files; `list-unit-files` is a different inventory. `show` normalizes properties, which may differ from spelling in configuration files; some properties depend on type/version. Avoid parsing human-formatted `status` with brittle line numbers. No command with glob patterns or multiple units is used for health gating.

### 7.2 Reading a status snapshot

**Illustrative snapshot — not measured output:**

```text
● lab-example.service - Lesson 27 bounded example
     Loaded: loaded (/home/lab/.config/systemd/user/lab-example.service; static)
     Active: active (running) since ...
   Main PID: 2401 (sleep)
      Tasks: 1
     CGroup: /user.slice/.../lab-example.service
             └─2401 /usr/bin/sleep 30
```

The first line identifies the unit and description. `Loaded` indicates the selected definition and often installation state. `Active` includes state/substate and a transition timestamp. The main PID and task/cgroup lines summarize manager-tracked processes when available. `Tasks` counts tasks rather than an exact process count; output differs by kernel, manager and unit. The last lines of `status` often show recent logs unless suppressed. They may expose sensitive data. This example is `sleep`, not an actual model service; a marker from startup code indicates that code ran, not that any model loaded or endpoint responded.

A status query of an inactive oneshot may show the last `ExecStart` exit record. Do not conclude failure from the word `dead` alone. A start failure may indicate an inaccessible executable or working directory, an unaccepted exit, missing dependency or timeout. Inspect the result and code, compare to a known approved configuration and bounded logs. Detailed journal commands come in Lesson 29.

### 7.3 Exit status versus state

`systemctl is-active` returns zero if at least one named unit satisfies its active predicate; it does not assert that every named service is healthy. `is-failed` returns zero if at least one named unit is failed. The two commands are predicates, not universal error codes. The documented LSB mapping for status-like checks includes 0 (active), 3 (not active), 4 (no such unit) and 1 for not-failed in the `is-failed` context; the mapping is imperfect and exact failures depend on command/version/transport. For actual errors, capture stderr and query context; never classify every nonzero code as inactive. `systemctl show` can succeed when the unit is inactive; its output, not just exit code, matters. `start` and `stop` exit codes refer to request/job outcome (normally waiting unless options alter behavior), not application SLA compliance. A skipped condition or already-active unit may mean a start request did not start a new process. Preserve the state before and after.

A pattern for a single admitted guest unit (illustrative shell, not part of §9):

```bash
if systemctl --user is-active lab-example.service; then
    printf 'Active predicate passed; verify readiness independently\n'
else
    rc=$?
    printf 'Predicate did not pass (status=%s); inspect state and diagnostics\n' "$rc"
fi
```

The conditional prevents a shell with `set -e` from immediately aborting on an expected nonzero predicate. In the else branch, `$?` must be captured before other commands change it. Do not use `if ! command; then rc=$?` to retrieve the original status (the negation changes it). Do not discard errors through `|| true` or a pipeline whose last program happens to exit zero. Treat unknown state or unavailable bus as inconclusive, not unhealthy automatically. Query a single exact name for each check. The systemd manager has more active-state variants than a simple binary active/inactive; use the installed interface and explicit state policy.

## 8. Engineering reasoning, compatibility and troubleshooting

### 8.1 Separate running, active, ready, healthy

```text
Process exists? -- kernel observation (not proof of correct unit membership)
    | unit active? -- manager's type-specific state contract
    | application ready? -- declared workload readiness check
    | functionally healthy? -- independent representative request/result/metrics
    v accepted only when the applicable workload policy is satisfied
```

These are not strict universal implications: a retained oneshot may be active without a running process, and a process may exist outside a service. A live API might listen but fail model loading. An HTTP 200 may be a generic liveness response while real inference fails. For batch jobs, completion evidence is usually more meaningful than ongoing readiness. Design checks around the actual workload contract rather than a process name.

**Worked example 3 (S):** a long-running model API policy requires `active` AND ready AND a functional inference probe passes. Three Boolean gates have `2^3 = 8` possible combinations; only one has all three true. An active but unready process and a ready-looking process returning invalid predictions must not be promoted. This is a policy example, not a definition of systemd's state machine.

**Worked example 4 (I):** six homogeneous workers provide 120 requests/s each; required peak demand is 400 requests/s plus a reserve of 80. Required serving hosts = `ceil((400+80)/120)=4`. At most `6-4=2` may be drained concurrently if the capacity assumptions hold. Draining a third leaves 360 requests/s, below the required 480. Reuse Lesson 40; actual service stop requires readiness, draining and verified capacity before mutation.

**Worked example 5 (I):** a 200-request canary sample has 2 failures (`2/200 × 100 = 1%`); a second sample has 4 (`2%`). A hypothetical error threshold of at most 1% accepts the first metric, not the second. Both require a representative observation window and other checks. Zero requests means no measured error rate, not zero errors as a percentage. These figures do not define universal SLOs.

**Worked example 6 (I):** a test foreground workload runs nominally for 30 seconds. If inspection begins 5 seconds after it launches, nominal time left is 25 seconds. Scheduling, startup post-actions, timeouts and expiry mean this is not a deadline guarantee. If the unit already exited, do not report a live stop; review evidence and repeat one authorized run if necessary, rather than lengthening it without a plan.

**Worked example 7 (I):** three serial validation passes at 12 seconds each take `3×12=36 s` absent extra overhead. Concurrent checks may compete for resources or observe different generations. Bound observation time and avoid uncontrolled polling; use actual timestamps for measurement. The lab uses no continuously running service and no resource-heavy benchmark.

### 8.2 Troubleshooting table

| Symptom | Likely hypotheses | Evidence to distinguish | Safe next step |
|---|---|---|---|
| `systemctl` command missing | Minimal image, alternative init | command lookup, OS identification | Use offline conceptual track; choose supported guest later |
| Client exists, bus inaccessible | No manager, wrong scope, session/bus permissions | PID 1, version, authorized manager query | Record error; do not start manager or elevate |
| Unit `not-found` | Wrong name, scope or unloaded path | Exact unit identity, `LoadState`, approved installed candidate | Return to unit creation prerequisites |
| Unit `loaded`, `inactive` | Not requested, completed oneshot, intentional stop | Type, result, last invocation marker | Interpret expected lifecycle first |
| `activating` for long time | Startup contract not met, dependency wait, slow initialization | Type, bounded log/result, ordered dependencies | Stop rollout; investigate with owner |
| `active (exited)` | Retained successful oneshot | Type, `RemainAfterExit`, result and artifact | Verify the intended state change, not a listening process |
| `active (running)` but bad predictions | Model loading, bad config, dependency or application error | Readiness/functional test, logs, version | Reject promotion; don't blindly restart |
| `failed` or exit-code result | Nonzero exit, executable path, credentials, timeout | Selected `show`, approved `status` and logs | Identify cause before any recovery operation |
| Stop request returns error | Timeout, dependencies, authorization or manager fault | Job/result, actual scope and process membership | Preserve evidence, escalate inside guest |
| Stopped service returns | Socket/timer/other activation or concurrent operator | Activation/dependency review | Do not mask triggers blindly; coordinate approved recovery |
| Config differs from observed behavior | Different scope, override, old loaded configuration | Exact source and loaded properties | Review changes in Lesson 28/47; no host edits |

### 8.3 Compatibility matrix

| Environment | What can differ | Appropriate route |
|---|---|---|
| Native systemd Linux | System/user manager and authorization policy | Only approved read queries; use disposable guest for mutations |
| Full Linux VM | Usually faithful boot/manager; snapshot availability varies | Preferred for supervised lifecycle, independent backup and console recovery |
| WSL | WSL version, distro settings, PID 1, session lifetime | Confirm actual manager; do not change WSL config or shut down valuable distributions |
| Container | PID 1 may be application/supervisor; cgroup or bus may be absent | Offline fallback; do not add privileged container capabilities or mount host bus |
| Non-systemd distribution | Different service manager (e.g., OpenRC) | Follow distro tools in appropriate later work; do not assume systemctl semantics |
| Cloud VM | Policy, service image, billing and external dependencies | Use approved isolated guest; no paid instance required for offline work |

Systemd features and option names vary with installed version. The local lab requires a verifier supporting `--man=no`, `--generators=no` and `--recursive-errors=yes`; inspect `systemd-analyze --help` first. No fallback that silently removes these controls. An offline verifier can find configuration/command errors but not prove credentials, permissions, actual dependency readiness, application execution, network behavior or runtime state. Treat warnings as review blockers even when status is 0. It may read installed definitions for implicit dependencies; this is not a hardened sandbox for arbitrary untrusted unit files. Use only the supplied synthetic inputs, trusted installed system tooling and approved local configuration.

## 9. Guided practical investigation — offline candidates and explicit state models

### 9.1 Plan, preconditions and prediction

Purpose: independently observe the environment, inspect five self-created candidates (three service forms, one dependency case, one invalid executable), compare predicted results to actual offline validation, and execute a supplied small model. No manager request is made except the client version query, which does not contact the manager. Do not paste unknown service files into the exercise. The test names remain private. The candidate `lab-example.service` is not copied into a real unit search path. Default unit lookup paths are available to the offline parser for standard dependencies only; generators and man-page checks are disabled. The parser is not a general untrusted-file admission sandbox.

Preflight: use Bash as an ordinary user with zero permitted/effective capabilities on a trusted GNU/Linux host/VM or compatible container; use a private, local, learner-owned home with a simple ASCII absolute path (no spaces or `%`), available space ≥16 MiB and free inodes ≥100. Do not use a shared mount or a home writable by another identity. Verify system Python `/usr/bin/python3`, standard executables and local systemd tool support. The supplied Python is a read-only mathematical/model helper; you are not expected to write Python yet. No external downloads or package operations. Per-verification timeout is 20 seconds, per-process virtual-memory ceiling 512 MiB, per-file output ceiling 2 MiB in normal Bash units (possibly smaller in POSIX mode); model uses 10 seconds and 256 MiB. These are bounded safeguards, not aggregate quotas or a hostile-input isolation proof. If the environment fails admission, do not relax it to force execution.

Predict before running: valid oneshot candidates and the bounded foreground service should parse; the dependent candidate should parse because its named prep candidate is available in the private lookup path; the invalid executable should be rejected; no service state will be observed. All five candidate digests should remain unchanged. Predict settled state for the six model cases and the one admitted health combination before inspecting output. This guide uses one subshell to avoid leaking options or working-directory changes. Paste the **complete single block** into an admitted Bash session. Stop on any unexpected diagnostic or missing checkpoint; do not paste individual later lines to bypass a failed gate.

### 9.2 Executable guided block

```bash
(
set -euo pipefail
export LC_ALL=C
umask 077
[[ $(id -u) != 0 ]] || { echo 'STOP: ordinary user required' >&2; exit 1; }
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
for c in id ps systemctl systemd-analyze timeout stat mktemp chmod sha256sum awk grep df sed cat rm rmdir python3 env; do
  command -v "$c" >/dev/null || { echo "STOP: missing $c" >&2; exit 1; }
done
cd -- "$HOME"
[[ -d . && -O . && -w . && $PWD =~ ^/[A-Za-z0-9_./-]+$ ]]
[[ -x /usr/bin/python3 ]]
[[ $(df -Pk . | awk 'END {print $4}') =~ ^[0-9]+$ ]]
[[ $(df -Pi . | awk 'END {print $4}') =~ ^[0-9]+$ ]]
(( $(df -Pk . | awk 'END {print $4}') >= 16384 ))
(( $(df -Pi . | awk 'END {print $4}') >= 100 ))
lab=$(mktemp -d -- "$PWD/lesson27.XXXXXXXX")
chmod 00700 -- "$lab"
[[ $(stat -c %a -- "$lab") == 700 && ! -L "$lab" ]]
identity=$(stat -c '%d:%i' -- "$lab")
printf 'Recovery record: %s identity=%s\n' "$lab" "$identity"
cd -- "$lab"
printf 'PID 1: %s\n' "$(ps -p 1 -o comm=)"
systemctl --version | sed -n '1p'
# The version query is not a manager connection. No bus or service command follows.
printf 'PASS 1: environment and private workspace\n'

for executable in /usr/bin/true /usr/bin/printf /usr/bin/sleep; do [[ -x $executable && -f $executable ]]; done
cat > lesson27-prep.service <<'UNIT'
[Unit]
Description=Lesson 27 synthetic preparation
[Service]
Type=oneshot
ExecStart=/usr/bin/true
RemainAfterExit=no
UNIT
cat > lesson27-retained.service <<'UNIT'
[Unit]
Description=Lesson 27 synthetic retained state
[Service]
Type=oneshot
ExecStart=/usr/bin/true
RemainAfterExit=yes
UNIT
cat > lab-example.service <<'UNIT'
[Unit]
Description=Lesson 27 bounded example
[Service]
Type=exec
ExecStart=/usr/bin/sleep 30
ExecStartPost=/usr/bin/printf LESSON27_STARTED\n
TimeoutStartSec=5s
TimeoutStopSec=5s
RuntimeMaxSec=30s
Restart=no
UNIT
cat > lesson27-dependent.service <<'UNIT'
[Unit]
Description=Lesson 27 synthetic dependency
Requires=lesson27-prep.service
After=lesson27-prep.service
[Service]
Type=oneshot
ExecStart=/usr/bin/true
UNIT
printf '[Unit]\nDescription=Lesson 27 intentionally missing executable\n[Service]\nType=oneshot\nExecStart=%s/absent-executable\n' "$lab" > lesson27-invalid.service
[[ ! -e absent-executable && ! -L absent-executable ]]
files=(lesson27-prep.service lesson27-retained.service lab-example.service lesson27-dependent.service lesson27-invalid.service)
for f in "${files[@]}"; do [[ -f $f && ! -L $f && -O $f && $(stat -c %a -- "$f") == 600 ]]; done
sha256sum -- "${files[@]}" > baseline.sha256
printf 'PASS 2: five private candidates and baseline\n'

verify() {
  # Offline parser; no generators, no manual-page subprocesses, no start jobs.
  # Default unit lookup paths are appended for standard dependencies.
  (ulimit -v 524288; ulimit -f 2048; timeout 20s env -i PATH=/usr/bin:/bin HOME="$lab" LC_ALL=C SYSTEMD_UNIT_PATH="$lab:" systemd-analyze --man=no --generators=no --recursive-errors=yes verify "$@")
}
for f in lesson27-prep.service lesson27-retained.service lab-example.service; do
  if verify "$lab/$f" > "$f.out" 2>&1; then rc=0; else rc=$?; fi
  printf '%s verification status=%s\n' "$f" "$rc"
  [[ $rc == 0 && ! -s $f.out ]]
done
printf 'PASS 3: three positive offline checks\n'
if verify "$lab/lesson27-dependent.service" > dependency.out 2>&1; then rc=0; else rc=$?; fi
[[ $rc == 0 && ! -s dependency.out ]]
printf 'PASS 4: offline dependency validation status=%s\n' "$rc"
if verify "$lab/lesson27-invalid.service" > invalid.out 2>&1; then rc=0; else rc=$?; fi
printf 'missing executable verification status=%s\n' "$rc"
[[ $rc == 1 ]]; grep -F -- 'absent-executable' invalid.out >/dev/null
printf 'PASS 5: negative offline validation\n'

# Supplied educational model only: no manager calls and no service processes.
(ulimit -v 262144; timeout 10s /usr/bin/python3 -I - <<'PY'
import itertools, math
# type, exit status (None while running), remain, expected settled state
cases=[('exec',None,False,'active'),('exec',0,False,'inactive'),
       ('exec',7,False,'failed'),('oneshot',0,False,'inactive'),
       ('oneshot',0,True,'active'),('oneshot',7,True,'failed')]
def settled(kind, rc, remain):
    if rc is None: return 'active' if kind=='exec' else 'activating'
    if rc != 0: return 'failed'
    return 'active' if remain else 'inactive'
for kind,rc,remain,expected in cases:
    if settled(kind,rc,remain)!=expected: raise SystemExit('state model mismatch')
    print(kind,rc,remain,expected)
print('PASS 6: six synthetic settled-state cases')
# All three gates are required by this illustrative long-running API policy.
passed=[v for v in itertools.product((False,True),repeat=3) if all(v)]
if passed != [(True,True,True)]: raise SystemExit('health model mismatch')
print('PASS 7: eight synthetic health combinations; one admitted')
# Startup calculations: both units start together versus explicit ordering.
checks=[(max(4,6),6),(4+6,10),(math.ceil((400+80)/120),4),
        (6-math.ceil((400+80)/120),2),(2/200*100,1.0),
        (4/200*100,2.0),(30-5,25),(3*12,36)]
if any(a!=b for a,b in checks): raise SystemExit('arithmetic mismatch')
print('PASS 8: eight illustrative calculations')
PY
)
sha256sum -c --strict baseline.sha256
[[ $(stat -c '%d:%i' -- .) == "$identity" && $(stat -c '%d:%i' -- "$lab") == "$identity" && ! -L "$lab" ]]
known=("${files[@]}" baseline.sha256 lesson27-prep.service.out lesson27-retained.service.out lab-example.service.out dependency.out invalid.out)
shopt -s nullglob dotglob
entries=(*)
[[ ${#entries[@]} == ${#known[@]} ]]
for f in "${known[@]}"; do [[ -f $f && ! -L $f && -O $f ]]; done
rm -- "${known[@]}"
cd -- "$HOME"
[[ -d $lab && ! -L $lab && $(stat -c '%d:%i' -- "$lab") == "$identity" ]]
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf 'PASS 9: candidate digest verification and guarded cleanup\n'
)
```

### 9.3 Expected behavior and evidence interpretation

| Checkpoint | Predicted result (D/I/S) | Evidence to retain |
|---|---|---|
| 1 | Non-root admission, PID 1 name, installed client version | Sanitized environment, version, actual status |
| 2 | Five regular files with private mode and initial digests | Fixture identity, exact relative names, mode |
| 3 | Three candidates verify with status 0 and no diagnostics | Per-candidate status and output presence |
| 4 | Dependency candidate verifies with status 0 | Actual status and no warnings; no activation evidence |
| 5 | Missing executable candidate fails with status 1 and expected diagnostic | Actual status and redacted missing-executable message |
| 6 | Six synthetic settled-state cases agree | Expected vs modeled result; label S |
| 7 | One of eight health combinations admitted | Truth table count; label S |
| 8 | Eight illustrative calculations agree | Show manual calculation and model output |
| 9 | Five baseline hashes match; private lab removed | Final status, cleanup evidence, no service execution |

Expected illustrative verification transcript (your results may differ):

```text
PID 1: <actual process name>
systemd <actual installed build>
lesson27-prep.service verification status=0
lesson27-retained.service verification status=0
lab-example.service verification status=0
PASS 4: offline dependency validation status=0
missing executable verification status=1
PASS 5: negative offline validation
...
PASS 9: candidate digest verification and guarded cleanup
```

The verifier can reject invalid executable paths and dependencies or emit warnings for unknown settings. It may have version-dependent diagnostics and different exit codes. The lab intentionally demands status 0 **and** an empty diagnostic stream for positive cases; a warning from local dependencies is a stop/review condition, not a reason to suppress errors. Status 1 in the negative case must correspond to the intended missing executable, not a timeout, resource failure or unrelated parse error. The negative candidate's absolute path refers only to an absent private file; do not create an executable to fix the intended negative test.

The model in checkpoint 6 assumes a successful launch, ordinary exit-code rules, no restart, no additional actions, no child-process tracking complications and a settled state. It does not model all service types or transitions. `exec None False active` means the illustrative foreground process is still running, not that a real process was observed. `oneshot 0 False inactive` and `oneshot 0 True active` express different retained-state policies. For the same active-state flag, readiness and health may vary. An offline check cannot measure any of these runtime states.

If interrupted, retain the printed recovery record locally. Confirm the exact private directory is yours, is not a symlink, is not a mount point, and has the recorded device/inode; inspect its bounded top-level entries without following links. Only the five named candidates, `baseline.sha256`, the three `*.service.out` files named in the script, `dependency.out` and `invalid.out` are expected. Partial runs may contain a subset. Check ownership/type and identity before removing only known files by exact names, then remove the empty directory from outside it. No wildcard deletion, recursive removal or forced cleanup; if unfamiliar objects, mount boundaries or identity changes exist, leave them and seek approved review. Do not delete installed unit files. The lab's final cleanup is conditional on exact inventory, ownership/type, baseline digests and directory identity checks. It assumes a trusted private workspace without concurrent adversarial modifications, not race-resistant cleanup against a hostile local actor.

### 9.4 Independent verification without Python

If the supplied Python is unavailable, do not run the integrated script partially. Manually reason through the six cases (three foreground/three oneshot), enumerate three Boolean health gates, and calculate each expression in §8. Keep actual offline checks pending until the full environment is available, or have an instructor separately validate candidate syntax in a trusted compatible guest. A written prediction is not execution evidence. Do not install Python or change the environment for this fallback.

## 10. Supervised guest service lifecycle (V only; complete after Lesson 47)

This section is an admission-controlled workflow, not a command sequence to paste on the current host. Complete the relevant portions of [Lesson 28 — lifecycle and reload](28-systemctl-enable-disable-restart-and-daemon-reload.md), [Lesson 29 — journal](29-journalctl-filtering-boot-unit-time-and-priority.md) and [Lesson 47 — custom units](47-custom-systemd-service-unit-configuration.md) before installing the candidate in a disposable VM. Read the backup/restore contract in [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md). The offline portion above intentionally precedes full unit creation and avoids circular prerequisites. No live exercise is required to proceed with theoretical study; mark the live gate pending until these prerequisites and an authorized guest exist.

**Admission:** explicitly approved disposable VM with console and recovery point, ordinary dedicated learner account, accessible user manager, no host mounts or shared sensitive data, trusted executable paths, no other process using the test name or triggering it, approved exact `lab-example.service` file and target manager. Use Lesson 47's creation procedure with a reviewed copy of the small bounded `Type=exec` candidate from §4, no `[Install]`, no network listener, no `User=root`, no restart loop. Confirm the unit name is unused *before* installing it; if already used, stop and have the instructor arrange a distinct guest rather than replacing it. Confirm it is the expected file after the approved creation/reload. Inspect forward and reverse dependencies/triggers and effective unit configuration; no unintended dependent services or custom activation paths are allowed. Standard manager dependencies must be reviewed, not altered. Prefer the user manager; a system-manager extension requires a separately authorized administrator, dedicated service identity and approved plan, not automatic `sudo` fallback.

| Guest checkpoint | Approved operation | Expected evidence / stop rule |
|---|---|---|
| V1 — environment | `ps -p 1 -o comm=` and `systemctl --version`; approved user-manager reachability query | Guest identity, installed version and reachable intended manager. If unavailable, stop. |
| V2 — admission and baseline | After Lesson 47 installation, inspect exact definition via `systemctl --user cat lab-example.service`, selected properties and approved dependency review | Exact reviewed unit, no conflicting existing name, expected scope and inactive baseline. Check no unapproved dependencies. |
| V3 — status and predicate | `systemctl --user status lab-example.service --no-pager --lines=0`; `systemctl --user is-active lab-example.service` | Capture status/diagnostics separately; expected inactive baseline, normally nonzero active predicate. No missing/bus error masquerading as inactive. |
| V4 — activate only this unit | `systemctl --user start lab-example.service` | Capture job exit status; inspect immediately. Expected finite foreground run, not any real API. Stop if wrong unit, scope or unexpected dependency job. |
| V5 — verify state and marker | `systemctl --user show lab-example.service -p LoadState -p ActiveState -p SubState -p MainPID -p Result`; approved bounded `journalctl --user -u lab-example.service -b -n 5 --no-pager` | Expected running state if sampled before exit; correlate fresh marker `LESSON27_STARTED` with start time/activation, not previous logs. Journal availability depends on guest. No readiness claim for `sleep`. |
| V6 — stop | While observed active and within bounded run, `systemctl --user stop lab-example.service` | Capture job status, no unrelated effects. If already inactive, record natural completion, not evidence of stopping a running service; review and repeat at most one admitted run. |
| V7 — independent post-stop verification | Exact `show` and `is-active`, bounded marker/result and reviewed guest process/cgroup evidence | Expected inactive/dead and no main PID for the simple admitted workload. Verify no remaining workload; active predicate may be nonzero without error. Stop if inconclusive, don't force kill. |
| V8 — restore and cleanup | Follow Lesson 47's verified removal of only the owned test unit and manager reload; check no test process or unit/activation link remains | Restore original guest configuration, leave no new enablement, no service running; retain sanitized evidence. If failure, instructor uses preapproved recovery point. |

Use the same exact scope and name throughout. Do not use `--now`, `enable`, `disable`, `mask`, `restart`, `kill`, `reset-failed`, `daemon-reexec`, target isolation or a reboot as part of this start/stop exercise. Manager reload is only part of the prerequisite creation and cleanup procedure in the admitted guest; do not perform it on your primary OS. No test-service automatic activation is required. A later dedicated Lesson 47 negative execution test has separate approval. The `sleep` service has no functional model endpoint: your test contract is observed activation, a fresh bounded marker, observed stop before natural completion if possible, and restored state. Do not report actual API readiness from that marker. If the guest fails verification, preserve logs and use the instructor-approved recovery route; the user must not attempt to recover unrelated services.

### Industry applications

| Scenario | Service operations judgment | Next engineering capability |
|---|---|---|
| AI inference API | Active process may still be downloading/loading weights or failing inference; verify model version, readiness, representative response, error/latency and GPU availability before routing traffic | Release and serving orchestration, Module 05 monitoring |
| Data preparation batch | A successful oneshot may settle inactive; verify output inventory, schema, hashes and expected record counts | Scheduled jobs, pipeline idempotency, Data Engineering |
| Backend service | Dependency ordering may not establish remote dependency availability; choose explicit readiness/retry and controlled drain | Backend & Distributed Systems service design |
| DevOps patch window | Package state, loaded runtime, service state and application health differ; drain only capacity-admitted workers | Reuse Lesson 40, subsequent restart/reload and logging lessons |

The operations lesson builds judgment and evidence discipline. It is not a full deployment, network setup, GPU monitoring, cgroup tuning or production reliability course. Those topics belong to downstream roadmaps. No cloud cost is needed for the offline track; a real production service would require suitable access, capacity and support policy.

## 11. Independent exercises (unsolved)

Complete without copying the model outputs. Predict first, collect only admitted evidence, compare against prediction and explain discrepancies. For missing prerequisites mark P, do not invent outputs.

1. Draw init → manager → unit → job → process → application; identify where authorization, cgroups and service readiness apply.
2. Classify `.timer`, `.socket`, `.service`, `.mount`, `.target`, `.scope`, `.slice` into their responsibilities. Explain why counting services is not counting processes.
3. Compare system and user manager for identical names; predict what would happen if the wrong scope is queried. State what evidence you require to establish scope.
4. Predict settled state, expected main PID presence and meaningful success evidence for a successful oneshot with and without retained state, and an unaccepted exit. Explain why nonzero `is-active` may not be a failed batch.
5. Given `After=database.service` alone, determine whether the database must be pulled into the start transaction. Add an appropriate relation on paper and discuss failure and readiness limits.
6. Interpret `LoadState=loaded`, `ActiveState=active`, `SubState=running`, `MainPID=234`, `Result=success`, but a readiness probe reports unavailable weights. Decide whether to promote traffic and defend the decision.
7. Explain differences between a status command returning nonzero because a unit is inactive and a manager connection failure. Design a safe Bash conditional that preserves the original return code.
8. Using a new private candidate after the same admission rules, have the instructor provide a reviewed benign syntax variation. Predict offline validation; capture its diagnostics and explain why a pass does not imply runtime success. Never install this candidate.
9. Two independent startup jobs take 7 and 9 seconds; compute ideal parallel versus ordered elapsed time and explain why a service-type boundary changes the interpretation.
10. Eight workers each serve 90 requests/s; peak demand 430 and required reserve 110. Calculate maximum concurrent maintenance batch, then repeat with one additional host failure allowance. Identify if no maintenance is feasible.
11. A synthetic API reports active; 3 failed requests out of 150; a hypothetical threshold is ≤1%. Compute error rate, identify what other observations are missing, and decide pass/stop/hold with justification.
12. In an admitted guest after Lesson 47, demonstrate the bounded lifecycle in §10, including actual state and fresh marker evidence, actual stop or explicit natural completion distinction, and exact cleanup. No other service is in scope. If a guest is unavailable, write the plan and mark live work pending.
13. Write a short incident note for an installed client with PID 1 not systemd and an inaccessible bus. Include observed facts, at least two hypotheses, safe next step, scope limits, and what cannot be concluded. No host reconfiguration.

## 12. Evidence, assessment and curriculum handoff

### 12.1 Evidence template

| Field | Learner record |
|---|---|
| Date and approved environment | OS/distribution, kernel, VM/container/WSL, manager scope and relevant tool versions |
| Prerequisite admission | Identity class, capability check, permissions, local workspace and resource thresholds |
| Candidate | Sanitized exact unit name, hash, fixture identity, selected configuration and expected output |
| Prediction | Expected parser result, states, exit statuses and reason before running |
| Actual evidence | Command or checkpoint, exit code, stdout/stderr excerpt, timestamp and label E/S/D/I/P |
| State interpretation | Loaded vs active vs substate, unit file state, main process/result if relevant, actual readiness/health evidence |
| Discrepancy | Expected vs actual, hypothesis, narrow test, correction or reason to stop |
| Recovery and cleanup | Known fixture removed, live guest unit stopped/removed only if admitted; pending gates |
| Independent explanation | Why offline validation, start success, active predicate and functional success differ |

Store redacted evidence outside the temporary directory in your approved notes, not raw credentials or real service logs. Verify local facts before sharing; do not copy illustrative transcripts as if measured. A missing capability, manager, utility or approved guest remains P.

### 12.2 Proposed 20-point mastery rubric

| Area | Points | Evidence |
|---|---:|---|
| Init/manager/unit architecture and scope | 4 | Independent explanation, unit-type classification, correct manager identification |
| Service states, dependencies and privilege | 4 | Type-aware lifecycle and dependency predictions, least-privilege reasoning |
| CLI interpretation and offline practical | 4 | Correct status predicates, four valid checks and negative check, protected fixture |
| Engineering judgment and calculations | 4 | Health distinction, incident diagnosis, correct quantitative assumptions |
| Supervised lifecycle and evidence | 4 | Actual guest start, marker, stop, independent verification and cleanup |

Suggested theory/offline checkpoint: at least 13/16 available points **and** all applicable safety checks. Full suggested mastery gate: at least 16/20 **and** actual guest lifecycle verified, no critical safety failure, accurate evidence and independent explanation without notes. Do not award the guest points for a written plan or executed synthetic model. A blocked environment is an incomplete gate, not proof of lack of ability. These are proposed lesson-specific thresholds, subordinate to the module's actual assessment requirements. Repeat weak areas before advancing to live work.

### 12.3 Next learning steps

Continue to [Lesson 28 — enable, disable, restart and daemon-reload](28-systemctl-enable-disable-restart-and-daemon-reload.md), then [Lesson 29 — journal investigation](29-journalctl-filtering-boot-unit-time-and-priority.md), [Lesson 30 — logs and retention](30-var-log-logs-logrotate-and-retention.md) and [Lesson 47 — custom units](47-custom-systemd-service-unit-configuration.md). Return to the supervised exercise only when admitted. Apply this foundation in [Lab 06 — service status and journal investigation](../Labs/06-systemd-service-status-and-journal-investigation.md) and [Project 02 — local service operations and log retention runbook](../Projects/02-local-service-operations-and-log-retention-runbook.md); use the [mastery assessment](../mastery-assessment.md) for module-level qualification. These links identify curriculum paths; some documents may not yet have been authored. The learning sequence is independent of development order.

Before closing this lesson, explain without notes: why a systemctl binary is not proof of a running manager; what `Type=oneshot` means; why `After=` does not pull in a dependency; and why an active process is not a healthy application. If you cannot defend the distinction using evidence, revisit the relevant section before using live service controls.
