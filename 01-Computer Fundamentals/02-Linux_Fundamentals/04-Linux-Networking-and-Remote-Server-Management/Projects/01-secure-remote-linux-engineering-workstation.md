# Project 01 — Secure Remote Linux Engineering Workstation

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Projects/01-secure-remote-linux-engineering-workstation.md`  
**Type:** Integrated independent practical project with guided planning checkpoints  
**Suggested effort:** 6–10 hours after prerequisite laboratories, excluding VM provisioning, remediation and independent review. This is an estimate, not a deadline or a mastery score.

## 1. Engineering brief and problem statement

A developer needs a private Linux engineering workstation for remote command execution, small file transfers, controlled background work and access to a local demonstration service. The workstation should be usable after an SSH disconnection without unnecessarily exposing services or losing authorized management access. Its owner must be able to verify which host and user are involved, change a test credential without locking themselves out, explain the permitted network paths, and restore the original configuration after a controlled security exercise.

Your task is to design, implement, test and document this workstation using a dedicated non-root test account and an isolated virtual laboratory. Treat security, functionality, recovery and evidence as separate requirements. A successful login is only one observation; it does not establish the identity of every service, the scope of every listener, the correctness of all file permissions or the durability of a job.

### 1.1 Stakeholders and operational use cases

| Stakeholder | Need | Engineering consequence |
|---|---|---|
| Developer | Access a consistent workspace remotely | Verified SSH identity, scoped profile, owned workspace and reproducible commands |
| Lab administrator | Retain control during maintenance | Independent console, preserved management access, approved change windows and rollback |
| Security reviewer | Know what is reachable and who can authenticate | Source-scoped firewall policy, explicit binding, positive and negative tests, credential lifecycle |
| Data/AI engineer | Move a small synthetic input, observe a finite job and inspect an internal service | Verified transfer, tmux reconnection, health contract and independent result validation |
| Future maintainer | Reproduce and troubleshoot the setup | Versioned sanitized templates, bounded evidence, runbook, clear limitations |

In industry these foundations support development workstations, private research machines, small data-processing environments and controlled internal service diagnostics. A real organization may use centralized identities, managed bastions, workload orchestration and stronger access policies. This project does not implement those systems. Do not use a production host, proprietary dataset, real model weights, paid APIs, public VM, GPU or public-facing notebook.

## 2. Learning objectives and prerequisites

By the end, you should be able to translate a workload requirement into an access matrix; distinguish network reachability, host authentication, user authentication and authorization; verify effective configurations; implement bounded remote operations; maintain and revoke a test key; verify a private service and a persistent terminal session; and defend an evidence-backed restoration decision. You must also know when to stop because a privilege, recovery path, tool or proof is missing.

Prerequisites are the computer systems, network and security concepts taught earlier, Module 01 shell/quoting/streams/job control, Module 02 ownership/permissions/least privilege/systemd/logging/backup, and Module 03 structured data, jq and reproducible integrity checks. Do not relearn those subjects here. Demonstrate them by explaining a small command and its exit status without relying on a copied solution. Use the stage overview for the general learning and safety contract.

| Relevant subcategory | Required reuse |
|---|---|
| SC01 lessons 01–07, 29 | Interface inventory, IPv4/IPv6 scope, routing, NSS/DNS, network configuration manager awareness |
| SC02 lessons 08–10 | Owned sockets, port tests, TCP versus UDP distinctions |
| SC03 lessons 11–16 | Bounded HTTP checks, response semantics, TLS/proxy safety and artifact integrity |
| SC04 lessons 17–21, 27 | Independent host trust, key lifecycle, aliases, quoting, remote execution, verbose diagnostics |
| SC05 lessons 22–26 | File transfer, local-only forwarding, persistent sessions |
| SC06 lessons 28, 36, 37 | Firewall policy, SSH hardening, scoped change and recovery |
| SC07 lesson 33 | Network namespace and loopback scope awareness |
| SC08 lessons 34–35 | Application health contracts and correlated remote evidence |

### 2.1 Practical prerequisite navigation

Read [the laboratory navigation guide](../Labs/README.md) first. Reuse the following laboratory workflows rather than rebuilding all their fixtures and helper programs. Complete relevant independent acceptance gates before attempting the corresponding integrated milestone. Some links in a partial checkout may refer to files not yet present; obtain the exact lesson before claiming its content has been studied.

| Laboratory | What must transfer to the project |
|---|---|
| [01 — Interface, route and DNS diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md) | Explain the actual network context and route, distinguish NSS and DNS, record limitations |
| [02 — Localhost port and HTTP endpoint testing](../Labs/02-localhost-port-and-http-endpoint-testing.md) | Identify an owned listener and application contract, distinguish bind conflict and refusal |
| [03 — HTTP status, headers, timing and TLS inspection](../Labs/03-http-status-headers-timing-and-tls-inspection.md) | Validate the response independently; preserve certificate checks if HTTPS is used |
| [04 — SSH key and host verification](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) | Fresh key-specific authentication, wrong-pin/wrong-key rejection, safe revocation |
| [05 — SCP, SFTP and rsync](../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Small checksummed round trip and staging; detailed resumption belongs to Project 02 |
| [06 — SSH tunnel to private service](../Labs/06-ssh-tunnel-to-private-local-demo-service.md) | Separately approved forwarding profile, exact bind, negative exposure and teardown |
| [07 — Remote session reconnection](../Labs/07-remote-session-reconnection-and-job-recovery.md) | Unique tmux session, one finite job, independent exit/status verification |

Lab 05 supplies a narrow transfer capability here; its full recovery experiment is not repeated. Lab 08 is useful for optional measurement reasoning but live packet capture and bandwidth saturation are not requirements of this workstation project. Read [lesson 28](../SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md), [lesson 36](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md), [lesson 37](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md), [lesson 33](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md), [lesson 34](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) and [lesson 35](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) for the security and health integration.

## 3. Requirements specification

Write your own requirements register before implementation. The IDs below are the minimum project contract; they are not a pre-filled acceptance report. Map each ID to the actual configuration, test ID and evidence path you create.

### 3.1 Functional requirements

| ID | Required behavior | Observable acceptance result |
|---|---|---|
| F01 | Discover and document approved topology and network context | Actual interfaces, addresses/prefixes, routes, resolver/NSS findings, expected listeners and account match the inventory |
| F02 | Establish verified SSH transport | Fresh connection checks the independently confirmed host key; a changed-pin simulation is rejected |
| F03 | Authenticate the dedicated non-root account using an intended key | Fresh positive login identifies correct account, one unauthorized-key attempt rejected without fallback |
| F04 | Authorize scoped work and management | Effective user/group and file permissions agree with the access plan; no unauthorized elevation |
| F05 | Configure and verify minimal network exposure | Approved SSH access survives; active firewall policy verified; scoped positive and negative peer tests and rollback evidence |
| F06 | Execute fixed remote commands and prepare a workspace | Expected account, path, marker and remote exit 7 observed; workspace ownership and modes verified |
| F07 | Transfer a small synthetic artifact securely | Expected source and destination digest and bytes match; no unexpected files or overwrites |
| F08 | Access a loopback service privately | Local-only forwarding is authorized; exact HTTP and JSON health contract verified through tunnel; direct peer exposure denied |
| F09 | Observe and recover a remote terminal session | Original session reattached after disconnect; exactly one finite job, valid ordered progress and recorded exit status |
| F10 | Diagnose and document controlled failures | Evidence discriminates wrong host, wrong key, firewall scope, unavailable service, and nonzero job status |
| F11 | Rotate and revoke a temporary credential | Replacement works before old authorization is removed; old key rejected and fresh baseline access retained |
| F12 | Restore and document baseline | Approved changes reverted, fresh access confirmed, temporary listeners/jobs/keys removed, runbook and evidence reproducible |

### 3.2 Non-functional requirements

| ID | Constraint | How to demonstrate |
|---|---|---|
| N01 | Authorization and isolation | Written scope, private switch and recovery console confirmed before tests; no unrelated targets |
| N02 | Least privilege | Ordinary user owns application/workspace; only administrator-approved Tier C operations elevated |
| N03 | Identity integrity and confidentiality | Strict host verification, protected private keys, no secret-bearing logs, unchanged production trust settings |
| N04 | Minimal exposure | Exact bind and source scope, no wildcard application listener or unapproved forwarding |
| N05 | Recoverability | Before-state, specific configuration backup, snapshot, retained known-good session, independently tested recovery |
| N06 | Resource bounds | Sequential bounded attempts, small artifacts, no real training or public network charges |
| N07 | Reproducibility | Versions, sanitized relative paths, exact test IDs, command status and evidence class |
| N08 | Maintainability | Short understandable configuration templates, rationale, runbook and owner-approved handoff |
| N09 | Evidence integrity | Independent comparisons and manifest, no invented outputs, actual vs expected distinguished |

Non-functional requirements are not optional because the functional demonstration works. A breach of identity verification, isolation, privacy or recovery admission invalidates the affected activity and requires remediation before proceeding.

## 4. Environment, permissions and resource planning

### 4.1 Required environment

Use Tier B for ordinary remote work and Tier C only for authorized privileged changes. Two disposable Linux VMs (client A and server S) are the core topology; use a third lightweight authorized peer B or instructor-prepared independent isolated source for negative firewall/exposure checks. A peer is an explicitly admitted test participant, not a target discovered on a network. A single VM or WSL/container may support local preparation, not the complete remote project. The host, real LAN, cloud management plane and other users' processes remain outside scope. Prefer an internal virtual switch; a host-only network can include the host. Confirm there is no unintended NAT forwarding, bridge, published port or external route. Install needed packages only through approved repositories before isolation; no installs to force a blocked test in a shared environment.

| Component | Minimum capabilities | Authority |
|---|---|---|
| Client A | Bash, ip, ss, getent, OpenSSH client/key tools/agent, scp or sftp, curl, jq, sha256sum, cmp, GNU timeout | Ordinary learner account; owns test keys and private workspace |
| Server S | Bash, OpenSSH server, ip/ss, test user, Python 3 mock, tmux, checksum tools, scoped service diagnostics | Test user for workload/files; lab owner for daemon/firewall and recovery |
| Negative peer B | Approved route to S, bounded TCP/HTTP test utility | Ordinary authorized peer; no privileged probing or unauthorized credentials |
| Recovery console | Hypervisor/local console independent of SSH, authorized admin and snapshot facility | Lab owner, verified before mutation |
| Firewall | One active manager (UFW or firewalld) with known baseline, appropriate backend and policy | Admin only; nftables awareness, not a second active manager |

On Linux check distribution, kernel, versions, utility variants, actual SSH service name and whether socket activation or service units own the listener. Check whether sshd configuration has Includes and Match sections; service startup options can change the effective file or bind. Do not infer manager state merely from installation. Some systemd/journal queries need authorized permissions; if unavailable, request a scoped administrator observation, not blanket journal access. A rootless container might lack network capabilities. WSL2 may have NAT, mirrored networking or additional Windows firewall/forwarding. Do not treat those as equivalent to the isolated VM lab.

### 4.2 Resource contract

Use the roadmap's small fixtures: 13-byte CSV (`id,value\n1,5\n` including terminal newline), small JSON response, finite five-step synthetic job of about 20 seconds. No artifact above 4 MiB. One request at a time, at most ten active attempts per scenario including failed attempts; narrower limits in Labs 04/06/07 take precedence. One unauthorized-key attempt per approved negative-authentication scenario; confirm lockout policy and budget before testing. Use a single foreground tunnel and an independent bounded mock lifetime; SSH connection timeout 3 seconds, fixed command external deadline 15 seconds, interactive attempts 60 seconds where appropriate (a bounded interactive window is not the workload lifetime). HTTP connection 2 seconds, transfer 4 seconds, controlled body limit 4 KiB; use the installed curl version caveat about unknown download size. Use 120-second foreground tunnel and 180-second mock deadlines with termination grace per Lab 06. Keep the workload deadline from Lab 07 (25 seconds, with termination grace); document actual elapsed time. No repeated authentication retries, scans, load tests, packet captures or traffic-control changes are needed. If a phase expires, record pending evidence and obtain approval for a new bounded phase; do not extend it invisibly.

The roadmap suggests 1–2 vCPU and 1–2 GiB RAM per guest as a starting estimate; actual guest requirements govern. With three guests that is approximately 3–6 vCPU allocations and 3–6 GiB guest RAM, excluding hypervisor/host overhead, disk and snapshots. This is not a guarantee of acceptable performance or a purchasing requirement. Check disk free space (`df -h` in the owned workspace) and snapshot space before start. If capacity is insufficient, ask for instructor-provided VMs or complete the conceptual fallback. Avoid paid services.

## 5. Architecture, trust boundaries and approved flows

### 5.1 Proposed topology (illustrative, not auto-discovered)

```text
                INDEPENDENT HYPERVISOR / LOCAL CONSOLE
                   admin → S console, backup/snapshot
                             (not through SSH)

  Client A                          Server S
  192.168.56.10/24                  192.168.56.20/24
  ordinary user                     dedicated ordinary test user
  verified lab SSH profile          sshd: approved management port
  private known_hosts   SSH TCP     active input firewall
  protected user key  ────────────> authenticated account
  local loopback L                  owned workspace / files
  127.0.0.1:LOCALPORT  ── SSH ───> 127.0.0.1:SERVERPORT (mock)
                                     tmux server / pane / finite job
                                     scoped log and result records
              \                      /
                isolated virtual switch
                           |
                    Peer B .30/24
                    authorized negative tests only

  No real LAN bridge, public ingress, external service or default
  route required for communication within the isolated subnet.
```

The sample prefix is `192.168.56.0/24`; all sample addresses must be replaced by approved inventory values if different. A private address is not proof of isolation. Loopback in A and S is distinct; namespace identity matters. The server host key authenticates S to A; the user key proves possession to sshd; account and filesystem policy authorize actions. A firewall is a network control, not user authentication. An SSH tunnel transports the client traffic securely to S but does not itself authorize a notebook or make an unhealthy application healthy. Local port binding and application authentication remain separate controls.

### 5.2 Component responsibilities

| Component | Input | Output / contract |
|---|---|---|
| Admission record | Owner authorization and topology | Exact private address/interface/port/account, permitted operations and stop conditions |
| Client trust/profile | Independently obtained host public-key fingerprint, approved identity | Fresh strict verification, no unintended proxy/jump, no agent forwarding or connection sharing |
| sshd and authorized keys | Effective daemon/account policy | Non-root key-only test access and bounded permitted commands/forwarding; actual Match context verified |
| Firewall manager | Approved flow matrix | Minimal scoped rules, unaffected baseline management, before/after and peer evidence |
| Workspace and transfer | Synthetic source, known names/digest | Private owned staging, validated copy and round trip |
| Mock service and tunnel | Verified endpoints and forwarding permission | Exact local response, no wildcard/private-NIC application exposure |
| tmux and worker | Unique session, finite synthetic script | Reattachment and durable status/log evidence within the life of the VM |
| Backup and runbook | Baseline, change plan, observed results | Recoverable configuration, owner-approved restoration and independent fresh checks |

### 5.3 Required access matrix (expected behavior)

Build your own version with actual approved endpoints privately; use labels rather than real identifying addresses in the shared deliverable. Record baseline, candidate and restored states separately. The main mock must stay loopback-only. Do not bind it to a private NIC just to make firewall behavior measurable. Use the separate instructor-prepared private-address test service from lesson 37 for the controlled firewall exercise.

| Flow | During secured configuration | Evidence |
|---|---|---|
| A → S approved SSH TCP port | Allow only as policy approves, authenticate correct account | Fresh strict SSH and `id` result |
| B → S SSH port | Denied if B is the approved excluded source for that management policy; recovery sources explicitly documented | B source/route/egress verified and bounded connection evidence, not an authentication error mislabeled as firewall denial |
| A → A loopback tunnel port | Allow only while owned tunnel exists | A exact local listener plus HTTP contract |
| A/S direct peer → S private NIC at main mock port | No main mock listener there | S listener inventory, one approved peer check |
| B or S → A private NIC at local tunnel port | No tunnel listener there | A listener inventory, one approved peer check |
| S loopback → main mock | Correct response while active | Local server-side HTTP/JSON evidence |
| A → separate private firewall-test port | Denied before scoped change, allowed only for A during change, denied after restoration | Same live test fixture throughout; positive body check and config evidence |
| B → same firewall-test port | Denied in all three phases | Verified B source and bounded negative test |
| Other flows / IPv6 / other interfaces | No unintended policy expansion | Effective config/manager and listener comparison; mark untested paths explicitly |

Do not invent a policy or assume that every baseline permits exactly these flows. Reconcile this matrix with the administrator; if the approved management policy also permits a recovery source, document it and select a genuinely excluded peer for the test. Do not remove the independent recovery path. If the required clean baseline or peer is unavailable, the relevant mandatory gate is pending, not passed by a different test.

### 5.4 Numerical reasoning (guided planning example)

A `/24` IPv4 prefix contains `2^(32-24) = 256` address values; the conventional host range in the example is `.1`–`.254`. A `/32` rule matches one IPv4 address, not the entire `/24`. Changing a rule from one source `/32` to `/24` broadens the address match to 256 possible values. It does not create 256 actual hosts, and source address matching is not proof of identity. An IPv6 `/128` matches one IPv6 address; IPv6 must be reviewed separately, not presumed covered by an IPv4 rule. For the 13-byte transfer, the theoretical payload is 104 bits (`13 × 8`); actual SSH and TCP overhead is larger, so do not infer useful throughput from this tiny copy. Five four-second workload steps imply approximately 20 seconds of sleep plus execution overhead. A successful checkpoint is different from progress logging; a finite job's exit status is different from SSH connection status.

## 6. Admission and change control: before implementation

Create a private scope record, not a public portfolio artifact. Confirm the assigned client, server, negative peer, interface names and addresses, actual SSH port, expected DNS resolution method, account permissions, host fingerprint collection channel and fallback console. Explicitly authorize each flow, fixture and mutation. The lab owner must approve every change to the SSH daemon, firewall policy or account authorization. Use the existing stage workspace contract in separate dedicated Bash shells on each guest. The following is a local preparation example only; it does not configure networking or SSH.

```bash
# Dedicated ordinary-user Bash shell; stop if any condition fails.
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Use the authorized ordinary account.' >&2
    exit 1
fi
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd -- "$LAB_DIR" && export LAB_DIR || exit 1
chmod 700 -- "$LAB_DIR" || exit 1
stat -c 'owner=%u mode=%a type=%F' -- "$LAB_DIR"
```

Record the owner/mode and path privately; only share the sanitized label. Verify that the directory is owned by your UID, a real directory, and not a symlink; keep raw evidence separate. Check utility availability read-only; a missing item must not be silently bypassed.

```bash
for tool in ip ss getent ssh ssh-keygen ssh-agent ssh-add scp sftp \
    curl jq sha256sum cmp timeout tmux python3; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s\tavailable\n' "$tool"
    else
        printf '%s\tmissing\n' "$tool"
    fi
done
```

Inventory examples below are read-only; run them only in the authorized guest and retain relevant sanitized fields. `getent hosts localhost` is an NSS lookup, not proof of a live DNS query. A real lab DNS query needs the explicitly approved resolver/name contract from Lab 01, and must not leak an invented name to external DNS.

```bash
id
ip -br link
ip -br addr
ip route show
ip -6 route show
ip route get 127.0.0.1
getent hosts localhost
ss -ltn
```

On each guest inspect the actual route to the admitted peer, route source and interface, local namespace, configured resolver method, relevant neighbor entries and manager profile where appropriate. Inspect before-state of listeners and account/group membership, home/workspace and key-file permissions, actual daemon configuration ownership and active firewall state. No blind modification to routes, DNS or interfaces. If no approved DNS service exists, use local NSS evidence plus a documented DNS fallback, and distinguish that from actual direct DNS verification.

### 6.1 Mandatory pre-change stop conditions

Stop if any of the following are unresolved: uncertain endpoint identity; unapproved target or interface; missing independent console or snapshot; no specific backup/restore procedure; no fresh known-good management login; no protected baseline session; unexpected network path or service binding; active work which cannot safely be interrupted; unknown firewall owner or conflicting rules; no approved excluded peer or unambiguous recovery owner; incompatible or absent tool; inadequate resource budget; incomplete key inventory; uncertain account policy. Do not use root, disable security controls, add broad rules, reset a firewall, edit global trust stores or reinstall credentials to force completion. Request an admitted environment; record the specific blocked gate.

### 6.2 Change record template (complete independently)

```text
change_id:
owner / authorization reference:
actual affected VM and component (private record):
requirement / expected single change:
baseline configuration and access test IDs:
snapshot and exact protected backup reference:
syntax / effective-config validation:
expected allowed and denied flows:
maximum duration / abort criteria:
independent console / retained known-good session:
rollback action, owner and verification tests:
actual result and post-change decision:
```

Keep a protected backup of the actual effective SSH configuration inputs (including relevant includes), authorized-key file, file ownership/modes and the active firewall manager's reviewed persistent/runtime configuration where applicable. Record the scope and how the administrator will restore each item. Backups may contain sensitive configuration; never commit them to the submission. A snapshot alone is not an adequate tested recovery plan, and restoring it may lose changes since capture. Do not copy server host private keys or unrelated users' home directories into the learner workspace. Keep verified old access and console until every fresh test and rollback succeeds. Never combine a daemon change, firewall change and credential rotation into a single unreviewed transaction.

## 7. Implementation milestone A — secure remote identity and workspace

**Goal:** establish trust and least-privilege access independently. Reuse Lab 04 and lesson 36; do not blindly copy the lab's temporary credentials. Lab 04 revoked its test key, so begin with an existing authorized bootstrap identity confirmed by the administrator, or a newly approved test setup. Do not silently reauthorize a revoked key. Preserve baseline access before new authorization. Use a new project-specific key and unique comment/identifier; do not reuse personal or production credentials.

1. On S, use the trusted console to obtain the actual enabled host public-key fingerprint for the negotiated key type. On A, compare the candidate key with that independently obtained information before pinning it in a private known-hosts file. `ssh-keyscan` can collect candidates, not authenticate them. Do not use automatic acceptance, remove an unexpected pin or bypass host checking. Record method and matched algorithm without sharing actual identifying fingerprint if not approved.
2. Select a supported user-key algorithm per Lab 04 (Ed25519 where policy supports it). Generate protected key material locally under the dedicated account, passphrase interactively, no passphrase in command arguments or logs. Protect key/agent socket, use a bounded dedicated agent if needed; no agent forwarding. Install exactly the public-key authorization approved for the disposable account via authorized channel. Compare the original key file and verify ownership/modes; preserve unrelated authorization lines/options. No overwriting an existing key file.
3. Design separate SSH aliases for baseline and project identity. The sanitized template should include the actual directive names with placeholders for `HostName`, `Port`, `User`, `IdentityFile`, `UserKnownHostsFile`, `StrictHostKeyChecking yes`, `IdentitiesOnly yes`, key-only authentication, disabled connection multiplexing and agent forwarding, one connection attempt, and explicit forwarding policy. An identity can be selected by multiple config entries; use effective `ssh -G` inspection and fresh positive/negative evidence rather than assuming one key. Do not submit an executable template with live addresses or paths; supply the private runnable copy separately to the authorized reviewer. Keep `ClearAllForwardings yes` in management aliases. For the tunnel milestone use a separately approved configuration, not a weakened baseline. Confirm no ProxyJump/ProxyCommand or unintended forwarding in the effective setup.
4. With the original management session retained, establish fresh project access; verify the intended host, identity, `id` (non-root), expected group membership and `pwd`. Do not rely on a reused ControlMaster connection. Run one fixed remote command that prints a known marker and returns 7, capturing SSH exit immediately. The documented SSH status 255 can mean transport/auth failure; a successfully authenticated remote command may itself return nonzero. Separate the output, exit status and conclusion. Do not interpolate unchecked user data into remote shell commands. Use Lab 04 for exact syntax and demonstrate your own carefully scoped fixed command.
5. Test one available but unauthorized key using a separate strict profile after owner confirms attempt budget; show the host was verified, intended key offered, no fallback and rejection. Test changed-host-key simulation using a separate intentionally wrong pin, never editing the valid trust file or rotating the actual host key for this test. Preserve valid trust-file integrity; show rejection before user authentication and then fresh valid access. If the key is not available to sign, negative auth is inconclusive. Keep diagnostics private; share only necessary event and category.
6. Prepare a new private remote workspace under the test account. Verify owner, group, restrictive mode (directory 700, private files 600 as appropriate) and parent traversal. Distinguish a shared group directory policy from this private workspace; do not recursively chmod a home or change ownership of others' files. Review permitted commands and privilege policy with administrator; document what is prohibited. Demonstrate that the test account is non-root, inspect approved policy read-only with the owner, and verify a benign denied operation only if specifically authorized (e.g. access to a dedicated administrator-owned synthetic sentinel). Do not attempt to read real protected data, test privilege escalation or change sudo policy. If no approved negative permission fixture, record the limitation.

**Checkpoint A:** submit inventory, trust verification method, sanitized profile, key lifecycle and permission table, baseline/new fresh login evidence, marker/exit-7 result, negative key and wrong-pin evidence. A reviewer must independently repeat fresh positive access in the admitted VM. Leave the old recovery identity and session in place.

## 8. Implementation milestone B — hardening and firewall policy

**Goal:** implement the minimum permitted access without locking out the administrator. This is Tier C only. Read lessons 28, 36 and 37 before writing your plan. Do not copy a complete firewall or sshd configuration from a tutorial. Inspect actual state; select only the active manager. If no active UFW/firewalld manager and no instructor-admitted baseline, stop this live branch. Native nftables is awareness only unless an instructor supplies a separate reviewed exercise; do not layer independent managers or reset policies.

### 8.1 Server configuration plan and effective validation

Propose the minimum policy for the dedicated account: no root SSH login, approved public-key authentication, no unneeded password/keyboard-interactive fallback for the project account, no unneeded agent or X11 forwarding, only approved local forwarding to the exact main mock endpoint when needed, no remote/dynamic forwarding exercise. A local SOCKS request uses direct forwarding channels too; a `local` direction setting alone does not prevent arbitrary destination selection. Restrict destination via actual `PermitOpen`/authorized-key constraints and review effective behavior. These restrictions govern SSH forwarding requests, not every network action of a user with shell access; enforce the approved network and account policy separately. Verify literal destination host/address and port matching rather than assuming a DNS alias is equivalent. The private mock may use an ephemeral port; coordinate that specific destination with the owner before the tunnel phase. Keep management aliases non-forwarding. If an SSH policy change is required, the administrator selects the correct file/Match context and activation procedure; preserve authorized recovery account behavior. Do not indiscriminately apply `AllowUsers` or change global authentication for other accounts. Key authorization, filesystem permissions and daemon config all contribute to actual access.

The following examples illustrate the **validation stages**, not an executable apply plan. Run only on the admitted server console with the lab owner's approved privilege, actual daemon binary/configuration, and verified connection context. Use the installed version's documentation. Check service startup and effective settings, not just the default file.

```text
sshd -t -f ACTUAL_CONFIG
sshd -T -f ACTUAL_CONFIG -C user=APPROVED_USER,addr=CLIENT_IPV4,host=CLIENT_NAME,laddr=SERVER_IPV4,lport=SSH_PORT
```

These are placeholder commands; replace each parameter with the independently verified value using safe quoting and actual service invocation. The owner may require approved sudo to read host keys/config. `-t` checks validity; `-T` displays effective configuration, with `-C` applying connection context. Neither proves successful authentication or preserved access. Include ordering and first-value behavior matter. Prepare backup and snapshot before editing; validate intended change and compare critical effective settings to baseline; if validation fails, restore before reload. Use the distribution's approved reload mechanism only if supported and necessary; do not blindly restart a service, activate a dormant daemon, or use a guessed unit name. Preserve console and old session, perform fresh independent login and negative checks after change; stop and restore immediately on unexpected result. If current configuration already meets the required policy, document evidence and no unnecessary daemon mutation. If owner will not approve a necessary change, mark pending.

### 8.2 Firewall change exercise and enforcement

Design source/destination/protocol/port matrix from section 5 and document existing manager ownership, interfaces/zones, default action, rule priority, broad overlapping rules, IPv4/IPv6, return traffic and runtime/permanent behavior. Verify management SSH is restricted to approved sources; if policy is too broad, only the owner may correct it under a separate single-change plan with console and restoration. Do not try to lock out a peer by revoking credentials and call that a firewall test.

For the mandatory controlled rule exercise use lesson 37's separate instructor-prepared private-address service, not the main loopback API. The baseline must deny both A and B to that exact test port, allow already approved management, and allow a local service check. The administrator chooses an approved unused unprivileged port and exact interface/zone. Use an active default-deny baseline with no broad earlier allow/deny conflict. No new public exposure. Reuse the lesson 37 workflow for the actual selected manager:

- Record read-only manager status, active rules and scope. For UFW review status/numbered rules and dry-run intended rule; for firewalld review active zones, interface/source classification and runtime/permanent policy, then an explicitly reviewed runtime-only rule. Do not mix branches, blindly persist all runtime rules or flush/reset rules. If the intended rule already exists or baseline reaches the port, stop and request a clean fixture; do not manufacture a baseline by disabling protection.
- With the service confirmed alive on its exact private address, verify both A and B denied to the same test TCP port and fresh management access intact. Ensure B has verified source, route, egress and permission; a timeout with an unverified peer is inconclusive. Save the expected service body from the server-side local check.
- Prepare a rule allowing only A's exact source `/32`, approved private destination/interface or correct zone, TCP and exact port. Record the rule identifier and exact inverse operation. Administrator reviews the change, rollback and anticipated outcomes before applying one change. Use the installed version and lesson 37 to construct the actual command independently. No complete rule solution is supplied here. Do not broaden SSH to allow this separate test.
- While the same fixture remains alive, prove fresh A access and exact expected body, prove B still denied to the same endpoint, verify management via fresh SSH and inspect effective policy. Confirm no unrelated port/interface/address-family expansion. Observe scoped counters/logs if available without dumping unrelated traffic. A command returning zero is not enforcement proof; a missing HTTP response can be service failure rather than firewall denial.
- Restore the exact approved change while the fixture is still listening. Verify A and B again denied, local server check still healthy and fresh management access remains correct. Compare baseline rule structure (not volatile counters) and runtime/permanent state. Stop the owned fixture only after these tests. If a timeout or fixture expiry invalidates evidence, mark pending; never claim denied access to a dead service as successful firewall rollback.

Any actual SSH-source restriction modification must be planned and restored separately with the same safeguards. If the existing SSH policy already meets the access matrix, no artificial SSH rule mutation is needed; the separate private service change still demonstrates configuration and verification. Record the intended operational configuration before restoration and the recovered baseline separately. An isolated lab policy is not a production recommendation. Retain no permanent unintended configuration change.

**Checkpoint B:** approved change record, sanitized firewall/sshd before and candidate matrix, config validation, exact positive and negative tests and restored-state comparison, independent console and fresh access evidence. If live peer verification is unavailable, report a pending gate; paper rules do not demonstrate enforcement.

## 9. Implementation milestone C — remote engineering operations

Now integrate the workstation components with security controls intact. Reuse the same verified current identity, not the revoked Lab 04 key. If key rotation occurs later, the replacement is separately verified before retiring this project identity. The workspace must be private and unique. Do not store raw authentication logs or passwords in the working source tree.

### 9.1 Small verified transfer

Use the existing Lab 05 small-artifact method. Choose SCP or SFTP for one 13-byte synthetic CSV upload to a new remote staging path and a round-trip download to a distinct local path. Explain why this tool is appropriate and why rsync is preferable for repeated incremental workflows (full recovery is Project 02). Verify endpoint identity and permissions, actual destination filename, file count, byte count, ownership/mode and SHA-256 against a locally generated trusted manifest *before* claiming success. Compare the round trip with `cmp`, preserve source unchanged and reject partial/error output. Never copy private keys, use wildcard remote paths, overwrite valuable files or rely on an untrusted manifest's paths. No recursive sync or `--delete`.

This isolated local example establishes the fixture oracle only; it is not a remote transfer solution. Run once in the private fresh workspace, not in an existing valuable directory. `set -C` in the subshell prevents accidental regular-file overwrite. Check each operation's status.

```bash
(
    umask 077
    set -C
    printf 'id,value\n1,5\n' > records.csv || exit 1
    test "$(wc -c < records.csv)" -eq 13 || exit 1
    sha256sum records.csv > source.sha256 || exit 1
    sha256sum -c -- source.sha256 || exit 1
)
```

Independently compute the expected bytes/digest using the supplied literal fixture (or the earlier integrity lesson); never accept a manifest regenerated from an untrusted destination as a source oracle. Build your own remote commands from Lab 05. Record transfer status before further commands. A completed transfer plus matching SHA-256 establishes byte consistency relative to the trusted source, not automatic provenance or backup recoverability.

### 9.2 Private application and tunnel

Reuse the exact original loopback mock and `probe-health.sh` from Lab 06. Run the server as the dedicated ordinary account within its private workspace, with a finite deadline. Discover the actual dynamic port from owned fixture output and verify the listener with `ss` and process identity; do not assume a fixed server port, bind wildcard, or substitute a private NIC address. The separate firewall test service from milestone B must not be confused with the main API. The main fixture implements `/health`, `/unready`, `/unauthorized`, `/limited`, `/error`, `/broken`, `/echo`, `/artifact`, `/missing` per shared contract; 401 and 429 are synthetic response categories, not actual authentication/rate enforcement. No real notebook token or API secret is used.

Required health contract: completed curl transfer (exit 0), exact HTTP 200, response size within approved limit, exactly one valid JSON object with `status` equal to string `ok` and `request_id` a string. The original fixture additionally has known request ID `lab-01`; check exact expected mock result when using this fixture. For the guided parser example use a synthetic constant only; it does not establish a connection or measure health:

```bash
printf '%s\n' '{"status":"ok","request_id":"lab-01"}' |
    jq -es 'length == 1 and (.[0] | type == "object" and .status == "ok" and (.request_id | type == "string"))'
```

Check actual server-local response first, then design and use the forwarding-approved profile established in Lab 06. Independently verify exact `127.0.0.1:LOCALPORT` availability on A, strict host and user key, and server authorization for the actual loopback destination. Keep `ExitOnForwardFailure=yes`, a single local-only binding, `-N -T` and bounded foreground lifetime. Remember that the management profile clears forwarding: do not just append `-L` to it and assume it works. Inspect effective config for the separate profile and review effective sshd restrictions before connecting. The destination is S's loopback, not A's. Do not expose a wildcard, use `-g`, open a remote forward, expose a notebook directly or bypass access policy. A tunnel encrypts the SSH segment; a real application may still require HTTPS and authentication. Jupyter remains authenticated; no Jupyter installation or actual token required here.

Independently verify the SSH-owned local listener, server-owned loopback listener, successful application response via A's loopback and exact 13-byte `/artifact` if desired. Use the approved peer to verify direct attempts to the private NIC on A at the tunnel port and on S at the mock port do not reach the respective services; corroborate with actual listeners and route/egress, not an isolated timeout. Demonstrate a controlled unavailable destination by stopping only the main owned mock while tunnel is still active (or approved unused destination if planned). Verify no replacement listener reused the port, distinguish local bind setup from later channel/destination failure, and record failure without calling SSH login invalid. `ExitOnForwardFailure` does not guarantee success of later destination connections. Tear down the owned foreground tunnel and confirm listener absent and bounded request fails; confirm baseline access survives. If no approved forwarding policy, stop and record pending.

### 9.3 Persistent session and finite workload

Reuse Lab 07 `worker.sh`, `run-job.sh`, `verify-run.py` and scoped process check with unique project run directories. A fresh tmux server/socket or dedicated private session prevents collision with other work. Record server/boot context, socket, session and pane identity/creation metadata, worker and wrapper identity; do not disclose actual host identifiers. Start one 20-second five-step synthetic run, log initial progress, detach, close SSH normally and establish fresh verified connection. Reattach to the same observed session and pane; do not launch again. Use instructor observation or two terminals to coordinate within the finite job budget. If already complete when you return, verify ordered progress and final status; do not claim it was active during disconnection unless time/observations support that fact. Require evidence that the original job progressed or completed across the disconnected interval and the same session persisted. If it finished before disconnection, repeat a fresh approved attempt rather than claiming persistence evidence.

Independently validate five numbered steps, actual worker exit 0, one run identity, no duplicate job, and separate failure mode exit 7 in a new owned pane/attempt as required by Lab 07. A successful verifier of failure evidence means the expected failure was recorded, not that the job succeeded. If missing final status, classify unknown; inspect owned process state and logs without blindly relaunching. A tmux session can survive SSH closure under the correct host policy but not guaranteed logout termination policies, process failure, reboot or OOM. It is not model checkpointing. Use scoped cleanup, no `killall`, no killing a shared tmux server. Record the outcome and remaining resource use.

**Checkpoint C:** transfer manifest and round trip, listener and tunnel matrix, exact HTTP/JSON response, peer negatives, unavailable-destination and teardown evidence, session identity before/after disconnect, workload logs and actual status/duplicate guard, independent verification and targeted cleanup. Use Labs 05–07 for detailed commands; build the integrated workflow yourself.

## 10. Implementation milestone D — diagnostics, rotation and recovery

### 10.1 Troubleshoot using competing hypotheses

Use lesson 35 for bounded scoped service and authentication logs. Record UTC time window, service/unit or owned file, test ID, response ID where available, status and interpretation. Limit journal output to a small approved window and at most 30 records; record count and byte limit, avoid full journal, environment dumps, auth headers, private keys, token URLs, actual addresses and unredacted verbose traces in shared evidence. Use exact service unit confirmed by owner, no blanket privileged log access. Correlation by timestamp may be affected by clock skew; a request ID must belong to the same request/fixture. Log absence does not establish no event. The original mock suppresses routine access logging; do not claim a request-correlated server log that it does not emit. For correlation practice use the instrumented synthetic fixture from lesson 35 only as a separately approved diagnostic phase, not a silently substituted main mock. Otherwise correlate scoped listener/process/UTC observations and report missing application logs.

| Symptom | At least two possible explanations | Evidence to obtain before concluding |
|---|---|---|
| SSH fails before login | Route/port issue, host-key mismatch | Route/source, bounded port observation, verified trust diagnostic |
| Permission denied | Wrong available identity, account policy, unavailable signing key | Effective profile, approved key availability, scoped auth evidence |
| SSH works but private service fails | Forwarding policy, wrong destination, stopped app | Both listener states, local service contract, channel error |
| Peer cannot reach private test port | Firewall denial, invalid route or dead service | Confirm same live fixture locally, B source/route, policy, comparison from A |
| tmux exists but job incomplete | Workload still running, exit failure, missing result after interruption | Session/pane identity, owned worker snapshot, status file and log prefix |
| Config validation passes but new login fails | Effective Match/service context, firewall, account permissions | Effective config with actual context, actual listener, new session, console recovery |

For each incident describe symptom, expected behavior, observation, hypothesis, discriminating test, evidence and conclusion. Do not attribute a cause solely to one error code. If unexpected access or lockout occurs, abort additional probes, maintain console/old session and escalate or restore; do not improvise a broad allow rule.

### 10.2 Key rotation and revocation exercise

Rotation is a change with continuity requirements, not merely `ssh-keygen` followed by deleting a file. On the disposable test account only, inventory the current project key and baseline recovery key, policy and authorization sources (including possible `AuthorizedKeysCommand`, certificates or multiple authorized-key files). Use Lab 04 and lesson 36. The owner must approve a controlled account with identifiable authorization lines; if additional uncontrolled authorization sources exist, do not claim definitive revocation until owner resolves them. Back up precise file content and permissions securely, avoid symlink/shared access or concurrent edits. Generate replacement protected key in a new private path and install only its public authorization through the approved channel. Keep existing project and independent management access. Confirm replacement with a fresh connection using intended available signing identity, no multiplexing, no other credential fallback, correct user and fixed command result. Then revoke the exact old project public-key authorization (preserve unrelated lines and restrictions), never the recovery credential. Verify old key is still available to sign for the controlled negative test, then demonstrate fresh rejection once, separately verify replacement and original baseline/recovery access. Removing from an agent or deleting a private key does not revoke server authorization. Existing sessions are not automatically terminated by revocation; close only owned sessions after verification. Document exact before/after authorization inventory with labels rather than publishing keys, and safely unload dedicated agent identities after negative test. If wrong key/replacement fails or backup/recovery uncertain, stop and restore authorized baseline via console; do not revoke first and test afterward. Host-key migration is awareness only: a real changed server key requires an independently authenticated trust update, not a bypass. The wrong-pin test in milestone A is sufficient here.

### 10.3 Final rollback and cleanup

Complete the runbook before changes, then use it after tests. Restore each reviewed change in reverse dependency order under administrator control: stop owned workload/tunnel/private services as appropriate; validate no unrelated process affected; restore any approved daemon config change and exact firewall change, respecting lesson 37's requirement to verify firewall rollback while its test fixture is live; restore test-account authorizations to the approved baseline, retaining recovery identity; verify actual ownership and permissions, effective config and listener/rule matrix. If snapshot restoration is required, owner must evaluate data loss and preserve sanitized evidence separately first. Validate restored daemon syntax/effective config and use approved activation method if needed. Verify fresh baseline management access and console independently, no unintended wildcard/private service listener, no owned workload or tunnel left, no unexpected rule/zone/persistent difference, and test key no longer authorized. The administrator removes disposable account/key artifacts only as authorized; never delete real account access. Delete only identified owned temporary data after review per retention policy, not arbitrary recursive paths. Preserve minimal sanitized evidence and public template, protect or securely retire private backup/key material according to owner policy (file deletion alone is not guaranteed secure erasure). Close preserved session last. If any state is unknown, do not label restoration complete; escalate and mark pending.

## 11. Independent implementation tasks and test plan

The project is an engineering assignment, not a recipe with a complete solution. The previous laboratories supply guided syntax and fixture code; you must decide configuration values, write your scoped command sequence, perform independent tests and explain evidence. Submit the design review before mutation; the reviewer may ask for a safe variation, such as a different approved nonprivileged port or source label. No unsupervised negative test on a real server.

| Test ID | Mandatory challenge | Expected acceptance observation (not actual results) |
|---|---|---|
| T01 | Independent inventory and route/name lookup | Correct interface/source/namespace; explain NSS vs DNS, documented DNS result or explicit fallback limitation |
| T02 | Trusted host pin and changed-pin simulation | Valid pin succeeds; wrong pin rejected before authentication; original trust unchanged |
| T03 | Positive and unauthorized user keys | Fresh selected key accepted, non-root identity confirmed; one available unauthorized key rejected with no fallback |
| T04 | Remote commands and permission review | Fixed marker and remote exit 7; owned workspace/group/access restrictions verified |
| T05 | Effective SSH configuration | Actual intended context matches approved policy; any approved reload separately verified with fresh access |
| T06 | Firewall scoped change | A/B baseline denied on live test fixture; after change A exact response, B denied; management intact; after restore both denied with fixture still healthy |
| T07 | SSH ingress scope | Approved management source fresh login; excluded peer cannot reach approved SSH port under intended policy, verified path and config; no wider exposure |
| T08 | Verified file round trip | 13 bytes, exact file set, mode, digest and cmp; source unchanged |
| T09 | Private service and tunnel | Local and tunneled exact response, loopback listener on both hosts, peer negatives; no unintended listener |
| T10 | Destination failure and teardown | Failure while listener may remain; after teardown owned listener absent and request fails; baseline access survives |
| T11 | Reconnect and job evidence | Same session, ordered five-step success, no duplicate job; separate exit-7 failure distinguished |
| T12 | Log/evidence reasoning | Scoped sanitized time/status observations; two competing hypotheses, discriminating test and honest unresolved cause |
| T13 | Rotation and revocation | Replacement works first; exact old key rejected fresh; replacement and baseline remain usable |
| T14 | Full restoration | Verified config, rule and authorization baseline, fresh management/console, no owned listeners/jobs/temporary access; retained evidence valid |

Suggested independent extensions (optional, require same admission): design a distinct approved service port and demonstrate config review without a broad rule; compare two safe bounded response timings without claiming a benchmark; document what a production bastion or durable checkpoint would solve without deploying one. Do not execute additional mutation simply to meet an optional extension. Optional work cannot compensate for failed mandatory security or recovery gates.

## 12. Deliverables, evidence and reproducibility

The following is the proposed **learner submission structure**, not a modification of the curriculum project tree. Use exact relative paths for the submission, unique attempt IDs and a private raw-evidence area outside this shareable bundle. All records start unfilled. Sanitize sample identifiers and verify every file before sharing. A reviewer with authorization may inspect private live evidence in the lab; a public portfolio should receive only anonymized summaries.

```text
workstation-submission/
├── requirements.md
├── topology.md
├── inventory-baseline.md
├── config/
│   ├── ssh-client.template.conf
│   ├── sshd-change-plan.md
│   └── firewall-change-plan.md
├── evidence/
│   ├── tests.tsv
│   ├── identity-permissions.md
│   ├── access-matrix.tsv
│   ├── transfer-manifest.tsv
│   ├── tunnel-session.md
│   ├── job-status.tsv
│   ├── diagnostic-findings.md
│   └── restoration.md
├── runbook.md
├── reproducibility.md
└── evidence.sha256
```

| Deliverable | Content contract |
|---|---|
| `requirements.md`, `topology.md` | Requirements register F/N IDs, actual approved architecture represented with aliases, trust and recovery boundaries, flow matrix rationale |
| `inventory-baseline.md` | Sanitized OS/kernel/tool versions, interfaces/route/resolver interpretation, account/group/listeners, manager ownership, known-good state and backup references (no secrets) |
| `config/` | Non-executable sanitized templates/change plans with exact directives, context and inverse/recovery, no real private paths, keys or tokens; actual configuration stays private |
| `evidence/tests.tsv` | One row per test/attempt, exact test ID, UTC, environment labels, expected, actual, status, evidence class, relative evidence path and interpretation |
| `identity-permissions.md`, `access-matrix.tsv` | Host verification method, fresh login and negative proof, permission review, policy and peer tests, before/during/after scope |
| `transfer-manifest.tsv` | Relative fixed file name, source version, expected/destination bytes/digest, modes, transfer/round-trip result |
| `tunnel-session.md`, `job-status.tsv` | Listener binding and ownership, response verdict, failure/teardown, reattachment identities, run evidence and final status |
| `diagnostic-findings.md`, `restoration.md` | Competing hypotheses and bounded observations, rollback and cleanup verification, outstanding limits |
| `runbook.md`, `reproducibility.md` | Ordered operation and recovery procedures, approved prerequisites, exact test names, inputs, commands/versions, expected outcomes, rerun/stop conditions and owner responsibilities |
| `evidence.sha256` | Hashes of exact sanitized deliverable set (excluding itself), verified from trusted relative names in submission root; no absolute or parent-traversal paths |

Use a stable tab-separated header for `tests.tsv` (escape tabs/newlines in values by using single-line fields). Do not prefill any test verdict:

```text
test_id	attempt_id	utc	path_label	expected	actual	exit_status	evidence_kind	verdict	evidence_path	interpretation
```

Evidence classes: **actual** (observed under specified environment), **mock actual** (actual response from synthetic fixture, not real service), **simulated** (provided or constructed hypothetical data), **theoretical** (calculated under assumptions), **documented** (behavior per applicable installed documentation), **expected** (not run), **pending/blocked** (required verification missing). A mock can produce actual evidence, but a simulated observation is not a live remote test. Use `pass`, `fail`, `pending`, `blocked` as verdicts; use `not applicable` only for truly optional or out-of-scope cases with rationale, never for a required unavailable environment. Record every failed attempt and reason; do not replace it with a successful rerun. A checksum verifies byte consistency, not correctness or authenticity of the claims. Use a trusted manifest and independent reviewer who repeats selected tests rather than trusting your own summary. Verify manifest excludes private or unexpected files and cannot follow untrusted paths; inspect symlinks and ensure exact file set. Avoid storing raw journal, private credentials, screenshots containing host identities, or full command histories in public deliverables.

### 12.1 Operational runbook required sections

Your runbook must cover scope and owner; prerequisites and admission; daily connect and identity verification; network/listener health diagnosis; transfer and workspace use; opening/closing the approved tunnel; remote job launch/reconnect/status; credential rotation with continuity; planned single configuration change and approval; rollback and recovery console; safe escalation; cleanup and evidence retention. Include actual versions and selected configuration context privately, stop conditions and a small tested command sequence with status checks. Do not provide a generic `sudo` recipe or a script that automatically mutates the firewall and SSH together. The reviewer must be able to reproduce using fresh paths and approved values, without guessing what a placeholder means. Document every assumption, variant, blocked path and expected effect of a command. Define how to verify recovery before declaring it complete.

## 13. Acceptance criteria and mastery decision

The following proposed project-specific gates operationalize the roadmap, without a numerical score or invented pass percentage. The later shared project-acceptance document will consolidate them; mandatory gates may not be waived by a high score elsewhere. The reviewer must examine actual configurations and independently repeat the agreed critical tests in the admitted lab. All statuses below remain unassessed until evidence exists.

| Gate | Mapped requirements / tests | Mandatory evidence and decision rule |
|---|---|---|
| G01 Admission | N01/N05/N06, T01 | Scope, isolated topology, actual console, backup and baseline access verified before mutation; correct bounded inventory |
| G02 Network and resolution | F01, T01 | Explain addresses/routes/listeners and NSS/DNS; actual available lab verification; unavailable required tests remain pending |
| G03 Host trust | F02/N03, T02 | Independent fingerprint match, valid fresh login, separate wrong-pin rejection and original trust intact |
| G04 Authentication and permissions | F03/F04, T03–T04 | Intended key-only fresh authentication and one wrong-key rejection, non-root account, correct owner/group/mode and reviewed permission restrictions |
| G05 Effective config and management | F05/N05, T05/T07 | Actual effective approved account/listener policy, preserved console/old session, fresh management and approved excluded-source test; no weakened checks |
| G06 Firewall enforcement | F05/N04, T06 | Admitted single reviewed active-manager change, live fixture, A/B positive/negative matrix and restored denial with local fixture still healthy; no unrelated rule expansion |
| G07 Remote workspace and transfer | F06/F07, T04/T08 | Correct remote marker and exit 7; expected workspace and 13-byte checksum/round-trip/file-set/permission match |
| G08 Private service access | F08/N04, T09–T10 | Exact loopback bindings and application contract, authorized peer negatives, unavailable destination diagnosed and tunnel teardown confirmed |
| G09 Persistent workload | F09, T11 | Same session and job identity across disconnect; independent five-step/exit-0 proof; failure case exit 7, no duplicate launch |
| G10 Diagnostic reasoning | F10/N09, T12 | Bounded sanitized observations, competing hypotheses and evidence-based interpretation; unresolved cause not invented |
| G11 Credential lifecycle | F11/N03, T13 | Replacement fresh success before exact old authorization removed; old rejected and replacement/baseline fresh success; cleanup |
| G12 Restoration and documentation | F12/N05/N07/N08/N09, T14 | Actual restored policy/access, no owned resources left, trusted manifest and complete reproducible runbook; reviewer independently verifies |
| G13 Independent engineering defense | All | Explain selected commands and trade-offs, adapt one approved variation without a complete solution, distinguish proof from expectation and defend stop/recovery decisions |

A full practical pass requires all mandatory gates including live remote verification, authorized firewall tests, rotation and recovery. A conceptually correct design or local fallback can demonstrate specific skills but cannot pass the integrated workstation project. If a gate fails, stop affected operations, preserve sanitized evidence, recover safely, remediate and re-test the exact failed condition plus regression checks. If a gate is blocked, record prerequisite and responsible owner; do not circumvent restrictions. Failure to protect credentials, preserve recovery or maintain authorization is a critical safety failure regardless of other successful observations. No learner mastery is claimed merely from reading the assignment.

## 14. Troubleshooting, trade-offs and common mistakes

| Engineering choice | Benefit | Limitation / trade-off |
|---|---|---|
| Dedicated passphrase-protected key and short-lived agent | Reduced credential reuse and safer interactive workflow | Agent socket and unlocked identity need protection; expiry may interrupt tests |
| Strict independent host pinning | Protects expected server identity | Legitimate host-key changes require an approved trust transition |
| Separate management and forwarding profiles | Reduces accidental tunnel exposure | More config and effective-policy verification |
| Source `/32` firewall rule | Narrow address matching | Source IP is not authentication; changed address needs reviewed update |
| Loopback service with authorized tunnel | Avoids direct NIC exposure | Tunnel users still need app auth for real sensitive services; connection may close |
| Small verified SCP/SFTP copy | Simple bounded transfer | No full resumable workflow; use Project 02 for repeated transfer/recovery |
| tmux session | Maintains terminal context across ordinary disconnects | Does not replace durable workload checkpointing or host recovery |
| Snapshot and exact backup | Recovery options | Restore can destroy newer state; sensitive backup handling and validation required |
| Scoped logs and evidence | Privacy-aware diagnosis | Reduced visibility, possible missing records; never invent cause |

Common mistakes: trusting a scanned host key without independent comparison; assuming a successful baseline connection used the new identity; accepting root or a broad sudo policy for convenience; applying an SSH change and firewall change at once; altering a default network profile to force reachability; creating broad rules or enabling an inactive firewall; testing firewall denial against a dead service; exposing a loopback mock on `0.0.0.0`; copying the disabled-forwarding profile without a separate approval; calling HTTP 200 healthy without body validation; treating local checksum as successful remote copy; launching a duplicate job after SSH disconnect; claiming a same-named tmux session is the original; removing recovery key before testing replacement; equating config syntax with live enforcement; claiming rollback from a command exit rather than restored behavior. For each mistake, be able to describe the violated requirement and an independent test, without needing to execute unsafe behavior.

## 15. Environment fallback and downstream handoff

If only local tools are available, complete topology/permission reasoning, safe local workspace and fixture oracle, independent JSON contract checks, a dry design of access matrix/change/rollback plans and a simulated negative-case analysis. If tmux exists but no remote VM, use Lab 07 local session path. Use supplied mock observations, not fabricated actual results. Do not install SSH daemon, enable firewall, start public services or elevate privileges in a shared environment to force a practical pass. List each unavailable live gate and the minimum admitted environment to finish it. This is useful preparation, not project approval.

Once the integrated project is actually accepted, carry forward the verified host/profile pattern, private workspace, checksum and evidence conventions, and authorization/rollback discipline. Use a still-authorized credential and fresh workspace for [Project 02 — Resumable Dataset and Model Artifact Transfer Workflow](02-resumable-dataset-and-model-artifact-transfer-workflow.md), and the diagnostic/runbook patterns for [Project 03 — AI API Connectivity and Remote Service Diagnostics Runbook](03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md). See the scheduled [Projects README](README.md) and [shared project acceptance criteria](project-acceptance-criteria.md) when available. Do not assume these downstream files already exist in a partial checkout. The next module, `05-Linux-Performance-Monitoring-and-Troubleshooting/`, will build upon reliable remote access, scoped measurements and workload status; later capstone integration will require actual verified evidence rather than document completion alone.
