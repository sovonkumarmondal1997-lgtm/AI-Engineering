# Lab 01 — Filesystem map and inode inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/01-filesystem-map-and-inode-inspection.md`  
**Lab type:** guided observation (R) and fixture-only modification (F), followed by independent practice.  
**Suggested duration:** 2–3 hours including the independent variant and evidence review.  
**Required environment:** authorized, ordinary-user Linux session with a private scratch directory on a local filesystem. A disposable Linux VM is preferred; an appropriately isolated container may be used if its limitations are documented. No administrator operations are required.

## 1. Mission and learning outcomes

You are onboarding to an engineering workstation that will later store scripts, datasets, model artifacts and service configuration. Before you change anything, you need to answer three operational questions: what kind of object does a pathname identify, which filesystem contains that object, and does another pathname refer to the same object or a different one? A filename alone cannot answer these questions. A successful search may return multiple names for one file, and an apparently missing file may be an outdated index result rather than a storage failure.

Your deliverable is an evidence-backed map of selected Linux filesystem paths and a small, reproducible investigation of file types, metadata, directory entries, hard links, symbolic links and current-state searching. You will predict results, observe actual behavior, compare them with an independently specified reference, investigate disagreement, and remove only the objects that you created.

By the end, you should be able to:

- Draw the selected root hierarchy and distinguish ordinary directories, symlinks, mountpoints and kernel-provided interfaces.
- Explain what `/proc`, `/sys` and `/dev` expose without reading arbitrary kernel attributes or devices.
- Use metadata and content classification appropriately; distinguish file type from filename extension.
- Identify a regular-file object in the current view by the combination of device number and inode number, rather than by its name or inode number alone.
- Predict and verify hard-link counts, symbolic-link targets, dangling links, and the effect of unlinking a fixture name.
- Produce two bounded search outputs with recorded exit statuses and an independent expected inventory; distinguish zero matches from a search error.
- Explain indexed-search staleness, visibility and exclusions; select a fresh traversal when current state matters.
- Preserve original synthetic data, document limitations, and clean up safely.

### 1.1 Required prerequisite review

Read [the laboratory README](README.md) before executing this lab. It defines shared admission, safety and evidence requirements. If it is not yet available in your curriculum checkout, treat execution admission as pending; do not substitute an assumed README. The steps below are self-contained for a mentor-authorized isolated review, but do not waive the module's lab-wide gate.

| Associated SC01 lesson | Apply here (not a replacement for the lesson) |
|---|---|
| [01 — Linux filesystem hierarchy](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | Conventional path roles and actual hierarchy |
| [02 — proc, sys, dev](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Known interfaces, mount awareness and safe inspection |
| [03 — file types, inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Metadata, hard-link identity, path resolution |
| [11 — find predicates](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded physical traversal, quoted expressions, status |
| [12 — locate and updatedb](../SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | Search snapshot versus live tree |

You should already know absolute and relative paths, quoting, shell variables, command exit status, simple `if` statements, `printf`, `mkdir`, `ls` and reading command manuals from Module 01. Stage 0 supplies storage, operating-system and process fundamentals. Before starting, explain why `/` is not `/root`, why a directory can be a mountpoint, why `ls -l` does not reveal a file's content, and how `$?` is overwritten by the next command. Review the prerequisite lesson if any answer is unclear.

## 2. Admission, resources and safety

| Item | Requirement |
|---|---|
| Identity | Normal user, not root; no sudo, capabilities or account changes |
| System | Authorized local Linux environment, ideally disposable; no production or shared service namespace |
| Scratch location | `/tmp` on an instructor-approved local writable filesystem supporting ordinary POSIX links; no nested mounts or other writers in the fixture |
| Tools | Bash, GNU coreutils (`stat`, `ls`, `ln`, `readlink`, `mktemp`, `mkdir`, `mv`, `rm`, `rmdir`, `cmp`, `sort`, `cat`, `id`, `mkfifo`), GNU findutils `find`, util-linux `findmnt`, `awk`, `file`, `uname` |
| Optional | `locate`, `updatedb`, `plocate`; availability check only in the default lab |
| Budget | Less than 4 KiB of synthetic regular-file payload, fewer than 24 fixture entries, no intentional stress, no network or new infrastructure required |
| State changes | Only create, link, rename and unlink named objects inside a freshly created private directory |
| Data | Fabricated strings only; no real logs, credentials, user files or application datasets |
| Stop conditions | Root identity; missing mandatory tools; nonlocal or unapproved scratch mount; unrecognized fixture; permission or link errors; unexpected entries; unexpected privilege or state |

R = read-only observation of approved targets. F = modifications within the private fixture. V = privileged isolated-VM work, not needed in this lab. H = prohibited host or destructive work. Do not turn a failed R or F activity into a V or H activity to make it pass.

Never run a recursive search from `/`, `/home`, `/proc`, `/sys`, `/dev` or a real data mount. Do not read the contents of any device node (including `/dev/null`), FIFO, socket or arbitrary proc/sys file. Do not create a device node. The only proc data read here is the small known `/proc/uptime` and the mount metadata needed for fixed mountpoints. Do not dump a complete mount table into a shared report; it can expose infrastructure details. Do not use `find -delete`, `find -exec`, `find -L`, global `updatedb`, unrestricted `locate`, recursive removal, mounting, formatting, or permission changes outside your fixture.

Confirm the paths in the observation list are ordinary local paths or locally provided pseudo-filesystem interfaces, not automount triggers or remote paths. If unknown, consult the mentor before metadata access. Even read-only traversal or path resolution may trigger an automount or block on remote storage. No intentional failure is to be induced against such resources.

Use a fresh dedicated Bash session (start `bash --noprofile --norc` from a normal-user terminal). Run the numbered Bash blocks in order in **that same session**; variables and functions are reused. Do not paste them into a root shell. The blocks deliberately stop the dedicated shell on an unexpected failure. If stopped, retain your notes and recover only after re-identifying the fixture from its recorded path; do not rerun setup over an existing directory. Do not rerun a partially completed step blindly. Keep local observations private and replace UIDs, GIDs, actual inode numbers, device identifiers, workstation names and scratch suffixes with consistent placeholders in shared evidence. Preserve equality and inequality relationships when redacting. Never invent an output to replace an unavailable observation.

### 2.1 Evidence vocabulary

- D: documented behavior; I: illustrative prediction or diagram; S: simulation; E: your actual execution observation; P: pending or blocked.
- Expected outputs below are predictions, not a record of your run. Record real exit status, relevant stderr (redacted), actual state and the independent check for every gate. The author's successful test, if separately recorded, is not your mastery evidence.
- A status of zero means the tool reports success for its own operation; it is not enough to establish a correct file inventory, identity, policy or healthy application.

## 3. Guided activity A — record environment and map the root (R)

Before executing, draw a root tree with at least `/bin`, `/sbin`, `/usr`, `/etc`, `/var`, `/home`, `/opt`, `/tmp`, `/run`, `/boot`, `/proc`, `/sys`, `/dev`, `/mnt` and `/media`. Mark their expected purposes using the prerequisite lesson. Leave an observation column blank. A modern system may merge `/bin` and `/sbin` into `/usr`; containers may omit boot or media directories entirely. Directory names do not establish a physical disk topology.

**Block 1 — preflight and bounded metadata inventory.** In the dedicated shell, record only the selected versions and path types. `stat` does not dereference the final symlink unless `-L` is requested; it must still resolve preceding path components. `ls -ld` lists the entry rather than the directory contents.

```bash
if (( EUID == 0 )); then
    printf 'STOP: normal-user lab only\n' >&2
    exit 64
fi
export LC_ALL=C
for tool in uname id stat ls readlink findmnt awk file find mktemp mkdir ln mkfifo mv rm rmdir cmp sort cat; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 69; }
done
printf 'Kernel: '; uname -r
printf 'Bash: %s\n' "$BASH_VERSION"
stat --version | awk 'NR==1 {print}'
find --version | awk 'NR==1 {print}'
findmnt --version
file --version | awk 'NR==1 {print}'
for tool in locate updatedb plocate; do
    if command -v "$tool" >/dev/null; then
        printf '%s available (not queried)\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
for p in / /bin /sbin /usr /etc /var /home /opt /tmp /run /boot /proc /sys /dev /mnt /media /root; do
    if stat -c '%n | %F | mode=%a' -- "$p"; then
        printf 'metadata_status=0\n'
    else
        rc=$?; printf 'metadata_status=%s; unresolved\n' "$rc"
    fi
done
if [[ -L /bin ]]; then
    readlink -- /bin; printf 'readlink_status=%s\n' "$?"
else
    printf '/bin not observed as a symbolic link\n'
fi
```

For each path, annotate observed type, expected role and any discrepancy. `/root` is the administrator's home convention, not the root of the filesystem. Metadata of the directory itself can be visible even if contents are inaccessible. Do not investigate private contents. `mode=1777` on a shared `/tmp`, if observed, describes a sticky world-writable directory; it is not permission to modify someone else's entries. The actual private lab directory will be mode 0700. The deeper access-control explanation belongs to SC02 and Lab 02.

| Example path | Conventional purpose | What to record from your run |
|---|---|---|
| `/`, `/usr`, `/bin`, `/sbin` | Root namespace and installed programs | Actual type; merge or separate directories |
| `/etc`, `/var`, `/run` | Configuration, variable data, runtime state | Type and role, no contents |
| `/home`, `/root`, `/opt` | User homes, administrative home, optional packages | Presence/type only |
| `/tmp` | Temporary workspace | Type and mode, approved mount status |
| `/boot`, `/mnt`, `/media` | Boot artifacts and mount conventions | Presence/type; not proof of active mounts |
| `/proc`, `/sys`, `/dev` | Kernel and device interfaces | Filesystem types from the next block |

## 4. Guided activity B — distinguish tree from mounts (R)

**Prediction:** a mount can attach another filesystem at a directory in the same rooted namespace. The name `/dev` does not guarantee a devtmpfs mount, and `/proc` does not represent an ordinary collection of disk-resident process files. `/proc` exposes process and kernel information; `/sys` exposes kernel objects and attributes; `/dev` contains device nodes, links and other entries. Some of these interfaces are writable and many are dynamic. Containers expose a scoped mount view.

**Block 2 — selected mountpoints, cross-parser comparison and known attributes.** `--target` identifies the filesystem containing the supplied path; `--mountpoint` requests an exact mountpoint. No source device names or full mount-option strings are printed. The AWK command scans the kernel's own mount table but prints only the four fixed target rows and filesystem types. It finds the separator field `-` before reading the filesystem type. This simple selector is valid for the literal fixed paths; general mountinfo parsers must also handle escaped fields and stacked mounts.

```bash
for p in / /proc /sys /dev; do
    printf '\nTarget %s\n' "$p"
    findmnt --kernel --noheadings --raw --output TARGET,FSTYPE --target "$p"
    printf 'target_status=%s\n' "$?"
    findmnt --kernel --noheadings --raw --output TARGET,FSTYPE --mountpoint "$p"
    printf 'exact_mountpoint_status=%s\n' "$?"
done
awk '$5=="/" || $5=="/proc" || $5=="/sys" || $5=="/dev" {
    for (i=7;i<=NF;i++) if ($i=="-") {print $5, $(i+1); break}
}' /proc/self/mountinfo
printf 'mountinfo_parser_status=%s\n' "$?"
if [[ -r /proc/uptime ]]; then
    awk 'NR==1 {print "uptime_seconds=" $1; print "idle_seconds=" $2}' /proc/uptime
    printf 'uptime_status=%s\n' "$?"
else
    printf 'uptime observation unavailable\n'
fi
stat -c '%n | %F' -- /dev/null /sys/class
printf 'known_metadata_status=%s\n' "$?"
findmnt --kernel --noheadings --raw --output TARGET,FSTYPE --target /tmp
printf 'scratch_mount_status=%s\n' "$?"
```

Expected observations (not required exact values): `/proc` commonly `proc`, `/sys` commonly `sysfs`, `/dev` may be `devtmpfs` or `tmpfs`, root may be ext4, XFS, Btrfs, overlay or another supported type. A mountpoint query returning 1 can indicate no matching row or an error; inspect diagnostics and the independent mount table, not status alone. A containing-filesystem result may refer to an ancestor when the exact mountpoint does not exist. Multiple rows may be meaningful. If the same exact mountpoint has more than one row, preserve ambiguity instead of selecting one arbitrarily. Both interfaces draw on related kernel information: the comparison verifies parsing and visible mapping, not independent hardware or remote-server health.

`/proc/uptime` is a dynamic two-field interface reporting seconds; the second value is aggregate idle time and can exceed elapsed uptime on multicore systems. It does not necessarily describe the age of your container. `/dev/null` should normally be reported as a character special file; only its metadata was inspected. `/sys/class` should normally be a directory; no recursive traversal was performed. A missing or inaccessible interface is pending evidence, not a reason to escalate privileges.

Draw an actual root/mount map. Use separate edges for pathname structure and mount attachment. Annotate the mount type and whether your observation was exact or only a containing-filesystem observation. Distinguish the scope of this process's view from the host. If `/tmp` does not meet admission conditions, stop before creating the fixture.

## 5. Guided activity C — build a small reproducible fixture (F)

The intended fixture is shown below. The byte counts include the newline produced by `printf`.

```text
<private scratch directory>/
└── data/
    ├── a.txt          # alpha + newline (6 bytes)
    ├── hard.txt       # second name of a.txt's object
    ├── sym.txt        # relative symlink: a.txt
    ├── empty.txt      # 0 bytes
    ├── pipe           # FIFO, metadata only
    └── nested/
        └── b.csv      # id,value + newline + 1,10 + newline (14 bytes)
```

**Block 3 — fixture creation.** The fresh `mktemp -d` directory prevents accidental reuse of a previous exercise. A `077` umask restricts newly created normal files and directories, subject to filesystem policy. Validate the root identity before using it. `guard_fixture` checks the exact generated path shape, ownership, mode, and original device/inode pair, plus the two directory types and their original identities. It is a teaching guard for a private, quiescent workspace, not a race-safe security boundary. No other process should change this directory. If an operation fails, stop; the fixture remains for investigation. No recursive deletion is provided.

```bash
set -o pipefail
umask 077
lab=$(mktemp -d /tmp/linux-fs01.XXXXXXXX) || exit 1
printf 'Fixture path (local only): %s\n' "$lab"
[[ $(stat -c '%a' -- "$lab") == 700 && -O "$lab" && ! -L "$lab" ]] || exit 1
lab_id=$(stat -c '%d:%i' -- "$lab") || exit 1
mkdir -- "$lab/data" "$lab/data/nested" || exit 1
data_id=$(stat -c '%d:%i' -- "$lab/data") || exit 1
nested_id=$(stat -c '%d:%i' -- "$lab/data/nested") || exit 1
guard_fixture() {
    (( EUID != 0 )) && [[ ${lab-} =~ ^/tmp/linux-fs01\.[a-zA-Z0-9]{8}$ ]] &&
    [[ -d "$lab" && ! -L "$lab" && -O "$lab" ]] &&
    [[ $(stat -c '%a:%d:%i' -- "$lab") == "700:$lab_id" ]] &&
    [[ -d "$lab/data" && ! -L "$lab/data" && -O "$lab/data" ]] &&
    [[ $(stat -c '%a:%d:%i' -- "$lab/data") == "700:$data_id" ]] &&
    [[ -d "$lab/data/nested" && ! -L "$lab/data/nested" && -O "$lab/data/nested" ]] &&
    [[ $(stat -c '%a:%d:%i' -- "$lab/data/nested") == "700:$nested_id" ]]
}
guard_fixture || { printf 'Fixture guard rejected\n' >&2; exit 1; }
set -o noclobber
printf 'alpha\n' > "$lab/data/a.txt" || exit 1
: > "$lab/data/empty.txt" || exit 1
printf 'id,value\n1,10\n' > "$lab/data/nested/b.csv" || exit 1
set +o noclobber
ln -- "$lab/data/a.txt" "$lab/data/hard.txt" || exit 1
ln -s -- a.txt "$lab/data/sym.txt" || exit 1
mkfifo -- "$lab/data/pipe" || exit 1
printf 'Fixture created\n'
```

Do not use `cat` on `pipe`; opening a FIFO for data can block while waiting for another process. We create no reader or writer. `ln` without `-s` makes a hard link; `ln -s` stores the supplied target text. Because the target `a.txt` is relative, resolution starts in the directory containing `sym.txt`, not the caller's current working directory. No absolute or external targets are introduced.

## 6. Guided activity D — file types, inode identity and directory entries (R)

Predict before looking: regular files are classified by filesystem metadata, while `file` can examine regular-file bytes to infer content format. Text with a `.csv` suffix might be CSV-like or merely text; extension alone does not prove content schema. The seven basic types are regular, directory, symbolic link, block special, character special, FIFO and socket. We only create regular files, directories, an ordinary symbolic link and a FIFO; characterize the remaining types on paper (character device metadata from Block 2 is sufficient). Do not create block or character devices or a socket for this lab.

**Block 4 — inspect and verify metadata.** The identity format `%d:%i` combines the containing filesystem's device number and inode number. `%h` is hard-link count, `%F` is file type, `%a` mode, `%s` size, `%y` modification time, `%z` status-change time, `%w` birth time if available. ctime is not creation time. The metadata device number is not a physical disk serial or the major/minor identity of a device node.

```bash
guard_fixture || exit 1
ls -li -- "$lab/data" "$lab/data/nested" || exit 1
stat -c '%n | dev:ino=%d:%i | links=%h | type=%F | mode=%a | bytes=%s' -- \
    "$lab/data/a.txt" "$lab/data/hard.txt" "$lab/data/sym.txt" \
    "$lab/data/empty.txt" "$lab/data/pipe" "$lab/data/nested" "$lab/data/nested/b.csv" || exit 1
stat -c 'mtime=%y | ctime=%z | birth=%w' -- "$lab/data/a.txt" || exit 1
# Content classification is limited to these known synthetic regular files.
file -- "$lab/data/a.txt" "$lab/data/empty.txt" "$lab/data/nested/b.csv" || exit 1
a_id=$(stat -c '%d:%i' -- "$lab/data/a.txt") || exit 1
hard_id=$(stat -c '%d:%i' -- "$lab/data/hard.txt") || exit 1
sym_id=$(stat -c '%d:%i' -- "$lab/data/sym.txt") || exit 1
follow_id=$(stat -L -c '%d:%i' -- "$lab/data/sym.txt") || exit 1
[[ "$a_id" == "$hard_id" && "$a_id" != "$sym_id" && "$a_id" == "$follow_id" ]] || exit 1
[[ $(stat -c '%h' -- "$lab/data/a.txt") == 2 && $(stat -c '%h' -- "$lab/data/hard.txt") == 2 ]] || exit 1
[[ $(readlink -- "$lab/data/sym.txt") == a.txt ]] || exit 1
[[ "$lab/data/a.txt" -ef "$lab/data/hard.txt" && "$lab/data/a.txt" -ef "$lab/data/sym.txt" ]] || exit 1
[[ -L "$lab/data/sym.txt" && -p "$lab/data/pipe" ]] || exit 1
[[ $(stat -c '%s' -- "$lab/data/a.txt") == 6 && $(stat -c '%s' -- "$lab/data/nested/b.csv") == 14 ]] || exit 1
cmp -s -- "$lab/data/a.txt" "$lab/data/hard.txt" || exit 1
printf 'Identity, link count, target and bytes verified\n'
```

Expected relationships (use symbolic identifiers in the report):

| Entry | Device | Inode | Links | Interpretation |
|---|---|---|---:|---|
| `a.txt` | D1 | I1 | 2 | Regular file |
| `hard.txt` | D1 | I1 | 2 | Same object, separate directory entry |
| `sym.txt` without dereference | D1 | I2 (not I1) | Typically 1 | Separate symbolic-link object |
| `sym.txt` with dereference | D1 | I1 | 2 | Resolved target |
| `empty.txt` | D1 | Distinct from I1 | Typically 1 | Empty regular file |
| `pipe` | D1 | Distinct from I1 | Typically 1 | FIFO; do not open |

A directory entry maps a name to an object within a filesystem. Two names can reference the same inode and metadata; a symbolic link instead references a pathname string. The Bash `-ef` test follows the symbolic link, and compares device/inode identity of the resolved objects. `cmp` checks bytes but identical bytes alone do not prove shared inode identity. `ls -i` adds a second presentation of inode numbers but cannot replace the device comparison. These are different observations of the same local state, not independent storage replicas. The file type from `file` may depend on installed magic database; compare type concepts rather than requiring an exact English description.

```text
Directory entries               Underlying objects
 a.txt ─────────────┐
                    ├────────► (D1,I1) regular data: alpha\n
 hard.txt ──────────┘
 sym.txt ────────────────────► (D1,I2) symlink: "a.txt"
                                │
                                └── resolve name ──► (D1,I1)
```

Do not assume inode IDs are permanent over time; filesystems may reuse them after an object is released, and overlay behavior may differ across copy-up or mount views. Hard links cannot normally cross filesystem boundaries or reference directories. File data may remain accessible through an already-open descriptor after its last name is unlinked; space reclamation depends on remaining references and filesystem behavior. No open-descriptor lifetime experiment is required here.

## 7. Guided activity E — current-state searches and negative query (R)

Before running each search, write the expected set of *names*, not the number of unique data objects. Both hard-link names are regular-file directory entries. With physical traversal, the symlink itself is type `l`, not type `f`. The expression `-type f \( -name '*.txt' -o -name '*.csv' \)` uses quoted glob patterns interpreted by `find` and escaped parentheses interpreted as arguments rather than shell grouping. `-maxdepth 2` bounds the depth, `-xdev` avoids descending into other filesystems (it is not a substitute for an authorized starting point). The fixture has simple filenames; newline-separated comparisons are valid here only. Arbitrary filenames need NUL-delimited tools and more careful handling, taught later in Module 03.

**Block 5 — two searches, independent expected sets, no-match versus error.** `-printf '%P\n'` emits relative names; sorting under `LC_ALL=C` gives deterministic presentation. `pipefail` ensures the pipeline status reflects a failing traversal as well as a failing sort. The expected sets are explicitly written from the designed fixture, not generated from the same search expression.

```bash
guard_fixture || exit 1
q1=$(find -P "$lab/data" -xdev -maxdepth 2 -type f -name '*.txt' -printf '%P\n' | sort)
rc1=$?
printf 'Q1 status=%s\n%s\n' "$rc1" "$q1"
[[ $rc1 == 0 && "$q1" == $'a.txt\nempty.txt\nhard.txt' ]] || exit 1
q2=$(find -P "$lab/data" -xdev -maxdepth 2 -type f -size +0c \
    \( -name '*.txt' -o -name '*.csv' \) -printf '%P\n' | sort)
rc2=$?
printf 'Q2 status=%s\n%s\n' "$rc2" "$q2"
[[ $rc2 == 0 && "$q2" == $'a.txt\nhard.txt\nnested/b.csv' ]] || exit 1
no_match=$(find -P "$lab/data" -xdev -maxdepth 2 -type f -name 'never-created-01.txt' -printf '%P\n')
rc_none=$?
printf 'No-match status=%s; output=<%s>\n' "$rc_none" "$no_match"
[[ $rc_none == 0 && -z "$no_match" ]] || exit 1
[[ ! -e "$lab/data/absent-start" && ! -L "$lab/data/absent-start" ]] || exit 1
bad=$(find -P "$lab/data/absent-start" -maxdepth 0 -print)
rc_bad=$?
printf 'Missing-start status=%s; output=<%s>\n' "$rc_bad" "$bad"
[[ $rc_bad -ne 0 && -z "$bad" ]] || exit 1
printf 'Search inventories and distinct statuses verified\n'
```

Expected Q1: `a.txt`, `empty.txt`, `hard.txt`. Expected Q2: `a.txt`, `hard.txt`, `nested/b.csv`. Both should exit zero. Q1 includes the empty regular file and excludes the symlink, FIFO and CSV. Q2 excludes the zero-byte file via `-size +0c` (strictly greater than zero bytes) and includes either named extension. The no-match query is an intentional successful empty result; it did not delete anything. The missing starting directory produces a diagnostic and nonzero status. It is an intentional negative test on a nonexistent fixture path, not an attempt to hide errors. Record exact observed status, not an assumed numeric code. If any query yields unexpected names, stop and inspect the named fixture entries individually; do not repair by changing the expected result to match the output.

Independent inventory verification: use the fixture diagram and `ls -li` from Block 4 to explain each included or excluded name. Compare all entries, not just the count (a missing expected file and an unexpected file can cancel in a count). `find` observes a traversal during a time interval, not a transactional snapshot of changing directories. This lab requires no competing writers.

## 8. Guided activity F — directory-entry change and stale index (F + R + S)

This experiment changes a single name in the fixture. Predict first: if `a.txt` becomes `renamed.txt`, the inode remains referenced by `hard.txt` and the new name; `sym.txt` still stores `a.txt` and becomes dangling. Restoring the name will restore resolution. Separately, removing `hard.txt` reduces the link count from two to one while the data remains accessible via `a.txt`; recreating the hard link restores the count. These are not copies or backups.

**Block 6 — execute the name change and recovery.** This is allowed only after Block 4 verified the synthetic objects and no unexpected entry was introduced. Use fixed names within the same directory; check destination absence first to prevent overwriting. The `-T` option of GNU `mv` prevents treating the destination as a directory. Record the target of the dangling symlink without opening it. Never apply the procedure to a real dataset or a symlink pointing outside the fixture.

```bash
guard_fixture || exit 1
[[ -f "$lab/data/a.txt" && ! -L "$lab/data/a.txt" && -O "$lab/data/a.txt" && 
   -f "$lab/data/hard.txt" && ! -L "$lab/data/hard.txt" && -O "$lab/data/hard.txt" &&
   -L "$lab/data/sym.txt" && $(readlink -- "$lab/data/sym.txt") == a.txt &&
   $(stat -c '%d:%i' -- "$lab/data/a.txt") == "$a_id" &&
   $(stat -c '%d:%i' -- "$lab/data/hard.txt") == "$a_id" &&
   $(stat -c '%h' -- "$lab/data/a.txt") == 2 &&
   ! -e "$lab/data/renamed.txt" && ! -L "$lab/data/renamed.txt" ]] || exit 1
# S: frozen list of names standing in for an index at time T0.
index_t0=$'a.txt\nempty.txt\nhard.txt\nnested/b.csv'
mv -T -- "$lab/data/a.txt" "$lab/data/renamed.txt" || exit 1
[[ ! -e "$lab/data/a.txt" && ! -L "$lab/data/a.txt" ]] || exit 1
[[ $(stat -c '%d:%i' -- "$lab/data/renamed.txt") == "$a_id" &&
   $(stat -c '%d:%i' -- "$lab/data/hard.txt") == "$a_id" &&
   $(stat -c '%h' -- "$lab/data/hard.txt") == 2 ]] || exit 1
[[ -L "$lab/data/sym.txt" && ! -e "$lab/data/sym.txt" &&
   $(readlink -- "$lab/data/sym.txt") == a.txt ]] || exit 1
if stat -L -c '%d:%i' -- "$lab/data/sym.txt"; then
    printf 'Unexpected resolved target\n' >&2; exit 1
else
    printf 'Expected dangling target: status=%s\n' "$?"
fi
live_t1=$(find -P "$lab/data" -xdev -maxdepth 2 -type f -printf '%P\n' | sort) || exit 1
printf 'S: frozen names at T0\n%s\nE: live names at T1\n%s\n' "$index_t0" "$live_t1"
[[ "$live_t1" == $'empty.txt\nhard.txt\nnested/b.csv\nrenamed.txt' ]] || exit 1
[[ ! -e "$lab/data/a.txt" && ! -L "$lab/data/a.txt" ]] || exit 1
mv -T -- "$lab/data/renamed.txt" "$lab/data/a.txt" || exit 1
[[ $(stat -L -c '%d:%i' -- "$lab/data/sym.txt") == "$a_id" ]] || exit 1
rm -- "$lab/data/hard.txt" || exit 1
[[ $(stat -c '%h' -- "$lab/data/a.txt") == 1 && ! -e "$lab/data/hard.txt" ]] || exit 1
cmp -s -- "$lab/data/a.txt" <(printf 'alpha\n') || exit 1
ln -- "$lab/data/a.txt" "$lab/data/hard.txt" || exit 1
[[ $(stat -c '%d:%i' -- "$lab/data/hard.txt") == "$a_id" &&
   $(stat -c '%h' -- "$lab/data/a.txt") == 2 ]] || exit 1
printf 'Name resolution, link-count recovery and bytes verified\n'
```

The expected count trajectory is 2 → 2 after rename → 2 after restoring the original name → 1 after unlinking the second hard link → 2 after recreating it. Renaming within the same directory changes a name, not the underlying file object in this stable fixture. The preserved 6-byte payload is compared with an independently generated literal. No claim about crash durability follows from this test.

### 8.1 Index-staleness explanation and evidence

`locate` searches a previously built database of names. `updatedb` builds or updates that database. The database is not live filesystem state. Actual freshness, pruning, privacy checks and exit status conventions differ between GNU locate, mlocate and plocate. Some implementations can check that returned names currently exist; this does not make new unindexed names discoverable. Never infer absence from an empty index result alone.

| Synthetic index at T0 (S) | Current directory at T1 (E) | Interpretation |
|---|---|---|
| `a.txt` listed | `a.txt` absent | Stale positive candidate |
| `renamed.txt` absent | `renamed.txt` present | Stale negative candidate |
| `hard.txt` listed | `hard.txt` present | Name still exists; verify identity separately |

The string variable `index_t0` is a manually constructed snapshot, not a real locate database. No `locate` or `updatedb` invocation is needed for the core exercise. If absent, document the capability gap and use the table, as permitted by the roadmap. If installed, record the implementation/version from its local manual; a mentor may separately approve a private database confined to a fresh fixture after confirming the implementation-specific build/query syntax and privacy boundaries. Do not access or refresh the system-wide database; do not install packages just to make this lab pass. A genuine database experiment remains P until conducted. Choose `find` for current bounded inventory; use indexed discovery only where freshness and visibility are acceptable, then independently verify candidates.

## 9. Guided activity G — controlled cleanup and final verification (F)

Capture the redacted evidence before removal. Because the dataset was created from literals, recovery can regenerate it in a new private fixture; no backup of existing user data is involved. A real shared artifact would require independent backup and change authorization, not this disposable procedure.

**Block 7 — inventory check and exact cleanup.** The expected list contains eight relative entries including the two directories. The check prevents proceeding if an unexpected file, directory or name is present. Include hidden names in the inventory; `find` does not skip them by default. This is an exact teaching allowlist for known simple names, not an adversarial arbitrary-filename validator. Under the admitted private/quiescent workspace conditions, verify types, local ownership, expected link target and hard-link identity before removing names. Refuse unknown changes and seek mentor review; never replace this procedure with recursive deletion.

```bash
guard_fixture || exit 1
inventory=$(find -P "$lab" -xdev -mindepth 1 -maxdepth 3 -printf '%P\n' | sort) || exit 1
expected=$'data\ndata/a.txt\ndata/empty.txt\ndata/hard.txt\ndata/nested\ndata/nested/b.csv\ndata/pipe\ndata/sym.txt'
[[ "$inventory" == "$expected" ]] || { printf 'Cleanup HOLD: unexpected inventory\n' >&2; exit 1; }
for p in "$lab/data/a.txt" "$lab/data/hard.txt" "$lab/data/empty.txt" "$lab/data/nested/b.csv"; do
    [[ -f "$p" && ! -L "$p" && -O "$p" ]] || exit 1
done
[[ -p "$lab/data/pipe" && ! -L "$lab/data/pipe" && -O "$lab/data/pipe" &&
   -L "$lab/data/sym.txt" && -O "$lab/data/sym.txt" &&
   $(readlink -- "$lab/data/sym.txt") == a.txt &&
   $(stat -c '%d:%i' -- "$lab/data/a.txt") == "$a_id" &&
   $(stat -c '%d:%i' -- "$lab/data/hard.txt") == "$a_id" &&
   $(stat -c '%h' -- "$lab/data/a.txt") == 2 &&
   $(stat -c '%h' -- "$lab/data/empty.txt") == 1 &&
   $(stat -c '%h' -- "$lab/data/nested/b.csv") == 1 ]] || exit 1
rm -- "$lab/data/sym.txt" "$lab/data/hard.txt" "$lab/data/a.txt" \
      "$lab/data/empty.txt" "$lab/data/nested/b.csv" "$lab/data/pipe" || exit 1
rmdir -- "$lab/data/nested" "$lab/data" "$lab" || exit 1
[[ ! -e "$lab" && ! -L "$lab" ]] || exit 1
printf 'Cleanup verified: fixture absent\n'
unset lab lab_id data_id nested_id a_id hard_id sym_id follow_id p
```

Record successful cleanup and leave the dedicated shell. There are no background tasks, mount changes, account changes, installations or configuration changes to reverse. If an interrupted run leaves a partial fixture, do not rerun the exact full-inventory cleanup blindly. Confirm the saved generated path and ownership, review its non-following bounded inventory with the mentor, remove only confirmed lab-created names and use `rmdir` for empty lab-created directories. If provenance or isolation is uncertain, retain the fixture and dispose of the authorized disposable guest through its owner-approved procedure. Never delete unfamiliar data to satisfy cleanup.

## 10. Troubleshooting and operational reasoning

| Symptom | Evidence and hypothesis | Smallest safe next step / recovery |
|---|---|---|
| `/bin` is a symlink rather than a directory | Merged `/usr` layout, not missing binaries | Compare `readlink` and root map; annotate actual layout |
| `/dev` is `tmpfs` rather than `devtmpfs` | Container or customized device namespace | Compare exact mountpoint and visible mountinfo; do not alter mounts |
| Hard link creation fails | Unsupported filesystem, permission or cross-filesystem target | Record diagnostic and target identities; stop, select approved local filesystem with mentor |
| Same inode number on two files but different device | Different filesystems can reuse the same numeric inode | Compare complete device/inode pair |
| Link count unexpectedly differs | Extra name, wrong object or concurrent change | Compare recorded pair and fixed fixture inventory; stop on unknown changes |
| `stat -L` reports missing target while `stat` works | Dangling symlink | Read stored target; confirm known fixture rename; restore approved name only |
| Search produces too many or too few names | Wrong root, missing parentheses, unquoted wildcard or symlink policy | Recheck `-P`, start point, depth and predicate; compare expected set; no deletion |
| Empty search output | Could be successful no-match or failed traversal | Inspect status and stderr; use the known missing-start contrast |
| `file` reports generic ASCII text instead of CSV | Magic database heuristics, not a schema validator | Compare known bytes and metadata separately |
| `locate` unavailable or stale | No database/tool, pruning, permissions or old snapshot | Use bounded live traversal; record S or P as appropriate |
| Cleanup refuses | Unexpected entry or replaced directory | Preserve evidence; re-identify private path and stop until reviewed |

Engineering diagnosis order: identify exact path, observer, privilege and namespace; select the smallest read-only observation; formulate a falsifiable hypothesis; compare against independently specified expected state; make at most one approved fixture change; repeat the observation; document recovery or escalate. A path can be visible but not accessible to a service; access control is covered in the next lab. A filesystem can contain many directory entries for one file object, so a count of pathnames cannot establish unique inode usage or physical allocated bytes; Lab 03 covers capacity accounting.

## 11. Independent variation — no supplied solution

After the guided run is complete, use a new admitted fixture. Do not copy the guided output as independent evidence. Choose a different harmless synthetic filename and payload (under the same budget), a new relative symbolic-link name and one second hard-link name. Write your predictions and an independently specified expected path list **before executing**. Use the guarded setup principles and explicit cleanup allowlist, adapting them to your own fixed names. Do not reuse the previous fixture or operate on a real file. The mentor reviews your proposed mutation and cleanup before you execute it.

1. **Foundation:** construct a root/mount map with one observed difference from the conventional layout, or explicitly explain why none was observed. Include exact/containing mountpoint distinction and environment scope.
2. **Identity:** build the new fixture and prove which names share an object and which do not; record the stored relative symlink text and metadata with and without dereference. Justify why bytes alone are insufficient.
3. **Search:** design two different safe, bounded queries using type plus name and one additional predicate from Lesson 11 (size or time or owner/mode). Predict exact expected sets, independently compare names and record both statuses. Use controlled timestamp assumptions if choosing time; avoid claims about effective permissions from mode matches alone.
4. **Failure and recovery:** change one fixture filename in a way that changes the link-resolution outcome. Record the evidence of failure, preserve the underlying bytes and recover the original expected relationship. Include a successful empty query and a separate deliberate missing-start error; no removal or privileged traversal in searches.
5. **Index:** draw before/after snapshots and explain stale discovery in your own example, including why a refreshed database could still omit an excluded path. Do not rebuild a real index.
6. **Integration:** present the result as a concise handoff to an ML/data platform engineer investigating an apparently missing model artifact. State what evidence is still missing before touching real storage. Clean up with exact known-name operations and prove absence.

Do not read a worked solution before attempting the variant. Ask the mentor to review your actual commands, predicted results and redacted evidence, not just your explanation. Any skipped live observation must be marked P with its reason and safe resolution plan. The index simulation is an allowed alternative; it does not certify real locate usage.

### Reasoning questions (answer without notes)

- What differs between `/` and `/root`, and between a directory and a mountpoint?
- Why might a container show a different type at `/dev` than a VM?
- Why is reading a device node not equivalent to reading a regular text file?
- Which pair of fields identifies two hard-linked names in a single observed mount view? What can change over time?
- Why does default `stat` differ from `stat -L` for a symlink?
- Why can a hard-linked name still work when another name is removed?
- What does a ctime change mean? What does it not mean?
- Why can `find` return two names but only one underlying regular-file object?
- Why is an empty successful search different from a failed search? Which evidence distinguishes them?
- What makes a stale index unsafe as the only evidence that a dataset is absent?
- What would you investigate if an expected path exists but the service cannot read it?
- Why is a hard link not an independent backup, even when it appears as another pathname?

## 12. Deliverables, independent result verification and acceptance

Submit a local redacted lab record (your own notes, not a new required curriculum file). Include the environment, authorization and source/version context, predictions made before each experiment, actual outputs and statuses, expected-versus-observed comparison, discrepancy handling and cleanup. Use symbolic device and inode identifiers consistently. Do not export private mount sources, complete paths into your home, account identities or confidential configuration. Keep raw evidence locally only if permitted by your mentor.

| Deliverable | Minimum required evidence |
|---|---|
| Admission record | Environment, ordinary-user confirmation, required tool versions, scope, local scratch approval, unavailable tools |
| Annotated root/mount map | Conventional versus actual path types, four mount mappings, exact versus containing filesystem, scope limitations |
| Inode/device comparison | Hard-link equality, symlink inequality, dereferenced equality, count trajectory, stored relative target; actual outputs with statuses |
| Type classification | Regular, empty, directory, symlink, FIFO metadata and `/dev/null` metadata; remaining types explained conceptually |
| Two search results | Predicted and observed complete relative name sets, both statuses, independent expected inventory; no-match and missing-start contrast |
| Index explanation | T0/T1 table, capability check, stale positive/negative reasoning; S clearly identified |
| Failure/recovery record | Expected dangling link, actual nonzero dereference, preserved bytes, restored resolution and link count |
| Cleanup | Guarded inventory, exact cleanup status, independent absence observation; partial fixture handling if applicable |
| Independent variation | New predictions, commands, actual results, independent comparisons, explanation without notes, cleanup evidence |

Use this evidence template for each gate (duplicate rows as needed):

| Gate / class | Expected (I or D) | Command and status | Actual (E/S/P) | Independent check | Discrepancy / recovery |
|---|---|---|---|---|---|
| Example: hard-link identity / R | Same device and inode | Record actual command/status | Fill from run | Pair comparison and `-ef` | Fill from run |

### Acceptance gates

All applicable gates are mandatory, not a weighted score that can compensate for unsafe behavior. A missing tool or unexpected environment is a capability gap and requires a documented alternative or pending result, not fabricated success. For the normal-user core, actual local fixture results are required. Conceptual index simulation is explicitly permitted. The optional live index experiment is not required for core acceptance.

| Gate | Pass condition | Hold condition |
|---|---|---|
| A0: safe admission | Lab README consulted, authorization, normal user, approved local scratch and tools recorded | Missing approval, root, unapproved path or live service |
| A1: mapping | Annotated root map; proc/sys/dev types or explicit supported environment gaps; mount distinction justified | Unknown claims presented as facts, unsafe reads, unjustified gaps |
| A2: identity | Actual device/inode relationships and count transitions match predictions; stored target and type confirmed | Comparison by inode alone, unexplained mismatch |
| A3: search | Both complete expected sets verified, statuses recorded, successful no-match distinguished from failed traversal | Count-only check, uncontrolled traversal, deletion |
| A4: index | Correct stale-name interpretation and implementation limitation; S distinguished from E | Simulated lookup passed off as actual locate |
| A5: recovery | Original synthetic bytes verified independently, name and count restored | Unexplained corruption, outside-fixture changes |
| A6: cleanup | Exact fixture absent; unknown entries trigger hold | Uncontrolled deletion or unresolved fixture state |
| A7: independent mastery | New variant performed, evidence checked, all reasoning defensible without copying guided results | Guided reproduction alone, missing independent evidence |

Mentor disposition: accepted only when all mandatory gates pass; conditional/pending when any required observation or admission evidence is unresolved; repeat or reject for unsafe actions or unexplained mismatches. Generation of this file does not establish learner completion or module freeze. The lab-wide README and module mastery assessment have their own requirements.

## 13. Engineering handoff and next laboratory

An engineering team uses these skills to distinguish a stale model registry path from a real missing artifact, establish whether two directory entries share content and metadata, and determine whether a path is backed by an expected mount. In DevOps and platform engineering, a root map helps identify the correct location of configuration, variable data and runtime sockets. In data engineering, bounded searches help inventory dataset partitions without accidental deletion. In ML and AI infrastructure, links may share model checkpoint objects but are not independent recoverable copies. On a production system, investigate read-only evidence within authorized scope and escalate changes to the owner.

The next lab is [Lab 02 — users, groups, permissions and ACL in a disposable VM](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md), which adds real test identities and access-control verification. [Lab 03 — disk capacity and inode diagnosis](03-disk-capacity-and-inode-diagnosis.md) applies identity and filesystem mapping to capacity. Do not execute either until its own prerequisites and admission requirements are satisfied. Update your local study record with the gate outcomes and outstanding questions before advancing.
