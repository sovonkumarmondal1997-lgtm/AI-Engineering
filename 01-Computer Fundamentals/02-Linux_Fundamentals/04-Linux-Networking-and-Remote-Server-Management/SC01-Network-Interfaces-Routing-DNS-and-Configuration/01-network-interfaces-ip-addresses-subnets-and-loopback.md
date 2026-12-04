# Linux Network Interfaces, IP Addresses, Subnets and Loopback

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 01 — First scheduled theoretical lesson

## 1. Purpose and learning plan

A Linux server cannot communicate with a remote dataset repository, another application or a model-serving endpoint merely because it has a network adapter. Its operating system needs a usable interface, suitable addressing, an appropriate route and a reachable destination. Later lessons examine each dependency independently.

Here you will build the mental model needed to interpret these dependencies, calculate subnets, identify the interfaces Linux can see and distinguish local communication from communication over a network.

**Learning outcomes.** By the end, you should independently be able to:

- Distinguish physical adapters, kernel network interfaces and virtual interfaces.
- Interpret interface names, administrative/operational state, MAC addresses and IPv4/IPv6 addresses.
- Classify private, globally reachable (subject to routing and policy), link-local, loopback and documentation addresses.
- Calculate IPv4 network addresses, broadcast addresses, conventional usable ranges and membership from CIDR notation, including /31 and /32 exceptions.
- Explain IPv6 notation, prefixes, link-local scope and differences from IPv4.
- Explain static configuration, dynamic assignment and foundational DHCP behavior.
- Inspect interfaces and loopback safely, predict observations and distinguish evidence from hypotheses.
- Relate addressing and isolation to virtual machines, WSL, containers, remote engineering workstations and AI services.

### 1.1 Prerequisite checkpoint

Revisit the following original curriculum topics if needed.

| Upstream reference | Knowledge to bring forward | Self-check |
|---|---|---|
| Stage 0 `02-Number-Systems-and-Digital-Data-Representation/` | Binary, decimal, bits and bytes | Convert decimal 34 and 224 to eight-bit binary. |
| Stage 0 `01-Computer-Systems-and-Digital-Literacy/` | Hardware, operating systems, client/server | Distinguish a NIC from an application. |
| Stage 0 `13-Computer-Networks-and-Internet-Fundamentals/` | Frames, IP packets, local networks and routers | Sketch a client, switch, router and server. |
| Stage 0 `14-Computer-Security-Privacy-and-Reliability/` | Authentication, authorization and exposure | Explain why owning a machine does not authorize testing another machine. |
| Stage 0 `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest isolation | Distinguish a guest interface from a host adapter. |
| `00-Stage-1-Overview/` | Safe execution, lab admission, evidence | Identify an authorized environment and record tool versions. |
| `01-Linux-Fundamentals-and-Command-Line/` | Terminal commands, arguments, exit status | Run a read-only command and capture its exit status. |
| `02-Linux-Filesystem-and-System-Administration/` | Processes, permissions and namespaces | Explain why an unprivileged user should not change network settings. |
| `03-Linux-Text-and-Data-Processing/` | Structured interpretation, redaction, evidence | Separate observed values from assumptions in a small report. |

Remediation: if binary conversion is difficult, write the weights 128, 64, 32, 16, 8, 4, 2, 1 and practice representing small values. If host/guest distinctions are unclear, draw two OS boundaries before attempting Linux inspection. Reading prior files is not evidence of mastery.

### 1.2 Study sequence

1. Understand the interface and packet-flow diagrams.
2. Decode addresses and classify scope.
3. Calculate IPv4 subnets by hand; check your results using a second method.
4. Learn IPv6 representation and dynamic configuration.
5. Inspect an authorized Linux environment without changing it.
6. Complete independent tasks, negative cases and the mastery checklist.

A suggested allocation is 2–3 active hours, with additional practice if binary arithmetic is new. This is a learning estimate, not a deadline.

## 2. Network interfaces: the operating system's communication points

A **network adapter** or NIC is a device that can exchange network traffic. A **network interface** is the operating system's logical networking object through which traffic can be sent or received. A physical NIC commonly has an associated Linux interface; software can also create interfaces without dedicated hardware.

Think of an interface as a door through which the kernel can deliver traffic. The door can be connected to an Ethernet cable, a wireless network, a virtual switch or a purely local software path. It is not itself an IP address, application or service.

| Interface kind | Typical names (examples, not guarantees) | What it connects to |
|---|---|---|
| Physical Ethernet | `eth0`, `enp3s0`, `eno1`, `ens33` | Ethernet network; a guest can also present an Ethernet-like virtual adapter. |
| Wireless | `wlan0`, `wlp2s0` | Wi-Fi link after appropriate association and security setup. |
| Virtual Ethernet pair | `veth...` | Another virtual interface, often connecting network namespaces. |
| Software bridge | `br0`, `docker0` | Virtual or physical interfaces at the link layer, if configured. |
| Loopback | `lo` | The same network stack, without requiring a physical link. |
| Tunnel | `tun0`, `wg0` | A configured logical tunnel, depending on software and policy. |

Interface names are labels within the current network namespace. Older systems commonly use names such as `eth0`; systemd/udev naming schemes often derive names from location, slot or onboard information (`enp3s0`, for example, resembles Ethernet on a PCI path). Names can be customized, and virtual devices can imitate physical-device names. Do not decide the device type, physical location or reachability from a name alone.

### 2.1 Where the interface fits

Illustrative topology (not deployment instructions):

```text
 Linux client                 Local network                 Remote network
 +-------------------+                                     +-------------------+
 | App / socket      |                                     | Server application|
 |       |           |                                     |        ^          |
 | Kernel IP stack   |                                     | Kernel IP stack   |
 |    |        |     |                                     |        ^          |
 |    lo     enp3s0  |-- Ethernet --[switch]--[router]------| Ethernet interface|
 |    ^              |                                     +-------------------+
 |    +-- local path |
 +-------------------+
```

For a typical IP packet sent by an application:

1. The application asks the OS to communicate with an IP destination (often after resolving a name).
2. The kernel determines the appropriate route, source address and outgoing interface.
3. If Ethernet is used for an on-link destination or next hop, the sender needs the corresponding link-layer address. ARP for IPv4 or Neighbor Discovery for IPv6 may supply it.
4. The packet is carried over the selected link; a router may forward it toward another network.
5. The destination kernel processes the packet and, where appropriate, passes data to a listening application.

A local destination may instead be delivered internally. The real path also depends on routing policy, namespace, firewall, protocol and application behavior. Later lessons teach these mechanisms in depth.

### 2.2 Interface state is not application health

Two concepts are important:

- **Administrative state:** whether the interface has been enabled by software; `UP` in interface flags is a useful indicator.
- **Operational state:** the kernel's assessment of link operation, potentially informed by carrier, driver and other link conditions. `LOWER_UP` commonly means the driver reports the lower layer up. `UNKNOWN` can be normal for certain interfaces, including loopback.

An enabled Ethernet interface may have no cable; an associated Wi-Fi interface may have no usable IP address. A usable IP address may exist on an interface with no useful route. Even a working route does not guarantee an application responds. Detailed flags, MTU and counters belong in the next lesson.

## 3. MAC address, IP address and hostname

These identify different things.

| Identifier | Example (illustrative) | Purpose |
|---|---|---|
| Interface name | `enp3s0` | Local OS label for a networking object. |
| MAC address | `02:00:00:00:00:0a` | Example 48-bit locally administered Ethernet address used for link-layer delivery. |
| IPv4 address | `192.168.56.34` | 32-bit address used in IP networking. |
| IPv6 address | `2001:db8:12:34::a` | 128-bit address shown in hexadecimal; example is documentation-only. |
| Hostname | `lab-client` | Human-readable name associated with a host; resolution is a separate mechanism. |

A MAC address commonly consists of six hexadecimal octets. It need not be permanently tied to hardware: software, VMs and privacy mechanisms can assign or change it. Some interface/link types have no Ethernet MAC address. A MAC address is neither proof of a trusted device nor a globally routed IP address.

An IP address is associated with a network interface or logical network endpoint; a device may have several interfaces and addresses, and one interface may have several IPv4 and IPv6 addresses. Addresses can change, and the same private addresses can appear in independent networks.

On Ethernet, the destination MAC generally identifies the next link-layer receiver, not necessarily the final IP destination. For example, when sending to a remote network through a gateway, the IP destination is the remote host, while the outgoing Ethernet frame is addressed to the next-hop router. The router may create a new frame on the next link. IP addresses ordinarily remain end-to-end unless a mechanism such as NAT changes them.

## 4. IPv4 fundamentals

IPv4 addresses contain 32 bits, displayed as four decimal octets. Each octet has eight bits and ranges from 0 through 255.

```text
Decimal:     192       .168       .56        .34
Binary:      11000000  .10101000  .00111000  .00100010
Bit weights: 128 64 32 16 8 4 2 1   (for each octet)
```

For 34, set the 32 and 2 bits: `00100010`. For 192, set 128 and 64: `11000000`. There are 2^32 possible IPv4 bit patterns, but not all are usable globally or assignable as ordinary host addresses.

### 4.1 Address categories and scope

| IPv4 prefix/address | Meaning |
|---|---|
| `10.0.0.0/8` | Private use: 10.0.0.0–10.255.255.255. |
| `172.16.0.0/12` | Private use: 172.16.0.0–172.31.255.255. Not every 172.x address is private. |
| `192.168.0.0/16` | Private use: 192.168.0.0–192.168.255.255. |
| `127.0.0.0/8` | Loopback block; `127.0.0.1` is the familiar local address. |
| `169.254.0.0/16` | Link-local block; intended for communication on a local link, not forwarding through routers. Automatic IPv4 link-local allocation uses a subset of this block. |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentation examples, not real deployment addresses. |
| `100.64.0.0/10` | Shared address space, commonly used in carrier-grade NAT; not one of the three RFC 1918 blocks. |
| `0.0.0.0` | Context-dependent unspecified address; in a server bind operation it commonly means all local IPv4 interfaces. It is not the normal address of a remote host. |

A public/global unicast address can be intended for global routing, but actual reachability depends on routing, ownership, firewall rules and service exposure. An address outside the three private ranges is not automatically public: there are many other special-purpose ranges. A private IP does not provide encryption, authentication or guaranteed isolation. NAT may allow private-addressed machines to communicate outward; a VPN or proxy may also provide access across private networks.

The labels in Linux `ip addr` output (`scope host`, `scope link`, `scope global`) describe Linux address scope, not public Internet availability. For instance, a private IPv4 address often appears as `scope global`.

## 5. Subnet masks and CIDR

A network prefix specifies how many leading bits identify an address block. The remaining bits vary within the block. An address and prefix together describe its position within a network.

**CIDR** (Classless Inter-Domain Routing) notation writes an address followed by `/p`, where p is the prefix length. For IPv4, p ranges from 0 through 32. `/24` means the first 24 bits are fixed for the block. It does not mean there are 24 machines.

A conventional contiguous IPv4 subnet mask has p leading ones followed by 32−p zeros.

```text
192.168.10.77/24

IP:      11000000.10101000.00001010.01001101
Mask:    11111111.11111111.11111111.00000000
         |-------- prefix (24) --------| host (8)
Network: 11000000.10101000.00001010.00000000
         192.168.10.0
```

The network address equals the IP address bitwise AND the mask. For an ordinary IPv4 subnet, its directed broadcast address is the network address with all remaining bits set to one. The entire address range includes both endpoints. Ordinary broadcast subnet host assignments exclude those two addresses.

### 5.1 Formula and exceptions

Let `p` be an IPv4 prefix length.

- Remaining address bits = `32 − p`.
- Total address patterns = `2^(32 − p)`.
- For conventional IPv4 broadcast subnets, the familiar arithmetic subtracts the network and broadcast endpoints: `2^(32 − p) − 2`. This is a theoretical endpoint count, not a promise that every other address is available. In particular a /0 route describes all IPv4 destinations, not an ordinary assignable LAN; special-purpose space and platform reservations also matter.
- `/31`: on supported point-to-point links the two addresses can both identify endpoints; the ordinary network/broadcast exclusion rule is not used.
- `/32`: exactly one address, commonly a host route or single-address configuration.

| Prefix | Decimal mask | Address patterns | Conventional usable count (where applicable) |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 4,096 | 4,094 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 on supported point-to-point links |
| /32 | 255.255.255.255 | 1 | One specific address; not a conventional broadcast subnet |

A cloud subnet provider can reserve additional addresses. Do not confuse mathematical capacity with available cloud addresses. A prefix also does not establish a broadcast domain or security policy by itself.

### 5.2 Worked example A — `/24`

Given `192.168.10.77/24`:

1. Host portion: 32−24 = 8 bits.
2. Mask: 255.255.255.0.
3. Network address: 192.168.10.0 (last octet zero).
4. Last address / broadcast: 192.168.10.255.
5. Total: 2^8 = 256; conventional usable: 254.
6. Usable range: 192.168.10.1–192.168.10.254.

`192.168.10.88` belongs to this block; `192.168.11.1` does not.

### 5.3 Worked example B — the roadmap's `/27`

Given `192.168.56.34/27`:

1. Host bits = 32−27 = 5.
2. Total = 2^5 = 32; conventional usable count = 30.
3. The first three octets have 24 prefix bits. Three more prefix bits belong to the fourth octet: `11100000` = 224. Mask = 255.255.255.224.
4. Apply bitwise AND to the last octet:

```text
34 (address)   00100010
224 (mask)     11100000
AND            00100000 = 32 (network)
Host mask      00011111 = 31
Broadcast      00111111 = 63
```

5. Alternative block method: 256−224 = 32. Blocks are 0–31, 32–63, 64–95, 96–127, and so on. 34 is in the 32–63 block.
6. Network: `192.168.56.32/27`; broadcast: `192.168.56.63`; conventional usable range: `192.168.56.33`–`192.168.56.62`.

```text
 .0                 .31 .32                 .63 .64                 .95
 |---- block 0 -----|   |---- block 1 ------|   |---- block 2 ------|
                        N  .33  .34 ... .62  B
                        N = network; B = broadcast
                              ^ given IP
```

`192.168.56.50` belongs to the same /27; `192.168.56.80` belongs to `192.168.56.64/27`. `192.168.56.63` belongs to the first block but is not a conventional unicast host address there. Membership and host assignability are distinct questions.

### 5.4 Worked example C — a prefix crossing octets

Given `172.16.18.200/20`:

- 20 bits = 16 full bits + 4 bits of octet three.
- Mask = `255.255.240.0`; changing octet block size = 256−240 = 16.
- Third octet 18 falls in the block 16–31.
- Network = `172.16.16.0/20`; broadcast = `172.16.31.255`.
- Conventional usable = `172.16.16.1`–`172.16.31.254`.
- Remaining bits = 12; 2^12 = 4,096 patterns; conventional usable = 4,094.

Notice that the last octet alone cannot identify the network for every prefix length.

### 5.5 Worked example D — selecting a block for an engineering lab

An illustrative lab network needs 40 ordinary unicast addresses. Ignoring additional platform reservations, /27 has only 30 usable addresses, but /26 has 62. If a chosen block contains `10.20.30.129/26`, its range is `10.20.30.128`–`10.20.30.191`, with conventional usable `.129`–`.190`.

This is arithmetic, not an approved IP allocation. Real subnet allocation also needs non-overlap, future growth, routing, organizational address policy and provider reservations.

### 5.6 Exceptions and verification strategy

`192.0.2.10/31` spans `.10` and `.11`, both possible endpoints for a supported point-to-point link. `192.0.2.10/32` represents only `.10`. These documentation addresses are not lab assignments.

To independently check an ordinary IPv4 calculation:

1. Convert the prefix to a contiguous mask.
2. Find the network using AND or block size.
3. Verify the given IP falls between the network and final address.
4. Check total size against the power-of-two formula.
5. Verify the broadcast endpoint and first/last conventional usable values.
6. Compare the result with a trusted offline subnet calculator if one is already available. No installation or Internet service is required. Do the arithmetic first.

## 6. IPv6 addressing fundamentals

IPv6 addresses are 128 bits, normally written as eight groups of four hexadecimal digits, each group representing 16 bits.

```text
Expanded:   2001:0db8:0012:0034:0000:0000:0000:000a
Shortened:  2001:db8:12:34::a
Prefix:     2001:db8:12:34::/64
```

Leading zeros may be omitted inside each group. One contiguous run of zero groups can be compressed using `::` once. Using it twice would make the reconstruction ambiguous. The address above belongs to the documentation prefix `2001:db8::/32`.

In the /64 example, the first 64 bits identify the prefix and the remaining 64 bits vary. The block contains `2^64 = 18,446,744,073,709,551,616` address patterns. That is not a practical host capacity guarantee: allocation rules, protocol-reserved identifiers, implementation and network policy matter. /64 is common for many IPv6 LANs; other prefix lengths exist for other uses.

| IPv6 form | Meaning |
|---|---|
| `::1/128` | Loopback address; exactly one address. |
| `::` | Unspecified address; in bind context may indicate IPv6 wildcard listening. Dual-stack behavior is implementation/configuration dependent. |
| `fe80::/10` | Link-local unicast block; scope is the local link. |
| `fc00::/7` | Unique Local Address block; locally generated prefixes use `fd00::/8`. Not normally routed on the public Internet. |
| `2000::/3` | Currently allocated broad global-unicast address space; contains exceptions, including documentation prefixes. |
| `ff00::/8` | Multicast. |

Unlike IPv4, IPv6 has **no broadcast addresses**; multicast and other mechanisms fulfill relevant communication functions. Do not subtract two from an IPv6 prefix to compute a universal host count.

Example link-local endpoint notation `fe80::1234%enp3s0` includes a zone identifier selecting the link/interface in a local context. It is not an extra part of the 128 address bits. The exact syntax supported by applications varies.

IPv4 and IPv6 can coexist on the same interface (dual stack). An application may succeed over one address family and fail over another. This is why inventory should record both. IPv6 is not inherently encrypted; neither address family implies authorization or application security.

## 7. Static and dynamic address assignment

A **static address** is deliberately configured by an administrator or management system. A **dynamic address** is acquired through an automatic mechanism. A reserved DHCP lease can repeatedly give a device the same address without manual static configuration inside the device.

Typical initial IPv4 DHCP allocation:

```text
 Client                     DHCP server (or via authorized relay)
   |------ DHCPDISCOVER ------->|
   |<----- DHCPOFFER -----------|
   |------ DHCPREQUEST -------->|
   |<----- DHCPACK -------------|
   |   Client configures lease  |
```

The server can supply a leased IP address and options such as subnet mask, router and DNS settings. Actual messages, broadcast/unicast use and renewal behavior vary by state and topology. A lease may expire or be renewed. DHCP is not authentication of the network or proof that a service is reachable. If DHCP fails, some systems may configure an IPv4 link-local address, retain valid existing information, or have no suitable address; behavior is environment dependent.

IPv6 can use Router Advertisements and Stateless Address Autoconfiguration (SLAAC), DHCPv6, manual configuration, or a combination. Link-local addresses are fundamental to IPv6 operation. In ordinary IPv6 autoconfiguration, router information comes from Router Advertisements rather than assuming DHCPv6 provides a default gateway.

| Approach | Benefit | Trade-off |
|---|---|---|
| Static | Predictable address under managed configuration | Manual errors, duplicate addresses, configuration drift |
| DHCP | Central allocation, leases and shared options | Depends on infrastructure and correct lease management |
| DHCP reservation | Stable address while centrally managed | Depends on correct identifier and server policy |
| IPv6 SLAAC | Automatic configuration using router information | Address lifetimes, privacy addresses and policy need consideration |

Do not request or release a lease, change an IP address, disable IPv6, edit network files or restart a network service in this lesson. Persistent configuration and safe change/rollback planning are taught in lesson 29. Linux kernel runtime state and persistent manager profiles are not necessarily identical.

## 8. Loopback: networking without a physical network

Linux normally provides the loopback interface `lo` in a network namespace. It enables processes using that stack to communicate locally using IP. `127.0.0.1` is the common IPv4 loopback address; the IPv4 loopback block is /8. `::1` is IPv6 loopback.

```text
 Within one network namespace
 +------------------------------------------------+
 | Client process -> kernel -> lo -> server process|
 | destination 127.0.0.1 or ::1                    |
 +------------------------------------------------+
          No external Ethernet or Wi-Fi required
```

An ordinary loopback flow does not require a physical NIC, external switch or router. A local application may still fail because no service is listening, the protocol differs, the local policy denies access, or the process is unhealthy. `localhost` is a name, often mapped to loopback addresses; use numerical addresses to isolate naming from addressing in this lesson. Name resolution is studied in lesson 03.

### 8.1 Local versus wildcard binding

For a hypothetical server:

| Bind address | Interpretation |
|---|---|
| `127.0.0.1` | IPv4 loopback only in that network namespace. |
| `::1` | IPv6 loopback only in that network namespace. |
| `192.168.56.34` | Specific local interface address, if actually assigned and valid. |
| `0.0.0.0` | All local IPv4 addresses for a wildcard server bind. |
| `::` | IPv6 wildcard; IPv4 acceptance depends on socket settings and platform. |

Binding to a wildcard is not proof of public reachability, but generally increases potential exposure. Loopback binding is not a substitute for application authentication: other local processes, forwarding or explicit proxies may still access the service. This table is conceptual; do not start a listener here. Socket inspection and controlled testing belong to SC02.

## 9. Interfaces, prefixes and routing together

Two machines share an IP prefix only if their addresses match the specified leading bits. On a conventional shared Ethernet segment with compatible masks and ordinary routing, an on-link peer may be reached directly; a destination outside the connected network normally requires a route to another link, often through a gateway.

Illustrative isolated topology:

```text
 Client (192.168.56.34/27)     Switch      Server (192.168.56.50/27)
           NIC A ----------------+---------------- NIC B
                                 |
                         Router .33/27
                                 |
                         Other subnet
```

For the client, `.50` is inside `192.168.56.32/27`; `.80` is outside it. Assuming a conventional configuration and an available router, `.80` would need a suitable route, possibly using `.33` as next hop. A default gateway is not inherently required for local-only communication. Real Linux routing includes policy rules, more-specific routes, source address selection and other considerations. Same-subnet arithmetic alone does not prove physical adjacency, neighbor resolution, firewall permission or packet delivery.

A helpful diagnostic hierarchy:

```text
Interface exists?
   -> interface administratively enabled / link operational?
      -> suitable address and prefix?
         -> suitable route and next hop?
            -> transport endpoint reachable?
               -> application returns correct result?
```

Each answer needs its own evidence. For name-based requests, name resolution is another dependency. Lesson 02 expands the inventory; lesson 05 teaches route lookup; later lessons test ports and applications.

## 10. Native Linux, virtual machines, WSL and containers

| Environment | What Linux may see | Important limit |
|---|---|---|
| Native Linux | Physical NICs, Wi-Fi, software interfaces | Drivers, permissions and network configuration affect visibility. |
| VM | Guest virtual NICs plus guest loopback | Host hardware and guest interface are distinct; NAT, host-only and internal virtual switches have different connectivity. |
| WSL | Linux interfaces determined by WSL version and networking mode | WSL2 commonly uses NAT or mirrored networking; Windows interoperability and localhost forwarding can alter access. Inspect rather than assume. |
| Container | Interface(s) and loopback visible in its network namespace | Often not the host network stack. Host-network sharing or special configurations change the boundary. |
| Cloud VM | Virtual NICs, assigned private addresses and possibly provider-managed public mappings | A public mapping may not appear as a guest interface address; external network policy also controls access. |

A network namespace is a Linux isolation mechanism for resources such as interfaces, routes and sockets. Two separate namespaces can each have `lo` and a service on the same port without sharing the same local address space. A host and its ordinary container generally do not share loopback; host networking is an exception. A VM typically has its own kernel and networking resources. WSL integration is not identical to a standalone VM. Namespace isolation is not complete security isolation.

```text
 Host network stack                    Separate container namespace
 +-----------------------+             +---------------------------+
 | lo: 127.0.0.1         |             | lo: 127.0.0.1             |
 | host NIC / virtual end|---veth------| container virtual interface|
 +-----------------------+             +---------------------------+
   Host loopback and container loopback are separate in this example.
```

This is an illustrative veth arrangement, not a universal container topology. Bridges, NAT, port publishing and namespace administration are deferred to lesson 33 and the DevOps curriculum.

## 11. Guided hands-on exercise — read-only Linux network inventory

### 11.1 Admission and setup

- Use your own authorized Linux environment: native Linux, an existing VM, WSL or an approved container.
- Ordinary user access is sufficient for typical inventory. No `sudo`, network probing, packet capture, remote login, software installation or state changes are required.
- A terminal and `ip` from iproute2 are sufficient. If missing, consult the stage installation policy and instructor; use the illustrative output below for conceptual practice, but mark practical inspection pending. Do not install on a shared host without authorization.
- Use a private working area; record only relevant fields, not real MAC addresses, public IPs, infrastructure names or other identifying details in shared evidence.
- Stop on access-denied, missing-tool or unexpected environment errors. Do not increase privileges or modify interfaces to force the expected result.

These steps inspect kernel state and do not generate active network probes. There is no paid resource requirement, GPU requirement or public network target. No backup is needed for read-only commands; do not change any configuration.

### 11.2 Confirm tool and environment

```bash
command -v ip
ip -V
uname -sr
```

`command -v ip` checks command availability, `ip -V` reports the installed utility version and `uname -sr` reports kernel name/release. Record them privately along with environment type. If unavailable, stop the live task and use the fallback. The local manual `man ip` and `man ip-address` are functional documentation for installed behavior, if present.

### 11.3 Inspect loopback first

Predict whether you will find IPv4 loopback, IPv6 loopback, both or neither in the current namespace. Then run:

```bash
ip -br addr show dev lo
rc=$?
printf 'exit_status=%s\n' "$rc"
```

Syntax: `ip [options] object command [filters]`. `-br` selects brief output, `addr` is shorthand for `address`, `show` queries state, `dev lo` filters the named interface. No state is modified. The ip utility documents exit status 0 on success, 1 for syntax errors and 2 for errors reported by the kernel; in practice, a missing-device lookup may also return 1, so inspect stderr rather than relying on the code alone. Record the actual code immediately and inspect stderr. A successful inventory does not establish connectivity.

**Illustrative output** (not your measured environment):

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
exit_status=0
```

Interpretation: `lo` is the interface, `UNKNOWN` is its reported operational state, and the next fields are addresses plus prefixes. UNKNOWN does not automatically mean failure. Missing `::1` may reflect IPv6 configuration. Do not enable IPv6 or add addresses merely to reproduce the example.

### 11.4 Inspect IPv4 and IPv6 separately

```bash
ip -4 addr show dev lo
ip -6 addr show dev lo
ip -br link show dev lo
```

`-4` and `-6` select address families; `link` reports link-layer/interface information rather than protocol addressing.

**Illustrative selected fields:**

```text
1: lo: <LOOPBACK,UP,LOWER_UP> ... state UNKNOWN ...
    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host
```

The example combines selected fields from the separate address commands; they need not appear in precisely this arrangement. `inet` denotes IPv4, `inet6` IPv6, and `scope host` identifies host-scoped addresses. The interface index is local to the namespace. `UP` in the flags is distinct from the operational state displayed. The `lo` link-layer address may appear as all zeros; this does not indicate a missing physical adapter.

### 11.5 Examine other interfaces only if permitted

In your private authorized environment:

```bash
ip -br link show
ip -br addr show
```

If only loopback inventory is authorized, omit these broader listings and use the fixture below. Do not share their unredacted outputs.

**Synthetic example only:**

```text
lo     UNKNOWN  127.0.0.1/8 ::1/128
lab0   UP       192.168.56.34/27 fe80::1234/64
```

For each visible, permitted interface, record its type only if evidence supports it; an `eth0` name alone is insufficient. Classify the addresses and prefixes, and calculate the IPv4 network if appropriate. If no non-loopback interface is visible, that may be a valid environment constraint, not a fault. The selected output does not establish a gateway or working Internet access.

### 11.6 Read-only local routing check

Predict what Linux would do for its own loopback destinations.

```bash
ip route get 127.0.0.1
ip -6 route get ::1
```

These commands query kernel routing decisions for the specified numerical local addresses; they do not send a test packet. With conventional loopback configuration, an illustrative result contains `local 127.0.0.1 dev lo src 127.0.0.1`; the IPv6 lookup may contain `local ::1 dev lo`. Other fields and availability vary. Record only the relevant fields. If IPv6 is disabled or the lookup fails, record that result rather than inventing a successful route. Full routing semantics are deferred to lesson 05.

### 11.7 Independent cross-check and negative case

Repeat the loopback address inventory in a different format:

```bash
ip -o addr show dev lo
```

`-o` requests one-line output per record. Compare address/prefix values against the brief and family-specific outputs, not formatting. For the negative case, first ensure a proposed test interface name is absent from your authorized inventory. Only then query that nonexistent name, replacing the example if it actually exists:

```bash
ip -br addr show dev nonexistent0
rc=$?
printf 'exit_status=%s\n' "$rc"
```

Expect a nonzero status and diagnostic message when the device is absent. This means the named interface was not found in the current view, not that networking as a whole is down. Do not create the missing interface. No listener, test credential or traffic was created, so cleanup consists only of closing the terminal if desired and keeping/deleting your private notes according to the stage policy.

### 11.8 Evidence template

Use this small table in private learning notes; keep genuine observations separate from theoretical or supplied examples.

| Field | Learner entry |
|---|---|
| UTC timestamp, approved environment and scope | |
| OS/kernel and iproute2 version | |
| Prediction before each command | |
| Exact command, exit status and sanitized observation | |
| IPv4/IPv6 address and scope | |
| Independent verification result | |
| Calculation method and answer | |
| Interpretation and uncertainty | |
| Any blocked checks and reason | |
| Cleanup/status (no network mutation expected) | |

A result from this lesson's author or a supplied example does not demonstrate your own practical competence.

## 12. Common misconceptions and diagnostic reasoning

| Observation or misconception | Correct reasoning | Next safe action |
|---|---|---|
| A NIC exists, therefore network works. | Device existence is only one prerequisite. | Inspect link and address state. |
| `UP` proves usable connectivity. | Administrative and operational states differ; routing and service health are separate. | Inspect assigned addresses and routes. |
| `lo UNKNOWN` means broken. | Loopback often reports UNKNOWN normally. | Inspect its flags and addresses; do not change it. |
| All 172.x addresses are private. | Only 172.16/12 is the RFC 1918 block within 172/8. | Apply the range or mask. |
| A private address is secure. | Address scope is not authentication or filtering. | Identify actual access controls later. |
| /27 has 27 hosts. | It fixes 27 bits and leaves five bits. | Calculate 2^5 and applicable exclusions. |
| Every subnet has two unusable addresses. | /31 point-to-point, /32 and IPv6 differ. | Determine family and network type. |
| Same IP prefix proves a working direct link. | Topology, routes, neighbor resolution and policy matter. | Inspect appropriate evidence later. |
| A container-local service must be reachable from the host. | Separate namespaces have separate loopback. | Identify namespace and approved service binding. |
| `localhost` always means only IPv4. | It may resolve to IPv4 and/or IPv6. | Inspect resolver behavior in lesson 03. |
| Missing address must be repaired immediately. | It may be intentional, a constrained environment or a configuration failure. | Record and establish context before changing anything. |

## 13. Engineering applications and trade-offs

| Discipline | Why this lesson matters |
|---|---|
| Software/backend engineering | Understand why an application bound to loopback is inaccessible to another machine. |
| Data engineering | Identify whether source and destination addresses are local or remote before planning artifact transfer. |
| DevOps and SRE | Distinguish interface, address, route and service failures before remediation. |
| Cloud and platform engineering | Interpret guest private addresses, provider-managed mapping and virtual NIC boundaries. |
| ML, MLOps and AI infrastructure | Understand why a training workstation or inference process may have different network visibility from its host. |
| GenAI and agentic applications | Establish the connectivity layer before diagnosing provider APIs or tool calls; do not infer request correctness from addressing. |
| Solution engineering | Document local/remote boundaries and communicate network assumptions to operators. |

Example: a synthetic inference service runs inside a private VM. A learner wants to access it from a laptop. Before choosing SSH tunneling or a service exposure method, they must identify which machine owns the service, its namespace, its bind address, the VM's interface and prefix, and permitted network routes. Later modules teach secure access, authentication, firewall and service checks. Do not expose a real inference service or require a GPU at this stage.

Engineering decisions balance predictability versus flexibility (static vs dynamic assignment), address consumption versus growth (subnet size), portability versus environment-specific features (native Linux vs WSL), and ease of access versus exposure (loopback vs broader binding). The correct choice depends on requirements and authorized architecture, not a universal rule.

## 14. Independent practice

Do not consult worked solutions during the initial attempt. Use a second independent calculation or trusted offline reference only after recording your prediction. These exercises have no supplied complete solutions.

### A. Address and subnet calculation

For each of the following, determine the mask, network, last address/broadcast where applicable, total address patterns and conventional usable range where applicable. Show binary AND or block-size reasoning.

1. `192.168.20.141/25`
2. `10.9.8.78/26`
3. `192.168.5.199/28`
4. `172.20.47.18/20`
5. `10.12.34.56/30`

Then explain `/31` and `/32` using `198.51.100.40` as a documentation-only example. Expand `2001:db8:ab:1::f`, identify its /64 prefix and compute its block size. Do not assign any of these addresses to your system.

### B. Classification and reasoning

Classify `172.15.1.1`, `172.31.5.4`, `127.4.3.2`, `169.254.12.7`, `100.70.1.2`, `203.0.113.8`, `::1`, `fe80::ab`, `fd12:3456:789a::1` and `2001:db8::8`. For an address outside common private ranges, explain why you still cannot assert public reachability.

For a new isolated topology containing two Linux machines, choose two conventional usable addresses in the same /27 on paper. Choose a third outside that prefix, draw a router and explain when it is needed. Label every address as illustrative and state what additional evidence would establish the actual path.

### C. Practical inspection and negative evidence

On your approved environment, independently repeat the guided inventory without copying the steps. Select a permissible non-loopback interface if present; otherwise document the limitation. Capture the actual status of a missing-interface lookup. Explain one reason an interface can be UP without application connectivity, and distinguish `scope global` from actual Internet reachability.

### D. Engineering defense

Explain in your own words:

- Why changing the primary NIC configuration could disconnect an engineer.
- Why a VM or container's loopback may differ from the physical host's loopback.
- How IPv4 DHCP differs from manual assignment and how IPv6 SLAAC fits.
- Why choosing the correct prefix is necessary but insufficient for service availability.

## 15. Mastery gate and handoff

Mark each outcome only after demonstrating it.

- [ ] Explain the physical adapter, Linux interface, MAC, IP and hostname distinction without notes.
- [ ] Explain administrative state vs operational state, and why neither proves service health.
- [ ] Correctly classify representative IPv4/IPv6 address scopes, including special-purpose examples.
- [ ] Independently solve the roadmap's `/27` example and all five new IPv4 subnet exercises; verify by a second method and correct every arithmetic error.
- [ ] Explain /31, /32 and IPv6 exceptions without applying a universal subtract-two rule.
- [ ] Identify a correct IPv6 prefix, expanded form and link-local zone concept.
- [ ] Explain static/dynamic assignment, DHCP and basic IPv6 autoconfiguration.
- [ ] Produce an annotated same-subnet/off-subnet topology with explicit assumptions.
- [ ] Perform authorized read-only loopback inventory, compare independent output formats and record genuine exit-status evidence.
- [ ] Explain a failed lookup without overclaiming or changing network settings.
- [ ] Identify native/VM/WSL/container visibility boundaries and protect private evidence.

**Progression decision:** conceptual understanding and independent calculations must be correct. If live commands are blocked, record the practical requirement as pending and practice with synthetic data; a conceptual fallback does not pass the practical gate. Revisit only the relevant prerequisite or lesson section and then attempt a fresh variant.

### Next lesson and downstream reuse

- [02-ip-addr-link-route-and-neighbor.md](02-ip-addr-link-route-and-neighbor.md): detailed link, address, route and neighbor inspection.
- [05-ip-route-get-default-gateway-and-routing-diagnosis.md](05-ip-route-get-default-gateway-and-routing-diagnosis.md): route selection and diagnosis.
- [29-networkmanager-nmcli-and-network-configuration-awareness.md](29-networkmanager-nmcli-and-network-configuration-awareness.md): persistent network management and safe changes.
- [Lab 01 — interface, route and DNS diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md): integrate this lesson with later SC01 topics.

These paths refer to the original curriculum; the associated files are scheduled separately. This lesson does not teach advanced routing protocols, enterprise address allocation, network security testing, cloud network deployment or container orchestration.
