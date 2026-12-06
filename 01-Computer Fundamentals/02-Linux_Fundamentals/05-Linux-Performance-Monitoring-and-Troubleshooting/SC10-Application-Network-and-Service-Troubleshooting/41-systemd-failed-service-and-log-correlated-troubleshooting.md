# 41 — systemd Failed Service and Log-Correlated Troubleshooting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC10-Application-Network-and-Service-Troubleshooting/`  
**Scheduled file:** 41/66 — third and final lesson of SC10.

## 1. Purpose, prerequisites and learning outcomes

A service can fail before it launches its program, during initialization, while serving requests, or during shutdown. Restarting it may temporarily hide the symptom, overwrite current state information, or reproduce the failure. The goal of this lesson is to identify the failing layer, establish a defensible explanation using time-correlated evidence, perform a minimal authorized correction, and independently verify useful work. It is not a second systemd administration course.

| Prior curriculum | Reuse in this lesson |
|---|---|
| Stage 0 process management, memory management, filesystems, networking, security and virtualization | Process lifetime, permissions, resource limits, sockets, isolation and data protection. |
| Stage 1 overview and Module 01 | G3 safety and G4 lab admission, shell quoting, exit statuses, bounded execution. |
| Module 02 filesystem and system administration | Precreated validated test unit, unit syntax, dependencies, journal access, cgroups, backups and rollback. |
| Module 03 text and data processing | Timestamped evidence, JSON validation, manifest and private reports. |
| Module 04 networking | Exact loopback endpoint, socket ownership, bounded requests and health contract. |
| [Lesson 24](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [Lesson 35](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | Cgroup counters and memory failure distinctions. |
| [Lesson 26](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md), [Lesson 38](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | Kernel evidence, process identity and lifecycle. |
| [Lesson 39](39-permission-denied-path-not-found-and-executable-errors.md), [Lesson 40](40-port-conflicts-dns-failures-and-connection-timeouts.md) | Execution errors, bind failures and independent health checks. |

Entry check: explain the difference between a service unit and its process, file execute and directory search permissions, an exit status and a signal, a listener and a healthy endpoint, and host memory versus cgroup entitlement. Explain why a system service does not necessarily inherit your terminal environment. Revise the upstream material if any answer is unclear. A generated lesson is not evidence of learner mastery.

After study you should be able to distinguish activation from readiness, read status and structured properties, interpret service result and process termination evidence, identify competing explanations, correlate unit/application/kernel/client records, preserve evidence before changes, plan a narrow fix and rollback, verify the functional contract and compare performance under equivalent conditions. You should be able to do this without restarting arbitrary services or elevating privileges to overcome a diagnostic restriction.

Study sequence: lifecycle → failure classification → tools → original fixture → guided cases → admitted practical or fixture-only alternative → independent tasks → mastery gate. Proposed study time: 90–150 minutes excluding prerequisite remediation and VM admission. No actual AI model, GPU, cloud instance or paid API is needed. Advanced production deployment, service orchestration, fleet observability, high availability and incident command belong to downstream roadmaps. Lab 07 and project 03 integrate this lesson; lessons 45–46 develop full incident response and postmortems.

## 2. What a service failure means

### 2.1 Unit, manager, process and application

A service is supervised work described by a `.service` unit. The system manager (typically systemd as PID 1 on a systemd-based Linux host) evaluates the effective unit definition, dependency jobs and execution settings. A user manager is a separate instance with its own unit inventory, permissions and environment. Always identify the manager: `lab-perf.service` under the system manager is not necessarily the same unit as a similarly named user service. The roadmap specifies the precreated **system** unit in a disposable systemd VM, not an arbitrary service on your workstation.

```text
Request to activate a unit
  -> load unit fragment + drop-ins, evaluate conditions/dependencies
  -> prepare identity, directories, limits and sandbox
  -> launch pre-start and main commands as configured
  -> manager considers startup complete according to Type=
  -> application initializes its configuration and dependencies
  -> listener / worker ready for intended work
  -> functional check succeeds (or failure is observed)
  -> stop, reload, exit, restart or remain active as configured
```

The manager owns unit/job state. The kernel schedules processes, enforces credentials, filesystem permissions and cgroup restrictions. The program owns application correctness. A service may use multiple processes within its cgroup; `MainPID` is not a complete list of workers. A unit can represent a completed setup operation with no running program. A socket unit can listen before the service has started. These are reasons to inspect the unit type and its contract rather than rely on one status label.

### 2.2 State is not readiness

| View | Meaning and interpretation |
|---|---|
| `LoadState=loaded` | Manager has a usable loaded definition; not proof of successful launch. Other values can indicate missing, masked or invalid units. |
| `ActiveState=activating` | Activation in progress; inspect timeout, dependency and startup milestones. |
| `ActiveState=active`, `SubState=running` | Manager regards service as running; application may still be loading, stuck or returning errors. |
| `active (exited)` | Possible legitimate successful oneshot with `RemainAfterExit=yes`; no daemon is implied. |
| `inactive` | Not active; can be expected for a stopped or completed oneshot. |
| `deactivating` | Shutdown underway; check progress and stop deadline rather than sending arbitrary signals. |
| `failed` | Manager recorded a failed activation/execution or another failure condition. Inspect the result and relevant attempt. |
| `UnitFileState=enabled` or `disabled` | Installation/activation linkage, not current health; disabled services can be started manually. |

Substates and properties vary by unit type and systemd release. Conditions can skip a unit without marking it failed. An inactive dependency is not automatically erroneous. Inspect the expected behavior, not merely an unexpected-looking label.

Service type controls the startup boundary. With `Type=simple` the manager treats the service as started very early, before successful exec is guaranteed. `Type=exec` waits until the execution step succeeds, not until initialization finishes. `Type=notify` waits for the applicable readiness notification; the notification can still be incorrect if the application's implementation is wrong. `Type=oneshot` waits for the start command(s) to complete; `RemainAfterExit=yes` can preserve an active state afterward. `Type=forking` uses a traditional daemonization pattern, where main-process identification may need particular care. Do not alter `Type=` to make an error disappear. Use the service's documented model and independent functional checks.

### 2.3 Which status are you reading?

Distinguish four layers: (1) exit status of a management command, (2) manager's service `Result`, (3) main/control process exit or signal, (4) application's actual response. In particular, a nonzero `systemctl status` is expected for some inactive/failed units. The command may also fail because the bus is unavailable, authorization is missing, or the unit is unknown. `systemctl start` success indicates its requested activation job succeeded at the unit's startup boundary, not necessarily ongoing health. `systemctl is-active` is a state probe, not a readiness probe. Always capture stderr and the actual state.

| Evidence (illustrative) | Interpretation | Next discriminator |
|---|---|---|
| `Result=exit-code`, `code=exited, status=1/FAILURE` | Program or command exited nonzero; code 1 alone does not name the problem. | Inspect the first failing command and application message. |
| `status=203/EXEC` | systemd's execution step failed in the typical manager-generated case. | Verify exact executable, interpreter, loader, identity and path/policy. |
| `status=200/CHDIR` | Manager could not change to configured working directory. | Verify directory existence and traversal in service context. |
| `status=216/GROUP` or `217/USER` | Group/user setup failure in manager-generated context. | Check approved service account and execution context; escalate account changes. |
| `status=205/LIMITS` | Manager failed to establish configured limits. | Inspect effective limit setting and owner policy. |
| `code=killed, status=9/KILL` | A process was killed by SIGKILL. | Correlate kernel, unit, manager and cgroup evidence; not automatically OOM. |
| `Result=timeout` | A manager operation hit a deadline. | Identify whether start, stop or another phase failed. |
| `Result=start-limit-hit` | Activation rate limiting refused another start. | Identify preceding failures; rate limiting is protective. |
| `Result=oom-kill` (where supported) | Manager classified the invocation as affected by OOM termination. | Verify actual victim, cgroup hierarchy and time; do not assume global or local OOM from the label alone. |

`ExecMainCode` describes the wait-status category, while `ExecMainStatus` is interpreted according to that category. For example, commonly `ExecMainCode=1` (CLD_EXITED) with status 1 means normal exit with code 1; `ExecMainCode=2` (CLD_KILLED) with status 9 means killed by signal 9. Verify the installed definitions; zero/default/stale properties can be meaningless if no main process ran, and a failing `ExecStartPre=` may never reach the main command. `Result=success` by itself is not a fresh health result. Bash may encode a signaled child as 128 + signal number, e.g. 137 for signal 9; this is not the same representation as systemd's wait-status fields. An application can intentionally return 137 too. Context is essential.

## 3. Failure layers and controlled hypotheses

### 3.1 Unit definition and effective configuration

Unit fragments and drop-ins can coexist in vendor, runtime and administrator paths. `systemctl cat` displays backing files, not necessarily what the manager has already loaded. `systemctl show` reports manager properties. A changed file on disk may require `daemon-reload` before it affects activation. Do not assume that a file found in one directory is the winning definition. Inspect `FragmentPath`, `DropInPaths`, `LoadState`, `NeedDaemonReload` where supported. Keep content private; unit arguments and environment assignments may contain secrets.

A unit's `[Unit]` section specifies relationships, `[Service]` the execution behavior, and `[Install]` activation linkage. For example, a *conceptual excerpt only*, not a unit to install:

```ini
[Unit]
Description=Private synthetic performance lesson
[Service]
Type=exec
WorkingDirectory=/absolute/approved/lab/path
ExecStart=/absolute/approved/lab/path/fixture-server
Restart=no
TimeoutStartSec=5s
TimeoutStopSec=5s
```

These paths are placeholders, and the executable and account are not provided by this snippet. The real approved Module 02 unit must already be configured to run as an ordinary dedicated lab identity, bind only loopback on an OS-assigned port, have a documented readiness mechanism, finite lifetime and owner-approved stop behavior, and avoid external dependencies and triggers. Do not install this excerpt. If the actual fixture differs, stop and review with the lab owner. Do not invent the missing approved configuration.

Common errors include invalid directives, conflicting drop-ins, an incorrect executable path, an unsuitable working directory and quoting errors. `ExecStart=` is not automatically a Bash command line: systemd parses it according to its own syntax; pipes and redirection are not implicitly interpreted by a shell. Environment substitution and specifiers have their own rules. Avoid wrapping commands in a shell to conceal a configuration problem. Use absolute verified paths in the lab. A directive ignored with a warning may leave the unit loaded but misconfigured. Offline `systemd-analyze verify` on the approved test unit can help catch definition problems, but does not prove the program can run under the service identity, that dependencies are ready, or that a port is available.

### 3.2 Dependencies and ordering

`Wants=` and `Requires=` express activation relationships; `After=` and `Before=` express ordering. Ordering alone does not pull a unit in. Requiring a dependency does not automatically impose startup order; use the appropriate combination when designing services. If a required unit fails its activation and ordering makes the dependent wait, the dependent may never launch. Read the actual job outcome and dependency logs instead of assuming a dependency named in the unit is the cause. `Condition...=` may intentionally skip activation; a target being reached does not imply all remote applications are ready. `network-online.target` is a boot-time synchronization mechanism, not a continuous proof that DNS or an external service works.

Example: a synthetic inference service requires a private preparation unit that verifies a model manifest. The preparation unit reports a missing manifest before the inference service starts. Evidence of a failed dependency job and no main execution supports investigating the preparation step first. A previous invocation's exit code cannot explain the current one. Do not start unrelated dependencies, add broad relationships, or disable conditions as a workaround.

### 3.3 Identity, paths, and application environment

A shell run as your own user can succeed when a service run under a dedicated account fails. Review `User=`, `Group=`, `WorkingDirectory=`, the exact executable and relevant input. Compare service-context access, not your privileged shell's access. Lesson 39 explains directory search permissions, ACLs, MAC, `noexec`, missing interpreter and dynamic-loader issues. Preserve SELinux/AppArmor policy and service sandbox restrictions (`ProtectSystem=`, `PrivateTmp=`, `RootDirectory=` and similar controls can change the visible environment). A file readable in the host namespace is not proof it is available to the unit. A missing file in a private namespace may be intentional isolation.

Services do not generally execute login-shell initialization. `Environment=` and `EnvironmentFile=` are unit-managed settings, with systemd parsing rather than shell sourcing semantics. An environment file can be absent, invalid, or refer to the wrong directory; a leading `-` on an `EnvironmentFile=` path allows an absent file. Some applications use environment variables to locate configuration or a runtime. Use approved nonsecret synthetic variables only. Never dump the entire environment, `/proc/PID/environ`, secrets, access tokens, or publish raw unit content. Fix the single verified setting; do not source unknown files, widen permissions, switch to root, or disable sandboxing.

### 3.4 Port conflicts and service readiness

Reuse lesson 40: a service reporting `EADDRINUSE` failed to bind an address/port combination. Identify the verified owned listener, address family, interface and network namespace. `ss` may omit process information due to permission restrictions. Check whether a socket unit intentionally owns the port. Do not infer that a PID shown on a port is safe to kill. A client refusal can follow a missing executable, bad configuration or absent listener, so it is a symptom rather than a cause. A successful TCP connect or HTTP 200 is not sufficient: verify expected response body and meaningful operation. For an inference service, model readiness may lag process startup; this lesson uses a synthetic health contract only, not a model.

### 3.5 Resource-related failures

| Limit or symptom | Evidence to correlate | Interpretation boundary |
|---|---|---|
| `LimitNOFILE=` | Service-context `/proc/PID/limits`, owned FD trend, EMFILE application error | Per-process descriptor limits are distinct from system-wide ENFILE. A leak can be masked by raising the limit. |
| `TasksMax=` | Verified cgroup `pids.current`, `pids.max`, relevant `pids.events` delta, worker creation errors | Counts tasks/threads; parent restrictions also matter. EAGAIN has other possible causes. |
| `CPUQuota=` | `cpu.max`, `cpu.stat` delta, progress/latency, CPU pressure | Quota can delay initialization without high host CPU. Throttling alone does not prove failure. |
| `MemoryHigh=` | `memory.events` high delta and memory PSI | Reclaim/throttling pressure, not necessarily a kill. |
| `MemoryMax=` | `memory.current`, `memory.max`, `memory.events`, kernel logs, victim identity | Hard cgroup limit can lead to cgroup OOM; hierarchy and allocation behavior matter. |
| Storage/path errors | Exact errno, filesystem mapping, `df`, inode availability | ENOSPC, EDQUOT, EACCES and I/O error require different investigations. |

Use only authorized reads of the service cgroup, mapped using `ControlGroup`, `/proc/PID/cgroup` and mount information per lesson 24. A missing cgroup after exit does not mean all counters were zero. Capture scoped history if available; never write cgroup files, change limits, force memory exhaustion, or trigger a PID/FD limit incident. A SIGKILL can come from the kernel OOM killer, a manager stopping a task after a deadline, an administrator, or another authorized sender. Userspace systemd-oomd (where configured) is a distinct policy mechanism from kernel OOM. GPU allocation failure may be application-level without host OOM. The application may instead exit cleanly with an error message. Keep these paths separate; verify the matching boot, unit invocation, PID and timestamps. Do not diagnose a memory leak from one high RSS value.

## 4. Restart behavior and rate limiting

`Restart=` selects when automatic restart is attempted, e.g. `no`, `on-failure` or `always` where appropriate. `RestartSec=` controls the delay before restarting. Not every exit/signal is treated as failure by every configuration; `SuccessExitStatus=`, restart prevention/force settings and type matter. A deliberate manager stop normally does not trigger automatic restart just because a restart policy exists. A service restart may affect dependent operations and may lose in-flight work, ephemeral state, or the immediately visible failure. It can also create new PIDs and a new invocation ID. Capture evidence first.

`StartLimitIntervalSec=` and `StartLimitBurst=` limit start attempts, including manual starts. Suppose an illustrative unit allows three starts within 60 seconds and a broken path causes failures at seconds 0, 2 and 4. If no condition skips those attempts and the start counter still applies, an attempt at second 6 can be refused. This does not mean the path has been repaired. Exact counters and manager defaults vary. Never loop `start`, disable rate limits, or use `reset-failed` repeatedly. `systemctl reset-failed lab-perf.service` clears the failed state and relevant counters; it is a state change, not a repair. Preserve evidence and use only with owner approval after the cause is addressed, if needed. `NRestarts` (where exposed) is an automatic restart count, not necessarily all start attempts or a lifetime count; resets and unit unloading matter.

| Operation | Purpose | Boundary |
|---|---|---|
| `status`, `show`, `cat`, `is-active` | Read state and configuration | Private, approved unit only; capture exit status. |
| `start` | Request activation of named unit | May activate dependencies; not a health test. |
| `stop` | Request managed shutdown | Requires authorization, checkpoint/stop budget and verified unit scope. |
| `restart` | Stop and start a unit | Disruptive; not default diagnosis. |
| `reload` | Request service-specific config reload if supported | Does not reload unit definitions; may fail or have application-specific effects. |
| `daemon-reload` | Reload manager unit definitions and dependency tree | Manager-wide scope including generators; only disposable VM with explicit approval. Not a service restart. |
| `reset-failed` | Clear failure bookkeeping | Does not solve the failure; targeted only if needed. |
| `enable`, `disable`, `mask` | Change activation/linkage or availability policy | Outside this exercise; do not use as a fix. |

`--no-block` only queues a job rather than waiting for completion. Even timing out a management client does not prove its queued manager job is canceled. Follow the owner-approved recovery route if the job is ambiguous or unresponsive. Do not escalate to forced kill or reboot as a routine reaction. Stop budget and possible manager escalation behavior must be reviewed before admitting the test unit; no deliberately stuck process here.

## 5. Read evidence before making changes

### 5.1 Tool selection and exact scope

The following are documented command forms for the approved lab system unit; they are not observed output and are not to be run on an unrelated host. Check `systemctl --version`, `journalctl --version`, local manuals and available properties. For user units, `systemctl --user` and the appropriate user-journal filter are a different scope; do not silently switch scopes to obtain a result.

| Command | What it provides | Limitations |
|---|---|---|
| `systemctl status lab-perf.service --no-pager` | Human-readable loaded/active state, main process, recent log excerpt | Snapshot, may truncate or omit history; nonzero status can be expected. |
| `systemctl show lab-perf.service -p ActiveState -p SubState -p Result -p ExecMainStatus` | Selected manager properties | Need `ExecMainCode`, invocation and phase to interpret; missing fields are unknown. |
| `systemctl show lab-perf.service -p FragmentPath -p DropInPaths -p NeedDaemonReload` | Definition provenance | Disk changes may not be loaded yet. |
| `systemctl cat lab-perf.service --no-pager` | Backing fragment/drop-ins | Sensitive values possible; inspect privately. |
| `systemctl show lab-perf.service -p Requires -p Wants -p After` | Selected dependency and ordering relationships | Relationship is not a failure report. Inspect only authorized dependent unit evidence. |
| `journalctl -u lab-perf.service -b -n 30 --no-pager --utc` | Recent accessible records for unit in current boot | Includes relevant manager records; not every message belongs to the current invocation. |
| `journalctl -k -b -p warning -n 20 --no-pager --utc` | Bounded kernel-warning/error view | Only private authorized VM; may omit informational causal context and access may be denied. |
| `ss -ltn` | TCP listening endpoints | Namespace scope, no process ownership proof; restrict to admitted private VM. |
| `ps -p "$p" -o pid,ppid,stat,comm` | Selected owned PID metadata | Set and verify `p` from current unit identity; PID reuse possible. Do not inspect PID 0 or others. |

Avoid full journal dumps, `journalctl -f` without a bound, `systemctl show` without a property filter, and unbounded process scans. Optional `ss -ltnp` in the single-user lab only if process access is already authorized; absence of PID is unknown, not proof no owner. Lesson 40 provides exact port filtering and safe connection checks. For time filters, use explicit UTC start/end with supported syntax, e.g. (SIMULATED date, replace with approved actual incident window): `journalctl -u lab-perf.service -b --since '2026-01-01 10:00:00 UTC' --until '2026-01-01 10:00:20 UTC' -n 30 --utc --no-pager`. A limit can omit earlier records; note truncation and collect a narrow earlier window if necessary. Do not copy the fixture date for a real incident. `-b` limits to a boot, `-u` selects the unit; `-n` bounds returned lines, not total internal work. Local installed versions may differ. If a command returns permission denied, missing bus or missing data, record it; do not use sudo or change journal group membership just to collect evidence.

### 5.2 Correlating records

An incident timeline needs a shared time basis, unit, boot identity, invocation ID where available, and process/request identity. A journal entry can carry `_BOOT_ID`, `_SYSTEMD_UNIT`, `_SYSTEMD_INVOCATION_ID`, `_PID`, `__REALTIME_TIMESTAMP` and `__MONOTONIC_TIMESTAMP` (availability depends on message provenance and release). Realtime fields refer to recorded time, not necessarily the application's actual event time; buffering and clocks can shift order. Monotonic timestamps are useful for durations within the same boot. Do not subtract monotonic timestamps from different boots or machines. Filter by unit and UTC window, then compare invocation IDs and request identifiers. Newer `journalctl --invocation` support is version-dependent; use available metadata rather than assuming that switch exists. A filter solely on `_SYSTEMD_INVOCATION_ID` can omit manager messages that lack that field. Correlate with the broader unit filter. Preserve both raw private records and a redacted report; hash only sanitized copies for publication if required. Do not publish boot IDs, hostnames, full paths, user IDs, credentials or request payloads.

| Evidence label | Use |
|---|---|
| OBSERVED | Actual admitted command with timestamp, exit status, environment, output and scope. |
| DOCUMENTED | Utility behavior; no execution claim. |
| ILLUSTRATIVE / SIMULATED | Worked values or synthetic incidents below, not live output. |
| RECORDED | Supplied historical observations with known provenance; none supplied for this lesson. |
| CALCULATED / ESTIMATED | Derived quantity / planning estimate with assumptions. |
| HYPOTHESIS / VERIFIED FINDING | Testable explanation / supported finding within evidence scope. |
| PENDING / BLOCKED | Missing prerequisite, permission, environment or test; record reason. |

### 5.3 Diagnostic decision tree

```text
Expected useful work fails
  -> confirm target manager, unit, invocation, endpoint and impact
  -> preserve state + bounded journal + independent client evidence
  -> unit missing/masked/bad setting? -> definition/provenance branch
  -> no main execution? -> dependency, condition, pre-start, exec context
  -> process exits? -> exit category + first application/kernel error
  -> active but not ready? -> listener, identity, dependency and health contract
  -> slow or repeatedly failing? -> progress, limits, restarts, resource evidence
  -> at least two explanations; choose a safe discriminating test
  -> authorized minimal correction + rollback plan
  -> verify fresh state, functionality, original symptom and regression checks
  -> uncertain/unsafe? preserve evidence and escalate; no restart loop
```

## 6. Original roadmap Fixture C — guided analysis

The following is the unchanged service portion of Fixture C. **SIMULATED**: invented observations, not actual systemd output or a trace. `P` is symbolic and must never be pasted into a command.

```text
2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors
```

| Time (UTC, simulated) | Evidence | Interpretation |
|---|---|---|
| 10:00:00 | Prior successful contract | Baseline for the same synthetic service. |
| 10:00:05–06 | Path setting changed; application reports missing fixture and exits 1 | Strong candidate: invalid input/configuration path; not necessarily missing executable. |
| 10:00:07–10 | Refused connection, absent listener and failed own path check | Supports failure before readiness. Port conflict remains a possible separate hypothesis but no listener is reported at that later sample. |
| 10:00:15–16 | Restore known-good path; listener and expected response | Controlled correction in simulation supports path hypothesis. |
| 10:00:20 | Independent health checks pass | Simulated functional recovery within measured window only. |

Calculated intervals: change to failure = 1 s; first observed client failure to first restored response = 9 s; first observed client failure to last verification = 13 s; correction to first restored response = 1 s. None is an exact outage duration: observation cadence and possible failures outside the interval are unknown. Health check pass fraction = 5/5 × 100 = 100% in that small simulated sample. It is not 100% availability or a production SLO. Five checks are not a representative latency distribution.

Hypothesis H1: input path is invalid and program exits before listening. Predicted evidence: matching path error and failed service-context check; restoring only that setting returns the same expected output. H2: a competing listener prevents bind. Predicted evidence: exact bind error plus listener identity in the relevant namespace. The fixture supports H1, not H2; a later missing listener cannot completely exclude an earlier transient conflict. H3: a permission denial resembles a missing file. Check service-context path components and errno if available. The fixture states a missing fixture, not an independently obtained errno. Record remaining uncertainty. The roadmap also allows a competing branch with a verified owned listener and `EADDRINUSE`; do not infer a port conflict from refusal alone. The hardware-related portion of Fixture C is unrelated unless time and scope establish a connection; revisit lesson 28 and escalate device errors rather than changing service configuration to mask them.

## 7. Additional guided incidents (all SIMULATED)

### Case A — missing ExecStart executable, not missing input

The manager reports `status=203/EXEC` immediately after activation. The approved unit's `ExecStart=` path points to an absent synthetic executable. No application's startup marker appears. Hypothesis A: the binary/script path is absent; B: its interpreter is absent or execution is denied by permissions or mount policy. Inspect manager's effective path, `namei -l` on the approved path, `stat` of the owned fixture and trusted executable metadata per lesson 39. Compare backing file vs loaded definition. A visible executable still may have a missing interpreter. Restore the approved known-good `ExecStart=` setting only through the owner's validated change process, validate syntax, reload manager if changed, start once, verify the expected synthetic response and preserve rollback. Do not create a dummy executable at an arbitrary system path or apply `chmod 777`.

### Case B — dependency preparation failed

A synthetic preparation unit exits 1 because its private manifest is missing. The consumer's start job reports dependency failure, and there is no fresh main execution. Its older `ExecMainStatus=0` is from a prior invocation. Compare required relationship and ordering, timestamps and job logs. Alternative: the consumer's own command failed; reject if it never executed in the current job and the recorded dependency failure accounts for the job result. Restore the approved manifest using its documented backup/integrity check; owner reviews dependency impact before any activation. Do not bypass the dependency or force the consumer to start against invalid data.

### Case C — permission or environment mismatch

The fixture works interactively but the service exits with `permission denied` while opening its input. Hypotheses: directory traversal rights, incorrect working directory, a different service identity, missing or wrong environment-file value, or a sandbox/MAC restriction. Review selected nonsecret settings, verify effective context and exact error. A host-root shell success does not exclude any of these. Suppose the approved service context can open the known-good path, but its configured relative path resolves to a different location. Correct only that path setting and retest with unchanged identity and policy. If evidence instead points to MAC or access policy, escalate to the owner; no broad chmod, root conversion, `setenforce 0` or disabling AppArmor.

### Case D — port already owned by another approved fixture

The application logs `bind failed: Address already in use`. A verified synthetic listener is already bound to the exact address and port in the same network namespace. Alternative: the address is not assigned (`EADDRNOTAVAIL`), or the listener is a configured socket-activation unit; inspect address, errno and unit relationships. Confirm ownership and intended role. In the lab only, the owner can close the verified competing synthetic fixture, or restore the approved endpoint configuration without collisions. Do not kill a PID simply because it appears in `ss`. Validate the client's intended endpoint after recovery. A new OS-assigned port requires the new manifest and scope check; compare like-for-like endpoint behavior, not port numbers.

### Case E — repeated restart and rate limit

The same application error appears at three fresh invocations over four seconds. The next activation reports a start-limit failure. The observed final state is not the first failure. Extract first error, invocation ordering, rate configuration and changes. Candidate cause: invalid config causing exits; alternative: crash only when real work is attempted. Stop repeated attempts using the approved owner-controlled test plan; restore verified config, then wait for the interval or use targeted `reset-failed` only with approval. Start once and inspect the fresh invocation plus client contract. A reset counter is not evidence that the condition stopped recurring.

### Case F — OOM-related termination versus forced shutdown

Illustrative same-cgroup counters before/after a 10 s window: `oom_kill` 2 → 3; `oom` 5 → 6; memory maximum 512 MiB. Kernel record identifies the actual killed synthetic worker and relevant cgroup; unit reports a kill in the same invocation. Host available memory was 4 GiB. This supports an OOM investigation within the scoped job; to distinguish a cgroup-local limit from global/ancestor OOM, verify the triggering kernel record and hierarchy. A delta of one kill means one additional process belonging to that cgroup was counted, not one definitive local limit event. Alternate branch: if `oom_kill` is unchanged and the manager logs a stop timeout followed by a signal, a forced shutdown becomes a stronger candidate. Missing counters cannot rule out OOM. Do not induce either condition. Escalate actual memory-limit changes, verify workload footprint/checkpoint and safe owner-approved restoration before retesting. A restarted service may simply repeat the issue at the next load peak.

## 8. Measurement and recovery reasoning

### 8.1 What to measure

| Quantity | Unit / definition | Scope and limitation |
|---|---|---|
| Activation elapsed | seconds from same recorded activation request boundary to manager startup-complete boundary | Manager jobs, not model readiness. Compare same unit type and clock. |
| Time to first successful functional probe | seconds from defined start/repair boundary to first valid response | Probe cadence and client overhead affect observation. |
| Request latency | elapsed seconds or milliseconds for a specified request | Include declared connection/response scope; failed/time-out attempts tracked separately. |
| Health success fraction | valid responses / attempted probes | Require status AND expected body; sample fraction, not availability. |
| Restart count | count within defined observation window | `NRestarts` only if supported and reset-aware; event/invocation records preferable for start attempts. |
| Counter delta | end minus start for same instance and origin | Reject reset, reboot, changing cgroup or missing endpoints. |

Worked illustrative comparison: three equivalent healthy probes before an incident took 0.040, 0.045 and 0.050 s. Median = 0.045 s = 45 ms, range = 10 ms. Three after correction take 0.043, 0.046 and 0.049 s: median 46 ms, range 6 ms. Relative median change = (46 − 45)/45 ×100 ≈ 2.22% slower. This small change is not evidence of a regression without an agreed tolerance and uncertainty assessment. If 2 of 5 probes fail, observed failure fraction is 40%; if all five after recover, 0/5 = 0% sampled failures, not proof of zero future errors. Do not combine failed request timeouts and successful response latencies without a stated population. Use the same payload, endpoint contract, scope, timing method and sample spacing; record warmup/first request separately where meaningful. Do not manufacture additional traffic merely to produce a statistic.

Example quota calculation: cgroup `cpu.max` = `50000 100000` yields 0.5 CPU-equivalent sustained quota (subject to hierarchy/affinity). If `nr_throttled` rises by 4 and `nr_periods` by 10 in the same valid sample interval, 40% of accounted periods were throttled; this is not 40% CPU utilization or 40% performance lost. No quota change is required to learn the calculation. A memory cap of 512 MiB equals 536,870,912 bytes; 480 MiB charged is 93.75% of that cap, but 32 MiB arithmetic headroom is not a guaranteed allocation budget. Use pressure and event deltas.

### 8.2 Recovery checklist and trade-offs

Before correction: preserve first error and latest status; establish exact change and owner; confirm a private backup or snapshot, integrity checks, dependency impact, recovery console, stop budget, expected baseline and rollback trigger. For the disposable lab, record whether unit was originally inactive or active, and verify no external consumers or activation triggers. A failed configuration may be preserved separately as evidence; rollback restores a reviewed known-good version or the original agreed lab state, not blindly the broken version. If unable to restore safely, escalate.

During correction: one authorized change at a time, validate intended file and syntax, reload manager only if unit definitions changed, start the precise test unit once if needed. Check command statuses and fresh manager state. If a start fails or an unexpected dependency activates, stop the experiment and ask the VM owner to recover. A service-specific config change may need an application-supported reload or controlled restart; follow its documented contract rather than assuming `daemon-reload` reloads application data.

After correction: independently check same endpoint/function, expected JSON and correct identity; inspect new invocation and bounded log window; compare equivalent baseline measurements; verify no new errors, data corruption, unexpected listener or other unit impact; confirm cleanup and original lab state. A service can remain vulnerable to recurring faults after an apparently successful fix. Real systems need longer observation appropriate to the workload, not the three checks of a teaching exercise. Record uncertainty and escalation. Full postmortems are lesson 46.

## 9. Guided practical — controlled service evidence and recovery

### 9.1 Admission (mandatory, no setup shortcut)

This is the roadmap's Tier D activity. It requires the **already validated** Module 02 `lab-perf.service` in an isolated disposable systemd VM, ordinary-user observation, explicit owner-authorized change procedure, local console, snapshot/backup, exact unit identity and dependency/trigger review. The approved service must be a tiny loopback-only mock with no external requests, sensitive data or paid dependencies. Verify owner-supplied stop and finite-lifetime policy; no automatic restart loop, socket/timer/path activation, privileged workload, unknown files or shared system. Only one owned workload, at most five sequential bounded mock requests per run, 1-second/three-interval monitoring if used, and the roadmap's stricter caps (tiny fixture data ≤8 MiB plus ≤8 MiB evidence, >64 MiB writable space and adequate inode/memory headroom). No real resource exhaustion. A dedicated service may wait for requests under the owner-approved finite lifetime; no stress workload. If limits or tool access cannot be verified, use Fixture C only. Never run these operations on the main host, shared machine, remote production system, or container without the admitted systemd environment. No routine sudo or bypass of policy. Owner performs explicitly authorized administrative changes using the prior procedure; absence of that procedure blocks the live activity.

Before any activity, check `id -u` (must not be 0 for the observation exercise), `ps -p 1 -o comm=`, `systemctl --version`, `command -v systemctl journalctl ss curl jq timeout`, and verify the manager is the intended system manager. PID1 name alone is not admission. In approved writable local Linux lab root, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`; do not run mutation on your primary system. Inspect the approved unit definition privately and confirm the service owner and exact loopback contract. No recreation of the earlier Module 02 file is assumed. If no such approved unit exists, skip live changes and write PENDING. The alternate lesson 40 mock can help revise client checks but is not a substitute for the systemd practical gate.

### 9.2 Bounded read-only capture

In a new ordinary-user Bash shell, only after manual admission, in the approved root. This block collects selected status properties and recent unit journal entries to a private directory. It makes no manager changes. Treat all output as private until sanitized. Confirm enough evidence space and the unit is a tiny known fixture with bounded logs and definition; track aggregate evidence size before each phase and stop before the 8 MiB total cap; `timeout` bounds the client but not every possible kernel wait or manager-side operation. Per-file limit is an additional guard, not a host quota. Do not run if permission or environment is uncertain.

```bash
# Dedicated shell in the admitted VM; manual owner admission is required.
(
  set +e
  if [ "$(id -u)" -eq 0 ] || [ "$(ps -p 1 -o comm=)" != systemd ]; then
    printf 'Blocked: ordinary-user admitted systemd VM required\n' >&2
    exit 1
  fi
  for tool in systemctl journalctl timeout mktemp date; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
  done
  umask 077
  ulimit -f 512 || exit 1  # Bash 512 blocks (normally 1024-byte, POSIX mode 512-byte)
  evidence=$(mktemp -d "$PWD/linux05-service.XXXXXXXX") || exit 1
  printf 'Private evidence directory: %s\n' "$evidence"
  capture() {
    local label=$1 rc start finish
    shift
    start=$(date -u +%FT%TZ) || return 1
    timeout 5s "$@" >"$evidence/$label.out" 2>"$evidence/$label.err"
    rc=$?
    finish=$(date -u +%FT%TZ) || return 1
    printf '%s\t%s\t%s\t%s\n' "$label" "$start" "$finish" "$rc" >>"$evidence/status.tsv" || return 1
    printf '%s returned %s\n' "$label" "$rc"
    # Only a known expected nonzero status may be continued after inspection.
    return "$rc"
  }
  capture state systemctl status lab-perf.service --no-pager
  state_rc=$?
  printf 'Inspect state.out/state.err before continuing (status=%s).\n' "$state_rc"
  # For systemctl status, 0 and 3 are common active/inactive-or-failed results.
  # Other statuses, including timeout, are not admitted here.
  case "$state_rc" in 0|3) ;; *) exit 1 ;; esac
  printf 'Continue only if output confirms the exact authorized unit and expected state.\n'
  read -r -p 'Type approved to collect selected properties and unit log: ' answer
  [ "$answer" = approved ] || exit 1
  capture properties systemctl show lab-perf.service \
    -p LoadState -p ActiveState -p SubState -p Result -p MainPID \
    -p ExecMainCode -p ExecMainStatus -p InvocationID -p ControlGroup \
    -p FragmentPath -p DropInPaths -p NeedDaemonReload -p NRestarts || exit 1
  capture journal journalctl -u lab-perf.service -b -n 30 --utc --no-pager || exit 1
  printf 'Capture finished. Review locally for permission gaps, truncation and sensitive content.\n'
)
```

`ulimit -f` is local to the subshell and may cause a write failure if exceeded; Bash unit conventions depend on POSIX mode. Inspect error files and completeness, even on exit 0. The interactive pause is for manual identity and state review, not a security boundary. Do not use in unattended scripts. A timeout exit (commonly 124), unfamiliar code, denial, incorrect unit, missing bus or truncated output is a stop condition. `systemctl status` may return 3 for inactive/failed, but this alone does not prove the expected synthetic condition; check actual output. The capture is not atomic; events between commands can change state. Record actual command lines, environment, version, times and exit statuses separately in the evidence manifest. If time-bound historical logs are needed, use the command forms in §5 within the authorized window; kernel logs only if authorized and relevant. `systemctl cat` is a separate private inspection, not a report to upload. If logs are inaccessible or show no entries, record missing evidence, not no errors.

### 9.3 Baseline, controlled failure, fix and rollback (owner-supervised)

1. Identify the precreated service contract and saved known-good definition/config. Review stop policy, snapshot, unit paths and dependencies with the owner. Record baseline expected HTTP status/body, verified own listener and actual port from the fixture's current trusted manifest. If originally inactive, owner may start the approved fixture once to establish a baseline. Record original state and original configuration hash. Use the independent client below for one baseline check if the fixture is healthy. If it is already failed, use a provenance-verified historical baseline if available; otherwise mark baseline timing unavailable and do not claim a before/after performance comparison.
2. Prefer a supplied already-failed fixture. If the owner explicitly approves creating a failure, stop only the test unit through the previously validated procedure, preserve known-good copy and change one synthetic input path to a verified absent path in the private lab. Do not delete a real file. Alternatively, for the distinct ExecStart case, owner changes the approved unit to a missing private executable path. Do not introduce both. Confirm exact file, backup, syntax and `daemon-reload` only for unit-definition changes. The owner starts the exact test unit once. If unit has unexpected restart policy, activation trigger or dependencies, abort. No induced OOM or port disruption.
3. Capture actual unit state, status/exit and bounded journal as in §9.2. Inspect approved unit and service-context path evidence privately. Compare two hypotheses (bad path versus bind conflict or permissions). If owner verified no listener on the former private port, one bounded client negative check may be performed there within the isolated lab; if ownership is unclear, skip, never query a reassigned listener. Expected refusal is not a guaranteed curl result. Record observed exit and any HTTP response separately.
4. Owner restores the saved known-good path via the approved backup mechanism. Validate known-good content/hash, ownership and permissions; if a unit file changed, owner runs `systemd-analyze verify` on that exact approved unit path and reviews warnings, then `systemctl daemon-reload` in the isolated VM. It reloads the whole manager, so never run outside the admitted environment. Verify manager has loaded intended definition. If start limit blocks the test after repair, preserve first failure and counters, then owner waits or approves targeted reset. Owner requests `systemctl start lab-perf.service` only once, observing job status and stop budget. No forced kill, no enable/mask, no arbitrary service restart. If active state is ambiguous, stop and use owner recovery; a client timeout does not cancel the job.
5. Verify a fresh invocation, current listener identity and fresh manifest port. Independently run three equivalent health checks (one baseline + one optional negative + three recovery = at most five for this run). Check expected HTTP and JSON plus time; compare to baseline and note the small sample. Check bounded fresh logs and absence of unexpected new listeners or changes in approved dependency state. If the real fixture has a different documented contract than the example, adapt the predicate in advance, not after seeing the result. A changed port alone is not proof of regression; client must use the fresh authorized manifest.
6. Stop only the owned service through the approved owner procedure if it was originally inactive; otherwise restore the agreed original lab configuration/state. Close and verify sockets, confirm no surviving owned workers or queued unexpected jobs, check restored config hash and scope. If negative test after shutdown is needed, reserve one of the five requests (use two recovery checks instead of three). Retain private evidence as agreed; remove only individually reviewed files created by the exercise, never recursively delete an unknown path. If cleanup or rollback fails, escalate to VM owner and use the snapshot/console recovery plan. Do not attempt general production recovery.

The actual configuration editor, backup/restore command and manager permissions belong to Module 02 and the owner-approved lab; they are intentionally not invented. The correct final output is your evidence, not a prescribed status string. An unavailable prerequisite means PENDING live mastery; use the supplied fixture analysis.

### 9.4 Independent health probe (bounded loopback only)

One invocation is one request. Run in the same admitted ordinary-user VM, after the owner verifies the current port and identity in the fixture manifest. The example contract is HTTP 200 with one JSON object `{"status":"ok"}` (additional fields permitted). If the approved mock has another contract, revise predicate before the test. The block does not discover ports, follow redirects or use external DNS/proxies. In the optional negative test, use only the previously owned, now verified free port. Do not treat a random port as a negative target. This separate client block captures its own evidence directory; repeat only within the above five-request budget.

```bash
(
  set +e
  if [ "$(id -u)" -eq 0 ] || [ "$(ps -p 1 -o comm=)" != systemd ]; then
    printf 'Blocked: admitted ordinary-user systemd VM required\n' >&2; exit 1
  fi
  for tool in curl jq mktemp date; do
    command -v "$tool" >/dev/null || exit 1
  done
  read -r -p 'Enter verified private lab port (1024–65535): ' port
  [[ $port =~ ^[1-9][0-9]{3,4}$ ]] || exit 1
  (( port >= 1024 && port <= 65535 )) || exit 1
  umask 077
  ulimit -f 128 || exit 1
  probe=$(mktemp -d "$PWD/linux05-probe.XXXXXXXX") || exit 1
  date -u +%FT%TZ >"$probe/start.utc" || exit 1
  curl -q --noproxy '*' --connect-timeout 1 --max-time 3 --max-filesize 65536 \
    -sS -o "$probe/body.json" -w '%{http_code}\t%{time_total}\n' \
    "http://127.0.0.1:$port/health" >"$probe/http.tsv" 2>"$probe/curl.err"
  rc=$?
  printf '%s\n' "$rc" >"$probe/curl.status" || exit 1
  date -u +%FT%TZ >"$probe/end.utc" || exit 1
  printf 'Evidence: %s\n' "$probe"
  if [ "$rc" -ne 0 ]; then
    printf 'Transport/client failure or limit reached; inspect curl.err and status.\n'
    exit 1
  fi
  IFS=$'\t' read -r http seconds <"$probe/http.tsv" || exit 1
  printf 'HTTP=%s elapsed_s=%s\n' "$http" "$seconds"
  [ "$http" = 200 ] || { printf 'HTTP contract failed\n'; exit 1; }
  jq -e -s 'length == 1 and (.[0] | type == "object" and .status == "ok")' \
    "$probe/body.json" >/dev/null 2>"$probe/jq.err"
  jq_rc=$?
  printf '%s\n' "$jq_rc" >"$probe/jq.status" || exit 1
  [ "$jq_rc" -eq 0 ] || { printf 'JSON contract failed\n'; exit 1; }
  printf 'One valid synthetic health response; no broader readiness claim.\n'
)
```

`curl -q` as the first argument disables the default curl config; `--noproxy '*'` bypasses proxies for this explicitly local test. Timeouts are seconds. `--max-filesize` behavior varies by installed version and transfer metadata; the separate subshell file-size limit and small known response are additional bounds. `-w` reports HTTP code and cumulative total seconds; on transfer failure HTTP code may be 000 or a partial response code. No `--fail` is used because status is independently checked; HTTP 404 may have curl exit 0. `jq -e -s` slurps the small bounded response, checks exactly one JSON value and a predicate; nonzero means invalid/mismatched/absent content or tool failure. In this block the wrapper exits 1 for any failed contract; the original curl status remains in its file. The original jq status is retained when the predicate is evaluated; record it and interpretation in the learner's manifest; no broad health claim from a single successful probe. If jq missing, do not substitute a fragile grep predicate. Use fixture analysis and mark live JSON verification pending. Do not call externally hosted APIs.

### 9.5 Evidence submission and fallback

If no admitted systemd VM or approved unit exists, perform §6, choose two cases in §7 and construct a planned recovery report. Label all results SIMULATED, do not execute manager commands on the wrong machine. For G10 live service competency remains PENDING even if analytical work passes. Submit the following worksheet for either path:

| Field | Required record |
|---|---|
| Context | environment, boot alias, system/user manager, authorized identity, unit, installed versions, admission and owner |
| Baseline | expected operation, known-good config hash, response contract, scope and timing |
| Incident | UTC window, invocation alias, exact observed symptom and impact; missing evidence |
| Evidence | command, status, timestamps, selected properties, sanitized log snippets, listener and client results |
| Reasoning | two or more hypotheses, predicted observations, discriminator, alternative explanation and uncertainty |
| Change | exact authorized setting, original and restored state, backup/rollback, dependency impact |
| Recovery | fresh invocation, functional result, comparable timings, negative check if performed, regression and cleanup |
| Classification | OBSERVED vs SIMULATED, CALCULATED, PENDING; no fabricated execution or mastery |

## 10. Engineering applications and cost trade-offs

For software/backend engineering, separate process launch from endpoint correctness. For data engineering, service failure can prevent scheduled ingestion or leave partial writes; verify data integrity and idempotence before replay. For SRE/DevOps/platform engineering, standardize evidence capture, scoped recovery and bounded retry policy. For ML/MLOps, model loading may continue after manager activation; preserve checkpoint/model artifact integrity and investigate GPU/host memory separately. For generative AI and agents, a healthy gateway may still fail retrieval, tools or model execution; check the intended operation without exposing prompts, secrets or customer data. For cloud infrastructure, supervisor and container/orchestrator scope may differ; this lesson does not teach Kubernetes or fleet remediation. For solution engineering, communicate observed impact and uncertainty rather than promise recovery from process status.

Illustrative cost: an instance allocated at ₹120/hour for 15 minutes of repeated failed starts consumes ₹30 of allocated time (120 × 15/60). If scoped triage reduces that window to 5 minutes, the allocated time cost is ₹10 and the difference ₹20 under the stated linear price assumption. Actual savings depend on billing granularity, reservation, idle capacity, incident duration, work completed and whether capacity can be released. Avoid extrapolating a teaching fixture to real cloud cost. A restart loop may repeatedly reload large models or re-read data; higher utilization and higher memory limits do not necessarily improve service correctness. Better evidence and bounded retries reduce diagnostic uncertainty but also consume collector resources and time. Preserve enough evidence to explain the incident, not all possible logs.

Compatibility: distributions and systemd releases vary in unit search paths, property names, supported types/directives and journal persistence. WSL may or may not use systemd, and containers may have no system manager, no journal or restricted cgroup access. User managers have different authorization and namespace behavior. GPU/accelerator tools are not needed for this lesson; GPU-related OOM is a conceptual alternative only. No installation of systemd, policy changes or enabling persistence required to obtain data.

## 11. Independent exercises — attempt before requesting review

Do not copy the guided conclusions. For each task specify evidence labels, competing hypotheses, discriminating test, scope, stopping condition and expected recovery check. All scenarios are synthetic; use the live path only if independently admitted.

1. A unit is loaded and active/exited, but no PID is present. What information about type and intended job would distinguish correct completion from an erroneous configuration? Explain why restarting could be harmful.
2. A manager shows `status=203/EXEC`, yet the configured file exists. Build a safe decision tree including interpreter, loader, traversal and policy. Do not propose a universal permission change.
3. `After=prep.service` is present but the preparation unit was not activated. Explain what evidence you need to establish the dependency design defect and why ordering alone does not activate it.
4. A client reports refusal after a recent deployment. Unit log has an application exit code, but no explicit bind or path error. Choose two tests that distinguish execution failure and port conflict. Record what remains unknown.
5. A worker exits by signal 9 at 12:00:08 UTC; a kernel OOM message at 12:00:07 belongs to a different boot or cgroup. Explain how to avoid misattribution, and what evidence would justify an OOM conclusion.
6. A fictional unit permits four starts within 30 s. Failed starts at t=0, 4, 8, 12; a fifth request at t=16 is refused. Identify the primary problem versus the protective mechanism. Plan evidence preservation and recovery without increasing the limit.
7. Independent fixture: baseline probes 0.032, 0.035, 0.037 s; after change 0.034, 0.039, 0.041 s; one further request returns HTTP 200 with `{"status":"loading"}`. Calculate medians/ranges, define the relevant request population and health fraction, and explain whether the service can be declared recovered. State assumptions.
8. Build a short timeline for a failed synthetic dependency, successful correction and later recurrence. Give at least two reasons why timestamps alone are insufficient for causation. Design a rollback and regression test without restarting unrelated units.

## 12. Mastery and handoff

Proposed lesson-specific gates supplement, not replace, roadmap G10. Mandatory safety and evidence integrity are veto conditions. Demonstrate: (a) explain manager states versus application readiness and exit categories without notes; (b) identify the correct unit and manager, distinguish missing executable from input error and competing port hypothesis; (c) construct time/boot/invocation-aware timeline with uncertainty and correct arithmetic; (d) propose minimal authorized recovery and rollback; (e) validate HTTP plus JSON and original symptom; (f) demonstrate cleanup and no unapproved effects in admitted live environment, or explicitly record PENDING. Independent analytical tasks require mentor review of reasoning, not merely correct command names. No automatic pass based on this file or its examples. If practical evidence is unavailable, concept study can proceed under outstanding freeze requirements but G10 service live gate stays pending.

Next use: [Lab 07](../Labs/07-troubleshoot-failed-service-and-port-conflict.md) integrates service and port failure; [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) uses the incident workflow; [Lesson 42](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) turns the evidence method toward training-job slowdown. Study [Lesson 45](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) and [Lesson 46](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) later for incident and recovery depth. These are original tree targets; unavailable lesson bodies are not implied to exist yet.
