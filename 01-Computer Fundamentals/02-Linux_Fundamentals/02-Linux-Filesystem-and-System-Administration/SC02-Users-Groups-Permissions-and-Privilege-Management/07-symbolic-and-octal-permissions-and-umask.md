# 07 — Symbolic and Octal Permissions and umask

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 07 · Scheduled file 09/70  
**Level:** Foundational Linux administration → independent creation-policy reasoning  
**Suggested study time:** 3–4 active hours (planning estimate), including practical work and assessment.

> **Safety contract:** Run only as an ordinary user in an explicitly authorized Linux-native private laboratory. All modifications affect newly created synthetic objects. Do not change global or personal shell startup files, service configurations, host-mounted directories, real credentials, or existing shared data. Do not use sudo. A mode is not a complete security policy. Stop on unexpected results; do not broaden permissions merely to make a command succeed.

## 1. Purpose and learning outcomes

An engineer may create thousands of dataset shards, logs, checkpoints and configuration artifacts through automated processes. Changing each object's permissions afterward is tedious, and a permissive initial mode may expose information before a correction is applied. Understanding the requested creation mode and process mask enables safer defaults and repeatable operations.

This lesson builds on ownership and traditional read/write/execute permissions from Lesson 06. It teaches three separate operations:

- **Represent** an existing mode as symbolic characters or octal digits.
- **Modify** existing permission bits through explicit `chmod` operations.
- **Predict and control** initial permission bits of new objects through `umask` and the creator's requested mode, accounting for default ACL exceptions.

By the end, you should be able to convert modes in both directions without a calculator, explain the underlying bitwise mechanism, select deliberate symbolic changes, calculate initial file and directory permissions, verify process inheritance and isolation, and diagnose mismatches between predicted and observed modes. You should also recognize when mode bits are insufficient to infer effective access.

## 2. Prerequisites and study sequence

| Reference | Knowledge to reuse |
|---|---|
| Stage 0 — Number Systems and Digital Data Representation; Digital Logic | Binary, octal, AND, OR, NOT and bit positions |
| Stage 0 — OS process management and filesystem fundamentals | Process state, inode metadata, creation versus modification |
| Stage 1 overview; Module 01 | Safe execution policy, Bash subshells, quoting, redirection, exit status, `touch`, `mkdir`, `stat`, `ls` |
| [SC01 Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | One inode may have multiple names; symbolic links are different objects |
| [SC01 Lesson 11](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Inspect modes using bounded `find` predicates |
| [Lesson 04](04-users-groups-uids-gids-and-id-groups-getent.md) | Numeric identity, primary and supplementary groups |
| [Lesson 06](06-ownership-chown-chgrp-and-permissions-chmod.md) | Owner/group/other, directory search permission, existing-object changes |

Entry check: explain what `r`, `w` and `x` mean on a directory, why owning a file does not necessarily permit all operations, and how a subshell differs from the current shell. If any answer is uncertain, revisit the relevant upstream lesson first.

Study order: decode modes → practise bit arithmetic → distinguish creation from modification → predict defaults → observe controlled execution → explain ACL exceptions → solve independent exercises. Do not advance to special bits or ACL configuration before mastering this lesson. Those mechanisms receive detailed treatment in Lessons 08 and 09 respectively.

Evidence labels used throughout: **D** documented behavior; **I** illustrative calculation or expected output; **S** simulated scenario; **E** actual observation in your environment; **P** pending live verification. The tables and expected results below are I/D, not observations from your machine.

## 3. Permission representations: from bits to octal

### 3.1 The nine ordinary permission bits

A Linux inode stores a mode containing file-type information and permission-related bits. The ordinary permission portion consists of three sets of three bits. This lesson calculates only the low nine bits, conventionally represented by `0777` as a bit mask. The file type and special permission bits are separate.

```
             owner (u)     group (g)     other (o)
permission     r w x         r w x         r w x
bit value      4 2 1         4 2 1         4 2 1
example        1 1 0         1 0 0         0 0 0
symbolic       r w -         r - -         - - -
octal digit       6             4             0
                      ordinary mode 0640
```

A `1` means the bit is set; a `0` means it is clear. Which class applies to a process depends on credentials and applicable policy, not on which class appears most permissive. In the simple DAC model, an owner does not fall through to other bits if the owner class denies an operation. Directory search and other constraints from Lesson 06 remain relevant.

| Octal digit | Binary | Symbolic | Calculation |
|---:|---|---|---|
| 0 | 000 | `---` | 0 |
| 1 | 001 | `--x` | 1 |
| 2 | 010 | `-w-` | 2 |
| 3 | 011 | `-wx` | 2 + 1 |
| 4 | 100 | `r--` | 4 |
| 5 | 101 | `r-x` | 4 + 1 |
| 6 | 110 | `rw-` | 4 + 2 |
| 7 | 111 | `rwx` | 4 + 2 + 1 |

Octal is base eight, not base ten. Every octal digit encodes exactly three binary bits. `0640` is an octal notation; its numeric value in decimal is 6×64 + 4×8 + 0 = 416. Do not give `chmod 416` intending decimal 416: the utility interprets those digits as an octal mode, which expresses a different permission pattern. In commands such as `chmod 640 file`, a leading zero is usually unnecessary. In Bash arithmetic, use a leading zero or `8#` to explicitly select octal; bare `640` in arithmetic is decimal.

### 3.2 Read inspection output correctly

Illustrative `ls -ld` mode strings (no actual account or path data):

| Display | File type | Ordinary permissions |
|---|---|---|
| `-rw-r-----` | Regular file (`-`) | 640 |
| `drwxr-x---` | Directory (`d`) | 750 |
| `-rw-------` | Regular file | 600 |
| `lrwxrwxrwx` | Symbolic link (`l`) | Link display is not target access policy |

The leading type character is not a permission bit. A trailing `+` in GNU `ls` may indicate extended access-control information; a dot can indicate a security context without other alternate access mechanisms. Neither is part of the nine-bit octal value. Special symbols `s`, `S`, `t`, `T` combine execute-position display with special bits; defer their full interpretation to Lesson 08. A mode like `2750` contains a special leading octal digit, so it is not identical to `0750` even though their low nine bits agree.

Use `stat -c '%a %A %F' -- PATH` (GNU) to inspect octal mode, symbolic display and type. Here `PATH` is a notation placeholder; never paste it as a real target. `%a` omits leading zeros, so `640` and `0640` can describe the same ordinary mode. `ls -ld` reports the directory entry itself rather than listing its contents. GNU `stat` normally inspects a symlink itself; `-L` follows it. Always establish target identity before modifying anything.

## 4. Worked conversions and logical reasoning

### 4.1 Symbolic to octal

**Example A:** `rw-r-----`.

1. Owner `rw-`: read 4 + write 2 + execute 0 = 6 (binary 110).
2. Group `r--`: 4 + 0 + 0 = 4 (binary 100).
3. Others `---`: 0 + 0 + 0 = 0 (binary 000).
4. Concatenate digits: **0640**, not decimal 6+4+0=10.

**Example B:** `rwxr-x---`.

1. Owner `rwx`: 4+2+1=7, or 111.
2. Group `r-x`: 4+0+1=5, or 101.
3. Other `---`: 0, or 000.
4. Result **0750**. On a directory this can support owner administration and group traversal/listing, provided ancestors and additional policy permit access.

### 4.2 Octal to symbolic

**Example C:** 0664 → 6=110=`rw-`, 6=110=`rw-`, 4=100=`r--`. Result `rw-rw-r--`.

**Example D:** 0710 → 7=111=`rwx`, 1=001=`--x`, 0=000=`---`. Result `rwx--x---`. For a directory, a group member may traverse a known pathname but cannot list names using these directory bits alone. The child object still needs appropriate access rights.

### 4.3 Bitwise operators

AND (`&`) keeps a bit only when both inputs are one. OR (`|`) sets a bit if either input is one. NOT (`~`) inverts bits. Use a nine-bit boundary when reasoning about the permission portion: `(~mask) & 0777`. A programming language can represent the unrestricted complement as a negative integer; restricting it to nine bits makes the intended meaning clear.

| A | B | A AND B | A OR B | NOT B |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

Example: mode 0640 plus group write: `0640 | 0020 = 0660`. Removing group write: `0660 & (~0020 & 0777) = 0640`. Assigning a class differs from OR: changing the group to execute only requires clearing its existing three bits first and setting the requested bit, yielding 0610 from 0640.

## 5. Symbolic and numeric permission modification

`chmod` changes permissions on an **existing** object. It is not the same as selecting defaults for future files. Generally the object owner or a process with appropriate privilege may change its mode, subject to filesystem and other security constraints. Use only your own known fixture objects.

### 5.1 Syntax and operators

Conceptual syntax: `chmod WHO OP RIGHTS FILE` with the three mode components joined without spaces (e.g. `g+w`). A comma joins multiple clauses. `u` = owner; `g` = owning group; `o` = other; `a` = all three. `+` adds requested bits; `-` removes requested bits; `=` assigns the stated rights for the selected class, clearing omitted ordinary rights within that class. `r`, `w`, `x` specify rights. Capital `X` means conditional execute/search: a directory or a file with at least one execute bit already set. `u`, `g` or `o` in the rights position can copy another class's rights.

| Starting ordinary mode | Mode expression | Result | Reason |
|---|---|---|---|
| 0640 | `g+w` | 0660 | Add group write only |
| 0660 | `g-w` | 0640 | Remove group write only |
| 0640 | `g=u` | 0660 | Copy owner's ordinary rights to group |
| 0664 | `u=rw,g=r,o=` | 0640 | Assign each class explicitly |
| 0600 | `u+X` on non-executable regular file | 0600 | No existing execute bit |
| 0600 | `u+X` on directory | 0700 | Directory receives owner search |

A numeric mode usually specifies the desired ordinary bits absolutely rather than updating only selected rights. E.g. `chmod 640` on a regular file sets ordinary bits to 0640. Do not assume every special bit is cleared in every case: GNU `chmod` may preserve directory setuid/setgid bits unless explicitly addressed. The controlled laboratory uses five-digit `00700` for its own new root directory to clear such inherited special bits; this is GNU-specific and not a generic recommendation for existing shared directories. Do not apply recursive changes or operate on unknown symlink targets. A hard-linked inode's mode changes for all names; extended ACLs can also change when mode bits are edited.

### 5.2 Omitted `who` is not always the same as explicit `a`

In GNU symbolic `chmod`, if the user-class field is omitted, the current mask restricts which ordinary bits are affected. Explicit classes are not filtered in that way. For a fixture file initially 0600, under `umask 027`, `chmod +rw file` yields 0640: owner read/write remains, group read is allowed by the mask, group write and all other bits are excluded. Under the same mask, `chmod a+r file` explicitly adds read rights for all classes and yields 0644 from 0640. This is a modification of existing metadata, not a creation-mode calculation. Use explicit class names to avoid ambiguous intent. In a private fixture the ancestor remains inaccessible to unrelated users, but do not generalize this example to real data.

### 5.3 Command reference

| Command / syntax | Purpose | Status and verification |
|---|---|---|
| `chmod -- MODE FILE` | Change mode (GNU option terminator) | 0 means command success, nonzero signals failure; inspect final mode independently |
| `stat -c '%a %A' -- FILE` | Inspect mode | 0 on successful metadata retrieval, nonzero on errors |
| `ls -ld -- FILE` | Inspect mode and entry | Human-oriented display; check type, bits and additional markers |
| `umask` | Display current shell's mask | Bash builtin; numeric representation |
| `umask -S` | Display symbolic *allowed* ordinary rights | Shows complement of mask, not a particular object's mode |
| `umask -p` | Display reusable Bash setting | Inspect text; no need to execute generated output |
| `umask 027` | Set current shell's mask | Scope to a subshell; zero on success, nonzero for invalid input |
| `umask u=rwx,g=rx,o=` | Set symbolic allowed rights in Bash | Equivalent mask 0027; omitted rights become masked |
| `touch -- NEWFILE` | Create empty file when absent; update times when present | Verify object type, freshness and mode |
| `mkdir -- NEWDIR` | Create directory with ordinary default behavior | Verify type and mode; no `-p` in these exercises |
| `mkdir -m 750 -- NEWDIR` | Request explicit mode through GNU utility | May adjust permissions explicitly; not ordinary default-filter example |
| `getfacl -- DIRECTORY` | Inspect access/default ACL if available | Read-only, check exit status; detailed interpretation in Lesson 09 |

Use `help umask`, `man 2 umask`, `man chmod`, `man stat`, `man mkdir`, `man 5 acl` or installed command help. `umask` is a shell builtin because changing a separate child process cannot change the parent shell's process setting. GNU options may not work on all Unix tools. Avoid blindly copying a permission command from a different distribution or shell.

## 6. Creation modes and the process mask

### 6.1 The actual creation pipeline

```
Application or shell
     │ requests mode when creating an absent object
     │ e.g. 0666 (ordinary regular file) or 0777 (directory)
     ▼
Kernel / filesystem creation path
     ├─ no parent default ACL ──► requested & ~umask (low nine bits)
     └─ parent default ACL ────► inherit ACL; limit by requested mode
     ▼
New inode, permissions / ACL and ownership metadata
     │ possible later explicit chmod, ACL changes or filesystem constraints
     ▼
Inspect final metadata AND independently test authorized access
```

The application chooses the requested mode. Ordinary file creation by `touch` or shell redirection commonly requests 0666 (read/write, no execute). Ordinary `mkdir` commonly requests 0777 because directory execute/search is needed for traversal. These are common requested modes, not mandatory defaults of every program. A program can request 0600 for private output, or explicitly set a mode later. A mask can only remove requested ordinary bits; it cannot add execute to a file that never requested execute. The kernel masks ordinary bits when there is no applicable parent default ACL. Setgid directory inheritance and other filesystem-specific semantics can affect additional metadata, but are outside the low-nine-bit calculation.

`umask` is a restriction mask, not a desired mode. A zero bit leaves the corresponding requested bit unchanged; a one bit clears it. Therefore:

```
allowed = (~mask) & 0777
initial_ordinary_mode = requested_mode & allowed
```

The formula assumes ordinary Linux creation semantics without a default ACL or later explicit permission modifications. It does not calculate whether a user can actually open the object.

### 6.2 Worked calculation: mask 0027

1. Mask digits 0,2,7 → binary `000 010 111`.
2. Invert within the nine-bit permission field → `111 101 000` = 0750.
3. For regular file requested 0666 (`110 110 110`):

```
  requested     110 110 110  (0666)
  allowed       111 101 000  (0750)
  AND result    110 100 000  (0640) = rw-r-----
```

4. For directory requested 0777 (`111 111 111`):

```
  requested     111 111 111  (0777)
  allowed       111 101 000  (0750)
  AND result    111 101 000  (0750) = rwxr-x---
```

5. Interpret: group read is retained on the regular file; group search is retained on the directory; no ordinary other rights are requested through this creation path. Group membership and ancestor access must be verified separately.

### 6.3 Worked calculation: mask 0077

- Mask = `000 111 111`; complement = `111 000 000` = 0700.
- File: `110 110 110 & 111 000 000 = 110 000 000` → 0600.
- Directory: `111 111 111 & 111 000 000 = 111 000 000` → 0700.
- Useful for private data and temporary artifacts; cannot alone protect against privileged or already authorized processes or a default ACL.

### 6.4 Worked calculation: mask 0022

- Mask = `000 010 010`; complement = `111 101 101` = 0755.
- File: `110 110 110 & 111 101 101 = 110 100 100` → 0644.
- Directory: `111 111 111 & 111 101 101 = 111 101 101` → 0755.
- Appropriate only where the resulting group/other readability or traversal is consistent with the data owner's policy. Not a safe blanket default for confidential data.

### 6.5 Why subtraction fails

Arithmetic subtraction sometimes gives the right answer by coincidence when every masked bit is already present in the requested mode. It fails when the mask includes a bit that was never requested.

Take requested 0666 and mask 0111:

```
  requested     110 110 110
  mask          001 001 001
  allowed       110 110 110
  AND result    110 110 110  = 0666
```

The execute bits were already absent. Clearing them changes nothing. Ordinary octal subtraction instead yields `0666 - 0111 = 0555`, wrongly removes write bits and introduces execute bits. Likewise 0666 with mask 0077 yields 0600, not the octal subtraction result 0567. Use bitwise masking, never subtraction as a general rule.

### 6.6 Common policies (illustrative, not universal defaults)

| Mask | Allowed bits | File request 0666 | Directory request 0777 | Potential use |
|---|---|---|---|---|
| 0022 | 0755 | 0644 | 0755 | Deliberately readable artifacts |
| 0027 | 0750 | 0640 | 0750 | Owner write, group read/search |
| 0077 | 0700 | 0600 | 0700 | Private owner-only artifacts |
| 0002 | 0775 | 0664 | 0775 | Authorized collaborative workspace; other readability needs review |
| 0007 | 0770 | 0660 | 0770 | Team collaboration without ordinary other access |
| 0111 | 0666 | 0666 | 0666 | Teaching counterexample only; directory lacks search and ordinary write is broad |

A narrow request 0600 with mask 0022 remains 0600, not 0644. The mask never supplies additional bits. Conversely a restrictive mask is not a permanent ceiling: an authorized later `chmod` can widen permissions. Creation policy, existing-object mode and ongoing access policy are distinct layers.

## 7. Scope, inheritance and existing objects

Each process has a creation mask. Children normally inherit the parent's mask at process creation; executing a new program does not reset the mask by itself. A program may change its own mask. A child cannot update its parent's mask by changing its local state. A shell subshell `( ... )` provides a convenient temporary scope. Bash `umask -S` reports allowed ordinary bits, so mask 0027 displays `u=rwx,g=rx,o=`. It does not mean new regular files are executable.

```
Parent Bash (mask 0022)
  ├── child tool: inherits 0022 unless it changes the setting
  └── subshell: sets 0077
       ├── new file requests 0666 → 0600
       └── child shell inherits 0077
Parent still has 0022 after subshell exits.
```

This diagram is illustrative; your actual parent setting may differ. Changing `umask` has no retroactive effect on existing objects, including an existing file passed to `touch`. Reopening or truncating an existing file is not a new inode creation; its mode is not automatically reset by the mask. Copying or replacing files may create new objects or preserve/adjust source metadata depending on utility, options and target existence. Renaming a file on the same filesystem ordinarily changes names rather than recreating inode metadata. Do not predict `cp`, archive extraction or application publication solely from the mask. Inspect each workflow's final output and read the installed manual.

Mask state is not an exported environment variable. Programs can inherit it even with a minimal environment. Shell startup scripts, login/session policies and service managers may set different values; actual service process policy must be verified in the appropriate environment. Later lessons cover systemd service configuration and scheduled jobs. Do not edit startup files, login policy or service unit files here. In multithreaded programs, temporarily setting and restoring a shared creation mask may race with other file creation; use explicit restrictive creation modes and reviewed application design instead of relying on global temporary changes.

## 8. Default ACL exception and security boundaries

A directory can have a default ACL used as an inheritance template for new children. On Linux filesystems implementing POSIX-style ACLs, when the immediate parent has a default ACL, the ordinary process-mask filtering path is replaced by ACL inheritance. Entries corresponding to permission classes are constrained by the mode requested at creation; a restrictive requested mode still matters. A new subdirectory may also inherit the default ACL for its own future children. Existing children are not automatically rewritten by setting a parent default ACL.

Illustrative simple default ACL (no named entries):

```
default:user::rwx
default:group::r-x
default:other::---
```

| Request | Process mask | No default ACL | With illustrated default ACL |
|---|---|---|---|
| 0666 file | 0077 | 0600 | 0640 |
| 0777 directory | 0077 | 0700 | 0750 |
| 0600 file | 0022 | 0600 | 0600 |

Reason for first row: the inherited owner rights intersect with `rw-`, group rights intersect with `rw-` to yield `r--`, and others are denied. The process mask 0077 does not independently filter those inherited class permissions. The third row demonstrates why a default ACL cannot add class rights absent from the requested mode.

With an extended ACL, the group mode bits correspond to the ACL mask (maximum effective rights for the group class, including named users/groups), not necessarily to the owning group's actual rights. Do not confuse this **ACL mask** with the process **umask**. `chmod` may change the ACL mask, which changes effective permissions of named entries. Detailed ACL editing and independent multi-user tests belong to [Lesson 09](09-access-control-lists-getfacl-and-setfacl.md). Do not apply or remove ACLs on existing directories for this lesson. If `getfacl` is unavailable, treat the actual parent default ACL status as unknown unless independently established using another trusted method; matching ordinary modes does not prove absence of an ACL.

Permissions also depend on directory ancestors, identities, capabilities, filesystem and mount restrictions, mandatory access controls and other applicable policy. A private directory with 0700 is a useful boundary against ordinary unrelated users, not protection against a privileged process or a hostile program running as you. No actual credentials, customer data or production artifacts are used here.

## 9. Guided practical investigation

### 9.1 Admission and resource limits

Use an approved non-root Bash shell on a Linux-native filesystem in a disposable VM or authorized normal-user sandbox. WSL Linux home can be suitable; do not use `/mnt/c`, network shares, removable media, synchronized host folders, production paths or a privileged container. Check physical home with `cd -P -- "$HOME"` and `pwd -P` in a dedicated shell, and inspect its filesystem with `findmnt --target .` if available. Confirm the path and environment yourself before running anything. Stop if uncertain. GNU `mktemp`, `stat`, `chmod`, `touch`, `mkdir`, `rm`, `rmdir`, `env`, `awk`, `id` and Bash are required. No installation, new accounts or privileges are needed. `getfacl` is optional and read-only. The fixture uses at most a few dozen empty or tiny files/directories, no network or device access. The script uses `noclobber` for new output and does not recursively delete anything.

**R** (observation): inspect process mask, mode, filesystem, and optional ACL. **F** (fixture modification): new private directory, mode changes, temporary process mask, small synthetic file creation and exact cleanup. No V/H administrative changes. Existing host configuration is never changed. No separate backup is needed for new synthetic data; save your own evidence outside the fixture only in an authorized private location. Failure preserves fixture for inspection, not for blind reruns or broad cleanup.

### 9.2 Predict before running

On paper write expected modes for masks 022, 027, 077, 002 and 007 with requests 0666 and 0777. Also predict the counterexample mask 111 on a file. Write expected `chmod` transitions in section 5 and explain why the parent process mask should survive a subshell. Compare those predictions with your observations. Run each guided group as one script after reading it; the full block is self-contained. Do not execute selected lines outside this private scope.

### 9.3 Complete controlled practical script

The script is a single subshell so that its mask, working directory and Bash settings do not alter your interactive shell. Every unexpected result stops the exercise. The parent directory must have no interfering default ACL for ordinary-mode results; if ACL inspection is unavailable, the script checks actual mode results and stops on discrepancies. A missing optional utility does not imply ACL absence. Linux `/proc/self/status` is used only for a small keyed mask field, with a skip if unavailable.

```bash
(
set -eu
set -o pipefail
set -C
export LC_ALL=C
[[ $(id -u) != 0 ]] || { printf 'STOP: use a non-root lab shell.\n' >&2; exit 1; }
for tool in id mktemp stat chmod touch mkdir rm rmdir env awk bash; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
cd -P -- "$HOME"
# Run only after manually admitting this physical Linux-native home.
parent=$PWD
original_mask=$(umask)
umask 077
lab=$(mktemp -d -- "$parent/linux-mode-lab.XXXXXXXX")
trap 'rc=$?; if (( rc != 0 )); then printf "STOP: inspect retained fixture locally: %s\n" "$lab" >&2; fi' EXIT
chmod -- 00700 "$lab"
[[ -d $lab && ! -L $lab && -O $lab && $(stat -c %a -- "$lab") == 700 ]]
lab_id=$(stat -c '%d:%i' -- "$lab")
cd -P -- "$lab"
[[ $PWD == "$lab" ]]
if command -v getfacl >/dev/null; then
    acl=$(getfacl -cp -- .)
    [[ $acl != *default:* ]] || { printf 'STOP: default ACL on fixture.\n' >&2; exit 1; }
    printf 'Default ACL check: no default entries reported.\n'
else
    printf 'Default ACL status unknown; ordinary-mode expectations must be checked.\n'
fi

# G1: inspect mask representations; validate symbolic setting and scope.
printf 'G1: initial outer mask=%s; lab mask=%s\n' "$original_mask" "$(umask)"
(
    umask u=rwx,g=rx,o=
    [[ $(umask) == 0027 ]]
    [[ $(umask -S) == 'u=rwx,g=rx,o=' ]]
    umask -p
    if [[ -r /proc/self/status ]]; then
        kernel_mask=$(awk '$1=="Umask:" {print $2; exit}' /proc/self/status)
        if [[ -n $kernel_mask ]]; then [[ $kernel_mask == 0027 ]]; fi
    fi
)
[[ $(umask) == 0077 ]]
printf 'G1 PASS\n'

# G2: existing-object symbolic and numeric changes.
assert_mode() {
    local expected=$1 target=$2 actual
    actual=$(stat -c %a -- "$target") || return 1
    printf '%s mode=%s expected=%s\n' "${target##*/}" "$actual" "$expected"
    [[ $actual == "$expected" ]]
}
printf 'alpha\n' > change.txt
chmod -- 640 change.txt
assert_mode 640 change.txt
chmod -- g+w change.txt
assert_mode 660 change.txt
chmod -- g-w change.txt
assert_mode 640 change.txt
chmod -- g=u change.txt
assert_mode 660 change.txt
chmod -- u=rw,g=r,o= change.txt
assert_mode 640 change.txt
chmod -- 600 change.txt
chmod -- u+X change.txt
assert_mode 600 change.txt
mkdir -- xdir
chmod -- 00600 xdir
chmod -- u+X xdir
assert_mode 700 xdir
printf 'G2 PASS\n'

# G3: omitted who versus explicit a (only a synthetic file inside mode 700 lab).
(
    umask 027
    chmod -- 600 change.txt
    chmod -- +rw change.txt
    assert_mode 640 change.txt
    chmod -- a+r change.txt
    assert_mode 644 change.txt
)
chmod -- 600 change.txt
assert_mode 600 change.txt
printf 'G3 PASS\n'

# G4: predict and measure five normal creation masks.
for m in 022 027 077 002 007; do
    case $m in
        022) f=644; d=755;;
        027) f=640; d=750;;
        077) f=600; d=700;;
        002) f=664; d=775;;
        007) f=660; d=770;;
    esac
    (
        umask "$m"
        touch -- "file-$m"
        mkdir -- "dir-$m"
        assert_mode "$f" "file-$m"
        assert_mode "$d" "dir-$m"
    )
done
[[ $(umask) == 0077 ]]
printf 'G4 PASS\n'

# G5: mask counterexample and explicit narrower creation request.
(
    umask 111
    touch -- counterexample
    assert_mode 666 counterexample
)
# No execute bits were created. Tighten the synthetic file immediately.
chmod -- 600 counterexample
(
    umask 022
    narrow=$(mktemp -- "$PWD/narrow.XXXXXXXX")
    [[ -f $narrow && ! -L $narrow && -O $narrow ]]
    assert_mode 600 "$narrow"
    # Retire this exact name inside the same subshell.
    rm -- "$narrow"
    [[ ! -e $narrow && ! -L $narrow ]]
)
(
    umask 077
    mkdir -m 750 -- explicit-dir
    assert_mode 750 explicit-dir
)
printf 'G5 PASS\n'

# G6: child inherits the mask, child change stays in child.
(
    umask 027
    env -u BASH_ENV bash --noprofile --norc -c '
        set -eu
        [[ $(umask) == 0027 ]]
        touch -- child-inherited
        umask 077
        touch -- child-private
    '
    [[ $(umask) == 0027 ]]
    assert_mode 640 child-inherited
    assert_mode 600 child-private
)
[[ $(umask) == 0077 ]]
printf 'G6 PASS\n'

# G7: existing file remains unchanged by later mask; invalid input is rejected.
(
    umask 027
    touch -- existing
    assert_mode 640 existing
    before=$(stat -c '%d:%i' -- existing)
    umask 077
    touch -- existing
    [[ $(stat -c '%d:%i' -- existing) == "$before" ]]
    assert_mode 640 existing
    touch -- newly-private
    assert_mode 600 newly-private
    if umask 0088 2>/dev/null; then
        printf 'Unexpected acceptance of invalid octal mask.\n' >&2; exit 1
    else
        printf 'Invalid mask rejected; expected nonzero status.\n'
    fi
    [[ $(umask) == 0077 ]]
)
[[ $(umask) == 0077 ]]
printf 'G7 PASS\n'

# G8: bounded cleanup. Check location, object identities and types; no recursive deletion.
[[ $PWD == "$lab" && -d $lab && ! -L $lab && -O $lab ]]
[[ $(stat -c '%d:%i' -- .) == "$lab_id" ]]
[[ $(stat -c '%d:%i' -- "$lab") == "$lab_id" ]]
files=(change.txt file-022 file-027 file-077 file-002 file-007 counterexample child-inherited child-private existing newly-private)
dirs=(xdir dir-022 dir-027 dir-077 dir-002 dir-007 explicit-dir)
for f in "${files[@]}"; do [[ -f $f && ! -L $f && -O $f ]]; done
for d in "${dirs[@]}"; do [[ -d $d && ! -L $d && -O $d ]]; done
rm -- "${files[@]}"
rmdir -- "${dirs[@]}"
cd -P -- "$parent"
[[ -d $lab && ! -L $lab && -O $lab && $(stat -c '%d:%i' -- "$lab") == "$lab_id" ]]
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]]
printf 'G8 PASS: fixture removed; outer shell mask was %s.\n' "$original_mask"
)
```

### 9.4 Interpreting the eight groups

| Group | Expected evidence (I/D) | Mechanism tested |
|---|---|---|
| G1 | 0027, `u=rwx,g=rx,o=`, parent lab 0077 | Symbolic mask represents allowed permissions; scope isolation |
| G2 | 640 → 660 → 640 → 660 → 640; regular `X` no change; directory 700 | Existing-object modification and conditional search/execute |
| G3 | 600 → 640 → 644 → 600 | Omitted classes affected by mask; explicit class bypasses that filtering |
| G4 | All ten predictions from section 6.6 for five masks | Real ordinary creation modes |
| G5 | 666 before tightening, 600 for private temporary file, 750 for explicit directory | Mask clears only requested bits; utilities can request or assign specific modes |
| G6 | Child 640 and 600; parent scope remains 027 then 077 | Child inheritance and independent state |
| G7 | Existing inode/mode unchanged; new file 600; invalid input rejected | Existing-versus-new distinction and status handling |
| G8 | Fixture absent after exact cleanup | Recovery boundary and no recursive removal |

`mktemp` normally creates a restrictive file with owner read/write permissions subject to any applicable restriction; it illustrates a narrower requested creation mode than an ordinary `touch`. GNU `mkdir -m` is an explicit mode-setting interface, so do not assume its final mode is the ordinary default formula applied to 0777. The counterexample file's broad ordinary bits are only demonstrated under the private 0700 ancestor and immediately tightened; do not use this setting for real data. Directory `X` works even with all execute bits initially clear, because the object is a directory. The example checks final metadata, not actual execution of executable files.

After the script ends, inspect your interactive shell with `umask` and compare against the recorded outer value. This final check is observational. If a group fails, do not continue to later groups, modify system defaults or use sudo. Check the utility, expected modes, actual default ACL, inherited special bits, filesystem and parent boundary. On a failure the exact new fixture path is reported for local inspection; no failure trap broadens permissions or deletes unknown files. Use the known object list, verify ownership, type and original root identity, and remove only known synthetic files and empty directories or discard the admitted disposable VM. If the path, contents or identity cannot be established, stop and escalate.

## 10. Troubleshooting, compatibility and engineering applications

### 10.1 Evidence-first diagnostic workflow

| Symptom | Hypothesis | Safe evidence or action |
|---|---|---|
| New file unexpectedly 0644 under mask 077 | Parent default ACL; program explicitly sets mode; different process mask; existing file | Check creator identity, creation path, current process mask, immediate parent's ACL, whether object already existed |
| New file remains 0600 under mask 022 | Application requested a narrower mode | Check program documentation and compare with newly created ordinary file in fixture |
| `chmod +w` does not add group write | Omitted class filtered by mask | Compare `chmod g+w` on authorized synthetic file; verify group access requirement first |
| Directory cannot be entered despite read bit | Missing search permission or ancestor restriction | Inspect directory and each ancestor; do not broadly relax modes |
| Mode appears correct but service is denied | ACL, wrong identity, mount or MAC policy | Reuse Lesson 04/06 and later ACL/MAC diagnosis; check actual service identity |
| New directory unexpectedly starts with 2 | Inherited setgid; GNU directory-mode handling | Recognize special bit; refer to Lesson 08; do not remove shared directory policy blindly |
| Parent shell mask unexpectedly changed | Command executed directly or sourced, not in subshell | Restore recorded setting in your own authorized shell; use scoped execution next time |
| Backup mode differs from original | Copy/archive tool preservation policy, ACL and destination semantics | Review tool options, restore in separate fixture and verify data AND metadata |

Check command status immediately, then compare independent `stat` output and known object identity. Correct the cause, not the symptom. For access-control validation use positive and negative tests with distinct authorized non-root accounts only in a disposable VM under Lab 02; the current script does not prove cross-user access.

### 10.2 Compatibility

| Environment | Interpretation |
|---|---|
| Linux-native supported distribution | Ordinary creation semantics generally apply; verify GNU utility version and parent ACL |
| WSL Linux filesystem | Linux conventions generally apply; use Linux-native home, not Windows drive |
| WSL Windows-mounted paths | Windows rights, metadata and mount masks may affect mode representation; mount `umask`, `fmask`, `dmask` are distinct from shell mask |
| Container | Mask inherited from launch context; storage driver, bind mounts, user mapping and security controls can alter behavior |
| NFS/SMB/FAT or other non-native storage | Server/export policy or synthesized permissions may differ; avoid assuming local POSIX ACL behavior |
| BSD/BusyBox and other shells | Some syntax/options differ (GNU `stat -c`, five-digit numeric mode, Bash `umask -p`); consult local docs; use compatible VM |

No global policy changes, cloud costs, GPU or additional hardware are required. Missing utility or incompatible filesystem: do calculations and simulated exercises, then mark affected practical competencies pending until a suitable environment is available. Do not install packages or change mount options merely to reproduce a result.

### 10.3 Practical design scenarios and trade-offs

**Private model provider configuration:** creator requests owner-only permissions and runs with a restrictive process mask. Use a private parent and a real approved secret store where appropriate; verify ACLs, final mode, and authorized access. A mask alone is not a secret-management system.

**Shared dataset publication:** publisher writes, training worker reads, outsiders denied. A creation mask 027 with ordinary requests predicts 0640 files and 0750 directories under simple semantics; ensure the owning group is correct and parent traversal is available. If multiple contributors must write, consider a deliberately scoped group policy (e.g. mask 007 predicts 0660/0770) with appropriate setgid/ACL design, review and explicit multi-user tests. Setgid and ACL configuration are downstream lessons. Never make artifacts world-writable to resolve a service failure.

**Batch processing and reproducibility:** two schedulers may create different modes from the same script because they start under different process defaults. A reviewed script can scope `umask` to its own creation activity; record requested and final modes and verify the actual service context later. Tighten defaults before creation rather than expose a file then attempt to repair it. Restrictive masks can also impede legitimate collaboration or backup access, so choose defaults from requirements and verify negative as well as positive cases. The correct policy is not always the numerically largest mask.

**Backups and restore:** archive and synchronization utilities may preserve metadata or apply explicit settings. Neither default mask nor successful byte checksum proves restored access-control correctness. Record expected mode and ACL, and test restoration separately in SC04 and SC10.

## 11. Independent exercises (attempt before requesting solutions)

Do not rerun a guided group verbatim as an independent assessment. Predict outcomes, work in a newly admitted private fixture, record results and explain discrepancies. No real accounts, shared files or privileged changes. The following tasks deliberately omit complete solutions.

| ID | Level | Task and evidence requirement |
|---|---|---|
| Q1 | Basic | Convert `rwxr--r-x`, `rw-rw----`, and `r-x--x---` to octal; show class calculations |
| Q2 | Basic | Convert 0624, 0711 and 0550 to symbolic; explain one directory traversal implication |
| Q3 | Basic | Starting at 0644, design a symbolic sequence that preserves owner rights while making group read/write and others none; verify final mode on your own synthetic file |
| Q4 | Intermediate | Compute ordinary file and directory modes for mask 0037 and typical requests; show binary AND steps and validate in scoped creation |
| Q5 | Intermediate | Compute requested 0640 under 0022 and under 0044; prove the mask adds no rights |
| Q6 | Intermediate | Construct a non-subtraction counterexample distinct from the guided one; compute both arithmetic and bitwise results and explain discrepancy |
| Q7 | Intermediate | Choose a mask satisfying owner write, group read and no others for typical creation. Predict both file and directory mode and independently check four new objects under two masks |
| Q8 | Intermediate | Predict a mode transition using omitted class versus explicit class for mask 0027; verify on an isolated synthetic regular file, then restore restrictive mode |
| Q9 | Intermediate | Create two child shells with different masks; demonstrate parent unaffected and record the final modes of new objects |
| Q10 | Advanced within scope | Given an existing file and a changed process mask, design a controlled test distinguishing an existing-inode update from new-file creation. Record identity and modes |
| Q11 | Advanced within scope | Paper scenario: parent default ACL grants owner rwx, group rwx, other none, creator requests 0666 with mask 0077. Calculate resulting ordinary mode and explain why. Design a safe inspection plan, without editing ACLs |
| Q12 | Advanced within scope | Draft creation policy for a publisher, model reader and unrelated user. State required group, ancestors, mode/mask, threat assumptions and proposed positive/negative tests; identify dependencies on setgid, ACL and service identity |
| Q13 | Advanced within scope | Given a training worker whose files unexpectedly have 0644 despite a developer shell showing mask 077, propose evidence-first diagnosis and a narrow correction plan. Distinguish documented behavior from unknown actual process state |

## 12. Evidence, mastery gate and downstream handoff

Record the following for every executed task: exact lesson path, environment/distro/shell/utility versions, filesystem type, identity category, safety class, admitted target description (redacted), parent default ACL status or unknown, requested mode if known, process mask, predicted ordinary bits, actual mode and status, independent comparison, discrepancy explanation, cleanup/restoration and evidence label. Do not publish real usernames, hostnames, paths or sensitive file contents. Keep your own notes outside the disposable fixture under an authorized private path.

| Mastery requirement | Independent acceptance condition |
|---|---|
| Representation | Convert at least four previously unseen modes in each direction, explaining all three bit groups |
| Symbolic changes | Predict and verify add/remove/assignment and omitted-versus-explicit class behavior |
| Creation calculations | Correctly calculate and independently verify at least four new file/directory outcomes including 0666 & ~0022 = 0644; show why subtraction is invalid |
| Scope | Demonstrate inherited mask, child-only change and unchanged original shell |
| Existing versus new | Demonstrate preserved mode/identity for an existing file and distinct initial mode of a new file |
| ACL awareness | Explain default ACL exception and distinguish ACL mask from umask without editing real ACLs |
| Judgment and safety | Choose justified defaults, explain limitations, verify final state, preserve private boundary and clean up exact fixture |

These are proposed lesson-level acceptance checks; they do not replace the module mastery assessment. Record Pass only with independently reproduced evidence and explanation. Mark Pending if execution is unavailable or an applicable observation cannot be established; remediate any failed calculation or safety condition before progression. Reading and guided execution alone do not establish mastery.

Next: [Lesson 08 — setuid, setgid and sticky bit](08-setuid-setgid-sticky-bit-and-security-implications.md), then [Lesson 09 — ACLs](09-access-control-lists-getfacl-and-setfacl.md) and [Lesson 10 — least privilege](10-sudo-su-least-privilege-and-safe-visudo-concepts.md). Reuse this evidence in [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md). Use the permission reasoning later in service operations and backup restoration. References to future files identify their intended curriculum paths; they may not yet be authored. Do not modify existing system policy to accelerate progress.
