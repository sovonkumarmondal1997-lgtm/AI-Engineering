# Lab 01 — Interface, Route and DNS Diagnosis

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Directory:** `Labs/`  
**Original file:** `01-interface-route-and-dns-diagnosis.md`  
**Scheduled file:** 38/57  
**Level:** Beginner → independent foundational Linux network diagnosis  
**Suggested active study time:** 90–150 minutes (excluding VM provisioning and prerequisite remediation).

> **Execution boundary:** This is a read-only inspection and bounded connectivity laboratory. Run active tests only against your own loopback or explicitly approved isolated lab endpoints. Do not change addresses, routes, DNS, firewall rules, network profiles, privileges or the primary network connection. All sample output in this file is illustrative unless you record your own observed result. Completing the document is not the same as demonstrating the lab competencies.

## 1. Laboratory purpose and engineering problem

Imagine you are preparing a Linux workstation for AI engineering. A colleague reports that a private service cannot be reached by its name. The machine has an IP address, but that alone does not tell you whether its link works, whether the correct route exists, whether a neighbor can be reached or whether the name resolves to the intended server. A premature network reset could interrupt ongoing work and destroy evidence.

Your task is to produce a small, reproducible diagnostic record. You will examine the current networking context, distinguish local from remote addresses, calculate a subnet, determine how Linux would route traffic, compare the system resolver with a direct DNS query, and make bounded connectivity observations. You will identify the narrowest failure hypothesis justified by the evidence, not guess a cause from a single command.

The laboratory consolidates SC01; it is not a second networking theory course. Later Lab 02 checks sockets and HTTP endpoints, and Project 03 integrates this work into a service diagnostic runbook. You are not asked to operate a production DNS server, design dynamic routing protocols, change security policy, or use a paid API.

### Learning objectives

By completing the practical activities and independently verifying the results, you should be able to:

- Identify the current namespace, authorized interfaces, administrative and operational state, MAC address where applicable, IPv4/IPv6 address and prefix.
- Explain loopback scope, calculate an ordinary IPv4 subnet, and recognize IPv6 prefixes and scoped addresses.
- Identify directly connected routes, a default route if one exists, and the actual destination-specific route lookup.
- Interpret ARP/IPv6 neighbor information without claiming an empty or stale cache means network failure.
- Inspect the local hostname-resolution configuration without modifying it; compare `getent` with `dig`, `host` and `nslookup`.
- Recognize DNS success, no requested record, NXDOMAIN, SERVFAIL and a timeout as distinct observations.
- Use count-limited ping and path probes; distinguish network replies, command failures and denied raw-socket permissions.
- Inspect NetworkManager profiles when that manager actually owns the lab connection; distinguish persistent settings from the current kernel state.
- Develop a justified diagnosis, record exit statuses and limitations, and propose a safe next test or escalation.

## 2. Prerequisites and associated theoretical lessons

Read or revise the following exact lessons before doing the corresponding activity. Use the original numbering and order; lesson 29 belongs to SC01 and is not a missing topic between lessons 07 and 08.

| Lesson | Capability reused in this lab |
|---|---|
| [01-network-interfaces-ip-addresses-subnets-and-loopback.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | Interfaces, IP address, prefix, loopback |
| [02-ip-addr-link-route-and-neighbor.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | Kernel networking inventory |
| [03-hostname-hosts-resolv-conf-and-nss-resolution.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | Hostname, hosts file, resolver and NSS |
| [04-ping-and-icmp-connectivity-limitations.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | Bounded ICMP and interpretation |
| [05-ip-route-get-default-gateway-and-routing-diagnosis.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Route lookup, gateway and longest prefix |
| [06-traceroute-tracepath-and-mtr.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | Path and path-MTU awareness |
| [07-getent-hosts-dig-host-and-nslookup.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | DNS query types and failure distinctions |
| [29-networkmanager-nmcli-and-network-configuration-awareness.md](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | Configuration ownership and profile state |

Upstream reuse: binary arithmetic and networking from `01-Computer & Digital Foundation/`; safe execution, private workspace and evidence gates from `00-Stage-1-Overview/`; shell quoting, exit status and streams from module 01; least privilege and file permissions from module 02; structured evidence and redaction from module 03. If the stage's mastery gate is incomplete, remediate the missing skill before its dependent exercise. Reading the earlier lessons does not prove mastery.

**Admission self-check (answer before proceeding):** Can you explain `/24`, identify a local interface without editing it, distinguish a failed command from a successful command with empty output, and state which network you are permitted to inspect? Can you create a private file and capture the status of a command immediately? If not, revise the corresponding upstream topic first. The optional [laboratory guide](README.md) is scheduled later; use the module roadmap's §4 safety and evidence contract until it is available. Do not assume that an unavailable link has already been generated.

## 3. Computing environment, authorization and tools

### 3.1 Choose a path and record the boundary

| Path | Environment | What you can demonstrate | What remains pending if you only use this path |
|---|---|---|---|
| A | One authorized Linux machine/guest, ordinary user; local loopback only | Read-only link/address/route lookup, local NSS, bounded loopback probes if permitted | Actual peer, neighbor changes, lab DNS and routed path observations |
| B | Two disposable Linux VMs on an isolated internal switch, approved test accounts and preconfigured lab DNS | Peer and neighbor inspection, direct DNS and NSS comparison, bounded peer probes | Routed intermediate hops unless a separate approved routed topology exists |
| C (conceptual fallback) | No appropriate tool or lab available | Subnet calculations, interpretation of supplied synthetic observations, safe test planning | All corresponding unexecuted practical competencies |

For Path B, verify console access and a known-good snapshot before starting; this lab does not need state-changing configuration or an SSH connection. Prefer a supported Ubuntu LTS guest; Fedora/RHEL and Debian are also suitable with matching tools. A lightweight guest may use 1–2 vCPUs, 1–2 GiB RAM and 10–20 GiB disk depending on the image; these are planning estimates, not minimum requirements. A separate VM is not a requirement for Path A. No GPU, cloud subscription, public VM or real credentials are required.

Do not bridge the lab to the real LAN or expose a port to the Internet. Private IP ranges do not by themselves establish isolation. A host-only switch may include the physical host; prefer an internal switch with no external attachment. Disable unintended port mappings and routes in the *pre-provisioned* lab through the approved hypervisor setup, not through ad hoc commands in this exercise. If the VM is not already safely prepared, stop and ask the lab administrator or use Path A. Never alter the host Wi-Fi, VPN, DNS, gateway or firewall to make the lab work.

### 3.2 Tools and availability

| Tool | Typical Debian/Ubuntu package | Role / fallback |
|---|---|---|
| `ip` | `iproute2` | Essential inventory and route decisions |
| `getent` | `libc-bin` | System NSS lookup (glibc) |
| `ping` | `iputils-ping` | ICMP; permission failure is a blocked test |
| `traceroute` | `traceroute` | Bounded path probes; use supplied trace if unavailable |
| `tracepath` | `iputils-tracepath` | Path and MTU awareness, optional alternative |
| `mtr` | `mtr-tiny` or `mtr` | Repeated path statistics; optional, permission dependent |
| `dig`, `host`, `nslookup` | `dnsutils` or release-specific BIND packages | Direct DNS comparison; if absent, use supplied evidence |
| `nmcli` | `network-manager` | Only when NetworkManager is installed and manages the lab network |
| `timeout`, `date`, `mktemp`, `stat`, `sha256sum` | `coreutils` | Execution limits, workspace, evidence integrity |
| `bash`, `grep`, `awk` | Distribution packages | Shell and scoped text inspection |

On Fedora/RHEL verify package names with the approved distribution package manager; BIND clients often come from `bind-utils`. BusyBox implementations and minimal containers may not support the flags below. Check installed manuals before use. Do not install/start a competing network manager or grant capabilities on your primary system. If packages must be installed, arrange this with the lab owner during provisioning from trusted distribution repositories; disconnect unintended egress before tests. This lesson never requires an installation command on your current machine.

## 4. Topology and laboratory fixture contract

### 4.1 Path A: local loopback

```text
Authorized Linux namespace
  ordinary user -> ip route get / getent / bounded probe
                     |
                     +-- lo: 127.0.0.1 (IPv4), ::1 (IPv6, if enabled)
No peer or external service required.
```

A loopback address is scoped to the current network namespace; it does not refer to the physical host when you are inside another namespace. The interface often reports `UNKNOWN` operational state; inspect flags and context rather than treating that label as failure. A successful loopback lookup or probe proves nothing about the physical NIC, gateway, public DNS or remote service.

### 4.2 Path B: isolated peer and DNS

```text
Client VM (example lab0)           Server VM (example lab0)
192.168.56.10/24                    192.168.56.20/24
        |                                   |
        +-------- isolated switch ----------+
             no real-LAN uplink or port forwards
                                    optional approved DNS: UDP/TCP 53
                                    authoritative local test zone only
```

The numbers and interface labels are examples, not discovered values. Have the lab owner supply actual authorized IPs, prefix, interface, namespace, DNS server and exact fully qualified test names. Verify the two systems' consoles and addresses. The basic two-peer topology does not need a router/default gateway. If an instructor provides a separate routed topology, record its approved hops; do not introduce a gateway yourself. Use `ip -6` for IPv6 evidence if enabled; don't invent a peer IPv6 address or force-enable IPv6 to complete the exercise.

For the DNS portion, the instructor may prepare a local-only authoritative DNS service on the approved server, with no recursion/forwarding to external resolvers. The following is a fixture specification, not an instruction to edit real DNS or hosts files. Substitute only values from the approved lab inventory. The example zone `lab.test.` is private to the exercise. Each record/absence should be confirmed on the server console by the lab owner before your tests; keep this fixture manifest separate from the client's observed answers.

| Fixture item | Expected configured value (illustrative) |
|---|---|
| `server.lab.test.` | A = `192.168.56.20`, TTL 60 seconds |
| AAAA for `server.lab.test.` | No AAAA record in IPv4-only fixture (NOERROR with no requested answer); alternatively preapproved actual IPv6 record |
| `local-only.lab.test.` | Present in client local hosts mapping to the server address; absent from DNS zone |
| `missing.lab.test.` | Absent DNS name, no wildcard records |
| NSS | Client approved configuration uses local files before DNS, with owner-confirmed action rules |
| Resolver | Approved DNS path confined to the isolated lab; no search suffix that escapes the lab |

A DNS service running on UDP/TCP 53 must already be prepared by the lab owner. DNS server configuration and intentionally broken resolver services are out of scope. Without a suitable fixture, skip active direct queries and use §12. Do not use public DNS as a substitute. No test credentials, datasets, file downloads or application workload are needed. If using a mock service from another lab, it is not necessary for this one and must be stopped by its owner at the end.

## 5. Safety, limits and evidence workspace

Classify each action *before* executing it:

| Classification | Examples | Authorization, limits and stop condition |
|---|---|---|
| Read-only kernel inspection | `ip ... show`, `ip route get` | Ordinary user, current approved namespace; no external packets required. Stop on unexpected target or namespace. |
| Local configuration inspection | `getent -s files`, scoped reads of `/etc/hosts`, `/etc/nsswitch.conf`, `nmcli ... show` | Private evidence only, no secrets; no edit or reload. Normal NSS lookup may cause network traffic. |
| Active name resolution | `getent` through NSS, `dig`, `host`, `nslookup` | Only verified local mapping or isolated DNS fixture; one query command at a time, outer deadline 6 seconds, no public resolver, no zone transfer. |
| Active connectivity | `ping`, `traceroute`, `tracepath`, `mtr` | Exact approved address only; at most three Echo Requests per ping; traceroute maximum 3 hops and 1 probe/hop; optional tracepath max 4 hops and deadline; optional mtr 3 cycles and max 3 hops. |
| State-changing or elevated | Configuration edits, interface toggles, cache flushes, `sudo` for probes | Not authorized by this lab. Do not execute them. |

Use one command at a time, no loops over addresses, no scanning. Stop after an unexpected route, unknown answer, permission denial, unexpected destination, unplanned egress or deadline. Per scenario (local loopback/NSS, private peer connectivity, or approved DNS comparison) plan no more than 10 active command attempts (including failures); record each scenario separately before starting; a multi-probe tool may generate multiple packets within its own documented limit. Use fewer when the evidence is sufficient. MTR, tracepath and traceroute have different internal probe behavior; the external deadline is an additional safeguard, not a guarantee of an exact packet count. Never troubleshoot an access denial by broadening permissions. If you cannot verify isolation, use only approved loopback/file-only inspection or fallback.

Start a dedicated Bash shell as an ordinary user. If any precondition fails, do not continue the corresponding block. `timeout` examples assume GNU Coreutils. `-k 1s` supplies a further one-second grace after the initial deadline; exit 124 normally indicates the timeout was reached, and a forced kill may yield 137. Neither is a network response code.

```bash
id -u
# If this prints 0, stop and use the ordinary authorized test account.
uname -r
ip -V
getent --version | head -n 1
for tool in ip getent ping traceroute tracepath mtr dig host nslookup nmcli timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable; plan fallback\n' "$tool"
    fi
done
```

Record actual versions for tools you use (e.g. `ping -V`, `traceroute --version`, `dig -v`, `nmcli --version`, as supported). Record operating system release, VM/WSL/container/native, UID and namespace privately; never publish the actual machine name or namespace inode unless needed and approved. `cat /etc/os-release` is generally safe within your lab, but review before sharing. Make a private workspace:

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab01.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
# Stop if the preceding line failed; verify the path before writing.
printf 'workspace=%s\n' "$PWD"
stat -c '%a %u %n' "$LAB_DIR"
date -u '+%Y-%m-%dT%H:%M:%SZ'
readlink /proc/self/ns/net
```

Use unique output names. The directory should belong to your ordinary user and be accessible only to that user (normally mode 700; inherited set-group-ID can appear as 2700, which still gives no group or other access). The host/network identifier is private. Record raw output only when the scope is appropriate and the data is synthetic; otherwise copy only selected redacted fields into a new evidence document. Avoid screenshots of entire network inventories. Never paste resolver addresses, MAC addresses, hostnames, SSIDs, UUIDs, search domains or real internal topology into public work. Redact consistently (e.g. `lab-client`, `lab-peer`, `lab-nic`); keep required synthetic prefix arithmetic intact.

For interactive inspection, execute a command and record its status immediately, before any other command. Do not infer success from the status of a later `echo` or pipeline. Example on loopback:

```bash
ip -br addr show dev lo
rc=$?
printf 'inspection_exit=%s\n' "$rc"
```

A return code of zero can accompany an empty inventory. Record absence explicitly; it is not necessarily an error. Do not run the remaining steps as a single unreviewed script. Throughout this lab use **predict → execute → observe → interpret → corroborate**. A failed or unavailable tool is an outcome to record, not permission to try uncontrolled alternatives.

## 6. Guided activity A — identify interfaces and address scope

**Prediction:** Which addresses should belong to your current loopback interface? Which data can a link-state command show that an address command cannot?

Start with the narrowest safe queries (Path A or B):

```bash
ip -br link show dev lo
ip -br addr show dev lo
ip -4 addr show dev lo
ip -6 addr show dev lo
```

`-br` is a compact display; `-4` and `-6` select protocol family. `show dev lo` narrows observation to the loopback device. Example output (illustrative; IPv6 may be absent):

```text
lo    UNKNOWN    00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
lo    UNKNOWN    127.0.0.1/8 ::1/128
```

Read `UP` as administrative enablement; `LOWER_UP` reflects lower-layer indication where meaningful, and the state column is operational. Loopback is virtual, not an Ethernet NIC connected to a cable. `127.0.0.1/8` is an assigned address with a prefix, not 8 bits of address space in total. `::1/128` is an IPv6 host address; IPv6 has 128 bits and no broadcast address.

In a dedicated Path B VM whose **whole** interface inventory is approved, examine:

```bash
ip -br link
ip -br addr
```

Then narrow detail to the actual inventoried interface (example only; do not use `lab0` unless it is your interface):

```bash
# In Path B only, after confirming the actual interface name:
read -r -p 'Approved lab interface name: ' LAB_IF
ip link show dev "$LAB_IF"
ip -4 addr show dev "$LAB_IF"
ip -6 addr show dev "$LAB_IF"
```

Do not continue if the interface name is empty, unknown or not in the authorized topology. Record flags, MTU in bytes, link type, IPv4 prefix and scope, IPv6 prefix/scope and any absence. Physical vs virtual cannot always be determined from the name alone; use approved hypervisor/device inventory. A globally scoped Linux address is not necessarily publicly routable, and a private address is not proof of security. Link-local IPv6 addresses such as `fe80::/10` need interface scope in contexts where multiple links may use the same addresses. Do not test a random link-local peer.

Fill the table for actual scoped observations (or mark pending):

| Field | Loopback | Lab NIC (Path B) |
|---|---|---|
| Namespace label | | |
| Interface / type | | |
| Administrative flags | | |
| Operational state | | |
| MTU (bytes) | | |
| IPv4 address/prefix | | |
| IPv6 address/prefix/scope | | |
| Evidence ID / status | | |

**Checkpoint:** Identify an address, an interface state and a missing/optional field without assuming service reachability. If no IPv6 address exists, record the absence rather than forcing a configuration change.

## 7. Guided activity B — calculate and interpret a subnet

The following is the roadmap's mathematical example, **not a configuration to install**. You receive address `192.168.56.34/27`. Determine its network and conventional host range by hand.

1. IPv4 has 32 bits. Host bits = `32 − 27 = 5`.
2. Number of addresses = `2^5 = 32`.
3. Mask = `255.255.255.224`, last octet `11100000` (three network bits in last octet).
4. Last-octet block size = `256 − 224 = 32`.
5. The blocks begin 0, 32, 64, 96, ... . 34 lies in the 32–63 block.
6. Network = `192.168.56.32`; broadcast = `192.168.56.63`.
7. Conventional usable addresses = `.33` through `.62`, count `32 − 2 = 30`.

```text
34  = 00100010 (address last octet)
224 = 11100000 (mask last octet)
AND = 00100000 = 32
```

Do not subtract two for every prefix indiscriminately: IPv4 `/31` point-to-point and `/32` host routes are special cases. IPv6 `/64` has `2^64 = 18,446,744,073,709,551,616` address combinations, not an IPv4-style broadcast/usable-host formula. The size of a prefix does not mean all addresses should be assigned or probed.

For an optional independent arithmetic cross-check (Python standard-library helper, not a Python prerequisite):

```bash
python3 - <<'PY'
from ipaddress import ip_interface, ip_network
n = ip_interface('192.168.56.34/27').network
print('network:', n.network_address)
print('mask:', n.netmask)
print('broadcast:', n.broadcast_address)
print('total:', n.num_addresses)
print('conventional usable:', n.num_addresses - 2)
print('IPv6 /64 combinations:', ip_network('2001:db8::/64').num_addresses)
PY
```

The documentation IPv6 prefix above is purely for calculations. The helper computes mathematical properties; it does not send packets or discover a network. Compare your hand calculation first. Then calculate the actual authorized lab prefix and determine whether the peer is in it (Path B). Never assign example addresses to your existing network.

## 8. Guided activity C — inspect routes, gateway and neighbor state

### 8.1 Local route decisions

Predict whether the destination `127.0.0.1` uses a gateway. Run:

```bash
ip -4 route get 127.0.0.1
ip -6 route get ::1
```

Run the IPv6 lookup only when enabled; record an unsupported family/route as pending or absent. Typical illustrative result for IPv4:

```text
local 127.0.0.1 dev lo src 127.0.0.1 uid 1000
    cache <local>
```

`local` indicates a local destination, `dev lo` the associated device, `src` the selected source where reported. The UID and other fields vary. `route get` requests a kernel lookup; it is not a packet delivery test. Linux may consider policy rules, marks, namespace, source, family and table, not just the main table's longest prefix. It may resolve a route even if the link/neighbor/service later fails.

### 8.2 Path B route inventory and default gateway

On an approved disposable VM where the full route inventory is synthetic, inspect:

```bash
ip -4 route show
ip -6 route show
ip rule show
ip -6 rule show
```

The route listing defaults to the main table when applicable; policy rules can select other tables. Identify `default` if it exists; `via` indicates a next hop; `dev` the interface; `src` preferred source where supplied; `metric` participates in route selection among applicable routes. A default route may be absent by design in this isolated VM. Do not add one. The private peer needs a directly connected route or another explicitly approved route, not Internet access.

Record the actual inventoried IPv4 peer, **not a guessed address**:

```bash
# Path B only; confirm the value against the server console and scope first.
read -r -p 'Approved numeric IPv4 peer address: ' LAB_SERVER
ip -4 route get "$LAB_SERVER"
rc=$?
printf 'peer_route_exit=%s\n' "$rc"
```

If the result has an unexpected interface, next hop, source address, destination type or no route, stop all active peer tests. Never assume a private address cannot be routed out through a VPN or NAT. If you have approved IPv6 peer evidence, repeat the equivalent `ip -6 route get` lookup with the inventoried numerical IPv6 address and scope; otherwise IPv6 peer path is pending.

**Worked route example (illustrative, never install):** suppose a single selected table contains connected `192.168.56.0/24 dev lab0`, `192.168.56.32/27 via 192.168.56.1 dev lab0`, and `default via 192.168.56.254 dev lab0`. Assuming valid next hops and no overriding policy, `.34` matches both `/24` and `/27`, so `/27` wins; `.80` matches `/24` but not `/27`, so `/24` wins. A route for a different prefix is not chosen simply because it appears first. In real Linux configuration the selected route must be verified with `ip route get` using the relevant context. The hypothetical example does not authorize sending traffic to those gateways.

### 8.3 Neighbor inventory

First local inspection:

```bash
ip neigh show dev lo
```

Empty output can be normal; loopback does not require Ethernet neighbor resolution. For Path B use the verified interface only (before and after the approved ping in §11):

```bash
ip -4 neigh show dev "$LAB_IF"
ip -6 neigh show dev "$LAB_IF"
```

The IPv4 neighbor table relates on-link IP addresses to link-layer addresses (ARP); IPv6 uses Neighbor Discovery. If the route uses a router, the next hop is generally the neighbor, not the remote endpoint. Inspect `lladdr` and state only for your authorized peer/next hop.

| Example state | Interpretation | Safe next action |
|---|---|---|
| REACHABLE | Recently confirmed reachable by the kernel's mechanism | Corroborate with approved peer/application test if needed |
| STALE | Cached mapping not recently confirmed | Observe further; not proof of failure |
| DELAY / PROBE | Reachability confirmation in progress | Observe a later bounded snapshot |
| INCOMPLETE / FAILED | Address resolution incomplete or failed | Check topology, interface, peer and route; no cache flush |
| Empty | No visible entry in this view | Could be no traffic, loopback, or different namespace; verify context |

Save a before/after observation, including time and whether a probe ran. Do not clear caches, populate entries manually, or bring interfaces down. No neighbor change is guaranteed if an entry already exists or the probe is blocked.

## 9. Guided activity D — inspect hostname resolution and NSS

### 9.1 Observe local mapping and resolver configuration

Read only allowed lab information. On a non-disposable machine, inspect just loopback mapping and avoid displaying real resolver addresses/search domains. `hostname` returns the local label, which is not proof of DNS registration; do not publish it.

```bash
# Local hostname and selected local config, private observation only.
hostname
grep '^hosts:' /etc/nsswitch.conf
awk '$1 == "127.0.0.1" || $1 == "::1" {print}' /etc/hosts
ls -l /etc/resolv.conf
```

Review that `/etc/hosts` actually maps `localhost` to loopback, and review NSS ordering/actions. On some systems `/etc/resolv.conf` is a symbolic link managed by systemd-resolved, NetworkManager or another manager. The link target or a regular file alone does not prove resolver ownership. For a disposable synthetic VM only, inspect the applicable directives privately:

```bash
grep -E '^[[:space:]]*(nameserver|search|domain|options)[[:space:]]' /etc/resolv.conf
```

`nameserver` identifies configured DNS targets; `search` may expand short names; `options` may change lookup behavior. A local stub such as `127.0.0.53` on some installations can forward queries elsewhere. Never edit, overwrite, relink or restart resolver configuration to complete this exercise. Record manager ownership as unknown if you lack evidence.

### 9.2 Compare files-only and normal NSS

The glibc `getent -s files` option overrides the configured service for this lookup. Check local support first. This is a per-command source selection, not a persistent NSS change. Start with:

```bash
timeout -k 1s 4s getent -s files hosts localhost
rc=$?
printf 'files_lookup_exit=%s\n' "$rc"
```

Only run normal NSS for `localhost` once the local mapping and lookup path have been verified to remain within the authorized scope (e.g. files first, successful local lookup returns, no external fallback; or isolated Path B). Some NSS implementations or action rules differ. If uncertain, stop after files-only inspection. Do not query unapproved names.

```bash
timeout -k 1s 4s getent hosts localhost
rc=$?
printf 'hosts_lookup_exit=%s\n' "$rc"
timeout -k 1s 4s getent ahosts localhost
rc=$?
printf 'ahosts_lookup_exit=%s\n' "$rc"
```

Illustrative `getent hosts` output: `::1 localhost`. `ahosts` may list STREAM/DGRAM/RAW entries for the same address; these are socket type records, not three distinct servers or live listening sockets. Address family selection and order can differ; `hosts` need not list both IPv4 and IPv6, and `ahosts` uses address-selection behavior of the system library. In glibc, getent exit 0 indicates success, 2 that one or more supplied keys could not be found, and other codes can indicate different failures (consult installed manual). An external timeout 124 is a wrapper observation, not getent's own result.

**Checkpoint:** Draw the lookup path for your actual configuration. Why might an application using NSS obtain an address even if direct DNS has no record? Why might an application using a separate resolver/proxy disagree? Distinguish name resolution from routing and service health.

## 10. Guided activity E — compare direct DNS queries (Path B only)

### 10.1 Preflight and query budget

Use only the fixture in §4.2. Confirm the DNS server's console-owned address, its zone, transport and scope; confirm no upstream forwarding. A direct DNS query sends traffic, even when the result is negative. Before querying, verify route and expected interface. Use fully qualified names with trailing dots to avoid search-domain ambiguity; do not run dig without arguments, `+trace`, AXFR, arbitrary public queries or queries to random DNS servers.

```bash
# Path B only: enter the actual approved numeric DNS server and name.
read -r -p 'Approved numeric IPv4 DNS server: ' LAB_DNS
read -r -p 'Approved fully qualified test name (include final dot): ' LAB_NAME
ip -4 route get "$LAB_DNS"
```

Stop if either value is empty/unapproved, or route selection is unexpected. Confirm that the local service is ready via the owner, not by scanning ports. The commands below assume ISC BIND tools; use installed manuals, and run them individually. `dig -r` ignores the user's `.digrc` so unexpected defaults do not alter the test; `+norecurse` requests a nonrecursive answer from the authoritative lab fixture. `+time=2` and `+tries=1` bound query waiting/retries; the outer timeout bounds the whole command. DNS can use TCP (for example after truncated UDP replies); this is not a guarantee of exactly one packet. The server must allow only the lab's authorized traffic.

### 10.2 A and AAAA queries

```bash
timeout -k 1s 6s dig -r @"$LAB_DNS" "$LAB_NAME" A +norecurse +time=2 +tries=1
rc=$?
printf 'dig_A_exit=%s\n' "$rc"
timeout -k 1s 6s dig -r @"$LAB_DNS" "$LAB_NAME" AAAA +norecurse +time=2 +tries=1
rc=$?
printf 'dig_AAAA_exit=%s\n' "$rc"
```

Read the header status, queried name/type/class, answer count, answer data/TTL, authority where relevant and reported server. Do not use `+short` for diagnosis because important context is lost. Example reduced output (illustrative, not executed):

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; QUESTION SECTION:
;server.lab.test. IN A
;; ANSWER SECTION:
server.lab.test. 60 IN A 192.168.56.20
;; SERVER: 192.168.56.20#53(192.168.56.20)
```

The sample shows an authoritative reply with a 60-second TTL for an A record. A TTL controls caching lifetime, not guaranteed service uptime. A valid response can carry an error code: for example BIND dig can return exit 0 for NXDOMAIN; therefore inspect the DNS header rather than just the shell status. NOERROR with zero matching answers is not NXDOMAIN. The authority section may include a negative response SOA. SERVFAIL means the server could not complete the query; it is not proof of a particular underlying fault. Timeout means no usable reply within the observed deadline; it is not a DNS response code.

### 10.3 Alternative lookup tools and source comparison

For the same approved name and explicitly selected server, compare BIND tools (one at a time; no new target). `host -t A` selects record type; `-W 2` sets wait time. `nslookup -type=A` selects type in noninteractive mode. These tools may use recursion flags/defaults different from dig; the fixture must have no upstream recursion regardless. If syntax differs, skip rather than guessing.

```bash
timeout -k 1s 6s host -t A -W 2 "$LAB_NAME" "$LAB_DNS"
rc=$?
printf 'host_exit=%s\n' "$rc"
timeout -k 1s 6s nslookup -type=A "$LAB_NAME" "$LAB_DNS"
rc=$?
printf 'nslookup_exit=%s\n' "$rc"
```

Compare addresses and DNS errors, not superficial output format. To compare with an application-style lookup, use the same name via approved NSS, only after verifying that the resolver route and all possible lookup sources remain confined to the lab. For files-only alias comparison use the exact approved local alias supplied by the fixture owner; normal NSS may differ depending on actions and trailing-dot handling. Test the local hosts name exactly as configured and the fully qualified DNS name including its final dot; record spelling as part of the evidence.

```bash
timeout -k 1s 4s getent ahosts "$LAB_NAME"
rc=$?
printf 'nss_lab_name_exit=%s\n' "$rc"
```

For the guided negative DNS case select the approved missing name from the fixture manifest (not an invented external domain). Use one bounded `dig` query. Record its response code and whether an answer exists.

```bash
# Confirm the exact missing name is listed in the approved fixture manifest.
read -r -p 'Approved missing FQDN (include final dot): ' LAB_MISSING
# Stop if empty, not approved, or the DNS path has changed.
timeout -k 1s 6s dig -r @"$LAB_DNS" "$LAB_MISSING" A +norecurse +time=2 +tries=1
rc=$?
printf 'missing_dns_exit=%s\n' "$rc"
```

For an instructor-provisioned local-only alias, compare the two sources with these additional bounded commands. Do not add the alias yourself. The hosts spelling (without the trailing dot in this fixture) and the DNS FQDN must identify the same intended name; check both against the fixture manifest. Keep the whole DNS comparison within the 10-attempt budget.

```bash
# Only in the approved isolated DNS fixture, after verifying NSS and DNS paths.
read -r -p 'Approved local-only alias as stored in hosts: ' LAB_ALIAS
read -r -p 'Corresponding approved DNS FQDN (final dot): ' LAB_ALIAS_FQDN
# Stop if either is empty or not explicitly listed in the fixture manifest.
timeout -k 1s 4s getent -s files hosts "$LAB_ALIAS"
rc=$?
printf 'alias_files_exit=%s\n' "$rc"
timeout -k 1s 4s getent hosts "$LAB_ALIAS"
rc=$?
printf 'alias_nss_exit=%s\n' "$rc"
timeout -k 1s 6s dig -r @"$LAB_DNS" "$LAB_ALIAS_FQDN" A +norecurse +time=2 +tries=1
rc=$?
printf 'alias_dns_exit=%s\n' "$rc"
```

Compare the returned address to the independent manifest; the expected local-only case can resolve via NSS while DNS returns NXDOMAIN. If the behavior differs, report the discrepancy instead of modifying the mapping or forcing a particular lookup result. A successful direct DNS A response only says the resolver returned that record; it does not say the address is reachable, the host is trustworthy or a service is listening.

**Evidence:** Record one row per tool including queried source/server, exact name/type, exit status, DNS response code when shown, answer(s), TTL if available, interpretation and pending limitations. Use §12 for any missing tool. Do not enter simulated outputs in the actual-results column.

## 11. Guided activity F — bounded connectivity and path tests

### 11.1 ICMP loopback test

Ensure iputils ping options match your version. `-4` selects IPv4, `-n` disables name lookup, `-c 3` limits count, `-W 1` supplies response wait in seconds for iputils; the GNU wrapper bounds the overall process.

```bash
timeout -k 1s 6s ping -4 -n -c 3 -W 1 127.0.0.1
rc=$?
printf 'ping_exit=%s\n' "$rc"
```

If IPv6 is enabled and the lookup in §8 succeeds, optionally repeat with `ping -6 -n -c 3 -W 1 ::1` under the same outer deadline. Do not use flood, broadcast, interval acceleration or unlimited counts. Some restricted environments do not permit ping sockets/raw sockets; `Operation not permitted` is a blocked activity, not a packet-loss observation. Do not use sudo or grant capabilities to force success. In iputils, exit 0 ordinarily means a reply was received (with different criteria for combined count/deadline), 1 means no replies or an unmet specified count/deadline, 2 indicates another error. The wrapper can return its own failure code.

Illustrative observation: three transmitted and three received, RTT min/avg/max = 0.04/0.06/0.09 ms. These are hypothetical values. For your own output, record sent, received, loss %, min/average/max RTT and status. Calculate loss only when a test actually sent packets and the relevant counts exist: `(sent − received) / sent × 100` for this simple unique-response sample. For 3 sent and 2 received, `(3 − 2)/3 × 100 ≈ 33.33%`; no packets sent means the denominator is absent/zero, not 100% loss. RTT includes the round trip, not necessarily twice one-way delay.

### 11.2 Peer observation (Path B)

Confirm §8 still selects the approved private path and both consoles are available. One bounded peer test:

```bash
timeout -k 1s 6s ping -4 -n -c 3 -W 1 "$LAB_SERVER"
rc=$?
printf 'peer_ping_exit=%s\n' "$rc"
ip -4 neigh show dev "$LAB_IF"
```

Compare neighbor state before and after. A peer may filter echo even while its application is healthy; replies prove only the observed ICMP exchange. No replies may arise from wrong route, neighbor failure, filtering, unavailable host, rate limits or other causes. Do not attribute root cause solely from ping.

### 11.3 Path observations

Prefer one bounded traceroute on the verified loopback destination. The examples use Linux traceroute and require supported flags. `-n` avoids name lookup, `-m 3` sets maximum hop count, `-q 1` uses one probe per hop, `-w 1` sets wait time and `-N 1` limits simultaneous probes. Its usual default method uses UDP probes and may receive ICMP responses. Confirm tool and lab policy before use; do not add capabilities or probe unrelated endpoints.

```bash
timeout -k 1s 6s traceroute -n -m 3 -q 1 -w 1 -N 1 127.0.0.1
rc=$?
printf 'traceroute_exit=%s\n' "$rc"
```

If using the isolated peer instead, substitute only the verified `"$LAB_SERVER"` after route validation and authorization for path probes. A directly connected host usually has a trivial path; meaningful intermediate hops require an instructor-owned routed topology. If that does not exist, use supplied evidence in §12. An asterisk means no corresponding response received by the tool, not necessarily that forwarding failed. A completed command can display missing hops.

Optional alternatives (choose at most one per approved scenario, count toward active-test budget; stop on unexpected route or unsupported flags):

```bash
# Optional loopback-only alternatives if installed and approved.
timeout -k 1s 6s tracepath -n -m 4 127.0.0.1
rc=$?
printf 'tracepath_exit=%s\n' "$rc"
# OR (not both in the same scenario):
timeout -k 1s 8s mtr -n -r -c 3 -m 3 127.0.0.1
rc=$?
printf 'mtr_exit=%s\n' "$rc"
```

Run separately and capture status immediately after each. `tracepath` can estimate path MTU; local loopback MTU is not the MTU of the remote path. `mtr -r` report mode with `-c 3` samples a small number of cycles; not a reliable long-term loss estimate. Probe methods and replies vary. Intermediate-hop missing replies can coexist with destination replies; neither route symmetry nor end-to-end service health follows from a path trace. Lab 08 will build on these distinctions using controlled measurements.

## 12. Guided fallback — work with supplied synthetic observations

This section is for conceptual learning whenever a required tool, route, privilege, isolated peer or DNS fixture is missing. These are **simulated records**, not measurements taken in your environment. Keep them separate from actual evidence. You may also use them as prediction exercises before the live lab.

| Case | Supplied observation | Guided interpretation |
|---|---|---|
| F1: loopback | `ip route get 127.0.0.1` → `local ... dev lo`; peer route not tested | Kernel selects local path; no remote reachability conclusion |
| F2: neighbor | Approved peer route is direct; neighbor state STALE | Cached mapping may be valid; STALE alone is not failure |
| F3: DNS A | `server.lab.test. A` → NOERROR, one A answer `.20` | DNS returned an address; verify expected mapping and route |
| F4: DNS AAAA | Same name, NOERROR, answer count 0, SOA in authority | No requested AAAA record in this fixture, not necessarily name absence |
| F5: missing name | NXDOMAIN, no answer, dig exit 0 | DNS responded with name error; shell success is not resolution success |
| F6: timeout | `communications error ... timed out`; no DNS response received | No response observed; investigate route/service/filter in scope, not NXDOMAIN |
| F7: ping denied | `socket: Operation not permitted` before transmission | Permission-blocked observation; loss undefined |
| F8: path | Hop 1 responds, hop 2 `*`, hop 3 destination responds | Missing intermediate response does not establish end-to-end loss |

A usable fallback record must state `evidence_kind: simulated`, which requirement it illustrates, the conclusion and its limits, and the live competency still pending. A correct conceptual answer does not pass the actual peer/DNS/ICMP practical gate. Do not fabricate timestamps or exit codes beyond the supplied values.

## 13. Guided activity G — identify the network configuration manager

A kernel interface/address/route observation is current state. A connection profile is desired configuration and may be active or saved but inactive. They are related, not identical. NetworkManager can be absent or manage only some devices. Other systems may use systemd-networkd, Netplan as a configuration layer, or an external WSL/virtualization manager.

On an authorized dedicated VM, if NetworkManager is available, run read-only commands after inspecting the local man page:

```bash
nmcli general status
nmcli device status
nmcli connection show
nmcli connection show --active
```

Do not request secrets, export profiles or change connectivity. Stop if the daemon is unavailable or the device is unmanaged; do not start NetworkManager. On a shared machine skip all-profile listing unless its contents are approved for inspection. Record active profile vs available profile, actual managed test device, and any discrepancies with `ip -br addr` and `ip route show`. Record whether IPv4 assignment appears DHCP-based or manual only if confirmed by approved profile/owner evidence. A saved profile does not guarantee current runtime configuration. No connectivity-check command that may contact an external site is needed.

If the tool is absent, note `not applicable` when another verified manager owns the connection or `pending` when ownership is unknown. Use the synthetic case: saved profile X (inactive) contains an example static address, while active profile Y and `ip addr` show a DHCP-leased address. This is not an inconsistency by itself; X is not the active profile. You should not activate X to see what happens.

## 14. Evidence-based troubleshooting and controlled failure reasoning

When a symptom is reported, write a specific testable hypothesis. Do not change configuration just because a command printed an error. The following matrix is a guide, not an automatic root-cause classifier.

| Symptom | First discriminating observation | What to do next within scope |
|---|---|---|
| Interface missing | Current namespace and authorized interface inventory | Confirm VM/hypervisor mapping; stop if unexpected |
| Administrative DOWN | Link flags and device ownership | Report to lab owner; do not bring up the interface yourself |
| Address absent | `ip -4/-6 addr show dev ...`, actual manager | Verify expected configuration/lease with owner |
| Route lookup fails | Route family, policy rules, selected table | Report route issue; do not add a default route |
| Neighbor resolution incomplete | Route next hop, selected interface, approved peer console | Check topology and peer link; avoid cache flush |
| Name resolves to wrong address | Compare fixture manifest, NSS and direct DNS | Identify differing source and record TTL/lookup scope |
| NXDOMAIN | DNS header and exact queried name | Check spelling and expected zone data with owner |
| NOERROR with no A/AAAA answer | Requested record type and authority section | Verify expected family/records; not name nonexistence automatically |
| SERVFAIL / timeout | Did a response arrive? Which resolver/path? | Distinguish server error from no reply; ask DNS owner |
| Ping fails | Exit status, error text, route, neighbor, approved policy | Corroborate; no blanket firewall changes |
| Ping succeeds but application fails | Confirm intended port/protocol and service in Lab 02/03 | Separate service, TLS and application checks from IP connectivity |
| Missing intermediate path replies | Destination response and method | Avoid attributing loss to one hop without supporting evidence |

In guided practice use the fixture's missing DNS name as a controlled negative case, or the supplied F5/F6 observations when unavailable. Do not cause failures by changing live routes, unplugging the main network, rewriting `/etc/resolv.conf`, flushing neighbors or stopping a system service. The instructor may supply a prepared alternate disposable fixture or sanitized recorded output; any configuration change is their separately authorized action, not a step in this lab. Compare the baseline before diagnosing the negative case. If the evidence does not identify the cause, label it unresolved and escalate with the smallest necessary evidence.

## 15. Independent activities — attempt before seeking feedback

Do not copy the guided explanation as your own evidence. Repeat the reasoning with a different authorized fixture or the supplied independent dataset below. The goal is to choose the right command and justify the conclusion; full solutions are intentionally withheld. No network mutation is required. Record your prediction, selected command, target, evidence kind, actual or supplied observations, and limitations.

### I1 — subnet reasoning

Given `192.168.56.77/28` (mathematical scenario), calculate the mask, network, broadcast, usable range and count. Decide whether `.78` and `.95` are in the same prefix; distinguish membership from usable host address. Explain why you would not probe the entire range. Independently verify with a calculator or the standard-library helper after your own attempt.

### I2 — route selection

Assume a single selected table with valid next hops and no overriding policies. Given the following hypothetical routes, predict the route for `.69`, `.94` and `192.168.57.12`. Explain what the route lookup would and would not establish. These routes must not be installed.

```text
192.168.56.0/24 dev lab0
192.168.56.64/28 via 192.168.56.1 dev lab0
default via 192.168.56.254 dev lab0
```

### I3 — local alias versus DNS

A supplied independent fixture has `alias.lab.test` in the client hosts file, mapping to `192.168.56.20`. NSS configuration uses local files first. Direct DNS for `alias.lab.test.` returns NXDOMAIN; the authoritative zone has no such name. Predict the relevant lookup results, explain the effect of exact spelling, propose a safe two-source comparison, and state what additional observation would establish actual IP path. Use the instructor-provided alias if doing this live; do not edit the hosts file or use an unapproved DNS server.

### I4 — distinguish failures

For each supplied observation, classify the layer, describe what is proven, and choose one discriminating authorized test. Do not treat the command's exit status as root cause.

```text
A. dig status SERVFAIL; a DNS response was received.
B. dig prints a timeout; no response status header is available.
C. ip route get reports Network is unreachable.
D. ip neigh shows INCOMPLETE for the selected on-link peer.
E. ping prints Operation not permitted, no send counts.
F. getent returns an address but a later approved service probe fails.
```

### I5 — IPv6 and loopback

In a hypothetical Linux guest only `127.0.0.1/8` appears on lo; a different namespace has `::1/128` as well. Explain why the two observations need not conflict and why neither establishes remote IPv6 access. Sketch a scoped link-local address case and indicate what extra context is needed for a lookup. No state changes allowed.

### I6 — bounded path interpretation

A supplied path report shows destination replies but a missing intermediate-hop reply; another report ends after three unanswered hops. For each, write two plausible hypotheses and a safe corroborating test, then explain how the probe method, hop limit and time cap affect interpretation. Do not claim a particular router is broken.

### I7 — management ownership

In a supplied inventory the `nmcli` utility exists but NetworkManager reports the lab interface as unmanaged. `ip addr` shows a valid address. Identify what you can conclude, what is unknown, and the safe observation that would help establish the actual owner. Do not enable or activate a manager.

### I8 — independent live variant and failure case

With the instructor, select a different explicitly authorized peer or isolated DNS fixture (one known name, one known missing name; no scanning). Draw the topology, compute the relevant prefix, predict route and name-resolution behavior, perform the minimum bounded checks, and compare with the console/fixture manifest. For a failure case use an instructor-supplied negative DNS record or recorded output. Explain whether you identified a verified cause, a symptom or a hypothesis. If no suitable live lab exists, complete a simulated plan and mark practical evidence pending.

## 16. Diagnostic evidence and verification requirements

Deliver a small private evidence bundle. Suggested filenames are artifacts created *inside your private lab workspace*, not new curriculum files. Save only sanitized excerpts, no raw production config or personal details. `interface-route-dns-evidence.md` is the primary learner deliverable; an optional sanitized table and checksum manifest can accompany it. Create fresh names, avoid overwriting existing evidence, and keep actual measurements separate from simulations.

### 16.1 Evidence template

Copy into your evidence document and fill independently:

```text
Lab: 01-interface-route-and-dns-diagnosis
Run ID:
Date/time UTC:
Environment (OS/kernel/VM type, tool versions, ordinary UID):
Authorized scope and lab owner approval (redacted):
Topology and actual approved targets (synthetic or redacted consistently):
Fixture manifest / expected results:
Prerequisite status:
Resource caps and stopping conditions:

Evidence ID:
Evidence kind: actual | simulated | theoretical | expected | pending
Command / context / target (redacted):
Predicted behavior:
Observed exit status (or not executed):
Selected output fields / counts / units:
Interpretation and limitation:
Corroborating independent test or authoritative fixture observation:
Status: passed | failed | blocked | pending | not applicable

Final symptom / hypothesis / verified cause (if established):
Alternative hypothesis and next safe test:
Cleanup and baseline verification:
Outstanding practical skills:
```

Use `date -u` at each relevant observation. A zero exit status is one field, not a pass criterion by itself. Mark missing output, blocked socket permissions or tool absence separately. For DNS compare exact question name/type, selected server and header status, then answer against the independent fixture manifest; for routes compare actual destination-specific lookup with interface/prefix and intended topology; for neighbor state compare before/after and peer console if available. For ping, use actual transmitted/received counts; do not interpret a wrapper deadline as an observed reply. For a path trace, record actual destination response or lack thereof and the cap. For evidence from an instructor, distinguish supplied record provenance from your own execution. Never submit raw `/etc/resolv.conf`, full interface dumps, a packet capture or credentials.

### 16.2 Independent integrity check (optional)

After writing the sanitized evidence file, create a manifest in a fresh workspace (never overwrite an existing manifest). Check content yourself first; hash verification only detects a byte difference relative to the expected digest, not truth of diagnostic claims.

```bash
# Run only after the exact sanitized evidence file has been created and reviewed.
( set -o noclobber; sha256sum interface-route-dns-evidence.md > evidence.sha256 )
rc=$?
printf 'manifest_exit=%s\n' "$rc"
```

If manifest creation fails, stop; do not trust a preexisting manifest. On successful creation:

```bash
sha256sum -c evidence.sha256
rc=$?
printf 'verification_exit=%s\n' "$rc"
```

If you intentionally revise your evidence, record a new run/version and a fresh manifest. Do not alter the digest just to hide a mismatch. No external transfer is required for this lab.

## 17. Cleanup, rollback and recovery

The lab is observational; no persistent network modification should exist to roll back. Normal kernel runtime observations may change naturally (e.g. neighbor cache populated by an authorized probe), so do not demand that dynamic state be identical byte for byte. Verify that configuration and intended connectivity are unchanged, not that transient counters remain static.

1. Check that all owned probe commands finished or were stopped by their deadlines. If a command is still in your foreground, stop only that command with Ctrl-C. Do not kill other users' processes or run `killall`.
2. Re-run only the read-only baseline inspection on the approved interface and destination; compare assigned addresses, route choice and profile identity where applicable. No repeated active traffic is required if the budget has been reached.
3. Confirm no new test listener or workload was started by you. If the instructor provided a DNS fixture, let its owner stop it when the lab session is finished; do not stop a shared resolver. If you used an owned optional mock from another lab, stop it and verify its listener is gone using that lab's instructions.
4. Keep the sanitized evidence in the private workspace; remove only explicitly identified temporary files created by this run after reviewing their paths. Never delete original configs, system logs or existing credentials. No recursive or broad cleanup command is necessary. Exit your dedicated shell; do not delete retained evidence unintentionally.
5. If an unexpected persistent configuration change or loss of access is observed, stop, preserve sanitized evidence and contact the lab owner via console. Do not attempt a global networking reset. Restore a disposable VM snapshot only through the authorized recovery plan after preserving necessary evidence and confirming that no useful work will be lost.
6. Record cleanup state, any unexplained change and the practical checks that remain pending.

## 18. Acceptance criteria and mastery verification

These are proposed laboratory-level gates aligned with the roadmap's evidence contract. They are not an assertion that the curriculum specified a numerical pass score. Mark each criterion independently; a missing capability is not a learner error, but its practical gate remains pending. Safety and evidence integrity are mandatory.

| Gate | Required observable deliverable | Acceptance rule |
|---|---|---|
| G1 — safety/admission | Authorized topology, ordinary user, tool/version record, resource caps and stopping conditions | Scope verified; no unapproved traffic or modifications |
| G2 — interfaces | Annotated actual interface/address inventory | Correct state, address/prefix, loopback scope; IPv6 observed or absence explained |
| G3 — subnet | Hand calculation and independent check | Correct `/27` worked example and independent prefix exercise with membership reasoning |
| G4 — route | Actual local route lookup plus authorized peer lookup | Correct interface/source/next-hop interpretation and default-route presence/absence; peer pending if not tested |
| G5 — neighbor | Scoped baseline and peer observation when allowed | Correct interpretation; no false failure from STALE/empty; peer pending if unavailable |
| G6 — NSS/resolver | Scoped config and lookup evidence | Local mapping vs NSS behavior explained, exact lookup source recorded |
| G7 — direct DNS | Approved A/AAAA and negative-name queries, comparison to NSS/alternative utilities | Header/status/answer interpretation correct; missing direct-DNS execution explicitly pending |
| G8 — connectivity/path | Actual bounded ping and path observations or explicit blocks | Counts/RTT/path interpretation and limitations correct; blocked/unavailable live skills pending |
| G9 — manager awareness | Actual active-vs-saved profile check if manager applies, otherwise verified alternative or pending | No competing-manager change, ownership distinction explained |
| G10 — independent reasoning | I1–I8 responses, independent authorized variant and negative case | Correct layer selection, testable hypothesis, safe corroboration, no unsupported cause claims |
| G11 — evidence/cleanup | Private sanitized evidence, baseline check and cleanup record | Actual vs simulated distinct, exits captured, no unintended configuration change |

**Pass conditions:** Complete all applicable safety and conceptual gates, and independently demonstrate required actual local/peer/DNS/path skills in suitable admitted environments. Missing optional manager/tool variants can be marked not applicable only when the equivalent required competency is evidenced and the reason is documented; missing live DNS or peer capability is not automatically a pass. If raw-socket permissions prevent ICMP, do not mark packet loss; record blocked and return later in a suitable authorized VM. Conceptual fallback can satisfy reasoning practice only. A guided observation alone does not demonstrate independent mastery. Any unsafe execution, fabricated result or sensitive disclosure invalidates the corresponding submission until corrected and reverified.

To self-assess, close the guided instructions and independently explain the sequence **interface → address → route → neighbor (where relevant) → name resolution → bounded connectivity → later application verification**. In practice begin with the symptom and test the relevant dependency; e.g. name resolution normally precedes a route lookup for a hostname, whereas a numerical-IP test deliberately separates name resolution. The sequence is a diagnostic model, not a fixed packet-processing order. Demonstrate the independent variant without blindly repeating commands. For any gap, revisit the exact lesson in §2 and retest only in scope. Record a final verdict: `conceptual complete`, `local practical complete`, `peer/DNS/path pending`, or `all applicable lab gates demonstrated` with evidence; do not assign a pass merely from completion time.

## 19. Downstream handoff

Reuse your annotated topology, address/prefix calculations, route lookup and NSS/DNS comparison in [Lab 02 — Localhost Port and HTTP Endpoint Testing](02-localhost-port-and-http-endpoint-testing.md). That lab adds socket, process and application-layer observations; this one does not claim to prove a service is healthy. Later [Project 03](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) integrates network diagnosis with TLS, API contract validation, scoped logs and escalation. Retain the sanitized evidence for the module mastery assessment; do not treat the lab as completion of the module or stage.
