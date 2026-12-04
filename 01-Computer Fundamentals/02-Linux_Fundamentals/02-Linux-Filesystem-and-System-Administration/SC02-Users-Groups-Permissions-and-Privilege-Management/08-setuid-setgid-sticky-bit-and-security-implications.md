# 08 — Setuid, Setgid, Sticky Bit and Security Implications

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 08 · Scheduled file 10/70  
**Level:** Foundational Linux administration → independent security reasoning  
**Suggested study time:** 3–4 active hours (proposed; mastery determines progression).

> **Safety contract:** No practical exercise creates a setuid or setgid executable, invokes an existing privileged program to investigate privilege changes, modifies a real shared directory, or changes security policy. Ordinary-user exercises operate only on newly created directories and tiny synthetic nonexecutable files inside a private Linux-native workspace. Multi-user tests require an authorized disposable VM, an instructor-reviewed admission plan and the privilege safety briefing from Lesson 10. Do not weaken the primary system's permissions, change mounts, disable protections, or use sudo to overcome an unexpected failure.

## 1. Purpose and learning outcomes

Ordinary mode bits determine which operations are allowed to an owner, group or other user. They do not by themselves express how a program acquires an execution identity, which group owns a newly created dataset, or whether a writer to a shared directory may remove someone else's filename. Three additional bits address those separate problems.

By the end of this lesson, you should be able to:

- Decode all twelve permission-related mode bits, including `s`, `S`, `t` and `T` in inspection output.
- Explain set-user-ID (setuid/SUID) and set-group-ID (setgid/SGID) on executables without experimenting with elevated execution.
- Trace group inheritance through a setgid directory and distinguish ownership from access permissions.
- Predict ordinary deletion and renaming restrictions in sticky directories, including exceptions and limits.
- Select and verify appropriate modes for a synthetic collaboration or drop-off directory.
- Inspect special bits safely, distinguish intended configuration from effective behavior, and reason about mount, namespace and security-policy restrictions.
- Explain why unexpected privileged executable metadata requires investigation, authorization and provenance verification rather than blind modification.

## 2. Prerequisites and progression

| Reference | Reuse, not reteach |
|---|---|
| Stage 0 number systems and digital logic | Octal, binary and bitwise operations |
| Stage 0 OS processes and filesystems | Process execution context and inode metadata |
| Stage 1 overview and Module 01 | Safe shell, quoting, `stat`, `mkdir`, exit codes and private fixtures |
| [SC01 Lesson 03](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Names, inodes, hard links and symbolic links |
| [SC01 Lesson 11](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded search, `-type`, `-perm`, exit status |
| [Lesson 04](04-users-groups-uids-gids-and-id-groups-getent.md) | Real/effective IDs, groups, process versus account identity |
| [Lesson 05](05-passwd-useradd-usermod-userdel-and-group-management.md) | Guest-only account lifecycle and admission |
| [Lesson 06](06-ownership-chown-chgrp-and-permissions-chmod.md) | File versus directory permissions, ownership and unlink |
| [Lesson 07](07-symbolic-and-octal-permissions-and-umask.md) | Nine ordinary bits, symbolic chmod and creation mask |

Entry diagnostic: explain why an owner cannot necessarily write a file, why directory search is required, and why `0666 & ~0027` gives `0640`. Explain the difference between UID and GID. If uncertain, revisit the referenced lesson. Read the complete privilege safety requirements of [Lesson 10](10-sudo-su-least-privilege-and-safe-visudo-concepts.md) before any VM administration; if unavailable, keep that extension pending.

Sequence: decode → reason about execution identities → predict directory inheritance → predict deletion policy → observe controlled examples → solve independent cases. Evidence labels: **D** documented behavior, **I** illustration/expected result, **S** simulation or paper exercise, **E** observed execution, **P** pending live test. All expected outputs below are I/D, not observations from your computer.

## 3. Special bits: the twelve-bit mode model

The inode mode includes a separate file-type field and twelve permission-related bits. The low nine bits were studied in Lesson 07. The next three are special controls. Their meaning depends on the object type.

```text
           special       owner         group         other
bit          U G T        r w x         r w x         r w x
weight       4 2 1        4 2 1         4 2 1         4 2 1
example      0 1 0        1 1 1         1 1 1         0 0 0
                2           7             7             0
                           mode 02770
```

| Special bit | Kernel mode mask (octal) | Leading digit contribution | Meaning on Linux |
|---|---:|---:|---|
| setuid (`S_ISUID`) | `04000` | 4 | On supported executable files, changes effective user identity at execution |
| setgid (`S_ISGID`) | `02000` | 2 | On supported executable files, changes effective group identity; on directories, group inheritance |
| sticky (`S_ISVTX`) | `01000` | 1 | On directories, additional restriction on removing or renaming entries |

The special field can encode any combination: 0 none, 1 sticky, 2 setgid, 3 setgid + sticky, 4 setuid, 5 setuid + sticky, 6 setuid + setgid, 7 all three. Arithmetic combinations describe metadata, not necessarily meaningful or advisable configurations. Linux does not normally implement owner inheritance through setuid directories. Sticky regular files do not supply modern Linux restricted-deletion semantics; historical executable caching is not a current Linux design technique. Historical SGID-without-group-execute mandatory locking is also not available on Linux 5.15 and later; do not use it as a concurrency control.

### 3.1 Reading `ls` and `stat`

Special indicators share the displayed execute/search positions. Lowercase means the corresponding ordinary `x` bit is also present; uppercase means it is absent.

| Position | Special bit set, x set | Special bit set, x clear | Special bit clear |
|---|---|---|---|
| Owner | `s` | `S` | `x` or `-` |
| Group | `s` | `S` | `x` or `-` |
| Other | `t` | `T` | `x` or `-` |

Examples (paper-only for any set-ID executable):

| Mode | Type | Display | Interpretation |
|---|---|---|---|
| `0755` | Regular file | `-rwxr-xr-x` | Ordinary execution bits |
| `4755` | Regular file | `-rwsr-xr-x` | setuid and owner x |
| `4644` | Regular file | `-rwSr--r--` | setuid present, owner x absent |
| `2755` | Regular file | `-rwxr-sr-x` | setgid and group x |
| `2760` | Directory | `drwxrwS---` | setgid, group search absent |
| `2770` | Directory | `drwxrws---` | setgid, group search present |
| `1777` | Directory | `drwxrwxrwt` | sticky, other search present |
| `1770` | Directory | `drwxrwx--T` | sticky, other search absent |
| `3770` | Directory | `drwxrws--T` | setgid and sticky, other search absent |

Uppercase does not mean the special bit is cleared. Nor does uppercase S prove no process can execute the file: it only describes the associated class's x bit, and other classes can differ. Treat unexpected special bits on regular files as review items, not execution invitations. `stat -c '%a %A'` reports the mode and human-readable type/mode; `ls -ld` displays directory metadata rather than listing its children. A trailing ACL or security-context marker is separate from the twelve bits.

### 3.2 Worked octal calculations

Example A: group-collaboration directory. Owner and group each require rwx (4+2+1=7); other requires none (0); group inheritance adds 2 in the special field. `02000 | 00770 = 02770`. In binary, `010 111 111 000`. Decimal value is 2×512 + 7×64 + 7×8 = 1528, but `chmod` accepts octal digits, not that decimal representation.

Example B: restricted deletion plus group inheritance. Combine special bits `02000 | 01000 = 03000`; keep ordinary `0770`: `03000 | 00770 = 03770`. The special field is `011`, owner/group each `111`, other `000`. The last symbol is uppercase T because other x is absent. The group position is lowercase s because group x is set.

Example C: decode `-rwsr-xr-x`. Owner r=4, w=2, x implied by lowercase s=1; special digit includes 4. Group r+x=5, other r+x=5. Result `04755`. This arithmetic says nothing about who owns the file, whether execution is allowed, or whether a special identity transition will occur.

Example D: removing sticky while retaining SGID from `03770`. Treat bits as a mask: `03770 & ~01000 = 02770`. To isolate ordinary bits from `03770`, use `03770 & 0777 = 0770`; to isolate special bits use `03770 & 07000 = 03000`. Do not subtract a bit value unless it is known to be present. To add a bit, OR it; setting an already-set bit is idempotent in the mathematical model.

## 4. Setuid on executables: identity transition, not permission magic

### 4.1 Mechanism

When an authorized process successfully executes a supported native program, Linux replaces its program image. For a setuid file, the kernel can select the file owner's UID as the new effective UID. Setgid on an executable can analogously select the file's GID as the new effective GID. The real UID/GID and supplementary group list are not replaced by these bits; saved set-IDs are updated following the execution-time decision. Filesystem credentials, capabilities and security policy are relevant to actual checks. A program can subsequently change or drop privileges according to the applicable rules. Do not confuse the mode bit with the `setuid(2)` system call, or with a command that switches accounts.

```text
Caller credentials               File metadata (illustrative)
real UID 2101                     owner UID 2200
real GID 3100                     group GID 3200
           |                      mode 4755, supported binary
           +----------+-----------+
                      v
              execve permission and policy checks
                      |
           if transition is permitted
                      v
              new program image
              real UID = 2101
              effective UID = 2200
              saved UID = 2200
              real/effective GID unchanged by setuid alone
```

This example is a reasoning model, not a program to build or run. A setuid file does not necessarily belong to root. A root-owned setuid binary can be especially sensitive because of the privileges it may acquire, but UID 0 is not a universal guarantee of unrestricted access (namespaces, capabilities and mandatory controls apply).

### 4.2 Why legitimate programs might need it

A carefully reviewed system utility may need narrow access to protected account data while being callable by an ordinary user. The safe design delegates only the intended operation to the utility; it does not authorize arbitrary actions. Trusted OS package maintainers implement, review and patch these mechanisms. Application teams should normally prefer a dedicated low-privilege service identity and a clearly authorized operation boundary instead of custom set-ID executables. The lesson does not teach how to create, exploit or launch an elevated helper.

### 4.3 Restrictions and security implications

| Control or condition | Effect / interpretation |
|---|---|
| Ordinary execute and path-search permissions | Still required for direct execution; special bits do not grant an x bit |
| `nosuid` mount option | Suppresses set-ID elevation; on some combinations execution can fail rather than merely ignoring the bits |
| `noexec` mount option | Blocks direct program execution from that mount; not a complete ban on reading or interpreting content |
| `no_new_privs` process attribute | Prevents acquisition of new privilege through the execution mechanisms described here; does not remove existing privileges |
| Tracing (`ptrace`) | Can suppress set-ID transitions or produce an execution error; never use tracing of privileged binaries as a lab |
| Interpreter scripts | Linux ignores setuid/setgid bits on scripts; do not attempt workarounds |
| User namespaces | Unmapped IDs and namespace-scoped capabilities change what can happen and what IDs mean |
| MAC, sandbox, filesystem and capability restrictions | May constrain or deny actions even after identity changes |

Read-only checks may report the bit while the runtime policy prevents its effect. A mode alone is not an effective-privilege report. Never change `nosuid`, `noexec`, `no_new_privs`, MAC or namespace policy to make a test work. If a privileged executable is writable by unintended identities, or consumes untrusted configuration, inputs, executable paths or libraries, its trust boundary is suspect. Report findings to the authorized system owner. Do not execute it to see what happens, clear bits from a packaged binary without review, or publish sensitive inventories.

Writes and ownership changes can clear set-ID bits under kernel/filesystem rules; unprivileged `chmod` may clear SGID when the object's group is not among the caller's permitted groups. A successful command is not proof that the requested mode was retained. Inspect metadata afterward. Hard links share the underlying mode; changing a name's inode mode affects all names for that inode. Symbolic links are distinct objects; avoid following links during modifications.

## 5. Setgid on directories: consistent group ownership

An engineering team creates dataset shards in a collaboration directory. Their primary group may be different from the project group. A setgid directory normally gives new filesystem objects the directory's group rather than selecting the creator's ordinary effective group; newly created subdirectories normally inherit SGID as well. This affects new entries, not the execution credentials of a process entering the directory.

```text
Process: UID 2101, effective GID 3100, supplementary GID 3200
                      |
                      | creates new file (request 0666, umask 0002)
                      v
project/   owner 2200, group 3200, mode 2770
  +-- shard.csv   owner 2101, group 3200, mode 0664 (no default ACL)
  +-- batch/      owner 2101, group 3200, mode 2775 (mkdir request 0777)
```

The parent denies outsiders access in this example. Notice that a file created with mask 0002 still has other-read set; moving it to a less restrictive parent may expose it. Prefer a deliberate policy such as mask 0007 for `0660`/`0770` ordinary bits in a private team, or mask 0027 for `0640`/`0750` if group writes are not required. A child directory can carry SGID in addition to its low nine creation bits. Actual creation modes depend on the application, default ACLs and filesystem behavior.

Setgid does not change pre-existing objects, automatically give group write access, or make a group member's current process credentials update. A rename on the same filesystem normally retains the existing inode and ownership; a copy creates or overwrites an object according to the copy operation and options. Neither moving nor copying is a substitute for verification. Directory GID inheritance without SGID can also vary by filesystem/mount semantics (such as group inheritance mount policies). A controlled comparison must record actual filesystem and group identity; an already matching GID proves agreement, not causation.

### 5.1 Group ownership versus permission

In a `2770` directory owned by project GID 3200, a process lacking that group may be denied even if it wants to create files. Group membership still requires the ordinary appropriate access rights. Conversely, a file inside may inherit group 3200 but be created `0600`; teammates still cannot read it under ordinary DAC. Plan SGID, appropriate creation mask, ancestor traversal, and ACLs together. Lesson 09 owns detailed ACL configuration.

## 6. Sticky directories: restricted deletion and rename

Recall Lesson 06: a file's name belongs to its parent directory. Creating, unlinking or renaming that name generally needs directory write and search permissions. A sticky directory adds a further restriction: removal/rename of an entry by an ordinary process requires that the process own the entry's file or own the containing directory. An appropriately privileged process (e.g. `CAP_FOWNER` in the relevant context) can bypass this particular check; other checks remain. Renaming can involve both source and destination parents, including a protected existing destination. Sticky does not guarantee an operation succeeds even for the owner.

### 6.1 Shared drop-off example (I)

Assume all relevant ancestor search rights, writable/searchable shared directory, no extra restrictions, and no privilege. Directory owner is operator UID 2200. File owner is analyst UID 2101. Second analyst UID 2102 has no ownership relationship. The directory is mode `1777` and the file `0644`.

| Actor | Read file | Write file | Remove or rename entry |
|---|---|---|---|
| File owner | Yes | Yes | Yes |
| Other analyst | Yes | No | No (sticky restriction) |
| Directory owner (not file owner) | Yes | No | Yes |

If the file were `0666`, the other analyst could ordinarily write it even though deletion remains restricted. If the parent lacked search, all these predictions would require revision. Sticky is a deletion/rename rule, not confidentiality, write protection, anti-overwrite policy for existing file contents, backup, or a general access-control boundary.

### 6.2 Setgid and sticky together

Use `3770` as a *candidate* mode when group members need to contribute files but should not normally remove other members' names. Group inheritance aligns ownership; sticky imposes additional deletion restrictions. This may impede collaborative cleanup and atomic replacement of artifacts by a different contributor. For reviewed build pipelines, a designated service owner may be more appropriate than a shared writable path. For restricted readers and writers with different duties, use a role matrix and the ACL mechanism introduced next. Do not treat `1777` as the recommended mode for engineering datasets. System temporary directories may use it for a specific purpose; never change `/tmp` in this lesson.

## 7. Command reference and safe inspection

All modifying examples below refer ONLY to fresh synthetic directories in the guided lab. For actual changes, first establish owner, group, type, canonical path, scope, authorization, backup/recovery plan and intended behavior. Read manuals locally (`man chmod`, `man stat`, `man find`, `man 2 execve`, `man 2 unlink`) as available. GNU options are not universal.

| Operation | Syntax or example | Meaning and caveat |
|---|---|---|
| Inspect | `stat -c '%a %A %u %g %n' -- data/shared` | Numeric mode, type/mode string, UID/GID, path; redact personal data |
| Inspect directory | `ls -ld -- data/shared` | Does not list children; avoid unsafe link dereference |
| Set SGID directory | `chmod g+s -- data/shared` | Adds SGID to own admitted synthetic directory, retains other bits |
| Clear SGID directory | `chmod g-s -- data/shared` | Explicitly clears it; does not change children's ownership |
| Set sticky | `chmod a+t -- data/drop` | GNU symbolic syntax; retain ordinary bits |
| Clear sticky | `chmod a-t -- data/drop` | Only on owned synthetic directory |
| Assign candidate mode | `chmod 2770 -- data/shared` | Verify all bits; directory SUID/SGID preservation caveat below |
| Inspect SGID dirs | `find data -type d -perm -2000 -print` | Bit set regardless of remaining bits; no automatic actions |
| Inspect sticky dirs | `find data -type d -perm -1000 -print` | Bounded read-only traversal |
| Inspect set-ID files | `find data -type f -perm /6000 -print` | GNU any-bit predicate; do not execute or modify candidates |
| Inspect mount context | `findmnt --target data -o FSTYPE,OPTIONS` | Read-only; redact sensitive options; may be unavailable |

On paper, `u+s` denotes adding SUID and `u-s` removing it. Do not execute these on any file during this lesson. `g+s` on executable files has a different effect than on directories; keep type guards. The explicit `a` in `a+t` avoids ambiguous omitted-class examples. GNU `chmod 770 dir` can retain directory SGID/SUID; even `0770` is not a reliable way to clear these bits on GNU. Use explicit `g-s` for SGID or an intentional exact numeric assignment such as GNU `chmod =770` on a verified fixture. The latter clears all special bits; do not use it on existing directories. Test after any change. An exact search `-perm 2000` matches only that exact mode, whereas `-perm -2000` requires SGID and permits other bits; `-perm /6000` matches either set-ID bit, `-perm -6000` requires both. No root-wide searches, recursion with chmod, link following, destructive find actions or blanket changes.

`chmod`, `chgrp`, `stat` and `find` normally return zero on successful operation (for `find`, a successful empty result is still zero). Nonzero indicates trouble; capture immediately, inspect error and stop. Zero is insufficient evidence of the mode or GID you intended. Validate with numeric and symbolic inspection and, where appropriate, real authorized access tests. The two cannot be substituted for each other.

## 8. Guided practical investigation — non-root, private workspace

### 8.1 Admission and study method

Requirements: Bash, GNU coreutils (`id`, `stat`, `chmod`, `chgrp`, `mkdir`, `touch`, `mktemp`, `rm`, `rmdir`, `mv`, `cat`, `ls`), GNU findutils, and readable `/proc/self/status`. `findmnt` is optional. Use an authorized Linux-native, non-shared, non-host-mounted home with no default ACL on the fixture (if uncertain, inspect with `getfacl` when available or treat creation-mode predictions as conditional). Do not use Windows-mounted directories, unknown network mounts or root. Verify `$HOME` physically and confirm it is your approved private workspace before running. Do not paste into an administrative shell. The parent stays 0700, including when a child is 1777; the lab is not a multi-user test. Stop if another process can modify the fixture. A private directory is not a sandbox against hostile same-UID programs.

The following **one continuous Bash block** runs eight checkpoints in a subshell so mask and working-directory changes do not propagate. Read each group, write predictions first, then run. All actions modify only newly created objects; no privileged executables, scripts with set-ID bits, sudo, account creation, or real shared data. If a check fails, preserve the private fixture for diagnosis; do not loosen it or perform recursive cleanup. Expected numeric modes and names are given after the block. Use a new fixture on each run; no reuse of prior failed paths. Resource budget: one private directory tree, at most a few KiB of synthetic payload, no additional packages, cloud resources or hardware. Stop if the filesystem cannot satisfy these small operations.

```bash
(
  export LC_ALL=C
  set -eu
  # G1: admission and explicit private parent
  [[ $(id -u) != 0 && $(id -ur) == $(id -u) ]] || exit 1
  for cmd in id stat chmod chgrp mkdir touch mktemp rm rmdir mv cat ls find; do
    command -v "$cmd" >/dev/null || exit 1
  done
  # Require no effective or permitted capabilities for ordinary-user tests.
  while read -r field value rest; do
    case "$field" in
      CapEff:) [[ $value =~ ^0+$ ]] || exit 1; eff_ok=1 ;;
      CapPrm:) [[ $value =~ ^0+$ ]] || exit 1; prm_ok=1 ;;
    esac
  done < /proc/self/status
  [[ ${eff_ok:-0} == 1 && ${prm_ok:-0} == 1 ]] || exit 1
  cd -- "$HOME"
  physical_home=$(pwd -P)
  [[ $physical_home != / && $(stat -c %u -- .) == $(id -u) ]] || exit 1
  # Human admission of this Linux-native home is required before execution.
  umask 077
  LAB=$(mktemp -d -- "$physical_home/special-bits-lab.XXXXXXXX")
  [[ -d $LAB && ! -L $LAB && $(stat -c %u -- "$LAB") == $(id -u) ]] || exit 1
  chmod =700 -- "$LAB"
  [[ $(stat -c %a -- "$LAB") == 700 ]] || exit 1
  lab_id=$(stat -c '%d:%i' -- "$LAB")
  cd -- "$LAB"
  printf 'G1 PASS: private parent verified\n'

  # G2: assign directory modes, never set-ID on a regular file
  mkdir data
  chmod =700 -- data
  mkdir data/shared data/drop
  chmod =2770 -- data/shared
  chmod =1777 -- data/drop
  [[ $(stat -c '%a %A' -- data/shared) == '2770 drwxrws---' ]]
  [[ $(stat -c '%a %A' -- data/drop) == '1777 drwxrwxrwt' ]]
  stat -c '%a %A %n' -- data/shared data/drop
  printf 'G2 PASS\n'

  # G3: uppercase/lowercase display and explicit special-bit removal
  chmod g-x -- data/shared
  [[ $(stat -c '%a %A' -- data/shared) == '2760 drwxrwS---' ]]
  chmod g+x -- data/shared
  chmod o-x -- data/drop
  [[ $(stat -c '%a %A' -- data/drop) == '1776 drwxrwxrwT' ]]
  chmod o+x -- data/drop
  chmod a-t -- data/drop
  [[ $(stat -c %a -- data/drop) == 777 ]]
  chmod a+t -- data/drop
  [[ $(stat -c %a -- data/drop) == 1777 ]]
  printf 'G3 PASS\n'

  # G4: group inheritance; choose only an already eligible group.
  primary=$(id -g)
  groups=$(id -G)
  selected=$primary
  for g in $groups; do
    [[ $g =~ ^[0-9]+$ ]] || exit 1
    if [[ $g != "$primary" ]]; then selected=$g; break; fi
  done
  chgrp -- "+$selected" data/shared
  chmod =2770 -- data/shared
  [[ $(stat -c %g -- data/shared) == "$selected" ]]
  [[ $(stat -c %a -- data/shared) == 2770 ]]
  (umask 007; touch data/shared/shard.csv; mkdir data/shared/batch)
  [[ $(stat -c %g -- data/shared/shard.csv) == "$selected" ]]
  [[ $(stat -c %g -- data/shared/batch) == "$selected" ]]
  [[ $(stat -c %a -- data/shared/shard.csv) == 660 ]]
  [[ $(stat -c %a -- data/shared/batch) == 2770 ]]
  # Matched-group non-SGID control (still under the private parent).
  chgrp -- "+$selected" data/drop
  [[ $(stat -c %a -- data/drop) == 1777 ]]
  (umask 007; touch data/drop/control.csv)
  control_gid=$(stat -c %g -- data/drop/control.csv)
  [[ -f data/drop/control.csv && ! -L data/drop/control.csv ]]
  [[ $(stat -c %u -- data/drop/control.csv) == $(id -u) ]]
  rm -- data/drop/control.csv
  [[ ! -e data/drop/control.csv && ! -L data/drop/control.csv ]]
  if [[ $selected != "$primary" && $control_gid == "$primary" ]]; then
    printf 'G4 CONTROL: non-SGID child used effective GID\n'
  else
    printf 'G4 CONTROL: no distinct-group contrast; check filesystem policy\n'
  fi
  if [[ $selected != "$primary" ]]; then
    printf 'G4 PASS: inherited GID differs from effective GID\n'
  else
    printf 'G4 PASS: matching GID; distinct-group proof pending\n'
  fi

  # G5: GNU directory mode preservation and existing inode behavior
  chmod 770 -- data/shared
  [[ $(stat -c %a -- data/shared) == 2770 ]]
  chmod g-s -- data/shared
  [[ $(stat -c %a -- data/shared) == 770 ]]
  [[ $(stat -c %a -- data/shared/batch) == 2770 ]]
  [[ $(stat -c %g -- data/shared/shard.csv) == "$selected" ]]
  chmod g+s -- data/shared
  [[ $(stat -c %a -- data/shared) == 2770 ]]
  printf 'G5 PASS\n'

  # G6: sticky does not prohibit owner write, rename, or unlink.
  printf 'sample\n' > data/drop/own.txt
  chmod 600 -- data/drop/own.txt
  [[ $(stat -c %u -- data/drop/own.txt) == $(id -u) ]]
  printf 'update\n' >> data/drop/own.txt
  [[ $(cat -- data/drop/own.txt) == $'sample\nupdate' ]]
  mv -- data/drop/own.txt data/drop/renamed.txt
  [[ ! -e data/drop/own.txt && -f data/drop/renamed.txt ]]
  rm -- data/drop/renamed.txt
  [[ ! -e data/drop/renamed.txt && ! -L data/drop/renamed.txt ]]
  printf 'G6 PASS: same-owner operations only\n'

  # G7: combined mode and bounded read-only search.
  chmod a+t -- data/shared
  [[ $(stat -c '%a %A' -- data/shared) == '3770 drwxrws--T' ]]
  both=$(find data -type d -perm -3000 -print)
  [[ $both == data/shared ]]
  sgid=$(find data -type d -perm -2000 -print)
  [[ $sgid == $'data/shared\ndata/shared/batch' ]]
  sticky=$(find data -type d -perm -1000 -print)
  # Directory order is unspecified: verify membership, not order.
  case "$sticky" in
    $'data/shared\ndata/drop'|$'data/drop\ndata/shared') ;;
    *) exit 1 ;;
  esac
  setid_files=$(find data -type f -perm /6000 -print)
  [[ -z $setid_files ]]
  printf 'G7 PASS\n'

  # G8: verify target identity, restore safe modes and remove exact objects.
  [[ $(pwd -P) == "$LAB" && ! -L $LAB ]]
  [[ $(stat -c '%d:%i' -- .) == "$lab_id" ]]
  [[ $(stat -c %a -- .) == 700 && $(stat -c %u -- .) == $(id -u) ]]
  for d in data data/shared data/shared/batch data/drop; do
    [[ -d $d && ! -L $d && $(stat -c %u -- "$d") == $(id -u) ]]
  done
  [[ -f data/shared/shard.csv && ! -L data/shared/shard.csv ]]
  [[ $(stat -c %u -- data/shared/shard.csv) == $(id -u) ]]
  [[ $(stat -c %h -- data/shared/shard.csv) == 1 ]]
  chmod =700 -- data/shared data/shared/batch data/drop
  rm -- data/shared/shard.csv
  rmdir -- data/shared/batch data/shared data/drop data
  cd -- "$physical_home"
  [[ -d $LAB && ! -L $LAB && $(stat -c '%d:%i' -- "$LAB") == "$lab_id" ]]
  rmdir -- "$LAB"
  [[ ! -e $LAB && ! -L $LAB ]]
  printf 'G8 PASS: exact cleanup verified\n'
)
```

### 8.2 Interpret expected observations and failure conditions

| Group | Expected result (I/D) | Independent verification and response |
|---|---|---|
| G1 | Non-root, no effective/permitted capabilities, private mode 700 | Check `stat`, actual UID and capability fields; stop if incompatible |
| G2 | `2770 drwxrws---`; `1777 drwxrwxrwt` | Numeric and symbolic representations agree |
| G3 | `2760 drwxrwS---`; `1776 drwxrwxrwT`; sticky removed then restored | Compare x position separately from special bit |
| G4 | Shard mode 660; batch mode 2770; selected directory GID inherited | Compare file and child GIDs, effective GID and non-SGID control; if same group only, mark distinct-GID proof P; if control also inherits, investigate mount policy |
| G5 | GNU `chmod 770` retains SGID; explicit `g-s` clears parent only | Child directory still 2770; prior file GID unchanged |
| G6 | Own synthetic file can be written, renamed and removed in sticky directory | Verify payload, exact rename and absence; this is NOT proof of cross-user denial |
| G7 | Shared dir matches both bits; two SGID dirs; two sticky dirs; no set-ID regular files | Bounded `find` with successful status; no execution of found paths |
| G8 | Exact known objects removed; fixture absent | `rmdir` fails on unexpected entries; stop and inspect rather than force cleanup |

If G4 produces different ordinary modes, inspect parent default ACL, filesystem, local implementation and actual requested mode; do not remove existing ACLs to force a match. If G5 differs, check the installed chmod implementation and filesystem. An unexpected absence or nonzero status is not a successful negative test. Record the failed command, status and non-sensitive diagnostic locally. If a fixture remains, first re-establish its identity and ownership; restore only known created objects to safe owner-only permissions and remove exact known files and empty directories after review, or discard the admitted VM. Do not modify or delete unfamiliar entries. For independent repetition, choose a different mask and predict the resulting ordinary mode without altering the shared lab script's special-bit policy.

## 9. Supervised multi-user extension (P until actual evidence)

The single-user lab cannot establish cross-user denial. This extension is a design and test protocol for a separately admitted disposable Linux VM, not a request to provision accounts on the host. Reuse Lesson 05 and the full Lesson 10 safety requirements; no live actions if those prerequisites or the VM are unavailable. Use a snapshot-backed guest, independent recovery material as appropriate, separate authorized administrator console, no host shares, two ordinary test users A and B with distinct UIDs, a dedicated test group and an administrator-owned disposable directory. Use only synthetic non-sensitive data. No set-ID binaries, no modifications to existing accounts or system directories. The privilege holder provisions the dedicated identities and directories using the reviewed procedures of Lesson 05; this extension deliberately contains no generic privileged shell recipe.

### 9.1 Test design and preflight

Record VM identity, filesystem, effective and real IDs of both sessions, supplementary group IDs, parent and target ownership, canonical path and inode identities, modes, relevant ACLs and mount context. Ensure both sessions are ordinary non-root without bypass capabilities, can search ancestors, and belong to the test group. Use a fresh session after group changes and validate it with `id`. Set up two fresh dedicated directories under a group-searchable, non-world-accessible VM lab parent, not inside a private home. Set the collaboration directory to `2770` and group to the dedicated group. Set the second to `3770`, with a directory owner distinct from A and B. Verify policy and space before any action. Run one test at a time; do not broaden modes to fix errors.

### 9.2 Test matrix (expected under simple DAC; actual results required)

| ID | Context and action | Expected result | Evidence |
|---|---|---|---|
| V1 | A creates new file and subdirectory in 2770 with mask 007 | Both inherit test group; child directory SGID | Numeric GIDs, modes, IDs; distinguish effective GID from test group |
| V2 | B reads A's group-readable synthetic file | Allowed | Known payload read, actual status |
| V3 | B appends to A's group-writable file in 3770 | Allowed | Before/after payload and status |
| V4 | B attempts to rename A's file in 3770 to unused name | Denied | Permission diagnostic; original file remains, new name absent |
| V5 | B attempts to unlink A's file in 3770 | Denied | Permission diagnostic, inode identity and payload unchanged |
| V6 | A renames then removes A's own test file in 3770 | Allowed | Name/absence check |
| V7 | Directory owner performs authorized removal of a separate synthetic test entry | Allowed under ordinary checks | Actor ownership, status, entry absence |
| V8 | A creates a fresh file with owner-only mode in 2770, B attempts read | Denied | GID inheritance still observed; actual denial diagnostic |

Use local `stat` and `id` in each test session. For V3–V6 create fresh named fixtures rather than reusing important artifacts; verify before/after expected payload and keep a separate test copy. The instructor can use ordinary `printf`, `cat`, `mv` and `rm` with exact verified paths as the appropriate test identity. For failed operations confirm EPERM/EACCES or corresponding permission diagnostic and check the object was not altered. A missing file, unsearchable ancestor or read-only mount would invalidate a sticky-specific test; isolate the intended mechanism with a positive control on an equivalent test object. Record denied and allowed cases separately. Do not use root as the negative-test actor. Do not disable sticky on an existing directory as a test. If VM prerequisites are missing, complete the table as S only, not E.

Cleanup: close test sessions, inventory all synthetic files, ensure no running jobs depend on test accounts, remove only approved fixture objects, preserve requested evidence, and use the authorized account-retirement or VM-discard procedure. A failed test or unexpected ownership change triggers stop and escalation, not broader permissions. Reverify restored guest baseline if rolling back. No destructive tests on primary storage.

## 10. Troubleshooting, compatibility and industry applications

### 10.1 Evidence-driven diagnosis

| Symptom | Candidate cause | Safe next observation / decision |
|---|---|---|
| SGID present but teammate cannot read | File mode 600, ACL, missing group credentials or ancestor search | Compare actual process `id`, `stat` of file and parents, approved ACL inspection |
| New file GID differs from directory GID | SGID absent/cleared, different filesystem or object moved rather than created | Check parent mode, creation path and actual inode/GID, filesystem semantics |
| `S` appears in group position | SGID present but group x absent | Decode mode; determine whether group traversal is required before proposing a change |
| Sticky directory file is unexpectedly writable | Sticky restricts names, not content | Inspect file mode and ACL; design separate writer/reader roles |
| Rename fails despite directory write | Missing search, sticky ownership restriction, target protection, MAC or read-only mount | Inspect both parents, source and destination ownership; do not weaken controls |
| Set-ID program metadata changed after deployment | Package update, ownership change, file write or policy | Stop unauthorized execution; compare trusted package baseline and deployment records |
| Set-ID bit visible but runtime elevation absent | Script, nosuid, no_new_privs, namespace or execution policy | Review trusted documentation and authorized metadata, not privilege experiments |
| `chmod` returns success but special bit missing | Capability/group constraints or filesystem behavior | Compare numeric mode and GID; do not escalate merely to force bit |
| Numeric mode seems to retain SGID | GNU directory preservation | Explicitly remove intended bit only on authorized fixture; verify |

### 10.2 Environment boundaries

Native Linux and full VMs with supported local filesystems are the primary reference. Overlay filesystems can have different inode/ownership and copy-up behavior; verify the visible mount and actual metadata. Containers may have restricted capability and namespace mappings, and may inherit mount flags from the host. WSL Linux-native filesystem behavior differs from Windows-mounted paths with metadata or Windows ACL translation; use a supported Linux guest for a genuine multi-user test. NFS and other remote filesystems can apply server-side identity mapping, permissions and export policy; client mode observations alone do not establish actual server access. On alternative `chmod`, `find` or `stat` implementations, check local documentation (GNU `=MODE`, `-perm /MODE`, `%a` formatting are not universally portable). Do not attempt compatibility by modifying the host or mounting another filesystem. If the environment cannot meet the test, record P.

### 10.3 Engineering applications and trade-offs

| Scenario | Useful design | Trade-off / verification |
|---|---|---|
| Shared training dataset workspace | SGID directory, dedicated project group, reviewed creation masks/ACLs | Group consistency simplifies collaboration; group writes may allow unintended changes. Test actual writer/reader roles. |
| Model artifact staging | Separate private staging and reviewed publication location | Sticky names may block another worker's atomic replacement; require authorized publisher and integrity check. |
| Local data ingestion drop-off | Group-restricted sticky directory, separate read/write policy | Contributors cannot normally remove others' names; payload modification and confidentiality require separate controls. |
| Service operations | Dedicated least-privilege service identity rather than custom set-ID helpers | More explicit configuration and review, but smaller privilege boundary; detailed services covered later. |
| System security inventory | Bounded metadata review, compare trusted baseline | Legitimate special bits are not automatically vulnerabilities; avoid executing or blindly changing unfamiliar binaries. |

Plan permission policy from requirements: who creates, reads, updates, publishes, deletes, and recovers data? Who owns directories? What happens to group inheritance on import? How are changes verified? Special bits are inexpensive metadata mechanisms, but misconfiguration can create incident, availability and recovery costs. ACLs, dedicated service identities, independent backups, and trustworthy deployment practices address different risks. None is a complete replacement for the others.

## 11. Independent practice — solutions intentionally withheld

Attempt without copying the guided checks; use manual pages after your initial prediction. Paper scenarios never authorize privileged binary creation. For live tasks remain within the private fixture or separately admitted VM protocol. Provide explanation and evidence, not just a command.

1. Convert `-rwsr-x---`, `drwxrwS---`, `drwxrws--T` and `drwxrwxrwt` into four-digit octal modes. Explain each uppercase/lowercase position.
2. From ordinary directory mode 0750, calculate a mode that adds group inheritance without changing ordinary permissions. Show bit masks and symbolic display.
3. Compute combined special mode for ordinary 0770 with SGID and sticky; then clear only sticky and verify the resulting bit pattern on paper.
4. A synthetic program has owner UID 2200, GID 3200 and mode 6755. Caller real/effective UID 2101, GID 3100, supplementary GID 3300. Under documented permitted execution, predict real/effective/saved IDs and supplementary groups. Repeat on paper for nosuid and explain possible failure behavior.
5. Explain why uppercase owner `S` does not prove the program is impossible to execute, and why visible mode is not proof of privilege.
6. A team directory has GID 3200 and mode 2770. An admitted member with different effective GID creates a file requesting 0666 under mask 0027 and no default ACL. Predict GID, ordinary mode, and whether another group member can write it.
7. Given an existing artifact moved into a setgid directory on the same filesystem, distinguish its GID from a newly created file's GID. Identify what evidence would resolve the question.
8. Construct an actor/action matrix for file owner, directory owner, unrelated group member and outsider in a `3770` directory. Include read, append, create, rename and unlink. State all assumed file and ancestor modes.
9. Explain why `find data -type f -perm -6000` differs from `-perm /6000`. Design a bounded metadata-only query for sticky directories and confirm it cannot execute any result.
10. Reproduce the safe SGID inheritance exercise with a new private fixture and a different mask. Verify requested and actual permissions, parent/child group IDs, and cleanup; if no eligible second GID, mark distinct-group proof pending.
11. Predict whether GNU `chmod 750` clears SGID from an existing lab directory mode 2770. In an owned synthetic directory, verify the result and then use an explicit symbolic bit removal. Record actual metadata and cleanup.
12. Diagnose a denied rename with supplied synthetic evidence: writable/searchable parent `3770`, file UID differs from actor, actor is group member. Identify further checks, appropriate ownership/role policy and one positive/one negative test. Do not propose disabling security controls.
13. Design a small secure model-artifact workspace with contributor, reader and designated publisher roles. Justify directory modes and creation policy, identify what sticky and SGID do not guarantee, identify where ACLs or other policy are needed, and define acceptance and rollback conditions. No real model or sensitive data required.

## 12. Evidence, mastery and curriculum handoff

Record each task using this template. Never publish real account names, IDs linked to actual people, full mount options, private paths or host metadata; use consistent anonymized labels for shared evidence.

| Field | Learner entry |
|---|---|
| Task ID and date | |
| Environment, utility versions and filesystem | |
| Authorized target and safety class (R observation / F fixture / V guest) | |
| Predicted mode, GID or actor/action outcome | |
| Actual command, exit status and redacted observation | |
| Independent oracle (metadata, payload, identity or actual access) | |
| Discrepancy and diagnosis | |
| Cleanup/rollback and verification | |
| Evidence class D/I/S/E/P | |
| Decision and remediation | |

Proposed lesson gate (not a source-defined numeric threshold): all safety conditions mandatory; explain all three mechanisms without notes; correctly decode special-bit modes and calculations; demonstrate bounded metadata inspection and SGID/sticky directory operations with independently checked outcomes; articulate execution restrictions; explain the difference between sticky denial and content access; independently solve workspace design with no unsafe recommendations. Complete live multi-user checks V1–V8 only in an admitted VM. If unavailable, mark those competencies P; theory and single-user evidence can be recorded separately but do not claim multi-user mastery. Never substitute author-side execution or reading the guide for learner evidence. A failed safety gate blocks progression to state-changing administrative work. Revisit the relevant lesson, diagnose, repeat a new variant and record evidence before declaring the affected gate passed.

Next: [Lesson 09 — Access Control Lists](09-access-control-lists-getfacl-and-setfacl.md) adds finer-grained named access and inheritance; [Lesson 10](10-sudo-su-least-privilege-and-safe-visudo-concepts.md) owns privilege administration. [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) integrates accounts, special bits and positive/negative access tests. [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md) applies group ownership and access policy to a shared engineering workspace. Later service, secret-hygiene and MAC lessons extend these boundaries; mount policy is developed in SC03. Do not advance into privileged experiments merely because this lesson is authored.
