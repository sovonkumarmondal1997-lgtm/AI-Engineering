# 45 — Swap Configuration and Persistent UUID-Based Mounts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/`  
**Scheduled lesson:** 49/70; original file number: 45  
**Level:** Beginner to practical intermediate, with advanced operational awareness  
**Suggested effort:** 5–7 hours plus a supervised disposable-VM practical.

> **Safety contract:** On an ordinary workstation execute only read-only inspection and the private text-fixture lab. All swap creation, activation, deactivation, persistent system configuration edits, mount changes and reboot tests belong exclusively to an explicitly authorized disposable Linux VM with verified snapshot/recovery access, no host shares or disk passthrough and an instructor-confirmed scratch resource. Never run `mkswap`, `swapon` activation, `swapoff`, `mount` activation, or fstab changes against the primary computer or existing swap. Never deliberately exhaust RAM, trigger OOM, force swapping or use global activation/deactivation commands as tests. Stop on any ambiguous device, duplicate identifier, insufficient headroom or unavailable recovery access. Installed privileges are not authorization.

## 1. Purpose, prerequisites and learning outcomes

A machine can have free disk space and yet fail a memory allocation; an application can also write to a directory that appears correct while the intended disk is not mounted. These are different failure classes, but both arise when configuration intent, kernel state and actual resource identity are confused. This lesson connects the virtual-memory subsystem to storage administration and teaches how to configure persistence without creating an unreliable boot dependency.

### 1.1 Prerequisite reuse

| Earlier material | Required ability |
|---|---|
| [44 — GPT, filesystems and LVM](44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | Identify disk, partition, logical volume and filesystem; confirm scratch-device identity |
| [15 — Mounts and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Distinguish directory, active mount and configured mount |
| [35 — Resource limits](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | Distinguish process limits from usage and machine capacity |
| [14 — Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Interpret topology and identifiers |
| [36 — Cgroups](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Explain container memory budgets |
| [48 — Kernel parameters](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | Interpret swappiness and overcommit without changing them |
| [41 — Encryption](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | Explain data-at-rest exposure |
| [50 — Boot recovery](../SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | Describe recovery console, dependency and rollback gates |

Recall Stage 0 virtual addresses, physical RAM, pages, backing storage and page faults. If any term is unclear, revise those fundamentals first. File 44 owns actual partition and LV creation; this lesson consumes an already approved scratch resource. File 46 will own remote storage and automounting; do not introduce remote swap or network-mount exercises here.

### 1.2 Outcomes

Explain which pages may be swapped and why; identify active swap and its usage from independent interfaces; distinguish swap file, partition and LV; reason about filesystem restrictions; calculate approximate capacity and performance budgets without stress testing; plan a supervised creation/activation/deactivation lifecycle; construct and validate persistent UUID-based data mounts and swap entries; detect wrong, absent or ambiguous identifiers; verify actual state separately from fstab; plan rollback and defend boot safety. A live practical is not complete until the authorized guest evidence is recorded.

### 1.3 Evidence and action classifications

D = documented behavior; I = illustrative values; S = simulation; E = actual observation; P = pending. Example UUIDs are fictional. R = read-only observation, F = private bounded regular-text-file exercise, H = high-impact administrative operation, V = explicitly authorized guest-only subset of H. No H or V command is an executable ordinary-host lab. Predict the result before consulting the installed manual, then execute permitted checks, record status and actual values, and compare independently. Do not treat expected output as observed output.

## 2. Swap fundamentals and internal mechanisms

### 2.1 Virtual memory is not swap

A process uses a virtual address space. The CPU translates virtual addresses to physical frames through page tables and translation caches. A mapping may be reserved before it has a resident physical page. On first access the kernel may allocate a page, obtain it from a file, or load data from backing storage. A page fault is an event requiring kernel handling, not necessarily an error or disk access. A protection violation or invalid mapping may instead terminate the operation.

RAM is where ordinary CPU-accessible resident pages live. Swap provides backing for selected reclaimable memory, commonly anonymous pages that otherwise have no file from which to reconstruct their data. Anonymous memory includes many heap and stack pages. Shared anonymous memory and tmpfs pages can also use swap under applicable kernel policies. Clean file-backed cache can often be discarded and read again from its original file; dirty file-backed pages may need writeback. Pinned pages and many kernel allocations cannot simply be swapped. The operating system therefore cannot move every byte in RAM to disk to manufacture arbitrary additional resident capacity.

```text
Process virtual address
         |
   page-table lookup
     /           \
resident          not resident
   |                  |
RAM frame        page fault handler
                      |
            +---------+---------+
            |                   |
      file-backed load      anonymous page
      or zero allocation    stored in swap
                                |
                       recover page into RAM
                                |
                       resume memory access
```

This diagram is conceptual, not a complete fault-handler call sequence. Reclaim selects pages based on kernel policies, available resources and workload behavior. When an anonymous page is stored in swap, the kernel tracks its backing location; when it is accessed again, its contents may be brought into RAM. A page can also remain resident while a valid swap copy exists. Swap usage is not equal to instantaneous nonresident bytes in every accounting situation. Never add RSS values from unrelated processes and equate them to physical RAM consumption: shared pages can be counted more than once.

### 2.2 Why swap exists

A modest swap area can provide a place for cold anonymous pages and allow memory reclaim to retain useful file cache. It can absorb certain temporary pressure episodes, depending on workload and policies. It does not guarantee successful allocation, preserve a process after power failure, or replace adequate RAM. If working sets are repeatedly evicted and faulted back in, useful progress can collapse while I/O rises; this is commonly called thrashing. Slow storage, random access patterns and competing workloads amplify latency. A machine can report nonzero swap usage with no current problem if previously swapped pages remain cold. Diagnose activity and service impact, not a single usage number.

| Concept | What it represents | What it does not prove |
|---|---|---|
| Virtual address space | Process-visible address mappings | Resident RAM or allocated swap |
| Resident memory | Pages currently resident | Exclusive physical usage across all processes |
| MemAvailable | Kernel estimate of memory available for new work without swapping | Guaranteed allocation budget or cgroup headroom |
| SwapTotal | Total active swap capacity in visible kernel view | RAM-equivalent latency |
| SwapFree | Currently unallocated active swap capacity | A guarantee of workload success |
| Swap activity | Pages moved in/out over an interval | Cause of all service latency |
| OOM | Allocation could not be satisfied within applicable constraints | Proof that the physical disk is full |

### 2.3 Swap, memory limits and compressed mechanisms

Reuse File 35 for RLIMIT_AS: an address-space ceiling can stop allocation even with free RAM and swap. Reuse File 36 for cgroup v2: `memory.max` and `memory.swap.max` constrain different accounting categories. A workload may hit its memory limit although the host reports spare capacity; the current visible local cgroup ceiling may itself be constrained by ancestors. Adding host swap does not override those restrictions. An OOM kill can occur without all host swap being consumed. Commit accounting, overcommit policy, reclaimability, zone constraints and allocation flags matter. Do not compute an unconditional allocation limit by adding MemAvailable and SwapFree.

`vm.swappiness` influences the relative reclaim cost model for anonymous versus file-backed pages; it is not a percentage of RAM at which swapping starts. Do not tune it in this lesson. zram exposes a compressed RAM-backed block device that can be used for swap; it consumes RAM and CPU. zswap is a compressed RAM cache for swap pages, with a backing swap mechanism. Compression effectiveness depends on data, CPU and configuration. Neither makes RAM free or turns storage into a faster memory tier. Some systems use these mechanisms automatically; do not assume their absence or disable them.

Hibernation is distinct from ordinary swap. It may use a designated resume device and, for a file, a resume offset and other platform-specific setup. Removing, reformatting or changing a resume area can break resume or expose saved memory. Never modify existing resume configuration during a scratch lab. Production migration of swap requires a separately approved hibernation, encryption and recovery plan.

## 3. Swap areas and storage requirements

### 3.1 File, partition and logical volume

```text
Swap subsystem
   |                    |                     |
regular swap file       swap partition        dedicated swap LV
   |                    |                     |
filesystem extents      disk block range      device-mapper mapping
   |                    |                     |
backing storage         backing storage       PV/VG backing storage
```

A swap partition is a dedicated block-device range. A swap LV is a logical block device reserved for swap. Neither holds a normally mounted data filesystem. A swap file is a regular file on a supporting mounted filesystem, with allocation characteristics the kernel accepts for swap. When active, the kernel uses suitable backing mappings rather than performing ordinary application file writes through a pathname on every page-out. The file must remain valid for the lifetime of the swap area. Do not truncate, move, delete or overwrite an active swap file. A swap area is initialized with swap metadata; it is not ext4 and does not expose a directory tree.

| Choice | Benefits | Constraints and trade-offs |
|---|---|---|
| File | Flexible placement and resizing via controlled replacement; no new partition required | Competes with filesystem free space; allocation, permissions, CoW and snapshot restrictions; depends on containing mount |
| Partition | Dedicated range, clear isolation from file allocation | Partitioning and resizing are high-impact; requires approved topology and spare capacity |
| Thick LV | Managed capacity, separate identity and allocation | Depends on LVM activation and verified VG extents; never overwrite data LV |
| Compressed RAM-backed swap | May reduce storage I/O for compressible pages | Uses RAM and CPU; policy and measurement required |

A swap file should be private, normally root-owned and mode 0600. Mode 0600 grants read/write to owner, none to group and others. A secure mode does not encrypt the file, protect against authorized privileged reads, or prove a safe allocation layout. The filesystem and underlying storage must support the intended swapfile configuration. Sparse files created by setting a logical size can contain holes; a 256 MiB apparent length does not imply 256 MiB allocated. Preallocation support depends on filesystem and kernel. On Btrfs, supported swapfiles require special allocation constraints such as no holes, no copy-on-write and compatible extent placement/profile; active swapfiles also restrict certain snapshot and relocation operations. Use the installed Btrfs procedure only in an approved guest. On XFS, preallocated swapfile support depends on kernel version; even on ext4 validate allocation and supported features. Overlay, network and temporary in-memory filesystems are not suitable generic lab targets. Do not force activation after a refusal. No universal `fallocate`, `truncate` or `dd` recipe is safe for every filesystem.

### 3.2 Identity is more than a filename

Before initializing any area, compare its approved purpose with `lsblk`, mount state, swap state and the underlying storage graph. A blank `MOUNTPOINTS` value alone does not establish that a device is unused. It might be an LVM PV, encrypted container, RAID member, existing swap or a device mounted in another namespace. A regular file can be a symlink or hard link to valuable data. Verify ownership, type, canonical path, link count, expected size and parent filesystem. The instructor must confirm the identity again immediately before any write. No operation should target a generic `/dev/sdX` placeholder. See File 44 for device identity and second-person confirmation.

`mkswap` creates swap metadata and can overwrite signatures and data; it is not a capacity inspection command. `swapon` enables the initialized area in the kernel. `swapoff` removes an area from active service, requiring the kernel to relocate or recover needed pages. It may fail if resources are insufficient. A successful initialization does not prove activation is possible. A successful activation does not prove the area is persistent or useful for a specific workload. Existing active areas must be preserved. Priorities influence preference among areas; areas of equal highest priority may be used in round-robin allocation. Do not assume performance scales linearly or change priorities merely to induce a test.

### 3.3 Confidentiality and disposal

Process secrets, training samples, application objects and temporary tokens may reside in anonymous memory. Swap can contain those bytes. An unencrypted swap partition or file may therefore expose sensitive content after shutdown. Encryption of the actual backing layer, appropriate key lifecycle and access control are separate from file permission checks. A random key per boot can complicate hibernation; never invent a production encryption policy. Backups, snapshots, thin storage and SSD behavior complicate secure deletion. Removing a filename is not reliable media sanitization. Use synthetic guest data only, then dispose of the approved virtual disk according to its lifecycle policy. Do not inspect raw real swap contents or copy them into diagnostic records.

## 4. Observation commands and quantitative reasoning

### 4.1 Command reference

| Command or interface | Interpretation | Class |
|---|---|---|
| `swapon --show` | Current active swap rows; no rows may mean none active | R |
| `swapon --show --bytes --output NAME,TYPE,SIZE,USED,PRIO` | Explicit columns, byte units for size and used | R |
| `cat /proc/swaps` | Kernel-reported active areas, size and used in KiB | R |
| `free -h` / `free -k` | Human-friendly or KiB summary; compare available and swap | R |
| `grep -E '^(MemTotal|MemAvailable|SwapTotal|SwapFree):' /proc/meminfo` | Kernel summary fields (reported kB in this interface conventionally KiB) | R |
| `vmstat 1 3` | Bounded sampling; first rate report generally since boot, subsequent reports interval rates; consult local units | R |
| `lsblk -f` | Filesystem and block inventory, not complete proof of ownership | R |
| `findmnt --mountpoint /mnt/labdata` | Check exact mountpoint, unlike `--target` containing-filesystem lookup | R |
| `blkid` | Inspect signatures; unprivileged cached results may be incomplete; guest-specific probe requires confirmed resource | R |
| `findmnt --fstab --tab-file FILE` | Read alternate fstab, not live state | R |
| `findmnt --verify --tab-file FILE` | Check parsability and usability; not an activation or a boot test | R |
| `mkswap`, activation with `swapon`, deactivation with `swapoff` | State changes, guest only with exact authorized target and manual | V |

Do not use all-area operations (`swapon -a`, `swapoff -a`), bulk mounting, force options, or global configuration reloads on the ordinary host. Do not collect raw device identifiers or mount options containing credentials into shared notes. When observing actual outputs, record exit status: a missing utility or permission error is not a zero swap measurement. In a container, `/proc` and `free` may expose broader kernel values than cgroup budget; compare scope explicitly.

### 4.2 Worked examples (I)

**Capacity versus performance.** A guest has 4 GiB RAM and 2 GiB active disk-backed swap. Nominal backing capacities sum to 6 GiB, but this is not 6 GiB RAM and not an exact commitment or allocation guarantee. If 3.5 GiB of repeatedly accessed pages require residency along with other services, the remaining RAM may not accommodate everything even if swap is empty. The performance question is about the active working set, reclaim behavior and latency rather than the sum.

**Utilization.** A 2 GiB area has 768 MiB used. Total = 2 × 1024 = 2048 MiB. Free = 2048 − 768 = 1280 MiB. Usage fraction = 768 / 2048 = 37.5%. This is a capacity snapshot. It says nothing about how many pages are moving per second.

**Approximate transfer time.** Assume 256 MiB of pages must be read and an effective sequential-equivalent throughput of 128 MiB/s. An idealized payload-only calculation gives 256/128 = 2 seconds. Real swap-in may involve fragmented accesses, queueing, reclaim, competing I/O, compression and faults. There is no guaranteed two-second swapoff duration. A simplified separate latency model: 1000 serialized 4 KiB operations at 0.5 ms per operation take 500 ms; payload is 4000 KiB ≈ 3.91 MiB. These examples illustrate why raw sequential bandwidth is insufficient to predict random page access.

**Headroom screen before deactivation.** Available-memory estimate 1024 MiB, target swap used 256 MiB, anticipated growth 128 MiB, reserved headroom 512 MiB. Model remainder = 1024 − 256 − 128 − 512 = 128 MiB. A conservative preliminary screen passes, not authorization. If available drops to 768 MiB, remainder = −128 MiB: hold. Real swapoff may use other swap, require different amounts of resident memory or fail despite a passing screen. Re-check just before action, monitor pressure and require an independent human decision. No synthetic test allocates these amounts.

**Storage capacity.** A filesystem reports 1536 MiB available to the relevant identity. An approved 256 MiB scratch swapfile plus expected 512 MiB output growth and 512 MiB reserve leaves 256 MiB modeled slack. This arithmetic ignores metadata, quota, reservations, thin pool pressure, alignment and actual allocated blocks. Verify `df` and the backing layer, not only apparent file length. A 256 MiB request may yield a slightly smaller usable active area due to swap metadata and page alignment. Compare observed capacity with the installed utility and kernel rather than assuming equality.

## 5. Persistent UUID-based filesystem mounts and swap

### 5.1 Configuration versus runtime

A filesystem UUID identifies filesystem metadata; a swap UUID identifies swap metadata. PARTUUID identifies a partition entry, not the content stored there. The LVM LV identifier is yet another namespace. Reformatting may change filesystem UUID while PARTUUID remains unchanged. Cloning can duplicate either identifier. Stable naming is useful because device enumeration can change across boots, but uniqueness is a necessary assumption to verify. A copied UUID is not an independent identity check. Use actual inventory, exact topology, expected filesystem type and a confirmed unique match. File-backed swap is normally referenced by its absolute file path in fstab, not by assuming a swap header inside a regular file is discoverable as a block UUID. Verify the parent filesystem's own UUID mount and ordering.

The mountpoint is an ordinary directory until a filesystem is mounted there. Mounting covers the directory's previously visible entries; those entries are not deleted. If an optional data mount fails, a service can accidentally write into the underlying root filesystem. Require exact mount identity and functional readiness before starting dependent workloads. `findmnt --target /mnt/labdata` may return the containing root mount even when the dedicated data mount is absent. `--mountpoint` tests the exact mount location. Compare source identity and filesystem type too, since an unexpected filesystem can occupy the correct path.

```text
Persistent intent                     Actual state
/etc/fstab                            kernel mount table + /proc/swaps
     |                                          ^
boot manager / systemd generator                 |
     |                                          |
mount units + swap units ---- authorized activation
     |
service dependency and acceptance checks
```

Systemd usually translates fstab entries into mount and swap units; changes to a real fstab require appropriate manager configuration refresh and a separately authorized activation test. A reload of manager configuration is not itself mounting or activation. A configured entry does not mean active; a runtime-only swap area may disappear on reboot. A running mount does not prove that the next boot will recreate it. Native units and other mechanisms can affect actual persistence, so inspect the installed environment. Never edit generated unit files as a persistence solution.

### 5.2 Six fields of fstab

The following are paper examples using deliberately fictional placeholders, not deployable entries:

```text
# source                target       type  options         dump pass
UUID=LAB-FS-UUID         /mnt/labdata ext4  defaults,nofail 0    2
UUID=LAB-SWAP-UUID       none         swap  defaults        0    0
/approved/lab/swapfile   none         swap  defaults        0    0
```

The swap file row is an alternative to the swap block-device row, not an instruction to enable both. `fs_spec` selects the source; `fs_file` indicates the target (`none` for swap); `fs_vfstype` describes type; `fs_mntops` is a comma-separated option list; `fs_freq` is legacy dump selection; `fs_passno` controls filesystem-check policy in relevant boot tooling. Conventional ext4 root pass is 1, other eligible ext filesystems 2, disabled checks 0. Swap uses 0 0, and filesystem-specific and systemd behavior can differ. Never put a swap area through a normal filesystem check or mount it as a directory. For spaces in fstab fields use the format's escaping rules (for example `\040`), not ordinary shell quoting assumptions. The local lab restricts itself to simple fixed paths and fields to avoid teaching a false general parser.

`defaults` requests normal default behavior of installed tooling; it does not guarantee identical effective options on every distribution. `nofail` can make a configured mount or swap nonessential to boot in systemd's dependency model, but does not make the data ready or eliminate every failure, timeout or service dependency. Use it only for genuinely optional storage. `noauto` avoids usual automatic activation, but other explicit dependencies or manual operations may still activate the unit. Do not use it to conceal missing required data. An essential data mount should instead have explicit service ordering and readiness requirements; File 50 owns the detailed target graph. `pri=` sets swap preference when supported; do not change it to force activity. Network mount options and automount are deferred to File 46.

### 5.3 Verification ladder

1. Establish source ownership, filesystem/swap type, expected identifier and exactly one matching approved resource; confirm no duplicate clone.
2. Review the candidate text: fields, spelling, target, options, check policy, mount dependency and swap-file path if applicable. Preserve a known-good original outside the candidate and protect both.
3. Parse alternate candidate without activation; use `findmnt --fstab --tab-file` with explicit columns. This displays interpretation, not complete validity.
4. Run `findmnt --verify --tab-file` in the approved environment; inspect errors and warnings individually. A nonexistent fictional target is expected to fail usability, even if syntactically parseable. Verification may depend on local resource accessibility and version. It is not proof of correct identity or future boot success.
5. Only after approval, install reviewed configuration in the disposable guest, refresh manager configuration as documented, and test only the specific scratch mount or area. Never use `mount -a` to test candidate text on a host. Compare actual kernel state with the independent inventory and marker.
6. Reboot only with a separate approved maintenance window, snapshot and console access. Record changed guest boot identity, exact persistent mount and swap state, protected resources and functional data checks. A boot reaching login is not sufficient.

## 6. Guided practical A — read-only and synthetic validation

Use Bash as a normal user. Required for the local workflow: Bash, util-linux findmnt and swapon, procps free, GNU Coreutils (`mktemp`, `stat`, `sha256sum`, `cmp`, `cp`, `rm`, `rmdir`). No packages need installing for the concept exercise; if absent, record P and use paper predictions. Do not run as root. Use a fresh terminal, no concurrent modifications, a private local home and a small workspace (under 16 KiB payload, filesystem allocation overhead excluded). All fixture paths are fixed within the newly created directory. The fixture policy is narrower than full fstab grammar and is not a production security scanner.

### 6.1 Observe active state (R)

Predict whether active swap is present; do not infer from disk size. Run the commands separately if one fails; record each exit status immediately. The observation block emits only selected non-secret fields for evidence; inspect full `swapon --show` and `lsblk -f` locally in the approved guest if needed, but redact identifiers when sharing.

```bash
if (( EUID == 0 )); then
    printf 'Run observations as a normal user.\n' >&2
else
    swapon --show --bytes --noheadings --output TYPE,SIZE,USED,PRIO
    printf 'swapon_status=%s\n' "$?"
    free -k
    printf 'free_status=%s\n' "$?"
    grep -E '^(MemTotal|MemAvailable|SwapTotal|SwapFree):' /proc/meminfo
    printf 'meminfo_status=%s\n' "$?"
    awk 'NR>1 {n++; size+=$3; used+=$4} END {printf "swap_rows=%d size_KiB=%d used_KiB=%d\n",n,size,used}' /proc/swaps
    printf 'proc_swaps_status=%s\n' "$?"
    findmnt -n -o FSTYPE --target /
    printf 'root_type_status=%s\n' "$?"
fi
```

Compare row count and total KiB × 1024 against `swapon` byte units; compare SwapTotal and SwapFree with `free`. Activity can change between reads; a discrepancy is a reason to check timestamps and units, not silently alter output. A zero row count with status zero supports no active swap in the visible view. Nonzero swap usage is not a fault by itself. If no access, keep evidence unavailable. A root refusal requires a normal-user terminal, not modification of the guard.

### 6.2 Create reference and candidate (F)

The synthetic approved inventory has two distinct UUIDs. The third fictional UUID will represent an unknown source. The reference is deliberately independent of the candidate; never update it to make a failing candidate pass. These files are not system configuration. The following block is intended for a fresh Bash shell; if setup fails, stop and inspect the private directory before cleanup.

```bash
if (( EUID == 0 )); then printf 'Root prohibited\n' >&2; return 64 2>/dev/null || exit 64; fi
umask 077
lab=$(mktemp -d "$HOME/lesson45.XXXXXXXX") || exit 1
printf 'Workspace: %s\n' "$lab"
cat > "$lab/reference" <<'ROWS'
UUID=11111111-1111-4111-8111-111111111111 /mnt/labdata ext4 defaults,nofail 0 2
UUID=22222222-2222-4222-8222-222222222222 none swap defaults 0 0
ROWS
cp -- "$lab/reference" "$lab/candidate"
sha256sum -- "$lab/reference" > "$lab/reference.sha256"
findmnt --fstab --tab-file "$lab/candidate" --raw --noheadings -o SOURCE,TARGET,FSTYPE,OPTIONS
printf 'parse_status=%s\n' "$?"
```

Predict two rows, the first ext4 and second swap. Parse output deliberately omits fields 5 and 6 in this query; therefore compare the complete text too. `findmnt --verify --tab-file "$lab/candidate"` is a read-only additional check, not part of the required deterministic pass: the invented sources and target are not provisioned. Record the actual diagnostics and status; do not create the target or activate anything to silence the errors. The fixture reference itself is not a deployable fstab.

### 6.3 Guarded exact-contract checker (F/R)

The tool validates a tiny expected two-line contract and calculates a conservative swapoff screening budget. It does not discover devices, parse arbitrary fstab grammar or authorize operations. It compares exact bytes to the embedded approved rows rather than trusting a mutable candidate or using `eval`. All inputs are bounded; exit 0 means simulation only, 1 means hold, 64 means invalid input. Paths are fixed relative to the script's private location. The exercise assumes a trusted single-user directory, not adversarial concurrent replacement.

```bash
cat > "$lab/check.sh" <<'SCRIPT'
#!/usr/bin/env bash
set -u
reject() { printf 'INPUT_REJECTED\n' >&2; exit 64; }
(( EUID != 0 )) || reject
(( $# >= 1 )) || reject
case $1 in
  config)
    (( $# == 1 )) || reject
    dir=$(cd -- "$(dirname -- "$0")" && pwd -P) || reject
    [[ $dir == "$HOME"/lesson45.* && -d $dir && ! -L $dir && -O $dir ]] || reject
    [[ $(stat -c '%a' -- "$dir") == 700 ]] || reject
    f=$dir/candidate
    [[ -f $f && ! -L $f && -O $f ]] || reject
    [[ $(stat -c '%a:%h' -- "$f") == 600:1 ]] || reject
    size=$(stat -c '%s' -- "$f") || reject
    (( size <= 1024 )) || reject
    if cmp -s -- "$f" - <<'ROWS'
UUID=11111111-1111-4111-8111-111111111111 /mnt/labdata ext4 defaults,nofail 0 2
UUID=22222222-2222-4222-8222-222222222222 none swap defaults 0 0
ROWS
    then printf 'CONTRACT_MATCH_REVIEW_ONLY\n'; exit 0
    else printf 'CONTRACT_HOLD\n'; exit 1; fi
    ;;
  headroom)
    (( $# == 5 )) || reject
    shift
    for n in "$@"; do
        [[ $n =~ ^(0|[1-9][0-9]{0,6})$ ]] || reject
        (( n <= 1048576 )) || reject
    done
    remainder=$(( $1 - $2 - $3 - $4 ))
    printf 'modeled_remainder_MiB=%d\n' "$remainder"
    if (( remainder >= 0 )); then
        printf 'HEADROOM_SCREEN_REVIEW_ONLY\n'; exit 0
    else printf 'HEADROOM_HOLD\n'; exit 1; fi
    ;;
  *) reject ;;
esac
SCRIPT
chmod 600 -- "$lab/check.sh"
bash -n "$lab/check.sh" || exit 1
bash "$lab/check.sh" config
printf 'contract_status=%s\n' "$?"
bash "$lab/check.sh" headroom 1024 256 128 512
printf 'headroom_status=%s\n' "$?"
bash "$lab/check.sh" headroom 768 256 128 512
printf 'headroom_status=%s\n' "$?"
```

Expected D/S: initial contract status 0; 128 MiB remainder status 0; −128 MiB remainder status 1. Inputs are MiB integers (maximum 1,048,576 each); the model excludes measurement uncertainty, kernel behavior and future changes. An accepted result must never be wired to `swapoff` or automatic remediation. The exact-byte comparison also rejects harmless whitespace changes; that is an intentional contract policy, not a claim that all rejected text is invalid fstab.

### 6.4 Failure, preservation, recovery (F)

Change only the candidate to a wrong but syntactically plausible UUID. Verify parsing separately. Keep the failed candidate as evidence, compare reference digest and restore from the untouched reference. Never edit `/etc/fstab`.

```bash
cat > "$lab/candidate" <<'ROWS'
UUID=11111111-1111-4111-8111-111111111111 /mnt/labdata ext4 defaults,nofail 0 2
UUID=33333333-3333-4333-8333-333333333333 none swap defaults 0 0
ROWS
findmnt --fstab --tab-file "$lab/candidate" --raw --noheadings -o SOURCE,TARGET,FSTYPE,OPTIONS
printf 'wrong_candidate_parse_status=%s\n' "$?"
bash "$lab/check.sh" config
printf 'wrong_candidate_contract_status=%s\n' "$?"
cp -- "$lab/candidate" "$lab/rejected"
sha256sum -c -- "$lab/reference.sha256" || exit 1
cp -- "$lab/reference" "$lab/candidate"
cmp -- "$lab/reference" "$lab/candidate" || exit 1
bash "$lab/check.sh" config
printf 'restored_contract_status=%s\n' "$?"
bash "$lab/check.sh" headroom 01024 256 128 512
printf 'malformed_status=%s\n' "$?"
```

Expected: wrong candidate parse status 0, contract status 1, restored status 0, leading-zero malformed status 64. Confirm that `rejected` still differs from `reference` and that the digest is unchanged. A successful parse and a plausible UUID shape do not establish actual identity. Here the approved fictional inventory is the independent authority; on a real guest the authority must include actual unique device mapping and change approval. A SHA-256 digest detects changes relative to a trusted baseline, not malicious replacement of both data and baseline.

### 6.5 Cleanup (F)

Before cleanup retain only a redacted evidence summary. The guard checks the exact directory and inventory and refuses unexpected entries. It never uses recursive deletion. If the guard refuses, inspect only the recorded private path and resolve the discrepancy manually; do not broaden removal or follow a link. This is not a concurrent hostile-filesystem protection mechanism.

```bash
cleanup45() (
    (( EUID != 0 )) || exit 64
    [[ ${lab:-} == "$HOME"/lesson45.* && -d $lab && ! -L $lab && -O $lab ]] || exit 64
    [[ $(stat -c '%a' -- "$lab") == 700 ]] || exit 64
    cd -- "$lab" || exit 1
    shopt -s dotglob nullglob
    entries=(*)
    (( ${#entries[@]} == 5 )) || { printf 'Unexpected inventory; stop\n' >&2; exit 1; }
    for f in reference candidate reference.sha256 check.sh rejected; do
        [[ -f $f && ! -L $f && -O $f ]] || exit 1
        [[ $(stat -c '%h' -- "$f") == 1 ]] || exit 1
    done
    rm -- reference candidate reference.sha256 check.sh rejected || exit 1
    cd -- "$HOME" || exit 1
    rmdir -- "$lab"
)
if cleanup45; then
    [[ ! -e $lab && ! -L $lab ]] && printf 'Fixture removed\n'
    unset lab
else
    printf 'Cleanup incomplete; preserve path and investigate\n' >&2
fi
```

Record the actual cleanup status and absence of the exact fixture. No real fstab, mount or swap state was changed by this exercise.

## 7. Guided practical B — supervised disposable VM only (V)

This is a required live competency distinct from the simulation. A learner without a safe guest records P, not a fabricated pass. No command sequence below may be copied onto the host. The mentor constructs the exact state-changing invocation using the installed utility manual and the verified scratch identity; the learner must explain each argument and its scope before approval. Prefer a fresh Linux guest with modest bounded resources, no critical workload, no existing hibernation dependency, one dedicated scratch filesystem or separately attached scratch partition/LV, an independent console and a verified powered-off snapshot or equivalent recovery. Do not run a privileged container as a substitute. No host shares, passthrough, production credentials or uncontrolled allocation. Reserve sufficient guest RAM and disk; the illustrative scratch area is 256 MiB, adjusted downward or abandoned if capacity is inadequate.

| Phase | Required procedure and acceptance evidence | Stop condition |
|---|---|---|
| A. Authorize | Record guest identity, recovery console, independent baseline, backup of real fstab, protected device graph, active swap list, hibernation/encryption policy. Confirm snapshot recovery procedure with mentor. | Unknown guest, no console or backup, existing critical workload |
| B. Choose scratch | For swapfile verify approved local filesystem, allocation support, private new path, no link, capacity and quota; for partition/LV reuse File 44's separately confirmed unused block area. Never both on the same bytes. | Unclear identity, duplicate IDs, protected signature or unsuitable filesystem |
| C. Allocate and initialize | Mentor selects filesystem-supported file allocation procedure or approved dedicated block area. Ensure regular file root ownership, 0600 and supported extent layout. Review exact `mkswap` invocation for that resource only; inspect status and new swap signature/UUID independently. | Unexpected signature, low space, wrong size, tool warning or identity discrepancy |
| D. Activate | Recheck baseline and headroom; mentor runs `swapon` for only the newly initialized resource using installed syntax. Inspect `swapon --show`, `/proc/swaps` and `free -h`; compare new row, type, usable size, expected priority and unchanged protected areas. | Activation failure, pressure, unexpected active resource |
| E. Configure persistence | Produce separate candidate with approved real UUID for block swap, or confirmed absolute path for swapfile; choose data filesystem UUID and intended mountpoint. Review six fields, dependencies and duplicate identifiers; preserve original. Offline parse and usability validation before installing any change. | Unknown or duplicate UUID, wrong type, mountpoint mismatch, unexplained warning |
| F. Apply and validate | Mentor installs only reviewed guest fstab changes and refreshes systemd manager if appropriate. Confirm only desired generated units. Test targeted data mount and scratch swap separately; verify exact source and mountpoint, independent marker bytes, and no changed protected resources. | Wrong mount, failed unit, wrong marker or changed baseline |
| G. Boot test | Separate approval using File 43 maintenance plan; verify console and snapshot, graceful guest reboot. Record guest boot identity before/after; verify expected exact mount, marker and swap row plus unaffected services and baseline. | Guest boot failure, missing mount, missing swap, unexpected dependency |
| H. Deactivate | Stop synthetic work; measure available RAM, current usage of scratch swap, memory limits, other pressure and anticipated growth. Apply preliminary headroom screen; mentor approves targeted `swapoff` of only scratch resource. Check status and confirm row absent independently. | Low headroom, changing workload, any failure; do not force or remove active file |
| I. Restore and dispose | Restore approved original fstab and verify bytes against baseline; refresh manager as required, verify no scratch autoactivation dependency. Confirm scratch inactive before removing only approved file or detaching scratch disk; unmount only approved data mount after workload drain. Verify protected state, recovery and cleanup; optionally reboot with separate approval. | Any active reference, unexpected diff, failed verification or uncertain device |

### 7.1 Detailed checkpoints and recovery reasoning

Before allocation, record `df` on the containing filesystem and relevant storage pool report, then compare model and real values. File-based swap requires allocation support, not merely free apparent bytes. For a block area record actual expected size and signature state. `mkswap` destroys or replaces previous signature data, so do not attempt to “try” it on an unidentified block device. Capture actual exit status and inspect type through the approved device's independently confirmed inventory. For a file, record mode, ownership, size, actual allocated blocks and any filesystem-specific verification; the presence of a swap header alone is insufficient. Do not use a real swapfile as the source of a checksum or inspect its page contents.

When activation succeeds, the area may have zero used bytes. That is acceptable and preferable to deliberately creating pressure. The lab tests state transitions, not sustained swapping. No stress program, large matrix allocation, process flood or kernel tuning is required. If activation fails, inspect the recorded status and authorized bounded diagnostic messages; check filesystem restrictions, file layout, privilege, signature and state. Do not retry with force or replace the resource blindly.

For persistent data mounts use the independently observed real filesystem UUID (not PARTUUID unless explicitly designed). Ensure the target is the new dedicated lab path, not root, `/home` or an existing service directory. An instructor may use a targeted mount referencing the validated candidate after it is installed; do not run a bulk mount. Confirm the exact mountpoint, type and source, then compare a small marker created on the approved filesystem against the known reference. If the mount is optional, prove that the workload refuses to proceed when the required dataset is missing using a synthetic readiness check, not by disrupting a real service. No mountpoint write until source is verified.

Before deactivation, review `MemAvailable`, target used capacity, cgroup scope, pressure trends, anticipated workload changes and recovery resources. A headroom screen is a stop filter, never a guarantee. If swapoff fails, preserve the area and its backing file/device; inspect actual active rows, avoid repeating under pressure, consult instructor. The guest may need workload shutdown or snapshot recovery. Do not delete, truncate or reformat the resource until the kernel confirms it inactive. Removing an fstab entry alone does not deactivate a current area; deactivation alone does not remove persistent intent. Restore configuration and verify both dimensions. If boot fails, use File 50's recovery workflow through the approved console; recover known-good configuration without weakening security or randomly changing identifiers. Snapshot restoration can lose post-snapshot work; confirm the intended disposable state before restoring.

## 8. Troubleshooting and worked engineering cases

### Case 1 — swap exists but a training job still fails

I: host reports 8 GiB RAM and 2 GiB swap, job's cgroup memory limit is 3 GiB and swap limit zero. An allocation fails while host has available memory. Hypotheses: workload limit, allocation behavior, GPU device memory or another error; don't conclude host swap solves it. Inspect workload-specific memory accounting, exit reason and bounded logs, then confirm actual CPU RAM versus accelerator VRAM. Reduce batch size or worker concurrency in a separately approved workload plan; capacity and latency must be verified. Adding host swap is not a cure for VRAM exhaustion. Do not modify cgroup or kernel policy in this lesson.

### Case 2 — swapfile rejected on a CoW filesystem

I: `mkswap` initialized an authorized scratch file but activation reports an invalid mapping. The file's length and private mode match expected values. Those observations do not validate extent mapping. Identify filesystem and installed kernel/tool versions; check holes, supported allocation, CoW/compression restrictions and backing placement. Preserve the failed scratch object for diagnosis; do not use force. Mentor selects the supported allocation method for a new scratch object or a dedicated LV; reject unsupported environment and record P if unavailable. Verify new active row and unchanged old areas, then cleanup only inactive scratch resources.

### Case 3 — cloned volume creates ambiguous UUID

I: two visible ext4 volumes show the same filesystem UUID following a clone. fstab text parses and contains a plausible UUID, yet mapping is ambiguous. Stop activation and boot test. Compare topology and independent hypervisor identity; isolate the clone through the authorized workflow. Changing identifiers is a separate high-impact action requiring a backup and update of all dependent references. Do not regenerate a UUID on the original disk merely to resolve ambiguity. Repeat uniqueness and marker validation before allowing a service to use the mount.

### Case 4 — optional mount absent but application starts

I: a data mount was configured `nofail`; machine reached normal target but `/mnt/labdata` is an ordinary directory on root. `findmnt --target` shows root, while `--mountpoint` has no match. Service output starts filling root disk. Stop the affected workload through approved operations, preserve logs and misplaced data, verify intended storage identity and capacity, and only then perform reviewed recovery. Add a service readiness/dependency contract in the appropriate systemd lesson. A reboot success or path existence is not a functional acceptance criterion.

### Case 5 — insufficient headroom before swapoff

I: scratch swap used 384 MiB, MemAvailable 640 MiB, growth allowance 128 MiB, reserve 256 MiB. Model remainder = −128 MiB. Stop. Current unused swap elsewhere and changing kernel accounting do not turn this into approval. Reassess workload and recovery conditions with mentor; leave active backing intact. Avoid global swapoff, memory stress or deleting the file. Verify actual active state after any failed operation. A safe hold is an engineering success, not a failed learning exercise.

## 9. Compatibility, resource costs and operational trade-offs

| Environment | Approach |
|---|---|
| Native Linux workstation | Read-only inventory and text simulation only |
| Disposable full Linux VM | Supervised scratch lifecycle; confirm hypervisor storage, snapshot and console |
| Container | Use observations and text simulation; visible `/proc`, mounts and privileges may differ from workload budget |
| WSL | Observe only; host-managed VM memory/swap and distribution behavior differ; do not edit host configuration |
| Cloud guest | Not automatically disposable; explicit authorization, no production attachments, cost controls and independent console required |
| Btrfs/XFS/ext4 | Confirm exact kernel, utility and filesystem feature support; no universal swapfile allocation command |

Capacity, latency, security and recoverability are separate design axes. Swap can be beneficial for cold pages, undesirable for latency-critical services, or unavailable under managed platform policy. SSD writes may have endurance implications; compression uses CPU. Additional disk space incurs cost and may compete with logs, checkpoints and backups. Choose an actual swap policy by measuring normal authorized workloads and comparing service objectives, not by assuming a fixed multiple of RAM. There is no universal recommended swap size. Avoid extra infrastructure for the conceptual lab; one local disposable guest is enough for the supervised single-machine workflow, and a paper exercise is legitimate preparation if a guest is unavailable. No uncontrolled benchmark is required.

## 10. Engineering applications

**Software engineering:** Service startup may depend on a data mount. Use an independent functional readiness gate and bound worker memory usage. **Data engineering:** A join or sort spill directory is application-managed disk I/O, not kernel swap. An ETL worker can experience both; distinguish spill metrics from memory pressure, and avoid placing all output and swap on a saturated volume. **ML engineering:** CPU tensors, data loader workers and model staging consume RAM; GPU memory is separate. Swap does not add accelerator capacity. Plan checkpoint and input dataset availability, then evaluate worker/batch settings without forcing pressure. **DevOps/SRE:** maintain change approval, exact inventory, recovery console and post-boot acceptance. **Security:** consider swap contents in encryption, snapshot, hibernation and disposal policy. **Cost engineering:** capacity estimates and measured workload latency determine resource choices; adding swap does not automatically justify reducing RAM.

## 11. Independent exercises (no complete solutions supplied)

Beginner: (1) draw virtual address, RAM and swap relationships; (2) explain clean file cache versus anonymous memory reclaim; (3) interpret an empty successful swap listing; (4) distinguish file, partition and LV swap; (5) calculate used/free percentage for 3 GiB swap with 640 MiB used; (6) annotate six fstab fields for a fictional data mount and swap entry.

Intermediate: (7) compare `/proc/swaps` and `swapon` observations and explain unit conversion; (8) explain why `free` is not cgroup availability; (9) predict an exact mountpoint versus containing-target query for an absent mount; (10) design a separate wrong-type candidate and predict checker result without touching original; (11) model a headroom screen for 900 MiB available, 350 used, 200 growth and 400 reserve; (12) calculate an idealized transfer duration for 384 MiB at 96 MiB/s and explain three reasons actual time differs.

Advanced: (13) design a clone-UUID collision investigation without modifying either disk; (14) compare supported swapfile constraints on two installed filesystem types using manuals; (15) design a boot-safe readiness contract for a required data volume; (16) produce a scratch activation/deactivation plan with explicit stop gates and evidence, then obtain mentor authorization; (17) complete the supervised guest workflow or mark each unavailable live gate P with reason; (18) defend a production scenario involving encryption, hibernation, workload headroom and rollback without proposing an uncontrolled stress test. Use only a new private text workspace for independent fixture variations. Do not reuse an already cleaned directory or edit real fstab.

## 12. Evidence, acceptance and mastery

Record environment (distribution/kernel/tool versions, guest/container scope), authorization reference, resource budget, timestamp, command and exact status, predicted output, actual redacted result, independent oracle, discrepancy, corrective action and cleanup. For live work record verified identity, type, uniqueness, protected-resource baseline, approved invocation, active-area transition, persistent configuration diff and digest, guest boot verification, exact mountpoint/source, marker and deactivation verification. Do not publish actual credentials or raw swap content. If a step is blocked, record P and reason. A report containing only screenshots of successful exit codes is insufficient.

| Gate | Acceptance criterion |
|---|---|
| Conceptual | Explain RAM vs virtual space vs swap and why sum is not performance guarantee without notes |
| Quantitative | Independently calculate usage, capacity and headroom; interpret negative and zero remainder |
| Local observation | Distinguish active state, no active rows and observation failure; compare units and scope |
| Simulation | Correct candidate accepted for review only; wrong UUID detected despite parse success; reference preserved; malformed input refused; cleanup verified |
| Live scratch | Authorized resource initialized and activated, then targeted deactivation verified without inducing pressure |
| Persistence | Actual unique UUID and exact data mount confirmed, swap entry correct, post-reboot evidence and marker match |
| Recovery | Restore approved baseline, confirm scratch inactive and cleanup without disturbing protected resources |
| Judgment | Refuse wrong/ambiguous target, unsupported allocation and low headroom; explain when to escalate |

The learner must reproduce the reasoning without AI or copied answers. The local simulation never satisfies the live gates. A pending required live gate prevents declaring the complete practical mastered. Evidence generated by an author or mentor is not evidence of learner completion.

## 13. Consolidation and next lesson

Remember: swap backs selected pages, not extra RAM speed; an active swap row is different from an initialized signature; `swapoff` is high impact; a swapfile has filesystem-specific allocation restrictions; UUID stability is useful only with verified uniqueness; fstab parse, usability, runtime activation and next-boot success are separate claims. Protect original data, avoid uncontrolled pressure, preserve recovery paths and validate actual state against independent evidence. Review [38 — Backup and recovery](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [43 — Maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) and File 44 before supervised changes. Use [capacity lab](../Labs/03-disk-capacity-and-inode-diagnosis.md), [backup drill](../Labs/08-backup-and-restore-drill-in-sandbox.md), [command recall](../command-recall-and-troubleshooting-drills.md) and [mastery assessment](../mastery-assessment.md) when their scheduled material is available. Next: [46 — NFS and automount awareness](46-nfs-network-filesystems-and-automount-awareness.md). Do not begin the next lesson until instructed.
