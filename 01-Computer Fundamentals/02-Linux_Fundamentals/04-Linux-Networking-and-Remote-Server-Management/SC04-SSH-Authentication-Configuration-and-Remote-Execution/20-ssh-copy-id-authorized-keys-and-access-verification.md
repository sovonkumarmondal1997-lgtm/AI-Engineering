# SSH public-key provisioning, authorized_keys and access verification

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**File:** `20-ssh-copy-id-authorized-keys-and-access-verification.md`  
**Suggested study:** 3–5 hours, plus supervised private-VM practice. This is a study estimate, not a required pace.

## 1. Purpose, prerequisites and outcomes

An engineer who can generate a key and connect to a known server still needs a controlled way to grant and withdraw access. The key must be authorized for the intended account, the server must actually use the authorization source, and a fresh session must prove that the intended credential worked. An existing session, a successful file write or the message “key added” is not enough. This lesson joins these checks into a safe operational sequence.

Reuse Lesson 17 for independent host fingerprint verification and `known_hosts`; Lesson 18 for a disposable key pair, interactive passphrase handling and a dedicated agent; Lesson 19 for reviewed `lab-ssh.conf`, aliases and effective configuration. Reuse Module 02 for ownership, permission bits, file comparison, safe backups and recovery. If any prerequisite is missing, complete it before changing an access file. Do not redo network routing, cryptography mathematics or server-hardening policy here. Lesson 21 covers detailed remote command execution and quoting; Lesson 36 expands hardening and rotation.

By the end you should be able to:

- Explain the difference between possession of a private key, a public-key authorization record, server host trust, account authorization and an established session.
- Interpret plain and restricted `authorized_keys` records without confusing labels with identity.
- Identify the effective server authorization source and explain permission and ownership checks.
- Plan a reversible single-key provisioning transaction, using `ssh-copy-id` where supported or an approved console workflow.
- Demonstrate a fresh successful login with one intended key and rejection of one independently generated unauthorized key, using the same verified test account.
- Retire a precisely identified obsolete authorization only after proving alternate access, then independently verify both old-key rejection and replacement-key success.
- Produce sanitized evidence and stop or restore safely when a check fails.

**Scope:** authorized private laboratory VMs, ordinary disposable test accounts and test keys. No production hosts, external SSH targets, root login, real credentials, daemon-policy modifications, public listeners or paid infrastructure. If the suitable VM or OpenSSH utilities are absent, perform the offline activity and retain the live outcome as pending.

## 2. Mental model: who trusts whom?

Imagine a new engineer needs access to a private development VM. The VM owner authorizes a particular public key for the engineer's test account. The workstation retains the corresponding private key. On each new SSH connection, the client first verifies the server's identity (Lesson 17). Only then can user authentication proceed over the protected connection. The server checks whether the public key is an acceptable authenticator for the requested account and validates the signature produced using its private counterpart. Server policy may demand additional authentication before a session is granted.

```text
WORKSTATION                               SERVER (test account)
verified known_hosts <--- host proof ---- server host key
client private key   ---- signed data --> sshd
client public key    ---- key identity --> authorized public keys
                                     |--> account/policy restrictions
                                     '--> session if all gates pass
```

Host trust and user authorization are different directions of trust. A known host key does not grant login, and an authorized user key does not establish server identity. Public-key authorization does not mean the public key is secret. It means someone with the corresponding signing capability is permitted to authenticate under specific conditions. A public key is safe to transmit to the approved administrator through a trusted workflow, but substitution of that key would grant the wrong person access. Validate the full intended fingerprint at both ends; never rely on an email address or a comment.

The SSH public-key protocol can first query whether a key is acceptable and then send a signed authentication request, or send the signed request directly. The signature includes protocol data associated with the session. A query that a key is acceptable is not proof that the holder has the private key or that all required authentication steps completed. The private key and its passphrase are not sent to the server in public-key authentication. An agent may provide signatures locally; its availability does not itself authorize an account.

| Object | Typical owner and location | What it establishes |
|---|---|---|
| User private key | Client owner, protected local file or hardware | Signing capability when usable |
| User public key | Client public file and approved server authorization source | Key identity, not proof of possession |
| `known_hosts` | Client | Expected server key binding |
| `authorized_keys` | Server-side account or managed authorization path | Candidate user-key authorization |
| `sshd_config` | Server administrator | Authentication, account and session policy |
| Established session | Client and server runtime | A connection authenticated under earlier conditions |

A public-key line, private key, account policy, authentication method and session all have independent lifecycles. Removing one local file does not undo authorization on a remote host. Likewise, a connection that is already open may remain active after its authorized record is removed. Verify a **new** connection, not a reused multiplexed session.

## 3. Authorized key file format and identity

A common OpenSSH per-user authorization source is `~/.ssh/authorized_keys`. Here `~` denotes the server-side account's actual home directory, not the workstation home and not necessarily `/home/learner`. Effective server configuration determines whether that location is used at all. Some systems also consult a second file, centrally managed paths, a command-based lookup or trusted user certificate authorities. Do not assume that editing one file changes all authentication sources.

Each ordinary record occupies one line, with an optional options field followed by key type and a Base64 public-key blob, then an optional descriptive comment. Blank lines and comment lines are permitted. The following deliberately incomplete strings are for interpretation, not installation:

```text
# reviewed synthetic example only; ellipses are NOT usable key data
ssh-ed25519 AAAA... lab-training-key
restrict ssh-ed25519 AAAA... lab-restricted-key
```

| Field | Meaning | Common mistake |
|---|---|---|
| Options | Server-side constraints on use of this key | Removing an option to make an example work |
| Key type | Key representation/algorithm name | Assuming a type alone proves algorithm acceptance |
| Base64 blob | Encoded public-key identity | Matching a short prefix instead of full key |
| Comment | Descriptive label | Assuming a comment is a username or credential ID |

The comment is not the identity. Two public-key lines with different comments may encode exactly the same key. Two records with the same comment can encode different keys. A fingerprint is derived from the key's binary representation, not the comment; compare the complete `SHA256:` value or exact validated blob. An options-bearing duplicate may change effective authorization, so duplicate entries are not automatically harmless. Investigate all occurrences before retiring an identity. Do not normalize or rewrite unknown entries with a naive split, grep substitution or a regular expression. The OpenSSH syntax permits quoted options with spaces and commas, and certificate records differ from plain keys. A reviewer must preserve options, ordering and untouched bytes. Never paste a private key or a private-key PEM block into the authorization file.

### Worked interpretation

Suppose `recovery`, `new` and `denied` are three independently generated keys. The file initially contains recovery. Adding new should produce two authorized identities, not replace recovery. A valid signature from denied must still fail if denied is not authorized by any configured source. A new-key signature over altered data fails even when the key is authorized. These are two different failure gates: membership and proof. Later, retire only the intended new test key to restore the initial two-line/comment baseline. A comment-only change should not produce a new cryptographic identity.

## 4. Ownership, permissions and effective server policy

Use Module 02's ownership and permission controls rather than changing files until login happens. For this lab, an account-owned `.ssh` directory with mode `0700` and its account-owned `authorized_keys` with mode `0600` are conservative defaults. Home directory and relevant parent paths must not be writable by unauthorized users. These are safe lab defaults, not the only valid OpenSSH modes. A centrally managed file may be root-owned under an approved policy. Never change its owner just to match a user-file tutorial. Symlinks, ACLs, mandatory access controls, network-mounted filesystems and home-directory policies deserve administrator review.

| Octal mode | Owner | Group | Other |
|---|---|---|---|
| `0700` directory | read/write/search | none | none |
| `0600` file | read/write | none | none |
| `0644` file | read/write | read | read |
| `0777` directory | read/write/search | read/write/search | read/write/search |

A directory's execute bit permits traversal; a file's write bit permits modifying its content. An attacker with write access to an authorization directory or relevant path may replace a file even if its own mode is restrictive. Therefore inspect the entire approved path, its ownership and actual access controls. Do not use `chmod 777`, recursive chmod/chown, disable `StrictModes`, or ignore SELinux/AppArmor messages. Do not weaken server-wide policy for this exercise.

`StrictModes` normally causes sshd to check ownership and modes of account files and the home directory before login. It is not equivalent to testing a single octal value. The effective configuration may depend on `Match` conditions, distribution defaults, included files or per-user policy. An ordinary user may not have access to every effective server setting; request a selected report from the instructor/admin rather than trying to gain privileges.

| Server directive | Why it matters to this lesson |
|---|---|
| `PubkeyAuthentication` | Whether public-key authentication is enabled |
| `AuthorizedKeysFile` | Which file paths are consulted for the user |
| `AuthorizedKeysCommand` | Additional managed source; local file may not be sole source |
| `StrictModes` | Ownership and permission checks |
| `PubkeyAcceptedAlgorithms` | Accepted signature algorithms |
| `AuthenticationMethods` | Required authentication sequence, potentially multiple factors |
| `PasswordAuthentication`, `KbdInteractiveAuthentication` | Other login methods, not interchangeable |
| `AllowUsers`, `DenyUsers`, account policy | Account access conditions independent of key possession |
| `TrustedUserCAKeys`, `RevokedKeys` | Certificate-based authorization and revocation sources |
| `ForceCommand`, `DisableForwarding` | Session constraints even after authentication |

Where supported, an administrator may inspect the effective sshd configuration with `sshd -T` and appropriate connection-context `-C` values (some versions also offer other extended test modes). That requires knowledge of the installed server's options, actual config and permissions. It is a read-only diagnostic task for the responsible administrator, not authorization to edit or restart the daemon. Use exact lab account, client address and relevant context in any check. An ssh client `-G` report is not the server's effective config.

## 5. Key-specific restrictions and authorization scope

Public-key authorization can permit different kinds of sessions. Key options allow an administrator to limit where a key is usable and what sessions can request. These examples are conceptual only; do not add them to existing entries during the exercise. Use the installed sshd manual to check the meaning and interaction of each option.

| Option | Foundational meaning and caveat |
|---|---|
| `restrict` | Disables forwarding, PTY allocation and user rc execution under that key's default restricted behavior; does not by itself forbid all commands. |
| `from="pattern-list"` | Restricts acceptable source host/address patterns; consider actual peer and approved network path. Not a substitute for key proof. |
| `command="fixed-command"` | Enforces a specified command instead of the client's ordinary request; server ForceCommand can supersede it. This can break general shell/transfer use. |
| `no-agent-forwarding` | Restricts agent forwarding; not equivalent to disabling local agent authentication. |
| `no-port-forwarding` | Restricts TCP forwarding requests using this authorization. |
| `no-pty` | Prevents allocation of a terminal, not necessarily ordinary noninteractive commands. |
| `expiry-time="..."` | Time-limited authorization on supporting implementations; time interpretation and version must be checked. |

A restricted record must not be silently replaced with an unrestricted copy of the same key. The intended policy must survive provisioning and retirement. A key with a forced command might authenticate yet return output different from `id -un`; that does not prove ordinary shell access. For the test account, the instructor confirms that the single harmless `id -un` is permitted. Avoid advanced forced-command design, key options with arbitrary shell strings, certificate issuance or production policy changes; those have separate owners. An engineer requests minimum required access, not an all-purpose remote capability.

## 6. `ssh-copy-id`: installation, not authentication bypass

`ssh-copy-id` is a helper that uses SSH to authenticate to the target account through an already permitted access method. It selects public keys, normally checks whether they can already authenticate, and installs keys that appear missing (commonly by appending to the account's authorized file). It does not upload the private key. It cannot create a legitimate access path without some existing permitted access. If policy disallows the helper's remote commands or uses central authorization, ask the administrator to use the approved source instead.

| Option | Meaning and boundary |
|---|---|
| `-i FILE.pub` | Select only the intended public-key file rather than default key discovery. Confirm exactly one reviewed record. |
| `-F CONFIG` | Pass an alternate client configuration to the underlying SSH/SFTP invocation on supporting versions. |
| `-n` | Dry-run; shows what would be installed. May still connect and attempt authentication, so authorization and host verification remain mandatory. |
| `-p PORT` | Select approved SSH port if necessary; prefer reviewed alias config. |
| `-o OPTION` | Pass a client setting, where supported. Never weaken host trust. |
| `-f` | Force installation without usual existing-key checks; can duplicate records. Not used here. |
| `-s`, `-t` | Version-dependent alternate SFTP/target path behavior; administrator must approve. Not used here. |

Default discovery can select agent-loaded keys or a default public-key file. Explicit `-i` reduces unintended provisioning. A successful key probe might fail for policy reasons unrelated to membership; duplicates are possible. The helper is not a transaction manager, independent approval mechanism or revocation utility. Do not assume a dry-run proves correctness, nor repeat attempts automatically. It may invoke several underlying SSH connections; do not run it if the instructor cannot establish bounded behavior within the account's rate/attempt limits. Review local `man ssh-copy-id` and help for supported options. Some installations lack the helper; the approved console alternative below is then appropriate.

## 7. Admission, backup and change plan

Before touching an authorization source, record a small change ticket (even for a lab). Identify the verified private VM, intended ordinary account, test key fingerprint, purpose, permitted command, owner, time window and exact rollback route. Verify the host from an independent console reference. Establish an existing approved login and retain that session while opening a separately verified console or alternative login. A second terminal using the same multiplexed channel is not independent recovery. Confirm that the alternative can perform the necessary restoration. Do not remove the old access method to test the new method.

1. Have the instructor confirm the real authorization source, effective policy and whether changes are allowed. Stop for centrally managed sources, symlinks, ACL/policy ambiguity or concurrent edits unless the responsible administrator owns the change.
2. Inventory the intended public key, its full fingerprint, the existing record(s), ownership, modes, account home and baseline metadata. Use only public key data. Verify that the intended new key is not already present or authorized elsewhere; choose a new lab key if necessary.
3. Take a protected, separately named backup of the exact authorized file and its required metadata under the approved account workflow. If the file does not exist, record that absent baseline; create it only with approval. Backup must be readable to the recovery operator, protected from others, and stored outside active authorization paths.
4. Record checksum/record count locally and verify backup versus original. Preserve all pre-existing records, options, comments and newlines. A legitimate concurrent update invalidates the plan: stop and reconcile, do not blindly restore stale contents.
5. Plan the positive test, a separate negative key test and a fresh recovery test before execution. Determine which authentication methods are allowed. Set one negative attempt only, with no automated retries. Stop on account lockout warnings or unexpected prompts.
6. After change, compare exact before/after content and metadata, then test a fresh login. If anything differs unexpectedly, stop and use console/known-good access to investigate; restore only under the agreed change ownership and concurrency rules. Verify restored bytes, required metadata and a genuinely fresh recovery login.

### Activity 1 — inventory and admission

The following block only checks tool availability. Execute it as an ordinary user; it does not contact a server. If a tool is missing, the corresponding live exercise is pending. Do not install packages as part of this exercise.

```bash
for tool in ssh ssh-copy-id ssh-keygen ssh-agent ssh-add python3 sha256sum timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable\n' "$tool"
    fi
done
```

Predict the expected account, expected server fingerprint and approved authorization source on paper. Verify the recovery plan before any conditional live command. Without a verified two-VM lab, stop at the offline model. Never invent a hostname or treat an address as authorized because it belongs to a private range.

## 8. Activity 2 — offline public-key authorization and rollback model

This optional executable model runs locally with Python 3 and an already available `cryptography` library. It generates disposable Ed25519 keys in memory, creates **only** a synthetic file named `model_authorized_keys.txt` in a new private directory, and checks signatures, membership, exact preservation, removal and backup restoration. No SSH daemon, network socket, real home path, credential or authorization is involved. It is intentionally **not** an sshd parser or actual SSH authentication implementation. Only plain Ed25519 records are interpreted; unsupported options are rejected, not ignored. The signature is over synthetic data, not actual RFC 4252 authentication packets. Its single-process comparison is not an atomic concurrency lock or a crash-durable production update. Never adapt it to real access files.

Save the following code in a fresh private learning directory as `authorization_model.py` (do not overwrite another file). Run `timeout -k 1s 15s python3 authorization_model.py` as an ordinary user. If the library is not installed, reason through the model and mark execution pending rather than installing it without approval. Predict which of the recovery, new and denied keys should be accepted at each stage; then compare the output. Only share PASS labels, not private material or actual infrastructure identifiers.

```python
"""Offline model only: no SSH, no actual home paths, no server access."""
import base64
import hashlib
import os
import stat
import struct
import subprocess
import tempfile
from pathlib import Path
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat

checks = 0
def check(label, condition):
    global checks
    if not condition:
        raise AssertionError(label)
    checks += 1
    print('PASS:', label)

def public_line(key, comment):
    return key.public_key().public_bytes(Encoding.OpenSSH, PublicFormat.OpenSSH) + b' ' + comment + b'\n'

def identity(line):
    # Restricted grammar: plain Ed25519 entries only, optional comment.
    # Refuse all real-world option-bearing, certificate or unfamiliar records.
    fields = line.strip().split(None, 2)
    if len(fields) < 2 or fields[0] != b'ssh-ed25519':
        raise ValueError('unsupported model record')
    blob = base64.b64decode(fields[1], validate=True)
    prefix = struct.pack('>I', 11) + b'ssh-ed25519' + struct.pack('>I', 32)
    if len(blob) != 51 or not blob.startswith(prefix):
        raise ValueError('invalid model key blob')
    return blob

def records(data):
    return [identity(line) for line in data.splitlines()
            if line.strip() and not line.lstrip().startswith(b'#')]

def fp(blob):
    return 'SHA256:' + base64.b64encode(hashlib.sha256(blob).digest()).decode().rstrip('=')

def write_new(path, data):
    with os.fdopen(os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600), 'wb') as f:
        f.write(data)

def replace_model(path, expected, candidate):
    # Single-process lab only. This comparison is NOT a concurrency lock.
    if path.read_bytes() != expected:
        raise ValueError('baseline changed; stop')
    records(candidate)  # reject unsupported syntax before touching the model
    stage = path.with_name('candidate.tmp')
    write_new(stage, candidate)
    os.replace(stage, path)

def add_model(data, line):
    blob = identity(line)
    if blob in records(data):
        return data
    return data + (b'\n' if data and not data.endswith(b'\n') else b'') + line

def remove_model(data, line):
    # Only the exact owned line; reject duplicate/ambiguous identity.
    blob = identity(line)
    if records(data).count(blob) != 1 or data.splitlines(keepends=True).count(line) != 1:
        raise ValueError('ambiguous ownership or record')
    return b''.join(row for row in data.splitlines(keepends=True) if row != line)

def decision(data, key, signature, message):
    # A pedagogical membership + signature model, not RFC 4252 wire auth.
    blob = identity(public_line(key, b'candidate'))
    if blob not in records(data):
        return False
    try:
        key.public_key().verify(signature, message)
    except InvalidSignature:
        return False
    return True

os.umask(0o077)
old, new, denied = (Ed25519PrivateKey.generate() for _ in range(3))
old_line, new_line, denied_line = (public_line(k, c) for k, c in
    [(old, b'lab-recovery'), (new, b'lab-new'), (denied, b'lab-denied')])
message = b'offline synthetic verification challenge'
with tempfile.TemporaryDirectory(prefix='authorized-model-') as tmp:
    root = Path(tmp)
    model = root / 'model_authorized_keys.txt'
    backup = root / 'baseline.backup'
    initial = b'# synthetic recovery record; preserve this comment\n' + old_line + b'\n'
    write_new(model, initial)
    write_new(backup, initial)
    check('private workspace mode', stat.S_IMODE(root.stat().st_mode) == 0o700)
    check('model and backup private modes', all(stat.S_IMODE(p.stat().st_mode) == 0o600 for p in (model, backup)))
    check('model and backup ownership', all(p.stat().st_uid == os.getuid() for p in (model, backup)))
    check('distinct public identities', len({identity(l) for l in (old_line,new_line,denied_line)}) == 3)
    check('SSH blob length', len(identity(new_line)) == 51)
    digest = subprocess.run(['sha256sum'], input=identity(new_line), capture_output=True, check=True, timeout=3).stdout.split()[0].decode()
    check('independent SHA-256 agreement', digest == hashlib.sha256(identity(new_line)).hexdigest())
    check('fingerprint length', len(fp(identity(new_line))) == 50)
    check('baseline recovery identity accepted in model', decision(initial, old, old.sign(message), message))
    check('new identity absent initially', not decision(initial, new, new.sign(message), message))
    staged = add_model(initial, new_line)
    replace_model(model, initial, staged)
    check('original bytes preserved during addition', model.read_bytes().startswith(initial))
    check('two model authorizations', len(records(model.read_bytes())) == 2)
    check('new identity accepted in model', decision(model.read_bytes(), new, new.sign(message), message))
    check('recovery identity still accepted in model', decision(model.read_bytes(), old, old.sign(message), message))
    check('unrelated identity rejected despite valid signature', not decision(model.read_bytes(), denied, denied.sign(message), message))
    check('wrong signature rejected for authorized identity', not decision(model.read_bytes(), new, denied.sign(message), message))
    check('changed message rejected', not decision(model.read_bytes(), new, new.sign(message), message+b'!'))
    check('same key different comment not added twice', add_model(staged, public_line(new,b'changed-comment')) == staged)
    try:
        replace_model(model, initial, staged)
    except ValueError:
        check('stale baseline rejected', model.read_bytes() == staged)
    else:
        raise AssertionError('stale baseline accepted')
    try:
        records(b'restrict ' + new_line)
    except ValueError:
        check('unsupported options rejected by model', model.read_bytes() == staged)
    else:
        raise AssertionError('unsupported options accepted')
    try:
        remove_model(staged + public_line(new,b'other-comment'), new_line)
    except ValueError:
        check('ambiguous duplicate removal rejected', model.read_bytes() == staged)
    else:
        raise AssertionError('ambiguous removal accepted')
    # Preserve the recovery key; retire only the owned newly added test key.
    retired = remove_model(staged, new_line)
    replace_model(model, staged, retired)
    check('retired test identity rejected in model', not decision(model.read_bytes(), new, new.sign(message), message))
    check('recovery identity preserved after removal', decision(model.read_bytes(), old, old.sign(message), message))
    check('exact baseline restored by retirement', model.read_bytes() == initial)
    check('backup unchanged', backup.read_bytes() == initial)
    # Rehearse explicit rollback of a synthetic addition, no real access file.
    replace_model(model, initial, staged)
    replace_model(model, staged, backup.read_bytes())
    check('backup-based rollback byte equality', model.read_bytes() == initial)
    check('replacement retains private mode and owner', stat.S_IMODE(model.stat().st_mode) == 0o600 and model.stat().st_uid == os.getuid())
    check('no staging file remains', not (root/'candidate.tmp').exists())
check('temporary workspace removed', not root.exists())
print(f'{checks} checks passed; offline model only')
```

Expected successful model result: `28 checks passed; offline model only`. If it raises an error, record the exception category, stop and inspect the local workspace; do not substitute live SSH to force success. The model generates a real cryptographic signature and verifies it using the selected public key; it does not test daemon permission checks, session authorization or real key revocation. On normal exit the owned temporary directory is removed. An abrupt process termination may leave a temporary directory; inspect only the known owned path before cleanup. The original recovery record, including its comment and trailing blank line, survives addition and exact removal. Backup restore is demonstrated in the synthetic single-writer context only.

## 9. Activity 3 — prepare a public-key provisioning change (conditional)

All activities from this section through §11 are conditional on explicit private-VM authorization, an instructor-approved test account and a functioning recovery route. On the client, reuse the private `LAB_DIR`, the intended new `keys/lab_ed25519.pub` and its paired key from Lesson 18, and `lab-ssh.conf` from Lesson 19. The alias must resolve to the correct approved host/account; it must not include a jump host, executable config, unrelated identities or extra forwarding for this simple lab. Independently verify the host key. Do not run against example addresses. Confirm the local client version and effective settings, and inspect the public key only. The following is a template, not authorization to run it:

```bash
(
    : "${LAB_DIR:?use the verified private lab directory}"
    test -f "$LAB_DIR/keys/lab_ed25519.pub" || exit 1
    test -f "$LAB_DIR/lab-ssh.conf" || exit 1
    timeout -k 1s 5s ssh-keygen -lf "$LAB_DIR/keys/lab_ed25519.pub" -E sha256 || exit 1
    timeout -k 1s 5s ssh -F "$LAB_DIR/lab-ssh.conf" -G lab-server
)
```

Inspect locally only, no unredacted output in portfolio. `ssh -G` can evaluate executable configuration (Lesson 19); use only the reviewed static file. Verify the expected user, hostname, port, identity paths, trust paths, strict host-key setting and absence of unintended ProxyCommand/ProxyJump/forwarding. An `IdentityFile` entry is additive, so an extra `-i` does not necessarily replace other identities. Confirm public-key fingerprint against the approved reference. Check the selected file contains only one approved public record. Never print the private key. If `ssh-keygen` or `ssh` is missing, stop and mark this activity pending.

On the server console, have the test account owner inspect the effective source and metadata. The standard-path example below is read-only, conditional on confirming this exact path is authorized and contains no unexpected symlink or nonregular file. Use as the actual test account, not root or another user. Do not create missing paths merely because the inspection failed.

```bash
(
    : "${HOME:?verify the server test-account home}"
    id -un || exit 1
    stat -c 'type=%F owner=%U mode=%a' -- "$HOME" "$HOME/.ssh" "$HOME/.ssh/authorized_keys" || exit 1
    timeout -k 1s 5s ssh-keygen -lf "$HOME/.ssh/authorized_keys" -E sha256
)
```

If the source is not this file, do not apply the example. An absent file, parse error or incomplete fingerprint list requires review; do not interpret an error as permission to replace the file. Keep any fingerprint output private. Use the instructor-approved backup procedure and verify the actual saved baseline before proceeding. Do not proceed merely because a command returned zero.

## 10. Activities 4 and 5 — install one public key, preserve all other access

### Activity 4 — approved `ssh-copy-id` path

Use a dedicated disposable agent from Lesson 18 with the approved existing credential if required. The helper may need the already permitted bootstrap method (existing key, interactive password or another approved method). Never pass a password or passphrase in arguments, disable host checking, or enable password login on a server simply for this lesson. Keep the recovery session and console available. The reviewed provisioning config must permit the existing bootstrap method and require strict host checks; confirm no reused control socket. A separate verification config will be more restrictive than bootstrap. Inspect the local help and installed manual, and stop if `-F` or `-n` is not supported; no guesses about syntax.

The roadmap's invocation is `ssh-copy-id -i "$LAB_DIR/keys/lab_ed25519.pub" -F "$LAB_DIR/lab-ssh.conf" lab-server`. If the supported `-n` dry run and its bounded connection behavior are approved, run the first command only; inspect the preview and independently compare the fingerprint. The second is the actual change, **not** an automatic next command. Obtain separate approval after verifying the backup, expected delta and alternate access. `-n` can still perform network authentication attempts. Limit one dry-run and one installation for a single reviewed key within the approved rate budget; if the tool would exceed the budget, use the console path instead. An outer timeout limits duration, not guaranteed remote rollback. On interruption, inspect the actual remote file via console before any retry.

```bash
# Conditional: execute only the approved preview, then review its outcome.
: "${LAB_DIR:?use the verified private lab directory}"
timeout -k 1s 60s ssh-copy-id -n -i "$LAB_DIR/keys/lab_ed25519.pub" -F "$LAB_DIR/lab-ssh.conf" lab-server
preview_status=$?
printf 'preview status=%s\n' "$preview_status"
```

```bash
# Conditional: one approved installation after successful preview/review.
: "${LAB_DIR:?use the verified private lab directory}"
timeout -k 1s 60s ssh-copy-id -i "$LAB_DIR/keys/lab_ed25519.pub" -F "$LAB_DIR/lab-ssh.conf" lab-server
install_status=$?
printf 'installation status=%s\n' "$install_status"
```

If the preview or installation requests an unfamiliar host confirmation, unknown credentials or unexpected target, stop. If the helper reports a key already exists, independently inventory the active source; do not force a duplicate. If the helper returns zero, check the server-side exact delta, account, file path, ownership, modes, options and complete fingerprint. If status is nonzero, investigate before retrying. Exit 124 from the outer GNU timeout ordinarily indicates timeout, but it does not establish whether the remote file was partly or fully modified. A local timeout is not rollback. If a write may have occurred, use the console to verify state.

### Activity 5 — approved console alternative and post-change comparison

If the helper is unavailable or unsuitable, use the instructor-approved server console workflow. Do not run both installation approaches. The authorized account owner or administrator should:

- Verify the approved public-key line independently, including its full fingerprint and intended options. Transfer only that public record through a trusted channel. Never transfer a private key to install public-key access.
- Work on a protected staged copy of the current approved authorization file. Preserve all existing entries and options exactly. If the file is absent, follow the approved creation procedure. Append exactly one approved line, with a separating newline if needed. Do not use an unconditional redirection that truncates the file. Do not guess how to parse quoted options.
- Compare the staged version with the verified backup and current baseline. Confirm exactly the intended change, ownership, required metadata and permissions, and no concurrent changes. Have the approved owner publish the change according to the server's management and atomic replacement policy. In a managed environment, the change must occur through its source of truth; an ad hoc file update is inappropriate.
- Independently verify the published file and its fingerprint again. If metadata differs, investigate the exact cause with the account owner. Never use global permission changes, overwrite unrelated authorization, disable StrictModes or restart sshd for a simple user-key file update.

This procedural alternative deliberately avoids a copy-paste mutation against an unspecified home directory. The actual paths, ownership, ACLs, labels and concurrency rules are determined by the authorized instructor. The backup-based rollback must be possible from the separate console before any publication. If the original access source is managed, stop and use the administrator's approved transaction, not a local override.

**Acceptance for this activity:** one intended public identity is present in the actual consulted source with the intended options, all previous authorized identities remain, baseline comparison shows no unrelated changes, and recovery remains available. This is provisioning evidence, not proof of working authentication.

## 11. Activities 6–8 — independent positive/negative verification, retirement and recovery

### Activity 6 — prove intended-key login in a fresh session

The roadmap's baseline test is `ssh -F "$LAB_DIR/lab-ssh.conf" -o BatchMode=yes lab-server 'id -un'` after loading the key into a dedicated agent. Expected output is the instructor-confirmed test account (for example `learner`), and the remote command returns zero. BatchMode suppresses interactive prompts; it does not guarantee that public-key authentication was the method. A previously multiplexed connection can skip fresh user authentication. To prove the intended single key, use a **separate**, reviewed static verification config, with exactly one `IdentityFile` for the intended new key, no auto-loaded certificate (check sibling `-cert.pub` and explicit certificate/provider settings), the same independently verified host trust and target, no jump/proxy, no automatic connection sharing, no agent forwarding, and only the dedicated agent containing the intended identity. Use the same approved target for all verification cases. Check effective `ssh -G` output and relevant server policy; the instructor must confirm publickey-only is compatible with this disposable account. Do not bypass a required additional factor.

Example verification-only directives for the separately prepared file, to merge by review with the approved host settings rather than append blindly to earlier defaults:

```sshconfig
    BatchMode yes
    PubkeyAuthentication yes
    PreferredAuthentications publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    GSSAPIAuthentication no
    HostbasedAuthentication no
    IdentitiesOnly yes
    ForwardAgent no
    StrictHostKeyChecking yes
    ControlMaster no
    ControlPath none
    ControlPersist no
    ConnectionAttempts 1
    ConnectTimeout 3
```

`IdentitiesOnly` selects configured identity candidates and does not disable the agent. An explicitly dedicated agent is appropriate for the passphrase-protected key; check that it contains exactly the intended identity and is selected by the config. A configuration that requires `IdentityAgent none` will not use that agent. Do not remove passphrase protection for automation. Do not rely on `-i` to suppress additional configured identities. If an unexpected certificate or alternate signing mechanism remains, stop; it invalidates the single-key experiment. The `none` SSH authentication request may be used by the protocol to discover allowed methods; the instructor should independently confirm the actual successful method and accepted full fingerprint, not just client preferences.

The instructor should prepare `verify-new.conf` in the private workspace from the reviewed settings. It must specify the intended local private-key identity path and approved host-trust files, plus the settings above. `id -un` is the fixed read-only command; its exit status and output must both be checked. Only run after confirming the configuration and explicit admission, with the dedicated agent already available. Replace the illustrative expected value only with the actual inventoried test-account name.

```bash
(
    : "${LAB_DIR:?use the verified private lab directory}"
    : "${EXPECTED_USER:?set to the independently confirmed test account}"
    test -f "$LAB_DIR/verify-new.conf" || exit 1
    result=$(timeout -k 1s 12s ssh -F "$LAB_DIR/verify-new.conf" lab-server 'id -un')
    rc=$?
    printf 'ssh status=%s\n' "$rc"
    if [ "$rc" -eq 0 ] && [ "$result" = "$EXPECTED_USER" ]; then
        printf 'expected account observed; verify server auth evidence separately\n'
    else
        printf 'verification failed; retain recovery access\n' >&2
        exit 1
    fi
)
```

The administrator checks selected server authentication evidence (timestamp, accepted account, publickey method and exact fingerprint) without dumping full logs or sensitive infrastructure. The accepted method may be logged in the distribution's service journal or authentication log depending on configuration; obtain a minimal redacted excerpt through the approved operator. If logs do not establish the intended fingerprint, mark this proof incomplete, even if the command returned the right username. Client verbose logs can expose local paths, identities and topology, so inspect only in the controlled workspace and never publish them unredacted. An established prior session, a successful command through a master connection or a password fallback must not be counted as the new key's success.

### Activity 7 — one negative authentication attempt

Generate a separate disposable, passphrase-protected negative test key per Lesson 18. Independently verify it is different and not authorized for this account through any configured file, managed source or certificate path. Do not select another real person's credential or another account. Keep the positive session and independent recovery route. Prepare a separate `verify-denied.conf`, same verified endpoint, trust and method restrictions as the positive file, but exactly one negative identity. Use a separate dedicated agent or unload only the owned test identity according to Lesson 18; never empty a real shared agent. Review effective settings and actual available signing capability. Confirm the account's rate/lockout policy and obtain approval for exactly one attempt.

```bash
(
    : "${LAB_DIR:?use the verified private lab directory}"
    test -f "$LAB_DIR/verify-denied.conf" || exit 1
    timeout -k 1s 12s ssh -F "$LAB_DIR/verify-denied.conf" lab-server 'id -un'
    rc=$?
    printf 'negative-attempt ssh status=%s\n' "$rc"
    if [ "$rc" -eq 0 ]; then
        printf 'Unexpected success: stop and escalate\n' >&2
        exit 1
    fi
    printf 'Nonzero observed; independently classify authentication failure\n'
)
```

A typical rejected authentication yields SSH exit 255 and a public-key permission-denied message. Do not assert that every nonzero status proves denial: host mismatch, unreachable server, agent unavailable, wrong file, timeout (often wrapper 124), a policy requiring another factor, or a remote command error can produce failure. Confirm connection reached the verified server, the intended negative key was offered and the server rejected it at the authentication stage; if the evidence is missing, mark negative test inconclusive. If unexpected success occurs, preserve evidence and escalate immediately without repeated attempts. A negative result for a key you could not actually use is not meaningful.

### Activity 8 — revoke a precisely owned obsolete test authorization and verify recovery

For this lab, the newly provisioned key may be designated the disposable key to retire, with the original recovery credential still approved. Alternatively use a separately designated obsolete test key only if explicitly authorized. Confirm a **fresh independent login** using the replacement/recovery credential and confirm a working console before altering any access. Record the exact obsolete key fingerprint and every effective authorization source. The approved administrator removes only the reviewed obsolete authorization record(s), preserving unrelated records and constraints. Do not delete the entire file, search by comment alone, remove another user's key or blindly use a line-number from old output. Keep protected backup and compare baseline to current file immediately before the change; stop for concurrent changes or ambiguous duplicates. If an incident requires immediate revocation, follow the organization's incident policy, not this training exercise.

After publication, verify content and metadata and perform one fresh login with the retained intended key, then one approved attempt with the retired key using isolated authentication settings as above. Confirm expected account and accepted fingerprint for recovery, and actual obsolete-key rejection at the authentication stage. Existing sessions are not automatically terminated by removal of an authorization. A stolen private key may remain authorized elsewhere; central sources and certificate trust require separate review. If retired key still succeeds, stop, identify alternate authorization, and escalate rather than broadening changes. If recovery fails, use the verified console, compare state and restore through the approved owner with concurrency review; never blindly restore a revoked compromised key. After rollback, verify fresh recovery and exact expected policy. Retire only exercise-owned agents, keys and temporary files after the server state is safe. Document cleanup and any retained instructor-controlled backups. Normal file deletion does not guarantee secure erasure from storage or backups.

## 12. Troubleshooting and portability

Start with the earliest failing layer. Avoid changing multiple variables at once; a diagnosis is a supported hypothesis, not a guessed cause.

| Observation | Possible explanations | Independent verification and safe action |
|---|---|---|
| Connection refused/timed out | Wrong endpoint, listener, route or policy | Reuse Lessons 05, 08, 10; stop if authorization is unclear. Do not retry repeatedly. |
| Host-key mismatch | Changed server, wrong route/name, impersonation | Lesson 17 independent console check; no credentials until resolved. |
| Helper unavailable | Package or implementation difference | Check local help/manual, use authorized console procedure. |
| Helper reports success but login fails | Wrong account/source, permissions, rejected algorithm, MFA, forced command | Compare effective client/server policy, fingerprint and selected server evidence. |
| Permission denied (publickey) | Key not offered, unauthorized key, malformed file, account policy, unusable private key | Distinguish client candidate, actual offer and server rejection; never loosen all modes. |
| Agent reports no identities | Wrong socket, expiration, wrong agent | Lesson 18 dedicated agent inventory, no global agent changes. |
| Positive test gets wrong username | Wrong alias/account, forced command, reused connection | Reinspect reviewed config and selected server evidence; stop. |
| Negative test succeeds | Other identities, reused master, central source, certificate or existing authorization | Stop and escalate; do not iterate across keys or hosts. |
| Obsolete record removed but access persists | Existing session, duplicate, another source or CA | Fresh isolated attempt and administrator review; existing session termination is separate. |
| Backup no longer matches expected baseline | Concurrent change or unexpected mutation | Stop; do not overwrite newer legitimate entries; recover through owner. |

Linux distributions can package `ssh-copy-id` separately or bundle it with the client. The effective sshd config can contain includes and conditional blocks. BSD/macOS/WSL/container clients and different OpenSSH releases may differ in option availability, permissions, filesystem behavior and default agents. `stat -c` and GNU `timeout` are GNU-oriented examples, not portable POSIX interfaces. Never mount a real `.ssh` directory into a training container. For WSL use the actual supported Linux filesystem permissions, not assumed Windows ACL equivalence; verify with the responsible admin. If the environment lacks an approved server or tools, retain the paper plan and offline evidence. Do not replace a live requirement with a claim of equivalence.

## 13. Worked reasoning, engineering applications and trade-offs

### Example A — authorization count and membership

A file has two approved independent key identities. Adding one previously unknown identity creates three, assuming no duplicates or other sources. Removing exactly the newly added identity returns to two. If there are two lines encoding the same public key, count records and distinct identities separately: three lines might represent only two identities. Removing just one of two equivalent authorizations may leave access possible. If the same key is authorized on six independent hosts, one local file removal on one host cannot establish revocation on the other five.

### Example B — permissions and identity representation

A regular file requested with mode `0666` under umask `077` receives `0600` in the ordinary mode-mask model; a directory requested with `0777` becomes `0700`. Actual creation may be affected by ACLs and filesystem policy, so check the resulting modes. A plain Ed25519 SSH public-key blob contains two 4-byte length prefixes, an 11-byte algorithm name and a 32-byte public key: 4 + 11 + 4 + 32 = 51 bytes. Base64 encoding this blob produces 68 characters. SHA-256 over the blob produces 32 bytes, represented as 64 hexadecimal digits or 43 unpadded Base64 characters; adding `SHA256:` (7 characters) gives 50. These numbers characterize the plain key representation, not the line length (comments and options vary). A fingerprint comparison must use the full value.

### Example C — bounded change verification

Two 60-second helper invocation budgets (preview and installation) yield a nominal 120 seconds, or 122 seconds including a one-second kill-after grace for each. Four independent 12-second fresh-login attempt budgets (new, denied, recovery and retired) yield 48 seconds, or 52 with grace. These are illustrative process budgets, not measured network times or guarantees of remote process termination; the instructor may require a stricter request count or shorter time. Never repeat a failed change automatically. Finite timeouts reduce local resource exposure but cannot guarantee no remote effect. A provisioning workflow needs independent confirmation after interruption.

### Industry applications

- Backend and SRE: a time-bound test key on a staging VM enables a developer to inspect service health without broad root access; independent fresh login and rollback reduce administrative lockout risks.
- Data engineering: a dedicated job identity for an approved transfer account should not inherit a human engineer's general shell access. Key options and server policy limit scope; verify the actual allowed operation in later transfer lessons.
- ML/MLOps: engineering workstations may access private GPU training or model-serving hosts. Separate human and automated credentials, keep passphrases/agent control on the client and verify revocation when an engineer changes role. This exercise requires no GPU or paid API.
- Security and compliance: authorization inventory must distinguish the owner, account, source, fingerprint, intended use and retirement date. Change logs record evidence without publishing full keys, usernames or host addresses. Managed identity sources reduce per-host drift but introduce policy and service dependencies; a local helper is not a replacement for centrally governed access.

Manual console changes offer precise review and independent recovery but may be slow and inconsistent if unmanaged. `ssh-copy-id` is convenient for a single reviewed key on a standard test account, but version differences and existing authentication requirements matter. Centralized authorization can improve lifecycle consistency but is not part of this lab. Avoid automating enrollment across multiple hosts before demonstrating a safe single-host transaction. Never confuse convenience with verified least privilege.

## 14. Independent practice — no complete solutions

Complete these after guided practice. Use only synthetic data and an approved local lab; paper cases do not satisfy a live gate. Record predictions, your reasoning, independent checks and outcomes. Do not copy the guided fixture and claim independent design.

1. Draw host authentication, user-key authorization and signature validation as distinct gates; explain what each proves.
2. Design a three-record synthetic authorization file with two distinct identities. Explain why comparing comments cannot determine duplicates.
3. Explain whether mode `0644` is necessarily a cause of authentication failure and identify what additional metadata is relevant.
4. Given a managed `AuthorizedKeysCommand` plus a local file, identify what must be checked before concluding access is revoked.
5. Compare `restrict`, `no-pty` and a forced command. Which ordinary operations could be unavailable even after authentication?
6. Predict what `ssh-copy-id -n` can establish and which network or authentication effects remain possible.
7. Build a paper change ticket for exactly one new test key, including independent host trust, approved source and backup.
8. Design a local synthetic authorization model with a different baseline, at least one unauthorized identity and an exact preservation assertion. Do not modify a real account file.
9. Develop a positive-login test that distinguishes a fresh session from a reused multiplexed connection and demonstrates the actual accepted fingerprint.
10. A negative key returns exit 255, but the server log records no attempt. Identify missing evidence and plan a safe next diagnostic, without repeated attempts.
11. A helper returned zero yet the intended key fingerprint is absent. Identify two plausible explanations and a verification path.
12. A key is installed with a forced command; `id -un` returns unexpected text. Explain the difference between authentication success and command authorization.
13. Design a removal plan that handles duplicate identities with different options without accidentally broadening authorization.
14. Given an old key still authorized on four hosts and retired on one, calculate the maximum number of remaining host bindings under the stated assumption and describe the independent revocation checks.
15. Design a rollback runbook for a change that times out after a possible remote write. Specify when to stop, who owns the rollback, how to reconcile concurrent changes and how to verify fresh recovery access.

## 15. Mastery gate, evidence, cleanup and navigation

Submit a private evidence record with UTC timestamp, authorized scope label, environment/tool version, intended account label, expected and actual outcome, exit status, authentication method, full fingerprint comparison recorded privately, selected permission evidence, independent validation, rollback/cleanup result, and open limitations. Use redacted labels in a portfolio: do not publish private keys, passphrases, real public-key blobs, full fingerprints tied to infrastructure, actual IPs, complete config files, agent sockets or full logs. An example output or model PASS is never evidence of an actual sshd decision. If no authorized VM or OpenSSH is available, the live gate remains pending. The model can be completed independently of the live setup.

| Criterion | Points | Evidence required |
|---|---:|---|
| Architecture and record interpretation | 4 | Correct separation of trust, authorization and signature, record/options reasoning |
| Safety and rollback design | 4 | Approved source, backup, concurrency review, tested alternative access |
| Provisioning correctness | 4 | One intended change, preserved records and correct permission evidence |
| Independent positive and negative verification | 4 | Fresh session, correct account/fingerprint/method and actual rejection evidence |
| Retirement, recovery and cleanup | 4 | Fresh retained-key success, obsolete-key rejection, restored/clean state |

Suggested gate: at least 16/20 and all safety-critical checks satisfied. No points for unperformed practical work. A dangerous change, missing recovery route, uncertain host identity or unverified obsolete-key rejection blocks readiness irrespective of score. Record the offline result separately; no learner mastery is implied by reading this file. When live work is pending, use paper diagnostics and return to this gate in the approved VM before progressing to remote execution. Confirm normal cleanup of own model files and agent lifecycle, preserve administrator-required evidence and avoid removing any unrelated access record. This lesson does not authorize further remote actions.

**Next lesson:** `21-remote-command-execution-and-quoting.md` in the same subcategory. It uses independently verified access to explain local and remote shell parsing, exit statuses, quoting and bounded read-only commands. Continue only under the curriculum's review and readiness requirements.
