# SSH connectivity, authentication and verbose debugging

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**File:** `27-ssh-connectivity-authentication-and-verbose-debugging.md`  
**Suggested study:** 2–4 active hours plus the authorized VM practical. Completion depends on evidence, not the clock.

## 1. Purpose, prerequisites and outcomes

An SSH connection can fail even when both computers are functioning. The client might have the wrong destination, the route may not reach the server, the daemon may be unavailable, cryptographic negotiation may fail, the server identity may be unexpected, the correct private key may not be available, the account may be denied access, or the requested command may fail after a successful login. These failures require different tests. The purpose of this lesson is to learn to distinguish them before changing anything.

Reuse SC01 name resolution and routing, SC02 socket and TCP connectivity inspection, and Lessons 17–21 in their original order. You must understand host fingerprints, key pairs and agents, effective SSH configuration, authorized-key installation and remote shell behavior. Reuse Module 01 command statuses, Module 02 permissions, service inspection and logs, and Module 03 filtering and redaction. Do not repeat the preceding key-provisioning procedure merely because a connection fails. Verify whether the existing key and authorization are correct first. If prerequisite evidence is missing, revisit only that skill. A conceptual exercise is not proof of live SSH readiness.

After this lesson you should be able to:

- Locate the last independently evidenced stage of an SSH connection and the next unknown stage.
- Inspect the effective client configuration before testing the intended endpoint; distinguish alias, hostname, address, port and user.
- Explain connection refusal, timeout, negotiation failure, unexpected host identity, authentication failure, policy denial and command failure.
- Inspect bounded verbose output, correlate a client event with authorized server-side evidence and identify contradictory or incomplete observations.
- Diagnose identity selection, agent availability, password versus keyboard-interactive authentication, account policy, ownership and permission problems without weakening protections.
- Propose one approved, reversible remediation and verify the result through a fresh connection and expected command output.
- Produce the four-row diagnostic table required by the roadmap and preserve sanitized, reproducible evidence.

**Scope:** explicitly authorized private Linux VMs, ordinary test users, a previously verified server identity and dedicated lab identities. No production accounts, real credentials, public destinations, address-range scans, password guessing, trust bypass, algorithm downgrades, global service changes or uncontrolled log collection. The local alternative uses owned loopback sockets and authored teaching excerpts; it does not run an SSH server. This final SC04 lesson prepares Lab 04 and SC05 transfers. Firewall configuration, remote-session recovery and broader service diagnostics belong to later lessons.

## 2. Mental model: isolate the failing layer

A diagnostic statement should say what has been established and what remains unproved. Do not confuse a symptom with a cause. For example, a TCP refusal supports a finding that a connection was rejected at that endpoint at that moment. It does not prove that the OpenSSH package is missing. A firewall can reject connections, a daemon can be stopped or listening on another address, or the client can be contacting a different machine.

```text
CLIENT                                             SERVER
reviewed alias / user / identity / route
   | resolve intended name (if required)
   | select route and source address
   +------------- TCP connection ------------------> listening endpoint
   |<------------ identification ----------------->|
   |<------------ algorithm / key exchange -------->|
   | verify server signature AND expected host key  |
   | STOP on unexpected identity                    |
   |<============ protected SSH transport =========>|
   | submit approved authentication proof           | evaluate key / password / policy
   |<------------ authentication result ------------|
   | request session / exec / subsystem             | evaluate channel restrictions
   |<------------ request result -------------------|
   |<------------ stdout, stderr, exit status -------|
   | independently verify intended result          |
```

The roadmap's diagnostic order is DNS/route → TCP → host identity → transport negotiation → authentication → authorization → command/session. This is a troubleshooting decomposition, not a literal wire-message sequence. Algorithm negotiation and cryptographic key exchange precede or encompass server host authentication: the client verifies the exchange signature and decides whether the host key represents the intended server before trusting the protected transport. Several account-access and authorization checks also occur during authentication; authorization is not solely a final separate protocol phase. This distinction prevents a learner from expecting every implementation to emit messages in one rigid sequence.

| Stage | Supporting observation | Still not established |
|---|---|---|
| Configuration | Reviewed `ssh -G` fields match inventory | Actual reachability |
| Name resolution | Application resolver returns intended address | Route, server identity |
| Route | Kernel selects expected interface and next hop | Packets delivered |
| TCP | Single authorized port accepts connection | SSH protocol or identity |
| Negotiation | Compatible protocol and algorithms selected | Expected server identity or user authorization |
| Host identity | Cryptographic proof and independently trusted host binding | Correct user authentication |
| Authentication | Intended method and identity accepted | Every requested channel or command permitted |
| Channel authorization | Requested session or exec accepted | Desired task completed |
| Command result | Expected status and independently checked output | Unrelated operations or future availability |

A connection-sharing socket can cause a new `ssh` command to reuse an earlier transport. In such a case a successful command is not evidence that a fresh TCP connection, host check or key authentication took place. Disable sharing in the verification-only lab configuration. A bastion adds separate stages for the intermediary and the target; inspect both identities and both accounts. The live exercises here use a direct private route so that the evidence is unambiguous. Do not turn off a required organizational jump host or bypass an approved path just to run a test.

## 3. Admission, tool selection and evidence boundaries

### Activity 1 — inventory and predict

Use a client VM and an authorized disposable server VM on a private isolated virtual switch. The administrator has already provisioned an ordinary test account and a running SSH service. Inventory the actual IP family, exact private address, port, expected account, independently verified host-key fingerprint, expected authentication-key fingerprint, expected authentication method and recovery console. Reuse the dedicated workspace and approved static `lab-ssh.conf` from Lesson 19; do not edit its working baseline in place. Keep independent recovery access available. Do not use an illustrative address copied from the roadmap unless it is actually assigned to your authorized VM.

The instructor should confirm that the isolated network, account, service and test-key permissions are in scope. For the direct exercise, identify the single destination and confirm that neither ProxyJump nor ProxyCommand is necessary or configured. If that is not true, review the topology instead of forcing a direct connection. A failed prerequisite, unsupported command, missing package or lack of log permission is a reason to stop or use the local alternative, not to acquire elevated privileges.

```bash
for tool in ssh sshd ssh-keygen ssh-add nc ss ip getent journalctl systemctl timeout python3; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable\n' "$tool"
    fi
done
if command -v ssh >/dev/null 2>&1; then ssh -V; fi
```

Check the installed manual/help for each selected tool. `ssh -V` generally writes its version information to stderr. Client availability does not imply an installed or running daemon. A daemon's installation does not imply authorization to use it. This lesson assumes OpenSSH and, for the local model, OpenBSD-style Netcat, Linux iproute2 and GNU `getent`/`timeout`. Record the version and stop if the dialect differs from the example. Availability of `journalctl` does not prove that systemd is PID 1, the service exists, logs are retained, or the account may read them.

Record the scope, UTC time, OS and tool versions, expected behavior, actual status, relevant sanitized evidence, alternative hypotheses, supporting test, next permitted action and cleanup. No real IPs, account names, private keys, passphrases, agent socket paths, full configuration dumps or raw log files in submitted work. Public-key fingerprints are not secret key material, but they can identify infrastructure; label them KEY-A or HOST-A in shared evidence. Keep raw evidence only locally within the approved private workspace for the minimum necessary time. Never paste a password or private key into a ticket or terminal capture.

Set a small time and request budget. For the guided live scenario, run one request at a time and no more than ten attempts for a scenario, with only one intentional wrong-key connection. Do not exhaust the server's authentication attempts. A single client connection can attempt several identities: therefore constrain the selected key set before the negative exercise. Use a 3-second connection timeout and a 12-second outer execution deadline with one-second termination grace for fixed noninteractive commands. These are conservative lab limits, not a universal SSH timeout configuration. Stop if the environment cannot enforce them, if identity changes unexpectedly, or if there is any chance of affecting another user's access.

## 4. Effective client configuration, name resolution and route selection

`Host` is a configuration selector. `HostName` is the destination name or IP selected by configuration. `User` chooses the remote account and `Port` chooses the remote service endpoint. A user can type the correct alias and still reach the wrong account or port because an earlier matching stanza supplied a value. A DNS query of the alias may be meaningless if the alias exists only in SSH configuration. `ssh -G` is a useful early check: it evaluates configuration and prints the resulting client settings without opening the ordinary remote session. Do not evaluate an unreviewed file, because configuration evaluation can include local command execution (`Match exec`) or DNS canonicalization. Review the static file and its effective sources before invoking it, as in Lesson 19.

Important fields include `hostname`, `user`, `port`, `addressfamily`, `identityfile`, `identitiesonly`, `identityagent`, `proxyjump`, `proxycommand`, `userknownhostsfile`, `globalknownhostsfile`, `hostkeyalias`, `stricthostkeychecking`, `controlpath`, `forwardagent`, `forwardx11`, `localforward`, `remoteforward`, `remotecommand`, and `preferredauthentications`. The absence of a line in a particular version's output must not be taken as evidence of a safe default. Consult the installed manual. More than one identity file may be listed; `IdentitiesOnly yes` restricts the set to configured identities but does not necessarily disable agent use. `IdentityAgent none` disables agent use, which can prevent an encrypted private-key file from being usable in batch mode. Check the intentional authentication strategy instead of toggling these settings blindly.

Use the application resolver (`getent ahosts` for the approved name) when the destination is a hostname. `dig` queries DNS and may not reflect NSS, `/etc/hosts`, or the full application lookup policy. Reuse Lesson 03 and Lesson 07. A numeric destination needs no forward DNS lookup for ordinary direct connection. If multiple addresses are returned, verify each against inventory and do not probe all of them by default. A route query (`ip -4 route get ADDRESS` or `ip -6 route get ADDRESS`) asks the kernel about its local selection; it does not send a test TCP SYN or verify a remote host. Compare expected interface and source address. For a jump connection, the final hostname may be resolved from the intermediary instead of the workstation. Do not infer a failure from a direct test of a destination not intended to be reachable directly.

## 5. TCP connectivity and SSH transport negotiation

A TCP connection is a bidirectional byte-stream transport. A client typically sends SYN, receives SYN-ACK and acknowledges the reply. A completed connection to the intended lab address and port proves only that TCP was accepted under the tested conditions. It may be a different application on that port. A connect-only test does not exchange SSH authentication data. A TCP refusal usually means a reset or another immediate rejection; a timeout means the client did not obtain completion in the allotted interval. Causes include silent filtering, wrong route, return-path problems, an unavailable endpoint or congestion. A timeout does not prove a firewall is the cause. `No route to host` can also reflect network errors reported to the client rather than simply an absent routing-table entry.

Use only a single known port. The roadmap's example `nc -z -w 2 "$LAB_SERVER" 22` is appropriate only if port 22 is confirmed by inventory. With a supported OpenBSD Netcat, `-z` is a connect-only test, `-w 2` bounds relevant timeout behavior, and `-n` suppresses DNS for an approved numeric address. An outer GNU `timeout` bounds the process separately. Do not treat `nc` as an SSH client. Do not scan adjacent ports. Reuse Lesson 10 for variant differences. A positive ICMP echo is not proof of TCP reachability; an ICMP failure is not proof that SSH is down.

After connecting, peers exchange protocol identification and negotiate algorithms. These may include key exchange, host-key signatures, encryption and integrity protection. A message indicating no compatible algorithm belongs to negotiation, not automatically to password or public-key authorization. Version mismatch, supported algorithm sets, crypto policy or an incorrect service can be relevant. Inspect supported client algorithms with version-appropriate `ssh -Q` options on the local machine; this lists support, not what the server enables or what a session negotiates. Compare the actual selected algorithm, expected host key and approved policy. For a mismatch, escalate to the administrator for supported upgrades or policy review; never add obsolete algorithms merely to establish access.

## 6. Host identity, user authentication and account policy

The server proves possession of its host private key during the authenticated key exchange. The client must also establish that the presented host key belongs to the intended endpoint using an independent trusted reference. An unknown key and an unexpectedly changed key are different events. For an unknown key, follow the approved first-contact procedure from Lesson 17; for a changed key, stop before submitting credentials, preserve the record, compare the fingerprint through the verified console or administrator, and escalate uncertainty. A legitimate rebuild or rotation is possible; the warning itself is not proof of an attack. Do not delete trust entries blindly, use `StrictHostKeyChecking no`, set the known-hosts file to `/dev/null`, or accept `ssh-keyscan` as independent proof of identity.

User authentication happens over protected transport. `Permission denied (publickey)` indicates that public-key authentication did not complete successfully with the available methods/identities. It does not by itself identify an incorrect password, missing server record or wrong file permission. A server can respond that a proposed key is acceptable to an initial query, yet require the client to sign and later reject the proof or request another authentication method. A log indicating that the server accepts a key is not a complete authentication result. The `Authenticated to ...` progress message is stronger evidence of authentication, but the requested command may still be denied or fail.

| Symptom or clue (illustrative wording) | Possible explanation | Safe next test |
|---|---|---|
| Identity file absent or unreadable | Incorrect local path, file ownership, filesystem restriction | Inspect the intended local file and effective configuration, without displaying private contents |
| Agent cannot connect | Stale or absent agent socket, wrong shell or agent | Verify dedicated lab agent and `ssh-add -l`; do not attach an unknown agent |
| Agent has no identities | Empty or expired identity set | Review expected identity lifetime; load approved key with interactive passphrase only |
| Agent refused operation | Confirmation required, lifetime or destination restriction, token unavailable | Inspect agent/key policy and approved user prompt; do not circumvent constraints |
| Too many authentication failures | Excess offered identities or account policy | Review identity list and select only approved candidate; do not increase server limits |
| Public key offered but not accepted | Wrong account, wrong key, server policy or authorization source | Compare approved fingerprint and effective server authorization |
| Password failure | Incorrect authorized credential, locked/expired account, disabled method or policy | Stop repeated attempts; use permitted recovery/account-support procedure |
| Keyboard-interactive failure | Challenge-response method or MFA policy differs | Review expected method with administrator; do not disable MFA |
| Partial success | Additional authentication factors required | Satisfy only the approved policy; do not disable it |

A private-key passphrase unlocks a local encrypted key; it is not the remote account password. `BatchMode=yes` disables interactive prompts, including host confirmation, so an encrypted identity needs an appropriately available signing mechanism. `PreferredAuthentications=publickey` plus explicit disabled password and keyboard-interactive methods can help isolate a **key-only** lab test, but must not be used to evade required multi-factor policy. If the test account requires additional methods, the key-only exercise is not applicable; record that limitation and use the authorized full authentication flow. Do not infer that all SSH deployments should use key-only authentication.

Server-side authorization can consult `AuthorizedKeysFile`, an authorized keys command, certificate authorities, revocation lists and account restrictions. `AllowUsers`, `DenyUsers`, group membership, `AuthenticationMethods`, `PubkeyAuthentication`, `PasswordAuthentication`, `KbdInteractiveAuthentication` and PAM/account policies can affect access. Defaults vary by version/distribution and Match context. `StrictModes` checks ownership and modes; setting it to no is not an acceptable workaround. The default path is often `~/.ssh/authorized_keys`, but the effective source must be confirmed. Reuse Lesson 20 for safe changes, exact identity comparison and recovery access.

A successful authentication does not grant unrestricted execution. A forced command, restricted key, account shell, chroot, channel policy or subsystem may reject or replace an exec request. A denied filesystem operation after authentication is a remote application/authorization problem, not a TCP problem. An unexpected remote username or output is not success, even if the client exits zero.

## 7. Verbose debugging: read milestones, not isolated words

| Client option | Use | Boundary |
|---|---|---|
| `-G` | Inspect effective client configuration | Only reviewed static configurations; may evaluate directives |
| `-v` | First bounded diagnostic attempt | Output and identity metadata sensitive |
| `-vv` | Escalate once if missing evidence | More detail and exposure; obtain approval |
| `-vvv` | Highest commonly documented verbosity | Not routine; avoid in this exercise |
| `-E FILE` | Direct client debug log to a specified file | Appends; use only a fresh private file if needed |
| `-T` | Disable pseudo-terminal allocation | Suitable for fixed noninteractive command |
| `-n` | Prevent reading stdin | Not appropriate when sending intentional data |
| `-o BatchMode=yes` | Suppress interactive authentication prompts | Does not force public-key authentication by itself |
| `-o ConnectTimeout=3` | Bound connection and initial protocol handshake/key exchange | Not whole remote command duration |
| `-o ConnectionAttempts=1` | Avoid repeating connection attempts | Multiple addresses can still complicate attempts; scope exact endpoint |

Read from beginning to end, correlate milestones, and identify the first failed or missing stage. A line's exact spelling, order and detail can vary. A marker that seems decisive in one version may not be present in another. Do not build a production parser that treats a string as irrefutable proof. Look for corroboration from the independently verified server and command output.

Illustrative excerpts below are authored teaching samples, not captured logs. All names and keys are labels.

```text
[synthetic successful progression]
Connecting to HOST-A [ADDR-A] port PORT-A.
Connection established.
Remote protocol version 2.0
Server host key: ssh-ed25519 SHA256:HOST-A
Host key matches independently verified record (teaching annotation).
Offering public key: KEY-A
Server accepts key: KEY-A
Authenticated to HOST-A using "publickey".
Sending command: true
Exit status 0
```

What is supported? A connection was established, the exchange proceeded, a key was offered, authentication completed and the command reportedly succeeded. The instructor annotation is not an OpenSSH log format. A real learner must verify the expected fingerprint, actual method and result from independent sources. A key acceptance line by itself is not proof of signing or complete authentication. A command `true` produces no intentional output and returns zero when executed normally, but an empty successful response alone cannot establish account identity or rule out forced-command behavior. Follow it with a fresh fixed `id -un` check and compare against independent account inventory.

```text
[synthetic failure before authentication]
Unable to negotiate with HOST-A: no matching host key type found

[synthetic host identity stop]
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
Host key verification failed.

[synthetic failed authentication]
Offering public key: KEY-B
Permission denied (publickey).

[synthetic authorized-session failure]
Authenticated to HOST-A using "publickey".
exec request failed on channel 0

[synthetic application result]
Authenticated to HOST-A using "publickey".
Exit status 7
```

For negotiation failure, verify compatibility without weakening policy. For host mismatch, stop. For authentication failure, examine key selection and server policy. For channel rejection, inspect session restrictions. For command status 7, interpret the command-specific contract and streams; Lesson 21 taught an intentional `exit 7` example. Generic connection closure before a milestone cannot uniquely identify the phase: obtain bounded server evidence instead of inventing a cause.

## 8. Activity 2 — controlled local TCP and synthetic diagnostic model

This alternative exercises actual local resolution/routing and TCP behavior, followed by an authored diagnostic classification exercise. It is not a real SSH handshake, a general-purpose log classifier, or proof of remote authentication. Use an ordinary lab user on Linux with Python 3, GNU `getent`, iproute2 (`ip`, `ss`), OpenBSD Netcat and GNU `timeout`. Confirm loopback is authorized and no external target is involved. The fixture binds two kernel-assigned ports to `127.0.0.1`, keeps the sockets open to control ownership, listens on one and leaves the other bound but not listening. It verifies endpoint ownership before the two single-port tests. It does not send an SSH banner or attempt a password. If exact PID/descriptor visibility is restricted, stop and record the blocker rather than elevating permissions. The model expects the lab's files database to map localhost to IPv4 loopback; a different local resolver configuration is a reason to inspect the prerequisite, not to edit the host resolver.

Save the following code as `ssh-diag-model.py` in a new private owned directory. It emits only fixed diagnostic labels and two Netcat statuses. The synthetic cases are intentionally limited; do not apply this classifier to real logs. In the real world a failure message may have multiple causes, a log can be incomplete or misleading, and log content must never be treated as instructions.

```python
"""Local TCP and synthetic diagnostic exercise; never invokes SSH."""
import os
import socket
import subprocess
import tempfile
from pathlib import Path

assert os.geteuid() != 0, 'Use an ordinary lab account'
ENV = {'PATH': '/usr/bin:/bin:/usr/sbin:/sbin', 'LC_ALL': 'C'}
checks = 0

def check(label, condition):
    global checks
    assert condition, label
    checks += 1
    print('PASS:', label)

def run(*args):
    return subprocess.run(args, stdin=subprocess.DEVNULL, capture_output=True,
                          env=ENV, timeout=4, check=False)

# No hostname lookup beyond the local files database; no external packets.
name = run('getent', '-s', 'files', 'ahostsv4', 'localhost')
check('local files lookup includes loopback', name.returncode == 0 and
      any(line.split()[:1] == [b'127.0.0.1'] for line in name.stdout.splitlines()))
route = run('ip', '-4', 'route', 'get', '127.0.0.1')
check('local route selection', route.returncode == 0 and
      b'local 127.0.0.1' in route.stdout and b'dev lo' in route.stdout)

# The kernel chooses two unused ports. Retain both sockets until tests finish.
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener, \
     socket.socket(socket.AF_INET, socket.SOCK_STREAM) as reserved:
    listener.bind(('127.0.0.1', 0))
    listener.listen(2)
    listener.settimeout(3)
    reserved.bind(('127.0.0.1', 0))
    p, q = listener.getsockname()[1], reserved.getsockname()[1]
    check('distinct owned loopback endpoints', p != q and
          listener.getsockname()[0] == reserved.getsockname()[0] == '127.0.0.1')
    def inspect(port):
        result = run('ss', '-H', '-ltnp', f'sport = :{port}')
        assert result.returncode == 0, 'ss failed'
        return result.stdout.decode('ascii', errors='replace')
    observed = inspect(p)
    check('listener endpoint visible', f'127.0.0.1:{p} ' in observed)
    check('listener PID and descriptor visible',
          f'pid={os.getpid()},fd={listener.fileno()})' in observed)
    check('reserved socket not listening', not inspect(q).strip())
    yes = run('nc', '-n', '-z', '-v', '-w', '2', '127.0.0.1', str(p))
    check('nc connect-only success', yes.returncode == 0)
    conn, peer = listener.accept()
    with conn:
        conn.settimeout(2)
        check('independent acceptance from loopback', peer[0] == '127.0.0.1')
        check('connect-only sent no application bytes', conn.recv(1) == b'')
    no = run('nc', '-n', '-z', '-v', '-w', '2', '127.0.0.1', str(q))
    check('owned non-listener refused connection', no.returncode != 0 and
          b'Connection refused' in no.stderr)
    print(f'Actual nc statuses: listener={yes.returncode}; reserved={no.returncode}')
check('owned listener removed', f'pid={os.getpid()},fd=' not in inspect(p))

# Deliberately authored teaching excerpts, NOT captured OpenSSH output.
# Export only fixed labels; do not run this on real diagnostic logs.
examples = {
    'A': ('Could not resolve hostname LAB: Name or service not known', 'resolution'),
    'B': ('connect to host LAB port 22: Connection refused', 'tcp'),
    'C': ('connect to host LAB port 22: Connection timed out', 'tcp'),
    'D': ('Unable to negotiate: no matching host key type found', 'negotiation'),
    'E': ('WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!', 'host-stop'),
    'F': ('Permission denied (publickey).', 'authentication'),
    'G': ('Authenticated to LAB\nexec request failed on channel 0', 'channel-policy'),
    'H': ('Authenticated to LAB\nExit status 7', 'command'),
    'I': ('Server accepts key: KEY-A', 'indeterminate'),
    'J': ('Connection closed by LAB', 'indeterminate'),
}

def category(excerpt):
    if 'IDENTIFICATION HAS CHANGED' in excerpt:
        return 'host-stop'
    if 'Could not resolve hostname' in excerpt:
        return 'resolution'
    if 'Connection refused' in excerpt or 'Connection timed out' in excerpt:
        return 'tcp'
    if 'Unable to negotiate' in excerpt:
        return 'negotiation'
    if 'Permission denied (publickey)' in excerpt:
        return 'authentication'
    if 'Authenticated to LAB' in excerpt and 'exec request failed' in excerpt:
        return 'channel-policy'
    if 'Authenticated to LAB' in excerpt and 'Exit status 7' in excerpt:
        return 'command'
    return 'indeterminate'

os.umask(0o077)
with tempfile.TemporaryDirectory(prefix='ssh-diag-model-') as workspace:
    root = Path(workspace)
    check('private workspace', root.stat().st_mode & 0o777 == 0o700)
    evidence = root / 'synthetic-labels.txt'
    with evidence.open('x', encoding='ascii') as f:
        for name, (excerpt, expected) in examples.items():
            result = category(excerpt)
            check('synthetic case ' + name, result == expected)
            f.write(f'{name}: {result}\n')
    check('private evidence mode', evidence.stat().st_mode & 0o777 == 0o600)
    check('evidence owned by current UID', evidence.stat().st_uid == os.getuid())
    check('fixed labels only', evidence.read_text(encoding='ascii') == ''.join(
        f'{k}: {v[1]}\n' for k, v in examples.items()))
check('workspace removed', not root.exists())
print(f'{checks} checks passed; local TCP and synthetic diagnostic model only')
```

```bash
# Run from the private directory holding the reviewed fixture.
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Use an ordinary lab account.' >&2
    (exit 1)
else
    timeout -k 1s 20s python3 ./ssh-diag-model.py
    rc=$?
    printf 'model_status=%s\n' "$rc"
    (exit "$rc")
fi
```

Expected evidence if all prerequisites match: listener Netcat exit 0, reserved non-listener nonzero with a refusal, independent empty application data on accepted connection, ten correct synthetic categories and a final `26 checks passed` message. The exact ephemeral ports and PID vary and must not be published. A refused connection is not an SSH authentication failure, and a successful TCP connection has not authenticated any host. The private synthetic evidence file is removed on normal model completion. Do not remove an unknown directory after a forced stop; inspect only the exact directory owned by this exercise and use approved cleanup. If the fixture or any assertion fails, retain sanitized evidence and classify the outcome as blocked until resolved.

Think before running: which outcomes establish actual TCP behavior, and which only verify the logic of a teaching model? Why is the case `Server accepts key` indeterminate? Why does a generic closure not identify a root cause? Write one independent test that would distinguish two explanations for an authentication failure, without attempting another password.

## 9. Activities 3 and 4 — verify configuration, resolve and test one endpoint (conditional)

**Do not run the following live steps until all Tier B admission conditions are satisfied.** They use the original `LAB_DIR`, `lab-ssh.conf`, `lab-server` and `LAB_SERVER` variables. Supply actual inventoried values through the authorized lab procedure, not examples. In this direct IPv4 variant, `LAB_SERVER` is the exact approved numeric address. If the configured hostname differs, first verify its approved resolution. On a separate authorized server console confirm the actual daemon listener, port and host identity. Reuse the same independent reference for all tests. No SSH or Netcat invocation is permitted before the target is authorized.

Create a separate fresh private subdirectory for diagnostics. The following block is a conditional template for Bash; no actual configuration is modified. Inspect the configuration text and its sources locally before evaluation; it must be static and reviewed, with no executable directives, unnecessary forwards, unexpected trust sources, LocalCommand, ProxyCommand, jump host, connection sharing, or unknown destination. Do not use `ssh -G` on an untrusted config. The path guard checks basic ownership and symlink conditions, not authorization or full pathname safety. Use only the original private workspace with trusted ancestors and no concurrent writers. Run this and the subsequent live client blocks in the same ordinary Bash shell.

```bash
if [ "$(id -u)" -eq 0 ] || [ -z "${LAB_DIR:-}" ] ||
   [ ! -d "$LAB_DIR" ] || [ -L "$LAB_DIR" ] || [ ! -O "$LAB_DIR" ] ||
   [ ! -f "$LAB_DIR/lab-ssh.conf" ] || [ -L "$LAB_DIR/lab-ssh.conf" ] ||
   [ ! -O "$LAB_DIR/lab-ssh.conf" ]; then
    printf '%s\n' 'Stop: private lab prerequisites missing.' >&2
    return 1 2>/dev/null || exit 1
fi
umask 077
DIAG_DIR=$(mktemp -d "$LAB_DIR/ssh-diag.XXXXXXXX") || { return 1 2>/dev/null || exit 1; }
# Original roadmap evaluation; execute only after the static review above.
if (ulimit -f 64; timeout -k 1s 8s ssh -F "$LAB_DIR/lab-ssh.conf" -G lab-server \
      > "$DIAG_DIR/effective.txt" 2> "$DIAG_DIR/config.err"); then
    printf '%s\n' 'Inspect selected effective fields locally against inventory.'
else
    printf '%s\n' 'Stop: configuration evaluation failed.' >&2
    return 1 2>/dev/null || exit 1
fi
```

The original roadmap command is `ssh -F "$LAB_DIR/lab-ssh.conf" -G lab-server`. Here it is wrapped in a bounded capture. The file-size limit is expressed in Bash `ulimit -f` units (1024 bytes in ordinary non-POSIX Bash, 512 bytes in POSIX mode); verify the installed shell and treat the cap as approximate across platforms. Failure due to a limit is not a valid successful capture. Review only selected fields locally, for example by filtering fixed field names rather than printing the complete configuration. Do not submit the actual selected values. The learner must verify that strict host checking is enabled, existing trust is correct, agent forwarding is disabled, the account is intended and there are no unintended connection paths. If the configuration permits unknown behavior, stop and review it with the instructor.

For hostname resolution, run `timeout -k 1s 5s getent ahosts "$LAB_HOSTNAME"` only if the actual inventoried `HostName` is a name requiring resolution through the approved private resolver. `LAB_HOSTNAME` is the approved name, not the alias. Inspect privately, then compare with inventory. Do not run the command for numeric-only destinations or use public DNS as an alternative to an organizational resolver. For the direct IPv4 case, the next block validates the variable's numeric format (not its ownership or scope). `LAB_SERVER` must already be independently verified and authorized. Confirm port 22 before using this exact roadmap command; if another port is authorized, adapt the single port after review, not by probing nearby values.

```bash
# Conditional: the instructor has confirmed this exact IPv4 address and port 22.
if ! python3 -c 'import ipaddress,sys; ipaddress.IPv4Address(sys.argv[1])' "${LAB_SERVER:-}"; then
    printf '%s\n' 'Stop: approved numeric IPv4 address required.' >&2
    return 1 2>/dev/null || exit 1
fi
if timeout -k 1s 5s ip -4 route get "$LAB_SERVER" > "$DIAG_DIR/route.txt"; then
    printf '%s\n' 'Review selected route privately before the TCP test.'
else
    printf '%s\n' 'Stop: route test failed.' >&2
    return 1 2>/dev/null || exit 1
fi
```

Only after the selected route and source address match the private inventory:

```bash
# Original test: nc -z -w 2 "$LAB_SERVER" 22
# This bounded variant assumes OpenBSD-style nc and a numeric IPv4 target.
if timeout -k 1s 5s nc -n -z -v -w 2 "$LAB_SERVER" 22 \
      > "$DIAG_DIR/tcp.out" 2> "$DIAG_DIR/tcp.err"; then
    printf '%s\n' 'TCP connect-only succeeded; SSH identity still unverified.'
else
    rc=$?
    printf 'TCP diagnostic failed: status=%s; stop before authentication\n' "$rc" >&2
    return 1 2>/dev/null || exit 1
fi
```

A refusal and a timeout call for different hypotheses. Inspect server-side listener state for the exact port using `ss -H -ltn 'sport = :22'` on the authorized console. A listening socket might bind only to loopback, a private interface, IPv6 or a wildcard. The actual port and bind address must match the intended direct connection. The absence of process ownership under an ordinary account is not an invitation to run `sudo`; request the approved administrator's scoped observation. The presence of a socket proves neither the host identity nor permission to authenticate.

## 10. Activities 5 and 6 — bounded verbose client and independent server evidence (conditional)

The roadmap's baseline command is `ssh -F "$LAB_DIR/lab-ssh.conf" -v -o BatchMode=yes lab-server 'true'`. Use it only within the reviewed private environment. The following strengthened variant avoids new forwarding, connection sharing, automatic host-key updates and interactive prompts. It retains strict trust verification. It is for a test account whose approved key can already sign without an interactive prompt (for example the dedicated agent from Lesson 18). No fallback to password or keyboard-interactive authentication is allowed in this key-only diagnostic variant; if the server requires those methods, use the administrator-approved normal authentication workflow instead. Review the **effective options with the same overrides** before executing. Do not assume additional identity files are eliminated by specifying one `-i`; confirm exactly one approved identity and any certificate/provider implications. The config and all paths must be private, owned, static and independently reviewed. No actual host-key changes or credentials are generated by these commands.

```bash
# Use the existing private DIAG_DIR and reviewed direct lab configuration.
opts=( -F "$LAB_DIR/lab-ssh.conf" -T -n
       -o StrictHostKeyChecking=yes -o UpdateHostKeys=no
       -o ForwardAgent=no -o ForwardX11=no -o ClearAllForwardings=yes
       -o PermitLocalCommand=no -o ControlMaster=no -o ControlPath=none
       -o ConnectionAttempts=1 -o ConnectTimeout=3
       -o BatchMode=yes -o IdentitiesOnly=yes
       -o PreferredAuthentications=publickey
       -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no )
if (ulimit -f 64; timeout -k 1s 8s ssh "${opts[@]}" -G lab-server \
      > "$DIAG_DIR/effective-verification.txt" 2> "$DIAG_DIR/verification-config.err"); then
    printf '%s\n' 'Review exact verification configuration before connecting.'
else
    printf '%s\n' 'Stop: verification configuration evaluation failed.' >&2
    return 1 2>/dev/null || exit 1
fi
```

Pause here. Confirm the evaluated endpoint, account, trust sources, selected identity, agent ownership, and absence of a shared connection path. Verify that the fixed command will not be replaced by an unexpected forced command and that it is allowed by server policy. `ClearAllForwardings=yes` clears configured forwards in this direct test; it does not disable a configured proxy or jump host. Do not change required policy to satisfy the lab. Keep the recovery session available, but ensure the test does not reuse it. If a host or trust check fails, stop immediately; never run the next command until the discrepancy has been independently resolved.

```bash
# First diagnostic attempt. Both streams stay in the private workspace.
if (ulimit -f 64; timeout -k 1s 12s ssh "${opts[@]}" -v lab-server 'true' \
      > "$DIAG_DIR/true.out" 2> "$DIAG_DIR/true.err"); then
    printf '%s\n' 'Fixed command returned 0; inspect method and host evidence.'
else
    rc=$?
    printf 'Fixed command failed: status=%s; stop and inspect privately\n' "$rc" >&2
fi
```

Do not pipe the command into `grep` and read only the pipeline status: this can conceal an SSH failure. Inspect the captured file locally, identify the last evidenced milestone, and save only a human-reviewed sanitized event category, approximate time, label, relevant status, and inference. A command timeout can leave remote completion unknown. A file-size cap can terminate a capture, so treat that evidence as incomplete. `-v` stderr may contain both local diagnostics and remote stderr; separate stdout and stderr files do not guarantee a clean separation between the two diagnostic producers. For an ordinary failure not involving host identity, escalation to `-vv` is conditional on new evidence being necessary, target authorization and an approved attempt budget. Use a different fresh private filename. Do not keep retrying, change algorithms, or enable `-vvv` automatically.

On the server's verified console, use the known service name. Ubuntu/Debian commonly use `ssh.service`, while other distributions may use `sshd.service`; socket activation, container supervisors and non-systemd environments differ. Check the service and listener separately. The status of a systemd unit is not proof of a listening socket or successful login. The unit's `active` state is not evidence that the test user may authenticate. If the unit does not exist, do not restart an arbitrary service. Ask the authorized administrator about the actual service model. The roadmap specifies the following journal query when `ssh.service` exists. Use it only if the lab account has explicit permission to inspect this service's logs and no unrelated users' events are present in this isolated exercise; otherwise request a sanitized excerpt from the administrator. Do not grant yourself extra journal access.

```bash
# SERVER CONSOLE ONLY: previously authorized isolated test VM.
# Create a new private evidence directory, not a shared log destination.
umask 077
SERVER_EVIDENCE=$(mktemp -d "${TMPDIR:-/tmp}/ssh-server-diag.XXXXXXXX") || exit 1
if (ulimit -f 64; timeout -k 1s 5s systemctl --no-pager is-active ssh.service \
      > "$SERVER_EVIDENCE/unit.out" 2> "$SERVER_EVIDENCE/unit.err"); then
    printf '%s\n' 'Unit reports active; independently verify listener.'
else
    rc=$?
    printf 'Unit query status=%s; inspect known service model\n' "$rc"
fi
```

Pause and independently confirm the unit exists, the time window and log access are approved, and `SERVER_EVIDENCE` is the fresh private directory created above. Only then run the following separate block.

```bash
if (ulimit -f 64; timeout -k 1s 8s journalctl -u ssh.service --since '-5 min' --no-pager -n 30 \
      > "$SERVER_EVIDENCE/journal.txt" 2> "$SERVER_EVIDENCE/journal.err"); then
    printf '%s\n' 'Inspect the bounded service log privately.'
else
    rc=$?
    printf 'Journal query status=%s; evidence may be incomplete\n' "$rc" >&2
fi
```

The journal query filters unit, recent interval and maximum number of recent entries. An entry can be long, so a line count alone is not a byte cap. The outer process limit and private file cap provide additional safeguards. The command's exit status does not prove that records were visible, recent enough, or relevant. If the connection occurred outside the interval, clock skew or journal retention can explain a missing event. Do not widen collection to the whole journal. Where the verified service uses `sshd.service`, adapt the unit name with approval; in a syslog-based environment ask the administrator for an exact time-and-service-filtered excerpt from the approved auth log. No whole `/var/log/auth.log`, `journalctl -f`, unrestricted `sudo`, daemon restarts or changes to `LogLevel` are needed in this lesson.

Correlate the client start/end interval and server time basis (prefer UTC), actual target, test account and approved key fingerprint using private records. In shared evidence, replace identifiers with consistent labels. Distinguish a log for the intended attempt from an older record. A server may record the authentication method and key fingerprint at an appropriate log level; missing detail is not permission to guess. A rejected key and an account policy failure may look similar from the client. An independently approved server record or effective policy check can distinguish them. Never copy a broad server configuration or journal file into a public issue.

## 11. Activities 7 and 8 — verify expected account and one approved negative case

A healthy connection should not be declared solely because `true` returned zero. After verifying the preceding trust, method, and session evidence, run a fresh, bounded, read-only `id -un` command using the reviewed verification options. Compare exact output with independently inventoried ordinary test account; not with a username guessed from the SSH command. If unexpected, do not proceed to file transfer. A command may be forced or its output modified by startup behavior, so interpret it with server policy and independently known context.

```bash
# LAB_USER must be the independently inventoried expected test account.
if [ -z "${LAB_USER:-}" ]; then
    printf '%s\n' 'Stop: expected account unknown.' >&2
    return 1 2>/dev/null || exit 1
fi
printf '%s\n' "$LAB_USER" > "$DIAG_DIR/expected-user.txt"
if (ulimit -f 64; timeout -k 1s 12s ssh "${opts[@]}" -v lab-server 'id -un' \
       > "$DIAG_DIR/user.out" 2> "$DIAG_DIR/user.err") &&
       cmp -s "$DIAG_DIR/expected-user.txt" "$DIAG_DIR/user.out"; then
    printf '%s\n' 'Expected account output matched; corroborate authentication.'
else
    printf '%s\n' 'Stop: execution or account-output verification failed.' >&2
    return 1 2>/dev/null || exit 1
fi
```

The negative exercise is a single **synthetic unauthorized-key** attempt in the same isolated lab, never password guessing or a production login test. It is only permitted after successful independent positive verification and recovery access. The instructor must supply or approve a distinct disposable passphrase-protected test key that is not authorized for that account. Reuse Lesson 18's dedicated agent lifecycle: ensure the negative agent can sign with only that key, and create a separate reviewed private `negative-ssh.conf` that selects exactly that identity, no other default or added identity, no associated certificate/provider, strict independently verified host trust, the identical endpoint/account and key-only authentication. Do not edit the positive configuration or change server access policy for this exercise. Verify with `ssh -G` using the same overrides and inspect the actual dedicated agent's public identity list. If the expected denial cannot be isolated, skip the attempt. An expired or unavailable private key is not a valid negative authorization test, because no usable intended proof may be offered.

```bash
# Conditional: separate reviewed negative configuration and dedicated lab agent.
if [ ! -f "$LAB_DIR/negative-ssh.conf" ] || [ -L "$LAB_DIR/negative-ssh.conf" ] ||
   [ ! -O "$LAB_DIR/negative-ssh.conf" ]; then
    printf '%s\n' 'Stop: separately reviewed negative configuration required.' >&2
    return 1 2>/dev/null || exit 1
fi
neg=( -F "$LAB_DIR/negative-ssh.conf" -T -n
      -o StrictHostKeyChecking=yes -o UpdateHostKeys=no
      -o ForwardAgent=no -o ForwardX11=no -o ClearAllForwardings=yes
      -o PermitLocalCommand=no -o ControlMaster=no -o ControlPath=none
      -o ConnectionAttempts=1 -o ConnectTimeout=3
      -o BatchMode=yes -o IdentitiesOnly=yes
      -o PreferredAuthentications=publickey
      -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no )
if (ulimit -f 64; timeout -k 1s 8s ssh "${neg[@]}" -G lab-server \
      > "$DIAG_DIR/negative-effective.txt" 2> "$DIAG_DIR/negative-config.err"); then
    printf '%s\n' 'Review negative identity isolation and exact target before one attempt.'
else
    printf '%s\n' 'Stop: negative evaluation failed.' >&2
    return 1 2>/dev/null || exit 1
fi
```

Only after independent review of effective configuration, dedicated agent and exact key selection:

```bash
if (ulimit -f 64; timeout -k 1s 12s ssh "${neg[@]}" -v lab-server 'true' \
      > "$DIAG_DIR/negative.out" 2> "$DIAG_DIR/negative.err"); then
    printf '%s\n' 'Unexpected success: stop and escalate; do not modify authorization blindly.' >&2
    return 1 2>/dev/null || exit 1
else
    rc=$?
    printf 'Negative test status=%s; determine failure stage independently\n' "$rc"
fi
```

Expected evidence: verified intended host, usable intended negative key offered, authentication-stage denial corroborated by server-side evidence, and no accepted session. SSH usually reports 255 for client errors; a remote command can also return 255. A nonzero exit alone is not evidence of a rejected key. A connection timeout, incorrect hostname, host mismatch or agent failure is inconclusive for this exercise. If the test unexpectedly succeeds, stop and report the policy problem, preserve evidence and use the approved recovery path. Restore the positive dedicated agent context without killing any unrelated agent, then obtain a fresh positive test if explicitly permitted by the attempt budget. Retire the test identities only via the reviewed Lesson 20 process. Do not remove a recovery credential or terminate an existing management session merely because the negative test failed.

## 12. Systematic diagnostic decision table and safe remediation

Produce the roadmap's four-row table. The following worked example uses invented evidence labels. Complete the learner's own table independently using the observations from the authorized exercise or clearly labeled paper scenarios. Treat all hypotheses as unconfirmed until corroborated.

| Symptom | Layer | Supporting test | Next safe action |
|---|---|---|---|
| Connection refused | TCP endpoint | Correct effective destination; approved single-port refusal; console listener inventory | Ask owner to investigate actual listener or rejection policy; no broad firewall rule |
| Connection timed out | Reachability/TCP | Expected route; single bounded TCP timeout; compare approved server interface and path evidence | Check intended path and availability with administrator; do not scan or disable filtering |
| Permission denied (publickey) | Authentication/account authorization | Host matches; intended key offer; corroborating server denial | Compare key fingerprint, account and effective authorization; approved correction only |
| Unexpected host key mismatch | Host identity | Independent console fingerprint versus recorded key | Stop, preserve trust; investigate independently and escalate; no bypass |

Additional cases:

| Observation | Last supported milestone | Next uncertainty to resolve |
|---|---|---|
| `Could not resolve hostname` | Client configuration may have loaded | Actual name, application resolver, approved DNS path |
| No matching algorithm | TCP and some SSH negotiation | Supported policy-compatible algorithm overlap |
| Generic connection closed | Depends on preceding evidence | Server-side reason and time correlation |
| Key accepted at query stage | Proposed identity considered | Signature proof and completion of all required factors |
| Authenticated, exec request rejected | Authentication | Channel authorization, forced command or session policy |
| Remote command exits 7 | Command may have run | Intended contract and output; distinguish intentional status |
| Wrapper exit 124 | Local process outcome ambiguous | Timeout versus ordinary status; remote completion unknown |
| Login succeeds but dataset inaccessible | Authentication/session | File permissions, path, storage mount and application authorization |

Use a hypothesis journal: **observation → supported inference → competing hypotheses → distinguishing test → result → decision**. For example, a refused connection and server-side socket absence support an unavailable listener. They do not by themselves show why the listener is absent. A verified systemd unit might be socket-activated or incorrectly configured. Read the approved service model before requesting any change. If the listener is present but bound only to loopback, the correct course is to confirm whether that restricted binding is intentional, not to widen it to every address.

For permission and ownership diagnosis, use read-only `stat` and `namei -l` on the exact authorized paths on their respective hosts. The ordinary client can inspect its own identity and the server test user can inspect their own authorization file. Verify file type, owner, mode and relevant ancestor directories without dumping contents. Do not recursively change modes on a home directory; do not chmod a private key to make it world-readable. Typical private-key and authorization-file modes are 0600, and private `.ssh` directory mode 0700; policy and ownership constraints matter, and these modes alone do not guarantee access. An encrypted private key may be correctly protected yet unavailable to a noninteractive client. On a server, an administrator may use installed `sshd` effective-configuration and syntax-check tools to inspect the applicable account context under approved privilege; `Match` conditions can change results. Do not run an unreviewed daemon config, modify settings or reload services as part of this read-only diagnostic lesson.

For any proposed remediation: state the exact deficiency, identify who can approve it, preserve baseline and verified alternative access, make only the approved minimal change, validate the relevant configuration, test fresh positive and negative results, and restore or escalate if the result is unexpected. Keep a before/after record. Examples include correcting an incorrect alias in a **new private** client file after inventory confirms the correct destination, selecting the approved existing key, or asking an administrator to restore an inadvertently removed authorized key. Never disable strict host checking, authentication restrictions, MFA, firewall rules, algorithm policies or permission checks simply to get a successful login. A bypass is not a diagnosis.

## 13. Engineering trade-offs, worked reasoning and compatibility

### Worked example A: bounded attempts

Suppose a scenario uses one fixed-command diagnostic and one fresh username check, each with a 12-second local wrapper and a one-second termination grace. The nominal combined wrapper allowance is `2 × (12 + 1) = 26 seconds`, not including configuration review, route inspection, log retrieval or learner delays. The remote workload is not necessarily stopped at that deadline. With ten independent logical operations and one retry each, the maximum simplified attempt count is `10 × (1 + 1) = 20`, which exceeds this lesson's per-scenario cap if interpreted as one scenario. Do not perform that many live attempts. In a real SSH client, multiple candidate addresses and authentication identities can add complexity. An attempt counter in a wrapper is not a precise count of packets or authentication requests.

### Worked example B: independent verification

Four invented cases return statuses 0, 0, 255 and 7. Two of four report nominal zero status (50%). Only one of the two zero-status results includes the expected identity and command output verified independently. The proportion of independently established success is one of four (25%). The 25-percentage-point gap is not a measured service availability figure: it illustrates why a runbook must count validated outcomes, not merely successful process exits. In the case returning 7, a deliberately failing test may be a successful diagnostic experiment, even though the command reported nonzero.

### Worked example C: log resource cap

In ordinary non-POSIX Bash, a file-size limit of 64 units means 64 × 1024 = 65,536 bytes (64 KiB) per file. Two such captures can consume up to 128 KiB of logical file data, excluding filesystem allocation and metadata; four captures up to 256 KiB. POSIX mode can change the units. A log filter of 30 entries with a five-minute time filter is not a 30-byte or 30-line guarantee. Log retention can omit an event; elapsed time windows and clock references must be checked. Privacy is not guaranteed by size reduction. Use redacted observations rather than exporting raw text.

### Worked example D: stage reasoning

A four-gate educational model requires independently established host trust, completed authentication, authorized session, and validated command result. Four Boolean inputs yield `2^4 = 16` combinations, only one passes all gates. This simplified model does not imply statistical independence or equal probability. A connected socket with unknown server identity and no accepted user authentication must not be treated as success. The earliest unproved safety gate determines the next permitted action.

In backend and distributed engineering, SSH diagnostics separate remote deployment connectivity from application failures. In data engineering, verify the account and expected destination before moving a dataset. In MLOps, establish a verified private workstation and inspect only approved service or job evidence; do not restart a training job after an uncertain disconnect. In AI agent workflows, human authorization and independently verified output are essential before a remote mutation or billable job. Remote automation that retries ambiguous operations can create duplicate workloads and unnecessary cost. This lesson intentionally avoids cloud resources, GPUs, actual model training and paid API calls. Later modules own full service-health checks, observability, incident response and fleet-level configuration.

| Platform/environment | Compatibility and limits |
|---|---|
| Ubuntu/Debian private VM | OpenSSH and systemd tools may be installed; `ssh.service` common, verify exact service and package version |
| Other Linux distributions | `sshd.service`, logging backend, crypto policy, `nc` dialect and permission behavior can differ |
| WSL2 | NAT/mirrored networking and host firewall differ; use approved isolated VMs for live gate |
| Containers | May not run systemd; namespace/visibility and capabilities differ; no privilege bypass |
| Non-GNU systems | `timeout`, `getent`, `ip`, `ss`, `stat` or `ulimit` behavior may differ; use reviewed platform-specific equivalents |
| Restricted runner | Use local model only where tools and socket permissions allow; mark live SSH and server logs pending |

Functional references for learners: installed `man ssh`, `man ssh_config`, `man sshd`, `man sshd_config`, `man ssh-add`, `man nc`, `man getent`, `man ip-route`, `man ss`, `man journalctl`, `man systemctl`, and installed shell help for `ulimit`. Review the specific distribution's OpenSSH service and logging documentation before a VM exercise. These tools and their documented options are not interchangeable across versions.

## 14. Independent practice — no complete solutions

1. Draw the layered diagnostic flow for a direct SSH connection. Mark the trust decision and the earliest point at which a password or signing request is permitted.
2. A host alias resolves nowhere through `getent`, yet `ssh -G` selects an inventoried numeric address. Explain which value should be checked and why.
3. Given a synthetic route query and a successful TCP connection, state two claims that remain unproved. Design one supporting observation for each.
4. Compare connection refusal and timeout. List at least two competing hypotheses per symptom and a read-only discriminating test.
5. Classify a no-matching-algorithm message and design an approved compatibility investigation that preserves current security policy.
6. A previously trusted host key unexpectedly changes. Write a stop-and-escalate procedure and a list of evidence that must be preserved.
7. An agent lists two unrelated identities while the intended key is absent. Develop a bounded diagnostic plan using the earlier dedicated-agent workflow.
8. A log contains only a server-key-acceptance message, with no successful authentication milestone. Explain what evidence you require before counting success.
9. Given a synthetic permission failure involving a private key and a server authorization file, identify which host owns each path and the read-only checks needed. Do not propose blanket chmod.
10. A user has `Permission denied (publickey)` with the correct key. Describe how wrong account, effective authorization source and additional authentication requirements could be distinguished.
11. Design a safe one-attempt negative key test with a recovery path. State what outcomes would make the test inconclusive, and what you would do if it unexpectedly succeeded.
12. Create two synthetic contradictory client/server log excerpts. Propose a time-and-identity correlation method that does not export raw logs.
13. An authenticated session returns a command failure. Distinguish session authorization from application failure and specify the minimum independent output check.
14. Calculate a nominal sequential execution allowance and logical capture capacity for a new small scenario, clearly stating units, assumptions, and why neither is an absolute remote guarantee.
15. Complete a four-row symptom/layer/supporting-test/next-action runbook for the required refusal, timeout, authentication denial and host mismatch. Add a fresh positive verification, sanitized evidence and an escalation decision. Use actual approved lab observations or mark simulated cases explicitly; do not fabricate live evidence.

## 15. Mastery gate, evidence, cleanup and navigation

Use the following 20-point rubric after the independent exercises. A suggested score of at least 16/20 is necessary but not sufficient. Any violation of target authorization, host identity checking, credential protection or lockout-prevention requirements fails the safety gate regardless of score. A fully verified live practical is required for the roadmap's SSH readiness gate; conceptual work and the local model may be completed separately, with live outcomes explicitly pending.

| Criterion | Points | Required evidence |
|---|---:|---|
| Layer reasoning and diagnostic table | 4 | Correct four-row table, last supported milestone and competing hypotheses |
| Configuration, resolution, route and TCP checks | 4 | Reviewed effective settings and independently authorized single endpoint; local model distinguished from live |
| Host identity and authentication diagnosis | 4 | Independent host trust, selected intended identity, actual accepted method and one isolated denial |
| Stream, status and server-log correlation | 4 | Bounded captures, verified account/result, relevant corroborating event or documented evidence limitation |
| Safety, evidence, recovery and communication | 4 | Approved scope, private records, no weakened controls, recovery and cleanup |

Record: lab/date/version labels, scope, exact target inventory privately, command category, expected and actual result, local exit status, last verified stage, source of independent confirmation, redacted evidence label, interpretation, remaining uncertainty, approval for any change, cleanup and outcome. Never copy the raw effective config, raw verbose log or authorization file into the learning submission. Preserve necessary evidence according to the approved retention policy. For normal cleanup, close only sessions initiated by this exercise, remove only explicitly inventoried temporary diagnostic files and directories after retention approval, and stop only the dedicated lab agent after verifying it is not needed for recovery. Remove or revoke only the approved test authorization with a confirmed alternate access path, as in Lesson 20. Do not alter system-wide trust or logs. Verify that the original positive configuration and recovery access remain intact. If interrupted, stop and inspect exact resource ownership before recovery; do not blindly delete a directory or retry a remote mutation.

Your final SC04 evidence should demonstrate independent host identity verification, correct key provisioning, client config evaluation, fresh authenticated account identity, fixed remote execution and status handling, and layered failure diagnosis. If a required tool, approved VM or evidence source is absent, record **pending**, not a false pass. Proceed to `Labs/04-ssh-key-and-host-verification-in-local-vms.md` according to the module schedule when admission requirements are met. The next theoretical file in original tree order is `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`; secure transfer depends on the same verified host, user, approved destination and recovery practices. Do not confuse study completion with authorization to access another system.
