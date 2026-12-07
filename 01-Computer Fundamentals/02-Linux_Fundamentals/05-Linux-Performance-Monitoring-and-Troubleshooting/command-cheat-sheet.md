# Linux Filesystem and System Administration — Command Cheat Sheet

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**File:** `command-cheat-sheet.md` (66/70)  
**Version:** 1.0 — reviewed reference candidate; unconditional freeze withheld.

## 1. How to use this reference

Use this sheet after studying the corresponding lesson. It is an indexed reference, not a script to execute top to bottom, a package-installation list, or an authorization to administer a host. Each row gives syntax or a bounded example, the expected observation and an independent check. The lesson links resolve within the original module tree. For workflows, use [module README](README.md), [laboratory guide](Labs/README.md), [project guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md). For recall use [command drills](command-recall-and-troubleshooting-drills.md); for durable notes and testing use [learning notes](learning-notes.md), [mastery assessment](mastery-assessment.md) and [practice questions](practice-questions.md). Some supporting documents are scheduled for later generation.

### 1.1 Safety and privilege legend

| Class | Meaning | Admission |
|---|---|---|
| R | Observation, including candidate syntax checking | Normal user unless the specific read requires approved access; known target; bounded output; redact identifiers. Some query tools can refresh caches or contact repositories; those are not pure R. |
| F | Changes only to a private synthetic fixture | Non-root owner; fresh Linux-native directory; known paths; no links outside; verify and clean up. |
| V | Guest account, package, service or scheduler change | Explicit authorization; disposable VM; backup/snapshot as appropriate; separate recovery console; reviewed single change. User-manager changes are V in this curriculum even if not privileged. |
| H | High-impact storage, boot, encryption, MAC or kernel changes | Separate explicit admission; independently confirmed target; supervised scratch VM/disk or private virtual network; verified independent backup and recovery. This sheet gives plans/manual names, not generic destructive recipes. |

**Privilege labels:** normal = ordinary user; owner = owner of the synthetic fixture; admin = approved guest administrator, never blanket root shell; conditional = tool/filesystem/policy dependent. If an R operation needs extra privileges, do not elevate automatically. Stop if authorization is missing.

**Before any state change:** establish physical path and mount; verify target and owner, current state, command provider/version, expected effect, affected consumers, space/inodes, backup and rollback, test oracle, time window and cleanup. For V/H also confirm guest identity, recovery console, snapshot scope and approval. If unsure, do not execute. Unexpected error or output: stop, preserve evidence, diagnose, re-admit; do not blindly retry with `sudo`. No production data, actual credentials, host shares, physical disk passthrough, broad recursive changes, global journal vacuum, disabled MAC, automatic repair, or deletion-based synchronization.

### 1.2 Syntax and evidence conventions

- Uppercase tokens such as `USER`, `GROUP`, `PACKAGE`, `DEVICE`, `MOUNTPOINT`, `FILE`, `UNIT`, `JOBID`, `CANDIDATE` and `PID` in syntax are placeholders, **not runnable commands**. For examples with literal filenames, confirm both source and destination are inside the admitted fixture; do not use examples as a combined script. Examples with `lab-example.service` require a previously approved, dedicated unit from the corresponding lab. Account names `lab_reader` and `lab_data` require collision checks in the guest. Commands using `data/` assume the fresh fixture below; output names must not exist unless the example explicitly expects them. Recreate a fresh fixture for independent examples.
- A semicolon is not a success guard. Execute displayed commands one at a time and stop on unexpected results. Capture exit status immediately (`rc=$?`), before printing or running another command. `0` generally indicates the requested operation completed, not that the intended invariant holds. Expected nonzero statuses must be classified using the specific tool's manual. Do not treat every nonzero status as an incident or use `set -e` as a substitute for checks.
- Evidence classes: **D** documented behavior; **I** illustrative command/configuration/calculation; **S** simulated incident; **E** actual execution in a recorded environment; **P** pending. Examples here are D/I, not a claim of your execution or universal behavior. For each use, record provider/version, safety class, exact target, expected and actual results, status, independent oracle, rollback/cleanup and evidence class.
- Use local `man COMMAND` (section when needed, e.g. `man 5 fstab`, `man 2 fsync`, `man 5 acl`), `help umask` or `help ulimit` for Bash builtins, and `command -v COMMAND`. Use `--version`/`--help` only when the installed implementation supports it. If an option is missing, consult the local manual or use a documented alternative; never silently substitute another provider.

### 1.3 Environment and tool families

| Environment | Use / restrictions |
|---|---|
| Supported Ubuntu LTS disposable VM | Primary full practice route; real systemd, test identities, packages, ACL and approved scratch storage. No host shares. |
| Fedora/RHEL-compatible disposable VM | Optional RPM/DNF and SELinux comparison; release-specific tools. |
| Native Linux, WSL 2 Linux home, restricted container | R/F only where authorized. WSL Windows-mounted filesystems and container namespaces may differ; systemd/user journal, ACL, mounts and device access may be missing. Do not modify host or WSL settings; no privileged containers. |
| No suitable environment | D/I/S exercises only; required live gates remain P. |

| Provider / family | Typical commands | Compatibility note |
|---|---|---|
| GNU coreutils / Bash | `ls`, `stat`, `df`, `du`, `chmod`, `chown`, `chgrp`, `cp`, `sync`, `sha256sum`, `sha512sum`, `date`, `umask`, `ulimit` | GNU-specific formats/options differ from BusyBox/BSD; builtins are shell-specific. |
| GNU findutils / plocate or alternatives | `find`, `locate`, `updatedb` | Index implementation and visibility vary. |
| util-linux / procps-ng | `lsblk`, `blkid`, `findmnt`, `mount`, `umount`, `fsck`, `prlimit`, `swapon`, `free`, `sysctl` | Columns and features vary; kernel and namespace views matter. |
| shadow / passwd / sudo / acl | account tools, `sudo`, `visudo`, `getfacl`, `setfacl` | NSS, PAM, sudo policy and filesystem support vary; package names differ. |
| Archive / compression / diffutils | `tar`, `gzip`, `bzip2`, `xz`, `zstd`, `zip`, `unzip`, `cmp`, `diff` | Optional tools; GNU tar options not portable to all implementations. |
| Package managers | APT/dpkg or DNF/RPM | Do not mix distributions; DNF major versions differ; trusted configured repos only. |
| systemd / cron / at / chrony / logrotate | `systemctl`, `journalctl`, `systemd-analyze`, `timedatectl`, `hostnamectl`, `localectl`, `crontab`, `at`, `chronyc`, `logrotate` | Requires relevant daemon/manager; local version determines options and scheduling semantics. |
| Optional storage/security | LVM2, filesystem tools, cryptsetup, SELinux/AppArmor tools, NFS client | Inspect only admitted resources; install only what the lab needs and only in approved guest. |
| rsync | `rsync` | Version-specific metadata and exit-code semantics; local copies only here. |

### 1.4 Prepare a fresh fixture for F examples

In a dedicated non-root Bash lab shell, first confirm the physical home is an authorized Linux-native path (not a host share). Run these blocks separately. Stop if any step fails. A private directory is not a security sandbox for malicious programs.

```bash
id -u
cd -- "$HOME" || exit 1
pwd -P
findmnt --target .
```

After checking the displayed identity is non-root and the mount is admitted:

```bash
test "$(id -u)" -ne 0 || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME/linux-admin-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir data || exit 1
printf 'alpha\n' > data/a.txt || exit 1
printf 'id,value\n1,10\n' > data/b.csv || exit 1
stat -c '%a %n' . data data/a.txt data/b.csv
```

Expected on conventional GNU/Linux without inherited default ACL: directories 700 and files 600. Verify actual parent ACL if available; do not change the host home to fix unexpected inheritance. Use the dedicated guest paths for multi-user tasks. Retain evidence privately; remove only known owned fixture files after reviewing the path or discard the admitted disposable guest. No generic recursive cleanup command.

## 2. Quick decision index

| Question | First observation | Follow-up |
|---|---|---|
| Where is this file or mount? | `stat`, `findmnt --target` | `find`, `lsblk` for storage relationships |
| Why is access denied? | `id`, parent traversal, `stat` | `getfacl`, mount flags, MAC, actual non-root test |
| Why is storage full? | `df -h`, `df -i` | bounded `du`, allocation vs apparent size, open-file awareness |
| Is this archive safe and complete? | list members and sizes | test compression; fresh restore; compare trusted manifest and inventory |
| Which package/version is installed? | `dpkg-query` or `rpm -q` | candidate/repository policy; reviewed simulation |
| Did a service work? | `systemctl show/status` | scoped journal and independent fresh output marker |
| Did a schedule run once? | scheduler inventory | timestamped marker, status, cleanup and no later invocation |
| Is recovery possible? | backup catalog and trusted hash | restore independently into fresh destination; compare metadata and measure time |

## 3. Command reference by original subcategory

Rows label the operation class and privilege, not the entire command family. For example `mount` without operands is observation, but mounting a device is H. Unless an exception is stated, verify status and result; no blanket numeric exit code applies to all options. Each row is a lookup, not a complete privileged procedure.

### SC01 — Filesystem Architecture and File Search

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | `ls -ld / /bin /etc /var /home /opt /tmp /usr /run /boot` | R / normal | Directory metadata, not contents; `-l` long, `-d` directory itself. | Check `readlink /bin` and mount map. Missing paths or non-link are not automatically faults. |
| [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | `readlink /bin`; `findmnt --target /` | R / normal | Link target vs filesystem containing path; `readlink` nonzero for non-link. | Merged `/usr` varies; a directory need not be its own disk. |
| [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `findmnt -t proc,sysfs,devtmpfs,tmpfs` | R / normal | Filter mounted filesystem types; no match can be valid. | Compare authorized `/proc`, `/sys`, `/dev` metadata; container view may be incomplete. |
| [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `cat /proc/uptime`; `ls -ld /proc /sys /dev`; `ls -l /dev/null`; `ls /sys/class` | R / normal | Read known small kernel views; uptime is dynamic; device nodes are interfaces. | Do not recursively read device nodes or process environments, or write kernel attributes. |
| [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | `stat -c '%d %i %h %F' data/a.txt`; `ls -li data` | R / normal | GNU device, inode, hard-link count and type; `-i` prints inode. | Compare device AND inode, not inode alone; `ctime` is not creation time. |
| [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | `ln data/a.txt data/hard.txt`; `ln -s a.txt data/sym.txt` | F / owner | Hard link shares inode; symlink stores path, relative to its directory. | Inspect new names using `stat`, `readlink data/sym.txt`, `stat -L data/sym.txt`. No external targets. |
| [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | `find data -type f -name '*.txt' -print` | R / normal | `-type f` regular files; quote patterns so shell does not expand them. | No matches can exit 0. Compare known inventory; nonzero signals traversal/action error. |
| [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | `find data -maxdepth 1 -type f -size +0c -user "$(id -un)" -perm -u=r -print` | R / normal | Size in bytes (`c`); GNU `-maxdepth`; owner and all required mode bits. | `-perm MODE` exact, `-perm -MODE` all, `-perm /MODE` any (GNU). Mode is not effective access. |
| [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | `find data -type f -mtime 0 -print`; `find data -mmin -60 -print` | R / normal | Whole 24-hour periods vs minutes; `-atime` access, `-ctime` metadata change. | Compare `stat`; time and rounding matter. Avoid scanning outside fixture. |
| [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | `find data -type f \( -name '*.txt' -o -name '*.csv' \) -print`; `find data -xdev -type f -print` | R / normal | AND implicit, OR lower precedence; `-xdev` prevents descending other filesystems. | Default physical traversal (`-P` before path); do not use `-L` without review. `-print0` for later NUL-safe processing. |
| [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | `command -v locate`; `command -v updatedb`; `locate 'unique-fixture-basename'` | R / normal | Query pre-existing index; substitute only harmless known synthetic basename. | May be stale or filtered; compare live `find`. No match is not proof of absence; consult implementation. |
| [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | `updatedb` (manual/plan only) | V / conditional | Rebuilds an index; private-index options depend on provider. | Do not rebuild global database or index private paths. Check exclusions, permissions, freshness and index cost. |

**Configuration:** FHS is a convention; `/etc/updatedb.conf` may exist depending on implementation. `locate` may be GNU locate, mlocate or plocate. Do not infer actual paths or permissions from the convention alone.

### SC02 — Users, Groups, Permissions and Privilege Management

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | `id`; `id -u`; `id -g`; `id -un`; `groups` | R / normal | Current process user/group identity and memberships. | Compare `id USER` in admitted guest with fresh actual session. Group database is not current credentials. |
| [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | `getent passwd "$(id -un)"`; `getent group "$(id -g)"` | R / normal | NSS lookup; `getent` can return 2 for missing keys. | Redact identity data. Avoid reading/exporting shadow hashes. Check configured identity source. |
| [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | `groupadd GROUP`; `useradd -m -s /bin/bash USER` (syntax) | V / admin | Create dedicated group/account; `-m` home, `-s` login shell. | Check unused name and home, UID/GID, shell and defaults; verify `getent`, `id USER`, ownership and password state. |
| [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | `usermod -aG GROUP USER`; `groupmod` (manual) | V / admin | Append supplementary group; without `-a`, `-G` replaces list. | Check current membership and fresh login; never modify main or system accounts. Group changes may affect file access. |
| [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | `passwd -S USER` (approved status); `passwd USER` (syntax only) | R / conditional for status; V / admin for change | Inspect lock/password state without hashes; password change interactive. | No real credentials in evidence. Locked password does not necessarily disable all authentication methods. |
| [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | `userdel USER`; `groupdel GROUP` (syntax only) | V / admin | Remove dedicated test identity/group after review. | Check sessions/processes, owned files and dependencies; retain home for audit; no forced/recursive removal. Verify account absence and preserve data. |
| [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | `chmod u=rw,g=r,o= data/a.txt`; `stat -c '%a %U %G' data/a.txt` | F / owner; R check | Set mode explicitly; here 640. Directory r lists names, w changes entries, x traverses. | Actual access depends on ancestors, ACL and MAC. No blanket 777. |
| [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | `chgrp "$(id -gn)" data/a.txt`; `chown OWNER:GROUP FILE` (syntax) | F / owner for permitted group; V / admin for ownership transfer | Change group vs owner; ownership transfer normally privileged. | Check exact file type/path; verify `stat`, identity and actual access; no recursive change or symlink crossing. |
| [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | `umask`; `(umask 027; touch data/new.txt && mkdir data/newdir && stat -c '%a %n' data/new.txt data/newdir)` | R / normal; F / owner for creation | Creation mask in subshell; fresh files/directories expected 640/750 without default ACL and conventional requested modes. | Compare parent mask and ACL; existing files unaffected; mask cannot add permission. |
| [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | `mkdir data/shared data/drop`; `chmod 2770 data/shared`; `chmod 1777 data/drop` | F / owner only under private parent | Setgid directory group inheritance; sticky limits deletion/rename by nonowners. | `stat -c '%a %A %n' data/shared data/drop`; test actual separate users only in guest. Never expose world-writable parent or create setuid executable. |
| [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | `getfacl data/a.txt`; `getfacl -p FILE` | R / normal, ACL support | Access ACL, named entries, mask and effective permissions; `-p` keeps absolute names. | Check each ancestor and actual access; group mode bits can represent ACL mask rather than owning-group entry. |
| [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | `setfacl -m u:lab_reader:rw-,m::r-- FILE` (guest fixture; lab_reader must be a distinct non-owner); `setfacl -x u:lab_reader FILE` | V / owner or approved admin | Named user's effective r only due to mask; remove only intended entry. | Capture baseline ACL; test as fresh non-root reader; verify both allow/deny. Mask recalculation can affect others. |
| [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | `setfacl -m d:u:lab_reader:r-x,d:m::r-x DIRECTORY` (reviewed candidate syntax) | V / owner or approved admin | Default ACL for new children; explicit mask affects all group-class entries. | Verify access ACL separately; inspect new child with `getfacl`; creation mode may restrict inherited rights. Not retroactive. Restore reviewed baseline. |
| [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | `sudo -l`; `sudo -u USER COMMAND` (approved test syntax); `su` (manual) | R / authorized policy query; V / approved guest test | `sudo -l` may authenticate; `sudo -u` changes execution identity; `su` changes user/session via policy. | No unexpected credential prompt, no root denial tests; verify `id` under exact execution identity and actual operation. |
| [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | `visudo -c -f CANDIDATE` (reviewed candidate) | R / approved access; V for any policy install (not here) | Syntax check only; policy correctness requires independent review. | Never edit real sudoers for this exercise; console and rollback required before approved changes. |

**Configuration:** `/etc/passwd`, `/etc/group`, `/etc/shadow` (restricted), `/etc/nsswitch.conf`, `/etc/login.defs`, `/etc/default/useradd`, `/etc/sudoers`, `/etc/sudoers.d/`. Inspect only authorized redacted fields. ACLs are filesystem metadata, not a universal separate config file. See `man 5 acl`, `man 2 umask`, `man 5 sudoers`.

### SC03 — Storage Inventory, Mounts and Filesystem Reliability

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | `df -h .`; `df -i .` | R / normal | Filesystem block usage vs inode usage; `-h` human-readable; `-i` inode view. | Use `df -B1 .` for GNU exact bytes where supported. Check mount source. Reserved blocks can affect availability. |
| [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | `du -sh data`; `du -sh --apparent-size data`; `stat -c '%s %b %B' data/a.txt` | R / normal | Allocated usage vs apparent bytes; stat size and blocks × block unit. | Check scope, permissions, hard links, deleted-open files, mount boundaries. `du -x` stays on one filesystem. |
| [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | `truncate -s 1M data/sparse` (fresh path) | F / owner | Creates bounded logical file; holes may allocate fewer blocks. | Compare `stat` and `du`; never fill disk or truncate existing data. |
| [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS`; `lsblk -f` | R / normal | Device topology, filesystem and mount inventory; fallback `MOUNTPOINT` if unsupported. | Reconcile hypervisor attachment and `findmnt`; not proof of unused device. Redact UUIDs. |
| [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | `blkid DEVICE` (approved inventory syntax); `findmnt --target . -o TARGET,SOURCE,FSTYPE,OPTIONS` | R / conditional for device read | UUID/type metadata vs current path's mount; `blkid` unprivileged cache can be stale. | Compare actual filesystem and mount; no elevated whole-device scans. No match/error must be distinguished. |
| [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | `findmnt --mountpoint MOUNTPOINT`; `findmnt --verify --tab-file FILE` (candidate) | R / approved paths | Check exact mountpoint vs containing mount; candidate fstab checks syntax/usability. | Verify installed option and candidate references only admitted resources; successful validation does not prove boot success. |
| [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | `mount -o ro DEVICE MOUNTPOINT`; `umount MOUNTPOINT` (H syntax, not runnable) | H / supervised admin | Mount/close dedicated scratch filesystem; `ro` is not universally no-write at journal replay layer. | Verify clean state, filesystem-specific no-replay needs, exact attachment, empty mountpoint, holders and console. No forced unmount or `mount -a` trial. |
| [16](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | `pvs`; `vgs`; `lvs` (approved guest inventory); `lsblk` | R / conditional | Physical volume, volume group, logical volume reporting. | Check visibility, topology and capacity; optional tools. RAID is not backup. No initialization or mutation here. |
| [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | `fsck -N DEVICE` (approved scratch plan); `e2fsck -n DEVICE` (supervised ext only) | R plan for `-N`; H admission for offline checker | `-N` shows planned command; ext checker `-n` read-only reporting, not general filesystem repair. | Verify type, unmounted dedicated target, independent backup and checker-specific status. Never run broad check/repair on host. |
| [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | `printf 'checkpoint\n' > data/checkpoint.txt`, then `sync -d data/checkpoint.txt` (optional admitted guest) | F / owner, guest only | GNU data sync for specified file; `-f` syncs containing filesystem, different scope. | Check documented option, write/hash and error; not proof of power-loss durability. `fsync(2)` is a program API, not a shell command. |

**Configuration:** `/etc/fstab` fields: source (e.g. UUID), target, type, options, dump, pass. Mock only: `UUID=LAB-UUID /mnt/labdata ext4 defaults,nofail 0 2`. `nofail` is not a recovery guarantee. `findmnt --target` follows path to containing mount; `--mountpoint` matches a mountpoint. Never paste mock UUID or generic device path into administrative commands.

### SC04 — Archives, Compression and Integrity Verification

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | `tar -cf archive.tar data`; `tar -tf archive.tar`; `tar -tvf archive.tar` | F / owner for create; R for list | Create/list; `-v` details, `-f` archive operand. | Inspect paths, types and sizes; own trusted archive only. No untrusted extraction, absolute paths or traversal. |
| [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | `mkdir restore`; `tar -xf archive.tar --no-same-owner --no-same-permissions -C restore` | F / owner | Extract to fresh destination; GNU options intentionally do not restore exact privileged metadata. | Compare expected file set and hashes; do not claim exact metadata preservation from this example. |
| [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | `gzip -c data/a.txt > a.txt.gz`; `gzip -t a.txt.gz`; `gzip -dc a.txt.gz > restored.txt` | F / owner for outputs; R for test | `-c` stdout keeps source; `-d` decompress, `-t` test; `gunzip -c` and `zcat` equivalents for gzip. | Use new output paths; `cmp` restored bytes. Test checks compressed stream, not trusted origin. |
| [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | `bzip2 -c data/a.txt > a.txt.bz2`; `bzip2 -t a.txt.bz2`; `bzip2 -dc a.txt.bz2 > bz-restored.txt` | F / owner for outputs; R test | Bzip2 optional; analogous stream workflow. | Compare `cmp data/a.txt bz-restored.txt`; preserve source. |
| [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | `xz -c data/a.txt > a.txt.xz`; `xz -t a.txt.xz`; `xz -dc a.txt.xz > xz-restored.txt` | F / owner; R test | XZ optional; high compression may use more memory. | Compare exact bytes; bound size, time and memory; no untrusted compressed input. |
| [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | `zstd -q -c data/a.txt > a.txt.zst`; `zstd -t a.txt.zst`; `zstd -dc a.txt.zst > zst-restored.txt` | F / owner; R test | Zstandard optional; `-q` less output, `-t` tests. | Confirm local flags and compare bytes; ratio alone not benchmark. |
| [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | `zip bundle.zip data/a.txt data/b.csv`; `unzip -l bundle.zip`; `unzip -t bundle.zip` | F / owner for create; R list/test | Create new zip; list names/sizes, test CRC. | Inspect names/types and bounded sizes; not authenticity. `zip` can update existing archive, hence new name required. |
| [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | `mkdir zip-restore`; `unzip -n bundle.zip -d zip-restore` | F / owner | Never overwrite (`-n`); fresh extraction target. | Verify all files independently; zip metadata semantics vary. |
| [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | `sha256sum data/a.txt > manifest.sha256`; `sha256sum -c manifest.sha256` | F / owner manifest; R verify | Create SHA-256 digest and verify listed paths; `--strict` if supported detects malformed lines. | Review manifest path scope and protect trusted manifest; compare expected inventory; mismatch/non-readable file fails. |
| [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | `sha512sum data/a.txt > manifest.sha512`; `sha512sum -c manifest.sha512` | F / owner manifest; R verify | SHA-512 alternative; different digest size, same workflow. | Hash is not authenticity without trusted expected digest. Do not regenerate manifest from corrupted candidate. |
| [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | `cmp data/a.txt restore/data/a.txt` (after lesson 19 extraction); `cmp -s FILE1 FILE2`; `diff -u FILE1 FILE2` | R / normal | Byte equality vs line-oriented comparison; unified diff for text. | 0 equal, 1 different, cmp >1 / GNU diff 2 trouble. Capture status immediately; sanitize diff output. |

**Configuration/format:** compression is not encryption; archives may contain paths, symlinks, ownership and special metadata. GNU tar `-p`, `--acls`, `--xattrs` and rsync metadata options require a defined restore contract and filesystem support. Never assume listing or integrity test alone proves safe extraction or recoverability.

### SC05 — Package Management and OS Patching

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | `dpkg-query -W bash`; `dpkg -s bash`; `dpkg -L bash` | R / normal | Installed package record, status and file list; query exact known package. | Compare installed version and actual executable version; package record alone not functionality. |
| [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | `apt-cache policy bash`; `apt-cache show bash` | R / normal | Cached candidate, versions and repository metadata. | Stale or absent cache possible; verify trust/source and release-specific metadata. |
| [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | `apt-get -s install PACKAGE` (approved candidate) | R / normal simulation | Preview transaction; may not reflect later state or root-only configuration. | Review dependencies, removals, disk impact, repository and approval; simulation is not install. |
| [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | `apt update`; `apt install PACKAGE` (guest-only syntax) | V / admin | Refresh indexes, then reviewed interactive installation; APT handles dependencies. | Snapshot/backup, trusted configured repos, approved package, free space; no auto-confirm. Verify package record and functional check. |
| [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | `rpm -q bash`; `rpm -qi bash`; `rpm -ql bash` | R / normal on RPM guest | Installed package query, details and file list. | No match often nonzero; compare actual executable. Do not run on unrelated host. |
| [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | `dnf info bash`; `dnf repolist`; `dnf history` | V admission if cache/network refresh possible; conditional | Inspect package/repo/transaction information; version-dependent DNF semantics. | Check cache-only option locally if observation-only; no unexpected network/spend; history not proof rollback is possible. |
| [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | `dnf install PACKAGE` (guest-only syntax) | V / admin | Review transaction interactively; do not bypass signature checks or auto-confirm. | Verify source, dependencies, actual package version and function; plan rollback before install. |
| [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | `apt-cache policy bash`; inspect approved repository/pinning candidate | R / normal for cached query; V for config change (not here) | Candidate selection depends on version, priority and downgrade policy. | Verify signed metadata trust chain, release and scoped key; do not edit trust stores or add arbitrary keys. |
| [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | `uname -r`; `apt-get -s upgrade`; package/version baseline; RPM equivalent | R / normal cached plan | Preview upgrade; running kernel may differ from installed version. | Review release-specific security/reboot notices, service dependencies, free space and recovery; simulation not guarantee. |
| [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Approved distro patch transaction (plan only) | V / admin; H for reboot | Review change window, baseline, backup/snapshot, service start/health and rollback criteria. | Post-check package/kernel versions, functional marker and logs. Downgrades may not reverse config/data migrations. |

**Configuration:** APT `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` (`.list` or `.sources`), `/etc/apt/preferences`, `/etc/apt/preferences.d/`; distro-specific keyrings and `Signed-By`. DNF `/etc/dnf/dnf.conf`, `/etc/yum.repos.d/` typically. Verify installed implementation, never bypass signatures. APT update is a state-changing metadata refresh; do not confuse with upgrade.

### SC06 — Systemd Services and Logging

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | `ps -p 1 -o comm=`; `systemctl --version`; `systemctl list-units --type=service --no-pager` | R / admitted guest | Identify init and utility; list loaded service units (not all unit files). | Working binary does not prove manager reachable. No manager in many containers/WSL configurations. |
| [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | `systemctl --user status lab-example.service --no-pager`; `systemctl --user is-active lab-example.service` | R / dedicated guest account | Human-readable status vs active query. Nonzero can be inactive/failed/unknown. | Check `show` and actual fresh functional marker; oneshot may succeed and become inactive. |
| [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | `systemctl --user start lab-example.service`; `systemctl --user stop lab-example.service` | V / dedicated guest account | Runtime state changes; `--user` targets user manager, no sudo for this path. | Check target, unit content, process and output; observe failure state and no remaining job. Do not restart unrelated services. |
| [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | `systemctl --user is-enabled lab-example.service`; `systemctl --user show lab-example.service -p ActiveState -p SubState -p Result -p ExecMainStatus` | R / dedicated guest account | Enablement vs runtime and service result; states include static, masked, disabled, enabled. | Read actual state text; `is-enabled` status is not simply enabled/disabled. Correlate with marker and invocation. |
| [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | `systemctl --user daemon-reload`; `systemctl --user restart lab-example.service` | V / dedicated guest account | Reload manager definitions, then restart only if reviewed. Reload does not restart service. | `systemctl --user cat lab-example.service` and `show`; verify actual behavior and rollback unit. Application reload differs. |
| [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | `systemctl --user enable UNIT`; `systemctl --user disable UNIT` (syntax) | V / dedicated guest account | Install/remove activation links for units with appropriate install semantics; `--now` also affects runtime. | No automatic boot enablement in this project; verify both is-enabled and is-active, remove lab activation. |
| [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | `journalctl --user-unit=lab-example.service -b -n 20 --no-pager` | R / guest permitted logs | User-unit filter, current boot, bounded lines. | Correlate exact marker, time and exit status; no output may mean access/retention/filter mismatch. |
| [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | `journalctl -u lab-example.service --since '10 min ago' -p warning -n 20 --no-pager` | R / authorized system-unit logs | Unit, time and priority filter; warning includes higher severity. | Normal stdout may be filtered out; inspect bounded unfiltered priority for comparison. Redact logs. |
| [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | `journalctl --disk-usage`; `du -sh logs` (fixture) | R / authorized guest / owner | Journal allocation vs fixture log directory usage. | Do not change global retention or vacuum journal. Record size and inode checks. |
| [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | `logrotate -d -s "$PWD/rotate.state" "$PWD/rotate.conf"` | R / owner, private candidate only | Debug only, dedicated state file; no rotation or state update. | Inspect candidate exact paths and no hooks; compare log/state before and after. Debug is not live retention evidence. |
| [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | `logrotate -s "$PWD/rotate.state" "$PWD/rotate.conf"` (approved project fixture) | V / dedicated guest account per project | Actual rotation when criteria met; `-f` forces rotation only when project explicitly authorizes test. | Stop writer before controlled rotation; verify generation count, modes, contents and next write. Size threshold not hard quota. |
| [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | `systemd-analyze --user verify "$PWD/lab-example.service"` | R / admitted guest, supported user verifier | Check candidate unit syntax/dependencies; manager context may be needed. | Check diagnostics, exact installed executable, identity, paths, runtime timeout and actual marker. Static success not runtime success. |
| [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | `systemctl --user cat lab-example.service`; `systemctl --user show lab-example.service -p FragmentPath -p ActiveState -p Result` | R / dedicated guest account | Inspect unit source and effective properties (avoid dumping secrets). | Prefer selected `-p` fields; compare candidate, loaded definition and runtime. Do not copy blindly. |

**Configuration:** system units typically `/etc/systemd/system/` and vendor paths such as `/usr/lib/systemd/system/` (distribution dependent); user units typically `~/.config/systemd/user/`; drop-ins `.service.d/`. Relevant keys: `Type=oneshot`, `ExecStart=`, `WorkingDirectory=`, `User=` (system service only when appropriate), `TimeoutStartSec=`, `Restart=`. `[Install]` is enablement metadata. `/etc/systemd/journald.conf` and drop-ins, `/etc/logrotate.conf`, `/etc/logrotate.d/` are system-wide: read/plan only. Use private candidate for project rotation; do not enable a system-wide job.

### SC07 — Scheduled Jobs, Time and Host Configuration

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | `crontab -l` | R / dedicated guest account | List own crontab; absent crontab can be nonzero. | Record current jobs and timezone; no replacing existing jobs. No global spool inspection. |
| [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | `crontab -e` (dedicated guest only) | V / authorized account | Edit reviewed single bounded test job; schedule syntax minute hour day-of-month month day-of-week. | Backup prior crontab; absolute script path, fixed environment, bounded runtime; observe one marker then remove exact entry and verify no later run. Never `crontab -r` as shortcut. |
| [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | `systemd-analyze calendar '*-*-* 02:15:00'`; `systemctl --user list-timers --all` | R / admitted guest | Validate calendar expression; inspect loaded timers, last/next activation. | Timezone and `AccuracySec` matter; next trigger is not successful task completion. |
| [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | `systemctl --user start UNIT.timer`; `systemctl --user stop UNIT.timer` (approved lab syntax) | V / dedicated guest account | Start/stop timer separate from service; single bounded timer from project. | Verify service invocation and marker; stop/disable if enabled; stopping timer does not necessarily stop active service. |
| [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | `atq`; `at TIME` (syntax only); `atrm JOBID` (own pending test job) | R / dedicated guest query; V for schedule/removal | One-time job; daemon and access controls must permit; `atq` lists pending jobs. | Record exact job ID, bounded harmless marker; cancel only own pending job; queue absence not success. |
| [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | `date -u '+%Y-%m-%dT%H:%M:%SZ'`; `date '+%Y-%m-%d %H:%M %z'` | R / normal | UTC vs local timezone with offset; use unambiguous timestamps. | Compare same instant; midnight rollover; do not change clock for exercise. |
| [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | `timedatectl status`; `chronyc tracking`; `chronyc sources` | R / approved guest, daemon dependent | Time zone, sync state and chrony source/offset views. | Unavailable daemon is not proof of clock drift; interpret exact version/source state. No clock or NTP changes here. |
| [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md) | `hostnamectl status`; `localectl status`; `locale`; `locale -a` | R / approved guest / normal | Host and locale metadata; `LC_ALL=C sort data/b.csv` for per-process example. | Redact hostname; check installed locale. Per-process setting not system change. Host/locale changes plan only. |

**Configuration:** user crontab vs `/etc/crontab` and `/etc/cron.d/` (system crontab has user column); scheduler environment is not interactive shell. If both day fields are restricted, common Vixie cron implementations use OR; verify local `crontab(5)`. Timer `[Timer]` uses `OnCalendar=` or relative `OnActiveSec=` and `Unit=`; check recurrence/persistence. `/etc/chrony/chrony.conf` or `/etc/chrony.conf`, `/etc/localtime`, `/etc/hostname`, `/etc/locale.conf` or distro equivalents. Do not apply host-wide changes.

### SC08 — Resource Limits, Kernel Parameters and Isolation

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | `ulimit -Sn`; `ulimit -Hn`; `prlimit --pid "$$"` | R / normal | Soft/hard open-file limit; process limit inventory (Bash/util-linux). | Check exact PID and units; permission restrictions; limits differ by process/service. |
| [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | `(ulimit -Sn 64 && ulimit -Sn)` | F / normal subshell only, conditional | Lower soft descriptor cap only if both original soft and hard are at least 64. | Check parent limit unchanged; do not exhaust descriptors or raise caps. `prlimit` with assignment changes target; no such change here. |
| [36](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | `findmnt -t cgroup,cgroup2`; `cat /proc/self/cgroup`; `ls -l /proc/self/ns` | R / normal | Observe cgroup versions/path and namespace identifiers. | Read only known small `cgroup.controllers` from confirmed v2 mount if available. Container view not host inventory; no cgroup/namespace writes. |
| [48](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | `sysctl kernel.ostype`; `sysctl vm.swappiness`; `cat /proc/sys/vm/swappiness` | R / normal where visible | Inspect kernel tunables; values and availability depend on kernel/namespace. | Compare same key; no `sysctl -w`, `-p`, `--system` or /proc writes. Tuning is H and only paper here. |

**Configuration:** `/etc/security/limits.conf`, `/etc/security/limits.d/` (PAM applies where configured); systemd `LimitNOFILE=`, cgroup controls such as `MemoryMax=` (awareness). `/etc/sysctl.conf`, `/etc/sysctl.d/` precedence depends on loader/distro. Limits are not actual usage, namespace isolation is not a complete security boundary.

### SC09 — System Security, Secrets and Mandatory Access Control

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | `mkdir data/ssh-demo`; `chmod 700 data/ssh-demo`; `printf 'SYNTHETIC ONLY\n' > data/ssh-demo/private-demo`; `chmod 600 data/ssh-demo/private-demo` | F / owner | Private directory and fake secret mode; no real SSH keys. | `stat -c '%a %n'` on both paths; verify actual access and ancestors. Do not inspect or weaken real `~/.ssh`. |
| [41](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | `man cryptsetup`; `cryptsetup status NAME` (approved existing mapping syntax) | R / conditional read privilege in guest | Encryption mapping state; no keys or decrypted content needed. | Check actual authorized scratch mapping; encryption at rest does not protect unlocked compromised host. No format/open/close recipes. |
| [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) | `getenforce`; `sestatus`; `ls -Z FILE` | R / approved SELinux guest | Policy enforcement status and label (if supported). | Missing tool/label not proof security disabled. Check DAC, ACL and policy independently. |
| [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) | `aa-status` | R / approved AppArmor guest, may need authorized read privilege | Profiles and enforcement state where available. | Check correct workload/profile and actual denial; not proof all applications confined. |
| [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | `ausearch -m AVC,USER_AVC -ts recent` (approved scoped audit access) | R / conditional | SELinux denial records; further narrow to known lab workload/time as supported. | Redact, correlate timestamp, subject/object and operation; no broad production audit collection. |
| [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | `journalctl -k --since '10 min ago' -n 50 --no-pager` | R / admitted guest | Bounded kernel messages including possible AppArmor denial. | Compare profile, operation, path, DAC and mount/service restrictions. No disabling MAC or automatic allow-rule generation. |
| [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | Reviewed narrow label/profile correction (plan/manual only) | H / supervised guest | Restore intended policy via distro-specific process after confirming root cause. | Backup known-good policy, validate candidate, retest allowed AND denied actions. No global permissive mode. |

**Configuration:** `/etc/ssh/ssh_config`, `sshd_config` (awareness only; networking module owns configuration); `/etc/crypttab` (awareness); SELinux policy/config paths vary (commonly `/etc/selinux/config`); AppArmor profiles typically `/etc/apparmor.d/`. Never collect password hashes, keys, environment secrets or sensitive audit logs. Use fake data and redacted evidence.

### SC10 — Backups, Synchronization and Restore

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | `cp -a data backup` (fresh destination) | F / owner | Archive-like copy preserving supported attributes; destination shape changes if already exists. | Verify destination inventory, hash and required metadata; no assumption of full ACL/xattr support or separate physical failure domain. |
| [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | `mkdir recovered`; `cp -a backup/. recovered/` (fresh directory) | F / owner | Restore contents from backup, not original source. | Compare with separately trusted manifest and metadata; record elapsed time. Keep original and last-good backup intact. |
| [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | `mkdir backup`; `rsync -ani --exclude='*.tmp' data/ backup/` | F / owner for mkdir; R preview | `-a` archive, `-n` dry run, `-i` itemized; trailing slash copies contents. | Confirm exact physical source/destination, free blocks/inodes, no unexpected paths; dry run not proof later copy succeeds. |
| [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | `rsync -ai --exclude='*.tmp' data/ backup/` | F / owner after reviewed dry run | Actual bounded local copy; preserve last-good generation (new destination for new version). | Re-run dry run and verify trusted hashes and exact expected paths/modes; quick check may miss equal-size same-mtime corruption. |
| [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | `rsync -ani -c data/ backup/` (optional bounded comparison) | R / normal | Checksum-based transfer decision, not a cryptographic trusted-manifest contract. | Compare with independent SHA-256 catalog. `-a` does not imply `-A`, `-X`, `-H`; verify support and privilege for metadata extensions. |

**Configuration:** this module uses local copies and private generation catalog/manifests; no rsync daemon or remote transfer configuration. Never use deletion-based synchronization. Freeze source writes for consistent synthetic snapshot; retain two verified versions in Project 03. Separate copies on one disk are not independent physical disaster recovery.

### SC11 — System Boot, Maintenance and Recovery

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) | `uname -r`; `systemctl get-default`; `journalctl --list-boots` | R / admitted guest | Running kernel, default target and retained boot list. | Journal may not retain old boots; compare actual boot and service health, not just configured default. |
| [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) | Shutdown/reboot (normal guest controls, plan only) | H / supervised approved guest | Maintenance window, stop workload admission, verify backup and console; no host reboot command here. | Post-boot verify mount, kernel, time, service function and artifact integrity; rollback if agreed conditions fail. |
| [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | `systemctl list-dependencies default.target`; `systemctl get-default` | R / admitted guest | Inspect target graph and default target; dependency listing not full boot proof. | Correlate bounded boot logs and approved config; no target isolation/changes here. |
| [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | Rescue/emergency boot and config rollback (plan only) | H / supervised guest console | Use distro recovery workflow on disposable guest; inspect read-only first. | Compare known-good fstab and target, validate candidate, restore only known synthetic change, verify normal boot. Never deliberately break main system. |

**Configuration:** systemd default target link and target units, bootloader and `/etc/fstab`; distribution-specific recovery console. Rescue and emergency environments differ; emergency may mount root read-only. Do not assume network or all mounts available.

### SC12 — Practical Storage, LVM, Swap and Network Filesystems

| Lesson | Command / syntax | Safety / privilege | Purpose and options | Verification / caution |
|---|---|---|---|---|
| [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS`; `pvs`; `vgs`; `lvs` | R / approved guest, conditional | Map disk/partition/PV/VG/LV/filesystem/mount layers. | Require hypervisor attachment identity, capacity, parent topology and no use before scratch work; missing tools mean pending. |
| [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | GPT/partition/LVM/filesystem creation (manual names only: `fdisk`, `parted`, `pvcreate`, `vgcreate`, `lvcreate`, `mkfs.*`) | H / supervised admin | Separate approved disposable virtual disk; no generic executable formatting/initialization recipe. | Backup, second-person target confirmation, exact version manual; verify each layer, UUID, mount and synthetic marker. No physical disk passthrough. |
| [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) | `swapon --show`; `free -h`; `lsblk -f` | R / approved guest | Active swap inventory, memory/swap summary and filesystem view. | No active swap can be valid. Swap capacity not physical RAM. Check actual guest view. |
| [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) | Scratch swap setup/removal (`mkswap`, `swapon`, `swapoff` manual only); fstab candidate verification | H / supervised admin | Verify filesystem support, permissions, exact scratch target and memory headroom before deactivation. | No generic command recipe; validate candidate offline, verify active swap and boot only with console and rollback. |
| [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md) | `findmnt -t nfs,nfs4` | R / approved guest | Observe current NFS mounts; no result can be valid. | Check client identity, export, mount flags and known marker; network absence may block. Do not mount unknown server. |
| [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md) | Read-only NFS mount and systemd automount (plan only) | H / approved isolated virtual network and guest | Candidate source/export, `ro,noauto` or documented `x-systemd.automount`; no host shares. | Verify approved export and effective options, access and teardown; `noauto` semantics differ with automount; full network configuration deferred. |

**Configuration candidates (paper only):** `UUID=LAB-FS-UUID /mnt/labdata ext4 defaults,nofail 0 2`; `UUID=LAB-SWAP-UUID none swap defaults 0 0`; `lab-server:/export/lab /mnt/labnfs nfs ro,noauto 0 0`. These are mock identities. `/etc/exports` is server-side policy; client mount options do not establish server authorization. Check `fstab(5)`, `nfs(5)`, `systemd.mount(5)`, `systemd.automount(5)` and exact storage tool manuals before any supervised task.

## 4. Exit status and output interpretation — high-value exceptions

| Command / group | Interpretation | Verification |
|---|---|---|
| `find` | 0 for successful traversal even with no matches; nonzero error. | Compare expected inventory; inspect diagnostics. |
| `locate` / `getent` | `locate` no matches commonly nonzero; `getent` 2 if one or more requested keys not found, 1 missing/unknown DB or arguments, 3 enumeration unsupported (glibc). | Check local implementation; live file lookup or actual identity. |
| `findmnt` | 0 when result displayed; 1 can mean no matching filesystem or error. | Inspect filter, target and diagnostic. |
| `cmp`, `diff` | 0 same, 1 different; cmp >1 trouble, GNU diff 2 trouble. | Expected mismatch may be a successful negative test; verify exact input. |
| `sha256sum -c`, `sha512sum -c` | 0 when checks succeed; nonzero for verification failure; malformed-line handling depends on strict option. | Trusted expected manifest, paths, counts and metadata separately. |
| GNU `tar` | 0 success; 1 difference or files changed during creation depending on operation; 2 fatal error. | Review messages and independently restore; no blind acceptance of partial archive. |
| GNU `gzip` | 0 success, 1 failure, 2 warning. | Test stream and compare bytes. Other compressors and zip tools have their own codes. |
| `apt-get` | 0 normal operation; 100 error. | Transaction review and actual package/function; no inference from cached simulation. |
| `systemctl is-active`, `is-enabled` | Query status is command-specific; nonzero can represent expected inactive/disabled state or error; states like static can return success for `is-enabled`. | Inspect text and selected properties, manager and actual fresh marker; record enablement separately. |
| `journalctl` | Successful query can return no entries. | Verify boot/unit/time/priority permissions and retention. |
| `logrotate` | Nonzero indicates error; partial rotations may already have occurred. Debug does not modify files/state. | Check exact directory inventory and archive contents before retry. |
| `rsync` | 0 success; 23 partial transfer due to error, 24 partial transfer due to vanished source. Other codes in local manual. | Never promote partial generation; compare independent expected file set, hashes and metadata. |
| `fsck` | Bit values 0 no errors, 1 corrected, 2 reboot needed, 4 uncorrected, 8 operational error, 16 usage/syntax, 32 canceled, 128 shared-library error. Combined statuses possible. | Only supervised scratch checking; do not infer successful repair from 1; consult filesystem-specific checker and recovery plan. |
| `mount` / `umount` | Command-specific bit/status values; check exact local manual. | Confirm actual mount table and scope; a failed command can leave partial state. |

Expected nonzero example in a fresh fixture (F owner creates only a synthetic comparison file):

```bash
printf 'changed\n' > changed.txt || exit 1
if cmp -s data/a.txt changed.txt; then
    rc=0
else
    rc=$?
fi
printf 'cmp status=%s\n' "$rc"
test "$rc" -eq 1
```

The expected final test passes only if files differ (not if `cmp` failed to read a file). This is not permission to ignore other command errors.

## 5. Calculation and interpretation quick reference

| Concept | Rule / worked example | Caveat |
|---|---|---|
| Octal mode | r=4, w=2, x=1; `640` = rw-r-----; `750` = rwxr-x---. | Directory permissions have different operational effects. |
| Creation mask | requested mode AND bitwise NOT mask; 0666 & ~0027 = 0640, 0777 & ~0027 = 0750. | Default ACL may change creation algorithm; never ordinary subtraction as general rule. |
| Special bits | 4000 setuid, 2000 setgid, 1000 sticky; 2770 = setgid + rwxrwx---. | Lowercase s/t means corresponding execute bit set; uppercase S/T means unset. Do not create privileged executables. |
| ACL mask | effective named user/group rights = entry intersect mask; rw- ∩ r-- = r--. | Owner and other entries not constrained by ACL mask; check actual credentials, traversal and MAC. |
| Block usage | allocated bytes = `stat` blocks `%b` × unit `%B`; 80 GiB used / (80+20 available) = 80%. | Reserved blocks, rounding, sparse files, shared extents and mount scope can affect results. |
| Inodes | 900 used of 1000 total = 90%. | Free bytes do not imply available inodes. |
| Units | 1 KiB = 1024 bytes; 1 MiB = 1,048,576 bytes; 1 kB = 1000 bytes. | Tool output may use ambiguous labels; record exact units. |
| Compression | 100 MiB to 25 MiB = 4:1 original:compressed, 75% saved. | Include format/level, CPU and memory; not proof of data integrity. |
| RAID awareness | Two 10 GiB disks: RAID0 roughly 20 GiB raw, RAID1 roughly 10 GiB raw. | Before overhead; no substitute for backup. |
| Scheduling | `15 2 * * *` = 02:15 daily in scheduler timezone. | DST, missed runs, scheduler syntax and environment matter. |
| Timestamp | 23:00 UTC + 05:30 = 04:30 IST next day. | Include date and offset; UTC for correlation. |
| Recovery objectives | g002 captured 10:00, incident 10:45: 45-minute recovery-point age; g001 09:00: 105 minutes. | RPO is acceptable loss interval, not backup duration; RTO target is acceptable recovery time, measured end-to-end, not just copying. |

## 6. Configuration lookup and change contract

This is an index of mechanisms, not a second configuration tutorial. Refer to the exact lesson and lab before changing anything. Candidate files belong in private fixtures. Every candidate must have its scope, version, backup, validation, actual test and rollback recorded.

| Mechanism | Candidate or inspection | Do not infer |
|---|---|---|
| Account database and ACL | `getent`, `id`, `getfacl`; `man 5 acl` | Database membership is not current process credentials; metadata is not effective authorization. |
| sudoers | Candidate `visudo -c -f CANDIDATE` | Valid syntax is not least privilege. |
| fstab | Candidate `findmnt --verify --tab-file FILE` | Boot/mount success; `ro` is not universal no-write protection. |
| APT/DNF repository and pinning | Cached query and approved transaction review | Authentic package source without signature/trust review; guaranteed rollback. |
| systemd unit | Candidate `systemd-analyze --user verify` and effective properties | Actual service health; user-manager availability. |
| logrotate | Private candidate plus private `-s` state, debug first | Active rotation or hard disk cap. |
| cron/timer/at | Parse expression, review job and activation state | Actual successful execution or exactly-once behavior. |
| PAM/systemd limits and sysctl | Read current process/key, candidate on paper | Global settings automatically applied to current processes. |
| MAC/encryption | Observe policy/mapping and actual authorized access | Permission bits alone determine access; encryption is backup. |
| Backup catalog | Generation, capture time, trusted hash and metadata | Restore success without independent recovery test. |

### 6.1 Illustrative candidate structures (not installable as printed)

These are review aids only; substitute verified paths, identities and versions in the corresponding project or lab. Do not paste into system directories. A candidate may be syntactically valid but operationally unsafe.

```ini
# User service: illustrative; verify actual executable and fixture paths
[Unit]
Description=Bounded synthetic lab service
[Service]
Type=oneshot
ExecStart=/usr/bin/printf lab-marker
TimeoutStartSec=15s
Restart=no
```

```ini
# Relative single activation: reviewed matching lab service needed
[Unit]
Description=One bounded lab activation
[Timer]
OnActiveSec=15s
AccuracySec=1s
Unit=lab-example.service
```

No `[Install]` is needed for this manually started demonstration. Do not add recurring triggers or persistence to satisfy a test. Verify the timer activation count and remove the schedule; not a production exactly-once guarantee.

```text
# Private logrotate candidate; replace mock path with exact admitted log path
/ABSOLUTE-LAB-PATH/logs/demo.log {
    size 4k
    rotate 3
    missingok
    notifempty
    create 0600
}
```

No hooks or system-wide scheduler here. Review directory ownership and actual writer behavior; a debug run must precede any approved actual rotation. The 4 KiB/three-generation example matches the local project design, not a general retention policy. A typical size-based policy is evaluated when invoked; it is not a hard quota.

## 7. Verification checklists for common operations

| Operation | Before | Independent after-check |
|---|---|---|
| Permission/ACL | Exact path/type, owner, group, ancestor access, baseline ACL | `stat`, `getfacl`, actual authorized and denied non-root operations under fresh credentials |
| Storage inventory/mount | Guest and resource identity, type, mount/holder state, backup | Actual mountpoint/source/type/options, bounded marker; verify unmount/cleanup |
| Package/patch | Release, repo/signature policy, plan, free space, service baseline | Package version, executable/function, logs, recovery/rollback decision |
| Service/timer | Unit and identity, executable, candidate validation, bounded time and scope | Selected runtime and enablement states, fresh unique marker, negative exit, journal timeline, no extra invocation |
| Rotation | Log path, writer quiescence, retention budget, private state, debug | Archive equality, new log mode, next write, generation count, unchanged unrelated logs |
| Archive/backup | Source inventory, freeze writes, destination and trusted manifest | Independent restore, exact expected file set, hashes and metadata, previous version intact |
| Recovery | Approved console/restore destination, known-good config/data | Functional outcome, time and evidence, preserved original, cleanup and remaining limitations |

## 8. Build your version-aware personal reference

Fill one row for each command you actually use. Do not memorize unsupported flags or record secrets. If unavailable, use a paper example and mark P for required live verification. Do not count the same lab run twice as independent project mastery.

| Lesson/path | Provider/version | Syntax/options | Class/privilege and target | Expected result/status | Actual result/status | Independent check | Cleanup/rollback | Evidence class |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### Rapid review before advancing

Without notes, explain why a root test cannot demonstrate an ordinary-user denial; why `find` can exit 0 with no matches; why `df` and `du` disagree; why an inactive oneshot may be healthy; why logrotate debug is not retention evidence; why a successful backup command is not a restore test; why a matching hash does not establish authenticity. Then verify the relevant answer with the original lesson and an admitted fixture. Use [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md) for progressive exercises and [mastery assessment](mastery-assessment.md) for the module exit decision.

**Scope boundary:** advanced text processing/bulk actions belong to Module 03; remote SSH, transfers and network administration to Module 04; deep performance/incident diagnosis to Module 05; integrated readiness to Module 06. No advanced production orchestration or certification claim. This reference does not resolve the parent roadmap's existing freeze requirements, nor does its existence establish learner mastery.
