# Lesson 30 — `/var/log`, logs, logrotate and retention

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC06-Systemd-Services-and-Logging/`  
**Scheduled position:** 31/70 · **Original lesson:** 30  
**Suggested study time:** 3–4 hours; supervised guest work separately.

## 1. Purpose and learning outcomes

An inference worker emits a few hundred bytes for every request. At the beginning of a shift its log looks small. After hours of traffic the filesystem fills, the application cannot persist its output, the collector falls behind, and an operator is tempted to delete the largest file. Deletion may destroy evidence without freeing the expected blocks if the writer still has the file open. A robust operator understands the writer, storage, rotation, retention and recovery boundaries before changing anything.

After this lesson you should be able to explain the purpose of `/var/log`, identify file-based versus journal-based logging, interpret distribution-specific conventions without assuming they are universal, and estimate log volume and storage headroom from an explicit workload model. You will understand how logrotate evaluates time and size rules, consults its state, renames files, creates replacements, compresses older generations and retires eligible archives. You will verify a debug-only policy against a private fixture, reproduce the open-descriptor problem and a controlled copy/truncate interleaving, and design a guest-only rotation test that proves writer behavior and retention. Finally, you will distinguish local retention from archival and recoverable backup, and protect sensitive data throughout its lifecycle.

Scope: local Linux logging and rotation foundations. Centralized streaming pipelines, legal retention decisions, SIEM architecture, application logging library implementation and production automation are downstream concerns, not taught as full systems here. Lesson 29 already owns journal query syntax; this lesson reuses it rather than duplicating it. Lesson 47 will construct a custom service and reuse this retention policy. The later scheduling lessons own actual timer/cron administration.

## 2. Prerequisites, progression and safe admission

| Reuse | Required understanding |
|---|---|
| Stage 0 computer systems, OS, process, storage and security foundations | File descriptors, identity, buffered writes, memory versus persistent storage |
| Stage 1 overview and Module 01 | Shell quoting, exit status, pipelines, redirection, `stat`, `tail`, commands versus configuration syntax |
| [Lesson 01](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) and [Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Filesystem paths and inode identity |
| [Lesson 06](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [Lesson 07](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) and [Lesson 10](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Ownership, permissions and least privilege |
| [Lesson 13](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) and [Lesson 18](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Capacity, open-deleted files, flush and durability |
| [Lesson 20](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [Lesson 22](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [Lesson 23](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Compression, digests and independent content verification |
| [Lesson 27](27-systemd-service-units-and-systemctl-status-start-stop.md), [Lesson 28](28-systemctl-enable-disable-restart-and-daemon-reload.md), [Lesson 29](29-journalctl-filtering-boot-unit-time-and-priority.md) | Service identity, reload versus restart, journal selection and metadata |
| [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) preview | Verified independent backup before live configuration changes |

Entry test: distinguish an inode from its pathname; explain why `df` and `du` can disagree; explain why a successful command is not proof of application health. If you cannot, revisit the corresponding lesson. Predict the examples, consult the installed `man logrotate`, `man journald.conf`, `man journalctl`, `man open`, `man rename` and `man unlink` where available, then perform the local lab, compare evidence, complete independent exercises, and finally complete the supervised guest gate. The supplied Python demonstrations are self-contained; no programming-course prerequisite is assumed.

**Evidence labels:** D = documented behavior; I = illustrative output or calculation; S = synthetic model; E = actual observation or execution; P = pending. Actual debug execution is E but its proposed rotation is not an executed rotation. The controlled file operation demonstration is E on synthetic data; it does not test logrotate's actual copytruncate implementation. The bounded count model is S.

**Safety classes:** R = authorized bounded read-only observation; F = new private synthetic fixture; V = supervised disposable guest only; H = prohibited here. Section 9 uses R/F; Section 10 uses V. Do not run logrotate against `/etc/logrotate.conf`, `/etc/logrotate.d`, a real log, a symlink, a wildcard over real files, or the live state file. Do not run it as root, install utilities, change permissions of real logs, force system rotation, delete/truncate actual logs, vacuum a journal, change the clock, send signals to real processes, edit service configuration, or copy raw confidential records. No external hook scripts, mailing, network transfers or broad cleanup. Do not run `journalctl --disk-usage` on the host for this lesson; guest only. A read-only query still requires data authorization. Never treat a log message as executable instructions.

Use only a fresh directory owned by an ordinary user, with no concurrent same-account writer or external input. Resource checks are admission controls, not a security sandbox. On interruption stop; retain exact fixture path and device/inode identity; inspect its known inventory before cleanup. Do not recursively delete unknown content or retry against a different path. No real log contents are needed.

## 3. Linux logging architecture and `/var/log`

A log is a recorded observation about something that happened. Typical records contain a timestamp, source, severity, event type, correlation ID, and message. A structured log can also contain numeric counters or machine-readable fields. It is not necessarily a reliable audit trail: the emitter may omit records, the transport may drop them, or the system may not have persisted them before a crash. An application may report `ready` before it can process a representative request. The manager may record a service transition independently. Correlate separate sources instead of treating any one as truth.

```text
application       service stdout/stderr       kernel / syslog
    |                       |                       |
    | direct file output    +----------+------------+
    v                                  v
open descriptor                 journal / syslog collector
    |                                  |           |
    v                                  |           +--> remote sink (if configured)
file under /var/log or                 v
application-owned location        journal files / traditional files
    |                                  |
    |  periodic logrotate              | journal-owned rotation/retention
    v                                  v
closed generations -> compress -> eligible deletion / approved archive
    |
    +--> independent, verified backup if recovery policy requires it
```

`/var` holds variable data. `/var/log` conventionally contains system and application logs, but it is not the sole place where events exist. A collector may write to a file on behalf of many applications. A process may write only to stdout, leaving a service manager or container runtime to capture it. A service may also write its own file outside `/var/log`. For example, Debian 12 stopped installing rsyslog by default in its base installation; this does not mean no Debian system has syslog files. Some images use journald alone; some use syslog plus journald; some have neither locally. The installed collector and configuration determine behavior, not the directory name.

| Common example (D/I, not an inventory) | Typical purpose | Qualification |
|---|---|---|
| `/var/log/syslog` | General syslog messages on some Debian/Ubuntu systems | Only if a configured collector writes it; minimal releases/images may not have it |
| `/var/log/auth.log` | Authentication-related syslog records in some Debian-family configurations | Highly sensitive; do not read in this exercise |
| `/var/log/messages` | General messages on many RPM-family systems | Depends on rsyslog rules and distribution |
| `/var/log/secure` | Authentication-related messages in many RHEL-family configurations | Not universally present; restricted |
| `/var/log/apt/history.log`, `/var/log/dpkg.log` | Package activity on many Debian-family installations | Transaction history, not proof of current runtime state or a backup |
| `/var/log/audit/audit.log` | Audit daemon events where configured | Separate audit policy; not an arbitrary logrotate target |
| `/var/log/journal/` | Persistent journal files | Binary/structured journal; use journal reader, not text processing |
| `/run/log/journal/` | Runtime journal files | Normally volatile; may consume memory-backed filesystem capacity |
| Application-owned `access.log`, `error.log`, JSON Lines files | Request, failure and operational events | Location/format and rotation owner are application-specific |

Text files are often line oriented, but a stack trace may span lines and a record can contain escape characters. JSON Lines expects one valid JSON value per line; arbitrary output is not necessarily JSON. Journald stores structured records with fields (Lesson 29). `tail` shows final lines of text, not necessarily final logical events; `journalctl -n` selects entries in the journal. The same event may be recorded both in a journal and a syslog destination. Avoid double-counting unless identities can be reconciled.

**How to inspect safely:** first identify the specific approved application and collector; determine the configured sink and ownership from a sanctioned configuration review; inspect metadata and capacity before reading bounded content; choose a minimum time window and sanitize evidence. In a container, the host runtime's logging driver may own rotation, and a file inside the container may be ephemeral. Do not configure both application and host rotation for the same file unless the integration explicitly supports it. WSL may or may not have systemd. BusyBox or minimal images may lack logrotate or GNU utilities; check installed help and do not apply unsupported flags by guessing.

## 4. Rotation, retention, archival and backup

A log can be an append-only stream for hours or days. **Rotation** closes or separates generations of data so that new events go to a current generation. **Retention** determines which generations remain and for how long, subject to operational and organizational policy. **Compression** reduces representation size when the content permits it; it does not remove sensitive information. **Archival** moves or copies records to a controlled store for longer-term access, usually with access controls, integrity and lifecycle metadata. **Backup** creates recoverable copies with an independent failure boundary and tested restore procedure. Local archives may be useful for convenience but fail with the same disk, host, user credentials or ransomware incident. A renamed file is not automatically a backup.

| Mechanism | Main objective | What must be verified independently |
|---|---|---|
| Rotation | Bound individual generations and facilitate file lifecycle | Active pathname, old/new inode, writer's actual destination |
| Retention | Keep intended history within policy | Exact generation inventory, time coverage, capacity, deletion authorization |
| Compression | Reduce storage and transfer cost | Decode successfully, exact expected bytes, compression ratio on actual data |
| Archival | Preserve selected history outside hot storage | Provenance, independent retrieval, access, expiry/legal hold |
| Backup | Recover from failure | Independent copy, tested recovery, acceptable RPO/RTO |

The active generation counts separately from archives. For ordinary numeric rotation with `rotate 3`, after enough successful cycles, there may be active file plus `.1`, `.2` and `.3`. If `compress` and `delaycompress` are used, the newest archive normally remains plain and earlier archives are compressed. On each rotation the old number increases, the oldest eligible archive expires, the new archived file becomes `.1`, and the writer must use the current generation. Date naming, olddir, missing generations, errors and other policies change the layout. Do not infer coverage from count alone.

```text
cycle      active       .1       .2       .3       expired
0            A          --       --       --          --
1            B           A       --       --          --
2            C           B        A       --          --
3            D           C        B        A          --
4            E           D        C        B           A
```

Read `.1` through `.3` as the three retained archive generations (D,C,B in cycle 4); this is an illustrative successful rotation sequence, not actual logrotate output. The count includes archived versions only. A size-triggered log may rotate many times per day, so `rotate 7` might retain only seven minutes or seven hours, not seven days. A quiet log may not rotate at all with `notifempty`, and scheduler downtime can extend intervals. A legal hold or incident preservation policy can supersede ordinary expiry. Do not silently apply a local count when preservation is required.

## 5. Logrotate: configuration and decision mechanism

Logrotate is normally invoked periodically by an external scheduler (timer or cron, depending on deployment) or a controlled administrative operation. It is not continuously monitoring every byte. It reads explicitly supplied configuration, looks up state for named logs, evaluates eligibility, then performs permitted filesystem operations and records state as applicable. The state database tracks last-rotation information; it is not an inventory of valid retained records and is not a backup. The state path on the installed implementation is `/var/lib/logrotate/status`; other packaging differs. The live configuration commonly begins in `/etc/logrotate.conf` with package-specific entries in `/etc/logrotate.d/`. The caller's configuration and include chain define exact scope. Do not invoke those files here.

```text
scheduler invocation
   -> read explicit configuration and state (normally lock state)
   -> determine eligible files by size/time/empty/missing policy
   -> rotate only selected files, create active generation if requested
   -> run configured hooks (if any) under documented execution context
   -> compress eligible archives, enforce applicable retention
   -> update state, report diagnostics/status
   -> independently verify writer and retained data
```

This is a conceptual flow, not a transactional guarantee. The exact order of hooks, shifting names, compression and expiry depends on options. Errors can leave a partial result and a changed state file. Examine the actual inventory and status before retrying. State locking helps prevent overlapping invocations using that state; two independent state files do not coordinate writers to the same logs. Do not bypass locks to resolve an unknown conflict.

### 5.1 Syntax and policy decisions

Configuration is declarative text, not shell syntax. Log names can be quoted; directives inside braces apply to the block. Global options can be overridden locally; order matters for conflicting options and includes. The following is an illustrative fixture-only policy, not a real `/var/log` config. The lab expands the exact private absolute pathname using shell heredoc substitution. A literal variable such as `$PWD` inside an arbitrary config is not a safe assumption of shell expansion.

```text
/absolute/private/fixture/logs/demo.log {
    daily
    maxsize 40M
    rotate 7
    compress
    delaycompress
    create 0600
    notifempty
    nomissingok
    nodateext
}
```

| Directive | Decision / meaning | Important limitation |
|---|---|---|
| `daily`, `weekly`, `monthly`, `hourly` | Time eligibility | Scheduler must actually invoke logrotate at a suitable cadence; not guaranteed exact time |
| `size 1k` | Size-only eligibility | Conflicts with time rule; ordering determines precedence; not a byte quota |
| `minsize 40M` with time rule | Require time AND size threshold | Quiet logs can remain unrotated longer |
| `maxsize 40M` with time rule | Permit early rotation by size OR normal time eligibility | Growth between checks still occurs |
| `rotate 7` | Retain up to seven ordinary rotated generations per log | Not seven days; `rotate 0` can remove old content; negative/unbounded values need special caution |
| `maxage 14` | Remove older rotated files when age is evaluated | Age checked on rotations; not continuous deletion or legal-compliance guarantee |
| `notifempty` / `ifempty` | Skip or allow empty logs | No action may be legitimate, not a failure |
| `missingok` / `nomissingok` | Tolerate or report missing target | Missing expected writer output must not be silently accepted in a required-data policy |
| `compress` / `nocompress` | Compress archived generations or not | Compressor, extension and options must agree; CPU and disk overhead |
| `delaycompress` | Defer newest generation's compression until next rotation | Does not force a writer to reopen; not a proof that it is safe next time |
| `create 0600 [owner group]` | Create new active file with stated mode and optional identities | Omitted attributes use original values in documented implementation; verify owner/group and directory access |
| `nocreate` | Don't create replacement via logrotate | Writer must have supported creation/reopen mechanism |
| `su user group` | Perform rotation under specified identities | Not universal hook identity control; ordinary users cannot arbitrarily switch identities |
| `olddir DIR` | Place archives in another directory | Ordinary rename requires compatible filesystem; verify olddir mode, space and filesystem |
| `dateext` / `nodateext` | Date-based or numeric suffix | Name collision if cadence exceeds date granularity; don't infer time coverage solely from suffix |
| `prerotate`, `postrotate`, `firstaction`, `lastaction` | Optional lifecycle shell actions | Trusted reviewed scripts only; error/ordering semantics differ; no hooks in this lesson |
| `sharedscripts` | Run applicable shared hook once per stanza instead of per log | Doesn't mean every matched file rotated; shared failure affects group |
| `copy`, `copytruncate`, `renamecopy` | Alternative generation mechanisms | See Section 6; not interchangeable |

Avoid wildcard patterns that match old archives as well as the active file. A narrow literal pathname is safer for a lesson and easier to verify. On a real system a privileged configuration pointing into a user-writable directory can create pathname or script-execution risks. Directory ownership and writer ownership must match the design. `su` changes rotation credentials but hooks are normally run with the invoking user's credentials, not automatically with `su` identities. Never infer safe script execution from a restrictive log mode. No `allowhardlink` here: truncating one hard link affects all names for that inode. Logrotate's defaults normally refuse rotation of multiply linked files; symlinks and special files are outside this lab's scope. Treat a writable config as code because it can specify executable actions. Do not import untrusted configurations even for casual debugging.

For an existing nonempty regular file with no other eligibility constraints, the following decision table illustrates the difference. Use values strictly above/below the threshold; equality edge behavior should be checked for the installed implementation.

| Time rule due? | Size above threshold? | `daily` | `daily` + `minsize` | `daily` + `maxsize` | `size` alone |
|---|---|---|---|---|---|
| No | No | No | No | No | No |
| No | Yes | No | No | Yes | Yes |
| Yes | No | Yes | No | Yes | No |
| Yes | Yes | Yes | Yes | Yes | Yes |

Time eligibility depends on recorded state and the installed time-rule semantics, not a sleep loop; initial state creation can affect the first time-based decision. This is a policy model, not a test of the installed time-rule engine. For the documented hook ordering, `prerotate` occurs before rotating eligible logs, `postrotate` after rotation and before compression, `firstaction` and `lastaction` wrap the eligible block, and `preremove` runs before an archive's removal. Do not treat the hooks as a transaction; an error can leave the file operation already applied. `sharedscripts` changes invocation and failure scope. Scripts use `/bin/sh` and inherit invoking-user privileges; the working directory is unspecified. Keep hooks out of the exercises.

### 5.2 Command reference and return statuses

| Command/interface | Purpose and safety |
|---|---|
| `logrotate --version` | R: discover installed version and build defaults |
| `logrotate -d -s STATE CONFIG` | F: debug-only decision output for private reviewed config/state; no rotation or state update expected |
| `logrotate -v -s STATE CONFIG` | V: verbose *actual operation*; not a dry run |
| `logrotate -f ...` | V only with separate authorization; requests forced rotation, potentially expires data early; not used in local lab or guest workflow below |
| `-s STATE` | Select isolated state; not a sandbox and does not change log path scope |
| `--skip-state-lock` | H here: bypasses state locking; not a fix for contention |
| `--wait-for-state-lock` | Can block; consult installed implementation; not used here |
| `stat`, `find`, `sha256sum`, `cmp`, `gzip -t`, `gzip -dc` | F: metadata, bounded inventory and content verification; admit exact filenames first |
| `df -Pk`, `df -Pi`, `du -sk` | R/F: capacity, inode and allocated-block observations for the intended filesystem |
| `tail -n 5 -- FILE` | F: bounded synthetic text inspection; very long lines may still produce large byte volume |
| `tail -f` vs `tail -F` | D: following descriptor vs GNU follow-name/retry; potentially unbounded, not run here |
| `journalctl --disk-usage` | V: guest-only journal storage accounting; not a deletion command |

Status 0 indicates no reported command error under the selected operation; it does not imply a file rotated or that data was retained. A nonzero status is trouble requiring investigation; documented status 3 indicates inability to obtain the state-file lock in normal use. The missing-log negative debug test returns 1 on the installed implementation. A wrapper such as GNU timeout can return 124 on deadline expiry; do not confuse it with the utility's own status. Capture status before another command overwrites it. Debug output is often sent to stderr; stderr text alone is not failure, and the word `renaming` in debug output describes a planned action, not a changed directory entry. Never pipe through `tail` and then interpret the final pipeline status as proof the producer succeeded without explicit status handling.

## 6. Writer interactions: why rename is not reopen

An open file descriptor refers to an open file description and ultimately a filesystem object, not to a continuously re-resolved pathname. When a writer opens `demo.log` with append behavior, it can continue to write that same inode after a rename. A newly created `demo.log` is a different inode. Until the application closes the old descriptor and opens the new name, new records can accumulate in the archived generation while the active log remains empty.

```text
BEFORE
writer fd ----> inode A <---- path demo.log
AFTER RENAME + CREATE
writer fd ----> inode A <---- path demo.log.1
                inode B <---- path demo.log (new, empty)
AFTER SUPPORTED REOPEN
writer fd ----> inode B <---- path demo.log
                inode A <---- path demo.log.1 (closed and eligible for later compression)
```

The lab reproduces these mechanics directly using normal file operations, not by managing a daemon. `stat` of the path and `fstat` of the descriptor prove the identities. Even if the old name is removed, an open descriptor can hold blocks until the last reference closes; this is why deleting a large live log can fail to restore space immediately. Lesson 13 covers the related capacity mechanism. Never forcibly truncate or remove a real file to resolve this observation. Plan an authorized application-specific reopen or restart with health verification and appropriate evidence preservation.

### 6.1 Mechanism choices

| Mechanism | Inode behavior and writer | Cost / risks |
|---|---|---|
| Rename + create | Old inode remains under archive name, active name gets new inode; writer must reopen | Low rename overhead on same filesystem; stale writes if reopen absent/fails; potential permissions/label issues |
| `copytruncate` | Copy then truncate original inode in place; append writer can continue using same fd | Non-atomic copy/truncate window; lost records, potentially partial records; temporary duplicate space; no new `create` file |
| `copy` | Copy without truncating original | Original grows; copied snapshots may duplicate data and be inconsistent while writer is active |
| `renamecopy` | Rename temporary file, postrotate phase, then copy to final location and remove temporary name | More I/O, supported cross-filesystem olddir use, requires verified writer coordination |
| Application-native rotation | Application owns close/open and naming | Better coordination if supported, but integration and retention still need tests; do not double-rotate |
| Journal-owned rotation | Journald handles its own native journal files | Use journal policy; not text-log rotation with logrotate |

`copytruncate` is not lossless. Imagine a copier has just finished reading the source. The writer appends `BETWEEN\n`. The rotator truncates the original. The appended bytes were not in the copy and were removed from the source. Subsequent append writes remain in the same inode. An append descriptor writes at end on each append; a non-append writer may retain an offset beyond new EOF, producing holes or unexpected placement. A deterministic interleaving in Section 9 proves one possible loss case, not its probability in a real workload. A quiet-writer test can appear perfect while a busy production writer loses records.

```text
source        [BEFORE]                 copy = [BEFORE]
writer adds   [BEFORE][BETWEEN]
truncate      []                       copy still = [BEFORE]
writer adds   [AFTER]                  BETWEEN in neither generation
```

A supported reopen signal or API is application-specific. Do not assume all programs handle SIGHUP by reopening files; some terminate or reload other state. `systemctl daemon-reload` rereads unit definitions and does not tell an application to reopen logs. `systemctl reload UNIT` only works as defined by that service. A restart may open the new file but incurs availability and state costs. Verify new record destination, old descriptor closure, app health, file mode/owner/group and any mandatory access-control label. Avoid compressing a still-written archive: later writes may be omitted from compressed output or go to a renamed/unlinked inode. Delay compression mitigates timing but cannot guarantee closure. Do not manually replay unsafe hooks; diagnose the documented reopen contract first.

## 7. Engineering mathematics and retention budgeting

Use consistent decimal or binary units. Payload estimates are not measured allocation; sparse files, journal metadata, compression, block granularity, reserved blocks, snapshots and open-deleted files can change observations. Use Lesson 13 for filesystem measurements and Lesson 20 for compression ratio. Every example below is illustrative except the explicit lab lengths.

### Worked example 1 — log growth from request rate

Assume 100 events/s and 300 bytes/event after serialization (including record terminator). Per second = 100 × 300 = 30,000 bytes. Per day = 30,000 × 86,400 = 2,592,000,000 bytes = 2.592 GB (decimal) ≈ 2.414 GiB. For three identical workers, 7.776 GB/day before compression, metadata or duplicate collection. If only a fraction of requests produce an event, use actual event rate instead of request rate. Retry bursts and multiline traces invalidate a constant rate assumption.

### Worked example 2 — size threshold is not a hard ceiling

A policy uses `maxsize 40M`, evaluated every 60 seconds, and worst-case growth 4 MiB/min. A file just below 40 MiB at one check can exceed the threshold before the next, by up to about 4 MiB under those assumptions. A missed five-minute check interval adds up to 20 MiB. Scheduler delay, writer bursts and failed rotation can make it larger still. Alert on free space and inode capacity independently; never rely on a threshold as a disk quota. Note: this is a simplified bound conditional on a maximum known rate and check delay, not an actual configured guarantee.

### Worked example 3 — uncompressed capacity model

Assume active allowance 20 MiB, seven archived generations of up to 40 MiB each, an additional temporary copy allowance 40 MiB, and 20 MiB reserved margin. Estimated admission budget = 20 + (7 × 40) + 40 + 20 = **360 MiB**. If only 300 MiB is available for this budget, shortfall is 60 MiB. This is a hypothetical peak budget (not a guaranteed upper bound or actual disk usage); if using size-trigger rotation at 40 MiB, a 20 MiB active allowance requires a separate operational basis. If that assumption is not defensible, raise it and reassess.

### Worked example 4 — compression and delayed archive

Assume active max allowance 40 MiB, latest uncompressed archive 40 MiB, six older archives measured at 10 MiB each, plus 20 MiB temporary/margin allowance. Modeled sum = 40 + 40 + 6 × 10 + 20 = **160 MiB**. Example compression ratio = 40/10 = 4:1 (75% reduction per compressed archive). Re-measure on representative, authorized synthetic or sanitized data. Add explicit extra temporary allowance if a full 40 MiB copy and compressed output coexist. Incompressible or encrypted logs may not shrink. Do not count an archive as verified just because its name ends in `.gz`.

### Worked example 5 — retention duration and inode counts

Two rotations per hour with seven retained generations gives about 3.5 hours of historical generations if every interval is equal; it does not guarantee seven days. For a separate toy system with eight fixed non-log objects and two log streams, each using one active plus two retained archives, planned objects = 8 + 2 × 3 = **14**. Three identical independent instances have 42 objects in that model. Directory entries, state/lock files, temporary files and inode allocation must be counted separately if not included. Do not confuse logical file count with unique inode count when hard links exist.

### Worked example 6 — controlled loss-window reasoning

An illustrative copy/truncate gap of 0.04 seconds at 100 events/s yields expected 4 events under a constant rate; at 300 bytes each that is 1,200 bytes. Real events do not arrive deterministically and the copier may capture part of an interleaved record; this is neither a probability estimate nor a guarantee. The actual lab deliberately places exactly one eight-byte marker in the gap and demonstrates it is absent afterward. A low estimated loss does not make this acceptable for audit, security or training lineage records. Prefer a supported close/reopen or durable logging pipeline and verify end-to-end sequence coverage.

### Worked example 7 — independent policy design

Suppose an engineering policy asks for at least 72 hours of searchable operational history, and capacity budget 2 GiB. If your system rotates once every six hours, 12 retained full generations are needed for three complete days under stable periodic behavior; if size rotates every hour, 72 generations may be needed. A count of 12 is insufficient under the latter pattern. At 40 MiB compressed per generation, 72 × 40 = 2,880 MiB before active/temp space, exceeding 2 GiB. Choose a different storage tier, lower authorized log volume, adjust verified compression or increase capacity; do not silently shorten the required retention. Define the retrieval target and separate recovery needs. Test the time range with known event markers, including oldest/newest, missing intervals and independent archived retrieval. The model does not supply legal or compliance retention periods.

## 8. Operational safety, troubleshooting and data protection

### 8.1 File-based versus journal retention policy

`Storage=volatile` uses runtime journal storage; `persistent` prefers persistent storage with runtime fallback where needed; `auto` depends on persistent directory availability; `none` disables local storage but forwarding may still operate. Journal limits such as `SystemMaxUse=`, `SystemKeepFree=`, `RuntimeMaxUse=`, `RuntimeKeepFree=`, `SystemMaxFileSize=` and `MaxRetentionSec=` belong to journald. Only eligible archived files can be removed by normal size/age cleanup; active files and other constraints mean observed usage may exceed a configured target. `journalctl --disk-usage` reports usage of active and archived files. It does not show all other logs on disk and is guest-only here. Do not use logrotate on `.journal` files or attempt vacuum, rotate, flush or manual deletion to change the journal. Preserve incident evidence under policy. For persistent journal configuration and deletion decisions use approved guest/production change controls; not part of this lab.

### 8.2 Safe verification workflow

1. Establish purpose, authorizing owner, exact application, collector, source and destination. Identify applicable data classification and preservation requirements. Choose a private synthetic environment before experimenting.
2. Record pre-change evidence: utility versions, current writer identity, expected record count/sequence, log path and inode, file mode/owner/group, configured rotation policy, exact state path, `df`/inode and relevant allocation budget. Do not copy real logs into learning materials.
3. Propose retention count, duration, trigger frequency, maximum growth assumption, temporary storage allowance, compression and writer reopen method. Identify competing schedulers, collectors and application-native rotation. Review config and do a scoped debug run; inspect stderr and status.
4. In an authorized guest only, create fresh fixtures and record exact hashes. Execute dedicated non-debug cycles with isolated state and no hooks; inspect current and archive names/types before reading; verify record IDs, decoder results and metadata after every cycle. For a writer demonstration, a supported explicit reopen or controlled close/open must be observed. Never substitute a force-run on the host.
5. Compare with independent expected sequence and retained inventory, not only the logrotate state. Confirm no unrelated files changed. Validate application health before admitting a real deployment. On failure stop and preserve evidence, determine partial state, assess impact and decide approved forward fix/recovery.
6. Record cleanup of only owned fixtures, or retain approved sanitized evidence independently. Configuration rollback does not recreate deleted logs, undo a lost copytruncate event or guarantee that a writer closes an old descriptor.

### 8.3 Troubleshooting matrix

| Symptom | Likely hypotheses | Safe diagnostic and next decision |
|---|---|---|
| Active log grows beyond `maxsize` | Scheduler late/disabled, wrong config path, failed rotation, burst | Confirm authorized cadence, exact policy, observed rate and capacity; stop assuming a cap |
| Debug prints renaming but no `.1` exists | `-d` planned only | Compare before/after inventory and hashes; do not remove `-d` outside guest |
| `-v` unexpectedly changes files | Verbose is actual operation | Stop; assess changes and preserve; don't treat verbose as preview |
| Empty new file while archive grows | Writer holds old inode | Compare `stat`/authorized descriptor observation; supported reopen or controlled restart only |
| Missing records across copytruncate | Race, partial record, buffer loss or independent drop | Compare known sequence, timestamps and counts across both generations; mark loss, don't fabricate |
| `du` small but `df` nearly full | Open-unlinked file, other paths, allocation, snapshots, metadata | Use Lesson 13 read-only scope and approved process owner; no broad `lsof`/root dump here |
| Missing log is tolerated | `missingok`, wrong sink or writer absent | Required-data policy must check presence independently |
| Permission error creating replacement | Wrong owner/group/mode, inaccessible parent, read-only mount, MAC | Verify exact authorized identity and directory; don't chmod world-readable or disable MAC |
| State lock busy | Another invocation, shared scheduler, long compression | Inspect authorized scheduler/owner; do not bypass lock |
| Compression errors or huge output | Wrong compressor/options, insufficient disk/CPU, damaged input | Test small known fixture, check both statuses and resource headroom; preserve original |
| Missing older boot logs | Volatile storage, retention, access, different source | Reuse Lesson 29; no evidence of absence without source/coverage checks |
| Count retention met but time retention fails | Frequent size rotation or missed generation | Recalculate time coverage using event timestamps and archive access |
| Old archive inaccessible after restore | Lost metadata, key, label or index | Verify ownership, access policy, integrity, independent restore test |
| Sensitive payload in log | Logging policy error | Restrict access, notify authorized owner, preserve necessary evidence and remediate emitter; do not redistribute or edit original |

### 8.4 Privacy and security

Logs can contain passwords, bearer tokens, database URLs, private keys, session cookies, prompt/response text, customer documents, dataset examples, stack traces, IP addresses and user identifiers. Minimize at collection time: log event codes, counters, durations, non-sensitive correlation IDs and bounded diagnostics rather than raw payloads. Redact using a reviewed allowlist or policy before sharing; do not assume a simple regex catches every token. Record schema and access decisions. Encryption at rest and in transit protects defined boundaries but does not authorize unlimited collection or erase plaintext already emitted. Compression and hashing are not encryption. Do not hash a low-entropy secret and publish it as a substitute for redaction. Restrict permissions of active and rotated files, control archive key access, apply expiry to copies and backups as required, retain audit evidence according to authorized policy. A local delete is not guaranteed secure erasure on SSDs, copy-on-write filesystems, snapshots or replicas. No actual credential or raw log in this lesson.

## 9. Guided local practical investigation (R/F)

Goal: verify actual debug-only decisions, immutable logs and state, inode semantics and a deterministic loss interleaving. Simulate retention counts separately. No live rotation, hooks, daemon control, journal access, real-log collection or live state reads. Use ordinary Bash on Linux with GNU coreutils/findutils, logrotate and system Python 3. If logrotate is missing or version/diagnostics differ, do not install or run as root: study the supplied expected observations, record E/P separately, and defer real command evidence. If the home pathname is unsupported by the strict fixture guard, use a separately approved ordinary-user lab account with a simple path; never loosen guard or substitute system paths. Review script as a whole before running. The script prints fixture identity for interruption review. Expected output includes debug diagnostics on captured stderr printed as stdout. No assumption of global logrotate configuration or state; only self-authored absolute paths. File output and virtual-memory caps are per process, not aggregate sandbox guarantees.

**Prediction before execution:** Which log is over 1 KiB? Will the state file be created in debug mode? Will a missing required log return zero? Does renaming a pathname move the writer's open descriptor to a new inode? Which marker is lost in the deliberately ordered copy/truncate example? After four modeled rotations retaining two, which generations remain?

```bash
(
set -euo pipefail
export PATH=/usr/sbin:/usr/bin:/sbin:/bin LC_ALL=C TZ=UTC
unset GZIP BASH_ENV ENV PYTHONPATH PYTHONHOME
umask 077
[[ $(id -u) != 0 ]]
awk '/^Cap(Prm|Eff):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
for c in logrotate timeout sha256sum stat find sort cmp grep awk df mktemp chmod mkdir rm rmdir id pwd; do command -v "$c" >/dev/null; done
[[ -x /usr/bin/python3 ]]
cd -- "$HOME"
[[ -O . && $(pwd -P) =~ ^/[a-zA-Z0-9_./-]+$ ]]
avail=$(df -Pk -- . | awk 'NR==2{print $4}')
inodes=$(df -Pi -- . | awk 'NR==2{print $4}')
[[ $avail =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]]
(( avail >= 16384 && inodes >= 100 ))
lab=$(mktemp -d -- "$(pwd -P)/lesson30.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i' -- "$lab")
[[ $(stat -c %a -- "$lab") == 700 && -O "$lab" && ! -L "$lab" ]]
printf 'Fixture %s identity %s\n' "$lab" "$identity"
cd -- "$lab"
[[ $(pwd -P) == "$lab" ]]
ulimit -f 1024
ulimit -v 262144
printf 'CP1 admission PASS\n'
mkdir -- logs
chmod 00700 -- logs
/usr/bin/python3 -I - <<'PY'
from pathlib import Path
Path('logs/demo.log').write_bytes(b'0123456789ABCDE\n'*128)
Path('logs/small.log').write_bytes(b'alpha\n')
PY
cat > rotate.conf <<EOF
$lab/logs/demo.log $lab/logs/small.log {
    size 1k
    rotate 2
    compress
    delaycompress
    create 0600
    notifempty
    nomissingok
    nodateext
}
EOF
cat > missing.conf <<EOF
$lab/logs/missing.log {
    size 1k
    rotate 2
    nomissingok
    nocompress
    create 0600
}
EOF
[[ $(stat -c %s logs/demo.log) == 2048 && $(stat -c %s logs/small.log) == 6 ]]
sha256sum -- logs/demo.log logs/small.log rotate.conf missing.conf > baseline.sha256
inventory() { find . -mindepth 1 -printf '%y %p\n' | sort; }
check_root() { [[ $(pwd -P) == "$lab" && ! -L "$lab" && -O "$lab" && $(stat -c '%d:%i' -- "$lab") == "$identity" ]]; }
check_root
before=$(inventory)
printf 'CP2 fixture PASS\n'
# No live logrotate state, global config, includes, hooks, force, or rotation.
run_debug() {
    check_root || return 99
    timeout 10s logrotate -d -s "$lab/rotate.state" "$lab/$1"
}
if result=$(run_debug rotate.conf 2>&1); then status=0; else status=$?; fi
printf '%s\n' "$result"
[[ $status == 0 && ! -e rotate.state && ! -L rotate.state ]]
[[ $(inventory) == "$before" ]]
sha256sum --strict -c baseline.sha256
printf 'CP3 absent-state debug PASS status=%s\n' "$status"
# Seed a valid synthetic state, not a copy of the live state.
printf 'logrotate state -- version 2\n"%s/logs/demo.log" 2020-1-1-0:0:0\n"%s/logs/small.log" 2020-1-1-0:0:0\n' "$lab" "$lab" > rotate.state
state_hash=$(sha256sum -- rotate.state)
before=$(inventory)
if result=$(run_debug rotate.conf 2>&1); then status=0; else status=$?; fi
printf '%s\n' "$result"
[[ $status == 0 && $(sha256sum -- rotate.state) == "$state_hash" && $(inventory) == "$before" ]]
# Installed English diagnostic wording; inspect manual and stop if version differs.
awk -v demo="$lab/logs/demo.log" -v small="$lab/logs/small.log" '
    $1=="considering" && $2=="log" {current=$3}
    current==demo && /log needs rotating/ {a=1}
    current==small && /log does not need rotating/ {b=1}
    END {exit !(a && b)}' <<< "$result"
sha256sum --strict -c baseline.sha256
printf 'CP4 existing-state debug PASS status=%s\n' "$status"
if result=$(run_debug missing.conf 2>&1); then status=0; else status=$?; fi
printf '%s\n' "$result"
[[ $status == 1 && $(sha256sum -- rotate.state) == "$state_hash" && $(inventory) == "$before" ]]
grep -Fq 'missing.log' <<< "$result"
sha256sum --strict -c baseline.sha256
printf 'CP5 missing-file rejection PASS status=%s\n' "$status"
# Actual descriptor behavior on invented files, not actual logrotate rotation.
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import os
p=Path('logs/writer.log'); old=Path('logs/writer.log.1')
with p.open('xb') as f: f.write(b'BEFORE\n')
with p.open('ab',buffering=0) as w:
    inode=os.fstat(w.fileno()).st_ino
    p.rename(old)
    with p.open('xb'): pass
    assert old.stat().st_ino==inode!=p.stat().st_ino
    w.write(b'STALE\n')
    assert old.read_bytes()==b'BEFORE\nSTALE\n' and p.read_bytes()==b''
with p.open('ab',buffering=0) as w: w.write(b'REOPENED\n')
assert p.read_bytes()==b'REOPENED\n' and old.read_bytes()==b'BEFORE\nSTALE\n'
print('CP6 descriptor demonstration PASS old=13 B new=9 B')
# Deterministic copy/truncate interleaving on another private file.
q=Path('logs/copy.log'); a=Path('logs/copy.log.1')
with q.open('xb') as f: f.write(b'BEFORE\n')
with q.open('ab',buffering=0) as w:
    inode=os.fstat(w.fileno()).st_ino
    with a.open('xb') as f: f.write(q.read_bytes())
    w.write(b'BETWEEN\n')  # explicitly model one event after copy and before truncate
    with q.open('r+b') as f: f.truncate(0)
    w.write(b'AFTER\n')
    assert q.stat().st_ino==inode
assert a.read_bytes()==b'BEFORE\n' and q.read_bytes()==b'AFTER\n'
assert b'BETWEEN\n' not in a.read_bytes()+q.read_bytes()
print('CP7 controlled copy/truncate interleaving PASS lost marker=8 B')
PY
# Synthetic retention counts: no real archive deletion here.
timeout 10s /usr/bin/python3 -I - <<'PY'
from collections import deque
from fractions import Fraction
kept=deque(maxlen=2)
expected=[['A'],['B','A'],['C','B'],['D','C']]
for new,want in zip('ABCD',expected):
    kept.appendleft(new); assert list(kept)==want
assert 100*300*86400==2592000000
assert 20+7*40+40+20==360
assert 40+40+6*10+20==160
assert 8+2*3==14
assert Fraction(40,10)==4
assert 4*60==240
assert 3*14==42
print('CP8 retention model and arithmetic PASS cycles=4 retained=D,C')
PY
sha256sum --strict -c baseline.sha256
[[ $(sha256sum -- rotate.state) == "$state_hash" ]]
check_root
# Require exact paths and types; don't recursively delete or follow links.
expected=$(printf '%s\n' 'd ./logs' 'f ./baseline.sha256' 'f ./logs/copy.log' 'f ./logs/copy.log.1' 'f ./logs/demo.log' 'f ./logs/small.log' 'f ./logs/writer.log' 'f ./logs/writer.log.1' 'f ./missing.conf' 'f ./rotate.conf' 'f ./rotate.state' | sort)
[[ $(inventory) == "$expected" ]]
rm -- logs/copy.log logs/copy.log.1 logs/demo.log logs/small.log logs/writer.log logs/writer.log.1 missing.conf rotate.conf rotate.state baseline.sha256
rmdir -- logs
cd -- "$HOME"
[[ ! -L "$lab" && $(stat -c '%d:%i' -- "$lab") == "$identity" && -O "$lab" ]]
rmdir -- "$lab"
[[ ! -e "$lab" && ! -L "$lab" ]]
printf 'CP9 baseline and guarded cleanup PASS\n'
)
```

### 9.1 Expected and actually observed reference results

E on Debian 13.3, logrotate 3.22.0, Bash 5.2.37, Python 3.13, ordinary UID 1000 with zero effective/permitted capabilities. Time and private paths are environment-specific; outputs below are selected observations rather than complete transcripts. The debug status is actual execution, but the file operations shown in debug messages are proposed only.

| Checkpoint | Expected and observed outcome | Evidence class |
|---|---|---|
| CP1 | Ordinary user, fresh private 0700 fixture; space/inode admission | E |
| CP2 | demo.log = 2,048 bytes (128 × 16); small.log = 6 bytes; four input digests recorded | E |
| CP3 | Debug status 0; absent state remains absent; no new file/changed digests | E |
| CP4 | Debug status 0; demo selected, small skipped; pre-existing synthetic state and file inventory unchanged | E |
| CP5 | Required missing file yields status 1; input and state unchanged | E |
| CP6 | Old inode retains BEFORE and STALE (13 bytes); newly opened active path has REOPENED (9 bytes) | E on synthetic files |
| CP7 | Original inode retains AFTER (6 bytes); archive has BEFORE (7 bytes); BETWEEN (8 bytes) in neither | E, deliberately ordered simulation of mechanism |
| CP8 | Four modeled generations A,B,C,D; retention 2 keeps D,C; seven arithmetic assertions | S and I |
| CP9 | Four baseline digests and state digest unchanged; exact known inventory removed; fixture absent | E |

Example selected diagnostic text (E): `log needs rotating` for demo; `log does not need rotating (log size is below the 'size' threshold)` for small; `error: stat of .../logs/missing.log failed: No such file or directory`. The tool also prints prospective renames and new-file attributes in debug mode. Verify by file counts and digests, not by reading those statements as completed actions. A future implementation may vary wording; consult local manual and record mismatch rather than hiding it. Debug reads may change atime; unchanged digest and inventory do not prove zero metadata accesses or zero device writes. No syscall trace performed.

Why the two demonstrations matter: the first shows an existing open append descriptor stays attached to the old inode, even after a new file with the same name exists. Explicit close and reopen makes subsequent records land in the new inode. The second inserts a known write after copying but before truncating. The gap marker is lost exactly as predicted. These are controlled ordinary filesystem operations, not real logrotate rotation or concurrent performance measurements. Never perform them on a real log.

If a checkpoint fails: stop and record status, exact failing condition, versions and sanitized private output. Do not proceed to a destructive cleanup until the recorded identity and complete expected inventory are checked; if unknown files appear leave the fixture and seek authorized help. Do not remove the debug flag or use a force flag to make tests pass. Repeat in a new admitted fixture only after understanding the failure. A passed CP8 does not satisfy the live retention gate.

## 10. Supervised disposable guest workflow and engineering applications (V)

**Pending live gate.** A trusted disposable Linux VM, a dedicated unprivileged account, verified snapshot/restore procedure and approval for private rotation are required. Complete relevant Lesson 38 backup and Lesson 47 custom-service prerequisites before live service work. No host system changes or real service logs. Do not run guest workflow without explicit authorization and isolation. Use no hooks, no global config, no scheduler changes, no real process signaling, no force flag, no broad wildcards. The guest exercise may use the actual logrotate binary; the local debug exercise above cannot replace it.

| Guest checkpoint | Action and independent acceptance evidence |
|---|---|
| G1 Admission | Record guest identity, distribution, logrotate version, ordinary user capabilities, approved fixture location, baseline disk and inode headroom, independent recovery plan. Verify no external writers or links. |
| G2 Prepare | Create a *new* private 0700 fixture with `logs/demo.log` mode 0600. Use exact pathname and a freshly named private state file; config only that target with `size 1k`, `rotate 2`, `compress`, `delaycompress`, `create 0600`, `notifempty`, `nomissingok`, `nodateext`. Record mode/uid/gid, inode, expected event bytes and digest. Close all writing handles. |
| G3 Debug | From the private fixture, inspect the explicit config; run `logrotate -d -s "$PWD/rotate.state" "$PWD/rotate.conf"`. Verify it proposes the intended target and leaves files/state unchanged. If threshold not met, write a bounded synthetic payload, not `-f`. |
| G4 Execute first cycle | Only with approval and after repeating path/identity checks, use `logrotate -v -s "$PWD/rotate.state" "$PWD/rotate.conf"` with a closed-writer synthetic log larger than 1 KiB. Verify successful status, new active file, distinct inode, `.1` exact original bytes, metadata and state creation. Any unexpected archive name, missing file or extra output stops the experiment. |
| G5 Exercise repeated cycles | Use known 2 KiB distinct deterministic payloads B, C, D, one at a time; explicitly open current file, append approved synthetic bytes, close; repeat debug then actual rotation after checking eligibility. For each cycle compare expected inventory; after four successful cycles numeric layout should normally contain active, `.1` = D plain, `.2.gz` = C compressed; A and B no longer retained. No force needed for size-only policy. Preserve expected source bytes independently outside the rotating set in same private fixture. |
| G6 Verify archive content and retention | Admit exact regular archive path, bounded sizes and no links; use `gzip -t` on own `.2.gz`, decode to separate new private file using `gzip -dc` with resource limits, compare expected C bytes with `cmp` and SHA-256; `.1` must match D. Check uid/gid/mode/size and intended event timestamps, not names alone. Record state and exact known inventory after each cycle. |
| G7 Writer behavior and journal accounting | In the same authorized guest use a separate synthetic file and repeat Section 9 descriptor experiment, or coordinate a dedicated controlled test writer with explicit close/reopen and observe marker before/after actual rename rotation; only that writer, no service hooks. Prove old/new inode and marker destinations; close it. On the guest only run `journalctl --disk-usage` if present and allowed; record numeric usage and status only, no actual records. Explain active + archived scope and distinguish from `du`/`df`. |
| G8 Closeout | Verify original expected marker coverage, known expiry, state/permissions and no unintended changes, document remaining gaps. Do not attempt recovery by modifying real logs. Remove only admitted owned fixture paths after checking identity and inventory, or preserve authorized evidence in a separate protected store. Verify absence and record actual cleanup. |

For G2, use the same strict path checks as Section 9 and construct the config using the absolute admitted root; the abbreviated commands in the table are steps within the authorized workflow, not standalone permission to run. Do not reuse Section 9's state file after its cleanup. Size rules are evaluated on invocation; scheduler cadence is not tested here. Compression may fail, dates may collide under different policy, and state may advance on partial failure; never assume retries are harmless. If the installed version cannot execute the expected policy, report P and remediation rather than improvising. Writer live integration, actual retention enforcement, journal disk accounting and recovery remain pending until evidence is recorded.

### Industry case study A — AI inference service

A service logs request latency, error codes and token counts but must not store raw prompts, credentials or generated customer content. A bounded local retention policy handles near-term investigation; sanitized centralized telemetry provides approved longer history. Check event size and rate under peak retry load, isolate log storage from model cache, define alerts before free-space exhaustion, and use writer-supported reopen without restarting healthy workers unnecessarily. After a deployment, compare known correlation IDs and health checks across the generation boundary. A single `ready` record is insufficient; record latency/error metrics separately. Trade-off: higher event granularity helps incident diagnosis but consumes I/O, CPU, storage and privacy budget. Use sampling only where approved and record its effect on coverage.

### Industry case study B — data engineering batch jobs

A nightly ETL worker records dataset version, batch ID, schema outcome, row counts and error categories, not raw personal rows. Size-only rotation might expire logs before a delayed reconciliation run; count and time coverage must both be verified. Keep a separate authoritative run manifest and verified outputs, rather than assuming logs prove data completeness. When a job retries, avoid duplicate counting across archives. Compression may reduce hot storage but costs CPU during the batch window. Recoverability needs verified independent copies of approved run metadata and results (Lesson 38), not just local `.gz` files.

### Industry case study C — platform/SRE fleet

Many nodes forward journals into a common service. A node's local policy must survive temporary network outages while avoiding local disk pressure. Bound producer rate and buffering, monitor dropped events, and establish a separate forwarding backlog policy. A file-based collector that follows names versus descriptors can duplicate or skip records during rotation; test sequence IDs across reopens and collector restarts. Align local retention, centralized archive and incident preservation. A log disk full can impair unrelated services; measure capacity for compression and temporary overlap as well as normal steady state. Avoid concurrent schedulers and uncontrolled root hooks.

### Industry case study D — model training and MLOps

A training job emits loss, learning rate, checkpoint identifiers and GPU utilization. High-frequency debug tensors can make logs enormous and may leak training examples. Separate scalar telemetry from model checkpoints and data artifacts; local log retention is not checkpoint backup. Archive only approved reproducibility metadata, compress closed generations when beneficial, and verify expected run IDs and checkpoint references independently. A stale descriptor may fill a rotated generation while the active filename looks empty, misleading a naive monitoring script. Measure active and old file identities and storage usage. Choose supported application-native rotation or coordinated reopen instead of risking copytruncate loss for lineage.

## 11. Independent exercises (unsolved)

Complete without copying expected results or relying solely on an AI answer. Predict before observing; use only approved synthetic fixtures and local manuals. No state change outside a dedicated fixture. All live operations require Section 10 admission; if unavailable, record P and answer conceptual aspects.

1. Draw a file-based logging pipeline and a journal-based pipeline. Explain what data is written by each component, and why filenames differ across Debian-family and RHEL-family installations.
2. Classify ten hypothetical record fields as permitted operational metadata, sensitive data requiring restriction, or fields that should not be logged under a chosen fictional policy. Explain why a compressed file is not protected by compression.
3. Given a daily rule plus minsize, and a daily rule plus maxsize, construct a time/size decision table with six conditions. Explain precedence when `size` is also present and why the invocation cadence matters.
4. Propose a fixture-only policy for three retained archives and a known 1 KiB threshold. Explain every directive; write an exact debug command using isolated state. Run only after private admission and compare file count/digests before/after.
5. Change the synthetic input to a 2,048-byte and a 900-byte log in a newly reviewed fixture. Predict which one is selected. Verify debug status and recorded state absence or preservation. Do not perform actual rotation locally.
6. Given active inode 101 and archive inode 99, trace rename/create and an old append descriptor through two writes and a reopen. Explain what a name-following reader and descriptor-following reader might observe.
7. Reconstruct the copy/truncate timeline with two known interleaved writes, one before and one after the copy boundary. Identify which can be lost and why a non-append descriptor adds another concern. Use a paper model or an approved private fixture; do not race real processes.
8. Calculate daily serialized log volume for 250 events/s, 480 bytes/event and four workers; report decimal GB and binary GiB. Estimate an independent archive budget and state assumptions.
9. Calculate overshoot for a 64 MiB threshold checked every three minutes at a bounded 6 MiB/min. Recalculate after a missed scheduler interval; propose a separate capacity alert.
10. Design a 48-hour history policy with burst size rotations and count-based expiry. Estimate hot, compressed, temporary and margin components, include inode needs, then show a case where a nominal count does not satisfy duration.
11. Diagnose the following synthetic symptoms: archived file grows, new file empty, `df` low but `du` small, lock busy, missing log tolerated, compressed archive fails integrity check. Specify non-destructive observation, likely cause, stop condition and who authorizes remediation.
12. In an admitted guest, carry out G1–G8 with different fixed marker payloads. Produce a table of cycle, status, active inode, archives, digests, mode/owner/group, expected retention and actual time coverage. If no guest, submit plan with P for each unexecuted action.
13. Draft a short operational runbook for an inference service, including a no-go gate, approved reopen method, log classification, archive retrieval, recovery objectives, independent evidence and rollback limitations. Defend it aloud without notes or AI-generated commands.

## 12. Evidence, mastery verification and curriculum handoff

### 12.1 Evidence record template

| Evidence field | Learner entry |
|---|---|
| Environment and utility versions | Distribution, logrotate, shell, ordinary identity, capability admission |
| Safety scope | New fixture identity, absolute path, approved operations, no external writers |
| Prediction | Eligibility, status, state creation, inode/marker outcomes, retention count |
| Before | Path/type/count/mode/owner/group, sizes, digests, space/inode headroom |
| Exact command or model | Capture flags, isolated state path, synthetic marker definitions |
| Actual result and status | E/S/I/D/P labels; include relevant sanitized diagnostics |
| After | Compare counts, bytes, digests, inode identity, state, archive coverage and metadata |
| Discrepancy / diagnosis | Expected versus observed; not an unexplained retry |
| Cleanup / recovery | Confirm identity and inventory; no unrelated mutation; independent guest restoration evidence if applicable |
| Remaining uncertainty | Native journal accounting, live retention/rotation/reopen, version differences, representative capacity |

### 12.2 Proposed 20-point mastery rubric

| Area | Points | Evidence required |
|---|---:|---|
| Explain log sources, `/var/log` conventions, journal distinction | 3 | Correct source/collector/sink model and no universal file assumptions |
| Explain rotation policy and state | 4 | Correct time/size semantics, count/duration, debug versus actual, metadata |
| Reason about writer identity and copytruncate | 4 | Explain inode and reopen; trace loss window; safe mechanism choice |
| Independent storage/retention calculations | 3 | Correct units, peak allowances, count/time mismatch and limitations |
| Practical local evidence | 3 | All applicable CPs verified, safe scope and cleanup; pending utility gap cannot be marked passed |
| Guest retention/writer and recovery judgment | 3 | Actual G1–G8 evidence including content and archive retrieval, or P if unavailable |

Suggested mastery gate: at least 16/20 **and** all safety-critical requirements, local execution (where tool available), and actual guest evidence completed. A score cannot compensate for unsafe actions, invented evidence, wrong-source interpretation, missing restore/writer verification, or uncompleted live requirements. A learner may progress with explicitly permitted conditional theory readiness; do not claim unconditional practical mastery until guest evidence is independently checked. Explain why a successful debug command is not a rotation; why rename doesn't change an open descriptor; why `rotate 7` is not seven days; and why an archive is not necessarily a backup. Repeat the lab from a clean admitted fixture and defend your own results.

### 12.3 Downstream integration

- [Lesson 47](47-custom-systemd-service-unit-configuration.md) reuses logging destination, runtime identity and controlled service markers; do not create production units from this lesson.
- [Lesson 31](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) and [Lesson 32](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) own scheduling cadence and independent job-execution verification.
- [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) owns backup/restore acceptance; [Lesson 40](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) reuses maintenance and restart decisions.
- [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md) integrates scoped service evidence; [Project 02](../Projects/02-local-service-operations-and-log-retention-runbook.md) integrates policy, retention, and independent writer verification.
- [Mastery assessment](../mastery-assessment.md) will evaluate cross-topic judgment. The paths preserve the original tree; downstream content may not yet exist.

**Finish condition:** You can select a rotation strategy based on measured growth, supported writer behavior and retention obligations, predict its consequences, verify the actual result independently, and explain what remains unverified. Completing a local debug lab alone does not authorize live log administration.
