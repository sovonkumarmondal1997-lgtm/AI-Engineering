# Lab 02 — Users, groups, permissions and ACLs in a disposable VM

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`  
**Type:** guided normal-user fixture (F), supervised privileged disposable-VM practical (V), independent assessment.  
**Suggested duration:** 4–6 hours, including the independent variant and evidence review.  
**Required environment:** an authorized disposable Linux VM with a tested recovery console, known-good snapshot, local POSIX ACL-capable filesystem, four new test identities and an independent administrator. An isolated normal-user shell is suitable for the preliminary fixture only.

## 1. Mission, purpose and outcomes

A data engineering team needs a shared workspace. The owner manages permissions and the data lifecycle. A contributor must be able to update synthetic records. A reader must be able to inspect them without modifying them. An outsider must be denied access. The administrator prepares the identities and the workspace, but does not perform workload operations as root. The policy must remain intelligible after a new file is created, a group membership changes, or someone attempts an unauthorized operation.

Your mission is to implement and defend that small access contract in an isolated guest. You will establish identities, inspect their real credentials, configure explicit ownership and modes, demonstrate group inheritance and ACL masks, and test allowed and prohibited operations as the actual ordinary-user identities. You will preserve the fixture and return the guest to its baseline. A successful administrative command or a plausible `ls -l` listing does not constitute a successful access-control test.

After this lab you should be able to:

- Distinguish account records from process credentials, UID from username, primary group from supplementary groups and owner from administrator.
- Provision and audit a bounded set of disposable users and groups without modifying an existing login or administrative policy.
- Translate a permission requirement to symbolic and octal modes; predict umask outcomes and test them on new files.
- Implement an owner/contributor/reader/outsider access matrix using group membership, path traversal, setgid directories and ACLs.
- Calculate a named ACL entry's effective permissions and prove a mask-induced denial without granting broad access.
- Demonstrate default ACL inheritance and the sticky-directory removal restriction using actual independent identities.
- Explain why a membership change may not affect a previously launched process; compare an old session with a freshly launched one.
- Distinguish authorized success, expected denial, missing evidence and execution failure; verify original data, restore intended permissions and clean up safely.

### 1.1 Prerequisites and associated lessons

Read [Labs/README.md](README.md) before any learner execution. It defines shared admission and evidence requirements. If it is not yet available in your checkout, formal lab execution is pending. These instructions are self-contained for mentor-authorized isolated review, not a replacement for the shared gate. Complete [Lab 01](01-filesystem-map-and-inode-inspection.md) first, particularly pathname resolution, inode identity, and bounded inspection.

| Associated SC02 lesson | Apply rather than repeat |
|---|---|
| [04 — users, groups, UIDs and GIDs](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Resolve identities; distinguish process and account membership |
| [05 — account and group management](../SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | Controlled account creation, modification and removal |
| [06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Explicit chown/chgrp/chmod; file versus directory rights |
| [07 — symbolic, octal and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Calculate and verify new-object modes |
| [08 — special permission bits](../SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | Group inheritance, sticky removal rules; setuid on paper only |
| [09 — ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Named entries, mask, access and default ACLs |
| [10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Approved delegation, test-as-user, avoid policy changes |

Read lesson 10's safety briefing before account administration. Prerequisites from Module 01: dedicated Bash session, quoting, variables, exit statuses, conditional execution, `printf`, paths, simple pipelines and file operations. Explain before starting: why UID 0 is unsuitable for negative DAC tests; why directory search permission matters; why `usermod -G` without `-a` can remove memberships; and why a name in a group database is not proof of a running process's credentials. Revisit the prerequisite if any answer is uncertain.

## 2. Environment admission, resources and safety

| Requirement | Lab contract |
|---|---|
| Isolation | Full disposable Linux guest, no real users/data/services, no host-shared folders or remote mounts, no domain membership; separate administrative console and an independently accessible hypervisor console |
| Recovery | Known-good guest snapshot taken before account creation; verify it covers guest root, account databases and scratch storage; confirm restoration method with instructor |
| Authorization | Instructor explicitly approves guest identity, names, filesystem, administrative commands and test identities. Existing administrator remains unchanged. Never proceed solely because sudo works. |
| Normal-user tools | Bash; id, groups, getent, stat, chmod, chgrp, mkdir, mktemp, cat, cmp, sha256sum, find, sort, rm, rmdir, awk, uname |
| VM tools | Above plus shadow-utils useradd/usermod/userdel/groupadd/groupdel/passwd; sudo; util-linux runuser, findmnt, namei; ACL package getfacl/setfacl; ps, unlink; documented local command paths |
| Storage | Local writable Linux filesystem supporting POSIX ACLs; approved `/var/tmp` path, no nested mounts, no inherited unexpected default ACL; preliminary private fixture under `/tmp` |
| Resources | One existing authorized VM; four non-login test accounts, one shared group and four private primary groups; under 16 KiB synthetic payload and fewer than 40 fixture entries; no deliberate CPU, memory, storage or process pressure |
| Prohibited | Host/production account changes, real passwords or keys, sudoers edits, recursive chown/chmod, chmod 777, setuid executables, disabling MAC, adding users to privileged groups, unrestricted account or filesystem scans, `userdel -r`, forced deletion |

R = bounded read-only observation. F = mutation confined to a private synthetic normal-user fixture in an approved isolated environment. V = supervised state changes in the admitted disposable VM only. H = prohibited operations outside these boundaries. Do not interpret a container, WSL session or a directory named 'lab' as proof of adequate administrative isolation. A normal-user container may support the F activity if the mentor confirms isolation; it cannot substitute for the four-account V gate. No package installation occurs in this lab: if tools are missing, ask the instructor to prepare a trusted guest image using the later package-management lab's principles. Do not run administrative setup in the current host to make the lab work.

Do not request, set or display real passwords, read `/etc/shadow`, export password hashes, alter SSH login settings or unlock any test account. Use non-login accounts with locked passwords and no home creation; a locked password alone is not proof that all authentication methods are blocked. Keep the guest disconnected from unapproved networks; never place credentials in evidence. Report only selected synthetic identities and consistent UID/GID aliases. Do not expose real account lists or full group memberships of the administrator. Stop on unexpected group membership, identity collision, missing tools, unsafe path, unexplained permission success, missing recovery access, or any administrative command failure. No 'fix' by broadening permissions or disabling security.

### 2.1 Evidence and execution conventions

D = documented behavior; I = illustrative prediction; S = simulation; E = actual execution evidence; P = pending/blocked. Expected outcomes in this lab are predictions, not pre-filled learner results. For each operation record identity, exact command, exit status (capture immediately), relevant output or diagnostic, predicted result, observed result, independent check, discrepancy and corrective action. Record environment and tool versions once. Redact scratch suffixes and numeric IDs consistently while retaining equality relationships. Never label a missing tool or an unexecuted step as a passing test.

The fenced `bash` blocks in §3 are executable only in a fresh **normal-user** Bash session in the admitted environment. They share variables and use deliberate fail-stop guards. The `text` command examples in §§4–9 are supervised V procedures: review and execute one operation at a time only in the confirmed disposable guest, not as a pasted script. Administrative commands use the existing administrator's approved sudo rights; no new rights are created. If a command fails, stop that phase, record status and recover or revert. Do not continue blindly. Read-only commands are bounded to named lab identities and paths.

## 3. Guided activity A — normal-user permission and umask rehearsal (F)

This preliminary activity proves ordinary-user mode changes and access failures before undertaking more complex administration. It is useful even if the ACL package or approved guest is unavailable. It does not prove group-member, outsider or ACL enforcement. All paths belong to a fresh private fixture. Start `bash --noprofile --norc` as a normal user; run Blocks 1–4 in the same shell in order. Confirm the approved local scratch parent is not an automount trigger, shared network mount, or subject to unexpected ACLs; if uncertain stop. On a default-ACL filesystem, inspect the parent with `getfacl` if available; a mismatch in expected mode is a reason to stop rather than overwrite the policy.

**Block 1 — preflight and fixture creation.** The shell guard prevents root tests. `mktemp -d` creates a unique directory; mode and identity are recorded. `umask 077` applies only to this dedicated shell and descendants. The known reference is separate from the file that will be changed.

```bash
if (( EUID == 0 )); then
    printf 'STOP: normal-user fixture only\n' >&2
    exit 64
fi
export LC_ALL=C
set -o pipefail
for tool in id stat chmod chgrp mktemp mkdir touch cat cmp sha256sum find sort rm rmdir awk uname; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 69; }
done
for tool in getfacl setfacl; do
    if command -v "$tool" >/dev/null; then printf '%s available\n' "$tool"; else printf '%s unavailable; ACL gate pending\n' "$tool"; fi
done
printf 'Kernel: '; uname -r
printf 'Bash: %s\n' "$BASH_VERSION"
umask 077
lab=$(mktemp -d /tmp/linux-acl02.XXXXXXXX) || exit 1
lab_id=$(stat -c '%d:%i' -- "$lab") || exit 1
printf 'Fixture: %s\n' "$lab"
guard_lab() {
    [[ "$lab" =~ ^/tmp/linux-acl02\.[[:alnum:]]{8}$ ]] &&
    [[ -d "$lab" && ! -L "$lab" && -O "$lab" ]] &&
    [[ $(stat -c '%a' -- "$lab") == 700 ]] &&
    [[ $(stat -c '%d:%i' -- "$lab") == "$lab_id" ]] || {
        printf 'STOP: fixture identity or permission mismatch\n' >&2; return 64;
    }
}
guard_lab || exit $?
printf 'alpha\n' > "$lab/reference.txt" || exit 1
printf 'alpha\n' > "$lab/working.txt" || exit 1
[[ $(stat -c '%a' -- "$lab/working.txt") == 600 ]] || exit 1
cmp -s -- "$lab/reference.txt" "$lab/working.txt" || exit 1
sha256sum -- "$lab/reference.txt"
```

Expected: private directory mode 0700, both files mode 0600, 6 bytes each, matching bytes. Record the reference digest outside the fixture. `guard_lab` checks the fixed naming contract, owner, mode and device/inode pair. It is appropriate for a private quiescent fixture, not a general adversarial race-safe deletion tool. Never adopt another directory by changing the saved identifier. The preliminary files are synthetic; no account changes are performed.

**Block 2 — predict symbolic/octal and scoped default permissions.** Each triplet is the sum of read=4, write=2, execute/search=1. `u=rw,g=r,o=` gives 0640; `u=r,g=,o=` gives 0400. For ordinary regular-file creation the requested mode is commonly 0666; directories commonly request 0777. Without a default ACL, `requested & ~umask` retains only allowed bits: 0666 & ~0027 = 0640, 0777 & ~0027 = 0750. With 0077 the results are 0600 and 0700. This is bitwise clearing, not decimal subtraction. An application can request fewer bits, and a default ACL changes the creation calculation. Predict the four results first.

```bash
guard_lab || exit $?
chmod u=rw,g=r,o= -- "$lab/working.txt" || exit 1
[[ $(stat -c '%a' -- "$lab/working.txt") == 640 ]] || exit 1
chgrp "$(id -gn)" -- "$lab/working.txt" || exit 1
[[ $(stat -c '%g' -- "$lab/working.txt") == "$(id -g)" ]] || exit 1
parent_mask=$(umask)
(umask 027; touch -- "$lab/f27" && mkdir -- "$lab/d27") || exit 1
(umask 077; touch -- "$lab/f77" && mkdir -- "$lab/d77") || exit 1
stat -c '%a %n' -- "$lab/f27" "$lab/d27" "$lab/f77" "$lab/d77"
[[ $(stat -c '%a' -- "$lab/f27") == 640 && $(stat -c '%a' -- "$lab/d27") == 750 ]] || exit 1
[[ $(stat -c '%a' -- "$lab/f77") == 600 && $(stat -c '%a' -- "$lab/d77") == 700 ]] || exit 1
[[ $(umask) == "$parent_mask" ]] || exit 1
```

`chgrp` here assigns the current eligible primary group to an owned fixture file; do not infer a normal user can choose arbitrary groups. `chmod` does not change ownership. The subshells demonstrate creation only, not retroactive changes. Compare the actual numbers with your bit calculations. A directory mode 0750 allows owner list/create/traverse, group list/traverse, and no other access through that directory; the private outer directory still restricts everyone else. In mode 0640 the group can read a regular file but cannot modify its contents by ordinary open-for-write. Parent directory rights separately control name creation/removal.

**Block 3 — special directory bits and a controlled denied write.** A setgid directory (2 in the special digit) normally supplies its group to children; a sticky directory (1) restricts removal/rename by other ordinary users. Here both are metadata-only demonstrations in a private parent, not multi-user proof. In the long mode string, lowercase `s` or `t` indicates that the corresponding execute/search bit is also set, while uppercase `S` or `T` indicates that it is absent. In this example `1770` shows uppercase `T` because other-search is absent; the sticky restriction still applies. No executable setuid bit is installed or run. Mode 3750 combines setgid, sticky and 0750, but the sticky test in the VM uses a writable group directory.

```bash
guard_lab || exit $?
mkdir -- "$lab/groupdir" "$lab/dropdir" || exit 1
chmod 2770 -- "$lab/groupdir" || exit 1
chmod 1770 -- "$lab/dropdir" || exit 1
stat -c '%a %A %n' -- "$lab/groupdir" "$lab/dropdir"
[[ $(stat -c '%a' -- "$lab/groupdir") == 2770 ]] || exit 1
[[ $(stat -c '%a' -- "$lab/dropdir") == 1770 ]] || exit 1
chmod 0400 -- "$lab/working.txt" || exit 1
if (printf 'bad\n' >> "$lab/working.txt"); then
    printf 'STOP: unexpected write success\n' >&2; exit 1
else
    denied_status=$?
    printf 'Write refused: status=%s\n' "$denied_status"
fi
cmp -s -- "$lab/reference.txt" "$lab/working.txt" || exit 1
[[ $(stat -c '%s' -- "$lab/working.txt") == 6 ]] || exit 1
chmod 0640 -- "$lab/working.txt" || exit 1
[[ $(stat -c '%a' -- "$lab/working.txt") == 640 ]] || exit 1
cmp -s -- "$lab/reference.txt" "$lab/working.txt" || exit 1
```

Expected denial: the shell cannot open the 0400 regular file for append as its unprivileged owner. Status is nonzero and the error indicates permission denial (often Bash status 1). Confirm the file existed and was reachable before the attempt, and the six original bytes are unchanged. A nonzero status from a missing pathname would not demonstrate this. Restore the expected mode and verify both metadata and bytes. The owner is still authorized to change mode, so this is not an immutable-file mechanism.

**Block 4 — cleanup.** Check exact inventory before any removal. Include hidden files in the count. Do not run this if another process can modify the workspace. If anything unexpected appears, preserve evidence and ask the mentor; never expand a removal pattern to make it work.

```bash
guard_lab || exit $?
expected=$'d27\nd77\ndropdir\nf27\nf77\ngroupdir\nreference.txt\nworking.txt'
actual=$(find -P "$lab" -mindepth 1 -maxdepth 1 -printf '%f\n' | LC_ALL=C sort) || exit 1
[[ "$actual" == "$expected" ]] || { printf 'STOP: unexpected fixture inventory\n' >&2; exit 1; }
for f in reference.txt working.txt f27 f77; do
    [[ -f "$lab/$f" && ! -L "$lab/$f" && -O "$lab/$f" && $(stat -c '%h' -- "$lab/$f") == 1 ]] || exit 1
done
for d in d27 d77 groupdir dropdir; do
    [[ -d "$lab/$d" && ! -L "$lab/$d" && -O "$lab/$d" ]] || exit 1
    children=$(find -P "$lab/$d" -mindepth 1 -maxdepth 1 -printf x -quit) || exit 1
    [[ -z "$children" ]] || exit 1
done
cmp -s -- "$lab/reference.txt" "$lab/working.txt" || exit 1
rm -- "$lab/reference.txt" "$lab/working.txt" "$lab/f27" "$lab/f77" || exit 1
rmdir -- "$lab/d27" "$lab/d77" "$lab/groupdir" "$lab/dropdir" || exit 1
rmdir -- "$lab" || exit 1
[[ ! -e "$lab" && ! -L "$lab" ]] || exit 1
printf 'Fixture removed and absence verified\n'
```

Record the digest, denial status, restored mode and cleanup status in notes outside the fixture. Close the dedicated shell. The F gate is complete only if all expected outcomes are independently checked. Continue to the V part only after the guest admission below; a successful F test is not a substitute for it.

## 4. Guided activity B — establish the guest and identities (V)

### 4.1 Admission checkpoint and initial inventory

Use the hypervisor console and the mentor's approved administrative session. Verify the guest name against the hypervisor, snapshot identifier, recovery console, storage location, local NSS policy and absence of shared/remote backing. Record a baseline for the protected account set and group policy using the instructor's approved inventory method. Do not dump all real account records or password data into the report. Review `sudo -l` as the existing authorized administrator if permitted; stop on unexpected authentication. Do not edit `/etc/sudoers`, group policy, PAM, SSH or MAC. `visudo` is a syntax checker/editor for sudo policy, not part of the changes in this lab.

Use these literal example names **only after verifying they do not exist**. If any collision or lookup uncertainty occurs, stop; have the mentor approve a new coherent set and re-review every command. Do not reuse an existing user or group. Account lookup via `getent` may use NSS rather than only local files; the lab requires a local account-only isolated guest. A missing result under a broken NSS configuration is not reliable proof of absence. Confirm lookup service health first with a known guest account. Never proceed if the guest identity or baseline cannot be confirmed.

| Role | Username | Primary group (new private group) | Supplementary group initially |
|---|---|---|---|
| Owner | `lab52owner` | `lab52owner` | `lab52team` |
| Contributor | `lab52writer` | `lab52writer` | `lab52team` |
| Reader | `lab52reader` | `lab52reader` | None |
| Outsider | `lab52outside` | `lab52outside` | None |

Check all four names separately with `getent passwd NAME` and `getent group NAME`, then `getent group lab52team`. Record status and whether a record was returned. On conventional getent, status 2 means a supplied key was not found; any other failure needs investigation. Verify `command -v` for the tools listed in §2, local Bash and nologin paths (`/bin/bash`, `/usr/sbin/nologin` for this GNU/Linux example), and `/nonexistent` is absent. `findmnt --target /var/tmp -no TARGET,FSTYPE` helps identify backing filesystem; local ACL support must be verified with a dedicated fixture later. Check that the approved root parent `/var/tmp` is not a remote mount or automount. Do not read arbitrary credential records.

### 4.2 Create one shared group and four test identities

Execute one command at a time, reviewing status and actual NSS identity after each. Options below use shadow-utils; consult the installed manual for deviations. `-M` suppresses home creation, `-U` creates a private same-name primary group, `-d` records a nonexistent home, `-s` chooses a non-login shell, `-G` supplies the shared group for the two members. No password is supplied. These accounts are for explicit supervised test execution only; no real interactive logins or SSH keys. `passwd -S` reports password status without revealing its hash; verify locked state using installed command semantics. If account defaults, hooks, PAM or access policy would grant unexpected privileges or create resources outside approved scope, stop and revert.

```text
sudo groupadd lab52team
getent group lab52team
sudo useradd -M -U -d /nonexistent -s /usr/sbin/nologin -G lab52team lab52owner
sudo useradd -M -U -d /nonexistent -s /usr/sbin/nologin -G lab52team lab52writer
sudo useradd -M -U -d /nonexistent -s /usr/sbin/nologin lab52reader
sudo useradd -M -U -d /nonexistent -s /usr/sbin/nologin lab52outside
```

For each newly created account, run `getent passwd NAME`, `id NAME`, `groups NAME`, `sudo passwd -S NAME` and `getent group NAME` individually. Confirm expected numeric UID/GID are distinct, nonzero and not aliases of existing accounts. Record only test-user fields needed: username, UID alias, primary GID alias, expected supplementary group alias, non-login shell, locked-status indicator. For each use `sudo runuser -u NAME -- id` and `sudo runuser -u NAME -- id -G` to confirm actual process credentials match the intended membership. `id NAME` consults account databases; `id` inside the test context reports actual credentials. `runuser` is invoked by the authorized administrator and executes a selected command as a test identity; it does not grant the identity permission to use sudo. Never use root as the test subject. Verify there are no unexpected capabilities (e.g. inspect the test process's `CapEff` using `awk '/^CapEff:/ {print}' /proc/self/status` under that test identity (reports the inspecting process), expect all zero for this ordinary fixture). No escalation, no shell installed for login, no user-owned scripts executed as root.

## 5. Guided activity C — create a shared workspace and baseline access (V)

### 5.1 Workspace contract and path guards

The administrator creates a single uniquely named root-owned scratch directory. Every phase must recheck its exact path, root ownership and device/inode pair against the recorded baseline, plus absence of symlinks or unexpected mounts/entries. Paths in commands below use `$W` defined in the administrator shell. Do not set `W` to an existing directory or interpolate untrusted values. Use a new dedicated administrator shell with approved environment; keep the administrative console open. Verify the returned path matches `/var/tmp/linux-acl02.XXXXXXXX` (eight generated alphanumeric characters), that it is a real directory under the approved parent, not a symlink, and initial mode is 0700. Record `stat -c '%d:%i %a %u:%g %n' -- "$W"`. If any guard fails stop and revert; do not chmod a questionable path.

```text
W=$(sudo mktemp -d /var/tmp/linux-acl02.XXXXXXXX)
# Inspect status immediately; do not continue if empty or nonzero.
sudo stat -c '%d:%i %a %u:%g %n' -- "$W"
sudo getfacl -p -- "$W"
```

Expected root owner and private mode. No default ACL expected in the approved fresh root. If unexpected inherited ACL appears, stop for instructor review; do not remove unrelated policy. Check the parent chain via `namei -l "$W"` and `findmnt --target "$W" -no TARGET,FSTYPE` (only local approved mount). In this layout the outer root is **not** writable by any test identity. Grant just search permission through named group and reader entries, no directory listing or mutation. `setfacl` may fail on unsupported filesystems: stop, retain baseline and mark ACL gate pending. Never proceed as if chmod alone supplied the intended named entries.

```text
sudo setfacl -m g:lab52team:--x,u:lab52reader:--x,m::--x -- "$W"
sudo mkdir -- "$W/shared" "$W/drop"
sudo chown lab52owner:lab52team -- "$W/shared"
sudo chgrp lab52team -- "$W/drop"
sudo chmod 2770 -- "$W/shared"
sudo chmod 3770 -- "$W/drop"
sudo setfacl -m u:lab52reader:r-x,m::rwx -- "$W/shared"
sudo getfacl -p -- "$W" "$W/shared" "$W/drop"
sudo stat -c '%a %U %G %n' -- "$W" "$W/shared" "$W/drop"
```

Outer directory base group and other entries should remain `---`; `group:lab52team:--x`, `user:lab52reader:--x`, mask `--x`. Its displayed mode is generally 0710 with an extended ACL, where the group bits represent the mask, not the root group's actual permission. The shared directory is owned by the owner, group team, mode 2770 plus named reader ACL; drop is root:team mode 3770 with no named reader ACL. `chown` and `chgrp` occur before setting special modes, since ownership changes can affect special bits. Verify actual state after each operation, not merely final success. Do not make the outer path world-searchable to solve a missing ACL.

The intended structure is:

```text
W/                root-owned; team + named reader search only
├── shared/       owner:team; setgid; team rwx; named reader r-x
│   ├── records.csv      owner:team; rw for owner/team; named reader r--
│   ├── mask.txt         separate controlled ACL-mask experiment
│   └── inherited.txt   created later under default ACL
└── drop/         root:team; setgid + sticky; team rwx; outsider denied
    ├── owner.txt         temporary sticky-bit test file
    └── writer.txt        temporary sticky-bit test file
```

The parent allows traversal by explicit subjects but not listing. The shared directory allows group members to create/unlink entries; file ACLs alone do not prevent a contributor with directory write+search from deleting another member's file. The lab intentionally grants collaborative mutation rights to contributors; the later project will analyze stricter deletion and publication requirements. The sticky drop has a different contract. Neither special bit is a confidentiality mechanism.

### 5.2 Create known synthetic files as the owner

All commands inside `runuser` must use trusted programs with exact positional paths. The administrator passes the path as an argument instead of interpolating it into shell code. Shell redirection must happen inside the target identity, not the administrator shell. For example:

```text
sudo runuser -u lab52owner -- /bin/bash --noprofile --norc -c 'umask 007; set -o noclobber; printf "id,value\n1,10\n" > "$1"' _ "$W/shared/records.csv"
sudo runuser -u lab52owner -- /bin/bash --noprofile --norc -c 'umask 007; set -o noclobber; printf "alpha\n" > "$1"' _ "$W/shared/mask.txt"
sudo stat -c '%a %U %G %s %n' -- "$W/shared/records.csv" "$W/shared/mask.txt"
sudo runuser -u lab52owner -- chmod 0660 -- "$W/shared/records.csv" "$W/shared/mask.txt"
sudo runuser -u lab52owner -- setfacl -m u:lab52reader:r--,m::rw- -- "$W/shared/records.csv"
sudo getfacl -p -- "$W/shared/records.csv" "$W/shared/mask.txt"
```

Use the approved absolute executable paths from the guest if the mentor requires them; never use an executable in a user-writable search path for privileged administration. First verify both filenames absent inside the freshly created workspace; if any exists stop. `noclobber` avoids overwriting existing regular files. After creation, verify each regular file is not a symlink, link count 1, correct owner/group and expected mode. Records are 14 bytes (`id,value` = 8 characters + newline; `1,10` = 4 + newline = 14 total). Mask file is 6 bytes. Expected group is `lab52team` even though owner's primary group is different: this is setgid inheritance. No default ACL yet on `shared`, so ordinary `umask 007` permits 0660 files from requested 0666. Capture reference digests using approved owner execution of `sha256sum` and retain the literal expected data independently in notes. For the first file, `cmp` against a separately constructed expected byte stream in an approved test context can verify contents; do not compare only two mutable copies made after the same error.

## 6. Guided activity D — actual access matrix (V)

### 6.1 Predict first, then execute under each identity

The baseline contract below is for `records.csv`, before the default ACL and membership changes. In this matrix W means append to the file (not delete or replace its name), R means read the file, and T means traverse `shared` from the approved root. List permission is also present on `shared` for authorized roles. Execute each of the 12 checks, capturing status immediately; use actual read/append/traversal operations, not only `test -r` or `ls`. `runuser` failures can occur before the command starts, so an expected denied operation must show the actual test identity and relevant permission failure. Do not treat a missing executable, PAM failure, bad path or unreachable VM as a verified denial.

| Role | Traverse | Read | Append | Expected reason |
|---|---|---|---|---|
| Owner | Allow | Allow | Allow | Owner ACL entry; directory owner rights |
| Contributor | Allow | Allow | Allow | Team group entry limited by mask |
| Reader | Allow | Allow | Deny | Named reader ACL; no write |
| Outsider | Deny | Deny | Deny | No parent search grant |

For each role, replace `NAME` with one of the four verified names (not the literal placeholder), and execute these examples one at a time. First `sudo runuser -u NAME -- id` and check the expected UID/GIDs; keep the exact fixed path and do not test against another file. `cd` checks actual traversal. `cat` reads the small synthetic file. The append marker is the same for each successful writer; record the order and expected content before testing. Test owner, contributor, reader, outsider in that order. A successful append adds five bytes (`2,20` plus newline). A denied append must add zero. Capture content/digest as the owner after each attempt.

```text
sudo runuser -u NAME -- /bin/bash --noprofile --norc -c 'id -u; cd -- "$1" && printf "TRAVERSED\n"' _ "$W/shared"
sudo runuser -u NAME -- /bin/bash --noprofile --norc -c 'id -u; cat -- "$1"' _ "$W/shared/records.csv"
sudo runuser -u NAME -- /bin/bash --noprofile --norc -c 'id -u; printf "2,20\n" >> "$1"' _ "$W/shared/records.csv"
```

For a given command, capture `$?` in the administrator shell immediately and record it. Verify the printed UID (nonzero) matches the selected role; if no UID was printed the test likely did not reach the operation. The read output includes the UID line; do not confuse it with dataset bytes. Confirm the two expected successful appends add 10 bytes total (14 → 19 → 24); the two denied attempts keep 24 bytes. As owner, inspect with `stat`, `cat`, `sha256sum` and compare with the independent expected four-line stream (`id,value`, `1,10`, `2,20`, `2,20`, each newline-terminated). The duplicate records are deliberate markers, not a production data model. If a denied write succeeds, stop immediately, preserve the failed-state evidence, and do not proceed to additional permission changes until the cause is known. The baseline contract must be restored from the known reference or via snapshot under supervision. Do not 'fix' a missing write by granting all users access.

### 6.2 Prove ACL mask effects on a separate file

`mask.txt` is independent of the main record contract. Give the named reader raw `rw-` but constrain the group class with `m::r--`. The owner entry remains `rw-`. The team owning group entry is `rw-` but its effective access is also `r--` while that mask is in force. The named reader does not fall back to another permission class if its matching named entry fails. Predict before running:

```text
raw named reader entry:  rw- = 110 (6)
ACL mask:                r-- = 100 (4)
bitwise AND:             r-- = 100 (4)
```

A mask is a ceiling, not an independent grant. It does not limit the owner entry or other entry. This is why the `ls -l` group bits on an extended ACL file are not sufficient to identify the owning group's raw permissions. The mask cannot add a bit absent from the entry. Use an explicit mask in the same operation to avoid relying on automatic recalculation. Run as the verified owner:

```text
sudo runuser -u lab52owner -- setfacl -m u:lab52reader:rw-,m::r-- -- "$W/shared/mask.txt"
sudo getfacl -p -- "$W/shared/mask.txt"
sudo stat -c '%a %n' -- "$W/shared/mask.txt"
```

Expected `user:lab52reader:rw-` with effective `r--`, `group::rw-` with effective `r--`, mask `r--`, owner `rw-`, other `---`; displayed numeric mode 0640. Test reader read and append, contributor read and append, and owner append using the same identity-checked command patterns as §6.1, with target **only** `mask.txt` and marker `beta\n` (five bytes). Reader/contributor append must fail; owner append must succeed (6 → 11 bytes). Verify each denied attempt leaves bytes/digest unchanged. Verify outsider still cannot traverse. To restore the intended reader-read-only/contributor-write contract use:

```text
sudo runuser -u lab52owner -- setfacl -m u:lab52reader:r--,m::rw- -- "$W/shared/mask.txt"
sudo getfacl -p -- "$W/shared/mask.txt"
```

After restoration, reader append remains denied, contributor append is allowed (11 → 16 bytes if using `beta\n` again), owner still allowed. Verify exact content and mask. Note why simply expanding the mask while leaving a raw named `rw-` entry would accidentally grant write to the reader. A `chmod g=...` on a file with an extended ACL may change the mask; don't use it as a substitute for reviewing the effective ACL. Do not remove ACLs from unrelated files.

## 7. Guided activity E — inheritance and special directory permissions (V)

### 7.1 Default ACL versus access ACL

The access ACL controls existing object access. The default ACL on a directory determines the initial ACL of newly created children, subject to the creation mode. It does not retrofit existing children. The setgid directory determines the new child's group, not its entire access policy. To test inheritance, retain the current access ACL on `shared` and configure the following default entries as its owner:

```text
sudo runuser -u lab52owner -- setfacl -m d:u::rwx,d:u:lab52reader:r-x,d:g::rwx,d:m::rwx,d:o::--- -- "$W/shared"
sudo getfacl -p -- "$W/shared"
```

The default named reader has search permission for new directories but will not automatically gain file execute permission when an ordinary file is created with a requested mode lacking execute. The requested file mode constrains the initial effective ACL. With a parent default ACL, the kernel uses that ACL and the requested creation mode rather than ordinary umask clearing. Predict the following cases using a restrictive `umask 077` in both creation commands. Make sure the paths do not exist and that the default ACL actually matches the intended entries before starting.

```text
sudo runuser -u lab52writer -- /bin/bash --noprofile --norc -c 'umask 077; set -o noclobber; printf "new\n" > "$1"' _ "$W/shared/inherited.txt"
sudo runuser -u lab52writer -- /bin/bash --noprofile --norc -c 'umask 077; mkdir -- "$1"' _ "$W/shared/inherited-dir"
sudo stat -c '%a %U %G %s %n' -- "$W/shared/inherited.txt" "$W/shared/inherited-dir"
sudo getfacl -p -- "$W/shared/inherited.txt" "$W/shared/inherited-dir"
```

| Object | Expected owner/group | Expected displayed mode | Reader effective access | Team effective access |
|---|---|---|---|---|
| `inherited.txt` | writer/team | 0660 | r-- | rw- |
| `inherited-dir` | writer/team | 2770 | r-x | rwx |

The inherited named user entry can still show raw `r-x` on the regular file, with effective `r--` because the mask was reduced by the requested file group bits. The inherited directory also has a default ACL of its own. Compare `records.csv` ACL before and after setting the parent default ACL; it must not have changed. In this example the regular file is 4 bytes (`new\n`). The reader must be able to read it, but not append. Owner and writer should be able to read and append under their respective group/owner permissions. Use a distinct marker `ok\n` for each permitted append; preserve the expected sequence, and confirm denied attempts add no bytes. Verify `cd` succeeds for the reader inside the inherited directory, but a new file creation there fails. Verify owner and writer can create a single named empty file each inside it, then remove only those two own synthetic test files (or retain for snapshot cleanup, recording names). Outsider must fail traversal/read/write. Record exact identities, statuses, diagnostics, and independent metadata plus byte comparisons. If the underlying filesystem or default ACL behavior differs, stop and inspect instead of forcing expected mode by chmod.

### 7.2 Sticky-bit test: permission to create is not permission to remove another user's name

The root-owned `drop` directory has mode 3770 (setgid + sticky + owner/group rwx, other none). It has no default ACL and no named reader grant. The team can create entries. Its owner is root, not the owner role, so neither normal member is the directory owner. Sticky behavior allows removal by the file's owner, directory owner or appropriately privileged process, subject to other restrictions. The mode does not make files unreadable by itself and does not prohibit changing file contents when a file's own permissions allow writes.

After rechecking the two test paths are absent, execute:

```text
sudo runuser -u lab52owner -- /bin/bash --noprofile --norc -c 'umask 077; set -o noclobber; printf "owner\n" > "$1"' _ "$W/drop/owner.txt"
sudo runuser -u lab52writer -- /bin/bash --noprofile --norc -c 'umask 077; set -o noclobber; printf "writer\n" > "$1"' _ "$W/drop/writer.txt"
sudo stat -c '%a %U %G %s %n' -- "$W/drop" "$W/drop/owner.txt" "$W/drop/writer.txt"
```

Expected: ordinary file modes 0600, group team, owners matching creators, directory 3770. Before attempting deletion, confirm the original file exists, owner identity, bytes (`owner\n`, six bytes), and contributor's actual group membership and ability to traverse/create in the same directory. Execute only the exact named fixture operation, no wildcard or recursive command:

```text
sudo runuser -u lab52writer -- unlink -- "$W/drop/owner.txt"
```

Expected nonzero status with a permission-related diagnostic; check independently that `owner.txt` exists and its original digest matches. The same contributor can remove their own `writer.txt`, using the exact path:

```text
sudo runuser -u lab52writer -- unlink -- "$W/drop/writer.txt"
```

Expected status zero; verify the pathname is absent and `owner.txt` is still present. Reader and outsider cannot traverse `drop`; verify using the earlier `cd` pattern. The owner can remove their own `owner.txt` only after the instructor confirms the required evidence is saved. Record absence. No temporary disabling of the sticky bit is required. Do not test deletion of another account's real data. On paper, compare mode 0770 against 3770 for the same directory: without sticky, directory write/search may permit unlink of an entry even when the file is 0600; setgid is independent of removal authorization. Also compare 4755 with 0755 on paper: the setuid bit can affect executable credentials subject to kernel restrictions. Do not create any setuid executable, script, or elevated test binary.

## 8. Guided activity F — account membership and least privilege (V)

A group database change affects future credential initialization; it does not automatically rewrite credentials of processes already running. Use only the test outsider, initially not in the shared group. This temporary grant must be approved as part of the experiment. Do not modify real groups or an existing login. The outsider must have no supplementary group entries before this experiment. Save the initial identity map and access-denial evidence. The contributor and reader's memberships remain unchanged.

1. Keep the independent admin console A open. In console B, under the administrator's supervision, launch an explicit test shell as the outsider with `sudo runuser -u lab52outside -- /bin/bash --noprofile --norc`. This is an authorized test process, not a change to its non-login shell. Confirm `id -u` is the expected nonzero UID; run `id -G` and record the group list. Pass the approved scratch path by typing its exact observed value in B; do not paste untrusted paths. Attempt `cd` into `shared`; confirm denial. Do not launch background jobs, network clients or other processes. Leave B open.
2. In console A, check the recorded account and group identity again and run `sudo usermod -aG lab52team lab52outside`. The `-a` flag preserves existing supplementary memberships; omitting it may replace them. Verify exit status, `getent group lab52team`, and `id lab52outside`. Record the new group list.
3. In the existing B shell, rerun `id -G` without using an account name. Predict the team group will still be absent and `cd` into `shared` still denied. Verify actual process state. If the credentials change unexpectedly, investigate the execution environment; do not assert the conventional prediction as an observation.
4. In A, launch a fresh explicit `runuser` command as the outsider. `sudo runuser -u lab52outside -- id -G` should now contain the team GID. Use the read-only `cat` and `cd` test patterns from §6.1; both should succeed under the new membership. No outsider append is required during this temporary grant. Explain that the group also grants write under the current directory and record contract; the grant is deliberately temporary and confined to the guest.
5. Exit console B and confirm all temporary test commands finished. Verify no unexpected processes remain for this test UID using the bounded per-user process inventory in §9. In A, after confirming the original supplementary list was empty and the only new membership was `lab52team`, run `sudo usermod -G '' lab52outside` (shadow-utils syntax for setting an empty supplementary list; confirm installed manual). This deliberately replaces only this dedicated account's supplementary group list with its known original empty list. Do not apply this form to any other account. Verify `id lab52outside` and a fresh `runuser` process `id -G`; team absent, private primary group still present. Repeat original outsider read and traversal denials. If the command is not supported, stop and revert rather than trying other administrative changes unreviewed.

Record a three-column comparison: old process credentials, account database after modification, new process credentials. Include before and after restoration. `id NAME` is not the test of an existing process's actual supplementary groups. Never assume removing membership instantly revokes active sessions or open file descriptors. In a production incident the policy owner must plan session termination, open-handle lifecycle and other identity mechanisms; none are changed here. Password status, login shell and group changes are different controls.

Least privilege in this exercise means the administrator performs only account provisioning and setup, the owner makes authorized ACL changes, the contributor updates synthetic files, the reader reads, and the outsider is denied except during the explicitly approved temporary group-membership test. Neither `sudo` nor `su` is a cure for a failed workload command. A successful test performed as root cannot substitute for the real identity result. No broad sudo rule, privileged group, password change or security control bypass is necessary.

## 9. Guided activity G — verification, rollback and cleanup (V)

### 9.1 Final policy and data checks before disposal

Return the outsider to the baseline membership and test its denial again. Verify the original `records.csv` expected 24 bytes and exact content, named reader `r--`, owning team `rw-`, mask `rw-`; owner and contributor read access remains valid. The mask experiment file should have the separately predicted final content and restored reader entry. The inherited file and directory must have the recorded owner/group and inherited ACL, and the sticky test entries must be either verified absent or explicitly recorded for snapshot disposal. Do not run further write tests on final data just to duplicate earlier evidence; use the recorded positive/negative outcomes and current metadata/byte comparison. Confirm no additional account or group was created beyond the approved set. Collect a bounded inventory only under `$W`, with mentor-confirmed device/inode, no nested mounts and no symlink following. Reconcile every entry with the creation log, including hidden and empty files. Retain relevant ACL output for the synthetic root, shared directory, drop and named fixtures. Preserve known-good and failed-state evidence separately; compare digests against a trusted reference, not a checksum recomputed from already corrupted data.

A failed test requires investigation of the smallest safe hypothesis: correct identity, reachable path, actual owning group, mode, ACL entry and mask, default ACL, filesystem support, and other enforcement layers. Stop if an authorized operation is refused for an unexplained reason or an unauthorized one succeeds. Consult [SELinux/AppArmor awareness](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) and [denial diagnosis](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) for differentiating other access-control gates; do not weaken them. A security decision is not established solely by an error string.

### 9.2 Preferred recovery: revert the guest snapshot

The snapshot is the intended cleanup path for the V phase. Before reverting, end every test process and close the test shell. Confirm no pending test commands, scheduled jobs or sessions. For each recorded test UID, inspect only that identity's processes using `ps -u NAME -o pid,stat,comm` or the installed equivalent; an empty result may have nonzero status, so verify interpretation with the local tool. If a process remains, investigate through the instructor; do not kill arbitrary processes or delete the account while active. Export only sanitized evidence through the instructor's approved mechanism (e.g. typed result notes), not host-shared data. Verify the export is readable, and that no snapshot state or credentials are inadvertently exported. Do not create new host mounts or network transfers for this step.

From the independent hypervisor console, instructor reverts the correct known-good snapshot or discards the dedicated guest and its exclusively assigned scratch disk. Do not run reboot, shutdown, snapshot or disk commands on the host from this lab. Verify guest baseline (or confirmed disposal), expected absence of all four test users and five groups using the same selected `getent` queries, absence of the recorded scratch path, and unchanged protected account/admin access. If disposal rather than restoration is chosen, verify the correct guest was disposed and that a preserved baseline guest remains unaffected; do not claim in-guest absence observations for a destroyed guest. Evidence that lives outside the snapshot must be audited separately. Compare before/after identity inventory and report any difference. A snapshot is not a general backup; its coverage must be known before relying on it.

### 9.3 Optional manual cleanup plan — only if separately approved

Do not execute this plan automatically. If the instructor explicitly chooses manual cleanup instead of reverting, retain the snapshot as fallback and use the following order:

1. End test processes, verify per-user sessions/jobs and preserve required synthetic evidence. Recheck all four UIDs, their private groups, the shared GID and exact recorded workspace identity. Confirm no unrelated users, files, jobs or resources depend on those IDs. Audit approved local roots for ownership using mentor-controlled scope, numeric IDs and no symlink following; do not scan the host or unapproved paths. Account records may have side effects such as subordinate-ID records or mail files according to installed policy. If completeness of the audit cannot be established, revert the snapshot instead. Never equate account deletion with deletion of every file owned by that numeric UID.
2. Within the confirmed workspace, remove only explicitly named test files and empty directories in leaf-to-root order after checking exact type, owner, link count and inventory. Use `unlink` or `rm -- exact-path` for known files and `rmdir -- exact-directory` for empty directories. No recursive deletion, globs, symlink traversal or forced deletion. Refuse unexpected entries or mountpoints. Record absence before account removal; if cannot guarantee safety, revert.
3. Only after process/ownership/dependency audit and instructor approval, use `sudo userdel NAME` for each of the four verified created names, individually. No `-r` or `-f`. Verify each selected passwd record is gone and check whether private groups were automatically removed under local policy. Do not delete an existing or changed account, and do not use a loop that ignores errors.
4. Verify no remaining primary or supplementary dependency on the dedicated groups, using the approved local identity inventory. Remove only verified created groups still present, using `sudo groupdel NAME` individually. Group deletion can fail when still a primary group; never force it. The four private group names and `lab52team` are the only candidates; do not delete one that has already disappeared. Verify absence, baseline access, no orphaned resources and intact recovery console. If any audit is incomplete or a command fails, stop and revert snapshot under instructor guidance.

The manual route is more complex than disposal and offers no advantage for the default teaching lab. Cleanup is an assessed outcome, not an afterthought. Record exactly which route was used and whether each check was actually performed. Do not count proposed cleanup commands as completed cleanup.

## 10. Troubleshooting and engineering reasoning

| Observation | Evidence to inspect | Safe next decision |
|---|---|---|
| New name already resolves | Selected passwd/group lookup and guest identity | Stop; never reuse or modify the existing account |
| Account creation fails or unexpectedly adds a group | Exit status, local defaults, recorded baseline, actual `id NAME` | Stop phase; consult mentor, revert if scope uncertain |
| runuser returns nonzero before UID output | PAM/command failure versus real access operation | Do not count as expected denial; check installed policy and command availability |
| Root can read while reader cannot | Actual nonroot credentials, CapEff, path permissions | Root is not a valid negative subject; test the intended ordinary identity |
| File mode looks correct but traversal fails | `namei -l` and actual ACL at each controlled directory | Identify exact gate; avoid changing all parent modes |
| `ls -l` shows group r-- after named ACL change | `getfacl` group entry and mask, effective annotation | Calculate effective permission; do not infer raw group rights from mode |
| Reader unexpectedly writes | Named entry, mask, actual identity, file type, target path | Stop immediately; preserve data and compare with contract |
| Writer denied append during mask exercise | Raw owning group rw-, mask r-- | Expected if verified; restore only reviewed intended entries after test |
| New file differs from umask prediction | Parent default ACL, requested creation mode, setgid, application behavior | Distinguish ordinary masking from ACL inheritance |
| New group visible in `id NAME` but absent in running session | `id -G` in old and fresh processes | Expected credential lifetime; compare actual session state |
| Sticky deletion test fails for wrong reason | Directory write/search, source existence, owner, sticky mode, MAC | Establish positive own-file deletion and same-directory creation evidence |
| ACL command unsupported or unavailable | Filesystem type, tool versions, setfacl error | Mark live ACL gate pending; no chmod-only substitute |
| Cleanup path or account inventory drifts | Original device/inode, recorded UID/GID, unexpected entries/processes | Refuse mutation; preserve evidence, use approved snapshot recovery |

Three important distinctions:

- A user can be allowed to write bytes but not manage permissions. A contributor who owns a new file can generally change that file's ACL/mode, so the lab's collaboration contract is an initial access policy, not an enforced immutable publication system. A production workflow may need controlled publication identities and additional enforcement. Do not promise a permanent reader-only policy merely from default ACLs.
- Directory permission checks differ from file permission checks. Read on a directory lists names, search permits lookup/traversal, and write+search can permit entry creation/removal subject to sticky and other restrictions. A path denied at an earlier component never reaches the target file's ACL.
- Linux POSIX ACLs, SELinux/AppArmor, capabilities, readonly mounts, network filesystem identity mapping and application policy can all matter. A local ACL test does not certify every other layer. Do not diagnose MAC failures by disabling enforcement.

## 11. Independent practice — do not use guided outputs as your answers

After the guided steps and cleanup, obtain fresh admission and a fresh disposable snapshot for the independent variant. Reuse the safe workflow, not the guided fixture or literal expected outputs. The following tasks are deliberately unsolved. Plan and predict each change before asking the mentor to review it. Use only synthetic data, new approved names and bounded resources. If the guest or ACL tools are unavailable, complete the paper design and normal-user exercise but leave the live mastery gate pending.

1. Design a three-file workspace contract with a new filename and an additional requirement: reader may inspect one published file but not the other private draft. Specify exact directory traversal rights and distinguish content-write from name deletion.
2. Choose two different umasks (not 0027 or 0077) and compute expected fresh file/directory modes from explicit requested modes. Test in a private directory without a default ACL; then explain one case under a default ACL without reusing the guided values.
3. Under approved test identities, create a named ACL entry with a different raw permission/mask pair. Predict both contributor and reader effects, verify an authorized operation and an actual denied operation, then restore the intended contract. Do not grant extra unrelated permissions.
4. Create one new ordinary file and one new subdirectory in a setgid/default-ACL fixture as contributor. Predict ownership, group and effective access for each. Record actual results and explain any discrepancy. Verify named reader cannot create a file where only read/search is intended.
5. Choose a different safe group-membership transition for a newly created test account. Predict account database and process membership separately; compare old and fresh processes, end sessions and restore original membership under mentor supervision.
6. Perform a controlled negative test on a synthetic file with a distinct marker, prove preservation and restore policy. Prepare the exact rollback/disposal log and demonstrate that unauthorized access remains denied after restoration.

### 11.1 Technical reasoning questions (no solutions supplied)

1. Why is username equality insufficient to establish identical numeric ownership across two machines?
2. What is the distinction between effective UID, primary GID and supplementary GIDs in ordinary file access?
3. What can go wrong if a user is added with `usermod -G` instead of `-aG`?
4. Why does changing a file's mode not change its owner? Who may change its group?
5. Why can a file with read permission still be inaccessible through a directory lacking search permission?
6. Convert symbolic permission requirements for a file and a directory of your own design to octal. Show the bitwise umask calculation.
7. Why are group bits in a file's displayed mode insufficient when an extended ACL exists?
8. Explain what happens if an ACL mask is widened while a named user's raw write bit remains set.
9. How does the parent's setgid bit affect a new file created by a user with a different primary group?
10. How can a default ACL affect a new file despite a restrictive umask, and why doesn't it change existing children?
11. Why can a contributor be prevented from unlinking another member's file in one directory but permitted in another with the same group write/search rights?
12. Why is a successful `sudo` command not evidence of application-level least privilege, and why does account removal not remove all owned files?

## 12. Required deliverables, evidence and acceptance

Maintain a private evidence sheet outside the scratch fixture using approved storage. Do not include sensitive account records, credential hashes, real service details or unredacted host identities. Use stable aliases U1–U4 and G1–G5, with a consistent mapping in your private notes. Keep exact synthetic usernames when safe. Record actual command output and statuses, not a screenshot of commands alone. Document blocked steps and evidence classes. An author's example is not your result.

| Deliverable | Minimum evidence |
|---|---|
| Admission sheet | Guest and snapshot aliases, console/recovery confirmation, explicit approval, local mount type, tools, nonroot identities |
| Identity map | Before/after selected account and group queries, numeric aliases, actual test-as-user credentials, expected membership and password lock status |
| Mode calculations | Two guided umasks, symbolic and octal conversions, mask AND calculation; actual stat comparisons |
| Workspace map | Root/shared/drop ownership, traversal contract, setgid/sticky modes, file inventory and type checks |
| ACL inspection | Access/default ACLs before and after, raw/effective entries and mask, new-object group and rights |
| Access matrix | 12 baseline traversal/read/append tests with subject, expected/actual, statuses and relevant diagnostics; additional mask, inherited and sticky tests |
| Membership comparison | Old process, account database, new process and restored membership with fresh denial evidence |
| Preservation and recovery log | Byte counts/digests, controlled negative tests, restored ACL, final contract, cleanup route, process/ownership audit or snapshot disposition, protected baseline check |
| Independent work | New approved fixture, predictions, actual results, discrepancies and defense without copying guided results |

Use this blank record for each test:

```text
Test ID:
Evidence class (D/I/S/E/P):
Environment / role / UID-GID aliases:
Approved target / initial state:
Predicted outcome and reason:
Exact command / immediate status / relevant stderr:
Actual resulting state:
Independent verification (metadata, bytes, credentials, ACL):
Mismatch and investigation:
Recovery / cleanup state:
Mentor acceptance or pending reason:
```

### 12.1 Mandatory lab acceptance gates

| Gate | Acceptance requirement |
|---|---|
| A0 — Admission | All guest safety, recovery, local filesystem and authorization prerequisites confirmed; `Labs/README.md` read |
| A1 — Normal-user rehearsal | Symbolic/octal and umask predictions match actual modes; controlled denial preserves bytes; cleanup verified |
| A2 — Account provisioning | Four distinct approved non-login test identities, one shared group, private groups, expected process credentials; no extra privilege |
| A3 — Baseline workspace | Verified path and owner/group, setgid/sticky metadata, correct parent search grants and explicit ACL entries; synthetic bytes preserved |
| A4 — Real role matrix | Owner allowed, contributor can write, reader read-only, outsider denied; all baseline operations run as actual non-root identities |
| A5 — ACL mask and inheritance | Mask-induced reader/contributor denial, owner success, restored intended rights; actual default ACL and group inheritance on new objects |
| A6 — Sticky and membership | Actual own-file removal success/other-member removal refusal, fresh/old session distinction, original membership restored |
| A7 — Least privilege and cleanup | No unapproved account, privilege, host or policy change; preserved reference; snapshot restoration/disposal or fully audited manual cleanup, independent baseline check |
| A8 — Independent mastery | New variant independently implemented with predicted/observed comparison and explanation of at least one unexpected or negative outcome; mentor verifies without relying on guided results |

All gates are required for full learner acceptance. A documented or simulated ACL matrix is useful preliminary evidence but not A4–A6 execution evidence. If the required VM or ACL tools are unavailable, mark the affected gates P and continue only within permitted normal-user or paper work. No score or completion percentage overrides a failed safety gate, a role violation, or an unverified cleanup. Do not progress to privileged workspace projects until the relevant prerequisite practical gates have been accepted.

### 12.2 Self-review and mastery defense

In your own words explain the path from a process credential through parent traversal, target ACL evaluation and the actual operation. Demonstrate how a displayed mode can reflect the mask, how the effective permissions are derived, and why newly created files may differ from umask-only predictions. Explain the security difference between a group grant and a named reader entry, and how you would design a safer shared model-output directory without making all team members administrators. The mentor should choose one unseen change to a synthetic filename, permission, ACL mask or membership and ask for a prediction before execution. Retain the evidence and correction history. Do not mark the lab complete until the actual required environment and tests are available and verified.

## 13. Engineering relevance and curriculum continuation

The same mechanisms are used in dataset ingestion, model artifact publication, build and deployment workspaces, shared GPU servers and service-account directories. Role separation reduces accidental modification and credential exposure, but real systems require organization-approved identity lifecycle, controlled publication and retention, security policy, and independent testing. The lab does not implement centralized IAM, network filesystems, privileged containers, application-level authorization or production credential management. Those belong to later topics or specializations. Reuse the identity map, effective-permission matrix and evidence format in [Project 01 — secure shared data and model workspace](../Projects/01-secure-shared-data-and-model-workspace.md), adapting the requirements rather than copying a single policy.

Next lab: [03 — disk capacity and inode diagnosis](03-disk-capacity-and-inode-diagnosis.md). Its focus is bounded resource inspection and diagnosis, not additional account administration. Review your notes and resolve outstanding permission misconceptions before moving on. Keep live-test and cleanup gates visible until the instructor can verify them.
