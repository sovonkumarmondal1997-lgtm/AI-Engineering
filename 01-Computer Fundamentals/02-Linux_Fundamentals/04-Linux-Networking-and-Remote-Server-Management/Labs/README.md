# Laboratory Guide — Linux Networking and Remote Server Management

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Labs/README.md`  
**Scheduled file:** 46/57  
**Audience:** beginner Linux learners progressing toward independent, evidence-based engineering operations.

## 1. Purpose and how to use this guide

Read this guide before every laboratory, not just once. The eight labs convert the module's theoretical lessons into progressively challenging, bounded and reproducible practice. They teach an engineer to select the smallest useful test, interpret its actual observation, distinguish failure layers, preserve security controls and verify cleanup. They do not require a paid AI service, real training workload, public server or enterprise infrastructure.

By completing the required independent activities and their acceptance gates, you should be able to:

- Inspect interfaces, addresses, route selection, neighbor state and name resolution without altering the primary network.
- Distinguish a socket, a successful transport exchange, a valid HTTP response and application readiness.
- Inspect HTTP/TLS behavior and independently verify artifact bytes, identities and failure conditions.
- Establish authorized remote access with verified host identity, protected credentials and a known recovery path.
- Transfer and synchronize synthetic artifacts, recover from an interruption and reject invalid publication.
- Reach a private service through scoped SSH local forwarding and independently verify its exposure and teardown.
- Reconnect to a persistent session without duplicating a job; verify workload progress and final status separately.
- Observe permitted packet exchanges and interpret bounded performance measurements with explicit units, uncertainty and privacy limits.

Each numbered lab owns its guided instructions, exact fixtures, commands, independent activities and G1–G11 gates. This README is an index, admission checklist and evidence contract, not a replacement for those procedures or a new assessment with competing gates. Read the relevant theory, complete the guided exercise, then repeat independently with a different approved fixture and one controlled failure case. Do not read a supplied solution to the independent exercises before attempting them. If the guide and a lab disagree on a mandatory requirement, stop the affected activity and ask the instructor to reconcile the specific conflict; do not silently choose the more permissive rule.

## 2. Complete laboratory inventory and recommended order

```text
Labs/
├── 01-interface-route-and-dns-diagnosis.md
├── 02-localhost-port-and-http-endpoint-testing.md
├── 03-http-status-headers-timing-and-tls-inspection.md
├── 04-ssh-key-and-host-verification-in-local-vms.md
├── 05-scp-sftp-and-rsync-transfer-with-checksum-verification.md
├── 06-ssh-tunnel-to-private-local-demo-service.md
├── 07-remote-session-reconnection-and-job-recovery.md
├── 08-controlled-network-latency-and-packet-capture-lab.md
└── README.md
```

| Order / laboratory | Primary outcome | Environment | Suggested active study |
|---|---|---|---|
| 01 — [Interface, route and DNS diagnosis](01-interface-route-and-dns-diagnosis.md) | Layered network and resolver diagnosis | A; B for peer/DNS | 90–150 min |
| 02 — [Localhost port and HTTP endpoint testing](02-localhost-port-and-http-endpoint-testing.md) | TCP/UDP, ownership and HTTP evidence | A | 90–150 min |
| 03 — [HTTP status, headers, timing and TLS](03-http-status-headers-timing-and-tls-inspection.md) | Verified HTTP, download and TLS behavior | A | 120–180 min |
| 04 — [SSH key and host verification](04-ssh-key-and-host-verification-in-local-vms.md) | Verified identity, login and revocation | B; C for admin preparation | 120–180 min |
| 05 — [SCP, SFTP and rsync transfer](05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Verified remote transfer and recovery | B; local fallback | 120–180 min |
| 06 — [SSH tunnel to private demo service](06-ssh-tunnel-to-private-local-demo-service.md) | Scoped forwarding and app health | B; local fallback | 120–150 min |
| 07 — [Remote session reconnection and job recovery](07-remote-session-reconnection-and-job-recovery.md) | Same-session reattachment and verified job status | B; local tmux/standalone fallback | 90–150 min |
| 08 — [Controlled latency and packet capture](08-controlled-network-latency-and-packet-capture-lab.md) | Bounded capture and performance reasoning | Disposable A/B; C for approved privilege | 120–180 min |

The suggested ranges total 870–1,320 minutes (14.5–22 hours) of active study. VM provisioning, prerequisite remediation, optional work and repeat assessment are extra. They are planning estimates, not deadlines or guaranteed completion times. Spread the work across sessions. Never extend a command's safety deadline merely to fit the study schedule.

**Sequence:** 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08. Labs 01–03 establish read-only diagnosis and local services. Lab 04 establishes SSH trust for 05–07. Lab 08 integrates earlier network, service and safety skills. Conceptual work for a blocked later lab may proceed after its conceptual prerequisites, but practical dependencies and their live gates remain pending. A local fallback does not authorize moving to a remote operation with unverified credentials.

## 3. Prerequisite readiness and associated theory

From upstream computer and digital foundations, reuse binary and decimal units, IP addressing, network communication, operating-system processes, memory/storage and permission concepts. From earlier Linux modules reuse:

| Upstream module | Required practical capability |
|---|---|
| `00-Stage-1-Overview/` | Safe execution, version inventory, evidence and readiness gates |
| `01-Linux-Fundamentals-and-Command-Line/` | Bash quoting, variables, exit status, redirection, jobs, terminal sessions, safe paths |
| `02-Linux-Filesystem-and-System-Administration/` | Ownership, modes, private files, backup, restore, service state, scoped logs |
| `03-Linux-Text-and-Data-Processing/` | Structured JSON/text processing, allowlisted evidence, checksums, staging |

Before a practical run, demonstrate the prerequisite skill without copying a whole solution: identify your own workspace and UID, quote a path, distinguish a command exit status from its output, preserve an existing file, explain the authorized target and name the cleanup operation. For remote labs, demonstrate how to use an independent console and identify the intended machine before accepting its identity. For performance labs, explain units, sample limits, privilege and privacy. If any prerequisite is missing, revise its corresponding lesson first.

### 3.1 Exact lesson navigation by laboratory

The links below are the associated theory files referenced by the individual labs (not a new lesson sequence). Study them in their module-defined order. Some theory links may not yet exist in a partial curriculum checkout; consult the original project inventory and obtain the named file before treating its content as studied. Lesson 29 belongs to SC01; lesson 27 belongs to SC04. Do not reorder by number alone. Later lessons [34](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) and [35](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) consolidate the application-health and remote-diagnostics reasoning; use them where appropriate without replacing the core lab contracts.

#### Lab 01

- [01-network-interfaces-ip-addresses-subnets-and-loopback.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md)
- [02-ip-addr-link-route-and-neighbor.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md)
- [03-hostname-hosts-resolv-conf-and-nss-resolution.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md)
- [04-ping-and-icmp-connectivity-limitations.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md)
- [05-ip-route-get-default-gateway-and-routing-diagnosis.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md)
- [06-traceroute-tracepath-and-mtr.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md)
- [07-getent-hosts-dig-host-and-nslookup.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md)
- [29-networkmanager-nmcli-and-network-configuration-awareness.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md)

#### Lab 02

- [08-ss-listening-sockets-connections-and-port-inspection.md](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md)
- [09-lsof-network-sockets-and-process-ownership.md](../SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md)
- [10-netcat-nc-tcp-udp-and-local-port-testing.md](../SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md)
- [11-curl-http-methods-headers-and-response-codes.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md)
- [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [34-api-endpoint-health-checks-with-curl-and-jq.md](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)

#### Lab 03

- [11-curl-http-methods-headers-and-response-codes.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md)
- [12-curl-query-parameters-json-body-and-file-downloads.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md)
- [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md)
- [14-wget-downloads-resume-and-integrity-verification.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md)
- [15-http-https-tls-certificates-and-openssl-s-client.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md)
- [16-proxy-environment-variables-and-no-proxy.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md)
- [34-api-endpoint-health-checks-with-curl-and-jq.md](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)

#### Lab 04

- [17-ssh-client-server-host-keys-and-known-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md)
- [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md)
- [19-ssh-config-host-aliases-identities-and-jump-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md)
- [20-ssh-copy-id-authorized-keys-and-access-verification.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md)
- [21-remote-command-execution-and-quoting.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md)
- [27-ssh-connectivity-authentication-and-verbose-debugging.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md)
- [36-secure-server-access-hardening-and-key-rotation-awareness.md](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md)

#### Lab 05

- [21-remote-command-execution-and-quoting.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md)
- [22-scp-and-sftp-secure-file-transfer.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md)
- [23-rsync-over-ssh-incremental-transfer-and-resume.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md)
- [36-secure-server-access-hardening-and-key-rotation-awareness.md](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md)

#### Lab 06

- [17-ssh-client-server-host-keys-and-known-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md)
- [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md)
- [19-ssh-config-host-aliases-identities-and-jump-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md)
- [20-ssh-copy-id-authorized-keys-and-access-verification.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md)
- [21-remote-command-execution-and-quoting.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md)
- [24-ssh-local-port-forwarding-and-remote-jupyter-access.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md)
- [25-ssh-remote-and-dynamic-forwarding-awareness.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md)
- [27-ssh-connectivity-authentication-and-verbose-debugging.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md)
- [36-secure-server-access-hardening-and-key-rotation-awareness.md](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md)
- [34-api-endpoint-health-checks-with-curl-and-jq.md](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)
- [26-remote-tmux-and-long-running-training-jobs.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md)

#### Lab 07

- [17-ssh-client-server-host-keys-and-known-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md)
- [19-ssh-config-host-aliases-identities-and-jump-hosts.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md)
- [21-remote-command-execution-and-quoting.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md)
- [27-ssh-connectivity-authentication-and-verbose-debugging.md](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md)
- [26-remote-tmux-and-long-running-training-jobs.md](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md)
- [36-secure-server-access-hardening-and-key-rotation-awareness.md](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md)
- [35-remote-service-health-checks-and-log-collection.md](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md)

#### Lab 08

- [28-firewall-basics-ufw-firewalld-and-nftables-awareness.md](../SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md)
- [37-basic-firewall-rule-configuration-and-verification.md](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md)
- [30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md)
- [31-tcp-retransmissions-latency-throughput-and-packet-loss.md](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md)
- [32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md](../SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md)
- [33-network-namespaces-and-container-networking-awareness.md](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md)
- [34-api-endpoint-health-checks-with-curl-and-jq.md](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md)

## 4. Environment and authorized topology

### 4.1 Three environment tiers

| Tier | Admission | Appropriate work |
|---|---|---|
| A — local | Authorized Linux host/guest, ordinary non-root account, private workspace, same verified network namespace | Read-only diagnostics and loopback synthetic service tests |
| B — private VM | Two disposable local guests, isolated virtual switch, verified independent console and approved account/ports | Peer/DNS tests, verified SSH, transfer, forwarding, remote tmux and capped private performance |
| C — privileged | Explicitly admitted disposable guest, instructor/administrator approval, verified console, snapshot, exact backup and rollback plan | Only specifically approved privileged capture or configuration exercise; not a license to change host settings |

Tier labels describe environment admission, not mastery. Individual lab path labels are local to that lab (for example Lab 07 R/L/O). Do not assume that every path A means the same thing: Lab 08's capture path also requires explicit capture authorization and adequate isolation. Local unprivileged observations are distinct from privileged capture. No privileged change is required simply to complete a simulation.

Prefer a supported Ubuntu LTS guest; record the actual distribution, release, kernel and tools. A lightweight guest may start with 1–2 vCPU, 1–2 GiB RAM and 10–20 GiB disk, depending on distribution and desktop. These estimates are not minimum specifications. Check host capacity first; use headless guests or a conceptual alternative if necessary. No purchase or cloud instance is required. Lab 05 additionally checks free space on relevant filesystems (proposed 32 MiB threshold for its small artifacts, not a VM sizing requirement).

```text
Tier A: one admitted Linux environment (same namespace)
   Terminal B: ss / nc / curl / jq
          | 127.0.0.1:actual-port
   Terminal A: bounded mock service
   No public or wildcard listener, no external destination

Tier B: isolated virtual switch (illustrative /24)
   Client VM                 Server VM
   192.168.56.10/24 <------> 192.168.56.20/24
   console + test user       console + test user
   optional approved peer/DNS only within the declared lab
   no real LAN bridge, external routing or published VM port

Tier C: disposable admitted guest + independent console
   baseline + specific backup + snapshot + recovery plan
   -> one approved change (if explicitly required)
   -> independent positive/negative verification
   -> reviewed restoration and verification
```

Illustrative addresses are not authorized endpoints. Obtain the actual address, prefix, interface, route, namespace and service port from the admitted topology and independent console. Check conflicts before provisioning; a private IP is not proof of isolation. An internal virtual switch is preferable where the host should not be reachable; a host-only switch may include the host. If a temporary NAT adapter is required to install trusted packages, use only the approved setup window and remove unintended ingress/egress before testing. Never change your primary network to fit the examples.

WSL2 NAT/mirrored modes, host-integrated localhost behavior, containers and rootless environments may alter access and capability assumptions. A container's loopback usually belongs to its own network namespace, not the host. Inspect actual context. A constrained environment may lack systemd, raw sockets, capture privileges or namespace administration. Do not grant extra capabilities or weaken Windows/Hyper-V, host or guest firewall settings to pass a lab. Record missing capability, use the specified fallback and schedule the live test in a suitable VM when available.

### 4.2 Admission record (complete privately before each run)

```text
Lab / run ID / UTC:
Owner and explicit authorization (including permitted actions):
Environment tier and lab-specific path:
OS/kernel/shell and tool versions on each participating machine:
Account role and UID; approved independent recovery console:
Actual topology, namespace, interfaces, endpoints and port roles:
Allowed source, destination, protocol and number of attempts:
Fixture identity/version and independent expected result:
Expected positive and negative observations:
Resource limits, deadline, stop conditions and cleanup owner:
Required backup/snapshot, restoration plan or no-change justification:
Prerequisite gates passed / missing:
Go / stop / fallback decision and reason:
```

Record exact necessary values privately; share only consistently redacted aliases. An instructor-supplied address or capture permission must be scoped to the current scenario. Stop if ownership, exposure, permission, route, fixture version, available storage or recovery path is uncertain. Do not infer authorization from a successful connection.

## 5. Tools, packages and compatibility

These are representative Debian/Ubuntu package names, not a universal installation script. Check availability and exact versions locally on each endpoint. Consult installed manuals or help for supported options; no upgrade is required for this curriculum. Package installation belongs to the approved disposable-guest provisioning stage using trusted repositories; never pipe a download directly to a shell. Do not install competing networking or firewall managers for a read-only exercise.

| Function / lab | Commands | Typical package / requirement | Fallback or caveat |
|---|---|---|---|
| Inventory, routing, sockets (01,02,08) | `ip`, `ss`, `tc` | iproute2 | Read-only first; no interface/qdisc mutation |
| Name resolution (01) | `getent`, `dig`, `host`, `nslookup` | libc-bin, dnsutils/bind9-dnsutils | Direct DNS needs approved fixture; NSS result not equivalent |
| Path diagnostics (01,08) | `ping`, `traceroute`, `tracepath`, `mtr` | iputils-ping, traceroute, iputils-tracepath, mtr-tiny | Use only bounded approved destination; blocked ICMP is not measured loss |
| Network manager (01) | `nmcli` | network-manager if already active | Inspect only; alternative manager or pending |
| Socket ownership (02,06) | `ss`, `lsof`, `ps`, `nc` | iproute2, lsof, procps, netcat-openbsd | Owned PID alternative; Netcat variants differ |
| HTTP and TLS (02,03,06,08) | `curl`, `wget`, `openssl`, `jq` | curl, wget, openssl, jq, ca-certificates | Version-specific flags and TLS backend; no global trust change |
| Fixtures (02,03,05–08) | `python3` | python3 standard library | Supplied harness only, no Python course prerequisite |
| SSH (04–07) | `ssh`, `sshd`, `ssh-keygen`, `ssh-agent`, `ssh-add`, `ssh-copy-id` | openssh-client; openssh-server on admitted server only | Existing approved login and host pin needed; no password guessing |
| Transfer (05) | `scp`, `sftp`, `rsync`, `sha256sum`, `cmp` | openssh-client, rsync on both sides, coreutils, diffutils | Local rsync useful but remote gate pending |
| Remote sessions (07) | `tmux`, `ps`, `timeout`, `date` | tmux, procps, coreutils | Local tmux or standalone scripts; no GPU |
| Capture/benchmark (08) | `tcpdump`, `iperf3`, `tc`, `ss` | tcpdump, iperf3, iproute2 | Capture needs permission; use labeled traces if unavailable |
| Common shell/evidence | `bash`, `mktemp`, `stat`, `wc`, `sha256sum`, `df`, `timeout` | bash, coreutils | GNU options may differ; verify installed utility |
| Scoped service logs (04; later projects) | `journalctl`, `systemctl` | systemd where running | No broad raw log or restart; use permitted scoped observation |

Read-only availability example in a dedicated shell (no external probes):

```bash
for tool in bash ip ss getent ping traceroute tracepath mtr dig host nslookup nmcli lsof nc curl wget openssl jq python3 ssh sshd ssh-keygen ssh-agent ssh-add ssh-copy-id scp sftp rsync tmux tcpdump iperf3 tc timeout sha256sum cmp journalctl; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s\tavailable\n' "$tool"
    else
        printf '%s\tunavailable\n' "$tool"
    fi
done
```

Availability is not execution permission or correct implementation. Inspect appropriate version flags (e.g. `ip -V`, `curl --version`, `jq --version`, `openssl version`, `ssh -V`, `rsync --version`, `tmux -V`, `iperf3 --version`) individually if present. Do not use a generic option against every utility. Record server versions separately; do not expose identifying version inventories outside the lab. BusyBox, Fedora/RHEL and BSD variants may differ. Missing packages are not a reason to alter a shared host. A blocked command's status and reason are evidence of the limitation, not the intended networking result.

## 6. Shared workspace and fixture preparation

Run in a new dedicated Bash shell as the admitted ordinary user. Use the individual lab's more specific path rules if they apply. Create separate private workspaces on each VM and for each independent attempt. Never run a lab from a directory containing valuable datasets or an existing repository.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR || exit 1
id -u
stat -c 'owner=%u mode=%a type=%F' -- "$LAB_DIR"
```

Verify ownership, no group/other access, and actual path; stop if UID 0 for ordinary-user activities, path is wrong, or directory not exclusive. A directory can inherit set-group-ID while still excluding group access; use the actual permission bits and lab-specific acceptance requirements. In each new terminal re-establish the exact verified workspace; use quotes for paths and check every `cd`. Do not assign an illustrative IP or hard-coded dynamic port to a variable without verifying it. Avoid spaces in paths used by restrictive SSH/rsync templates, or follow the exact approved wrapper in the lab. Use fresh output names, prevent overwrites, and keep private raw files separate from the sanitized evidence directory. Do not share environment dumps.

| Fixture | Used by | Source and required preparation |
|---|---|---|
| Approved DNS fixture | 01 | Instructor-preconfigured private DNS, known test names/types and expected responses, no external forwarding; no learner resolver mutation |
| Shared `mock_api.py` | 02,03,06,08 | Exact supplied fixture embedded in lab; bind only 127.0.0.1, dynamic port printed, no upstream calls |
| Delayed HTTP and UDP echo | 02,03,08 | Reuse Lab 02 bounded helpers; one synthetic UDP datagram (8 bytes), delayed HTTP controlled application delay |
| Disposable TLS cert/key | 03 | Lab-generated private key and test DNS SAN `lab.test`, local explicit trust only; remove after tests |
| SSH keys and private profile | 04–07 | Verified existing approved access, independent host fingerprint and dedicated trust file; temporary test identities only where authorized |
| Transfer data | 05 | 13-byte CSV original/changed versions and deterministic 4 MiB binary, source manifest before transfer |
| Private forwarding service | 06 | Shared server loopback mock, actual service port, approved local forwarding profile; Jupyter conceptual unless already installed and authorized |
| Finite workload | 07 | Supplied worker, wrapper and verifier; five steps in about 20 s, deliberate exit-7 case, separate controlled interruption |
| Capture and benchmark | 08 | Only owned synthetic traffic, bounded TCP/UDP phases, one-off private iperf3; labeled simulated impairment data |

Do not reimplement the mock unnecessarily. Its contract is HTTP 200 with exactly one JSON object with status `ok` and string request_id on `/health`; the exact shared response is `{"status":"ok","request_id":"lab-01"}` (formatting may differ). `/unready` is HTTP 200 with degraded status, `/broken` is non-JSON, `/unauthorized` 401, `/limited` 429, `/error` 500, unknown path 404. `/echo` supports encoded query values and small JSON POST; `/artifact` is exactly `id,value\n1,5\n` (13 bytes, newline-terminated). GET and HEAD are available. HTTPS uses the explicit test certificate and hostname. The mock does not implement true authentication, rate enforcement, redirects, Range resumption or actual AI inference. Use the lab-specific helpers for additional cases. The separate remote logging lesson has its own instrumented fixture; do not conflate request-ID contracts. Expected output is not measured evidence.

## 7. Execution policies and resource budget

Apply the more specific lab cap when it is narrower. Reconcile any conflict before execution. These are maximum approved teaching settings or scenario-specific values, not recommended production settings.

| Activity | Bound / stopping condition |
|---|---|
| General active probes | One at a time, at most 10 per scenario including failures; no sweeps/scans, no automatic unbounded retry |
| Shared mock | Up to 180 s plus documented grace per phase; actual dynamic port; stop owned service and verify absence |
| Normal curl | Connect 2 s, transfer 4 s, 4 KiB synthetic response limit where specified; verify curl version and independent size |
| Lab 03 retry | One additional attempt only for the documented approved GET case, separate total deadline; no POST retry |
| Lab 04 | One intended denied-key attempt; approved lockout budget; connection 3 s, fixed command 15 s, interactive verification 60 s, agent lifetime 15 min; scoped 30-record log window |
| Lab 05 | Maximum data artifact 4 MiB; rsync 512 KiB/s target; interruption 2 s, normal deadline 30 s, one recovery retry |
| Lab 06 | One foreground tunnel 120 s; mock 180 s; owned port-holder 45 s; no extra forwards |
| Lab 07 | Five-step 20 s primary, 8 s deliberate failure, 25 s normal deadline, 6 s interruption, 4 KiB verifier log limit; no duplicate run |
| Lab 08 | 12 packets, 96-byte snaplen, 10 s capture deadline; one stream, TCP 5 Mbit/s or UDP 2 Mbit/s, 5 s, 2–3 matched trials for approved protocol; fresh one-off server |

Deadlines can have termination grace and do not prove remote descendants stopped. Check both endpoints. Rate settings are pacing targets, not hard instantaneous wire ceilings; packet headers and retransmission add overhead. At 5 Mbit/s for 5 s the theoretical payload target is 3,125,000 bytes; at 2 Mbit/s it is 1,250,000 bytes. The actual values depend on sender/receiver measurements. A classic pcap with 12 records of at most 96 bytes has a theoretical bound of 24 + 12 × (16 + 96) = 1,368 bytes; another format or filesystem overhead changes the estimate. Capture snapshot length is not a privacy guarantee. Keep only scoped, synthetic traffic; no unrelated captures. Count and duration caps do not authorize an otherwise forbidden target.

Network tests must use verified owned loopback or authorized private lab endpoints only. No external DNS probes, public iperf servers, production addresses, public ingress, wildcard listeners, unapproved proxy use, port scans or uncontrolled retries. The explicit `--noproxy '*'` exception applies only to owned loopback fixtures, not to evade organizational proxy rules. Stop on unexpected exposure, authentication mismatch, uncontrolled resource use, changed source fixture, unclear status, unsafe overwrite or recovery failure. Preserve original evidence rather than rerun blindly.

## 8. Security and cross-lab handoff rules

- Host trust: compare server fingerprint with the independent console before accepting it. Use private known_hosts and strict verification; an unverified `ssh-keyscan` result is not independent trust. On mismatch, stop and investigate out of band. Do not remove trusted pins to make a connection succeed.
- User identity: protected private key remains client-side; install only a reviewed public key in the authorized test account. Verify modes and fresh authentication; do not rely on multiplexed sessions or accidental fallback. Never share key material, passphrases, agent sockets or identifying fingerprints. Dedicated agent cleanup does not revoke server authorization.
- Lab 04 → 05–07: the temporary Lab 04 key is revoked as part of the lab. Later labs must use a still-authorized credential, verified freshly, and must not silently reinstall a revoked key. Preserve existing access and do not weaken authorization or daemon policy.
- Lab 04 → 06: the baseline profile clears forwardings. Use a separate explicitly approved forwarding profile, inspect effective configuration and server destination permission, preserve strict host checks and all unrelated restrictions. Do not modify the working baseline profile to bypass policy. Both client listener and server service bind loopback; their addresses refer to different hosts. SSH encryption does not replace Jupyter/application authentication.
- TLS: use the intended hostname and explicit lab trust file. Never disable verification or install the disposable certificate into the global trust store. Use only synthetic headers/body; no real API tokens. Treat verbose output as private.
- Transfer: use exclusive private staging and immutable source manifests. Verify file set, counts, bytes, digests and metadata before publication. No destructive synchronization, unintended overwrite, untrusted manifest paths or automatic publication of partial output. Preserve the previous valid version.
- Remote workload: verify original server, boot context, session and pane identity, worker and result independently. No duplicate launch while outcome unknown. tmux persistence is not checkpoint durability; normal SSH disconnect is not a host failure exercise.
- Privileged work: only Tier C approved one-change procedure with specific backup, snapshot, console and tested recovery access. Do not disable firewalls, SSH/TLS verification, SELinux or AppArmor. Lab 08 uses read-only qdisc inspection and simulated variation; no learner traffic-control mutation is required. Capture privilege is separately authorized.

## 9. Practical workflow: guided to independent

1. Read the exact lab and linked theory. State the engineering question and predict each observation before running it.
2. Fill the admission record; record versions and baseline, confirm actual scope and fixture. Select live path or fallback based on capability, not convenience.
3. Run the guided steps sequentially. Record exit status immediately, including outer deadline and inner command where separately available. Compare the actual result with its expected oracle; stop and diagnose mismatches.
4. Close the guided instructions and plan a fresh independent variant with a different approved fixture, one controlled negative case and the same safety limits. Use the lab's own independent activities, not a supplied answer. Obtain approval if the variant changes any target or privilege.
5. Verify independently: compare expected and actual, use an alternate observation or oracle, distinguish hypotheses from established facts, record residual uncertainty. A second command with the same mistaken assumption is not independent verification.
6. Clean up only owned resources; preserve baseline and reviewed evidence. Reproduce the needed skills in a fresh admitted environment; reviewer checks each mandatory gate.

Examples of the independent *questions* (not solutions): Lab 01, why might NSS and DNS disagree? Lab 02, how can a listening socket coexist with a failed readiness check? Lab 03, which observation distinguishes an HTTP error from a TLS failure? Lab 04, how can you establish that a specific key was actually rejected? Lab 05, what would prove that a recovered artifact matches the intended version? Lab 06, how could a listener exist without an operational destination? Lab 07, how would you decide whether restarting a lost job is safe? Lab 08, which alternative observations could distinguish application delay from transport-related effects? Follow each lab's full independent tasks and evidence gates.

## 10. Evidence collection, verification and retention

Every lab must produce a small reproducible evidence bundle, not merely screenshots. Record actual date/time UTC, environment, approved scope, version, fixture/oracle, test plan and resource limits; command/context, expected vs actual, exit statuses, units/counts, interpretation, competing hypothesis, independent corroboration, limitations and cleanup. Keep raw artifacts private only as long as required for authorized assessment. Do not submit secrets, whole logs, pcap files, broad process lists, raw configs, identifying host details or notebook tokens. Use consistent synthetic labels to retain relationships. Public keys and fingerprints can identify systems; omit unnecessary values.

| Lab | Primary evidence deliverable | Supporting evidence (follow individual file) |
|---|---|---|
| 01 | `interface-route-dns-evidence.md` | Sanitized inventory/lookup/route observations; optional checksum manifest |
| 02 | `listener-evidence.md` | Scoped TCP/UDP/HTTP results and integrity record |
| 03 | `http-tls-matrix.md` | Method/status/body/trust/timing matrix and evidence digest |
| 04 | `ssh-verification-evidence.md` | Sanitized identity, permission, acceptance/rejection and restoration results |
| 05 | `transfer-manifest.tsv`, `transfer-log.md`, `recovery-notes.md` | Fixed source/destination inventory, actual recovery and publication checks, `evidence.sha256` |
| 06 | `tunnel-topology.md` | `listener-results.tsv`, `request-results.tsv`, `cleanup.md`, `evidence.sha256` |
| 07 | `session-evidence.md`, bounded synthetic progress logs | `success-progress.log`, `failure-progress.log`, `interrupted-progress.log`, `job-results.tsv`, `cleanup.md`, `evidence.sha256` (complete scenario; mark omissions) |
| 08 | `network-baseline.md` | `capture-summary.tsv`, `trial-summary.tsv`, `cleanup.md`, `evidence.sha256` |

These names are learner artifacts inside a private run workspace, not extra files in the curriculum tree. Some names are proposed by the individual labs. Preserve the required primary artifacts and explicitly document any unavailable supporting record. Do not fabricate empty "success" rows. Use only the lab-approved exact filenames when creating/checking manifests, not wildcards or untrusted path lists. Verify the approved manifest and compare bytes with the independently constructed expectation. A digest establishes consistency with a trusted digest, not correctness or authenticity by itself. Negative integrity tests modify a separate copy only; never edit the original to conceal failure.

Normalize evidence classifications when summarizing while preserving the lab's original labels:

| Evidence kind | Meaning |
|---|---|
| Actual-local | Personally observed in authorized local execution |
| Actual-private-VM | Personally observed in the approved remote/private environment |
| Supplied-recorded | Instructor-provided measurement, provenance/consent noted; not your execution |
| Simulated | Constructed example or modeled observation |
| Theoretical | Calculation or derived prediction with stated assumptions |
| Expected / documented | Predicted outcome or documented behavior, not observed |
| Pending / blocked | Required evidence absent or unavailable; record reason, next action |
| Not applicable | Legitimately outside applicable scope, with documented equivalent competency where required |

Separate evidence kind from assessment status. A real local script operating on simulated network input is actual script execution plus simulated network data, not a benchmark. A successful verifier can correctly verify a failing workload. A permission error before sending ICMP is blocked, not 100% loss. Missing values use `NA`, `not_reported` or an explicit reason, never zero unless observed or independently calculated. Record actual statuses, not generic pass claims. UTC does not guarantee synchronized clocks.

### 10.1 Reusable evidence and completion records

```text
Run ID / lab / UTC / prerequisite gates:
Authorized topology and owner approval (sanitized):
Versions and fixture/oracle identity:
Scenario ID / evidence kind / predicted result:
Scoped command / actual exit / outer timeout status:
Actual selected output, counts, units or missing reason:
Independent verification / expected vs actual:
Interpretation / competing explanation / unresolved cause:
Cleanup / before-after verification:
Gate status / pending reason / next safe action:
```

Maintain one row for each gate in each lab (G1–G11 as defined in its file) and one summary row per lab. The following table is a blank learning record, not a completed assessment.

| Lab | Theory understood | Guided completed | Independent completed | Evidence path / ID | Gate status | Pending reason / next action |
|---|---|---|---|---|---|---|
| 01 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 02 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 03 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 04 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 05 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 06 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 07 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |
| 08 | Not assessed | Not assessed | Not assessed | — | Not assessed | — |

## 11. Troubleshooting, blocked paths and minimum completion

| Lab | If capability is unavailable | What remains pending for full mastery |
|---|---|---|
| 01 | Local read-only route/NSS and labeled DNS/trace observations | Actual required peer, DNS, bounded ICMP/path evidence; optional manager alternative only with justification |
| 02 | ss + owned PID if lsof absent; labeled UDP fallback if no permitted fixture | Required TCP/HTTP, negative case and UDP exchange not demonstrated remain pending |
| 03 | Documented TLS and status samples if no admitted certificate fixture | Actual verified HTTPS and negative tests, plus any missing HTTP/integrity/timing tests |
| 04 | Offline config/fingerprint reasoning and synthetic evidence | Actual key generation, independent pin, login, denied key, revocation and baseline access |
| 05 | Local rsync, integrity and recovery tests | Remote SCP/SFTP and rsync-over-SSH, actual receiver checks and recovery |
| 06 | Topology diagram, local mock/checker and bind conflict | Actual scoped tunnel, peer exposure, destination failure and teardown |
| 07 | Path L local tmux; Path O standalone worker/verifier | Remote reattachment, session identity and separate-pane failure; O cannot pass live tmux gates |
| 08 | Local application/UDP observations and labeled synthetic comparisons | Actual capture, required ICMP and capped benchmark evidence; live impairment itself not required |

When a diagnostic command fails, distinguish missing utility, unsupported option, permission block, timeout, missing listener, protocol failure and application contract failure. Review relevant evidence from the correct vantage point; do not restart services or broaden permission reflexively. The lab's specific acceptance table decides which optional alternative is valid; a mandatory live skill cannot be marked not applicable merely because the environment lacks it. If a route/path fixture has no intermediate hop, do not invent one. If a DNS service is not installed, do not query arbitrary public DNS as substitute. If capture produces fewer than 12 packets, record actual count; absence from a bounded trace does not prove an event never occurred.

## 12. Cleanup, rollback and recovery checklist

Perform cleanup at the end of every phase and every lab, including failures. Review actual owned process identity, account, path, socket and endpoint before stopping anything. Use the lab's targeted termination and cleanup steps, not broad process kills, wildcard deletion, arbitrary home-directory cleanup, or firewall resets. Close connections you created; do not destroy independent recovery access until baseline verification passes. If a deadline terminated the client, independently verify the remote side before assuming completion or retrying.

| Lab | Required final verification |
|---|---|
| 01 | No changes to primary interfaces, routes or DNS; any approved fixture stopped or left in its documented instructor-owned baseline |
| 02 | Owned HTTP/UDP/holder listeners removed; stopped-endpoint test interpreted with possible port reuse; no unrelated process stopped |
| 03 | Owned HTTP/delay/TLS fixtures gone; disposable key/cert removed after assessment; global trust unchanged |
| 04 | Remove only temporary authorization after alternate access verified; fresh denied test and fresh baseline login; stop only dedicated agent, remove disposable credential securely as directed |
| 05 | Receiver transfer tasks stopped; only owned failed staging/partial artifacts removed; prior verified version preserved; no unintended deletes |
| 06 | Tunnel and owned port-holder gone; private mock stopped; negative local access and baseline management access verified |
| 07 | Owned workload and exact tmux session cleaned; verify scoped process state and preserve result logs; no global server kill |
| 08 | Capture and benchmark processes stopped on both sides; listener gone; raw capture removed after approved assessment; configuration unchanged or instructor-restored and verified |

For any authorized Tier C change, retain snapshot, exact backup and independent console; restore reviewed original configuration and test both expected access and denied path. Never delete an existing root qdisc assuming it restores the original one. A read-only comparison with no mutation is configuration preservation, not proof of a successful rollback experiment. If restoration fails, stop, retain recovery access, report and resolve with the owner. Do not share raw evidence while unresolved.

## 13. Laboratory-completion and mastery criteria

All eight labs have their own eleven acceptance gates. Use those exact tables as the authoritative practical rubric; this guide does not impose a percentage score or replace required evidence. The common acceptance rule is conjunctive: prerequisite readiness, authorization and safety, correct independent execution, correct interpretation, independently verified results, privacy and cleanup must all hold for the applicable mandatory gates.

| Status | Meaning |
|---|---|
| Not assessed | No assessment yet |
| Guided complete | Guided procedure followed and documented; not independent mastery |
| Conceptual complete | Reasoning and calculations verified with appropriate evidence labels; live gaps remain |
| Partial / pending | Some gates passed but missing mandatory practical or reviewer evidence |
| Blocked | Environment, permission or unresolved safety issue prevents execution |
| Fail / remediation | Incorrect result, insufficient evidence or safety violation; correction and re-verification required |
| Practical pass | All mandatory applicable gates independently demonstrated with safe execution and verified cleanup |

Full laboratory mastery requires every required live gate and independent practice, including the approved negative case, with no fabricated observations or credential exposure. Reading alone, successful guided execution, a screenshot, exit zero, a passing unit test, a matching digest or simulated results do not suffice. Reject unsafe or fabricated submissions regardless of other scores. In a new authorized workspace, a reviewer should reproduce relevant observations or independently inspect the original evidence and verify the oracle, exit status, limits and cleanup. Record review date, reviewer role, applicable gate outcomes, evidence references, limitations, remediation and decision. Do not claim independent reviewer approval if none occurred.

After remediation repeat only the affected safe tests, in a fresh approved attempt, and preserve earlier results. Do not overwrite or retroactively recategorize simulation as measured. Proceed to a dependent project only when its required prerequisites are met; a conceptual project plan may be studied while live gates remain pending, but not certified as executed.

## 14. Downstream project and module navigation

After the required lessons and laboratories, use the project guides in the original tree as they become available. Projects integrate prior evidence and require independent implementation, not copied guided solutions.

| Project | Main lab evidence reused |
|---|---|
| [Secure remote Linux engineering workstation](../Projects/01-secure-remote-linux-engineering-workstation.md) | 01–04, 06–07; SC01–06, lessons 33 and 35 awareness; relevant secure transfer and hardening skills |
| [Resumable dataset and model artifact transfer workflow](../Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) | 04–05; trusted manifests, recovery and publication |
| [AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | 01–03; 04/06 for remote branch; 08 baseline interpretation; lessons 34–35 |

Read [Projects/README.md](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) when available. Consult the [module entry point](../README.md), [command cheat sheet](../command-cheat-sheet.md), [command recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md), [practice questions](../practice-questions.md) and [mastery assessment](../mastery-assessment.md) for subsequent review when those files are present. Pending files are navigation destinations, not evidence that their contents exist or have been approved. The next scheduled curriculum file is the secure remote Linux engineering workstation project. Reuse verified lab evidence without expanding targets or revealing credentials.

Before leaving this directory, review all eight summary rows, identify every unresolved practical gate, verify that no test resource remains unintentionally active, and name the next safe action. The objective is independent, repeatable and secure engineering judgment, not merely completing a sequence of commands.
