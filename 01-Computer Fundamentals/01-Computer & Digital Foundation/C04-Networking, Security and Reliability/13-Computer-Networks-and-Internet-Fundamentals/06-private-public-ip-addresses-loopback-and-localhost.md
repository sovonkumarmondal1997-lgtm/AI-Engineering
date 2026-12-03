# 06 — Private and Public IP Addresses, Loopback and Localhost

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `06-private-public-ip-addresses-loopback-and-localhost.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** Why can a service respond on my own computer but remain unreachable from another computer, and what does its IP address actually tell me about the communication boundary?

**Study method:** Classify → calculate → draw → predict → inspect → explain → reassess. Record your reasoning in entry L06 of `learning-notes.md`. All example addresses, listener records, topologies and diagnostic scenarios below are synthetic (S), not measured results. The optional read-only inspection in section 12 is the only live activity. Do not contact example addresses, start services, change network configuration, install software or spend money for this lesson.

## 1. Learning objectives and prerequisite readiness

By completion, you should be able to:

- Distinguish private-use IPv4 addresses, globally routable unicast address space, and other special-purpose address ranges.
- State all three RFC 1918 prefixes and calculate their inclusive boundaries and total address counts.
- Explain how private addressing can be reused across separate networks and why public addressing does not guarantee reachability.
- Identify IPv4 and IPv6 loopback addresses and explain local delivery inside the operating system's networking stack.
- Distinguish the special-use name `localhost` from numeric addresses `127.0.0.1` and `::1`.
- Recognize IPv4 and IPv6 link-local addressing, IPv6 unique local addresses, documentation addresses and shared carrier address space.
- Explain the difference between a specific local bind address, an IPv4 wildcard and an IPv6 wildcard.
- Reason about local service exposure, address families, virtual machines and network namespaces without changing configuration.
- Classify redacted local address information, form evidence-limited diagnostic hypotheses and recognize the limits of observations.

### 1.1 Prerequisite check

| Previous material | Knowledge needed now |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, hexadecimal and powers of two. |
| Module 08 — Operating Systems and Process Management | A process runs within an operating system; the kernel manages system resources. |
| Lessons 01–03 | Networks, interfaces, MAC addresses, switches and routers. |
| Lesson 04 | TCP/IP layers and the distinction between local frames and IP packets. |
| Lesson 05 | IPv4/IPv6 notation, prefixes, masks and membership calculations. |

Answer without notes:

1. How many bits are in an IPv4 address and an IPv6 address?
2. Does `/12` mean twelve addresses or twelve fixed leading bits?
3. What is the network prefix containing `192.168.10.70/26`?
4. Does an application process communicate directly with a physical network cable, or does it normally request networking services from the OS?

Expected: 32 and 128 bits; twelve fixed leading bits; `192.168.10.64/26`; normally the OS provides the networking interface to the application. Revisit lesson 05 if prefix reasoning fails.

### 1.2 Scope boundary

This lesson focuses on address **classification and scope**, not route configuration or security administration. Lesson 07 explains routing and NAT; lesson 08 covers address configuration; lesson 09 covers name resolution; lessons 10–11 cover transport and sockets; lesson 15 covers firewalls, proxies and VPNs. The later Linux stage covers operational networking and namespaces. Terms from these lessons appear here only to establish the necessary mental model. No public IP discovery service, network scan, packet capture, firewall modification or service exposure is required.

## 2. Address scope: the problem that private and public addresses solve

In lesson 05, you learned that an IP address is a numeric network-layer value and a prefix describes a range. Now consider two questions:

1. Is this address intended for communication only within a host, within a link, within an organization's networks, or across the public Internet?
2. Can this particular client actually reach the intended service right now?

These questions are related, but they are not interchangeable. Address classification expresses the intended use and applicable forwarding rules of a range. Actual reachability depends on the topology, routes, interface state, transport, traffic policy and application state.

Imagine two independent offices. Each has a computer with address `192.168.1.10`. If their networks are separate, the repeated address need not create a conflict. On the other hand, two ordinary hosts using the same IPv4 unicast address on the same LAN can create a conflict. If the offices connect their overlapping networks, they may also face ambiguous routing. Private address reuse is useful, but an engineer must manage address uniqueness within the relevant routing domain.

```text
Synthetic topology — independent networks

Office A                             Office B
+----------------------+             +----------------------+
| PC: 192.168.1.10     |             | PC: 192.168.1.10     |
| Network A           |             | Network B           |
+----------------------+             +----------------------+
          No direct shared routing domain in this example
```

A routing domain is an environment in which addresses and routes have a consistent interpretation. The full details of routing domains are deferred. For now, understand why two isolated networks can reuse the same private prefix.

### 2.1 Four different questions engineers ask

| Question | What it establishes |
|---|---|
| What address range is this? | Intended address use, such as private, loopback or documentation. |
| Is the address assigned here? | Configuration observed on a local interface or supplied by an administrator. |
| Is there an appropriate path? | Whether traffic can potentially reach a destination under routing and policy. |
| Is the service accessible? | Whether the intended application is reachable through the required endpoint and protocol. |

Do not treat the answer to one question as the answer to all four.

## 3. Private IPv4 addresses — RFC 1918

### 3.1 Definition and the three private ranges

Private-use IPv4 addresses are reserved for use inside private networks. They may be routed within or between cooperating private networks when appropriately configured, but are not intended to be routed across the global public Internet as ordinary source or destination addresses.

| Private prefix | Subnet mask of the entire block | First address | Last address | Total address patterns |
|---|---|---|---|---:|
| `10.0.0.0/8` | `255.0.0.0` | `10.0.0.0` | `10.255.255.255` | 16,777,216 |
| `172.16.0.0/12` | `255.240.0.0` | `172.16.0.0` | `172.31.255.255` | 1,048,576 |
| `192.168.0.0/16` | `255.255.0.0` | `192.168.0.0` | `192.168.255.255` | 65,536 |

The table describes the entire reserved blocks, not the subnet masks that every device inside them must use. A workstation with `10.2.0.7/24` is still inside the private `/8` block even though its configured local subnet is `10.2.0.0/24`.

Private addresses are not a special encrypted form of IP. They are normal IPv4 values with a designated use. The operating system and network devices use the same basic IP packet format, routing and transport mechanisms as with other IPv4 addresses. Network policy determines where those packets can go.

### 3.2 Why these addresses are useful

- Homes, offices, private cloud networks and internal development environments can use address space without obtaining a separate public IPv4 allocation for every device.
- Independent networks can reuse the blocks.
- Network administrators can subdivide them into smaller prefixes for different applications or teams.
- A private workload can communicate with other private workloads without necessarily involving the public Internet.

Trade-off: overlapping address plans can complicate network interconnection. Private addressing is also not an access-control policy. A permitted client in the same private network, or a client with a permitted private route, may reach a private service. Authentication and traffic controls remain important.

### 3.3 Worked calculations — why 172.16 through 172.31?

Recall from lesson 05 that a prefix of length `p` fixes `p` leading bits. In IPv4, the number of address patterns is `2^(32 - p)`.

For `172.16.0.0/12`:

```text
First octet 172:       10101100
Second octet 16:       00010000
/12 mask:              11111111.11110000.00000000.00000000
Fixed prefix bits:     10101100.0001
Remaining 20 bits:     variable

Lowest second octet:   00010000 = 16
Highest second octet:  00011111 = 31
```

The last two octets can take all values from 0 through 255. There are 16 possible second-octet values, each with 256 × 256 remaining patterns:

```text
16 × 256 × 256 = 1,048,576 addresses
2^(32 - 12)   = 2^20 = 1,048,576 addresses
```

This is why `172.20.1.8` is RFC 1918 private while `172.32.0.1` is not. The fact that an address starts with `172` is insufficient to classify it. The full prefix matters.

For the other blocks:

```text
10.0.0.0/8:     2^24 = 16,777,216 address patterns
192.168.0.0/16: 2^16 =     65,536 address patterns
Total:                17,891,328 address patterns
```

These are mathematical counts of reserved address patterns, not counts of hosts a network can assign. Ordinary IPv4 network and broadcast reservations apply within relevant configured subnets; further reservations and policy may apply. Do not subtract two from each entire private block and declare a universal host capacity.

### 3.4 Worked membership exercise

Classify `172.31.250.4` by checking its prefix. The second octet 31 in binary is `00011111`. Its first four bits are `0001`, which match the `/12` block. Therefore it is private-use IPv4. In `172.15.250.4`, the second octet is `00001111`; the leading four bits are `0000`. It does not belong to RFC 1918.

Importantly, the conclusion for `172.15.250.4` is only **not RFC 1918**. Do not attempt to contact it or infer allocation, ownership, or current reachability from the calculation.

## 4. Public IPv4 and globally routable addressing

### 4.1 Intended global communication versus actual access

A public IPv4 unicast address, in ordinary engineering usage, is an address from globally usable address space rather than an address reserved for private or other restricted local use. Public address assignments must follow the applicable allocation arrangements. The Internet needs coordinated address allocation so independent networks can route to the intended destinations.

An address being eligible for global routing does not mean a route to it is currently advertised, that it is assigned to a machine, or that any specific service is accepting requests. It also does not imply that all traffic is permitted. A globally usable address may be used on an isolated network or protected by a firewall. The precise allocation and special-purpose classification must be established independently when needed.

```text
Conceptual (not an observed Internet route)

Laptop                         Provider edge               Remote service
private IPv4  ---- LAN ---->  routing / possible NAT --->  global endpoint
                               ^                             ^
                          policy applies                policy + app state
```

NAT is address translation; an IPv4 home network commonly uses it when accessing a public service. Lesson 07 explains the mechanism. Not all private communication needs NAT; routing through a private connection may suffice. IPv6 global addressing also does not inherently require translation. Never assume NAT is the same as a firewall.

### 4.2 Local address versus Internet-visible address

A device might have a private address on its Wi-Fi interface while an Internet service observes the address of a NAT device or proxy. Several clients can therefore appear to use one public source address. Some ISPs also use shared address space within their access infrastructure. A local interface inspection is not a reliable way to determine what address a particular external service would observe.

This matters for application logs, rate limits and identity. An IP address alone does not reliably identify a unique person, device or authenticated user. The public address of an organization is not an authorization credential.

### 4.3 Public does not mean reachable; private does not mean protected

| Example | Correct conclusion |
|---|---|
| Private database reachable by another authorized workload | Private routing and service access can be legitimate. |
| Publicly addressed server with inbound filtering | A global address can exist while inbound connections are denied. |
| Private application behind a public reverse proxy | The application can be indirectly accessible through the proxy. |
| Public IP without a running service on the desired endpoint | No working application is guaranteed. |

An IP scope describes addressing, not encryption, identity, authorization, or data sensitivity. A private-network service can still expose sensitive information to unauthorized users if policy is wrong.

## 5. Other special-purpose IPv4 addresses

Not all IPv4 addresses outside RFC 1918 are ordinary public unicast addresses. The following is a selected foundational reference, not an exhaustive registry. Keep each category separate.

| Range or address | Intended meaning | Interpretation boundary |
|---|---|---|
| `127.0.0.0/8` | Host loopback | Internal communication; not an ordinary LAN or Internet destination. |
| `169.254.0.0/16` | IPv4 link-local | Communication on the local link; not routed between links as ordinary IP traffic. |
| `100.64.0.0/10` | Shared address space, commonly for carrier-grade NAT | Not RFC 1918; not ordinary globally reachable space. |
| `192.0.2.0/24` | Documentation (TEST-NET-1) | Paper examples only. |
| `198.51.100.0/24` | Documentation (TEST-NET-2) | Paper examples only. |
| `203.0.113.0/24` | Documentation (TEST-NET-3) | Paper examples only. |
| `0.0.0.0` | Unspecified address in appropriate protocol contexts; wildcard in IPv4 socket binding | Not a normal remote server address. |
| `224.0.0.0/4` | Multicast group address space | Group delivery, not ordinary single-host unicast. |
| `255.255.255.255` | Limited broadcast | Local IPv4 broadcast, not ordinary unicast. |

Some other special-purpose ranges have different properties and exceptions; do not use a simplistic rule that every reserved address is unreachable in every context. In particular, `0.0.0.0/0` denotes the prefix matching all IPv4 addresses (often used for a default route); this is not the same as binding a server to `0.0.0.0`.

### 5.1 Link-local IPv4 and automatic configuration awareness

IPv4 link-local addressing is designed for communication within the same link. A system can automatically select an address in the permitted portion of `169.254.0.0/16`, for example when ordinary automatic address configuration is unavailable. Not every address in the block is eligible for automatic selection: the selection range is `169.254.1.0` through `169.254.254.255`. Systems can implement this differently or intentionally use link-local addressing.

An observed address such as `169.254.30.9` may suggest that ordinary network configuration is missing, but it does not prove the DHCP server has failed. The system may be configured that way intentionally, another interface may provide connectivity, or the observation may be incomplete. A link-local address can support communication with appropriate neighbors on the same link; it does not establish Internet access.

### 5.2 Shared carrier space arithmetic

`100.64.0.0/10` has a ten-bit fixed prefix. The first eight bits are the first octet; the first two bits of the second octet are `01`. Therefore the second octet spans 64 through 127. The full range is `100.64.0.0` through `100.127.255.255`, containing `2^22 = 4,194,304` patterns.

`100.100.1.5` belongs to this shared space; `100.128.1.5` does not. Carrier-grade NAT and ISP topology are deferred to later networking studies. Seeing a shared address is a clue about address classification, not proof of a particular provider architecture.

## 6. IPv6 address types and scope

IPv6 uses 128-bit addresses. It has its own address classifications; do not simply apply IPv4 rules to IPv6. IPv6 has no IPv4-style broadcast address. Multicast serves a variety of group communication purposes.

| IPv6 prefix/address | Classification | Typical purpose |
|---|---|---|
| `2000::/3` | Broad global-unicast allocation region | Global addressing; individual subranges can have special uses. |
| `fc00::/7` | Unique Local Address (ULA) space | Communication within a site or cooperating sites; not expected to be globally routed. |
| `fd00::/8` | Locally assigned portion of ULA space | Locally generated ULA prefixes under the ULA allocation rules. |
| `fe80::/10` | Link-local unicast | Communication with neighbors on a link. |
| `::1/128` | Loopback | Communication within the current host/network context. |
| `::/128` | Unspecified address | Absence of a specified IPv6 address; `::` also denotes the IPv6 wildcard in binding. |
| `2001:db8::/32` | Documentation | Synthetic illustrations, not a live destination. |
| `ff00::/8` | Multicast | Group-addressed delivery with defined scopes. |

The broad global-unicast allocation region includes documentation and other special ranges. A prefix matching that region is not, by itself, evidence of ordinary public assignment. Unique local addresses are commonly compared with RFC 1918 addresses for intuition, but the address format and allocation rules differ. `fc00::/7` reserves a larger space whose locally assigned half is `fd00::/8`; do not invent allocation rules for the other half.

### 6.1 Worked example — recognize IPv6 prefix boundaries

The hexadecimal digit `f` is binary `1111`, `c` is `1100`, `d` is `1101`, and `e` is `1110`. The leading seven bits of `fc` and `fd` are both `1111110`. Therefore both belong to `fc00::/7`. A synthetic address `fd12:3456:789a:1::7` lies in the locally assigned ULA half. It is not an instruction to generate or assign a real ULA prefix.

Similarly, the first ten bits of `fe80::` are `1111111010`. The mathematical `/10` range extends from `fe80::` to `febf:ffff:ffff:ffff:ffff:ffff:ffff:ffff`. The defined IPv6 link-local unicast format has additional zero bits between that prefix and its interface identifier; the mathematical range alone is not a license to construct arbitrary link-local addresses. Recognize ordinary examples such as `fe80::25`, and leave detailed generation to later studies.

### 6.2 Link-local scope and zone identifiers

IPv6 link-local addresses are meaningful on a particular link. A computer with Ethernet and Wi-Fi may have a link-local address on each. If a destination address could refer to a neighbor on more than one link, software may need an interface or zone identifier to disambiguate it. An illustrative textual form is `fe80::25%eth0` (interface name is platform dependent). The suffix is local zone information, not part of the 128-bit address. Other systems may use a numeric interface index. Do not copy this example into a network command.

```text
Host A                               Neighbor on link A
  interface A / fe80::...  <------->  fe80::25
  interface B / fe80::...  <------->  fe80::25
                                      Neighbor on link B

Same textual destination on two independent links;
which link is intended must be determined locally.
```

Routers do not forward IPv6 link-local source or destination packets onto other links as ordinary routed traffic. An IPv6 interface can simultaneously have link-local, unique local and global addresses, depending on configuration. The presence of a link-local address alone is not evidence of successful global IPv6 connectivity.

## 7. Loopback — communicating with your own networking stack

### 7.1 Definition and address families

Loopback is a mechanism by which an application can communicate with an endpoint within the same networking context using IP networking without sending ordinary traffic over a physical link. IPv4 reserves `127.0.0.0/8` for loopback; `127.0.0.1` is the standard example used in local development. IPv6 defines `::1` as its single loopback address. `::` is not IPv6 loopback.

A loopback interface is logical rather than a physical Ethernet or Wi-Fi adapter. Implementations differ in interface naming and presentation. Linux commonly exposes `lo`, macOS commonly exposes `lo0`; Windows need not show an ordinary loopback adapter in the basic `ipconfig` output. Absence from a particular display is not proof of an absent or broken loopback mechanism.

### 7.2 Internal working mechanism

Assume two processes on the same host and in the same network namespace, one client and one TCP server. The server has a listening socket on `127.0.0.1:8765`. A port is a transport-layer identifier; sockets are OS-managed communication endpoints. Their detailed mechanisms are covered in lesson 11.

```text
                 One host / network namespace
+----------------------------------------------------------------+
| Client process                                   Server process |
|      |                                                 ^         |
|      v                                                 |         |
|    socket --> TCP/IP stack --> local loopback --> TCP/IP/socket  |
|                       127.0.0.1:8765                             |
+----------------------------------------------------------------+
              No Ethernet/Wi-Fi frame sent to an external link
```

The client requests a connection to the numeric IPv4 address and port. The OS recognizes the local destination, processes the relevant transport and IP mechanisms, and delivers data to a matching local endpoint if one is available and permitted. A response follows a local path back. Implementations may optimize the internal processing; the drawing is a logical flow, not a guarantee that every physical-network operation is repeated in software.

Why this matters:

- Developers can test an application client and backend without external Internet access.
- A model-serving API can be restricted to local development traffic.
- One process can communicate with another through ordinary networking APIs on the same machine.
- Local tests isolate some external-network dependencies, making diagnosis easier.

Loopback still requires the relevant OS networking mechanisms and a working application. A missing listener or an incompatible address family can cause failure. Loopback does not itself provide authentication or encryption, and local processes may be untrusted.

### 7.3 Each machine has its own loopback

```text
Laptop A                           Laptop B
+---------------------+            +---------------------+
| 127.0.0.1 -> A      |            | 127.0.0.1 -> B      |
| Service on A       |            | Client on B         |
+---------------------+            +---------------------+
                 Both attached to the same LAN
```

When the client on B uses `127.0.0.1`, its request targets B's own networking context, not A. Even if A runs the desired service, the numeric loopback address on B does not identify it. Each host may use the same loopback address without conflict on the LAN because loopback traffic is internal.

## 8. Localhost — a name, not an address family

`localhost` is a special-use hostname intended to identify the local host. Name resolution means translating a name into one or more suitable IP addresses. Applications generally use an OS resolver or equivalent name-resolution mechanism. A conforming resolution mechanism recognizes localhost names locally and supplies appropriate loopback addresses rather than treating them as ordinary remote DNS names. Detailed resolver behavior belongs to lesson 09.

| Expression | What it is |
|---|---|
| `localhost` | A special-use name that normally resolves to local loopback addresses. |
| `127.0.0.1` | An explicit IPv4 loopback address. |
| `::1` | An explicit IPv6 loopback address. |
| `0.0.0.0` | IPv4 unspecified/wildcard in the relevant contexts, not another name for localhost. |
| `::` | IPv6 unspecified/wildcard in the relevant contexts, not IPv6 loopback. |

A particular name-resolution call may return IPv4 loopback, IPv6 loopback, or both. Address-family availability, resolver configuration and client behavior can affect which result is attempted first and whether alternatives are tried. The hostname does not promise that a given service is listening on every returned address.

### 8.1 Worked scenario — why numeric IPv4 works but localhost may not

Suppose the service listens on `127.0.0.1:8765` only. A client using explicit IPv4 loopback can reach it under the assumed local policy. A different client resolving `localhost` may try `::1` first. If no IPv6 listener exists and the client does not fall back to IPv4, that request may fail.

```text
localhost -- resolution --> ::1 --------> no IPv6 listener (hypothesis)
                         \-> 127.0.0.1 --> IPv4 listener (assumed)
```

These are two distinct potential transport endpoints, not two spelling variations guaranteed to have the same outcome. If the client tries both and succeeds using IPv4, the application may hide the failed IPv6 attempt. Do not conclude that localhost is always broken when the first attempt fails.

For a URL containing an IPv6 numeric literal and a port, square brackets separate the address from the port. Compare these illustrative URLs (do not open them during this lesson):

| Illustrative URL | Intended host component |
|---|---|
| `http://localhost:8765/` | Localhost name; resolution is required. |
| `http://127.0.0.1:8765/` | Explicit IPv4 loopback. |
| `http://[::1]:8765/` | Explicit IPv6 loopback; brackets are URL syntax. |

A URL contains more than an address: scheme, host, optional port and path specify how the application intends to communicate. HTTP details belong to lesson 12.

## 9. Binding, listening and exposure boundaries

### 9.1 What binding means

Binding assigns a local address and/or port to a socket according to the OS and application rules. For a typical TCP server, binding establishes the intended local endpoint before the server listens for connections. A client connects to a destination address and port. A successful bind is not itself proof that a service has entered the listening state or that all requests will succeed.

When a developer chooses a specific bind address, that choice restricts the local address on which the socket accepts matching incoming traffic. A wildcard expresses willingness to receive matching traffic on applicable local addresses in the relevant address family rather than selecting one explicit address. The exact result depends on the socket, address family, operating system and network context.

### 9.2 Compare common bind addresses

| Server bind address (synthetic) | Typical intended listening scope | Important qualification |
|---|---|---|
| `127.0.0.1:8765` | Explicit IPv4 loopback | Local IPv4 clients only through that listener under ordinary routing; not a LAN listener. |
| `[::1]:8765` | Explicit IPv6 loopback | Local IPv6 clients; not a wildcard IPv6 or IPv4 listener. |
| `192.168.1.20:8765` | A specific local IPv4 address | Assumes address is assigned and binding is permitted. Traffic may arrive by multiple paths; this is not an interface-level firewall. |
| `0.0.0.0:8765` | IPv4 wildcard | Matching IPv4 connections on applicable local addresses; potentially broader exposure. |
| `[::]:8765` | IPv6 wildcard | Matching IPv6 connections and possibly IPv4-mapped connections depending on dual-stack settings. |

`0.0.0.0` and `::` are useful wildcard bind values in server configuration, not ordinary client destinations for our learning exercises. Some operating systems accept certain unusual local connection behavior for unspecified addresses; that behavior is implementation-specific and must not be relied upon. Always distinguish the server's configured bind value from the address the client is supposed to use.

### 9.3 Worked exposure comparison

Assume a workstation has IPv4 loopback `127.0.0.1` and an assigned LAN address `192.168.1.20`. The workstation's client and a second laptop on the LAN are authorized hypothetical participants. Assume no extra proxy, port-forwarding or firewall restriction. The following are separate conceptual configurations, not steps to execute.

```text
Case A: service binds 127.0.0.1
  Local client -> 127.0.0.1:8765 -> matching listener
  LAN client   -> 192.168.1.20:8765 -> no matching listener

Case B: service binds 192.168.1.20
  Local client -> 127.0.0.1:8765 -> no matching listener
  LAN client   -> 192.168.1.20:8765 -> potentially matches

Case C: service binds 0.0.0.0
  Local client -> 127.0.0.1:8765 -> potentially matches
  LAN client   -> 192.168.1.20:8765 -> potentially matches
```

"Potentially matches" does not guarantee reachability or a correct application response. These cases assume one TCP listener, the relevant address configured, a functioning local stack and no other listeners on that port. In case B, a client on the same workstation may also connect using its own LAN address if permitted; it need not use loopback specifically. The address match and the actual physical path are separate questions.

### 9.4 Dual-stack behavior and safe defaults

A dual-stack application supports IPv4 and IPv6. It may use separate sockets for each address family, or an IPv6 socket configured to accept IPv4-mapped addresses as well. Linux and Windows expose a socket option commonly named `IPV6_V6ONLY`; Linux's system default is normally false, whereas Windows IPv6 sockets are IPv6-only by default unless configured for dual-stack operation. Applications and OS configuration can override relevant defaults. Other platforms may differ. Do not change the option or system settings in this lesson.

An IPv6 wildcard therefore must not be assumed to be IPv6-only or universally dual-stack. Likewise, observing an IPv4 wildcard does not prove IPv6 is enabled. Effective exposure depends on actual listeners, socket settings, network boundaries, forwarding, firewall rules and application permissions.

For this module's later local lab, use the explicit `127.0.0.1` bind prescribed by its instructions, with client and server in the same networking context. Do not substitute a wildcard or a LAN address just to make a connection succeed. A loopback-only listener is a narrower exposure boundary, not a complete security solution: a reverse proxy, forwarding mechanism, another authorized local process or an application-level vulnerability can change the effective access model.

## 10. Localhost in virtual machines, containers and cloud environments

The term "my computer" can be ambiguous. A virtual machine normally has its own guest operating system and network stack. A container may have a separate network namespace, which is an OS mechanism that isolates networking resources such as interfaces, address assignments, routes and sockets. When networking contexts are separate, their loopback addresses are separate even if the same physical hardware runs them.

```text
Physical host
+-------------------------------------------------------+
| Host network context                                  |
| 127.0.0.1 -> host services                            |
|                                                       |
| VM / guest context          Container context          |
| +--------------------+      +----------------------+   |
| | 127.0.0.1 -> guest |      | 127.0.0.1 -> container|   |
| +--------------------+      +----------------------+   |
+-------------------------------------------------------+
```

This conceptual diagram assumes separate networking contexts; some container configurations share the host namespace, and particular virtualization systems provide forwarding or integration features. Do not generalize to every runtime configuration.

### 10.1 AI engineering example

A developer starts an inference server in a VM and runs the API client on the host. The server is bound to the VM's `127.0.0.1`. The host client's `localhost` normally refers to the host, not the guest. A failure does not establish that the inference model is faulty. The engineer first identifies which network context contains the listener and which contains the client. A solution in a later authorized lab might involve an explicitly designed connectivity mechanism, but do not configure forwarding or broaden exposure here.

A managed cloud service can similarly have private IP endpoints accessible from authorized networks, and a public-facing gateway can route requests to private services. This architecture can reduce unnecessary direct exposure, but routing, authentication, transport security and workload-level authorization are still needed. Private IP and loopback are useful design tools, not substitutes for an end-to-end security architecture.

## 11. Evidence-based troubleshooting and engineering trade-offs

### 11.1 A disciplined order of reasoning

When a client cannot connect, ask:

1. What is the intended service and endpoint? Is the destination a name, IPv4 address or IPv6 address?
2. Are client and server in the same network context? If loopback is used, does that refer to the intended system?
3. What address class is involved, and is the required address configured?
4. Is the application intended to listen on a specific address or wildcard? Is the address family correct?
5. What observations support each hypothesis? What route, listener, policy or application evidence is missing?

Do not make configuration changes merely because a hypothesis sounds plausible. Later lessons provide the appropriate read-only diagnostic tools. A failed connection might reflect a missing listener, address mismatch, reject policy or other problem. A timeout does not uniquely identify a firewall. A successful HTTP response from a component does not necessarily prove all backend systems are working.

| Synthetic observation | Plausible explanation | Safe next reasoning step | Not established |
|---|---|---|---|
| `127.0.0.1` works but a LAN address fails | Local-only listener, address mismatch or policy | Inspect intended bind scope and relevant context when authorized. | Exact firewall rule or root cause. |
| `localhost` fails but numeric IPv4 succeeds | IPv6 chosen first, name-resolution or client behavior | Compare intended family and available listener evidence. | All DNS is broken. |
| A private address appears on a Wi-Fi adapter | RFC 1918 addressing is in use on that interface | Classify prefix; check whether an appropriate route and service evidence are known. | Internet is absent or firewall is secure. |
| An IPv4 link-local address appears | Possibly automatic fallback or intentional link-local use | Identify interface and ordinary address configuration evidence. | DHCP server outage. |
| Linux reports `scope global` for `192.168.1.20` | OS address-scope metadata allows use beyond the local link where routed | Classify the address independently of the scope label. | Globally public allocation or Internet reachability. |
| VM localhost service works inside guest only | Separate networking contexts or guest-only listener | Draw client and listener locations. | Model runtime failure. |

### 11.2 Engineering decisions

| Design intent | Appropriate reasoning |
|---|---|
| Run a local synthetic developer service | Prefer explicit loopback binding in the intended family; keep client in the same context. |
| Connect cooperating private workloads | Plan nonoverlapping addresses and authorized routes, traffic policy and service identity. |
| Expose a production API | Design an explicit ingress boundary, authentication, encryption, monitoring and controlled backend access; never choose wildcard just because a demo failed. |
| Diagnose model API failure | Separate name resolution, address family, network path, listener, TLS and HTTP or application behavior. |
| Correlate service logs | Treat IP as one limited observation, not proof of identity or authorization. |

Binding scope trades accessibility for reduced exposure. A private-only endpoint may simplify a trust boundary but requires an authorized access path; global addressability may support clients across networks but increases the need for deliberate traffic controls. Neither private nor public addressing predicts latency on its own. Loopback often avoids external network delay, but application processing, buffering and OS scheduling still contribute to latency. Lesson 14 develops measurement and performance reasoning.

## 12. Guided practical activity — classify addresses and inspect local configuration

**Purpose:** practice separating address classification from actual service access and connect the paper model with local interface information where authorized. This is a lesson-level exercise, not the guided laboratory or project.

**Tools:** paper or an existing plain-text editor, optional calculator, and optionally an ordinary terminal or network settings view on an authorized device. No installation, elevation, service startup, outbound requests, port probing, packet capture or configuration changes. Use synthetic values only in shared evidence. If inspection is unavailable, complete the paper exercise and mark the live observation U (unavailable).

### 12.1 Part A — classify the supplied addresses

Before looking at the answer column, copy the address column into L06 and predict each class. For each result, state what it does and does not establish. Every row is synthetic (S).

| Address | Answer after attempting | Reasoning |
|---|---|---|
| `10.2.0.7` | RFC 1918 private | First octet 10. |
| `172.20.1.8` | RFC 1918 private | Second octet 20 is within 16–31. |
| `192.168.1.9` | RFC 1918 private | First two octets match `192.168/16`. |
| `172.32.0.1` | Not RFC 1918 | Outside the `/12` range; no further reachability conclusion. |
| `127.0.0.1` | IPv4 loopback | Matches `127/8`. |
| `127.8.9.10` | IPv4 loopback block | In `127/8`; do not assume all such addresses are configured identically. |
| `169.254.20.9` | IPv4 link-local | Matches `169.254/16`. |
| `100.70.0.1` | Shared carrier space | Second octet 70 falls in 64–127. |
| `192.0.2.5` | Documentation | Matches TEST-NET-1. |
| `::1` | IPv6 loopback | Single defined IPv6 loopback address. |
| `fd12:3456:789a:1::7` | ULA | Locally assigned ULA region. |
| `fe80::25` | IPv6 link-local | Defined link-local address pattern. |
| `2001:db8:1::5` | IPv6 documentation | Matches `2001:db8::/32`. |
| `::` | IPv6 unspecified | Not loopback; also used as wildcard in binding. |

### 12.2 Part B — draw three request paths

Draw client and server in the same networking context with a loopback listener. Then draw a second computer attempting its own loopback address while the intended service remains on the first computer. Finally draw a host client and a guest service with separate network contexts. Label which endpoint the client actually targets. Use arrows for logical data delivery, not a claimed physical packet trace.

For each diagram, write the expected result under the stated assumptions, one alternative cause of failure and one piece of evidence needed to confirm a hypothesis. Do not run the scenarios.

### 12.3 Part C — optional read-only interface inspection

Only if you have permission and can safely use an existing tool on your own authorized environment, select the one relevant command or GUI path. Do not copy full diagnostic output into shared notes. This activity reads local configuration; it does not test reachability.

| Platform | Read-only inspection | Interpretation boundary |
|---|---|---|
| Windows PowerShell or Command Prompt | `ipconfig` | Shows adapter address configuration; basic output may not show loopback. |
| Linux | `ip address show` | Shows addresses and OS scope labels; `scope global` need not mean publicly routable. |
| macOS | System Settings → Network → selected service → Details → TCP/IP (labels vary by version); view only | Shows settings of a selected network service; not necessarily all interfaces or loopback. |

Do not use options that renew leases, add/delete addresses, change DNS or modify settings. For macOS, close the view without applying changes. If a terminal command is missing or permission denied, stop and mark the observation unavailable rather than installing tools or requesting elevated access. Do not attempt to change a network connection to create a particular result.

1. Privately select one relevant interface from the display. Note which address family is shown and classify an address with the tables above. If none is shown, record that exact limitation.
2. If the output includes loopback, identify its family and class. If it does not, record "not displayed" rather than "not present."
3. If you see a prefix length or subnet mask, distinguish it from the broader reserved block. If an address includes a zone suffix, recognize it as local interface/zone information.
4. Record only a redacted label such as `interface-A`, `IPv4 private`, `IPv6 link-local present`, or `loopback not displayed`. Do not publish actual private/public addresses, MAC addresses, hostnames, internal DNS names, interface identifiers or screenshots with unrelated data.
5. Explain why the observation cannot prove reachability of a remote application. No public address lookup or network request is needed.

**Illustrative journal record — synthetic, not executed:**

| Field | Example entry |
|---|---|
| Environment | Linux, interface-A (illustrative) |
| Intended observation | Classify an interface address without changing settings. |
| Command | `ip address show` |
| Supplied synthetic observation | Private IPv4 configured; OS scope label global. |
| Evidence | S; not observed on the learner's system. |
| Interpretation | Address belongs to RFC 1918; OS scope metadata does not establish Internet routability. |
| Remaining uncertainty | Actual route, listener, policy and service availability unknown. |

Use O for directly observed evidence, I for inference, S for synthetic material, and U for unavailable evidence. A real observation should include the actual permitted command/view, timestamp/timezone, OS/tool version if available, actual redacted result, and interpretation. If a native command is used, record exit status if you already know how to do so safely; otherwise mark it not recorded. Never relabel the synthetic example as O. Record your correction and remaining question in L06.

## 13. Independent practice

Complete these tasks without copying the guided answers. Use paper, an optional calculator and L06. All inputs are synthetic; no network communication is required. Give the reasoning, not just the classification.

### Exercise 1 — boundary test

Classify `10.255.255.255`, `11.0.0.0`, `172.15.255.255`, `172.16.0.0`, `172.31.255.255`, `172.32.0.0`, `192.168.255.255` and `192.169.0.0` according to RFC 1918 membership. Explain why block membership does not necessarily imply an assignable host address.

### Exercise 2 — address patterns and configured subnets

Calculate the number of patterns in each RFC 1918 block and their sum. Then calculate the number of patterns and ordinary host candidates in the conventional `10.2.0.0/24` subnet. Explain the relationship between the two prefix lengths `/8` and `/24` in this example.

### Exercise 3 — classify special-use IPv4 space

Classify `127.2.3.4`, `169.254.90.8`, `100.127.255.255`, `100.128.0.0`, `198.51.100.9`, `203.0.113.20` and `0.0.0.0`. For each, state whether it belongs to RFC 1918. Do not classify an address as reachable merely because it is outside a given range.

### Exercise 4 — IPv6 representation and scope

Expand `::1`, `::` and `fe80::25` into eight four-digit groups. Classify `fdab:1234:5678::7`, `2001:db8::10` and `ff02::1`. Explain why a zone suffix on a link-local address may be required. Is the suffix part of the 128-bit address?

### Exercise 5 — select the matching listener

Assume one TCP listener at a time on a workstation with IPv4 loopback, IPv6 loopback and the assigned IPv4 LAN address `192.168.1.20`. No forwarding or additional listeners are present. Complete the table from the perspective of whether the destination address matches the listener. Do not claim actual connectivity.

| Listener | `127.0.0.1:8765` | `[::1]:8765` | `192.168.1.20:8765` |
|---|---|---|---|
| `127.0.0.1:8765` | ? | ? | ? |
| `[::1]:8765` | ? | ? | ? |
| `0.0.0.0:8765` | ? | ? | ? |
| `[::]:8765` | ? | ? | ? |
| `192.168.1.20:8765` | ? | ? | ? |

Assume IPv6 support exists in this paper scenario. Explain the conditions affecting IPv4 matches on an IPv6 wildcard listener.

### Exercise 6 — localhost diagnosis

A synthetic client fails when using `localhost`, while explicit IPv4 loopback succeeds. List two plausible hypotheses; identify evidence that would distinguish them. Explain why the observed success does not establish that IPv6 loopback works. Do not suggest changing DNS, disabling IPv6 or binding to all interfaces.

### Exercise 7 — same hardware, different network context

A model API listens on IPv4 loopback inside a guest VM. A host application uses its own `127.0.0.1` and fails. Draw both network contexts. State the most relevant hypothesis and the evidence needed before concluding it is the root cause. Explain why changing the service to a wildcard is not an appropriate first diagnostic action.

### Exercise 8 — interpret a redacted inventory

A supplied synthetic inventory reports:

- Interface A: IPv4 private address, OS scope label global.
- Interface B: IPv4 link-local address.
- Interface C: IPv6 link-local address, no other IPv6 address shown.
- Loopback: IPv4 and IPv6 addresses shown.

Write four statements that are supported and four that cannot be concluded. Provide a safe next observation for one unresolved question. Label this inventory and your exercise as synthetic; label hypotheses separately from observations.

### 13.1 Answer guide — consult only after attempting

**1.** In order: private, not RFC 1918, not RFC 1918, private, private, not RFC 1918, private, not RFC 1918. Inclusive reserved-block boundaries are not universal host allocation rules. For example, `10.255.255.255` is part of the private block, but if a conventional `/8` subnet is used, it is its broadcast address. The actual subnet and applicable reservations determine whether an address is assignable.

**2.** `/8`: 16,777,216; `/12`: 1,048,576; `/16`: 65,536; total 17,891,328. The `/24` contains 256 patterns, with 254 ordinary host candidates (`10.2.0.1` through `10.2.0.254`) in the conventional subnet model. The `/24` fixes more bits and is fully contained in `10.0.0.0/8`.

**3.** Loopback, link-local, shared space, outside shared space (no additional conclusion), documentation, documentation, unspecified/wildcard context. None belong to RFC 1918. The last address of a reserved block is not necessarily an assignable endpoint.

**4.** `::1` = `0000:0000:0000:0000:0000:0000:0000:0001`; `::` = `0000:0000:0000:0000:0000:0000:0000:0000`; `fe80::25` = `fe80:0000:0000:0000:0000:0000:0000:0025`. The three other examples are ULA, documentation and link-local-scope multicast, respectively. A zone suffix disambiguates the link/interface context and is not included in the 128-bit address.

**5.** Address-matching answers, not measured connections:

| Listener | IPv4 loopback | IPv6 loopback | IPv4 LAN |
|---|---|---|---|
| `127.0.0.1:8765` | Yes | No | No |
| `[::1]:8765` | No | Yes | No |
| `0.0.0.0:8765` | Yes | No | Yes |
| `[::]:8765` | Conditional | Yes | Conditional |
| `192.168.1.20:8765` | No | No | Yes |

Conditional IPv4 matches on the IPv6 wildcard require support for IPv4-mapped connections and appropriate dual-stack socket settings. A matching listener does not guarantee that policy, routing or the service will permit a connection.

**6.** One hypothesis is that localhost resolution returns IPv6 first and the client fails without falling back; another is incorrect local resolver behavior or a difference in client/proxy handling of names versus numeric addresses. Inspect the intended service's listener family and name-resolution behavior in a later authorized diagnostic activity. The IPv4 result is evidence only of that attempt, not proof of IPv6 connectivity.

**7.** The host's loopback normally targets its own network stack, whereas the guest service resides in a different stack. Confirm the actual process location, guest listener address and relevant virtualization networking configuration before declaring the cause. Broadening the bind could change exposure without addressing the actual problem. No configuration change is required for the exercise.

**8.** Supported: A is reported as private IPv4; B is reported as link-local IPv4; C is reported as link-local IPv6; loopback addresses of both families are shown. Not supported: A is public/reachable because the label says global; DHCP necessarily failed on B; all IPv6 connectivity is absent; an application is running on loopback. An authorized read-only inspection of the relevant local route or listener, when taught in a later lesson, can help resolve a specific question. Do not perform it now merely to satisfy the paper exercise.

## 14. Common misconceptions and corrections

| Incorrect assumption | Correct understanding |
|---|---|
| Every IP beginning with 172 is private. | Only `172.16.0.0/12` is the RFC 1918 range beginning with 172. |
| Every IP outside RFC 1918 is a public address. | Loopback, link-local, documentation, shared and other special-purpose spaces must be distinguished. |
| A public address guarantees that a server can be reached. | Assignment, routes, traffic controls, listeners and application state are separate conditions. |
| A private IP is safe because it is private. | Private addressing does not supply authentication, encryption or authorization. |
| Private addresses cannot cross any router. | They can be routed inside appropriately configured private networks. |
| A private `/8` requires every host to use a `/8` mask. | A private block may be subdivided into smaller prefixes. |
| `127.0.0.1` identifies the same computer for all users. | It refers to the current local networking context. |
| Loopback requires working Wi-Fi. | Ordinary loopback communication does not require a physical network link. |
| `localhost` is always precisely `127.0.0.1`. | It is a name that may resolve to IPv4 and/or IPv6 loopback. |
| `::` and `::1` are the same. | Unspecified/wildcard and loopback have different meanings. |
| A server listening on `0.0.0.0` listens only locally. | The IPv4 wildcard potentially includes non-loopback local addresses. |
| A wildcard listener is automatically accessible from everywhere. | Actual access requires a suitable path and permission, among other conditions. |
| An IPv6 wildcard always accepts IPv4. | Socket options, operating system and application behavior determine dual-stack support. |
| A link-local IPv4 address proves DHCP is broken. | It is a possible clue, not a confirmed cause. |
| Linux `scope global` proves public IP allocation. | The OS scope label is not the same as Internet address classification. |
| A VM's localhost must refer to the physical host. | Separate networking contexts normally have independent loopback endpoints. |
| An IP address identifies an authenticated user. | It identifies a network-layer address in context; address reuse, NAT and proxies limit identity conclusions. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

1. State the three RFC 1918 address blocks in CIDR notation and their inclusive second-octet boundary where relevant.
2. Calculate the address-pattern count of `172.16.0.0/12`. Explain why it is not an unconditional assignable host count.
3. Classify `172.20.1.8` and `172.32.0.1`. What exactly can you conclude about the second address?
4. Explain the difference between a private address, shared carrier address and documentation address.
5. Why is a globally usable IP address insufficient evidence of a working service?
6. Name the IPv4 loopback block and IPv6 loopback address. Sketch local communication between two processes.
7. Explain why two different computers can both use `127.0.0.1` without competing for that address on their shared LAN.
8. Explain the difference between `localhost`, `127.0.0.1` and `::1`, including a possible family mismatch.
9. Compare binding to `127.0.0.1`, `0.0.0.0`, `::1` and `::`.
10. What does a link-local address establish, and why might an IPv6 link-local address need a zone identifier?
11. Why can a VM client and a host client get different results using the same localhost URL?
12. A private address is shown with OS scope global. What is known, what is not, and what evidence would you need next to diagnose application failure?

### 15.2 Answer cues

| Question | Essential answer |
|---|---|
| 1 | `10/8`, `172.16/12` (16–31), `192.168/16`. |
| 2 | `2^20 = 1,048,576`; configured subnet and reserved-address rules govern usable hosts. |
| 3 | First is RFC 1918; second is outside the RFC 1918 prefixes, not proof of reachability. |
| 4 | Private reuse in private networks, shared service-provider space, documentation-only illustration. |
| 5 | Route, policy, endpoint configuration, listener and service health remain unknown. |
| 6 | `127/8` and `::1/128`; internal OS path to local matching endpoint. |
| 7 | Each network context interprets loopback locally; ordinary traffic is not sent onto the LAN. |
| 8 | Name versus explicit IPv4 and IPv6 addresses; resolver and client behavior can select different families. |
| 9 | Explicit IPv4 loopback, IPv4 wildcard, explicit IPv6 loopback, IPv6 wildcard with conditional dual-stack behavior. |
| 10 | Link-limited address class, not proof of connectivity; zone identifies the relevant link. |
| 11 | Different network contexts can have different listeners and resolver settings. |
| 12 | Private classification and reported OS metadata; actual Internet path, listeners and application availability not established. Select the next authorized observation based on the symptom. |

### 15.3 Lesson mastery gate

Suggested self-assessment: at least 10 of 12 complete correct answers and reassess every missed answer on a fresh example. This is a lesson-level suggested checkpoint, not the module's official assessment contract. Regardless of score, do not mark L06 mastered until you can independently:

- [ ] List all RFC 1918 ranges and classify addresses at their boundaries.
- [ ] Calculate address-pattern counts and distinguish a reserved block from a configured subnet.
- [ ] Explain why non-RFC-1918 does not imply global reachability.
- [ ] Classify loopback, link-local, documentation, shared IPv4 and IPv6 ULA examples.
- [ ] Draw local loopback communication and distinguish it from communication to another host.
- [ ] Explain the localhost name and why IPv4 and IPv6 selection can matter.
- [ ] Predict matching listeners for explicit and wildcard bind addresses, including the conditional IPv6 wildcard case.
- [ ] Reason about independent network contexts without changing the configuration.
- [ ] Complete the guided and independent exercises with honest evidence labels and privacy protection.
- [ ] Explain why neither address scope nor successful loopback alone proves application security or remote service availability.

Remediation: revisit lesson 05 and section 3 if prefix calculations fail; sections 4–6 if classifications are confused; sections 7–10 if local delivery or binding is unclear; sections 11–12 if you infer a root cause without evidence. Repeat with new synthetic examples. If read-only inspection is unavailable, record U rather than claiming execution. The paper reasoning gate can be completed separately; the later module laboratories have their own live evidence requirements. Do not count this lesson as completion of those laboratories.

## 16. Summary and next learning boundary

Private IPv4 addresses belong to three reserved RFC 1918 blocks. The category allows independent networks to reuse address space but does not define access permission. Public/global addressability does not guarantee that a service is reachable. Other ranges are reserved for loopback, link-local, shared, documentation and additional purposes. IPv6 has its own scope and address-type rules.

Loopback directs communication to the local networking context. `localhost` is a special-use name, whereas `127.0.0.1` and `::1` select specific address families. Wildcard binding is not loopback binding. Bind scope, address family, network context, routing, policy and application state all matter for service accessibility. An observation is evidence only for what was actually inspected or tested.

Complete L06 in `learning-notes.md`, including a classification worksheet, local service-binding diagram, misconception correction and closed-notes mastery answer. Explain the difference between localhost, explicit IPv4 loopback and wildcard binding before moving on.

**Next theoretical lesson:** `07-default-gateway-routing-and-nat.md`. It builds on address scope and prefix membership to explain on-link versus routed delivery, next-hop selection, default gateways and NAT. No routing or NAT configuration is required at this point.
