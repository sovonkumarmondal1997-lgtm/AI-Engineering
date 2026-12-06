# 46 — NFS, Network Filesystems and Automount Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/`  
**Scheduled position:** 50/70 (original file number 46)  
**Level:** Beginner to practical intermediate, with advanced operational awareness  
**Suggested active study:** 4–6 hours plus optional supervised two-VM demonstration.

> **Safety contract:** On an ordinary workstation perform only the private regular-file exercise below. Inspect mount tables only in an authorized Linux guest with a known environment; never traverse an unfamiliar network mount or automount path. Do not probe arbitrary servers, expose shares to a public network, install or start NFS services on the host, disable root squash, weaken authentication, mount an unfamiliar export, edit live fstab or exports, or use forced/lazy unmount. Actual NFS and automount demonstrations require two explicitly authorized disposable guests, a private virtual network, synthetic data, working consoles and independent recovery. Stop if device/path identity, network isolation, authorization or cleanup is uncertain. No deliberate network disruption or server outage is part of the lab.

## 1. Purpose, prerequisites and learning outcomes

Imagine that two Linux machines prepare datasets for a model-training job. The first stores a dataset on a local filesystem. The second needs the same files. Copying the dataset creates a separate version on each machine, which may become inconsistent. A network filesystem instead lets the second machine access files managed by the first through a local directory-like interface. This can simplify access, but the dependency is now across machines: network connectivity, server availability, export policy, identity, permissions, caching and the storage beneath the server all matter.

A pathname such as `/mnt/labnfs/records.csv` does not establish where the bytes reside. The directory may be an ordinary local directory, an autofs trigger, an active NFS mount, or an inaccessible resource. If an application begins writing to an ordinary directory while the intended mount is missing, the writes can land on the wrong disk. If the remote server becomes unavailable after mounting, even an apparently simple metadata operation may wait. The goal of this lesson is to reason about the resource identity and operational dependency, not just memorize `mount` syntax.

### 1.1 Prerequisites and boundaries

| Curriculum reference | Knowledge reused |
|---|---|
| Stage 0 networking and operating-system foundations | Client and server, address, request/response, VFS, processes and storage |
| Module 01 command line and Bash | Quoting, exit codes, comparison, file ownership and private fixtures |
| [04 — Users and groups](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Numeric UID/GID and group membership |
| [06 — Ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Effective access, directory traversal and file modes |
| [09 — ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Additional access-control layers |
| [14 — Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) and [15 — Mounts and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Mount namespace, source, target, type and options |
| [18 — Durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Buffered writes, synchronization and failure boundaries |
| [22 — Checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [23 — Comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Expected bytes and independent evidence |
| [27 — systemd units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [29 — Journal](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Configured vs active, bounded diagnosis |
| [36 — Namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Visible mounts are namespace-specific |
| [42 — MAC awareness](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) and [49 — Denial diagnosis](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | Preserve policy and investigate evidence |
| [38 — Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Recoverability and independent copy |
| [43 — Safe maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [50 — Recovery targets](../SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | Boot dependency and rollback |
| [44 — Local storage layers](44-gpt-partitions-filesystems-and-lvm-practical-basics.md), [45 — Persistent mounts](45-swap-configuration-and-persistent-uuid-based-mounts.md) | Separate local block-device identity from remote source identity |

The required networking knowledge is limited to Stage 0. Full network setup, name resolution troubleshooting, firewall implementation, packet inspection and remote administration belong to subsequent Module 04. The instructor supplies the private network rather than requiring those skills here. Distributed storage algorithms, NFS high-availability design, pNFS layouts, Kerberos deployment and tuning are outside this lesson. Do not learn them prematurely to perform a basic file-access demonstration.

### 1.2 Learning outcomes

By the end you should be able to explain how a file operation reaches an NFS server, distinguish server export paths from client mountpoints, compare v3 and v4 at awareness level, identify authentication versus authorization, reason about root squash and identity mismatches, interpret a read-only mount and export contract, predict failure and cache behavior, calculate simple throughput and availability-delay budgets, explain conventional versus on-demand mounting, inspect visible mount metadata safely, and plan a reversible local demonstration with meaningful positive and negative acceptance gates. You must be able to defend the reasoning without notes, including why a mount is not proof of data integrity or backup.

### 1.3 Evidence and actions

D = documented behavior; I = illustrative example; S = simulation; E = actual measured result; P = pending. Examples of hosts and paths in this lesson are fictional design inputs, not live targets. R = bounded read-only observation; F = private regular-file exercise; H = high-impact administrative operation; V = H permitted only in an explicitly approved disposable guest. Record the environment, source scope, command, status, expected and observed result, independent verification, discrepancy and cleanup. A zero exit status is not sufficient evidence of the desired outcome. Do not record live exports, credentials, IP addresses or sensitive mount options in shared notes.

## 2. Network filesystem fundamentals and internal mechanisms

### 2.1 Local filesystem versus remote filesystem

A local filesystem manages names, directories, inodes or equivalent metadata and storage allocation on backing media available to the local kernel. A process uses ordinary system calls such as open, read, write and close. VFS (virtual filesystem switch) provides the common interface. For NFS, the client kernel implements a filesystem that translates operations into network requests to a server when needed. The server owns or mediates the backing filesystem and determines access. The client does not get a raw remote block device merely because the remote directory is mounted.

```text
Client application: open/read/close
          |
   client VFS and NFS client
          |   client page / attribute / name caches
          |   requests when necessary
          v
     authorized network
          |
      NFS server
          |   export and authentication policy
          |   server filesystem authorization
          v
 server VFS -> backing filesystem -> storage
```

The diagram is conceptual: not every operation crosses the network. A cached read may return without a request; a metadata lookup may require validation; one application read can involve several requests; multiple operations may be combined. The server can have its own caching and storage layers. Contrast a client mountpoint `/mnt/labnfs` with the server directory `/export/lab`. They are distinct names in distinct namespaces. The client may see a protocol-visible export path that differs from the server's physical directory, especially with an NFSv4 pseudofilesystem. You must obtain the client-visible path from the server owner, not infer it from an arbitrary server directory.

An **export** is the server's configured exposure of a filesystem or directory to allowed clients. A **mount** attaches the remotely accessible filesystem at a client path. Neither automatically copies the data to local storage. Client read-only mount flags prohibit writes through that mount; a read-only server export imposes a separate server-side restriction. Neither makes the underlying server data immutable: a server administrator or another authorized writer may modify the source. Do not confuse either with a snapshot or a cryptographically authenticated artifact.

### 2.2 Request and file-handle model

Consider a client opening a record. It resolves the pathname through VFS and the mount; NFS may use cached name information or request the server to resolve the object. NFS uses opaque file handles to refer to server-side objects. A handle is not a portable Linux inode number or a capability you may treat as authorization. The server checks access and returns metadata or data. Subsequent reads can use cached pages, and the client may validate attributes according to its configuration. The response travels back over the transport and the process sees a normal file operation or an error. Object identity may change if an export is recreated or the backing filesystem replaced. A stale file handle indicates the server cannot resolve a previously valid handle in the relevant context; repeatedly changing permissions on the client will not fix the object identity.

Example I: server stores an immutable published dataset `release-001`. Client A mounts the approved export at `/mnt/labnfs`, client B mounts it at `/srv/training-input`. Both can read the same logical server file, subject to their authorization and cache state. Their local inode/device observations need not be directly comparable. Neither pathname is a reliable globally unique dataset identifier. A version identifier and trusted manifest make the dataset reproducible. Do not assume two clients observe simultaneous writes immediately.

### 2.3 Comparison with other storage approaches

| Approach | Access unit | Owner of filesystem semantics | Failure/consistency consideration |
|---|---|---|---|
| Local filesystem | Files and directories | Local filesystem driver | Local media, kernel and power failures |
| NFS | Files, metadata and directory operations | NFS client/server protocol plus server filesystem | Remote dependency, cache coherence, export and identity |
| Network block storage (awareness only) | Blocks | Client filesystem on presented block device | Different sharing rules; do not mount arbitrary shared block storage on multiple clients |
| Object storage (awareness only) | Objects and keys through API | Object service | API semantics differ from POSIX files |
| Versioned copy | Independent captured file set | Destination filesystem | Copy age, integrity and independent failure domain |

NFS is appropriate when software needs familiar filesystem APIs and an approved shared data source. It is not automatically the fastest or safest option. A local staging copy may be a better fit for repeated small-file reads or unstable networks, provided the version, access and lifecycle contract is maintained. For distributed storage selection study the later architecture roadmaps rather than treating NFS as the universal solution.

## 3. NFS protocol-version and consistency awareness

### 3.1 Versions and service dependencies

NFSv3 commonly uses the separate MOUNT protocol and auxiliary RPC services for mount and locking arrangements. Its basic file operations are designed around a largely stateless server interface; that does not mean that all supporting components have no state. NFSv4 integrates operations such as opens and locking into a stateful protocol and presents a server-side namespace. v4.1 and v4.2 are minor versions of v4 with additional capabilities. The installed client and server must agree on a supported version and security flavor. Do not infer the negotiated version from an application pathname or assume that type `nfs4` is required to select v4; Linux commonly uses type `nfs` with `vers=`.

| Concept | NFSv3 awareness | NFSv4 awareness |
|---|---|---|
| Mount discovery | MOUNT service commonly participates | Protocol namespace; separate MOUNT service not required |
| File locking/state | Auxiliary locking mechanisms commonly used | Integrated state and locking |
| Transport/service | RPC services may require multiple endpoints | Normally TCP service on port 2049; actual design varies |
| Path | Server export path | Client-visible path may be relative to v4 export namespace |
| Version choice | Compatibility with approved older systems | Common modern deployment, negotiate only approved versions |

Port and version information is conceptual, not permission to probe or modify firewall rules. A v4-only server may not answer `showmount` even when correctly configured. A successful `showmount` is not proof that this identity can mount or read an export. Diagnose through the owner-approved service inventory and logs. Do not switch versions as a guess; verify required security and compatibility first.

### 3.2 Caching and concurrent changes

The client may cache file data, directory lookups and attributes. A common NFS consistency approach is close-to-open: under ordinary conditions a subsequent opener validates relevant attributes and may see changes flushed by a previous closer. This is not a strict global instant-visibility guarantee, and mount options, protocol and concurrent access matter. File locks coordinate cooperating programs; locks are not automatic transaction isolation or a substitute for database guarantees. A training process holding an open file may not observe a new publication as intended. Prefer versioned immutable input and explicit coordination. Do not change caching or locking options to fix an unexplained discrepancy.

Client writes can be buffered; server acknowledgements and stable storage behavior depend on protocol, export policy and server/storage implementation. An application must check write and close errors and use appropriate synchronization for its durability contract. Server `sync` export policy requires stable-storage semantics for relevant replies; `async` can relax that behavior and expose data loss on a crash. Even with `sync`, storage hardware, application ordering, backup and disaster recovery matter. No client `sync` command establishes the survival of an entire remote dataset under all failures. In this lesson live lab exports are read-only; do not benchmark or test write durability on real shared systems.

### 3.3 Failure behavior

The usual Linux hard-mount behavior retries timed-out NFS requests rather than returning a failure after a small fixed retry count. That can preserve recovery opportunities but leave application operations waiting during an outage. Soft-style mounts may return an error after the configured retry behavior and can risk data corruption for workloads not designed for that failure contract. Do not prescribe `soft` as a universal solution to hanging access. `timeo` is in tenths of a second; `retrans` controls retries before additional recovery actions, not an overall application deadline for a hard mount. Mount-establishment timeouts differ from the time a later file operation can wait. A shell timeout wrapper is not a universal remedy for tasks blocked in kernel I/O. Some wait states cannot immediately respond to signals. Avoid inducing failure to learn this behavior: use diagrams and paper cases.

## 4. Identity, permissions and NFS security

### 4.1 Authentication versus authorization

Authentication establishes the identity or credential used in a request. Authorization decides whether that identity may perform the operation on the target resource. A client being able to reach the server does not establish either. An export restricts allowed clients and security flavors; the server's filesystem permissions, ACLs, identity mapping and security policy can impose further restrictions. The client also enforces its mount flags and local applicable policy. Think of necessary gates, not a guaranteed kernel call order:

```text
approved client and export
         AND
accepted authentication flavor and identity
         AND
server effective file/directory permissions and policy
         AND
client-side mount and applicable local policy
         -> requested operation may proceed
```

Under traditional AUTH_SYS (`sec=sys`), numeric UID/GID and auxiliary groups supplied by the client matter. Matching usernames alone do not prove matching numeric identities or access. Suppose client user `worker` is UID 1500 but server ownership is UID 1600 with mode 0600. Even though the textual username looks identical, the numeric identity can differ and the intended read may be denied. Changing the server file to world-writable is not a correction. Review the identity agreement with the administrator and preserve least privilege. Under NFSv4, owner/group representation and identity mapping can depend on protocol, client/server configuration and security flavor. A displayed owner such as `nobody` does not by itself prove root squash. Inspect mapping and authorization evidence separately.

### 4.2 Root squash and export scope

Linux NFS exports commonly use root squash (the Linux exports default): requests represented as UID/GID zero are mapped to an anonymous identity. This helps prevent ordinary remote-root access from automatically becoming server-root file access. The anonymous numeric identity is configurable. Root squash does not turn an untrusted client into a trusted client or prevent a privileged client from impersonating non-root numeric identities under AUTH_SYS. Never disable root squash to fix an access error. `all_squash` maps all client users to anonymous identity, which has separate trade-offs; it is not a universal policy. Export only the approved dedicated synthetic filesystem/path and only to the approved lab client. Preserve server-side read-only policy. Use no wildcards, broad subnet exposure or real data in a beginner lab. An export policy and a client mount option are different settings on different systems.

### 4.3 Security flavors and data protection

| Flavor | Foundational meaning | Boundary |
|---|---|---|
| `sec=sys` | Traditional client-asserted numeric credentials | No cryptographic user authentication, integrity or confidentiality by itself |
| `sec=krb5` | Kerberos-based RPC authentication | Does not by itself supply payload privacy |
| `sec=krb5i` | Authentication and RPC message integrity | Not payload confidentiality |
| `sec=krb5p` | Authentication, integrity and privacy | Requires correctly deployed identity/key infrastructure; endpoint compromise still matters |

Security flavors must be chosen by the service owner and supported on both ends. Transport protections (including supported RPC-with-TLS deployments) are distinct from user authentication and filesystem authorization. Do not substitute network isolation for cryptographic authentication in a production service. A private lab may deliberately use AUTH_SYS with synthetic data as a scoped demonstration. Never share Kerberos tickets, keytabs, real credentials or server logs containing identities. Key provisioning and enterprise security deployment are deferred. Disk encryption on the server protects selected data at rest; it does not automatically encrypt NFS traffic. Read-only access can still disclose all readable data. A trusted expected digest can detect a content mismatch, but an untrusted server supplying both data and digest does not establish authenticity.

### 4.4 Worked authorization example (I)

A file has mode 0640, owner 1500 and group 1600. A user whose effective server identity has UID 1501 and supplementary group 1600 can read under simple DAC but cannot write. A user with neither owner nor group match has no read under this mode. A server export set to read-only independently denies writes even if the file's owner mode includes write. These predictions assume ordinary DAC, no additional ACLs/capability exceptions and the stated identity mapping. A successful read does not validate an unrelated user's permissions. Record the intended actor, path, operation, applicable identity and policy; do not run unauthorized probes of other users' files.

## 5. Export, mount and persistent configuration concepts

### 5.1 Paper server export contract

The following is a **non-executable fictional configuration illustration**, not a server deployment instruction. The instructor supplies the exact client selector and protocol-visible path after verifying the private network. A dedicated synthetic export filesystem is preferred. No actual hostname, server address or system file is to be changed here.

```text
/export/lab lab-client(ro,sync,root_squash,sec=sys)
```

The first field names the server export directory. The client selector is immediately followed by its parenthesized options, with no separating space. `ro` limits writes, `sync` selects the server policy described above, `root_squash` preserves remote-root mapping and `sec=sys` is permitted only for the isolated synthetic demonstration. A space before the opening parenthesis can change interpretation and access scope; do not attempt to repair a live exports file by trial and error. A server administrator reviews the complete configuration, allowed clients and actual active exports; simply editing a file does not guarantee that the intended policy is applied. Existing export entries and services are protected resources. `exportfs -v` is an inspection reference for the approved server owner, not a command to run against an unknown environment. Applying exports is H/V only and must be performed by the instructor.

### 5.2 Paper client fstab entries

Use the six-field structure from File 15. For the first supervised manual demonstration the approved reference pattern is:

```text
lab-server:/export/lab /mnt/labnfs nfs ro,noauto 0 0
```

The source is a client-visible server and export path, not a UUID or local device. The target is the intended directory in the client mount namespace. Type `nfs` selects the NFS filesystem helper; `ro,noauto` requests read-only and excludes the entry from normal automatic mount selection. Dump and fsck pass fields are zero here: the remote backing filesystem is not a local client disk to check with fsck. Explicit version and security settings may be required after instructor review. For the automount alternative, use a separate candidate, never duplicate the same target in the same table:

```text
lab-server:/export/lab /mnt/labnfs nfs ro,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s 0 0
```

`_netdev` explicitly marks network dependency classification; NFS is ordinarily recognized as remote without it. `x-systemd.automount` requests a generated automount unit and corresponding mount unit on a supported systemd installation. `x-systemd.idle-timeout=60s` requests an idle unmount attempt, not a maximum file-operation time. `noauto` with `x-systemd.automount` does not prevent systemd from pulling in the automount unit. `nofail` can change how boot depends on a mount; it does not make an absent dataset safe for an application. A service that requires that data needs its own dependency and actual resource/functional checks. `x-systemd.mount-timeout=` concerns waiting for the mount command, not every later I/O operation. Confirm the installed version's behavior. Do not combine settings indiscriminately or recommend boot-wide mount actions as verification.

### 5.3 Command reference and risk classifications

| Operation | Meaning | Boundary and evidence |
|---|---|---|
| `findmnt --kernel -rn -t nfs,nfs4 -o FSTYPE` | Filter the current kernel mount table | R in approved guest; no path traversal, no matches can be normal |
| `findmnt --fstab --tab-file FILE -rn -o SOURCE,TARGET,FSTYPE,OPTIONS` | Inspect a private text candidate | F; parsed fields do not establish usability or authorization |
| `nfsstat -m` | Client mount information from NFS statistics interfaces | R when installed and approved; redact sources/options |
| `mountstats` / `nfsiostat` | Client NFS operation and performance statistics | R when installed; sample approved mount only, no stress |
| `exportfs -v` | Server export-table inspection | R with authorized server owner; not a policy change |
| `showmount -e APPROVED_SERVER` | Query MOUNT service exports | Network operation, V only; not reliable for v4-only discovery; not needed for this lesson |
| `systemd-escape --path --suffix=mount PATH` | Compute unit name from a path string | F/R; no mount action |
| `systemd-escape --path --suffix=automount PATH` | Compute matching automount name | F/R; no path access necessary |
| `systemctl status UNIT` and bounded `journalctl -u UNIT -n 20 --no-pager` | Inspect manager state/logs | R in authorized guest; may be unavailable; redact evidence |
| `mount` with a confirmed source and target | Attach a remote filesystem | H/V; instructor constructs exact command and verifies result |
| `umount` with confirmed target | Detach an approved filesystem | H/V; drain users and prevent automatic retriggering; no force/lazy |

Avoid `df` over all filesystems, recursive `find`, `du`, `ls` or `stat` on suspect remote/trigger paths: these can touch unavailable resources or trigger a mount. A mount table can be inspected without reading the mounted data. Use explicit fields and avoid commands that canonicalize or traverse suspect paths. In a known healthy approved guest, exact source/target/options and a bounded read of a small marker can establish a stronger functional result. For `findmnt`, status 1 can mean no matches or error; distinguish empty results from diagnostics and compare a second interface. Kernel mount metadata is namespace-specific and momentary. Installed tools do not prove a functioning server, available transport or active system manager.

## 6. Automount mechanisms and engineering trade-offs

### 6.1 Conventional mounting versus mount on demand

A conventional boot-managed mount is requested during the boot transaction, unless omitted or made optional by policy. A manual mount is requested when an authorized operator chooses. An automount installs a trigger at a path, deferring the underlying mount until an access requires it. That path is not necessarily an active NFS mount yet. In Linux, the kernel autofs mechanism can communicate the demand to a userspace manager. The triggering operation may wait while the manager tries to establish the underlying filesystem. If the mount succeeds the original access can continue; if it fails the access can fail or wait, depending on the mechanism and situation. Idle expiration may later attempt an unmount, but a busy filesystem may remain mounted. Autofs the kernel facility, autofs the userspace service, and systemd automount units are related but not identical.

```text
Boot / manager initialization
        |
        v
 trigger at /mnt/labnfs (autofs)
        | no need for NFS data yet
        | first qualifying path access
        v
 manager requests matching mount
        |             |
  succeeds        unavailable / fails
        |             |
 active NFS     caller may wait or fail
        |
 read synthetic marker; later idle expiry attempt
```

Automount can defer connection and mount cost from boot to first access, avoid unused mounts and reduce some early-boot dependencies. It does not eliminate network dependence, guarantee successful boot for a service that immediately touches the path, or guarantee bounded application response. Automated directory scans, health checks and indexing can trigger mounts unintentionally. Nested automounts can cause undesirable interactions; avoid them here. A dedicated mountpoint with no local working data prevents accidentally mixing local and remote datasets, but it does not itself prevent writes if an absent mount leaves an ordinary writable directory. Workloads must verify source identity and refuse incorrect local fallback.

### 6.2 autofs maps (paper only)

In a traditional autofs indirect-map arrangement, the master map specifies a base directory and a map file; the indirect map identifies keys under that base. For example, the fictional master/map pair below would describe a key `lab` beneath `/mnt/lesson46-auto`, so the desired path is `/mnt/lesson46-auto/lab`. Do not install these files or start the daemon on your workstation.

```text
# illustrative master map
/mnt/lesson46-auto /etc/auto.lesson46 --timeout=60
# illustrative indirect map entry (separate file)
lab -fstype=nfs,ro lab-server:/export/lab
```

A direct map uses absolute mountpoint keys with a direct-map master entry such as `/-`; an indirect map uses names relative to a base. The timeout is an idle-expiration policy, not a deadline for blocked file I/O. Exact configuration paths and daemon behavior vary by distribution. Do not mix traditional autofs and systemd automount management for the same target. Only one approved owner should manage a mount lifecycle. The advanced map sources and directory-service integration are beyond this lesson.

### 6.3 Native systemd unit relationship (paper only)

For `/mnt/labnfs`, systemd path escaping gives `mnt-labnfs.mount` and `mnt-labnfs.automount`. For `/mnt/lab-nfs`, the literal hyphen is escaped (`mnt-lab\x2dnfs.mount`), distinguishing it from `/mnt/lab/nfs`. The actual mount and automount unit names must correspond to their `Where=` path. A matching mount unit contains `What=`, `Where=`, `Type=` and `Options=`. The automount unit contains its own `Where=` and optional `TimeoutIdleSec=`. The manager activates the mount unit when needed. Do not add network ordering requirements to the automount unit itself merely because the underlying filesystem is remote; network dependencies belong to the actual mount and can otherwise introduce dependency cycles. Consult the installed unit documentation.

```text
# mnt-labnfs.mount (fictional, not installed)
[Mount]
What=lab-server:/export/lab
Where=/mnt/labnfs
Type=nfs
Options=ro,_netdev

# mnt-labnfs.automount (separate fictional file)
[Automount]
Where=/mnt/labnfs
TimeoutIdleSec=60s
```

These fragments show relationships, not a complete deployment. The fstab generator can create corresponding units; do not simultaneously maintain native and generated definitions for the same path without a reviewed ownership strategy. A configured or active automount unit is not evidence of a successful underlying NFS mount. The manager must be running and applicable units loaded. Offline unit naming and parsing are useful preflight checks, not a real activation test.

### 6.4 Selection guide

| Approach | Suitable case | Cost/risk |
|---|---|---|
| Explicit manual mount | Short authorized supervised demonstration | Operator must manage lifecycle and verify source |
| Boot-managed mount | Required stable dependency with reviewed recovery | Boot or dependent service can wait/fail |
| On-demand systemd automount | Occasional access on supported systemd guest | First-access delay, unexpected triggers, dependency reasoning |
| Traditional autofs | Map-oriented managed mountpoints | Daemon/map lifecycle and expiry behavior |
| Versioned local stage | Repeated training reads, reproducibility or limited network | Extra capacity, version synchronization and validation |

Do not select `nofail` simply to make a dashboard green. If a resource is required, workload admission must remain blocked until the exact source and data release are verified.

## 7. Quantitative performance and availability reasoning

Network filesystem response time includes the client workload, cache state, network transfer, request/response latency, server processing, server storage and contention. Sequential large reads may benefit from batching and readahead; many small metadata-dependent operations may instead be latency-sensitive. A low link utilization number does not prove that the network is irrelevant. Conversely, a high average network throughput does not prove each operation meets its latency objective. Do not tune NFS from a single snapshot or benchmark uncontrolled shared storage.

### 7.1 Data rate versus link rate

I: a link's nominal 1 Gbit/s corresponds to 1,000,000,000 bits/s / 8 = 125,000,000 bytes/s, or approximately 119.21 MiB/s. That is a raw theoretical rate, not the achievable NFS file payload rate. Protocol overhead, network congestion, request sizes, retransmissions, CPU and server storage reduce or change actual throughput. Use consistent units: MB is decimal, MiB is binary. At a hypothetical sustained payload rate of 40 MiB/s, reading 240 MiB takes 240 / 40 = 6 s. At 20 MiB/s it takes 12 s. These are simple division models, not measurements.

I: 1,000 serialized uncached requests with an assumed 4 ms response latency contribute 1,000 × 0.004 = 4 s. If a simplified model adds that cost to a separate 6 s data-transfer phase without overlap, total time is 10 s. Real implementations pipeline requests, cache attributes, overlap network and compute and may issue a different number of RPCs. Do not count the same latency twice. Model which operations are independent before summing costs. A worker doing repeated metadata lookups can have low payload bandwidth and still wait frequently. Inspect representative operation counts, average RPC round-trip and execution latencies where available; cumulative counters need a time interval and an appropriate denominator to calculate rates. A shared environment can have unrelated traffic; avoid attributing all interface counters to one process.

### 7.2 Mount deferral and first-access budget

I: assume a conventional mount adds 3 s to the critical boot path; the boot without that dependency takes 20 s. Under the non-overlap assumption boot takes 23 s. If an automount trigger is available immediately (ignore its setup cost in this simplified model), boot may take 20 s and the first use later pays 3 s. A job launched immediately after boot that needs the data still has a 23 s total before its first access can finish. An infrequently used optional dataset may benefit; a boot-critical job may not. In the unavailable-server case no finite file-operation completion guarantee follows from this model. Do not promise a timeout based on the idle timeout or the initial mount timeout.

I: six workers reading 240 MiB each from an approved common source in a 60 s window require an average aggregate payload rate of 6 × 240 / 60 = 24 MiB/s. If the measured service can sustain 20 MiB/s under comparable conditions, the model requires at least 1,440 / 20 = 72 s, exceeding the target by 12 s even before overhead. This is a capacity screen, not a recommendation to create traffic. Choices include pre-staging a verified version during an approved window, scheduling jobs, or reviewing the service capacity with its owner. Consider local capacity for staging: six independent 240 MiB copies need 1,440 MiB before overhead, whereas one verified shared copy on a worker machine may suffice for several processes with suitable permissions. Data locality, versioning, cache behavior and workload ownership influence the design.

### 7.3 Observe without creating load

If the instructor provides approved NFS statistics, compare before and after an existing small, authorized operation. Record elapsed time, selected operation counts, cache assumptions, byte units and whether counters are client-wide or mount-specific. A difference of 200 operations in 10 s represents 20 operations/s over that interval, not the number of files opened. A zero change may reflect cached operations, incorrect scope, missing telemetry or an idle workload; it does not prove the service is broken. Do not run unbounded copies, recursive traversals, cache-drop commands or network saturating tests. If the only available environment lacks NFS, calculate the worked models and label them I; do not invent measurements.

## 8. Guided practical — safe local evidence and synthetic configuration review

This practical has two independent components. A read-only mount-table check is for an authorized disposable Linux guest only; skip it on your primary machine or an unknown environment. The text exercise is entirely local and uses no NFS helper, hostname lookup, network requests, real exports, mounts or manager changes. It uses GNU Bash, coreutils, util-linux `findmnt` and `systemd-escape` (systemd utilities can be installed without a live system manager). If any required tool is absent, do not install packages on a primary host for this lesson. Record P and do the paper reasoning. The exercise assumes a trusted, Linux-native, local `/tmp` with standard permissions; confirm that with the instructor before starting. Do not use a shared NFS directory, a mounted host folder or an untrusted working directory for fixtures. Resource budget: fewer than 20 regular fixture files, each less than 1 KiB for configuration candidates; well under 32 KiB total payload, no background processes. The lab has no privilege elevation. Use a fresh non-root Bash session with no startup customization affecting commands, and execute blocks 2–5 sequentially in that same session. Block 1 is independent. All expected results below are I or S, not pre-recorded actual results.

### 8.1 Block 1 — bounded read-only inventory (R)

Predict whether the authorized guest has an NFS mount. Read only mount metadata, not any mounted path. The output deliberately omits sources and target names to avoid exposing real infrastructure. Compare the number of matching filesystem types from two interfaces in an idle guest. A race between snapshots is possible; if they disagree, report the discrepancy rather than assuming failure. Status 1 from `findmnt` is ambiguous; an independent count of zero and absence of error output support the no-match interpretation. Do not treat an empty listing as proof about the host or other namespaces.

```bash
(
    set -u
    if (( EUID == 0 )); then printf 'Non-root guest only\n' >&2; exit 64; fi
    if ! command -v findmnt >/dev/null || ! command -v awk >/dev/null; then
        printf 'Required inspection tools unavailable\n' >&2; exit 64
    fi
    status=0
    types=$(findmnt --kernel -rn -t nfs,nfs4 -o FSTYPE) || status=$?
    printf 'findmnt status=%s\n' "$status"
    if (( status > 1 )); then exit 2; fi
    count=$(printf '%s\n' "$types" | awk 'NF {n++} END {print n+0}')
    kernel_count=$(awk '
        { for (i=1;i<NF;i++) if ($i=="-") {
            if ($(i+1)=="nfs" || $(i+1)=="nfs4") n++
            break
        }} END {print n+0}' /proc/self/mountinfo) || exit 2
    printf 'findmnt count=%s; mountinfo count=%s\n' "$count" "$kernel_count"
    if (( count != kernel_count )); then exit 2; fi
    if (( status == 1 )); then
        if (( count != 0 )); then exit 2; fi
        printf 'No matching rows; check any diagnostics separately\n'
    else
        printf 'Matching visible mount-type counts; not a health test\n'
    fi
)
```

The `-` delimiter separates optional mount information from filesystem type and subsequent fields in mountinfo. We count only `nfs` or `nfs4`, not `autofs`. An active autofs trigger alone is not an underlying active NFS mount. If the guest has no matching mount, that is a valid observational result. Do not create a mount merely to obtain a nonempty output. The count comparison is an independent parsing check against the same kernel state, not independent proof of remote availability. If any command prints an unexpected error, retain its status and stop the interpretation. Do not run the live examples from §5 against unknown infrastructure.

### 8.2 Block 2 — fresh private workspace (F)

In the dedicated lab shell, make the approved text contract and a different manual-mount example. The reference is treated as an instructor-approved configuration, not a general NFS policy. The candidate should exactly match the approved on-demand entry including option order and trailing newline. This strict equality is intentionally narrower than general fstab semantics; equivalent whitespace or reordered options may still be rejected by the teaching contract. A production checker should parse a reviewed semantic schema and consider effective policy. Never treat byte equality alone as proof of real-world authorization.

```bash
set -euo pipefail
export LC_ALL=C
if (( EUID == 0 )); then printf 'Non-root only\n' >&2; exit 64; fi
for tool in bash cat awk wc mktemp chmod stat findmnt systemd-escape cmp sha256sum cp rm rmdir; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 64; }
done
umask 077
lab=$(mktemp -d /tmp/lesson46.XXXXXXXX) || exit 1
cd -- "$lab"
printf '%s\n' 'lab-server:/export/lab /mnt/labnfs nfs ro,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s 0 0' > reference.fstab
printf '%s\n' 'lab-server:/export/lab /mnt/labnfs nfs ro,noauto 0 0' > manual.fstab
cp -- reference.fstab candidate.fstab
sha256sum -- reference.fstab > reference.sha256
printf 'Private directory mode: '
stat -c '%a' -- .
```

Expected: directory mode 700, files 600, distinct filenames. The workspace variable is the exact newly created directory; do not reassign it. If `mktemp` fails or the directory is not private, stop. The reference digest is stored separately in the same local workspace only to illustrate trusted baseline reasoning; it is not tamper-proof or an independent failure domain. It is valid for a cooperative synthetic lab where only the candidate is deliberately changed. No server names are resolved, because all values are literal text.

### 8.3 Block 3 — write a guarded reference checker (F)

The script takes exactly one of two fixed names in the private lab root, `candidate.fstab` or `manual.fstab`. It never accepts arbitrary paths, never calls `mount`, never runs an NFS helper, never evaluates configuration as shell code and never updates its reference. It uses `findmnt --fstab --tab-file` to parse a candidate, without evaluating network resources, and verifies the parsed fields independently against the fixed approved tuple. `cmp` checks the full byte contract, including the numeric fields and newline. The same data can pass parsing while failing exact intent. Status 0 means synthetic contract match for human review only; 1 means mismatch; 2 means parse/evidence problem; 64 means unsafe or invalid input. Guards target accidental misuse in a private, single-user lab, not hostile concurrent filesystem races. A non-root cooperative learner controls the directory; a malicious same-UID writer is outside the threat model.

```bash
cat > check.sh <<'CHECK'
#!/usr/bin/env bash
set -u
export LC_ALL=C
bad() { printf '%s\n' 'GUARD_REJECT' >&2; exit 64; }
(( EUID != 0 )) || bad
[[ $# == 1 ]] || bad
case "$1" in candidate.fstab|manual.fstab) file=$1;; *) bad;; esac
root=$(pwd -P) || bad
[[ $root =~ ^/tmp/lesson46\.[A-Za-z0-9]{8}$ ]] || bad
[[ $(stat -c '%u:%a' -- .) == "$EUID:700" ]] || bad
for item in "$file" reference.fstab reference.sha256; do
    [[ -f $item && ! -L $item ]] || bad
    meta=$(stat -c '%u:%a:%h:%s' -- "$item") || bad
    IFS=: read -r owner mode links size <<< "$meta"
    [[ $owner == "$EUID" && $mode == 600 && $links == 1 ]] || bad
    [[ $size =~ ^[0-9]+$ ]] || bad
    (( size > 0 && size <= 1024 )) || bad
done
# Only the one fixed digest record generated by block 2 is permitted.
record=$(<reference.sha256)
[[ $record =~ ^[0-9a-f]{64}'  reference.fstab'$ ]] || bad
[[ $(wc -l < reference.sha256) == 1 ]] || bad
sha256sum --check --status -- reference.sha256 || { printf 'REFERENCE_UNVERIFIED\n'; exit 2; }
parsed=$(findmnt --fstab --tab-file "$file" -rn -o SOURCE,TARGET,FSTYPE,OPTIONS) || {
    printf 'PARSE_UNVERIFIED\n'; exit 2;
}
expected='lab-server:/export/lab /mnt/labnfs nfs ro,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s'
# findmnt column spacing is presentation, so normalize only the parsed fields.
normalized=$(printf '%s\n' "$parsed" | awk '{$1=$1; print}') || exit 2
status=0
cmp -s -- reference.fstab "$file" || status=$?
if (( status > 1 )); then printf 'COMPARE_UNVERIFIED\n'; exit 2; fi
if [[ $normalized != "$expected" ]] || (( status != 0 )); then
    printf 'CONTRACT_HOLD\n'; exit 1
fi
printf 'CONTRACT_MATCH_REVIEW_ONLY\n'
CHECK
bash -n check.sh
bash check.sh candidate.fstab
```

Expected: `CONTRACT_MATCH_REVIEW_ONLY` with exit 0. The checker uses `awk` and `wc` from the basic tools; the setup preflight checks both. The expected tuple is hard-coded independently of the candidate. The reference digest proves only consistency with the trusted local baseline; it is not a signature. An exact byte comparison deliberately rejects even harmless comments, not because every comment makes fstab invalid but because the contract says one approved row only. The fixed script is a demonstration, not a robust parser of arbitrary untrusted NFS configuration. Do not supply live files or copy system-wide tables into the workspace.

### 8.4 Block 4 — controlled mismatch, independent unit naming and recovery (F)

Predict each result before execution. A read-only manual candidate parses but does not implement the selected automount policy. A different server export path or read-write flag can also be syntactically valid. Preserve the bad candidate as evidence, compare it to the original reference, restore from the reference and verify the digest and exact bytes. Never install the candidate into `/etc/fstab`.

```bash
# Continue only in the exact lab directory from block 2.
[[ $(pwd -P) == "$lab" ]] || exit 64
expect_hold() {
    local rc=0
    bash check.sh "$1" || rc=$?
    [[ $rc == 1 ]] || { printf 'Unexpected status %s\n' "$rc" >&2; return 1; }
}
findmnt --fstab --tab-file manual.fstab -rn -o SOURCE,TARGET,FSTYPE,OPTIONS
expect_hold manual.fstab
printf '%s\n' 'lab-server:/export/other /mnt/labnfs nfs ro,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s 0 0' > candidate.fstab
findmnt --fstab --tab-file candidate.fstab -rn -o SOURCE,TARGET,FSTYPE,OPTIONS
expect_hold candidate.fstab
cp -- candidate.fstab rejected.fstab
printf '%s\n' 'lab-server:/export/lab /mnt/labnfs nfs rw,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s 0 0' > candidate.fstab
expect_hold candidate.fstab
printf '%s\n' 'lab-server:/export/lab /mnt/labnfs nfs ro,_netdev,x-systemd.automount,x-systemd.idle-timeout=60s 0 0' > candidate.fstab
cmp -s -- reference.fstab candidate.fstab
bash check.sh candidate.fstab
sha256sum --check -- reference.sha256
mount_unit=$(systemd-escape --path --suffix=mount /mnt/labnfs)
auto_unit=$(systemd-escape --path --suffix=automount /mnt/labnfs)
hyphen_unit=$(systemd-escape --path --suffix=mount /mnt/lab-nfs)
printf '%s\n' "$mount_unit" "$auto_unit" "$hyphen_unit"
[[ $mount_unit == mnt-labnfs.mount && $auto_unit == mnt-labnfs.automount && $hyphen_unit == 'mnt-lab\x2dnfs.mount' ]]
printf 'Naming and restored contract verified\n'
```

Expected: both example parses succeed; three hold decisions with status 1; restored contract status 0; SHA-256 reference check OK; expected unit names as shown. No real configuration is applied. The restored candidate is recreated from the known approved literal and verified against the untouched reference; alternatively a clean copy from the verified reference is appropriate in this controlled workspace. The preserved `rejected.fstab` contains the wrong path only, not the later wrong-mode variant. Store only synthetic evidence. `systemd-escape` performs string transformation and does not need a manager or touch those paths. Do not mistake the matching unit name for an active trigger. If any expected check fails, stop; preserve the reference and record status before investigating. Do not modify the checker to accept the failure.

### 8.5 Block 5 — cleanup with an explicit inventory gate (F)

Once the exercise is complete, remove only the exact files created by this lesson. Check the root and expected inventory; if an unknown entry appears, stop and inspect within the private workspace rather than using a recursive wildcard deletion. Before deleting, copy only the small synthetic evidence record to your approved learning-notes location if needed. The cleanup does not attempt to operate on any real mountpoint. If a preceding step failed and files are missing, this exact success-path cleanup intentionally stops; inspect and remove only confirmed fixture files with instructor guidance.

```bash
[[ $(pwd -P) == "$lab" && $lab =~ ^/tmp/lesson46\.[A-Za-z0-9]{8}$ ]] || exit 64
[[ $(stat -c '%u:%a' -- .) == "$EUID:700" && $EUID != 0 ]] || exit 64
shopt -s dotglob nullglob
entries=(*)
expected=(candidate.fstab check.sh manual.fstab reference.fstab reference.sha256 rejected.fstab)
if (( ${#entries[@]} != ${#expected[@]} )); then
    printf 'Cleanup hold: unexpected inventory\n' >&2; exit 1
fi
for item in "${expected[@]}"; do
    [[ -f $item && ! -L $item && $(stat -c '%u:%h' -- "$item") == "$EUID:1" ]] || {
        printf 'Cleanup hold: unexpected object\n' >&2; exit 1;
    }
done
rm -- "${expected[@]}"
cd /tmp
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf 'Synthetic fixture removed\n'
```

The inventory count plus membership checks detect an unexpected replacement as well as an extra entry. The absence check only concerns the known temporary directory. This is not a generic safe deletion utility. If the cleanup guard refuses, do not bypass it; preserve the workspace and resolve the discrepancy. In the local lab the pre/post state is an absence of this private fixture; there are no live system settings to roll back. For real NFS, cleanup is different and requires controlled unmount and service-owner verification (§9).

## 9. Optional supervised two-VM demonstration (V only)

This is the practical NFS workflow permitted by the roadmap. It is optional at this point because detailed network configuration belongs to Module 04. If two disposable VMs, approved NFS tools or instructor supervision are unavailable, complete the diagram and local text fixture, record the live outcome P and do not substitute a public server or host mount. The instructor prepares the networking and validates authorization. All state-changing operations are performed only by the instructor or under explicit supervision after exact resource identity confirmation. The steps describe what to do, what must be verified and stop conditions; they are not generic copy-paste deployment commands.

### Phase A — admission and baseline

Confirm both guests are disposable and have independent recovery consoles, recoverable snapshots and approved backups. Confirm an isolated host-only/private virtual network with no public bridge, host shares or real data. The instructor supplies a single approved client and server, a dedicated synthetic export filesystem and exact protocol-visible path. Record guest labels (not sensitive IPs in shared notes), authorized actors, package versions, security flavor, NFS version, current service state, exports and mount state. Confirm no existing production workloads or shares. If networking prerequisites are missing, stop the live demonstration. Do not reconfigure a real network or attempt discovery. Preserve the initial configuration via the instructor's approved backup process.

### Phase B — prepare synthetic server data and access policy

Create one new small marker file on the dedicated lab export filesystem only, with known content and a reference SHA-256 from the trusted server-side capture. Record numeric owner/group and read permissions for the approved test user. The instructor chooses the export path and exact client selector; read-only, sync, root squash and approved flavor must remain explicit. If AUTH_SYS is selected, document the limited trust model and the isolated network. Never use an open wildcard export, real credentials, public traffic or disabled root squash. Verify the active export table after the instructor applies the reviewed lab-only configuration. The instructor identifies required services and ensures the private network remains isolated. Do not assume that writing `/etc/exports` activates policy. If active export scope differs from the approved contract, stop and restore the known-good configuration.

### Phase C — client preparation and conventional mount

Verify the client's approved identity, installed helper and compatible protocol/security settings. Select a new dedicated empty local mountpoint in the guest and record its initial state. Ensure it is not a symlink, does not overlap any mount, and contains no valuable data. Instructor confirms exact source, target, options and guest identity before constructing a specific `mount` command. No automatic mass mounting. The manual mount must request read-only. After the operator performs it, independently inspect the current mount table for exact target, source, type and read-only option. Where available use `nfsstat -m` for negotiated version and options; compare with the intended settings. Treat the server's active export policy as separate evidence. A successful command is not sufficient if the exact mount identity differs. Do not traverse the path if the source is wrong or ambiguous.

### Phase D — functional read and security acceptance

After confirming the mount and server health, the approved ordinary client user reads only the known tiny marker. Compare its bytes and SHA-256 with the previously captured trusted reference; record status. Confirm the numeric identity and permissions are consistent with the agreed access. Negative acceptance should verify the effective read-only client flag and active read-only export independently; if the instructor explicitly permits a write-refusal test, use only a newly designated disposable path on that dedicated synthetic export, never append to the marker or modify real data. Expect refusal; if an unintended write succeeds, stop and let the instructor remove the synthetic artifact and restore the approved policy. Do not test unauthorized identities, bypass restrictions, disable security controls or deliberately cause network outages. No claim of complete security follows from one successful read and a refused write. Verify that the marker remains unchanged.

### Phase E — normal unmount and preparation for automount

Stop approved lab consumers, leave the mount directory in every lab shell, prevent automated scans, and have the instructor inspect open handles and dependencies using bounded approved methods. A process's current working directory or open file can keep a mount busy. If busy or the server is unreachable, do not use force or lazy unmount; stop and consult the owner and recovery plan. The instructor performs an ordinary `umount` for the exact confirmed target. Verify the underlying NFS entry has disappeared from the intended mount namespace. Verify the original empty local directory and no accidental fallback writes only after it is safe to inspect. Confirm the server export and marker are unchanged. If the manual mount is not cleanly removed, do not proceed to automount.

### Phase F — one on-demand mechanism

Choose systemd automount only if the disposable client runs systemd, or traditional autofs only if the instructor has prepared it. Do not mix both on one mountpoint. Use a reviewed copy of the relevant candidate from §5 or §6 adapted to the actual approved environment, not the fictional strings. Preserve the previous config. For systemd, review the matching mount/automount naming, target path, remote dependencies, idle policy and installed version. Apply the exact authorized lab-only configuration, reload as required by the mechanism and establish only the approved trigger. For traditional autofs, review map and base path, ownership and idle policy; the instructor applies the narrow map. Do not edit unrelated entries. No boot reboot test is required here. Independently inspect kernel mount metadata without traversing the trigger: expected is an autofs trigger and no underlying NFS mount before qualifying access, unless an approved earlier process triggered it. If already active, record that observation rather than claim on-demand transition evidence.

### Phase G — first access and idle behavior

Ensure server availability and verify the actual intended trigger. Only then use the approved ordinary user to access the known marker once. Inspect mount table again: expect an NFS mount with the intended source, target, type and options, in addition to the manager's trigger state where applicable. Compare marker bytes and digest, record elapsed observation if available (not a benchmark). Do not repeatedly list the path while waiting for idle expiry; that can retrigger or prolong access. With consumers stopped, allow the configured idle interval to elapse in the supervised session and observe mount metadata only. Expiration is an attempt; a busy or manager-dependent mount may stay active. Record actual state, not an assumed result. If the expected transition is absent, investigate configuration and manager state without forcing unmount. Do not simulate an outage by stopping network or server services.

### Phase H — teardown and independent verification

The instructor drains consumers, stops the approved trigger/manager arrangement in the correct order and performs ordinary unmount of any remaining approved NFS mount. Verify both underlying NFS and trigger state are removed; do not inspect paths that may retrigger before that. Restore the original client config from the verified baseline, reload only as required and verify no unexpected persistent entry or service dependency remains. On the server, remove only the approved lab export via the instructor's reviewed procedure, restore baseline service/configuration state, and verify actual export inventory and marker/reference integrity. Remove only synthetic resources after confirming no clients depend on them; dispose of the isolated guests according to their admission plan. Verify network isolation and that all protected resources remain unchanged. If cleanup is incomplete, retain evidence and use the approved recovery console/snapshot path; do not declare completion. Avoid lazy or forced unmount, which can conceal still-active references or lose pending work. This live outcome is distinct from the local script; it is not required to claim that the synthetic contract exercise passed.

## 10. Troubleshooting, incident analysis and practical compatibility

### 10.1 A diagnostic order that preserves safety

Start with the symptom and scope. Is it a missing mount, a failed first access, a permission error, incorrect content, or slow operations on an otherwise working mount? Confirm authorization before any further observation. Determine whether the intended resource is required or optional, whether any job may write to the wrong local directory, and whether the server owner is available. If a path is suspect, stop traversing it; metadata operations can themselves block. Inspect the existing mount table and manager evidence from an approved healthy location. Compare intended source, path, filesystem type, namespace, flags and trigger state. Then ask the server owner to correlate export scope, actual service availability, protocol and identity. A network-reachability observation alone proves neither export accessibility nor correct data. Record timestamps and identify the specific request or workload. Keep credentials and infrastructure names out of shared evidence. Only after the failing layer is established should an owner propose a narrow approved correction. Follow the restore/rollback discipline from File 38 and the maintenance gates from Files 43 and 50.

| Symptom | Plausible causes, not automatic diagnosis | Safe first evidence and next decision |
|---|---|---|
| No NFS row in visible mount table | Not mounted, on-demand trigger not accessed, wrong namespace | Compare intended guest and mount table; inspect manager trigger metadata without access |
| Mount request denied | Export scope, security flavor, version, identity policy | Ask owner for actual export policy and correlated logs; do not widen access |
| File access denied after mount | UID/GID mapping, ACL, DAC, MAC, read-only flag | Distinguish read vs write; compare authorized identity and server policy |
| First access slow or blocked | Mount establishment, server unavailable, DNS/transport or authentication dependency | Stop repeated accesses; inspect existing logs and ask approved network/server owner |
| Existing mount stalls | Unavailable server, RPC retries, storage contention | Drain consumers with owner; record health evidence without touching mount paths |
| Stale file handle | Server object or filesystem changed, handle no longer valid | Coordinate server-owner confirmation and approved lifecycle recovery |
| Unexpected older content | Cache state, wrong release/source, concurrent publication | Verify source and release manifest; do not globally drop caches |
| Busy unmount | Open file, cwd, service dependency, retriggering | Drain approved users, prevent retrigger, inspect handle ownership; normal unmount only |
| Boot finishes but job fails | Optional/deferred mount, application dependency omitted | Hold workload until required resource and functional evidence match |
| Client disk unexpectedly fills | Workload wrote into underlying local directory | Stop workload, preserve both datasets and diagnose mount identity; no blind deletion |

### 10.2 Worked case A — mounted but access denied (I/S)

A training service's approved input is `release-001`. The client mount exists with `ro`. The process uses UID 1501, while the server file is UID 1500, group 1600, mode 0640. The expected group 1600 is not in its effective group set. A read fails. A colleague proposes making the export writable and setting the file to 0777. Both proposals are unrelated to the missing read authorization and weaken the policy. Predict that with the stated DAC-only assumptions no group or owner class permits the read. Request confirmation of the actual server-side mapped credentials, group membership, ACLs and relevant MAC records from the owner. If the authorized identity contract requires group 1600, the owner should correct that contract through normal change approval. Verify the intended ordinary user's read of the approved marker and that unauthorized writes remain denied. A successful read by the administrator does not verify the service actor. If the service is not entitled to the group, retain the restriction and escalate; never automatically grant access to fix a failed job. Record original policy, evidence, correction decision and negative acceptance. The lesson does not execute group or export modifications.

### 10.3 Worked case B — automount and an unavailable server (I/S)

A guest reaches its normal target. The automount manager reports an active trigger. No NFS row is visible. A scheduled job enters the path and waits; a second monitor also traverses it and waits. The initial trigger status was valid but did not establish a mounted resource. The mount command can be waiting on name resolution, transport, security or server response; existing hard-mounted operations can also wait due to retransmission. The observed symptom does not distinguish the two. Stop new consumers and avoid additional recursive inspection. Read existing manager and server-owner evidence from healthy paths. Determine if the underlying mount was ever established, whether the approved service is available, and whether a supported recovery action can safely complete. Do not switch to `soft`, forcibly detach, kill arbitrary processes or change unrelated network services. If the dataset is required, job admission stays blocked even though boot completed. When the owner restores service under approved procedures, verify the exact mounted source, release digest and workload acceptance, then resume. If no recovery path is available, preserve evidence and escalate. Automount is a scheduling choice for mount activation, not a fault-tolerant storage system.

### 10.4 Worked case C — incorrect version and local fallback (I/S)

A service expects 10,000 records from `release-003`. After reboot it reads 8,000 records from the same directory name. The current mount table lacks the intended NFS source. The directory contains a previous local copy left by a troubleshooting session. The application merely checked that the path exists. Neither count proves the expected data. Stop the service and preserve the local copy and logs. Do not delete it to make a mountpoint empty, and do not mount over valuable local files. Ask the owner to validate both datasets and the desired release. Use a dedicated, verified empty mountpoint and application admission that checks the exact mount source, target and trusted release identifier/digest before opening data. A mountpoint condition alone may accept the wrong filesystem or an autofs trigger; stronger source/type/version evidence is needed. The corrected system should also reject the missing/wrong-source condition. Do not automatically fall back to local data unless a separate approved versioned staging strategy defines what is acceptable. Recovering a path is not equivalent to recovering the correct data.

### 10.5 Worked case D — high latency with low bandwidth (I/S)

A data-preparation job issues 2,000 serial metadata-dependent operations at an assumed 3 ms average cost. The simple latency estimate is 6 s. A 120 MiB payload at 30 MiB/s needs another 4 s if the phases do not overlap. The illustrative total is 10 s. An engineer observes low network byte utilization and declares NFS irrelevant. That conclusion is unsupported because the request/response delay can dominate with very few bytes. Inspect approved client operation statistics and server processing indicators over a relevant interval; correlate with application timings and cache assumptions. Avoid generating additional load. Consider approved staging or batching if the workload permits; preserve data version and integrity. Recompute under the new model and compare measured equivalent workloads only when permitted. Avoid claiming that changing `rsize`, `wsize`, `actimeo` or connection counts is a universally correct tuning solution. These settings have workload and consistency trade-offs, and tuning is beyond this lesson.

### 10.6 Worked case E — cannot unmount after lab (I/S)

The supervised client marker read succeeded. Normal unmount reports busy. One shell is still inside the mount directory and an automated file observer remains active. A premature forced or lazy detach could obscure references and undermine cleanup. Stop the approved observer through the owner, move every lab shell to a known local directory, and ensure the automount mechanism cannot immediately reactivate the mount. Review confirmed open-handle and service dependencies; do not kill processes whose ownership is uncertain. Retry only the authorized normal unmount after the gates are satisfied. Verify no underlying NFS mount and no active trigger at the target, then restore the persistent configuration and verify server export cleanup. If still busy or server state is unavailable, retain the incomplete state and invoke the guest recovery plan. Do not declare a clean teardown simply because a command returned success or the directory is invisible in one namespace.

### 10.7 Compatibility and trade-offs

| Environment | What can be learned | Limitation or gate |
|---|---|---|
| Native Linux workstation | Paper concepts and safe private text exercise | No live mount/service changes in this lesson |
| Authorized Linux VM | Mount metadata and local exercises | Actual client/server demonstration requires approved isolated peer and tools |
| Debian/Ubuntu family | NFS client and server packages commonly have distinct names, e.g. `nfs-common` and `nfs-kernel-server` | Confirm installed package/version; instructor prepares guests |
| Fedora/RHEL family | `nfs-utils` commonly provides NFS utilities | Service and security policy differ; use installed manuals and instructor guidance |
| systemd guest | Native or generated automount units | Installed binaries alone do not prove active manager |
| Non-systemd guest | Traditional autofs where supported | Configuration and init lifecycle differ; no systemd unit activation assumptions |
| Container | Visible mount namespace and offline tools | Often lacks permissions, NFS helpers, manager, independent kernel or isolated server |
| WSL | Version-specific Linux capabilities and local exercises | No assumption of kernel NFS/server support or equivalent mount behavior; do not alter Windows host |
| One offline guest / limited resources | Diagram, calculations and synthetic contract verification | Live NFS/automount competence P; no cloud expense required |

Do not install packages merely to reproduce output, create broad export rules, or change systemd defaults to make a lesson work. The local exercise uses negligible storage and no network bandwidth. Two authorized small disposable VMs are sufficient if the instructor confirms the workload and available host resources; no size or cloud instance type is prescribed. Reuse existing approved lab infrastructure rather than provision billable infrastructure. Real NFS can centralize administration and support familiar APIs, but introduces availability, identity and consistency responsibilities. Network storage is not an independent backup by virtue of being remote; the backup must survive the relevant failure domain and restore the correct version.

## 11. Real-world applications across engineering disciplines

**Data engineering:** publish validated, versioned input files to a controlled share; workers read the selected release with bounded concurrency. Verify source identity and manifest before ingestion, refuse silent local fallback, and coordinate publishing/retention with the storage owner. This lesson supplies administration reasoning; data formats, orchestration and distributed compute belong to later tracks.

**Traditional ML engineering:** several CPU workers or training hosts may access a common read-only feature dataset. Use stable dataset identifiers and a trusted manifest. If small-file latency limits throughput, consider approved versioned local staging and account for storage and refresh costs. Do not store credentials on a broadly readable share. A shared path does not ensure deterministic training when another actor can update it.

**Generative AI and model-serving infrastructure:** a service may read model artifacts from an approved shared filesystem at startup. On-demand mounting can shift initialization latency into the first request unless preflighted; a service should verify the exact artifact version before declaring readiness. Do not expose sensitive models or keys. Verify licensing and data access through the relevant owners; deployment and GPU storage tuning are outside this lesson.

**DevOps and platform operations:** maintain a clear owner for each mount lifecycle, document required versus optional dependencies, verify actual mount identity after maintenance, and separate manager state from workload readiness. An automated health check that walks every network path can unexpectedly trigger mounts. Use existing telemetry and controlled functional probes rather than indiscriminate scans. A rollout must keep rollback/recovery access available when a remote resource fails.

**Backend and software engineering:** applications using normal file APIs can still see remote I/O errors or delays. Design explicit data-version contracts and avoid treating shared filesystem writes as database transactions. Handle errors and coordinate concurrent access using an appropriate higher-level mechanism. A retry policy must consider whether operations can be repeated safely. Do not implement an application-level deadline by blindly changing mount failure behavior.

**Security and recovery:** a read-only export can disclose sensitive data; root squash is not cryptographic identity protection. Restrict the authorized client set and security flavor, retain logs privately and verify intended access. Backups must remain recoverable independently of the NFS server; restore to a safe location and verify bytes and required metadata. Do not use the remote share as the only copy of valuable artifacts.

## 12. Independent exercises and measurable mastery

Complete these without copying the guided answers. For practical tasks use only the approved local synthetic workspace and instructor-confirmed variants. Predict outputs and statuses before execution. If an exercise needs unavailable guest tools, give a paper design with P status rather than fabricate evidence. Do not run live network tests in order to answer a conceptual question.

### 12.1 Beginner exercises

1. Draw the local and remote file-operation paths and annotate where server-side authorization occurs. Explain why not every NFS read becomes a network request.
2. Distinguish an export directory, client-visible export path, mountpoint, autofs trigger and active NFS mount using a new fictional example.
3. Compare v3 and v4 at awareness level. Explain why a missing MOUNT service response cannot rule out a functioning v4-only server.
4. Given a server owner UID 1700, group 1800 and file mode 0640, predict ordinary DAC read/write decisions for three identities of your choosing. State assumptions and effect of read-only export.
5. Explain why root squash is useful but insufficient as the only protection for an untrusted AUTH_SYS client. Distinguish authentication and authorization.
6. Interpret each field of a fictional manual NFS fstab row supplied by the instructor. Identify which settings apply at the client and which must be enforced at the server.

### 12.2 Intermediate exercises

7. In an approved guest, compare mount-type counts from two read-only interfaces without reading mounted paths. Record status, scope and ambiguity. If unavailable, explain the prediction and mark P.
8. Design a new fictional read-only on-demand mount contract with a new path (text only). Explain which option controls idle expiry and why it does not bound file I/O.
9. Calculate the escaped mount and automount names for `/srv/lab-data` using reasoning first, then verify with `systemd-escape`. Do not install units.
10. Create a separate synthetic copy of the lab in a fresh private directory and ask the instructor to provide a wrong path, wrong option or extra row. Predict whether parsing and exact contract verification differ, preserve the rejected artifact and restore it safely. Do not alter the original lesson checker to accept incorrect input.
11. Calculate ideal raw byte rate for a 2.5 Gbit/s link in decimal MB/s and binary MiB/s. Explain why the actual payload rate differs.
12. Model five workers reading 180 MiB each within 45 s and compare with a hypothetical 15 MiB/s aggregate service. State assumptions and decide whether the model meets the target without generating traffic.

### 12.3 Advanced-awareness exercises

13. Prepare an evidence-led investigation for a mount that exists but returns permission denied. Distinguish client flags, mapped credentials, server export authorization and ACL/MAC. Explain why granting wider permissions is not an automatic fix.
14. Compare conventional mounting and automount for a workload that starts immediately versus one that rarely uses the share. Quantify a simple timing model with assumptions. Explain how an unavailable server changes the conclusion.
15. Design an application admission contract that rejects wrong source, missing underlying mount, wrong release and unexpected local fallback. Specify positive and negative tests and owner responsibilities without writing a privileged script.
16. Write a recovery plan for stale file handles or a busy unmount that preserves evidence and avoids forced/lazy unmount. Include stop conditions and ownership of recovery.
17. Produce a two-VM supervised demonstration plan using only approved synthetic data and a private network. Include baseline, actual export scope, ordinary-user functional read, optional controlled negative write test, automount observations and clean teardown. If the required environment is absent, present a diagram and mark the live gate pending.
18. Defend the choice between a shared NFS dataset and a versioned local stage for a repeated training workload. Include storage capacity, request latency, security, versioning, operational ownership, failure domain and recovery verification. Explain why a remotely shared dataset is not itself a backup.

### 12.4 Evidence record and acceptance gates

Use one record per practical or incident exercise. This is a proposed lesson-level template; the module mastery file will own the final assessment rubric. Do not include live paths, hostnames, IP addresses, numeric identities associated with real persons, credentials, raw logs or other sensitive infrastructure details in public notes. Replace them with stable synthetic labels when sharing. Keep the raw authorized evidence only in approved private storage.

| Field | Record |
|---|---|
| Exercise and objective | Exact lesson section and requirement |
| Environment and approval | Guest label, distro, tool versions, namespace, authorization, class R/F/V |
| Prediction and evidence class | I/D/S/E/P, expected status/value and reasoning |
| Command / action | Exact authorized command or paper procedure, with sensitive fields redacted for sharing |
| Observed result | Actual status, output summary and timestamp; do not substitute expectation |
| Independent oracle | Second interface, approved tuple, reference digest, byte comparison or arithmetic derivation |
| Discrepancy and decision | What failed, uncertainty, next safe action, whether restriction retained |
| Cleanup / rollback | Original reference preserved, fixture absence or guest baseline verified |
| Limitation and remaining gate | Missing tool, second VM, manager or live operation; mark pending |

Acceptance for the local exercise requires: a private bounded fixture; two independently compared mount-table counts when an approved guest is available; correct parsing of both illustrative alternatives; detection of manual policy, wrong path and wrong mode; unchanged reference digest; successful restored candidate and exact unit names; rejection of unsafe input; no system changes; and verified cleanup. An exercise can be conditionally complete with a documented observation gap, but never mark that specific unperformed check as E. The optional live demonstration, if attempted, requires the actual independent evidence in §9: approved export scope, actual read-only mount source and options, ordinary-user marker match, preserved reference, on-demand transition evidence if that mechanism is tested, and verified clean teardown. If skipped, keep live competency P. A paper diagram is useful learning, not execution evidence. The roadmap allows this substitution at awareness level, so distinguish completion of conceptual study from live operational competency.

Without notes, explain the VFS-to-NFS path, why filenames and usernames are not sufficient identity, root squash limitations, why `noauto` does not suppress a generated automount trigger, why `soft` is not a general availability fix, and why matching parsed fields and a valid unit name do not establish service health. Ask the mentor to change one assumption in each explanation. A correct answer must adapt rather than repeat memorized command flags. For independent mastery, select one previously unseen fictional contract and diagnose it without AI assistance, then use the independent oracle to verify the result. Do not consult complete solutions before attempting the tasks.

## 13. Consolidation and curriculum integration

A network filesystem presents remote file operations through the client filesystem interface, but remote access adds dependencies. NFS exports define server exposure; client mounts define how an approved filesystem is attached locally. Version, identity mapping, security flavor and server authorization matter separately. Client cache, server storage and application synchronization mean that observed bytes, visibility and durability are different questions. Hard retry behavior and mount-on-demand can cause waiting; do not confuse initial mount timeout, idle expiry and application response deadlines. A trigger is not a mounted filesystem. Root squash is a necessary common protection but does not make client-asserted identities trustworthy. Preserve security controls and the original data, verify exact source and functional output, and treat recovery and teardown as explicit operations.

### 13.1 Quick recall (not a substitute for the module cheat-sheet)

| Question to ask | Relevant evidence |
|---|---|
| What is mounted now? | Current namespace's kernel mount table, exact type/source/target |
| What should be mounted? | Approved fstab/manager/export contract |
| Is it accessible to the intended actor? | Approved ordinary-user functional read, server authorization evidence |
| Is it the intended dataset? | Verified release ID and trusted expected digest |
| Is the server unavailable? | Correlated owner-approved service and client evidence, not an arbitrary probe |
| Is it an automount trigger or actual NFS? | Manager state plus current mount metadata |
| Can cleanup proceed? | Drained consumers, retrigger prevented, ordinary unmount and baseline evidence |

### 13.2 Next scheduled learning work

This is the final theoretical lesson in the module (50/50 theoretical lesson files in the declared design, not evidence of learner completion). Review the foundations before starting [Lab 01 — Filesystem map and inode inspection](../Labs/01-filesystem-map-and-inode-inspection.md). The [laboratory overview](../Labs/README.md) owns environment admission and evidence expectations; if not yet generated, use the roadmap's approved admission conditions and do not begin live administration without them. Reuse the selected storage and permission concepts in [Project 01 — Secure shared data and model workspace](../Projects/01-secure-shared-data-and-model-workspace.md), and recovery reasoning in [Project 03 — Verified dataset backup and disaster recovery](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). These project links express curriculum relationships, not an instruction to configure NFS in those projects. The [module mastery assessment](../mastery-assessment.md) will establish module-level independent competency. Module 04 will teach networking and remote server management in depth; this file intentionally stops before enterprise NFS design, network configuration, authentication deployment and advanced tuning.

**End of File 46.** Complete the independent exercises and evidence record before treating this subject as mastered. Keep conceptual understanding, safe local execution and live network-filesystem competence separate.
