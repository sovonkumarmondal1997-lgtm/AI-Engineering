# SCP and SFTP secure file transfer

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`  
**File:** `22-scp-and-sftp-secure-file-transfer.md`  
**Suggested study:** 3–5 hours, including local practice; complete the live gate separately in approved private VMs.

## 1. Purpose, prerequisites and learning outcomes

An engineer frequently needs to move a file between a workstation and a server: a configuration snapshot, dataset fragment, generated report, evaluation result or model checkpoint. File transfer is not simply “send the bytes.” It is a sequence of decisions about the source version, destination identity, account privileges, transfer protocol, storage capacity, completion and verification. A successfully copied file might have the wrong content, permissions or destination. A securely encrypted connection might carry an unapproved file. A correctly hashed file might still have originated from an untrusted publisher. This lesson establishes the distinction between a secure communication channel and an independently verified artifact-delivery workflow.

Reuse SC04 Lessons 17–21 and 27 for host trust, user keys, a dedicated agent, `lab-ssh.conf`, independent access verification, fixed remote commands and layered diagnostics. Reuse Module 01 for quoting and status handling, Module 02 for permissions, filesystem metadata, checksums, comparison and backups, and Module 03 for evidence processing. Lab 04 must have established the actual remote-access gate before any live transfer. You do not need a GPU, paid API, real dataset or cloud account. Do not generate or change credentials for this lesson. Lab 05 later combines the three transfer approaches; Lesson 23 owns rsync's incremental transfer and interruption workflow. Do not try to make SCP behave like a synchronization system.

By the end, you should be able to select the source and destination unambiguously; explain the roles of the SSH transport, modern `scp`, legacy SCP and `sftp`; choose a supported syntax for files and directories; preserve access controls; calculate transfer/storage budgets; identify a partial or corrupt artifact; independently verify size, hash, metadata and round-trip bytes; and diagnose a failure without destructive retries or bypassing trust.

Read the concepts first, trace both transfer directions on paper, then execute the offline model. If actual OpenSSH and an approved isolated pair of VMs are available, follow the conditional live activities in order. Predict results before executing them. Record tool versions, explicit conditions and observed statuses. Never represent a local filesystem simulation as a network transfer.

## 2. Transfer architecture and the meaning of “secure”

A file is a byte sequence associated with metadata such as its name, permissions, owner and modification time. Copying reads bytes from a source and writes another file at a destination. The two endpoints have separate filesystems and account contexts. A local path does not describe a server path merely because its spelling is identical. In an upload, the client reads and the server writes; in a download, the server reads and the client writes. Either direction can fail due to an unreadable source, inaccessible parent directory, exhausted storage or a network problem.

SCP and SFTP use SSH for a protected channel. The client opens a TCP connection to the approved host and port, negotiates cryptographic parameters, verifies server identity, authenticates as an authorized account and requests a channel for file transfer. Reuse SC01–SC04 for the actual resolution, route, socket and authentication checks. The kernel carries the network stream and the client/server programs encode and interpret file operations. Encryption and integrity protection apply to the transport; the filesystem operations still run under effective endpoint permissions, policy and resource limits. Neither tool is a privilege-escalation mechanism. The remote service may allow SFTP while prohibiting arbitrary remote shell commands. A successful login does not guarantee SFTP subsystem availability, write permission or free space.

```text
CLIENT WORKSTATION                              VERIFIED SERVER
source artifact.csv (readable)                   private stage-in/ (writable)
         |                                                ^
         v                                                |
  scp or sftp client  ===== protected SSH channel =====  SFTP service
         |          (authenticated server and user)       |
         +-- upload operations / responses -------------->+
         +<-- download operations / bytes ---------------+
         v                                                v
  distinct restored.csv                          staged file + metadata
         |                                                |
         +---- independent reference size/digest --------+
         +---- exact round-trip byte comparison ----------+
```

In modern OpenSSH, `scp` typically requests SFTP. Conceptually, an SFTP client opens a file handle, issues read or write requests with offsets and data, receives responses, and closes the handle; a server can provide metadata and directory operations. Actual pipelining, buffer sizes, request ordering and available extensions depend on both implementations. SSH channel flow control, TCP congestion control and disk I/O affect performance. Acknowledged writes do not imply a crash-durable publication; the program might complete before all storage layers persist data. The `sftp -f` option can request flushing and an upload requires the relevant server extension, but neither this flag nor a successful copy establishes transactional publication or recoverability after every failure.

The trust decisions are independent: host authentication establishes the intended server; user authentication establishes the account identity; authorization grants specific reads/writes; transport protection prevents certain in-transit modifications and disclosure; artifact verification checks against a trusted pre-transfer reference. Access at rest, malicious or wrong-version files, endpoint compromise and data governance are separate concerns. Do not run, deserialize or deploy a model or executable just because its SHA-256 matches an untrusted manifest. Keep secrets and real artifacts out of the laboratory.

## 3. Tool selection and protocol/version distinctions

| Tool or protocol | Purpose | Selection rule |
|---|---|---|
| `scp` | Command-line copy with source and destination operands | Convenient for a small known file and explicit one-shot copies |
| SFTP | SSH file-transfer protocol, with typed file/directory requests | Inspect and transfer files through an approved SSH subsystem |
| `sftp` | Interactive or batch command-line SFTP client | Navigate and explicitly control several operations in one session |
| Legacy SCP protocol | Historical remote-shell-based copy mechanism | Only if a documented compatibility requirement and explicit approval exist; not used here |
| FTPS | FTP secured using TLS | Different protocol and server; not interchangeable with SFTP |
| rsync over SSH | Synchronization and incremental transfer | Later lesson for repeated or recoverable dataset transfers |

OpenSSH 9.0 (8 April 2022) changed the default protocol used by its `scp` command from the legacy SCP/rcp protocol to SFTP. A tool name alone does not identify the wire protocol. Older versions, vendor builds or explicit `-O` may use the legacy protocol. Inspect the installed SSH suite version and manuals (`ssh -V`, `man scp`, `man sftp`) before transferring. The server must support the selected mechanism. With current OpenSSH, ordinary `scp` uses the SFTP subsystem. A legacy remote shell may expand wildcard names and interpret shell metacharacters, which requires different quoting. Do not blindly copy legacy quoting patterns into modern SFTP-based commands. Home-directory expansion in some paths depends on server support; do not depend on `~otheruser` expansion. Use explicit reviewed relative or absolute paths. Do not force `-O` or disable strict filename checking (`-T` in `scp`) to work around an unexplained error.

SFTP is not ordinary FTP through TLS and does not require an FTP service or an FTP data-port range. It normally runs as an SSH subsystem on the configured SSH service endpoint. Client `sftp` has its own interactive command grammar; commands are not generally passed to a remote shell. In contrast, legacy SCP involves a remote program invoked through a shell. Server policy can substitute an internal SFTP subsystem or restrict a user to it. A shell-only diagnostic such as remote `sha256sum` might then be prohibited. The permitted administrator/console procedure or an independently verified download can supply evidence instead. Do not weaken an SFTP-only policy to make an exercise pass.

## 4. Syntax, paths, quoting and transfer direction

General forms (review version-specific options):

```text
scp [options] SOURCE DESTINATION
scp [options] SOURCE1 SOURCE2 ... DIRECTORY
sftp [options] DESTINATION
```

A typical remote operand has the structure `[user@]host:path`. `lab-server:stage-in/artifact.csv` selects the verified alias and a path relative to the remote starting context, normally the home directory for this approved test account. `lab-server:/approved/absolute/path/file.csv` selects an absolute path in the remote service's visible filesystem; a chroot can change the visible root. `lab-server:stage-in/` describes a directory and normally derives the filename from the source. A missing path or unexpected existing directory can change interpretation, so choose a fresh explicit filename and inspect the destination before writing. The SFTP client has a remote working directory and a local working directory; `pwd` and `lpwd` inspect them, `cd` and `lcd` change them. Verify both before a relative operation. The shell that launches `scp` removes its own quote delimiters before the program sees its operands. SFTP interactive paths with spaces need quoting within its command grammar; glob metacharacters require appropriate escaping per client version even when the shell is not involved. Avoid wildcard characters, unexpected colons, newlines and uncontrolled names in this lesson.

| Illustrative operands | Direction and effect |
|---|---|
| `./artifact.csv lab-server:stage-in/artifact.csv` | Upload one local file into a named server destination |
| `lab-server:stage-in/artifact.csv ./restored-scp.csv` | Download into a distinct local file |
| `'./part 1.csv' 'lab-server:stage-in/part 1.csv'` | In supported modern SFTP-based scp, local quoting preserves space-containing operand boundaries; remote version still matters |
| `'./part:sample.csv' lab-server:stage-in/colon.csv` | Explicit `./` makes the colon-containing source a local path |
| `lab-server:stage-in/` | Remote directory operand; review resulting pathname |

A hostname and an IPv6 address may need different notation (bracket an IPv6 literal in colon-delimited remote operands). Prefer reviewed aliases. `scp` and `sftp` use uppercase `-P` for the destination port while `ssh` uses lowercase `-p`. Lowercase `scp -p` requests preservation of times and mode bits, not selection of port. URI forms exist in relevant versions, but not needed for these exercises. Avoid remote-to-remote copying here: the path taken, credentials involved and default direct/relay behavior can depend on version and options. A jump host requires prior approval and both identities verified; do not introduce an additional network hop for this exercise.

Do not use `eval` or interpolate uncontrolled path strings into remote shell commands, SSH configurations or SFTP batch files. A safe simple filename profile for this laboratory is a fixed set of names such as `artifact.csv`, `artifact-sftp.csv` and `restored.csv`. For actual filenames containing spaces, exercise fixed quoted values only; a general arbitrary-filename workflow must handle the chosen protocol's grammar and escape rules, not just local shell quoting. Reject traversal components, unexpected absolute paths and symbolic links. Check destination against an approved private directory and its real path. Checking once is not race-proof on a shared writable tree; use an exclusive ordinary-account private workspace and stop if another writer can change the tree.

## 5. Command options and interactive commands

| Option | Tool/context | Meaning and limitation |
|---|---|---|
| `-F FILE` | Both | Reviewed alternate SSH client configuration; apply the same host-trust and identity settings |
| `-P PORT` | Both | Explicit approved SSH service port; use config instead when possible |
| `-i FILE` | Both | User identity selection; prefer dedicated agent and reviewed config |
| `-o NAME=VALUE` | Both | Pass supported SSH option; do not disable host checks or enable forwarding |
| `-B` | scp | Noninteractive authentication; load intended test identity first |
| `-b FILE` | sftp | Execute reviewed batch commands; noninteractive authentication required |
| `-B SIZE` | sftp | Buffer size, not scp's batch flag |
| `-r` | scp / supported sftp CLI | Recursive transfer; scp can follow symbolic links in recursion, so avoid links entirely |
| `-R` | sftp interactive `put`/`get` | Recursive directory copy in documented modern clients; do not confuse with CLI `-R NUM` for request concurrency |
| `-p` | Both | Request time/mode preservation; not a guarantee of identical metadata or owner |
| `-C` | Both | Request SSH compression; may be wasteful on compressed artifacts |
| `-l LIMIT` | Both | Bandwidth limit in Kbit/s in documented OpenSSH versions; confirm installed interpretation |
| `-v` | Both | Diagnostic verbosity; retain privately, redact before sharing |
| `-a` | sftp CLI or supported get/put | Attempt continuation; existing prefix must be correct |
| `-f` | sftp CLI or get/put | Request flush, server extension needed for upload |
| `-O` | scp | Force legacy SCP; awareness only, do not use in this lesson |

The `scp` manual documents zero on success and nonzero on error. Capture the status immediately. GNU `timeout` adds its own possible statuses, such as 124 when its deadline expires; a number alone does not prove a remote cause or rollback. In interactive `sftp`, a failed individual command may not terminate the session. Read each response and check the actual destination. In batch mode, documented failures of important operations such as `put`, `get`, `mkdir` or `cd` normally abort; do not prefix required operations with `-` to ignore errors. A leading `@` can suppress command echo in some clients, not needed here. No interactive `!` local shell escapes, remote delete commands or arbitrary batch content. Always examine return status and final bytes.

| SFTP interactive command | Context |
|---|---|
| `pwd`, `lpwd` | Remote and local current directories |
| `ls stage-in`, `lls artifact.csv` | Inspect only named approved directories/files |
| `cd stage-in`, `lcd PATH` | Change respective working directory; explicitly review actual path |
| `put artifact.csv stage-in/artifact-sftp.csv` | Upload with chosen new filename |
| `get stage-in/artifact-sftp.csv restored.csv` | Download with chosen new filename |
| `put -R payload stage-in/payload` | Recursive upload, only in reviewed fresh test tree and if installed client supports it |
| `get -R stage-in/payload restored-payload` | Recursive download with new destination |
| `reget`, `reput` | Attempt continuation of known matching partial file; theoretical here |
| `version`, `help`, `bye` | Inspect protocol version, help and end session |

Do not confuse `sftp version` (negotiated file-transfer protocol version) with the SSH suite's release (`ssh -V`). Some clients and server extensions offer different operations. In a restricted service, even directory listing may be denied. Do not treat missing permission as an instruction to increase it.

## 6. Safe destinations, directory transfer and metadata

Choose a unique private destination before sending bytes. A transfer utility can replace an existing file, including a previously validated version. A successful transfer into the wrong directory is still a failure of the workflow. Preflight checks must include the expected host/account, remote working directory, exact source path, file type, source stability, destination parent ownership, available bytes and inodes, applicable quotas, permissions, absence of collision and no symlinks. `df -h` or `df -Pk` describes filesystem-level capacity, not necessarily the account's quota; `df -i` describes inode availability. Use only the approved directory. A fresh directory with mode `0700` prevents unrelated ordinary accounts from traversing it under normal discretionary access control; it is not protection against root or a same-user adversary. Keep the test account exclusive to the experiment. Preserve existing valid data. Do not use `mkdir -p` as evidence that a directory was newly created, and do not recursively modify mode/owner.

For directory transfers enumerate a small tree before execution: intended relative regular paths, sizes, digest and file count. Reject links, devices, sockets, FIFOs and unexpected files. `scp -r` can follow symlinks encountered during recursion; modern OpenSSH SFTP recursive traversal does not follow them, but neither is a complete sandbox for untrusted paths. Check the destination layout rather than assuming a trailing slash has rsync's semantics. An illustrative `scp -r ./payload lab-server:stage-in/payload` to a *new* named path differs from copying into an existing directory. Verify tree names and expected counts after transfer. Directory traversal can copy more than expected or increase storage and inode use. Limit this lesson to two small regular files if a directory variant is approved. Do not recursively download a real account's home directory. The next lesson handles rsync selection and trailing slashes.

File contents, mtime, atime, owner, group, mode, ACL, xattrs, security labels, sparse allocation and hard-link relationships are distinct. `-p` requests mode and timestamps from the original in OpenSSH; receiver policy, OS and filesystem may restrict preservation. The remote destination is generally owned by the account performing the write; copying as an ordinary account does not recreate arbitrary ownership. Do not assume identical numeric UID across hosts identifies the same principal. Reading can update atime, and timestamp resolution differs; compare only required properties with the actual policy. Hashing file bytes does not verify ownership, timestamps or ACL. Use `stat -c '%a %u %g %s %Y' -- FILE` on GNU/Linux and compare expected permissions, owner/group policy, size and mtime if required. Do not request metadata preservation blindly if it would introduce unwanted access or special permissions. The CSV is data only, not executable. A private parent protects traversal but does not justify broad file permissions; inspect and fix only the specific owned staged file if policy requires, or reject it. Never copy a private key to a remote server.

## 7. Integrity, provenance, failures and recovery

Integrity verification should start before transmission. Define an immutable source version and compute its expected logical byte count and SHA-256 digest in the trusted source context. Store a small manifest under private permissions. A manifest created after downloading the candidate and compared only to that same candidate is circular; it cannot detect the wrong original. `sha256sum artifact.csv > artifact.sha256` stores a digest and a filename. Run `sha256sum -c artifact.sha256` only in the intended directory with a known trusted manifest whose path list has been reviewed. A malicious manifest can refer to files outside the lab; do not process untrusted paths. Compare exact full 64-character digests, not a visual prefix. `wc -c < artifact.csv` counts bytes; `cmp -s -- artifact.csv restored.csv` compares actual bytes, with status 0 equal, 1 different, greater than 1 error for GNU cmp. A matching hash is strong evidence of content equality relative to the reference, not proof of provenance or safety. A trusted signed manifest or authenticated release channel is required for provenance according to organization policy. No production artifact is fetched here.

```text
Expected version + bytes + trusted hash (before transfer)
                |
     new private staged destination
                |
     transfer status + endpoint evidence
                |
     destination size + digest + file type + required metadata
                |
     distinct round-trip copy and cmp
                |
        all expected checks pass?
           NO                    YES
     reject/quarantine        publish only with approval
     preserve old version     into new versioned destination
     inspect actual state     verify published result
```

A failure can leave a partial output file, an empty file, a complete file whose acknowledgement was lost, or no output at all. Do not treat a nonzero exit as guaranteed absence of side effects. Inspect actual destination and preserve prior valid output. A failed command may also have completed some files in a multi-file transfer; do not accept a directory based on the final file alone. A successful return status is a protocol/program observation, not an independent file verification. If the source changes during reading, the resulting file may not correspond to a single approved version. Check source stability and regenerate a reference only as part of an explicitly new version, not to make a mismatch disappear.

`scp` has no general built-in continuation workflow equivalent to SFTP's `reget`/`reput`. SFTP continuation uses existing file size and matching-prefix assumptions; if the existing prefix is different, the resumed file can be corrupt even when size and status look right. For an uncertain partial file, prefer a fresh destination and restart from an immutable source. For supported continuation, establish source version and prefix compatibility first and verify the whole resulting file afterward. Actual interrupted-transfer behavior depends on server, client, file state and failure timing. This lesson does not execute a network interruption. Lesson 23 owns the incremental/resume comparison. Do not repeat transfers automatically into a previously published path. Do not use deletion, in-place mutation or broad cleanup to fix a failed copy.

Publication is distinct from staging. In an approved same-filesystem environment, rename can make a completed artifact visible as one namespace operation, but ordinary rename can replace a destination; it does not inherently guarantee no-replace or crash durability. Use a new versioned name and an approved no-overwrite publication primitive, or obtain explicit controlled replacement authorization and recovery plan. Never hand a consumer a `.part` file. The local model uses exclusive creation to protect an existing file; it is not an atomic publish or a durable transfer engine. If the copy into a fresh publication file fails midway, reject it and preserve the prior version. Production uses an appropriate transaction/rename/no-replace and durability contract rather than this simplified demonstration.

## 8. Worked calculations and engineering trade-offs

1. CSV size: `id,value\n` has 9 ASCII bytes and `1,5\n` has 4. Total is 13 bytes, or `13 × 8 = 104` bits. No extra CR or byte-order mark is expected. Removing final newline gives 12 bytes and a different digest.
2. If a failed local demonstration retains 5 bytes, 8 bytes are missing. Retained proportion is `5/13 × 100 ≈ 38.46%`; incomplete fraction is `8/13 × 100 ≈ 61.54%`. Correct length of an eventual file would not establish a correct prefix.
3. A SHA-256 digest has 256 bits = 32 bytes; hexadecimal encodes 4 bits per digit, so 64 hexadecimal characters. The manifest's filename and newline are extra bytes beyond the digest text.
4. `4 MiB = 4 × 1,048,576 = 4,194,304 bytes`. At an ideal goodput of `512 KiB/s = 524,288 bytes/s`, the payload alone takes 8 seconds. A full round trip with the same rate takes 16 seconds, excluding SSH setup, filesystem and verification overhead. The actual lesson artifact is 13 bytes; the 4 MiB figure anticipates Lab 05's maximum optional data size, not a requirement to send it now.
5. If the bandwidth setting is expressed in decimal Kbit/s, 512 Kbit/s corresponds to `512,000/8 = 64,000 bytes/s`. It is not 512 KiB/s. Confirm exact tool unit semantics before setting a limit. At that ideal decimal payload rate 4 MiB needs `4,194,304/64,000 = 65.536 seconds`. A configured rate is not measured goodput. Avoid using a transfer limit so high that it affects other services; this tiny fixture needs no performance test.
6. Keeping local source, two distinct server copies and two restored local copies costs `5 × 13 = 65` logical data bytes plus manifest and filesystem overhead. On a larger example, a 2 GiB source, a separate staging copy and a new published copy require 6 GiB across their respective storage locations, not necessarily all on one filesystem. Independently budget free space on each side, include old/partial artifacts and filesystem allocation. Hard links/sparse files, compression and copy-on-write can change physical allocation.
7. Four sequential 20-second wrapper budgets plus one-second termination grace each total 84 nominal seconds, excluding setup and manual delays. A local deadline does not guarantee remote completion or termination. At 1 GiB logical artifact size, three full retries after the original can transfer up to 4 GiB of payload if each attempt sends the whole file, with further overhead. Retrying a wrong path or permission error is not useful; diagnose first.

Trade-offs: scp gives a simple command for known file endpoints; SFTP supports multiple explicit operations and a restricted file-transfer account; rsync can be better for changing large trees but adds options and complexity. Compression can reduce transmitted bytes for highly compressible text, consume CPU and waste time for already compressed weights or archives. Larger SFTP buffers and more outstanding requests may improve throughput on long-latency paths at increased memory cost; keep defaults for small labs. Measuring useful goodput involves validated payload bytes over measured time, not advertised link capacity. The lesson makes no measured network-performance claim. For production, separate authorization, transfer orchestration, artifact validation and publication; choose the tool according to required failure recovery and governance.

## 9. Guided activity 1 — admission and tool inventory

Two tiers: local-only practice requires Python 3, GNU coreutils and `cmp`. Live practice requires the actual approved client/server VMs, working OpenSSH suite and SFTP subsystem, existing strict host trust, permitted ordinary account, dedicated loaded identity, Lab 04 evidence and authorized server console. Do not install packages, enable a daemon or change global configuration merely to satisfy the lesson. If unavailable, record pending. Use `command -v` on the approved machines, not a network probe. Inventory locally:

```bash
for tool in ssh scp sftp python3 sha256sum wc cmp stat timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
```

If the SSH suite is installed, inspect `ssh -V` and the installed manuals; compare with the approved client version and server capability evidence. Do not use `scp -V` as a portable version command. Review Lesson 19's configuration and `ssh -G` only on reviewed static configurations. Require exact resolved hostname, approved port/account, identities, independent trust source, `StrictHostKeyChecking yes`, `IdentitiesOnly yes`, no agent forwarding and no unintended proxy, remote command or forwarding configuration. Prevent multiplexed connection reuse in the stronger commands below (`ControlPath none`, `ControlMaster no`). Require connection timeout and one attempt. The approved baseline for the original `lab-server` alias is not a permission to contact arbitrary network hosts.

**Stop conditions:** absent tool, missing Lab 04 live gate, mismatched host/account, unreviewed configuration or unsupported feature, unknown path, unexpected existing destination, inadequate storage, unverified permission or concurrent writers. If any stop condition occurs, don't proceed with live commands. Do not downgrade crypto or host checks, broaden permissions, use sudo, or bypass proxy/access restrictions. All commands that touch the server below are conditional, not an automated script to run blindly.

## 10. Guided activity 2 — executable offline transfer-integrity model

This model uses only ordinary local filesystem operations in a fresh private temporary directory, with fixed files under client, stage-in and published subdirectories. No network protocol is implemented. It tests independent integrity and safe destination decisions. It deliberately simulates a partial write rather than interrupting a live transfer. Use an ordinary user account. Save the code as `transfer-model.py` in a private working directory and execute it using `timeout -k 1s 20s python3 transfer-model.py`. Do not run with root. Review the code first; the model expects `sha256sum`, `wc`, `cmp` and `cp` on `/usr/bin:/bin` and creates at most tiny synthetic files. The file copy guard limits source sizes, rejects links and refuses overwrites; it is restricted to owned private paths, not a production filesystem sandbox. Python assertions here are explicit checks that raise on failure, not optimized-away `assert` statements. No real credentials or remote files are used.

```python
import hashlib
import os
from pathlib import Path
import shutil
import stat
import subprocess
import tempfile

# Local file-copy model only. No SSH client, listener or remote account.
if os.geteuid() == 0:
    raise SystemExit('Run as an ordinary user, not root')
os.umask(0o077)
checks = 0

def check(label, condition):
    global checks
    if not condition:
        raise AssertionError(label)
    checks += 1
    print('PASS:', label)

def run(*argv, cwd=None):
    return subprocess.run(argv, cwd=cwd, env={'PATH': '/usr/bin:/bin', 'LC_ALL': 'C'},
                          capture_output=True, timeout=3, check=False)

def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()

def mode(path):
    return stat.S_IMODE(path.stat().st_mode)

def copy_new(source, target, interrupt_after=None):
    # Intentionally limited to owned, private directories and fixed lab paths.
    # No protection claim against a concurrent same-user adversary.
    if source.is_symlink() or not source.is_file():
        raise ValueError('Not a regular non-symlink source')
    if source.stat().st_size > 4096:
        raise ValueError('Source exceeds lab limit')
    with source.open('rb') as src, target.open('xb') as dst:
        if interrupt_after is not None:
            dst.write(src.read(interrupt_after))
            raise InterruptedError('Synthetic partial write, not a network fault')
        shutil.copyfileobj(src, dst, length=1024)

with tempfile.TemporaryDirectory(prefix='transfer-model-') as tmp:
    root = Path(tmp)
    client, stage, published = [root / name for name in ('client', 'stage-in', 'published')]
    for d in (client, stage, published):
        d.mkdir(mode=0o700)
    check('private workspace and three private directories', all(mode(d) == 0o700 for d in (root, client, stage, published)))
    check('workspace owned by current user', all(d.stat().st_uid == os.geteuid() for d in (root, client, stage, published)))
    source = client / 'artifact.csv'
    expected = b'id,value\n1,5\n'
    with source.open('xb') as f:
        f.write(expected)
    expected_hash = hashlib.sha256(expected).hexdigest()
    manifest = client / 'artifact.sha256'
    result = run('sha256sum', 'artifact.csv', cwd=client)
    check('source checksum command succeeds', result.returncode == 0)
    manifest.write_bytes(result.stdout)
    check('manifest independent expected hash', result.stdout.decode().split()[0] == expected_hash)
    check('fixture size and permissions', source.stat().st_size == 13 and mode(source) == 0o600)
    check('manifest verification', run('sha256sum', '-c', 'artifact.sha256', cwd=client).returncode == 0)
    check('independent wc byte count', run('wc', '-c', 'artifact.csv', cwd=client).stdout.split()[0] == b'13')
    # Distinct copies model the two transfer paths; these are NOT scp/sftp calls.
    scp_model = stage / 'artifact.csv'
    sftp_model = stage / 'artifact-sftp.csv'
    copy_new(source, scp_model)
    copy_new(source, sftp_model)
    check('two modeled destination filenames', {p.name for p in stage.iterdir()} == {'artifact.csv', 'artifact-sftp.csv'})
    check('modeled destination sizes', all(p.stat().st_size == 13 for p in (scp_model, sftp_model)))
    check('modeled destination digests', all(digest(p) == expected_hash for p in (scp_model, sftp_model)))
    for p, name in ((scp_model, 'restored-scp.csv'), (sftp_model, 'restored.csv')):
        copy_new(p, client / name)
        check('independent round trip ' + name, run('cmp', '--', str(source), str(client / name)).returncode == 0)
    check('destination owner and modes', all(p.stat().st_uid == os.geteuid() and mode(p) == 0o600 for p in (scp_model, sftp_model)))
    # Metadata can differ even when contents match. Set a deterministic old mtime.
    os.utime(source, (1700000000, 1700000000))
    check('identical bytes can have different mtime', digest(scp_model) == expected_hash and scp_model.stat().st_mtime_ns != source.stat().st_mtime_ns)
    meta = stage / 'metadata-copy.csv'
    r = run('cp', '-p', '--', str(source), str(meta))
    check('local cp -p succeeds', r.returncode == 0)
    check('local cp -p preserves mode and mtime', mode(meta) == mode(source) and meta.stat().st_mtime_ns == source.stat().st_mtime_ns)
    check('metadata-preserving local copy bytes', digest(meta) == expected_hash)
    # Changed data with the same length must fail integrity validation.
    corrupt = stage / 'corrupt.csv'
    copy_new(source, corrupt)
    corrupt.write_bytes(expected.replace(b'1,5', b'1,6'))
    check('corrupted file same size', corrupt.stat().st_size == 13)
    check('same-size corruption rejected by digest', digest(corrupt) != expected_hash)
    check('cmp reports difference', run('cmp', '-s', '--', str(source), str(corrupt)).returncode == 1)
    partial = stage / 'partial.csv'
    try:
        copy_new(source, partial, interrupt_after=5)
    except InterruptedError:
        check('synthetic interruption retained five bytes', partial.read_bytes() == expected[:5])
    else:
        raise AssertionError('interruption not raised')
    check('partial artifact rejected', partial.stat().st_size != 13 and digest(partial) != expected_hash)
    # Restart into a distinct fresh path, rather than appending to uncertain data.
    restarted = stage / 'restart.csv'
    copy_new(source, restarted)
    check('fresh restart validates', restarted.read_bytes() == expected and digest(restarted) == expected_hash)
    before = scp_model.read_bytes()
    try:
        copy_new(corrupt, scp_model)
    except FileExistsError:
        check('existing destination protected', scp_model.read_bytes() == before)
    else:
        raise AssertionError('overwrite permitted')
    missing = client / 'missing.csv'
    r = run('cp', '--', str(missing), str(stage / 'missing-copy.csv'))
    check('local missing-source failure and no output', r.returncode != 0 and not (stage / 'missing-copy.csv').exists())
    # Local literal filename: never interpreted by a shell.
    spaced = client / 'part 1:sample.csv'
    copy_new(source, spaced)
    copy_new(spaced, stage / 'part 1:sample.csv')
    check('space and colon in literal filename', digest(stage / spaced.name) == expected_hash)
    link = client / 'link.csv'
    link.symlink_to(source.name)
    try:
        copy_new(link, stage / 'link-copy.csv')
    except ValueError:
        check('symlink source rejected by local guard', not (stage / 'link-copy.csv').exists())
    else:
        raise AssertionError('symlink accepted')
    # Publish a separate validated copy in the private local model.
    final = published / 'artifact.csv'
    check('publication candidate verified', digest(restarted) == expected_hash and restarted.stat().st_size == 13)
    copy_new(restarted, final)
    check('published artifact verifies', final.read_bytes() == expected and digest(final) == expected_hash)
    try:
        copy_new(corrupt, final)
    except FileExistsError:
        check('previous publication preserved', final.read_bytes() == expected)
    else:
        raise AssertionError('publication overwritten')
    check('original source and trusted manifest unchanged', source.read_bytes() == expected and manifest.read_bytes() == result.stdout)
    print('CSV bytes=13; SHA-256=' + expected_hash)
    print('Synthetic partial bytes=5; remaining=8; no network transfer')
check('temporary workspace removed', not root.exists())
print(f'{checks} checks passed; local filesystem model only')
```

Expected: 32 checks pass with 13-byte fixture and full SHA-256 agreement. A same-size changed CSV fails digest and byte comparison. A synthetic interrupted copy retains 5 bytes and is rejected; a fresh restart matches. The original destination and prior publication survive an attempted collision; the temporary directory is removed on normal completion. If the wrapper terminates unexpectedly, it does not establish cleanup; inspect only the exact private workspace created by this run and confirm ownership before a reviewed cleanup. The expected digest is `0651cb0dd358dd3ae9a73649d227baaef80bdd29bdcfcc0236f2be543746203e`, computed from the exact ASCII fixture with final newline. The local model uses an independent checksum command and Python hashlib, plus actual `cmp` and `cp -p`. Its metadata test is about local GNU cp, not SCP/SFTP. The result is not live authentication or file transfer. Do not use it to claim Lab 05 completion.

## 11. Guided activities 3 and 4 — prepare a private live workspace and perform SCP

**Conditional live procedure.** Only after §9 admission, perform the following separate activities in the appropriate VM consoles. The instructions intentionally require a fresh remote `stage-in` directory rather than overwrite an existing one. If it already exists, stop, review ownership and previous run with the instructor, and obtain a fresh disposable account/home or approved separate staging procedure before following the exact commands. No cleanup of old unknown data is allowed. Use separate terminals for client and server. On the client set `LAB_DIR` to the already provisioned private lab root from Lesson 19 (absolute real path, directory owned by the test user, no symlink components, no group/other writers). Confirm its configuration and known_hosts are the previously verified files, and the dedicated agent has the approved identity. The following block is meant to be executed in a dedicated Bash shell, with `exit` on failed guard. Record the generated path privately; subsequent blocks assume that same shell and current directory. Do not create a real home `.ssh` directory here.

```bash
set -eu
umask 077
: "${LAB_DIR:?Set the verified existing lab root first}"
[[ $EUID -ne 0 && $LAB_DIR = /* && -d $LAB_DIR && ! -L $LAB_DIR && -O $LAB_DIR ]]
[[ $(realpath -e -- "$LAB_DIR") = "$LAB_DIR" ]]
[[ -f "$LAB_DIR/lab-ssh.conf" && ! -L "$LAB_DIR/lab-ssh.conf" && -O "$LAB_DIR/lab-ssh.conf" ]]
# Manual admission above is mandatory: path checks are not trust checks.
TRANSFER_DIR=$(mktemp -d "$LAB_DIR/transfer.XXXXXXXX")
cd -- "$TRANSFER_DIR"
( set -C; printf 'id,value\n1,5\n' > artifact.csv )
( set -C; sha256sum artifact.csv > artifact.sha256 )
[[ $(wc -c < artifact.csv) -eq 13 ]]
sha256sum -c artifact.sha256
stat -c '%a %u %s %Y' -- artifact.csv
```

The path check rejects symlinked ancestors through canonical-path equality, but it does not prevent concurrent changes or confirm permissions throughout the path. Human admission and exclusive workspace remain mandatory. `set -C` enables no-clobber for the file creation redirections in the subshell. Keep source and manifest stable. If a command fails, stop and inspect; the terminal may close due to `set -e`. Do not rerun setup against a previously used path.

On the approved server console as the ordinary test account, first confirm `id -un`, `pwd -P` after entering the verified home, actual directory ownership and available storage. Ensure this is the intended home and service-visible starting directory, not a chroot mismatch. Run only on the disposable account after approval. No preexisting stage-in allowed, even a dangling link. Do not use sudo.

```bash
set -eu
umask 077
[[ $EUID -ne 0 && -d $HOME && -O $HOME && ! -L $HOME ]]
cd -- "$HOME"
[[ $(pwd -P) = "$HOME" ]]
id -un
[[ ! -e stage-in && ! -L stage-in ]]
df -Pk -- .
df -i -- .
mkdir -m 700 -- stage-in
stat -c '%a %u %n' -- stage-in
```

Confirm the actual account and stage-in permissions and empty state out of band before proceeding. These checks do not automatically establish quota, account identity, authorization, or absence of other writers; check the environment and approved console evidence. If the server's SFTP starting path is different, stop and review instead of guessing paths. The original roadmap's baseline SCP command is `scp -F "$LAB_DIR/lab-ssh.conf" ./artifact.csv lab-server:stage-in/artifact.csv`. Use the following guarded variant for the actual live exercise. It requires OpenSSH's SFTP-based scp default and the already reviewed dedicated agent. Run once in the prepared client shell. Inspect the server independently if any step fails. Do not make repeated retries.

```bash
# Client VM; in the previously verified fresh TRANSFER_DIR.
[[ $(pwd -P) = "$TRANSFER_DIR" && ! -L artifact.csv && -f artifact.csv ]]
sha256sum -c artifact.sha256
# Manually confirmed new server path, strict host trust, expected account and tool version.
if timeout -k 1s 20s scp -B -F "$LAB_DIR/lab-ssh.conf" \
    -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 \
    ./artifact.csv lab-server:stage-in/artifact.csv; then
    printf 'Upload reported success; verify server independently\n'
else
    rc=$?; printf 'Upload failed: %s; stop and inspect staged state\n' "$rc" >&2
    exit "$rc"
fi
```

On the server console inspect only `stage-in/artifact.csv`: confirm regular file, not symlink, owned by the intended account, expected size 13, policy-appropriate mode and full SHA-256. Compare the digest against the original client manifest through the approved evidence channel. The original roadmap also requires remote checksum command verification; if ordinary remote exec is separately authorized and supported, use the fixed command in §13 after the uploads. The destination may be complete despite a timeout; do not rerun blindly. After independent confirmation, download the SCP result into a new local filename:

```bash
[[ $(pwd -P) = "$TRANSFER_DIR" && ! -e restored-scp.csv && ! -L restored-scp.csv ]]
if timeout -k 1s 20s scp -B -F "$LAB_DIR/lab-ssh.conf" \
    -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 \
    lab-server:stage-in/artifact.csv ./restored-scp.csv; then
    [[ -f restored-scp.csv && ! -L restored-scp.csv ]]
    cmp -- artifact.csv restored-scp.csv
    sha256sum artifact.csv restored-scp.csv
    stat -c '%a %u %s %Y' -- restored-scp.csv
else
    rc=$?; printf 'Download failed: %s; stop\n' "$rc" >&2; exit "$rc"
fi
```

Confirm original source digest, returned status, exact bytes and required metadata. A returned success with failed `cmp` is a failed integrity gate. A source change is not acceptable. Keep the restored file separate. These are expected outcomes, not pre-recorded live observations.

## 12. Guided activities 5 and 6 — SFTP interactive and directory/metadata variant

Use the same approved test account and configuration. Independently confirm `stage-in/artifact-sftp.csv` is absent, stage directory remains private and the prior SCP output is intact. In the client shell ensure `restored.csv` absent and source manifest passes. Choose **one** of the interactive or batch methods below; do not repeat into the same filenames. The interactive original roadmap command is `sftp -F "$LAB_DIR/lab-ssh.conf" lab-server`; use this bounded equivalent, where 90 seconds is a nominal interactive session budget, not a transfer-time measurement. Keep commands ready on paper and stop if any error, unexpected path or trust prompt occurs. A timeout requires actual state inspection before any new attempt.

```bash
[[ $(pwd -P) = "$TRANSFER_DIR" && ! -e restored.csv && ! -L restored.csv ]]
sha256sum -c artifact.sha256
# Conditional: reviewed dedicated identity, exact server stage-in state and path.
timeout -k 1s 90s sftp -F "$LAB_DIR/lab-ssh.conf" \
    -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 lab-server
```

At the `sftp>` prompt type the following one at a time. Verify `pwd`, `lpwd`, `ls stage-in` and local source before `put`. Do not paste the whole sequence unattended; stop on any unexpected result. The original `ls` inspection is scoped to `stage-in` rather than listing the entire account home.

```text
pwd
lpwd
ls stage-in
put artifact.csv stage-in/artifact-sftp.csv
get stage-in/artifact-sftp.csv restored.csv
bye
```

Expected: upload into separate server filename, download into new local file. Check server state independently before `get`, where practical; no destructive commands. The stronger noninteractive alternative below uses a fixed reviewed batch and assumes the same prior admission, confirmed absence of both destinations and source stability. If interactive already ran, do not execute this alternative on the same names. Separate `put` and `get` responses appear in client evidence; the later verification step remains required. Batch failures must not be ignored.

```bash
[[ $(pwd -P) = "$TRANSFER_DIR" && ! -e restored.csv && ! -L restored.csv ]]
sha256sum -c artifact.sha256
( set -C; cat > transfer.batch <<'SFTP'
pwd
lpwd
ls stage-in
put artifact.csv stage-in/artifact-sftp.csv
get stage-in/artifact-sftp.csv restored.csv
bye
SFTP
)
if timeout -k 1s 20s sftp -b transfer.batch -F "$LAB_DIR/lab-ssh.conf" \
    -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 lab-server; then
    printf 'Batch reported success; verification still required\n'
else
    rc=$?; printf 'Batch failed: %s; stop and inspect\n' "$rc" >&2; exit "$rc"
fi
```

For the required directory-transfer understanding, draw a two-file `payload/` tree and predict the exact destination layout for a fresh named directory and for an existing directory. If a separate directory variant is specifically authorized, use a new private path and construct two tiny regular files with a pre-transfer manifest; validate paths and count and refuse symlinks. Illustrative command forms are `scp -r -F CONFIG ./payload lab-server:stage-in/payload` and SFTP `put -R payload stage-in/payload-sftp`. Apply the same reviewed options, deadline, fixed alias and stage preflight as above; these are syntax illustrations, not extra scheduled live invocations. Do not use `-r` against an unknown tree. Compare required mode and mtime after a separate `-p` variant into new paths; do not assume timestamps/owner preservation or make permission changes outside those exact owned test files. The model in §10 demonstrates metadata distinction without requiring another network transfer.

## 13. Guided activities 7 and 8 — independent verification, failure test and cleanup

Use the authorized server console to verify actual stage content (both files only, unless the separate directory variant is explicitly approved). Check that actual observed contents match intended file count, mode/owner, size and digest. The following assumes the same verified server home, private stage-in, fresh account and ordinary user. The console digest is compared against the original client manifest; do not merely compare the two server copies to each other.

```bash
set -eu
[[ $EUID -ne 0 && $(pwd -P) = "$HOME" && -d stage-in && -O stage-in && ! -L stage-in ]]
[[ $(stat -c '%a' -- stage-in) = 700 ]]
# In the basic two-file variant, reject unexpected entries before any further operation.
shopt -s nullglob dotglob
entries=(stage-in/*)
[[ ${#entries[@]} -eq 2 ]]
for f in stage-in/artifact.csv stage-in/artifact-sftp.csv; do
    [[ -f $f && ! -L $f && -O $f ]]
    [[ $(wc -c < "$f") -eq 13 ]]
    stat -c '%a %u %g %s %Y' -- "$f"
    sha256sum "$f"
done
```

If additionally permitted, the original roadmap's fixed remote checksum operation can be performed using the approved client config: `ssh -F "$LAB_DIR/lab-ssh.conf" lab-server 'sha256sum stage-in/artifact.csv'`. Use bounded wrapper, strict checking, approved account, and connection-sharing prevention. If the account is SFTP-only, do not execute it; use the approved console result instead. Do not generate commands from server-returned paths. For a permitted ordinary shell account, the conditional guarded form is:

```bash
if timeout -k 1s 12s ssh -F "$LAB_DIR/lab-ssh.conf" -T -n \
    -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 lab-server \
    'sha256sum stage-in/artifact.csv'; then
    printf 'Compare returned full digest to original trusted manifest\n'
else
    rc=$?; printf 'Remote checksum unavailable: %s; use approved console or stop\n' "$rc" >&2
    exit "$rc"
fi
```

Back in the prepared client shell, verify both independently downloaded files and original manifest. The test should fail for any mismatched or missing artifact. Do not update the manifest to fit the results. The loop operates on fixed new names only.

```bash
[[ $(pwd -P) = "$TRANSFER_DIR" ]]
sha256sum -c artifact.sha256
for f in restored-scp.csv restored.csv; do
    [[ -f $f && ! -L $f && -O $f && $(wc -c < "$f") -eq 13 ]]
    cmp -- artifact.csv "$f"
    sha256sum "$f"
    stat -c '%a %u %g %s %Y' -- "$f"
done
```

**Required negative test:** one approved attempt with an intentionally missing local source. First confirm the exact `missing.csv` source is absent on the client and `stage-in/missing-copy.csv` is absent on the approved server. A client may still establish an SSH connection before detecting the local source failure; do not run this against an unapproved server. Only after the positive baseline, run once and record nonzero status plus independent evidence that the known server files are unchanged. A failure alone is not proof of the missing-file cause; check diagnostics and absence. The following conditional variant preserves the caller's status handling under `set -e`:

```bash
[[ $(pwd -P) = "$TRANSFER_DIR" && ! -e missing.csv && ! -L missing.csv ]]
if timeout -k 1s 20s scp -B -F "$LAB_DIR/lab-ssh.conf" \
    -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
    -o ForwardAgent=no -o ControlMaster=no -o ControlPath=none \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 \
    ./missing.csv lab-server:stage-in/missing-copy.csv; then
    printf 'Unexpected success; stop and investigate\n' >&2; exit 1
else
    rc=$?; printf 'Nonzero status %s; verify cause and destination state\n' "$rc"
fi
```

The model's local missing-source test is not this live test. If live unavailable, mark both negative transfer and positive transfer pending. Stop if unexpected contents, ownership, mode or size occur. Retain approved evidence; do not publish any unverified data. Clean up only owned test files from this run after recording checks and confirming no other process is using them. On the server console compare the exact stage contents to your inventory and remove only the two explicitly authorized test artifacts, followed by `rmdir stage-in` if empty; if a partial/extra file exists, do not use broad deletion—review it and obtain approval separately. On client inspect the exact generated transfer directory, retain manifest and sanitized results in the authorized evidence location, remove only identified disposable copies, then remove directory if empty. Do not touch `lab-ssh.conf`, `known_hosts`, agent identities, prior artifacts or other users' files. Do not use recursive force removal or terminate unrelated sessions. Cleanup should be reviewed, not automated against unknown paths. An unavailable live environment cannot pass the remote cleanup gate.

## 14. Troubleshooting, compatibility and industry scenarios

| Observation | Hypothesis to check | Independent evidence and safe action |
|---|---|---|
| `Could not resolve hostname` | Wrong alias/actual DNS name | Review evaluated static config, application resolver and approved destination; do not substitute an arbitrary IP |
| Refused/timed out | Incorrect port, unavailable listener, route or filtering | Reuse Lesson 27 single-endpoint diagnosis; do not scan other hosts or weaken firewall |
| Host-key mismatch | Legitimate rebuild or unexpected identity | Stop, preserve trust record, verify independently; no bypass |
| `Permission denied (publickey)` | User/key/policy mismatch | Reuse Lesson 27, approved server evidence; no guessing or broad mode changes |
| SFTP subsystem rejected | Server configuration/policy or version mismatch | Ask authorized administrator; do not force legacy protocol blindly |
| Local source missing | Local working directory/operand error | Inspect exact local path; no arbitrary search of account data |
| Remote path missing | Wrong starting directory or nonexistent parent | Inspect `pwd` and authorized directory; don't create outside workspace |
| Permission denied during put/get | Destination/source filesystem policy | Verify account, directory traversal rights, ACL/quota; no sudo/chmod 777 |
| Disk full | Bytes/inodes/quota exhausted | Inspect approved capacity; reject partial output; do not delete existing data |
| Successful copy but hash mismatch | Wrong version, modified source, partial prefix or endpoint error | Preserve reference, isolate suspect candidate, identify source version, fresh verified restart |
| Unexpected file count or path | Directory semantics, pattern or symlink issue | Stop; inspect scoped tree; preserve previous result |
| Lost connection | Outcome uncertain | Inspect actual remote state via approved console; do not blindly retry |
| Mode or timestamp mismatch | Receiver policy, version or FS resolution | Compare explicit metadata contract; reject or approved narrow correction |

Use exact installed manuals and approved distribution documentation. OpenBSD upstream manuals may describe newer options than the Linux package; distro backports, BusyBox/Dropbear clients, Windows OpenSSH and GUI SFTP clients may differ. WSL and container environments have different path roots, mounts, ownership and service availability. A remote SFTP chroot presents a different path namespace. Network routes and VM/private network policies vary. If the tools are absent or the network cannot be safely isolated, use the offline exercise and mark the live gate pending. No package install, remote daemon provisioning or real endpoint needed for the offline part. Functional references for installed environments: `man scp`, `man sftp`, `man ssh_config`, `man sha256sum`, `man cmp`, `man stat`; use versions from the actual machines. Do not infer current suite features merely from the underlying Linux kernel version.

Industry applications: software engineers deliver a release bundle to a private staging directory and compare its trusted manifest; data engineers move a bounded sample to a processing node and validate version/count; DevOps engineers retrieve a narrowly scoped diagnostic artifact without broad access; SREs preserve evidence and isolate incomplete artifacts; backend engineers exchange a synthetic dataset with a test service; ML/MLOps engineers transfer immutable model checkpoints and evaluation reports to an approved registry ingestion process; GenAI/agent teams handle model-generated artifacts with explicit path/authorization constraints and no arbitrary shell interpolation; AI infrastructure engineers plan storage and network costs for repeated model distribution. These applications reuse this lesson's basic principles, not production deployment instructions. Large-scale object stores, signed artifact provenance, distributed replication, MLOps registry deployment, transactional orchestration and policy enforcement belong to later roadmaps. Secure copy does not replace versioning, recoverable backups or policy-controlled artifact publication.

## 15. Independent practice, mastery and downstream navigation

Complete the following without copying the guided model's solutions. Use synthetic values only and label theory, local actual and live actual evidence separately. If live prerequisites are missing, the VM items remain pending rather than being graded as passed. All local work must use a fresh private temporary directory and bounded small regular files.

1. Explain the four distinct gates: server identity, user authentication, file authorization and data integrity. Give one scenario where the first three pass but the fourth fails.
2. Draw the upload and download data path for one artifact, including the account and filesystem on each side.
3. Compare the SCP command, legacy SCP protocol, SFTP and FTPS. Explain why a tool name is insufficient to determine its wire protocol.
4. Interpret four supplied source/destination operands, including a local filename containing a colon; identify which side reads and writes.
5. Predict the result of a remote relative path versus an absolute path in an approved chroot scenario; describe the necessary preflight check.
6. Design an explicit reviewed command for a fixed filename with a space. Explain the local shell and SFTP command parser differences; do not execute a remote command against an unapproved endpoint.
7. Compare `ssh -p`, `scp -P`, `scp -p`, SFTP CLI `-R` and interactive `put -R`. Confirm applicable options in the installed manuals if available.
8. Create a new 19-byte or other independently selected small synthetic file and manifest; copy it locally into a fresh path and verify using two separate tools.
9. Create a same-length altered candidate and demonstrate rejection without changing the original manifest.
10. Construct a two-file directory inventory with one extra symlink; explain which entries to reject before any recursion and why scp and SFTP can differ.
11. Compare a content-preserving local copy and a metadata-preserving local copy; explain which metadata is not covered by a hash.
12. Design a 2 MiB staged-transfer storage and time budget under an explicitly stated goodput assumption, including the old valid artifact and possible partial file.
13. Given a simulated disconnected transfer whose output exists, define a decision tree for restart versus verified continuation. Do not assume a known prefix or successful rollback.
14. If authorized live tools and VMs are present, perform a distinct fresh-name file upload/download exercise and a single approved missing-source negative case, capturing sanitized status and independently verified hash, count and account. Otherwise design the evidence plan and mark live pending.
15. Write a short handoff note for an engineer receiving an artifact, including version, relative name, size, trusted digest, permissions, actual verification, known limitations and cleanup plan. Explain why a hash alone does not authorize execution.

**Mastery rubric (20 points).** Award 0, 1 or 2 points per criterion: protocol/tool distinctions; path and direction reasoning; quoting and safe names; host/user authorization; destination safety; independent manifest and size checks; exact round-trip and metadata checks; failure/recovery reasoning; resource calculations and trade-offs; independent evidence and cleanup. Zero means incorrect or absent, one partial, two correct and independently demonstrated or explained where theoretical. Suggested threshold 16/20 (80%), with all security and integrity gates mandatory regardless of score. The learner must independently predict, execute and explain results; guided output alone is not mastery. A failed integrity or trust gate blocks advancement of the corresponding practical competency. Live acceptance additionally requires actual approved SCP and SFTP transfers, known tool/protocol versions, expected source/destination, exact trusted digest/size and separate round trip, one verified missing-source failure, correct account/metadata and no out-of-lab writes. The offline model can pass only its local verification gate. If an approved remote environment is absent, report live readiness pending; do not claim remote mastery.

**Evidence template:** environment tier; authorized target label (not real identifying infrastructure); suite and protocol version; source version and relative path; expected size/digest; chosen remote relative path; method; observed process status; actual destination size/digest/mode/count; round-trip comparison; negative test outcome; remaining unknowns; cleanup result. Keep raw configs, credentials, identifying addresses, private key paths and full verbose logs private. Only share authorized sanitized evidence. No paid services, actual models or production data are required.

**Revision checklist:** verify identities before sending; use exact paths; separate source, stage and final; bound attempts; treat exit statuses as evidence; preserve prior valid data; compare to a trusted independent reference; inspect metadata and cleanup. If you cannot explain why a same-size altered file is invalid or why a successful local model is not a live transfer, repeat the corresponding exercise.

**Next file:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`. Reuse the immutable source and independent manifest concepts. Lab 05 will later require SCP, SFTP and rsync or explicit pending tool status; do not prematurely attempt the next lesson or claim its practical gate.
