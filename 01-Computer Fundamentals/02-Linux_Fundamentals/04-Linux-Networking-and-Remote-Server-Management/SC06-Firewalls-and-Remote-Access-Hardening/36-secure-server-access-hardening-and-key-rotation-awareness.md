# 36 — Secure server access hardening and key rotation awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC06-Firewalls-and-Remote-Access-Hardening/`  
**Scheduled file:** 30/57 (original lesson number 36)  
**Study estimate:** 2–3 hours, excluding VM preparation, recovery and prerequisite revision.

## 1. Purpose and learning outcomes

Imagine that you have a remote Linux workstation containing datasets, model artifacts and a private notebook. You can connect over SSH. But what happens if an old engineer's key remains authorized, a laptop is stolen, an administrator disables passwords before checking key access, or an SSH server configuration change prevents everyone from logging in?

Hardening means reducing avoidable security risks while preserving the legitimate functions of a system. Secure administration must protect both confidentiality and availability. A server that blocks all access is not necessarily a successfully hardened server.

By the end of this lesson you should be able to:

- Explain least privilege, defense in depth, authentication, authorization and management access continuity.
- Inventory SSH exposure, account access, effective server configuration and authentication dependencies.
- Reason about root login, public-key authentication, password and keyboard-interactive methods, user/group restrictions and forwarding controls.
- Distinguish user keys from server host keys and explain their respective rotation and revocation procedures.
- Plan a minimal, recoverable SSH configuration change, validate it and independently test new access.
- Rotate a disposable user key without removing the only working access path; verify both replacement acceptance and old-key rejection.
- Interpret scoped logs and identify when to stop, restore or escalate.

**Scope:** foundational remote-access hardening and credential lifecycle awareness, with optional admitted VM exercises. Firewall rule changes belong to lesson 37. Enterprise privileged access management, SSH CA infrastructure, centralized identity systems, automated fleet-wide rotation and incident forensics are deferred. No public server, real secrets, paid APIs or GPU are required.

## 2. Prerequisites and learning method

| Earlier curriculum | Reuse here |
|---|---|
| Stage 0 networking and security (`13-Computer-Networks-and-Internet-Fundamentals/`, `14-Computer-Security-Privacy-and-Reliability/`) | TCP/IP, trust, authentication, authorization, least privilege |
| `00-Stage-1-Overview/` | Authorized lab, recovery, evidence and mastery gates |
| Modules 01–03 | Bash quoting and exit status; users/groups, sudo, file modes, systemd, logging, backups and evidence redaction |
| SC01 and SC02 | Interfaces, routes, TCP ports, process ownership and bind addresses |
| SC04 lessons 17–21 and 27 | Verified host identities, key pairs, agents, authorization, client profiles and troubleshooting |
| SC05 lessons 22–26 | File-transfer dependencies, private tunnels and ongoing remote jobs |
| [Lesson 28](28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | Network policy, firewall ownership, IPv4/IPv6 and management access |

Before proceeding, explain why a reachable TCP port is not proof of authorized access; identify the private key's location and the purpose of `known_hosts` versus `authorized_keys`; demonstrate a verified lab SSH login or mark the practical prerequisite pending. If you cannot explain a key fingerprint, revise lessons 17–20.

Learning sequence: understand the threat → inventory current access → predict effective policy → plan one change → validate → test independently → rehearse rotation → review evidence. Do conceptual work first. Do not assume that completing earlier reading establishes practical competency.

## 3. Threats and defense in depth

An attack surface is the collection of paths through which a system can be interacted with or attacked. Every unnecessary listener, exposed administration interface, overprivileged account and obsolete credential increases the number of paths to protect.

| Risk | Appropriate control | What the control does not prove |
|---|---|---|
| Unneeded public service | Private binding and restrictive network policy | Application correctness |
| Password guessing | Approved strong authentication and limited exposure | Protection from stolen private keys |
| Root account directly accessible | Named non-root administrators and restricted sudo | A non-root user cannot escalate through a vulnerability |
| Impersonated SSH server | Independently verified host fingerprint | Legitimate user authorization |
| Former engineer retains access | Credential inventory, revocation and access review | Existing sessions have ended |
| Vulnerable software | Supported release, trusted security updates | Every vulnerability is eliminated |
| Configuration error | Validation, console access, rollback and fresh tests | Syntax check proves access continuity |

A firewall restricts network paths, not the identity or business intention of a user. SSH authenticates the host and user and protects traffic in transit; account policy and filesystem access determine subsequent operations. The application has its own access controls. These layers complement each other.

```text
Authorized engineering client
  |  known server identity + user credential
  v
Private lab network / external network policy
  v
Host firewall (lesson 28)
  v
SSH listener / sshd
  |  encrypted transport; verify host key on client
  |  authenticate user; apply account and key policy
  v
Named non-root account
  |  filesystem permissions, approved sudo, session restrictions
  v
Required workload / private authenticated service

Separate hypervisor console ---> recovery even when SSH is unavailable
```

A private IP address is not proof of trust. A compromised peer on that private network may still be dangerous. Keep all controls proportionate to the workload and documented authorization.

## 4. Least privilege and account management

Authentication answers “who is this?” Authorization answers “what may this identity do?” Least privilege means granting only the actions and access necessary for an assigned responsibility, for the required duration.

For example, a data engineer who needs to upload a dataset does not automatically need root access, the ability to change SSH configuration, or permission to read another user's experiment data. An ML engineer may require a shell, tmux and a private notebook tunnel; those requirements do not imply unrestricted sudo or remote port publishing.

Use separate named accounts, review primary and supplementary groups, avoid sharing administrator credentials, and grant narrowly scoped approved sudo privileges where necessary. Keep service accounts separate from human administrators; avoid interactive access for services that do not need it. Use the system-administration module for detailed account and sudo policy. Do not create accounts or grant privileges just to complete this lesson.

**Observational; ordinary test account, on admitted server console:**

```bash
id
id -un
groups
```

These commands display identity and group information. `id -un` reports the effective user name, not all permissions. Membership of a group alone does not establish a complete authorization policy. Review the actual approved sudo rules with the administrator; `sudo -l` can list allowed operations under the current policy, may prompt and may be logged. Do not execute listed administrative commands merely to see whether they work. Account changes must preserve a tested legitimate administrative path.

## 5. SSH trust and authentication: two different key roles

Reuse the SSH connection sequence from lesson 17:

```text
TCP connection -> protocol/key exchange -> host identity verified
              -> encrypted channel + user authentication
              -> server authorization -> session/command/transfer
```

| Object | Location and purpose | Consequence of compromise |
|---|---|---|
| Server host private key | Server, protected by its administrator; proves server identity | May enable server impersonation when other attack conditions are met |
| Server host public key / fingerprint | Shared through trusted channel and pinned by client | Fingerprint is an identifier, not a secret or independent proof by itself |
| User private key | Client; signs authentication data; never copied to server for ordinary public-key login | Possessor may authenticate wherever corresponding key is accepted, subject to other controls |
| User public key | Server authorization source, often `~/.ssh/authorized_keys` | Not a private credential, but its authorization and integrity matter |
| `known_hosts` | Client trust record for host keys | Unauthorized changes can undermine server identity verification |
| SSH agent | Client-side signing service | Access to agent socket or forwarded signing may enable misuse even without extracting private key |

SSH public-key authentication proves possession of the private key by signing protocol data; the server validates the signature against authorized public-key material. A passphrase protects the private key file at rest, not the running session. A loaded agent may sign without a new passphrase prompt. A public-key signature is not an upload of the private key.

Use supported algorithms permitted by the distribution and organizational crypto policy. Ed25519 is a common choice for ordinary lab environments; some FIPS or other policy-constrained systems require another approved algorithm. Do not force legacy algorithms or override system crypto policy to make a demonstration pass. Verify the installed version rather than assuming current online manuals match your distribution.

A host-key warning is a trust failure, not a normal inconvenience. Stop and verify the actual host fingerprint through a separate authenticated channel (e.g., console) before any trust-record update. Never accept an unexpected key blindly.

## 6. Understand the server configuration before changing it

The SSH client (`ssh`) and server (`sshd`) are separate programs. Client settings usually live in `~/.ssh/config` or `/etc/ssh/ssh_config`; server settings commonly live in `/etc/ssh/sshd_config`, with included files such as `/etc/ssh/sshd_config.d/*.conf` where the distribution enables them. Editing a client configuration does not harden the server.

Server settings are directive/value pairs. Many settings use the first applicable value, but some accumulate and `Match` blocks apply connection-specific settings; always consult the local manual. An included file can be read before a later line in the main file. A `99-...conf` filename does not automatically override all earlier settings. A `Match User` or `Match Address` section can make a policy differ across accounts or source addresses. The daemon can also be started with options overriding its configuration. Socket activation may control the listening port independently of the sshd configuration. Use effective configuration, actual listener inspection and fresh authentication tests together.

### 6.1 Authentication and account directives

The following values illustrate a possible **key-only, ordinary-user lab policy**, not a universal baseline or a copy-and-paste configuration.

| Directive / example | Meaning and conditions |
|---|---|
| `PubkeyAuthentication yes` | Permit public-key authentication, subject to other authentication and authorization rules. |
| `PasswordAuthentication no` | Disable SSH's password authentication method. Other methods may still use passwords. |
| `KbdInteractiveAuthentication no` | Disable keyboard-interactive method, which on Linux may use PAM, passwords or one-time codes. Do not disable if required by MFA policy. Older releases may use an alias. |
| `AuthenticationMethods publickey` | Require public-key authentication under this applicable policy. Do not replace a mandatory multi-factor chain. |
| `PermitEmptyPasswords no` | Do not permit empty-password accounts to authenticate with the password method. Not a substitute for account security. |
| `PermitRootLogin no` | Deny direct root SSH login. `prohibit-password` is not the same: root can still use permitted non-password methods. Verify non-root administrative access first. |
| `AllowUsers learner` | Restrict applicable login names to approved patterns; illustrative single account only. Do not exclude authorized recovery, automation or administrators. |
| `AllowGroups` | Restrict eligible users by group membership; reconcile with user restrictions and deny rules. |
| `StrictModes yes` | Check relevant ownership and permissions before accepting login. Fix the actual permission problem rather than turning it off. |
| `AuthorizedKeysFile` | Identify the configured public-key file(s), often relative to the target user's home; other key sources may coexist. |

On Linux, PAM can participate in authentication, account and session processing, and account eligibility can depend on password/account expiration or directory services. Do not turn off PAM to obtain key-only access. `PasswordAuthentication no` alone cannot guarantee key-only access; assess keyboard-interactive, GSSAPI, host-based, certificate/central key sources and `AuthenticationMethods` as applicable. A strong public-key-only configuration is not necessarily MFA. A local passphrase is not automatically a second factor independently enforced by the server.

### 6.2 Session, forwarding and exposure controls

| Directive | Example and trade-off |
|---|---|
| `AllowAgentForwarding no` | Prevent SSH agent forwarding where it is not needed. Does not disable local agent authentication. |
| `X11Forwarding no` | Prevent SSH X11 forwarding where no remote graphical applications are required. |
| `AllowTcpForwarding no` | Disable SSH TCP forwarding if there is no legitimate tunnel dependency. |
| `AllowTcpForwarding local` | Permit local-type forwarding (including dynamic forwarding); not limited to a single private notebook. |
| `PermitOpen 127.0.0.1:8888` | Example restriction on direct TCP forwarding destination, only if that is the actual approved notebook endpoint. Verify literal host/port matching and effective settings. |
| `GatewayPorts no` | Keep remote forwarding listeners restricted to loopback by default under this policy. Other listener and forwarding restrictions matter. |
| `AllowStreamLocalForwarding no` | Restrict Unix-domain socket forwarding where unsupported by requirements. |
| `DisableForwarding yes` | Broadly disable SSH forwarding features; unsuitable for workflows that require them. Check supported version. |
| `LogLevel VERBOSE` | May increase authentication detail; review privacy and retention. Do not enable unrestricted debug logging. |

Forwarding controls are not a general network sandbox: a user with arbitrary shell execution may be able to run their own programs that connect to other services. A restricted transfer-only account requires additional policy and testing, not merely forwarding restrictions. Do not impose `ForceCommand`, `PermitTTY no` or a blanket forwarding prohibition on engineers without checking SFTP, tmux, remote commands and notebook needs. Preserve application authentication for a real notebook.

### 6.3 Guided policy design (paper exercise only)

Requirements: one named learner; no required password/MFA/directory authentication; one private SSH path; console-based recovery; no agent/X11 forwarding; private notebook requires TCP local forwarding to server loopback port 8888. In this hypothetical single-purpose VM, propose a key-only policy, restrict direct forwarding to the approved destination, and preserve ordinary shell/SFTP. The options above are design candidates. They require effective-policy validation and actual positive and negative tests before deployment. Do not copy them into a real machine as a block. Root restrictions must follow proof of non-root administrative access.

If an organization requires public key plus keyboard-interactive MFA, then the same proposed policy is wrong. A suitable authorized policy might require a combined authentication sequence instead. Do not weaken an existing MFA requirement merely to simplify the lab. Stop and ask the policy owner.

## 7. Reduce service exposure and maintain software

Review what is necessary before opening or closing any network path. Inspect listening sockets using lesson 08; identify the owning processes and service dependencies. A loopback listener is local to its network namespace, a private-interface listener is reachable only if the entire network path permits it, and a wildcard listener may cover unintended interfaces. IPv6 must be checked separately. Container-published ports and hypervisor/host security controls may have additional paths.

For a private AI workstation, prefer SSH via the approved management network and a loopback-only, authenticated notebook behind an approved tunnel. A file transfer uses SSH, so the service port must remain available to the authorized client. A firewall restricts sources and ports; it cannot determine whether the user's key is authorized. Do not expose a database, inference endpoint, notebook or metrics service simply to make a connectivity test succeed. Do not change firewall rules in this lesson; carry a reviewed access matrix to lesson 37.

Security updates reduce exposure to known vulnerabilities. Use supported OS versions, distribution security advisories, verified package repositories and the established package-management workflow. Version strings alone do not establish patch status because distributions may backport fixes. Schedule updates with change approval, workload impact assessment, trusted backups and planned reboot/service restart when needed. Automatic updates can affect availability; assess policy and verify actual patch state and required restart. Do not run a blanket upgrade or reboot as a lesson exercise. On an already provisioned lab, inspect installed package versions, then compare to the release-specific advisories through the approved maintenance process.

Changing the SSH port is not a replacement for authentication, firewall policy or patching. It can disrupt clients, socket activation, SELinux policy, network rules and automation. No port changes are required here.

## 8. Lab admission: isolate, authorize, recover

Use the roadmap's Tier C environment for all mutations: disposable server VM on an isolated internal virtual network, authorized client VM, non-root test account, and a working hypervisor console. A second authorized negative-test peer is optional; it is not necessary for user-key rotation. Do not bridge to a real LAN, expose a public port or introduce external routing for these exercises. Use installed packages from trusted repositories. No paid API, GPU or real dataset. The roadmap's example topology is illustrative, never copy its addresses without checking allocation and collision.

```text
Client VM (example 192.168.56.10/24)
      | private isolated virtual switch
Server VM (example 192.168.56.20/24)
      | verified independent hypervisor console
      | existing working SSH session retained
      | additional fresh connections used for tests
```

Prerequisites before **any** live mutation:

1. Explicit permission for both VMs, test account, SSH endpoint and specific intended change. No other users' keys, workloads or servers are in scope.
2. Confirm exact host identity, IP/port, interfaces, actual service unit/start method, key source(s), user and authentication requirements. Confirm host fingerprint using console.
3. Verify console access and ability to restore the VM; take a recoverable snapshot and protected targeted backups, including configuration snippets and metadata. Store backups outside directories included by sshd. Confirm disk capacity and backup readability. Snapshots can contain private keys; protect and dispose of them under the lab policy.
4. Retain one verified working management session and confirm an independent fresh legitimate login plus required approved administrative capability. A session that was authenticated before a change is not proof of new access.
5. Define expected outcome, one change, approval, maximum duration, rollback owner and known-good baseline. Do not combine a firewall change, password change and key rotation in one step.
6. Use one authentication attempt per planned positive or negative case, no password guessing or automated retries, one connection at a time (besides the preserved management session), bounded by an outer 20-second test deadline and 3-second SSH connection timeout. An interactive passphrase must be entered only into the authorized client/agent terminal. Never use actual company credentials.

Do not proceed when console access, backups, account authorization, policy ownership, effective key source or recovery capability is missing. Do not perform mutations on the primary PC, shared container, managed cloud VM, corporate server or WSL host. If a compatible VM is unavailable, complete the simulation and explicitly mark live hardening and rotation pending.

### Safety classifications

| Operation | Class | Main risk and guardrail |
|---|---|---|
| `id`, `ss`, `systemctl show`, local package queries | Observational | Limit output and redact host/account details; do not elevate unless necessary. |
| `sshd -t`, `sshd -T`, scoped journal inspection | Observational, sometimes privileged | Run only on authorized console; validate exact service config, protect output. |
| Key generation and `ssh-add` | Local state-changing, ordinary user | New disposable paths, protected passphrase, dedicated agent, bounded lifetime. |
| New SSH connection and fixed `id -un` | Active remote execution | Verify host identity, known endpoint, no forwarding, one bounded attempt. |
| `authorized_keys` edit / server config edit | State-changing; server configuration privileged | Console and snapshot, exact key/file, preserve current access, staged edit, review. |
| Daemon reload or restart | Privileged, potentially disruptive | Only approved admitted VM, one change, actual unit, validate first, verify after, recover if needed. |

## 9. Read-only baseline inventory

Run commands in the explicitly authorized environment, not on unrelated systems. Use `command -v` to identify missing tools; inspect `man sshd`, `man sshd_config`, `man ssh`, `man ssh_config`, `man ssh-keygen` and local utility help. Record distribution, kernel and client version, not private IP/host data in published notes.

**Client or server console, as appropriate (observational):**

```bash
cat /etc/os-release
uname -r
command -v ssh
command -v sshd
ssh -V
```

`ssh -V` reports the client version, normally via stderr. Missing executable is an environment limitation, not evidence of an insecure server. On Ubuntu/Debian inspect `dpkg-query -W openssh-server openssh-client` on the appropriate host; on RPM-based systems inspect `rpm -q openssh-server openssh-clients`. Package names vary. Installed packages do not establish service state.

**Server console (observational):**

```bash
ss -ltn
systemctl list-unit-files 'ssh*' 'sshd*' --no-pager
systemctl list-sockets --all --no-pager
```

Inspect only relevant authorized SSH entries. `ss -ltn` shows TCP listeners, not all service permissions. `systemctl` commands need a functioning systemd manager. `ssh.service` is common on Ubuntu/Debian; `sshd.service` is common on Fedora/RHEL; `ssh.socket` or other units may be used. Set the exact service name after verifying the unit and startup mechanism. For a confirmed ordinary active `ssh.service` on a lab VM, for example:

```bash
SSH_UNIT=ssh.service
systemctl show "$SSH_UNIT" -p LoadState -p ActiveState -p CanReload -p FragmentPath -p ExecStart
systemctl status "$SSH_UNIT" --no-pager -n 10
```

`SSH_UNIT` is a lab-only shell variable, not a detection script. Replace it only with the inventoried unit. The output may expose paths/arguments; retain only the relevant fields. `CanReload=yes` is not proof the operation is risk-free. If socket activation or nonstandard config/startup is present, obtain an instructor-approved activation plan rather than using the generic reload example. On systems without systemd, use the documented service manager or mark this exercise pending.

From console identify actual user and key paths. For the simple lab with a default home-directory key file, as the **test account**:

```bash
stat -c '%a %U %n' "$HOME" "$HOME/.ssh" "$HOME/.ssh/authorized_keys"
ssh-keygen -lf "$HOME/.ssh/authorized_keys"
```

Only execute if the file exists and is the approved key source. The second command lists fingerprints of parseable public keys; inspect warnings and confirm actual authorized-key lines, including options, with the administrator. File fingerprints are not a complete key inventory for multiple key sources. Conservative modes are 700 for `.ssh`, 600 for `authorized_keys` and private keys; ownership and protection from unauthorized writes along the relevant paths matter. Do not recursively chmod the entire home directory. Account key permissions, SELinux labels, ACLs and central authorization sources require appropriate handling. Do not disclose private keys, key comments containing identities or raw production logs.

## 10. Validate server configuration and interpret effective policy

**Privileged observational checks**, admitted server console only. Confirm the actual daemon configuration file and startup overrides first. For an ordinary OpenSSH daemon using the default configuration and no additional overrides:

```bash
sudo sshd -t
rc=$?
printf 'configuration_test_exit=%s\n' "$rc"
```

`-t` checks configuration validity and host-key sanity. A successful check often produces no output. Nonzero status requires investigation; stop before applying. Missing privileges, host keys or runtime directories can cause errors; do not create arbitrary system directories or keys to suppress them. A valid syntax can still lock out all legitimate users.

```bash
sudo sshd -T
```

`-T` prints effective settings and performs validation. Review only relevant values privately. For a `Match` policy, supply connection context. The following command is an **illustrative** context for the example topology, not an automatically discovered target:

```bash
sudo sshd -T -C user=learner,addr=192.168.56.10,host=client.lab.test,laddr=192.168.56.20,lport=22
```

Here `host` represents the client hostname as used in the server's matching context, not the server name. Substitute verified test values and include any additional relevant context supported by the installed version. Compare each permitted account/source and required denied case. If the actual daemon uses `-f` or command-line overrides, perform equivalent validation with the verified config/options (seek instructor help). A successful `-T` is not a query of live daemon memory; it evaluates configuration supplied to that invocation. It cannot prove firewall reachability or actual authentication.

**Illustrative output only (selected fields):**

```text
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication yes
permitrootlogin prohibit-password
allowtcpforwarding local
```

Interpretation: password method is off, but keyboard-interactive remains available subject to other policy. Root is not completely prohibited. Local-type TCP forwarding is allowed subject to restrictions. Before declaring any access policy correct, inspect `AuthenticationMethods`, user/group restrictions, key source, forwarding destinations and relevant `Match` context. Do not infer effective key-only policy from the first two lines.

## 11. Guided safe hardening change: one reviewed directive

This is an **expected workflow, not an executed result**. Use an instructor-prepared Tier C VM with an active, ordinary reload-capable OpenSSH service, default configuration path, verified key access, and no agent-forwarding dependency. If the effective policy already forbids agent forwarding, record that no change is necessary; do not turn it back on. A new change is optional until all prerequisites are verified.

1. Record baseline: authorized access matrix, service/listener, current effective config, verified host key, account and existing session, and the current agent-forwarding policy. Confirm the old key works in a new connection. Note the precise client and test account.
2. With the instructor, identify the authoritative configuration file and include ordering. Make a protected backup of the file and any affected include(s), preserving ownership, mode, ACLs and security context; verify snapshot recovery. Use the approved console editor or `sudoedit` on the exact existing file, not a broad shell script. Review a staged copy first. Never place backup files where an `Include` glob will parse them. Make only the intended edit: set the applicable `AllowAgentForwarding no` for the permitted test account or lab-wide policy as approved. If a new snippet is needed, verify its ordering and context first; do not add duplicate conflicting directives. Do not change authentication, root login, ports or firewall in the same step.
3. Validate with `sshd -t` and `sshd -T -C ...` using the actual settings. Compare to baseline; the intended effective difference must be explainable. If other critical settings changed or syntax fails, restore the backup before any reload. No speculative changes.
4. Only when the verified active unit supports and documents reload, and console access is still available, use the following **privileged state-changing** command on the server. `SSH_UNIT` must still refer to the confirmed unit from section 9. Do not substitute `reload-or-restart`.

```bash
sudo systemctl reload "$SSH_UNIT"
rc=$?
printf 'reload_exit=%s\n' "$rc"
```

A reload requests service-specific reconfiguration. `systemctl daemon-reload` rereads systemd unit definitions, not sshd settings. A restart stops and starts a service and may disrupt existing connections or access. Some service arrangements need a different supported procedure; if reload is unavailable or fails, stop, do not automatically restart. Consult the distribution/instructor with console recovery. Do not assume an old session always survives reload.

5. Inspect service and listening endpoint again. Establish a **fresh verified SSH connection** with multiplexing disabled as in section 12, confirm expected `id -un`, required authorized administration and needed remote service workflows. Verify that the effective setting and actual restrictions agree. For optional direct enforcement test of the chosen agent-forwarding change, use a dedicated synthetic agent on the client and one bounded test of the approved account: request forwarding explicitly in a disposable test connection and inspect only whether `SSH_AUTH_SOCK` is set on the remote session (no value or keys). Use a clean remote session with no pre-existing agent environment; an unset variable is supporting evidence, not proof of all policy. If the remote environment is customized or no agent exists, mark the behavioral test pending. Never forward a real agent or use its signing ability for other hosts. Test relevant policy-denied access only within the approved fixture; if unable to verify, record the limitation. Do not prove root restrictions by trying root credentials without explicit authorization.
6. If any unexpected result, failed new access, altered listener, wrong identity or workload regression occurs, retain console access, stop tests, restore the exact known-good configuration from the protected backup, validate, apply through the approved recovery method and verify fresh legitimate access. If restoration cannot be verified, escalate or restore the disposable VM snapshot. Keep the existing management session until recovery or intended outcome is independently verified.

The broader key-only and root-login policy in section 6 remains a design exercise. Apply such changes only after separate approval, confirmation of all authentication dependencies, a tested independent non-root administrative path and recovery readiness. No default-security weakening is permitted as a shortcut.

## 12. Credential inventory and fresh authentication test design

A credential lifecycle is the sequence of creation → controlled distribution → authorized use → review → rotation/revocation → disposal. Rotation changes an active credential; revocation removes its authorization or trust. Generating a new key is not rotation completion. Deleting the old local private file does not revoke copies elsewhere or remove authorization on servers.

Inventory each key with owner/role, fingerprint, creation date, approved destination/account, key source, purpose, access restrictions, review/expiry policy and revocation status. Do not collect private key material or passphrases in the inventory. Use synthetic labels for portfolio notes. Rotation frequency depends on organization policy, exposure and credential type; there is no universal fixed schedule. Lost devices, suspected compromise and offboarding need prompt action. Avoid sharing a single key across unrelated accounts and environments because revocation then affects more workflows.

A test of a specific key must exclude fallback identities and connection reuse. A second terminal can still reuse a multiplexed master connection; the server then need not authenticate again. `IdentitiesOnly yes` limits which configured identities are offered, but multiple identity files can still be configured. `BatchMode yes` suppresses interactive prompts; it does not by itself restrict authentication to the intended method. An encrypted key requires an approved loaded agent or interactive passphrase.

### 12.1 Prepare single-identity test profiles

Reuse lesson 19's private configuration and pinned `known_hosts` file. On the client in a new private workspace (roadmap `$LAB_DIR`, created and verified as described in its lab setup), prepare **two separate mode-600 config files**, `rotation-old.conf` and `rotation-new.conf`, each containing only one explicit identity. Use verified paths, account and port. The following is a **template**; replace bracketed values before use. Do not modify original production/client configs. Do not attach certificates or use an alternate key provider for this simple lab.

```sshconfig
Host lab-server
    HostName <verified-private-server-address>
    Port <verified-port>
    User <verified-test-user>
    UserKnownHostsFile <absolute-path-to-verified-lab-known-hosts>
    StrictHostKeyChecking yes
    IdentityFile <absolute-path-to-one-lab-private-key>
    IdentitiesOnly yes
    PreferredAuthentications publickey
    PubkeyAuthentication yes
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    GSSAPIAuthentication no
    HostbasedAuthentication no
    BatchMode yes
    ForwardAgent no
    ControlMaster no
    ControlPath none
    ControlPersist no
    ClearAllForwardings yes
    UpdateHostKeys no
    ConnectTimeout 3
    ConnectionAttempts 1
```

Use only the old test key in the old profile and only the replacement in the new profile. Inspect the actual effective client settings and verify exactly one intended identity file, no certificate file or matching `-cert.pub`, no unintended proxy/remote command/forwarding and correct host trust. If the installed version rejects a directive, use an instructor-approved equivalent; never remove host checks to achieve compatibility. `-F` selects the dedicated config; `ControlPath none` disables sharing of a master connection; `PreferredAuthentications publickey` constrains attempted methods; `UpdateHostKeys no` keeps this lab's pinned trust record stable. Do not change the normal client's trust policy.

```bash
ssh -F "$LAB_DIR/rotation-old.conf" -G lab-server
```

Review privately. Repeat with the new profile when its key has been created. This is an offline effective-configuration inspection, not a login or proof of access. For the simple lab, use a dedicated child agent (`ssh-agent bash`) and load **only** the relevant passphrase-protected key for each test; `ssh-add -l` should identify that key. Exit that agent shell after the case. Do not unload identities from a shared agent. With `BatchMode yes` and an encrypted key that is not available to the agent, failure is not evidence of server revocation.

### 12.2 Bounded fresh login

For the old-key baseline, in the dedicated agent shell after loading the old key, run on client:

```bash
timeout 20 ssh -F "$LAB_DIR/rotation-old.conf" lab-server 'id -un'
rc=$?
printf 'fresh_login_exit=%s\n' "$rc"
```

Expected on successful authorized login: actual test account name and status 0. The fixed remote command is observational, but initiating SSH is an active remote operation and generates authentication logs. `timeout` is GNU coreutils; 124 normally indicates deadline exceeded. SSH commonly uses 255 on connection/authentication failures; remote commands can also return 255. Failure alone is ambiguous. Review scoped logs and client diagnostics to establish which key was offered, whether it was rejected and why. Do not confuse key-loading failure, host-key failure or network timeout with verified revocation.

For new-key tests use the identical command with `rotation-new.conf` in a separate dedicated agent shell containing only the new key. If an account requires MFA, this single-key-only test profile is intentionally unsuitable; preserve MFA and use an approved test protocol instead. No live test of a real compromised credential.

## 13. Guided user-key rotation in disposable lab

This is routine rotation of a **non-compromised synthetic key**; suspected theft requires the incident response in section 14. Do not perform simultaneous daemon policy edits. Use a lab account whose only authorization source is the reviewed test `authorized_keys` file. If certificates, multiple files, `AuthorizedKeysCommand` or directory-managed keys are active, adapt through the administrator and mark the simple live exercise pending. Confirm the server and client have passed admission; old working session and console remain available throughout.

### Step A — Baseline and new key generation

Identify the old key and its fingerprint with `ssh-keygen -lf` on the actual old `.pub` file. Establish the old-key positive baseline using section 12. Verify the existing account identity and record the approved old public-key fingerprint. On the client, generate the new key at a **unique** path, not overwriting the old one. This Bash block assumes `$LAB_DIR` is already a verified private directory and Ed25519 is allowed by local policy. Otherwise stop and seek the approved alternative.

```bash
(
    umask 077
    : "${LAB_DIR:?Set and verify the private lab workspace first}"
    key_dir=$(mktemp -d "$LAB_DIR/rotation.XXXXXXXX") || exit 1
    ssh-keygen -t ed25519 -f "$key_dir/lab_new" -C 'lab-rotation-new' || exit 1
    stat -c '%a %n' "$key_dir/lab_new" || exit 1
    ssh-keygen -lf "$key_dir/lab_new.pub" || exit 1
    printf 'Use this new private-key path in the test profile: %s\n' "$key_dir/lab_new"
)
```

Enter a test passphrase interactively, not on the command line. `mktemp -d` creates a unique directory; `umask 077` reduces default exposure. The subshell prevents unrelated shell settings from being changed. Verify private key permissions and record only the fingerprint and local path privately. Do not print or upload the private file. Do not run this block repeatedly; if it fails, inspect only its own new directory and clean up after approval.

### Step B — Add new authorization while preserving old

From the trusted console or previously verified SSH workflow in lesson 20, install **only the new public key**, under the approved test account. Verify the fingerprint through the trusted path. Preserve any existing key options relevant to the same role; a new unqualified key could accidentally broaden access. In this lab use the simple known `authorized_keys` file. Back it up to a private directory outside configured key/config paths, with metadata preserved, and record its baseline. Use the test account's approved editor workflow to stage the addition; inspect the exact full line and compare to old file, preserving unrelated entries, comments, modes, ownership and security context. If using a staged replacement, create it privately on the same filesystem and use the approved atomic replacement procedure that preserves required metadata and context. Avoid concurrent edits and check actual key file type/path. Do not use an indiscriminate text replacement or append through a shared administrator shell. No `authorized_keys` overwrite.

Ordinary public-key file changes are typically consulted for subsequent authentication without reloading the daemon. Verify the actual configured key source and installed behavior; a centralized source may have propagation/cache differences. Do not restart sshd as part of routine key-file rotation.

### Step C — Prove replacement access before retirement

Update only the new test profile's `IdentityFile` with the exact generated path. Launch a dedicated agent shell on the client (`ssh-agent bash`); in it load the verified new private-key file with `ssh-add -t 600 /actual/private/lab/key/path` (substitute real lab path; never use a production key). `-t 600` requests a ten-minute lifetime; agent and policy may impose other constraints. Inspect `ssh-add -l`, check the new fingerprint, run the bounded fresh-login test for `rotation-new.conf`, and exit that shell when done. Confirm correct account, server-side authentication log if available, and authorized workflow/privileges. Check a new session can perform required harmless operations; no privilege expansion. If the old key is the only usable path, **stop** and restore the baseline if needed. Do not remove it.

### Step D — Retire the precise old authorization

On console confirm the replacement works and the old entry is uniquely identified by key material/fingerprint, not by comment or line number alone. In the approved test authorization file, remove exactly the obsolete public-key entry (and any duplicate authorization of that same key in the admitted scope). Preserve other keys and restrictions. Use a protected backup and staged review as in step B; do not delete the whole `authorized_keys` file. Verify current ownership/modes and correct file contents before concluding the edit succeeded.

### Step E — Independently verify revocation

Use the isolated old-key profile and a dedicated agent containing the still-usable **synthetic old private key** only. Do one fresh, bounded login test; ensure host identity is still verified. Expected: old key offered and authentication denied under the intended policy. Review actual client/server evidence as available. Then repeat the new-key positive case using its dedicated profile and agent. Confirm console and retained session are still available. An unexpected old-key success indicates remaining authorization, alternate authentication, a certificate, a reused connection or wrong target; stop and investigate, do not report a pass. An old-key timeout or an agent that cannot sign is inconclusive, not a negative authentication test. Remove old key material from test clients/agents after the negative check and according to lab disposal policy. Exit dedicated agents; don't use `ssh-add -D` on a shared agent.

| Phase | Old key, fresh login | New key, fresh login | Expected interpretation (not executed) |
|---|---|---|---|
| Baseline | Accepted | Not yet provisioned | Known-good access exists |
| Overlap after addition | Still authorized | Accepted | Replacement path independently established |
| After old retirement | Rejected specifically at authentication | Accepted | Revocation and continuity supported for tested account/path |

Retirement does not terminate previously authenticated sessions. Closing a client agent does not revoke server authorization. When all required fresh tests pass, end only your preserved lab session and clean up owned test credentials and services as approved. Do not terminate an ongoing workload simply to remove a test key. Record any residual sessions or downstream access requiring separate review.

## 14. Compromised credentials and effective revocation

Routine rotation allows a controlled overlap between old and new credentials. Compromise changes the priority: minimize the time an attacker can use the stolen credential while preserving an independently trusted recovery path. Do not continue treating the compromised identity as a safe fallback or delay urgent containment for a routine lab sequence.

If a private key, agent socket, client device or account is suspected compromised:

1. Stop using that credential from the affected device. Notify the authorized incident owner and use a separate known-clean administrative path or console. Preserve relevant evidence before destroying anything.
2. Identify all accounts, hosts, key sources, certificates and automation authorized by that key. A fingerprint is useful for correlation; comments and filenames alone are not reliable identity.
3. Revoke through the authoritative source(s). Where configured, OpenSSH supports `RevokedKeys` with a public-key list or Key Revocation List (KRL). Central key/certificate policy requires the approved administrator; do not invent a revocation configuration. An unreadable configured revocation file can cause all public-key authentications to fail. Changes need validated, recoverable, atomic publication under the applicable policy.
4. Review active sessions, tunnels, forwarded agents, newly created credentials and other access tokens. Revocation normally prevents subsequent authentication, not operations on already authenticated sessions. Containment or termination of identified affected sessions is a separate authorized response; avoid indiscriminate process killing.
5. Generate a replacement on a trusted system when approved, validate access and verify rejection of the retired identity using appropriate safe evidence. Do not deliberately reconnect with a genuinely stolen key. For learning, perform negative tests only with synthetic keys.
6. Assess possible data access, persistence and system modification. Credential rotation does not establish that a compromised host is clean. Escalate for deeper incident response, recovery or rebuild if necessary. Never roll back by silently reauthorizing a suspected stolen key.

A private key is an authentication secret even if passphrase-protected. A lost laptop may also hold sessions, API keys or stored data. SSH key rotation alone does not address those other credentials. Keep this lesson at awareness level; detailed security incident investigation belongs to later engineering studies.

## 15. Server host-key rotation awareness

A user key authenticates a user to a server; a host key authenticates the server to a client. Rotating the user key does not change the server fingerprint. Rotating the host key affects the clients that trust that server, including automation and transfer jobs.

**Illustrative planned host-key migration:** inventory the host key algorithms, client trust stores and dependent workflows; use the independently authenticated console to identify the replacement public key and fingerprint; communicate the approved change through a trusted channel before migration; validate server key permissions and effective `HostKey` configuration; plan a supported activation and rollback; update only the intended pinned host records using an approved trust procedure, verify the actual negotiated key and fresh access, then retire obsolete keys according to policy. Depending on algorithms, clients and infrastructure, a staged overlap may be possible. Do not assume every client supports automatic key updates or that all keys of a server are represented by a single fingerprint.

For read-only fingerprint inspection on an authorized server console, where the default Ed25519 host public key exists and is actually in use:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The expected result includes the key size/type and fingerprint. Compare the actual public key associated with the configured host key and the negotiated algorithm; inspecting an unrelated file proves nothing. The `.pub` suffix is public material; never display the host private key. On the client, `ssh-keygen -F` can locate a host record in an explicitly selected known-hosts file, including hashed entries where supported. For nonstandard ports, the lookup token is normally `[hostname]:port`; aliases and `HostKeyAlias` may affect the actual lookup. Verify the intended token and identity first.

Do not use `ssh-keyscan` alone to authorize a replacement; a network-discovered key does not prove who supplied it. Do not remove all trusted host records or use `StrictHostKeyChecking=no` to fix a changed key. A planned replacement and an unexpected mismatch must be handled differently. If a host private key is suspected stolen, use trusted recovery and incident handling; do not restore trust in that key merely to regain access. This lesson does not generate or replace actual server host keys. Full host-key migration and enterprise trust distribution are outside scope; explain the workflow and mark unperformed live host-key rotation as awareness only.

## 16. Access logs, diagnostics and independent verification

An access control is useful only when its intended outcome can be verified. Record the time of each bounded test in UTC. On the admitted lab server, use the exact SSH unit selected earlier and inspect a small time window, not the entire journal. Depending on the local policy, the following command may need approved privileges:

```bash
journalctl -u "$SSH_UNIT" --since '-5 min' --utc --no-pager -n 30
```

`-u` selects a unit, `--since` sets a time filter, `--utc` formats timestamps in UTC, `-n 30` limits the returned messages and `--no-pager` avoids interactive paging. If the daemon's logs are routed to an auth log or a different service/identifier, use the approved scoped equivalent. A missing log entry may mean incorrect filter, clock mismatch, routing, permission or retention limits. Do not assume no attempt occurred. Key acceptance/failure log detail depends on installed version and log level. Correlate timestamp, test account, endpoint and offered fingerprint where available. Keep only sanitized excerpts; logs can contain sensitive infrastructure and identity information.

**Illustrative evidence, not observed output:**

```text
T0  old credential -> accepted publickey, test account, fingerprint OLD
T1  new credential -> accepted publickey, same account, fingerprint NEW
T2  old credential -> rejected publickey, same account, fingerprint OLD
T3  new credential -> accepted publickey, same account, fingerprint NEW
```

This supports rotation for the specific tested path if each case was a fresh session and only the intended key could authenticate. It does not establish global revocation on untested hosts or termination of existing sessions.

| Observation | Possible causes | Safe next evidence/action |
|---|---|---|
| TCP refusal | No listener, rejecting policy, wrong port | Confirm inventoried endpoint and server listener/actual service. |
| Connection timeout | Route, filtering, delay, unreachable peer | Reuse route and scoped network-policy inspection; do not disable firewall. |
| Host-key mismatch | Rebuild, authorized rotation, wrong target, impersonation | Stop; independently verify host identity before any trust update. |
| `Permission denied (publickey)` | Wrong identity, revoked key, bad ownership, account policy, key source | Verify key offer and relevant server log; distinguish client signing failure from server rejection. |
| New key works only in the existing terminal | Multiplexing, agent fallback, old session | Use dedicated profile/agent and a genuinely new connection. |
| Old key still works after removal | Other authorization sources, duplicate entry, certificate, fallback, wrong host | Stop; audit actual key source and authenticate with only the intended synthetic key. |
| Syntax test passes but new SSH fails | Effective policy, Match context, socket activation, auth dependency, firewall | Use console, compare effective settings and baseline; roll back safely. |
| Login succeeds but notebook tunnel fails | Forwarding policy, wrong destination, absent listener | Compare approved requirements with effective forwarding restrictions and destination health. |

When a configuration is invalid or recovery fails, stop rather than repeatedly attempting changes. Use the preserved console, approved backup and responsible owner. For a routine failed change, restore only the affected known-good files and metadata, verify syntax, activate through the approved method and prove fresh authorized access plus required service behavior. For a compromised credential or compromised host, seek a trusted recovery path instead of restoring insecure authorization. If restoring a VM snapshot, recognize that it may restore obsolete credentials and stale workload data; the lab owner must verify the resulting access policy and remove affected secrets.

## 17. Engineering applications and trade-offs

| Engineering discipline | Practical use of this lesson |
|---|---|
| Software/backend engineering | Keep remote debug endpoints private; separate network access from application authorization. |
| Data engineering | Grant dataset transfer accounts only necessary paths and rights; rotate credentials without breaking transfer workflows. |
| DevOps/SRE/platform engineering | Review changes, preserve console recovery, validate effective policy, prove new access and track exceptions. |
| ML/MLOps | Protect remote training jobs, artifacts and experiment environments; avoid unnecessary daemon/service changes during workloads. |
| GenAI/AI agents | Use limited service identities, private inference endpoints and independent authorization for tool actions; never hand an agent broad administrative keys just for convenience. |
| AI infrastructure/cloud engineering | Coordinate host rules with cloud/network controls, workload identity and secure fleet management in later modules. |

A tighter allowlist reduces exposure but requires accurate account and service inventory. Short credential lifetimes reduce the time a stolen credential remains useful but increase rotation and automation complexity. A passphrase and short agent lifetime protect key usage but affect unattended automation; approved machine credentials need a separate policy. Strong authentication is valuable only if recovery and availability are designed, not improvised. More detailed logs can improve diagnosis while increasing privacy and storage costs. The correct choice is based on documented requirements and independently verified risks, not the largest number of disabled features.

## 18. Independent exercises — attempt before requesting review

Complete these without copying a full answer from the guided examples. Use paper or supplied illustrative evidence if the live environment is unavailable; explicitly mark practical tests pending. No live change without Tier C admission.

1. A test workstation requires SSH, SFTP, tmux and a loopback notebook via an approved local tunnel. Draft an access matrix covering account, source, protocol, service, forwarding requirement, authorization and recovery. Identify two controls that would break the workflow if applied indiscriminately.
2. Given an effective configuration with `PasswordAuthentication no`, `KbdInteractiveAuthentication yes`, `PermitRootLogin prohibit-password`, explain whether the server is key-only and whether root login is completely disabled. Identify what additional evidence is required.
3. A company uses public-key plus keyboard-interactive MFA. A proposed hardening script disables keyboard-interactive and adds an `AllowUsers` line. Review the risks, required preconditions, rejection criteria and safe alternative plan. Do not apply the script.
4. Design a routine key migration for a synthetic data-transfer account, including baseline, exact key identification, preservation of restrictions, fresh positive and negative tests, and rollback. Explain how you would prevent a multiplexed connection or other key from invalidating the test.
5. A learner removes a key and reports successful revocation after the client times out. Decide whether this is sufficient evidence and design a discriminating test.
6. A server's host key changes unexpectedly after a reported VM rebuild. Specify independent trust verification and how user-key rotation differs. Do not remove the existing trust record until independently verified.
7. A laptop with a production user key is suspected stolen. Prepare an incident-escalation and credential-scope checklist. Explain why deleting the local private file, removing one server authorization, or closing one SSH session alone is insufficient. No real credential tests.
8. In an admitted disposable VM, independently inspect the actual key source and effective policy for the test account, and demonstrate a fresh authorized login. If approved, repeat routine rotation on a new synthetic key pair, including rejection of the retired key. Maintain a separate evidence log, avoid real secrets and restore the lab as directed.
9. Prepare a firewall change request for the next lesson using the approved management IP/family, actual SSH port and application requirements. Include one positive and one negative verification case and an exact recovery plan. Do not modify firewall rules yet.

## 19. Evidence, cleanup and mastery gate

Use a private evidence record; do not publish real IP addresses, full configurations, key material, passphrases, account identifiers or raw logs. Synthetic fingerprint labels may be used in shared documentation.

```text
UTC time / test ID:
Authorized lab scope and owner:
OS / kernel / installed SSH version / service manager:
Verified endpoint, key source and account (redacted):
Console and known-good access verified:
Snapshot and protected backup verified:
Baseline effective policy and intended change:
Operation classification / expected result:
Actual command exit status and sanitized observation OR pending:
Fresh connection and intended key verified (no fallback / multiplexing):
Positive and negative results and supporting log evidence:
Observed fact vs hypothesis / limitations:
Recovery, rollback and cleanup result:
Remaining access / next action / reviewer:
```

Cleanup after admitted exercises: verify replacement or restored legitimate access before closing the preserved session; exit only dedicated test agents, close only owned test connections and sessions, remove only obsolete test authorization and owned temporary files using the approved cleanup plan; protect or dispose of snapshots/backups under lab policy. Confirm any temporary test configuration is restored or explicitly retained by the owner and that required service behavior still works. Do not remove production key material, blanket-delete `.ssh`, or revoke the only verified administrative key. If uncertain, preserve recovery access and ask the authorized lab owner.

Proposed lesson gate (not a replacement for the formal module mastery assessment):

- Independently explain authentication vs authorization, host vs user key, passphrase vs server-enforced MFA, and firewall vs account policy.
- Interpret effective SSH settings, including password/keyboard-interactive, root, user/group restrictions, `Match`, forwarding and actual key sources; distinguish configuration evaluation from active enforcement.
- Design a minimal approved change with authorization, backup, console, validation, new-session verification and rollback; explain service reload versus restart.
- Demonstrate the admitted live inventory and configuration validation, or mark practical verification pending. If a live change is approved, record pre/post effective policy and behavioral evidence; otherwise record the no-change rationale.
- Demonstrate routine synthetic user-key rotation with verified old baseline, new-key acceptance before retirement, old-key authentication rejection and final new-key success. Record precise evidence; if environment or policy prevents execution, mark live rotation pending.
- Explain host-key migration and compromise response without unsafe trust changes; live host-key replacement is not required by this awareness lesson.
- Produce a privacy-safe record and cleanup/recovery outcome, including unresolved failures. Do not claim mastery from reading or simulations alone.

## 20. Next learning steps

The next lesson, [37 — Basic firewall rule configuration and verification](37-basic-firewall-rule-configuration-and-verification.md), uses the access matrix and recovery plan to make one minimal, independently tested firewall change in a recoverable lab. Keep the original numbering and order. Use [Lab 04 — SSH key and host verification](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) for further practice, and [Project 01 — Secure remote Linux engineering workstation](../Projects/01-secure-remote-linux-engineering-workstation.md) to integrate the verified SSH, firewall and private-service workflows. Lesson 35 later expands remote service logs and health diagnosis; advanced platform/security management is deferred.

**Core takeaway:** Hardening is a controlled engineering change, not a list of settings to apply blindly. A safe key rotation preserves a trusted path, proves the replacement works before ordinary retirement, verifies rejection of the old authorization and accounts for existing sessions and other key sources. Protect server identity independently of user identity, and never sacrifice required authentication or recovery just to get a successful login.
