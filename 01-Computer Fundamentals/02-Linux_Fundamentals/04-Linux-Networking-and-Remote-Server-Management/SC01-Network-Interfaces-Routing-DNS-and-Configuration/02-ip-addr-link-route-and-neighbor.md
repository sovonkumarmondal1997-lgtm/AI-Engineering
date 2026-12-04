# Linux `ip`: Addresses, Links, Routes and Neighbors

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 02 — second scheduled theoretical lesson

## 1. Purpose, prerequisites and outcomes

An engineer investigating a remote AI server needs to establish what the operating system actually knows about its network. An interface name, an assigned IP address, a route and a neighbor entry answer different questions. The `ip` utility lets you inspect these kernel objects independently. The purpose of this lesson is to build a reliable mental model and a safe inventory workflow, not to configure a production network.

Before starting, revisit [Lesson 01](01-network-interfaces-ip-addresses-subnets-and-loopback.md) for IPv4/IPv6 prefixes, interface types, loopback and address scope; Stage 0 networking and number systems for Ethernet frames and IP packets; module 01 for Bash commands, options, exit status and quoting; module 02 for permissions, namespaces and configuration persistence; and module 00 for lab admission and safe execution. Module 03 supplies structured-output interpretation and evidence handling. If you cannot distinguish a MAC from an IP or compute membership in a /27, revise those skills first. Do not assume that reading earlier lessons passed their practical gates.

By the end you should independently be able to:

- Choose `ip link`, `ip addr`, `ip route` or `ip neigh` for a specific diagnostic question.
- Interpret administrative and operational state, interface flags, MTU, link-layer addresses and counters.
- Read IPv4/IPv6 address families, prefixes, scopes, flags and lifetimes.
- Explain connected, local and gateway routes, including the role of the next-hop interface.
- Explain the role of ARP and IPv6 Neighbor Discovery and interpret neighbor states without overclaiming.
- Distinguish kernel runtime state from persistent configuration and recognize privilege boundaries.
- Collect a scoped inventory, verify it using an independent observation and document limitations.

Suggested allocation: 2–3 active hours plus revision, not a fixed completion requirement. Read the explanation, predict results, execute the guided observations, interpret the worked cases, attempt the independent variants and complete the mastery gate.

## 2. What iproute2 does

`iproute2` is a Linux collection of networking utilities. `ip` is its primary interface for inspecting and changing objects such as network links, addresses, routes and neighbors. The collection also includes `ss`, which is studied later in SC02. The older `ifconfig`, `route` and `arp` commands may still exist on some systems, but their presence and feature sets vary. Use iproute2 for this module; do not assume a BusyBox implementation supports the same options.

A command such as `ip link show` does not itself read Ethernet frames from a NIC. It normally communicates with the kernel through a routing netlink socket (`AF_NETLINK`, `NETLINK_ROUTE`). The kernel supplies structured information for the requested object; `ip` formats it for the terminal. Netlink can also carry requests to change objects, subject to capability and namespace checks.

```text
User space: Bash -> ip link / addr / route / neigh
                         |
                   routing netlink
                         |
Kernel (current network namespace)
  +-----------+  +------------+  +-------------+  +-------------+
  | link table|  | addresses  |  | route tables|  | neighbors   |
  | dev, MTU  |  | IP, prefix |  | next hop    |  | IP -> L2    |
  +-----------+  +------------+  +-------------+  +-------------+
         |                Runtime state (not a config file)
  physical or virtual device
```

Different objects are associated, not interchangeable. Links can exist without addresses. Several addresses can belong to one link. Multiple routes can use the same link. Neighbor entries are scoped to a link; the same IP can appear on different interfaces in different networks. The kernel's namespace determines which objects the current process sees.

### 2.1 Command grammar

```text
ip [GLOBAL-OPTIONS] OBJECT COMMAND [SELECTORS]
```

| Component | Example | Meaning |
|---|---|---|
| Utility | `ip` | executable |
| Global options | `-4`, `-6`, `-br` | family or display format |
| Object | `link`, `address`, `route`, `neighbor` | kind of kernel object |
| Operation | `show` | observational request |
| Selector | `dev lo` | restrict to the named interface where supported |

`addr` is a common abbreviation of `address`; `neigh`, `neighbor` and `neighbour` are accepted forms in iproute2. Use explicit operations when learning rather than relying on defaults or ambiguous abbreviated commands. The position of options matters: global options go before the object. Each object has its own arguments; not all options are meaningful for every object.

| Option | Purpose | Caveat |
|---|---|---|
| `-V` | version | no configuration change |
| `-br` | compact display | particularly useful for links and addresses; hides detail |
| `-4` | IPv4 | selects address family, not a separate physical interface |
| `-6` | IPv6 | empty result may be valid |
| `-s` | statistics | counters depend on device and driver |
| `-d` | detailed attributes | output differs with interface type/version |
| `-o` | one-line display | useful for human inventory; not a stable text schema |
| `-j` | JSON output | support varies by version and object; verify local schema |

Consult installed `man ip`, `man ip-link`, `man ip-address`, `man ip-route` and `man ip-neighbour` if available. These are functional help references. Do not install an unfamiliar executable from a random URL. Missing `ip` in a minimal environment is a tooling gap, not evidence that the network is absent.

### 2.2 Exit status and evidence

The iproute2 manual distinguishes success (0), syntax errors (1) and errors reported by the kernel (2), but individual command paths can return other relevant nonzero statuses; for example a missing device may return 1. Inspect stderr and the selected object, not just the number. Zero means the requested operation completed successfully, not that a peer, DNS server, SSH daemon or API is healthy. An empty result with zero status may mean that no matching object currently exists.

## 3. Safe environment admission

Use an authorized ordinary-user Linux guest or owned Linux environment, with a private workspace, ideally a disposable VM for later configuration labs. This lesson is read-only and requires no live traffic generation, DNS query, package installation, packet capture or remote host. Inspect only objects within the authorized namespace. Do not copy real MAC addresses, public IPs, routes, interface names or internal network details into a public portfolio. Replace them with consistent labels or synthetic values. No GPU, paid API or cloud resources are required.

Before beginning, identify the environment, permission scope, shell, approved interface inventory and installed tool. All executable Bash blocks below are observations; configuration syntax later is explicitly non-executable conceptual material. Stop if a command fails unexpectedly. Never add `sudo` just because output is empty or a device is missing.

```bash
id -u
uname -sr
command -v ip
ip -V
```

If the account is root or the environment is shared, do not perform any mutation. Prefer a normal account for practical work. If the tool is absent, consult the stage installation matrix for the exact distribution/release and approved package route; the typical Debian/Ubuntu package is `iproute2`, and Fedora-family systems often package `ip` as `iproute`. No installation is needed just to study the supplied examples. A missing or inaccessible local manual can be substituted with an approved reference for the installed version.

## 4. `ip link`: inspecting interfaces

A link is a kernel network-device object. It may represent physical Ethernet, Wi-Fi, loopback, a virtual NIC, a bridge or a veth endpoint. `ip link` describes the interface itself rather than the IPv4 or IPv6 addresses assigned to it.

```bash
ip -br link show
ip link show dev lo
ip -d link show dev lo
```

The first command lists visible links; the second restricts detail to loopback; the third requests additional attributes. Example output (illustrative, not a record of your system):

```text
2: lab0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 02:00:00:00:00:10 brd ff:ff:ff:ff:ff:ff
```

| Field | Interpretation |
|---|---|
| `2` | interface index within the network namespace, not an IP or port |
| `lab0` | interface name; synthetic in this example |
| `BROADCAST` | supports link-layer broadcast |
| `MULTICAST` | supports multicast |
| `UP` inside angle brackets | administratively enabled |
| `LOWER_UP` | driver reports lower-layer link up |
| `mtu 1500` | configured maximum transfer unit at this interface, in bytes |
| `qdisc fq_codel` | queuing discipline label; details deferred to performance topics |
| `state UP` | reported operational state |
| `mode DEFAULT` | operational link mode setting, not Wi-Fi authentication status |
| `group default` | interface group used for administrative grouping |
| `qlen 1000` | transmit queue length setting, not the current number of packets queued |
| `link/ether` | Ethernet-like link-layer type |
| `02:00:00:00:00:10` | synthetic locally administered unicast MAC |
| `brd ff:ff:ff:ff:ff:ff` | Ethernet broadcast address |

Not every device exposes all fields. Loopback commonly reports `link/loopback`, an all-zero address and `state UNKNOWN`; this does not mean an Ethernet NIC or a failed device. An `@...` suffix may identify a related link or peer index, especially for virtual interfaces. Interface index/name can change after recreation or reboot.

### 4.1 Administrative versus operational state

Administrative state is a control-plane intent: the interface has been enabled or disabled. Operational state describes whether the link can currently operate according to the kernel and driver. These can disagree. A wireless device might be enabled but not associated; an Ethernet cable might be disconnected; a virtual device's peer might be down.

```text
Administrator enables interface (IFF_UP)
                  |
                  v
Driver/lower link state + policy/authentication
                  |
                  v
Reported operational state -> usable L2? -> addressing/routing -> service
```

| Indicator | Interpretation and caution |
|---|---|
| `UP` flag | administrator enabled the device, not guaranteed connectivity |
| `LOWER_UP` | lower layer reports carrier/up; virtual devices can signal this too |
| `NO-CARRIER` | display suggests absent carrier; investigate cable/peer/association in context |
| `RUNNING` | legacy compatibility indication; not an application running |
| `DORMANT` flag/state | lower layer may be ready but waiting for further condition such as authentication |
| `state UP` | operationally up, still no guarantee of a route or service |
| `state DOWN` | operationally down; check administrative state and link context |
| `state LOWERLAYERDOWN` | a lower device is down, for example a stacked link |
| `state UNKNOWN` | operational state is not fully known; common for loopback or devices without reporting |
| `state NOTPRESENT`, `TESTING` | defined operational states; not normally expected in routine inventory |

The compact `ip -br link` state column represents reported operational state; inspect the full flags to distinguish administrative intent. `UP` plus absent `LOWER_UP` can suggest a link problem but does not determine the exact cause. Never diagnose a failed cable from `UNKNOWN` alone.

Worked example (illustrative):

```text
lab0  DOWN      02:00:00:00:00:10 <NO-CARRIER,BROADCAST,MULTICAST,UP>
lo    UNKNOWN   00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
```

`lab0` is enabled but appears to have no carrier. Inspect its virtual switch connection or physical link under authorization. `lo` has enabled flags and may work normally despite UNKNOWN. Neither line establishes remote application availability.

### 4.2 MTU: packet size, not bandwidth

The MTU is the size limit for packets passed across an interface at the relevant network layer. For common Ethernet IP use, MTU 1500 means an IP packet of up to 1500 bytes under normal conditions; Ethernet framing is additional. It is not the data rate, TCP payload size or a universal end-to-end limit. Tunnels and virtual networks can reduce effective path MTU; encapsulation adds overhead. IPv4 fragmentation and IPv6 source fragmentation differ; path-MTU discovery and diagnostics are covered later. Do not lower MTU blindly or change it on a remote management interface.

Worked arithmetic: with a 1500-byte IPv4 packet and ordinary 20-byte IPv4 and 20-byte TCP headers, the remaining maximum TCP payload in this simplified packet is 1500 − 20 − 20 = 1460 bytes. Options, additional headers and path constraints can reduce it. With a base 40-byte IPv6 header and 20-byte TCP header, the analogous simplified payload is 1440 bytes. These are calculations, not measured transfer performance. The loopback MTU is often much larger because it does not traverse physical Ethernet.

### 4.3 Link statistics

```bash
ip -s link show dev lo
```

The RX and TX tables report cumulative interface counters such as bytes, packets, errors and drops. Exact columns and semantics vary by driver. Use their headings, not column position assumptions. Counter values can change during inspection; other processes may contribute. Do not assume that a drop was caused by congestion or that zero errors implies a healthy network. A driver can count errors before or after different processing points; offload can affect interpretation.

Illustrative snapshots for an owned test interface: RX packets at time A = 1,000; at time B = 1,120. Difference = 120 packets. If the interval is exactly 10 seconds, average counter increase = 12 packets/s. That is not an application goodput result. A reset, wrap, interface recreation or changed observation scope invalidates naive subtraction. Performance measurement is covered in SC07 and module 05.

## 5. `ip addr`: assigned protocol addresses

An address is assigned to an interface in a namespace. An interface can have multiple IPv4 and IPv6 addresses, or none. `ip addr` reports the current assignment and metadata, not the desired DHCP policy or DNS name.

```bash
ip -br addr show
ip addr show dev lo
ip -4 addr show dev lo
ip -6 addr show dev lo
ip -o addr show dev lo
```

Example (illustrative private laboratory device):

```text
2: lab0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet 192.168.56.34/27 brd 192.168.56.63 scope global dynamic lab0
       valid_lft 3500sec preferred_lft 3500sec
    inet6 2001:db8:12:34::34/64 scope global
       valid_lft forever preferred_lft forever
    inet6 fe80::10/64 scope link
       valid_lft forever preferred_lft forever
```

The `2001:db8::/32` prefix is documentation-only; do not configure it for actual Internet use. `inet` means IPv4, `inet6` IPv6. The slash length describes prefix bits. The IPv4 broadcast field applies to the conventional broadcast subnet here. The IPv6 entries have no IPv6 broadcast address. `scope global` means the kernel address scope is not restricted to the link or host in the same way; private RFC 1918 addresses can have global scope in Linux. It does not mean public Internet reachability.

| Scope | Typical example | Meaning |
|---|---|---|
| `host` | `127.0.0.1/8`, `::1/128` | host-local use within the relevant stack |
| `link` | `fe80::10/64` | link-local; interface identification may be necessary |
| `global` | `192.168.56.34/27` | broader scope; actual reachability depends on topology and policy |

A Linux IPv6 address may be marked `tentative` during duplicate address detection, `dadfailed` after failed detection, `deprecated` when no longer preferred for new source selection, or `temporary` for privacy-oriented addressing. Do not confuse these flags with transport state. A `dynamic` indication and finite lifetimes can suggest dynamic management, but they do not by themselves prove the exact configuration mechanism or DHCP lease source. A lifetime of `forever` does not prove persistent configuration. Preferred lifetime affects address preference; valid lifetime affects whether it remains usable. Configured addresses may be changed by a manager or removed later.

### 5.1 Prefix relationship worked example

For `192.168.56.34/27`, 5 host bits give 32 addresses; subnet mask 255.255.255.224. The network is .32, broadcast .63, conventional host range .33–.62. The final octet of .34 is `00100010`; mask `11100000`; bitwise AND gives `00100000` = 32. A peer at .50 belongs to this prefix; .80 belongs to a different /27. This calculation suggests a connected network when the normal connected route exists, but check the actual routing table; special flags such as `noprefixroute` and point-to-point configurations may alter that expectation. Do not add an address to make the example match your system.

### 5.2 Filters and scope

```bash
ip -4 addr show scope host
ip -6 addr show scope link
ip addr show dev lo scope host
```

A link-local IPv6 result can be absent in a minimal or isolated environment. It is not proof that IPv6 is completely unsupported. Loopback commonly uses IPv4 /8 and IPv6 /128, rather than the /24 or /64 typical of other networks. Address output from another namespace can differ even on the same host.

## 6. `ip route`: the kernel's destination decisions

A route describes how traffic for a destination prefix should be handled. It can specify an output interface, next hop, preferred source and other attributes. Routing tables are not the neighbor cache. Routing is a logical decision before link-layer transmission; a route is not a test that the intended peer is alive.

```bash
ip -4 route show
ip -6 route show
ip -4 route show table local dev lo
ip -6 route show table local dev lo
```

The ordinary route display normally shows the main table. The local table holds special routes for local addresses and, for IPv4, appropriate broadcast destinations. An empty main table can coexist with working loopback. IPv6 routes need their own family selection. Advanced rule-based table selection is covered in Lesson 05.

Illustrative main table for an isolated routed lab (not actual output or a configuration recipe):

```text
default via 192.168.56.33 dev lab0 proto static metric 100
192.168.56.32/27 dev lab0 proto kernel scope link src 192.168.56.34
```

| Field | Meaning |
|---|---|
| `default` | fallback destination prefix (IPv4 /0; IPv6 ::/0) |
| `via 192.168.56.33` | next-hop router for this route |
| `dev lab0` | output interface |
| `proto static` | route origin/protocol label, not transport protocol |
| `metric 100` | preference among applicable route choices; not measured latency |
| `192.168.56.32/27` | directly connected destination prefix in this example |
| `proto kernel` | kernel-origin route label, commonly generated from an address |
| `scope link` | directly reachable at link scope |
| `src 192.168.56.34` | preferred source address for the route, not necessarily the final application's source |

A connected route commonly has no `via` because traffic is sent directly on the indicated link. A gateway route has a next hop. The default gateway is not necessarily a public Internet router; the network can be isolated. A more specific matching route normally wins over a less specific route in the selected table, with metrics and policy affecting the choice. Full selection is deferred to Lesson 05.

Illustrative IPv6 main table:

```text
2001:db8:12:34::/64 dev lab0 proto kernel metric 256 pref medium
default via fe80::1 dev lab0 proto ra metric 1024 pref medium
```

A link-local next hop is common in IPv6. `proto ra` can indicate a route learned through Router Advertisements; `pref medium` is IPv6 router preference, not throughput. Do not infer actual Internet access from the example.

### 6.1 Connect route and address information

```text
Client 192.168.56.34/27 -- lab0 -- virtual switch -- peer .50/27
                                      |
                                      +-- router .33 -- other private lab subnet
```

For .50, the connected prefix is a match and the client ordinarily resolves the peer's link-layer address. For an authorized destination outside the connected prefix with no more specific route, the illustrative default route selects router .33. The IP packet's destination remains the final destination; the Ethernet frame's destination is the next hop. A missing route is a routing-layer observation, not an application status.

### 6.2 Optional preview of route lookup

```bash
ip -4 route get 127.0.0.1
ip -6 route get ::1
```

These are local kernel lookups, not ICMP probes. A typical result contains `local`, `dev lo` and a source address (format varies). In this lesson use only loopback. Lesson 05 will explain policy and route lookup in more detail. Compare the lookup with the local table and the loopback address listing. Do not query arbitrary external names or send packets.

## 7. `ip neighbor`: link-layer delivery and neighbor discovery

An IP address identifies a network-layer endpoint. Ethernet-like interfaces also need a link-layer destination for local frame delivery. The neighbor table associates a protocol address with link-layer information on a particular interface, together with reachability state. IPv4 uses Address Resolution Protocol (ARP) on Ethernet; IPv6 Neighbor Discovery (ND, based on ICMPv6) handles address resolution and reachability, along with other link-management functions. Other link types need not use Ethernet-style address resolution.

### 7.1 ARP on an IPv4 Ethernet-like link

Using the private isolated topology above, suppose the client needs to send a packet to .50 and has no usable cached binding. A typical ARP exchange is:

```text
Client .34                                        Peer .50
  | -- ARP request: who has .50? (broadcast) --------> |
  | <--- ARP reply: .50 is at MAC 02:...:50 ----------- |
  |                                                    |
  | cache .50 -> peer MAC on lab0                      |
  | -- Ethernet frame containing IP packet ----------> |
```

A remote destination outside the connected subnet normally needs the gateway MAC, not the remote server's MAC. The kernel can retain learned mappings to avoid resolving every packet. ARP does not authenticate the responder, so the cache is not a trusted host identity register. SSH host-key and TLS certificate verification solve different problems later in the module. Do not alter, poison or probe neighbor caches or create unsolicited network traffic for this lesson.

### 7.2 IPv6 Neighbor Discovery awareness

On a typical IPv6 Ethernet link, Neighbor Solicitation and Neighbor Advertisement messages support address resolution using ICMPv6. Address resolution commonly targets solicited-node multicast instead of broadcasting to every device. Neighbor Unreachability Detection helps determine whether a next-hop neighbor remains reachable. Router Solicitation and Router Advertisement messages help discover routers and related configuration; duplicate address detection is another related use of ND messages. ND is not merely ARP with a longer address. Link-local addresses such as `fe80::1` need link context; a route specifies the device when using such a gateway.

```text
Client IPv6 address                         Neighbor IPv6 address
     | -- Neighbor Solicitation (often multicast) --> |
     | <-- Neighbor Advertisement ------------------- |
     | record binding/reachability for that device    |
```

These diagrams simplify protocol details; they are not packet captures. ICMPv6 filtering can disrupt basic IPv6 functions; do not disable it to resolve an unrelated problem. The next lesson focuses on name resolution, not packet-level ND analysis.

### 7.3 Read neighbor entries

```bash
ip neigh show
ip -4 neighbor show
ip -6 neighbor show
ip neigh show dev lo
```

`show` reads the table. It does not generate an ARP/ND request to refresh all entries. A loopback interface commonly has no relevant neighbor entries because local traffic does not require Ethernet address resolution. A quiet private lab or a point-to-point link may also have an empty table. A successful command with empty output is a valid observation, not a failure. Never flush the table to obtain a cleaner exercise.

Illustrative output from an imagined lab with previous authorized traffic:

```text
192.168.56.33 dev lab0 lladdr 02:00:00:00:00:33 REACHABLE
192.168.56.50 dev lab0 lladdr 02:00:00:00:00:50 STALE
192.168.56.55 dev lab0 INCOMPLETE
192.168.56.60 dev lab0 FAILED
fe80::1 dev lab0 lladdr 02:00:00:00:00:33 router STALE
```

Each entry relates an IP to `dev`, optionally an `lladdr` (link-layer address), optional flags and a state. The IPv6 `router` flag marks an entry associated with a router; it does not independently validate router authority or a default route.

| Neighbor state | Meaning for diagnosis |
|---|---|
| `REACHABLE` | recent reachability confirmation according to the kernel; not an application-health test |
| `STALE` | cached mapping remains usable but reachability needs revalidation when appropriate; often normal |
| `DELAY` | validation is delayed while the stack waits for confirmation |
| `PROBE` | active reachability verification is underway |
| `INCOMPLETE` | link-layer address resolution has not completed |
| `FAILED` | resolution/reachability validation has failed in the current attempt |
| `PERMANENT` | entry does not age out under ordinary dynamic neighbor processing; not proof of identity |
| `NOARP` | entry is treated as not requiring normal dynamic validation; not proof that ARP succeeded |
| `NONE` | no usable reachability state established; may be transitional |

Conceptual simplified lifecycle (timers, confirmation paths and implementation details vary):

```text
new resolution -> INCOMPLETE -> REACHABLE -> STALE
                      |                       |
                      v                    use mapping
                    FAILED                    v
                                     DELAY -> PROBE
                                               |  |
                                    confirmed  |  +--> FAILED
                                               v
                                            REACHABLE
```

A STALE entry is not automatically a fault. INCOMPLETE may be normal briefly. Repeated FAILED observations for the intended on-link next hop support a link-resolution hypothesis, not proof of a broken switch or malicious activity. Verify link state, actual address/prefix, correct VLAN or virtual switch and peer authorization before escalation. An entry for a gateway does not prove that the gateway forwards packets, nor does a valid MAC imply that a service is listening.

## 8. Putting the four objects together

Consider the same illustrative isolated lab. The learner's application wants to communicate with an authorized peer, but connection establishment fails. Work from facts, not a memorized list of arbitrary commands.

```text
Need to communicate with authorized numeric IP
       |
       v
ip link: intended device present and operational?
       |   no -> investigate link/context (do not mutate blindly)
       v
ip addr: suitable address and prefix assigned?
       |   no -> investigate manager/address policy
       v
ip route: expected local/on-link/gateway path selected?
       |   no -> verify route and namespace; Lesson 05
       v
ip neigh: relevant on-link peer or next-hop mapping?
       |   persistent unresolved state -> investigate L2 topology
       v
Later: controlled ICMP / socket / TLS / application checks
```

The ordering is a diagnostic heuristic, not a rigid protocol sequence. Local destinations can bypass ordinary neighbor resolution. A route may select a different interface from the one originally expected; return paths can differ. If the failure involves a hostname, name resolution should be investigated as an independent dependency (Lessons 03 and 07). Never infer application health from these four tables.

### 8.1 Worked diagnostic examples

| Case (synthetic) | Observation | Plausible hypothesis | Next safe observation | What is not established |
|---|---|---|---|---|
| A | lab0 enabled, NO-CARRIER, state DOWN | link/virtual peer disconnected | check authorized console/hypervisor link state | exact failed component |
| B | lab0 UP/LOWER_UP, only IPv6 link-local address | IPv4 configuration missing or IPv6-only design | compare intended lab configuration and `ip -4 addr show` | DHCP server fault or broken IPv6 |
| C | expected IPv4 address, no matching ordinary main-table remote route | route/policy mismatch | inspect relevant family and table; Lesson 05 | end-to-end reachability |
| D | connected route, persistent FAILED neighbor for authorized next hop | address resolution issue | compare local/peer prefix, link and topology from console | physical cable failure specifically |
| E | neighbor STALE, address and route look appropriate | normal cache aging or another layer's problem | retain evidence, continue with authorized upper-layer diagnostics later | peer service health |
| F | lo UNKNOWN with UP/LOWER_UP, valid local routes | normal loopback behavior | compare address and local route entries | ability to reach an external host |

### 8.2 Inventory workflow and reproducibility

Record the kernel and iproute2 version, effective account, approved host/namespace label, time in UTC, intended network topology and expected interface role. Inspect links first, addresses next, then routes and neighbors. Use `dev lo` for a narrow reproducible cross-check even when a complete authorized inventory has more interfaces.

```bash
ip -br link show
ip -br addr show
ip -4 route show
ip -6 route show
ip neigh show
```

This is not an atomic snapshot. A configuration manager can change state between commands. If two results differ, record timestamps and repeat the smallest authorized observation rather than assuming corruption. If a route references a device that is not visible, consider timing, namespace and table context. Do not paste complete host inventories into public reports.

For a local, structured alternative (only if supported):

```bash
ip -j link show dev lo
ip -j addr show dev lo
```

The JSON output is easier for a later automation to parse than columns designed for a person. Do not assume every field exists, or that new releases preserve every attribute. Module 03 taught jq and JSON validation; reuse those skills for independent verification rather than building a network-management application here. Compare `ifname`, flags, MTU and address information to the text views. If the option is unsupported, record that fact and use the text output. It is not necessary to install another tool.

## 9. Runtime configuration versus persistent intent

The `ip` command works mainly with current kernel state. An address or route added through it may disappear after reboot, a manager reload, reconnect or namespace removal. A persistent configuration manager can recreate or replace runtime state; a direct manual change can be overwritten or conflict with that manager. Persistence is not determined by whether the command succeeded or whether an address has lifetime `forever`.

```text
Desired configuration (files / connection profiles / DHCP policy)
                     |
          active manager or provisioning system
                     |
                     v
           current kernel state <--- temporary manual changes
                     |
                ip ... show
```

Examples of configuration owners include NetworkManager profiles, systemd-networkd, Netplan YAML selecting a renderer, distribution-specific mechanisms and VM/cloud provisioning. DHCP supplies configuration dynamically; a persistent profile can request DHCP rather than storing a fixed address. WSL may rely on Windows-managed settings. In containers, the runtime can establish interfaces and routes before starting applications. Lesson 29 will study persistent configuration awareness and safe verification; this lesson must not replace it.

### 9.1 Command categories: know the difference before acting

The following **conceptual syntax is not an exercise and must not be executed**. Uppercase placeholders are intentionally not valid target selections. Actual changes require authorization, disposable isolated VM, console access, reviewed specific backup/rollback and known-good access. Do not use sudo to make a demonstration work.

```text
ip link set dev INTERFACE up|down
ip address add ADDRESS/PREFIX dev INTERFACE
ip address del ADDRESS/PREFIX dev INTERFACE
ip route add PREFIX via GATEWAY dev INTERFACE
ip route del PREFIX via GATEWAY dev INTERFACE
ip neigh flush ...
```

| Conceptual operation | Potential impact |
|---|---|
| link set up/down | changes administrative state; may interrupt communication |
| address add/del | alters local address ownership and can affect related routes; duplicate addresses can disrupt peers |
| route add/del | changes path selection; an erroneous route can disconnect management access |
| neighbor flush | removes cached bindings; may trigger resolution traffic and interrupt connectivity |

Read-only `show` commands and local route lookups ordinarily need no administrative privileges. Network state changes generally require `CAP_NET_ADMIN` in the relevant governing namespace, often granted to an authorized administrator; root inside a restricted container may not have that capability. Being able to execute an action is not permission to do so. No persistent files, routes, interfaces or neighbor entries should be changed during this lesson.

### 9.2 Controlled adapter-disconnection awareness

The roadmap allows an optional hypervisor-based exercise on a deliberately disconnected test adapter. Only use an instructor-approved disposable VM with a distinct test NIC that is **not** used for management, DNS, storage or any other required service. Confirm physical/virtual console, separate working management path, known baseline, snapshot and the exact test NIC. Never do this on your primary host, WSL, shared infrastructure, a cloud instance or a remotely administered machine without recovery. Do not use `ip link set` to simulate the fault on your main NIC.

If admitted, record the test NIC state and address, disconnect only that test NIC via the hypervisor's reviewed console controls, observe the flags and state, reconnect the same NIC, and compare with baseline. Expect variation by hypervisor and driver; do not guarantee that every virtual disconnect produces a particular flag. Verify the original management path and required test connectivity independently using the approved method; if the baseline is not restored, stop and use console recovery/snapshot. If prerequisites are absent, diagram the expected transitions on paper and mark the live optional task pending. This is not permission for active peer testing beyond the lab agreement.

## 10. Environment and portability

| Environment | What `ip` describes | Important limitation |
|---|---|---|
| Native Linux | current network namespace and visible physical/virtual links | other namespaces or hardware may be out of view |
| VM | guest-visible virtual/assigned interfaces | host adapter and hypervisor routing are separate observations |
| WSL2 | Linux-side networking under the active WSL mode | NAT/mirrored behavior and Windows-side policy matter; not a standalone server replica |
| Container | container network namespace, or shared namespace depending on launch | a root user may have restricted capabilities; host routes/listeners may not appear |
| Cloud VM | guest network state | provider routes, security groups, load balancers and virtual network policy can exist outside the guest |
| Minimal Linux / BusyBox | available utility's supported objects and flags | no guarantee of iproute2 JSON/brief options; use approved equivalent and label limitation |

Verify local options and versions before relying on them. Do not move interfaces between namespaces or enter another namespace without authorization. Container visibility is not a full physical-network inventory. Later lessons cover network namespaces, firewalls and sockets in their own scope.

## 11. Guided hands-on practice

**Admission:** ordinary account, authorized local environment, read-only scope, no remote hosts, no packet generation and no real credentials. Record time and observations privately. Use the exact commands already presented in sections 3–8; the instructions below refer back to those blocks to avoid contradictory duplicate snippets. If `lo` is not present or disabled, stop and record the environment limitation instead of creating or enabling it. Do not run anything labeled conceptual syntax.

1. **Predict and inspect:** predict what `lo` means, what administrative state flags you might see and which fields may be absent. Execute the environment check and section 4 link commands. Identify the index, flags, MTU, state and link type. Compare brief and detailed output.
2. **Address cross-check:** execute section 5 address commands. Identify IPv4 and IPv6 families, prefix and scope for loopback. If IPv6 is absent, record it; do not enable it. Compare `ip addr` with the family-filtered views and the one-line view.
3. **Route cross-check:** execute section 6 route displays and section 6.2 loopback lookups. Match device and preferred source to observed address entries. Recognize local table entries even if the main table is empty. Explain why these lookups did not test an actual peer.
4. **Neighbor cross-check:** execute section 7 neighbor commands. If no entries are displayed, explain why this is compatible with loopback. If additional authorized entries exist, describe their state using synthetic labels; do not generate traffic to populate the cache. Compare `neigh` and `neighbor` naming.
5. **Statistics:** execute section 4.3 once; describe RX/TX columns and units. Do not benchmark or manufacture a load. Compare a second read only if permitted; report a counter difference and observation interval, not an invented throughput measurement.
6. **Structured representation:** if supported, compare JSON link/address output from section 8.2 with text output. Verify the same interface, MTU and addresses rather than exact formatting.
7. **Expected negative case:** verify first that `nonexistent0` is not a real interface in your authorized inventory, then execute the bounded read-only example below. If it exists, choose a different verified absent name and adjust the literal. Record stderr and status; do not create an interface or escalate.

```bash
if ip link show dev nonexistent0; then
    printf 'Unexpected: interface exists; stop and review inventory.\n' >&2
else
    rc=$?
    printf 'Expected lookup failure; ip status=%s\n' "$rc"
fi
```

On a typical iproute2 installation the missing name produces a diagnostic and nonzero status. The example handles the expected nonzero result; the enclosing Bash block may return zero because `printf` succeeded. Record the inner `ip` status, not the final shell status. Treat an unexpected successful lookup as a failed test, not a reason to modify that interface.

**Cleanup:** no new listeners, remote jobs or configuration changes were created. Retain only a small redacted report in your private workspace. If you performed the separately admitted optional hypervisor exercise, verify baseline restoration and management access before leaving the environment. Do not delete system files or flush caches.

### 11.1 Evidence template

Fill the following with actual observations. Synthetic examples and calculations belong in distinct fields; do not copy illustrative output as measured evidence.

| Field | Your record |
|---|---|
| UTC date/time, environment and authorization | |
| OS/kernel, utility and effective user | |
| Exact command, target and safety class | |
| Prediction and expected state | |
| Actual status and sanitized observation | |
| Independent cross-check | |
| Interpretation and competing hypothesis | |
| Limitations / missing tool or access | |
| Cleanup or restoration evidence | |
| Result: demonstrated / pending / remediation | |

A table containing status 0 for an observation is insufficient unless you can explain what the observation means. Report missing capabilities and permission errors honestly. Do not infer a learner's mastery from someone else's command output.

## 12. Common mistakes and troubleshooting guidance

| Mistake or symptom | Correct response |
|---|---|
| Looking at `ip link` to find all IP addresses | use `ip addr`; a link object is distinct from address assignments |
| Assuming `UP` always means usable link | inspect operational state and lower-layer flags; consider driver/virtualization |
| Treating `UNKNOWN` as a failure | interpret device type and corroborate actual observations |
| Treating scope global as a public IP | distinguish kernel scope from global reachability and address registry |
| Ignoring prefix or assuming every network is /24 | calculate actual prefix; compare connected routes |
| Assuming route output must include every table | check table and address family; Lesson 05 covers selection |
| Treating a route metric as latency in milliseconds | metric is route preference, not a measurement of network delay |
| Confusing gateway IP with remote service address | determine next hop and final destination separately |
| Treating STALE as unreachable | recognize ordinary aging and use additional evidence |
| Empty neighbor table means network broken | consider quiet links, loopback and namespace visibility |
| Replacing all addresses/routes when one is missing | stop, identify manager, validate ownership and recovery before approved changes |
| `Operation not permitted` | check authorization/capability; don't escalate on shared systems |
| Copying real output to a public issue | redact identifiers and only include relevant fields |
| Assuming a failed lookup justifies reboot | gather evidence and identify actual fault; preserve baseline |
| Assuming current runtime config survives restart | identify persistent configuration owner |

## 13. Industry relevance and trade-offs

In data engineering, a transfer workflow can have the correct filename and checksum but fail because a route or network namespace differs from the expected path. In DevOps/SRE, a service can run while a VM adapter has no carrier or a container has a different network view. In MLOps, a model-serving process may be healthy locally but unreachable from a worker due to its network attachment. In AI infrastructure, large dataset transfers can be affected by MTU or path configuration; that does not mean raising MTU universally improves performance. In backend systems, host networking is one dependency among sockets, security controls, TLS and application logic.

| Engineering choice | Benefit | Trade-off |
|---|---|---|
| Brief display for first inventory | fast overview | hides useful scope, lifetime and details |
| Detailed display for a single device | better diagnosis | more output; may reveal sensitive topology |
| Structured JSON for reproducibility | easier validation and automation | versions and fields must be handled carefully |
| Direct temporary kernel changes in an admitted lab | immediate feedback | risk of drift, interruption and conflict with manager |
| Persistent manager-controlled config | repeatability after restart | change control, validation and rollback required |
| Narrow local observation | low resource and security impact | cannot independently establish remote service behavior |

These skills are used again in [Lab 01](../Labs/01-interface-route-and-dns-diagnosis.md), Lesson 05 route diagnosis, Lesson 29 configuration awareness, Lesson 33 namespaces, module 05 performance and troubleshooting, and the integrated capstone. Advanced routing protocols, network automation, Kubernetes networking and production fleet management are out of scope here.

## 14. Independent exercises — attempt without a walkthrough

Use only the authorized read-only environment; do not run mutation examples. Solutions to these tasks are intentionally withheld until you have attempted them. You may consult local command manuals, the preceding lesson and your own notes. For each practical task, predict, execute, interpret and cross-check.

### A. Concept and syntax

1. Draw a relationship diagram containing interface, IPv4 address, connected route, next-hop address and neighbor binding. Show which information comes from each of the four ip objects.
2. Explain why `UP`, `LOWER_UP` and `state UP` are not equivalent. Give one legitimate reason for state UNKNOWN.
3. Identify the appropriate read-only command for each: MTU and flags; IPv6 address assignment; IPv4 main routes; IPv6 neighbors; local routes on loopback. Explain why `ip neigh flush` is not a diagnostic substitute for `show`.
4. Explain how a finite preferred lifetime differs from a valid lifetime; give a reason why `forever` is not proof of persistence.
5. Explain the purpose of routing netlink and why user-space tools cannot automatically change every network object.

### B. Interpretation and calculations

6. A test interface is assigned `10.20.30.141/26`. Derive the mask, network, broadcast and conventional usable range by hand. Decide whether `.190` and `.200` are in the same prefix. Independently verify with an approved calculator or binary arithmetic.
7. A synthetic Ethernet interface has MTU 1400. Compute the simplified payload limit for base IPv4/TCP headers and for base IPv6/TCP headers. Explain why this is not a throughput estimate.
8. Counter readings are 900 packets and 1,350 packets, 15 seconds apart. Calculate the mean counter increase per second and identify two reasons this is not necessarily application goodput.
9. Interpret this fictional evidence: link admin UP, state DOWN, no LOWER_UP; address `192.168.56.34/27`; route through `lab0`; neighbor FAILED. State which observations support a hypothesis and what you would verify next without changing the network.
10. A private gateway entry is STALE and `ip route show` succeeds. Explain what this does and does not establish; distinguish a next-hop MAC from a remote service identity.

### C. Independent practical inventory

11. In a fresh authorized read-only session, obtain link, address, route and neighbor observations using the least necessary scope. Document two cross-checks and one limitation. If IPv6 or another object is absent, explain the absence without inventing an error cause.
12. Compare an interface's text and JSON output if supported; if unsupported, record the installed version and use an alternative read-only view. Identify one field that does not convey service health.
13. Create a paper-only persistent configuration change plan for an imaginary disposable VM: identify owner, expected change, preconditions, validation, console recovery and restoration. Do not execute it.
14. Explain how your inventory could differ between a VM and a container. Include why identical loopback addresses need not refer to the same network stack.

## 15. Mastery gate and handoff

Use this proposed file-level checklist together with the module's actual assessment contract. Reading the lesson or reproducing a command from memory does not meet a practical gate by itself.

- [ ] Explain all four kernel objects and their relationship to local versus routed delivery.
- [ ] Independently choose and execute appropriate read-only `ip` commands, or record practical evidence pending when the environment does not permit execution.
- [ ] Correctly interpret flags, administrative/operational state, MTU, scopes, lifetimes and route fields from an unfamiliar sample.
- [ ] Solve the independent prefix and MTU arithmetic without copying the worked example.
- [ ] Distinguish normal STALE, incomplete resolution and FAILED entries; explain ARP versus ND.
- [ ] Produce sanitized actual evidence with version, status, cross-check and honest limitations.
- [ ] Explain runtime versus persistence and refuse unsafe or unauthorized state changes.
- [ ] Identify what remains unknown about remote application connectivity and choose an appropriate next diagnostic layer.

If any mandatory practical skill is unavailable, mark it pending and remediate in a suitable admitted environment rather than claiming mastery from conceptual output. If an arithmetic or reasoning item fails, revise only the relevant concept and solve a new example. An optional adapter-disconnection exercise cannot substitute for the required read-only inventory, and a guided inventory cannot substitute for independent reasoning.

**Next scheduled lesson:** [03-hostname-hosts-resolv-conf-and-nss-resolution.md](03-hostname-hosts-resolv-conf-and-nss-resolution.md). It builds on the difference between a numeric IP address and a hostname, then teaches the local resolver and its configuration. Follow the curriculum's authoring and learner progression gates separately.
