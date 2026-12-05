# Lesson 28 — `systemctl enable`, `disable`, `restart` and `daemon-reload`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC06-Systemd-Services-and-Logging/`  
**Scheduled file:** 29/70 · original lesson 28  
**Suggested study time:** 3–4 hours for theory, offline investigation and exercises; supervised guest work separately.

## 1. Purpose and learning outcomes

Imagine you deploy a model-serving worker. It runs successfully during testing, but it never returns after its manager starts again. A second worker starts automatically, yet you need to take it out of service for maintenance. A third has a new configuration on disk but still runs the previous executable generation. These are different engineering problems. The operating team must manage *future activation policy*, *the manager's loaded configuration*, *the current execution state*, and *application readiness* independently.

In [Lesson 27](27-systemd-service-units-and-systemctl-status-start-stop.md), you learned the unit model and how to inspect, start and stop services. Here you extend that model to persistent activation relationships, controlled restart, application reload, and manager reload. You will learn to:

- Explain what enablement changes on disk, how target dependencies use that change, and why automatic activation depends on the correct manager and activation path.
- Distinguish runtime state (`ActiveState`, `SubState`, `Result`) from unit-file state (`UnitFileState`) and the manager's loaded unit definition.
- Predict all four enabled/disabled × active/inactive combinations for an ordinary installable long-running service; interpret static, masked, indirect and other states without forcing them into a Boolean model.
- Select `enable`, `disable`, `reenable`, `restart`, `try-restart`, `reload`, `reload-or-restart` or `daemon-reload` for a specific approved objective; explain the additional effects of `--now` and `--no-reload`.
- Interpret `[Install]` relationships and distinguish them from runtime requirements and ordering. Explain why changing `WantedBy=` does not by itself reconcile installation links.
- Predict what remains unchanged when an existing process outlives a unit edit or manager reload; use independently collected evidence to detect a stale runtime generation.
- Develop an explicit maintenance and recovery sequence with configuration diff, validation, scope checks, bounded observation, application tests, and restoration of both configuration and activation relationships.
- Execute real offline unit-file operations inside a new private directory, then distinguish that evidence from a live manager experiment in an authorized guest.

This lesson does not teach production service installation from scratch (Lesson 47), detailed logging and retention (Lessons 29–30), scheduling (Lesson 32), or complete boot and recovery administration (Lessons 43 and 50). It does not revisit package-manager internals from Lessons 24–26 or fleet-patching theory from Lesson 40 except where needed for service maintenance.

## 2. Prerequisites, progression and safe admission

| Reuse | Required knowledge or evidence |
|---|---|
| Stage 0 boot, processes, filesystem and virtualization foundations | PID 1, process lifetime, file paths, guests vs hosts, non-privileged execution |
| Stage 1 overview and Module 01 shell lessons | Quoting, exit status, conditionals, environment variables, process observation |
| [Lesson 27](27-systemd-service-units-and-systemctl-status-start-stop.md) | Manager scope, services, jobs, unit types, state predicates, dependency ordering |
| [Lesson 10](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Least privilege, authorization, no improvised privilege escalation |
| [Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Symbolic links vs their targets; inspect without following links |
| [Lesson 13](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Available capacity and inodes |
| [Lesson 22](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [Lesson 23](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Independent content verification and difference interpretation |
| [Lesson 40](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Approved maintenance, runtime activation and rollback planning |
| [Lesson 47](47-custom-systemd-service-unit-configuration.md) concept preview | `[Unit]`, `[Service]`, optional `[Install]`, exact unit path, safe executable, validation before publication |
| [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) concept preview | Original configuration and activation policy preserved and independently restorable |

Entry diagnostic: explain why `systemctl --version` is not evidence that a manager is reachable; why a unit can be inactive after successful completion; how to preserve the status of a command returning nonzero; and how to inspect a symlink without opening its target. If unsure, revise the preceding material first. The Lesson 47 and Lesson 38 concept previews are explained here sufficiently for the offline exercise; complete the relevant full lessons before performing live guest changes.

Learning sequence: read the conceptual model → predict each worked example → inspect the installed `man systemctl`, `man systemd.unit`, `man systemd.service`, `man systemd.special`, `man systemd-analyze` if available → run the admitted offline investigation → attempt independent exercises → complete the authorized guest workflow later. Record actual outputs and status separately from predictions.

**Evidence labels:** D = documented behavior; I = illustrative example or estimate; S = synthetic input/model; E = actual observation from the environment used; P = not yet observed. Actual offline link manipulation (E) on synthetic files (S) is not live service administration. A model of activation state is S, even if its Python code ran successfully.

**Safety boundary:** R = bounded authorized read-only inspection; F = new private synthetic fixture; V = explicit supervised disposable VM only; H = prohibited. Sections 3–8 contain concepts and command references, not authorization to run mutations. Section 9 is R/F; section 10's guest procedure is V. Never modify `/etc/systemd`, `/usr/lib/systemd`, `/run/systemd`, your real user service directory, global user policy, login linger, default target or host boot configuration here. Never restart, disable, mask or reload a real service. Do not run bare `systemctl enable/disable/reenable` as a substitute for the private-root commands. No `sudo`, privileged containers, nested manager setup, package installation, forced links, wildcard unit selectors, `preset-all`, reboot, `daemon-reexec` or arbitrary third-party unit files. An offline root is a pathname scope for documented file operations, **not** a security sandbox, chroot, bootable image or simulation of PID 1. It must be created anew, owned by your ordinary account and inaccessible to other users; no concurrent same-account writer. If scope, ownership, dependencies or installed implementation cannot be established, stop. Do not remove the `--root` restriction to make an exercise work.

Only share sanitized evidence. Unit source, command-line arguments, environment, log messages, service descriptions and paths can disclose credentials or internal topology. Inspect a named synthetic unit only; do not collect real secret-bearing configs or broad logs.

## 3. Four layers of systemd service management

### 3.1 A unit definition is not a running process

The service manager uses configuration definitions and a dependency graph to schedule jobs. A unit file can exist on disk, be loaded into the manager, have a relationship with a target, and be inactive. Those are different facts. Think of the following pipeline:

```text
unit source files + drop-ins on disk
           |
           | load / daemon-reload
           v
manager's effective unit definition + dependency graph <--- activation links
           |                                                 created by enable
           | start / restart / dependency activation
           v
running process generation (or completed oneshot)
           | service-specific reload, if implemented
           v
application configuration actually in use
           |
           | independent readiness and workload checks
           v
engineering acceptance decision
```

`systemctl cat` shows backing source files and drop-ins; the manager's interpretation can still reflect older content. `systemctl show` reports properties of the manager's unit object; a loaded `ExecStart` value is not necessarily the command line of a process already running. Even process arguments do not establish application correctness. Use the evidence appropriate to each layer. A `NeedDaemonReload=yes` property is useful evidence of a changed backing definition where supported, but a false value does not certify every source or external application configuration file.

### 3.2 System versus user scope

| Scope | Manager | Examples of unit file locations | Future activation |
|---|---|---|---|
| System | Normally PID 1 | `/etc/systemd/system/`, `/run/systemd/system/`, vendor locations such as `/usr/lib/systemd/system/` | Dependencies of system targets and other triggers |
| User | Manager of the calling account | `$XDG_CONFIG_HOME/systemd/user/` (default `~/.config/systemd/user/`), applicable user runtime and vendor directories | Dependencies of the user manager's targets |
| Global user policy | File operations affecting user managers broadly | `/etc/systemd/user/` and vendor user locations | Affects future user-manager activations under applicable policy |

These are representative paths, not an exhaustive search order. Overrides and drop-ins have precedence and merging rules; consult `systemd.unit(5)` and installed unit paths. Do not edit vendor-supplied files directly. A user service does not necessarily start at machine boot: the user manager must exist and the relevant activation path must run. Login management and lingering influence user-manager lifetime. We do not change those policies. `--user` chooses the caller's user manager; it is not the system manager restricted to the caller's files. Avoid `sudo systemctl --user`, which can change the identity and manager scope. `--global` is not appropriate for a learner's single user unit.

### 3.3 Activation dependency versus ordering

The `[Install]` section is installation policy, not a command to execute each time a unit starts. `WantedBy=some.target` describes an enablement link so the target has a Wants relationship **toward** the service. In contrast, `[Unit] Wants=some.target` in the service would pull the target in when the service is activated. `Requires=` is a stronger pull-in dependency, subject to documented ordering and failure semantics. `After=` establishes ordering of scheduled jobs, not automatic activation or readiness. Reuse Lesson 27's dependency examples; do not add `After=network-online.target` to every service without evaluating its actual need and the network provider's contract.

## 4. Enablement, disabling and automatic activation

### 4.1 How an activation link works

For an installable service, a typical system configuration contains the following. This is a diagram and a candidate excerpt, **not** a command to edit the host.

```ini
[Install]
WantedBy=multi-user.target
```

```text
/usr/lib/systemd/system/example.service       (vendor unit definition)
                           ^
                           | link target
/etc/systemd/system/multi-user.target.wants/example.service
                           ^
                           | dependency associated with target
                     multi-user.target
```

When the appropriate target is activated, the relationship can pull in the service. `enable` normally creates links according to `[Install]`; it does not itself run the service. It does not guarantee that the service will successfully start after boot. Target selection, conditions, dependencies, masks, failures, overrides and the manager's lifetime all matter. User-manager units often use `WantedBy=default.target` to participate in the user manager's startup; a system service should normally identify its proper system target rather than copying that user example.

Other installation directives include `RequiredBy=` (a stronger dependency link), `Alias=` (additional unit names), `Also=` (other units enabled or disabled alongside this one), `DefaultInstance=` for applicable template units, and newer directives such as `UpheldBy=` where supported. These directives widen the potential change scope. A known unit name is not enough to authorize a transaction if its installation metadata points to unrelated units. Review all effective metadata and the actual link set first.

### 4.2 Command contracts

Commands below describe semantics. In the live lab use `--user` and only the dedicated unit `lab-example.service`, after admission. For offline practice use the wrapper in §9; never substitute the live examples there.

| Operation | Persistent/runtime policy effect | Immediate service effect under ordinary conditions |
|---|---|---|
| `enable UNIT` | Create installation links | No explicit start |
| `disable UNIT` | Remove matching activation/alias links in scope | No explicit stop |
| `enable --now UNIT` | Enable | Also request start after file operation succeeds |
| `disable --now UNIT` | Disable | Also request stop after file operation succeeds |
| `reenable UNIT` | Disable then enable to regenerate default installation links | No explicit restart; `--now` can request try-restart |
| `start UNIT` | Does not inherently enable | Request activation |
| `stop UNIT` | Does not inherently disable | Request deactivation |
| `--runtime` on supported file operations | Temporary changes under runtime configuration, not durable across reboot | Depends on operation and whether `--now` is requested |
| `--no-reload` on supported file operations | Make file-operation changes without automatic manager reload | Does not make the change live by itself |

Normal live enable/disable/reenable operations ordinarily reload manager configuration automatically after file changes. Offline `--root=...` file operations use the alternate directory directly rather than talking to the manager. With `--now`, the file operation and runtime request are distinct; failure of the later operation is not a guarantee that the first was undone. Always check both outcomes. `disable` can remove links created manually, not just the links made by the last `enable`; `Also=` can broaden removal. Re-enable is not a safe universal undo. Record and restore the original policy, not blindly the vendor defaults. Changing `[Install]` on disk and issuing `daemon-reload` does not regenerate previously created enablement links. Reconcile the link set separately under approval.

**Worked example 1 — state matrix (I):** Consider an installable foreground service with no automatic restart, no other trigger, no dependency failure and stable conditions. A single operation succeeds. Represent state as `(E,A)` where E = enabled, A = active.

| Starting state | `enable` | `disable` | `start` | `stop` |
|---|---|---|---|---|
| (0,0) | (1,0) | (0,0) | (0,1) | (0,0) |
| (0,1) | (1,1) | (0,1) | (0,1) | (0,0) |
| (1,0) | (1,0) | (0,0) | (1,1) | (1,0) |
| (1,1) | (1,1) | (0,1) | (1,1) | (1,0) |

Read the middle two rows carefully: an active-but-disabled service is not a contradiction; a service can be started manually or by dependencies. Enabled-but-inactive is also legitimate (manual stop, activation not yet occurred) or an incident (start failed). These are not service health indicators. The model deliberately excludes static units, aliases, runtime enablement, conditions, transient states, dependency-triggered changes and services that finish immediately. A socket, timer, path unit or another dependency can reactivate a disabled or stopped service. Do not disable unrelated triggering units to make an expected state pass. Diagnose and obtain separate authorization.

### 4.3 Unit-file states are richer than enabled/disabled

| `is-enabled` output | Meaning in the applicable implementation | Debian systemd 257 documented predicate status |
|---|---|---|
| `enabled` / `enabled-runtime` | Installation relationship exists, persistent or temporary | 0 |
| `disabled` | Install instructions exist but ordinary enablement absent | Nonzero |
| `static` | No ordinary enablement instructions; can still be activated by other units | 0 |
| `masked` / `masked-runtime` | Unit name resolves to a mask (typically `/dev/null`); future activation blocked while effective | Nonzero |
| `linked` / `linked-runtime` | File made available in search path via link, not necessarily enabled | Nonzero |
| `alias` | Name aliases another unit | 0 |
| `indirect` | Indirect installation relationship, e.g. `Also=` or other alias/instance condition | 0 |
| `generated` / `transient` | Dynamically generated or runtime-created definition, not ordinary persistent enablement | 0 |
| `not-found` | No unit file located (check diagnostic and scope) | 4 in documented table |
| `bad` | Invalid file or error; may appear in listing, `is-enabled` may report diagnostic instead | Nonzero |

Only `enabled`, `disabled` and `static` are tested offline here. The other rows are documented awareness. `mask` is stronger than disable and is deliberately not exercised; masking without stopping need not terminate an already running process. `preset` applies predefined policy; `preset-all` may affect many units and is prohibited. Never treat a nonzero return as always `disabled`, or zero as always `enabled`. For `is-enabled` and `is-active` with multiple operands, success can indicate at least one matching predicate rather than all units. Query one explicitly identified unit at a time. Inspect text, status and diagnostics together.

**Worked example 2 — installation-link accounting (I):** Suppose the only link is `old.target.wants/demo.service`. A reviewed change replaces `WantedBy=old.target` with `WantedBy=new.target`. Before reconciliation there is still one old link and zero new links. After approved re-enable, one old link is removed and one new link is created: total count remains 1, but meaning changes. A count-only check misses the migration. Compare exact link path and target, and preserve the original configuration. Section 9 performs this experiment against a private alternate root.

## 5. Restart and service-specific reload

### 5.1 Why restart matters

A running process can retain old executable mappings, old shared libraries, cached config, open descriptors, model weights, connections and in-flight requests after files on disk change. Restart requests stop followed by activation, allowing the new process to initialize with the currently loaded definition and runtime resources. This does not itself re-read an edited unit file on behalf of the manager, guarantee that every old resource is released, or ensure a new binary or model passes its tests. An explicit complete stop and start may be necessary for particular resource contracts (e.g. systemd's file-descriptor store); do not perform one automatically without reviewing impact. `restart` starts a stopped service as well. `try-restart` requests a restart only if running under applicable manager semantics. A manager may schedule related jobs based on dependencies. `Restart=` inside a unit is the automatic restart policy, not the operator command `systemctl restart`.

`reload UNIT` requests the service's own configuration refresh. The service must implement a reload contract, for example a suitable `ExecReload=` helper or supported `Type=notify-reload` protocol. Some services reload only subsets of their configuration, some may need a restart, and some don't support reload at all. Do not assume sending SIGHUP is safe or sufficient: without the appropriate handler the process may terminate; an asynchronous signal does not prove reload completion. A reload command that returns before the application has accepted new configuration needs independent confirmation. When supported, inspect `CanReload` and consult the particular application manual. `reload-or-restart` can restart unsupported services and may start inactive units, so it is not a no-disruption guarantee. `try-reload-or-restart` avoids starting an inactive service; its restart branch is still disruptive. No reload mechanism is fabricated for the bounded `sleep` fixture.

### 5.2 Selection table

| Approved intention | Appropriate action | Evidence still required |
|---|---|---|
| Change only future target activation | `enable` / `disable`, review dependencies | Actual policy link set, unit-file state, existing runtime state |
| Start a stopped test workload now | `start` | Correct unit, execution result, application readiness |
| Stop now, preserve future activation | `stop` | Process/cgroup state, no unexpected reactivation, workload drained |
| Replace running program generation | `restart` (or explicit stop/start if required) | New invocation/generation, startup result, health |
| Replace generation only if already running | `try-restart` | Correct runtime state before and after |
| Apply supported application configuration change | `reload` | New application config effective, no unexpected interruption |
| Change systemd unit source or drop-ins | `daemon-reload`, then assess required runtime operation | Loaded properties and existing runtime generation |
| Change `[Install]` policy | Review links and reconcile approved enablement | Exact old/new links, loaded graph, unchanged or separately approved runtime |

**Worked example 3 — restart time budget (I):** A test inference worker needs 3 s to drain, 8 s to launch and warm up, and 4 s to pass acceptance. Serial downtime if no alternate capacity handles traffic is modeled as 3 + 8 + 4 = 15 s. Real downtime depends on when traffic ceases/returns, whether draining overlaps startup, queueing, retries and network readiness. A systemctl start job may finish before an 8-second model warmup. Record real timestamps rather than treating 15 seconds as a benchmark.

## 6. Unit-file changes and `daemon-reload`

`daemon-reload` asks the selected manager to reload unit definitions, rerun generators and rebuild its dependency graph. This is a manager-wide configuration operation even when the learner cares about one service. It is not a service reload, and it does not inherently restart each running service or launch its new executable. Some configuration aspects can affect existing unit objects without a new process, and external events can independently change runtime; never promise every live property is unchanged. `daemon-reexec` is a separate manager reexecution operation and is out of scope. A manual file edit is not necessarily the same as `systemctl edit`, which normally reloads manager configuration after a successful edit unless applicable options suppress it. Use reviewed candidate bytes and version-appropriate procedures rather than assuming an editor's return implies publication.

```text
          before edit    after edit    after daemon-reload    after restart
on disk       G1              G2                 G2                 G2
loaded        G1              G1                 G2                 G2
process       G1              G1                 G1                 G2
```

**Worked example 4 — stale generation (I):** The diagram models a change to a startup executable/configuration that only takes effect on a new invocation, with no other events. On-disk generation 2, loaded generation 1, running generation 1 is evidence that the proposed startup definition has not reached the manager. After daemon-reload, loaded generation 2 and running generation 1 are expected; a restart (if approved) changes the process generation. The new invocation still needs readiness/functional tests. If `WantedBy=` changed, the diagram alone says nothing about installation-link reconciliation.

### 6.1 Independent observations and scope

Use the smallest relevant set of properties, with a single exact name. The commands below are V-only against the dedicated guest user manager (or R for an authorized named inspection). They are not executable against the offline root in §9.

```bash
# Dedicated guest account only; read-only inspection of the admitted test unit.
systemctl --user --no-pager status --lines=0 lab-example.service
systemctl --user show lab-example.service \
  -p LoadState -p ActiveState -p SubState -p UnitFileState \
  -p Result -p MainPID -p InvocationID -p NeedDaemonReload -p CanReload
systemctl --user cat lab-example.service
```

Do not generalize exact status exit codes across predicates or implementations; `status`, `is-active`, `is-enabled`, and `is-failed` are different checks. Capture a command's status immediately using an `if` branch when nonzero is expected (avoid losing it via `!` or a following pipeline). `status` may report a nonzero result for a valid inactive unit, and an error if manager access fails. Interpret output. `show` can succeed while the service is inactive or unhealthy; explicitly validate the required property values. `MainPID=0` may be valid for a retained oneshot. For this lesson's long-running guest test, a fresh `InvocationID` and new startup marker are better generation evidence than relying on different PID numbers alone (PIDs may be reused). If output includes a secret, do not share it.

### 6.2 Change review, validation and rollback

Before changing a unit, record the resolved scope, canonical source and drop-in paths, ownership/modes, expected dependency graph, relevant installation links, active state, baseline health and exact prior file bytes. Use Lesson 23 for review; distinguish `diff` status 1 (difference found) from status 2 (trouble). Offline validation with `systemd-analyze verify` examines the definition and may warn about executable paths, dependencies or directives; consult `--user`, `--man=no`, `--generators=no`, `--recursive-errors=yes` support as relevant. A successful parse is not a proof of runtime permissions, application config validity, service behavior or sandbox safety. Validate against the intended manager scope and review diagnostics, even with zero status. Never execute arbitrary candidate content to test syntax.

Admit changes only after authorization, rollback plan and independent baseline verification. Restore the exact saved bytes and metadata, reconcile the prior enablement relationship if it changed, reload the relevant manager, and decide whether a controlled restart is needed for the old runtime generation. Verify both policy and runtime plus application behavior after restoration. A stop or disable is not a rollback of configuration; re-enable does not restore custom links; a reboot is not a substitute for diagnosis. If restore fails or external state is incompatible, stop and escalate rather than retrying repeatedly. The offline exercise restores known candidate bytes and one known link relationship; it does not demonstrate real backup recoverability.

## 7. Engineering judgment and controlled maintenance

A production operation is a controlled transaction at the organizational level, but systemctl commands are not a multi-object atomic rollback system. The desired result must be expressed as separately observable acceptance conditions.

```text
approved change request -> stable baseline -> reviewed candidate and restore plan
   -> validate syntax / paths / dependencies / permissions
   -> stage policy changes only if required -> load reviewed unit configuration
   -> drain / restart OR documented reload (not both by habit)
   -> verify runtime generation + readiness + representative health + logs
   -> promote and observe OR stop rollout and recover under approved plan
```

**Worked example 5 — capacity (I):** Six identical inference workers provide 120 requests/s each under a validated workload. Peak demand is 400 requests/s, reserve is 80. Required available capacity = 480 requests/s. At least `ceil(480 / 120) = 4` hosts must be serving. Two may be removed only under the homogeneous, independent-capacity assumptions. If one additional host failure must be tolerated during maintenance, at most `6 - 4 - 1 = 1` host can be drained. These are simplified capacity calculations, not real throughput measurements. If even zero drained hosts cannot satisfy the reserve, the change is not admitted. Warmup, tail latency, accelerator memory, queueing, storage and dependency constraints may reduce safe batch size.

**Worked example 6 — health sample (I):** 200 representative synthetic requests yield two failures: `2 / 200 × 100 = 1%`. For an illustrative policy of at most 1% failures, the error-rate check passes exactly at the boundary. If the service is active but not ready, or uses the wrong runtime version, the overall acceptance still fails. Zero requests is insufficient evidence, not a zero-percent error rate. Real policies define minimum sample size and observation interval, not only a threshold.

**Worked example 7 — link and runtime rollback (I):** An operator records initial state `(enabled, active)`, definition G1 and link A. After a change to G2, new link B exists, the manager is loaded with G2, and a restart fails. Restoring file bytes G1 alone leaves link B and failed/new runtime state. An approved recovery must restore link A (remove B in the admitted scope), reload manager config G1, recover the intended active generation when compatible and re-test. If app data/schema changed irreversibly, a service-file rollback does not solve the compatibility problem. Escalate coordinated recovery rather than restoring blindly.

## 8. Troubleshooting, compatibility and common mistakes

| Symptom | Evidence to obtain | Engineering decision |
|---|---|---|
| Enabled but inactive | `UnitFileState`, `ActiveState`, `SubState`, `Result`, correct target or trigger and known logs | Decide whether stopped intentionally, not activated yet, completed, or failed; don't auto-start |
| Active but disabled | Exact runtime unit, activation relationships, triggering unit state | Distinguish manual or dependency activation from persistent enablement; do not assume compromised state |
| `is-enabled` returns zero but prints static | Install metadata, relationship and actual state text | No direct enablement inferred; inspect dependency activation |
| `is-enabled` returns nonzero | Output, diagnostic, manager/file scope and exact name | Distinguish disabled, masked, missing or operation failure |
| File edited but old manager properties | `cat` on-disk source vs `show` loaded props, `NeedDaemonReload` | Review candidate, reload intended manager only after admission |
| Manager loaded new definition but old invocation | Invocation ID, runtime evidence and app version | Restart only if required, under change plan |
| Reload unsupported | `CanReload`, service documentation | Do not substitute arbitrary signal or unapproved restart |
| Restart returns zero, application unavailable | Independent functional probe, readiness, resource and bounded log evidence | Stop promotion; diagnose and recover according to policy |
| Disable succeeds but later activation occurs | Inspect timer/socket/path/dependency relationships and user/global scope | Do not disable or mask unrelated units; evaluate intended trigger |
| Manager unavailable | `ps -p 1`, utility version, authorized scope/reachability check | Record blocker; use offline exercise instead of altering system initialization |
| Failed recovery | Prior bytes, links, runtime invocation and external-state compatibility | Preserve evidence; escalate rather than repeated forced recovery |

Distribution and environment differences: vendor unit paths, presets, supported command options, user-manager availability and journaling differ. WSL may support systemd in appropriately configured installations; containers may have other PID 1 implementations or no reachable manager. Systemd's presence is not authorization to change WSL settings, install an init system or start a nested manager. On systems using OpenRC, runit or another service manager, stop and use the corresponding curriculum/environment later. Use the offline exercise only with the actual systemd implementation that documents `--root`; a similarly named compatibility utility may implement different semantics. If a version produces different state or link diagnostics, record exact evidence and compare local documentation rather than weakening safeguards.

## 9. Guided practical — alternate-root enablement and state models

### 9.1 Purpose and predictions

This exercise creates a fresh private directory that contains a toy root tree, four unit files (one installable service, one static service and two inert targets), and two baseline files. The target files are **not** activated. Real systemctl file operations change only the private root. The absolute symlink text `/usr/lib/systemd/system/lesson28-demo.service` is meaningful in the alternate-root namespace of the file-operation tool. **Do not follow or open that link as an ordinary host path.** Use `readlink` and compare expected literal text; compare the direct vendor path inside the private root. This is not a bootable root, nor an instruction to chroot.

Before running the script, write predictions for the nine checkpoints. Which two outputs may both return zero? Does an edited `WantedBy` modify existing link names? Does `reenable` have to restart a service? Does restoring the original file automatically restore old link placement? What evidence proves no unexpected link remains? Note that the script's assertions reflect systemd 257 behavior for this constructed root, not every implementation.

**Admission:** ordinary Linux account, no effective/permitted capabilities, GNU utilities, actual systemd systemctl with documented offline `--root`, writable private home, at least 16 MiB free and 100 free inodes, system Python at `/usr/bin/python3`. Confirm the installed `systemctl --version` identifies systemd and inspect local documentation for alternate-root semantics before running. Run in Bash as one complete block, not disconnected snippets. Private root only; no concurrent modifications. A per-file output limit, per-operation timeout and model memory limit bound these tiny tests; these are not aggregate quotas or complete hostile-input isolation. No actual service starts, stops, reloads, restart, manager reloads or boot changes. If any step fails, stop, retain the recorded fixture path and identity, inspect its name/type inventory and remove only owned known objects after checking identity; do not rerun against the same directory. Do not run broad recursive deletion or follow unexpected links. If Python is unavailable, reason through the table on paper; do not edit the lab to skip assertions and claim the same result.

### 9.2 Complete guided Bash investigation (R/F)

```bash
(
set -euo pipefail
export LC_ALL=C
umask 077
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'ordinary account required'
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || fail 'nonzero or unknown capabilities'
for tool in systemctl stat sha256sum cmp diff mktemp chmod mkdir rmdir rm readlink find sort timeout df awk ps env cat; do command -v "$tool" >/dev/null || fail "missing $tool"; done
[[ -x /usr/bin/python3 ]] || fail 'system Python required for supplied model'
cd -P -- "$HOME"
[[ $(stat -c %u -- .) = "$(id -u)" && -w . && $PWD != / ]] || fail 'unapproved workspace'
read -r space < <(df -Pk -- . | awk 'END {print $4}')
read -r inodes < <(df -Pi -- . | awk 'END {print $4}')
[[ $space =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || fail 'unknown capacity'
(( space >= 16384 && inodes >= 100 )) || fail 'insufficient headroom'
ulimit -f 2048
lab=$(mktemp -d -- "$PWD/lesson28.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i' -- "$lab")
[[ -d $lab && ! -L $lab && $(stat -c %a -- "$lab") = 700 ]] || fail 'private root admission'
printf 'Fixture (retain if stopped): %s identity=%s\n' "$lab" "$identity"
root=$lab/root
vendor=$root/usr/lib/systemd/system
localunits=$root/etc/systemd/system
unit=lesson28-demo.service
old=$localunits/lesson28-old.target.wants/$unit
new=$localunits/lesson28-new.target.wants/$unit
mkdir -p -- "$vendor" "$localunits"
# The wrapper has a fixed private root, fresh environment and fixed command list.
offline() {
  [[ -d $lab && ! -L $lab && $(stat -c '%d:%i' -- "$lab") = "$identity" ]] || fail 'fixture identity changed'
  [[ $root == "$lab/root" && $root != / && -d $root && ! -L $root ]] || fail 'root not admitted'
  [[ $# = 2 ]] || fail 'unexpected operation'
  case "$1:$2" in
    is-enabled:lesson28-demo.service|is-enabled:lesson28-static.service|enable:lesson28-demo.service|disable:lesson28-demo.service|reenable:lesson28-demo.service) ;;
    *) fail 'operation not admitted' ;;
  esac
  timeout 10s env -i PATH=/usr/bin:/bin LC_ALL=C HOME="$lab" \
    systemctl --system --root="$root" --no-reload --no-pager "$@"
}
state() {
  local expected=$1 expected_rc=$2 name=$3 result rc
  if result=$(offline is-enabled "$name"); then rc=0; else rc=$?; fi
  printf '%s: %s (rc=%s)\n' "$name" "$result" "$rc"
  [[ $result = "$expected" && $rc = "$expected_rc" ]] || fail 'unexpected unit-file state'
}
version=$(env -i PATH=/usr/bin:/bin LC_ALL=C HOME="$lab" systemctl --version)
[[ $version == systemd\ * ]] || fail 'systemctl is not identified as systemd'
printf '%s\n' "${version%%$'\n'*}"; ps -p 1 -o comm=
printf 'PASS 1: admission and environment\n'

cat > "$lab/original" <<'UNIT'
[Unit]
Description=Lesson 28 private candidate
[Service]
Type=oneshot
ExecStart=/usr/bin/true
[Install]
WantedBy=lesson28-old.target
UNIT
cat > "$lab/revised" <<'UNIT'
[Unit]
Description=Lesson 28 private candidate
[Service]
Type=oneshot
ExecStart=/usr/bin/true
[Install]
WantedBy=lesson28-new.target
UNIT
cat "$lab/original" > "$vendor/$unit"
printf '[Unit]\nDescription=Lesson 28 old target\n' > "$vendor/lesson28-old.target"
printf '[Unit]\nDescription=Lesson 28 new target\n' > "$vendor/lesson28-new.target"
printf '[Service]\nType=oneshot\nExecStart=/usr/bin/true\n' > "$vendor/lesson28-static.service"
(cd "$lab"; sha256sum original revised > baseline.sha256)
state disabled 1 "$unit"
state static 0 lesson28-static.service
[[ ! -e $old && ! -L $old && ! -e $new && ! -L $new ]] || fail 'unexpected install link'
printf 'PASS 2: candidate creation and state distinction\n'

# stdout/stderr of link operations are captured for evidence, not discarded.
offline enable "$unit" > "$lab/enable.log" 2>&1
cat "$lab/enable.log"
state enabled 0 "$unit"
[[ -L $old && $(readlink -- "$old") = "/usr/lib/systemd/system/$unit" && ! -L $new ]] || fail 'unexpected enablement link'
cmp -s -- "$lab/original" "$vendor/$unit" || fail 'unit bytes changed by enable'
printf 'PASS 3: actual offline enable and link verification\n'

offline disable "$unit" > "$lab/disable.log" 2>&1
cat "$lab/disable.log"
state disabled 1 "$unit"
[[ ! -L $old && ! -e $old && ! -L $new ]] || fail 'disable left unexpected links'
cmp -s -- "$lab/original" "$vendor/$unit" || fail 'unit bytes changed by disable'
printf 'PASS 4: actual offline disable without deleting definition\n'

offline enable "$unit" > "$lab/enable.log" 2>&1
[[ -L $old && ! -L $new ]] || fail 'unexpected starting links'
if diff -u --label ORIGINAL --label REVISED -- "$lab/original" "$lab/revised" > "$lab/change.diff"; then fail 'expected difference'; else rc=$?; fi
[[ $rc = 1 ]] || fail 'comparison trouble'
cat "$lab/change.diff"
cat "$lab/revised" > "$vendor/$unit"
cmp -s -- "$lab/revised" "$vendor/$unit" || fail 'wrong candidate'
[[ -L $old && ! -L $new && ! -e $new ]] || fail 'editing unexpectedly changed install links'
printf 'PASS 5: unit edit distinct from install-link policy\n'

offline reenable "$unit" > "$lab/reenable.log" 2>&1
cat "$lab/reenable.log"
state enabled 0 "$unit"
[[ ! -L $old && ! -e $old && -L $new && $(readlink -- "$new") = "/usr/lib/systemd/system/$unit" ]] || fail 'wrong reenable link set'
cmp -s -- "$lab/revised" "$vendor/$unit" || fail 'wrong content'
printf 'PASS 6: actual offline reenable applies revised install policy\n'

# Restore BOTH the previous bytes and the original installation relationship.
cat "$lab/original" > "$vendor/$unit"
offline reenable "$unit" > "$lab/reenable.log" 2>&1
state enabled 0 "$unit"
[[ -L $old && $(readlink -- "$old") = "/usr/lib/systemd/system/$unit" && ! -L $new && ! -e $new ]] || fail 'rollback link mismatch'
cmp -s -- "$lab/original" "$vendor/$unit" || fail 'rollback bytes mismatch'
(cd "$lab"; sha256sum --strict -c baseline.sha256)
printf 'PASS 7: original definition and link set restored\n'

# Supplied educational model, not a systemd implementation or live observation.
(ulimit -v 262144; timeout 10s /usr/bin/python3 -I - <<'PY'
from itertools import product
from math import ceil

def require(ok, label):
    if not ok:
        raise SystemExit('model failure: ' + label)
# For an ordinary installable long-running service, successful independent
# operations, no other activation, no failures, no external events.
expected = {
    (0,0): ((1,0),(0,0),(0,1),(0,0)),
    (0,1): ((1,1),(0,1),(0,1),(0,0)),
    (1,0): ((1,0),(0,0),(1,1),(1,0)),
    (1,1): ((1,1),(0,1),(1,1),(1,0)),
}
for enabled, active in product((False, True), repeat=2):
    cases = {'enable': (True, active), 'disable': (False, active),
             'start': (enabled, True), 'stop': (enabled, False)}
    require(tuple(cases.values()) == expected[enabled, active], "truth table")
    for op, (e, a) in cases.items():
        require((a == active) if op in ('enable', 'disable') else (e == enabled), op)
        print(f'{int(enabled)}/{int(active)} {op} -> {int(e)}/{int(a)}')
# Generation and recovery examples: edits, manager reload, restart.
disk, loaded, running = 1, 1, 1
disk = 2
require((disk, loaded, running) == (2, 1, 1), 'edit')
loaded = disk
require((disk, loaded, running) == (2, 2, 1), 'daemon-reload')
running = loaded
require((disk, loaded, running) == (2, 2, 2), 'restart')
require(ceil((400+80)/120) == 4, 'minimum hosts')
require(6-4-1 == 1, 'extra failure reserve')
require(3+8+4 == 15, 'restart time')
require(2/200*100 == 1, 'error percentage')
print('16 state transitions; 3 generation states; 4 arithmetic checks')
PY
)
printf 'PASS 8: synthetic state, generation and engineering model\n'

# Remove only admitted private objects. If unexpected entries occur, stop;
# rmdir never recursively deletes. Check identity before cleanup.
offline disable "$unit" > "$lab/disable.log" 2>&1
state disabled 1 "$unit"
[[ ! -e $old && ! -L $old && ! -e $new && ! -L $new ]] || fail 'remaining link'
(cd "$lab"; sha256sum --strict -c baseline.sha256)
[[ $(stat -c '%d:%i' -- "$lab") = "$identity" && ! -L $lab ]] || fail 'cleanup identity'
for p in "$vendor/$unit" "$vendor/lesson28-old.target" "$vendor/lesson28-new.target" "$vendor/lesson28-static.service" "$lab/original" "$lab/revised" "$lab/baseline.sha256" "$lab/enable.log" "$lab/disable.log" "$lab/reenable.log" "$lab/change.diff"; do
  [[ -f $p && ! -L $p && $(stat -c %u -- "$p") = "$(id -u)" ]] || fail 'unexpected cleanup object'
done
rm -- "$vendor/$unit" "$vendor/lesson28-old.target" "$vendor/lesson28-new.target" "$vendor/lesson28-static.service" "$lab/original" "$lab/revised" "$lab/baseline.sha256" "$lab/enable.log" "$lab/disable.log" "$lab/reenable.log" "$lab/change.diff"
for p in "$localunits/lesson28-old.target.wants" "$localunits/lesson28-new.target.wants"; do
  if [[ -e $p || -L $p ]]; then [[ -d $p && ! -L $p ]] || fail 'unexpected directory'; rmdir -- "$p"; fi
done
rmdir -- "$vendor" "$root/usr/lib/systemd" "$root/usr/lib" "$root/usr" "$localunits" "$root/etc/systemd" "$root/etc" "$root" "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'cleanup incomplete'
printf 'PASS 9: final disabled state, baseline integrity and cleanup\n'
)
```

### 9.3 Expected results and interpretation

| Checkpoint | Expected observation (D/I; record your own E) |
|---|---|
| 1 | Ordinary UID; both capability fields zero; private workspace; report version and PID 1 without assuming manager reachability |
| 2 | Installable service: `disabled` status 1; static service: `static` status 0 in tested implementation |
| 3 | Old target `.wants/` link points to exact unit pathname text; enabled status 0; source unchanged |
| 4 | Old link removed, unit file still present, disabled status 1 |
| 5 | Unified diff shows only `WantedBy` change; link still points through old target relationship |
| 6 | Offline re-enable removes old link and creates new link; source matches revised candidate |
| 7 | Restore original file and re-enable, old link exists, new link absent; original/revised digests match |
| 8 | Sixteen synthetic Boolean transitions, three synthetic generation states and four arithmetic checks |
| 9 | Disabled again; no fixture remains; cleanup verified |

The local investigation deliberately uses the real `systemctl` unit-file API but not a live manager. `--no-reload` is explicit, and the wrapper admits only exact file operations against a private root. An `is-enabled` result in this context is actual unit-file state, not `ActiveState`. There is no `--now` or `daemon-reload` in the executable block. The Python output is a synthetic state transition model; it is not a systemd state-machine implementation. `systemctl` link operations are not a substitute for independent parser validation or safe runtime installation.

Record the actual version, identity admission, command status and exact expected/reported link text. A difference is a diagnostic event, not permission to try a host operation. For a platform where the alternate-root feature is absent, label the offline procedure blocked and complete a paper model; arrange a matching pre-provisioned VM later.

## 10. Supervised guest workflow and industry applications

### 10.1 Guest-only admission (V; not part of the offline block)

Complete Lesson 27, the relevant Lesson 47 unit-validation/install procedure and Lesson 38 recovery prerequisites first. Use only an explicitly approved disposable VM, a dedicated **non-root test account**, a functioning user manager and known guest recovery access. No valuable data, production traffic, secrets, listeners or external dependencies. Ensure the user manager has no other workloads requiring protection, since even user-scope daemon-reload affects all its definitions. Verify systemd version and manager reachability, confirm actual user-unit search paths, default target policy and existing enablement/global state. Never mutate an existing unit: verify `lab-example.service` is unused in every applicable search path (including drop-ins and global user config), and no same-name link, alias, triggering dependency or job exists. If not unused, stop; the instructor must provide a distinct fully reviewed fixture before continuing. Do not try to fix manager reachability with linger, privilege escalation or a new bus. Record guest snapshot/restore approval and preserve evidence independently. No reboot or actual login/boot test is required.

Candidate G1 (review and validate in a private candidate directory; confirm actual executable paths):

```ini
[Unit]
Description=Lesson 28 bounded user-service test

[Service]
Type=exec
ExecStart=/usr/bin/sleep 120
ExecStartPost=/usr/bin/echo LESSON28_GENERATION_1
TimeoutStartSec=5s
TimeoutStopSec=5s
RuntimeMaxSec=120s
Restart=no

[Install]
WantedBy=default.target
```

Candidate G2 is identical except `ExecStartPost=/usr/bin/echo LESSON28_GENERATION_2`. The command is a bounded marker, not a readiness probe. No `ExecReload` is specified. Validate both candidates using the intended guest scope as specified in Lesson 47 (e.g. `systemd-analyze --user --man=no --generators=no --recursive-errors=yes verify` where supported). Review all diagnostics; use exact names and separate candidate directories. Verify expected bytes/hash, ownership, mode, approved user unit destination and absence of preexisting paths. Install **only G1** in the verified dedicated account's unused user-unit location using the reviewed procedure from Lesson 47. The exact path can vary with XDG settings: do not guess or overwrite a discovered file. Maintain a ledger of the paths and file identities created. Do not use global operations. The commands in the following table are individual supervised steps, **not** a script to paste in a production shell. Stop if actual state diverges from the stated expected state. Do not increase runtime or bypass the time limit to force a result; if the service expires naturally during an investigation, stop and replan with the instructor. A valid result may require more than one admitted bounded run.

### 10.2 Eight supervised guest checkpoints

| Checkpoint | Approved steps and expected evidence |
|---|---|
| G1 — Admission and baseline | Validate both candidates, record diff and fingerprints; verify unused name and dedicated user manager, verify snapshot/restore procedure. Install approved G1 in unused path. Run `systemctl --user daemon-reload`; confirm loaded definition, `is-enabled` reports disabled, `is-active` inactive, exact source path and no running test process. |
| G2 — Enabled but inactive | Run `systemctl --user enable lab-example.service` without `--now`. Inspect actual `is-enabled` text/status, owned `default.target.wants` link, and `is-active`. Expect enabled and inactive assuming no other activations. If unexpected start occurs, do not continue; investigate admitted unit only. |
| G3 — Start and verify | `systemctl --user start lab-example.service`; capture `show` properties (including InvocationID, MainPID, Result), actual bounded current process and generation-1 marker; verify `/usr/bin/sleep` expected arguments. Functional scope is only this toy service. |
| G4 — Active but disabled | While the test process is still active, `systemctl --user disable lab-example.service`; verify link removed, disabled state, same active invocation (no other activation/termination). No `--now`. Stop if it has expired; do not mistake natural completion for disable effect. |
| G5 — Changed source vs loaded definition | Verify exact owned source identity and baseline backup; replace only approved G1 with validated G2, preserving metadata. Inspect `cat` and `show -p ExecStartPost -p NeedDaemonReload -p InvocationID`, record stale loaded property and current invocation if available; no new generation marker expected from the edit. If the manager reloaded independently, record divergence rather than inventing stale evidence. |
| G6 — Manager reload, then explicit restart | `systemctl --user daemon-reload`; inspect updated loaded property, original invocation and no fresh generation-2 marker from reload alone. Confirm `CanReload` (expected no for this fixture); do not call unsupported reload. With approved restart, `systemctl --user restart lab-example.service`; confirm fresh invocation, expected process and generation-2 marker, state still disabled. |
| G7 — Recover original definition | Stop the admitted service, verify state, restore saved G1 bytes and mode after identity checks, verify hash/diff, reload user manager, and if approved start once to verify a fresh G1 marker and expected invocation. Keep enablement disabled (original baseline). Stop after evidence; confirm no live owned workload remains. |
| G8 — Remove only owned artifacts | Confirm the unit is disabled, stopped and has no outstanding jobs or triggers. Remove only the exact created source after verifying identity and absence of user/global/vendor conflicts; remove only known empty created directories if appropriate. Reload user manager; inspect that the specific unit file is absent, not enabled, and not active. A manager may retain a runtime object temporarily; evaluate `LoadState`, source presence and state instead of asserting immediate disappearance from every listing. Verify no unexpected symlinks, jobs or fixture files remain. |

For log evidence, use bounded `journalctl --user-unit=lab-example.service -b -n 20 --no-pager` on the admitted guest, and correlate actual invocation ID and timestamp rather than merely finding a historical string. If journal access, persistence or attribution is missing, mark marker verification pending; do not dump other users' logs. Lesson 29 covers journal filters in depth. `systemctl --user show ... -p InvocationID` can help disambiguate consecutive starts. Preserve the generation and observation time before each change. All eight guest checkpoints require actual evidence; the offline results cannot substitute. This is a deliberate two-track lesson. There is no claim that the candidate was started or manager reloaded in the authoring environment.

### 10.3 Recovery and escalation in the guest

At any unexpected result (failed start, wrong invocation, missing marker, unintended activation, time limit, inaccessible manager or changed source identity), do not issue more mutation commands. Isolate only the admitted test workload under supervision; preserve status/diagnostics. If an owned process remains active, arrange supervised stop of that exact unit; do not use process-name-wide kills. Review baseline and restore the exact owned source and known links under the approved plan, reload manager only in the dedicated scope, verify intended state and no accidental activation. Do not overwrite preexisting units or remove files of unknown origin. If the manager is inaccessible or restoration cannot be verified, use the instructor-approved guest recovery route; an external snapshot can omit external resources and does not guarantee application consistency. Record failure and pending verification even if snapshot disposal is successful.

### 10.4 Four industry cases

| Situation | Apply lesson | Boundaries and trade-offs |
|---|---|---|
| AI inference worker release | Diff service configuration and model generation, validate, stage canary, restart only approved worker, verify new invocation and actual inference | Restart can discard loaded weights/cache and spike latency; do not promote based on `active` alone |
| Data ingestion batch service | Review whether automatic activation is desired; oneshot may finish inactive; pair schedule with later timer lesson | Enabling a service is not scheduling it periodically; enable the correct triggering unit under its own contract |
| Service configuration change | Determine if change is app config or unit config; use supported reload or manager reload then required runtime action | Reload may be asynchronous, partial, or unsupported; verify exact effective config |
| Incident recovery after faulty deployment | Preserve old file, link set, runtime generation and external data compatibility; restore only authorized scope | Policy rollback may be asymmetric; package or service rollback does not restore database state |

## 11. Independent practice — attempt before requesting solutions

Do not use a real unit or any broad command. Label written predictions I, observed offline output E and synthetic model S. No solutions to these independent tasks are provided here; guided examples are not assessment submissions.

1. Draw the four ordinary enabled/disabled × active/inactive combinations. For each, propose one legitimate history and a separate observation that could indicate an incident.
2. Given `WantedBy=workers.target`, explain the direction of the generated dependency. Contrast it with `Wants=workers.target` in `[Unit]` and an ordering directive.
3. Explain why an `is-enabled` result of `static` with status zero cannot be used as an enabled-service inventory count. Construct a policy that explicitly classifies the state text.
4. In a fresh private alternate root, create a new *inert* synthetic service with a different reviewed target name, following §9 safety. Predict exact link location and target; verify before and after offline enable/disable. Do not follow the link to the host. Obtain instructor review for fixture changes.
5. Analyze a fictional situation where a user disables a worker, yet it starts on the next user-manager activation. List the evidence needed to identify global user policy, timer or other dependency activation without changing them.
6. Given a proposed service with `Also=` referring to an unrelated component, write a go/no-go recommendation. Explain why enable or disable may have larger scope than the named argument.
7. Draw an on-disk/loaded/runtime generation table for a manual unit edit, manager reload and successful restart. Add one separate column for application config and explain why it might differ.
8. Compare `restart`, `try-restart`, `reload`, `reload-or-restart`, `daemon-reload` for five hypothetical objectives. Identify which can cause downtime or unintended activation of an inactive service.
9. A service claims to reload via an asynchronous signal. Design independent acceptance evidence for new configuration without sending a signal to a real process.
10. Eight homogeneous workers each deliver 90 requests/s, required peak demand plus reserve is 510 requests/s. Compute an admissible concurrent restart batch with and without one additional failure allowance, and state assumptions.
11. A restarted model worker reports active, the expected runtime version is present, but the acceptance probe has zero observed requests. Design a stop/pause criterion and evidence requirement.
12. Write a recovery plan for a unit-file and installation-target change that failed after startup; include bytes, metadata, link relationships, loaded definition, runtime and application data compatibility.
13. After prerequisite completion and guest authorization, reproduce the enabled-but-inactive and active-but-disabled cases using only `lab-example.service`. Submit actual statuses, before/after invocation evidence, verified G2 and restored G1 markers, and cleanup evidence. If no guest is available, label this item P, submit the predicted record only, and do not claim demonstrated live mastery.

## 12. Evidence, mastery and handoff

Use the following evidence record for each checkpoint, rather than copying the expected results as your own:

| Field | Learner entry |
|---|---|
| Environment and manager scope | |
| Authorization / fixture identity | |
| Unit name and exact admitted file path | |
| Before state and prediction | |
| Exact operation and captured status | |
| Output and diagnostics (sanitized) | |
| Link relationship and candidate-byte comparison | |
| Loaded/runtime generation evidence where applicable | |
| Readiness or functional acceptance where applicable | |
| Recovery/cleanup evidence and limitations | |
| Evidence label (D/I/S/E/P) | |

Suggested 20-point assessment: architecture and dependency direction (4); operation/state reasoning (4); offline evidence and status handling (4); safe guest scope and recovery plan (4); actual supervised guest lifecycle, marker verification and cleanup (4). Suggested threshold: 16/20 with every required safety gate satisfied and all mandatory practical checkpoints independently observed. If guest verification is pending, record only verified partial competency; a high theoretical score does not waive the live evidence gate. Unauthorized changes, false status interpretation, unsupported recovery claims, missing fixture cleanup or inability to explain what the operation changes require remediation before advancement. Author testing is not learner evidence. Attempt independent tasks before consulting answer material. Explain the four state combinations and the difference between restart, reload and daemon-reload without notes.

Continue with [Lesson 29 — journal investigation](29-journalctl-filtering-boot-unit-time-and-priority.md), [Lesson 30 — log retention](30-var-log-logs-logrotate-and-retention.md), and [Lesson 47 — custom units](47-custom-systemd-service-unit-configuration.md). Integrate the actual authorized service lifecycle in [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md) and the maintenance runbook in [Project 02](../Projects/02-local-service-operations-and-log-retention-runbook.md). Record evidence in [learning notes](../learning-notes.md), practice [recall and troubleshooting](../command-recall-and-troubleshooting-drills.md), and prepare for [mastery assessment](../mastery-assessment.md). Later lessons own [boot and safe maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) and [target/recovery procedures](../SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md); no reboot or host-policy changes are required to complete this offline learning track.
