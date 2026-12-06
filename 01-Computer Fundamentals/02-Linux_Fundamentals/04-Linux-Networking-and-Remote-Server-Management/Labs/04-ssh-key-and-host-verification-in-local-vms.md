# Lab 04 — SSH Key and Host Verification in Local VMs

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Labs/04-ssh-key-and-host-verification-in-local-vms.md`  
**Scheduled file:** 41/57  
**Level:** beginner to independent foundational secure remote administration  
**Suggested duration:** 120–180 minutes, excluding VM provisioning and prerequisite revision.

## 1. Purpose and engineering problem

A data or AI engineer needs to work on a private Linux machine. Before transferring a dataset, opening a notebook tunnel, or running a remote job, the engineer must establish that the server is the intended machine, that the account is the approved one, and that the specific credential works. A successful TCP connection is not proof of server identity. A successful SSH login is not proof that a newly created key was used. An existing session may continue even after its credential is revoked.

Your objective is to establish a trustworthy and reproducible SSH workflow between two authorized local VMs. You will verify a host fingerprint through an independent console, prepare a protected user key, install only its public part, isolate client configuration and agent state, and demonstrate both permitted and denied authentication. You will then remove only the test authorization, independently check that access is preserved, and record the outcome without exposing credentials.

By the end, you should be able to:

- Inventory a private client, server, interface, port, ordinary account and SSH implementation.
- Distinguish the server host key, client user key, passphrase, known-hosts database and server authorization file.
- Compare an independently obtained host fingerprint before accepting a first connection; pin and verify later connections.
- Generate a distinct passphrase-protected lab user key and inspect file ownership and permissions.
- Install precisely one public key while preserving existing authorization and recovery access.
- Use an explicit SSH alias, inspect effective options, isolate the authentication agent, and demonstrate fresh key-only authentication.
- Verify remote user identity, fixed command quoting and remote nonzero exit status independently of transport errors.
- Diagnose a rejected test key and a simulated changed host key without weakening verification.
- Interpret scoped verbose output and server logs, revoke the test authorization, verify recovery, and produce sanitized evidence.

This is a foundational lab, not a production SSH deployment, cryptographic implementation, password-guessing exercise, exploit lab, or enterprise key-management system. No public server, real credentials, external key service, cloud spending or GPU is required. Do not alter daemon authentication policy or firewall rules to make the lab pass.

## 2. Prerequisites and associated lessons

Complete or revise the following material. Reuse prior Bash quoting and status capture, filesystem ownership and modes, backups, systemd and logging, and networking diagnostics rather than relearning those topics here.

| Prerequisite | Practical reuse |
|---|---|
| [17 — SSH client, server, host keys and known hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | Host trust and transport |
| [18 — SSH keygen, key pairs, passphrases and agent](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | Key lifecycle and agent |
| [19 — SSH config, aliases, identities and jump hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | Explicit connection profiles |
| [20 — ssh-copy-id, authorized keys and access verification](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | Scoped authorization |
| [21 — Remote command execution and quoting](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Local versus remote shell and status |
| [27 — SSH connectivity, authentication and verbose debugging](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Layered failure interpretation |
| [36 — Secure server access hardening and key rotation](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Recovery, alternate access and revocation |
| [Lab 01](01-interface-route-and-dns-diagnosis.md) and [Lab 02](02-localhost-port-and-http-endpoint-testing.md) | Verified route and owned listening endpoint |
| [Lab 03](03-http-status-headers-timing-and-tls-inspection.md) | Distinguishing transport trust, identity and application result |

Entry check: explain whose identity a host key verifies, why `authorized_keys` must contain public rather than private material, why a key passphrase is not a server password, and why a multiplexed session cannot verify new authentication. If you cannot explain these distinctions, revisit the earlier lessons. Existing authorized access and console recovery are mandatory live prerequisites, not tasks to improvise by changing system policy.

## 3. Environment, authorization and tool inventory

Use Tier B: two disposable Linux guests connected only through an explicitly authorized isolated virtual switch. Tier C preparation, if needed, belongs to the authorized administrator before this lab: reviewed snapshot, console recovery, installed supported SSH packages, known account policy and a privately reachable listener. Use ordinary non-root test users for the client and server sessions. No administrator privileges are needed to generate client keys or edit the test user's own authorized file when the approved policy permits it. Do not use this lab to obtain administrative access.

Suggested starting resources per guest: 1–2 vCPUs, 1–2 GiB RAM and 10–20 GiB disk for a lightweight distribution; these are estimates, not guaranteed requirements. Reuse existing approved guests. If only one guest is available, use the conceptual fallback. A container, WSL instance or shared shell is not automatically an equivalent VM topology or safe administrative target. No package installation, daemon startup, account creation or firewall changes are required in the learner workflow.

| Tool | Location | Purpose |
|---|---|---|
| `ssh`, `ssh-keygen`, `ssh-agent`, `ssh-add` | Client (OpenSSH client package) | Connection, keys, signing agent |
| `sshd`, `ssh-keygen` | Server (OpenSSH server/client packages) | Daemon and public fingerprint inspection |
| `ssh-copy-id` | Optional client utility | Approved alternative public-key installation |
| `ip`, `ss`, `nc` | Client/server as applicable | Route, listener, one TCP probe |
| `stat`, `cmp`, `cp`, `mktemp`, `date`, `timeout`, `sha256sum`, Bash | Both | Private workspace, identity checks, deadlines, evidence |
| `systemctl`, `journalctl` | Server, if systemd and authorized | Scoped service and authentication evidence |
| `getent`, `id` | Both | Account and effective identity |
| Python 3 | Client | Supplied local input validation only |

Run the inventory separately on the respective consoles. The outputs are for private review, not a portfolio dump.

```bash
# CLIENT console
id -u
for tool in ssh ssh-keygen ssh-agent ssh-add ip ss nc timeout mktemp stat cmp sha256sum date python3; do
    command -v "$tool" || printf 'Missing: %s\n' "$tool"
done
ssh -V
ip -V
bash --version | head -n 1
timeout --version | head -n 1
command -v ssh-copy-id || printf 'Optional ssh-copy-id unavailable\n'
```

```bash
# SERVER console, ordinary test account
id -u
id -un
command -v ssh-keygen
command -v sshd || printf 'Ask administrator to confirm daemon path/version\n'
command -v ss
command -v journalctl || printf 'Journal utility unavailable\n'
```

`sshd` may not be on an ordinary user's PATH even when the daemon is installed. Ask the administrator to confirm the actual executable/package version and active service; do not run the daemon yourself. Linux distributions use different service unit names, including `ssh.service` and `sshd.service`; socket activation may also be used. Confirm exact supported options with installed man pages. FIPS or organizational policies can prohibit Ed25519 or require other key formats. This lab uses Ed25519 only when explicitly permitted on both endpoints; for an alternative, the administrator must adapt both key generation and host pin tests coherently. Never enable deprecated algorithms to satisfy an exercise.

Admission requires all of the following: verified VM console on both guests; network isolation checked in hypervisor; explicitly authorized server IPv4, client IPv4 and port; ordinary test account; existing permitted lab-only public-key login that can be independently verified; a recoverable snapshot/backup; authorized account owner present; and permission to add and later remove exactly one lab authorization. If bootstrap access is password-only, ask the instructor to provide an already authorized lab-only key path before this particular workflow; do not weaken server policy. If SSH or the two-VM environment is unavailable, section 15 remains available and all live SSH gates stay pending.

## 4. Topology, trust boundaries and expected outcomes

```text
Client VM (illustrative 192.168.56.10/24)        Server VM (illustrative 192.168.56.20/24)
 ordinary lab account                            ordinary learner test account
 private lab-ssh.conf                            already provisioned SSH daemon
 known_hosts: approved host pin                  authorized_keys: baseline + one test public key
 keys/lab_ed25519: private user key              host PRIVATE keys stay on server
 dedicated temporary ssh-agent                  verified recovery console
                 |                                          |
                 +--- authorized isolated switch -----------+
                    TCP to the one approved SSH port

Server console -- independent host fingerprint --> learner's private comparison record
Approved public-key delivery -- lab_ed25519.pub --> server account owner
No bridged real LAN, public ingress, public port forwards or unapproved external routing.
```

The sample addresses are illustrative only. Record the actual addresses privately and use them only after verifying assignment and isolation. The expected trust model is a single, independently verified Ed25519 host key for the authorized SSH endpoint. The host key is distinct from the three user credentials: an existing bootstrap key, a new authorized disposable key, and a separate deliberately unauthorized disposable key. Both disposable private keys remain on the client, passphrase-protected, with no real data or shared credentials.

| Test | Expected result (not measured in this document) |
|---|---|
| Authorized bootstrap login | Correct host fingerprint and test account |
| New authorized key, fresh connection | Expected account and exit 0 |
| Fixed remote command returning 7 | SSH returns remote status 7 with marker |
| Separate unauthorized key | Public-key authentication rejected |
| Wrong pin in separate private trust file | Host verification rejected before user authentication |
| Revoked test key | Fresh authentication rejected after removal |
| Existing bootstrap credential after revocation | Fresh login still succeeds |

Only one controlled connection at a time except the preserved known-good session. Never perform a range scan or password retry loop. If an observed outcome differs, stop and explain rather than repeatedly attempting logins.

## 5. Safety, deadlines and workspace preparation

| Boundary | Limit / rule |
|---|---|
| Target | One inventoried private server IPv4 and SSH TCP port only |
| Connection | `ConnectTimeout 3`, `ConnectionAttempts 1` |
| Interactive verification | Up to 60 s per command, with 2 s termination grace; allow the learner to stop earlier |
| Fixed noninteractive command | Outer deadline 15 s plus 2 s grace |
| Preserved session | Dedicated terminal, no workload, close promptly; proposed 900 s outer cap |
| Attempts | At most 10 active attempts per scenario, failed attempts included; no automatic retry |
| Agent key lifetime | 900 seconds, dedicated child shell; terminate agent when finished |
| Authorization mutation | One new public-key line, reviewed backup, no parallel edits |
| Logs | Scoped unit, known UTC interval, at most 30 records; administrator-reviewed redaction |
| Credentials | No private key, passphrase, raw agent socket, full public-key listing or unredacted host identifiers in shared evidence |

The connection timeout covers connection setup and initial SSH handshake, not the lifetime of arbitrary remote commands. GNU `timeout --foreground` permits interactive TTY use; it does not promise to terminate remote jobs or all descendants. Run only the fixed short commands here. If an outer deadline triggers, verify the session on the server and mark the result inconclusive, not an authentication failure. Keep a recovery console available even when a baseline SSH session expires. Time limits are teaching bounds, not universal operational safety guarantees.

On each VM create a fresh private workspace in a new dedicated Bash shell. Run the following block directly in that shell, not in a subshell whose directory change disappears. Do not continue if it fails.

```bash
umask 077
if [[ $(id -u) -eq 0 ]]; then
    printf 'Stop: ordinary test account required\n' >&2
else
    LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR &&
    stat -c 'owner_uid=%u mode=%a type=%F' "$LAB_DIR"
fi
```

Verify UID is your own and the directory is new, private and not a symlink. Group/other access bits must be zero; a set-group-ID directory bit inherited from its parent does not grant group access by itself. On the client use a space-free path consisting of ordinary path components for this configuration template; no quotes, percent expansion, newline, tilde or shell metacharacters in substituted paths. Ask for a different approved lab path if necessary rather than improvising escaping. On the server record its separate `LAB_DIR`; never assume the client's absolute path exists remotely.

Before any client configuration is created, enter approved values from the admission record. No real credentials or secret passphrases should be passed as shell arguments. A bootstrap identity path is the existing lab-only private key, already permitted by the administrator, not a generated replacement or a production key. It must be absolute, regular, privately owned and protected. Do not copy it into the evidence workspace.

```bash
read -r -p 'Approved client IPv4: ' LAB_CLIENT
read -r -p 'Approved server IPv4: ' LAB_SERVER
read -r -p 'Approved server SSH port: ' LAB_PORT
read -r -p 'Approved ordinary server account: ' LAB_USER
read -r -p 'Existing approved lab-only private key absolute path: ' BOOTSTRAP_KEY
export LAB_CLIENT LAB_SERVER LAB_PORT LAB_USER BOOTSTRAP_KEY
```

Manually compare all entered values with the console inventory. For the template below require four decimal IPv4 octets in an RFC 1918 private range, a decimal port in 1–65535 without leading zeros, a normal test account name (letters, digits, underscores or hyphens, not root), and simple absolute paths. The following local validation checks syntax only; it is not proof of authorization, ownership or isolation. It also refuses existing certificate sidecars for the bootstrap key because this exercise must select a plain user key. An approved certificate-based environment needs a different instructor procedure.

```bash
python3 - <<'PY'
import ipaddress, os, re, stat
for name in ('LAB_CLIENT', 'LAB_SERVER'):
    ip = ipaddress.IPv4Address(os.environ[name])
    if not any(ip in ipaddress.IPv4Network(net) for net in ('10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16')):
        raise SystemExit('Use instructor-approved RFC 1918 peer addresses')
if os.environ['LAB_CLIENT'] == os.environ['LAB_SERVER']:
    raise SystemExit('Distinct peers required')
p = os.environ['LAB_PORT']
if not re.fullmatch(r'[1-9][0-9]{0,4}', p) or not 1 <= int(p) <= 65535:
    raise SystemExit('Invalid port')
u = os.environ['LAB_USER']
if u == 'root' or not re.fullmatch(r'[a-z_][a-z0-9_-]{0,31}', u):
    raise SystemExit('Use approved ordinary account name')
for name in ('LAB_DIR', 'BOOTSTRAP_KEY'):
    path = os.environ[name]
    if not re.fullmatch(r'/[A-Za-z0-9_./-]+', path) or '..' in path.split('/'):
        raise SystemExit('Use approved simple absolute path')
    s = os.lstat(path)
    if s.st_uid != os.getuid() or s.st_mode & 0o077:
        raise SystemExit('Expected privately owned path')
    if name == 'LAB_DIR' and not stat.S_ISDIR(s.st_mode):
        raise SystemExit('Expected directory')
    if name == 'BOOTSTRAP_KEY' and (not stat.S_ISREG(s.st_mode) or os.path.lexists(path+'-cert.pub')):
        raise SystemExit('Expected plain regular key without certificate sidecar')
print('Local input syntax and basic path checks passed; authorization still requires review')
PY
```

Python here is a supplied validation helper, not a programming lesson. It does not inspect all parent directories, ACLs, actual key format or network permissions; the owner must review these separately. If the helper is unavailable or returns nonzero, do not generate the config. Ensure the working directory equals the verified `LAB_DIR` before relative writes. Avoid shell tracing (`set -x`) and recording terminals with credentials.

## 6. Guided activity A — verify topology, listener and baseline

**Goal:** establish the transport facts before SSH authentication. On the server console confirm the expected ordinary account, the assigned server address and the exact TCP listening endpoint. In these blocks the server account owner sets the actual approved port separately from the client. Use only the pre-provisioned listener. A wildcard listener is outside this lab's preferred private-binding contract; stop and ask the administrator to confirm and provision a suitably restricted service rather than change it yourself.

```bash
# SERVER console; set LAB_PORT to the inventoried decimal port first
id -un
ip -br addr
ss -ltn "sport = :$LAB_PORT"
```

Ask the administrator to correlate the listener with the actual daemon or socket unit, and confirm the accepted host key algorithm, source restrictions, effective authentication policy, authorized key source and account permissions. On a systemd guest, the administrator may inspect the verified unit using `systemctl status` or `systemctl show` (read-only); the specific active unit must be discovered, not guessed. An active unit alone does not establish a functional listener or an authorized account. The actual effective `AuthorizedKeysFile` can differ from `~/.ssh/authorized_keys` and `Match` conditions may apply. This lab's public-key editing procedure is admitted only if that exact ordinary account's regular local `~/.ssh/authorized_keys` is the sole relevant user-key source, with a pre-existing known-good authorization. If a central key store, certificate authority, another authorization file or additional authentication factor is required, stop and request an adapted lab.

On the client, verify the destination-specific route and one known TCP endpoint. Record the immediate status; do not generalize a single successful probe to availability. The TCP probe may create a pre-authentication server log entry, which is expected. No port discovery is performed.

```bash
# CLIENT console
ip -br addr
ip route get "$LAB_SERVER"
timeout -k 2s 5s nc -z -w 2 "$LAB_SERVER" "$LAB_PORT"
probe_rc=$?
printf 'tcp_probe_exit=%s\n' "$probe_rc"
```

Check that the selected source matches the approved client and the path stays on the isolated switch. A private IP address alone does not prove isolation. If the route is unexpected, the probe fails or the installed Netcat does not support the flags, stop the live path and consult Lab 01; do not change interfaces, relax a firewall, or run a scan. If no Netcat is available, an authorized SSH attempt after host verification preparation is the alternative; label the separate TCP probe pending. Keep a private record of topology, binding, version, unit and account labels.

## 7. Guided activity B — obtain the host fingerprint independently

**Goal:** establish server identity before trusting the connection. SSH server host keys identify the endpoint; user authentication occurs later. Obtain the actual offered host public-key fingerprint from the verified server console or independently authenticated administrator channel. Do not use the same unverified network path as your trust source. The server key file below is an example for the approved Ed25519 host key; the administrator must confirm that this is the key actually offered at the approved listener.

```bash
# SERVER console: public file only, after administrator confirms actual host key path
ssh-keygen -E sha256 -lf /etc/ssh/ssh_host_ed25519_key.pub
```

If read permissions prevent inspection, have the administrator read the public file at the console and supply the fingerprint through that independently authenticated channel. Do not read, copy or modify the host private key. Record algorithm, SHA-256 fingerprint, endpoint and time privately. A typical display includes a size, a `SHA256:` fingerprint, an optional comment and key type. Compare the complete fingerprint string and algorithm, not only its prefix or the comment. `ssh-keyscan` collects a presented key but cannot independently establish who supplied it. `known_hosts` is a client-side trust database, not a list of users who may log in. Do not remove an old host pin to make a warning disappear.

For this lab, the first connection uses a private empty known-hosts file and explicit confirmation after the independently obtained fingerprint matches. The default after this one initialization is strict checking. If a fingerprint differs, the server does not offer the confirmed algorithm, or no prompt appears when the file is empty, stop; investigate the endpoint and effective configuration with the administrator. Never enter `yes` automatically.

## 8. Guided activity C — create two distinct protected user keys and explicit aliases

**Goal:** create credentials without overwriting an existing key or mixing trust stores. The new `lab_ed25519` will be authorized temporarily. `lab_denied_ed25519` is a separate negative-test key which must never be installed on the server. Both must be passphrase-protected; choose nonempty lab-only passphrases at the local interactive prompts and confirm them. A passphrase protects the local private key at rest; it is not sent as the server account password. Do not use command-line passphrase arguments or screenshots of prompt input. Avoid entering private key contents anywhere.

In the client workspace create an exclusive private subdirectory. Do not rerun in an existing directory, and stop if any command fails. Check that there are no pre-existing key names or certificate sidecars.

```bash
# CLIENT, fresh LAB_DIR
mkdir -m 700 -- "$LAB_DIR/keys" &&
ssh-keygen -t ed25519 -C lab04-authorized -f "$LAB_DIR/keys/lab_ed25519" &&
ssh-keygen -t ed25519 -C lab04-denied -f "$LAB_DIR/keys/lab_denied_ed25519"
```

```bash
stat -c 'owner_uid=%u mode=%a type=%F' \
    "$LAB_DIR/keys" "$LAB_DIR/keys/lab_ed25519" \
    "$LAB_DIR/keys/lab_ed25519.pub" "$LAB_DIR/keys/lab_denied_ed25519" \
    "$LAB_DIR/keys/lab_denied_ed25519.pub"
ssh-keygen -E sha256 -lf "$LAB_DIR/keys/lab_ed25519.pub"
ssh-keygen -E sha256 -lf "$LAB_DIR/keys/lab_denied_ed25519.pub"
```

Private files must be owned by the test account, regular non-symlink files and mode 600 or more restrictive; key directory private. Public keys need not be secret but keep them in the private workspace for this lab. Verify both fingerprints are distinct and distinct from the bootstrap public key and host key. If uncertain about the public/private correspondence, use `ssh-keygen -y -f` in a private terminal and fingerprint its public output with `ssh-keygen -lf -` only if supported; never pipe a private key to a log. The explicit `ssh-add -T` check later is a useful additional proof of signing ability. File permissions alone cannot prove encryption at rest: the interactive nonempty passphrase entry and later unlock are separately required. If key generation is interrupted or fails, stop and restart only in a fresh approved directory, preserving any needed diagnostic metadata; do not overwrite an existing file.

Create the private client profile. Review the template carefully. `ssh -F` uses the specified file instead of normal user and system client configuration. This is appropriate only on the dedicated disposable lab client after the administrator has confirmed that it does not omit mandatory organization-wide controls, revocation sources, proxy routes or policy. If it would omit such controls, use an administrator-approved profile preserving them and do not run this template. A private `global_known_hosts` file here is intentionally empty for the isolated teaching profile; it is not a technique for bypassing an established host pin or centrally mandated host policy. The private lab does not use a proxy, certificate or DNS trust source. The template binds trust to the actual numerical host/port and the independently verified Ed25519 key. Review `ssh -G` before any connection.

```bash
# CLIENT, after all admission and input validation checks passed
# noclobber: refuse any existing output; do not rerun this block in the same directory.
(
    umask 077
    set -o noclobber
    : > "$LAB_DIR/known_hosts" &&
    : > "$LAB_DIR/global_known_hosts" &&
    cat > "$LAB_DIR/lab-ssh.conf" <<CONFIG
Host lab-baseline
    IdentityFile $BOOTSTRAP_KEY
Host lab-server
    IdentityFile $LAB_DIR/keys/lab_ed25519
Host lab-negative
    IdentityFile $LAB_DIR/keys/lab_denied_ed25519
Host *
    HostName $LAB_SERVER
    User $LAB_USER
    Port $LAB_PORT
    UserKnownHostsFile $LAB_DIR/known_hosts
    GlobalKnownHostsFile $LAB_DIR/global_known_hosts
    StrictHostKeyChecking yes
    HostKeyAlgorithms ssh-ed25519
    UpdateHostKeys no
    VerifyHostKeyDNS no
    IdentitiesOnly yes
    IdentityAgent none
    PubkeyAuthentication yes
    BatchMode no
    PreferredAuthentications publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    HostbasedAuthentication no
    GSSAPIAuthentication no
    ForwardAgent no
    ForwardX11 no
    ClearAllForwardings yes
    ControlMaster no
    ControlPath none
    ControlPersist no
    ConnectTimeout 3
    ConnectionAttempts 1
    ProxyCommand none
    ProxyJump none
CONFIG
)
profile_rc=$?
printf 'profile_creation_exit=%s\n' "$profile_rc"
```

The `Host *` applies within this dedicated file, not the user's global configuration. Use only these three aliases with it. A downstream tunnel lab needs a separately reviewed forwarding-enabled profile; `ClearAllForwardings yes` deliberately prevents forwarding here. The initial identity file for each alias must be exactly one; `IdentitiesOnly yes` alone does not restrict multiple explicit identities. `IdentityAgent none` means an interactive file-based baseline login will not silently draw on an existing agent. `ControlPath none` plus `ControlMaster no` avoids reusing an authenticated multiplexing socket. Do not create adjacent `-cert.pub` files. A host alias does not magically prove the server's identity.

```bash
for target in lab-baseline lab-server lab-negative; do
    printf 'Profile: %s\n' "$target"
    ssh -F "$LAB_DIR/lab-ssh.conf" -G "$target" |
        grep -E '^(hostname|user|port|identityfile|identityagent|identitiesonly|stricthostkeychecking|hostkeyalgorithms|userknownhostsfile|globalknownhostsfile|controlmaster|controlpath|controlpersist|forwardagent|clearallforwardings|preferredauthentications|passwordauthentication|kbdinteractiveauthentication|proxycommand|proxyjump) '
    printf 'ssh_config_parse_exit=%s\n' "${PIPESTATUS[0]}"
done
stat -c 'owner_uid=%u mode=%a' "$LAB_DIR/lab-ssh.conf" "$LAB_DIR/known_hosts" "$LAB_DIR/global_known_hosts"
```

Review each result privately, including fields omitted because of installed-version rendering. Do not continue if parsing fails, an unexpected identity/path is selected, trust is weakened, a proxy is present, or authentication may fall back. If any option is unsupported, use an instructor-reviewed alternative rather than removing a control blindly. `ssh -G` prints effective client settings; it does not connect or establish server authorization. It is not proof that an encrypted identity can be unlocked. All expected output here is illustrative until you execute the commands.

## 9. Guided activity D — first verified connection and recovery access

**Goal:** establish the host pin and verify the existing permitted access path. On the client verify `known_hosts` and `global_known_hosts` are empty, private files and the console fingerprint is at hand. The following is the one first-trust initialization, with strict interactive checking set to `ask` only for this connection. Keep the `-T` command fixed and record status immediately. Enter the exact yes response only after the prompt's full fingerprint and algorithm match the independently obtained values. Do not accept a key without a prompt/comparison. If an unexpected password prompt occurs, cancel rather than try passwords.

```bash
# CLIENT: first initialization only, after empty-file and fingerprint review
# A passphrase prompt for the existing client lab key is expected if encrypted.
timeout --foreground -k 2s 60s ssh -F "$LAB_DIR/lab-ssh.conf" \
    -o StrictHostKeyChecking=ask -T lab-baseline 'id -un'
first_rc=$?
printf 'first_verified_login_exit=%s\n' "$first_rc"
```

Expected: the independently checked host is accepted, the correct ordinary account is printed, and status 0 is returned. If the SSH command cannot authenticate even after accepting a matching host pin, do not treat the host pin as user authorization. Stop and ask the administrator to verify baseline access. Do not proceed with any authorization mutation.

For a non-default SSH port, the known-hosts lookup string is normally `[address]:port`; for the standard port, the address alone. With this profile there is no `HostKeyAlias`; confirm actual lookup behavior in the installed client. Inspect the stored entry with a fingerprint, not a raw dump. Hashing of known-hosts entries may change their appearance but not the verified identity.

```bash
if [[ $LAB_PORT == 22 ]]; then
    HOST_LOOKUP=$LAB_SERVER
else
    HOST_LOOKUP="[$LAB_SERVER]:$LAB_PORT"
fi
export HOST_LOOKUP
ssh-keygen -F "$HOST_LOOKUP" -f "$LAB_DIR/known_hosts" -l -E sha256
pin_rc=$?
printf 'host_pin_lookup_exit=%s\n' "$pin_rc"
```

Compare the exact stored fingerprint with the independent record and require a successful lookup of the approved host key. Subsequent commands use `StrictHostKeyChecking yes` from the profile and never prompt to accept a new identity. Check `ssh -G lab-baseline` with the private config again if in doubt.

Open a second dedicated client terminal for the preserved baseline access. Set `LAB_DIR` to the exact client directory, then open a new strict login; in the resulting remote shell verify `id -un` and keep the session idle during the one authorization edit. Do not run any background jobs or rely on this terminal as the only recovery path. The server console must remain available independently. Use `exit` to close this owned session when the lab is done; a timeout is not a promise of remote cleanup.

```bash
# CLIENT, separate recovery-session terminal; set LAB_DIR first
timeout --foreground -k 2s 900s ssh -F "$LAB_DIR/lab-ssh.conf" lab-baseline
baseline_session_rc=$?
printf 'baseline_session_exit=%s\n' "$baseline_session_rc"
```

If the preserved session ends or the console becomes unavailable, suspend mutations until recovery is re-established. Do not use an old successful session as proof of a new credential. The next activity modifies only the authorized account's approved test key file, not SSH daemon settings.

## 10. Guided activity E — install exactly one public-key authorization

**Goal:** add only the new approved public key while preserving the bootstrap authorization. The account owner/admin reviews the effective policy from the console and confirms the correct authorization path. This procedure assumes a pre-existing `~/.ssh/authorized_keys` regular file with an approved baseline, no symlinks or unexpected ACLs, and no concurrent editors or central key synchronization. If any assumption fails, stop; do not create or replace key files by guesswork. Administrator snapshots and specific backups must be in place. All changes are limited to the ordinary disposable test account.

On the server test-account console inspect, do not change, existing paths. Confirm the actual home from account information, correct owner, and no group/other write access to relevant paths; `StrictModes` and ACLs may impose additional requirements. The recommended simple lab directory/file modes are 700 for `.ssh` and 600 for `authorized_keys`. Do not recursively chmod a home directory, change unrelated accounts, or disable `StrictModes` to fix a permissions issue.

```bash
# SERVER, ordinary account in its own separate LAB_DIR
AUTH_FILE="$HOME/.ssh/authorized_keys"
export AUTH_FILE
stat -c 'owner_uid=%u mode=%a type=%F' "$HOME" "$HOME/.ssh" "$AUTH_FILE"
if [[ -L "$HOME/.ssh" || -L "$AUTH_FILE" || ! -d "$HOME/.ssh" || ! -f "$AUTH_FILE" ]]; then
    printf 'Stop: expected regular approved authorization path\n' >&2
else
    printf 'Basic path check passed; confirm owner, permissions, ACL and policy separately\n'
fi
```

The account owner must verify the existing authorization against the bootstrap credential before the edit. Back up the exact file in the server's private workspace, without overwriting any existing file. Do not include the backup in shared evidence. Preserve the file's mode and ownership; if unusual metadata or ACLs matter, have the administrator use the approved full backup mechanism rather than relying on `cp -p` alone.

```bash
# SERVER, after review and no concurrent edits
if [[ ! -e "$LAB_DIR/authorized_keys.before" && ! -L "$LAB_DIR/authorized_keys.before" ]]; then
    cp -p -- "$AUTH_FILE" "$LAB_DIR/authorized_keys.before" &&
    cmp -s -- "$AUTH_FILE" "$LAB_DIR/authorized_keys.before"
    backup_rc=$?
    printf 'backup_compare_exit=%s\n' "$backup_rc"
else
    printf 'Stop: backup path already exists\n' >&2
fi
```

Require successful comparison and approved recoverability before the edit. Deliver **only** `keys/lab_ed25519.pub` using the instructor-approved public-key channel (e.g., console-mediated copy). The owner saves that one-line public file at the fresh server path `LAB_DIR/incoming-lab04.pub` and verifies the fingerprint independently against the client's private fingerprint record. Do not deliver the private key or denied key. Do not paste any secret into a terminal or chat. The `.pub` file contains public material, but it is still identifying metadata and should not be part of shared evidence.

```bash
# SERVER: approved, already received public file
ssh-keygen -E sha256 -lf "$LAB_DIR/incoming-lab04.pub"
wc -l -- "$LAB_DIR/incoming-lab04.pub"
```

Require the exact authorized test fingerprint and one complete public-key line. Check the existing file privately with the owner: the same key blob must not already be present, including with options or a changed comment. Check that the unauthorized test key is absent from every applicable authorization source without transferring its private key. The owner uses an approved editor on the console to append **one** standalone new line containing the verified authorized public key. Preserve all prior lines, comments, options, newlines, permissions and ownership; do not replace the file or join the new line onto an unterminated existing line. The lab should be prepared with a newline-terminated baseline, otherwise stop for administrator review. No other changes are permitted. Independently inspect a private diff with the baseline and verify exactly the intended added line. A diff may include identifying public keys; do not share it. If the change is not exactly correct, stop and recover from the console after checking for concurrent changes.

Optional method awareness: `ssh-copy-id` can deploy a specified `.pub` file through an existing verified login. Use only after reviewing the installed utility's identity selection, config support and behavior, with explicit `-i` and a verified strict bootstrap profile. The console-mediated method above is the selected reproducible workflow; it avoids depending on distribution-specific `ssh-copy-id` probing or implicit selection of agent keys. Do not run both methods or use `-f` to force duplicates. Do not change `sshd_config` or restart the daemon merely to apply an ordinary `authorized_keys` edit.

## 11. Guided activity F — dedicated agent, fresh login and remote exit status

**Goal:** prove the new authorized key works in a fresh connection, with fallback excluded. An agent stores unlocked credentials and performs signing; it does not authorize them on servers. Agent forwarding is not necessary for ordinary use and is disabled in this profile. Use a temporary dedicated agent with a child Bash shell. The agent command's lifetime is tied to the child command; each key has a bounded lifetime. Keep the outer shell and recovery console available. Do not use your normal login agent or unload its identities.

```bash
# CLIENT, original workspace terminal
ssh-agent -t 900 bash --noprofile --norc
```

All following agent operations until section 14's `exit` run inside that dedicated child shell. Confirm inherited `LAB_DIR`, `LAB_USER` and other variables, the agent's socket is its own, and no unrelated identity is loaded. An empty fresh agent may report no identities with a nonzero status; that is different from not being able to contact it. If the agent is unavailable, the instructor may supervise a separate interactive file-key proof with `IdentityAgent none`, but the agent and noninteractive negative-test gate remain pending. Do not substitute a password or remove the key's passphrase.

```bash
# Dedicated agent shell; inspect list locally only
ssh-add -l
ssh-add -t 900 "$LAB_DIR/keys/lab_ed25519"
add_ok_rc=$?
ssh-add -t 900 "$LAB_DIR/keys/lab_denied_ed25519"
add_denied_rc=$?
printf 'add_authorized_exit=%s add_denied_exit=%s\n' "$add_ok_rc" "$add_denied_rc"
ssh-add -l -E sha256
```

The key-add prompts must be local passphrase prompts. Require both load statuses 0 and exactly the two expected fingerprints. If supported, verify each agent key can sign for its corresponding public key without contacting the server. This proves local signing ability, not remote authorization. If a key expires, stop the current test; reload only the relevant lab key with the same bounded lifetime and re-review the attempt budget before restarting a scenario.

```bash
ssh-add -T "$LAB_DIR/keys/lab_ed25519.pub" "$LAB_DIR/keys/lab_denied_ed25519.pub"
agent_test_rc=$?
printf 'agent_signing_test_exit=%s\n' "$agent_test_rc"
```

`ssh-add -T` is version-dependent; if unavailable, record that local signing check pending and require the later verbose diagnostic to show the intended identity offered. Inspect effective configuration for the actual invocation. Command-line `IdentityAgent` overrides the file's `none`, while `IdentitiesOnly yes` and the alias's one explicit key select the correct identity from the dedicated agent. `BatchMode yes` disallows interactive password/passphrase/host confirmation; because the protected key was unlocked in the agent first, success is possible without a prompt. Never interpret an encrypted-key unlock failure under BatchMode as server rejection.

```bash
ssh -F "$LAB_DIR/lab-ssh.conf" -o IdentityAgent="$SSH_AUTH_SOCK" \
    -o BatchMode=yes -G lab-server |
    grep -E '^(identityagent|identityfile|identitiesonly|batchmode|stricthostkeychecking|controlmaster|controlpath|preferredauthentications|forwardagent) '
printf 'actual_profile_parse_exit=%s\n' "${PIPESTATUS[0]}"
```

Use a small fixed command, no untrusted shell interpolation. The private logs are fresh paths; `-E` appends, so do not reuse an existing log. The private captures may contain identifying metadata; inspect only in this workspace. Do not publish raw output. `-T` disables pseudo-terminal allocation for commands; it does not disable local cryptographic verification. `-n` makes standard input unavailable to the remote command. The new login must be a separate connection, not a multiplexed session or the preserved shell.

```bash
# CLIENT agent shell, fresh log path only
if [[ ! -e "$LAB_DIR/positive.debug" && ! -L "$LAB_DIR/positive.debug" ]]; then
    remote_user=$(timeout -k 2s 15s ssh -F "$LAB_DIR/lab-ssh.conf" \
        -o IdentityAgent="$SSH_AUTH_SOCK" -o BatchMode=yes -n -T -vv \
        -E "$LAB_DIR/positive.debug" lab-server 'id -un')
    login_rc=$?
    printf 'new_login_exit=%s\n' "$login_rc"
    if [[ $login_rc -eq 0 && $remote_user == "$LAB_USER" ]]; then
        printf 'Expected remote account verified\n'
    else
        printf 'Stop: account or status mismatch\n' >&2
    fi
fi
```

Require `login_rc=0`, exact expected user, and private debug evidence that the expected key was offered and authentication completed using public key. Review server-side account and accepted fingerprint evidence when permitted. Unexpected shell startup banners can make exact output comparison fail; investigate through the instructor instead of suppressing security notices. A single successful login establishes observed authentication and command execution, not full authorization or future availability.

Now demonstrate fixed remote command quoting. The single-quoted argument is passed to SSH as a command string; the remote shell interprets the inner double quotes and expands `$HOME` on the remote machine, not on the local shell. SSH generally joins supplied command arguments into a string for the remote shell, so local quoting is not a universal remote escaping mechanism. Never interpolate untrusted names, paths or user-provided commands. The expected marker and deliberately selected remote exit status are independent evidence. The output below contains no home path or real identifiers.

```bash
marker=$(timeout -k 2s 15s ssh -F "$LAB_DIR/lab-ssh.conf" \
    -o IdentityAgent="$SSH_AUTH_SOCK" -o BatchMode=yes -n -T \
    lab-server 'test -d "$HOME" || exit 8; printf "%s\n" lab04-remote-ok; exit 7')
remote_rc=$?
printf 'remote_command_exit=%s\n' "$remote_rc"
if [[ $remote_rc -eq 7 && $marker == lab04-remote-ok ]]; then
    printf 'Expected remote marker and exit status verified\n'
else
    printf 'Unexpected outcome; stop and investigate\n' >&2
fi
```

SSH normally returns the remote command's exit status, or 255 for a client-side error. A remote program can itself return 255; status alone cannot classify all failures. GNU timeout may return 124 or another wrapper-specific status, so also check the execution context. In this lab the fixed marker and 7 establish the intended remote action; 8 indicates the remote home directory check failed, and 0 is not the expected outcome for this command.

## 12. Guided activity G — unauthorized key and changed-host-pin scenarios

**Goal:** demonstrate that authentication and host verification are independent. Do not perform repeated attempts. Confirm administrator approval, existing access, key expiry budget and expected baseline first. The same verified host and account are used; only the identity differs for the unauthorized-key test. `lab-negative` selects the distinct, locally unlocked key which has not been installed. Inspect `ssh -G` for this actual invocation as in section 11; require one identity, strict host checks, no connection sharing and no fallback. If the client cannot offer the intended key, the test is inconclusive.

```bash
# CLIENT agent shell: one authorized negative authentication attempt
if [[ ! -e "$LAB_DIR/denied.debug" && ! -L "$LAB_DIR/denied.debug" ]]; then
    timeout -k 2s 15s ssh -F "$LAB_DIR/lab-ssh.conf" \
        -o IdentityAgent="$SSH_AUTH_SOCK" -o BatchMode=yes -n -T -vv \
        -E "$LAB_DIR/denied.debug" lab-negative 'id -un'
    denied_rc=$?
    printf 'unauthorized_key_exit=%s\n' "$denied_rc"
fi
```

Expected: 255 with successful host verification, evidence that the intended unauthorized public key was offered, and authentication rejection rather than timeout, routing failure, agent error, unsupported algorithm or host mismatch. Compare the key fingerprint with the intended negative key. If the command succeeds, stop and escalate: a wrong identity may have been selected, another key source may authorize it, or another access mechanism may have intervened. Do not try more users or passwords. Record this as an unexpected security outcome, not a passed lab.

For the host-verification scenario, deliberately construct a separate incorrect pin for the same endpoint from the locally generated denied Ed25519 **public** key. This is a controlled client-side simulation of a changed host key; no actual server host key is rotated, and the correct known-hosts file is not edited. A separate trusted-file baseline digest and checksum verification after the test check that the real pin bytes are unchanged. The wrong pin is not a new trusted identity for actual work. The instructor must confirm the negative file is only used for the single rejected connection. Never use the wrong pin for normal access.

```bash
# CLIENT agent shell, after confirmed correct host pin and HOST_LOOKUP
# Keep the wrong pin and baseline digest in fresh private files.
(
    umask 077
    set -o noclobber
    sha256sum -- "$LAB_DIR/known_hosts" > "$LAB_DIR/known-hosts.before.sha256" &&
    read -r key_type key_blob key_comment < "$LAB_DIR/keys/lab_denied_ed25519.pub" &&
    [[ $key_type == ssh-ed25519 && -n $key_blob ]] &&
    printf '%s %s %s\n' "$HOST_LOOKUP" "$key_type" "$key_blob" > "$LAB_DIR/wrong_known_hosts"
)
wrong_pin_setup_rc=$?
printf 'wrong_pin_setup_exit=%s\n' "$wrong_pin_setup_rc"
```

Require setup exit 0. Privately confirm the wrong pin's fingerprint differs from the verified server fingerprint. Confirm the global lab trust file is still empty and `ssh -G` with the override selects only the incorrect user pin file and the approved empty lab global file. `StrictHostKeyChecking yes`, `UpdateHostKeys no` and the pinned host algorithm must still apply. The deliberately wrong pin is isolated; no production trust source is overridden. Do not remove the genuine pin or accept the warning.

```bash
# CLIENT agent shell, one controlled mismatch only
if [[ ! -e "$LAB_DIR/host-mismatch.debug" && ! -L "$LAB_DIR/host-mismatch.debug" ]]; then
    timeout -k 2s 15s ssh -F "$LAB_DIR/lab-ssh.conf" \
        -o UserKnownHostsFile="$LAB_DIR/wrong_known_hosts" \
        -o IdentityAgent="$SSH_AUTH_SOCK" -o BatchMode=yes -n -T -vv \
        -E "$LAB_DIR/host-mismatch.debug" lab-server 'id -un'
    mismatch_rc=$?
    printf 'wrong_host_pin_exit=%s\n' "$mismatch_rc"
fi
sha256sum -c -- "$LAB_DIR/known-hosts.before.sha256"
real_pin_rc=$?
printf 'real_pin_integrity_exit=%s\n' "$real_pin_rc"
```

Expected: 255 due specifically to host-key mismatch; no user authentication or remote command is reached. Verify the log distinguishes host verification from public-key denial; do not infer stage from exit status alone. Correct trust file checksum must pass. If there is an unexpected successful connection, stop and review effective trust settings. An actual unexpected server host-key change requires a separate out-of-band identity verification and administrator investigation; never automatically run `ssh-keygen -R`, discard a pin, or bypass verification. The wrong-pin test is not evidence of a real host rotation or man-in-the-middle attack.

## 13. Guided activity H — verbose diagnostics and scoped server evidence

**Goal:** distinguish transport, trust, user authentication and command execution. Review private debug records for the three experiments. OpenSSH message wording varies by release, locale and policy. Read the surrounding context and chronology. These example categories are conceptual, not a recorded live trace:

| Observation category | What to inspect | What remains uncertain |
|---|---|---|
| Connection refused or timeout | Approved address/port, route, listener, deadlines | Firewall cause is not established |
| Server host key fingerprint | Negotiated key and independent pin | User authorization not yet established |
| Host verification failure | Expected versus presented host identity | Cause of mismatch requires independent investigation |
| Offering public key | Exact identity fingerprint and agent state | Offering is not acceptance |
| Server accepts key / authenticated using publickey | Actual completion and expected user | Other server policy or command restrictions may still apply |
| Permission denied (publickey) | Key offered, user, effective server authorization | Reason may involve permissions, account restrictions or algorithm policy |
| Exit status 7 with expected marker | Fixed remote command result | Not a transport failure |

For local inspection only, select the relevant lines, not a full verbose log. These patterns are hints, not a parser that establishes authentication automatically. The filtered lines can still contain paths, users and fingerprints: never share them without manual sanitization. Missing lines are not proof the event did not occur. Check the actual log path is owned and non-symlink before reading.

```bash
# CLIENT agent shell; review bounded private snippets only
for name in positive.debug denied.debug host-mismatch.debug; do
    if [[ -f "$LAB_DIR/$name" && ! -L "$LAB_DIR/$name" ]]; then
        printf '\nDiagnostic phase: %s\n' "$name"
        grep -Ei 'server host key|offering public key|server accepts key|authenticated to|permission denied|host key verification failed|remote host identification has changed|exit status|connection refused|connection timed out' "$LAB_DIR/$name" | head -n 30
    fi
done
```

On both VMs record UTC timestamps around the tests. UTC formatting is not clock synchronization. Ask the authorized server owner to obtain only the relevant authentication records within a bounded time window. On a systemd server use the actual unit (e.g., `ssh.service` or `sshd.service` only if verified); some socket-activated/child-unit arrangements need different administrator-reviewed filters. Journal access may be restricted, and logging level may not record rejected fingerprints. Do not grant additional privilege, change logging policy, or collect the whole journal just to satisfy this activity. On a non-systemd system ask the owner for an equivalent restricted excerpt, not a full authentication log.

```bash
# SERVER, permitted owner/admin console, not the client
# Set these from the recorded window and actual service inventory.
read -r -p 'Verified SSH service unit: ' SSH_UNIT
read -r -p 'Window start (YYYY-MM-DD HH:MM:SS UTC): ' LOG_START
read -r -p 'Window end (YYYY-MM-DD HH:MM:SS UTC): ' LOG_END
timeout -k 2s 5s journalctl --unit "$SSH_UNIT" --since "$LOG_START" \
    --until "$LOG_END" --utc --no-pager -n 30 -o short-iso
log_rc=$?
printf 'scoped_log_exit=%s\n' "$log_rc"
```

Use a narrow known window (proposed at most five minutes per reviewed phase); record counts and limitations. Count limits do not imply byte limits. Review only locally and do not redirect a large or confidential log into a bundle. If the unit, time or access is not verified, do not run the command. Compare accepted/rejected events with the client's approximate time, approved account label, source label and intended fingerprint; distinguish possible correlation from proof. The mismatch test may leave only a pre-authentication close or no corresponding available log. A missing record or restricted logging is not evidence of a successful or failed authentication. Report log access pending if unavailable.

## 14. Guided activity I — revoke the temporary authorization and verify continuity

**Goal:** remove exactly the new lab public key, while preserving the existing legitimate credential. Before changing anything, verify the console, backup and preserved session are still available; if not, stop. In a separate client terminal establish a **fresh** strict baseline login with the original credential and exact expected account. Do not reuse the new key agent for the baseline; the baseline profile has `IdentityAgent none`. Record status and user. This must succeed before removal.

```bash
# CLIENT, separate ordinary terminal, correct LAB_DIR and LAB_USER
timeout --foreground -k 2s 60s ssh -F "$LAB_DIR/lab-ssh.conf" -T lab-baseline 'id -un'
pre_revoke_baseline_rc=$?
printf 'pre_revoke_baseline_exit=%s\n' "$pre_revoke_baseline_rc"
```

On the server console the account owner independently checks the fingerprint and exact added line against the backup and approved public file. Remove only that one line using the approved editor; no blanket deletion, pattern matching on comment alone, replacement of unrelated lines or broad removal of authorization. If any other edits occurred, stop and escalate rather than restore an older file over new legitimate access. After the edit confirm exact baseline bytes, ownership, mode and relevant ACLs are restored. The administrator decides how to handle any differences. For the admitted no-concurrent-change lab, compare with the backup.

```bash
# SERVER, after the one precisely reviewed line removal
cmp -s -- "$AUTH_FILE" "$LAB_DIR/authorized_keys.before"
restored_bytes_rc=$?
printf 'authorization_baseline_compare_exit=%s\n' "$restored_bytes_rc"
stat -c 'owner_uid=%u mode=%a type=%F' "$AUTH_FILE"
```

Require byte comparison status 0 and the original reviewed metadata. That establishes file restoration, not yet the server's authorization behavior. Close any test-key interactive session (the guided commands were noninteractive). Leave the bootstrap session and console available. Use the dedicated agent shell where the revoked key is still unlocked. If it expired or cannot sign, the rejection test is inconclusive. Perform one new strict key-only connection with the same previously accepted key; do not use a different key or disable the agent. Use a fresh private debug path.

```bash
# CLIENT, still in the dedicated agent shell
if [[ ! -e "$LAB_DIR/revoked.debug" && ! -L "$LAB_DIR/revoked.debug" ]]; then
    timeout -k 2s 15s ssh -F "$LAB_DIR/lab-ssh.conf" \
        -o IdentityAgent="$SSH_AUTH_SOCK" -o BatchMode=yes -n -T -vv \
        -E "$LAB_DIR/revoked.debug" lab-server 'id -un'
    revoked_rc=$?
    printf 'revoked_key_exit=%s\n' "$revoked_rc"
fi
```

Expected: the exact previously accepted key is offered and now rejected at user authentication, not at host verification or connection. Confirm with private debug and scoped server evidence when available. If it still succeeds, stop and investigate other authorization sources, connection sharing, alternate identities and actual server policy. Deleting an authorization does not invalidate an already-authenticated session; the goal is rejection of new connections. Do not delete private key material before testing revocation. If this were a suspected compromise, involve incident response and authorized session/credential containment, not merely routine deletion; see lesson 36.

Finally recheck the baseline login independently in the separate client terminal, after revocation. Require the expected account and exit 0. Verify the real host pin still matches the console fingerprint. No server setting changes are needed. If baseline fails, maintain the console and existing session, stop and recover using the approved backup only after reviewing whether changes occurred; validate fresh access before claiming recovery.

```bash
# CLIENT, separate ordinary terminal, correct LAB_DIR and LAB_USER
timeout --foreground -k 2s 60s ssh -F "$LAB_DIR/lab-ssh.conf" -T lab-baseline 'id -un'
post_revoke_baseline_rc=$?
printf 'post_revoke_baseline_exit=%s\n' "$post_revoke_baseline_rc"
```

After the tests, in the dedicated agent shell unload only the two lab keys and inspect the agent list, then exit the child shell. `ssh-add -d` removes specified identities from that local agent; it does not revoke server-side authorization. Do not use `ssh-add -D` on a shared agent. Confirm the child-owned agent and its socket disappear when the command exits; verify through the parent's process/socket observations without touching unrelated agents. If the agent process remains, consult the instructor and terminate only that verified owned instance; do not kill other agents.

```bash
# CLIENT, dedicated agent child shell only
ssh-add -d "$LAB_DIR/keys/lab_ed25519.pub" "$LAB_DIR/keys/lab_denied_ed25519.pub"
agent_remove_rc=$?
printf 'agent_remove_exit=%s\n' "$agent_remove_rc"
ssh-add -l
exit
```

The `exit` here exits only the dedicated agent child Bash shell. Record identity removal/expiry, agent termination, both live rejection/acceptance tests and baseline restoration. If the overall lab takes longer than the key or preserved-session lifetime, pause before further changes, re-establish the authorized baseline session and refresh only the approved agent keys; count each additional connection against the scenario budget. Never claim revocation complete if one of these gates is missing.

## 15. Guided fallback and diagnostic reasoning

If the VM pair or SSH utilities are unavailable, complete the conceptual pathway. No network contact, key generation or credential edit is required. Label all supplied observations `simulated`, and keep every live SSH gate pending. You may still perform safe local shell workspace, file-mode and checksum exercises under an ordinary user account. Do not substitute a public server, install a daemon in a shared environment, or bypass sandbox restrictions.

The following worked scenario is entirely hypothetical. An instructor's private console record identifies host fingerprint H1; the client shows H1 and later pins it. The client selects user key U1, and the debug summary reports that U1 was offered and public-key authentication completed. A fixed command prints `lab04-remote-ok` and exits 7. Another run selects U2, host check passes, U2 is offered and authentication is rejected. A third run presents host fingerprint H2 against pin H1 and never reaches user authentication. H1/H2/U1/U2 are labels, not actual SSH key material or usable fingerprints.

Reasoning: first verify the server identity, then user authentication, then remote result. The first run supports successful authentication and the intended nonzero command result. The second suggests rejection of the distinct user credential, provided the key really was offered and no alternate mechanism succeeded. The third is a host trust failure; do not try other user keys. All of this is an interpretation of supplied observations, not execution evidence.

| Symptom | Minimal next evidence | Stop condition |
|---|---|---|
| TCP connection refused | Approved route and server listener | No listener or wrong target; do not start or change services without approval |
| Host key changed | Independent console fingerprint and actual endpoint | Unexplained mismatch; do not connect |
| Wrong user or key suspected | Effective alias, account, identity and agent state | Unapproved account or unexpected identity |
| Correct key offered but rejected | Approved authorization path, owner/mode, account policy, scoped log | Need for unauthorized policy change |
| Exit status 7 and expected marker | Compare fixed command contract | No corrective network change needed merely because status nonzero |
| Revoked key still works | Fresh connection proof, other authorization sources | Stop and escalate; do not delete more keys blindly |

For the offline fallback, practice the evidence-file lifecycle using only invented labels, not real key files. Run this only in a fresh ordinary-user workspace. The two records below are not `authorized_keys` syntax and must never be installed as such. The exercise checks preservation and exact comparisons, not SSH authorization.

```bash
# Offline fallback: new private LAB_DIR, no SSH required
(
    umask 077
    set -o noclobber
    printf 'baseline-label\n' > "$LAB_DIR/offline-baseline.txt" &&
    printf 'baseline-label\ntest-label\n' > "$LAB_DIR/offline-during.txt" &&
    printf 'baseline-label\n' > "$LAB_DIR/offline-restored.txt"
)
fixture_rc=$?
printf 'offline_fixture_creation_exit=%s\n' "$fixture_rc"
cmp -s -- "$LAB_DIR/offline-baseline.txt" "$LAB_DIR/offline-restored.txt"
compare_rc=$?
printf 'offline_restore_compare_exit=%s\n' "$compare_rc"
cmp -s -- "$LAB_DIR/offline-baseline.txt" "$LAB_DIR/offline-during.txt"
difference_rc=$?
printf 'offline_changed_compare_exit=%s\n' "$difference_rc"
```

Expected: creation 0, restored comparison 0, changed comparison 1. A `cmp` status greater than 1 indicates a comparison error rather than merely different bytes. This offline analogy does not validate any actual `authorized_keys` content, cryptographic key, agent or remote login. Add a note describing why the acceptance gate remains pending.

## 16. Independent activities (no complete solutions provided)

Complete these after the guided path. Predict the expected evidence before selecting commands. An instructor should supply a fresh approved variant or synthetic records for diagnosis. Do not repeat the exact negative tests outside the session attempt budget. Keep credential material private.

1. **Independent topology and account check.** Given a new instructor-approved isolated endpoint, identify the correct route, listener, account, port and recovery path. Produce an annotated topology and admission decision. No scan or mutation is permitted.
2. **Host identity decision.** Given two simulated prompts with distinct fingerprint labels and a console record, decide whether to proceed or stop, explain why, and document the out-of-band verification plan without deleting a pin.
3. **Protected key and agent inspection.** In a fresh admitted workspace, describe and demonstrate how to check private key ownership/modes and compare agent fingerprints with the intended public files. Explain what the checks do not prove. Do not reuse real credentials.
4. **Effective profile diagnosis.** Given an instructor-provided profile with an unintended identity or multiplexing configuration, identify which effective settings are unsafe for a fresh-login test. Propose a corrected isolated profile, not a global edit.
5. **Wrong user / missing key / refused connection.** Given three simulated client records and an approved target, classify each layer, state one discriminating next observation, and define when to stop. No live wrong-user probes are required.
6. **Remote command reasoning.** Given a fixed command with local and remote expansion and a nonzero result, predict the location of expansion and the evidence necessary to distinguish remote status from connection failure. Use only the instructor-approved fixed command if executing.
7. **Revocation review.** Given a simulated authorization diff containing one intended line and one unrelated modification, design a safe decision and recovery plan. Explain why restoring the entire previous file may be unsafe. Do not edit a real account for this independent scenario.
8. **Evidence and independent verification.** Build a sanitized record for an instructor-provided case. Show separate expected/actual statuses, host-pin result, identity selection, authentication stage, command result, scope limits, recovery status and evidence digest. Have a reviewer repeat a safe positive or negative test with its own authorized fixture if available.

Assessment independence: do not copy the guided answer or present invented outputs as actual. A learner must explain their own decision and defend the selected evidence. The instructor may use held-back variants; this file does not supply their solutions.

## 17. Deliverable and independent verification

Prepare `ssh-verification-evidence.md` in the client workspace as the proposed lab report. Include a sanitized topology with labels rather than real network identifiers; UTC time, OS and OpenSSH versions, authorization and environment tier; expected versus actual status for each test; independent console fingerprint match result (use label H1 rather than publishing a real fingerprint); private key ownership/mode and passphrase-use confirmation (never the passphrase); authorization backup/restoration results; identity labels and proof of fresh connection; scoped log summary; and cleanup/recovery status. Record any missing tools, unavailable log access, unknown results and pending gates. Do not bundle the raw config, host pin files, full debug output, journal records, private/public key blobs, agent socket paths or authorization backup. A public key is not a secret but is identifying and unnecessary for this shared report.

Suggested evidence table (fill with real observations, or explicitly label simulated):

| Scenario | Evidence kind | Expected | Actual / status | Stage / interpretation | Limit or next check |
|---|---|---|---|---|---|
| Baseline host trust | actual / simulated / pending | H1 match | | | |
| New key authorization | actual / simulated / pending | U1 accepted, correct user | | | |
| Fixed remote command | actual / simulated / pending | marker + status 7 | | | |
| Unauthorized key | actual / simulated / pending | U2 offered, rejected | | | |
| Incorrect host pin | actual / simulated / pending | strict mismatch rejection | | | |
| Revocation | actual / simulated / pending | U1 offered, rejected | | | |
| Baseline restoration | actual / simulated / pending | exact file + fresh access | | | |
| Cleanup | actual / simulated / pending | only own resources removed | | | |

Verify a completed sanitized report with an independent digest. This checks byte integrity, not truth of conclusions, confidentiality or authorship. Do not overwrite an existing manifest; if a report is intentionally revised, use a fresh versioned workspace and a new manifest. The verifier must use the expected filename and a trusted manifest, not arbitrary untrusted manifest paths. Do not add keys or raw logs to it.

```bash
# CLIENT workspace, after manually reviewing the report and excluding secrets
if [[ -f "$LAB_DIR/ssh-verification-evidence.md" && ! -L "$LAB_DIR/ssh-verification-evidence.md" ]]; then
    (
        cd "$LAB_DIR" || exit 1
        umask 077
        set -o noclobber
        sha256sum -- ssh-verification-evidence.md > ssh-verification-evidence.sha256
    )
    manifest_rc=$?
    printf 'manifest_creation_exit=%s\n' "$manifest_rc"
else
    printf 'Stop: expected regular sanitized report\n' >&2
fi
```

```bash
# Independent local verification in the same approved workspace
# First inspect privately: manifest must contain exactly the one expected relative report filename.
(
    cd "$LAB_DIR" || exit 1
    sha256sum -c -- ssh-verification-evidence.sha256
)
manifest_verify_rc=$?
printf 'manifest_verify_exit=%s\n' "$manifest_verify_rc"
```

For a live review, the reviewer independently verifies the host fingerprint from the console, the selected identity and non-reused session, and checks the actual positive/negative evidence rather than trusting report statements alone. Do not re-authorize the revoked key just to repeat this after cleanup; use a separately admitted fresh fixture. Keep the sanitized report and its manifest in the workspace for downstream learning. The learner's report is an artifact to assess, not supplied as a completed answer.

## 18. Cleanup, rollback and platform compatibility

Only after the test authorization has been removed, the new rejection verified, and fresh baseline access established, complete cleanup. Review the exact owned paths one at a time. Stop any test-key sessions that were actually opened; close the preserved baseline shell using `exit` once no longer needed. Do not close the independent recovery console before access continuity is verified. The pre-existing daemon, baseline key, account, other sessions, global SSH config and network settings must remain unchanged. If recovery is incomplete, preserve the private backup and console access and escalate; do not remove evidence or credentials necessary for restoration.

On the server, after successful restoration and an approved retention decision, remove only the temporary `incoming-lab04.pub` and `authorized_keys.before` from the verified server workspace. The account owner should confirm these paths are the exact files created by this lab; no broad deletion. If an unexpected change occurred, retain the backup securely until resolved. On the client, after stopping the dedicated agent and revocation verification, remove the two temporary key pairs and wrong pin, and remove private diagnostics and the lab profile if no longer required. The valid baseline credential is not owned by this exercise and must never be deleted. Deletion of files is not a promise of forensic erasure, especially on snapshots, SSDs and copy-on-write filesystems; follow the administrator's disposal policy. No secrets are placed in the sanitized report.

Example cleanup for the known lab-owned disposable key files only. Run after ownership, recovery, agent termination, path checks and retention decision; each path must be confirmed. Do not use wildcard removal or recursive deletion of `.ssh` or the lab workspace.

```bash
# CLIENT, after successful revocation/continuity and agent exit
rm -i -- "$LAB_DIR/keys/lab_ed25519" "$LAB_DIR/keys/lab_ed25519.pub" \
    "$LAB_DIR/keys/lab_denied_ed25519" "$LAB_DIR/keys/lab_denied_ed25519.pub"
rm -i -- "$LAB_DIR/wrong_known_hosts"
```

```bash
# SERVER, after verified restoration and explicit retention approval
rm -i -- "$LAB_DIR/incoming-lab04.pub" "$LAB_DIR/authorized_keys.before"
```

Review remaining lab-owned private files individually. Remove `positive.debug`, `denied.debug`, `host-mismatch.debug`, `revoked.debug`, the temporary digest of the correct pin, `known_hosts`, `global_known_hosts` and `lab-ssh.conf` only if no longer required, after checking that they are the exact test files. Preserve the sanitized report and manifest. If downstream labs need a verified SSH profile, create or retain a separate approved baseline-only profile with the independently verified host pin and the existing approved lab credential; do not retain the revoked identity as an active profile. This lab's no-forwarding profile cannot be used unchanged for Lab 06. Re-establish the trust/admission checks at the start of each downstream lab. No other system files or keys should be removed. On both consoles verify private workspace contents, original account access, original listener, baseline file metadata and absence of the temporary agent/session resources. Record any remaining artifacts and why retained.

Portability: OpenSSH client and daemon versions, distribution unit names, socket activation, crypto policy, key-source configuration, filesystem permissions/ACLs, available authentication mechanisms and agent options vary. `ssh -G` and installed documentation should guide adaptation. An OpenBSD upstream manual may describe options newer than an installed Linux package. WSL and container networking/permissions can differ; do not use them as a substitute unless the instructor has explicitly verified isolation and recovery. In the absence of proper VMs, use the fallback and mark live gates pending. No requirement to purchase cloud resources, use a GPU, weaken a security control or share credentials.

## 19. Acceptance criteria and mastery gate

| Gate | Required evidence |
|---|---|
| G1 — Admission | Authorized isolated two-VM topology, exact endpoint/account, tested console recovery and baseline plan |
| G2 — Transport inventory | Actual route/source, listener/port and permitted TCP or equivalent SSH transport observation |
| G3 — Host identity | Independent console fingerprint match before acceptance, verified private pin, strict subsequent checks |
| G4 — Key protection | Distinct lab keys, interactive nonempty passphrase handling, correct private ownership and mode |
| G5 — Authorization | Verified public-key-only installation of exactly one line, original baseline backup and no unrelated changes |
| G6 — Agent and client configuration | Dedicated agent, intended fingerprints, effective alias and one identity; no fallback or connection reuse |
| G7 — Fresh authentication and remote command | Actual correct account, intended key accepted, fixed marker and remote status 7 |
| G8 — Negative authentication and host verification | Actual distinct key offered/rejected, isolated wrong-pin rejection, correct pin preserved |
| G9 — Diagnostics | Scoped verbose interpretation, server-log correlation where permitted or explicit pending evidence, independent layer reasoning |
| G10 — Revocation and continuity | Exact baseline restoration, new rejected test-key login, fresh accepted bootstrap login, documented recovery |
| G11 — Evidence and cleanup | Sanitized report, independent checksum, no credential leakage, verified removal of lab-only resources and agent |

Safety is mandatory: any unapproved access, host-check bypass, leaked key/passphrase, unreviewed authorization edit, unresolved lockout, or false claim of execution invalidates acceptance. A conceptual-only completion is valuable preparation but is **not** a live lab pass. Mark the gate(s) pending when tools, permissions, actual VM tests or log evidence are missing. An independent reviewer repeats a representative approved test with a fresh fixture and verifies the learner can defend the trust and identity choices without merely following the guided commands. If a test fails unexpectedly, correct the cause through the authorized owner and repeat only within the admitted attempt budget. No learner mastery claim is made until the corresponding evidence is evaluated.

## 20. Downstream handoff

Next: [Lab 05 — SCP, SFTP, and Rsync Transfer with Checksum Verification](05-scp-sftp-and-rsync-transfer-with-checksum-verification.md). Reuse the independently verified host and baseline credential workflow before transferring a synthetic dataset. Later, [Lab 06 — SSH Tunnel to Private Local Demo Service](06-ssh-tunnel-to-private-local-demo-service.md) needs a separately approved forwarding profile and private listener, and [Lab 07 — Remote Session Reconnection and Job Recovery](07-remote-session-reconnection-and-job-recovery.md) needs a fresh verified connection. Do not carry revoked keys or unverified pins forward. The sanitized evidence report and pending-gate record are the reusable artifacts, not the disposable credentials.
