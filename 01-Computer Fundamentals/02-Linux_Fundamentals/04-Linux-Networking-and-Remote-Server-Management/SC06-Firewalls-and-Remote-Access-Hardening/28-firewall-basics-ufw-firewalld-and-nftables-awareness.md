# 28 — Firewall Basics: UFW, firewalld and nftables Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC06-Firewalls-and-Remote-Access-Hardening/`  
**Study order:** 29 of 57 files; lesson 28  
**Estimated study time:** 90–120 minutes, excluding VM preparation and remediation.

## 1. Purpose and learning objectives

A Linux service may be running perfectly but inaccessible from another machine. Alternatively, it may be reachable by machines that should never have access. A firewall is one of the controls that determines which network traffic may pass.

This lesson teaches you to understand and inspect a host firewall before changing it. You will learn to:

- Distinguish inbound, outbound and forwarded traffic, and identify which path a packet takes.
- Explain packet filtering, connection tracking, rule matching, ordering, default policies and verdicts.
- Distinguish UFW, firewalld, nftables and the underlying Linux kernel filtering mechanisms.
- Inspect the firewall manager that actually owns the lab's policy, including its active configuration and relevant limitations.
- Predict allowed and denied flows from an explicit hypothetical policy, considering IPv4 and IPv6.
- Diagnose a possible firewall problem without confusing it with DNS, routing, a missing listener, TLS, authentication or application health.
- Preserve management access, document evidence and prepare safe changes for lessons 36 and 37.

**Scope:** inspection and reasoning only. No firewall rules, services, forwarding settings or SSH configuration are changed in this lesson. Hands-on hardening and rule mutation belong to the next two lessons.

## 2. Prerequisites and study method

| Earlier material | Knowledge to reuse |
|---|---|
| Stage 0: `13-Computer-Networks-and-Internet-Fundamentals/`, `14-Computer-Security-Privacy-and-Reliability/` | IP, TCP/UDP, layered defenses, access control |
| `00-Stage-1-Overview/` | Lab authorization, safe command execution and evidence |
| Modules 01–03 | Shell status, privileges, services, logs and redaction |
| SC01 lessons 01–07 and 29 | Interface, address, prefix, route and resolver inspection |
| SC02 lessons 08–10 | Socket binding, listening ports and bounded connectivity testing |
| SC03 lessons 11–16 | HTTP status, TLS verification, proxies and request deadlines |
| SC04 lessons 17–21 and 27 | SSH host identity, user authentication and layered debugging |
| SC05 lessons 22–26 | Private services, tunnels and preserving active jobs |

Admission self-check: explain why an SSH connection and an HTTP request to the same host can have different outcomes; identify source/destination IP and TCP port; distinguish `127.0.0.1` from an address on a VM NIC. If uncertain, revise the relevant lesson before doing the live activity.

Study in this order: draw the traffic path → predict a rule's decision → interpret provided policy examples → consult installed manuals → inspect an authorized lab → compare actual or simulated observations → complete independent tasks.

## 3. What is a firewall?

A firewall enforces a network traffic policy. A host-based firewall runs on or within the operating system that it protects. A network firewall can instead enforce policy between networks or at an external boundary.

Imagine an AI engineering workstation running SSH for remote administration and a private notebook for experiments. The administrator wants only approved clients to access SSH. The notebook should remain private. A firewall can restrict packets by address, interface, transport protocol and port; the SSH daemon still has to verify credentials, and the notebook still needs its own authentication.

| Control | Question it answers |
|---|---|
| Interface and routing | Where can packets enter or leave? Where should they go? |
| Firewall | Is this traffic permitted under network policy? |
| Socket binding | Is a process accepting traffic at the destination address and port? |
| TLS/SSH identity | Is the remote endpoint authenticated and communication protected? |
| Application authorization | Is the authenticated caller permitted to perform this action? |

A firewall does not encrypt data by itself, repair vulnerable code, authenticate an individual user from their IP address, or guarantee a service is healthy. Private IP addressing and NAT alone are not access-control policies.

## 4. Linux packet paths: input, output and forward

A network packet contains metadata including source/destination IP addresses and a protocol. TCP/UDP additionally carry source/destination ports. The Linux networking stack uses routing and filtering to decide its fate.

Simplified IPv4/IPv6 packet path (not every kernel hook, bridge or NAT case is shown):

```text
                        incoming network packet
                                  |
                            receive on NIC
                                  |
                              PREROUTING
                                  |
                             route decision
                         /                    \
                local destination         another destination
                        |                    |
                      INPUT               FORWARD *
                        |                    |
                  local socket              |
                        |                    |
                  local process             |
                        |                    |
              locally generated reply       |
                        |                    |
                   route / OUTPUT           |
                        \                    /
                          POSTROUTING
                                  |
                            outgoing NIC

* Only if forwarding and the required routing/policy are configured.
```

Locally originated packets use OUTPUT, not FORWARD merely because their destination is remote. A forwarded packet traverses the machine on behalf of another endpoint; it is not normally delivered to a local application socket. Loopback traffic is locally generated and locally delivered within the same network namespace; local output and input filtering can still apply.

Examples from the server's point of view:

| Flow | Direction |
|---|---|
| Client sends a new SSH packet to the server | Input |
| Server sends its SSH response | Output |
| Server initiates a request to an approved package mirror | Output |
| Mirror sends response back to server | Input |
| Linux router transits traffic between two separate hosts | Forward |

Do not infer that every packet uses only one filter rule or that all filtering occurs at a single point. NAT, additional hooks, network namespaces, bridging and multiple base chains can change the relevant packet path. Their detailed configuration is deferred.

## 5. Packet-filtering rules and policy

A rule expresses match conditions and an action. A rule can include:

- Ingress/egress interface, e.g. `lab0`.
- Address family (IPv4/IPv6), source prefix and destination address.
- Transport protocol (TCP/UDP) or a network control protocol (ICMP/ICMPv6).
- TCP/UDP destination or source port; ICMP instead uses types and codes.
- Connection-tracking state, optional logging and counters.
- Verdict or subsequent processing (for example, jump to another chain).

A conceptual rule is: **permit new TCP traffic entering `lab0` from the approved client `192.168.56.10/32` to the server `192.168.56.20`, destination port 22**. This is a policy description, not an executable rule.

### 5.1 Worked example: interpreting a TCP flow

Suppose the client uses temporary source port 49152.

```text
Client                                  Server
192.168.56.10:49152   ---- TCP SYN --->  192.168.56.20:22
192.168.56.10:49152   <-- SYN + ACK ---  192.168.56.20:22
192.168.56.10:49152   ---- TCP ACK --->  192.168.56.20:22
```

The server's destination port for the first packet is 22; the return packet's destination port is 49152. Opening inbound 49152 on the server is not the correct response to this flow. The actual temporary client port is chosen by the client OS/application and may vary.

The 32-bit IPv4 address in `/32` specifies one exact address: `2^(32-32) = 1`. A `/24` matches `2^(32-24) = 256` addresses in that prefix, not necessarily 256 usable hosts. In this example a source rule for `.10/32` is narrower than one for `192.168.56.0/24`. This is a range-matching calculation, not a claim about authorized users.

### 5.2 Verdicts and defaults

| Decision | Meaning | Typical observation (not guaranteed) |
|---|---|---|
| Accept/allow | Permit the packet at this decision point | May proceed to another filter, routing or socket |
| Drop | Discard without an explicit rejection response from that rule | Client may wait until timeout |
| Reject | Deny and send an appropriate error response where supported | Client may fail quickly, e.g. TCP reset or ICMP error |
| Log/count | Record or tally matching traffic | Not inherently an accept or deny verdict |

A default policy governs packets that reach the end of the applicable base chain without a terminating decision. Managers can implement defaults through additional chains and rules; do not equate a front-end default with the complete kernel policy.

A deny-by-default approach admits required new flows explicitly; a permissive default with selected denials is less restrictive and can unintentionally expose new services. Outbound traffic may also need constraints to limit unwanted data transfers; blocking all outbound traffic indiscriminately can break DNS, time sync, updates and other required dependencies.

### 5.3 Rule order and overlapping policies

Consider a single hypothetical input chain with terminating actions:

1. Permit TCP port 8080 from `192.168.56.0/24`.
2. Drop TCP port 8080 from `192.168.56.30/32`.
3. Default drop.

A packet from `.30` matches rule 1 first; it is accepted by this chain before rule 2 is reached. Reversing the two rules changes that decision. This is a paper example only.

Do not generalize “first match wins” to all Linux firewall arrangements: rules may count, log, jump or continue, and several base chains may process the same hook. In nftables, acceptance in one base chain need not be final if another applicable chain or later hook drops the packet. A drop verdict stops normal packet traversal. Manager-generated chains, priorities and external policies matter.

## 6. Stateful versus stateless filtering

A stateless filter considers packet properties without depending on tracked flow history. A stateful filter can additionally use the kernel's connection tracking (conntrack) information.

Common conntrack state categories:

| State | Foundational interpretation |
|---|---|
| NEW | Traffic associated with a new flow or one not yet observed in both directions |
| ESTABLISHED | Traffic belonging to a tracked connection seen in both directions |
| RELATED | A new packet/flow associated with an existing tracked connection, such as some ICMP errors |
| INVALID | Packet could not be associated with a valid tracked state |

These are firewall tracking classifications, not necessarily the TCP state reported by `ss`, and not application login states. UDP has no TCP handshake, but the kernel can still track datagram flows and replies for a period of time. Tracking behavior depends on protocol, timeout, configuration and resource availability.

A typical stateful policy permits approved new connections and relevant return traffic, without a broad inbound allowance for all temporary client ports. A stateful rule is not a guarantee of security: an existing authorized connection may still carry harmful requests, and a new policy may not immediately terminate existing sessions.

Connection tracking consumes kernel resources; it can become a bottleneck under high flow counts. Advanced tuning is deferred to later infrastructure studies.

## 7. Linux firewall architecture and the three tools

```text
 Administrator / approved configuration
        |             |             |
       UFW        firewalld        nft CLI
        |             |             |
  iptables-style   supported       nf_tables
      tooling       backend         interface
        \             |             /
          Linux kernel packet-filtering mechanisms
             Netfilter hooks / tracking / rules
                         |
                  traffic verdict
```

Netfilter is the kernel infrastructure associated with packet-processing hooks and network filtering. nftables is a modern Linux filtering framework; `nft` is its user-space command-line utility. `iptables`/`ip6tables` are older rule-management interfaces; an installation can use legacy kernel interfaces or the compatibility layer backed by nf_tables (`iptables-nft`). UFW traditionally uses iptables-style management; its kernel path depends on the installed tooling/backend. firewalld is a daemon managing policy, generally with a nftables backend on modern distributions; older or customized systems may differ.

These are not necessarily three independent firewalls processing packets in sequence. UFW or firewalld can manage rules that are visible through nftables on a compatible backend. Avoid installing or activating a second manager merely to follow an example. A separate orchestrator may also own rules; do not overwrite them.

| Tool | Common context | Strength | Limitation |
|---|---|---|---|
| UFW (Uncomplicated Firewall) | Ubuntu/Debian-style host administration | Simple host policy interface | Summary does not expose every effective kernel rule |
| firewalld | Fedora/RHEL and other distributions | Zone/service abstractions and separate runtime/persistent configuration | Requires understanding actual zone assignment and policies |
| nftables (`nft`) | Direct Linux packet-filtering management and backend inspection | Flexible families, chains, sets, priorities and matches | Greater complexity and risk if modifying manager-owned tables |

Check the actual environment, not just its distribution name. Package presence is not evidence that a particular manager is active.

## 8. Lab admission and safety

Use a disposable Linux VM with an isolated virtual switch. Do not use a production server, primary workstation, bridged real LAN, public IP endpoint, shared container or organization-managed WSL instance for privileged exercises. No GPU, paid cloud resources or Internet tests are required.

```text
Client VM (.10) ---- isolated virtual switch ---- Server VM (.20)
optional authorized negative peer (.30) -- isolated switch
                               Server: private lab NIC, console access
```

Example addresses use `192.168.56.0/24`; confirm actual approved addresses/interfaces and avoid collisions. The optional peer is only for a source-policy test when expressly admitted. The instructor must preconfigure the firewall and an appropriate synthetic service for any peer tests; this lesson does not configure either. A loopback-only mock from earlier lessons cannot test private-NIC ingress policy.

Before commands, record the lab owner, approved host, namespace, interface, test ports, permitted privilege, available console and snapshot/recovery method. Use a normal account for ordinary inspection. Obtain approval for each privileged read; do not elevate if denied. Do not install or start a firewall to resolve absent tooling. If no suitable VM exists, use the provided examples and mark live inspection and connectivity evidence pending.

All commands in sections 9–12 are observational unless identified as active tests. Reading configuration can disclose network information. Save only redacted snippets in a private directory; never include keys, passwords, tokens or unrelated infrastructure identifiers.

## 9. Identify the environment and owner

On the authorized server, with a verified console:

```bash
cat /etc/os-release
uname -r
command -v ufw
command -v firewall-cmd
command -v nft
ip -br addr
```

Run commands individually. `command -v` returns a nonzero status if a name cannot be resolved; an installed command does not prove the manager is active. `ip -br addr` shows addresses and interface state in the current namespace; record only lab-relevant details.

Where systemd is actually running, use the appropriate service name confirmed by the distribution and lab owner:

```bash
systemctl is-active firewalld.service
systemctl is-active ufw.service
systemctl is-active nftables.service
```

These commands query unit state. Nonzero results can mean inactive, missing or unavailable units; interpret printed state and local manual. A oneshot service can load rules and exit; kernel rules may remain. A manager service's state is not a full firewall verdict. UFW may report active even when its loader is not a long-running daemon. Do not start/stop any unit.

Check the lab owner's declared manager and local manual. For installed tools, `ufw --version`, `firewall-cmd --version`, and `nft --version` record versions; `man ufw`, `man firewall-cmd`, `man nft` explain supported options. Choose the applicable inspection branch below, not all three indiscriminately.

## 10. UFW inspection

On a UFW-managed admitted VM, the following commands are read-only, normally requiring authorized administrator privileges:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

- `status` requests UFW state and its managed rules.
- `verbose` adds details including defaults and logging.
- `numbered` labels displayed entries; the labels are not stable identifiers across edits.

Illustrative output (not observed on your machine):

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.56.10
8080/tcp                   ALLOW IN    192.168.56.10
```

Interpretation: UFW reports active, with these illustrative default settings and two displayed inbound permissions. The port and protocol are shown under `To`, source under `From`. The example alone does not show a restriction to a particular destination address or interface. Do not infer one. Additional built-in and externally managed rules may affect behavior.

`sudo ufw show raw` can provide a broader backend report; only inspect it on an admitted VM if needed and redact it. The report is not a license to edit underlying rules directly. UFW `status: inactive` means UFW is not enforcing its normal active policy; another kernel ruleset or external boundary may still filter traffic.

Typical configuration locations include `/etc/default/ufw`, `/etc/ufw/ufw.conf` and rule files under `/etc/ufw/`. Application profiles may be under `/etc/ufw/applications.d/`. Treat paths and IPv6 enablement as version/distribution dependent. A file on disk is not proof that its policy is loaded. IPv6 rules may display `(v6)`; an IPv4-only allowance or denial does not establish IPv6 behavior.

Capture the exit status immediately after each chosen inspection, e.g. `rc=$?; printf 'exit=%s\n' "$rc"`. A successful query does not prove access or a denial. On failure read the diagnostic, verify tool/privilege and stop if unauthorized.

## 11. firewalld inspection

firewalld groups network contexts into **zones**. Interface and/or source bindings select a zone according to its classification rules. Named services are predefined collections of protocol/port and other settings; allowing a service name does not prove a process exists. Zone names such as `public`, `home`, `internal`, `trusted` and `drop` are labels with configurable behavior, not security guarantees.

Use the following read-only commands on a firewalld-managed admitted VM. Privilege requirements depend on the installation's D-Bus/authorization policy; the examples assume approved sudo access.

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-default-zone
```

`--state` reports daemon status; `--get-active-zones` lists currently active zone bindings; default zone applies in cases without a more specific zone assignment. Select the zone actually associated with the test traffic. If the lab owner confirms that zone is `internal`, inspect:

```bash
sudo firewall-cmd --zone=internal --list-all
sudo firewall-cmd --permanent --zone=internal --list-all
sudo firewall-cmd --info-service=ssh
```

Replace `internal` only with the actual approved zone. Do not run the zone examples if the zone is absent. `--info-service=ssh` describes the installed service definition, not a live daemon or a zone permission. `--list-all` without explicit zone/policy normally queries the default zone, which may be irrelevant.

Illustrative excerpts:

```text
internal (active)
  target: default
  interfaces: lab0
  sources:
  services: ssh
  ports: 8080/tcp
```

The runtime zone shows `lab0` and configured SSH/8080 permissions. No source-specific restriction is demonstrated by these excerpts. An empty `sources` field does not mean nobody can connect. Other zone rules, forwarding policies, rich rules and service definitions may affect the effective result.

Runtime is the configuration currently in use by firewalld; permanent is its saved configuration. They may differ. A normal reload generally brings permanent configuration into runtime, potentially discarding runtime-only changes. Do not reload to investigate a difference. A service configured permanently but missing at runtime may not be allowed by that zone now. Check both and report the discrepancy.

Common paths: `/etc/firewalld/` for local configuration, `/usr/lib/firewalld/` for packaged defaults (verify your release). Do not edit files. More advanced zone-to-zone and host policies are outside this lesson's scope.

Capture command exit status and the actual text. A query failure may indicate that the daemon is unavailable, that a zone is invalid or that authorization is missing; it does not imply unrestricted traffic.

## 12. nftables inspection and rule-reading

nftables organizes policy into:

- **Family:** `ip` for IPv4, `ip6` for IPv6, `inet` for both, with other families for specialized paths.
- **Table:** named collection of objects within a family.
- **Chain:** ordered rules. A base chain attaches to a hook and has a priority; a regular chain is entered by rule control flow.
- **Rule:** expressions that match/inspect packets and statements that act on them.
- **Policy:** default verdict of a base chain when no terminating decision is reached.

A lower numerical base-chain priority runs earlier at the same hook; avoid assuming order among chains with equal priority. A chain's name alone does not attach it to a hook.

Authorized read-only inspection of the admitted namespace:

```bash
sudo nft list ruleset
```

Optional handle display for documentation, when supported:

```bash
sudo nft -a list ruleset
```

`list ruleset` requests the nftables rules visible in the current network namespace. `-a` includes object handles; handles can change after configuration replacement. Do not use handles to delete anything in this lesson. These operations generally require appropriate network-administration capability in that namespace. An empty output on success is not proof of no filtering anywhere: legacy iptables, external controls and other namespaces may be involved. A permission error is not an empty valid ruleset. If another manager owns the rules, inspect only with approval and never change its generated chains.

**Illustrative excerpt for interpretation only — do not load, paste into a shell or treat as a complete firewall configuration:**

```text
table inet teaching_example {
    chain incoming {
        type filter hook input priority 0; policy drop;
        iifname "lo" accept
        ct state established,related accept
        iifname "lab0" ip saddr 192.168.56.10 ip daddr 192.168.56.20 tcp dport 22 counter accept
    }
}
```

- `inet` processes IPv4 and IPv6, but the `ip saddr`/`ip daddr` conditions are IPv4-specific.
- `hook input` connects the base chain to locally destined traffic; `priority 0` controls ordering relative to other processing at that hook.
- Loopback is accepted by the first rule. Tracked established/related traffic matches the next rule.
- The final explicit rule requires incoming interface, client IP, server IP and TCP destination port 22; its counter records matching packets/bytes when present.
- Other packets reaching the end of this chain encounter its drop policy.

This excerpt intentionally omits a full IPv6 control-traffic policy (including Neighbor Discovery), other traffic requirements and management recovery arrangements. Loading it could disrupt connectivity; it is only an illustration. Do not block all ICMP/ICMPv6: some messages are needed for normal network operation, not just ping. No mutation syntax is needed for this lesson.

A typical directly managed nftables system may load `/etc/nftables.conf` or a distribution-specific included configuration at boot. Active rules can differ from saved files. Inspect under the correct manager and do not apply a saved ruleset to discover what it does.

## 13. External security controls and environment compatibility

| Environment | Additional considerations |
|---|---|
| Native Linux | Distribution, kernel configuration, active managers, legacy vs nft backend |
| Local VM | Hypervisor virtual switch, NAT/port forwarding and host firewall |
| WSL2 | NAT/mirrored mode and Windows/Hyper-V firewall may alter connectivity; use a standalone VM for privileged work |
| Container | Network namespace, capabilities, bridge/port publishing and runtime-generated host rules; a container's view is not the host's |
| Cloud VM | Security groups, subnet ACLs, routing and cloud-managed firewall plus guest policy |

As one example, AWS security groups track flows, whereas network ACLs are stateless and require appropriate rules for both directions. Other providers use their own policy semantics. A host accept cannot override an upstream denial. A host denial is not guaranteed to control traffic forwarded to a container: Docker's network modes and generated rules can cause published traffic to follow different paths from ordinary host INPUT rules. Never disable container firewall integration or infer security from UFW alone. Inspect the actual topology and owner documentation. Defer implementation to the later container/cloud modules.

## 14. Guided practice: reason about a policy

Use this **simulated** policy, distinct from the illustrative tool outputs. It is a single logical chain, all actions terminating, with no other controls assumed for the paper exercise:

1. Allow loopback.
2. Allow established or related traffic.
3. Allow new TCP traffic entering `lab0` from `.10` to server `.20`, port 22.
4. Allow new TCP traffic entering `lab0` from `.10` to server `.20`, port 8080.
5. Drop all remaining incoming traffic.

All abbreviated addresses are in `192.168.56.0/24`. Assume the specified connection tracking classification is correct for each row.

| Packet | Predicted decision | Reason |
|---|---|---|
| `.10 → .20`, TCP 22, NEW, lab0 | Allow | Rule 3 |
| `.10 → .20`, TCP 8080, NEW, lab0 | Allow | Rule 4 |
| `.30 → .20`, TCP 8080, NEW, lab0 | Drop | Falls through to rule 5 |
| `.10 → .20`, UDP 8080, NEW, lab0 | Drop | Rule 4 requires TCP |
| Reply to approved outbound connection, ESTABLISHED | Allow | Rule 2 |
| `.10 → .20`, TCP 8080, NEW, other NIC | Drop | Interface condition fails |

These decisions refer only to this policy and these inputs. They do not demonstrate actual routing, socket availability, SSH identity, HTTP success or enforcement.

## 15. Guided practical inspection and independent verification

### Part A — inspection (no network requests required)

1. Verify lab admission and identify the owner using section 9.
2. Predict active manager, current default policy, address families, relevant interface and one candidate incoming permission.
3. Execute only that manager's read-only branch. Capture status and relevant sanitized rules; note what is unknown or unavailable.
4. On the server, inspect the approved test listener:

   ```bash
   ss -ltn 'sport = :8080'
   ```

   `-l` selects listening sockets, `-t` TCP, `-n` numeric endpoints. Confirm local bind address and port. Replace 8080 with the inventoried test port if different. No matching row means no matching visible TCP listener at that instant; permission/namespace errors need separate investigation.
5. Compare actual findings to your prediction; mark policy inspection complete only when actual results have been recorded.

### Part B — optional active tests against preconfigured private lab

Prerequisites: instructor-approved client/server IPs, isolated switch, no bridged or public routes, preconfigured private test listener, approved policy with a known allowed and denied flow, console available. Obtain explicit authorization for both source hosts and target. No rule changes, port scans, retries or background load. If any condition is missing, do the paper exercise and record pending live evidence.

On each approved client, enter the actual verified server address and port. The following is an illustrative invocation **only when the authorized VM inventory matches these values**:

```bash
ip route get 192.168.56.20
timeout 5 nc -z -w 2 192.168.56.20 8080
rc=$?
printf 'connect exit=%s\n' "$rc"
```

`ip route get` queries local route selection without sending a probe. Compatible OpenBSD netcat `-z` attempts a TCP connection without application payload; `-w 2` bounds waiting. GNU `timeout 5` bounds the command's normal run (124 commonly indicates its deadline); inspect installed variant and error messages. Use one connection attempt per authorized source. Stop on unexpected target, routing, privilege or response; do not keep retrying.

For an approved synthetic HTTP listener with known `/health` behavior, additionally perform one request from the permitted client if the lab has an approved direct path and no proxy requirement:

```bash
curl -q --connect-timeout 2 --max-time 4 \
  -sS -w '\nhttp_code=%{http_code}\n' \
  http://192.168.56.20:8080/health
rc=$?
printf 'curl exit=%s\n' "$rc"
```

Before running, verify that no applicable proxy is configured for this approved private endpoint; if one is configured or the path is uncertain, skip the request rather than bypassing policy. Do not use this example for real APIs, credentials or TLS-protected services. The endpoint must already exist and return synthetic data. Check the expected exact HTTP status and body from its independently documented contract. Do not claim that curl exit zero or HTTP 200 alone proves health. A test connection and HTTP request create network traffic and may generate service logs; they are not firewall mutations.

Repeat the TCP-only test once from a separately approved denied peer if available. A successful connection where denial is expected is a failed security test: stop, record and escalate without further probing. A failed connection from the denied peer is consistent with the expected restriction, but could be caused elsewhere. To attribute it to the firewall, confirm comparable routes, same listener availability, actual rule matches or relevant counters/logs and external policy. If those cannot be established, mark cause unresolved. If nftables counters exist, compare only the relevant rule before and after; background traffic may contribute, and not every rule has a counter. Never reset counters or enable logging here.

Verify that original authorized management access remains working. End tests, leave instructor-owned services and rules untouched, close only your own test terminals and retain minimal sanitized evidence. No rollback command is necessary for this read-only lesson. If an unexpected system change occurred, stop and use the approved administrator/console recovery process.

## 16. Troubleshooting without weakening security

| Observation | Possible explanation | Next safe check |
|---|---|---|
| Local application responds; peer times out | Drop, wrong interface binding, route/return route or external policy | Listener address, client and server routes, applicable firewall |
| Connection refused | Missing listener or explicit rejection | `ss` on server; compare policy and address |
| Ping fails but HTTP works | ICMP policy/rate limit | Use authorized application-level check |
| UFW inactive | UFW not active, other filtering still possible | Owner inventory and approved backend inspection |
| firewalld saved permission absent at runtime | Runtime/permanent discrepancy or wrong zone | Actual zone and both configuration views |
| nft list fails | Capability, namespace or tool issue | Check approval and environment; use simulated fallback |
| Existing SSH session works; new login fails | Tracked existing flow, new policy, service or auth change | Verify fresh connection only within approved scope, preserve old session |
| TCP connects but TLS/SSH identity fails | Trust, name or key mismatch | Follow earlier identity-verification lessons; never bypass |
| HTTP 403 after connect | Application, proxy or intermediary rejects request | Inspect approved response and service evidence |

Diagnosis order: confirm target and authorization → route/interface → local listener → active firewall and external controls → bounded peer test → application protocol and identity → logs/counters if available → corroborate conclusion.

A timeout is not proof of DROP; a refusal is not proof that a firewall is disabled. Firewall counters show matching traffic, not necessarily the cause of an individual application failure. Scope logs and avoid sharing private addresses or credentials.

## 17. Administrative lockout prevention and engineering trade-offs

If a later approved change is necessary, prepare: verified local/hypervisor console; known-good independent management login and preserved existing session; precise rule owner and current baseline; backup/snapshot of the affected configuration; review required management addresses, ports, address families and return traffic; plan one minimal change, positive and negative tests and exact rollback. Confirm a **new** authorized management session before retiring old access. Existing tracked traffic can mask a rule problem.

Do not disable security tools, flush rules, reset UFW, reload firewalld or change default policies to fix a connection. If console recovery is unavailable, do not proceed with firewall changes. Actual configuration and SSH hardening follow lessons 36 and 37.

| Engineering decision | Trade-off |
|---|---|
| Restrict sources and destination ports | Smaller exposure, but changing addresses require policy maintenance |
| Stateful filtering | Simpler return traffic policy, but tracking has memory/time costs |
| Outbound allowlisting | Limits unwanted egress; dependencies must be understood |
| Detailed logging | Diagnostic value versus disk/CPU cost and privacy exposure |
| Simple manager vs direct nftables | Maintainability and lower learning burden versus expressive flexibility |

Real-world applications: data engineers restrict database and transfer access; DevOps/SRE teams audit management and service paths; backend engineers separate network failures from API errors; ML engineers keep notebooks and inference services private; AI infrastructure teams validate training/serving network boundaries. An AI agent with API access still needs action authorization and least privilege; a firewall alone does not validate its intent. These are application contexts, not deployment instructions.

## 18. Independent exercises (attempt before seeking feedback)

1. A server receives TCP traffic to port 443 from a client using source port 53000. Draw the incoming and reply paths and identify both destination ports.
2. Given a single terminating input policy: allow established/related, deny new TCP 8080 from `.30/32`, allow new TCP 8080 from `.0/24`, default drop. Predict decisions for `.10`, `.30` and UDP 8080; explain rule order.
3. A hypothetical `inet` chain contains only an IPv4-specific allow for SSH followed by default drop. Explain why this is not a complete IPv6 policy and what else must be investigated.
4. A firewalld runtime zone shows `ssh`, permanent zone does not. Write a safe diagnostic report and explain what evidence is still needed; do not reload.
5. An approved service succeeds locally but the authorized client times out. List three competing hypotheses and one discriminating observation for each.
6. On an admitted VM, independently select and inspect the active manager, identify one relevant policy path and explain one inspection limitation. If no VM or tooling is available, interpret one supplied excerpt instead and mark the live task pending.
7. Design a change-readiness checklist for a later SSH firewall adjustment. Include authorization, alternative access, backup, new-login and negative tests. Do not execute the change.

No full solutions are supplied for these independent tasks. Ask for review after recording your own reasoning.

## 19. Evidence and mastery gate

Use a private evidence note with the following fields:

```text
UTC time:
Lab authorization and topology (redacted):
Distribution/kernel/tool version:
Policy owner, namespace, relevant interface and family:
Command and safety classification:
Prediction:
Actual output excerpt and exit status OR simulation/pending:
Observed fact:
Hypothesis and alternative explanations:
Independent check and result:
Management continuity / cleanup:
Limitations and next action:
```

Label outputs in this lesson as illustrative; policy predictions are theoretical, not measurements. Do not replace missing live evidence with invented command results.

Proposed lesson completion criteria (not a replacement for the module's formal mastery assessment):

- Explain input/output/forward and conntrack independently.
- Correctly interpret source, destination, protocol, port, family, interface, ordering and default policy in the supplied examples.
- Explain the relationship among UFW, firewalld, nftables, kernel and external controls.
- Identify the active policy owner and inspect its relevant settings in an authorized VM; if unavailable, mark this practical gate pending.
- Distinguish a successful inspection from actual enforcement and design a bounded positive/negative test. Record live outcomes where the approved fixture exists, or mark them pending.
- Demonstrate safe stopping conditions and a credible access-preservation plan; do not mutate firewall or SSH settings.

Reading, command recall and simulation alone do not prove live firewall proficiency.

## 20. Next learning steps

Proceed only after the relevant prerequisites are met; retain pending evidence explicitly.

- [36 — Secure server access hardening and key rotation awareness](36-secure-server-access-hardening-and-key-rotation-awareness.md): plan safe SSH and credential lifecycle changes.
- [37 — Basic firewall rule configuration and verification](37-basic-firewall-rule-configuration-and-verification.md): implement one controlled rule in a recoverable admitted environment and verify enforcement.
- [Project 01 — Secure remote Linux engineering workstation](../Projects/01-secure-remote-linux-engineering-workstation.md): integrate verified access, firewall and private services.
- [SC07 — Network capture and performance](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md): understand observation boundaries without treating capture as automatic root-cause proof.
- [SC08 — API endpoint health checks](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md): verify service semantics beyond network reachability.

**Core takeaway:** A firewall is a network-policy enforcement mechanism. Correct engineering requires identifying the actual packet path and policy owner, interpreting rules and independently verifying the intended outcome without compromising existing access.
