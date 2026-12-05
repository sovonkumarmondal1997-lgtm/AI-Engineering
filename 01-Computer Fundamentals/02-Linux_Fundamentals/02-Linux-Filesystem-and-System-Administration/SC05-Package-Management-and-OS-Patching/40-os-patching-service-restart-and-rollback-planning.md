# Lesson 40 — OS Patching, Service Restart and Rollback Planning

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC05-Package-Management-and-OS-Patching/`  
**Scheduled file:** 27/70 · original lesson 40 · theory, practical investigation and maintenance planning  
**Suggested study time:** 3–4 hours, excluding separately supervised guest work.

## 1. Purpose and learning outcomes

Imagine an ML inference host whose security library needs an update. The package manager reports success, but its running model-serving process still has the older library loaded. Restarting the process may activate the fix but also evict the model from GPU memory. A new kernel package may be installed without the running kernel changing. Meanwhile a database outside the host may already contain a schema change that an older application cannot read. Simply typing an upgrade command does not solve these engineering problems.

OS patching is planned maintenance of the installed operating system and its software packages to correct security issues, defects, compatibility problems and other supported behavior. The desired outcome is an authorized, verified, supportable and recoverable system—not merely a larger version number.

After this lesson you should be able to:

- Distinguish security fixes, bug fixes, ordinary updates, major release upgrades and live kernel patching.
- Explain installed, running and externally observable state, including dependencies and old loaded code.
- Identify affected workloads and prepare a scoped change record with inventory, trusted advisories, capacity, compatibility and test evidence.
- Choose a maintenance window, restart or reboot strategy, and staged rollout policy.
- Explain why an installed fix, active unit, and healthy application are different facts.
- Prepare an independent backup, snapshot scope, restoration test and forward-fix alternative; explain limitations of downgrades and schema reversal.
- Inspect a cached package plan without applying it, interpret a hypothetical failure, and write a go/no-go patch memo.
- Collect redacted before/after evidence, including kernel/package versions, service status, application probes and bounded logs; stop when the evidence is incomplete.

This file closes the package-management subcategory. It integrates previous lessons without repeating their command catalogs; full service administration, logging, backup execution and boot recovery belong to subsequent files.

## 2. Prerequisites, progression and safety admission

| Prerequisite | Reuse in this lesson |
|---|---|
| Stage 0 storage, operating systems, processes, networking, security | Running code, persistent state, boot, network and trust boundaries |
| Stage 1 overview and Module 01 | Shell quoting, exit codes, command discovery, conditional execution |
| [Lesson 24 — Debian package management](24-apt-apt-cache-dpkg-and-debian-package-management.md) | Metadata vs upgrade, candidate selection, simulation and package lifecycle |
| [Lesson 25 — RPM and DNF](25-dnf-rpm-and-other-distribution-package-managers.md) | Distribution identity, RPM transaction, version semantics |
| [Lesson 26 — repository trust and pinning](26-package-repositories-signatures-updates-and-pinning.md) | Trusted publication, signatures, package selection and backports |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Explicit authorization, least privilege, console recovery |
| [Lesson 13 — filesystem capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Free space and inode constraints |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Persisted checkpoint vs readable bytes |
| [Lesson 22 — checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [Lesson 23 — comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Expected manifests, exact bytes, inventory and configuration diffs |
| [Lesson 27 — service units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [Lesson 28 — service lifecycle](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | Required before live patching: status, active vs enabled, restart/reload distinctions |
| [Lesson 29 — journal](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [Lesson 30 — log retention](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | Required before live patching: bounded evidence and retention |
| [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Required before live patching: verified recovery point and restore test |
| [Lesson 43 — boot and maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [Lesson 50 — recovery](../SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | Required before an approved reboot/recovery drill |

Lessons 27–30 and 38 are later in this development sequence. The narrow previews here permit planning now, not live administrative qualification. Do not treat reading this lesson as completion of those prerequisites. If using a dedicated test service, complete the relevant portion of Lesson 47 before the live exercise.

**Progression:** read §§3–8; predict each worked example without the command output; consult installed manuals (`man apt-get`, `man dpkg-query`, `man systemctl`, `man journalctl`, `man needrestart` where available); perform §9; write the guest plan in §10; attempt §§11–12 independently. Explain the mechanism without notes before claiming mastery.

**Evidence labels:** D = documented interface; I = illustrative values or templates; S = synthetic model/input; E = actual observation in the named environment; P = pending. A real package manager performing a simulation is E for the planning operation only, never for package installation. A model that prints PASS provides evidence about its model, not about a real service. Author tests do not establish learner mastery.

**Safety classes:** R = approved bounded observation; F = bounded synthetic exercise; V = explicitly authorized disposable VM only; H = excluded actions. Section 9 does not install, remove, upgrade, download or refresh packages, call the service manager, restart, reboot, edit configuration, change trust policy or create a backup. Do not patch your primary OS, valuable WSL distribution, production instance or shared server for this lesson. Do not configure unattended upgrades for the exercise. Do not stop unrelated workloads or disable signature checks, SELinux, AppArmor or firewalls to make an update succeed.

**Admission for §9:** trusted local Debian/Ubuntu learning environment, normal user, zero effective and permitted capabilities, Bash, coreutils, APT/dpkg and system Python 3. Use only approved, sanitized local package metadata and configuration. No concurrent package administration; no confidential machine names, URLs or logs in submitted evidence. If source metadata may be private, inspect locally and redact the output before sharing. APT simulation is not a sandbox; it normally disables locks, so its result is a point-in-time preliminary plan. A non-root view may lack administrative configuration. Do not run commands under inherited untrusted configuration. Missing tool or unsupported distribution: perform the mathematical examples on paper; leave execution gates pending; do not install tools or escalate for this fallback.

## 3. What changes during OS patching?

### 3.1 Types of maintenance

| Change class | Purpose | Typical impact to investigate |
|---|---|---|
| Security patch | Correct a vulnerability or reduce exposure | Affected versions, exploitability, required runtime activation |
| Bug fix | Correct faulty behavior | Regression of dependent applications, new failure handling |
| Ordinary package update | Supported feature, maintenance or compatibility change | Dependencies, API/ABI, config defaults, data format |
| Kernel or boot component update | Correct privileged OS behavior or hardware support | Bootability, modules, initramfs, boot selection, possible reboot |
| Major distribution release upgrade | Move the OS to a different supported release | Broad migrations, release-specific tooling, support lifecycle and lengthy testing |
| Live kernel patch | Apply an eligible patch to a running kernel through a supported mechanism | Coverage restrictions, running kernel support and later reboot requirements |

A patch may be supplied as a complete replacement package rather than a small binary difference. Stable distributions often backport fixes into an older upstream version. Compare the exact distribution package version against the vendor advisory for that release, not only the upstream version or a scanner's simplistic version string. Do not assume that the newest upstream release is required, or that an old-looking version is vulnerable. Conversely, unsupported/end-of-life software cannot be declared safe just because there are no candidates in a stale repository.

### 3.2 The installed/running/healthy distinction

```text
 trusted repository -> approved transaction -> packages on disk / package DB
                                                   |
                                      executable or library loaded at startup
                                                   |
                                running process (may still use old mapped code)
                                                   |
                             service manager state / application readiness
                                                   |
                            external probe + functional correctness + telemetry
```

When a package is upgraded, it may replace an executable or shared library. Existing processes can retain mappings to the previous file object; a fresh process may load the replacement. Exact behavior depends on the program, loader, packaging and replacement mechanism. A process can also load modules later. Never infer every loaded dependency from the version recorded in the package DB. A reload may refresh configuration without loading all replacement code. A service restart can load current dependencies but does not activate a different kernel.

The kernel is the running OS core. Installing a new kernel places files and boot artifacts on disk. `uname -r` reports the running kernel release, not a catalog of installed kernel packages. The kernel to be booted depends on bootloader selection, modules, signed boot policy and provider support. An ordinary reboot into the correct new kernel is generally required to activate that new kernel; supported live patching can mitigate specific defects without replacing the running kernel release, not substitute for all kernel upgrades. On containers and WSL, the reported kernel may belong to the host or shared VM, not to a package inside the image. Package manager success alone does not prove boot success.

```text
                 before          after package transaction     after activation
 disk kernel        K1                     K2                        K2
 running kernel     K1                     K1                        K2 (approved boot)
 disk library       L1                     L2                        L2
 loaded library     L1                     L1 (possible)             L2 (approved restart)
 workload health   known                 unknown                    independently tested
```

I: labels K1/K2 and L1/L2 are conceptual generations, not actual package names or a guarantee of a particular upgrade's side effects. Some packages restart services automatically via scripts/hooks; others require a separate operation. Discover the configured policy before the transaction. Account for restarts that may already occur during the transaction; do not assume the review happens only after installation.

### 3.3 Dependencies and compatibility

Package requirements can include exact/interval versions, virtual capabilities, architecture and conflicting packages. The resolver can propose other installs, upgrades or removals. It does not know whether your model's custom GPU operator, application protocol or data migration will work. Compatibility includes API (source/interface contract), ABI (binary calling/layout contract), runtime, kernel modules, firmware, drivers and security policy. A Python wheel, locally compiled extension or container image can be outside OS package-manager knowledge. Inventory them separately.

On GPU nodes, confirm driver and kernel-module compatibility, kernel headers or provider-managed modules where applicable, GPU runtime compatibility and model warm-up time. A node may boot and return a healthy service status yet fail its actual GPU inference request. Do not substitute a generic CPU probe for a GPU test. Avoid upgrading a driver from an unrelated repository to resolve an ABI failure. Use the approved distribution and accelerator compatibility matrix for the specific installed releases.

## 4. Impact assessment and pre-change evidence

### 4.1 From advisory to change record

Patch management is recurring preventive maintenance, not indiscriminate installation. Determine which systems are supported, who owns them, which exposed capabilities are affected, which fix is approved and the deadline. For security fixes assess actual exposure, known exploitation, vulnerability severity, reachability, privileges, asset criticality, compensating controls and vendor guidance. Severity alone does not settle business priority. If the deadline is urgent but admission fails, isolate or restrict exposure through an approved incident procedure, notify owners, and establish a time-bound exception. Do not silently postpone indefinitely.

| Required baseline | Why it matters | Evidence to record |
|---|---|---|
| Change identity, owner, approver and environment | Prevents accidental host/fleet targeting | Ticket, asset alias, role, distro, release, architecture |
| Security relevance and trusted origin | Avoids treating a candidate as an authorized fix | Advisory ID, exact affected and fixed package versions, source and freshness |
| Installed packages and planned candidates | Reveals dependency and configuration scope | Approved version manifest, holds/pins, resolver plan and timestamp |
| Running kernel and affected services | Distinguishes persistent and runtime state | `uname -r`, per-unit state and relevant loaded-code indicators |
| Configuration and workload baseline | Identifies behavior or config changes | Sanitized diffs, dependency health, readiness and functional test |
| Disk space, inodes and memory headroom | Avoids mid-unpack failures and boot-partition exhaustion | `df` for relevant mounts, approved peak budget, memory plan |
| Backup, snapshot, restore and external state | Avoids irreversible or incompatible reversal | Backup ID, recovery point, scope, tested restore time, schema compatibility |
| Maintenance and availability | Controls disruptions and escalation | Time zone, start/end, drain plan, canary, communication and abort time |

Use stable UTC timestamps in tickets when multiple teams are involved; retain local maintenance time and zone explicitly. Use monotonic elapsed time for durations where supported. No real host identifiers or sensitive outputs are required in this lesson.

### 4.2 Inspection command reference (R, not mutations)

| Interface | Purpose | Important limit |
|---|---|---|
| `cat /etc/os-release` | Distribution/release identity | Use only trusted file; do not blindly source arbitrary content |
| `uname -r` | Running kernel release | Not installed package version |
| `dpkg-query -W bash` | Example installed package record | Replace with approved package for target investigation; status matters |
| `apt-cache policy bash` | Installed/candidate and local policy | Cached, not proof of freshness or security |
| `apt-get -s --no-download upgrade` | Preliminary APT upgrade simulation | No package transaction; lock disabled, non-root view limited |
| `rpm -q PACKAGE` | RPM installed query | On supported RPM system only; placeholder |
| `dnf -C check-update` | DNF4 cached update query | 100 indicates updates; cache may be stale; inspect diagnostics |
| `dnf5 -C check-upgrade` | DNF5 cached update query | Check installed version/aliases and documented exit codes |
| `df -h / /boot /var` | Space at path's containing filesystem | Duplicate entries may be same mount; path must exist; inspect `/boot/efi` where applicable |
| `df -i / /boot /var` | Inode headroom | Not all filesystems report conventional inode limits |
| `findmnt --target /boot` | Identify containing filesystem | Not necessarily a distinct boot mount |
| `ps -p 1 -o comm=` | Initial process identity in current namespace | Not proof the service bus is reachable |

On Debian-family systems, `apt update` refreshes metadata; `apt-get upgrade` upgrades currently installed packages without installing new packages or removing existing ones by default; `--with-new-pkgs` permits additional packages, not removals. `apt upgrade` may add dependencies; full/dist-upgrade may remove packages to resolve constraints. These are different scopes and must not be substituted blindly. No real update command belongs in §9. DNF discovery may refresh metadata unless cache-only behavior is requested and supported; even cache-only queries can have ancillary effects. Package operations differ by release. Read locally installed documentation, not a command copied from another distro.

Inspect planned changes, held-back packages and errors. Status 0 is not a commitment to install or a declaration of full security; a failed or incomplete plan is inconclusive. Review signatures, source freshness and candidate changes through Lesson 26. Do not bypass constraints by forcing versions, disabling trust checks, deleting locks or using low-level install commands. If another administrator or unattended update is running, postpone or coordinate through the responsible owner; never kill it to get access.

## 5. Restart, reload and reboot planning

### 5.1 Identify affected processes and services

Map updated packages to running consumers and dependencies. For an approved guest, use package file inventory (`dpkg-query -L PACKAGE` or `rpm -ql PACKAGE`), service manager unit properties, package-specific advisories, supported stale-process tools and workload owners. A package file inventory alone cannot discover every consumer, and a unit dependency graph is not the complete application dependency graph. Consider interpreters, workers, sockets, sidecars, scheduled jobs, sessions and external systems. Full system-wide stale-code detection may require privileges; no escalation just to satisfy a lesson. `/proc/PID/maps` can provide mapping information for an authorized process but contains paths, may be restricted, and is not sufficient proof of vulnerability. Do not scan arbitrary users' process memory or paths.

| Operation or indicator (D) | Meaning | Limitation |
|---|---|---|
| `systemctl status UNIT --no-pager` | Human snapshot of service state and recent logs | May reveal sensitive output; active does not mean healthy |
| `systemctl is-active UNIT` | Single-unit activity query | Nonzero requires interpretation; multiple-unit query can succeed if any active |
| `systemctl show UNIT -p ActiveState -p SubState -p MainPID` | Selected runtime properties | Manager and unit must exist; PID may change or be absent |
| `systemctl reload UNIT` | Request service-specific reload | Only if supported; not guaranteed to reload executable/library code |
| `systemctl daemon-reload` | Re-read unit files/generators and manager dependency configuration | Does not itself restart affected services |
| `systemctl restart UNIT` | Stop/start lifecycle through systemd | May start an inactive unit; service-specific semantics and FD store behavior matter |
| `needrestart -r l` | List-only mode on supporting Debian-family installations | Coverage depends on permissions and config; inspect installed help; no automatic mode in exercise |
| `needrestart -k` | Check for obsolete kernel on supporting version | Not a complete policy decision; inspect local options |
| `dnf needs-restarting -r` | DNF4 plugin reboot hint | 1 means reboot recommended, 0 no recommendation under its check; distinguish actual errors |
| `dnf5 needs-restarting` | DNF5 plugin reboot hint | Verify version availability; `--services` has its own scope/status |
| `/run/reboot-required` | Indicator used on some Ubuntu-family systems | Not universal; absence does not prove no reboot needed |

`UNIT`, `PACKAGE` are placeholders, not paste-ready operands. Query only a named, authorized guest unit. A service restart, daemon reload or reboot is V, never a guided sandbox command. `needrestart` may also have automatically configured behavior in packaging hooks; invoking list-only in an approved guest is not a guarantee of complete coverage. Red Hat, Fedora and Ubuntu releases vary. Learn detailed systemd behavior in Lessons 27–30. If the guest does not run systemd or no bus is available, use provider-approved alternatives or leave runtime gates pending.

### 5.2 Decision table

| Observed condition | Required investigation / candidate action |
|---|---|
| Config-only change, documented reload support | Validate config; approved reload; verify resulting behavior |
| Replaced executable/library still loaded | Drain workload; approved restart/re-exec or other vendor-supported activation; verify |
| Unit file changed | Approved daemon-reload followed by lifecycle operation only if necessary; confirm manager view |
| New kernel installed, running kernel older | Verify boot path, modules and vendor guidance; schedule approved reboot or documented mitigation |
| No reliable stale-code/reboot evidence | Hold activation decision, consult vendor/service owner; absence of hint is not proof |
| Restart would interrupt jobs or lose data | Drain, commit/checkpoint, test restore, coordinate availability before proceeding |
| Automatic package hooks may restart services | Include these side effects in plan before any transaction; do not disable security controls |

An active oneshot unit or a successfully completed inactive oneshot can be appropriate depending on its unit definition. For a long-running inference server, require readiness and functional inference results, not just systemd state. If service readiness is asynchronous, wait according to an approved bounded readiness policy (deadline, retry rate, failure condition), not unlimited restart loops.

### 5.3 Boot/reboot boundaries

Before rebooting a guest, verify an authenticated out-of-band console, boot disk capacity, target kernel, bootloader configuration under provider procedures, compatible initramfs/module signatures, recovery media or supported previous boot option, network/SSH access plan, and independent backup. Reboot only after owners approve interruption and workload data is safe. Reconnect and verify the new boot identity and `uname -r`, expected mounts and application dependencies. A previous boot can restore access but may reintroduce the security issue; treat as time-limited authorized recovery. Do not change the primary bootloader or reboot the host as a training shortcut.

## 6. Recoverability before mutation

### 6.1 Backup vs snapshot vs rollback

A backup is an independent recoverable representation of required data and configuration, with an expected recovery point and test. A snapshot captures a storage or VM state according to the provider's documented semantics; its consistency may be crash-level or application-level, it may rely on underlying storage, and it may omit external volumes, remote databases, object stores, secret managers, model registry state or cloud resources. Some providers offer independent durable snapshots, but you must verify the actual scope and failure domain. A snapshot is not automatically a full operational backup. Quiesce or use the application/provider-supported consistency mechanism; establish multi-volume and external-state coordination. Restoring a snapshot can erase writes after the capture time, revert credentials and policies, or fork a cluster identity. Do not restore a clone into a live network with the original identity without an isolation/identity plan.

```text
 before patch: host root [OS1 app1 config1]   remote DB [schema1 data@T0]
                  | capture S1                         | independent backup + restore test
 after patch:  host root [OS2 app2 config2]   remote DB [schema2 data@T1]
                  | restore S1 (host only)
               host root [OS1 app1 config1]   remote DB [schema2 data@T1]  <-- NOT reverted
                  | possible incompatibility / loss / double processing
                  +--> isolate, assess, coordinated recovery or forward fix
```

Before touching packages, document the asset list, package/configuration state, app/data volumes, storage paths, required secrets *references* (not values), external dependencies and recovery sequence. Verify backup availability, content integrity, restore access, target capacity and application consistency. Perform a restore to an isolated test target; check bytes, inventory, permissions and a functional read/test. A file copy and hash alone do not demonstrate complete independent restoration. Lesson 38 owns detailed backup/restore exercises; do not substitute a snapshot ID for that prerequisite.

RPO (recovery point objective) is the maximum acceptable data-loss window expressed in time. RTO (recovery time objective) is the target maximum time to restore required operation after disruption. A tested recovery point's age and a measured recovery duration must satisfy those objectives; an old verified backup can still violate RPO, and a large fast snapshot may still take too long to restore. Define start/end conditions and external reconciliation requirements, not just disk restore completion.

### 6.2 Rollback choices and stop conditions

| Option | When it may be suitable | Risk / prerequisite |
|---|---|---|
| Stop before mutation | Plan, trust, approval, capacity, readiness or recovery gate fails | No changes is often the correct result; urgent exposure may need separate mitigation |
| Restore known-good image/snapshot | Verified covered state and compatibility with external dependencies | Test restore, isolate, reconcile data/identity, explicit authorization |
| Application generation switch | Compatible parallel deploy and immutable known-good artifact | Verify old generation is available, secrets/config and schema compatibility |
| Supported package downgrade | Exact older trusted version available, vendor supports reversal | Dependency/config/scripts/data may not reverse; security fix may be lost |
| Forward fix | Reversal unsafe, tested corrective version/configuration available | Owner-approved tested plan, containment and remaining time budget |
| Coordinated independent restore | External state changed and cannot be safely reconciled by host reversal alone | Data owners, consistency point, data-loss approval, validated restore and reconciliation |

APT may choose a downgrade based on policy or explicit request; the ability to select a version is not a guarantee that installing it is supported or reversible. DNF history undo/rollback attempts package transaction reversal where possible. RHEL documentation does not support downgrading system packages via those operations, and unavailable historical packages may prevent reversal. Neither history nor a package database copy is an OS backup. Maintainer scripts, triggers, generated files, DB migrations and external requests are not automatically undone. Avoid blind history undo, purge, forced reinstall or restoration of a package-status file as a recovery strategy.

If a patch fails halfway, preserve sanitized diagnostics, stop rollout, keep workload isolated where appropriate, record actual state and escalate to the change owner. A supported recovery may involve completing or repairing a transaction rather than downgrading; never run generic repair commands against a valuable host without diagnosis. If rollback is not safe or time exceeds budget, declare the incident and activate the coordinated recovery plan. Do not promote an unverified node simply to meet the maintenance deadline.

## 7. Engineering calculations and maintenance trade-offs

The following numbers are hypothetical, not benchmarks. Predict the results before reading the checks. Keep units consistent. Capacity is not solely CPU: GPU memory, model readiness, network, queueing, storage and tenant isolation may bind before nominal throughput.

### Worked example 1 — remaining service capacity

Six identical hosts each sustain an assumed 120 requests/s under the target latency in a prior accepted test. Expected peak demand is 400 requests/s and reserve is 80 requests/s. Required capacity = 480 requests/s. Minimum available host count = ceil(480 / 120) = 4. Maximum concurrent patch batch = 6 − 4 = 2. With two hosts drained, capacity is 4 × 120 = 480; with three drained, capacity is 360, insufficient. This assumes identical independent hosts and steady demand, no additional failures, and successful traffic redistribution. A model node warming up is not yet available.

### Worked example 2 — extra failure reserve

If policy requires surviving one unexpected host failure *in addition* to the capacity reserve, require one more healthy host before draining: batch ≤ 6 − 4 − 1 = 1. With a two-host batch and another failure, capacity is 360 requests/s. A reserve must be defined precisely, not double-counted or mistaken for a separate fault tolerance guarantee. If even one host cannot be drained while meeting the constraints, provision validated capacity or schedule an approved interruption.

### Worked example 3 — rollout time

Under a simplified serial batch schedule of two hosts per batch, each batch takes 18 minutes including drain, update, restart and observation, with a separate 10-minute coordination allowance: ceil(6 / 2) × 18 + 10 = 64 minutes. This is not a guaranteed completion time; a separate canary soak, queueing, unexpected download and rollback reserve can extend it. For a one-host batch, the corresponding arithmetic is 118 minutes. Do not increase concurrency simply to fit a deadline if it violates capacity policy.

### Worked example 4 — protected rollback window

Illustrative change: precheck 8 min, application 18 min, verification 12 min, recovery contingency 7 min, coordination margin 10 min. Budget = 55 min. This small example models a previously measured 7-minute recovery contingency; actual restore may take much longer. With a 60-minute window, only 5 minutes remain unallocated. If recovery really requires 25 minutes instead of 7, budget rises to 73 minutes and the original plan fails. Reserve the recovery interval before starting a new stage; decide an abort deadline against remaining time, not just elapsed time.

### Worked example 5 — service error rate and latency gates

Baseline 1 failed request among 200 = 0.5%. Canary 4 failures among 200 = 2%. A sample policy accepts at most 1% failures and p95 latency at most 250 ms, with readiness, exact target version and log gates all true. A canary with 2% errors fails even if it is active and p95 = 220 ms. 2 failures in 200 = 1%, exactly at the example limit; a p95 of 250 ms is also at the limit. No requests means no useful error-rate denominator and no passing evidence. Real policies should specify measurement window, minimum sample size, workload representative of production, error classes and confidence; p95 of percentiles cannot generally be averaged across hosts.

### Worked example 6 — recovery objective

Assume an independently verified recovery point at minute 30, disruption at minute 40. If no newer verified point exists, modeled data-loss time = 10 minutes, ignoring external reconciliation and actual committed-write patterns. A declared RPO of 5 minutes is violated. Suppose restore takes 12 min, dependency and data reconciliation 8 min, and health verification 5 min serially. Total recovery time = 25 min. An RTO of 20 minutes is missed. This estimate is distinct from the worked example 4 assumed contingency; do not reuse a shorter estimate from another system. Real restore time must be measured from the declared interruption through service acceptance.

### Worked example 7 — risk window and verification coverage

If a fleet has 48 target workers and 42 are patched *and* have independent runtime/functional evidence, verified coverage = 42 / 48 = 87.5%; 6 remain unverified (12.5%). Merely installed packages on those six do not close the incident. Track deadlines and exceptions per asset, support policy and vulnerability, and consider how long each exposed node remains vulnerable. Faster rollout may reduce exposure but increase outage risk. Slower rollout may preserve availability but prolong exposure. Use canaries and time-bound exceptions, not permanent unreviewed pins.

## 8. Operational workflow and verification

### 8.1 A staged change protocol

```text
 identify & assess -> trusted advisory -> baseline -> recovery tested
          |                             missing prerequisite -> HOLD
          v
      authorize plan + capacity + window
          |
     choose canary, drain safely, preserve data
          |
     refresh/plan in approved guest, review exact transaction AGAIN
          |       unexpected removals / trust issue / changed scope -> STOP
          v
     apply approved update in guest -> activate affected runtime if required
          |
     verify package state, runtime, workload, logs, external state
          |                                 |
          PASS (bounded soak)                FAIL / unknown / timeout
          |                                 |
     return to traffic, next batch      stop rollout, isolate, recover/escalate
          |                                 |
     fleet verification, close ticket   independently verify recovery before return
```

Before each batch repeat capacity, health, plan and time-budget checks; canary success is not fleet-wide proof. Use a representative workload, controlled synthetic traffic and an explicitly bounded observation period. Do not compare a quiet canary with a loaded baseline. Monitor dependencies (database, queue, storage, network, auth) separately. Inference warm-up can make initially measured latency misleading; readiness should reflect actual model availability. Avoid uploading sensitive prompts, outputs or secrets to the change ticket.

### 8.2 Post-update evidence matrix

| Gate | Expected evidence | Reject/hold if |
|---|---|---|
| Package transaction | Exact intended package version/state and transaction record | Unexpected removals, unconfigured packages, unresolved dependencies |
| Repository/advisory | Trusted expected fixed version for correct release | Stale, wrong source or unknown fix |
| Running kernel | Expected release or approved documented live-patch state | Incorrect boot target, unexpected host/container scope |
| Service lifecycle | Per-unit manager state, restart evidence, correct active/oneshot expectations | Failed or unknown state, stale runtime, repeated restarts |
| Functional | Known input -> expected result, dependency access, readiness | Wrong output, timeout, unavailable GPU/model/data |
| Performance | Baseline-comparable sample, error rate and latency within policy | Missing sample, regressions, resource exhaustion |
| Logs | Bounded unit/time/boot records and relevant failure markers | New critical failures or insufficient visibility; absence alone not success |
| Recovery | Known-good state/backup retained, authorized reconciliation | No recoverable state, unacceptable data loss |

For an approved systemd guest only, `journalctl -u UNIT -b -n 30 --no-pager` queries bounded current-boot records; `--since` can narrow to the approved change time; `journalctl -b -1` addresses the previous boot where retained and accessible. Use the appropriate user-unit selector if relevant. Redact tokens, personal data, secrets and internal URLs. Missing records can mean log access/retention limits, not no errors. Do not vacuum or alter the logs. Package-manager logs and journal timestamps are complementary, not a complete audit trail. Record exit status and actual output; check data freshness and time alignment.

### 8.3 Common failure paths

| Symptom | Likely investigation | Safe decision |
|---|---|---|
| No cached updates | Repository freshness, support status, holds, advisory | Do not claim fully patched; plan authorized refresh |
| Package transaction would remove an unexpected component | Dependency conflict, pin, mixed release, solver plan | Reject plan and review with owner |
| Package installed but vulnerable runtime remains | Stale mapping, worker generation, new kernel not booted | Plan service-specific activation; verify |
| Service active but inference fails | GPU, model load, configuration, dependency protocol | Halt rollout and isolate canary |
| `/boot` or root capacity low | Mount-specific capacity, inode usage, package cache, boot artifacts | Do not delete kernels/files blindly; approved remediation |
| APT/dpkg error or partial state | Error output, locks, package status, authorized transaction history | Stop; no forced configuration or lock deletion |
| Guest reboot fails | Console, boot selection, kernel modules, root mount | Approved recovery procedure; verify prior boot and risk |
| Snapshot restore conflicts with external schema | Data owner and compatibility/reconciliation | Do not restore blindly; coordinate or forward-fix |

## 9. Guided bounded practical investigation (R/F)

This is one complete Bash block for a trusted non-root Debian-family learning environment. It makes bounded local metadata queries and an APT simulation, then runs a supplied Python decision model. No Python programming prerequisite is needed to run it; read its conditions and predict results first. It uses a fixed command path, locale, and clears common inherited overrides; these are safeguards, not complete environment isolation. Only run in the admitted environment described in §2. Do not pipe an unreviewed script from a URL, or add `sudo`. `timeout` bounds the selected operations, and the memory limit bounds the Python process only. Actual APT local metadata is not changed by an intended simulation; the before/after SHA-256 compares the package-status bytes, not all filesystem state. No syscall audit or isolation claim is implied. The exercise reads no service logs or secret files. If `apt-cache policy` reveals sensitive source URLs, do not include those lines in submitted evidence. If an unexpected error occurs, stop and record the condition; do not retry with elevated privileges or initiate any real patch. The model is memory-only and creates no exercise files.

```bash
(
set -euo pipefail
export LC_ALL=C PATH=/usr/sbin:/usr/bin:/sbin:/bin
unset APT_CONFIG DPKG_ROOT DPKG_ADMINDIR DPKG_COLORS PYTHONPATH PYTHONHOME
[[ $(id -u) -ne 0 ]] || { echo 'STOP: root identity'; exit 1; }
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
for cmd in uname dpkg-query apt-get apt-cache sha256sum df ps timeout awk; do command -v "$cmd" >/dev/null; done
[[ -x /usr/bin/python3 && -r /var/lib/dpkg/status ]]
[[ -f /etc/os-release && -r /etc/os-release ]]
grep -E '^(ID|VERSION_ID)=' /etc/os-release
# This runnable branch requires a Debian/Ubuntu guest or admitted learning environment.
grep -Eq '^ID=("?(debian|ubuntu)"?)$' /etc/os-release
baseline=$(sha256sum /var/lib/dpkg/status)
printf 'C1 PASS: non-root admission\n'
# C2: record actual installed and running state, not a security assertion.
uname -r
dpkg-query -W -f='${Package}\t${Version}\t${Architecture}\t${Status}\n' bash
ps -p 1 -o comm=
df -Pk "$HOME"
df -Pi "$HOME"
for cmd in systemctl journalctl needrestart rpm dnf dnf5; do
 if command -v "$cmd" >/dev/null; then printf '%s: available\n' "$cmd"; else printf '%s: unavailable\n' "$cmd"; fi
done
printf 'C2 PASS: inventory\n'
# C3: cache-only planning; approved configuration and no concurrent package changes required.
cacheopts=(-o 'Dir::Cache::pkgcache=' -o 'Dir::Cache::srcpkgcache=')
timeout 20 apt-cache "${cacheopts[@]}" policy bash
# A nonzero exit must stop the exercise, not be interpreted as no updates.
timeout 20 apt-get -s --no-download "${cacheopts[@]}" upgrade
[[ $(sha256sum /var/lib/dpkg/status) == "$baseline" ]]
printf 'C3 PASS: cached upgrade simulation; status bytes unchanged\n'
# C4-C8: supplied model, no system calls for patching, no files written.
# A memory-only model, not an actual scheduler, service, health probe or backup.
(ulimit -v 262144; timeout 10 /usr/bin/python3 -I - <<'PY'
from itertools import product
from fractions import Fraction
from math import ceil

def require(ok, message):
    if not ok:
        raise SystemExit('FAIL: ' + message)

# C4: runtime versions may lag installed versions. Labels are synthetic.
state = {'disk_kernel': 'K1', 'running_kernel': 'K1',
         'disk_library': 'L1', 'loaded_library': 'L1'}
state.update(disk_kernel='K2', disk_library='L2')
require(state['disk_kernel'] != state['running_kernel'], 'kernel mismatch')
require(state['disk_library'] != state['loaded_library'], 'library mismatch')
state['loaded_library'] = state['disk_library']  # modeled restart
require(state['running_kernel'] == 'K1', 'restart is not reboot')
state['running_kernel'] = state['disk_kernel']  # modeled approved boot
require(state['running_kernel'] == 'K2', 'modeled kernel activation')
print('C4 PASS: two stale runtime states; modeled restart and boot distinguished')

# C5: positive admission requires every independent gate.
gate_names = ('authorized', 'trusted', 'compatible', 'capacity',
              'restore_tested', 'window', 'baseline_healthy')
passed = []
for bits in product((False, True), repeat=len(gate_names)):
    gate = dict(zip(gate_names, bits))
    if all(gate.values()):
        passed.append(bits)
require(passed == [(True,) * 7], 'admission enumeration')
print('C5 PASS: 1 of 128 admission combinations eligible')

# C6: illustrative capacity and rolling maintenance, not measured performance.
n, per_host, demand, reserve = 6, 120, 400, 80
required = demand + reserve
max_batch = n - ceil(required / per_host)
require(max_batch == 2, 'batch limit')
require((n-2)*per_host == 480 and (n-3)*per_host == 360, 'capacity')
require((n-2-1)*per_host == 360, 'extra failure capacity')
require(n-ceil(required/per_host)-1 == 1, 'batch with spare failure')
require(ceil(n/2)*18 + 10 == 64, 'serial batch window')
require(8+18+12+7+10 == 55, 'window reserve')
require(Fraction(4,200)*100 == 2, 'failure rate')
require(Fraction(1,200)*100 == Fraction(1,2), 'baseline failure rate')
print('C6 PASS: batch=2, batch with extra failure=1, window=64 min, reserve budget=55 min')

# C7: active service flag alone cannot override application health.
def verdict(active, ready, errors, requests, p95_ms, version_ok, logs_ok):
    if requests <= 0:
        return 'HOLD'  # unknown sample is not passing
    if not (active and ready and version_ok and logs_ok):
        return 'STOP'
    if Fraction(errors, requests) > Fraction(1,100) or p95_ms > 250:
        return 'STOP'
    return 'PASS'
cases = [
    (True, True, 1, 200, 220, True, True, 'PASS'),
    (True, True, 4, 200, 220, True, True, 'STOP'),
    (True, True, 0, 200, 300, True, True, 'STOP'),
    (True, False, 0, 200, 100, True, True, 'STOP'),
    (True, True, 0, 0, 100, True, True, 'HOLD'),
    (True, True, 0, 200, 100, False, True, 'STOP'),
    (False, True, 0, 200, 100, True, True, 'STOP'),
    (True, True, 0, 200, 100, True, False, 'STOP'),
    (True, True, 2, 200, 250, True, True, 'PASS'),
]
for *args, expected in cases:
    require(verdict(*args)==expected, 'health case')
print('C7 PASS: 9 health cases, including threshold boundary and zero sample')

# C8: a root-disk snapshot does not rewind an external database.
def recover(failed, snapshot_tested, external_compatible, restore_authorized, minutes, budget):
    if not failed:
        return 'CONTINUE_MONITORING'
    if snapshot_tested and external_compatible and restore_authorized and minutes <= budget:
        return 'APPROVED_RESTORE_CANDIDATE'
    return 'ISOLATE_ESCALATE'
recovery_cases = [
    (True, True, True, True, 15, 20, 'APPROVED_RESTORE_CANDIDATE'),
    (True, True, False, True, 15, 20, 'ISOLATE_ESCALATE'),
    (True, False, True, True, 15, 20, 'ISOLATE_ESCALATE'),
    (True, True, True, False, 15, 20, 'ISOLATE_ESCALATE'),
    (True, True, True, True, 21, 20, 'ISOLATE_ESCALATE'),
    (False, False, False, False, 21, 20, 'CONTINUE_MONITORING'),
]
for *args, expected in recovery_cases:
    require(recover(*args)==expected, 'recovery case')
require(12+8+5==25, 'RTO example')
require(40-30==10, 'RPO example')
print('C8 PASS: 6 recovery cases; RTO=25 min, modeled recovery point age=10 min')
PY
)
[[ $(sha256sum /var/lib/dpkg/status) == "$baseline" ]]
printf 'C9 PASS: final package-status digest unchanged; no fixture files created\n'
)
```

### 9.1 Checkpoint expectations

| Checkpoint | Evidence type | Prediction and interpretation |
|---|---|---|
| C1 | E | Ordinary non-root identity and zero permitted/effective capabilities; correct OS branch |
| C2 | E | Record current running kernel, installed Bash package and PID 1; report tool availability and free-space/inodes; do not infer all installed kernels or actual service health |
| C3 | E | Cache-only APT simulation returns status 0 on an admitted successful plan; actual planned operations vary; status digest matches; nonzero stops the lab |
| C4 | S executed | Both disk/runtime mismatches modeled; restart updates only library field; reboot updates modeled kernel field |
| C5 | S executed | Exactly one all-true case of 128 combinations passes admission |
| C6 | S executed | Batch 2 without additional failure, batch 1 with it; 64-minute serial example, 55-minute independent change budget |
| C7 | S executed | Nine health cases; active service not enough; zero sample HOLD; threshold boundary passes this example |
| C8 | S executed | Six recovery cases; incompatible external state blocks restore; 25-minute recovery estimate and 10-minute recovery point age |
| C9 | E | Final status SHA-256 equals initial; no exercise files to clean up |

Record the actual local outputs, status, kernel and package version and compare with the predictions. Expected synthetic results are part of the model; never report them as measured SLOs, actual restored service or actual RPO/RTO. The historical author-side example is Debian 13, Bash package `5.2.37-2+b7`, running kernel `6.18.64`, PID 1 `supervisord`; its APT plan reports zero changes from the locally cached view. Your environment may differ. `systemctl` being present does not demonstrate a functioning system manager. If no matching environment is available, document a paper exercise and leave C1–C3/C9 pending. Do not run the package commands in an unrelated distro. Review the model's limitations: it assumes trusted well-formed records and does not enforce real authorization, collect actual telemetry, perform data migration, schedule hosts, or control services. The threshold rules are illustrative, not an enterprise production policy.

## 10. Supervised guest workflow and engineering applications (V)

### 10.1 Mandatory admission for live work

Only proceed after completing Lessons 27–30 and 38, and the relevant boot and dedicated service prerequisites. Obtain instructor approval of a disposable snapshot-capable VM, its isolated network and console, exact release, target package(s), permitted repository, package version, dedicated test service, backup scope, restore drill and owner. Use synthetic data only. For the exercise choose an instructor-approved nonessential package with a known supported update, and an already provisioned dedicated test service with a known functional probe. If there is no suitable update, simulate only; never intentionally downgrade or introduce a vulnerable package to create a scenario. Do not operate on real SSH, database, GPU, firewall or host services. Do not create an unsupervised privileged script. The guest branch is a checklist of reviewed operations, not commands to paste together. Actual administrative syntax, package and unit names must be selected by the instructor for that exact environment.

| Guest gate | Procedure and measurable acceptance |
|---|---|
| V1 — authorization and baseline | Confirm VM identity, console, OS and owner; record `uname -r`, installed package with `dpkg-query -W` or `rpm -q`, dedicated unit state, approved test input/output, `df`/inode capacity, logs and expected advisory. Stop if any baseline missing. |
| V2 — recovery | Verify independent backup on approved isolated storage and restore into a separate safe target; validate data and metadata, application state, snapshot scope, external dependencies and recovery objectives. Record evidence. |
| V3 — refresh and plan | Only in approved guest, operator refreshes metadata via distro-supported `apt-get update` or approved DNF refresh; verify trusted repository and exact candidate. Use `apt-get -s --no-download upgrade` as baseline view, then scoped simulation `apt-get -s install PACKAGE=VERSION` with actual approved operands. For DNF use version-appropriate `--assumeno` plan and review its cancellation status and side effects; it is not a no-write guarantee for cache. Reject plan drift, signature errors, unexpected removals or unavailable versions. |
| V4 — controlled application | Reconfirm authorized candidate, capacity, backup, deadline, safe test service and maintenance window immediately before transaction. Instructor uses exact approved scoped package upgrade (e.g. Debian `apt-get install PACKAGE=VERSION` only after replacing both placeholders and confirming it is an intended upgrade). Review interactive confirmation; no blind `-y`, no forced options. Record operation and verify resulting package state. No guest-wide upgrade as default. |
| V5 — runtime activation | Identify stale consumers and automatic restarts from vendor guidance and approved status/logs. If the dedicated test service needs restart, drain/stop test requests and have instructor run the approved restart on that one unit, then confirm actual readiness. If kernel reboot required and separately admitted, use provider-approved orderly reboot only after boot prerequisite completion; otherwise record reboot gate pending. |
| V6 — health and logs | Check actual installed fixed version, runtime generation, expected running kernel where relevant, one-unit state, known synthetic workload, dependencies and bounded logs. Compare to pre-change evidence; maintain observation period. Record all statuses; active alone insufficient. |
| V7 — failure/recovery drill | Use a synthetic failure record (not deliberately damage system). Decide stop/rollback vs forward fix. With separate authorization, restore to isolated target using the verified provider/application procedure; verify expected old state and external compatibility; never assume original host can be reverted safely. If restore cannot be approved/tested, leave it pending. |
| V8 — closure | Reconcile approved changed artifacts and restored/accepted state. Confirm no residual unexpected services, data, config or trust changes. Release guest resources per approved provider policy, retain redacted evidence, owner acceptance, security-exception expiry and follow-up actions. |

For a matching RPM family guest, check exact DNF4/DNF5 semantics and vendor support; do not translate Debian syntax literally. On Ubuntu use release-specific needrestart and reboot guidance; on container images prefer rebuilding from a trusted patched base and replacing the workload, not patching the running container as a routine production solution. A container rebuild does not patch its host kernel. If no authorized guest, all V gates remain pending. Never convert this plan into a bulk production rollout or unattended upgrade exercise.

### 10.2 Worked engineering cases (I)

**Case A — AI inference fleet.** A security library fix affects model-serving processes. Inventory model image/runtime and host packages separately. Create a canary with same accelerator class, drain traffic, apply approved patch and activate the runtime. Measure model load, GPU availability, known inference, latency, errors and resource use under a bounded representative test. Rejoin only after independent gates. Preserve a compatible old image as a possible recovery option; do not roll back to vulnerable software without a time-limited exception and owner approval.

**Case B — data platform worker.** A package update restarts a worker that holds in-flight data. Before maintenance, stop new work, allow in-flight transactions/checkpoints to reach a verified boundary, confirm queue leases and idempotency semantics. A restarted worker may replay messages or duplicate outputs; verify downstream counts and deduplication on a synthetic job. A local root snapshot does not roll back the external message broker.

**Case C — enterprise GPU/kernel host.** New kernel security fix interacts with a driver module. Check exact vendor support, boot capacity, approved module signing and known-good boot path. Use representative guest/canary, confirm kernel and accelerator work after reboot. If reboot fails, preserve evidence and activate documented console recovery; do not disable Secure Boot or signature checks just to obtain a green test.

**Case D — database-backed AI application.** A patch changes a service and migration modifies a remote schema. An old application may not understand the new schema. Before rollout, establish backward-compatible migration or tested coordinated recovery with data owner, RPO/RTO, backup and restore. On failure isolate the new generation and choose a supported forward fix or coordinated restore based on compatibility and time, not on whether a snapshot is available.

### 10.3 Go/no-go memo template (fill independently)

```text
Change ID / owner / approver:
Target environment alias / role / distro / architecture:
Advisory and exact affected/fixed version, source verification:
Installed version / candidate / running kernel / runtime consumers:
Dependency, config, driver/ABI and external-state impact:
Package simulation date/status and reviewed change set:
Baseline health / functional probe / minimum sample / thresholds:
Capacity budget (bytes, inodes, replica headroom):
Window (zone), canary/soak, drain plan, abort deadline:
Backup identity / snapshot scope / restore-test evidence / RPO / RTO:
Restart/reboot need and supported activation plan:
Approvals / GO, HOLD or NO-GO / reasons:
Failure triggers / rollback constraints / forward fix / escalation owner:
Post-change actual package/runtime/probe/log evidence:
Final result / accepted recovery or outstanding risk / exception expiry:
```

A memo is a decision record, not approval merely because every field contains text. Missing, stale or inconsistent evidence is a stop/hold condition. Ensure all records are redacted and independently checkable. Record approval and subsequent changes separately. Do not mark an unverified requirement as passed.

## 11. Independent exercises (no solutions supplied)

Attempt without copying the worked examples or asking AI to generate a completed memo. Use only hypothetical data and authorized read-only tools. For each task supply assumptions, your reasoning and an evidence label.

1. Explain why a security backport can have an older upstream version than a feature release and how to determine if the installed distro package contains the fix.
2. Draw the state transition from old package to new package on disk, old mapped runtime, reload/restart, and a new kernel after reboot; identify what each inspection proves.
3. Given a cached simulation reporting no updates, list three independent facts needed before concluding a vulnerable node is remediated.
4. An APT plan unexpectedly removes a required dependency. Write the decision and safe next investigation; do not run a repair command.
5. A service is active but requests return invalid model output. Design two functional checks, two telemetry checks and a stop criterion.
6. A guest has a newly installed kernel but reports the old running kernel. Prepare a reboot admission record including boot recovery and workload data checks.
7. Calculate the maximum batch size for nine hosts each delivering 90 requests/s, peak demand 500 requests/s, reserve 40 requests/s and one additional failure tolerance. State assumptions and whether the batch fits an 80-minute window with 15 minutes per batch and 12 minutes separate coordination; reserve recovery time separately.
8. Given a 70-minute window, prechecks 9, patch 24, verification 11, restoration 20 and coordination 8 minutes, decide feasibility and state your response if the plan changes after the canary.
9. A canary reports 3 failures in 250 requests, p95 245 ms and active state; target error rate ≤ 1%, p95 ≤ 250 ms. Make a gate decision and describe evidence required before promotion.
10. An independent restore point predates interruption by 17 minutes; recovery steps take 14, 9 and 6 minutes serially. Check against RPO 10 and RTO 25 minutes and propose a safe response without inventing evidence.
11. An OS snapshot covers root volume only; a remote schema migration has been committed. Draw the restored and non-restored state, list compatibility tests and propose a recovery decision.
12. Write a go/no-go memo for a synthetic two-node model API with one GPU-dependent worker, stating release-specific patch policy, trusted provenance, candidate, capacity, activation, recovery and evidence gates.
13. Simulate a canary failure after installation but before runtime validation; explain who decides recovery, how to preserve evidence, how to distinguish safe rollback and forward fix, and what must be true before returning to traffic. Include an exception deadline if recovery reinstates a vulnerable version.

## 12. Evidence, mastery and curriculum handoff

### 12.1 Evidence record and evaluation

| Item | Required record |
|---|---|
| Environment and admission | Date/time/zone, OS release and tool versions, redacted alias, ordinary identity, capabilities, actual limitations |
| Guided investigation | Prediction and actual C1–C9 outputs/status, explicitly E vs S, unexpected results and remediation decisions |
| Calculations | Units, assumptions, independent computations, and scope limitations |
| Independent memo | Reviewed change scope, baseline, advisory, capacity, recovery, threshold and decision reasoning |
| Guest work | V1–V8 evidence only if authorized and actually completed; otherwise P with blocker |
| Recovery record | Independent backup/restore and external compatibility evidence, or explicit pending status |

Proposed 20-point learning rubric (not an official module score): 4 points conceptual state/activation, 4 package/trust/impact reasoning, 4 maintenance and mathematical planning, 4 safe recovery and external-state reasoning, 4 practical evidence and independent decision. A suggested theory/plan pass is at least 16/20 with all safety-critical checks correct; an unsafe authorization boundary, invented evidence, unapproved production action or claim of recoverability without evidence is a mandatory remediation regardless of points. Passing the guided model cannot satisfy the actual guest-administration gate. No live patch qualification until the required V evidence and earlier prerequisites are complete. Do not mark practical mastery because an assistant authored or tested a file.

Before advancing, explain from memory: (a) installed vs running version, (b) metadata refresh vs upgrade, (c) restart vs reload vs daemon-reload vs reboot, (d) active vs ready vs functionally healthy, (e) why a snapshot cannot automatically restore remote data, (f) when to stop rather than apply or reverse an update. Reattempt weak areas using your own evidence. Independently reproduce one safe comparison and a synthetic failure decision. Do not proceed to unauthorized execution for the sake of a checklist.

### 12.2 Navigation and scope

- [Lesson 27 — systemd services and units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) is the next scheduled file.
- [Lesson 47 — dedicated systemd service](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) develops the dedicated service required for selected guest exercises.
- [Lab 05 — package installation and repository inspection](../Labs/05-package-installation-and-repository-inspection.md) and [Lab 06 — service status and journal](../Labs/06-systemd-service-status-and-journal-investigation.md) integrate practical skills later.
- [Mastery assessment](../mastery-assessment.md) owns module-wide assessment. Do not treat this lesson as its substitute.

The advanced fleet examples motivate operational judgment, not a complete DevOps, SRE, infrastructure-as-code, vulnerability-management or distributed-database curriculum. Those later disciplines own implementation depth. SC05 ends here; service operations are next. Theoretical completion and live practical qualification remain independent gates.
