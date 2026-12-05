# SSH configuration, host aliases, identities and jump hosts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**File:** `19-ssh-config-host-aliases-identities-and-jump-hosts.md`

## 1. Purpose, prerequisites and learning outcomes

Imagine that you administer an approved data-processing VM, a private model-serving VM and a restricted intermediary machine. Each has a different address, account and key. Typing these details manually for every connection invites mistakes. SSH client configuration lets you express the intended connection as a named profile, inspect the resulting options, and reuse the same reviewed connection definition in subsequent engineering workflows. A convenient name, however, does not make a server trustworthy. It can hide an incorrect endpoint just as easily as it can prevent a typing mistake.

Prerequisites: Lesson 17 (host keys, independent trust, `known_hosts`), Lesson 18 (user key pairs, agent, passphrases), Lessons 01–07 (interfaces, routing and resolution), Module 01 (shell quoting, variables, exit codes) and Module 02 (ownership, permissions and protected file management). Revisit these references rather than relearning their full content here. Suggested core study: 75–120 minutes, including offline practice, with additional time for authorized VM practice. Time spent is not mastery evidence.

By the end, you should be able to:

- Explain where OpenSSH obtains client settings and how conditional sections select options.
- Construct explicit aliases for two independently trusted lab endpoints and distinguish alias, resolved hostname, user, port, identity and trust database.
- Predict first-value selection, the additive nature of identity files and the effect of wildcard/negative patterns.
- Explain `IdentitiesOnly` without assuming it disables all agents or all non-key authentication.
- Inspect a reviewed file using `ssh -F ... -G ...` and compare selected fields to a prediction without making a remote login.
- Trace a jump-host path, including two independent host identity checks and two account authorization decisions.
- Reuse the approved configuration in subsequent SSH and secure file-transfer workflows without exposing credentials or weakening host verification.
- Diagnose incorrect configuration, stop on unexpected trust failures, and preserve a known-good recovery path.

**Boundary:** this lesson owns client configuration and conceptual jump-host paths. Actual public-key installation belongs to Lesson 20; remote command quoting belongs to Lesson 21; deeper debugging belongs to Lesson 27; file transfer belongs to Lessons 22–23. No advanced enterprise identity platform, live general-purpose proxy, host firewall change, or privileged access setup is required. A third machine is not required for the jump-host paper exercise. A working remote login is conditional on an approved existing account and authorized identity, not a prerequisite to reading or inspecting this lesson's configuration.

## 2. The client configuration mental model

An SSH client is a program on your local computer. Its configuration selects how that program connects to an SSH service. Server-side `sshd_config` controls what the server accepts; a client file cannot grant itself permission, open a firewall, create a remote user or install an authorized public key. A client may ask for an unavailable feature and receive an error. Treat a configured request and an observed outcome as different kinds of evidence.

```text
Command line: ssh -F lab-ssh.conf lab-server
                       |
                       v
              parse configuration
             select matching sections
             resolve option precedence
                       |
                       v
     intended destination + user + port + identity
     trust sources + optional intermediary + limits
                       |
                       v
       actual network connection (not with -G)
       server identity check -> user authentication
                       |
                       v
       server authorization -> permitted session
```

A configuration can be understood as a set of conditional instructions, not a running SSH connection. `Host lab-server` defines a pattern used by the client. It does not create a DNS record, reserve an IP address, launch a service or change `/etc/hosts`. When a matching block sets `HostName`, that value supplies the actual destination name or numerical address. The `User` is the remote login account; the local account running the client may have a completely different name. `Port` is the target SSH service port, not the client ephemeral port.

| Object | Example (illustrative) | Interpretation |
|---|---|---|
| Invocation alias | `lab-server` | Local selector for client settings |
| Destination | `192.168.56.20` | Example private VM address; not automatically authorized |
| Remote account | `learner` | Account expected on that VM |
| Destination port | `22` | Default SSH port, verify actual listener |
| Identity file | `/home/learner/linux-net-lab.EXAMPLE/keys/lab_ed25519` | Local user authentication identity |
| Host trust record | `/home/learner/linux-net-lab.EXAMPLE/known_hosts` | Local approved public host-key bindings |
| Server host key | Independently obtained public fingerprint | Authenticates server, not the remote user |

An alias is a local naming convenience. If `lab-server` and `lab-model` both map to the same real address and port, they may select different users or identities while checking the same server host key. Conversely, if one alias is edited to point at another address, the intended destination has changed. Review the destination before connecting. Changing a label does not change the cryptographic identity presented by a service.

## 3. Configuration files, syntax and placement

### 3.1 Sources and ownership

Ordinary OpenSSH invocation considers command-line settings, the user file `~/.ssh/config`, and the system file `/etc/ssh/ssh_config`, followed by built-in defaults for unset values. Distribution packages can add settings and included files. The location of `~` refers to the local account, not the remote user named in `User`. `~/.ssh/config` should be controlled by that account; use mode `0600` as the conservative course policy and protect its parent directory (typically `0700`). Server-side configuration is a separate file and outside today's modification scope.

For this course use `ssh -F "$LAB_DIR/lab-ssh.conf" ...` consistently. An explicit alternative file replaces normal user configuration and causes the normal system client file to be skipped. This is a lab isolation convenience, **not** permission to circumvent centrally mandated access policy. Built-in defaults and other resources (such as system known-hosts files) are separate from the choice of config file. A lab alternate file must explicitly specify and review the desired trust sources; it does not automatically isolate every resource used by the client. Do not use alternate config files to bypass mandatory production settings. If the administrator does not permit this practice, do only the offline exercise.

| Location | Role | Change policy |
|---|---|---|
| `~/.ssh/config` | Usual user client settings | Inspect only if authorized; never edit real file in this lesson |
| `/etc/ssh/ssh_config` | System client defaults/policy | No edits |
| `/etc/ssh/sshd_config` | Server daemon settings | No edits |
| `lab-ssh.conf` | Private alternate lab client file | New file in owned workspace, mode 0600 |
| `known_hosts` | Trusted host-key records | Preserve; changes only through Lesson 17's verified process |
| `authorized_keys` | Remote user key authorization | Lesson 20; no modifications here |

### 3.2 Syntax

A directive is a keyword followed by its value(s). Use a separate line for each setting, indentation to make the grouping readable, and `#` comments for reviewed explanatory notes. Whitespace or a single equals separator can be used; this lesson uses whitespace. Keywords are case-insensitive, but arguments may be case-sensitive and exact paths matter. Double quotes can group an argument that contains spaces. This file is not a shell script: do not `source` it, execute it, or assume arbitrary shell substitutions work. OpenSSH implements its own expansion rules. Keep values simple, reviewed and free of shell metacharacters in this beginner lab.

The roadmap's original single-host example is reproduced below, with illustrative paths unchanged. **It is not a ready-to-run connection target.** Substitute only values obtained from the authorized inventory; do not connect to the example address just because it is private.

```sshconfig
Host lab-server
    HostName 192.168.56.20
    User learner
    Port 22
    IdentityFile /home/learner/linux-net-lab.EXAMPLE/keys/lab_ed25519
    UserKnownHostsFile /home/learner/linux-net-lab.EXAMPLE/known_hosts
    StrictHostKeyChecking yes
    IdentitiesOnly yes
    ForwardAgent no
    ConnectTimeout 3
```

The `Host` section extends until the next `Host` or `Match` directive or the end of the file. Lines are not an execution sequence: they are inputs to the client's configuration evaluation. `Include` can pull in other files, including wildcard matches; insertion order matters. `Match` can condition settings on other criteria (including user or original host), and canonicalization or final processing may cause another evaluation pass. In particular, `Match exec` can execute a local command during evaluation. Do not run `ssh -G` on an untrusted downloaded config; local execution or name resolution may occur during evaluation. In this lab keep files static, self-contained, without `Include`, `Match`, external commands, dynamic tokens or canonicalization. Review the installed manual before adding a new directive.

## 4. Host aliases, patterns and first-value precedence

### 4.1 Pattern matching

`Host lab-server` applies when the ordinary invocation's host selector matches `lab-server`. `Host lab-*` matches labels starting with `lab-`; `?` matches one character, and `*` matches a sequence of zero or more characters. A list of whitespace-separated positive patterns matches if one matches, unless an accompanying negative pattern also matches. `Host lab-* !lab-admin` excludes `lab-admin` from that section. A lone negative pattern is not a positive match: write `Host * !lab-admin` when that is your intention. Use specific labels rather than broad wildcards for identity, trust and forwarding policy. Canonicalization can alter the host used in a later pass; the restricted examples avoid it.

```sshconfig
Host lab-server
    User learner
    Port 2222
Host lab-* !lab-admin
    User trainee
    ConnectTimeout 3
Host *
    User fallback
    Port 22
    ForwardAgent no
```

Prediction for `lab-server`: the first block supplies `learner` and `2222`. The second block also matches, but its `User` cannot displace the earlier selected value; it supplies `ConnectTimeout 3`. The last block supplies `ForwardAgent no`. Prediction for `lab-admin`: the specific first block does not match, the exclusion negates the second block, the fallback supplies user and port. The fallback account is illustrative, not an account to try. `Host *` is not an authorization allowlist; it applies to other names too. Always restrict actual invocations to the approved inventory.

### 4.2 Precedence and exceptions

For most scalar options, the first value obtained wins. Think of each scalar setting as an initially empty cell: the first eligible assignment fills it, subsequent assignments to that cell are ignored. Command-line options normally fill cells before file processing; an option such as `-p 2200` normally overrides a port in the matching config. Use specific blocks before general defaults. Do not assume a last matching stanza overrides an earlier one as in some other configuration languages.

| Candidate | `User` | `Port` | Selected when |
|---|---|---|---|
| Command line `-l test -p 2200` | test | 2200 | Explicit scalar options supplied |
| Specific host block | learner | 2222 | No earlier value |
| Matching wildcard | trainee | unset | Only fills still-unset scalars |
| Global block | fallback | 22 | Only fills still-unset scalars |

Exception: `IdentityFile` is additive; several matching declarations (or several `-i` options) can select several candidate identities. Do not treat it as a single overwritten scalar. The exact ordering, duplicate handling, certificates, default files and agent candidate matching are implementation-dependent details to verify against the installed client. Another relationship is that `ProxyJump` and `ProxyCommand` compete: the first effective one takes priority over the other. Avoid mixing them in a beginner configuration. `ProxyJump none` explicitly requests no jump; never override a required bastion to bypass approved access rules.

Worked wrong-order example:

```sshconfig
Host *
    User trainee
    Port 22
Host lab-server
    HostName 192.168.56.20
    User learner
    Port 2222
```

For `lab-server`, the address is the specified example, but the earlier default has already set `trainee` and `22`. A careless operator may connect to a different service or attempt authentication against the wrong account. Correct by creating a separate revised file with specific declarations first and general defaults last. Compare effective settings before approving it. Do not test a guessed account or port by sending login attempts.

## 5. Directive reference and identity selection

| Directive | Accepted example | Meaning, caution |
|---|---|---|
| `Host` | `lab-server` | Conditional label/pattern, not a DNS change |
| `HostName` | `192.168.56.20` | Real destination; may be DNS name or numeric address |
| `User` | `learner` | Remote account, not proof of permission |
| `Port` | `22` | Approved service port, integer 1–65535 |
| `IdentityFile` | absolute private lab path | Candidate user identity; may add to earlier identity list |
| `IdentitiesOnly` | `yes` | Restricts public-key identity candidates to configured/default identities rather than arbitrary additional provider identities |
| `IdentityAgent` | `none` | Disables agent use; or approved dedicated socket path where supported |
| `UserKnownHostsFile` | absolute private lab path | User-level host-key trust database; not user authorization |
| `GlobalKnownHostsFile` | approved system paths, or `none` only in isolated approved lab | Separate system host trust; never remove managed trust/revocation controls |
| `StrictHostKeyChecking` | `yes` | Rejects unknown or changed host keys under ordinary plain-key checking |
| `HostKeyAlias` | intentionally approved trust identifier | Changes trust lookup and host certificate name check; not an ordinary invocation alias |
| `ForwardAgent` | `no` | No agent socket forwarded to remote machine |
| `ConnectTimeout` | `3` | Connection/initial SSH handshake timing control; not total session deadline |
| `ConnectionAttempts` | `1` | Limit client connection attempts; not a total authentication-attempt cap |
| `ProxyJump` | `lab-bastion` | Use approved SSH intermediary; independent per-host configuration |
| `CanonicalizeHostname` | `no` | Avoid explicit hostname rewriting in this lab |
| `BatchMode` | `yes` for preauthorized noninteractive test | Disables interactive authentication/confirmation prompts; does not prove which auth method succeeded |

`IdentityFile` ordinarily refers to a private key. OpenSSH can also select a public key file to identify a corresponding signing key held by a local agent. Certificates can be selected separately or discovered alongside identities, depending on the version. Use Lesson 18 to verify the identity fingerprint, ownership, and encryption before selecting the correct path. A missing file, unreadable file or unavailable agent can prevent the intended authentication method, but does not by itself establish the outcome of a full login; configuration output by itself may still list a nonexistent path.

`IdentitiesOnly yes` is not the same as `IdentityAgent none`: a matching identity can still be used via an agent. Nor does `IdentitiesOnly` disable password or other authentication methods. If proving public-key authentication, later lessons inspect permitted methods and server evidence. Loading many unrelated identities can increase authentication attempts and encounter the server's `MaxAuthTries` policy. Avoid adding every key to every block; use a dedicated lab identity and separate local agent with bounded lifetime if authorized. Do not set a weaker server policy to accommodate a poorly selected client identity.

Typical options: `ssh -i FILE` adds a candidate, `-l USER` specifies login user, `-p PORT` specifies SSH port, and `-o Name=value` passes a config setting. `-F FILE` selects a separate config; `-G` prints evaluated settings and exits; `-J ALIAS` requests an intermediary. Use explicit quoted file paths and approved literal host labels. Never interpolate arbitrary external input into a `ProxyCommand`, remote command, or shell evaluation. `ssh -G` does not establish server trust, readability of every configured resource, availability of remote service, key authorization, or a working jump path.

## 6. Trust: aliases, endpoint names and separate host keys

A host-key check compares proof from the SSH server to trusted public-key information for the intended server. For an ordinary direct connection without `HostKeyAlias`, the effective hostname (after applicable processing) is used for trust lookup, with a bracketed host-and-port representation for non-default ports; version and settings may add other checks. Example labels in a private trust file might be `192.168.56.20` or `[192.168.56.20]:2222`. A hashed entry still represents a host identifier; do not manually infer it from visual inspection. `ssh-keygen -F` with the explicit trust file can locate entries including hashed ones. Read Lesson 17 for independent fingerprint verification. Do not use `ssh-keyscan` as a trusted authority. A user-controlled nickname can be changed without changing the key; a changed destination or key demands renewed verification. `HostKeyAlias` is a special trust identifier override, useful for some managed routing setups but dangerous if confused with an ordinary `Host` block; leave unset here. Certificate names and applicable CA/revocation policy must also be honored.

There are three different checks: (1) the intended destination configuration is correct, (2) the remote server proves the correct host identity, (3) that server authenticates and authorizes your user identity. The same command can fail at any of these layers. For the lab require strict trust for all live connections after independent provisioning. The alternate config does not automatically remove global known-hosts sources. Inspect them as part of the plan. If testing a purely disposable isolated lab, a reviewed `GlobalKnownHostsFile none` setting can restrict host trust to the separately verified private file; this is not appropriate as a general workaround on managed infrastructure. Never disable `StrictHostKeyChecking` or use `/dev/null` as a substitute trust store. Retain a known-good session/console for recovery and do not delete real known-hosts records.

## 7. Jump hosts and ProxyJump

### 7.1 Why a bastion exists

A jump host (sometimes a bastion) is an explicitly permitted intermediary through which a client can reach a private target. Organizations use it to constrain ingress, separate roles, and centralize access policy. It is not a way around denied access. An approved workstation must be permitted to connect to the bastion; the bastion must be permitted to make the specific upstream TCP connection; the target must independently accept SSH authentication and authorization. Those are distinct policies. The target may not be reachable from the workstation at all, while being reachable from the intermediary. The client still needs to know the intended destination and verify its host key.

```text
Workstation                       Bastion                       Private target
local SSH client                  SSH server                    SSH server
    |-- SSH transport A --------->|                                 |
    | verify bastion host key     |                                 |
    | authenticate bastion user  |                                 |
    | request authorized channel |-- upstream TCP connection ----->|
    |================ target SSH transport B =======================>|
    | verify target host key; authenticate target user independently |
    |<================ authorized target session ==================>|
```

The bastion acts as the intermediary carrying the target SSH byte stream; with `ProxyJump` the local client still negotiates the target SSH connection. It need not copy a destination private key to the bastion or forward the agent there. The bastion can observe upstream endpoint metadata, connection timing and traffic volume, and can interrupt or redirect traffic; correctly verified target SSH encryption and integrity protect the target session content from ordinary intermediary inspection. That protection depends on correct trust, endpoint security and implementation. Do not infer that a bastion is unable to compromise anything. If instead you log into the bastion and run `ssh` from its shell, the second client runs on the bastion with a different trust file and credentials. This is not the same architecture and is not taught as the default route here.

### 7.2 Separate per-host settings

The following topology is a **paper design** only. Substitute verified data if a supervised lab exists. In the paper design, `.10` is the intermediary and `.20` is the target; neither has been tested. The two user identities and trust bindings are intentionally independent.

```sshconfig
Host lab-bastion
    HostName 192.168.56.10
    User jump-learner
    Port 2222
    IdentityFile /home/learner/linux-net-lab.EXAMPLE/keys/bastion_ed25519
    ProxyJump none
Host lab-server
    HostName 192.168.56.20
    User learner
    Port 22
    IdentityFile /home/learner/linux-net-lab.EXAMPLE/keys/lab_ed25519
    ProxyJump lab-bastion
Host *
    UserKnownHostsFile /home/learner/linux-net-lab.EXAMPLE/known_hosts
    StrictHostKeyChecking yes
    IdentitiesOnly yes
    ForwardAgent no
    ConnectTimeout 3
    ConnectionAttempts 1
    CanonicalizeHostname no
```

Inspect both blocks separately. Settings for the target are not generally inherited by the jump host: do not assume `-p`, `-i`, or target-specific trust/agent settings apply to the jump. A separately reviewed `Host lab-bastion` block must select the right user, port, identity and trust. Modern OpenSSH uses the jump configuration with its own evaluation; verify the installed client and the actual child invocation/config selection before live use, especially with alternate files. A `ProxyJump` option may also name `user@host:port` and can contain comma-separated sequential intermediaries; multiple jumps compound authorization and failure dependencies. This lesson permits one authorized intermediary only; no live third VM required. Avoid arbitrary `ProxyCommand` shell programs, host-key alias tricks or `ForwardAgent yes` to fix a failing route.

### 7.3 Trust checklist for the paper path

| Leg | Expected peer | Evidence required before connecting |
|---|---|---|
| Workstation -> bastion | `.10:2222` | Independently verified bastion key, dedicated approved account and key, allowed private route |
| Bastion -> target TCP | `.20:22` | Approved specific forwarding path and listener, no external or wildcard exposure |
| Client -> target SSH through channel | target host key and `learner` account | Independent target fingerprint, target authorization, reviewed target identity, strict host checking |

A bastion host-key match is not proof of the target key. Target DNS (if a hostname is configured) may be resolved from the bastion's network for the forwarded TCP request. A hostname that resolves on the client might fail there, and an internal target might resolve only there. Do not query unrelated infrastructure. When the intermediary allows no forwarding, the connection may be denied even though bastion authentication succeeded. Stop and ask the authorized administrator; never open arbitrary forwarding or change network policy to make a lab pass.

## 8. Safety contract and preparation

Tier A (offline): no network connection, actual key, real home, agent socket, or real configuration required. Use the synthetic model in §9; it creates and removes one owned temporary directory. Use an ordinary unprivileged Linux user, Python 3, Bash, and GNU `timeout`. Check that the environment is isolated and approves local file creation. Do not run unknown scripts from the Internet. Model filenames, paths and accounts are illustrative, not a target inventory.

Tier B (conditional actual OpenSSH): use the already authorized isolated lab VMs, ordinary learner account, verified address and port, host-key reference obtained by console/approved administrator, existing permitted login or Lesson 20 authorization, private workspace, separate configuration file, and known-good console/session. No real account, production host, public endpoint, paid API or GPU is required. Never weaken verification, PAM, algorithm policies, filesystem permissions, forwarding policy, firewalls, or global configuration. If any prerequisite is absent, mark live evidence pending, not passed. Do not install packages, start daemons or reconfigure the runner just for this exercise. Use one planned connection at a time, finite connection and outer deadlines, one attempt per verification, synthetic fixed read-only commands only. If passphrase entry is required, use approved interactive terminal or dedicated agent from Lesson 18, never arguments or logs. Stop on any unexpected prompt, endpoint, fingerprint, account, network failure or policy denial; no blind retries.

For the offline model, check the available utilities first:

```bash
for tool in ssh ssh-keygen scp sftp rsync python3 timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable\n' "$tool"
    fi
done
```

Availability is not authorization, version support, or proof that a service works. In an approved client VM use `ssh -V` and the installed `man ssh_config`, `man ssh`; note the version and check support for `-G`, `-F`, `ProxyJump`, `IdentitiesOnly`, `CanonicalizeHostname` and any trust options used. Do not evaluate unreviewed configs. The course uses `-F` consistently instead of implicit normal settings. Shell examples below assume Bash and GNU tools, not POSIX sh or PowerShell.

## 9. Guided offline exercise: restricted configuration selection model

**Purpose:** verify the logical rules, not OpenSSH's parser. The Python model accepts only a deliberately small grammar: `Host` with simple ASCII patterns, a fixed list of one-value directives, first-value scalar selection and additive identity-file selection. It rejects unsupported directives anywhere (even in unmatched sections), does not expand paths, interpret includes, handle `Match`, execute commands, resolve names, read real SSH files or connect to anything. It does not emulate OpenSSH's built-in defaults, exact duplicate elimination, token expansion, multi-pass handling, algorithm selection, certificates or trust checks. It operates on fresh synthetic data. `fnmatchcase` is restricted to literal letters, digits, dots, hyphens, underscores, `*`, `?` and leading `!` (no bracket patterns). Python dictionaries record explicit values only. Do not reuse the model as a production security validator.

Save the complete next block as `config_model.py` in a fresh private practice directory, inspect it, and run `timeout -k 1s 10s python3 config_model.py`. The file being executed is your own reviewed copy; no network or third-party modules are used. Do not use root. Expected output: each assertion prints PASS, then final count. A failed assertion is a stop condition, not an invitation to change system settings.

```python
import fnmatch
import os
import re
import stat
import tempfile
from pathlib import Path

SCALARS = {'hostname', 'user', 'port', 'identitiesonly', 'proxyjump',
           'userknownhostsfile', 'stricthostkeychecking', 'forwardagent',
           'connecttimeout', 'connectionattempts', 'canonicalizehostname'}
PATTERN = re.compile(r'!?[A-Za-z0-9_.?*\-]+\Z')
LABEL = re.compile(r'[A-Za-z0-9_.\-]+\Z')


def matches(label, patterns):
    positive = any(not p.startswith('!') and fnmatch.fnmatchcase(label, p)
                   for p in patterns)
    excluded = any(p.startswith('!') and fnmatch.fnmatchcase(label, p[1:])
                   for p in patterns)
    return positive and not excluded


def evaluate(text, label, overrides=()):
    if not LABEL.fullmatch(label):
        raise ValueError('unsupported label')
    result, identities = {}, []

    def add(key, value):
        if key == 'identityfile':
            if value not in identities:
                identities.append(value)
        elif key in SCALARS:
            result.setdefault(key, value)
        else:
            raise ValueError('unsupported option')

    for key, value in overrides:
        add(key, value)
    active = True
    for line in text.splitlines():
        line = line.strip()
        if not line or line.startswith('#'):
            continue
        parts = line.split()
        key, values = parts[0].lower(), parts[1:]
        if key == 'host':
            if not values or not all(PATTERN.fullmatch(p) for p in values):
                raise ValueError('unsupported pattern')
            active = matches(label, values)
        elif key in SCALARS | {'identityfile'} and len(values) == 1:
            if active:
                add(key, values[0])
        else:
            raise ValueError('unsupported grammar')
    return result, identities


checks = 0


def check(description, condition):
    global checks
    if not condition:
        raise AssertionError(description)
    checks += 1
    print('PASS:', description)


if os.geteuid() == 0:
    raise SystemExit('Run only as an ordinary unprivileged lab user')
with tempfile.TemporaryDirectory(prefix='ssh-config-model-') as tmp:
    root = Path(tmp)
    config = root / 'lab-ssh.conf'
    text = f'''Host lab-bastion
    HostName 192.168.56.10
    User jump-learner
    Port 2222
    IdentityFile {root}/bastion_ed25519
    ProxyJump none
Host lab-server
    HostName 192.168.56.20
    User learner
    Port 22
    IdentityFile {root}/lab_ed25519
    ProxyJump lab-bastion
Host lab-* !lab-admin
    ConnectTimeout 3
Host *
    User fallback
    Port 22
    IdentitiesOnly yes
    StrictHostKeyChecking yes
    UserKnownHostsFile {root}/known_hosts
    ForwardAgent no
    ConnectionAttempts 1
    CanonicalizeHostname no
'''
    with os.fdopen(os.open(config, os.O_WRONLY | os.O_CREAT | os.O_EXCL,
                          0o600), 'w', encoding='ascii') as handle:
        handle.write(text)
    baseline = config.read_bytes()
    text = baseline.decode('ascii')  # Evaluate the bytes actually written.
    check('private directory', stat.S_IMODE(root.stat().st_mode) == 0o700)
    check('private config', stat.S_IMODE(config.stat().st_mode) == 0o600)
    check('config owned by current user', config.stat().st_uid == os.geteuid())
    target, target_ids = evaluate(text, 'lab-server')
    jump, jump_ids = evaluate(text, 'lab-bastion')
    check('target endpoint', (target['hostname'], target['user'], target['port'])
          == ('192.168.56.20', 'learner', '22'))
    check('jump endpoint', (jump['hostname'], jump['user'], jump['port'])
          == ('192.168.56.10', 'jump-learner', '2222'))
    check('target identity', target_ids == [str(root / 'lab_ed25519')])
    check('jump identity', jump_ids == [str(root / 'bastion_ed25519')])
    check('independent identity paths', target_ids != jump_ids)
    check('single jump selection', target['proxyjump'] == 'lab-bastion'
          and jump['proxyjump'] == 'none')
    check('strict checks both blocks', target['stricthostkeychecking'] ==
          jump['stricthostkeychecking'] == 'yes')
    check('forwarding disabled both blocks', target['forwardagent'] ==
          jump['forwardagent'] == 'no')
    check('identities-only both blocks', target['identitiesonly'] ==
          jump['identitiesonly'] == 'yes')
    check('wildcard fills missing field', target['connecttimeout'] == '3')
    admin, _ = evaluate(text, 'lab-admin')
    check('negative pattern excludes block', 'connecttimeout' not in admin)
    check('negative-only pattern does not match', not matches('lab-server', ['!lab-admin']))
    check('question-mark wildcard', matches('lab-1', ['lab-?']) and not matches('lab-10', ['lab-?']))
    wrong_order = 'Host *\n User trainee\n Port 2222\n' + text
    wrong, _ = evaluate(wrong_order, 'lab-server')
    check('early defaults shadow later scalars', (wrong['user'], wrong['port']) == ('trainee', '2222'))
    explicit, _ = evaluate(text, 'lab-server', [('user', 'explicit'), ('port', '2200')])
    check('command-line scalar model wins', (explicit['user'], explicit['port']) == ('explicit', '2200'))
    _, extra = evaluate(text + f'\nHost *\n IdentityFile {root}/extra\n', 'lab-server')
    check('identity files accumulate', extra == target_ids + [str(root / 'extra')])
    try:
        evaluate(text + '\nMatch exec forbidden\n', 'lab-server')
    except ValueError:
        check('unsupported executable directive rejected', True)
    else:
        raise AssertionError('unsafe grammar accepted')
    try:
        evaluate(text + '\nHost never-matches\n Include untrusted.conf\n', 'lab-server')
    except ValueError:
        check('unsupported include rejected even in inactive block', True)
    else:
        raise AssertionError('unsafe grammar accepted')
    check('config file unchanged', config.read_bytes() == baseline)
    check('no identity or trust files created', list(root.iterdir()) == [config])
check('private temporary directory removed', not root.exists())
print(f'{checks} checks passed; offline model only')
```

Interpretation: a matching result demonstrates that this restricted model behaves as predicted for its input. It does not mean `ssh -G` returned these fields or that the files referred to exist. Use a conventional temporary directory path without spaces for this restricted grammar. The model uses synthetic absolute paths and does not create a trust file or private identity. Even the wrong-order example is evaluated only in memory. If a tool is unavailable, record that fact. If the model fails, inspect the code and assumptions locally; do not change a real client config to achieve a pass.

## 10. Guided activities: actual configuration inspection (conditional)

The following activities build on each other. Activity 1 is the availability check in §8, Activity 2 the offline model in §9, Activity 3 the private configuration, Activity 4 the effective configuration, Activity 5 the precedence comparison, Activity 6 the jump-host paper path, Activity 7 the optional approved login, and Activity 8 the cross-tool and cleanup review. Use a new terminal dedicated to the lab. All output examples in this section are expected, not observed OpenSSH output.

### Activity 3 — prepare a separate configuration

First verify the approved inventory: actual lab address, account, port, absolute owned identity path, separate known-hosts file with independently trusted server key, permitted authentication methods, and recovery console. If there is no authorized live endpoint, use the sample with illustrative values **for inspection only**, without any real private key. For the inspection-only file, use a fresh private directory and the following fixed synthetic config. It is deliberately not a live configuration. The sample adds finite connection settings and disables canonicalization; it retains the roadmap's core directives. Do not replace a previous lab file, existing trust record or real configuration. The temporary file is created exclusively; the paths are not real identities. This block is safe without OpenSSH and creates no network traffic.

```bash
(
    set -eu
    umask 077
    work=$(mktemp -d "${TMPDIR:-/tmp}/ssh-config-inspect.XXXXXXXX")
    # Remove only our explicitly owned files and directory on normal shell exit.
    trap 'rm -f -- "$work/lab-ssh.conf"; rmdir -- "$work"' EXIT
    case "$work" in *[!a-zA-Z0-9_./-]*) printf 'Unsafe model path\n' >&2; exit 1;; esac
    (set -C; cat > "$work/lab-ssh.conf" <<CONFIG
Host lab-bastion
    HostName 192.168.56.10
    User jump-learner
    Port 2222
    IdentityFile $work/bastion_ed25519
    ProxyJump none
Host lab-server
    HostName 192.168.56.20
    User learner
    Port 22
    IdentityFile $work/lab_ed25519
    ProxyJump lab-bastion
Host *
    UserKnownHostsFile $work/known_hosts
    StrictHostKeyChecking yes
    IdentitiesOnly yes
    ForwardAgent no
    ConnectTimeout 3
    ConnectionAttempts 1
    CanonicalizeHostname no
CONFIG
    )
    test "$(stat -c %a -- "$work")" = 700
    test "$(stat -c %a -- "$work/lab-ssh.conf")" = 600
    test "$(stat -c %u -- "$work/lab-ssh.conf")" = "$(id -u)"
    printf 'Synthetic configuration created with private permissions\n'
    if command -v ssh >/dev/null 2>&1; then
        # Reviewed static config only; print selected synthetic fields, not full output.
        for alias in lab-server lab-bastion; do
            printf 'Inspecting %s\n' "$alias"
            output=$(timeout -k 1s 5s ssh -F "$work/lab-ssh.conf" -G "$alias" </dev/null) || exit $?
            printf '%s\n' "$output" | awk '$1 ~ /^(hostname|user|port|identityfile|identitiesonly|proxyjump|stricthostkeychecking|forwardagent|connecttimeout|userknownhostsfile)$/ {print}'
        done
    else
        printf 'OpenSSH unavailable: effective configuration verification pending\n'
    fi
)
```

`mktemp -d` must succeed and return a private directory. Do not create a persistent alias file for the synthetic example or add real keys to it. The trap deletes only the file created by this block and removes the empty owned directory. If an unexpected file exists in the directory, `rmdir` fails: inspect and escalate rather than recursively deleting arbitrary contents. The block runs in a subshell, so local variables and umask do not alter the calling shell. In an approved live lab, the instructor instead creates the real private `lab-ssh.conf` using the verified values and explicit paths; preserve that working configuration separately and do not reuse the synthetic block as the live setup.

### Activity 4 — inspect the effective options

For an instructor-reviewed existing lab configuration, set `LAB_DIR` to the exact owned absolute directory (no whitespace or shell metacharacters in this beginner lab). Confirm file owner and mode; inspect the complete file privately for unexpected commands, includes, forwarding, canonicalization, matches and extra identities. Use the following template **only after that inspection**. No network login is requested by `-G`, but a hostile configuration can have side effects during evaluation. Do not pass arbitrary aliases or unreviewed files to it. This block prints only an allowlist of fields locally; redact paths, hostnames and account names before sharing. Review additional security-related fields privately, including global trust sources, certificates, revocation options, agent selection, multiplexing and forwarding settings. Do not assume an allowlist of displayed fields is an allowlist of effective behavior.

```bash
(
    set -eu
    : "${LAB_DIR:?Set to the verified private lab directory}"
    cfg="$LAB_DIR/lab-ssh.conf"
    test -f "$cfg" && test ! -L "$cfg" || exit 1
    test "$(stat -c %a -- "$cfg")" = 600
    test "$(stat -c %u -- "$cfg")" = "$(id -u)"
    for alias in lab-server lab-bastion; do
        # Only evaluate lab-bastion if an explicit approved block exists.
        if [ "$alias" = lab-bastion ] && ! grep -Eq '^Host[[:space:]]+lab-bastion[[:space:]]*$' "$cfg"; then
            continue
        fi
        printf 'Selected settings for %s\n' "$alias"
        output=$(timeout -k 1s 5s ssh -F "$LAB_DIR/lab-ssh.conf" -G "$alias" </dev/null) || exit $?
        printf '%s\n' "$output" | awk '$1 ~ /^(hostname|user|port|identityfile|identitiesonly|proxyjump|stricthostkeychecking|forwardagent|connecttimeout|userknownhostsfile|globalknownhostsfile|identityagent|controlmaster|controlpath)$/ {print}'
    done
)
```

Example expectation for the two-block synthetic file: `hostname 192.168.56.20`, `user learner`, `port 22`, `proxyjump lab-bastion`, configured target identity, strict verification and forwarding disabled. For the intermediary, the expected user is `jump-learner`, port `2222` and hostname ending in `.10`. The actual OpenSSH spelling of Boolean settings may differ (for example `yes` versus `true`); normalize only documented equivalent values. Additional default fields are possible. Compare every relevant configured field and all candidate identities; do not declare success solely because the process exits zero. Failure before evaluation completes is not a network connectivity failure. If `ssh` returns a nonzero status, inspect local file existence, permissions, option support and syntax; an outer `timeout` status 124 denotes the wrapper deadline. Do not interpret `ssh -G` as proof of the remote daemon's availability or host-key match.

### Activity 5 — predict and compare precedence

On paper create a copy of the example with `Host *` before the specific block and predict the changed user and port. Compare to the model in §9. If OpenSSH is present, the instructor may create a new synthetic file containing the wrong-order example in another fresh private directory, then run the same bounded `-G` procedure for `lab-server`. No login to either resulting address is allowed. Keep the old file intact. To compare command-line precedence, inspect this template against a reviewed static synthetic file (never use these overrides for a login):

```bash
timeout -k 1s 5s ssh -F "$LAB_DIR/lab-ssh.conf" -G -l example-user -p 2200 lab-server
```

This last template is for local inspection only; keep full output private, extract only `user`, `port` and intended identity fields for evidence. Expected `example-user` and `2200` are configuration results, not approved connection targets. If the override could cause a `Match exec` or canonicalization pass, do not run it; only use the static reviewed lab config. A different `IdentityFile` may accumulate instead of replacing the original; verify the full candidate list rather than guessing. Do not test the wrong-order result by connecting.

## 11. Guided activities: jump-host design, optional login and reuse

### Activity 6 — paper path and verification gates

Draw the workstation, bastion, target and both TCP legs. For each specify the approved address, port, remote account, user identity and independently verified host-key reference (use redacted labels). Explain who initiates each TCP connection and who performs each SSH host and user check. Predict `ssh -G` settings for each alias. If there are only two VMs, stop at this diagram and configuration inspection; do not create an external jump host or attempt to reach unrelated machines. The paper exercise is complete at conceptual scope even when live evidence remains pending. For actual authorized three-node lab, instructor must verify the second leg's forwarding policy and both independently trusted host keys, the installed client's per-jump alternate-file behavior, agent selection and no unintended forwarding or multiplexing before admission. One test only; no live jump if any item is unknown.

### Activity 7 — optional direct or approved single-jump login

After Lesson 20's key authorization (or existing explicitly authorized lab login), with the known-good session and independent console retained, check the effective config for the intended alias again. Independently verify the endpoint and host key on the console for each hop. Review the private trust file and effective trust sources; no default unreviewed jump path. If using a dedicated agent, use only that approved lab identity and check its lifetime. For a preauthorized noninteractive key test the instructor can approve this fixed read-only command:

```bash
timeout -k 1s 15s ssh -F "$LAB_DIR/lab-ssh.conf" -o BatchMode=yes lab-server 'id -un'
```

This is **not** part of the offline exercise and must not run against the example addresses. Only execute if the user, host, port, trust and identity are verified and the target authorizes this command. For jump mode use the separately approved `ProxyJump lab-bastion` block; direct mode must not silently bypass a required bastion. Review both hosts' `BatchMode`, key selection and other auth methods (destination overrides are not generally applied to the jump). Expected status 0 plus exact approved test-account name, not just any output. Capture exit code immediately. SSH normally returns the remote command exit status, or 255 for SSH errors; remote exit 255 can also be ambiguous. Wrapper status 124 generally indicates its timeout; kill-after can report 137. Inspect the actual context; do not classify every failure as bad credentials. A timeout may leave remote work running; this exercise permits only short read-only `id -un`, not training or mutations. `BatchMode` prevents interactive prompts but does not prove public-key-only authentication; use Lesson 20/27's separate evidence if needed. If the jump host demands an unexpected prompt, stop. No private keys are copied to the intermediary and agent forwarding remains disabled. If a verified host-key mismatch occurs, stop and preserve the record (Lesson 17). No automatic retry.

### Activity 8 — consistency with transfer tools and cleanup

The same reviewed alias can reduce inconsistent addresses, identities and trust policy in subsequent tools. These are navigation examples for Lessons 22–23, **not instructions to perform transfers now**. Confirm local tool documentation and compatibility. `scp -F "$LAB_DIR/lab-ssh.conf" ./artifact.csv lab-server:stage-in/artifact.csv` selects the config; `sftp -F "$LAB_DIR/lab-ssh.conf" lab-server` does likewise. `ssh` uses lowercase `-p` for port; `scp` and `sftp` use uppercase `-P`. With rsync's remote-shell option, the roadmap assumes a path without whitespace: `rsync -avn -e "ssh -F $LAB_DIR/lab-ssh.conf" payload/ lab-server:stage-in/` (future dry-run, not a real command for this lesson). For arbitrary paths use a separately reviewed wrapper rather than unsafe concatenation. Dry-run still connects remotely. Never pass a literal password, private key contents, arbitrary user input or unreviewed remote command in the config or tool options. Verify actual transport selection and file integrity later; alias selection does not establish transfer success.

Finish by closing only your owned test session/child agent as appropriate, verifying no persistent listeners or unintended remote operations, and preserving known-good access and trust records. Remove only synthetic temporary files explicitly owned by your exercise. Keep approved lab config for subsequent lessons if needed, with restricted backup and documented version; never delete a live key or authorization without continuity and approved revocation plan. If an interrupted exercise leaves resources behind, inspect from the recovery console and clean up only identified owned resources. No `killall`, broad deletion, global configuration reset or trust-store clearing. A paper-only path needs no server cleanup.

## 12. Troubleshooting: configuration before connectivity

| Symptom | First interpretation | Evidence and safe next action |
|---|---|---|
| Unexpected hostname/user/port in `-G` | Local selection mismatch | Compare invocation alias, option order, matches, command-line flags; correct in a copy |
| `Bad configuration option` | Syntax/version mismatch | Check local installed man page; remove unsupported optional setting only after review, never silently ignore required safety options |
| `Bad owner or permissions` | File/control path access issue | Verify owner and mode in private lab; do not make files broadly accessible |
| Multiple identityfile lines | Additive selection | Compare all paths and agent identities; restrict to approved candidates |
| `Too many authentication failures` | Potential extra or wrong identities; server limits | Stop; check candidate list and configured identity, no repeated login attempts |
| `Could not resolve hostname` | Resolution error for selected name or intermediary | Verify alias, hostname and approved resolver path; do not guess another host |
| `Connection refused` | No listener or active rejection at selected endpoint | Check approved console listener and routing; do not scan ports |
| Connection timeout | No timely connection/handshake outcome | Check first leg, then authorized second leg; not proof of firewall cause |
| Host-key warning | Unexpected identity | Stop, preserve trust file, independently verify and escalate |
| `Permission denied` | Authentication/authorization unsuccessful | Check exact account, approved key, auth methods and server policy; Lesson 20/27 |
| Forwarding/channel denied | Bastion policy or second-leg issue | Check authorized forwarding and target inventory; don't loosen policy |
| Wrong target account output | Expected contract violated | Stop, preserve minimal evidence, review alias and server authorization |

Separate direct lookup, local routing, intermediary reachability, upstream forwarding, target host identity, target user authorization and remote command result. A working `-G` output confirms only evaluated settings; a working bastion login confirms only that first SSH connection. If required to inspect verbose output later, follow Lesson 27's bounded redacted diagnostic procedure. Avoid entire configs/logs, credentials, actual paths, real user/host identifiers and agent socket locations in shared evidence. Use Linux installed manuals as technical references; Windows, macOS, WSL, containers, older OpenSSH and non-OpenSSH clients may have different paths, supported directives, permissions and process models. WSL/container isolation does not guarantee independent host-trust storage if the home directory or agent socket is mounted. Use approved native lab VMs if isolation or permissions are uncertain.

## 13. Worked reasoning and engineering applications

**Example 1 — precedence as a state table.** Suppose an explicit command sets port 2200. Specific `Host lab-server` sets port 22 and user `learner`; matching wildcard sets user `trainee` and timeout 3; global default sets port 2222. Fill the port from the command line first: 2200. Fill the user from the specific block: learner. The wildcard cannot overwrite user, but fills timeout. Global cannot overwrite port. Final predicted triple: `(learner, 2200, 3)`. Reversing the two file blocks changes the user but not the explicit port. This is selection reasoning, not a recommendation to try port 2200.

**Example 2 — identity candidates.** Two distinct matching `IdentityFile` declarations plus one distinct `-i` can select three file candidates in a simple case. The count is not an upper bound on all authentication messages, certificate candidates or other methods. If the wildcard adds a shared key inadvertently, `IdentitiesOnly yes` does not remove that configured identity. Correct the configuration instead of relaxing server limits.

**Example 3 — port range.** The port field has 16 bits, giving 2^16 = 65,536 numerical values including zero. A configured SSH service destination uses an approved nonzero port in 1–65535. Port 2222 differs from 22 by 2,200 numerically, not by network speed or encryption strength. An alternative port is not an authentication control.

**Example 4 — two-hop trust.** A single jump path requires two separate SSH server identity decisions and two user-authentication decisions. If each of those four logical gates has two hypothetical outcomes (pass/fail), there are 2^4 = 16 combinations; only the all-pass combination clears those four gates. This is not a probability model: the outcomes are dependent and additional checks remain. Do not assume the bastion's key protects the target identity.

**Example 5 — timing budget.** If two hypothetical connection stages each take 3 seconds, the arithmetic sum is 6 seconds, not a guaranteed total SSH timeout. DNS, forwarding, key exchange, prompts, client subprocesses and remote execution add complexity. A 15-second wrapper with a 1-second kill-after interval has a nominal 16-second deadline-plus-grace budget for the controlled process, not a guarantee that all child or remote resources stop. Use explicit per-host connection settings plus the independently bounded lab execution and cleanup plan. Do not multiply timeout by number of hosts and claim a measured SLA.

**Example 6 — configuration maintenance.** Six hosts with separate identity paths and one shared approved trust-file policy require six per-host identity bindings but can use one reviewed common-default block. If two hosts need unique trust databases, document and verify each override before the common block. Generalizing all identities into a wildcard increases accidental disclosure and authentication confusion. The trade-off is maintainability versus blast radius: sharing small stable safe defaults can reduce drift, while specific identity and endpoint declarations preserve least privilege.

Industry applications: software teams use aliases to separate build and staging accounts; data engineers use reviewed connection profiles for restricted processing and artifact transfer; ML engineers distinguish model-serving hosts from GPU training hosts; SREs prefer predictable, audited access paths with independent recovery; MLOps/AI infrastructure teams use per-environment identities and approved bastions to avoid accidental production access. Config aliases are not service discovery, authorization, scheduling or secrets management. Do not store API tokens or private keys in config text or source control. A redacted configuration template can be reviewed with other engineers, but actual hostnames, internal topology, key paths and policy details may be sensitive. Keep secrets in approved local stores; prefer small, versioned configuration changes with peer review, explicit inventory, no unrelated refactors and a known-good rollback.

## 14. Independent practice and knowledge checks

Complete without copying the guided solution. Use fictional labels only, and do not open connections for questions 1–13. For live question 14 use only the conditional admission above; otherwise report pending. Record reasoning and evidence rather than tool-generated claims.

1. Draw a client-side configuration evaluation diagram and identify which step can occur without network traffic.
2. Explain how `Host`, `HostName` and `HostKeyAlias` differ, using two synthetic aliases that select the same server.
3. Write a static config for two fictional hosts with different users and ports, a shared timeout and strict host verification. Identify every path needing private review.
4. Given `Host *` before the specific block, predict two shadowed scalar values. Rewrite the config in a separate file and show how results change.
5. Design three host patterns, including a wildcard, a question mark and a negative exclusion. Predict which of five synthetic labels match each section.
6. Explain why a standalone negative pattern does not create a positive match; demonstrate in the model using a new label.
7. Construct an identity-selection example with two specific files and one wildcard file. Explain why `IdentitiesOnly yes` may still select all three.
8. Compare `IdentityAgent none`, `IdentitiesOnly yes`, `ForwardAgent no` and `BatchMode yes`. State what each does not prove.
9. Explain what is excluded by `-F` and what trust resources still require independent inspection.
10. Design a safe effective-configuration evidence record that contains no actual user/host/path details. Include expected/actual values, exit status and limitations.
11. Draw a three-node jump path with independent account, key and trust bindings at both SSH endpoints. Explain why no private key needs to be copied to the bastion.
12. A bastion authenticates successfully but the target's hostname is unresolved. Give two possible explanations, the evidence needed and the safe stop condition.
13. Identify the risks in a hypothetical untrusted config containing `Include`, `Match exec` and `ProxyCommand`; explain why a configuration dump is not automatically side-effect free.
14. If admitted to an approved lab, inspect both actual alias configurations and perform one authorized fixed read-only login check; otherwise provide a paper plan, with live status pending. Include separate host trust and account evidence; do not disclose secrets.
15. Write a one-page maintenance and recovery plan: versioned private config, backup ownership, no-replace change, offline diff, independent identity review, known-good console, conditional test, rollback and evidence. Include how subsequent scp/sftp/rsync workflows reuse the file without changing policies.

## 15. Mastery gate, evidence and next lesson

Collect a minimal private evidence record for each activity: UTC time, lab scope and authorization, environment and tool versions, expected result, actual redacted result, command status, independent verification, interpretation, limitations, correction and cleanup. Label illustrative outputs, offline model outputs and live outputs separately. Do not upload actual private keys, real fingerprints linked to infrastructure, configs with identifying paths, usernames, screenshots of secret input, unredacted logs or full environment dumps. If a command is unavailable, mark pending. A model pass is not an OpenSSH pass; config evaluation is not an authentication test; successful authentication is not unrestricted authorization.

| Mastery criterion | Points (self/instructor assessment) |
|---|---:|
| Distinguish client/server settings, alias and trust identity | 3 |
| Correctly predict scalar precedence, wildcard and additive identity rules | 4 |
| Prepare protected config and independently compare selected fields | 4 |
| Draw both jump legs and explain independent trust/auth decisions | 4 |
| Diagnose one negative configuration example safely | 3 |
| Provide evidence, limitations and cleanup/recovery plan | 2 |

Maximum 20. Suggested gate: at least 16/20 and all safety-critical criteria satisfied; any unsafe trust bypass, unapproved endpoint, uncontrolled credential exposure or policy bypass blocks practical readiness regardless of score. The live effective-config comparison remains pending if OpenSSH is absent. A complete paper design of the optional third VM is acceptable for jump-host awareness, but does not count as a successful live jump. An actual login can be deferred until Lesson 20's authorized public-key setup. Do not award points for unobserved execution; retake missing practical criteria in an approved environment. Neither authoring the file nor reviewing it implies learner mastery.

Next scheduled file: `SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md` (21/57). Preserve the independently verified host trust and dedicated identity; next learn to authorize the correct user public key without overwriting existing access or losing recovery. Do not start that file until instructed.
