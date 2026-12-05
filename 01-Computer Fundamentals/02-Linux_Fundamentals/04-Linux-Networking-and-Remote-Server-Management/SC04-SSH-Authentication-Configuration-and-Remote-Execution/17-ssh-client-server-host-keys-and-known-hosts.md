# SSH client, server, host keys and known_hosts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**Lesson:** 17 | **Scheduled position:** 18/57  
**Suggested study budget:** 4–5 hours in separate sessions, including independent exercises and the conditional VM practical. Do not rush a trust decision to finish a timed exercise.

## 1. Purpose, prerequisites and learning outcomes

Imagine that your team provides a Linux VM for inspecting a failed data-ingestion job. The supplied hostname resolves and the machine accepts TCP connections on its SSH port. The SSH client now warns that the remote host identification has changed. Is it safe to connect? Neither successful DNS nor an open port answers that question. The network may lead to an unintended instance, an old address may have been reassigned, a legitimate rebuild may have changed its key, or someone may be intercepting traffic. Encryption by itself does not establish who receives your commands or credentials. You need an independently authenticated server identity.

SSH (Secure Shell) is a protocol for secure remote login, command execution and additional network services. It is fundamental for operating Linux systems without physically sitting at them. This lesson establishes the trust decision that must precede all later remote administration. It is not a server-installation or credential-generation tutorial.

**Prerequisites.** Reuse the Computer and Digital Foundation knowledge of network communication, cryptography, operating systems, security and virtualization; Module 00 safe execution and evidence rules; Module 01 shell quoting, streams, exit statuses and process timeouts; Module 02 permissions, users, services, local SSH-file protection and checksums; Module 03 text processing and log interpretation. Within this module, revisit Lessons 01–07 and 29 for addressing, DNS and routing, 08–10 for ports and process ownership, and 15–16 for TLS trust and proxy distinctions. If you cannot explain what `127.0.0.1`, a TCP listener, an ordinary UID or an independently obtained SHA-256 digest means, revise the relevant lesson before attempting live access.

By the end, you should be able to:

- Describe client/server roles, SSH transport, user authentication and session channels in order.
- Distinguish host authentication, user authentication and authorization; explain the remote execution boundary.
- Inspect a public host-key fingerprint on an independently trusted server console, compare it with a client prompt and choose whether to proceed.
- Explain `known_hosts` entries, host-and-port naming, multiple key types, hashed names and trust policies.
- Use a separate private lab known-hosts file for a verified first connection, then a strict repeat connection to an authorized account.
- Detect, reject and investigate a changed key without blindly deleting trust records or weakening verification.
- Distinguish routing, TCP, negotiation, host-trust, user-authentication, session and remote-command failures, and record bounded, sanitized evidence.

Study §§2–7 first, predict the outcomes in §8, complete the offline demonstration, and proceed to the conditional two-VM practical only after the admission checklist passes. No SSH utility, VM or account availability is assumed. The paper and offline exercises develop reasoning but cannot establish live SSH competency. Lessons 18–20 teach creating and deploying personal lab keys and agent/config management; Lesson 21 teaches quoting and remote execution; Lesson 27 teaches deeper diagnostics. Production hardening and host-key rotation policy are revisited in Lesson 36. SSH CA operations, bastion architecture, hardware authenticators, cryptographic algorithm design and fleet provisioning are deferred.

## 2. SSH fundamentals: the client, daemon and remote process

A local terminal is a user interface; the shell interprets commands. When you launch `ssh`, it is a local user-space program that requests network connections through the local kernel. On the target, a daemon such as OpenSSH `sshd` listens on an approved address and port. The daemon accepts connections and performs the protocol and account checks; depending on implementation and process model it may delegate stages to other processes. It eventually opens the requested session if policy permits. The shell/command then executes in the server's OS context, not magically in your local terminal.

```text
Client VM                         Isolated virtual switch       Server VM
local terminal -> local shell                                  sshd listener
                  |                                             | TCP socket
                  ssh -- local kernel -- authorized path -- remote kernel
                                                                |
                                                        authenticated session
                                                                |
                                                         test user's process
```

TCP port 22 is the conventional SSH port. An administrator may configure a different one. A socket is identified by its protocol and endpoint; two servers behind different ports on one address may be separate trust identities. Do not infer the port from the hostname. `ip route get` from Lesson 05 gives a local routing decision, and `ss` from Lesson 08 can inspect listening and connected sockets in the relevant namespace. A successful ping is not required for SSH; a successful TCP connect is not sufficient for identity or login.

The SSH client is not necessarily OpenSSH: GUI clients, libraries and appliance implementations can have different trust databases or policies. This lesson's commands target OpenSSH on Linux. The name `ssh` may resolve to another implementation; check the version. `sshd` is a server program, not a synonym for the client, and installing a client does not create a server. Do not start or enable a daemon on a host merely to complete this lesson.

Typical use cases: inspect a private build worker, read a bounded service status, manage an approved data-processing VM, transfer a model checkpoint over a verified connection (later lessons), or use a private tunnel for an approved lab service (Lesson 24). SSH can carry interactive terminals and noninteractive commands. It is not a VPN by default and does not automatically protect unrelated network traffic. Remote user permissions, environment, current directory, resource limits and authorization remain important.

Compare with other tools:

| Tool or protocol | Main task | What it does not prove |
|---|---|---|
| `ping` | ICMP reachability observation | SSH port, host identity or login |
| `nc` | TCP/UDP endpoint test | SSH host authenticity or permissions |
| HTTPS | HTTP over TLS | Shell access or SSH identity |
| SSH | Secure remote sessions and related channels | Application health, correct command effect, or authorization beyond policy |
| Local console | Direct administrative access to a verified VM | Correct network path or successful SSH login |

## 3. SSH protocol establishment and protection

SSH version 2 is organized into three cooperating protocol layers. The transport layer establishes cryptographic protection and authenticates the server. The user authentication layer identifies the requesting account to the server. The connection layer opens logical channels for sessions, command execution and other permitted services over the protected transport. This differs from TLS carrying HTTP; SSH has its own framing, handshake and host identity conventions.

```text
Client                                   Server
   |--------- TCP connection ------------->|
   |<-------- TCP response ----------------|
   |<------ identification strings ------->|
   |<------ negotiation / key exchange --->|
   |<------ host public key + signature ---|
   | verify signature and expected host    |
   | DO NOT continue if trust fails        |
   |<------ new transport keys ------------|
   |<====== protected user auth ==========>|
   |<====== session/channel open =========>|
   |======= command / terminal input =====>|
   |<====== output / status / close =======|
```

This is a simplified initial handshake: the exact exchanges depend on the negotiated key exchange, extensions and policy; key changes and multiple channels are possible later. The client and server first exchange protocol identification strings and algorithm proposals. The proposals include key exchange, host-key signature, cipher, integrity (when not combined into authenticated encryption) and compression choices. They negotiate compatible algorithms. Key exchange produces shared secret material and a transcript-derived exchange hash. The server proves possession of the relevant private host key by signing the appropriate exchange data; the client checks the signature and separately checks whether that public identity is trusted for the intended endpoint. The first exchange hash serves as a session identifier. Key derivation creates directional traffic keys and other needed parameters. Once new keys are in use, protected user authentication and channels follow. Rekeying may refresh transport keys during a long session. The diagram does not imply that all early handshake metadata is encrypted.

Three properties matter:

- **Confidentiality:** protected application data is not readable by ordinary network observers without traffic keys. Addresses, traffic sizes and timing can still be visible. An endpoint, malware, local shell history or logging system can observe plaintext.
- **Integrity:** negotiated authentication mechanisms protect packets against undetected modification in transit. AEAD algorithms combine encryption and integrity; other negotiated constructions may use separate message authentication. Do not implement them yourself.
- **Authentication:** a valid signature establishes possession of a private key corresponding to the received public key. That is not the same as knowing whose key it is. The binding to the intended host must be independently trusted. An attacker with their own key can form an encrypted connection too.

Host keys are generally long-lived relative to connection traffic keys. They sign rather than simply encrypt all session bytes. Ed25519 is a signature algorithm; the key exchange and symmetric ciphers are separate negotiated mechanisms. Modern ephemeral key exchanges can provide forward secrecy under appropriate conditions; a later compromise of a long-term signing key does not necessarily expose previous protected sessions. This does not protect future impersonation if the host key is compromised. Actual algorithm choices vary with client, server, release and enterprise policy. Do not enable legacy algorithms just to make a connection work. If negotiation fails, record the versions and escalate to the owner for an approved compatibility solution.

A practical sequence to remember: endpoint → TCP → protocol negotiation → server proof plus trusted identity → user authentication → session authorization → command execution → independent outcome. Each later success requires the preceding security gates but a preceding success does not prove the next one. SSH client error messages often combine stages, so use evidence rather than interpreting every failure as a bad password.

## 4. Host keys, user identities and authorization

A key pair contains mathematically related public and private material. A public key can be distributed; the private key must be protected. A server host key belongs to the server/service identity. A user authentication key belongs to the account holder or workload identity. Both can use the same algorithm, but their roles, lifecycle and storage are different. A user authenticating with a key normally signs session-bound authentication data; the server verifies the signature against an authorized key. The user's private key is not transmitted to the server by this mechanism. Never copy it there to enable login.

```text
                 SERVER AUTHENTICATION                    USER AUTHENTICATION
Server:          host private key                         account policy + authorized public key
                    | signs exchange                                  ^
Client:          host public key + expected trust         user public key + signature
                 compare + verify signature                user private key stays client-side
```

Authentication asks who is on the other side. Authorization asks what that authenticated principal may do. A verified host does not imply a valid user account. A valid account does not imply root access. File ownership, Unix modes, group membership, configured commands, account expiration, PAM, service policies and shell restrictions may limit what can run. Multiple permitted user authentication methods exist (public key, keyboard-interactive, password, certificates or other mechanisms); exact methods depend on server/client policy. Do not enable or change methods in this lesson. If the lab has no existing authorized login method, stop before user authentication and complete the later credential lessons with an instructor.

| Resource | Typical owner/location | Purpose | Handling |
|---|---|---|---|
| Server private host key | Server administrator, e.g. `/etc/ssh/ssh_host_ed25519_key` | Server proof of identity | Sensitive; never copy or print |
| Server public host key | Server, corresponding `.pub` file | Public verification material | Inspect only via trusted console/channel |
| User private key | Client, e.g. `~/.ssh/id_ed25519` | User proof of identity | Sensitive; do not share |
| User public key | Client `.pub`; authorized destination as appropriate | User authentication material | Deployment in Lesson 20 |
| `~/.ssh/known_hosts` | Client | Host public key bindings, trust | Integrity-sensitive; do not overwrite |
| `/etc/ssh/ssh_known_hosts` | Client administrator | Organization-managed host trust | Follow approved policy; no changes |
| `~/.ssh/authorized_keys` | Server account (typical default; configurable) | Public-key authorization for user access | Do not edit in this lesson |
| `~/.ssh/config` | Client | Client settings | Use separate lab config instead |
| `/etc/ssh/sshd_config` | Server admin | Daemon policy | Read only by authorized admin; no edits |

Paths are common OpenSSH/Linux examples, not a promise of active configuration. The host might use a different host-key path, host certificate, hardware-backed key or several keys. A file's existence does not prove the running service uses it. Ask the authorized server administrator to identify the actual daemon, listening endpoint and offered key type. Reusing the same user key and host key, cloning server host keys into unrelated VMs, or copying private keys into a portfolio breaks identity separation. A VM image needs an approved unique host identity lifecycle. A machine rebuild may replace host keys; it must be authenticated as a new binding before trust is changed.

## 5. Host-key fingerprints and independent verification

A fingerprint is a compact digest of public key material. It lets a person compare a known reference with a received key without reading a long Base64 string. It is not a password, a certificate validity period, a network address, a user ID or a signature. In OpenSSH, the conventional SHA-256 fingerprint of a plain public key is computed from its binary SSH public-key blob, encoded as Base64 with trailing padding omitted, preceded by `SHA256:`. A hash of the text line, raw key bytes alone, an X.509 certificate or a PEM file is a different calculation. Compare full fingerprints using the same fingerprint algorithm and matching key type. Fingerprints of different offered key types need not match even when they belong to the same host.

On the independently verified console of the authorized server, the administrator can inspect a public host-key file. This is an example for an offered plain Ed25519 key, not a command to run on the client or an arbitrary host. If the server offers a different key type, ask for the corresponding actual public key and follow the organization's policy. Never inspect the private file without `.pub`.

```bash
# CONDITIONAL: server VM console only; actual offered public key confirmed.
# Ordinary authorized user; ask the owner if this public file is inaccessible.
timeout -k 1s 5s ssh-keygen -E sha256 -lf /etc/ssh/ssh_host_ed25519_key.pub
```

`-l` prints the fingerprint of key material; `-f` supplies its path, and `-E sha256` explicitly selects the fingerprint hash. A typical output has a key-size field, a fingerprint, a comment and a type label. For illustration only, an Ed25519 output may resemble `256 SHA256:<complete-reference> <lab-comment> (ED25519)`. The bracketed reference is a placeholder, not a usable value. The numerical key-size field is not a generic measure of security strength. Use the full value and type, not the first few characters or comment. A nonzero exit means the inspection did not complete as expected: check path, readability, key format, tool version and permissions. Do not elevate privileges or access a private file merely to see a fingerprint.

**Independent trust channel.** Record intended host name/address, port, VM identity, key type, full SHA-256 fingerprint and time from a verified hypervisor console, provisioner's authenticated inventory or approved administrator channel. The channel must already be trusted independently of the candidate SSH connection; a key displayed by that same unverified connection is not independent evidence. A copied message from an unknown sender is insufficient. DNS resolution and IP ownership evidence are relevant to destination selection but not substitutes for verifying the key. An attacker controlling the network can provide both a fake public key and the matching digest of it. The trust anchor is the provenance of the reference, not the ability to hash it. In centrally managed fleets, approved host certificates or securely authenticated SSHFP DNS records may establish trust without a manual fingerprint comparison, but their verification policy must be intentionally configured and audited. Ordinary unsigned DNS does not provide the same assurance.

`ssh-keyscan` is a public-key collection utility, not authentication. An output obtained from an endpoint tells you what was returned, not that it is genuine. It can be useful to collect a candidate for a single explicitly authorized lab endpoint and compare it with an independent reference before any use. No active scanning is needed for this lesson: read the verified server console instead. Do not append network-collected keys directly to `known_hosts`, scan address ranges or infer trust from repeated identical network responses. We defer automated inventory workflows.

**Analogy.** Think of the fingerprint like a checksum of an ID card. A checksum matching the card handed to you says nothing about who issued the card. Compare against a record held by the verified issuer. A valid signed exchange still requires the right trusted key for the destination. A different fingerprint is a stop condition, not an invitation to accept whichever new value appeared.

## 6. known_hosts: local trust records and their limits

The OpenSSH client consults its host trust databases while establishing the server identity. A typical per-user file is `~/.ssh/known_hosts`, plus administrator-managed databases such as `/etc/ssh/ssh_known_hosts`; exact paths and other trust sources depend on configuration. A trust record associates a host identifier (name/address, and optionally nondefault port) with key material or trust rules. It stores public keys, not user passwords or private keys. Its integrity matters: malicious replacement can redirect future trust. Its contents can also expose internal hostnames and topology, so protect them and do not publish the file.

A plain illustrative line:

```text
lab-server.test ssh-ed25519 BASE64_SSH_PUBLIC_KEY_BLOB
[lab-server.test]:2222 ssh-ed25519 BASE64_OTHER_PUBLIC_KEY_BLOB
```

These are two example forms; neither uppercase placeholder is an actual key. The first field describes host matching, the second is the key type, the third is encoded key material, and an optional comment may follow. Several matching key entries may be valid for one host; different key types, planned rotations and approved host CAs are supported. A host field may include comma-separated patterns or a hashed hostname entry (`|1|...` in common OpenSSH format). A hashed hostname hides plain text labels in the file but is not encryption or a complete privacy defense; it does not hash the public key into a trust-only fingerprint. Wildcards, negated patterns, `@cert-authority` and `@revoked` records have special meaning. Do not implement your own trust parser, manipulate hashed records by hand or mistake the teaching model below for OpenSSH's real validation.

For a nondefault port, a literal lookup typically uses `[hostname]:port`; for the default port, use the host identifier as applicable. `HostKeyAlias` can change the identity string used in trust lookup, and `CheckHostIP` can add/check separate address records if configured. A configured alias and its actual target may not match the expected lookup label. DNS changes, IPv4/IPv6, jump hosts, global trust entries and host certificates can alter the matching process. Review the effective client configuration and actual identity rather than assuming one text line per physical machine. Avoid a broad wildcard pin or shared host key across independent systems.

`ssh-keygen -F` is useful for scoped read-only lookups including hashed names. `ssh-keygen -R` removes matching records, not only a single chosen key; it is a trust-changing operation and is not a remedy for an unexplained warning. No destructive command is needed in this lesson. A managed trust record may only be updated through its authorized owner and reviewed change process. `ssh-keygen -H` changes hostname representation and may create a backup; do not use it on real stores during this lesson. `ssh -G` prints evaluated configuration without initiating a normal SSH session; use an audited lab config (arbitrary configs can contain executable Match conditions or helper commands). Output may disclose paths, hosts and internal routing; keep it private.

**Worked example:** a record pins the public key for `lab-server.test` on port 22. An administrator moves a service to port 2222. The different port generally creates a different lookup identity unless policy deliberately maps it to the original one. The old entry alone is not sufficient evidence of the new endpoint's authenticity. Obtain an approved mapping and verify the offered key through the console. Likewise, changing the IP behind the same DNS name might be legitimate, but it does not itself authorize a changed host key.

## 7. Trust on first use and first-connection policy

Trust on first use (TOFU) establishes a binding when the client first accepts a key, then compares later connections against the saved binding. It is convenient in small labs but has a weak point: an unauthenticated first connection could pin an attacker's key. An independently verified first connection avoids blind TOFU. Pre-provisioned trust through an approved inventory or host CA is preferable for unattended production automation. Do not use an automatic first-accept mode to replace verification in this course.

| `StrictHostKeyChecking` value | Typical OpenSSH behavior for unknown plain key | Changed key | Lesson decision |
|---|---|---|---|
| `ask` | Prompt for confirmation before adding key | Refuse | First authorized connection, compare independently before answering |
| `yes` | Refuse unknown host unless already trusted by configured sources | Refuse | Strict subsequent connection / approved pre-provisioned trust |
| `accept-new` | Automatically add new host key | Refuse changed keys | Awareness only; not permitted for first use here |
| `no` / `off` | May add unknown keys; may proceed despite changed keys with restrictions | May proceed | Prohibited in this exercise |

This table summarizes the ordinary raw-key case; other configured trust mechanisms, revocation and version-dependent rules also matter. Do not set an empty or discarded host database, use an unverified `HostKeyAlias`, disable host-key checking, accept unseen keys automatically or blindly delete records. Do not treat a successful encrypted transport as proof that the correct server was authenticated. `BatchMode=yes` disables prompts, including interactive host-key confirmation/password prompts, making it appropriate only after suitable trusted configuration and noninteractive login have been prepared. It is not a bypass.

First connection decision:

```text
Have independent host identity + approved account/port?
  No -> STOP (ask authorized owner).
  Yes -> compare prompt's full key type + fingerprint with independent record.
          mismatch / missing reference / ambiguous endpoint -> refuse, stop.
          exact match -> accept once in private lab known_hosts.
          verify expected record; then verify login and fixed read-only result.
          subsequent connection uses strict yes, no implicit new trust.
```

If a prompt unexpectedly fails to appear, do not infer the correct key was checked solely because the connection proceeded. A global file, previous record, host certificate, SSHFP policy or multiplexed connection may explain it. Review the trust source and endpoint. Use a fresh private store and no shared connection for the exercise. If preexisting approved global trust prevents the first-use demonstration, ask the instructor for a fresh authorized test identity; do not disable corporate trust policy. A successful first host-key check may be recorded even if user authentication later fails. That is a host-trust observation, not a successful login.

## 8. Tool inventory, lab admission and predicted results

### 8.1 Read-only tool inventory

In a normal lab shell, check the presence of the required software. This block does not install tools or open a network connection. The `sshd` program is needed on the server VM, not necessarily the client; on some systems its administrative directory is not on an ordinary user's PATH.

```bash
for tool in ssh ssh-keygen ssh-keyscan sshd openssl python3 sha256sum timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available on PATH\n' "$tool"
    else
        printf '%s: not found on PATH\n' "$tool"
    fi
done
if command -v ssh >/dev/null 2>&1; then
    timeout -k 1s 5s ssh -V
else
    printf 'PENDING: OpenSSH client not found; live client exercises deferred\n'
fi
```

On the server console ask the admin to confirm the actual daemon and version. A missing PATH result alone does not prove the service is uninstalled. If required tools are missing, use the offline exercise or the paper path; request approved provisioning through the curriculum lab setup separately. Do not install packages or start services implicitly, and do not use a public SSH endpoint as an alternative. Check local manuals with `man ssh`, `man ssh_config`, `man ssh-keygen`, `man sshd` where present. Exact options and messages can vary between versions.

### 8.2 Live practical admission — Tier B only

Use two disposable, instructor-approved Linux VMs, on an isolated private virtual switch with no connection to real LANs, public targets or automatic forwarding. Retain independent verified consoles. Use the original module topology, illustratively client `192.168.56.10/24`, server `192.168.56.20/24`; these are examples, not discovered or automatically authorized values. Have an administrator verify actual interface, endpoint, ordinary test user, offered host key, already permitted login mechanism, available disk/RAM and policy. Do not create or change accounts, keys, SSH daemon configuration, routes, firewalls or networking in this lesson. If no authorized login exists, defer that part until Lessons 18–20. An existing ordinary test account and its approved authentication method are necessary for the full practical.

Record actual host, port, username and console fingerprint on a private lab sheet. A typical resource allocation is 1–2 vCPU and 1–2 GiB RAM per lightweight guest; adjust to the available host. No paid resources, GPU or public services are required. Use only one client at a time, one approved connection per positive scenario, no password guessing, no key scanning, no concurrent sessions or port-range probes. Use a separate lab directory on a private Linux filesystem with restricted permissions. Keep live and offline records separate. Never transfer the offline model's disposable public keys into an actual trust store. If the user is working inside WSL, a container or a managed workstation instead of two isolated guests, the lab's boundary may not exist; do the offline activity unless an instructor can establish the intended isolation.

Before any connection, independently confirm the server listener and intended peer from the console. Reuse the techniques from Lessons 02, 05 and 08 to inspect only the intended lab address/port, without making unapproved changes. The local route lookup does not prove that the server is the expected one; the server public key must be authenticated separately. Predicted live results (not measurements):

| Scenario | Expected host-trust decision | User/session result |
|---|---|---|
| Unknown key, no independent reference | Refuse; do not proceed | Not attempted |
| New key, verified independent reference, interactive ask | Accept exact match only | Account authorization still required |
| Already trusted exact key with strict yes | Verify host | Account authorization still required |
| Unexpected changed key with strict yes | Refuse | Not attempted |
| Trusted host but wrong account/permission | Host verified | User auth or session may fail |

The last two cases are for reasoning, not instructions to change a daemon or guess credentials. The negative host-key scenario below is offline by design, avoiding the need to replace a server key or attack any connection.

## 9. Guided offline fingerprint and mismatch laboratory

This complete executable model is a supplementary learning activity. It requires Python 3, OpenSSL with Ed25519 key generation, and GNU `sha256sum`. It does not use a network socket, SSH client, server or actual trust database. It creates two disposable key pairs inside OpenSSL subprocesses, keeps the private data transiently in process memory, writes only public-key-derived data to a private temporary directory, and removes that directory on normal completion. Private material is not securely erased from memory by Python; the disposable keys are never used for authentication. Do not adapt this to parse real known-hosts files, implement an SSH client or manage production credentials. The model demonstrates one literal endpoint, one raw key and exact equality only. OpenSSH separately performs signature, configuration, revocation, CA and other policy checks. The model can show why a changed candidate must stop, not prove a real host's identity.

### Activity 1 — predict and inspect

Draw the two authentication directions before running any tool. Identify the secret that stays on each side and the record that establishes trust. Given a trusted public blob A, predict what a candidate A, candidate B and candidate A at another endpoint should produce. Write your predictions privately. Use the inventory above and confirm you are an ordinary lab user.

### Activity 2 — run the offline model

Save the following complete code to `host_identity_model.py` in a new user-owned working directory, not in `~/.ssh` or `/etc/ssh`. Do not reuse the key material for another task. Code is provided as a lab instrument; understanding every Python function is not a prerequisite. The two hashes are computed by separate implementations over the exact same public blob. One file is deliberately preserved unchanged through the simulated mismatch.

```python
"""Offline illustration only: not an SSH client or a trust-store parser."""
import base64
import hashlib
import hmac
import os
from pathlib import Path
import shutil
import struct
import subprocess
import tempfile

checks = 0

def check(condition, label):
    global checks
    if not condition:
        raise RuntimeError('FAIL: ' + label)
    checks += 1
    print('PASS:', label)


def run(args, data=None):
    result = subprocess.run(args, input=data, stdout=subprocess.PIPE,
                            stderr=subprocess.PIPE, timeout=5, check=False)
    if result.returncode != 0:
        raise RuntimeError(f'{args[0]} failed: {result.returncode}')
    return result.stdout


def ephemeral_public():
    # Private key exists transiently in process memory, not in a file or argv.
    # Never deploy these disposable keys or log subprocess input/output.
    private = run(['openssl', 'genpkey', '-algorithm', 'ED25519'])
    der = run(['openssl', 'pkey', '-pubout', '-outform', 'DER'], private)
    del private  # releases this reference; not a secure memory erase
    prefix = bytes.fromhex('302a300506032b6570032100')
    if len(der) != 44 or not der.startswith(prefix):
        raise RuntimeError('Unexpected Ed25519 public DER layout')
    return der[len(prefix):]


def ssh_string(data):
    return struct.pack('>I', len(data)) + data


def blob(public):
    if len(public) != 32:
        raise ValueError('Expected 32 public bytes')
    return ssh_string(b'ssh-ed25519') + ssh_string(public)


def fingerprint(raw):
    return 'SHA256:' + base64.b64encode(hashlib.sha256(raw).digest()).decode('ascii').rstrip('=')


def single_record_decision(line, endpoint, candidate):
    # Deliberately limited to a single exact, literal, plain Ed25519 record.
    # No wildcards, hashed names, CA markers, revocations, multiple keys,
    # actual handshake, signatures, or OpenSSH configuration evaluation.
    fields = line.split()
    if len(fields) != 3 or fields[1] != 'ssh-ed25519':
        raise ValueError('Not the single-record teaching format')
    saved = base64.b64decode(fields[2], validate=True)
    if len(saved) != 51 or not saved.startswith(b'\x00\x00\x00\x0bssh-ed25519\x00\x00\x00\x20'):
        raise ValueError('Malformed teaching blob')
    if len(candidate) != 51 or not candidate.startswith(b'\x00\x00\x00\x0bssh-ed25519\x00\x00\x00\x20'):
        raise ValueError('Malformed candidate blob')
    if fields[0] != endpoint:
        return 'UNKNOWN — STOP'
    if hmac.compare_digest(saved, candidate):
        return 'MATCH — model only'
    return 'MISMATCH — STOP'


if os.geteuid() == 0:
    raise SystemExit('Use an ordinary authorized lab account, not root')
for tool in ('openssl', 'sha256sum'):
    if shutil.which(tool) is None:
        raise SystemExit(f'PENDING: {tool} unavailable; use paper exercise')
os.umask(0o077)
with tempfile.TemporaryDirectory(prefix='ssh-host-model-') as tmp:
    directory = Path(tmp)
    a, b = ephemeral_public(), ephemeral_public()
    check(len(a) == len(b) == 32, 'two public keys have 32 bytes each')
    check(a != b, 'different disposable public keys')
    original, changed = blob(a), blob(b)
    check(len(original) == len(changed) == 51, 'SSH public-key blob length is 51')
    # Independent byte layout oracle, not the serialization helper.
    check(original == bytes.fromhex('0000000b') + b'ssh-ed25519' + bytes.fromhex('00000020') + a,
          'exact SSH length-prefix encoding')
    digest_a = fingerprint(original)
    digest_b = fingerprint(changed)
    check(digest_a != digest_b, 'full fingerprints differ')
    check(len(digest_a.removeprefix('SHA256:')) == 43, 'unpadded SHA-256 Base64 length')
    # Independently hash the exact serialized public blob with a second tool.
    rawfile = directory / 'reference.blob'
    rawfile.write_bytes(original)
    oracle_hex = run(['sha256sum', str(rawfile)]).decode('ascii').split()[0]
    oracle = 'SHA256:' + base64.b64encode(bytes.fromhex(oracle_hex)).decode('ascii').rstrip('=')
    check(hmac.compare_digest(digest_a, oracle), 'hashlib and sha256sum fingerprint agree')
    check(fingerprint(a) != digest_a, 'raw-key-only hash is not SSH blob fingerprint')
    endpoint = '[lab-server.test]:2222'
    pub = base64.b64encode(original).decode('ascii')
    record = f'{endpoint} ssh-ed25519 {pub}\n'
    model_store = directory / 'model_known_hosts'
    model_store.write_text(record, encoding='ascii')
    saved = model_store.read_bytes()
    check(model_store.stat().st_mode & 0o777 == 0o600, 'model file mode 0600')
    check(single_record_decision(record, endpoint, original) == 'MATCH — model only', 'matching endpoint and key')
    check(single_record_decision(record, endpoint, changed) == 'MISMATCH — STOP', 'changed key rejected in model')
    check(single_record_decision(record, '[lab-server.test]:2223', original) == 'UNKNOWN — STOP', 'different port treated separately in model')
    check(single_record_decision(record, '[other.test]:2222', original) == 'UNKNOWN — STOP', 'different host treated separately in model')
    try:
        single_record_decision(record, endpoint, b'invalid')
    except ValueError:
        check(True, 'malformed blob rejected by teaching model')
    else:
        raise RuntimeError('Malformed input accepted')
    check(model_store.read_bytes() == saved, 'simulated mismatch did not change model record')
    # Optional offline cross-check; never contacts a server or writes a real store.
    if shutil.which('ssh-keygen'):
        pubfile = directory / 'disposable.pub'
        pubfile.write_text(f'ssh-ed25519 {pub}\n', encoding='ascii')
        observed = run(['ssh-keygen', '-E', 'sha256', '-lf', str(pubfile)]).decode().split()[1]
        check(hmac.compare_digest(observed, digest_a), 'ssh-keygen offline fingerprint agrees')
    else:
        print('PENDING: ssh-keygen unavailable; no OpenSSH verification')
    print('Reference fingerprint (disposable):', digest_a)
    print('Changed fingerprint (disposable):', digest_b)
    print('Actual private model records unchanged; no SSH connection made')
check(not directory.exists(), 'temporary workspace removed')
print(f'{checks} offline assertions passed; live SSH remains separate')
```

Run from the directory containing your saved script, with an independent overall process limit. `timeout` exit 124 means its ordinary deadline expired; a forced kill may have a different status. A timed-out model does not prove a verification result. No root or elevated permissions are needed.

```bash
if command -v python3 >/dev/null 2>&1 && command -v openssl >/dev/null 2>&1 && command -v sha256sum >/dev/null 2>&1; then
    timeout -k 1s 30s python3 ./host_identity_model.py
    rc=$?
    printf 'Offline model status=%s\n' "$rc"
    test "$rc" -eq 0
else
    printf 'PENDING: offline model tools unavailable; use paper reasoning\n'
fi
```

The expected results are matching independent fingerprints, different candidate fingerprints, correct exact-endpoint decision, changed-key rejection and unchanged model trust file. The program prints the actual public fingerprints for its disposable keys; your values will vary. If the optional `ssh-keygen` cross-check is unavailable, the program marks it pending rather than pretending to exercise OpenSSH. A zero exit after a missing-tool guard means the guard worked, not that the program ran. If an assertion fails, investigate the precise stage and record the outcome without overriding the assertion. This activity is an offline verification model, not a successful first-time SSH connection. Only on a suitable approved VM with the real tools can you observe the next section.

### Activity 3 — explain the evidence

Read your own results and explain why the hash of a 32-byte raw Ed25519 public value differs from the SHA-256 hash of its complete SSH-serialized blob. Explain why both tools agreeing on a digest does not establish identity provenance. State exactly why the changed-key result did not modify the trusted model file. The two independently produced fingerprints in the model simulate a reference and a changed candidate; they are not evidence of a trustworthy real server. Retain only sanitized conclusions, not private key material or environment metadata.

## 10. Guided authorized VM workflow (conditional, not run on a real host)

### Activity 4 — inventory the server and obtain the independent reference

From the verified server VM console obtain the actual hostname/address, authorized port and the test account identity. Ask the lab admin to verify that the running daemon offers the specific Ed25519 host key and confirm its public file path. Inspect the public fingerprint using the bounded command in §5. If another type or host certificate is required, ask the admin to adjust the procedure; do not force a weaker algorithm. Copy the complete fingerprint via the approved console or authenticated inventory channel. Compare the reference to the expected VM, port, key type, and time; an undocumented host identity is a stop condition.

### Activity 5 — prepare a separate private client workspace

The following is an example of a safe **local** preparation block. Run in an ordinary, authorized client VM shell. It creates a new directory only, not a real SSH configuration or any credentials. The current directory does not need to be privileged. Keep the resulting path for the subsequent activities. If a prior lab directory exists, create a new one instead of deleting it. The `known_hosts` file is intentionally empty only for this fresh first-use lab; do not replace your regular trust database with an empty file.

```bash
# Run in a disposable client VM as its ordinary test user.
if [ "$(id -u)" -eq 0 ]; then
    printf 'STOP: use an ordinary lab account\n' >&2
else
    umask 077
    LAB_DIR=$(mktemp -d "${HOME}/linux-net-lab.XXXXXXXX") &&
    ( set -o noclobber; : > "$LAB_DIR/known_hosts" ) &&
    printf 'Private lab directory created: %s\n' "$LAB_DIR" &&
    stat -c '%a %n' "$LAB_DIR" "$LAB_DIR/known_hosts"
fi
```

Expected modes on a normal private Linux filesystem: directory `700`, file `600`. If any setup step fails, stop and inspect only your new resources; do not proceed with undefined variables or an existing global path. Store the value privately. Use an approved home/workspace path without whitespace, control characters or SSH token-expansion characters such as `%` or `$`; otherwise ask the instructor to validate the configuration quoting explicitly. Do not execute a shell command copied from a hostname, message or issue comment. Use a literal, approved IPv4 test address and a literal ordinary account name supplied by the instructor, not arbitrary user input. Do not use the illustrative IP automatically.

Have the instructor review a dedicated `lab-ssh.conf` stored in this fresh directory. The example below is a template for an **already provisioned** key-based test account. Replace the illustrative path with the approved existing lab-only private-key path (do not generate or deploy new user keys here; Lessons 18–20 own that workflow). If the approved method is password/keyboard-interactive only, the instructor may use `IdentityFile none` instead of the illustrative key path and explicitly confirm the approved methods; do not enable password auth on a daemon. Keep `ForwardAgent no`; do not use any personal account or ambient keys. `-F` selects this audited lab file and bypasses normal user/system client config reading; it is only appropriate for the expressly authorized disposable VM, not a way to bypass organization policy. Retain approved system host trust, crypto and authentication requirements; stop if any cannot be preserved. The first-use and strict commands below explicitly set the lab user trust file. Do not override or discard managed global trust sources. A complete configuration lesson follows in Lesson 19.

```sshconfig
Host *
    StrictHostKeyChecking yes
    UpdateHostKeys no
    IdentitiesOnly yes
    IdentityAgent none
    IdentityFile /home/learner/APPROVED-LAB-ONLY-KEY
    ForwardAgent no
    ForwardX11 no
    ClearAllForwardings yes
    ControlMaster no
    ControlPath none
    ConnectTimeout 3
    ConnectionAttempts 1
    NumberOfPasswordPrompts 1
```

`UpdateHostKeys no` intentionally keeps this instructional pin fixed rather than accepting extra keys through the optional OpenSSH extension. It is not a general production rotation recommendation. `ClearAllForwardings yes` prevents configured forwarding in this session; no tunnels are taught here. `ControlPath none` avoids attaching to an existing multiplexed session so the connection actually performs its own host authentication. `IdentityAgent none` avoids using an ambient agent in this particular exercise, not a recommendation to disable an approved enterprise agent. `IdentitiesOnly yes` restricts the selected identities but does not by itself remove default identity paths. If the lab has no approved test credentials, omit the live session rather than improvise. Inspect the entire config and confirm actual approved `IdentityFile`, default global known-hosts sources and authentication settings. Never put passwords or private key contents in a config file.

### Activity 6 — first connection after verified fingerprint

The following block is **conditional**. It is not a script to run with guessed or placeholder values. Set `LAB_SERVER`, `LAB_PORT`, and `LAB_USER` manually in your current shell using the independently approved server inventory. Verify the actual listener from the server console, file ownership/modes, and independent fingerprint before running the command. Require a normal local terminal for the first-time prompt. Stop if an unexpected setting appears. The example assumes the instructor confirmed plain Ed25519 is offered and approved; `HostKeyAlgorithms=ssh-ed25519` intentionally selects that known offered algorithm, not a fallback to legacy crypto. If the server requires host certificates or another approved algorithm, adapt under the instructor's supervision instead of running this command.

The first command is a read-only effective configuration check; it must precede the active command. Its output stays private (it may include paths and names). `-G` does not establish a session. Only use the audited file without executable conditions or external helpers. Check the output for the intended `hostname`, `user`, `port`, host-key algorithm, user/global trust files, identity file, authentication policy, lack of forwarding/proxy/connection sharing and expected `stricthostkeychecking` setting. The simple config above has no proxy settings; verify no proxy is active in the evaluated output. For the first run `ask` is explicit. Before making the active first-use connection, have the instructor check all effective global and user trust sources for existing matching entries or CA rules and confirm the lab endpoint is genuinely unknown. If any trust source already recognizes the endpoint, use a new authorized test identity or record the first-use exercise as pending. If unknown settings or unexpected global trust appear, stop. Do not use arbitrary configs, `eval`, or untrusted input.

```bash
# CONDITIONAL: approved Tier B VM only; LAB_* values confirmed manually.
: "${LAB_DIR:?private workspace required}" "${LAB_SERVER:?approved address required}" \
  "${LAB_PORT:?approved port required}" "${LAB_USER:?approved account required}"
timeout -k 1s 5s ssh -F "$LAB_DIR/lab-ssh.conf" -G \
  -o StrictHostKeyChecking=ask -o HostKeyAlgorithms=ssh-ed25519 \
  -o UserKnownHostsFile="$LAB_DIR/known_hosts" \
  -p "$LAB_PORT" "$LAB_USER@$LAB_SERVER"
```

After the preceding output was reviewed against the inventory, run at most one first connection with the matching settings. The fixed remote command `id -un` is a small read-only query to verify the expected remote username; it does not request a login shell or mutate the host. `-T` disables remote PTY allocation; the client may still prompt locally using its terminal. `ConnectTimeout=3` applies to connection establishment and initial SSH protocol handshake/key exchange, not the full login or remote command duration. GNU `timeout` limits the local client to a nominal 60-second deadline plus one-second grace. Do not assume it kills every remote child process. The example runs only a fixed, finite identity query; no long-running tasks. Make the trust decision before typing any credential. If the prompt does not match exactly, answer no (or interrupt), stop and record the reason. Do not accept blindly even if the deadline approaches.

```bash
# CONDITIONAL: after the reviewed -G output and console reference only.
: "${LAB_DIR:?}" "${LAB_SERVER:?}" "${LAB_PORT:?}" "${LAB_USER:?}"
timeout -k 1s 60s ssh -F "$LAB_DIR/lab-ssh.conf" -T \
  -o StrictHostKeyChecking=ask -o ConnectTimeout=3 \
  -o HostKeyAlgorithms=ssh-ed25519 \
  -o UserKnownHostsFile="$LAB_DIR/known_hosts" \
  -p "$LAB_PORT" "$LAB_USER@$LAB_SERVER" 'id -un'
rc=$?
printf 'First SSH status=%s\n' "$rc"
```

An illustrative prompt (exact formatting varies):

```text
The authenticity of host 'lab-server.test (example-address)' can't be established.
ED25519 key fingerprint is SHA256:<candidate-fingerprint>.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This is not a real output and the placeholder is not a fingerprint. Compare complete key type and value with the independently collected reference. Only a verified exact match justifies accepting. If no prompt appears unexpectedly, interrupt the session as soon as observed (do not enter a credential), stop the exercise: preexisting managed trust or a different configuration may be responsible; no blind automatic acceptance. A prompt may follow if user authentication is required; only the approved method and credential are permitted. Never put a password on the command line or in a script, logs or lesson files. If a correct host key is accepted but the account fails, do not repeat attempts. Ask the lab owner to verify account and policy.

Possible outcomes: remote `id -un` prints the authorized username and exit 0; host authentication succeeds but login fails with nonzero exit; a local deadline expires; a host mismatch refuses. A reported success must include the expected username, a checked host identity, and exit status. User authentication or authorization failures are not reasons to alter host trust. `ssh` normally returns the remote command exit code or 255 on SSH error; a remote command itself can also return 255, and wrapper timeout codes have separate meaning. An exit code alone cannot distinguish every failure. Record selected sanitized evidence and do not retry to mask an error.

### Activity 7 — inspect the new pin and repeat with strict verification

Look up the actual stored label. For a default port 22 and literal IPv4 target, use the target string; for a nondefault port construct `[address]:port`. This example assumes no `HostKeyAlias` and no other matching configuration was introduced. The lookup may report multiple rows if multiple trusted entries exist; verify the intended one. The output is sensitive infrastructure metadata, keep local and private. Confirm the saved record corresponds to the independent fingerprint, using `ssh-keygen -l` on the private file or instructor-selected public record. If the result is unexpected, stop; do not remove real records. An absent private record can also mean a global database established trust instead of first-use acceptance. That is not successful completion of this particular first-use exercise.

```bash
# CONDITIONAL: after confirmed first connection and inspected configuration.
: "${LAB_DIR:?}" "${LAB_SERVER:?}" "${LAB_PORT:?}"
if [ "$LAB_PORT" = 22 ]; then
    LAB_HOST_LABEL=$LAB_SERVER
else
    LAB_HOST_LABEL="[$LAB_SERVER]:$LAB_PORT"
fi
timeout -k 1s 5s ssh-keygen -F "$LAB_HOST_LABEL" -f "$LAB_DIR/known_hosts"
lookup_rc=$?
printf 'Lookup status=%s\n' "$lookup_rc"
if [ "$lookup_rc" -eq 0 ]; then
    timeout -k 1s 5s ssh-keygen -E sha256 -lf "$LAB_DIR/known_hosts"
fi
```

Compare the full fingerprint with the independent console reference. If matching, save a private checksum of the new lab trust file as a baseline (the hash is for detecting changes to this file, not for authenticating the server). Use `sha256sum` and compare separately after a strict session. If the file was modified, investigate: expected settings above disable extra host-key updates, but implementation/global trust behavior may differ. Do not treat any unexplained modification as successful. Repeat the `-G` check with `StrictHostKeyChecking=yes` and inspect the same endpoint. Only then run this bounded second connection. Use the same identity, server and port. No new trust acceptance should be required; a verification failure must stop the exercise.

```bash
# CONDITIONAL: verified saved pin; strict effective config reviewed.
: "${LAB_DIR:?}" "${LAB_SERVER:?}" "${LAB_PORT:?}" "${LAB_USER:?}"
timeout -k 1s 60s ssh -F "$LAB_DIR/lab-ssh.conf" -T \
  -o StrictHostKeyChecking=yes -o ConnectTimeout=3 \
  -o HostKeyAlgorithms=ssh-ed25519 \
  -o UserKnownHostsFile="$LAB_DIR/known_hosts" \
  -p "$LAB_PORT" "$LAB_USER@$LAB_SERVER" 'id -un'
rc=$?
printf 'Strict SSH status=%s\n' "$rc"
```

Expected result: a new strictly verified SSH connection, expected ordinary user and successful fixed query; no new trust prompt. Verify the lab file against the baseline using the same hashing method. An unchanged file alone does not prove the server matched: the client must also have verified the host and actually run the fixed query successfully. If a live environment is unavailable, record both commands as conditional and unexecuted, not passed.

### Activity 8 — simulated mismatch and safe incident drill

Use the offline model from §9, not a real host-key change. Record that candidate B fails equality while the original record remains unchanged. Draw the expected live client decision for an unexpected changed key. Ask an instructor to give you a synthetic rebuild notice, then determine what independent evidence is still needed before replacement. Do not change `sshd`, create a rogue server, poison DNS, add wrong keys to real files, or delete any working trust entry. A real changed-key exercise may be performed later only with independently verified isolated disposable hosts and a reviewed procedure. This lesson's gate deliberately uses a simulated mismatch.

## 11. Troubleshooting and legitimate host-key changes

A warning that remote host identification has changed is a security decision, not a nuisance. It means the applicable trust evaluation did not accept the offered identity under the current configuration; it does not itself prove an attack or prove a legitimate rebuild. Common causes include planned rotation, VM recreation, changed address assignment, a misconfigured alias or port, connecting to a different load-balanced backend, a reused image, a compromised trust file, or an actual interception attempt. The correct response is to stop and verify independently. Never use a second unauthenticated scan of the same path as the independent source.

| Observation (illustrative) | What it supports | What to investigate next |
|---|---|---|
| `Could not resolve hostname` | Client could not resolve supplied name | Approved name, DNS/NSS path, applicable proxy/jump config (later lesson) |
| `No route to host` | Connection error reported by local/network stack | Interface, route, policy; do not infer precise cause from wording |
| `Connection refused` | TCP connect failed with refusal | Expected listening endpoint, server console and firewall owner |
| Connection timeout | No successful connection/initial protocol exchange within applicable limit | Bounded route, listener, policy, actual target, negotiation |
| No matching host key type or key exchange method | Algorithm negotiation failed | Approved versions/policy; escalate, no downgrade |
| Authenticity prompt | Candidate host is not already recognized under applicable policy | Independent fingerprint, intended host/port and key type |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!` or `Host key verification failed` | Host-trust check did not accept identity | Stop, preserve record, independently verify legitimate change |
| `Permission denied (publickey,...)` | User authentication failed or offered methods not accepted | Approved user/key/policy after host trust established |
| Channel/session open failure | Authentication alone did not authorize operation | Account restrictions, session policy, server logs |
| Remote command prints error or returns nonzero | Requested work did not succeed as intended | Remote shell/command, permissions, data, independent state check |

These strings vary by implementation; some errors are ambiguous. Determine which layer last succeeded using minimal evidence. Inspect only the approved lab client and server. Never collect a whole verbose log containing real hosts, identities, tokens or personal paths for public evidence. Lesson 27 develops controlled verbose inspection and server log correlation. For now, use the independently verified console and read-only client config, scoped host record lookup and exact output/exit status. Do not use `ssh-keyscan` to quiet a warning. No unapproved connection retries.

**Incident decision tree:**

```text
Changed key / verification failure
  -> Refuse connection; do not enter credentials or execute commands.
  -> Preserve prior trust record and scoped sanitized warning.
  -> Verify target name/address, port, configured trust source, time and key type.
  -> Independently ask authorized server owner / verified console for identity.
      No documented change or evidence conflicts?
        -> Escalate as possible security incident. Leave trust unchanged.
      Confirmed approved rebuild or planned rotation?
        -> Verify exact old/new binding, ownership, change ticket and scope.
        -> Owner reviews trust update + recovery plan.
        -> Update through approved controlled process; independently test strict login.
        -> Confirm expected account and record only sanitized evidence.
```

A legitimate change is still a new trust decision. A server owner may stage an additional host key while an existing trusted key remains in service. OpenSSH can support additional keys through its host-key update mechanism when conditions are met; host CAs can support managed rotation. Those mechanisms are not blind replacement and do not authorize unexplained identity changes. Plan fleet transitions and rollback with security owners; never restore an old key that is known compromised. Do not remove revoked records or replace all keys for a hostname when only one verified binding is changing. This lesson does not modify trust records on existing systems. Follow Lesson 36 and the organization's change process for approved rotation and revocation. If there is a possible compromise, use an independently trusted channel, notify the appropriate security team, stop affected automation, and assess whether any credentials or data were exposed; revoke or rotate affected credentials using the approved lifecycle. A key mismatch by itself does not establish that any secret was stolen.

## 12. Engineering applications, compatibility and trade-offs

| Engineering context | Why this lesson matters | Evidence needed before acting |
|---|---|---|
| Software build and deployment | A deployment command must run on the intended worker | Verified host and ordinary deployment identity; expected command result |
| Data engineering | Source/destination identity protects ingestion and dataset handoff | Approved machine inventory and trusted pin, followed by later file-integrity checks |
| DevOps / SRE | Incident triage often begins with remote access | Out-of-band inventory, least privilege, bounded checks, no emergency bypass |
| ML / MLOps | Remote training and checkpoint workflows may run on expensive machines | Verified VM identity and account; separate workload and artifact validation |
| GenAI / agentic systems | Automation may execute commands through a connector or SSH | Approved allowlist, pre-provisioned trust, bounded read-only operations, no blind first-use acceptance |
| Backend / infrastructure | Fleet rebuilds change endpoints and sometimes host keys | Explicit instance identity lifecycle; coordinated, authenticated rotation |
| Solution engineering | Customer access must follow contractual trust and access controls | Customer-approved credentials, approved endpoint and policy; no cross-tenant trust reuse |

Manual verification is practical in a small disposable lab but operationally expensive for hundreds of frequently recreated VMs. Managed trust distribution, short-lived host certificates, inventory binding and automated verification can reduce manual effort while improving consistency; they require secure administration, revocation, monitoring and recovery. Blind TOFU is easier but makes the first connection vulnerable. Shared host keys reduce management overhead at the expense of distinct server identity and compromise containment. Strict checking may intentionally interrupt automation when an expected binding changes; preserve that failure rather than making automation succeed at any cost. A reliable pipeline treats a failed trust gate as a stop condition and routes it for human review. It also independently verifies whether a remote operation actually ran, which later matters for retries and resource costs. Do not interpret a disconnected session as proof that a workload did not execute; do not blindly resubmit costly work.

Linux distributions may package `openssh-client` and `openssh-server` separately; service names and defaults differ (`ssh.service` versus `sshd.service`, and socket activation may be used). Client configuration, host certificates, algorithms, hash defaults and prompts differ by version. The exact lab assumes OpenSSH and a supported distro, not a generic appliance or library. WSL can have host-side network integration; a container's SSH endpoint and host namespace are distinct, and a container may not run a daemon. SSH into a cloud VM can cost money, expose network access or require cloud-specific identity controls. No cloud account or external host is required. Do not install or configure a daemon to compensate for unavailable tools without the instructor-approved setup process. Use the offline model and mark live verification pending. On a supported guest, use `man` and the installed version to verify syntax; no general production compatibility claim follows from a laboratory run.

## 13. Worked numerical and logical reasoning

### 13.1 Public key blob and digest representation

Ed25519's public-key data is 32 bytes. In the SSH wire format for a plain `ssh-ed25519` public key, an SSH string has a four-byte big-endian length followed by its bytes. The algorithm identifier `ssh-ed25519` is 11 ASCII bytes. Hence the public blob consists of:

```text
4-byte length (11) + 11 bytes of algorithm name
4-byte length (32) + 32 bytes of public key data
```

Total = 4 + 11 + 4 + 32 = 51 bytes. The Base64 representation of 51 bytes contains 68 characters, because 51 is divisible by 3 and each group of three bytes produces four Base64 characters. This is the payload field, not the whole `known_hosts` line. A SHA-256 digest is 256 bits = 32 bytes, or 64 hexadecimal digits. Base64 encoding of 32 bytes has 44 characters including one padding `=`; OpenSSH's conventional unpadded SHA-256 fingerprint portion is 43 characters. The prefix `SHA256:` adds 7 characters, yielding 50 characters altogether. These sizes describe the plain key and fingerprint representation; they are not equivalent to the cryptographic strength of the underlying key or the total SSH packet size. The offline model checks the actual format and separate hash implementations.

### 13.2 Trust and authorization logic

In a simplified exercise let S mean the server signature is valid, H mean the public key is independently trusted for the intended host, U mean the user is authenticated and A mean the requested operation is authorized. The intended remote command is permitted only if S AND H AND U AND A are true. There are 2^4 = 16 Boolean combinations of four checks, but only one satisfies all four. This is not a complete model of OpenSSH; negotiation, revocation, account/session rules, transport integrity and command correctness are also required. If S=true and H=false, encryption and a valid signature do not justify accepting the host. If S=H=true but U=false, investigate the authorized user credentials without weakening host validation. If S=H=U=A=true, independently verify the command's expected result; permission to act does not guarantee the operation succeeded.

### 13.3 Time and attempt budget

The live workflow contains two deliberately separate SSH invocations, each with one connection attempt configured, a three-second connection/initial negotiation timeout and a nominal 60-second outer process deadline plus one-second kill-after grace. The two nominal deadlines sum to 120 seconds; adding both grace budgets yields 122 seconds. These figures are configured budgets, not measured duration or guarantees of exact wall time. Human review and configuration inspection occur separately. A timeout wrapper cannot guarantee every remote subprocess has stopped. There is no automatic retry in the exercise; do not substitute repeated attempts for identity verification. If the lab owner cannot verify the key within the window, stop and reconfirm before any later approved attempt.

### 13.4 Resource and metadata example

A hypothetical inventory of 20 distinct machines, each with two distinct approved plain host-key records, has 20 × 2 = 40 records if each record represents one machine/key pair. If one key per machine is replaced after an approved transition, 20 bindings need review. Actual databases may have aliases, hashed names, CAs and multiple ports; record count is not a machine count. A key fingerprint is public metadata, but a complete trust inventory may disclose internal topology. Share only redacted evidence; avoid exporting a full trust database to a public issue or agent prompt.

## 14. Independent practice and mastery preparation

Complete the following without copying the guided conclusions. For each, state assumptions, evidence and your decision. Use paper and the offline model when an approved VM is unavailable. Do not create real negative conditions or change system state. The instructor can assess your reasoning against the outcomes in §15; complete solutions are intentionally withheld.

1. Draw the SSH handshake layers and mark which data is normally protected after transport key establishment. Explain the separate role of host signature and trusted public-key binding.
2. A server offers two different host-key types. Its administrator supplied only one fingerprint. Explain what to verify before accepting a prompt for the other type.
3. Describe which system owns each file in the §4 table and what would happen if a private user key were copied to the server.
4. A hostname resolves and a TCP port accepts connections. Construct the remaining verification steps needed before running a read-only remote command.
5. Compare `ask`, `yes` and `accept-new` for a previously unknown endpoint; explain which choice is permitted for this course's interactive first connection.
6. Compute the length of the encoded plain Ed25519 SSH key blob and unpadded SHA-256 fingerprint from their component sizes, showing the work.
7. Run the offline fixture, privately compare two generated fingerprints, and explain why a raw-key-only digest is not the SSH blob fingerprint. Identify exactly what was not verified.
8. Design three new paper-only cases for a changed port, different host label and different public key. Predict the single-record model result and explain why OpenSSH can have additional trust rules.
9. Explain why appending keys from `ssh-keyscan` without independent validation does not authenticate the server. Propose a trustworthy reference source.
10. Given a synthetic rebuild notice and mismatch warning, write a stop-and-escalate checklist that preserves the previous trust file.
11. Given a hypothetical failed user authentication after verified host trust, decide which evidence to inspect next without changing host trust or guessing credentials.
12. With a suitable authorized VM, inventory the correct endpoint, compare a console fingerprint, inspect `ssh -G` and demonstrate the first and strict repeat connection. Otherwise provide a clearly marked paper plan and mark live evidence pending.
13. Compare a hypothetical default-port and nondefault-port trust record. Explain how alias and global policy might change the lookup behavior; do not manipulate existing records.
14. Propose a minimal, sanitized evidence record for a data-pipeline deployment incident that distinguishes connection failure, verification failure and remote execution failure.
15. A training automation is interrupted by a host-key mismatch. Explain how to preserve security, avoid duplicate work/cost and independently verify whether an earlier operation ran before resuming.

## 15. Cleanup, evidence and mastery gate

Close the lab session and keep the verified server console available until the instructor confirms access remains intact. No daemon, firewall, global trust file or account should have been modified. The offline fixture uses an automatically removed temporary directory; its normal cleanup is independently checked, but a forced termination may leave its public-only workspace. Remove only files that you created and that the instructor confirms are no longer needed, using exact paths in the newly created directory. Do not delete the directory recursively or remove unknown files. If the private live lab trust record is needed in Lessons 18–20, retain it securely with the authorized test account and verified pin. Do not remove it merely to recreate a prompt. If disposing of the lab, confirm that it is the designated test trust file, retain only approved sanitized evidence, and let the authorized instructor coordinate test-credential revocation and VM teardown. Never delete the actual user's `~/.ssh` directory or any server host key.

Evidence template (fill in from actual observations, not example outputs):

| Field | Required record |
|---|---|
| Time and scope | UTC timestamp, approved lab identifiers (redacted for sharing), topology and ordinary account |
| Tool and environment | OS, client/server implementation and versions, availability limitations |
| Independent reference | Verified channel, expected key type, confirmation of full fingerprint comparison (keep exact data private) |
| Action | Bounded command, intended endpoint and expected result, sensitive values redacted |
| Observation | Prompt/trust decision, actual exit status, remote username match or failure category |
| Independent validation | Saved private record, fingerprint and checksum comparisons; distinguish real and simulated |
| Negative test | Offline model mismatch, unchanged record; no actual changed-host handshake claimed |
| Cleanup | Session ended, model workspace removed, live lab state preserved or authorized disposal |
| Status | Passed at stated scope, failed, blocked or pending; unresolved questions |

Mastery requires the learner to explain the two authentication directions without notes, identify the trust database and its privacy/integrity needs, select the correct policy, independently compare the full key fingerprint, correctly refuse a simulated mismatch without modifying the trusted record, and distinguish host trust from login and command success. For practical mastery, an instructor must also observe the first verified and strict subsequent authorized VM sessions, expected account, bounded command outcomes, safe evidence and recovery plan. A successful offline script is not a substitute for these live requirements. If unavailable, record practical SSH mastery as pending and revisit once an approved lab is available. Do not advance into live user-key deployment without a verified host and explicit authorization.

Downstream: next study `18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md` in this subcategory; then client configuration, authorized-key deployment, remote command quoting and SSH troubleshooting. The SSH host and user authentication foundations will be reused in the secure transfer, tunnel, remote workload and hardening lessons, then Lab 04 and the secure remote workstation project. Do not solve later assessments here.
