# Project 02 — Resumable Dataset and Model Artifact Transfer Workflow

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`  
**Type:** Independent integrated practical project with guided planning checkpoints  
**Suggested effort:** 5–8 active hours after prerequisite labs, excluding VM provisioning, remediation and review. This is a planning estimate, not a deadline or a mastery threshold.

## 1. Engineering brief and problem statement

A data/ML engineer must move a versioned dataset and a synthetic model artifact from a development workstation to an authorized remote Linux server. A transfer may stop before completion, a second attempt may encounter partial data, a new version may have exactly the same size as the old one, and a receiver may contain unexpected or corrupted files. Consumers must never interpret incomplete or unverified files as a usable dataset or model.

Design, implement, test and document a small Bash-oriented workflow that transfers immutable source versions using verified SSH, detects failure, recovers a controlled interrupted transfer, independently verifies the complete receiver file set and publishes only validated versions. Preserve the preceding good output even when a subsequent transfer fails. The project is not a full solution to copy: use the preceding labs for command mechanics and independently construct your orchestration, verifier, failure handling and evidence.

| Stakeholder | Need | Engineering consequence |
|---|---|---|
| Data engineer | Predictable dataset version and rows | Trusted manifest, parser checks and complete inventory |
| ML engineer | Correct artifact bytes after recovery | Full digest against immutable source; no inference or model loading |
| Administrator | Authorized traffic and controlled resources | Private lab, verified SSH, ordinary account, bounded transfers |
| Consumer | No incomplete visible version | Private staging, independent gate and unique publication |
| Reviewer | Reproducible proof rather than screenshots | Actual statuses, independent checks, negative cases and runbook |

Transport security, resumption, integrity, provenance and publication are distinct. SSH protects the transport and authenticates the intended endpoints when correctly configured. A recovered transfer may have correct or incorrect contents. A hash matches bytes against a reference, not the trustworthiness of an arbitrary reference. A successful rename can provide atomic visibility within a filesystem but does not by itself guarantee crash durability. A copy is not a proven backup until recovery is demonstrated.

Do not use real datasets, proprietary weights, confidential logs, cloud buckets, public servers, paid APIs, GPUs or large network transfers. The binary file is deliberately meaningless; never load or execute it as a model.

## 2. Learning objectives and prerequisite admission

By completion you should independently be able to select a transfer mechanism, calculate resource needs, prepare versioned immutable fixtures, define safe paths, verify remote identity and permissions, distinguish a failed transport from a failed integrity check, recover with stable input, compare incremental behavior, prevent unsafe publication and defend the reproducibility of your results.

Reuse knowledge from `00-Stage-1-Overview/` (safety and evidence), `01-Linux-Fundamentals-and-Command-Line/` (Bash variables, quoting, streams, exit codes and process management), `02-Linux-Filesystem-and-System-Administration/` (ownership, storage, permissions, local rsync, checksums, backup) and `03-Linux-Text-and-Data-Processing/` (CSV parsing, validation, manifests, reliable publication and provenance). Do not repeat their full curricula. Demonstrate prerequisite skills independently before the dependent milestone.

| Reference | Capability to reuse |
|---|---|
| [Labs guide](../Labs/README.md) | Environment tiers, admission, evidence and cleanup |
| [Lab 01](../Labs/01-interface-route-and-dns-diagnosis.md) | Resolve and route only to approved endpoint |
| [Lab 04](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) | Independently verified host key and fresh key authentication |
| [Lab 05](../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Transfer, dry run, partial recovery, manifest verification and publication mechanics |
| [Lab 08](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) | Units and measurement limits; no benchmark or capture required here |
| [Lesson 17](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | Independent host trust |
| [Lesson 19](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | Dedicated SSH profile |
| [Lesson 21](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Safe remote argument handling |
| [Lesson 27](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Layered diagnosis |
| [Lesson 22](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | SCP/SFTP selection and limitations |
| [Lesson 23](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | Quick-check, delta transfer and recovery |
| [Lesson 31](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | Throughput interpretation |
| [Project 01](01-secure-remote-linux-engineering-workstation.md) | Existing secure workspace and recovery approach |

A partial checkout may not contain every prerequisite or scheduled downstream file. Obtain the original missing lesson when required; a valid link name is not evidence of mastery. Lab 04 revokes a temporary credential; never assume it remains authorized. Use an independently verified still-authorized identity, with the approved management/transfer profile, not the forwarding-specific profile of Lab 06. Project 01 may have restored or removed its test environment: re-admit rather than assuming access persists.

Readiness questions (answer before running): What does `ssh` verify? How do file size, modification time and SHA-256 differ? Why must an interrupted file remain outside publication? How will you distinguish a local timeout from a stopped remote receiver? Explain why a manifest delivered alongside a corrupted artifact is not an independent oracle. Show a quoted path argument, a recorded nonzero exit and an exact-byte comparison on an owned sample.

## 3. Requirements specification

Maintain an independent requirements register and assign each implementation/test/evidence a traceable ID. The following minimum contract is not a pre-filled completion record.

| ID | Functional requirement |
|---|---|
| F01 | Define transfer direction, version contract, allowed paths and expected inventory. |
| F02 | Prepare synthetic immutable sources and trusted source manifests before transfer. |
| F03 | Admit source/destination ownership, available capacity, route and verified SSH. |
| F04 | Demonstrate SCP and SFTP small-file upload/download and independent comparisons. |
| F05 | Use rsync over SSH with reviewed dry run, explicit scope and no deletion. |
| F06 | Demonstrate unchanged-version replay and changed-version incremental behavior. |
| F07 | Interrupt one owned bounded transfer, inspect actual partial or no-partial state and recover the same stable version. |
| F08 | Verify complete expected file set, sizes, CSV contents, full digests and required metadata. |
| F09 | Detect corruption, unexpected names, unsafe paths, unavailable source and incomplete transfer. |
| F10 | Publish only verified complete versions under unique paths and preserve prior valid output. |
| F11 | Implement reproducible Bash-oriented automation, explicit status handling and bounded retries. |
| F12 | Record provenance, transfer evidence, diagnostic runbook, cleanup and recovery proof. |

| ID | Non-functional requirement | Measurable constraint |
|---|---|---|
| N01 | Authorization | Two isolated admitted VMs, explicit endpoints and ordinary user; no public traffic. |
| N02 | Confidentiality | Verified SSH host key, approved credential, no secrets in logs, no agent forwarding. |
| N03 | Scope | Fixed names, private owned directories, no traversal, broad glob or symlink use. |
| N04 | Resource budget | 4 MiB maximum single recovery artifact; one active transfer; low rate and finite deadlines. |
| N05 | Integrity | All expected file digests equal independent trusted oracle; exact expected file set and CSV records. |
| N06 | Reliability | Failed or uncertain attempt cannot publish; one approved recovery retry per scenario. |
| N07 | Recoverability | Previously verified version retained and independently rechecked after failure. |
| N08 | Reproducibility | Commands/options/versions, UTC, exact scope and results recorded without secrets. |
| N09 | Maintainability | Separate preparation, transfer, verification, publication and cleanup logic; clear status meanings. |

No scoring percentage replaces a mandatory safety or correctness requirement.

## 4. Environment, tools and resource planning

Path R (required for full practical acceptance): Tier B two disposable local Linux guests, private isolated virtual switch, authorized ordinary accounts and independent console access. Use already approved SSH service; do not install or change firewall/SSH configuration to bypass a failure. Any administrative provisioning must follow Tier C recovery policy in the labs and be performed separately by an authorized administrator. Path L (fallback): an ordinary user in an authorized Linux workspace, separate source and receiver directories on the same host; only local rsync, verification and publication tests are possible. Path C: conceptual plan and calculations where tools are absent. Neither L nor C proves remote transfer competence.

Illustrative IP addresses `192.168.56.10/24` client and `192.168.56.20/24` server are not automatically authorized. Confirm actual assignments independently; no bridge to a real LAN, public routing or exposed port forwards. No external connectivity is required. Verify private IP and route and, if name used, the exact approved name-resolution result. Reuse Lab 01 and Lab 04; only the known server SSH endpoint may be probed, not a range of ports.

| Tool | Required use | Environment notes |
|---|---|---|
| Bash, GNU core utilities, `find`, `stat`, `df`, `du`, `cmp` | Paths, bytes, ownership, capacity, evidence, status | Check installed options; GNU vs BSD differs |
| `sha256sum` | Independent source/receiver digest | Verify both installations; do not trust arbitrary checklists |
| `ip`, `getent`, optional `nc` | Read-only network inventory and bounded approved connection probe | Missing capabilities do not justify escalation |
| OpenSSH `ssh`, `scp`, `sftp` | Remote connection and transfers | Modern SCP uses SFTP by default; record actual versions |
| `rsync` | Dry run, incremental transfer and recovery | Both remote ends need compatible installations |
| Python 3 standard library | Provided fixture generation and CSV parser example only | Not an advanced Python programming assessment |
| GNU `timeout` | Bound owned commands | Local deadline alone cannot prove remote termination |

Check tool availability locally and from the verified server console. Do not install tools inside a restricted environment without permission. WSL/container filesystems may differ in ownership, metadata, mounts, routes, namespaces and localhost semantics. Avoid Windows-mounted/shared folders and production directories for this project. If the VM lacks a tool, record the blocked gate and use the appropriate fallback; no alternative protocol bypassing security.

### 4.1 Private source workspace (guided admission)

Run in a dedicated ordinary-user Bash shell. Inspect `$HOME` and the filesystem before creation; abort if not an approved private Linux filesystem. Create a fresh root, never reuse a previous run directory. Keep all project-generated data under it; the original SSH profile may live in another independently approved private directory.

```bash
(
    set -eu
    [ "$(id -u)" -ne 0 ]
    umask 077
    project=$(mktemp -d "$HOME/linux-transfer-project.XXXXXXXX")
    chmod 700 "$project"
    printf 'workspace=%s\n' "$project"
    stat -c 'owner=%u mode=%a type=%F' "$project"
    df -Pk -- "$project"
)
```

The subshell intentionally does not export a variable for later commands. After reviewing the printed path, enter the exact verified path in your dedicated shell and set `PROJECT_DIR` to it. Do not parse arbitrary command output with `eval`. Confirm ordinary-user UID, physical path, owner and permissions. On server create a separate unique receiver root through the independently verified console, on one filesystem, under the dedicated account. Do not reuse `/tmp`, global shared directories or previous project staging. Never store the only recovery credential in this workspace. Use literal known filenames with quoted absolute paths; prefer a conservative ASCII name set and reject whitespace/metacharacters in machine-generated remote control paths for this exercise. A path containing spaces may be handled by appropriate quoting in real workflows; the deliberate lab restriction simplifies remote-shell and SFTP parsing. Do not interpolate arbitrary user input into remote shell commands.

### 4.2 Capacity and timing estimates

Inspect `df -Pk` on each relevant filesystem and measure actual files with `stat` and `du`. `df` reports available filesystem blocks, not a guarantee against quotas, concurrent writes or reserved space; `du` measures allocated space, which can differ from logical file sizes. For planning use a conservative proposed minimum of 32 MiB free per filesystem after considering existing retained artifacts, partials, temporary receiver reconstruction, round-trip copy, corrupted test copy, manifests and logs. If actual need exceeds this margin, do not proceed until capacity is reviewed. Do not fill the disk to demonstrate errors. Two version directories each containing a 4 MiB binary plus 17-byte CSV need 8,388,642 logical bytes before partials and metadata; adding three more 4 MiB scratch copies gives 20,971,554 bytes. 32 MiB is 33,554,432 bytes; remaining theoretical margin is 12,582,878 bytes. Actual allocation and overhead vary. No requirement to create all scratch copies simultaneously.

Rate is useful bytes per second in this simple model; convert binary and decimal units explicitly.

- 4 MiB = 4 × 1,048,576 = 4,194,304 bytes = 33,554,432 bits.
- 512 KiB/s = 524,288 bytes/s = 4,194,304 bits/s ≈ 4.194 Mbit/s.
- Ideal full transfer duration = 4,194,304 ÷ 524,288 = 8 seconds. A two-second controlled stop is expected to precede completion at the target rate, but actual buffering, pacing and overhead vary.
- If 1 MiB of useful matched blocks is actually reported, 3 MiB of literal data remain; ideal literal-data time is 6 seconds. Do not infer these figures merely from the partial-file size.
- SCP/SFTP `-l` uses Kbit/s, not KiB/s; a conservative limit of 4000 Kbit/s is about 500,000 bytes/s in decimal units. Confirm installed semantics; this is separate from rsync `--bwlimit=512` (KiB/s by default). Neither implies a strict wire-rate cap.

Use one stream, one transfer at a time, no high-volume traffic, default no compression for the base comparison, per-command normal transfer deadline 30 seconds plus at most 2 seconds termination grace, one deliberate interruption around 2 seconds, one recovery attempt after explicit review. Count dry runs, failed requests and remote control checks in the scenario register; at most ten active attempts per scenario, then stop and review. Bound the small source and control files; no public throughput test, no traffic-control mutation, no GPU use. Never increase timeouts or retry counts indefinitely just to obtain a preferred result. Record actual elapsed time separately from estimates; application transfer bytes and rsync matched/literal counts are not packet-level wire measurements.

## 5. Architecture, trust boundaries and state model

```text
Client VM (ordinary test account)             Server VM (ordinary test account)
  immutable source/v1 and source/v2            private receiver root (same filesystem)
  trusted control manifests                     staging/attempt-id/
  authorized transfer SSH profile   ==SSH==>    .rsync-partial/ (known recovery only)
  independent comparison            <==SSH==    verification of exact file set
                                                 reviewed publication gate
                                                 published/v1  (preserve)
                                                 published/v2  (new unique path)
  sanitized local evidence  <--- approved small verification records
  independent console of each VM: identity, process and recovery inspection
```

Data path is an approved push from the client to the server. A pull for round-trip comparison goes into a different fresh local directory, never back into source. Control manifests remain separately trusted: generate on source before transfer; if copied to server, compare their digest/contents through the independently verified console before using them as an oracle. Do not allow a staged file to replace a control manifest. SSH verifies server identity, not every file's provenance. The only writer of any active staging/publication directory is the admitted project account and its one owned transfer; exclude other processes, symlinks (including path ancestors), hard-linked files, mount surprises and concurrent writers. This is a trusted isolated lab, not a sandbox for adversarial filesystem races.

| State | Required evidence | Allowed next action |
|---|---|---|
| Prepared | Immutable source, trusted version and capacity | Reviewed preview |
| Previewed | Exact path, itemized changes, no deletion | One actual transfer |
| Transferring | Known attempt and destination | Observe or deliberately interrupt owned command |
| Interrupted/unknown | Nonzero/unknown status and receiver inspection | Quarantine; review stable source and owned process termination |
| Received/unverified | Actual transfer result, no active writers | Independently validate full inventory |
| Verified | Complete exact contract, fresh recheck | Reviewed new-version publication only |
| Published | Unique version, post-publication verification | Preserve and document; next version gets new staging |
| Rejected | Reason and retained previous good version | Remediate separately; no publication |

No direct transition from interrupted or unknown to published. If transfer status was lost but bytes happen to match, record the ambiguity and perform a fresh approved stable-version verification/replay with recorded status before acceptance. If publication command outcome is uncertain, inspect both exact paths and original versions through the console; do not blindly repeat a rename.

## 6. Milestone A — requirements, fixtures and trusted manifest

Create a run ID and choose exact paths. A suggested learner workspace organization (not extra curriculum files):

```text
source/v1/records.csv
source/v1/model-demo.bin
source/v2/records.csv
source/v2/model-demo.bin
control/                      # trusted per-version manifests, not transfer staging
roundtrip/                    # fresh local downloads, never source
receiver/staging/             # remote root, or local fallback equivalent
receiver/published/           # remote root, or local fallback equivalent
scripts/                      # learner implementation
reports/                      # sanitized evidence
```

The project uses a **two-data-row CSV**, not Lab 05's one-row CSV. Define schema `id,value`, integer IDs 1 and 2, exact newline-terminated UTF-8/ASCII bytes. Version v1 values are 5 and 8. For v2 change only the second value to 9; keep the binary content identical. Each CSV is 17 bytes. Each binary is 4 MiB, fixed deterministic synthetic bytes, no actual model serialization. Version v2 is a separate source directory with its own manifest. Keep sources immutable by operational policy and recheck them before retries; mode 600 is private but does not prevent the owner writing. Make a new source version instead of editing a previous one. The only cap-sized active transfer experiment targets the binary by itself; transfer the CSV separately before/after it. Do not exceed 4 MiB of source payload per controlled transfer command; small control/manifest transfers are separate bounded scenarios.

### 6.1 Provided fixture (input, not a project solution)

The following generator is intentionally supplied so everyone can compare the same expected records and bytes. It creates fresh `v1` and `v2` source directories below a new `source/` directory. Run only in an admitted empty project root as ordinary user; if source already exists, stop. On any failure leave incomplete inputs unaccepted and inspect; don't reuse blindly. It does not implement transfer, manifests, resume, verification gates or publication.

```python
import hashlib
import os
from pathlib import Path

if os.getuid() == 0:
    raise SystemExit('Use an ordinary authorized account')
os.umask(0o077)
root = Path('source')
root.mkdir(mode=0o700, exist_ok=False)
for version, data in [('v1', b'id,value\n1,5\n2,8\n'),
                      ('v2', b'id,value\n1,5\n2,9\n')]:
    dest = root / version
    dest.mkdir(mode=0o700, exist_ok=False)
    with (dest / 'records.csv').open('xb') as f:
        f.write(data)
    with (dest / 'model-demo.bin').open('xb') as f:
        # 131072 distinct 32-byte digest blocks; deterministic, not a model.
        for index in range(131072):
            f.write(hashlib.sha256(b'linux-net-project02:' +
                                  index.to_bytes(4, 'big')).digest())
    for name, expected in [('records.csv', 17), ('model-demo.bin', 4194304)]:
        file = dest / name
        if file.stat().st_size != expected:
            raise SystemExit('Unexpected fixture size; stop')
        print(version, name, expected)
```

Save as `make-fixture.py` in your owned root, review, run with Python 3 and capture exit status. No shell downloading or executable artifact loading is needed. Use Python only as a supplied fixture mechanism. Before manifest generation verify source file count, types, links, ownership, modes and size. Keep the generator's version or digest as part of provenance. Record UTC creation time, source version, relative filename, byte count and SHA-256 for each expected file. Maintain source path and transfer direction in a private run register; redact local identity/path details in a portfolio copy. Source content hashes need not differ for every file across versions; identical binary bytes are expected.

### 6.2 Independent trusted manifest task

Implement the manifest generation yourself using your earlier local hashing and structured-data knowledge. Define a strict tab-separated schema (`version`, `path`, `bytes`, `sha256`, `created_utc`) with exactly two rows per version, and a separate standard `sha256sum` check file with exactly two approved relative filenames. Generate both before transfers. Confirm both describe the same version, file set, byte counts and digests. Use a fresh private control directory, exclusive creation, no blind overwrite. Use exact UTC timestamp with calendar/time validation and consistent interpretation; note that a timestamp is provenance metadata, not proof of source authenticity or synchronized clocks. Do not accept paths containing absolute prefixes, `..`, slash, newline, leading option syntax or duplicate entries; exact basename allowlist is stronger than general string sanitization. Validate manifest shape, duplicate/missing/extra entries, digest format, numeric size, version and trust against your independent oracle before `sha256sum -c` reads filenames. Never run a check command on an arbitrary downloaded list. Retain the trusted source manifest separately from receiver staging. Independently calculate the source digest using another implementation or compare with a trusted original manifest, not by hashing only the copy and declaring that digest correct.

Acceptance checkpoint: source file inventories match the contract, v1 and v2 CSV hashes differ despite identical lengths, both binary hashes match, manifests are independently trusted and preserved. No transfer starts if any check fails.

## 7. Milestone B — secure connection and small-file transfers

Before any active network action record authorized host, address, port, username, intended route, purpose, scope, approved credential, expected host fingerprint from independent console and expiration of authorization. Confirm client/server private isolation and receiver account ownership. Verify actual interface and `ip route get` for the one approved peer; use `getent` only for approved names if needed. Check intended server listener and ordinary account on its console. Reuse Lab 04's strict checking, known-hosts, explicit identity, no password fallback for unattended mode, no agent forwarding and no connection multiplexing during fresh authentication tests. If the identity is encrypted use an approved dedicated agent with time-limited key; never embed passphrases or secrets in Bash, environment dumps or logs. Avoid `ssh-keyscan` as independent trust, unverified key acceptance, or disabling host checking. Stop on changed fingerprint and investigate using independent console. Record actual SSH exit code and expected user marker; do not use an existing multiplexed connection as proof of fresh authentication.

Inspect receiver directory: exact approved physical path, no symlink ancestors or unexpected mount, owner UID equals admitted server account, mode 700, empty staging, available capacity and separate control/publication roots. Preserve any previous verified version and never stage inside it. Scope all remote operations to a literal admitted path; no root, no recursive chmod/chown, no `--delete`, no wildcard shell expansion. Review local `ssh -G` output selectively rather than publishing raw paths or configuration. Keep transfers separate from privileged change exercises.

### 7.1 Tool-selection decision

| Mechanism | When appropriate here | Limitation and risk |
|---|---|---|
| SCP | Small known-file full copy in either direction | Modern OpenSSH normally uses SFTP protocol; a successful copy may overwrite a destination unless your workflow prevents it; no general restart/resume workflow |
| SFTP | Explicit interactive/batch put/get and listing | Batch parsing differs from Bash; resuming (`reput`/`reget` or supported option) assumes matching partial content; unsafe prefix yields corruption |
| rsync over SSH | Repeated synchronization and supported partial recovery | Both ends need rsync; quick check is not full integrity; flags and trailing slash matter; partials and temporary storage required |

Document why you selected each, what metadata flags are needed, which tool reports progress, and how you preserve the source. Do not use `scp -O` or disable verification just for compatibility. Consult the installed manual for exact options on each end. `scp -p` and SFTP preservation options may preserve times/modes; ordinary accounts do not necessarily preserve source owner/group across hosts. Define intended receiver UID rather than requiring numeric source UID equality. Use 600 for files and 700 for directories in this project, preserve modification time to the supported/recorded precision when requested, and document filesystem timestamp rounding. Preserve neither broad ownership nor ACLs/xattrs/devices as a default.

### 7.2 Independent small transfer experiments

Create a fresh receiver staging area for SCP and another for SFTP. Upload v1 `records.csv` via each mechanism, download each to a distinct fresh local round-trip path, and compare against original with `cmp` and full digest. Use approved profile, supported rate cap, explicit source/target path and external deadline. Use SFTP batch mode for reproducible test with authorized noninteractive identity; no failure-suppression prefix on required commands. Avoid collision by checking receiver target absence under exclusive writer before starting. The learner writes exact commands using Lab 05 and checks quoting/transport options against local manual. Record actual statuses immediately, bytes, mtime at documented precision, owner/mode, and checksum comparison. A successful transport is not a successful verification. Exercise one negative missing-source transfer using a deliberately absent filename in an owned directory, not another account; confirm no unexpected output or change to previous good copy. Never treat a nonzero code alone as proof of the underlying cause; inspect evidence.

Checkpoint: both round trips independently match, metadata policy satisfied, expected negative attempt did not alter accepted copies, no credentials exposed. If remote utilities absent, describe selection conceptually and keep remote tests pending.

## 8. Milestone C — synchronization, interruption and recovery

This milestone turns individual transfers into a controlled versioned workflow. Preserve Lab 05's safeguards but adapt its one-file verifier to this project's two-file contract; a copied single-file checker cannot establish the complete expected inventory. Use rsync over verified SSH, not an rsync daemon or anonymous transport. Record actual client and receiver versions. Configure an approved remote-shell wrapper as taught in Lab 05, with fixed dedicated SSH profile and no arbitrary interpolation. Validate both local and remote path operands before any dry run. The approved SSH alias is `lab-server` only if independently confirmed in this environment. Never use `eval` to construct commands from manifest fields. Bash arrays preserve local argument boundaries, but the remote shell may parse remote strings again; use the simple allowlisted path contract and supported rsync argument-protection options rather than assuming local quoting is sufficient.

### 8.1 Initial sync and stable replay

Create unique receiver staging for v1. Review an itemized dry run for the exact source contents and intended destination; demonstrate in a separate disposable local example the difference between copying `source/v1/` contents and `source/v1` as a directory. Do not run a broader command against the remote receiver to discover the difference. Use selected regular files per command (CSV first and binary separately to keep the cap); for each record reviewed preview and actual status. Choose metadata flags deliberately (`-t` and `-p` for supported time and mode preservation; consider whether recursion is necessary). Avoid link/device/owner/group copying by default. Use `--partial-dir` in the private receiver stage, `--itemize-changes` and `--stats`, the approved bitrate and deadlines. Do not use `--inplace`, `--append`, `--append-verify`, `--delete`, broad globs, or a force flag to repair a failed transfer. Do not supply `-a` without considering all its bundled attributes. A dry run is a plan, not an executed transfer or an integrity proof.

After actual completion, validate the v1 file set independently, publish per milestone D, and retain this good baseline. For the stable-replay experiment create a fresh **mutable** staging copy from the verified v1 under the admitted receiver account, reverify its manifest and metadata, and preview/replay the unchanged source against this copy. Do not rsync into published v1. Record actual transferred regular-file count, itemized changes, times and selected metadata. Default quick check compares size and mtime; metadata updates may occur even without file-content transfer. Confirm full digests regardless of selected count. If replay transfers more than expected, investigate time precision/options and distinguish content changes from metadata changes. A repeated source version has one intended publication name; replay must not overwrite it.

### 8.2 Changed-version experiment

Create separate v2 staging seeded with a verified mutable copy of the published v1. Use a new trusted v2 manifest; do not use v1's checksum file to approve v2. Review an unchanged-size changed CSV and an identical binary. Run checksum-aware selection (`--checksum` supported by both sides) in the private v2 stage; review and execute only the two fixed files, separately. Demonstrate the changed CSV was transferred and unchanged binary need not be transferred if actual evidence supports that. Compare the full receiver digests and parser results to v2; v1 must remain unchanged. The final v2 CSV has two records but different value, so counts and length alone cannot distinguish versions. If you demonstrate matching mtime with different contents, do so on a separately owned scratch copy and label the experiment; never alter the trusted immutable source to force quick-check behavior. Explain why `--checksum` reads candidate files and can cost CPU/disk I/O, and why it does not replace trusted SHA-256 verification. Hold v2 staging unaccepted until the required independent interruption/recovery and negative checks have been performed. Alternatively complete the recovery in a separate stage then publish the verified recovered v2 as described below; do not silently combine unverified directories.

### 8.3 Controlled interruption and bounded recovery

Use a separate fresh recovery stage for v2 and the exact immutable 4 MiB `model-demo.bin` only. Stage the CSV separately. The binary destination must initially be absent; no pre-seeded complete copy in this recovery stage. If a retained complete basis existed, matched data would not demonstrate reuse of interrupted partials. Inspect capacity, source manifest, exact paths, tool support and approved server process context. Use the same source version throughout. Record start UTC, monotonic elapsed time where available, flags, bitrate, direction and attempt ID. Approve dry run first. Bound the owned foreground transfer around 2 seconds using Lab 05's signal/deadline approach. Do not intentionally break network connectivity, alter firewall, fill disk, kill other processes or unplug VM devices. Local deadline exit 124 usually means timeout; another nonzero or even zero may occur depending on completion and signals. Capture actual status, not a predicted code.

Inspect the receiver independently through the console before retrying. Record partial path, size, status and owner if it exists, or explicitly record its absence. A `--partial-dir` may be removed, retained or never created depending on flags, exit and version. It is not a publishable output. A local timeout does not guarantee remote transfer children have stopped; identify the owned receiver command/process context, verify quiescence with approved scoped checks, and stop if uncertain. Do not signal guessed PIDs or broadly kill rsync. The file size of a partial does not prove an exact byte restart offset or block match. Never append or pad the file manually. If unexpected entry/link or source change appears, quarantine, keep previous publication and stop.

If admitted, re-verify source against the original v2 manifest and review a second dry run with identical stable source and supported partial-directory settings. Rerun once with the normal 30-second deadline. In local fallback use `--no-whole-file` as taught in Lab 05; default local whole-file behavior can prevent delta reuse. Record actual matched and literal bytes, transferred files, bytes sent/received and statuses. If matched data is observed with only the known partial basis, label that observed block reuse. If none is observed, record complete retransmission/restart or reuse unverified. Do not insist on a particular matched percentage or label a full restart as resume. Successful recovery without reuse is acceptable if the restart is supported, bounded, correctly reported and fully verified. If the deliberately interrupted transfer completed, interruption has not been demonstrated; do not fabricate a partial. Stop after the one reviewed retry; further experiments require a new admitted scenario, not a retry loop. If a receiver process continues or the result is unknown, do not publish or remove the stage until it is safe.

A hypothetical SFTP resume using supported `reput`/`reget` is a distinct mechanism: validate the existing prefix against the exact immutable source and then verify full final contents. Do not use it as a substitute for the required rsync interruption test; merely observing a partial length is insufficient. SCP can restart into a separate fresh path, not provide general byte-offset recovery. Explain how each would respond if the source version changes. No interrupted prefix is blindly resumed across versions.

### 8.4 Reporting and compression trade-offs

Define a structured per-attempt row with version, mechanism, direction, attempt ID, start/end UTC, duration, exit status, expected and observed size, partial status, transferred file count, matched/literal data where available, diagnostic category and final verification status. Preserve command status immediately (`rc=$?`) before running another command. If using a pipeline for logs, record transfer and logging status separately using Bash's `PIPESTATUS` immediately after the pipeline, or avoid the pipeline and redirect to a fresh bounded file. A successful `tee` must not mask failed rsync; log failure itself is a failure of evidence. Do not interpret progress percentages as proof of correctness; noninteractive progress presentation can differ. Avoid raw verbose output with credentials or host-specific paths in portfolio artifacts. Record real command/version and a sanitized reproduction command separately.

For compression reasoning, compare the tiny text data (compressible but overhead dominates) with the deterministic digest-block binary (typically poorly compressible). Optional offline comparison of small fixed samples is permitted; do not increase remote traffic just to benchmark compression. Compression may reduce transferred payload but increase CPU, buffering and time; already compressed model artifacts may gain little. SSH and rsync compression are separate choices; do not stack them automatically. Document why the baseline disables extra compression and how an approved future experiment would keep dataset, versions, rate, direction and measurement conditions comparable. Calculate ideal and observed transfer times only from correctly labeled quantities; reported literal/matched bytes are not physical-wire throughput. Storage and verification cost matter even when network payload falls.

Checkpoint: unchanged and changed versions have independent evidence; interruption actually observed or gate explicitly pending; supported recovery is bounded, source unchanged and full final receiver verification required. The recovered v2 stage and ordinary changed-version staging are distinct; select only one complete verified v2 for publication and record which. Retain v1 throughout.

## 9. Milestone D — independent verification, corruption rejection and publication

### 9.1 Design the verification gate

Write your own verifier, using Bash orchestration and the earlier structured-data skills. Its inputs must be the expected version, admitted physical staging path and separately trusted control records. It must fail closed before any publication if an input is missing, ambiguous, invalid or inaccessible. Verify source again and compare manifest trust before using receiver paths. For this bounded exercise all paths are known and no concurrent writers are allowed; do not claim protection against hostile concurrent filesystem changes. Require:

1. Exactly two ordinary single-link regular files `records.csv` and `model-demo.bin`; no symlink, hardlink, subdirectory, partial directory, FIFO, device or extra file. Inspect types without following links. No concurrent transfer, no unexpected path ancestor, mount or directory owner.
2. Exact approved version, two unique expected manifest rows, correct byte counts, lowercase 64-hex digests and valid UTC metadata. Reject missing, duplicate, unexpected, absolute and parent-traversal paths before file access. Reconcile TSV with the trusted `sha256sum` list; do not trust a stage-local manifest. The original local oracle must remain available and protected. Verify expected owner and private mode on both files and directory; compare requested mtime at supported precision.
3. Actual bytes 17 and 4,194,304; check `sha256sum -c` against the trusted list only after exact allowlist validation. Run with working directory set to the exact approved receiver stage. Check exit status and each expected result; no skipping missing entries, no use of `--ignore-missing`. Compare full digests independently to source. Download exact files to new local round-trip paths and compare bytes with `cmp`, or independently observe the server-side verification and compare full digests against source through the verified console. Any check failure blocks publication.
4. Parse CSV using a real CSV parser; require header, row count, order, column count and exact values per version. A line count or string search is insufficient for general CSV. Binary is arbitrary bytes, not an executable or real model; never invoke model loaders. For this fixture validate bytes via digest and count, not ML quality. Record the verifier's own exit status independently of transport status.

The following isolated parser example shows how to reason about the two versions on trusted local fixtures. It is **not** a complete acceptance verifier: it does not inspect links, owner, paths, manifests, hashes, publication or remote state. Run only against the provided ordinary source files in the admitted private project root. Adapt the checks independently to your actual receiver verification contract; do not directly trust user-supplied paths.

```python
import csv
from pathlib import Path

for version, expected in [('v1', [['1', '5'], ['2', '8']]),
                          ('v2', [['1', '5'], ['2', '9']])]:
    path = Path('source') / version / 'records.csv'
    if path.stat().st_size != 17:
        raise SystemExit('Unexpected fixture length')
    with path.open(encoding='ascii', newline='') as f:
        rows = list(csv.reader(f, strict=True))
    if rows != [['id', 'value']] + expected:
        raise SystemExit('Unexpected CSV contract')
    print(version, 'header and two expected records verified')
```

### 9.2 Independent negative cases

Create independent disposable copies in a private scratch directory; never mutate the trusted source or published v1. Alter one byte of a CSV copy without changing its length; verify digest mismatch and reject publication. Also test altered binary copy, extra file, missing file, duplicate manifest row, traversal entry and symlink entry in an owned negative fixture (no target outside the workspace; remove only the owned link). Test that manifest validation rejects unsafe path strings **without accessing them**, e.g. by parsing in a no-read validation stage. Do not execute a deliberately unsafe checksum list or dereference untrusted links. Test a changed-source-version manifest mismatch, unavailable input, existing publication destination and a nonzero/unknown transfer status; all must preserve the previously verified version. Demonstrate incomplete data and unknown status are not equivalent to corruption but both block publication until resolved. Do not repair corruption in place or update a trusted hash to make a failure pass. For each case record injected condition, predicted result, actual status/reason, no-publication proof and preserved v1 full digest. Expected failure is a successful test only when the actual intended failure category is observed, not because any command returned nonzero.

### 9.3 Publication design

A publication destination is a versioned directory on the same filesystem as staging. Independently inspect device IDs of staging and destination parent; cross-filesystem moves may copy/delete instead of rename, so abort rather than claiming atomic publication. Verify exact final target absent, including dangling symlink, and no concurrent writers. Review complete verification record and immediately recheck unchanged source/stage state before publication. Only then perform the selected same-filesystem directory rename to a new unique path. Use the reviewed publication mechanism from Lab 05, adapted to two files, with explicit failure if the destination already exists. A plain `mv` can replace or nest within existing paths depending on operands; check installed semantics and use no-target-directory/no-clobber behavior where supported, verifying actual outcome rather than relying on silent success. Do not assume a preliminary existence test is race-free; exclusive-writer assumption is mandatory here. A production concurrent publisher would require a robust no-replace primitive/coordination and crash-durability design, which is deferred. Do not add a `latest` symlink or overwrite the previous version for this exercise.

Independently verify that the new version appears at the exact intended path, that staging is no longer visible at the old path, that all final bytes, modes and inventory match, and that the previous v1 remains unchanged. If a post-publication check fails, do not advertise the output as accepted; retain the previous known-good version, isolate the failed version using an approved reviewed action and investigate. If publication status is uncertain, inspect exact paths and hashes before deciding any action. Record publication and recovery status separately. Atomic visibility is not a guarantee of persistence after power loss or a substitute for an independently recoverable backup. Demonstrate rollback by selecting and re-verifying the previous known-good version as a consumer input in a separate private read-only check; no destructive rename, no deletion of accepted output.

Checkpoint: accepted v1 and one accepted v2 are independent complete versions; corrupt/extra/missing/unsafe/unknown cases cannot publish; previous version remains available and verified; publication does not silently replace anything.

## 10. Bash automation design and operational runbook

Your assessed implementation is a reproducible Bash-oriented workflow, not just a transcript of manually pasted commands. Use functions or small scripts with a clear contract. Separate transfer execution from source generation, manifest validation, receiver verification and publication. Use Bash arrays, quoted expansions, fixed allowed values, explicit checks and fresh private directories. Avoid `eval`, untrusted command substitutions, shell sourcing of data, uncontrolled retries, broad removal and implicit success. Do not rely on `set -e` alone; explicit status checks at each boundary are mandatory. Use an ordinary user and `umask 077`; no embedded secrets. Keep a separate recovery/admin channel available and avoid logging sensitive identity or environment values.

Design the following interfaces yourself (names illustrative; document actual interface): `prepare VERSION`, `preview VERSION ATTEMPT`, `transfer VERSION ATTEMPT`, `inspect-interruption VERSION ATTEMPT`, `verify VERSION ATTEMPT`, `publish VERSION ATTEMPT`, `cleanup ATTEMPT`. The recovery entry point must require reviewed quiescence and stable source; it must not blindly loop. A script must reject unsupported version, empty destination, unsafe names, missing trust manifest, wrong path, missing tools, inadequate capacity or conflicting existing run IDs before any remote action. A single run ID cannot be reused concurrently. Use a new attempt ID for each new execution, preserve evidence of prior failed attempts and deliberately associate one recovery retry with its original stage. On signal or timeout, record the actual available status or unknown if no final status can be obtained; a trap may clean only exact owned local transient resources, never auto-delete uncertain remote partials or accepted output. If logging fails or the verifier cannot run, no publish. Use normal exit codes with documented meanings and preserve underlying utility statuses separately; do not invent transport results. Validate your automation on a local fallback before the remote path, but explicitly distinguish evidence kinds.

### 10.1 Runbook template

For each symptom document: layer; minimal next check; expected evidence; plausible cause(s); safe remediation or escalation owner; verification and stopping condition. Use the following categories as starting points, not root-cause answers.

| Symptom | First evidence to obtain | Safety decision |
|---|---|---|
| Name resolves unexpectedly | Approved expected address and actual NSS result | Stop before contacting wrong target |
| SSH host mismatch | Independently verified host fingerprint | Never weaken verification; escalate |
| Authentication failure | Intended identity availability, verified host and server policy | No repeated guessing or reauthorizing revoked keys |
| Receiver path/permission error | Exact path, owner, mode and supported tool | Do not broaden permissions or use root |
| No space / quota concern | Source sizes, available blocks, quota, partial/reconstruction budget | Stop before transfer; no disk-fill test |
| Dry-run includes unexpected names | Exact source/destination and argument handling | Reject plan; no real transfer |
| Transfer times out | Local status, receiver-side process state and known partial inventory | Quarantine until quiescence; one reviewed retry |
| Recovery has zero matched data | Actual flags, basis, stats and stable source | Label restart/reuse unverified; still verify full digest |
| Same-size copy fails digest | Independent manifest/version and actual bytes | Reject; preserve previous good output |
| Publication uncertain | Exact source/target existence, full digests and old version | No blind repeated rename |

For each failure distinguish observation, hypothesis and confirmation. Escalate authorization, host identity, filesystem policy or uncertain receiver processes to the lab administrator; data/schema/version mismatch to the artifact owner; reproducibility/evidence inconsistency to the reviewer. No actual service restart, firewall change or privilege escalation just to complete a gate.

## 11. Independent implementation and test plan

Do not submit the guided fixture as your entire project. Implement the manifest, transfer orchestration, verifier and publication gate independently. Before executing write a requirements-to-test mapping and predictions. Each test includes setup, allowed scope, actual command/status, independent observation, evidence filename, verdict, cleanup and any unresolved cause. Split negative cases into separately budgeted scenarios; no unauthorized remote probes. The following minimum test IDs are the assessment contract, not filled results.

| Test | Scenario | Required observable result | Requirement |
|---|---|---|---|
| T01 | Admit both endpoints and capacity | Verified private route, ownership, tools and recovery access | F01,F03 |
| T02 | Create both immutable source versions | Two exact files per version, trusted manifest and parser counts | F02,F08 |
| T03 | SCP round trip | Actual success, exact digest/bytes/metadata | F04 |
| T04 | SFTP round trip and missing source | Actual success and intended negative result, accepted copies unchanged | F04,F09 |
| T05 | Initial rsync preview and transfer | Reviewed intended paths, no deletion, verified receiver | F05 |
| T06 | Stable-version replay on mutable staging | Observed selection/stats and independent digest match | F06 |
| T07 | New version with same-size changed CSV | Fresh manifest/stage, correct v2 and unchanged v1 | F06,F08 |
| T08 | Owned interruption | Actual interrupted status/observed partial or absence; no publication | F07,F09 |
| T09 | Same-version bounded recovery | Actual retry status and stats, full receiver verification | F07,F08 |
| T10 | Same-size corruption and modified binary | Digest mismatch rejected, previous version preserved | F08,F09,F10 |
| T11 | Unsafe/missing/duplicate/unexpected entries | Rejected before unsafe reads/publication | F08,F09 |
| T12 | Changed-source or unknown result | No blind resume, no premature publication | F07,F09,F11 |
| T13 | Publish verified versions, collision test | Unique paths; second publication refused; prior good output retained | F10 |
| T14 | Independent replay and cleanup | Reproduced stable verification with provenance, no outstanding owned processes or unreviewed stages | F11,F12 |

For each applicable non-functional requirement attach evidence too: topology and authorization N01; credential/log handling N02; path and ownership checks N03; capacity/budget/timing N04; full inventory/digest/parser N05; timeout and negative tests N06; preserved v1 N07; runbook and replay N08; independent script review and explicit status contracts N09. A failure to execute a remote case is pending/blocked, not pass. Include negative authentication only within the authorized policy and prior Lab 04 evidence; no brute force. Do not invent missing metrics. For fallback label local actual or conceptual separately and map precisely which gates remain remote-pending.

Independent reviewer challenges (no solutions supplied): explain a same-size/mtime collision and how your verification handles it; demonstrate a rejected path before file access; show why the source and receiver digest checks are independent; justify chosen retry semantics on unknown completion; explain why a successful rsync exit alone cannot publish; defend your storage headroom and compression choice; identify the exact changed version and reproduce a safe unchanged replay without altering the prior valid version; explain what the workflow cannot guarantee under a concurrent writer or crash. Review your own code without relying on an automated code generator to defend it.

## 12. Deliverables, evidence and reproducibility

Use the following proposed learner submission structure (not additional curriculum files). Keep source fixtures and trusted control manifests privately accessible for reviewer reproduction; share only synthetic contents and sanitized records, never SSH keys, tokens, unrestricted verbose logs or identifying infrastructure. The evaluator must be able to reproduce the expected digests from the supplied fixture and compare them with the separately trusted control manifest. No private keys or passphrases in archive, command transcript or manifest. Store raw scoped records only as required under the private workspace; retain sanitized evidence according to lab policy.

```text
transfer-submission/
├── requirements.md
├── topology-and-scope.md
├── fixture/
│   └── make-fixture.py
├── control/
│   ├── v1-manifest.tsv
│   ├── v1.sha256
│   ├── v2-manifest.tsv
│   └── v2.sha256
├── scripts/                       # learner-authored Bash-oriented implementation
├── evidence/
│   ├── inventory-capacity.md
│   ├── transfer-log.tsv
│   ├── dry-run-and-transfer.md
│   ├── recovery-notes.md
│   ├── checksum-and-record-count.md
│   ├── metadata-report.tsv
│   ├── tests.tsv
│   ├── publication-and-rollback.md
│   ├── resource-notes.md
│   └── cleanup.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```

The small fixture set must be available as actual generated synthetic files or reproducibly regenerated and compared to the trusted control manifest; include the CSVs and both binary artifacts in the private submission or as separately referenced verified artifacts if reviewer policy allows. Record exact generator version, version IDs, full digests, UTC times, actual byte and row counts, source/destination path aliases and command versions. Include reviewed dry runs, actual transfer statuses, interruption/retry observations, independent checksum and parser report, rejected corruption with previous good output intact, final publication status, resource notes, runbook and cleanup. Use an unfilled test register with `test_id`, `requirement_id`, `evidence_kind`, `attempt_id`, `expected`, `actual`, `exit_status`, `artifact`, `verdict`, `reviewer` and `notes`. Evidence kinds: `actual-remote`, `actual-local`, `simulated`, `documentary`, `not-executed`. Never promote simulated data to actual measurements. Capture exact tool versions on both ends and time precision/timezone; actual clocks may differ. Sanitize usernames/IPs/paths in shared reports while retaining private authorized verification context. Use an independently verified SHA-256 manifest for final sanitized evidence, with safe exact relative file names, no self-inclusion and no overwrite of prior evidence. A checksum attests byte consistency, not truth or reviewer approval.

## 13. Acceptance criteria and mastery decision

Every mandatory gate requires actual applicable evidence and independent technical defense. A missing tool, authorization or VM is blocked/pending, not learner failure; unsafe action is a failed safety gate and requires remediation. Local execution can pass local competencies but not a remote gate. Do not award full project acceptance from screenshots, correct answers to conceptual questions or a generated report. The forthcoming [project acceptance criteria](project-acceptance-criteria.md) consolidate the common framework; they do not replace the project-specific evidence. No arbitrary weighted score is introduced.

| Gate | Required evidence |
|---|---|
| G01 — Admission | Authorized Tier B endpoints, route, capacity, permissions, recovery and private workspace; T01 |
| G02 — Source and provenance | Exact two-file immutable version sets, trusted manifest and parser evidence; T02 |
| G03 — Secure transport | Fresh verified SSH identity and authorized account, protected credentials; T01,T03,T04 |
| G04 — SCP/SFTP | Actual remote round trips, expected negative case, independent bytes/digest/metadata; T03,T04 |
| G05 — Initial and incremental synchronization | Actual remote rsync preview/transfer, unchanged replay and changed version, no unintended deletes; T05,T06,T07 |
| G06 — Recovery | One actual interruption, observed partial state or explicit absence, stable source, receiver quiescence, bounded retry/restart with actual stats; T08,T09,T12 |
| G07 — Full integrity and metadata | Exact expected file set, sizes, parser records, trusted independent hashes and intended ownership/mode/time; T02,T03,T04,T07,T09 |
| G08 — Negative integrity and path tests | Corruption, missing/extra/unsafe entries, manifest/unknown status rejected before publication; T10,T11,T12 |
| G09 — Safe publication and rollback | Unique verified version paths, collision refusal, previous version independently retained, consumer recovery check; T13 |
| G10 — Automation and resource discipline | Independently authored Bash workflow, explicit statuses, limits, no secret logs, correct transfer estimates and trade-offs; T05,T08,T09,T14 |
| G11 — Reproducible evidence and cleanup | Reviewer can replay unchanged version and verify report manifests, no unexpected writes/deletes, documented cleanup; T14 |
| G12 — Independent defense | Explain decisions and reproduce one safe variation without guided solution; all applicable tests |

Completion status starts unassessed. Record pass/fail/pending/blocked with exact evidence and reviewer for each gate. Full practical mastery requires all mandatory gates (including real remote transfer and interruption/recovery), independently verified evidence and safety compliance. Recovery may use a documented full restart when supported partial reuse is absent, but the actual interruption and outcome must be demonstrated; a matched-block percentage is not mandatory. If any negative gate fails, do not approve project until corrected and retested in a fresh authorized scenario. Report remaining limitations explicitly.

## 14. Cleanup, rollback, portability and safety review

Before cleanup verify no local or remote owned transfer processes remain; check exact receiver stage state, not only client exit status. If unsure, stop and consult recovery console/admin. Keep previous verified and new accepted published versions until reviewer-approved retention ends; retain trusted source and control manifests, necessary sanitized logs and reproduction record. Remove only explicit owned partial/staging/round-trip/corrupt paths after inspecting owner, type, exact physical location and contents; never recursive-delete a variable that might be empty, root, home or a shared directory; do not use `rsync --delete` for cleanup. Remove negative-fixture links themselves, not their targets. No broad wildcard deletion or force cleanup on uncertainty. Preserve original credential and do not revoke a shared identity or change global known-hosts. If using temporary dedicated agent, remove only its lab identity/agent as previously taught after confirming no other task depends on it. Administrator handles any disposable-account cleanup separately with independent access. Recheck retained version digest and file count after cleanup; document any intentionally retained staging or partial and reason. Stop if unexpected files or ownership appear; preserve evidence and escalate rather than deleting. No network configuration mutation is part of this project.

Portability: SCP protocol default differs by OpenSSH version; SFTP extensions/resumption support vary, rsync options and negotiation differ by version, filesystem mtime precision and mode semantics vary. Consult installed documentation. WSL/container paths and ownership may not satisfy the private filesystem contract. A missing feature is a valid blocked result; do not use insecure legacy transport or relax permissions to force completion. If local rsync available, execute the same staged workflow between two private directories with `--no-whole-file` for the delta-recovery exercise and label every observation local. If absent, complete reasoning, fixture and digest checks only. Never claim live remote project approval from fallback. No high-volume network tests, packet captures, TLS changes or firewall changes required.

## 15. Downstream handoff and scope boundary

Deliver the reusable verified version contract, trusted manifest and recovery runbook to the next project as an input for safe diagnostic artifact handling, not as a reason to upload confidential logs. Proceed to [Project 03 — AI API connectivity and remote service diagnostics runbook](03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) only after reviewing the relevant prerequisites. Use [Projects README](README.md) for sequencing when available. Later `05-Linux-Performance-Monitoring-and-Troubleshooting/` deepens CPU, disk and network bottleneck measurement; `06-Integrated-Capstone-and-Linux-Readiness/` integrates skills and stage gates. Subsequent data engineering and MLOps study will add storage orchestration, replication, distributed checkpoint management, model registry and production deployment. Those are not implemented here. This project establishes secure bounded transport, recovery and verified publication fundamentals, not production storage durability, cryptographic artifact signing, distributed transactions, multi-writer coordination or actual model training.
