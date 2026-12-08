# Project 01 — Secure Shared Data and Model Workspace

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Directory:** `Projects/`  
**Scheduled file:** 60/70  
**Type:** Integrated practical project — design, implementation, verification and technical defense  
**Suggested effort:** 4–6 active hours, excluding VM setup and remediation  
**Environment:** Authorized disposable Linux VM; native Linux filesystem with working POSIX ACLs  
**Resources:** CPU only; synthetic text artifacts, no paid services or GPU

## 1. Project brief

A small ML team needs a Linux workspace in which a maintainer and contributor can collaborate on datasets, model artifacts, scripts, non-secret configuration and engineering outputs. A reviewer must read these artifacts without modifying them. An unrelated local user must not discover the workspace contents or open a known artifact path. The maintainer needs a separate private location for a mock credential. The administrator provisions the workspace but must not run ordinary project work as root.

Your task is to design, implement and independently verify this system. A directory listing is not proof of security: you must exercise actual reads, writes and traversal under distinct nonprivileged Linux identities, test inheritance, diagnose a deliberately reduced ACL mask, demonstrate revocation and recover a small synthetic artifact.

All data and identities in this project are fictional. A text file with a `.txt` extension standing in for a model is sufficient. No ML training, executable model loading, actual credentials, customer data or production system is needed.

### 1.1 Learning outcomes

After successful completion, you should be able to:

- Translate engineering requirements into an explicit allow/deny matrix and directory architecture.
- Provision dedicated identities and supplementary groups in an approved disposable guest.
- Explain UID, GID, path traversal, owner/group/other permissions, setgid, umask and access/default ACLs as a combined mechanism.
- Establish shared write access, read-only review access and private credential storage; verify effective permissions using actual operations.
- Diagnose ACL mask restrictions, missing traversal and stale process group membership without broadening permissions indiscriminately.
- Produce a reproducible synthetic fixture, independently check contents and permissions, and document changes, revocation, recovery and cleanup.
- Explain what the workspace does and does not protect, including mutable shared artifacts, privileged administrators, existing file descriptors and backup failure domains.

## 2. Curriculum connections and entry gate

This project integrates earlier learning; it is not a second course on individual commands.

| Upstream reference | Reuse in this project |
|---|---|
| `01-Computer & Digital Foundation/` | Filesystems, binary/octal permissions, process identity, virtualization and reliability |
| `00-Stage-1-Overview/` | Safe-command execution, lab admission, local reference and mastery requirements |
| `01-Linux-Fundamentals-and-Command-Line/` | Bash, quoting, redirection, exit statuses, safe scripts |
| SC01, lessons 01–03, 11–12 | Hierarchy, metadata, path resolution and bounded file inventory |
| SC02, lessons 04–10 | Accounts, groups, permissions, setgid, ACL, least privilege |
| SC03, lessons 13–18 | Capacity, inodes, mount identity and durability limits |
| SC04, lessons 19–23 | Checksums and content comparison |
| SC09, lessons 37, 41, 42, 49 | Local secret hygiene and MAC denial diagnosis |
| SC10, lessons 38–39 | Backup and restore planning |
| `Labs/01-filesystem-map-and-inode-inspection.md` | Path and inode inspection |
| `Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md` | Real identity and ACL verification |
| `Labs/03-disk-capacity-and-inode-diagnosis.md` | Storage baseline |
| `Labs/04-archive-checksum-and-restore-verification.md`, `Labs/08-backup-and-restore-drill-in-sandbox.md` | Trusted manifests and restoration evidence |

Use the already approved lab evidence as prerequisite evidence, not as proof that this new workspace works. Before implementation, consult `README.md` and `project-acceptance-criteria.md` in `Projects/` when available. Until those later scheduled files are available, use the roadmap rubric and the mandatory gates in section 12 below.

**Entry diagnostic:** explain why directory `x` differs from file `x`, compute `0666 & ~0027` (within the low nine permission bits), identify a named ACL's effective mask, explain why a root read is not a valid reviewer test, and demonstrate a prior private fixture with a checksum. Revisit the named lessons if you cannot explain the results.

**Downstream use:** the local service operations project reuses least-privilege access and log ownership; the dataset recovery project deepens generation selection and restore evidence. Later data engineering, MLOps, AI infrastructure and backend engineering reuse these principles for data/model access and reproducibility. Do not replace this project with cloud IAM, NFS, containers, model registries or enterprise identity infrastructure.

## 3. Safety, admission and change plan

The command blocks are instructions for your guest, not commands to execute on your workstation. `R` denotes bounded inspection, `F` private fixture work and `V` authorized guest administrative changes. No high-impact storage, boot, kernel or MAC policy changes are required.

### 3.1 Mandatory preconditions

- Use a supported Ubuntu LTS disposable VM (or an explicitly verified equivalent) with local console access and no host shares, physical device passthrough, network exports or production credentials.
- Use an existing authorized administrator with `sudo`. Keep the administrator console available; do not change sudoers, existing account settings, SSH configuration, MAC profiles or system-wide permission defaults.
- Record guest identity, release, kernel, filesystem, relevant tool versions, snapshot ID, backup/evidence destination, expected changes and rollback decision. Confirm the snapshot covers relevant guest storage and confirm host free space separately. Export only sanitized evidence to an approved location; do not enable a host share.
- Confirm no other workload uses the guest. Restrict the lab to four test identities, two new groups, one new workspace and tiny files (target under 1 MiB of payload and evidence per run; no storage stress).
- Do not install packages on your host. If `acl` is unavailable, consult the official distribution package catalog and Lab 05, review and approve the specific package transaction inside the guest, then verify `getfacl` and `setfacl`. If this cannot be done, use simulation and keep the live ACL gate pending.
- Do not use real secrets, `chmod 777`, blanket recursive chmod/chown, `sudo -i`, unsafe deletion, or disabling SELinux/AppArmor. Never execute scripts supplied by another writer as a privileged user.

**Stop:** if the guest, mount, identity, existing paths, ACL capability, policy, authorization, space, backup or rollback is uncertain; if any unexpected command status, identity, access result or filesystem object occurs; or if the operation would touch unrelated state. Preserve evidence and investigate. Do not continue through a failed setup step.

### 3.2 Preflight (R)

Use a dedicated **non-root administrator Bash shell** in the admitted VM. The following names are intentionally fixed for reproducibility. If a name already exists, stop and use a fresh guest, not the existing identity.

```bash
id
cat /etc/os-release
uname -r
bash --version
command -v sudo useradd groupadd usermod getent id stat \
    getfacl setfacl findmnt df du sha256sum namei
findmnt --target /srv
df -h -- /srv
df -i -- /srv
namei -l /srv
```

Check every tool individually if needed (`command -v` with multiple names does not establish that all were found). Read installed manuals (`man 5 acl`, `man 1 setfacl`, `man 8 useradd`, `man 8 usermod`, `man 8 sudo`, `man 1 chmod`, `man 1 sha256sum` where available; the sudo manual may be in section 8). Confirm `/srv` is a real directory on approved local storage, accessible for traversal to the planned test identities, not an external mount or symlink. Do not fix an unsuitable parent by loosening its permissions.

```bash
test "$(id -u)" -ne 0 || exit 1
for u in wsowner wscontrib wsreview wsoutside; do
    getent passwd "$u"
    rc=$?
    printf '%s lookup status=%s\n' "$u" "$rc"
done
for g in wswriters wsbase; do
    getent group "$g"
    rc=$?
    printf '%s lookup status=%s\n' "$g" "$rc"
done
sudo ls -ld -- /srv/linux-ws-project01
```

Expected: each `getent` named lookup reports no entry (normally status 2 on glibc); the workspace path is absent. Confirm NSS is functioning and the final `ls` fails because the path does not exist, not because access failed. Also check for dangling symlinks. Check that the planned home paths `/home/wsowner`, `/home/wscontrib`, `/home/wsreview` and `/home/wsoutside` do not exist, and review the local `useradd -D` base-directory setting. Do not proceed if any object exists or if any account would point at an existing home.

Create a new private evidence directory in the administrator's verified Linux-native home (not a shared folder):

```bash
umask 077
EVID="$(mktemp -d -- "$HOME/ws-project01-evidence.XXXXXXXX")" || exit 1
printf '%s\n' "$EVID"
stat -c '%a %U %G %n' -- "$EVID"
```

Expected mode `700`; confirm no unexpected ACL grants. All admin evidence files stay outside the mutable team workspace. Keep this shell and its `EVID` variable for the run. The directory is private by policy, not protected from root.

## 4. Architecture and authorization contract

### 4.1 Workspace design

```text
/srv/linux-ws-project01/          root:wswriters; access ACL for reviewer
├── datasets/                    wsowner:wswriters; setgid + default ACL
├── models/                      same shared policy
├── scripts/                     same shared policy (text only)
├── config/                      same shared policy (non-secret only)
├── logs/                        same shared policy (collaboration outputs)
├── outputs/                     same shared policy
└── private/                     wsowner:wsbase; 0700; no extended/default ACL
    └── mock-credential.txt      wsowner:wsbase; 0600
```

Evidence and recovery copy: separate private administrator directory in the guest's Linux home. The two paths are logically separate; if on one virtual disk, they do not provide physical disaster protection.

### 4.2 Identities

| Account | Primary group | Supplementary lab group | Responsibility |
|---|---|---|---|
| `wsowner` | `wsbase` | `wswriters` | Maintainer; owns workspace subdirectories and private configuration |
| `wscontrib` | `wsbase` | `wswriters` | Creates and updates shared artifacts |
| `wsreview` | `wsbase` | None | Named read-only ACL |
| `wsoutside` | `wsbase` | None | Unauthorized test user |

The top-level directory is root-owned to keep ordinary writers from replacing the project's role boundary. `wsbase` grants no shared or private rights by itself. No lab user is a privileged administrator. These are local test accounts with locked passwords and no created homes; execute short test processes through an already authorized administrator, not by granting them sudo or enabling login. A password lock alone is not a general login-disable guarantee; no external access or other authentication path is admitted.

### 4.3 Intended access matrix

A = allowed; D = denied. The matrix applies to the initial, verified fixture and ordinary processes without special capabilities.

| Operation | Maintainer | Contributor | Reviewer | Outsider |
|---|---|---|---|---|
| List workspace root | A | A | A | D |
| Read shared dataset/model/script/config/log/output | A | A | A | D |
| Create own regular file in each shared directory | A | A | D | D |
| Append to other writer's fixture file | A | A | D | D |
| Create/remove own temporary directory entry in shared directory | A | A | D | D |
| Create entry directly in workspace root | D | D | D | D |
| Read mock credential at known path | A | D | D | D |
| Create file in private directory | A | D | D | D |

**Important boundaries:** writers can rename or delete each other's entries inside writable shared directories and can alter files they own, including their ACLs. The maintainer can change ACLs on directories they own. This design assumes cooperative writers, not adversarial tenant isolation or immutable access enforcement. The reviewer can read and copy permitted data. Logs are ordinary mutable engineering outputs, not tamper-proof audit logs. Root and privileged capabilities are outside the denial matrix. The existence of the workspace directory name may be visible from `/srv`; its contents are not.

### 4.4 How permissions combine

For normal local DAC, the kernel resolves each component of a pathname, requiring search (`x`) access on each ancestor. It checks the relevant process credentials against the target's owner, named user ACL, matching group entries or other class. Named user and group-class access is limited by the ACL mask; owner and other entries are not limited by that mask. MAC and filesystem state can impose further restrictions.

| Object | Planned mode / ACL |
|---|---|
| Workspace root | `0750`, owning group `r-x`, reviewer named `r-x`, mask `r-x`, other `---`; no default ACL |
| Shared directories | `2770`, owner/group `rwx`, reviewer `r-x`, mask `rwx`, other `---`; matching default ACL |
| Ordinary newly created shared regular file | `0660` with named reviewer effective `r--` when requested creation mode is `0666` |
| New shared subdirectory | `2770` with reviewer `r-x` and inherited default ACL when requested mode is `0777` |
| Private directory | `0700`, no extended or default ACL |
| Mock credential | `0600`, no extended ACL |

Worked reasoning:

1. `r=4`, `w=2`, `x=1`; owner and group each have `7`, other has `0`. The leading `2` in `2770` sets the directory setgid bit. On a suitable Linux filesystem, new entries inherit its group, and new subdirectories also inherit setgid.
2. Without a default ACL, a typical regular-file request of `0666` with umask `0027` yields `0640`; `0777` yields `0750`. This is bitwise masking, not ordinary subtraction.
3. In a directory with the planned default ACL, the inherited access ACL is restricted by the creation mode rather than applying umask in the usual way. `0666` removes execute from the effective group class, so a reviewer entry of `r-x` becomes effectively `r--`. The group mode bits displayed by `stat` represent the ACL mask when an extended ACL exists.
4. A program explicitly requesting `0600` can create a file with no effective reviewer or group access despite the default ACL. A file moved in from elsewhere may retain existing ownership/mode/ACL. Inheritance is not a continuous policy enforcement engine.

Write down these predictions before running commands.

## 5. Implement in small checkpoints

All commands in this section that change accounts or the shared tree are **V**. Run in the admitted guest only. Check each command's status immediately; stop on unexpected failure, inspect before continuing, and record changes. Do not paste the whole document as one script.

### 5.1 Provision test identities

```bash
sudo groupadd wsbase
sudo groupadd wswriters
sudo useradd -M -N -g wsbase -G wswriters -d /home/wsowner -s /bin/bash wsowner
sudo useradd -M -N -g wsbase -G wswriters -d /home/wscontrib -s /bin/bash wscontrib
sudo useradd -M -N -g wsbase -d /home/wsreview -s /bin/bash wsreview
sudo useradd -M -N -g wsbase -d /home/wsoutside -s /bin/bash wsoutside
```

`-d` specifies the intended nonexistent home path; `-M` prevents home creation, `-N` prevents a same-name private group, `-g` selects the primary group and `-G` specifies supplementary groups. Verify your installed shadow-utils version and defaults first.

```bash
for u in wsowner wscontrib wsreview wsoutside; do
    sudo -u "$u" -- id
    sudo -u "$u" -- id -u
    sudo -u "$u" -- id -Gn
    sudo -l -U "$u"
done
```

Run from an authorized administrator console; `sudo -l -U` requires applicable administrative authorization and may report that a user cannot run sudo. Check each runtime UID is nonzero, the groups exactly match the intended lab policy (no administrative groups), and the sudo policy grants no admin capability. Do not change global sudo policy to fix a mismatch. Where policy permits, inspect `CapEff` through `/proc/self/status` in a short process under each test identity; expect zero effective capabilities. Stop if a test account has unexpected privileges. Use fresh `sudo -u` processes without `-P`/preserve-groups and validate actual groups rather than assuming account databases match process credentials.

### 5.2 Create root and subdirectories

The administrator creates the boundary. Shared data objects will be created by the ordinary identities.

```bash
sudo mkdir -m 0700 -- /srv/linux-ws-project01
sudo chown root:wswriters -- /srv/linux-ws-project01
sudo setfacl -b -- /srv/linux-ws-project01
sudo setfacl -k -- /srv/linux-ws-project01
sudo chmod 00750 -- /srv/linux-ws-project01
sudo setfacl -m u:wsreview:r-x,m::r-x -- /srv/linux-ws-project01
```

`-b` removes extended access entries, `-k` removes a default ACL on a directory. Apply only to this newly created directory, not its parent. Verify that no unexpected inherited special bit or ACL remains. If `/srv` has default ACLs, inspect before any creation; the new root is created with mode 0700 before being normalized. Stop if its initial access is not private.

Create one directory at a time; check every result before the next iteration. The loop uses a fixed allowlist, not untrusted filenames.

```bash
for d in datasets models scripts config logs outputs; do
    p="/srv/linux-ws-project01/$d"
    sudo mkdir -m 0700 -- "$p" || break
    sudo chown wsowner:wswriters -- "$p" || break
    sudo setfacl -b -- "$p" || break
    sudo setfacl -k -- "$p" || break
    sudo chmod 2770 -- "$p" || break
    sudo setfacl -m u:wsreview:r-x,m::rwx -- "$p" || break
    sudo setfacl -m d:u::rwx,d:u:wsreview:r-x,d:g::rwx,d:m::rwx,d:o::--- -- "$p" || break
    sudo getfacl -p -- "$p" || break
done
```

A `break` is a stop signal, not a completed setup; manually verify all six named directories, exact ACL entries and setgid bits before proceeding. Do not rerun on a partial tree: investigate or reset to the approved clean snapshot.

```bash
sudo mkdir -m 0700 -- /srv/linux-ws-project01/private
sudo chown wsowner:wsbase -- /srv/linux-ws-project01/private
sudo setfacl -b -- /srv/linux-ws-project01/private
sudo setfacl -k -- /srv/linux-ws-project01/private
sudo chmod 00700 -- /srv/linux-ws-project01/private
sudo getfacl -p -- /srv/linux-ws-project01/private
sudo stat -c '%a %U %G %F %n' -- /srv/linux-ws-project01
sudo stat -c '%a %U %G %F %n' -- /srv/linux-ws-project01/{datasets,models,scripts,config,logs,outputs,private}
sudo getfacl -p -- /srv/linux-ws-project01 /srv/linux-ws-project01/{datasets,models,scripts,config,logs,outputs,private}
```

The extra leading zero in GNU `chmod 00700` explicitly clears special directory bits. Inspect modes and ACLs rather than assuming numeric mode alone removed every special bit. Root must be `750`, the shared directories `2770`, private `700`. The root must have no default ACL. Private must have only owner/group/other access entries and no default ACL. Capture a baseline using `getfacl -p` and `stat`, saving it privately outside the shared tree.

If ACL calls fail or return unsupported/partial behavior, stop. A DAC-only comparison (owner/group writable, outsider denied) can be documented as a simulation or restricted alternative; it cannot pass the named-reviewer or ACL-inheritance requirement. Do not use `o+r` as a workaround.

### 5.3 Create synthetic artifacts as the intended identities

`sudo -u USER -- bash -c '...'` makes the target shell perform redirection. Redirecting outside the quoted command would instead use your administrator shell's identity. Use absolute paths in child commands, no real credential values and no execution of collaborative scripts.

Run the following independently, checking each return status. `set -C` enables Bash noclobber for the simple new regular files in this controlled empty tree.

```bash
sudo -u wsowner -- bash -c '
    set -C
    umask 077
    printf "id,value\n1,10\n2,20\n" > /srv/linux-ws-project01/datasets/sample.csv
'
sudo -u wscontrib -- bash -c '
    set -C
    umask 077
    printf "synthetic-model-v1\n" > /srv/linux-ws-project01/models/model.txt
'
sudo -u wsowner -- bash -c '
    set -C
    umask 077
    printf "# synthetic script placeholder; do not execute\n" > /srv/linux-ws-project01/scripts/prepare.txt &&
    printf "batch_size=2\n" > /srv/linux-ws-project01/config/settings.conf
'
sudo -u wscontrib -- bash -c '
    set -C
    umask 077
    printf "synthetic job completed\n" > /srv/linux-ws-project01/logs/job.log &&
    printf "rows=2\n" > /srv/linux-ws-project01/outputs/result.txt
'
sudo -u wsowner -- bash -c '
    set -C
    umask 077
    printf "MOCK_ONLY_NOT_A_SECRET\n" > /srv/linux-ws-project01/private/mock-credential.txt
'
```

Inspect all six shared artifacts as the maintainer and the mock credential's metadata as its owner. Do not print private file content in evidence.

```bash
sudo -u wsowner -- stat -c '%a %U %G %F %n' -- \
    /srv/linux-ws-project01/{datasets/sample.csv,models/model.txt,scripts/prepare.txt,config/settings.conf,logs/job.log,outputs/result.txt,private/mock-credential.txt}
sudo -u wsowner -- getfacl -p -- /srv/linux-ws-project01/datasets/sample.csv
sudo -u wsowner -- getfacl -p -- /srv/linux-ws-project01/models/model.txt
sudo -u wsowner -- getfacl -p -- /srv/linux-ws-project01/private/mock-credential.txt
```

Expected: shared group `wswriters`, owners as specified, modes `660`; private credential `wsowner:wsbase`, mode `600`. For a typical shared file the conceptual ACL is:

```text
user::rw-
user:wsreview:r-x           # effective:r--
group::rwx                 # effective:rw-
mask::rw-
other::---
```

This is illustrative, not a captured terminal result. Check all shared files, not just the sample. The default ACL explains why the shared files can have mode `660` despite the creator's `umask 077`. The private path lacks a default ACL, so `077` produces `600` from `666`.

### 5.4 Verify nested inheritance

```bash
sudo -u wscontrib -- bash -c '
    set -C
    umask 077
    mkdir -- /srv/linux-ws-project01/models/trial &&
    printf "trial model\n" > /srv/linux-ws-project01/models/trial/checkpoint.txt
'
sudo -u wsowner -- stat -c '%a %U %G %n' -- \
    /srv/linux-ws-project01/models/trial \
    /srv/linux-ws-project01/models/trial/checkpoint.txt
sudo -u wsowner -- getfacl -p -- \
    /srv/linux-ws-project01/models/trial \
    /srv/linux-ws-project01/models/trial/checkpoint.txt
```

Expected: directory `2770`, file `660`, both group `wswriters` and owner `wscontrib`; reviewer access and default ACL propagated where applicable. Verify the reviewer can actually read the nested file and cannot create a file in that directory. Verify outsider denial. Metadata alone is not the oracle.

## 6. Test the authorization contract

### 6.1 Test method

Before each test record expected operation, identity, exact target, precondition and expected result. Use actual commands, not only `test -r`, `test -w`, ACL output or a root check. The administrator invokes the child but the child executes nonprivileged. Capture exit status immediately; for expected denials, confirm the identity invocation worked, the target exists, the intended parent is reachable by the authorized control identity and the diagnostic indicates access denial rather than a typo or missing binary.

Examples:

```bash
sudo -u wsreview -- id
sudo -u wsreview -- cat -- /srv/linux-ws-project01/datasets/sample.csv
rc=$?
printf 'reviewer read status=%s\n' "$rc"

sudo -u wsoutside -- id
sudo -u wsoutside -- cat -- /srv/linux-ws-project01/datasets/sample.csv
rc=$?
printf 'outsider read status=%s\n' "$rc"
```

The authorized read should return the exact synthetic content and status 0; the outsider read should fail with permission denied and nonzero status. Do not treat arbitrary nonzero statuses as a security pass. Keep the diagnostic but sanitize unnecessary host information.

### 6.2 Reproducible read and create matrix

The following is a small Bash test harness, run in the dedicated admin shell after setup. It enumerates only fixed synthetic paths; it does not change accounts, recurse, or execute untrusted scripts. Review before use. It stops at the first mismatch. For negative operations, error text is captured in English using `LC_ALL=C` inside the target process. Independently check the identity, existing targets, and diagnostics for each negative result. Save output using a private evidence file or copy the sanitized terminal record.

```bash
(
    set -u
    ROOT=/srv/linux-ws-project01
    expect() {
        local expected="$1" who="$2" rc result
        shift 2
        result=$(sudo -u "$who" -- env LC_ALL=C "$@" 2>&1)
        rc=$?
        printf 'user=%s expected=%s rc=%s\n%s\n' \
            "$who" "$expected" "$rc" "$result"
        if [ "$expected" = allow ]; then
            [ "$rc" -eq 0 ]
        else
            [ "$rc" -ne 0 ] && [[ "$result" == *"Permission denied"* ]] &&
                [[ "$result" != *"sudo:"* ]]
        fi
    }

    for who in wsowner wscontrib wsreview wsoutside; do
        sudo -u "$who" -- id || exit 1
        if [ "$who" = wsoutside ]; then read_result=deny
        else read_result=allow; fi
        if [[ "$who" == wsowner || "$who" == wscontrib ]]; then
            write_result=allow
        else write_result=deny; fi

        expect "$read_result" "$who" ls -1 -- "$ROOT" || exit 1
        for f in datasets/sample.csv models/model.txt scripts/prepare.txt \
                 config/settings.conf logs/job.log outputs/result.txt; do
            expect "$read_result" "$who" cat -- "$ROOT/$f" || exit 1
        done

        for d in datasets models scripts config logs outputs; do
            # New, unique temporary file. An unexpected allow is a failure.
            probe="$ROOT/$d/probe-$who.txt"
            expect "$write_result" "$who" bash -c \
                'set -C; printf "probe\n" > "$1"' bash "$probe" || exit 1
            if [ "$write_result" = allow ]; then
                expect allow "$who" cat -- "$probe" || exit 1
                expect allow "$who" rm -- "$probe" || exit 1
            else
                sudo test ! -e "$probe" && sudo test ! -L "$probe" || exit 1
            fi
        done

        probe="$ROOT/root-probe-$who.txt"
        expect deny "$who" bash -c \
            'set -C; printf "probe\n" > "$1"' bash "$probe" || exit 1
        sudo test ! -e "$probe" && sudo test ! -L "$probe" || exit 1

        if [ "$who" = wsowner ]; then private_result=allow
        else private_result=deny; fi
        # Read the mock file to /dev/null; never print credential content.
        expect "$private_result" "$who" bash -c \
            'cat -- "$1" >/dev/null' bash "$ROOT/private/mock-credential.txt" || exit 1
        probe="$ROOT/private/probe-$who.txt"
        expect "$private_result" "$who" bash -c \
            'set -C; printf "probe\n" > "$1"' bash "$probe" || exit 1
        if [ "$private_result" = allow ]; then
            expect allow "$who" rm -- "$probe" || exit 1
        else
            sudo test ! -e "$probe" && sudo test ! -L "$probe" || exit 1
        fi
    done
    printf 'Read/create matrix completed; review actual evidence.\n'
)
matrix_rc=$?
printf 'matrix status=%s\n' "$matrix_rc"
```

Before running, confirm probe names do not exist anywhere in these fixed directories (including dangling symlinks) and all test processes are short-lived. If a mismatch leaves a probe, record it; do not delete evidence blindly. `rm` is used only for an exact new probe just successfully created by that same identity. No recursive removal. The harness is not a security scanner: an unexpected denial must be investigated even if the shell printed an expected-looking string.

Verify all authorized `cat` outputs against the known fixture text; status 0 alone is not sufficient. Confirm all six probe files for each authorized writer were created and removed, and every unauthorized probe remains absent. Keep the earlier `id` outputs as evidence, and record actual counts rather than merely stating that all tests passed.

### 6.3 Cross-writer modification, delete policy and nested traversal

Use a separate throwaway file instead of modifying a canonical dataset or model.

```bash
sudo -u wscontrib -- bash -c 'set -C; printf "contrib\n" > /srv/linux-ws-project01/models/write-probe.txt'
sudo -u wsowner -- bash -c 'printf "owner\n" >> /srv/linux-ws-project01/models/write-probe.txt'
sudo -u wscontrib -- cat -- /srv/linux-ws-project01/models/write-probe.txt
```

Repeat with an owner-created `datasets/write-probe.txt`, appended by the contributor. For each of these two existing files, attempt a nonempty append as reviewer and outsider, using the same `sudo -u ... bash -c 'printf ... >> "$1"' bash PATH` pattern. Expect permission denied and nonzero status; verify the file still contains exactly its two authorized lines using `cat` as the owner. Attempt to remove the contributor-created throwaway file as reviewer and outsider (`rm -f --` on that exact known-existing throwaway fixture only; `-f` prevents an interactive prompt, so verify existence before and after); both must fail. Verify it still exists and contents remain unchanged. Demonstrate directory-entry authority by removing that file as the maintainer; then remove the owner-created throwaway as the contributor. Both writers have writable parent directories, so both operations should succeed. Record why this is acceptable for collaborative scratch space but not immutable model releases.

For nested `models/trial/checkpoint.txt`, actually read as each identity and attempt a new `trial/probe-USER.txt` as each identity. Use the same expected read/create policy, verify actual content and absence of denied probes; delete only successful temporary probes. These tests cover inheritance across multiple ancestors.

## 7. Controlled troubleshooting: mask restriction and recovery

Work only on `models/mask-probe.txt`, created by the contributor with default ACLs.

```bash
sudo -u wscontrib -- bash -c 'set -C; printf "mask baseline\n" > /srv/linux-ws-project01/models/mask-probe.txt'
sudo -u wscontrib -- getfacl -p -- /srv/linux-ws-project01/models/mask-probe.txt
sudo -u wsowner -- bash -c 'printf "before restriction\n" >> /srv/linux-ws-project01/models/mask-probe.txt'
sudo -u wscontrib -- setfacl -m m::r-- -- /srv/linux-ws-project01/models/mask-probe.txt
sudo -u wscontrib -- getfacl -p -- /srv/linux-ws-project01/models/mask-probe.txt
sudo -u wscontrib -- stat -c '%a %U %G %n' -- /srv/linux-ws-project01/models/mask-probe.txt
```

Predict `640` after mask restriction; the owning group's raw ACL may still say `rwx`, but effective access is read-only. The contributor is the file owner, so owner rights are not limited by the mask.

```bash
sudo -u wsowner -- bash -c 'printf "blocked\n" >> /srv/linux-ws-project01/models/mask-probe.txt'
rc=$?
printf 'expected owner-role (not file-owner) denial: %s\n' "$rc"
sudo -u wsreview -- cat -- /srv/linux-ws-project01/models/mask-probe.txt
```

Expected: the maintainer's append is denied; reviewer read remains allowed. Confirm the `blocked` line was not added. The word “owner” in the role name is not the inode owner for this contributor-owned file.

Restore the original mask as the actual file owner:

```bash
sudo -u wscontrib -- setfacl -m m::rw- -- /srv/linux-ws-project01/models/mask-probe.txt
sudo -u wsowner -- bash -c 'printf "after recovery\n" >> /srv/linux-ws-project01/models/mask-probe.txt'
sudo -u wscontrib -- cat -- /srv/linux-ws-project01/models/mask-probe.txt
sudo -u wscontrib -- getfacl -p -- /srv/linux-ws-project01/models/mask-probe.txt
```

Recheck reviewer read, reviewer write denial and outsider read denial with actual attempts; verify the exact three expected lines and unchanged policy. Remove only this throwaway after preserving evidence. Do not `chmod 777`; it would grant unrelated access and hide the root cause.

## 8. Revocation and reauthorization

Group database changes do not rewrite credentials of already running processes. Removing a named group membership also does not revoke ownership, access via another path/ACL, previously copied data or an already-open descriptor.

First verify contributor access to their model and the exact group list from a fresh `sudo -u wscontrib -- id` process. Confirm no ongoing lab process is using that identity; do not terminate unrelated processes. The only change in this drill is removing the known supplementary group from the test contributor:

```bash
sudo usermod -G '' wscontrib
sudo -u wscontrib -- id
sudo -u wscontrib -- cat -- /srv/linux-ws-project01/models/model.txt
rc=$?
printf 'post-revocation read status=%s\n' "$rc"
```

`-G ''` replaces the supplementary group list with an empty list; use only because the verified test identity has exactly one supplementary group to remove. Do not use this on general accounts. Verify the primary group is still `wsbase` and no `wswriters` membership remains in the actual process. Expect permission denied even on the contributor-owned model: the root directory's traversal requirement blocks the known path. Attempt a new shared probe and verify denial and absence. The maintainer and reviewer must still be able to read; the outsider must still be denied.

Rollback to the approved baseline:

```bash
sudo usermod -aG wswriters wscontrib
sudo -u wscontrib -- id
sudo -u wscontrib -- cat -- /srv/linux-ws-project01/models/model.txt
```

`-aG` appends membership without replacing other groups. Verify original group list and exact model content, then repeat contributor create/remove and reviewer/outsider denial tests. Document a revocation plan for real systems: inventory active processes and descriptors, remove all relevant grants, invalidate sessions and other authentication paths as appropriate, verify fresh and existing contexts, account for retained ownership/copies and audit the result. This drill tests fresh process path access only.

## 9. Storage, integrity and limited recovery

### 9.1 Inventory and budget

Run as the administrator, bounded to the known workspace. Inspect only trusted regular files/directories; no following links or other mounts.

```bash
findmnt --target /srv/linux-ws-project01
df -h -- /srv/linux-ws-project01
df -i -- /srv/linux-ws-project01
sudo du -shx -- /srv/linux-ws-project01
sudo find /srv/linux-ws-project01 -xdev -printf '%y %m %u %g %p\n'
```

Compare file list, types and modes against your allowlist (including the nested trial file and private mock file). Stop for unexpected symlinks, special files or additional mounts; a recursive observation is bounded here to the tiny new workspace. `du` estimates allocated usage; `df` reports filesystem capacity, not just project size. Illustrative calculation: 12 KiB allocated on a filesystem with 100 MiB available consumes `12 / (100 × 1024) × 100 = 0.01171875%` of that available capacity; this is not `df`'s overall utilization percentage. Check both free bytes and free inodes, including host-side VM capacity independently.

### 9.2 Trusted manifest and content verification

After all temporary probes are removed and baseline access is restored, pause writes by all test identities. Establish the manifest outside the writable workspace, as the administrator, in the private evidence directory. Use the maintainer for reading; no need for root.

```bash
sudo -u wsowner -- bash -c '
    cd /srv/linux-ws-project01 || exit 1
    sha256sum -- datasets/sample.csv models/model.txt scripts/prepare.txt \
        config/settings.conf logs/job.log outputs/result.txt \
        models/trial/checkpoint.txt
' > "$EVID/artifacts.sha256"
rc=$?
printf 'manifest generation status=%s\n' "$rc"
```

Require status 0 and seven expected entries, each a regular file with intended metadata; compare names independently to your inventory. The private mock credential is intentionally excluded. Do not let the contributor overwrite this baseline. Save a separate sanitized ACL/mode inventory: checksums cover bytes, not permissions, names omitted from a manifest, or authenticity by themselves.

```bash
sudo -u wsreview -- bash -c '
    cd /srv/linux-ws-project01 || exit 1
    sha256sum --check --strict -
' < "$EVID/artifacts.sha256"
rc=$?
printf 'independent reviewer verification status=%s\n' "$rc"
```

The administrator opens the private manifest and passes it to the reviewer process through standard input. Expected: seven `OK` lines, status 0. Independently check no missing or unexpected file in the intended set.

### 9.3 Restore one synthetic dataset to a new private location

This is an `F` exercise in the administrator's private evidence directory using data read under the maintainer identity. It is a content-recovery demonstration, not an ACL-preserving backup of the whole workspace.

```bash
mkdir -m 0700 -- "$EVID/backup" "$EVID/restore"
sudo -u wsowner -- cat -- /srv/linux-ws-project01/datasets/sample.csv \
    > "$EVID/backup/sample.csv"
rc=$?
printf 'backup copy status=%s\n' "$rc"
```

Check status, mode and nonempty expected content before continuing. Store an independent single-file manifest of the original bytes:

```bash
sudo -u wsowner -- bash -c '
    cd /srv/linux-ws-project01/datasets || exit 1
    sha256sum -- sample.csv
' > "$EVID/dataset.sha256"
rc=$?
printf 'dataset manifest status=%s\n' "$rc"
```

Check status and ensure it agrees with the `datasets/sample.csv` entry in the seven-file manifest. Then:

```bash
cp -- "$EVID/backup/sample.csv" "$EVID/restore/sample.csv"
(
    cd -- "$EVID/restore" || exit 1
    sha256sum --check --strict "$EVID/dataset.sha256"
)
cmp -- "$EVID/backup/sample.csv" "$EVID/restore/sample.csv"
```

Both verification commands must succeed. Preserve the last-good copy. To test corruption detection, create a third private directory and modify only a new duplicate, never the backup, restore or original.

```bash
mkdir -m 0700 -- "$EVID/negative"
cp -- "$EVID/restore/sample.csv" "$EVID/negative/sample.csv"
printf 'corruption-test\n' >> "$EVID/negative/sample.csv"
(
    cd -- "$EVID/negative" || exit 1
    sha256sum --check --strict "$EVID/dataset.sha256"
)
rc=$?
printf 'expected mismatch status=%s\n' "$rc"
```

Expected: checksum mismatch and nonzero status. Reverify the last-good restore. Verify that the backup and restored file are private (the admin's `umask 077` was set in preflight). If a step fails, stop without overwriting an existing good copy.

### 9.4 Workspace recovery design

Explain in your report how you would additionally preserve relative paths, exact file set, UID/GID mappings, modes, access/default ACLs, setgid bits, applicable MAC metadata and data consistency. A trusted GNU tar workflow can preserve ACLs with `--acls` and appropriate ownership/mode restoration options; check installed version, destination support, identities and required privileges. An ordinary copy or checksum-only recovery is insufficient. Use Lab 08 and Project 03 for full recovery practice. Never extract an untrusted archive as root. Restore in an isolated new path, validate metadata and repeat the full role matrix before any cutover. Store evidence and backups outside the writers' control, with independent failure domains for real workloads.

Illustrative recovery objectives: at most one day's synthetic changes lost (RPO 24 hours) and restored access within one hour (RTO 1 hour). They are design targets, not achieved measurements. A VM snapshot is useful for lab reset but not a substitute for an independent backup.

## 10. Independent challenge (no copy-paste solution)

After the guided run, start from a clean admitted VM or reset the original disposable VM after preserving evidence. Change the synthetic dataset values and model version; create a new nested directory and choose one independent defect from the list. Predict the invariant and failure before execution.

- A nested directory lacks the intended default ACL.
- A new application-created file has mode `0600`, despite parent default ACL.
- A reviewer has correct file ACL but lacks search access on an ancestor.
- A contributor has been removed from a group, but the observed process uses earlier credentials (reason about an existing session; do not leave persistent accounts/processes running solely for the exercise).

For a live defect, modify only your fresh fixture, maintain a before-state, avoid loosening the top-level policy, and apply the smallest authorized correction. Verify all positive and negative cells again, not just the failing one. Keep this exercise separate from the guided result. If using a paper simulation for the last case, label it S; it is not an actual process-credential test.

### 10.1 Troubleshooting hints (consult only after attempting)

| Symptom | Safe evidence-first check | Likely interpretation |
|---|---|---|
| Reviewer cannot read | `namei -l`, access ACL of every known ancestor, `getfacl`, actual `id` | Missing search, named grant or effective mask |
| New shared file wrong group | `stat`, parent setgid bit, actual creator `id` | Wrong parent, creation path, inherited group not in effect |
| New file too restrictive | `getfacl` parent and file; application requested mode | Explicit mode or missing default ACL |
| Contributor loses write while raw ACL shows `w` | `getfacl` effective rights and actual owner | Mask or ownership mismatch |
| Outsider unexpectedly succeeds | Actual UID, capabilities, groups, named ACL, path aliases | Invalid identity or unintended grant; security veto |
| Revoked identity still has access | Fresh process `id`; check ancestor/other grants and open descriptors | Membership database and process state differ |
| Mode appears correct but access fails | Bounded path inspection, mount state, authorized MAC diagnostic per lesson 49 | DAC may not be the only enforcement layer |
| Disk or inode issue | `df -h`, `df -i`, bounded `du` | Resource limit; stop instead of filling filesystem |
| Hash mismatch | Exact manifest, file set, writer activity, known-good copy | Changed or corrupt bytes; do not regenerate baseline just to pass |

Troubleshooting order: scope → evidence → hypothesis → smallest safe test → approved correction → regression check → record. Never disable MAC or alter system permissions merely to make the test pass.

## 11. Deliverables and evidence dossier

Do not add files to the original curriculum tree. Maintain your implementation evidence in a separate private lab dossier. Suggested layout (learner output, not a curriculum tree change):

```text
workspace-project-evidence/
├── requirements-and-access-matrix.md
├── architecture-and-account-map.md
├── environment-and-change-log.md
├── permissions-and-acl-before-after.txt
├── access-test-results.md
├── inheritance-mask-and-revocation.md
├── storage-and-artifact-inventory.md
├── artifacts.sha256
├── dataset.sha256
├── restore-and-negative-check.md
├── independent-rerun.md
└── acceptance-and-cleanup.md
```

Record no actual credential content, password hashes, real hostnames or unrelated account data. Store only approved sanitized artifacts outside the disposable VM before reset. No automatic transfer, no public posting.

For every test, record:

| Field | Example (I, not execution evidence) |
|---|---|
| Test ID | ACL-READ-REVIEW-01 |
| Environment/version and change class | Admitted guest; R |
| Expected state | Reviewer reads `datasets/sample.csv`; no write |
| Actor/actual process identity | `wsreview`; attach fresh `id` evidence |
| Command and target | Exact executed read command |
| Expected status and output | 0; known synthetic CSV |
| Actual status and observation | Fill from your own run |
| Independent oracle | Known fixture contents and unchanged manifest |
| Discrepancy, corrective action, retest | Fill from actual evidence |
| Evidence class and location | E only for actual execution; otherwise D/I/S/P |

D = documented behavior; I = illustrative example; S = simulated scenario; E = observed execution with environment and result; P = pending verification. Do not copy expected results into actual result fields. Do not count reuse of earlier lab artifacts as new independent test evidence.

## 12. Acceptance criteria and mastery gates

Use the roadmap's proposed rubric until the later shared project acceptance file is available. A suggested score of 80/100 is necessary but insufficient if any mandatory gate is unmet.

| Area | Weight | Evidence |
|---|---:|---|
| Correct design and mechanisms | 25 | Architecture, identity and role matrix, correct predictions and explanation |
| Independently reproduced positive and negative tests | 25 | All matrix operations, nested inheritance, mask and revocation results, independent rerun |
| Security, safety and data protection | 20 | Admitted guest, unprivileged actors, no other grants, protected mock file and evidence |
| Recovery and cleanup | 15 | Good copy, detected mismatch, restoration, revocation reversal and reset |
| Evidence and documentation | 15 | Complete commands/statuses, environment, inventory, limitations and reproducible dossier |

Mandatory gates (each pass, fail or pending):

1. Guest admission, authorized privilege, verified fresh identities, no host/production mutation.
2. Exact target workspace and roles; all six shared directories and root/private boundaries have intended group, mode and ACL. No unexpected world-write or world-read access to project data.
3. All allow/deny matrix cells verified through actual nonprivileged operations: every role; all six shared areas; cross-writer append in both directions; temporary entry creation/removal; root and private boundaries.
4. Nested directory group, setgid, access and default ACL inheritance verified through metadata and actual read/write/denial.
5. Mask restriction reproduced and corrected; regression tests pass. Revocation and rollback verified with fresh actual identities.
6. Seven expected shared artifacts verified by independent reviewer and trusted manifest; no secret contents in evidence; positive restore and negative corruption check pass.
7. Bounded storage and inode checks; no unrelated changes or uncontrolled resources; no security controls weakened.
8. Independent clean rerun with changed synthetic input and defect investigation; no simulated evidence passed off as live.
9. Recovery limitations and cleanup verified; evidence retained privately; no unjustified claim of production readiness.

A single unexpected allow, unsafe action or missing mandatory live test prevents a pass. Stop, remediate, repeat the relevant checks and record the failure rather than deleting evidence. Missing ACL tools or VM access means affected gates are pending. Review the eventual `project-acceptance-criteria.md` before recording final project completion.

### Technical defense

Without AI or a copied command list, explain:

1. Why root's ownership of the workspace parent is different from the maintainer's role.
2. Why a directory with mode `2770` can still grant a reviewer read-only access.
3. Why the reviewer is denied append even when `ls -l` shows group write.
4. Why removing a supplementary group can deny access to a file the revoked user owns.
5. Why the writer can delete another writer's file despite not owning that file.
6. Why a hash match and a local copy cannot prove permission correctness or disaster recovery.
7. What changes would be required for hostile tenants, immutable release artifacts, secrets in production and tamper-resistant logs.

If you cannot defend the result, revisit SC02 and SC09, then repeat the failed test without a guided solution.

## 13. Rollback, cleanup and handoff

1. On any unsafe mismatch, stop changes and preserve relevant evidence. Do not keep a guest running with unexpected grants or exposed secrets; isolate it using the approved hypervisor workflow.
2. For the guided reversible faults, restore the exact original ACL mask and group membership as shown; compare baseline metadata and retest. If a fault affects unknown state, prefer reset to the known snapshot rather than ad hoc broad changes.
3. End all short test commands; ensure no lab processes or pending tasks remain. Export only the sanitized evidence through the approved transfer method. Preserve the trusted manifest and last-good synthetic copy if needed for assessment.
4. Preferred teardown: revert the dedicated guest to the approved pre-project snapshot or dispose of the dedicated guest using the hypervisor interface. Confirm the exact guest and snapshot, no needed evidence remains inside, and no unrelated data or disk is attached. Verify post-reset absence of the test users, groups and workspace if the guest is retained. Do not delete accounts from a shared machine or recursively delete a workspace with unverified contents.
5. Record teardown result and any remaining VM storage or backup liability. If cleanup is incomplete, record pending; do not claim a successful project exit.

The result is foundational Linux shared-workspace engineering, not a hardened multi-tenant platform. In a real organization, central identity, managed secrets, audited storage policies, immutable artifacts, data retention and off-host recovery may be required. Those belong to later curriculum disciplines.

Next project: `02-local-service-operations-and-log-retention-runbook.md` — only after the applicable completion and progression gates are met.
