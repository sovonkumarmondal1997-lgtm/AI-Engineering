# Rsync over SSH: incremental transfer and resume

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`  
**File:** `23-rsync-over-ssh-incremental-transfer-and-resume.md`  
**Suggested study:** 4–6 hours, including local practice; complete the remote gate separately in approved private VMs.

## 1. Purpose, prerequisites and learning outcomes

Moving a dataset once is a copy problem. Maintaining a second copy as a source changes is a synchronization problem. Imagine a workstation holding a model artifact and a remote engineering server holding an older verified version. If the complete file is copied after every small change, network traffic, transfer time and potentially metered egress increase. Rsync can avoid sending unchanged files and, in suitable transfer modes, reuse matching portions of changed files. It is not an automatic distributed database, a version-control system or a guarantee that a copied artifact is trustworthy.

Reuse Module 02 for local rsync, file permissions, metadata, backup and checksums; Module 01 for quoting, exit statuses and process controls; Module 03 for text processing; SC04 Lessons 17–21 and 27 for host trust, dedicated identities, reviewed SSH configuration, remote shell interpretation and diagnostics; and Lesson 22 for SCP/SFTP transfer, destination safety and artifact verification. Before attempting a remote operation, complete Lab 04's actual SSH access verification in an authorized private environment. Do not change SSH credentials or server settings in this lesson. Lab 05 later combines SCP, SFTP and rsync; this file teaches synchronization and recovery, not a second complete lesson on backups or SSH configuration.

By the end, independently explain the two endpoint processes and their transport; predict paths with and without a trailing slash; distinguish quick-check, delta matching and independent verification; design exclusions and a dry run; perform full and changed-file transfers; preserve permitted metadata; inspect a partial transfer and recover from an immutable source; diagnose failures without deleting valuable data; estimate bandwidth and storage needs; and produce evidence of the final intended bytes. Work through §§2–8 before executing §10, then attempt §§11–13 only if the live gate is available. No GPU, public endpoint, paid service or real dataset is needed.

## 2. What rsync over SSH is and how it works

`rsync` is a user-space file synchronization program. A source operand identifies the tree or files to examine; a destination operand identifies where to reconstruct the selected content. An ordinary invocation is one-way: it does not reconcile simultaneous edits to both trees. Treat the source as authoritative for the intended version and protect the destination from concurrent changes. A second invocation can inspect the same source and destination and select fewer files. A retained destination-only file is not necessarily evidence of a failed sync; without a deletion policy, extra files generally remain.

With a single-colon remote operand and an explicitly selected SSH remote shell, the local rsync starts an SSH client, which requests execution of a compatible remote rsync program. The remote program is not merely a general SFTP subsystem. It must be installed, executable under the authorized account and compatible with the negotiated rsync protocol and required options. A restricted SFTP-only account can therefore permit SFTP but deny rsync. For an upload the local process is the sender; for a pull the remote process is the sender. Receiver and generator roles operate on the receiving side, though their process arrangements and implementation details vary by version.

```text
LOCAL WORKSTATION                             VERIFIED PRIVATE SERVER
payload/ (source)                              stage-in/ (destination)
       |                                                 ^
       v                                                 |
rsync sender <---- basis block signatures ------- receiver/generator
       +-------------- source file list --------------->+
       |                                                 ^
       +---- literal bytes + basis references ----------+
       |                                                 |
  local rsync <=== SSH protected channel over TCP ===> remote rsync
   local SSH client                              sshd / authorized shell
       |                                                 |
 source reference manifest                     reconstructed candidate
       +---------- independent digest comparison --------+
```

The diagram is logical, not a packet trace or an exact message chronology. SSH authenticates the server, establishes protected transport and authenticates the user; TCP, routing, name resolution and kernel sockets support the transport. Rsync performs file-list exchange, selection, comparison, reconstruction and metadata operations above it. SSH does not independently validate your dataset version or ensure that the remote path is appropriate. Rsync cannot bypass filesystem ownership, quota or service policy. Use the already reviewed `lab-ssh.conf`, verified host key and authorized account. Do not run either endpoint with blanket `sudo` or weaken the host-key gate to make a transfer work.

Distinguish a remote-shell operand `lab-server:stage-in/` from daemon forms such as `host::module` and `rsync://host/module`. The latter refer to daemon-module access, with different configuration and transport assumptions; they do not inherently provide SSH encryption. This lesson uses only the approved single-colon SSH form and local path forms. Do not start a daemon, publish a listener, use an arbitrary internet host or switch to an unprotected protocol when authentication fails. Both remote operands in a single invocation are not the ordinary supported local-client workflow; stage an approved transfer separately instead.

## 3. Source and destination semantics

Read the command from left to right: options, source, destination. The final positional operand is the destination. Upload uses a local source and a remote destination; pull reverses these. The following forms are syntax illustrations, not commands to run without the admission checks in §9.

```text
rsync [OPTIONS] SOURCE DESTINATION
rsync -av -e "ssh -F /approved/lab-ssh.conf" payload/ lab-server:stage-in/
rsync -av -e "ssh -F /approved/lab-ssh.conf" lab-server:stage-in/ restored/
```

The relative remote path is normally relative to the remote process's starting directory (typically the authenticated user's home for the ordinary SSH arrangement). A restricted or forced command can change this. An absolute remote path starts with `/` in the remote filesystem's namespace. Confirm the account, working directory and exact resolved destination using the approved server console. A path may be different inside a chroot, container or mounted filesystem. An alias selects the configured endpoint; it is not an independent proof of identity.

A trailing slash on a source directory changes what is selected at the top level. With a pre-existing directory `stage-in/`, `payload/` transfers the contents, whereas `payload` transfers the named directory. Destination directory metadata can still be affected by archive mode. The destination slash and whether the destination exists also matter, particularly for one source item that could be interpreted as a rename. The lab always creates the destination directory first, then uses the destination slash.

```text
BEFORE
payload/                         stage-in/
  artifact.csv                    keep.txt
  notes.txt

SOURCE payload/                  SOURCE payload
stage-in/                        stage-in/
  keep.txt                         keep.txt
  artifact.csv                     payload/
  notes.txt                          artifact.csv
                                     notes.txt
```

Neither example requires deletion. Verify this layout locally with `--dry-run` and actual owned directories before doing it over SSH. A directory name with spaces requires quoting as one local argument; a literal colon in a local name can be misinterpreted as a remote operand, so use an explicit local relative or absolute path (e.g. `./report:part.csv`). Remote-path arguments may pass through additional interpretation depending on rsync and remote-shell versions. Keep lab names fixed and simple. Modern `--secluded-args` (`-s`, historically protect-args) changes how file operands and most options are delivered, but requires compatible endpoints and does not sanitize arbitrary commands, authorize paths or make all remote shell strings safe. Do not interpolate uncontrolled input into `-e`, `--rsync-path` or a remote command.

The roadmap's `-e "ssh -F $LAB_DIR/lab-ssh.conf"` is a single rsync argument containing a remote-shell command specification. Rsync interprets that specification into executable and arguments. Shell-quoting the outer string alone does not correctly encode every possible config pathname. For the live lab use only an independently reviewed path made of ASCII letters, digits, slash, underscore, period and hyphen, starting with `/`, with no whitespace or shell metacharacters. For general paths use an independently reviewed fixed wrapper that executes SSH with a correctly quoted explicit configuration path and forwards its received arguments without `eval`. The wrapper and `--rsync-path` are execution boundaries, not arbitrary user input fields. Never use a configuration copied from an untrusted repository without inspecting it, including `Include`, `Match exec`, proxy and command directives.

## 4. Internal synchronization mechanisms

There are three separate mechanisms, and confusing them is a frequent operational error.

**Selection (before sending file content).** Rsync compares file lists and usually considers regular-file size and modification time. Equal size and mtime can lead to skipping file content even when bytes differ. Other attributes can still be updated. Different timestamp granularity, preservation options and clock behavior affect comparison. `--checksum` (`-c`) changes the selection comparison: file sizes are checked and same-size candidates are compared using negotiated checksums. Reading the complete candidate files at both endpoints consumes disk I/O and CPU. It can help when timestamps are unreliable, but is not an independently established SHA-256 manifest. A no-change result is relative to the chosen selection rules and filter set, not proof of an exact replica.

**Delta reconstruction (for files selected for transfer).** A receiver may already hold a previous version (a basis). Conceptually the receiver divides basis data into blocks and sends short rolling-checksum values plus stronger block digests. The sender scans the source, using a rolling checksum to efficiently check successive windows without recomputing the weak checksum from scratch. A weak match is a candidate, not a proof; a stronger checksum check helps identify a matching block. The sender transmits block references for matched data and literal bytes for unmatched data. The receiver reconstructs the new file in source order. This can reuse data even if a matching region moved to a different offset. Exact block size, negotiated algorithms and protocol details depend on the version and options. A new file with no usable basis may need almost entirely literal data.

```text
Illustrative 4 equal blocks, not a measured block size:
old basis:  [ A ][ B ][ C ][ D ]
new source: [ A ][ X ][ C ][ D ]
message:   reference(A), literal(X), reference(C), reference(D)
receiver:  reads A,C,D locally; writes reconstructed A,X,C,D
```

If each block is 1 MiB, the ideal literal payload is 1 MiB and matched logical content is 3 MiB. This avoids 75% of the source file's logical content as literal data, but checksum sets, block references, SSH framing, metadata and acknowledgments also consume resources. Matching and reconstruction can require reading and writing large amounts of disk data even when network bytes are small. File selection, block matching and transfer checksums are different layers. By default rsync normally verifies each reconstructed transferred file with an internally negotiated whole-file checksum. That is an important correctness check but not independent provenance, and skipped files were not reconstructed. Do not disable transfer verification.

**Independent artifact verification (after the run).** Compute SHA-256 against a separately retained expected digest from a trusted immutable source. Compare lengths, exact bytes where feasible, names and expected metadata. Do not create the expected checksum by reading the candidate you are trying to validate. A correct SHA-256 establishes content equality to the expected digest with overwhelming practical confidence, not authorization, origin authenticity, malware absence or complete tree consistency. This also applies to model weights and datasets. Maintain a separately authorized reference and file inventory; an unexpected extra file is a policy decision, not a reason to turn on `--delete`.

Local-to-local rsync normally uses whole-file transfer for selected files. `--no-whole-file` (or `--no-W`) explicitly enables delta mode in the local lab, so it can demonstrate block reuse and partial-dir reuse without an SSH server. Whole-file mode can be faster on local storage or a fast LAN with expensive disk reads; delta mode may be valuable on slower links and similar large files. Do not equate `--checksum` with enabling the delta algorithm: one selects files, the other determines how selected bytes are transmitted. `--whole-file` can be explicitly requested in remote transfers too. Both local and remote rsync must support the selected options.

## 5. Command options and file-selection policy

| Option | Meaning and engineering consequence |
|---|---|
| `-a` / `--archive` | Equivalent to `-rlptgoD`: recursion, links, permissions, times, group, owner, devices/specials. Use ordinary accounts and regular synthetic files only. Not all metadata is included. |
| `-v` | Verbose output, not a full audit trail. |
| `-n` / `--dry-run` | Preview transfer actions without ordinary destination file updates; can still connect, authenticate, read metadata and evaluate remote-shell configuration. |
| `-i` / `--itemize-changes` | Identify selected content/metadata changes. Interpret the type and attribute positions. |
| `--stats` | Summarize selected files, logical literal and matched data, and protocol accounting. Not wire billing or physical disk metrics. |
| `-c` / `--checksum` | Check file contents for pre-transfer selection; adds I/O. |
| `--no-whole-file` | Force delta mode for the local demonstration; does not guarantee reuse. |
| `--exclude=PATTERN` | Exclude matching paths from the transfer's selected tree. Quote patterns. |
| `--progress` | Per-file progress, not completion proof. |
| `--info=progress2` | Overall progress view in supporting versions; denominator and counts can change during recursive discovery. |
| `--partial-dir=.rsync-partial` | Retain incomplete data under an isolated relative directory and allow later delta reuse. |
| `--partial` | Keep partial data, potentially under the intended destination filename. Prefer private partial-dir for the lab. |
| `-P` | Shorthand for `--partial --progress`; not equivalent to the safer isolated partial-dir by itself. |
| `--bwlimit=512` | Limit rsync transfer I/O to a nominal 512 KiB/s (verify installed version); not exact wire-rate or total duration control. |
| `--timeout=SECONDS` | Rsync I/O inactivity limit, not absolute elapsed duration; distinct from SSH ConnectTimeout. |
| `-z` / `--compress` | Compress transferred data as supported; CPU trade-off, often little gain for compressed model/data files. |
| `-e COMMAND` | Choose remote shell command specification. Use reviewed fixed SSH configuration. |
| `--delete` and related options | Destination-side removal based on selected source hierarchy. Prohibited in this lesson. |
| `--inplace` | Update the destination file directly, exposing partial updates; not appropriate for serving artifacts. Prohibited here. |
| `--append` / `--append-verify` | Specialized growing-file operations; not the general immutable-artifact recovery procedure. |

Archive mode does not include all possible ACLs, extended attributes, hard-link relationships, access times or creation times. Preservation of owner requires relevant privileges; ordinary receivers cannot set arbitrary ownership. Group preservation depends on permitted groups and filesystem behavior. ACL, ownership and modes can differ between environments. Archive mode can preserve symlinks as symlinks, and some options dereference links, bringing unintended data into scope. Before this lab, verify that the source/destination trees contain only the expected regular synthetic files and directories, no symlinks, special files, mount points or unrelated data. Source and destination directory modes are `0700`, files `0600`; verify after transfers, since archive mode can change destination permissions. A receiving account must have write and search access to the appropriate private directory. Do not recursively broaden permissions to solve an access failure.

`--exclude='*.tmp'` filters matching names; a quoted pattern is interpreted by rsync instead of being expanded by the local shell. `--exclude='/scratch/'` anchors a directory rule at the transfer root; that root depends on the source operand and its trailing slash. Directory-only patterns have a final slash. Include/exclude rules are evaluated in order and a matching rule can prevent descent into a directory. A later include cannot normally recover a child if its parent was excluded from traversal. Prefer a fixed small allowlisted tree over complex filters. Check the resulting inventory: exclusions intentionally change the set of transferred paths, and do not by themselves delete existing excluded files. Never use `--delete-excluded` to clean up a training dataset or cache incidentally.

Itemized output commonly contains records such as `>f+++++++++ artifact.csv` (illustrative received/updated regular file in a push), `cd+++++++++ subdir/` (new directory), and an itemized attribute change for an existing file. The first character indicates update direction or operation, the second file type, and remaining positions indicate attributes or new-file markers. Transfer direction, version, options and existing state affect output. A dry run predicts an update; it does not test actual writes, available quota, race conditions or complete transport behavior. Read `man rsync` for the installed version's itemize key and do not parse the human output as an unreviewed security decision.

## 6. Interruption, partial directories and safe resume

An interrupted transfer may leave no partial data or retain some, depending on signal, process state, option support, file completion and available storage. Without retention, incomplete temporary files are normally discarded. If writing a file through `--partial` alone, rsync can retain incomplete content under the destination name, potentially replacing a previous version. In the roadmap workflow use `--partial-dir=.rsync-partial` inside private destination staging, never a shared `/tmp` or globally writable location. Rsync can use the retained data as another basis in a later delta transfer and remove consumed partials. A relative partial directory is created when needed and can disappear after use. Do not treat its presence as evidence of validity or try to upload it as an ordinary artifact. Custom filters can change handling; keep the lab filter simple.

```text
immutable source version V1          private stage-in/
       |                                .rsync-partial/weights.bin (incomplete)
       +-------- interrupted --------->  weights.bin not yet published
       |
       +-------- reviewed retry ------>  reuse suitable basis blocks
                                          reconstruct full candidate
                                          compare independent SHA-256
                                          accept only validated result
```

A later invocation may reuse many matching blocks, few or none; it is not a promise to start at the exact byte offset of the retained file. A partial's byte length is not necessarily the logical matched-data count. Whole-file mode may discard retained partial-dir data when updating; explicitly force delta mode for local tests. Modern endpoints at least 3.2.0 can update retained partial-dir files in place during reconstruction, reducing temporary-space duplication relative to older implementations. This does not mean the final serving artifact is safely updated in place. Check both versions, actual free space, filesystem boundaries and quota.

`--append` is a specialized growing-file mode that assumes the receiver's shorter existing contents agree with the sender's prefix, and it updates in place. `--append-verify` adds full-file checksum verification to that mode, but still belongs to suitable shared growing-file workflows and can skip files that are not shorter; versions before rsync 3.0 and older protocols differ. Neither is a universal resume switch. A rewritten checkpoint, changed dataset shard or shortened file can violate the assumed prefix. Do not use these options in this lab. Use an immutable version and standard partial-dir recovery, or start with a separate new destination if the reference or partial state is uncertain.

After interruption, capture the actual status, stop further mutation, inspect the exact destination and owned partial path through the approved console, verify the source version against its independently retained manifest, and ensure no previous transfer process is still working there. If the source changed, use a new version-specific destination and fresh manifest rather than silently combining versions. If no partial exists, state that fact and perform a full restart only when authorized. If any other process might write the destination or it serves a workload, stop and coordinate before retrying. Never kill all rsync processes, purge an entire cache, or assume closing a local SSH connection stopped the remote process.

## 7. Performance, compression and storage trade-offs

Rsync is particularly useful for repeated tree synchronization with small changes. A single compressed archive, encrypted dataset or compressed model checkpoint may have widespread byte changes after a small semantic edit; then delta matching saves little. New weights usually require full transfer. A versioned collection of immutable shards can allow whole unchanged files to be skipped without expensive block matching. Very many small files incur metadata and file-list overhead. Slow disks may make checksum selection or delta mode slower than full copy. CPU is needed for matching, SSH cryptography and optional compression; memory is needed for file lists, signatures, buffers and processes. Do not combine expensive compression settings simply because the link is encrypted. Measure approved workloads later in the performance module; this lesson limits all artifacts to 4 MiB per file and uses no paid compute or public network.

**Worked example 1 — transfer time.** 4 MiB = 4 × 1,048,576 = 4,194,304 bytes. A nominal 512 KiB/s = 512 × 1,024 = 524,288 bytes/s, or 4,194,304 bits/s. Ideal payload time is 4,194,304 ÷ 524,288 = 8 s. The actual time includes scanning, metadata, buffers, storage and protocol overhead. A bandwidth limiter can transmit bursts and then sleep; it is not a total timeout. A 30 s outer wrapper is a separate local deadline, not proof of remote termination.

**Worked example 2 — delta saving.** If a 4 MiB version has 4 KiB of unmatched literal content, then 4,194,304 − 4,096 = 4,190,208 bytes are matched logically. The literal proportion is 4,096 ÷ 4,194,304 × 100 = 0.09765625%; the remaining 99.90234375% is matched. This is a hypothetical perfect block alignment case, not actual network traffic. Rsync statistics expose logical data and separate sent/received protocol bytes. Do not subtract matched bytes directly from a cloud invoice or call `speedup` a measured bandwidth multiplier.

**Worked example 3 — capacity.** For a 2 GiB original destination, 2 GiB retained partial and another 2 GiB new temporary copy, a conservative logical capacity scenario is 6 GiB on the receiver, plus overhead and reserve. A partial may be smaller and newer versions can reuse its storage; exact peak disk use depends on implementation, options, existing files, sparse files and filesystem behavior. Retaining a separate approved 2 GiB source copy adds 2 GiB on the sender, not necessarily the receiver. `df -Pk` reports filesystem available blocks, not necessarily user quota or all application limits. `du` allocated space and apparent bytes may differ. Ask the authorized owner about quota, reserve, snapshot and mount layout. Avoid allocating a real 2 GiB fixture: this is arithmetic only.

**Worked example 4 — retries.** One full 4 MiB send plus two full restarts would send 12 MiB of file payload in a worst-case full-copy model. If a retained compatible 1 MiB basis is reusable, the ideal remaining literal payload for one restart might be 3 MiB, not necessarily an exact 3 MiB. Use actual `Literal data` and `Matched data` values from the controlled exercise. Limit the number of attempts; never run an unlimited retry loop. A partial file, a matching size and a successful status are three different observations.

## 8. Failure detection, integrity and publication

| Observation | Interpretation and next step |
|---|---|
| rsync exits 0 | Requested operation reports success under its selection policy; verify expected inventory and independent manifest. |
| status 1 or 2 | Syntax or protocol compatibility problem; inspect versions/options and exact invocation. |
| status 3 or 11 | Input/output path or file I/O issue; inspect actual endpoint and permitted storage. |
| status 10 or 12 | Socket I/O or protocol data-stream failure; correlate SSH and remote program output. |
| status 20 | Signal-related interruption in documented rsync; inspect actual partial state. |
| status 23 | Partial transfer due to error; not all requested files succeeded. |
| status 24 | Source files vanished; reject immutable-artifact workflow, even if some files copied. |
| status 30 | Data send/receive timeout; not the same as SSH connection timeout. |
| status 255 | May reflect remote-shell failure; inspect the earliest evidence, not just the number. |
| wrapper status 124 | Local timeout may have expired or the underlying command returned 124; inspect actual remote state before retrying. |
| file skipped despite incorrect digest | Selection criteria did not identify the changed bytes; use reviewed checksum selection or fresh destination; verify again. |
| unexpected deletion plan or path | Stop immediately; never authorize destructive cleanup on this evidence alone. |

Rsync normally reconstructs files via temporary data and renaming into place, but a tree is not an atomic transaction. Multiple files can be at different generations after a failure. `--delay-updates` can delay individual renames, but does not provide a crash-proof multi-file transaction. `--inplace` and append can expose changing bytes and damage the old version on interruption; do not use them for active artifacts. `--delete`, `--delete-before`, `--delete-during`, `--delete-after`, `--delete-excluded` and `--remove-source-files` have destructive implications and are prohibited here. `--ignore-existing` does not validate already present files, and can leave corrupt data untouched. A dry run is a review aid, not an authorization system. This lab intentionally keeps an unrelated destination marker to prove ordinary non-delete behavior.

Maintain a separate reference manifest outside the source and destination trees. Record the expected relative paths, logical lengths, mode policy and SHA-256 values from the immutable source. On the destination, compute hashes over precisely those expected paths; verify the full list and count, not just one example. Compare against the reference via a separately approved channel or console. For this small CSV use exact byte comparison as well. For a large artifact compare digests and expected size; if the reference is independently available, compare bytes when appropriate. A manifest fetched only from a potentially compromised sender is not independent evidence of authenticity. Check exact names and reject unexpected entries or links. A manifest of selected files does not prove there are no extras, and does not cover metadata unless separately recorded.

Publication workflow: trusted source version → review destination and capacity → dry run → private staging transfer → independent manifest and inventory validation → separate authorized promotion of the complete version → verify the published state. Keep the previous validated version intact. Do not directly synchronize over a directory currently used by a model server, training job or dataset consumer. An approved registry or atomic version-pointer mechanism may provide a suitable publication boundary, but crash-durable or concurrent publication is outside this lesson. In a failure, preserve diagnostic evidence, retain the previous valid version, and remove only specifically identified learner-owned temporary objects under the agreed cleanup procedure.

## 9. Admission, safe execution and environment checks

Use only an ordinary account in an authorized disposable Linux lab. For the local exercise, verify available storage and process budget; allow approximately 32 MiB of private temporary capacity, with no sensitive paths mounted into the exercise directory. No service or network socket is created. Do not run as root. The model generates deterministic synthetic bytes (not cryptographic random secrets), uses a fresh temporary directory, explicitly invokes only local rsync, supplies a minimal environment, and signals only the process group it starts. It limits each invocation to 12 seconds and the interrupted process cleanup to bounded waits. Use a 40-second outer execution limit with one-second termination grace. A slow or restricted environment can fail the experiment: record the actual blocker, do not raise limits indiscriminately. Forced termination may leave an owned temporary directory or process; inspect exact identity and do not run broad cleanup commands.

```bash
for tool in rsync python3 sha256sum cmp stat df timeout; do
    command -v "$tool" || exit 1
done
rsync --version
if command -v ssh >/dev/null 2>&1; then ssh -V; else
    printf '%s\n' 'OpenSSH absent: live procedure remains pending'
fi
```

For actual VM practice, stop unless the instructor or owner confirms the exact client, server, account, source tree, destination, network scope, allowed time, storage and recovery method. Reuse independently verified `known_hosts`, explicit identity selection, dedicated agent, strict host checking, no forwarding, no sharing of existing authenticated connections, no interactive fallback for verification, bounded SSH connection attempts and the static reviewed `lab-ssh.conf` from Lessons 17–20. Check effective configuration with the previously approved procedure; `ssh -G` is not safe to use blindly on an untrusted config containing executable directives. Verify both rsync versions through local terminals or an authorized fixed remote command. Confirm remote shell access and ordinary account permissions; SFTP-only access is insufficient. Preflight capacity on both sides. If the environment lacks any required tool or approved VM, do the local alternative and mark the live gate pending. Do not install packages or open firewall rules merely for this lesson.

## 10. Guided activities 1–4: actual local rsync experiment

Predict the outcomes first. (1) Determine what `payload/` and `payload` will create. (2) Predict the effect of a quoted exclusion and the destination-only marker. (3) Predict what happens when bytes change but size and mtime remain equal, then compare `--checksum`. (4) Explain what an actual interrupted transfer might retain, and distinguish partial length, matched bytes and literal bytes. This executable demonstration uses the real installed rsync program in local mode. It is not a simulated rsync implementation, and it is not a live SSH transfer.

Save the complete Python block as `rsync-local-lab.py` in a private learner-owned lab directory. Do not execute it as root. Review it before executing. `start_new_session=True` isolates the launched local process group; only that group is signaled, after confirming the process is still running. The fixed wait is designed for the 4 MiB/512 KiB/s scenario; on a different implementation or slow host it might not retain a usable partial. If the check fails, record the failure instead of asserting recovery. This model depends on the documented statistics fields of modern GNU/Linux rsync and Python 3.9+ (`randbytes`); stop if unavailable.

```python
import hashlib, os, pathlib, random, re, signal, stat, subprocess, tempfile, time

if os.geteuid() == 0:
    raise SystemExit('Use an ordinary account in an authorized disposable lab')
os.umask(0o077)
# No remote operands, shell invocation, external addresses or inherited rsync options.
env = {'PATH': '/usr/bin:/bin', 'LC_ALL': 'C', 'HOME': '/nonexistent'}
count = 0

def check(condition, label):
    global count
    if not condition:
        raise AssertionError(label)
    count += 1
    print('PASS:', label, flush=True)

def run(*args, expected=0):
    p = subprocess.run(['rsync', *map(str, args)], env=env,
                       capture_output=True, text=True, timeout=12)
    if p.returncode != expected:
        raise RuntimeError(f'rsync status {p.returncode}: {p.stderr[:500]}')
    return p.stdout

def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()

def statnum(output, name):
    m = re.search(r'^' + re.escape(name) + r': ([0-9,]+)\b', output, re.M)
    if not m:
        raise RuntimeError('Missing statistics: ' + name)
    return int(m.group(1).replace(',', ''))

with tempfile.TemporaryDirectory(prefix='rsync-lab-') as tmp:
    root = pathlib.Path(tmp)
    src, dst, nested, recover = (root / s for s in ('payload','stage-in','nested','resume'))
    for d in (src, dst, nested, recover):
        d.mkdir(mode=0o700)
    check(stat.S_IMODE(root.stat().st_mode) == 0o700, 'private workspace')
    data = b'id,value\n1,5\n'
    f = src / 'artifact.csv'
    f.write_bytes(data)
    (src / 'notes.txt').write_text('version one\n', encoding='ascii')
    (src / 'scratch.tmp').write_text('synthetic excluded\n', encoding='ascii')
    extra = dst / 'keep.txt'
    extra.write_bytes(b'preserve existing unrelated bytes\n')
    flags = ['-av', '--itemize-changes', '--exclude=*.tmp']
    preview = run(*flags, '-n', str(src)+'/', str(dst)+'/')
    check('artifact.csv' in preview and 'notes.txt' in preview, 'dry-run lists intended files')
    check('scratch.tmp' not in preview, 'dry-run exclusion')
    check(set(p.name for p in dst.iterdir()) == {'keep.txt'}, 'dry-run leaves destination unchanged')
    run(*flags, str(src)+'/', str(dst)+'/')
    check((dst/'artifact.csv').read_bytes() == data, 'trailing slash copies contents')
    check(not (dst/'payload').exists(), 'no extra source directory')
    check(not (dst/'scratch.tmp').exists(), 'exclusion enforced')
    check(extra.read_bytes() == b'preserve existing unrelated bytes\n', 'unrelated destination preserved')
    check(digest(dst/'artifact.csv') == hashlib.sha256(data).hexdigest(), 'independent expected digest')
    check(stat.S_IMODE((dst/'artifact.csv').stat().st_mode)==0o600, 'file mode preserved')
    check((dst/'artifact.csv').stat().st_mtime_ns==f.stat().st_mtime_ns, 'mtime preserved')
    run(*flags, src, str(nested)+'/')
    check((nested/'payload'/'artifact.csv').read_bytes()==data, 'no slash copies named directory')
    unchanged=run(*flags, '--stats', str(src)+'/', str(dst)+'/')
    check(statnum(unchanged,'Number of regular files transferred')==0,'unchanged quick-check skips content')
    (src/'notes.txt').write_text('version two with more bytes\n', encoding='ascii')
    changed=run(*flags,'--stats',str(src)+'/',str(dst)+'/')
    check(statnum(changed,'Number of regular files transferred')==1,'only changed file transferred')
    check((dst/'notes.txt').read_bytes()==(src/'notes.txt').read_bytes(),'changed content matches')
    # Intentionally create same-size corruption with the original mtime in the owned staging file.
    bad=dst/'artifact.csv'; bad.write_bytes(b'id,value\n1,6\n')
    st=f.stat(); os.utime(bad,ns=(st.st_atime_ns,st.st_mtime_ns))
    check(bad.stat().st_size==f.stat().st_size and bad.stat().st_mtime_ns==f.stat().st_mtime_ns,'equal size and mtime')
    skipped=run(*flags,'--stats',str(src)+'/',str(dst)+'/')
    check(statnum(skipped,'Number of regular files transferred')==0,'quick-check skips corrupted same-size file')
    check(digest(bad)!=digest(f),'independent hash rejects corruption')
    repaired=run(*flags,'--checksum','--stats',str(src)+'/',str(dst)+'/')
    check(statnum(repaired,'Number of regular files transferred')==1,'checksum selects changed contents')
    check(bad.read_bytes()==data,'checksum-selected update repaired bytes')
    # Force delta mode for local transfers; default local copies normally use whole-file.
    big=src/'weights.bin'; rng=random.Random(12345)
    content=rng.randbytes(4*1024*1024)
    big.write_bytes(content)
    expected=hashlib.sha256(content).hexdigest()
    # Real controlled local interruption; signal only the process group just created here.
    args=['rsync','-av','--no-whole-file','--partial-dir=.rsync-partial',
          '--bwlimit=512','--stats',str(big),str(recover)+'/']
    p=subprocess.Popen(args,env=env,stdout=subprocess.PIPE,stderr=subprocess.PIPE,
                       text=True,start_new_session=True)
    try:
        time.sleep(1.8)
        if p.poll() is not None:
            raise RuntimeError('Transfer finished early; interruption not established')
        os.killpg(p.pid,signal.SIGINT)
        out,err=p.communicate(timeout=5)
    finally:
        if p.poll() is None:
            os.killpg(p.pid,signal.SIGKILL)
            p.communicate(timeout=3)
    check(p.returncode!=0,'interrupted rsync reports nonzero status')
    partial=recover/'.rsync-partial'/'weights.bin'
    check(partial.is_file(),'private partial file retained')
    retained=partial.stat().st_size
    check(0<retained<len(content),'partial length is incomplete')
    check(not (recover/'weights.bin').exists(),'no completed destination exposed')
    check(partial.read_bytes()==content[:retained],'retained bytes match prefix')
    # Same stable source and transfer policy, no positional append assumption.
    resumed=run(*args[1:])
    literal=statnum(resumed,'Literal data'); matched=statnum(resumed,'Matched data')
    check(matched>0 and literal<len(content),'rsync delta statistics demonstrate reuse')
    check(literal+matched==len(content),'logical reconstruction byte accounting')
    check(digest(recover/'weights.bin')==expected,'resumed artifact digest matches reference')
    check((recover/'weights.bin').read_bytes()==content,'resumed artifact exact comparison')
    check(not partial.exists(),'consumed partial removed')
    check(digest(big)==expected,'stable source unchanged')
    # Change a fixed 4 KiB region, with checksum selection for equal-size files.
    modified=content[:1048576]+b'Z'*4096+content[1052672:]
    big.write_bytes(modified)
    delta=run('-av','--checksum','--no-whole-file','--stats',big,str(recover)+'/')
    dl=statnum(delta,'Literal data'); dm=statnum(delta,'Matched data')
    check(dm>0 and dl<len(modified),'modified file reuses existing basis blocks')
    check(dl+dm==len(modified),'modified file reconstruction accounting')
    check((recover/'weights.bin').read_bytes()==modified,'modified file exact comparison')
    check(extra.read_bytes()==b'preserve existing unrelated bytes\n','unrelated file still preserved')
    # GNU sha256sum independent verification against independently built reference.
    h=subprocess.run(['sha256sum',str(recover/'weights.bin')],env=env,capture_output=True,
                     text=True,check=True,timeout=3).stdout.split()[0]
    check(h==hashlib.sha256(modified).hexdigest(),'independent sha256sum agrees')
    reference=root/'expected.sha256'
    reference.write_text(hashlib.sha256(modified).hexdigest()+'  weights.bin\n', encoding='ascii')
    manifest=subprocess.run(['sha256sum','-c',str(reference)], cwd=recover, env=env,
                            capture_output=True,text=True,timeout=3)
    check(manifest.returncode==0 and 'weights.bin: OK' in manifest.stdout,'independent manifest check')
    comparison=subprocess.run(['cmp',str(big),str(recover/'weights.bin')],env=env,
                              capture_output=True,timeout=3)
    check(comparison.returncode==0,'independent cmp comparison')
    missing=subprocess.run(['rsync','-av',str(src/'missing.bin'),str(recover)+'/'],
                           env=env,capture_output=True,text=True,timeout=5)
    check(missing.returncode==23,'missing local source status 23')
    check(not (recover/'missing.bin').exists(),'missing source does not create artifact')
    check(digest(recover/'weights.bin')==hashlib.sha256(modified).hexdigest(),'failed transfer preserves verified file')
    print(f'interruption status={p.returncode}; retained={retained}; resume literal={literal}; matched={matched}')
    print(f'modified file literal={dl}; matched={dm}; bytes={len(modified)}')
check(not root.exists(),'owned workspace removed')
print(f'{count} checks passed; actual local rsync only; no SSH')
```

Run the saved file using a bounded process, from the approved private directory:

```bash
test "$(id -u)" -ne 0 || exit 1
umask 077
timeout -k 1s 40s python3 ./rsync-local-lab.py
rc=$?
printf 'local fixture exit=%s\n' "$rc"
test "$rc" -eq 0
```

Expected observations (not promises of identical timing): a dry run lists the CSV and notes but not `scratch.tmp`; actual transfer leaves `keep.txt`; without the slash the `payload/` directory is included; the unchanged run transfers zero regular files; the changed notes trigger one file transfer. The deliberately altered CSV with the same size and mtime can be skipped by quick-check, but its independent hash fails. `--checksum` repairs it, and exact bytes match. The local interruption should return nonzero and retain a private partial smaller than 4 MiB. The rerun should reconstruct the complete file, produce positive matched-data statistics, and pass independent full-file verification. The changed 4 KiB region demonstrates another delta update. Record actual statistics and statuses, including failure if they differ. Rsync may reconstruct fewer matched bytes than the retained length due to block alignment; the sum of matched and literal data in this uncompressed regular-file example should equal the logical reconstructed size. Do not label those numbers as TCP payload or measured network traffic. The fixture removes only its owned temporary directory on normal completion or Python exception; forced termination is not covered by normal cleanup.

## 11. Guided activity 5: conditional VM setup and reviewed dry run

Use the prior SC04 configuration and the same authorized pair of private VMs, but create a **fresh** exercise client workspace and a new remote `stage-in/`. If Lesson 22 used that name already, do not overwrite or delete it; request a fresh disposable account/VM or a separately approved isolated relative stage root and adapt every operand consistently. The example uses `stage-in/` as the remote account's home-relative directory and `LAB_DIR` as the prior configuration directory, which is not the destination. Keep one shell open for the client variables. Independently verify `LAB_DIR` contains the previously reviewed static configuration, known host binding and identity. Do not copy credentials into the workspace. The following code is conditional; no real remote target is supplied.

On the authorized server console, as the test account, create a fresh staging directory. Ensure the home itself is the approved directory, is not a symlink or unexpected mount and is not writable by other untrusted users. Stop if the name already exists, including a dangling link. No deletion or existing directory reuse is permitted for this setup.

```bash
(
    set -eu
    test "$(id -u)" -ne 0
    umask 077
    cd -- "$HOME"
    test ! -e stage-in && test ! -L stage-in
    mkdir -m 700 -- stage-in
    stat -c '%a %u %n' -- stage-in
    df -Pk -- stage-in
)
```

On the client, use a private parent directory approved for temporary work; set `LAB_DIR` to the prior verified absolute configuration directory before running the following setup. The whitelist rejects whitespace, colon and shell metacharacters, but does not establish trust by itself. Verify every parent and file before use, and stop if the effective configuration has not been reviewed. The setup function deliberately leaves `WORK` set in the current shell; keep the setup and following invocations in that same approved client shell. Later transfer blocks use subshells to isolate directory changes. If any step fails, stop and inspect the exact directory instead of continuing blindly.

```bash
# Bash; run in the same client shell for later steps.
# LAB_DIR must be set to the already reviewed lab configuration directory.
prepare_rsync_lab() {
    test "$(id -u)" -ne 0 || return 1
    test -n "${LAB_DIR:-}" || return 1
    case "$LAB_DIR" in /*) ;; *) return 1 ;; esac
    case "$LAB_DIR" in *[!a-zA-Z0-9_./-]*) return 1 ;; esac
    test -d "$LAB_DIR" && test ! -L "$LAB_DIR" || return 1
    test -f "$LAB_DIR/lab-ssh.conf" && test ! -L "$LAB_DIR/lab-ssh.conf" || return 1
    command -v ssh >/dev/null && command -v rsync >/dev/null || return 1
    umask 077
    WORK=$(mktemp -d "$HOME/rsync-stage.XXXXXXXX") || return 1
    mkdir -m 700 -- "$WORK/payload" || return 1
    printf 'id,value\n1,5\n' > "$WORK/payload/artifact.csv" || return 1
    printf 'version one\n' > "$WORK/payload/notes.txt" || return 1
    (cd -- "$WORK/payload" && sha256sum artifact.csv notes.txt) > "$WORK/expected-v1.sha256" || return 1
    printf 'Private workspace: %s\n' "$WORK"
    df -Pk -- "$WORK" || return 1
}
prepare_rsync_lab || { printf '%s\n' 'STOP: setup failed' >&2; exit 1; }
```

Before any transfer, independently confirm that `ssh -F "$LAB_DIR/lab-ssh.conf" lab-server` resolves only the approved private target and uses the correct account, key, strict host verification, no forwarding and reviewed static config. The previously reviewed configuration must set `BatchMode yes`, `ControlPath none`, `ConnectionAttempts 1`, `StrictHostKeyChecking yes`, `ForwardAgent no`, and appropriate `ConnectTimeout`; inspect with the prior SC04 procedure, not a blindly evaluated untrusted file. The dedicated agent or other approved identity mechanism must already support noninteractive authentication. If policy demands interactive additional authentication, use the approved instructor procedure rather than disabling it. The following original roadmap dry-run form is retained (run only after admission, in the private workspace):

```bash
(
    set -eu
    cd -- "${WORK:?use approved client workspace}"
    timeout -k 1s 20s rsync -avn --itemize-changes \
        -e "ssh -F $LAB_DIR/lab-ssh.conf" payload/ lab-server:stage-in/
)
```

Read the proposed paths and inspect the server console separately: the new staging directory must still be empty. Dry runs authenticate and may generate server logs, but do not transfer normal file contents or prove write capacity. If the path, account, filters or itemized changes are unexpected, stop. Do not add `--delete` to force an exact mirror. When learning exclusion rules, repeat the dry run with a deliberately created small `scratch.tmp` and `--exclude='*.tmp'`; only proceed with a manifest matching the selected files. Keep such excluded scratch data out of later original unfiltered commands unless you intentionally remove it from the learner-owned source by the approved console workflow.

## 12. Guided activity 6: conditional full and incremental transfer

Once the approved dry run and capacity checks pass, perform the original synchronization form, bounded locally and with separate private staging. Use the exact same source/destination operands as the reviewed plan. Stop if any command fails. `--stats` and progress are added evidence/visibility options; the underlying roadmap command is unchanged.

```bash
(
    set -eu
    cd -- "${WORK:?use approved client workspace}"
    timeout -k 1s 20s rsync -av --partial-dir=.rsync-partial \
        --itemize-changes --stats --progress \
        -e "ssh -F $LAB_DIR/lab-ssh.conf" payload/ lab-server:stage-in/
)
```

On the approved server console run `sha256sum artifact.csv notes.txt` from `$HOME/stage-in`, inspect `wc -c` and the exact directory entries, and compare the reported digests to the separately retained client manifest. For independent automated checking, an instructor can deliver the expected manifest through an already approved trusted channel to a distinct private directory; then `sha256sum -c` from `stage-in/` checks relative names in that reference. Do not generate an expected manifest from the received files. Verify directory/file modes and expected owner; metadata preservation is not an entitlement to change ownership. For a small round trip, make a fresh local `restored/` directory under `WORK`, repeat the approved dry run for the reverse direction and pull only the two explicit expected filenames (with separate remote operands on the same host, or separate invocations); compare with `cmp` and the expected manifest. Do not reuse an existing restored directory. Record evidence without exposing actual infrastructure names or credentials.

For the changed-file phase, create a new intentional source version while no transfer is active. Do not change the source during the run or resume. Confirm the first destination and independent manifest passed before moving to this phase. A fresh v2 manifest binds the changed source state, while v1 remains retained. The destination in this exercise is unserved disposable staging, not the previous serving version. The second dry run should show `notes.txt` selected because its length changes. In a real workflow retain the old immutable source version separately if rollback requires it; this exercise preserves the v1 reference manifest, not all v1 bytes.

```bash
(
    set -eu
    cd -- "${WORK:?use approved client workspace}"
    test -f payload/notes.txt && test ! -L payload/notes.txt
    test ! -e expected-v2.sha256 && test ! -L expected-v2.sha256
    printf 'version two with more bytes\n' > payload/notes.txt
    (cd payload && sha256sum artifact.csv notes.txt) > expected-v2.sha256
    timeout -k 1s 20s rsync -avn --itemize-changes \
        -e "ssh -F $LAB_DIR/lab-ssh.conf" payload/ lab-server:stage-in/
)
```

After independently reviewing this new plan, rerun the full synchronization command above once. Compare both new hashes on the server with `expected-v2.sha256`. Note selected regular files, literal and matched data, metadata differences and the exit status. A successful unchanged rerun normally reports zero regular files transferred but still may send file-list or metadata information. To investigate equal-size/timestamp mismatches, use the local experiment in §10; if a remote discrepancy arises, stop, verify source identity, and plan a reviewed `--checksum` or new destination instead of altering timestamps blindly. Do not deliberately corrupt the live server copy for this exercise.

## 13. Guided activities 7–8: conditional interruption, verification and cleanup

Activity 7: use a separate fresh remote staging subdirectory `stage-in/resume-demo/`, created on the authorized server console only after validating the original private `stage-in/` (ordinary user, expected ownership, `0700`, no symlinks, no serving process and no unexpected entries). Use `mkdir -m 700 -- "$HOME/stage-in/resume-demo"` with a check that it does not exist; do not reuse a previous directory. Confirm available capacity and no other writers. Create one 4 MiB local synthetic artifact outside `payload/` and save its independent expected digest before the attempt. This preserves the v2 manifest and tree.

```bash
(
    set -eu
    cd -- "${WORK:?use approved client workspace}"
    test ! -e weights.bin && test ! -L weights.bin
    test ! -e weights.sha256 && test ! -L weights.sha256
    umask 077
    dd if=/dev/zero of=weights.bin bs=1048576 count=4 status=none
    wc -c weights.bin
    sha256sum weights.bin > weights.sha256
)
```

The zero-filled file is suitable only for this small bounded synthetic experiment; compression is not enabled. Use the approved version-compatible limit `--bwlimit=512`; the planned ideal full payload duration is 8 seconds. Review a dry-run equivalent first. In the dedicated terminal, start the following command and press Ctrl-C once while the owned transfer is still running (not another process, and not after the command has completed). Do not attempt repeated interruptions to manufacture evidence. If it completes before interruption, record that fact. The outer timeout is a local limit. It cannot establish remote termination.

```bash
(
    cd -- "${WORK:?use approved client workspace}" || exit 1
    timeout -k 1s 25s rsync -av --partial-dir=.rsync-partial \
        --itemize-changes --progress --stats --bwlimit=512 \
        -e "ssh -F $LAB_DIR/lab-ssh.conf" weights.bin lab-server:stage-in/resume-demo/
    rc=$?
    printf 'transfer/wrapper exit=%s\n' "$rc"
    exit "$rc"
)
```

On the server console, verify that the transfer process has stopped using the authorized account's precise process evidence (reuse the earlier process-management foundation). Do not kill an arbitrary process or make broad process listings public. Inspect only the known staging directory and `.rsync-partial/weights.bin` if present: type, length, owner and permissions; check whether `weights.bin` exists and whether its digest is complete. If no partial retained, explain the possible timing or option cause and document a full restart only after safe review. If the final file already validates, no recovery write is needed. If state is uncertain, stop. Confirm the stable source with `sha256sum -c weights.sha256` from `WORK` before the next attempt. Use the same source, destination and option set; the intended recovery is standard rsync delta reconstruction with partial-dir, not append. Verify that no other transfer is active and that the remote identity is unchanged. Run the bounded command above once more only if necessary and authorized. Record actual literal/matched statistics if available. Do not assert a specific offset or network saving merely from the retained length.

Activity 8: on the server console compare the final SHA-256 and logical size (4,194,304 bytes) to the separately retained client reference; inspect the private destination and check whether the consumed partial is absent. Verify the v2 CSV and notes are still unchanged. Compare the full expected inventory, including the separately scoped resume subdirectory, rather than relying on status. Record an explicit disposition: verified / rejected / unknown. Do not load these synthetic bytes as model weights. If any failure remains, preserve the previous accepted version or discard the isolated candidate only after authorization. Clean up by identifying the exact learner-owned paths, checking their resolved parent and inventory on each endpoint, and removing only the authorized named files and empty directories through the approved console procedure. Do not use recursive deletion of a home directory, wildcards or rsync deletion options. Retain the minimal redacted evidence and reference manifest if required. If a partial remains, remove that exact owned partial only after the final decision and confirming no active process. No system settings or SSH keys are changed.

## 14. Troubleshooting and professional applications

Diagnose the earliest unresolved layer. If the alias is incorrect, inspect approved effective SSH configuration before testing any network path. If `rsync: command not found` appears from the remote side, confirm the remote version and permitted execution environment through the console; do not blindly set `--rsync-path` to an untrusted shell command. If authentication fails, use Lesson 27; a changed host key is a mandatory stop. If a dry run succeeds but actual transfer fails, inspect destination write/search permission, quota, free space, read-only mounts, ownership and resource limits. If the protocol stream fails, inspect remote shell startup output or forced commands; unexpected text in the protocol stream can cause errors. Use only approved configuration corrections, not insecure workarounds.

For repeated large-file transfers, first establish the source/destination and reference version. Review filter roots and itemized output. If all files resend unexpectedly, compare metadata and source/destination timestamps, option flags, size and version; do not automatically add compression or `--checksum` to every invocation. If no bytes transfer but the destination digest is wrong, recognize selection failure or wrong reference/path. If a partial is not reused, check that delta mode is enabled, options and source identity match, the partial is readable and retained, and version support is compatible. If rsync reports success but a file is missing, inspect excludes, selected root and expected inventory. If an SSH deadline expires, record uncertain completion and reconcile remotely before retrying. If quota is exhausted, stop and plan authorized capacity or a new staged destination rather than deleting unknown files.

| Engineering discipline | Practical use and boundary |
|---|---|
| Software/backend/full-stack | Transfer release artifacts to staging; verify hashes and use a separate deployment mechanism. |
| Data engineering | Synchronize immutable partitions or shards; reconcile expected inventory and upstream version. Not an ingestion transaction. |
| DevOps/SRE/platform | Distribute approved configuration snapshots and collect bounded logs; preserve host trust and access policy. |
| ML/MLOps | Stage versioned datasets and checkpoints; compare reference manifests before loading or registering them. |
| GenAI/agent engineering | Move synthetic evaluation data and approved artifacts; agent-issued commands must be reviewed, scoped, and independently verified. |
| Distributed systems/cloud | Reduce repeated network traffic where bases are similar; account for disk, CPU, egress and failure domains separately. |
| Solutions/AI infrastructure | Design controlled transfer runbooks, version boundaries and evidence-based acceptance for customer environments. |

For long-running workloads, rsync is only the artifact-transfer phase, not a job supervisor or scheduler. For remote Jupyter access the next lesson covers private SSH local forwarding; for persistent sessions Lesson 26 covers tmux. Do not deploy a service or configure a tunnel here. Functional documentation for revision: `man rsync`, `rsync --help`, `rsync --version` on both endpoints, `man ssh`, `man ssh_config`, `man sha256sum`, `man cmp`, `man df`, and `man timeout`. Inspect installed version support rather than assuming upstream-current flags are available. If manuals are absent, consult the installed distribution's matching manual through an approved documentation channel. No internet test target is required.

## 15. Independent exercises, assessment and mastery gate

Complete these without copying the guided model's answers or automatically asking a coding agent for a solution. Use only fresh owned synthetic directories and approved private VMs. Predict first, record the exact command and actual evidence, then explain why the result establishes the claimed property. For live steps, an unavailable tool or VM is a pending gate, not a fabricated success.

1. Sketch the sender, generator, receiver, SSH client/server and two filesystems for an upload, then reverse the roles for a pull. Identify where host identity and account policy are enforced.
2. In two fresh local destinations, predict and verify the resulting tree when a new source directory is supplied with and without a trailing slash. Explain why destination existence matters.
3. Construct a tiny tree of allowed CSVs and excluded `.tmp` files in nested directories. Design quoted anchored and unanchored filters, predict the file list, review dry run and verify the resulting actual inventory.
4. Keep one destination-only marker. Demonstrate a normal synchronization preserves it, explain why an exact mirror would require a distinct reviewed deletion policy, and do not execute any deletion option.
5. Make two small files, synchronize once, rerun unchanged, then change just one file's length. Record the number of regular files transferred and compare both digests.
6. In isolated staging, create a same-size different-content candidate while retaining source mtime. Show which pre-transfer selection misses it and use an independently trusted reference to reject it. Explain the repair choice and verify the result.
7. Design a private immutable 2 MiB fixture, change a small region and compare actual default local whole-file behavior with explicitly selected delta mode in separate destinations. Explain literal/matched logical data and protocol overhead.
8. Reproduce a single bounded local interruption with a different permitted size/rate pair, without using more than 4 MiB. Record actual partial state and explain why the retained length need not equal matched data. If retention fails, diagnose and report pending reuse evidence rather than retrying indefinitely.
9. For a hypothetical rewritten or shortened checkpoint, explain why both append options are unsafe general recovery choices. Design a non-destructive alternative without executing them.
10. Calculate ideal full and remaining transfer time for a hypothetical 6 GiB artifact with a verified compatible 2 GiB basis and 12 MiB/s sustained payload rate. Explain what the estimate excludes and why a bandwidth limiter is not a deadline.
11. Construct a storage budget for an old complete destination, retained partial, new temporary file and rollback version; identify which copies share a filesystem. Explain how quota and sparse files change the interpretation.
12. In an owned local workspace cause one missing-source error. Capture actual status and bounded diagnostics, preserve existing destination data, and explain why a successful unrelated file does not establish complete transfer.
13. In approved private VMs only, independently review a push and pull configuration, dry run the exact paths, transfer a new small synthetic payload, and compare the source reference and destination inventory. If unavailable, document the exact admission blocker.
14. In those approved VMs only, perform one controlled interruption and reviewed continuation for a different immutable small fixture; verify full digests and permissions or report why no partial retained. Explain how you would reconcile unknown completion before retrying.
15. Write a short runbook for staging a versioned model artifact: trusted manifest, authorization, dry run, transfer, independent verification, publication boundary, rollback, bounded retry and cleanup. Defend the design and interpret an unseen failed-transfer scenario without AI assistance.

### Evidence to retain

| Evidence field | Learner record |
|---|---|
| Scope and versions | Approved endpoint labels; rsync and SSH versions on both sides; local-only or live |
| Source/destination | Exact synthetic relative paths, intended slash behavior, selected manifest |
| Plan | Dry-run itemized changes, exclusions, independent destination preflight |
| Execution | Actual status, selected-file count, literal/matched bytes if available, timeout/interrupt context |
| Integrity | Independently expected SHA-256, observed digests, lengths, exact inventory, mode/owner checks |
| Recovery | Actual partial state, source stability, stopped-process evidence, bounded decision, verified final state |
| Limitations | Pending live tests, unsupported options, version differences, uncertain outcomes |

### Mastery assessment (20 points)

| Domain | Points |
|---|---:|
| Architecture, SSH trust and direction reasoning | 4 |
| Paths, filters, selection and metadata | 4 |
| Independent integrity and full/changed-file evidence | 4 |
| Partial-dir recovery, failure interpretation and safe resource planning | 4 |
| Independent troubleshooting, safe cleanup and defensible runbook | 4 |

Suggested threshold: at least 16/20 (80%), plus mandatory safety gates. Fail the practical gate if any unapproved endpoint is contacted, host verification is weakened, an existing valid artifact is overwritten outside the isolated staged exercise, destructive options are used, a corrupted file is accepted, or synthetic results are misrepresented as live evidence. The local exercise can establish local rsync competence; the remote mastery gate still requires the actual approved private-VM dry run, full transfer, changed-file transfer, independent manifest comparison and interruption/recovery evidence (or an evidenced explanation of no retained partial). Review mistakes, repeat only authorized exercises and explain each decision without AI. Authoring or reading the lesson does not establish learner mastery.

**Next lesson:** `24-ssh-local-port-forwarding-and-remote-jupyter-access.md` in this subcategory. **Downstream:** `../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md` integrates the three tools. Reuse this file's verification record and partial-dir safety contract rather than reteaching local synchronization.
