# Lab 05 — SCP, SFTP, and Rsync Transfer with Checksum Verification

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Directory:** `Labs/`  
**Estimated duration:** 120–180 minutes, excluding VM provisioning and prerequisite remediation.  
**Level:** guided beginner practice progressing to independent secure transfer and recovery.

## 1. Purpose and engineering problem

A data engineer has prepared a tiny CSV artifact on a workstation. A remote Linux machine must receive exactly the intended version before another process can consume it. A machine learning engineer faces the same problem when transferring a model checkpoint, tokenizer, dataset shard or inference configuration. A transfer command can report success while the wrong version, wrong path, unexpected permissions or incomplete collection is used. An interrupted transfer can leave an incomplete file that looks like the intended artifact. The consumer must never mistake an incomplete file for an approved release.

Your objective is to establish a small, repeatable transfer workflow that independently verifies the bytes, names, version, permissions and expected file count, retains a previously verified version, and documents what happens during a failed transfer. You will not implement distributed storage, train a model, deploy a service or transfer any real customer data. The binary fixture is synthetic; it is not executable and is not a model.

By the end you should be able to:

- Identify source, receiver, transfer direction and trust boundary before issuing a command.
- Generate a trusted local inventory, version label, byte counts and SHA-256 manifest before transferring.
- Use SCP and SFTP with a separately verified SSH configuration, and distinguish their interfaces and underlying protocols.
- Review rsync dry-run changes, trailing-slash semantics, selected metadata and actual transfer results.
- Interrupt one owned transfer, inspect its actual outcome, recover from a stable source and explain whether evidence supports block reuse or only a restart.
- Reject a changed or incomplete file, prevent unintended overwrite and publish only a complete verified result.
- Explain the difference between secure transport, integrity, provenance, publication and recoverability.

## 2. Prerequisites and learning approach

Complete the following before the live remote branch. Use the existing lessons rather than relearning SSH or Bash here:

| Prerequisite | Why required |
|---|---|
| [Remote command execution and quoting](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Understand local versus remote shell interpretation and exit status. |
| [Secure file transfer](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | SCP, SFTP, directions and protected paths. |
| [Rsync over SSH](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | Quick check, delta transfer, partial directories and recovery. |
| [Lab 04 — SSH key and host verification](04-ssh-key-and-host-verification-in-local-vms.md) | Independently trusted host, authorized ordinary account, correct identity, strict checking, fresh login and recovery access. |
| [Secure access hardening and key rotation](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Keep baseline access, manage credentials safely. |
| Module 01 Bash and quoting; Module 02 file permissions, checksums, storage and local rsync; Module 03 manifests and staging | Understand byte comparison, permissions, safe paths, evidence and publication. |

Use the cycle **predict → execute → record → independently verify → explain → clean up**. Record actual exit statuses immediately, including failures. Expected output and fallback examples in this lab are illustrative; they are not measurements. Read the installed manuals before using options that vary between versions. Do not advance from a failed safety or integrity gate merely because a later command can be run.

## 3. Computing environment and tool admission

**Path B (required for live remote mastery):** Two disposable Linux VMs on an explicitly isolated virtual switch. Client and server each use an ordinary authorized user. An approved SSH daemon and SFTP subsystem already exist on the server; rsync must be available on both machines. Independent local/hypervisor console access and the existing verified login remain available. No bridge to a real LAN, external forwarding, public endpoint or production credential. Provisioning and access-control changes are not part of this lab.

**Path A (partial fallback):** One authorized local Linux environment; use two owned directories to practise rsync, manifests and local recovery. It requires no SSH or administrator privileges. The directories represent source and receiver but share the same machine, filesystem and kernel. It does not prove remote authentication, encryption, SFTP, SCP, remote process behavior or physical network transfer. Mark those gates pending. If rsync is missing too, use the manifest and reasoning exercises only and mark rsync execution pending. Do not install an SSH daemon or expose a service merely to complete the lab.

On each relevant machine, in a dedicated Bash session:

```bash
id -u
id -un
for tool in bash python3 sha256sum cmp stat find df timeout rsync; do
    command -v "$tool" || printf 'UNAVAILABLE: %s\n' "$tool"
done
rsync --version | head -n 4
```

On the client for Path B only:

```bash
for tool in ssh scp sftp ssh-keygen; do
    command -v "$tool" || printf 'UNAVAILABLE: %s\n' "$tool"
done
ssh -V
```

Use GNU Linux command variants shown here; do not assume BSD/macOS option parity. Both machines need Python 3.11 or later for the supplied manifest and verification helpers. The server needs `python3` for the independent verifier and publication helper, plus GNU `sha256sum`, `stat`, `find`, `df` and `rsync`. The SFTP subsystem is checked by an authorized administrator, not by changing configuration. Record actual versions on both machines, available tools and missing prerequisites. `scp` and `sftp` are typically packaged with OpenSSH; `scp` does not have a portable standalone version flag. Modern OpenSSH (9.0 and later) defaults to SFTP for `scp`; older implementations may use legacy SCP. This lab assumes a reviewed modern implementation and does not switch to the legacy protocol to bypass failures. Both SCP and SFTP use SSH for transport and host/user authentication. SFTP is not FTP or FTPS. Rsync uses a remote rsync process through an SSH transport; a server allowing only SFTP may not permit it.

## 4. Topology and transfer contract

```text
Path B — isolated VM pair (addresses are examples only)

 Client 192.168.56.10/24                   Server 192.168.56.20/24
 +--------------------------------+      +--------------------------------+
 | private client workspace       |      | new private receiving root     |
 | small-source/records.csv       |      | scp-stage/                     |
 | changed-source/records.csv     |      | sftp-stage/                    |
 | recovery-source/model-demo.bin |      | sync-stage/                    |
 | trusted manifests and verifier |      | recovery-stage/.rsync-partial/ |
 | separate roundtrip/            |      | control/ (trusted manifests)   |
 | private SSH profile + pin      |      | published-v0/, published-v1/   |
 +--------------------------------+      +--------------------------------+
             |                                     |
             +----- verified SSH over private -----+
                        virtual switch
                         no public access

 Path A — the same directory roles under one private workspace;
          no network connection or SSH authentication.
```

The names below are fixed by this lab, not guessed production paths. The source remains immutable after each version's manifest is generated. A changed dataset is a **new** version in a separate source directory. `records.csv` is exactly `id,value\n1,5\n` (13 bytes). Changed version `small-v2` changes `5` to `7` without changing length. `model-demo.bin` is exactly 4,194,304 bytes (4 MiB), deterministic synthetic bytes generated from SHA-256 of sequential counters; not compressed, not a model and never executed. Create it only for the admitted recovery experiment. Do not substitute a large real artifact. The maximum single test payload is 4 MiB. Each transfer targets a new private staging location, except the deliberate update/recovery of our own unpublished rsync staging file. All published paths are new unique version directories. No transfer directly into an existing release.

| Contract | Requirement |
|---|---|
| Source of truth | Trusted client-created manifest before transfer; source rechecked before recovery |
| Destination | Explicit empty owned staging directory; no unexpected files, links, mount points or concurrent writers |
| Identity | Strict host-key verification, known approved account and key, fresh non-multiplexed authentication |
| Payload | Fixed file names and exact expected file counts, sizes and digests; 13-byte CSV or separate 4 MiB fixture |
| Metadata | Ordinary user ownership, private directories, file mode 600; compare mtime if preservation requested |
| Publication | Only after complete independent verification; same-parent rename with exclusive ownership; never overwrite existing version |
| Recovery | Observe actual partial state and statuses; retry at most once from unchanged source after confirming previous processes ended |
| Evidence | Actual/simulated/pending labels, no secrets, no raw sensitive logs; preserve verified version and manifest |

The `control/` directory is separate from data stages. Manifests must not be taken from an unknown sender and blindly passed to `sha256sum -c`; filenames in a checksum list are instructions to open paths. In this lab the verifier accepts only the exact intended basename, exact version and size, and an ordinary file in the specified private directory. A SHA-256 match shows consistency with a trusted source oracle; it is not a signature or proof that the data is legitimate or safe to execute.

## 5. Safety, resource budget and workspace preparation

Before making a transfer, document permitted scope, identities, actual topology, receiver storage and the owner who can recover it. Private IP alone is not proof of isolation. Do not touch real home-directory datasets, unrelated SSH keys, existing backup repositories, other users' partial directories or published files. No `sudo` is needed. Stop on unverified host identity, unexpected permissions, symlink, mount point, destination contents, new writer, missing tool, disk shortage or unexplained result. If interrupted, confirm both endpoints have stopped the specific owned transfer; a local timeout does not guarantee remote process termination. Do not use `killall`, `pkill rsync`, `--delete`, `--inplace`, `--remove-source-files`, `--append`, forced legacy SCP, disabled host checks, global SSH config changes or recursive deletion. Do not use an untrusted remote filename, command string or manifest.

Budget: one active transfer at a time; one controlled interruption and at most one recovery attempt per recovery scenario; no more than ten active remote attempts per scenario (include failures, dry-runs, version/auth probes and round trips). Split activities into the named scenarios rather than running all commands repeatedly. Use `--bwlimit=512` for rsync (KiB/s without suffix), `-l 4096` for SCP/SFTP (Kbit/s). The latter is a roughly comparable configured target, not exactly the same unit. Check the installed tools. An external 30-second deadline plus 2 seconds of termination grace bounds ordinary transfers; the deliberate interrupted phase uses a 2-second signal deadline. If the environment cannot meet those limits, record pending rather than making unlimited retries. No paid infrastructure, bandwidth benchmarking or uncontrolled load. Allow at least 32 MiB free on each relevant filesystem as a conservative lab admission threshold (not an allocation guarantee, and quotas may be lower). Private temporary storage can coexist with original, partial, round-trip and verified files.

Worked calculation: 4 MiB = 4 × 1,048,576 = 4,194,304 bytes. 512 KiB/s = 524,288 B/s. An ideal full transfer of the binary at that useful rate would take 8 s. Two seconds corresponds to about 1 MiB at the assumed useful rate, but buffering, protocol setup, pacing, filesystem writes and interrupted phases affect observed bytes. The cap is not an instantaneous wire-rate guarantee. A partial file is not guaranteed to exist after interruption, and its byte count is not proof of reusable blocks. The lab does not measure real network bandwidth.

**Client or local fallback (in dedicated Bash, ordinary user):** start with a new workspace. Each block assumes the previous block succeeded and you remained in this shell, unless explicitly identified as a different machine. Do not paste later blocks after a failure. This is an interactive lab, not an unattended deployment script.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR || exit 1
[[ $LAB_DIR =~ ^/[A-Za-z0-9_./-]+$ ]] || exit 1
mkdir -m 700 small-source changed-source recovery-source roundtrip control evidence
stat -c 'uid=%u mode=%a' "$LAB_DIR"
df -Pk "$LAB_DIR"
```

The path restriction keeps the command wrappers and SFTP batches predictable. A home path containing whitespace is not supported by this guided profile; the independent variant later permits spaces in file basenames, not arbitrary shell syntax. Verify this exact path, UID, no group/other permission bits, no unexpected files, and sufficient space. A setgid directory may inherit a special bit; check access bits and policy separately. Do not bypass workspace checks. Use `set -o noclobber` in subshells creating new files and do not overwrite existing evidence. Record tool and admission results in the private report. For local fallback create the receiver under this owned workspace in section 7.

## 6. Guided activity A — create immutable fixtures and trusted manifests

Create the known CSV and its distinct changed version. The second version has equal size but different content. This will support the quick-check negative example. These exact source files must not already exist.

```bash
(
    umask 077
    set -o noclobber
    printf 'id,value\n1,5\n' > small-source/records.csv &&
    printf 'id,value\n1,7\n' > changed-source/records.csv
)
```

Check status before continuing. For the recovery branch only, generate the bounded binary using this provided fixture (Python programming is not assessed here). The exclusive `xb` mode prevents replacement. A deterministic counter-derived sequence avoids a single repeated block that could distort interpretation of rsync matched data. No randomness, real data or external dependency.

```python
# Save as make-recovery.py in LAB_DIR (new file only).
from pathlib import Path
import hashlib
import sys

out = Path('recovery-source/model-demo.bin')
with out.open('xb') as f:
    for i in range(131072):
        f.write(hashlib.sha256(i.to_bytes(8, 'big')).digest())
if out.stat().st_size != 4 * 1024 * 1024:
    sys.exit("unexpected recovery fixture size")
```

```bash
umask 077
python3 make-recovery.py
rc=$?
printf 'fixture_exit=%s\n' "$rc"
```

If you omit recovery because prerequisites fail, skip the corresponding manifest and all later recovery operations and record pending. Do not create a larger binary to force interruption.

Prepare the manifest before any transfer. The following helper accepts only three version labels and their exact file names. It verifies the expected size, ordinary-file type and safe permissions and constructs an exclusive TSV inventory and a conventional SHA-256 check file. Review it; it is supplied tooling, not a request to learn advanced Python. Save as `make-manifest.py` at the root of the private workspace.

```python
import hashlib
import os
import stat
import sys
from datetime import datetime, timezone
from pathlib import Path

SPECS = {
    'small-v1': ('small-source', 'records.csv', 13),
    'small-v2': ('changed-source', 'records.csv', 13),
    'recovery-v1': ('recovery-source', 'model-demo.bin', 4194304),
}
def require(condition, reason):
    if not condition:
        sys.exit(reason)

if len(sys.argv) != 2 or sys.argv[1] not in SPECS:
    sys.exit('Use one of small-v1, small-v2, recovery-v1')
version = sys.argv[1]
folder, name, size = SPECS[version]
root = Path(folder)
require(root.is_dir() and not root.is_symlink(), 'unsafe source directory')
require(sorted(p.name for p in root.iterdir()) == [name], 'unexpected source file set')
p = root / name
s = p.lstat()
require(stat.S_ISREG(s.st_mode) and s.st_nlink == 1, 'unsafe source file type')
require(s.st_uid == os.getuid() and stat.S_IMODE(s.st_mode) == 0o600, 'unsafe source ownership or mode')
require(s.st_size == size, 'unexpected source size')
with p.open('rb') as f:
    digest = hashlib.file_digest(f, 'sha256').hexdigest()
after = p.stat()
require((s.st_ino, s.st_size, s.st_mtime_ns, s.st_ctime_ns) ==
        (after.st_ino, after.st_size, after.st_mtime_ns, after.st_ctime_ns), 'source changed during hashing')
utc = datetime.now(timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ')
manifest = Path('control') / (version + '.tsv')
check = Path('control') / (version + '.sha256')
require(not os.path.lexists(manifest) and not os.path.lexists(check), 'control file already exists')
with manifest.open('x', encoding='ascii', newline='') as f:
    f.write('version\tpath\tbytes\tsha256\tcreated_utc\n')
    f.write(f'{version}\t{name}\t{size}\t{digest}\t{utc}\n')
with check.open('x', encoding='ascii', newline='') as f:
    f.write(f'{digest}  {name}\n')
print(version, name, size, digest)
```

```bash
umask 077
python3 make-manifest.py small-v1 &&
python3 make-manifest.py small-v2
```

If the recovery fixture exists and was created successfully:

```bash
umask 077
python3 make-manifest.py recovery-v1
```

Check expected output fields. A failed manifest creation may leave one partial control file; do not treat it as valid or overwrite it. Start a fresh private run after diagnosing and preserving necessary evidence. Use `stat -c '%n %s %a %Y'` to record size, permissions and mtime in seconds for each source. The independently expected CSV byte count is 13: header `id,value` has 8 ASCII characters plus newline, and `1,5` has 3 plus newline, total 9 + 4. SHA-256 produces a 256-bit digest, represented by 64 hexadecimal characters, regardless of file length. Compare the Python-generated hash with the GNU command (not a destination-generated oracle):

```bash
(cd small-source && sha256sum --strict -c ../control/small-v1.sha256)
(cd changed-source && sha256sum --strict -c ../control/small-v2.sha256)
```

For recovery, use the fixed `recovery-source` directory and `../control/recovery-v1.sha256` in the same pattern. These checksum files were generated by your own reviewed helper from the expected names; never use an unreviewed downloaded list. Do not edit these source versions or manifests in place. Keep them private and protected from other writers. A changed source after manifest creation invalidates the old contract; generate a new version in a new path.

## 7. Guided activity B — admit the receiver and verify SSH trust

**Path B:** On the server console as the dedicated ordinary test account, first confirm your independently known hostname/host fingerprint and user. Do not change account authorization, firewall or sshd for this lab. Verify that the Lab 04 test key has been revoked as intended; use a separately admitted baseline-only profile or another currently authorized lab identity, not the revoked identity. On this server console create a new receiver root. All following server-side blocks run from that root. Record the actual path privately and carry it through the independent console channel to the client.

```bash
umask 077
RX=$(mktemp -d "$HOME/linux-transfer-lab.XXXXXXXX") &&
    cd "$RX" && export RX || exit 1
[[ $RX =~ ^/[A-Za-z0-9_./-]+$ ]] || exit 1
mkdir -m 700 scp-stage sftp-stage sync-stage recovery-stage control bad-stage
stat -c 'owner=%u mode=%a' "$RX"
df -Pk "$RX"
find "$RX" -mindepth 1 -maxdepth 2 -printf '%y %P\n'
```

Require exactly six directories and no files. Check parent ownership, access bits, no symlink components or nested mount points, same filesystem for stage and future publication, no shared writers, and an adequate quota. Use the verified server-side ordinary account to inspect everything, not a privileged automated command. Keep server console available. Do not use a path derived from network output that has not been independently checked.

On the client, set `SSH_CONFIG` and `RX` using the exact admitted values (prompt for private input; do not put credentials into shell history). `SSH_CONFIG` must point at the retained/re-created **baseline-only** private SSH configuration from Lab 04, with `lab-baseline` as the approved alias. The selected identity must support noninteractive key authentication: use a separately owned, temporary agent if needed, following Lab 04. If the selected private key is encrypted and no approved agent can unlock it, stop rather than removing the passphrase or using a password prompt in an automated transfer. The agent must not be forwarded. Do not assume the previous lab's agent is still alive. If using an agent, review its single applicable identity, set the private profile's explicit `IdentityAgent` to the approved socket rather than `none`, verify effective settings and track its lifetime. No remote session reuse. Never expose the socket or raw config in evidence.

```bash
read -r -p 'Verified absolute client SSH config path: ' SSH_CONFIG
read -r -p 'Verified absolute receiver root from server console: ' RX
[[ $SSH_CONFIG =~ ^/[A-Za-z0-9_./-]+$ && -f $SSH_CONFIG && ! -L $SSH_CONFIG && -O $SSH_CONFIG ]] || exit 1
[[ $RX =~ ^/[A-Za-z0-9_./-]+/linux-transfer-lab\.[A-Za-z0-9]+$ ]] || exit 1
[[ $RX != *'/../'* && $RX != *'/./'* ]] || exit 1
export SSH_CONFIG RX
stat -c 'owner=%u mode=%a' "$SSH_CONFIG"
ssh -F "$SSH_CONFIG" -o BatchMode=yes -G lab-baseline
```

Review `ssh -G` output privately: host, user, port, expected independently verified host key, private known-hosts files, one explicit identity, `StrictHostKeyChecking yes`, publickey-only policy, `IdentitiesOnly yes`, appropriate agent, `BatchMode yes`, `ControlPath none`, `ControlMaster no`, `ForwardAgent no`, no proxy/jump or forwarding. Verify actual private file modes and host pin independently from Lab 04; `-G` only displays effective config, not network authentication. No raw configuration in reports. The private config should carry the three-second connection deadline and one attempt. Confirm no unexpected shell startup output or transfer-policy restrictions. After admission, test a fresh fixed command, compare the user with the server console, and stop if anything differs:

```bash
remote_user=$(timeout -k 2s 15s ssh -F "$SSH_CONFIG" -o BatchMode=yes -T lab-baseline 'id -un')
rc=$?
printf 'baseline_exit=%s\n' "$rc"
printf 'remote user (private inspection): %s\n' "$remote_user"
```

Only after actual status zero and exact expected user, prepare the approved rsync wrapper. It passes arguments as separate shell words and uses the fixed, verified profile. Do not use `eval`, an untrusted `RSYNC_RSH` string, a custom remote shell command, or arbitrary path interpolation. The wrapper filename and containing path are restricted above. Use `-s` only if supported by both versions (`--secluded-args`, formerly `--protect-args`); do not disable security checks for compatibility. The option helps protect remote filenames from shell argument splitting but does not make arbitrary paths safe.

```bash
(
    umask 077
    set -o noclobber
    cat > ssh-transport <<'WRAPPER'
#!/usr/bin/env bash
: "${SSH_CONFIG:?missing verified SSH_CONFIG}"
exec ssh -F "$SSH_CONFIG" -o BatchMode=yes "$@"
WRAPPER
) && chmod 700 ssh-transport
```

For remote rsync commands, the wrapper is supplied explicitly using `-e`. Confirm installed versions and remote support with an authorized fixed `rsync --version` command. This must not fall back to daemon-mode or another host. Record the local and remote versions without publishing real addresses.

**Path A only (do not run the remote setup):**

```bash
RX="$LAB_DIR/local-receiver"
export RX
mkdir -m 700 "$RX" &&
    mkdir -m 700 "$RX"/{scp-stage,sftp-stage,sync-stage,recovery-stage,control,bad-stage}
find "$RX" -mindepth 1 -maxdepth 2 -printf '%y %P\n'
df -Pk "$RX"
```

Use local branches in later activities; the variable `RX` now denotes a local path. Do not accidentally use `lab-baseline:` on a fallback system. Label every result `actual-local`; remote checks remain `pending`. Simulated results must use the `simulated` label. No SCP or SFTP equivalence claim for local `cp`.

## 8. Guided activity C — SCP upload, negative transfer and round trip

Path B only. Scenario budget: initial authenticated connection is counted in its own admission scenario; the SCP scenario includes the upload, download and one deliberate missing-source attempt. All destination files must be absent before the first transfer. On the server console inspect the new `scp-stage` directory; stop if not empty. Source name is fixed and the client `./` prefix disambiguates local paths. `-F` selects the reviewed config, `-B` selects batch mode, `-p` requests preservation of mode and timestamps, `-l` limits rate, `-P` would be the port option if needed (already in config). Do not use `-O`, `-T` (disables strict filename checking in SCP), recursive copy, or wildcards. Verify installed options and explicitly preserve strict host-key verification.

```bash
umask 077
timeout -k 2s 30s scp -B -p -l 4096 -F "$SSH_CONFIG" \
    ./small-source/records.csv "lab-baseline:$RX/scp-stage/records.csv"
rc=$?
printf 'scp_upload_exit=%s\n' "$rc"
```

If nonzero, stop and inspect the exact staging directory and remote owned process state. Do not blindly retry or publish. If success, on server console from `$RX`:

```bash
find scp-stage -mindepth 1 -maxdepth 1 -printf '%y %f\n'
stat -c 'bytes=%s mode=%a owner=%u mtime=%Y' scp-stage/records.csv
sha256sum scp-stage/records.csv
```

Require one regular file named `records.csv`, 13 bytes, private mode 600, expected receiver owner, and matching digest from client `small-v1` manifest. Compare timestamp at the recorded precision. The receiver account owns the received file; preserving a mode or mtime is not preservation of original UID, ACLs or xattrs. Do not fix a surprising permission by expanding it. Investigate and stop if an unexpected file or path appears. On client ensure `roundtrip/scp-restored.csv` does not exist (including dangling symlink), and download into that unique path:

```bash
[[ ! -e roundtrip/scp-restored.csv && ! -L roundtrip/scp-restored.csv ]] || exit 1
timeout -k 2s 30s scp -B -p -l 4096 -F "$SSH_CONFIG" \
    "lab-baseline:$RX/scp-stage/records.csv" ./roundtrip/scp-restored.csv
rc=$?
printf 'scp_download_exit=%s\n' "$rc"
```

Only after exit 0:

```bash
cmp -- small-source/records.csv roundtrip/scp-restored.csv
printf 'scp_roundtrip_cmp_exit=%s\n' "$?"
sha256sum small-source/records.csv roundtrip/scp-restored.csv
```

`cmp` returns zero for identical bytes, one for differences, and greater than one for an error. Record the actual outcomes independently. On the server verify `scp-stage` remains unchanged. Negative test: ensure `small-source/absent.csv` and the corresponding receiving path `bad-stage/absent.csv` are absent (including links); do not invent a path outside this lab. One bounded attempt only:

```bash
timeout -k 2s 15s scp -B -l 4096 -F "$SSH_CONFIG" \
    ./small-source/absent.csv "lab-baseline:$RX/bad-stage/absent.csv"
rc=$?
printf 'missing_source_exit=%s\n' "$rc"
```

Expected nonzero; determine whether it was truly missing source rather than auth or connection failure from the diagnostic and independent source inspection. Inspect the receiver; any unexpected output remains unpublished. Do not assume no remote file was touched merely because status was nonzero. Recheck the valid SCP artifact. This verifies failure isolation, not system-wide availability. For Path A, use a local `cp -p -- small-source/records.csv "$RX/scp-stage/records.csv"` into the admitted empty stage, then local `cp -p` to the fresh round-trip name and compare. Mark SCP pending. Do not execute the remote negative test locally; use the later corruption test instead.

## 9. Guided activity D — SFTP put/get and distinct paths

Path B only. SFTP is a transfer interface, not a Bash shell on the server. A local shell can create a reviewed batch of fixed commands. Keep remote paths absolute and admitted; this guided branch restricts them to safe ASCII without spaces. `put` uploads, `get` downloads, `-p` on those operations requests permission/time preservation. Batch mode aborts on certain failed commands, but earlier operations might already have succeeded; it is not a transaction. Do not prefix commands with `-` to ignore failures. Avoid wildcard matching, recursive transfer or writing to an existing release.

Check new `sftp-stage` is empty on console. Confirm absent `roundtrip/sftp-restored.csv`. Create batch privately, with exclusive file creation:

```bash
[[ ! -e roundtrip/sftp-restored.csv && ! -L roundtrip/sftp-restored.csv ]] || exit 1
(
    umask 077
    set -o noclobber
    cat > sftp-batch <<BATCH
lpwd
pwd
put -p small-source/records.csv $RX/sftp-stage/records-sftp.csv
get -p $RX/sftp-stage/records-sftp.csv roundtrip/sftp-restored.csv
bye
BATCH
)
```

Review the batch's exact paths privately. If using an ordinary user without approved SFTP subsystem or batch authentication, mark pending. `-b` selects batch file; `-o BatchMode=yes` requires noninteractive authentication; `-l` limits bandwidth. `pwd`/`lpwd` demonstrate two working directories, but the absolute remote path removes dependence on remote current directory. The source relative path assumes current `$LAB_DIR`.

```bash
timeout -k 2s 30s sftp -F "$SSH_CONFIG" -o BatchMode=yes \
    -l 4096 -b sftp-batch lab-baseline
rc=$?
printf 'sftp_batch_exit=%s\n' "$rc"
```

After successful completion inspect the receiver on console. Require the single exact `records-sftp.csv` regular file, correct owner, mode, size and matching digest; note the intentionally different name. Compare source and round-trip copy on client:

```bash
cmp -- small-source/records.csv roundtrip/sftp-restored.csv
printf 'sftp_cmp_exit=%s\n' "$?"
sha256sum small-source/records.csv roundtrip/sftp-restored.csv
```

For SFTP, `reget` and `reput` can resume downloads/uploads where supported, but they assume existing partial content matches the correct source prefix. A different version with the same length is not safe to append to. This lab does not execute blind append-style SFTP recovery. Recovery is exercised with rsync in section 12. If a batch fails, inspect both paths; a successful upload followed by a failed download is a failed batch but may have left a complete remote file. Neither partial nor complete stage is a published release. Path A: SFTP execution is pending; reason about the two distinct paths from the batch, without running it.

## 10. Guided activity E — rsync dry run and initial sync

Rsync transfers file trees and can reuse existing matching blocks. The default selection usually compares size and modification time; `--checksum` changes the pre-transfer decision to compare file contents. This is not the independent SHA-256 verification contract. Successful rsync transport verification also does not establish correct source version or all expected files. Preserve only the needed metadata with `-rpt` (recursive regular file transfer, permission, modification time); no ownership/group/special-file preservation. Here recursion is safe only because the source directory is a single admitted ordinary file and contains no symlinks, directories or mounts. Do not transfer an arbitrary tree. Do not add `-a` without understanding its additional behaviors. Avoid `--delete`, `--inplace`, `--append`, `--remove-source-files`, and unapproved exclusions. `--partial-dir=.rsync-partial` keeps partial data away from the final filename where supported. The receiver must be private, not a shared writable temporary directory.

Trailing slash example (dry-run reasoning, not measured output):

```text
small-source/  -> sync-stage/records.csv       (contents)
small-source   -> sync-stage/small-source/records.csv (directory itself)
```

Check `sync-stage` empty on server console or locally, inspect source manifest again, then set a Bash array for common flags. Path B sets receiver spec and wrapper; Path A uses a local path and `--no-whole-file` to permit delta transfer despite local rsync normally defaulting to whole-file transfer. Do not combine branches. Both use a single fixed destination. The `--` ends option parsing. `--bwlimit=512` targets 512 KiB/s for rsync socket data (not a hard wire cap). Review `rsync --help` and installed manuals first.

```bash
COMMON=(-rpt --partial-dir=.rsync-partial --bwlimit=512 --itemize-changes --stats)
# Path B only:
TRANSPORT=(-s -e "$LAB_DIR/ssh-transport")
SYNC_DST="lab-baseline:$RX/sync-stage/"
REC_DST="lab-baseline:$RX/recovery-stage/"
```

For Path A instead:

```bash
COMMON=(-rpt --partial-dir=.rsync-partial --bwlimit=512 --itemize-changes --stats)
TRANSPORT=(--no-whole-file)
SYNC_DST="$RX/sync-stage/"
REC_DST="$RX/recovery-stage/"
```

Each transfer requires a preceding reviewed dry run for that exact immutable source and destination. Use `--dry-run` and itemized output. Dry run does not actually send file contents and does not prove permission, storage or network stability; output can change between preview and execution if another writer intervenes. Review actual output before proceeding, not just exit zero. No unexpected file, nested source directory, deletion or special file may appear. `>f+++++++++ records.csv` is an illustrative new-file itemization, not a fixed output requirement; direction characters and metadata depend on versions.

```bash
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    --dry-run -- small-source/ "$SYNC_DST"
rc=$?
printf 'initial_dry_run_exit=%s\n' "$rc"
```

When dry run passes and the destination remains private and unchanged:

```bash
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    -- small-source/ "$SYNC_DST"
rc=$?
printf 'initial_sync_exit=%s\n' "$rc"
```

Independently verify the result on receiver console (or local Path A): exactly `records.csv`, size 13, mode 600, correct owner, expected mtime within filesystem precision, SHA-256 matching small-v1. Section 13 supplies a stronger general verifier; do not publish until it passes. If a partial directory or other file remains, inspect and stop, not delete blindly. A successful file transfer can leave other files untouched; exact file-set verification catches this.

Rerun the same dry run from the stable source after validating bytes. Expected: no file-content updates, although metadata differences can occur. Record actual output. Never interpret a dry run's byte-transfer statistics as actual transferred payload. The original SCP/SFTP copies and source remain untouched by this sync.

## 11. Guided activity F — changed version and incremental sync

Use the separate `changed-source/records.csv` and its preexisting `small-v2` manifest. It has the same size as small-v1; verify a different digest. Observe how quick-check can miss a changed file when size and mtime agree. In an ordinary lab, source timestamps may or may not coincide; do not manufacture misleading evidence. The **required** changed-version run uses `--checksum` so it does not rely on timestamp differences. This deliberately updates only the private `sync-stage`, never `scp-stage`, SFTP results, previous published versions or original source. An unchanged-file result does not establish hash equality unless independently verified.

```bash
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    --checksum --dry-run -- changed-source/ "$SYNC_DST"
rc=$?
printf 'changed_dry_run_exit=%s\n' "$rc"
```

Review itemized changes: only expected `records.csv` and applicable directory/file metadata may change; no deletion. After reviewing, confirm the receiver still contains only the known version, then execute:

```bash
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    --checksum -- changed-source/ "$SYNC_DST"
rc=$?
printf 'changed_sync_exit=%s\n' "$rc"
```

Compare actual receiver bytes and SHA-256 to small-v2, not the small-v1 oracle. Recheck `scp-stage` against small-v1. Compare mtime and mode. Repeat a checksum-enabled dry run on the unchanged v2 and record whether file-content transfer is requested. The term incremental refers to selective file/block updates, not guaranteed tiny traffic for every file. A 13-byte file might be transferred wholly. For larger files, matching blocks may reduce payload, with CPU and disk-read trade-offs. Do not report measured savings without actual statistics. Hash-based selection may be expensive on large datasets because both ends must read files. Compression may be wasteful for already compressed artifacts. All such optimization is outside this small lab's measurements.

## 12. Guided activity G — controlled interruption and recovery

This activity is optional if the 4 MiB fixture or admitted receiver cannot be prepared, but the live recovery gate remains pending if skipped. This is not a network fault experiment. Never unplug a network interface, change routes/firewalls, kill unrelated jobs or deliberately exhaust disk. The only interruption is a signal to your own bounded foreground transfer. Confirm receiver `recovery-stage` empty, source manifest valid, sufficient free space, no concurrent transfer or stale partial. Same flags and source version must be used for recovery. The local fallback explicitly uses `--no-whole-file`, because whole-file mode may discard a partial basis rather than reuse it. Record actual rsync versions and exact flags.

```bash
(cd recovery-source && sha256sum --strict -c ../control/recovery-v1.sha256)
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    --dry-run -- recovery-source/ "$REC_DST"
rc=$?
printf 'recovery_dry_run_exit=%s\n' "$rc"
```

After valid source checksum, exit zero and a reviewed dry run, execute exactly one deliberately interrupted attempt. `timeout --signal=INT` asks the owned command process group to stop; `-k` adds a bounded termination grace. The shell from which it is run remains separate. A local exit 124 typically means the deadline was reached; forced termination may yield another status, and a fast complete transfer could return zero. Do not fabricate an interrupted result if it completed. This automatic signal is the equivalent of a controlled interruption of the owned foreground command, not network failure. The rsync session must be your own; review remote process behavior on console before continuing.

```bash
timeout --signal=INT -k 2s 2s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    -- recovery-source/ "$REC_DST"
rc=$?
printf 'interrupted_attempt_exit=%s\n' "$rc"
```

On the server console or Path A receiver, after confirming no owned transfer is still running:

```bash
find "$RX/recovery-stage" -mindepth 1 -maxdepth 2 -printf '%y %P %s bytes\n'
```

Record what exists, including `.rsync-partial/model-demo.bin` if present. This is a known private partial directory, not a publishable file. Record the actual length and, if useful, digest of the partial file in private notes. Do not assume the partial byte count equals a resume offset. If a final file exists, independently validate it; if it is complete and the interrupted attempt did not interrupt, mark controlled interruption not demonstrated. Do not repeat merely to get a preferred outcome. If unexpected links, files, names or still-running processes appear, stop and escalate through the recovery console. A local timeout is not proof the remote process ended. No manual padding or appending of the partial.

Before retrying confirm the source is unchanged by comparing against original manifest. Dry-run the same flags again; if valid and approved, rerun once with a normal deadline. If the source changed, abort, do not reuse old partials or manifest; choose a separate approved version/path in a subsequent admitted run. Review whether a partial basis was available but do not rely on dry-run statistics to claim matching blocks.

```bash
(cd recovery-source && sha256sum --strict -c ../control/recovery-v1.sha256)
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    --dry-run -- recovery-source/ "$REC_DST"
rc=$?
printf 'recovery_retry_preview_exit=%s\n' "$rc"
```

Only after all prior checks:

```bash
timeout -k 2s 30s rsync "${COMMON[@]}" "${TRANSPORT[@]}" \
    -- recovery-source/ "$REC_DST"
rc=$?
printf 'recovery_retry_exit=%s\n' "$rc"
```

Observe `Literal data`, `Matched data`, file-transfer count and bytes sent/received from actual `--stats` output if provided. Matched bytes are data reused in reconstruction under the algorithm; bytes sent includes protocol overhead and is not necessarily physical wire traffic. If matched data > 0 and the verified destination had only a known partial basis, the observation supports reuse in this particular run. It does not prove exact offset continuation or future performance. If matched data is zero or absent, label restart or reuse unverified; correct recovery with a full retransmission is still useful, but do not mark a reuse-specific gate passed. A partial directory may disappear after successful reconstruction; check actual state. Require final size 4,194,304, exact file count and full trusted digest. Stop after one retry if nonzero or invalid. Preserve evidence and do not publish. Rsync's `--append-verify` is intended for appropriate growing files, not general-purpose repair of a mismatched version. This lab never uses it.

## 13. Guided activity H — independent verification of receiver artifacts

The receiver checksum is independent of rsync's selection and transfer checks. The following provided verifier binds the expected version, allowed filename and size, rejects unexpected entries and unsafe types, and checks a trusted manifest. It also supports the deliberately different SFTP basename. Its design assumes an exclusive owned directory and no concurrent changes or links in path ancestors. It is not a hostile-filesystem sandbox. It reads at most the approved 4 MiB. Review the script and create it as `verify-stage.py` in the client workspace. In the remote branch, place an exact reviewed copy in receiver `control/` using the server console (or approved file transfer and independently compare its hash). Carry only the required trusted TSV manifests using the same admitted route, confirm their hashes from the client through the independent console before trusting them, and compare their intended rows. Do not overwrite existing control files. These are small control artifacts; count any transfers as a separate bounded verification scenario. Never copy raw SSH credentials. Local branch simply refers to the existing client manifests.

```python
import csv
import hashlib
import os
import re
import stat
import sys
from pathlib import Path

SPECS = {
    'small-v1': ('records.csv', 13),
    'small-v2': ('records.csv', 13),
    'recovery-v1': ('model-demo.bin', 4194304),
}

def require(test, message):
    if not test:
        raise ValueError(message)

def verify(version, manifest, stage, rename=None):
    require(version in SPECS, 'unknown version')
    name, size = SPECS[version]
    allowed = rename if rename is not None else name
    require(rename is None or (version == 'small-v1' and rename == 'records-sftp.csv'),
            'unexpected destination name')
    m = Path(manifest)
    require(m.is_file() and not m.is_symlink(), 'manifest must be a regular file')
    require(m.stat().st_size <= 2048, 'manifest exceeds limit')
    with m.open(encoding='ascii', newline='') as f:
        reader = csv.reader(f, delimiter='\t')
        rows = list(reader)
    require(len(rows) == 2 and rows[0] == ['version', 'path', 'bytes', 'sha256', 'created_utc'],
            'unexpected manifest shape')
    row = rows[1]
    require(len(row) == 5 and row[:3] == [version, name, str(size)],
            'manifest version/name/size mismatch')
    require(re.fullmatch(r'[0-9a-f]{64}', row[3]) is not None, 'invalid digest field')
    require(re.fullmatch(r'\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z', row[4]) is not None,
            'invalid timestamp format')
    directory = Path(stage)
    ds = directory.lstat()
    require(stat.S_ISDIR(ds.st_mode) and ds.st_uid == os.getuid(), 'unsafe directory')
    require(stat.S_IMODE(ds.st_mode) & 0o077 == 0, 'directory not private')
    require(sorted(p.name for p in directory.iterdir()) == [allowed], 'unexpected file set')
    p = directory / allowed
    s = p.lstat()
    require(stat.S_ISREG(s.st_mode) and s.st_nlink == 1, 'not an ordinary single-link file')
    require(s.st_uid == os.getuid() and stat.S_IMODE(s.st_mode) == 0o600, 'owner or mode mismatch')
    require(s.st_size == size, 'file size mismatch')
    with p.open('rb') as f:
        digest = hashlib.file_digest(f, 'sha256').hexdigest()
    after = p.stat()
    require((s.st_ino, s.st_size, s.st_mtime_ns, s.st_ctime_ns) ==
            (after.st_ino, after.st_size, after.st_mtime_ns, after.st_ctime_ns), 'file changed during verification')
    require(digest == row[3], 'SHA-256 mismatch')
    print(f'VERIFIED {version} count=1 bytes={size} sha256={digest}')
    return digest

if __name__ == '__main__':
    try:
        if len(sys.argv) not in (4, 5):
            raise ValueError('usage: verify-stage.py VERSION TRUSTED_MANIFEST STAGE [records-sftp.csv]')
        verify(*sys.argv[1:])
    except (OSError, ValueError, UnicodeError) as e:
        print(f'REJECTED: {e}', file=sys.stderr)
        sys.exit(1)
```

Use Python 3.11 or later for `hashlib.file_digest`; if unavailable, record helper incompatibility and use reviewed GNU SHA-256 and exact inventory manually, not an untested replacement. The timestamp field is format-checked, not independently authenticated. The verifier assumes a trusted manifest. A valid-looking replacement digest is not trusted merely because it is syntactically valid. The full digest comparison, count, size and mode must pass, with metadata and source-version checks recorded separately.

Remote console from `$RX` (after control files are independently verified):

```bash
python3 control/verify-stage.py small-v1 control/small-v1.tsv scp-stage
printf 'scp_stage_verify_exit=%s\n' "$?"
python3 control/verify-stage.py small-v1 control/small-v1.tsv sftp-stage records-sftp.csv
printf 'sftp_stage_verify_exit=%s\n' "$?"
python3 control/verify-stage.py small-v2 control/small-v2.tsv sync-stage
printf 'sync_stage_verify_exit=%s\n' "$?"
```

For the recovery stage:

```bash
python3 control/verify-stage.py recovery-v1 control/recovery-v1.tsv recovery-stage
printf 'recovery_stage_verify_exit=%s\n' "$?"
```

Path A from client workspace, use the same checks for executed stages only:

```bash
python3 verify-stage.py small-v1 control/small-v1.tsv "$RX/scp-stage"
python3 verify-stage.py small-v2 control/small-v2.tsv "$RX/sync-stage"
```

And when recovery executed:

```bash
python3 verify-stage.py recovery-v1 control/recovery-v1.tsv "$RX/recovery-stage"
```

Record all statuses. Check source digest with `sha256sum -c` separately using the reviewed fixed-name checksum file. For Path B, download final recovery file and changed CSV to new `roundtrip/recovery-restored.bin` and `roundtrip/sync-restored.csv` only after checking both names absent, including dangling symlinks. Example one verified source:

```bash
[[ ! -e roundtrip/recovery-restored.bin && ! -L roundtrip/recovery-restored.bin ]] || exit 1
timeout -k 2s 30s scp -B -p -l 4096 -F "$SSH_CONFIG" \
    "lab-baseline:$RX/recovery-stage/model-demo.bin" ./roundtrip/recovery-restored.bin
rc=$?
printf 'recovery_download_exit=%s\n' "$rc"
```

Only if transfer succeeded, compare exact bytes to `recovery-source/model-demo.bin` using `cmp`. For the changed CSV, use `lab-baseline:$RX/sync-stage/records.csv` as the single remote source and `./roundtrip/sync-restored.csv` as the new local destination, with the same reviewed flags and deadline; compare it with `changed-source/records.csv` after exit zero. Path A copy each to a new owned local round-trip path with `cp -p` and compare; record as local copy only. Require independent comparison from the original source and not between two destination copies alone. Any missing prerequisite means pending; any observed mismatch means failure, not pending. Do not equate an observed exit zero from one utility with success of the whole pipeline.

## 14. Guided activity I — reject corruption and publish a verified version

Perform the negative test on the receiver (server console or local Path A). First verify the good small-v1 source copy and its expected digest, ensure `bad-stage` empty (if the earlier missing-source test left a file, stop and inspect/clean only that owned file first), and copy the valid received file into `bad-stage/records.csv` with private mode and preserved metadata. Do not mutate any source, manifest or good stage. From the receiver root, which is `$RX`:

```bash
cd "$RX" || exit 1
[[ ! -e bad-stage/records.csv && ! -L bad-stage/records.csv ]] || exit 1
cp -p -- scp-stage/records.csv bad-stage/records.csv
```

Check status, size and digest. Then deliberately replace exactly one byte in the disposable copy; the source and good stage are unchanged. `dd` is used with bounded count and `conv=notrunc` so it does not truncate the file. The final byte index is not used: offset 11 is the `5` byte of the CSV.

```bash
printf '9' | dd of=bad-stage/records.csv bs=1 seek=11 count=1 conv=notrunc status=none
printf 'corruption_injection_exit=%s\n' "$?"
stat -c 'size=%s' bad-stage/records.csv
sha256sum scp-stage/records.csv bad-stage/records.csv
```

Expected both lengths 13, different digests. Use the same trusted `small-v1` TSV and verifier against bad-stage. On Path B `control/verify-stage.py` and `control/small-v1.tsv` are in the receiver; on Path A invoke the client script and manifest using `$LAB_DIR` absolute paths. Expected status 1 with SHA-256 mismatch. Recheck the good stage and existing manifest. No corrupted result may be published, even when its length, mode and filename are correct. Negative tests are successful learning evidence only when the intended failure is actually demonstrated, not just any nonzero exit.

For publication, first establish verified baseline `published-v0` from the good SCP stage (local copy in fallback). Then publish recovery result as `published-v1` only if it passed its full verification and round-trip checks. If recovery pending, do not publish v1. This uses a private same-parent directory rename, not a copy-and-delete move across filesystems. It assumes exclusive access to the parent; if another writer could create the destination or change the stage between check and rename, stop. A simple absence check followed by rename is not a concurrency-safe no-replace primitive. A namespace rename may be atomic under the stated same-filesystem conditions, but does not establish crash durability, distributed atomicity or transactional backup.

Use this provided script `publish-version.py` in the same directory as the trusted `verify-stage.py`. Save and review it under the receiver control directory for Path B or client root for Path A. Both `stage` and `destination` are hard-coded by version. The caller supplies the admitted receiver root and the trusted manifest path. `os.rename` fails on cross-device moves rather than falling back to copy. Do not run if the parent is not exclusively controlled or contains nested mounts. The corrupt `bad-stage` is deliberately not an allowed publication source.

The script invokes the supplied verifier using the same Python interpreter without a shell and checks the destination again just before renaming.

```python
import os
import stat
import subprocess
import sys
from pathlib import Path

VERSIONS = {
    'small-v1': ('scp-stage', 'published-v0'),
    'recovery-v1': ('recovery-stage', 'published-v1'),
}

def require(condition, reason):
    if not condition:
        raise ValueError(reason)

try:
    if len(sys.argv) != 4 or sys.argv[1] not in VERSIONS:
        raise ValueError('usage: publish-version.py VERSION TRUSTED_MANIFEST RECEIVER_ROOT')
    version, manifest, root_name = sys.argv[1:]
    root = Path(root_name)
    s = root.lstat()
    require(stat.S_ISDIR(s.st_mode) and s.st_uid == os.getuid(), 'unsafe receiver root')
    require(stat.S_IMODE(s.st_mode) & 0o077 == 0, 'receiver not private')
    stage_name, final_name = VERSIONS[version]
    stage, final = root / stage_name, root / final_name
    require(not os.path.lexists(final), 'publication destination already exists')
    verifier = Path(__file__).resolve().with_name('verify-stage.py')
    subprocess.run([sys.executable, str(verifier), version, manifest, str(stage)],
                   check=True, timeout=5)
    require(stage.stat().st_dev == s.st_dev, 'cross-filesystem publication refused')
    require(not os.path.lexists(final), 'publication destination already exists')
    os.rename(stage, final)
    require(not os.path.lexists(stage) and final.is_dir(), 'publication postcondition failed')
    subprocess.run([sys.executable, str(verifier), version, manifest, str(final)],
                   check=True, timeout=5)
    print(f'PUBLISHED {final_name}')
except (OSError, ValueError, subprocess.SubprocessError) as e:
    print(f'PUBLICATION NOT VERIFIED: {e}', file=sys.stderr)
    sys.exit(1)
```

Do not treat a post-rename verification failure as an automatic rollback: state may be unknown; keep prior version untouched, ensure no consumer is attached, inspect both names and escalate. The demonstration never attaches a live consumer. From server root with trusted manifest:

```bash
python3 control/publish-version.py small-v1 control/small-v1.tsv "$RX"
rc=$?
printf 'baseline_publication_exit=%s\n' "$rc"
```

Path A use `python3 "$LAB_DIR/publish-version.py" small-v1 "$LAB_DIR/control/small-v1.tsv" "$RX"` instead. Verify `published-v0` separately using verifier. Repeat with recovery-v1 and appropriate manifest only after recovery stage and round-trip are valid. Record actual status and verify `published-v0` remains unchanged. Repeat the publication command once against the **same** v0 (after confirming the version directory exists and source stage no longer exists), expecting refusal. Verify baseline digest and filename again; do not create new stage for this negative test. Existing output must not be overwritten. Retain the published versions inside the private receiver until reviewer/retention decision. These directories are lab releases, not backups until recovery and retention are established.

## 15. Troubleshooting, trade-offs and fallback evidence

| Symptom | Plausible explanation | Next safe discriminator |
|---|---|---|
| SCP exits nonzero before copying | Missing source, host trust, auth, connection or path problem | Inspect exact source and classified diagnostic; preserve trust |
| SCP works, SFTP batch fails | Batch path, subsystem/policy, output collision, auth state | Check exact command at failure, owned partial outputs, versions; do not disable strict checking |
| SFTP works, rsync fails | Missing remote rsync, restricted shell, wrapper or argument incompatibility | Verify remote version through approved fixed command and effective SSH profile |
| rsync preview shows extra nesting | Source trailing slash differs | Inspect source and destination contract; correct before live action |
| Equal size and mtime, different digest | Quick check skipped changed bytes | Compare trusted digests, use checksum-based selection in private stage |
| Transfer interrupted; partial absent | No data received before interrupt, cleanup behavior, version/option or whole-file mode | Inspect actual receiver and statuses; retry from unchanged source only once |
| Transfer interrupted; partial present | Incomplete basis retained | Verify no process remains and unchanged source; rerun same scoped transfer |
| Checksum fails despite size match | Corruption, wrong version, wrong file, manifest not trusted | Reject publication, compare independent source, inspect paths |
| Hash matches but extra file exists | Digest checked only selected file | Reject unexpected file set; do not publish |
| Publication fails | Existing version, permissions, cross-filesystem or post-verification failure | Inspect both names and previous valid version, preserve evidence; never force overwrite |

Example **simulated** observations (not execution results): initial upload exit 0, receiver 13 bytes; interrupted recovery exit 124, `.rsync-partial/model-demo.bin` exists with 900,000 bytes; retry exit 0, matched data reported 800,000 bytes and final length 4,194,304 bytes; SHA-256 matches original. The conclusion is a recovered valid file with evidence of matched-block reuse in this hypothetical run. It does not prove resumption from offset 900,000. If no matched data is shown, the proper conclusion is verified final integrity with reuse unverified. If a tool is unavailable, analyse the examples and state what measurements remain missing. Do not invent an exit status, remote timestamp, fingerprint or saved byte count.

SCP's simple interface is useful for a small one-off copy, SFTP for controlled interactive or batch file operations, and rsync for repeated synchronization and potentially efficient recovery. Metadata requirements differ across environments. A full-file checksum costs I/O and CPU but catches a wrong file missed by size/time. Keeping partial files helps recovery but consumes space and requires trust in the staging directory. A safe publication step separates producer completion from consumer visibility; multi-writer and distributed storage semantics belong to later roadmaps. Secure transport protects bytes in transit; it cannot correct an untrusted source or authorize an artifact for execution.

## 16. Independent activities (no complete solutions supplied)

Complete these from a fresh admitted workspace or reason on the simulated dataset when a live environment is unavailable. Do not reuse a good destination for a destructive test. Record independent observations and justify conclusions; guided completion alone is not mastery.

1. **Transfer contract:** Draw source, staging, verified version, consumer and trust boundaries. Choose a fixed file set, metadata contract, limits, and a manifest before copying. Explain why a manifest generated from receiver bytes alone is circular validation.
2. **Space in basename:** Create a separate small fixture with one filename containing a space. Devise a reviewed manifest naming policy and rsync `-s` plus wrapper workflow. Keep trusted directory paths fixed; demonstrate correct quoting on the admitted branch without wildcards or shell interpolation. Explain why Bash quotes and SFTP command quotes are different languages. Do not force the fixed-name verifier to accept arbitrary paths; design a separately constrained verifier for this variant.
3. **Version collision:** Construct two 13-byte files of different content with equal mtimes in a new private sandbox. Compare ordinary dry-run and checksum dry-run; explain what each proves and verify bytes independently. Never modify the guided source or its manifest.
4. **Negative transfer:** Classify an instructor-supplied failed transfer observation, distinguish a missing source from a denied destination and host verification failure. Choose one permitted negative test in the owned private staging area, preserve prior result and record exact exit status. No password guessing or permission weakening.
5. **Recovery:** Design a one-interruption experiment respecting the 4 MiB/512 KiB/s limits. Predict partial behavior, measure actual state, recover or report pending, and explain matched vs literal data. Do not blindly append to a mismatched prefix.
6. **Independent integrity:** In a disposable copy, change one byte without changing size and demonstrate trusted digest rejection. Then introduce one unexpected harmless file in another disposable stage and show why a single valid checksum is insufficient. No publication of either.
7. **Publication and continuity:** Draw the states from new → staging → verified → published, including rejected and unknown outcomes. Propose a safe response to an already existing version and a failed post-rename check. Verify previous version stays unchanged; explain why a successful rename is not crash durability.
8. **Engineering choice:** Given a 13-byte CSV, repeated dataset update and interrupted dummy checkpoint, choose SCP, SFTP or rsync and justify based on scope, tool availability, safety, cost and verification. Identify which evidence would be needed for a real remote workflow if using the local fallback.

## 17. Deliverables and independent verification

Produce the roadmap artifacts `transfer-manifest`, `transfer-log`, and `recovery-notes`. Proposed formats: `transfer-manifest.tsv` (sanitized version/path/size/digest/time inventory), `transfer-log.md` (sanitized operation results), and `recovery-notes.md` (interruption, recovery, safety and publication decisions). Keep working control manifests separately. Include actual/simulated/pending classification for each entry. Record UTC timestamps, tools/versions, approved environment tier, source and receiver labels, relative filenames, before/after counts, actual exits, hash comparison, metadata, expected vs actual, hypotheses, verification and cleanup. Do not publish private SSH configuration, host pins, credentials, agent sockets, private paths, actual hostnames/IPs, unredacted command history, full transfer/debug logs or sensitive data. Public keys may be identifying; do not include them unnecessarily. Only synthetic payload digests belong in shared evidence.

Use a blank table for your observations, not a supplied solution:

| Operation | Evidence kind | Expected | Actual | Exit | Independent check | Verdict/limitation |
|---|---|---|---|---|---|---|
| SCP upload and round trip | | | | | | |
| SFTP put/get | | | | | | |
| Rsync dry-run and initial | | | | | | |
| Changed version | | | | | | |
| Interrupt | | | | | | |
| Recovery | | | | | | |
| Corrupt stage | | | | | | |
| Publish and existing-version refusal | | | | | | |
| Cleanup | | | | | | |

Provide a separate evidence checksum for the three report artifacts after you have created and reviewed them in `$LAB_DIR/evidence`. Do not checksum or bundle private credentials or raw logs. Run from the client workspace, ensuring the files are ordinary owned private files and not symlinks. The output manifest lists only these fixed names.

```bash
(
    cd "$LAB_DIR/evidence" || exit 1
    umask 077
    set -o noclobber
    sha256sum -- transfer-manifest.tsv transfer-log.md recovery-notes.md > evidence.sha256
)
```

Check creation status; then:

```bash
(cd "$LAB_DIR/evidence" && sha256sum --strict -c evidence.sha256)
rc=$?
printf 'evidence_verification_exit=%s\n' "$rc"
```

An independent reviewer should compare the report to the exact actual commands and source/receiver manifests, verify the same fixed filenames/counts, repeat positive/negative tests from a fresh lab as authorized, and independently recalculate digest for one file. A matching evidence checksum does not make claims true. Missing live environment is pending rather than a pass. Use the learner's own evidence, not this lab's hypothetical results. Do not rerun destructive tests against the existing valid release.

## 18. Cleanup, rollback and recovery

First confirm every owned transfer has terminated on both sides; no background transfer from a timed-out SSH connection may remain unnoticed. Record final verified version(s), original source hashes and cleanup status. If any publication outcome is unknown, inspect before retrying; do not remove evidence required for recovery. Keep the previous valid version, trusted manifests and sanitized report for review. Use the independently available console for remote cleanup. Stop only the dedicated agent started for this lab, after it is no longer required and no downstream user depends on it; follow the Lab 04 lifecycle. Do not revoke or delete baseline credentials needed by downstream labs. If an additional temporary authorization was explicitly provisioned for this lab, follow Lab 04's alternate-access and precise revocation sequence rather than broad key removal. No SSH server settings are changed by this lab.

Review exact files using `find "$RX" -mindepth 1 -maxdepth 3 -printf '%y %P\n'` in the admitted receiver environment. Do not remove published versions or unrelated data. After report/retention review, delete only owned test output paths that you individually confirm exist and are ordinary files in the expected private directory. Example: remove the corrupt copy and then its now-empty directory; do not use `rm -rf`.

```bash
cd "$RX" || exit 1
# Confirm this is the exact owned corrupt copy before removal.
[[ -f bad-stage/records.csv && ! -L bad-stage/records.csv && -O bad-stage/records.csv ]] || exit 1
rm -- bad-stage/records.csv && rmdir -- bad-stage
```

If `.rsync-partial/model-demo.bin` remains, confirm no active transfer, correct source version, exact owned path and retention decision. If no further recovery is approved, remove only that file and then the empty partial directory using `rmdir`; do not recursively erase an unknown directory. Remove other exact test files only after review, and empty directories with `rmdir`. Retain `published-v0`/`published-v1` and their trusted manifests until approved disposal. Preserve `transfer-manifest`, `transfer-log`, `recovery-notes` and their evidence checksum. Verify no unexpected files and no ongoing owned transfers. Note any kept artifacts and their purpose. Local fallback cleanup is identical with local receiver path; no remote process or credential claims. If cleanup cannot be verified, mark pending and escalate. Recovery here is from transfer interruption, not host failure or backup restoration. A local or remote copy is not automatically a resilient backup.

## 19. Laboratory acceptance and mastery gate

All mandatory applicable safety gates must pass before mastery is recorded. A skipped tool or missing remote VM is **pending**, not a pass. An actual unexpected or invalid result is **failed** until corrected and independently re-tested. Unauthorized access, leaked credentials, unsafe overwrite/delete, disabled host verification, fabricated evidence or publication of a corrupted artifact vetoes acceptance irrespective of other results.

| Gate | Required observable evidence |
|---|---|
| G1 — Admission | Authorized private scope, tools/versions, ordinary user, capacity, exclusive stages and recovery console; valid existing SSH trust for Path B |
| G2 — Source manifest | Exact 13-byte source, independent SHA-256, fixed version/path/size, recovery fixture bounded if executed |
| G3 — SCP | Fresh verified authentication, upload/download and expected negative missing-source observation, remote hash/count/mode and round-trip cmp |
| G4 — SFTP | Reviewed batch, distinct filenames, successful put/get, destination size/digest and independent cmp |
| G5 — Rsync initial | Reviewed dry run, intended trailing slash, no deletion, actual transfer, receiver verified |
| G6 — Incremental sync | Separate changed version, checksum-aware reviewed update, actual v2 digest, prior v1 unchanged |
| G7 — Interruption and recovery | One owned interruption, observed status and partial state or explicit absence, unchanged source, bounded retry, full receiver verification; reuse only claimed if supported |
| G8 — Corruption and metadata | Correct size/mode/count, corrupt copy rejected, trusted manifest and good copy unchanged |
| G9 — Publication | Verified new unique version, existing-version refusal, prior valid version preserved, no corrupted stage published |
| G10 — Independence | Complete independent activities applicable to environment, explain trade-offs and diagnostics without solution prompts |
| G11 — Evidence and cleanup | Sanitized artifacts and independent evidence manifest, actual termination/cleanup and retained outputs documented |

Path A may pass local components of G2, G5–G9 and G11 and portions of G10 when actual evidence supports them, but not G3/G4 or remote portions of other gates. Do not mark the overall lab mastered without the mandatory live remote evidence. A recovery branch that was not executed is pending. If no partial is retained despite a verified controlled interruption, document that actual result and demonstrate a safe full restart and final verification; do not claim delta reuse. If the command completed before interruption, the interruption gate is not demonstrated. Evidence must include the status, receiver inventory, independent source/destination digest, round-trip comparison, prior release check and cleanup. Ask a reviewer to rerun within a fresh authorized fixture and challenge your reasoning about every claim. This lab is not a certification of production readiness.

## 20. Downstream handoff

Retain the sanitized transfer evidence for [Project 02 — Resumable dataset and model artifact transfer workflow](../Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md). The project will extend versioned artifacts, safe publication and independent verification into an integrated engineering workflow; the lab does not supply a complete project solution. The next scheduled practical activity is [Lab 06 — SSH tunnel to private local demo service](06-ssh-tunnel-to-private-local-demo-service.md). It requires independently verified SSH access and explicit forwarding permission; the no-forwarding baseline profile used here must not be modified casually. Use a separately approved profile and revalidate all trust/admission conditions. Continue to [Lab 07 — Remote session reconnection and job recovery](07-remote-session-reconnection-and-job-recovery.md) only in its scheduled order. Transfer recovery and session persistence are different mechanisms. Return to the prior transfer lessons or the upstream permissions and data-integrity topics if a gate remains unresolved. Do not proceed on the assumption that remote mastery has been demonstrated by the local fallback.
