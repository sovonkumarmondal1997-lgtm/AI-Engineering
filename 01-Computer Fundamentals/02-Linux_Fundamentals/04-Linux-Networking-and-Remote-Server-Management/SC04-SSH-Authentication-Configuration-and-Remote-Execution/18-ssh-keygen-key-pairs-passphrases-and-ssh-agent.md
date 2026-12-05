# SSH key generation, key pairs, passphrases and ssh-agent

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**File:** `18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`

## 1. Purpose, prerequisites and learning outcomes

In Lesson 17, you learned to identify the **server** before authenticating to it. Now learn how the client proves control of a user identity without transmitting its private key, how to protect that identity at rest, and how an agent can reduce repeated passphrase entry without removing the need for access controls. These skills apply when you manage an approved ML workstation, connect to a build machine, administer a private data platform or transfer artifacts to an inference host. A private key is a credential: possession and usable access to it may allow someone to act as the corresponding identity on systems that authorize it.

Prerequisites: Lesson 17 host trust and independent fingerprint verification; Module 02 ownership, file modes, `umask`, secret handling and private workspaces; Module 01 shell variables, quoting, processes, environment inheritance and exit codes. Review those topics when needed; do not change system configuration to complete this lesson. Read the theory, predict the guided outcomes, perform the offline exercise, and undertake the conditional OpenSSH lab only if its prerequisites are satisfied. Allow approximately 75–120 minutes for core theory and guided exercises, plus revision and instructor-supervised live work where available. Time spent is not evidence of mastery.

After this lesson you should be able to:

- Distinguish public and private user keys, host keys, fingerprints, passphrases and account passwords.
- Explain the signature-based SSH authentication sequence and where authorization is evaluated.
- Select an appropriate supported key algorithm based on policy and compatibility, and generate an isolated, passphrase-protected lab identity without overwriting any existing key.
- Verify a public fingerprint, file ownership and private-key permissions independently.
- Explain how `ssh-agent` stores usable signing identities, how clients locate it, and how `ssh-add` loads, lists, tests and removes identities.
- Use a dedicated child-shell agent with a bounded identity lifetime; distinguish expiry, removing an identity, agent exit, file deletion and actual server-side revocation.
- Explain agent-forwarding risks and select a safer workflow that does not forward an agent by default.
- Identify potential compromise, plan authorized rotation and verify access continuity before retiring an obsolete identity.
- Collect only minimal sanitized evidence, and distinguish an offline cryptographic demonstration from real SSH authentication.

**Scope boundary:** No installation of a public key on a server in this lesson. Lesson 19 owns client configuration and jump hosts; Lesson 20 owns `ssh-copy-id` and `authorized_keys` updates; Lesson 27 owns deeper SSH diagnostics; Lesson 36 owns broader remote-access hardening and credential rotation. Do not modify existing server access or real credentials in anticipation of these lessons.

## 2. Public-key authentication from first principles

### 2.1 The key pair

A cryptographic key pair consists of mathematically related private and public information. For the signing algorithms used in this lesson, a private key enables signing and its corresponding public key enables signature verification. Knowing the public key is not supposed to allow a feasible reconstruction of the private key under the algorithm's security assumptions. This is not a promise of absolute security: implementation defects, weak randomness, side channels and credential mishandling can undermine it.

| Object | Role | Handling boundary |
|---|---|---|
| User private key | Produces user authentication signatures | Keep under authorized client's control; never paste or upload |
| User public key | Verifies user signatures; can be authorized by a server | Share only through approved deployment channels |
| Host private key | Proves server identity during key exchange | Server-controlled, not a user's login key |
| Host public key | Allows client to verify server identity | Compare to independently trusted reference |
| Fingerprint | Compact digest of public-key representation | Identifier, not secret or proof of authorization |
| Key passphrase | Protects local private-key serialization | Enter interactively; never place in command line or logs |
| Account password | A separate account-authentication credential | Never use as the key passphrase by default; obey account policy |

The pair is not two independent passwords. Signing a message with a private key produces a signature over the relevant data. The verifier uses the public key, message and signature; it does not need the private key. Changing the signed message invalidates the signature. Using an unrelated public key should also fail verification. A valid signature establishes evidence of control of the signing key for the signed data, not the civil identity or authority of a person in isolation.

### 2.2 SSH authentication flow

```text
Client                                         Server
   |---- establish SSH transport ----------------->|
   |<--- host key and proof of possession ---------|
   | verify server identity independently          |
   |---- public-key authentication request ------->|
   |     intended user, method, public key,        |
   |     signature over protocol-defined data      |
   |                               verify signature|
   |                               evaluate policy |
   |<--- success / failure / further methods ------|
   |---- permitted channel request -------------->|
```

An SSH client can first ask whether a public key would be acceptable without supplying the signature. That preliminary response is not authentication success. The signed user-authentication request includes the session identifier and protocol-defined fields; the session binding prevents a signature for one context from simply being reusable as a login in a different session. The private key is not sent to the server. This is different from encrypting a password with a public key. The transport already protects the authentication exchange. A signature is not encryption of the message, and the authentication key is not the bulk-traffic encryption key.

A valid signature alone is insufficient: the server must recognize the account, permit the authentication method and the presented key, satisfy any additional authentication requirements, and apply the requested session's authorization restrictions. The same key may be accepted on one server and rejected on another. Host authentication answers *which server is this?* User authentication answers *which authorized client identity is proving control?* Authorization answers *what may that identity do?* None can be inferred solely from successful TCP connection or from seeing a fingerprint.

### 2.3 Three different kinds of proof

A fingerprint match identifies the public-key blob, subject to the hash's collision resistance. A successful signature check shows that a signing operation was performed with the corresponding private key. A successful SSH session additionally depends on the protocol, host identity, account policy, authentication and session authorization. The offline exercise in §8 demonstrates the first two, not the third. You must not mark the live learning outcome complete using offline results alone.

## 3. Choosing a key algorithm

Select algorithms based on the approved environment, the installed OpenSSH version, server policy, hardware support and applicable compliance requirements. Never weaken a server's policy to make a laboratory key work. Generate with an explicit type, not an assumption about a version's default.

| Type | Practical characteristics | Considerations |
|---|---|---|
| Ed25519 (`ed25519`) | Compact, fixed-size signing key; common modern OpenSSH choice | Use where both endpoints and policy support it; not a universal compliance guarantee |
| RSA (`rsa`) | Widely interoperable; explicit modulus size | Use policy-approved key size (e.g. 3072 bits if approved) and modern RSA-SHA2 signatures; a key type label is not the signature hash |
| ECDSA (`ecdsa`) | Elliptic-curve signature keys on supported named curves | Curve choice, implementation, compatibility and policy matter |
| Security-key types (`ed25519-sk`, `ecdsa-sk`) | Hardware-backed authentication through suitable authenticators | Availability, user-presence/PIN requirements, recovery and organizational policy vary |
| DSA and legacy SHA-1 signature modes | Historical interoperability only | Do not enable obsolete algorithms to repair authentication |

Ed25519 public keys contain 32 bytes of public-key data and Ed25519 signatures contain 64 bytes. RSA modulus size is not directly comparable to Ed25519's encoded size as a measure of security. An RSA public key may be represented with the label `ssh-rsa` while the actual signature uses `rsa-sha2-256` or `rsa-sha2-512`. Do not conclude from the key-file label alone that a SHA-1 signature was used. Verify negotiated algorithms and current policy. Key exchange algorithms (including hybrid post-quantum key exchanges) solve a different problem from user signature algorithms. A signing key alone does not establish post-quantum protection of an entire SSH connection.

In the approved client VM, inspect the installed manual (`man ssh-keygen`, `man ssh`) and local capability list (`ssh -Q key`, `ssh -Q sig` where supported). These are local capability queries; they do not establish remote compatibility or policy. A command advertised by one OpenSSH release may differ on another. If Ed25519 is unavailable or prohibited, stop and have the instructor approve a compatible alternative. Do not force acceptance of an obsolete algorithm, disable host checks, or change FIPS/provider settings.

## 4. Private-key protection, passphrases and serialization

A passphrase used by `ssh-keygen` protects the private key at rest in its serialized file. It is not sent to the server during public-key authentication. When the client or agent unlocks the file, it derives or obtains the decryption key, reads the private material, and uses it to perform signing. Modern OpenSSH private-key files use an OpenSSH-specific container; passphrase-protected files use a password-based key derivation mechanism and encryption. `ssh-keygen -a` controls the key derivation work factor in the current OpenSSH format (bcrypt PBKDF rounds). Increasing it generally makes legitimate unlocking and offline guessing more expensive. Do not assume that doubling a setting exactly doubles measured end-to-end unlock time, and do not select an extreme cost that disrupts approved workflows.

```text
At rest:     encrypted private-key file + public key file
Unlock:      passphrase -> key derivation -> decrypt private data
Use:         private signing capability -> signature
Verify:      public key + signed data + signature -> valid/invalid
Retirement:  remove authorization, stop using key, handle all copies
```

Encryption at rest is a second line of defense, not a substitute for filesystem access controls. A stolen encrypted file can be attacked offline; the attacker need not ask an SSH server for each guess. Choose a strong unique passphrase according to approved policy, e.g. generated using an approved password manager, and store recovery material only through approved mechanisms. Never use the tutorial's comments, file names or illustrative messages as passphrases. Do not provide actual passphrases to a chat assistant, store them in shell variables, put them in `-N`, `-P`, command substitution, shell history, scripts, notebooks, environment variables or terminal recordings. Use an interactive trusted terminal. Disable shell tracing in the disposable lab, and stop if the environment is recording keystrokes or secrets.

An unlocked key in client/agent memory is a distinct exposure: file encryption does not prevent an authorized process with access to an unlocked signing capability from requesting signatures. Screen locking, OS account isolation, hardware-backed keys and time-limited agents reduce risk but do not guarantee protection from a compromised machine. An agent is not a general encrypted vault or a backup system.

A passphrase change re-encrypts the same private key with a different passphrase; it does not generate a new public identity. An attacker who already has the private key (or a copy encrypted with the old passphrase) is not stopped merely by changing the local file. Loss of the passphrase is normally handled by generating a new identity and arranging authorized replacement via a separate recovery channel; never assume a forgotten passphrase can be recovered. A key rotation changes the public identity and requires a controlled authorization change. Revocation is effective only once affected verifiers actually reject the old identity. These distinctions matter in incident response.

## 5. Key files, permissions, ownership and fingerprints

Typical OpenSSH user identities reside in `~/.ssh/`, e.g. `id_ed25519` and `id_ed25519.pub`. A `.pub` suffix conventionally identifies a public key; do not trust a suffix alone if a file's provenance is unknown. This lesson uses a fresh lab directory instead of default paths to avoid overwriting a real key or implicitly loading unrelated identities. Keep the private file separate from logs, shared folders, Git repositories, notebook artifacts and uploaded evidence. Even encrypted private keys must not be distributed casually. Public keys and their fingerprints are less sensitive but may reveal infrastructure or account metadata. Comments are labels, not authenticated identity claims.

| Item | Recommended lab mode | Why |
|---|---|---|
| Lab workspace and `keys/` directory | `0700` | Owner-only traversal, reading and writing |
| Private key file | `0600` (or stricter usable mode) | Owner-only read/write; others cannot read |
| Public key file | `0600` in this private lab; `0644` may be acceptable elsewhere | Public key is not secret, but keep lab metadata private |
| Lab SSH client config | `0600` | Protect configuration and prevent unapproved edits |
| Lab trust file | `0600` | Prevent unintended trust-record modification |

`umask 077` masks group and other permission bits when programs create files with compatible requested modes. For an ordinary requested `0666` file, the effective basic permission bits are `0600`; for a `0777` directory they are `0700`. It does not repair existing files, override every program's explicit post-creation chmod, or eliminate inherited ACLs or unusual filesystem behavior. Validate actual permissions, ownership and path isolation. `stat -c '%a' FILE` gives the mode on GNU/Linux. Use `stat -c '%u' FILE` to check the numeric owner; compare with `id -u`. Check the containing directory and ensure no unexpected symlink or shared mount. On NTFS-backed WSL mounts, shared folders or network filesystems, apparent Unix mode bits may not reflect effective protection. Prefer the VM's private native Linux filesystem and have the instructor verify ACL and mount behavior. Do not run a recursive chmod on the home directory or weaken a global access control.

### Public-key representation

An ordinary Ed25519 OpenSSH public record consists of three space-delimited parts (comment optional): algorithm name, Base64-encoded binary public-key blob and comment. It is not a password or private key. The blob contains a length-prefixed algorithm string and a length-prefixed 32-byte public key. SSH uses four-byte network-order length fields. Reusing the calculation from Lesson 17:

- Algorithm `ssh-ed25519`: 11 bytes.
- Two length fields: 8 bytes total.
- Public data: 32 bytes.
- Total blob: `11 + 8 + 32 = 51` bytes.
- Base64 encoding: `4 × ceil(51/3) = 68` characters.

SHA-256 produces a 32-byte digest of the **complete binary SSH key blob**, not the raw public bytes, text line or filename. Padded Base64 digest has 44 characters, one padding character is omitted by the conventional SHA256 fingerprint display, so 43 characters remain; the `SHA256:` prefix adds seven characters. A public-key fingerprint does not change if the key is copied, the comment changes, or the same private key is re-encrypted. It changes for a new key with overwhelming probability. Do not compare just a prefix or a screenshot. Match the full fingerprint plus the intended use, account and endpoint record. A fingerprint of an arbitrary public key does not establish that it belongs to an authorized person or that the corresponding private key is safely controlled.

## 6. ssh-keygen: syntax and operational reasoning

`ssh-keygen` creates and manages SSH key material. Always identify the target file and use a new private workspace. Never run an unqualified key generation command against a real default identity path just to practice.

| Option / form | Meaning | Safety consideration |
|---|---|---|
| `-t ed25519` | Explicit algorithm selection | Confirm support and policy |
| `-f PATH` | Key filename; public companion normally `PATH.pub` | Both must be absent before generation |
| `-C COMMENT` | Label for identification | Use synthetic label; not proof of identity |
| `-b BITS` | Size for applicable algorithms | Ed25519 fixed length; do not treat size as tunable |
| `-a ROUNDS` | OpenSSH private-key KDF cost | Follow policy; no brute-force exercise |
| `-l -E sha256 -f PUBLIC` | Print fingerprint | Inspect public file, not private file contents |
| `-y -f PRIVATE` | Derive public record from private key | Unlock interactively; route only public output to private workspace |
| `-p -f PRIVATE` | Change private-key passphrase | Modifies file; use only authorized disposable key, verify continuity and backup |
| `-N`, `-P` | New/old passphrase arguments | Do not use with secret values on a command line |

A successful `ssh-keygen` invocation is not sufficient evidence by itself. Verify both files exist, private permissions, correct algorithm, fingerprint and that the derived public representation matches the generated public file. No real user keys, server keys or global configurations are modified. Never use `ssh-keygen -A` (host-key generation) in this user-key exercise. `ssh-keygen -y` produces public material only; do not run a command such as `cat` on a private key to see whether it was generated. If prompted to overwrite a path or an unexpected account credential, cancel and inspect the workspace. If the generation fails, stop: a partial file is not a valid key and must not be deployed.

## 7. ssh-agent, ssh-add and credential lifetime

### 7.1 How an agent works

`ssh-agent` is a local process (or service) that provides access to usable signing identities. Ordinary software-backed keys are loaded and made usable inside the agent. Hardware-backed identities may instead involve provider or authenticator operations. The SSH client communicates with the agent via a Unix-domain socket, commonly located using `SSH_AUTH_SOCK`; `SSH_AGENT_PID` may be supplied by the agent launch mechanism but is not necessary for every setup. The socket address is a capability location, not a passphrase. A process with suitable socket access can ask the agent to sign even if it cannot read the original encrypted key file. The agent usually returns a signature, not the private key.

```text
Encrypted user key file -- interactive unlock via ssh-add --> dedicated ssh-agent
                                                                |
                                                        Unix socket access
                                                                |
ssh client -- signing request -----------------------------> agent
           <-- signature -----------------------------------
           -- SSH authentication request --> verified server
```

Normal operating-system isolation protects the socket from other users, subject to permissions and implementation. It does not protect against all processes of the same user, privileged processes or a compromised client. Do not publish the socket path, forward it through a mount, grant unrelated programs access, copy a socket file, or trust an arbitrary `SSH_AUTH_SOCK` value from inherited configuration. The agent can outlive the terminal in some launch modes; an unset variable in one shell does not necessarily stop the agent or revoke access for other processes. A desktop or service manager may provide an existing agent. Do not clear it. The lab starts a separate one attached to a child shell.

### 7.2 Command reference

| Command | Purpose | Expected interpretation |
|---|---|---|
| `ssh-agent bash` | Start a dedicated agent with environment for a child Bash | Agent should terminate when that command terminates |
| `ssh-add -t 600 PATH` | Load explicitly named key for a maximum lifetime of 600 seconds | Passphrase prompt if required; not server authorization |
| `ssh-add -l` | List fingerprints of identities held by agent | A list is not evidence of a successful remote login |
| `ssh-add -L` | List full public identities | Avoid recording full output; metadata may be sensitive |
| `ssh-add -T PUBLIC` | Check whether corresponding key is usable for sign/verify in agent, where supported | Local capability check, not server acceptance |
| `ssh-add -d PUBLIC` | Remove one specified identity | Does not remove any remote authorization |
| `ssh-add -D` | Remove all identities from current agent | Broad operation; do not execute against a shared or inherited agent |
| `ssh-add -c PATH` | Request confirmation before use where supported | Requires a working trusted confirmation mechanism |
| `ssh-add -x` / `-X` | Lock / unlock agent | Different from logging out or revocation |

Do not run `ssh-add` without an explicit path: it may load default identities from the real home. For `ssh-add`, the documented exit statuses are 0 on success, 1 on failure of the requested command and 2 when the authentication agent cannot be reached. Listing an empty agent normally returns 1. Interpret the message and requested operation rather than assuming every nonzero is 'agent down'. If a key is not listed, it may be expired, removed, never loaded, or you may be looking at the wrong agent. An empty agent is not an error to fix by loading real credentials.

A lifetime is a bound on how long a loaded identity remains usable through that agent, not a session lease. For example, adding a key at 10:00:00 with 600 seconds gives a nominal expiration at 10:10:00. After expiry, a new signing request should fail unless an identity has been re-added or otherwise available. An established authenticated SSH session may continue. Agent exit stops access through that agent, not the server's authorization. Deleting an encrypted local file may leave a loaded identity available. Removing a loaded identity does not delete the file. Server-side revocation is a separate control.

### 7.3 Forwarding threat model

Agent forwarding allows a remote process to communicate back to the local agent through an SSH channel. This can enable onward authentication without copying private keys to the remote machine. However, a compromised remote host or privileged attacker able to access the forwarded socket may request signatures while forwarding is active. Not being able to extract private bytes does not mean the signing capability is safe. Disable forwarding by default (`ForwardAgent no`); the `-a` client option disables forwarding for an invocation. Do not demonstrate forwarding to an untrusted machine or turn it on as a shortcut for missing credentials. Use separately authorized identities, appropriately scoped bastion/jump-host configuration (next lesson), or an approved short-lived service credential where suitable. Destination constraints and confirmation options may narrow agent use when supported and correctly configured, but require careful verification and do not eliminate compromise risk. No forwarding configuration or live tunnel is created here.

## 8. Guided offline cryptographic demonstration

This optional activity uses the installed Python cryptography library to demonstrate signing and encrypted storage even when OpenSSH is unavailable. It creates only disposable random keys; no network connection or agent is created. Use an ordinary isolated lab account. The key is stored in encrypted PKCS#8 format because this model is deliberately not testing OpenSSH private-key encryption. It does produce an SSH-format public representation for the fingerprint exercise. Read the code before running it; do not substitute existing keys, secret values or actual authentication data. Predict the outcome of wrong passphrase, changed message and replacement key first. Save the following complete code as `key_model.py` in a fresh private lab directory (create the workspace in Activity 2 below first if needed, without starting the OpenSSH steps).

```python
import base64
import hashlib
import os
from pathlib import Path
import secrets
import stat
import subprocess
import tempfile
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives import serialization as s

# Disposable offline exercise only. No SSH protocol, sockets, or real keys.
if os.geteuid() == 0:
    raise SystemExit('Run as an ordinary lab user, never root')
os.umask(0o077)
checks = 0

def check(condition, label):
    global checks
    if not condition:
        raise RuntimeError(label)
    checks += 1
    print('PASS:', label)

def public(key):
    return key.public_key().public_bytes(s.Encoding.OpenSSH, s.PublicFormat.OpenSSH)

def rejected(blob, password):
    try:
        s.load_pem_private_key(blob, password)
    except (ValueError, TypeError):
        return True
    return False

def signature_rejected(pub, sig, message):
    try:
        pub.verify(sig, message)
    except InvalidSignature:
        return True
    return False

with tempfile.TemporaryDirectory(prefix='ssh-key-model-') as tmp:
    directory = Path(tmp)
    check(stat.S_IMODE(directory.stat().st_mode) == 0o700, 'private workspace mode 0700')
    key = Ed25519PrivateKey.generate()
    alternate = Ed25519PrivateKey.generate()
    password = secrets.token_bytes(32)
    replacement = secrets.token_bytes(32)
    blob = key.private_bytes(s.Encoding.PEM, s.PrivateFormat.PKCS8,
                             s.BestAvailableEncryption(password))
    path = directory / 'disposable_key'
    with path.open('xb') as f:
        f.write(blob)
    check(stat.S_IMODE(path.stat().st_mode) == 0o600, 'encrypted key file mode 0600')
    check(path.stat().st_uid == os.geteuid(), 'key owned by current user')
    check(blob.startswith(b'-----BEGIN ENCRYPTED PRIVATE KEY-----'), 'encrypted PKCS8 container marker')
    check(rejected(path.read_bytes(), None), 'missing passphrase rejected')
    check(rejected(path.read_bytes(), b'wrong-disposable-password'), 'wrong passphrase rejected')
    loaded = s.load_pem_private_key(path.read_bytes(), password)
    check(isinstance(loaded, Ed25519PrivateKey), 'correct passphrase loads expected key type')
    check(public(loaded) == public(key), 'public identity unchanged by encrypted storage')
    pub = public(key)
    public_path = directory / 'disposable_key.pub'
    with public_path.open('xb') as f:
        f.write(pub + b' linux-stage-lab\n')
    check(public_path.stat().st_size > 0, 'separate public record written')
    alg, encoded = pub.split()
    raw = base64.b64decode(encoded, validate=True)
    check(alg == b'ssh-ed25519' and len(raw) == 51, 'expected public-key type and blob size')
    digest = hashlib.sha256(raw).digest()
    other = subprocess.run(['sha256sum'], input=raw, stdout=subprocess.PIPE,
                           stderr=subprocess.DEVNULL, timeout=3, check=True).stdout.split()[0]
    check(digest.hex().encode() == other, 'independent SHA-256 calculation agrees')
    fingerprint = 'SHA256:' + base64.b64encode(digest).decode().rstrip('=')
    check(len(fingerprint) == 50, 'full fingerprint representation length')
    # Sign a fixed harmless message, NOT an SSH authentication transcript.
    message = b'linux-stage-offline-signature-test-v1'
    signature = loaded.sign(message)
    loaded.public_key().verify(signature, message)
    check(len(signature) == 64, 'valid Ed25519 signature verified')
    check(signature_rejected(loaded.public_key(), signature, message + b'!'), 'altered message rejected')
    check(signature_rejected(alternate.public_key(), signature, message), 'wrong public key rejected')
    rotated_blob = loaded.private_bytes(s.Encoding.PEM, s.PrivateFormat.PKCS8,
                                        s.BestAvailableEncryption(replacement))
    check(rejected(rotated_blob, password), 'old passphrase rejected by re-encrypted copy')
    reloaded = s.load_pem_private_key(rotated_blob, replacement)
    check(public(reloaded) == pub, 'passphrase change preserves public identity')
    check(public(alternate) != pub, 'new key pair changes public identity')
    check(path.read_bytes() == blob, 'original encrypted file preserved')
    print('Offline cryptographic checks complete; no agent or SSH session created')
check(not directory.exists(), 'private workspace removed on normal exit')
print(f'{checks} assertions passed')
```

Run it using the bounded launcher below after saving the preceding code as `key_model.py` in your fresh lab directory. Do not include a real key in that directory. The model requires an existing, approved Python `cryptography` installation. Do not install packages just to bypass a missing dependency. If unavailable, record the blocked outcome and use the paper exercise.

```bash
if command -v python3 >/dev/null && command -v sha256sum >/dev/null && command -v timeout >/dev/null; then
    timeout -k 1s 30s python3 key_model.py
else
    printf '%s\n' 'PENDING: model prerequisites missing' >&2
fi
```

Expected observations (not a transcript): a 0700 private directory, a 0600 encrypted private file, failure to load without the correct passphrase, a matching independently hashed SSH public blob, rejection of a modified message and unrelated public key, identical public identity after re-encryption, different public identity for a new pair, and normal cleanup. The random test passphrases are generated within the Python process, never printed or passed in command-line arguments. This is a cryptographic demonstration using library functions, not an implementation of the SSH protocol, not an OpenSSH agent emulator and not a substitute for `ssh-keygen`. Its private file uses encrypted PKCS#8, not the OpenSSH private-key container or its bcrypt-based KDF. Do not use the model file with `ssh`, deploy it, or keep it for later authentication. A fresh random in-memory passphrase is used only for disposable data; memory erasure and secure disk erasure are not established. An abrupt interruption may leave a temporary encrypted file; use the recovery plan in §11.

## 9. Guided practice: prepare the approved OpenSSH client lab

The live practical is conditional on installed OpenSSH utilities, an ordinary disposable VM account, a private native Linux filesystem and instructor-approved terminal access. No remote server is required for the key generation and agent work. For any future server login, Lesson 17's verified identity and the shared roadmap topology are mandatory. Do not connect to a public host or install software from an unknown repository. The local experiment changes only new disposable files and a dedicated child agent; it must not modify `~/.ssh`, an existing agent, SSH server settings, the global trust database, firewall, proxies or any real key. No sudo. If you are not in the authorized client VM, stop after the offline exercises. Stop on any unexpected output or prompt. Do not record a terminal session containing passphrases.

**Activity 1 — Inventory and predict.** Before generating keys, write your predictions: which file is secret, which identity appears in a fingerprint, what happens if the passphrase is wrong, and what happens when the loaded identity expires? Inspect the tools without printing any environment values. Run the following read-only block in a dedicated shell.

```bash
for tool in ssh ssh-keygen ssh-agent ssh-add stat timeout python3; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable\n' "$tool"
    fi
done
if [[ -v SSH_AUTH_SOCK ]]; then
    printf '%s\n' 'An agent socket variable is set; do not use or log its value.'
fi
if command -v ssh >/dev/null 2>&1; then
    ssh -V
fi
```

Expected: inventory and, if present, OpenSSH client version. If any required OpenSSH utility is missing, record which one and stop the live branch. Do not infer that a running server exists from the client version. Check local manuals for the commands in §6–7. In particular, confirm the installed `ssh-add` supports `-T` if you use that optional check. A missing option is a compatibility limitation, not a reason to downgrade security.

**Activity 2 — Create a new private workspace.** Use a new dedicated Bash shell without shell tracing. Confirm that `$HOME` is the disposable VM user's private home, not a bind-mounted real home, and that the lab volume is private and supports Unix permissions. The following block creates a fresh directory using the roadmap's naming convention; no files from existing labs are reused. It does not start a network service. Keep `LAB_DIR` in the dedicated shell; do not print it in portfolio evidence.

```bash
set +x
umask 077
if [[ $(id -u) -eq 0 || ! -d $HOME || ! -O $HOME ]]; then
    printf '%s\n' 'STOP: use an approved ordinary lab account.' >&2
    exit 1
fi
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") || exit 1
export LAB_DIR
[[ -d $LAB_DIR && ! -L $LAB_DIR && -O $LAB_DIR ]] || exit 1
[[ $(stat -c '%a' "$LAB_DIR") == 700 ]] || exit 1
mkdir -m 700 "$LAB_DIR/keys" || exit 1
[[ $(stat -c '%a' "$LAB_DIR/keys") == 700 ]] || exit 1
cd "$LAB_DIR" || exit 1
printf '%s\n' 'Fresh private key workspace verified.'
```

The conditions reduce accidental misuse but cannot independently prove that the VM is disposable or isolated; the human admission check remains required. Keep a private note of the exact workspace for cleanup. If creating `keys/` fails, do not overwrite, reuse or remove an unrelated directory. Stop and inspect. Evidence: successful ownership and mode checks, not the actual path.

**Activity 3 — Generate a passphrase-protected Ed25519 identity.** Use only the newly created directory and verify both paths are absent, including dangling symlinks. Use a unique interactive laboratory passphrase; keep it private. Confirm that no real access depends on this key. The timeout bounds the local interactive utility, including the time available for typing; if the deadline expires, treat files as incomplete and inspect before any retry. Do not repeatedly overwrite a partially created identity. Start a new workspace for a new attempt.

```bash
(
    set +x
    umask 077
    : "${LAB_DIR:?missing private lab workspace}"
    key="$LAB_DIR/keys/lab_ed25519"
    [[ -d $LAB_DIR/keys && ! -L $LAB_DIR/keys && -O $LAB_DIR/keys ]] || exit 1
    [[ $(stat -c '%a' "$LAB_DIR/keys") == 700 ]] || exit 1
    [[ ! -e $key && ! -L $key && ! -e $key.pub && ! -L $key.pub ]] || exit 1
    timeout -k 1s 180s ssh-keygen -t ed25519 -f "$key" -C 'linux-stage-lab' || exit 1
    [[ -f $key && ! -L $key && -O $key && -f $key.pub && ! -L $key.pub && -O $key.pub ]] || exit 1
    mode=$(stat -c '%a' "$key") || exit 1
    [[ $mode == 600 || $mode == 400 ]] || exit 1
    printf 'Private key mode: %s\n' "$mode"
    timeout -k 1s 5s ssh-keygen -l -E sha256 -f "$key.pub" || exit 1
)
```

This uses the exact roadmap algorithm, file path and comment. `400` is readable by the owner but may not support in-place passphrase updates; the exercise expects normal `600`. The public key can have a more permissive mode than the private key, but it remains inside the owner-only directory. Do not print either key file or the passphrase. `ssh-keygen` may display a synthetic fingerprint and randomart during generation: it is public evidence, not the private key. For the portfolio, record only a lab fingerprint if appropriate and the verification result, not full public records or home paths. If a passphrase was accidentally left empty, do not deploy that key; retire the unused disposable identity and regenerate under approved conditions. Do not check a passphrase by trying guessed values against an existing real key.

**Activity 4 — Verify the relationship between public and private files.** A public file may be swapped while the private key remains unchanged. Verify the derived public key, not just the file extension. `ssh-keygen -y` requires access to the private file and prompts for its passphrase when needed. Save only the derived public output to a unique file. Compare the algorithm and encoded key, ignoring comments. No secret is sent to a server. Bash `noclobber` prevents an ordinary redirection from replacing an existing file; the fresh private workspace is still essential. Read only public file fields.

```bash
(
    set +x
    umask 077
    set -o noclobber
    key="${LAB_DIR:?}/keys/lab_ed25519"
    [[ -f $key && -O $key && ! -L $key && -f $key.pub && -O $key.pub && ! -L $key.pub ]] || exit 1
    derived="$LAB_DIR/keys/derived_public.pub"
    [[ ! -e $derived && ! -L $derived ]] || exit 1
    timeout -k 1s 120s ssh-keygen -y -f "$key" > "$derived" || exit 1
    read -r alg blob rest < "$key.pub" || exit 1
    read -r derived_alg derived_blob rest < "$derived" || exit 1
    [[ $alg == ssh-ed25519 && $alg == "$derived_alg" && -n $blob && $blob == "$derived_blob" ]] || exit 1
    printf '%s\n' 'Derived and recorded public identity match.'
    timeout -k 1s 5s ssh-keygen -l -E sha256 -f "$derived" || exit 1
)
```

Compare the full public fingerprint from Activity 3 with Activity 4. Stop if they differ; possible explanations include the wrong path, replaced public file, an incomplete generation or a wrong assumption about which key is in use. Do not create authorization until the discrepancy is understood. This is a local check, not a remote login test.

## 10. Guided practice: dedicated agent, bounded identities and lifecycle

**Activity 5 — Start a dedicated child agent.** Confirm your dedicated shell is still the authorized client lab and `$LAB_DIR/keys/lab_ed25519` is the generated disposable key. The following command strips inherited agent and Bash startup hooks for the child command; it starts a fresh agent rather than taking control of a desktop agent. Review any remaining environment with the instructor (do not print values); do not use an agent provided by an unknown environment. This is an interactive shell with a nominal 15-minute outer limit and one-second kill-after grace. The command form ties the agent's normal lifecycle to the child command. Do not background the child or other agent-related processes. `timeout` is an operational guard, not a guarantee of cleanup after forced termination. Normal exit is preferred; if interrupted, follow §11.

```bash
if [[ -n ${LAB_DIR:-} && -d $LAB_DIR/keys && -O $LAB_DIR/keys && ! -L $LAB_DIR/keys ]]; then
    timeout -k 1s 900s env -u SSH_AUTH_SOCK -u SSH_AGENT_PID -u BASH_ENV -u ENV \
        ssh-agent bash --noprofile --norc -i
else
    printf '%s\n' 'STOP: private lab workspace missing.' >&2
fi
```

**Important:** The next blocks are for the new child shell only, not the parent. Verify you are inside the dedicated agent child and that the preceding command succeeded. The new agent should be empty; `ssh-add -l` normally reports no identities and returns 1. If unexpected identities appear, stop immediately; do not delete them or load anything. If the agent cannot be reached, distinguish status 2 from an empty agent. A socket existing on disk is not sufficient proof of the correct agent. Do not print `SSH_AUTH_SOCK` or `SSH_AGENT_PID` in evidence.

```bash
set +x
if [[ -n ${SSH_AUTH_SOCK:-} && -S $SSH_AUTH_SOCK && -O $SSH_AUTH_SOCK ]]; then
    timeout -k 1s 5s ssh-add -l
    printf 'Initial agent listing status=%s\n' "$?"
else
    printf '%s\n' 'STOP: expected dedicated agent socket not available.' >&2
fi
```

**Activity 6 — Load and inspect a limited-duration identity.** Only after confirming the empty dedicated agent, load the explicitly named disposable identity with a 600-second lifetime. Enter the passphrase interactively. Do not run the block if the previous listing unexpectedly showed identities or agent contact failed. A timed-out load is ambiguous: inspect the dedicated agent before doing anything else, never retry repeatedly. Record the approximate load time without logging the key path or passphrase. The optional `-T` sign-and-verify check must be confirmed in your installed manual first.

```bash
(
    set +x
    key="${LAB_DIR:?}/keys/lab_ed25519"
    [[ -S ${SSH_AUTH_SOCK:-} && -O $SSH_AUTH_SOCK && -f $key && -O $key && ! -L $key ]] || exit 1
    timeout -k 1s 120s ssh-add -t 600 "$key" || exit 1
    timeout -k 1s 5s ssh-add -l -E sha256 || exit 1
    timeout -k 1s 5s ssh-keygen -l -E sha256 -f "$key.pub" || exit 1
)
```

Compare the two full fingerprints, and ensure exactly the intended identity is listed. In an approved version supporting `-T`, use the next optional block inside the same agent child. The key test checks usability through the agent, not server authorization.

```bash
timeout -k 1s 5s ssh-add -T "${LAB_DIR:?}/keys/lab_ed25519.pub"
printf 'Agent usability test status=%s\n' "$?"
```

**Activity 7 — Remove a single key, observe expiration, exit.** Use the same child agent only, with the one verified disposable identity. The following block removes it by its public record and lists the agent afterwards. The listing is expected to return 1 for the empty agent. An unexpected nonempty list or status 2 requires inspection rather than blanket deletion.

```bash
(
    key="${LAB_DIR:?}/keys/lab_ed25519"
    timeout -k 1s 5s ssh-add -d "$key.pub" || exit 1
    timeout -k 1s 5s ssh-add -l
    status=$?
    printf 'Post-removal listing status=%s\n' "$status"
    [[ $status == 1 && -f $key ]] || exit 1
    printf '%s\n' 'Expected empty listing status; local private file still exists.'
)
```

Read the actual listing message to distinguish the expected empty case from any other failure. For an optional short expiry test, re-add only this identity using `ssh-add -t 15 "$LAB_DIR/keys/lab_ed25519"` with interactive entry and a 120-second outer command limit. Record a monotonic elapsed duration if possible. List immediately, then once after at least 17 seconds; do not use an unbounded polling loop. If the immediate check is already empty, record that the observation window was missed rather than inventing success. If it remains loaded after the expected lifetime, stop and investigate version, timing and re-add behavior. Keep the exercise under the child-shell limit. End with `exit` from the child shell, then verify the child command returned to the original dedicated lab shell. Normal command-associated agent termination is documented; independently confirm using instructor-approved ownership-scoped process inspection without publishing the PID or socket. Do not issue `ssh-agent -k` in the parent: it could target an unrelated inherited agent. No real credential should ever be affected.

If an agent cannot be used, the future authorized VM login can use an explicit private identity with `-i`, `IdentitiesOnly yes`, `IdentityAgent none`, `ForwardAgent no`, strict host verification and interactive passphrase entry; use the independently verified lab host and account, the reviewed lab trust file and bounded connection/command budgets from Lesson 17. This is an alternative architecture, not an instruction to connect now. Lesson 20 handles actual public-key deployment. A disabled agent does not require an unencrypted key.

## 11. Credential compromise, recovery and retirement

**Activity 8 — Build a safe retirement plan.** Complete this as a paper scenario first. Assume an operator may have exposed a key file, or a process had access to the forwarded agent socket. Record the affected identity by approved internal fingerprint, the possible exposure interval, the affected systems/accounts, the authorized owner and a recovery channel. Do not paste credentials into tickets or chat. If a real incident is suspected, stop the affected workflow and use the organization's response process; never experiment on the compromised system with the same key.

| Event | What it changes | What it does not prove |
|---|---|---|
| Passphrase changed | Local encryption of same identity | Old copies unusable or server access revoked |
| Identity removed from one agent | Availability via that agent | Private file deleted, other agents stopped, remote key revoked |
| Agent lifetime expires | Availability of that loaded identity | Existing SSH session ended |
| Agent socket variable unset | Discovery from that shell | Agent stopped or other clients disconnected |
| Local file deleted | A local filesystem reference | Secure erasure, no copies, no loaded identity |
| Replacement key generated | New identity exists | New key authorized or old key rejected |
| Old public authorization removed | One configured authorization source changed | All servers or other authorization mechanisms reject it |

Rotation is a controlled change, not simply running key generation on a default path. Establish an independent recovery channel (console, approved recovery account or administrator). Inventory every authorized use, including automation, replicas, certificate/CA policy and scheduled workloads. Generate a new identity under policy. Through the authorized change workflow, add or otherwise provision the new identity, test it in a separate connection with strict host verification and explicit identity selection, and verify the expected limited privileges. Only then retire the old authorization in each relevant place, verify rejection of the obsolete identity without allowing fallback to other keys, and handle existing sessions according to incident policy. For an active compromise, containment urgency may require immediate revocation via the approved recovery channel instead of overlap; coordinate with the responsible administrator. Deleting a local file or unloading an agent is not a server-side revocation. Central policy may use certificates, short lifetimes, revocation lists and restricted principals; advanced implementation belongs to later topics.

For this lesson's unused disposable local keys, no server authorization should have been created. After finishing the exercises, confirm the child agent has exited, no approved lab access depends on these files and the workspace is the exact one created in Activity 2. Inspect its contents privately; remove only known disposable files and empty directories, or discard the authorized disposable VM according to the instructor's procedure. Do not use broad recursive deletion against a variable or home directory. If a previous activity was interrupted, the generated encrypted file may be incomplete; do not deploy it. Record the exact owned path privately, isolate it from reuse, confirm agent and workload state, and request instructor assistance if ownership or cleanup is uncertain. If the offline model was killed before its context manager completed, recover only the instructor-identified owned temporary directory. Cleanup is not secure erasure and does not substitute for revocation. Retain sanitized evidence, not key material, decrypted files, agent sockets, passphrases or secret configuration.

## 12. Troubleshooting and compatibility

Use the symptom as a hypothesis, not a conclusion. Confirm context before changing anything. The easiest insecure 'fix' can turn a simple configuration issue into a security incident.

| Observation | Possible explanation | Safe next evidence / action |
|---|---|---|
| `ssh-keygen` absent | Client tools not installed or not on PATH | Record availability; request approved image/tools; no installation on primary host |
| Generation asks to overwrite | Path collision or stale fixture | Cancel; create a new verified workspace |
| Cannot load private key | Wrong passphrase, incompatible format, incomplete file, permissions | Verify file provenance and mode; one approved manual attempt; no brute force |
| Private key mode too permissive | Copy/mount/ACL behavior or incorrect umask | Stop; inspect private lab path; use approved native filesystem; do not chmod unrelated files |
| Fingerprints differ | Public file replaced, wrong key or different format | Re-derive public key from authorized private file; compare full blob |
| Agent listing status 2 | Stale/missing socket, wrong shell, agent exited | Check dedicated child context, not global agent; avoid logging socket address |
| Agent listing says no identities | Empty, expired or removed identity | Compare load/removal times and intended agent; no automatic loading of default keys |
| Agent lists unexpected key | Wrong agent or inherited context | Stop; do not remove unrelated identities |
| Agent test succeeds but future login fails | Remote policy, account, host trust, algorithm restrictions, server key authorization | Use Lesson 17/20/27 evidence; never downgrade policy |
| Too many authentication failures | Too many offered identities or server limits | Review explicit identity selection in Lesson 19; avoid repeated attempts |
| Unexpected host-key warning | Host identity change or impersonation | Stop immediately; independently verify as in Lesson 17 |
| Remote process can use forwarded agent | Forwarding was enabled and remote socket is accessible | Disable unauthorized forwarding, contain exposure and follow incident process |

Compatibility: OpenSSH versions differ in supported algorithms, private-key format handling, agent behavior, destination constraints and platform integrations. Linux distributions may ship client/server in separate packages. A native Linux VM with a private home and ordinary user is the reference environment; WSL, macOS, containerized clients and hardware authenticators require separate validation. In containers, avoid mounting the host's SSH directory or agent socket just to complete this lesson. Socket forwarding via a mount is another delegation of access. A desktop keychain may implement agent behavior differently. Local commands use Bash and GNU `stat`, `timeout`; do not assume those options on non-GNU systems. Do not bypass FIPS/provider policy. If exact requirements cannot be satisfied, record the blocked branch.

## 13. Worked calculations and engineering applications

**Example 1 — Identity lifetime.** 600 seconds divided by 60 is 10 minutes. If a key is loaded at 10:00:00 and never re-added, the nominal expiration is 10:10:00. At 10:06:30, 390 seconds have elapsed, leaving 210 seconds (3 minutes 30 seconds). This is arithmetic, not a measured agent observation. Existing sessions do not necessarily stop when the identity expires.

**Example 2 — File permissions.** Requested mode `0666` AND bitwise NOT `0077` yields `0600`; `0777` AND NOT `0077` yields `0700`. These calculations assume ordinary creation mode handling without extra ACLs or application changes. Independently inspect actual modes.

**Example 3 — Public encoding.** An Ed25519 key blob of 51 bytes expands to 68 Base64 characters. SHA-256 has 256 bits = 32 bytes; padded Base64 digest length is `4 × ceil(32/3) = 44`; unpadded 43; prefix 7; full display 50 characters. Ed25519 signature size is 64 bytes = 512 bits. These sizes are not equivalent to the effective security strength in bits.

**Example 4 — Key inventory.** Six isolated lab servers each authorize two different user identities: twelve key-to-account/server bindings. Rotating one shared identity across six servers requires reviewing six distinct authorization bindings even if the public-key fingerprint is the same. A central authorization service may change the operation count, but verification of affected access is still required. Never assume revocation is complete from one local edit.

**Example 5 — Operational bounds.** A 180-second local generation command plus a one-second kill-after grace has a nominal maximum of 181 seconds under expected GNU timeout behavior, not a strict guarantee under all OS scheduling or process states. A 900-second child-shell guard is 15 minutes. The 600-second identity lifetime is independent of the child-shell lifetime: loading late in that shell does not extend the shell's nominal deadline. Limit resource consumption to one ordinary local process at a time plus the dedicated agent; no network probes or remote CPU/GPU workload is needed.

Industry applications: separate human access from CI/CD service identities; identify a build worker by verified host key before using a deploy credential; scope an ML engineer's SSH key to approved training VMs, not all production nodes; prefer centrally managed short-lived machine identity where supported instead of spreading a long-lived personal private key to runners; keep model and dataset artifact credentials out of notebooks and repositories. A passphrase-protected key is appropriate for a human interactive workflow, while unattended automation must use an approved noninteractive credential mechanism, dedicated least-privilege service identity, audit and recovery policy. Do not store a real passphrase in code or remove it simply to automate login. More keys can reduce blast radius but increase inventory and rotation work. More permissive agents may improve convenience at the expense of delegation risk. The right trade-off depends on approved policy, not just ease of use.

## 14. Independent practice and knowledge checks

Complete these without copying the guided solutions. Use a paper plan where a live prerequisite is unavailable. Do not run real credentials, forwarding or unauthorized connection tests. Record predictions before actions and actual results separately. Questions intentionally do not contain complete solutions.

1. Draw the SSH connection sequence from TCP to channel authorization, label the signing and verification operations, and identify which key stays on each endpoint.
2. Explain why a public-key fingerprint, a verified signature and successful SSH login are three different pieces of evidence. Give one counterexample for each inappropriate inference.
3. Compare Ed25519, RSA-SHA2 and a hardware-backed signing identity for an isolated company VM. State policy and compatibility constraints before selecting one.
4. Calculate the public key blob length from two length fields, the algorithm name and the Ed25519 public bytes. Derive the Base64 output length and explain what is hashed.
5. Compute file and directory modes for requested `0666` and `0777` with umask `077`, and explain why actual ACLs must still be inspected.
6. Design an isolated, non-overwriting key-generation procedure. Explain what you do if either target path already exists or a symlink is present.
7. Verify a generated disposable public key matches a derived one. If OpenSSH is missing, describe the exact unmet prerequisite and use the offline model only.
8. Explain why a strong passphrase protects at rest but not necessarily an unlocked signing identity. Identify four exposure surfaces and corresponding mitigations.
9. Predict the effect of changing a private-key passphrase on the public fingerprint, then compare it with generating a new key. Use disposable data only.
10. Design a dedicated agent lifecycle experiment with one explicit identity, a bounded duration and independent evidence. Predict empty, loaded, expired and removed states.
11. If a key was loaded at 14:12:05 with a 600-second lifetime and a check occurs at 14:18:35, calculate elapsed and remaining time. State assumptions and limitations.
12. Explain what a forwarded agent exposes without transmitting private-key bytes. Propose an approved alternative for a two-hop remote workflow, without implementing forwarding.
13. Diagnose the hypothetical results: `ssh-add -l` status 2, status 1 with no identities, and status 0 listing an unexpected fingerprint. Specify a different safe action for each.
14. Write a key-rotation and compromise-response plan for a disposable fleet with six servers and two bindings each. Explain how you would verify the new identity and actual revocation while preserving recovery access.
15. Review your lab evidence. Identify one result supported by direct execution, one only documented, one simulated and one pending. Defend the difference without using AI to supply the answer.

## 15. Mastery gate, evidence and next lesson

Record the following evidence in your own private worksheet. Public identity metadata is allowed only if approved for the disposable lab. Never include a private key file, passphrase, actual account identifiers, socket paths, full home paths, raw environment dumps, unsanitized verbose logs, or terminal recordings of secret entry. For each test, record date/environment, tool/version, intended action, expected result, actual exit status and observation, independent check, uncertainty, recovery and cleanup. A failed or blocked check is a valid observation, but it does not satisfy the corresponding practical requirement. Keep theory, model observations and real OpenSSH results distinct.

| Required demonstration | Evidence to collect | Gate |
|---|---|---|
| Conceptual key roles | Own diagram and explanation | Explain host versus user authentication and authorization correctly |
| Algorithm selection | Policy-aware comparison | No legacy downgrade or unsupported assumption |
| Key generation | Fresh lab paths and public fingerprint (sanitized) | Actual passphrase-protected OpenSSH identity; no existing key overwritten |
| Permissions | Mode and owner checks | Private directory and file protection established |
| Public correspondence | Full fingerprint and derived public equality | Match verified independently |
| Agent lifecycle | Empty, loaded, removed/expired state and normal cleanup | Actual dedicated agent verification or explicitly pending if absent |
| Forwarding safety | Threat model and safer alternative | No forwarding or trust-check bypass |
| Credential lifecycle | Written rotation/revocation plan | Access continuity, obsolete-key rejection and incident handling distinguished |
| Offline model | Actual assertions or recorded blocked outcome | Not counted as live SSH or agent mastery |
| Cleanup | Owned workspace/agent retirement verification | No remaining unapproved credentials or processes |

Self-assess on a 0–2 scale per row (0 unable, 1 with guidance/partial, 2 independent with evidence). The maximum is 20; a suggested readiness threshold is 18/20 plus all applicable safety-critical gates satisfied. No numerical score can override unsafe key exposure, unverified host identity, unauthorized actions, missing live agent evidence or failed recovery checks. If a branch is unavailable, keep it pending and complete the relevant live practical later on an authorized VM. Do not claim mastery from reading alone. Repeat targeted exercises until you can explain the evidence without assistance.

Next scheduled lesson: `19-ssh-config-host-aliases-identities-and-jump-hosts.md` within the same subcategory. It builds on your understanding of explicit identities and host trust. Do not deploy keys, edit SSH server settings or start the next lesson without the required authorization and prerequisite review.
