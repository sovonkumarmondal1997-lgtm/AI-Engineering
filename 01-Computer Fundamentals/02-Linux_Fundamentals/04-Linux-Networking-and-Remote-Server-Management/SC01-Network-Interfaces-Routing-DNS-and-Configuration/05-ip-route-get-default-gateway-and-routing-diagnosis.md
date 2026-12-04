# Linux Routing, Default Gateways and Routing Diagnosis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 05; scheduled file 05/57  
**Audience:** Beginner progressing toward independent Linux engineering

## 1. Purpose, prerequisites and outcomes

Suppose a remote model-training workstation is unreachable from your engineering laptop. The hostname resolves correctly. Your laptop has an IP address, and the local network interface appears to be up. Where should the operating system send a packet intended for the workstation? Should it deliver the packet directly to a neighbor, send it to a router, or report that it has no usable route?

Routing is the process of selecting the path that an IP packet should take. In this lesson the focus is the **local kernel's route decision**, not configuring a complete network of routers. You will learn to predict the decision, inspect the state that informs it, and explain precisely what the inspection does and does not establish. A route lookup does not test packet delivery.

### 1.1 Admission checkpoint

Before attempting practical activities, independently explain these concepts:

- [Lesson 01 — Interfaces and addresses](01-network-interfaces-ip-addresses-subnets-and-loopback.md): IP prefixes, IPv4 and IPv6, on-link addresses, loopback and network namespaces.
- [Lesson 02 — iproute2 inspection](02-ip-addr-link-route-and-neighbor.md): interface administrative state versus operational state, addresses, route entries, neighbor state and read-only inspection.
- [Lesson 03 — Name resolution](03-hostname-hosts-resolv-conf-and-nss-resolution.md): a name can resolve to several addresses; a DNS answer is not a route.
- [Lesson 04 — ICMP](04-ping-and-icmp-connectivity-limitations.md): packet count and duration limits, permission errors, lack of response and limits of successful Echo replies.
- Earlier shell and administration skills: identify effective privileges, quote values, capture exit status immediately, consult local command help and protect diagnostic output. Use the Stage 1 safe-execution policy and lab admission requirements.

Remediate any missing prerequisite by revisiting its original lesson. Do not infer mastery from reading. No advanced Python, cloud subscription, actual AI model or GPU is required.

### 1.2 Intended outcomes and progression

After this file, you should be able to read IPv4 and IPv6 routes; explain directly connected and local routes; identify default routes and next hops; calculate the longest matching prefix; distinguish route metrics from rule priorities; inspect the routing-policy database at an introductory level; use `ip route get` for a specific destination; interpret preferred source and egress interface; distinguish local subnet, neighbor, gateway, remote path and application problems; and produce sanitized evidence without changing the network.

Suggested study time: 2–3 active hours (planning estimate, not a compulsory threshold). Work through theory, predict outcomes on paper, run admitted read-only exercises, reconcile observations, attempt independent tasks, and evaluate mastery. Do not advance merely because the command printed a route.

## 2. What routing means

### 2.1 Local delivery, on-link delivery and routed delivery

An IP packet contains source and destination IP addresses. The destination tells the network where the packet is intended to go. The next hop tells the sending node where to deliver it at the next forwarding step. A single next hop is not a complete end-to-end path.

Consider this **illustrative isolated lab topology**, never a configuration to paste into your actual machine:

```text
Client C                         Router R                        Server S
192.168.56.10/24                 192.168.56.1/24                 192.168.57.20/24
    lab0 ----- isolated LAN A ----- r0    r1 ----- LAN B -------- srv0
                                          192.168.57.1/24
Peer P
192.168.56.20/24 --- same LAN A
```

Assume the interfaces are operational, the router has authorized forwarding enabled, both LANs are isolated, routing on both sides is configured, and firewall policy permits the intended flow. These assumptions make the diagram logically meaningful; the topology is not running in your environment merely because it appears here.

| Destination from C | Intended delivery | Reason |
|---|---|---|
| `127.0.0.1` | Local kernel through loopback | Address is local in this namespace |
| `192.168.56.10` | Local delivery | C owns this address |
| `192.168.56.20` | Directly on LAN A | Destination is on the connected network |
| `192.168.57.20` | Next hop `192.168.56.1` | Destination belongs to a different connected network from C's perspective |

For conventional Ethernet, C needs a link-layer destination for the next hop. For P, that is P's MAC address; for S, it is R's LAN A MAC address. ARP (IPv4) or Neighbor Discovery (IPv6) supplies the mapping when needed. A point-to-point or tunnel link may not use Ethernet MAC resolution at all.

The original IP destination remains S across normal forwarding, even though the Ethernet header changes at each routed link. NAT, if configured, can alter IP addresses or transport identifiers; that is not an intrinsic requirement of routing. Router R performs its own independent lookup, decrements the TTL or Hop Limit, and forwards toward LAN B. The receiving server must also have a usable return path. The reverse path need not mirror the forward path. An IP route therefore tells you where to try the next step, not that delivery will succeed.

### 2.2 Host routing versus router forwarding

Every Linux machine needs a routing decision for locally generated IP traffic. A host does not have to act as a router for other machines in order to do this. Forwarding traffic received from one interface toward another additionally depends on forwarding configuration and security policy. This lesson does not enable IP forwarding or change any sysctl.

The local kernel uses its networking stack and data structures for routing. iproute2 is a user-space interface to those mechanisms: it queries the kernel using Netlink rather than reading a single static file that universally defines all routes. The forwarding information base (FIB) holds usable routing information. The routing policy database (RPDB) determines which lookups are appropriate for the flow. Some routing software dynamically supplies entries; that software's algorithms and control plane are outside this lesson.

```text
Application selects destination and socket context
                  |
                  v
     Routing-policy rules (ordered evaluation)
                  |
                  v
     Relevant routing table / FIB lookup
                  |
       match or appropriate rule continuation
                  v
     Local delivery OR egress / next hop / source
                  |
      neighbor resolution if applicable
                  |
      actual packet processing, firewall, link,
      intermediate routers and receiving stack
                  |
      destination service and return traffic
```

This diagram is a conceptual model, not a precise ordering diagram for every Netfilter hook, tunnel or socket operation. Packet marks and transformations can cause additional lookups. A plain lookup does not exercise the later packet-processing steps.

## 3. Routing-table anatomy

A route is a record of how to handle traffic matching a destination prefix, in a particular routing table, subject to route type and context. A prefix describes a set of addresses sharing the specified leading bits. A route is not just a pair of destination and gateway: it may describe local delivery, rejection, direct delivery or another action.

### 3.1 Read a route line

The following lines are **illustrative output**, not actual observations from your host:

```text
192.168.56.0/24 dev lab0 proto kernel scope link src 192.168.56.10
192.168.57.0/24 via 192.168.56.1 dev lab0 proto static metric 50
default via 192.168.56.254 dev lab0 proto dhcp src 192.168.56.10 metric 100
```

| Field | Interpretation |
|---|---|
| `192.168.57.0/24` | Destination prefix matched by this route |
| `default` | Catch-all prefix `/0` for the selected family |
| `via 192.168.56.1` | Next-hop IP address; here the router on LAN A |
| `dev lab0` | Outgoing interface |
| `proto kernel`, `static`, `dhcp` | Route origin/protocol metadata; not a transport protocol or proof of a working DHCP server |
| `scope link` | Direct link scope in this example |
| `src 192.168.56.10` | Preferred source address when selecting a source for destinations using this route; not a mandatory source filter |
| `metric 50` | Route preference value; among otherwise comparable eligible routes, lower is generally preferred |

Not all fields are present in every output. A route's `proto` can be set by a manager or administrator and is not necessarily a perfect record of how the route originated. Scope describes reachability scope, not how far the destination is geographically. The metric is not measured latency in milliseconds and it is not necessarily hop count. Device names are not universal.

### 3.2 Common route types

| Type or category | Meaning | Diagnostic caution |
|---|---|---|
| Local | Deliver to the current host/namespace | A service may still not be listening |
| Connected/direct | Destination reached through a link without a specified IP gateway | Neighbor resolution or link may fail |
| Unicast via next hop | Send toward an indicated router | Router may be unreachable or not forward |
| Default | Matches any destination in the address family | Used only when selected by the applicable routing decision |
| Host route | A single destination (`/32` IPv4 or `/128` IPv6) | Can override broader matches in the same table |
| `unreachable` / `prohibit` | Deliberate rejection with different error behavior | Not necessarily accidental configuration failure |
| `blackhole` | Deliberately discard matching traffic | Do not try to bypass policy |
| `throw` | Treat lookup in this table as unsuccessful for policy-routing continuation | Another eligible rule/table may supply a route |

The first four categories describe common operational patterns; they are not all literal route-type keywords. `default` is a prefix shorthand, not a special type. Connected routes are typically ordinary unicast routes. A local route is different from a connected subnet route, even if the two cover overlapping destination addresses.

### 3.3 Where connected and local routes come from

Assigning an IPv4 address and prefix normally installs appropriate local routes and a connected prefix route unless configuration suppresses automatic prefix-route creation or manages it differently. IPv6 has related address and on-link mechanisms, but the existence of a prefix on an address is not by itself a universal proof that all destinations in that prefix are on-link. Read actual routes and Router Advertisement context. Do not assume that a route was automatically installed. For a loopback or locally owned address, the local table may resolve delivery through `lo` even if the address belongs to another interface. That does not require a physical network traversal.

Linux commonly maintains a local table (255), a main table (254), and a default table (253). The main table is where many everyday routes appear. The default *table* is not the same concept as the default *route*. The local table contains local/broadcast handling as applicable. `ip route show` ordinarily displays main-table routes; looking only there may miss important policy or local behavior.

## 4. Default gateways and destination prefixes

### 4.1 What a gateway does

A default gateway is the next-hop router used by an applicable default route. A workstation on an isolated network may legitimately have no default route. It can still communicate with its local peers if other requirements are satisfied. A gateway is not required for local loopback communication. A directly connected route may have no `via` field; some point-to-point default routes are device-only. A gateway is also not a DNS resolver unless it happens to provide that separate service.

IPv4 `0.0.0.0/0` covers all 2^32 possible bit patterns. IPv6 `::/0` covers all 2^128 possible bit patterns. This describes matching space, not globally usable address allocation. A /0 has zero constrained leading bits, so it matches every destination of its family. More specific eligible matches take precedence within the table.

A typical Ethernet IPv4 gateway must be reachable on its egress link. The kernel may reject a configuration whose gateway is inconsistent with known on-link reachability, subject to point-to-point, explicit on-link and other advanced exceptions. Do not add `onlink` merely to suppress a validation error. Verify the expected topology with the owner. IPv6 routers commonly use a link-local next-hop address such as `fe80::1`; the interface determines the scope. The same link-local address can occur on different links. A default route learned through IPv6 Router Advertisements is not evidence that IPv4 has a corresponding route.

### 4.2 More than one default route

A laptop may have wired and wireless connectivity, or a VM may have two NICs. Both can have default routes. Do not assume that the first line in a listing is selected. Policy rules, eligibility, metrics and multipath configuration can matter. A lower route metric can express intended preference, but it does not automatically prove the preferred gateway is alive or guarantee immediate failover. Multipath routing may select among nexthops using flow-related information; this lesson does not configure multipath or try to reverse-engineer its hash.

## 5. Longest-prefix matching: predict the route before running a command

### 5.1 Calculate a prefix match by hand

Use the bit-level method from Lesson 01. A destination belongs to an IPv4 prefix when `(destination AND subnet mask)` equals that prefix's network address. For `192.168.56.34/27`, the first 24 bits match `192.168.56`, and the remaining three prefix bits are in the last octet.

```text
Destination last octet 34: 00100010
/27 mask last octet 224:   11100000
Bitwise AND result 32:     00100000
```

The result is `192.168.56.32`. The /27 covers last octets 32 through 63. It contains 32 address values, conventionally 30 host addresses for an ordinary broadcast subnet. Host usability rules are distinct from route-prefix matching; the routing decision can have special local/broadcast handling. The /24 covers 0 through 255. Both cover .34, but /27 fixes more bits.

### 5.2 Worked IPv4 example — overlapping routes

Use the exact illustrative overlap in the module roadmap. Assume a single selected table, ordinary eligible unicast routes, valid on-link next hops, no overriding policy or local route, and a host address not equal to any listed test destination.

| Destination prefix | Action | Metric |
|---|---|---:|
| `192.168.56.0/24` | Direct `dev lab0` | 20 |
| `192.168.56.32/27` | `via 192.168.56.1 dev lab0` | 500 |
| `0.0.0.0/0` | `via 192.168.56.254 dev lab0` | 5 |

These are paper routes. The topology is intentionally constructed to show an overlapping route; it does not describe recommended production configuration. No routes are installed.

| Destination | Matches | Selected prefix and next hop |
|---|---|---|
| `192.168.56.34` | `/27`, `/24`, `/0` | `/27` via `.1` |
| `192.168.56.80` | `/24`, `/0` | `/24`, directly on lab0 |
| `192.168.57.20` | `/0` | `/0` via `.254` |

Notice that the /27 wins for .34 even with metric 500, because metric does not outrank prefix length in this ordinary within-table example. The default's lower metric of 5 does not make it preferred over a more specific eligible match. The decision is conditional on the selected table and context, not a global sort across all tables.

### 5.3 Worked metric example

Two separate eligible IPv4 defaults in the same table:

```text
default via 192.168.56.1 dev lab0 metric 100
default via 192.168.58.1 dev lab1 metric 200
```

Assume each gateway is reachable on its indicated link, no narrower route matches, and neither multipath nor additional policy alters the decision. The lower metric 100 is preferred. If a /24 matching the destination is available through lab1, that more specific route can take precedence despite lab1's less-preferred default. If the first router silently drops packets, the first route can still be selected. Selection and actual forwarding health are separate.

### 5.4 Worked IPv6 example

For these illustrative eligible routes in one table:

```text
2001:db8:12::/48 via fe80::1 dev lab0 metric 100
2001:db8:12:34::/64 via fe80::2 dev lab0 metric 200
default via fe80::3 dev lab0 metric 50
```

`2001:db8::/32` is documentation space; use it for paper exercises, not actual deployed addresses. The first three 16-bit groups specify the /48; the first four specify the /64.

- `2001:db8:12:34::9` matches /48 and /64 and /0. Select /64 via `fe80::2`.
- `2001:db8:12:35::9` matches /48 and /0, but not /64. Select /48 via `fe80::1`.
- `2001:db8:13::9` matches only /0. Select the default via `fe80::3`.

The /64 contains 2^64 bit patterns; a /48 contains 2^80, or 65,536 times as many. IPv6 has no IPv4-style broadcast address and its address-allocation conventions differ. IPv6 may also consider router preference, source selection and other family-specific attributes. Do not mechanically generalize every IPv4 tie-breaking rule to IPv6.

## 6. Routing policy and source-address selection

### 6.1 Rule priority versus route metric

A routing policy rule can use selectors such as source prefix, destination, interface, packet mark or supported transport information. A matching rule may ask the kernel to consult a routing table or take another action. Rules have ordered priority: lower numeric priority is evaluated earlier. A lookup may succeed, fail terminally, or allow evaluation of a later rule depending on route type, rule action and match result.

A conventional IPv4 installation often has these rules (illustrative):

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

Do not assume these are the complete rules on every machine. IPv6 may not show the same default-table rule. Additional rules may be installed by VPN clients, cloud networking, containers or administrators. First inspect the actual family. Two different tables may contain conflicting destination prefixes; longest-prefix comparison does not simply combine them into one universal table.

### 6.2 Policy example on paper

Suppose a lab has a management network and a storage network. A rule with priority 100 selects table 100 for traffic sourced from `192.168.58.10`, while priority 32766 consults main. Assume table 100 has an eligible default via `192.168.58.1`, and main has a more specific route to `192.168.57.0/24` via another interface. For an already specified source `192.168.58.10` and destination `192.168.57.20`, a successful table 100 lookup may select its default before main is reached. A longer prefix in main cannot automatically override that earlier successful policy decision.

If table 100 has no eligible match and no terminating action, evaluation can reach main. A deliberate rejection may instead terminate evaluation. This is why a route listing without rule context can be misleading. Do not create table 100 or install these rules in your system; they are reasoning examples only.

### 6.3 Preferred source and socket context

Applications may bind a source IP explicitly or leave selection to the operating system. A route can carry a preferred source; actual choice also depends on available addresses, scope, interface and policy. For IPv6, source selection includes additional address-selection rules, such as appropriate scope and preference among eligible addresses. Multiple valid source addresses can coexist on one interface.

The `src` field in a resolved lookup is useful evidence about that lookup, not proof of the source visible at the remote endpoint. NAT may translate it; a proxy might make an entirely different connection; an application may bind another source or use another namespace. A lookup with an explicit `from` operand can differ from the default lookup. `from` specifies a source for the hypothetical lookup; it does not assign an address to an interface or send a packet.

### 6.4 What changes routing decisions?

- Address changes, link state, DHCP leases and Router Advertisements may change the set of usable routes.
- Network managers or routing software can update kernel routes.
- Policy rules, socket binding, packet marks and namespaces can select different paths.
- Multipath routes can distribute traffic across eligible next hops.
- Neighbor reachability, forwarding policy and the return path can affect actual delivery even if a lookup succeeds.

Read-only inspection samples a changing system at a moment in time. Record timestamps, environment and relevant assumptions; never declare a configuration permanently correct based on one lookup.

## 7. Linux commands for routing diagnosis

All commands in the executable Bash blocks in this file are observational. They do not install or delete routes or deliberately send network probes. `ip route get` asks the kernel to resolve a route, and may cause internal resolved-route bookkeeping; it does not transmit the hypothetical packet or make an administrative route change. Inspection of other namespaces, privileged policy or a production configuration still requires authorization. Avoid collecting unnecessary sensitive output.

### 7.1 Command syntax and options

General structure: `ip [global options] OBJECT COMMAND [operands]`.

| Invocation pattern (documentation; placeholders are not literal values) | Purpose |
|---|---|
| `ip -4 route show` | List IPv4 main-table routes |
| `ip -6 route show` | List IPv6 main-table routes |
| `ip -4 route show default` | Select IPv4 defaults in main |
| `ip -6 route show default` | Select IPv6 defaults in main |
| `ip -4 route show table local` | Inspect local IPv4 routes |
| `ip -4 route show table all` | Inspect all IPv4 tables; use only when admitted and needed |
| `ip -4 route show dev INTERFACE` | Filter displayed routes by a verified interface |
| `ip -4 rule show` | Inspect IPv4 routing-policy rules |
| `ip -6 rule show` | Inspect IPv6 routing-policy rules |
| `ip -4 route get ADDRESS` | Resolve a route for a particular numeric IPv4 destination |
| `ip -6 route get ADDRESS` | Resolve a route for a particular numeric IPv6 destination |
| `ip -4 route get ADDRESS from SOURCE` | Include a verified source address in the lookup |
| `ip -4 route get fibmatch ADDRESS` | Request matching FIB route rather than the ordinary resolved destination entry, where supported |
| `ip -j -4 route show` | JSON representation, on supporting iproute2 versions |

`-4` and `-6` constrain address family. `-j` requests JSON where supported. `show` lists entries; a filtered listing is not a simulated route selection. `get` performs an actual kernel lookup for the specified inputs. `fibmatch` is useful for comparing the matched prefix with the resolved destination. Additional selectors such as `oif`, `mark`, `iif`, `ipproto`, `sport`, `dport` and VRF context are available in applicable versions, but are not needed for the beginner's diagnostic workflow. Do not use them to force a preferred-looking result or circumvent policy; `iif` changes the modeled direction from locally generated traffic to forwarding. No advanced policy configuration is required.

Use `ip -V` to identify the implementation. Minimal BusyBox environments may have a different subset of options. Read the installed `ip-route` and `ip-rule` documentation or applicable help before relying on a flag. A zero exit code from `show` means the listing operation succeeded, including if a filter yields no lines. A zero exit code from a normal successful `get` means the lookup completed, not a service check. Nonzero from ip indicates a command/kernel error or invalid arguments; interpret stderr and actual context rather than memorizing a universal error-code mapping. Wrapper timeouts and permission failures are different from unreachable routes.

### 7.2 Reading a resolved route

Illustrative resolved IPv4 outputs:

```text
192.168.56.20 dev lab0 src 192.168.56.10 uid 1000
    cache
192.168.57.20 via 192.168.56.1 dev lab0 src 192.168.56.10 uid 1000
    cache
local 127.0.0.1 dev lo src 127.0.0.1 uid 1000
    cache <local>
```

These are alternative examples from an imagined environment with appropriate routes; they are not three outputs observed on your machine. For the first, the destination itself is the next-hop IP on the indicated link. For the second, the gateway is the next hop, even though the ultimate destination is different. The third is local delivery. The `uid` describes the lookup's user context if displayed. The `cache` annotation does not mean there is an old global IPv4 route cache to flush. Modern Linux removed the historical IPv4 route cache; resolved entries and per-destination state can still appear. Do not run a cache flush as routine diagnosis.

An IPv6 example might show `2001:db8:12:34::9 via fe80::1 dev lab0 src 2001:db8:12:1::10 metric 1024 pref medium`. Here the link-local gateway needs the device context; `pref medium` is a router preference indication, not measured signal quality. Formats vary with kernel and utility releases. Inspect the actual output rather than depending on token positions.

## 8. Safe diagnostic workflow and boundaries

### 8.1 Admission and operation classification

Run the practical blocks only in an authorized Linux lab using an ordinary account. The preferred environment is an existing local VM or permitted Linux workspace. Start by confirming the stage safety policy, selected network namespace, environment versions, allowed targets, and privacy restrictions. No installation or configuration change is necessary. If `ip` is absent, use the stage installation matrix and an approved package workflow in a disposable VM; otherwise use the supplied paper examples and record live inspection as pending.

| Operation | Classification | Boundaries |
|---|---|---|
| Version, loopback link/address, local route and policy inspection | Observational | No root required in typical lab; use authorized namespace |
| Private-peer route lookup | Observational kernel query | Verified numeric lab peer only; no outbound packet from lookup |
| Reading neighbor state | Observational | Only intended interface and target; sanitize identifiers |
| ICMP test | Active network test, Lesson 04 | Requires separate authorization; not executed by this lesson's blocks |
| Adding, replacing, deleting routes or rules | State-changing privileged administration | Not executed in this lesson |

Cap each inspection at five seconds (one extra second for forced termination if needed) using the compatible GNU timeout wrapper shown below. Output volume should remain small in a dedicated lab; stop if output is unexpectedly large. Reading a route that contains a remote destination or gateway is not a probe of that address. Do not convert the listing into an automated sequence of active tests. Do not export actual enterprise IP ranges, interface identities, VPN addresses, user identifiers or hostnames. Do not copy full routing tables to a public portfolio. If your only available environment is a shared or restricted container, inspect loopback only where authorized; do not assume host-level visibility or try to obtain it.

For a meaningful routed lab, use existing instructor-approved isolated client/router/server VMs with private switches, no bridge to the real LAN, no public port exposure, and console recovery for any administrator. The learner performs only observations. Example addresses in this file are not inventory. No new privileged topology is required to study the theory. A topology involving routing between two isolated LANs requires that its owner has already configured and independently verified forwarding and return routes. If none is available, complete the paper exercises and leave that practical capability pending.

### 8.2 Recommended order of investigation

```text
Confirm intended destination and namespace
    |
    +-- Name supplied? -> verify appropriate lookup (Lesson 03)
    |
Inspect local link and address/prefix
    |
Inspect relevant family, rules and routes
    |
Query destination with ip route get
    |
    +-- Local -> investigate local socket/application when taught
    +-- Direct -> check neighbor and link, if applicable
    +-- Via gateway -> check expected egress and gateway neighbor
    +-- Rejected/no usable route -> compare to approved topology; escalate
    |
If authorized, corroborate using appropriate bounded tests
    |
Check destination, return path, firewall, protocol and app layers
    |
Record observations, hypotheses, limitations and next safe action
```

No decision requires changing configuration as the first response. A failure to inspect because permissions are missing is a limitation, not proof of a network fault. Stop if your target, namespace or authorization is uncertain. No external addresses, scanning or unrestricted tracing are needed.

## 9. Guided practical activities

All Bash blocks are independent except where explicitly stated. Use Bash, not a different shell for shell syntax. The `timeout` examples assume GNU Coreutils. Never replace an unavailable wrapper with an unbounded active test. Review every block before execution. The outputs discussed below are expected or illustrative, not the author's measured results. Record your own observations privately.

### A. Establish tooling and identity

```bash
id -u
command -v ip
command -v timeout
timeout -k 1s 5s ip -V
```

Expect a numeric UID and the installed executable paths/version if available. If UID 0 is reported, move to an authorized ordinary account rather than continuing as root. If a tool is missing, stop the dependent activity. Write the date, OS/kernel, iproute2 version and whether your lab is a VM, WSL, container or native Linux into a private evidence record. Do not paste machine-specific identifiers publicly.

### B. Inspect the loopback interface and local routes

```bash
timeout -k 1s 5s ip -br link show dev lo
timeout -k 1s 5s ip -br addr show dev lo
timeout -k 1s 5s ip -4 route show table local dev lo
```

Identify `lo` and the addresses actually assigned. Find the local routes associated with it, if the environment reports them. Do not infer link failure from the word UNKNOWN alone on loopback. The exact number of entries and formatting are environment-dependent. Compare to Lesson 02's administrative and operational state explanation. If IPv6 is unavailable, do not enable it for the lesson.

### C. Compare routing-table listings and default routes

Run only in an admitted lab whose routing metadata you are allowed to inspect. Do not publish raw lines.

```bash
timeout -k 1s 5s ip -4 route show
timeout -k 1s 5s ip -6 route show
timeout -k 1s 5s ip -4 route show default
timeout -k 1s 5s ip -6 route show default
```

Count the defaults privately. Identify prefix, next hop (if present), device and metric. An empty default listing may be appropriate for an isolated lab; it is not an automatic error or proof of missing defaults in every policy table. IPv4 and IPv6 may differ. Record a sanitized representation using labels such as `LAB-GATEWAY-A` instead of real infrastructure addresses.

### D. Inspect rules and compare tables

```bash
timeout -k 1s 5s ip -4 rule show
timeout -k 1s 5s ip -6 rule show
timeout -k 1s 5s ip -4 route show table local dev lo
```

Identify the order of lookups in each family. Compare the local-table result with the ordinary main-table listing. Do not assume a custom policy is incorrect just because it differs from the illustrative defaults. On a shared environment, do not inspect extra tables without authorization. If rule inspection is blocked, record the restriction and do not speculate about hidden tables.

### E. Perform destination-specific local lookups

```bash
timeout -k 1s 5s ip -4 route get 127.0.0.1
rc=$?
printf 'IPv4 lookup status=%s\n' "$rc"
timeout -k 1s 5s ip -6 route get ::1
rc=$?
printf 'IPv6 lookup status=%s\n' "$rc"
```

Predict a local route if loopback is properly configured for the corresponding family. Confirm the actual type, egress device and selected source. These lookups do not prove even a successful local ICMP exchange, much less an external connection. If IPv6 lookup fails, check whether `::1` exists and whether your environment supports that family. Do not edit its addresses or sysctls.

### F. Compare source-aware and matched-prefix lookups

Use only the admitted IPv4 loopback setup, with `127.0.0.1` confirmed as an assigned address in Activity B.

```bash
timeout -k 1s 5s ip -4 route get 127.0.0.1 from 127.0.0.1
timeout -k 1s 5s ip -4 route get fibmatch 127.0.0.1
```

The first models a specified local source; the second requests the matched FIB entry on supporting versions. Compare both with Activity E. They may display different fields or formatting without representing a problem. If the installed version rejects `fibmatch`, use the normal lookup and matching local-table entry; note that matched-route execution is pending. Do not force a source address that is not assigned to the permitted context.

### G. Confirm the distinction between listing and lookup errors

These operations remain local and do not target a remote endpoint. The second command uses an intentionally invalid IPv4 literal to verify safe input-failure handling, not a real missing-route condition.

```bash
timeout -k 1s 5s ip -4 route show dev lo
rc=$?
printf 'filtered listing status=%s\n' "$rc"
timeout -k 1s 5s ip -4 route get 999.0.0.1
rc=$?
printf 'invalid input status=%s\n' "$rc"
```

A valid filtered listing can be empty and return zero. The invalid operand should produce a nonzero command failure. Read stderr: it is a parser/argument problem, not proof that a destination has no route. Do not create any route or interface in response. An instructor-supplied isolated namespace with an intentionally missing route can support a genuine no-route example; no such namespace is created by this lesson.

### H. Optional structured inventory

```bash
timeout -k 1s 5s ip -j -4 route get 127.0.0.1
```

If JSON is supported, inspect the object structure and identify destination, device and preferred source fields if present. The schema and fields are implementation-dependent. Reuse Module 03's JSON validation and safe-output practices before automating a parser. Do not assume successful JSON parsing guarantees the route is correct. No shell script needs to read or publish your entire system inventory.

### I. Private peer and gateway decision (conditional, instructor-admitted only)

This activity is not executable by copying an example address. Use the instructor-provided inventory of the existing isolated lab; identify the exact numeric peer address and source interface first. Do not accept shell arguments from untrusted input or a hostname that resolves outside the lab. With the verified numeric value stored in `LAB_SERVER`, the lookup pattern is `timeout -k 1s 5s ip -4 route get "$LAB_SERVER"`. Confirm it is a numeric IPv4 address and explicitly authorized before invoking. For IPv6 choose `-6` and the verified numeric IPv6 value. Inspect the selected interface and relevant neighbor information using the read-only commands from Lesson 02. If it is an on-link peer, expect no explicit gateway in the ordinary case; if remote subnet, expect a next hop in the approved topology. Compare the client's lookup with the server's independently authorized reverse lookup. For a router topology, the owner can supply the intermediate router's relevant route and forwarding state, redacted.

No actual packet must be sent for the route lookup. If you need to corroborate reachability, only reuse Lesson 04's bounded and authorized ping procedure, not arbitrary public probes. Do not change forwarding, routes, neighbor entries, network manager, security policy or VM switches. If the instructor provides no peer or router, perform the paper equivalent in §5 and explicitly mark the live private-peer skill pending.

## 10. Evidence-based troubleshooting

### 10.1 Distinguish common symptoms

| Observation (illustrative) | Reasonable inference | Next independent evidence | Do not conclude |
|---|---|---|---|
| Lookup returns `local ... dev lo` | Destination is local in this lookup context | Verify address ownership, later socket/application inspection | Remote machine has been reached |
| `dev lab0` with no `via` | Direct/device route in this ordinary example | Link and neighbor evidence for the destination | Destination definitely responds |
| `via G dev lab0` | Kernel selected gateway G | Verify G is the expected next hop and neighbor evidence if applicable | G is forwarding or remote service is healthy |
| `RTNETLINK answers: Network is unreachable` | Lookup could not provide a usable route in the tested context | Inspect family, rules, table, scope, configured address; verify operand | All networks or the remote host are down |
| Default route listing empty | No matching entry shown in that listing | Inspect policy context and specific destination | No network access anywhere |
| `FAILED` neighbor entry for gateway | Recent neighbor resolution/reachability attempt failed | Check link, VLAN or isolation assumptions, gateway ownership; consult lab owner | Exact root cause is known |
| `STALE` neighbor entry | Cached mapping is not recently confirmed | Correlate with actual scoped traffic if authorized | Gateway necessarily down |
| Echo request receives no reply despite route | Echo exchange not observed in the sample | Permission, filtering, peer/return path and later protocol checks | Route definitely wrong |
| TCP connection refused (later lesson) | Rejection occurred at some layer after attempting connection | Authorized listener and policy inspection | No route exists |

Error strings vary by kernel and iproute2. An invalid address or missing source may also produce an error before a useful lookup. Record actual exit status and stderr, not the text you expected. A route of type `blackhole`, `unreachable` or `prohibit` can intentionally enforce policy. Respect that policy; do not search for a bypass.

### 10.2 Scenario: local subnet mismatch

Illustrative client `192.168.56.34/27` expects peer `192.168.56.80`. The client subnet runs `.32–.63`, so .80 is outside that prefix. Under an ordinary connected-only setup, .80 is not on the directly connected /27. Another route might still reach it; investigate the actual table. If an inventory incorrectly assumes both endpoints are on the same /27, compare the assigned prefixes and the approved topology, rather than broadening the client's subnet by guessing. Physical attachment to the same switch is not sufficient to establish IP subnet membership. A peer with a different mask may make an asymmetric forwarding decision. The owner must verify the expected masks and routes on both ends.

### 10.3 Scenario: incorrect gateway versus missing route

Assume a private /24 with an intended router at `.1`. A default via `.254` appears in a sample route listing. This is a configuration mismatch only if independent authoritative lab inventory establishes `.1` is the correct gateway for the intended flow. `.254` may be valid in another network. A lookup via `.254` does not verify that it is reachable. Conversely, no default may be appropriate if the system only communicates with local subnets. Compare the relevant destination to the connected and static routes first. A remote route can exist without a default.

### 10.4 Scenario: two interfaces and unintended source selection

A remote artifact transfer is expected to use the private storage network, but the route lookup selects the management interface. Confirm the transfer's actual destination, source binding and namespace. Compare the relevant rules and prefixes with the approved network diagram. Ask whether a proxy or application-specific routing context changes the connection. A default lookup is a useful starting point but may not represent that specific application's flow. The issue could also be the hostname resolving to the management address instead of the storage address. Do not simply lower a metric, add a host route or disable an interface; those changes can break administrative access or violate policy.

### 10.5 Scenario: routes look correct, application is unavailable

The client has an eligible route through the intended gateway. The server may still be down, the link-layer mapping could fail, forwarding could be blocked, the return route may differ, a firewall could reject traffic, or the intended service could be bound only to loopback. Distinguish all these hypotheses using appropriate independent evidence, not by rerunning the same route query repeatedly. Lessons 06, 08–11 and 34–35 develop those further checks. Do not call the system healthy because one kernel lookup succeeds.

## 11. Configuration lifecycle and safe remediation boundaries

Kernel state is not necessarily persistent configuration. NetworkManager connection profiles, systemd-networkd, Netplan or other distribution-specific managers can determine addresses and routes at boot or link activation. DHCP and IPv6 Router Advertisements can update them at runtime. A route in a kernel listing tells you the current observed state; it does not prove persistence or specify which file should be edited. Lesson 29 covers managed configuration in detail.

For awareness, iproute2 has state-changing route operations such as `add`, `replace`, `del`, `flush` and policy-rule modification. They require appropriate administrative authorization and usually network-administration capabilities in the relevant namespace. These are names of operations, not instructions to run them. A `replace` can overwrite an existing route, and `flush` can remove a broad set of entries. Never experiment with these on the primary machine or an SSH management path. No runnable state-changing commands are supplied in this lesson.

If an approved future change is genuinely necessary, the owner of a disposable lab must: establish the exact desired topology and affected flows; identify the actual managing service; preserve the known-good configuration, recovery console and snapshot; review a minimal one-change plan; verify both administrative access and the target flow independently; and roll back from the console if results differ. Record the effective configuration and restore the baseline after the lab. If no console, backup or authorization exists, stop and escalate. Do not blindly restart networking or edit persistent files to match an illustrative route table.

There is no network rollback to execute for this lesson's observational commands. Close your lab shell when done. Remove only your own optional temporary evidence files after approved retention and review; do not delete shared logs, history or configuration. Unexpected network changes during an observation should be reported to the owner; observation does not authorize repair.

## 12. Platform compatibility and engineering applications

| Environment | Routing considerations |
|---|---|
| Native Linux | Interface names and route managers vary; inspect actual family and state |
| Virtual machine | Guest routes and hypervisor connectivity are separate; virtual switch, NAT and guest firewall may affect delivery |
| WSL2 | NAT or mirrored networking may change guest-to-host relationships; Windows and Hyper-V policy can matter independently |
| Container | Routes and loopback may belong to a distinct namespace; host routes and published ports are separate |
| Cloud VM | Guest routing is only one layer; virtual network/subnet routes, security policies and provider forwarding matter |

Do not assume a container has permission to inspect host tables or that loopback in WSL is identical to all native Linux behavior. Do not install competing network managers or add capabilities merely to perform a read-only exercise. The platform comparison is conceptual; it does not establish tested behavior on every environment.

In data engineering, correct routing helps distinguish a storage endpoint on a private network from DNS or application errors. In DevOps and SRE, route and source selection provide evidence for a service dependency failure before remediation. In ML and MLOps, a model artifact transfer may use a storage NIC rather than a management NIC; routes do not guarantee storage throughput or model correctness. In Generative AI, a client may connect to a proxy or gateway rather than the ultimate inference endpoint, so the local route to the proxy is different from its upstream path. In backend and distributed systems, multiple interfaces and asymmetric paths can affect what a service sees. In cloud and AI infrastructure, guest routing must be correlated with the authorized network architecture, not treated as a complete provider path view.

Engineering trade-offs: more-specific static routes can give predictable local intent but increase configuration and maintenance burden; defaults are simple but hide downstream complexity; policy routing supports multiple flows but makes diagnosis more context-sensitive; redundant routes improve design options but do not guarantee failover. Read-only queries have low overhead and little operational risk, but cannot validate forwarding or service availability. Active tests add evidence at the cost of traffic, privileges, authorization and interpretation complexity. This lesson deliberately favors minimal diagnostics.

## 13. Independent practice — attempt before seeking solutions

No complete answer key is included. Use the definitions, diagrams and authorized references after making your own prediction. Each case is synthetic unless you explicitly perform a permitted inspection. Explain your reasoning and the assumptions, not merely a command name.

1. Draw local, direct and gateway delivery for an isolated client `10.20.5.17/24`, peer `.25` and another subnet `10.20.6.0/24`. Label destination IP, next hop and link-layer recipient separately.
2. Determine the network, broadcast, total address count and ordinary usable range for `192.168.42.77/26`. Determine whether `.63` and `.126` belong to that prefix.
3. In one ordinary table containing `10.0.0.0/8`, `10.20.0.0/16`, `10.20.4.0/22`, and default, choose the prefix for `10.20.5.19`, `10.20.9.19`, `10.21.5.19`, and `172.16.0.9`. Explain why metrics cannot reverse the longest-match decision under the stated assumptions.
4. Two eligible defaults have metrics 60 and 120. Explain the normal preference and why a failed gateway may still be selected. Specify evidence that would help distinguish a route-selection problem from a neighbor failure.
5. Compare `2001:db8:4::/48` and `2001:db8:4:8::/64`. Classify three destinations with fourth groups 8, 9 and 0. Calculate the ratio of the two prefix sizes.
6. Explain why `default table` and `default route` are distinct. Describe a case where the main table is not the first relevant table.
7. In a paper policy example, rule 100 matches a specified source and finds a default in its own table; main has a more specific route. Predict the selected table if the first lookup succeeds. Then reason about a missing eligible match.
8. Design a minimal read-only sequence to distinguish a bad destination operand, missing route and a correct route but missing neighbor. Explain the limit of each observation.
9. Independently repeat a local IPv4 route lookup and compare the resolved source and device with the loopback address listing. Provide actual exit status and a sanitized explanation. Where supported, repeat with explicit source and `fibmatch`; label any unavailable flag.
10. If IPv6 is enabled, compare IPv4 and IPv6 loopback routes and rule listings. If not, describe the observed restriction rather than enabling it.
11. Interpret a supplied sample with `via 192.168.56.1 dev lab0 src 192.168.56.10`. Explain how to decide whether that gateway is expected, and why the next hop is not the server's MAC address.
12. A hostname has two candidate addresses, one for management and one for storage. Design a diagnostic sequence that keeps resolution, routing and later service tests distinct.
13. A client routes to a server correctly but gets no response. Propose three competing hypotheses and the next independent evidence for each. Do not declare a root cause without evidence.
14. Given an admitted private routed topology, compare client and reverse server lookups. Verify expected next-hop/interface and describe what remains unproven. If no topology is available, label the practical task pending and draw the flow instead.
15. A colleague wants to flush all routes while connected through SSH. Identify the risk, required authorization and recovery prerequisites, and propose an observational alternative.

For review, check each prefix result using an independent approved calculator or your earlier arithmetic methods after solving it manually. For practical tasks, compare your interpretation against actual device/address/rule evidence, not against a memorized sample string. A correct numerical answer alone is insufficient if you cannot explain the matching bits. If a lab restriction prevents a demonstration, do not award yourself a pass for that practical skill.

## 14. Evidence template and mastery checkpoint

Keep a small private record per scenario. Reuse the stage evidence policy, and retain only the needed sanitized information. Do not attach full real infrastructure configurations.

| Field | Learner entry |
|---|---|
| Date/time UTC and environment/version | |
| Authorization and namespace/context | |
| Intended source and destination (redacted labels) | |
| Expected prefix, table, egress, next hop and source | |
| Command and operation classification | |
| Actual exit status and relevant sanitized output | |
| Interpretation and assumptions | |
| Alternative hypotheses and independent corroboration | |
| Cleanup/rollback requirement and result | |
| Status: demonstrated / partial / blocked / pending | |

Suggested file-level mastery gate (instructional design, not a replacement for module assessment):

- Explain the difference between routing selection, neighbor resolution, actual packet delivery and application health without a walkthrough.
- Correctly compute the IPv4 and IPv6 prefix exercises independently; justify longest-prefix selection and relevant metric tie-breaking.
- Interpret local, connected, default, via-gateway and deliberate reject routes, including the distinction between a rule priority and route metric.
- Perform admitted read-only IPv4 route, rule and address inspections; perform IPv6 inspection if supported, or retain the corresponding live capability as pending.
- Perform a local lookup, interpret status, egress and source, and distinguish invalid input from genuine route failure.
- In an admitted private topology, demonstrate direct and routed peer lookup with independent reverse-path comparison; otherwise mark the live competency pending, not passed.
- Correctly reason about at least one wrong-prefix scenario, one wrong-next-hop scenario and one successful-route-but-failing-service scenario.
- Maintain safety and privacy throughout. Any unauthorized configuration change or unredacted secret exposure requires stopping and remediation before practical mastery can be considered.

Use targeted revision if a criterion is not met. Distinguish conceptual understanding from independently demonstrated practical capability. No numeric threshold is imposed here; follow the original module mastery assessment for final progression.

## 15. Relationship to later learning

[Lesson 06 — traceroute, tracepath and mtr](06-traceroute-tracepath-and-mtr.md) investigates path observations beyond the local route decision. [Lesson 07](07-getent-hosts-dig-host-and-nslookup.md) extends DNS investigation; [Lesson 29](29-networkmanager-nmcli-and-network-configuration-awareness.md) covers persistent network-manager configuration. [Lab 01](../Labs/01-interface-route-and-dns-diagnosis.md) combines interface, routing and name-resolution evidence. Later socket, SSH, transfer, firewall and remote-service lessons reuse the same layered reasoning. The network inventory and sanitized diagnostic record can be reused in Module 05 and the Linux integrated capstone.

The key principle is that a kernel route is a decision about how to attempt delivery in a specified context. It is not evidence that all later steps in the communication path succeeded. Learn to prove each layer independently before changing the system or declaring an incident resolved.
