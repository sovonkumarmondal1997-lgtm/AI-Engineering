# 07 — Default Gateway, Routing and NAT

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `07-default-gateway-routing-and-nat.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** When a computer sends data to another IP address, how does it decide where to send the packet next, how does it deliver the packet over the local link, and why might the source address change on the way to a remote service?

**Study method:** Predict → draw → calculate → trace → explain → verify. Use entry L07 in `learning-notes.md`. All addresses, MAC identifiers, route tables, NAT records, diagrams and incident examples in this lesson are synthetic (S). The optional local routing-table inspection in section 12 is read-only. Do not send traffic to any example address, modify routes, change gateways, configure NAT or firewalls, scan devices, access a router administration page, install software or purchase services. No live request, server or public endpoint is required.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson you should be able to:

- Explain connected routes, destination prefixes, outgoing interfaces, next hops and default gateways.
- Predict whether an ordinary host sends directly to a neighbor or to a router using its routing information.
- Read a simple routing table and choose a matching route using longest-prefix matching.
- Explain why a remote server's MAC address is not required at the original Ethernet link.
- Explain IPv4 ARP and IPv6 Neighbor Discovery at a conceptual level, including the neighbor cache and default-router discovery.
- Trace IPv4 forwarding across routers while distinguishing link addresses, IP addresses and packet lifetime fields.
- Distinguish basic NAT from Network Address and Port Translation (NAPT), often called PAT.
- Trace outgoing and returning translated traffic using a synthetic mapping table.
- Distinguish routing, address resolution, translation, firewall policy and application availability.
- Interpret limited route evidence and develop a safe troubleshooting hypothesis without assuming a root cause.

### 1.1 Prerequisite check

| Previous learning | Required knowledge |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, powers of two and binary place value. |
| Module 08 — Operating Systems and Process Management | Processes and the kernel as a resource manager. |
| Lessons 01–03 | Local links, NICs, Ethernet frames, MAC addresses, switches and routers. |
| Lesson 04 | TCP/IP layers, encapsulation and per-hop framing. |
| Lesson 05 | IPv4 and IPv6 notation, CIDR, prefix membership. |
| Lesson 06 | Private, public, loopback and documentation addresses, local network contexts. |

Try these before reading further:

1. What is the network prefix of `192.168.1.10/24`?
2. Is `192.168.1.90` within that prefix? Is `192.168.2.90`?
3. Which device usually forwards between IP networks?
4. Does an Ethernet destination MAC have to identify the ultimate IP destination?
5. Is `203.0.113.10` a real public test endpoint?

Answer cues: `192.168.1.0/24`; yes, no; a router; no, it identifies a link-layer recipient such as the next-hop router; no, this is a documentation address. Revisit lessons 03–06 if any answer is unclear.

## 2. The delivery problem: destination versus next hop

An IP address identifies a network-layer destination. It does not by itself tell an Ethernet interface how to deliver a frame. The sending host needs a forwarding decision and, on an Ethernet-like link, a link-layer recipient.

Consider posting a letter to a city far away. You write the final recipient's address on the letter but hand it to a nearby postal service. Each postal facility selects another local transfer step. The destination and the next transfer point are different. This analogy describes the decision process, not actual packet fields: real routers inspect IP headers and may modify certain fields.

### 2.1 Vocabulary

| Term | Meaning in this lesson | Example |
|---|---|---|
| Destination IP | IP address to which the packet is directed at this point in the path | `203.0.113.10` |
| Destination prefix | Range of IP addresses represented by fixed leading bits | `192.168.1.0/24` |
| Route | Forwarding information for a destination or range, including how to proceed | `192.168.1.0/24` directly connected |
| Outgoing interface | Local network interface selected for the next transfer | `lan0` (synthetic name) |
| Next hop | Immediate IP-level target used for forwarding | `192.168.1.1` |
| Gateway | Router used to reach another network in this IP routing context | `192.168.1.1` |
| Default route | Least-specific route, considered when no more-specific applicable route wins | `0.0.0.0/0` |
| Default gateway | Next-hop router of an applicable default route, in the common gateway-based case | `192.168.1.1` |
| On-link destination | Destination considered directly reachable over the selected link | `192.168.1.20` in the example LAN |
| Off-link destination | Destination requiring an intermediate router in the simple topology | `203.0.113.10` |

A route is information; a gateway is a next-hop device/address in context. A gateway is not necessarily a separate physical appliance. It may be a virtual router, an operating system or a function inside a combined home networking device. A default route need not always specify a gateway address: some point-to-point links and tunnel configurations can use an interface-based route. This lesson uses ordinary Ethernet-style gateway routes except where stated.

### 2.2 One topology, two delivery cases

```text
     LAN A: 192.168.1.0/24             Other networks (conceptual)

 Host A                  Router G                         Remote S
 192.168.1.10 ----+      LAN: 192.168.1.1                 203.0.113.10
                  |      WAN: separate interface
               [switch]-----[ G ]-----[ routers ... ]------[ S ]
                  |
 Host B ----------+
 192.168.1.20
```

Host A and B are on the same Ethernet LAN in this illustration. The router connects that LAN to other networks. The switch forwards local frames; it does not replace the host's IP route selection. The external address is for documentation only. This diagram does not assert that such a network exists or can be contacted.

- A → B: the next hop is B itself, assuming a valid connected route and normal local link delivery.
- A → S: the next hop is G, assuming the default route applies. The packet's destination IP remains S at this stage.

## 3. Directly connected routes and on-link delivery

### 3.1 How a connected route arises

When an ordinary IPv4 interface is configured with `192.168.1.10/24`, the OS commonly installs a route for the associated subnet `192.168.1.0/24` through that interface. This is a connected or on-link route in the simple case. Real systems may have special settings, interface states, additional local routes and routing policies; do not infer a complete table from the address alone.

The `/24` mask has 24 leading one bits and eight zero bits:

```text
IP:       11000000.10101000.00000001.00001010   192.168.1.10
Mask:     11111111.11111111.11111111.00000000   255.255.255.0
AND:      11000000.10101000.00000001.00000000   192.168.1.0
```

With an ordinary `/24` subnet, the range is `.0` through `.255`; `.0` is the network address and `.255` is the directed broadcast address. The conventional host range is `.1` through `.254`. There are 256 total patterns and 254 conventional host addresses. A host route or point-to-point prefix has different rules (lesson 05).

### 3.2 Worked example — A sends to B

Assumptions: both hosts are configured in the same Ethernet LAN; normal unicast delivery; no special routing policy; B owns its address and can respond; no proxy ARP.

| Role | IP | Synthetic MAC |
|---|---|---|
| Host A | `192.168.1.10/24` | `02:00:00:00:01:0a` |
| Host B | `192.168.1.20/24` | `02:00:00:00:01:14` |
| Gateway G (LAN side) | `192.168.1.1/24` | `02:00:00:00:01:01` |

1. A needs to send a packet to `192.168.1.20`.
2. A consults its routes. The connected prefix matches because the first 24 bits agree.
3. The next-hop IP is `192.168.1.20` itself. A selects its LAN interface.
4. If the link-layer address is unknown, A normally uses ARP to obtain it (section 6).
5. A constructs a frame destined to B's MAC with an IP packet destined to B's IP.
6. The switch delivers the frame according to its forwarding rules; B's networking stack processes the packet.

```text
Ethernet frame on LAN A
+--------------------------------+-----------------------------------+
| Src MAC = A                    | IP packet                         |
| Dst MAC = B                    | Src IP = 192.168.1.10             |
|                                | Dst IP = 192.168.1.20             |
+--------------------------------+-----------------------------------+
```

The gateway is not needed for this ordinary same-link delivery. A missing Internet connection therefore need not prevent local communication. But subnet membership does not prove a working link: device isolation, link failure, address conflict, firewall policy or a nonresponding host can prevent it.

### 3.3 Worked example — a smaller prefix

An interface is `192.168.1.70/26`. From lesson 05, the block size is `2^(32 − 26) = 64` addresses; the range is `.64`–`.127`. With a normal connected route for this prefix, `.100` matches and `.130` does not. The conventional host range is `.65`–`.126`. If a valid route through gateway `.65` handles `.130`, the next hop is `.65`, not `.130` itself.

The subnet calculation informs route matching; it does not override a more-specific installed route, policy routing or local delivery rules.

## 4. The default gateway and routing tables

### 4.1 Why a default route exists

A laptop cannot normally maintain an explicit route for every possible remote IP network. It can instead install a broad fallback route to a router that knows how to continue forwarding. A route for `/0` matches every address in the corresponding address family because no leading bits are required to match.

- IPv4 default prefix: `0.0.0.0/0`.
- IPv6 default prefix: `::/0`.

The prefix `/0` is not a server address to connect to, and it is not a socket wildcard in this context. The same characters can appear in different networking operations with different meanings.

### 4.2 Read a simplified route table

Assume Host A has the following applicable IPv4 unicast routes in one table. Local, broadcast, special-purpose and policy routes are omitted from this teaching view.

| Destination prefix | Next hop | Interface | Meaning |
|---|---|---|---|
| `192.168.1.0/24` | Direct | `lan0` | Reach LAN neighbors directly |
| `0.0.0.0/0` | `192.168.1.1` | `lan0` | Forward other destinations through G |

For `192.168.1.20`, both prefixes match, but `/24` is more specific than `/0`. The selected next hop is B itself. For `203.0.113.10`, only `/0` matches; the selected next hop is `192.168.1.1`. A route entry does not guarantee the gateway is operational or that subsequent routers know how to reach the destination.

### 4.3 Worked off-link trace — A sends toward S

1. The application supplies data for the destination. Assume its destination address is already known; DNS is covered in lesson 09.
2. The OS selects the applicable route. `203.0.113.10` is outside `192.168.1.0/24`, so the example default route wins.
3. The OS resolves the LAN-side address of G, not the remote server, to a MAC address if needed.
4. A sends a frame to G. Inside that frame the IPv4 destination is still `203.0.113.10`.
5. G processes the packet and makes its own forwarding decision. It sends a new link-layer frame on its outgoing link. If G also performs NAT, translation may alter IP addresses and transport fields (sections 9–10).
6. Other routers make their own decisions. If delivery is possible, S eventually receives the packet.

```text
First Ethernet hop: A → G
+---------------------------+---------------------------------+
| Src MAC: A                | Src IP: 192.168.1.10           |
| Dst MAC: G-LAN            | Dst IP: 203.0.113.10           |
+---------------------------+---------------------------------+

The next frame on another Ethernet link has new link addresses.
Do not substitute the remote server's MAC on A's local frame.
```

The default gateway receives a frame addressed to its local interface because it is the next hop. The packet's IP destination is not necessarily the gateway. If A were connecting to G itself, the IP destination would instead be `192.168.1.1` and G might deliver the packet locally rather than forward it.

### 4.4 Missing or incorrect gateway

If the default route is absent but a connected route works, A may still reach B. A specific route to a remote private network may also work without a default route. If no applicable usable route exists for a destination, transmission may fail locally. A configured but unreachable gateway presents a different problem: route selection can succeed while next-hop link delivery fails. A blackhole or prohibit route, policy rule or disabled interface can cause other behaviors. No single error message proves the precise reason.

## 5. Longest-prefix matching

### 5.1 The rule

Routing uses address ranges rather than requiring a separate entry for every host. For the simplified destination-based model, examine the applicable installed routes, identify those containing the destination IP, then choose the longest matching prefix. Longer matching prefixes are more specific.

A route of `/16` contains `2^(32 − 16) = 65,536` IPv4 address patterns. A `/8` contains `2^24 = 16,777,216`. A `/0` contains `2^32 = 4,294,967,296`. If the destination matches all three, `/16` is the most specific. These are range sizes, not numbers of reachable or assignable hosts.

### 5.2 Required roadmap example

Imagine a router has these installed forwarding entries. Interfaces and next hops are symbolic; assume that they are operational and that next-hop reachability has already been established.

| Destination | Forward via |
|---|---|
| `10.0.0.0/8` | R-A |
| `10.1.0.0/16` | R-B |
| `0.0.0.0/0` | R-C |

Destination: `10.1.2.3`.

```text
Destination   00001010.00000001.00000010.00000011
/8 prefix     00001010.xxxxxxxx.xxxxxxxx.xxxxxxxx   match
/16 prefix    00001010.00000001.xxxxxxxx.xxxxxxxx   match
/0 prefix     xxxxxxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx   match
```

The best matching route is `10.1.0.0/16`, via R-B. For `10.2.2.3`, the `/8` and `/0` match and `/8` wins. For `203.0.113.10`, only `/0` matches.

### 5.3 Another worked example — nested routes

| Destination prefix | Next hop |
|---|---|
| `192.168.0.0/16` | R1 |
| `192.168.10.0/24` | R2 |
| `192.168.10.64/26` | R3 |
| `192.168.10.70/32` | R4 |
| `0.0.0.0/0` | R5 |

| Destination | Matching nondefault prefixes | Selected next hop |
|---|---|---|
| `192.168.10.70` | `/16`, `/24`, `/26`, `/32` | R4 (`/32`) |
| `192.168.10.100` | `/16`, `/24`, `/26` | R3 (`/26`) |
| `192.168.10.130` | `/16`, `/24` | R2 (`/24`) |
| `192.168.20.5` | `/16` | R1 (`/16`) |
| `203.0.113.10` | None | R5 (`/0`) |

The `/32` host route refers to exactly one IPv4 address. A `/26` starting at `.64` covers `.64`–`.127`. The router does not select the numerically largest gateway or first row of an arbitrarily sorted table.

### 5.4 Boundaries of the model

Real operating systems and routers may select routing tables according to policy, install local and special route types, choose between equal-length routes using preferences or metrics, or distribute traffic among equal-cost next hops. The rule above applies to matching prefixes within the applicable forwarding context. It does not claim that all route-selection behavior can be reduced to prefix length. Routing protocols exchange reachability information and help populate routes; forwarding uses the installed decision. Detailed dynamic protocols, policy routing, VRFs and equal-cost multipath are deferred.

A longer prefix can intentionally direct traffic away from the default path. It can also identify a discard route. If the selected path fails, a system does not necessarily fall back to a less-specific route automatically. Do not infer failover without evidence.

## 6. ARP — resolving the IPv4 next hop on Ethernet

### 6.1 Why a second lookup is necessary

A route lookup determines the next-hop IP and interface. On an Ethernet link, transmitting to that neighbor normally requires its MAC address. Address Resolution Protocol (ARP) commonly provides this mapping for IPv4. ARP is local to the relevant link/broadcast domain in the ordinary case. It does not resolve hostnames and it does not discover the entire remote path.

A typical host maintains a neighbor/ARP cache of recently learned mappings. If the entry is usable, it need not send an ARP request for every packet. Entries may expire, change or require validation; a cached entry alone is not a proof of current reachability.

### 6.2 Step-by-step request and reply

Use the same A and G from section 3. Assume no usable cache entry for G and an ordinary Ethernet LAN.

```text
A: 192.168.1.10 / 02:00:00:00:01:0a
G: 192.168.1.1  / 02:00:00:00:01:01

A --- ARP request (Ethernet broadcast) --------------------> LAN
      Who has 192.168.1.1? Tell 192.168.1.10.

A <---------------- ARP reply (normally unicast) ----------- G
      192.168.1.1 is at 02:00:00:00:01:01.

A --- Ethernet frame addressed to G's MAC -----------------> G
      Encapsulated IPv4 packet destination = 203.0.113.10
```

1. The route decision already selected the gateway IP.
2. The ARP request is usually carried in an Ethernet broadcast frame (destination MAC `ff:ff:ff:ff:ff:ff`). Ordinary ARP is carried directly in link-layer frames, not inside a TCP or UDP packet.
3. A device that owns the requested address can answer with its link-layer address. In this simple scenario that device is G. Proxy ARP and other special behavior exist, but are outside scope.
4. A can learn the mapping and construct the desired IPv4 frame.
5. The switch forwards the frame based on its MAC forwarding database, a different table from A's ARP cache.

Illustrative cache (not an actual observation):

| Neighbor IPv4 | MAC | Interface |
|---|---|---|
| `192.168.1.1` | `02:00:00:00:01:01` | `lan0` |
| `192.168.1.20` | `02:00:00:00:01:14` | `lan0` |

If A sends to B directly, it normally resolves B instead of G. If A sends to S through G, it normally resolves G. S's Ethernet MAC, if S even uses Ethernet on its own link, is irrelevant to the initial frame.

### 6.3 Separate three tables

| Table | Key (simplified) | Result | Usually used by |
|---|---|---|---|
| IP forwarding/routing table | Destination IP matched against prefixes | Next hop and interface/action | Hosts and routers |
| ARP/neighbor cache | Neighbor IP plus link/interface context | Link address and state | IP nodes |
| Switch forwarding database | Destination MAC plus bridge domain | Egress port(s) or flooding decision | Layer-2 switch/bridge |

ARP failure can prevent delivery even if a route exists. A switch's MAC learning does not establish the validity of an IP route. ARP has no inherent cryptographic peer authentication in its ordinary form; never treat a learned MAC as proof of identity or authorization. Do not attempt cache poisoning or inject packets. Security mechanisms are studied later.

## 7. IPv6 Neighbor Discovery and default-router selection

IPv6 does not use IPv4 ARP. It uses Neighbor Discovery (ND), a collection of ICMPv6 messages and procedures. ND supports link-layer address resolution, router discovery, prefix information, neighbor reachability tracking and other functions. This is a conceptual overview, not a complete specification of ND or IPv6 address configuration.

### 7.1 Address resolution on an IPv6 link

Assume the following addresses are assigned in a synthetic Ethernet network and relevant on-link information is installed. `2001:db8::/32` is documentation-only.

```text
Host A: 2001:db8:1::10/64
Host B: 2001:db8:1::20/64
Router G: fe80::1 (link-local on this LAN)
```

When the route/next-hop process determines B is on-link, A resolves B's link address if necessary. An initial Neighbor Solicitation (NS) for address resolution is commonly sent to the target's solicited-node multicast address. B can return a Neighbor Advertisement (NA) with link-layer information. The neighbor cache tracks mappings and reachability state. Different ND operations can use unicast or multicast; not every NS or NA follows one fixed packet pattern.

If A needs to reach off-link `2001:db8:2::20` via G, it selects G and resolves G's link address. The IPv6 destination of the original data packet remains `2001:db8:2::20` in the ordinary no-translation case.

### 7.2 How a host learns a default router

An IPv6 router can send Router Advertisements (RAs) containing information including default-router lifetime and prefix information. A host can send a Router Solicitation (RS) to request an advertisement. The host may learn a default router using the router's link-local address on the appropriate interface. A nonzero Router Lifetime indicates the router is eligible as a default router for that interval under the applicable rules; an advertisement with zero lifetime need not establish a default router. Default-router selection can also consider reachability and preference. Static configuration is another possible source of routing information.

```text
Host A ---- Router Solicitation (when used) ----> Routers on link
Host A <--- Router Advertisement --------------- Router G
           Information may include:
           - default-router lifetime
           - prefix information / on-link flag
           - other configuration hints
```

The prefix and address assignments alone do not prove a prefix is considered on-link. IPv6 on-link determination depends on appropriate prefix information or other configured routes. In particular, a prefix advertised for address autoconfiguration need not be advertised as on-link. Lesson 08 explains why Router Advertisements, SLAAC and DHCPv6 have distinct configuration roles.

### 7.3 IPv4 and IPv6 comparison

| Question | IPv4 Ethernet example | IPv6 Ethernet example |
|---|---|---|
| Default route | `0.0.0.0/0` | `::/0` |
| Next-hop resolution | ARP | ND using ICMPv6 |
| Ordinary initial resolution | Ethernet broadcast ARP request | Solicited-node multicast NS |
| Default router information | Manual config, DHCP options, or other mechanisms | Router Advertisement/default-router information or configured routes |
| Packet lifetime | TTL | Hop Limit |
| Requires NAT to route? | No | No |

IPv6 does not use an IPv4-style broadcast address. Multicast supports group-directed communication. Do not apply IPv4 subnet-broadcast host-count rules or ARP behavior to IPv6. Link-local IPv6 next-hop addresses require the correct interface context because identical link-local address strings may appear on different links.

## 8. Routing across multiple networks — the packet journey

### 8.1 A pure routed path without NAT

Use a different synthetic topology to isolate routing from translation. These private networks can be routed within an authorized organization; they are not public Internet destinations.

```text
 LAN A                       Transit network                    LAN B
 192.168.1.0/24              10.0.0.0/30                        192.168.2.0/24

 A ----- Switch ---- R1 ------------------ R2 ---- Switch ----- S
 .10                LAN .1    .1       .2          LAN .1       .20
                               10.0.0.1 10.0.0.2
```

Assume A's gateway is `192.168.1.1`. R1 has a route for `192.168.2.0/24` via `10.0.0.2`. R2 has that destination network connected. For a return path, assume S uses `192.168.2.1` as its gateway and R2 has a route for `192.168.1.0/24` via `10.0.0.1`. The transit `/30` has four addresses, with `.1` and `.2` the ordinary host endpoints.

| Link | Ethernet sender | Ethernet recipient | IPv4 source | IPv4 destination | Example TTL |
|---|---|---|---|---|---:|
| A → R1 | A | R1 LAN | `192.168.1.10` | `192.168.2.20` | 64 |
| R1 → R2 | R1 transit | R2 transit | `192.168.1.10` | `192.168.2.20` | 63 |
| R2 → S | R2 LAN | S | `192.168.1.10` | `192.168.2.20` | 62 |

All three links are assumed Ethernet in this diagram. Ordinary forwarding changes the link-layer framing at each routed hop. The IP source and destination stay the same under these assumptions. The IPv4 TTL decreases at forwarding routers (at least one per forwarding operation; assume exactly one in the example). The router updates the IPv4 header checksum when fields change. IPv6 similarly decrements Hop Limit, but does not have an IPv4-style header checksum. Switches performing ordinary Layer-2 bridging do not act as IP forwarding hops. TTL/Hop Limit prevents a packet from circulating indefinitely; an expiring packet is dropped and a router may send an appropriate ICMP error, subject to protocol rules and policy.

### 8.2 Return traffic is another routing problem

The responding server sends a new packet with source and destination exchanged relative to the request. Each node independently determines its next hop. The return path need not be identical to the forward path. A forward route alone cannot prove bidirectional reachability. Missing return routing, filtering, translation state or endpoint failure can prevent a reply even when the request reaches its destination.

### 8.3 Route selection is not application success

A working route gives the system a way to attempt delivery. It does not prove that all routers forward, that an endpoint exists, that its service is listening, or that TLS/application requests succeed. Connectionless IP forwarding is not a guarantee of delivery. Transport mechanisms and application-level checks are studied in lessons 10–13.

## 9. Network Address Translation (NAT)

### 9.1 Why address translation exists

Private IPv4 addresses can be reused by unrelated organizations. The public Internet generally does not route RFC 1918 private address space. A border device may therefore translate private IPv4 source addresses into addresses that are usable in its external routing context. Translation also appears in other designs, such as connecting networks with overlapping address ranges. IPv4 address scarcity is a major historical and practical reason for using address-sharing translation.

NAT changes network-layer address fields of packets according to a translation rule or mapping. It is not the same operation as selecting an outgoing path. Traditional NAT includes these two common forms:

| Mechanism | What changes in the simple outbound example | Typical purpose |
|---|---|---|
| Basic NAT | Source IPv4 address | Map an internal address to an external address, statically or dynamically |
| NAPT (often called PAT) | Source IPv4 address and, when needed, the transport source port | Allow many internal endpoints to share one or more external addresses |

In the rest of the lesson, NAT is the broad family; NAPT identifies the port-translating case. Some products use the word NAT for both. Destination NAT changes the destination address; a device may also translate a destination port. These are functional distinctions rather than guarantees of a vendor's configuration syntax.

A router can forward between two networks without translating anything (section 8). A combined router can implement both functions. In a suitable IPv6 design, globally addressed hosts can use ordinary routing with appropriate security policy rather than IPv4-style address sharing. Other IPv6-related translation technologies exist but are outside this lesson.

### 9.2 Endpoint and flow refresher

A TCP or UDP port is a numeric transport-layer identifier. The basic endpoint notation `192.168.1.10:51000` means IPv4 address `192.168.1.10`, port 51000. A transport flow can often be described by protocol, source IP, source port, destination IP and destination port (the five-tuple). A NAT device can use such information to track traffic, but the exact mapping key and filtering behavior vary. A five-tuple is not an authenticated user identity. Lesson 10 explains TCP and UDP, and lesson 11 explains sockets and ports in depth.

In the examples below, assume TCP, outgoing connections, a simple stateful NAPT device, and consistent routing in both directions through the same translation state. Port numbers are illustrative. No service is running at these addresses.

## 10. Worked NAPT translation and return traffic

### 10.1 Required roadmap example

```text
Inside LAN                 NAT router G                    Outside path

Host A                     inside       outside            Server S
192.168.1.10:51000 ------> 192.168.1.1 | 198.51.100.5 ----> 203.0.113.10:443
                              translation boundary
```

`198.51.100.5` and `203.0.113.10` belong to documentation-only IPv4 blocks. Imagine the first is the translator's external address in this invented topology and the second is a remote server. Neither is a live test target. A real deployment needs legitimately assigned addresses, working routes and authorized traffic.

First A selects its default gateway and sends an Ethernet frame to G's inside MAC. The IP destination is S. At the translation boundary, G selects an external mapping for A's connection. Here G changes the source IP to `198.51.100.5` and source TCP port to `40001`.

| Field | Before outbound translation | After outbound translation |
|---|---|---|
| Protocol | TCP | TCP |
| Source IP | `192.168.1.10` | `198.51.100.5` |
| Source port | `51000` | `40001` |
| Destination IP | `203.0.113.10` | `203.0.113.10` |
| Destination port | `443` | `443` |

The destination and ordinary application payload are unchanged in this simplified outbound case. Translation requires updating the relevant checksums or arranging for correct checksum computation. For IPv4 TCP packets, modifying an IP address affects the IPv4 header checksum and TCP's checksum calculation; modifying a TCP port affects the TCP checksum too. The forwarding router also updates TTL. We are not modeling header bytes, fragmentation, packet offload, or the implementation's exact ordering of route lookup and translation.

The mapping is conceptual:

| Protocol | Inside endpoint | Translated endpoint | Example remote endpoint |
|---|---|---|---|
| TCP | `192.168.1.10:51000` | `198.51.100.5:40001` | `203.0.113.10:443` |

S sees the translated source endpoint in the IP/TCP packet that reaches it, assuming no additional translation or proxy. It does not see A's original private source in those fields. That does not imply anonymity: applications, logs, authentication, other headers and intermediaries may convey additional identity information.

### 10.2 Follow the response back

Suppose the server responds on that connection. Its response is addressed to the translated endpoint, not the original private endpoint. Assume the packet is permitted by the translator's filtering rules and the mapping still exists.

| Field | Incoming to translator | After reverse translation |
|---|---|---|
| Protocol | TCP | TCP |
| Source IP | `203.0.113.10` | `203.0.113.10` |
| Source port | `443` | `443` |
| Destination IP | `198.51.100.5` | `192.168.1.10` |
| Destination port | `40001` | `51000` |

G uses the appropriate mapping to recover the inside destination, forwards the packet into A's LAN, and uses A's link address if Ethernet resolution is needed. A's TCP stack can then associate the response with its connection. This is distinct from a new arbitrary inbound connection: an unrelated packet addressed to the external port may not match permitted state or policy.

```text
OUTBOUND
A 192.168.1.10:51000  -->  [G: source translation]  -->  S 203.0.113.10:443
                            source becomes
                            198.51.100.5:40001

RETURN
S 203.0.113.10:443    -->  [G: reverse translation] -->  A 192.168.1.10:51000
                            destination changes from
                            198.51.100.5:40001
```

### 10.3 Two clients, one external IPv4 address

Host B now uses `192.168.1.20:51000` to connect to the same example server. The translator can allocate a different external port to avoid ambiguity in this model.

| Protocol | Inside endpoint | Translated endpoint | Remote endpoint |
|---|---|---|---|
| TCP | `192.168.1.10:51000` | `198.51.100.5:40001` | `203.0.113.10:443` |
| TCP | `192.168.1.20:51000` | `198.51.100.5:40002` | `203.0.113.10:443` |

Incoming permitted TCP traffic from S to `.5:40002` maps to B; traffic to `.5:40001` maps to A. The port identifies an external transport endpoint within the translation context. A translator may preserve the original port if possible, choose a different one, reuse mappings according to policy, or use additional external addresses. Do not assume ports are allocated sequentially. TCP and UDP have distinct transport contexts; the protocol is significant when interpreting a mapping.

### 10.4 Worked capacity calculation — a deliberately simplified model

Suppose a hypothetical translator has one external IPv4 address and reserves TCP ports 40000 through 40999 inclusive for a particular traffic class. Assume one unique external TCP port per concurrent mapping, no reuse, no other reservations, and all these ports are usable. Its capacity under these assumptions is:

```text
number of ports = last − first + 1
                = 40999 − 40000 + 1
                = 1000
```

If 750 mappings are active, there are 250 unused slots in this model, and the allocation is 75% occupied (`750 / 1000 × 100`). A request for 300 additional mappings cannot be fully satisfied unless mappings are released or capacity is expanded. This is an arithmetic demonstration, not a universal NAT capacity formula. Ports are 16-bit values (`2^16 = 65,536` patterns); actual available ranges, per-destination constraints, port reuse, protocols, address pools, reserved ports, state memory, timeouts and device limits determine capacity. A single mapping can correspond to multiple flows depending on the design, and a mapping is not the same as one user, one application request or one HTTP message.

### 10.5 Why state and return-path design matter

Stateful NAPT must associate relevant return traffic with the correct inside endpoint. Mappings have lifetimes and may expire or be removed; the details depend on the transport protocol and device implementation. If the state is lost, a later returning packet may not be translatable. A different router cannot be assumed to know that mapping unless the design shares state or otherwise preserves the required translation behavior. NAT can complicate direct inbound connectivity, troubleshooting, peer-to-peer protocols, overlapping networks and protocols embedding addresses in their own payloads.

Static mappings and destination translation can support authorized inbound service access, but this lesson does not configure port forwarding or expose a service. Additional address translations can exist beyond a local NAT (for example, carrier-grade NAT). Seeing one translated source address does not prove where every translation took place.

## 11. Routing, NAT, security and troubleshooting

### 11.1 Keep the mechanisms separate

| Mechanism | Question answered | Does not establish |
|---|---|---|
| Routing | Where should this IP packet go next? | That the path works or is permitted |
| ARP / ND | What is the local link-layer address of the selected neighbor, if needed? | Remote endpoint identity or availability |
| NAT / NAPT | Which address and/or transport fields should be translated? | Whether a user is authenticated or authorized |
| Firewall | Is this traffic allowed according to policy? | That the destination application succeeds |
| DNS | How is a name resolved in the current context? | That the selected IP has a reachable service |
| TLS | What protected communication and identity verification are established? | Application authorization or business correctness |

NAT does not encrypt traffic, authenticate peers or enforce application authorization. Many consumer NAT routers combine translation with stateful filtering, and lack of a matching translation can prevent ordinary inbound delivery. That is not equivalent to a complete firewall or a security architecture. Routing, translation and filtering may be implemented in one device and interact in implementation-specific order. Never assume their policies are interchangeable. Lesson 15 develops firewall, proxy and VPN awareness; lesson 13 develops TLS.

### 11.2 Engineering applications and trade-offs

| Environment | Application of this lesson | Engineering consideration |
|---|---|---|
| Private cloud compute | Select a route toward an authorized external API, potentially through a managed egress translator | Check the route, egress policy, translation capacity and approved endpoint separately. |
| Container workloads | A virtual network may route or translate traffic between network contexts | Container/host routes and NAT policies may differ. Not every networking mode uses NAT. |
| Model artifact transfer | A training worker needs a path to an artifact store | Return path, DNS, egress controls and connection capacity are independent checks. |
| Internal inference service | Private networks can communicate through authorized routing without address translation | Overlapping CIDRs and missing return routes can complicate connectivity. |
| Enterprise support | Diagnose application failure without automatically blaming the service | Separate local and remote evidence, use authorized diagnostics, protect sensitive topology. |

Routing aggregation reduces the number of forwarding entries but can conceal detail about individual destinations. Specific routes allow deliberate path selection but require accurate maintenance. Address sharing can conserve public IPv4 allocations, but adds state, capacity limits and troubleshooting complexity. A routed private or IPv6 design may avoid a particular NAT requirement while still requiring traffic policy, identity, observability and reliable operations. Cost decisions (e.g. managed NAT charges) depend on provider and workload; no price or configuration is assumed here.

### 11.3 Evidence-based troubleshooting matrix

The following are synthetic scenarios. Do not execute tests against the example addresses.

| Observation | Plausible hypotheses | Next safe evidence | What is not proved |
|---|---|---|---|
| No default route is visible in the inspected table | Network config missing, deliberately isolated network, other routing context | Review relevant address and route information; record which table/context was inspected | No remote communication is possible |
| Connected route exists; local destination fails | Link down, neighbor resolution failure, isolation, endpoint policy, wrong address | Inspect authorized local interface and route information; later examine permitted neighbor evidence | Gateway or ISP outage |
| Default route exists; gateway mapping unavailable | Neighbor unreachable, cache entry absent, link issue, ordinary cache expiry | Record interface state and distinction between absent and failed cache entries; do not force traffic | NAT is broken |
| Specific route matches a remote IP | An intended alternate path or incorrect route selection | Calculate matching prefix and compare with approved architecture | Endpoint is reachable |
| Local requests work; external requests fail | Egress route, upstream routing, translation, policy, DNS, transport, TLS or service issue | Identify the exact failing layer; follow later authorized diagnostic workflow | The default gateway is definitely broken |
| NAT mapping shown for an outbound connection | Translation state was created in that observation | Compare authorized redacted counters/connection evidence if supplied; check return-path assumptions | The server received or processed the request |
| An HTTP 404 is received | A responding HTTP component could not find or did not disclose the target | Check intended endpoint/path and intermediary context | The original server was reached directly or IP routing failed |

A troubleshooting report should say what was observed, what can be inferred, what remains unknown, and which least-invasive next step is permitted. Example: `S: the supplied route table has a default via G; I: in the simplified scenario it selects G for S; U: actual neighbor reachability and application response`. The synthetic inference is conditional, not a measured event. A route table cannot by itself reveal a NAT mapping or establish the public IP seen by a service.

## 12. Guided practical activity — trace and explain a synthetic route

**Purpose:** Build an end-to-end mental model before using networking diagnostic commands in later lessons. This is a lesson-level activity, not the module's guided lab or project.

**Tools:** Paper or an existing plain-text editor. Optional use of the operating system's existing read-only routing-table display. No installation, elevated privileges, configuration changes, packet capture or live network traffic are needed. All addresses in the worksheet are synthetic.

### 12.1 Part A — local versus remote next hop

Copy the topology from section 2 and the simplified host routing table from section 4. Hide the earlier answers. For each of the destinations below, write the matching prefix, next-hop IP, outgoing interface and Ethernet destination MAC symbol (A, B or G) where known.

| Destination | Matching route selected | Next hop | Link recipient |
|---|---|---|---|
| `192.168.1.20` | | | |
| `203.0.113.10` | | | |
| `192.168.1.77` (unidentified neighbor) | | | |

Then cross out the default route on your paper, not on your machine. Predict what changes for each row. Explain why the third row does not prove that a host actually owns `.77`.

Expected reasoning (S): B matches `/24`, next hop B, link recipient B. S matches `/0`, next hop G, link recipient G. `.77` matches `/24`, next hop `.77`, link address unknown unless resolved. Removing the paper default leaves the connected matches and removes the assumed route to S. The ordinary host route lookup may succeed for `.77` while address resolution or delivery fails.

### 12.2 Part B — route selection

Use this synthetic table; assume all listed unicast entries are installed in the applicable forwarding context.

| Prefix | Next hop |
|---|---|
| `10.0.0.0/8` | X |
| `10.1.0.0/16` | Y |
| `10.1.2.0/24` | Z |
| `0.0.0.0/0` | D |

Predict the route for `10.1.2.3`, `10.1.9.3`, `10.2.2.3`, and `203.0.113.10`. Write all matching prefixes, then the winner. Answer after attempting: Z (`/24`), Y (`/16`), X (`/8`), D (`/0`). The default matches every listed destination but only wins the last case.

### 12.3 Part C — neighbor resolution cards

On paper create four cards: route lookup, ARP/ND lookup, frame construction and switch forwarding. Put them in conceptual order for A sending to S. Label the requested neighbor address. Repeat for A sending to B. For IPv6 replace ARP with ND and describe why the router's link-local next-hop address needs link context.

Expected order (assuming resolution is needed): route lookup → resolve next-hop link address → construct data frame → switch forwarding. The actual ARP/ND exchange itself uses link-layer delivery before the data frame; the cards describe the decision for the data packet, not every packet sent by the protocol. With a usable neighbor cache, active resolution may not occur.

### 12.4 Part D — reverse a translation

Copy the two-client mapping from section 10. For each permitted returning packet, fill the inside destination:

| Source | Destination before translation | Inside destination after translation |
|---|---|---|
| `203.0.113.10:443` (TCP) | `198.51.100.5:40001` | |
| `203.0.113.10:443` (TCP) | `198.51.100.5:40002` | |
| `203.0.113.10:443` (TCP) | `198.51.100.5:40003` | |

Answer: `.10:51000`, `.20:51000`, no matching mapping in the supplied model. The third row cannot be assigned to either host using the supplied records. Actual device handling depends on rules and state; do not assume every unmatched packet receives the same response. Do not create real inbound traffic to test it.

### 12.5 Part E — optional read-only inspection on an authorized machine

If you have permission to inspect your own workstation and an existing terminal, you may display its local routing information. If not, use the supplied synthetic tables only and record live inspection as unavailable (U). Do not run commands from an untrusted remote system, paste multiple commands blindly, or use an administrator shell. Check your current environment; WSL, VM and host network contexts may be different.

| Environment | Display-only command | Notes |
|---|---|---|
| Windows PowerShell or Command Prompt | `route print` | Shows local routing information, including IPv4/IPv6 tables when available. |
| Linux (with iproute2) | `ip route show` | Typically shows IPv4 routes in the main table by default; not every policy table. |
| Linux (with iproute2) | `ip -6 route show` | Shows IPv6 routes in the default display context. |
| macOS Terminal (if available) | `netstat -rn` | Numeric routing-table display; verify local help for installed version. |

Use only the command corresponding to your existing OS and tools. On macOS, `man netstat` can be consulted if available. Do not install missing commands, change settings, run route-editing commands, query arbitrary remote addresses or contact any gateway. Stop if policy prohibits inspection. A display operation is not an end-to-end network test; the commands shown here are for passive route inspection, not active probes.

Synthetic Linux-style excerpt (S, not a terminal execution):

```text
default via 192.168.1.1 dev lan0
192.168.1.0/24 dev lan0 proto kernel scope link src 192.168.1.10
```

Interpretation: the first line is an ordinary IPv4 default via G, the second a link-scope connected route in this sample. `dev` identifies the outgoing interface and `src` supplies a preferred source address in this route context. `proto kernel` denotes a route protocol identifier used here for a kernel-originated route. Exact fields differ across OS, route types and versions. Windows commonly represents prefixes with network destination and mask columns; `0.0.0.0` plus `0.0.0.0` denotes the IPv4 default. An on-link indication is not a remote gateway address. macOS tables have their own flag and interface fields; do not interpret them as Linux fields.

Record only redacted summaries such as `IPv4 default visible: yes/no/unknown`, `connected prefix length: /24`, `next hop label: gateway-A`, `context: host/VM/unknown`. Do not include real IPs, MACs, interface identifiers that reveal organization details, internal domains, VPN routes, usernames or complete route output in shared notes. If a default is absent, say only that it was not visible in the inspected context; other tables or address families may be active. Do not infer public access, NAT operation or gateway health from a display alone.

### 12.6 Evidence and learning journal

Complete entry L07 in `learning-notes.md` with:

- Concept explanation in your own words: route versus neighbor resolution versus NAT versus firewall policy.
- One on-link and one off-link drawing with IP and MAC recipients distinguished.
- One longest-prefix worksheet and one outgoing/return translation trace.
- A prediction and its result on paper, clearly labelled S; any actual read-only observation labelled O; inference labelled I and unobserved information U. If an inference is from a synthetic scenario, make that explicit.
- A misconception, corrected explanation, confidence and remaining gap.
- Your answer to the L07 mastery prompt and an independent reassessment if needed.

The lesson does not ask you to collect real NAT mappings or packet traces. Do not claim these synthetic records were observed. No cleanup is necessary for the paper activity beyond closing your own editor if desired; no new services or network configuration should have been created.

## 13. Independent practice

Attempt all tasks without copying the worked examples. Use paper only. All cases are synthetic, and assumptions are part of each task.

### Task 1 — direct or routed delivery

Host C is `192.168.10.70/26` with an ordinary connected route for `192.168.10.64/26` and a default gateway `192.168.10.65`. For each target `.90`, `.126`, `.130` (same first three octets), and `203.0.113.20`, calculate whether it matches the connected route and identify the next-hop IP. What must be resolved on the local link before a frame is sent if the cache is empty?

### Task 2 — longest-prefix challenge

Given this single applicable table, choose the route for `10.5.6.7`, `10.5.6.80`, `10.5.6.200`, `10.5.8.1`, `10.6.1.1`, and `198.51.100.20`.

| Prefix | Next hop |
|---|---|
| `0.0.0.0/0` | A |
| `10.0.0.0/8` | B |
| `10.5.0.0/16` | C |
| `10.5.6.0/24` | D |
| `10.5.6.64/26` | E |
| `10.5.6.7/32` | F |

Explain why ordering of rows is not the decision rule. How many address patterns are in the `/26` range?

### Task 3 — local ARP and remote IP

Assume C sends to `203.0.113.20` via `.65` over Ethernet. Give the target IP in the ARP request, destination MAC in the ordinary initial ARP request, the destination MAC symbol in the subsequent data frame, and the IP destination in that frame. Compare with sending directly to `.90`.

### Task 4 — IPv6 route and ND reasoning

A host has an explicitly installed on-link route for `2001:db8:5::/64` and default route via `fe80::1` on `lan0`. For `2001:db8:5::99` and `2001:db8:6::99`, choose the next-hop IP. Which protocol provides link address resolution? Why is the interface relevant to `fe80::1`? What would be missing if you knew only the host's address and `/64` but not its on-link information?

### Task 5 — frame and TTL trace

A packet with initial IPv4 TTL 48 travels through three ordinary IP forwarding routers, each decrementing by one. All links are Ethernet and no translation occurs. What TTL reaches the receiving host? How many distinct link transfers occur from source host to receiving host (ignoring switch-internal port transfers)? Do source/destination IPs change? Does a switch decrement TTL during ordinary Layer-2 bridging?

### Task 6 — reverse NAPT

A hypothetical translator uses external address `192.0.2.8` and the following records, all to the same remote `203.0.113.40:443`:

| Protocol | Inside | Outside |
|---|---|---|
| TCP | `10.2.0.10:52000` | `192.0.2.8:41010` |
| TCP | `10.2.0.11:52000` | `192.0.2.8:41011` |

Give the source and destination endpoints before and after outbound translation for the second client. Give the returning source and destination before and after reverse translation. Can the supplied table alone establish what happens to an unmatched inbound UDP packet?

### Task 7 — capacity arithmetic

A toy NAPT pool has two external IPv4 addresses, each with 50000–50499 inclusive available TCP ports. Assume exactly one unique external address-port pair per mapping, no reuse or other restrictions. Find total capacity, remaining capacity when 810 mappings exist and percent occupied. State at least two reasons actual capacity may differ.

### Task 8 — diagnose without guessing

You receive this synthetic incident note: `A connected route and IPv4 default are visible; DNS returned an address; the application's connection timed out; no packet-level or NAT telemetry is available.` Write three plausible hypotheses from different mechanisms, one piece of evidence you would request for each in an authorized environment, and two conclusions you cannot draw. Explain why changing a gateway or disabling a firewall without evidence is inappropriate.

### 13.1 Answer guide — consult only after attempting

| Task | Solution and reasoning |
|---|---|
| 1 | `/26` covers `.64`–`.127`. `.90` and `.126` are on-link in this model, so next hops are those addresses. `.130` and `203.0.113.20` use `.65`. Resolve the chosen neighbor's MAC through ARP if needed; do not resolve the remote server's MAC across routers. |
| 2 | F (`/32`), E (`/26`, range `.64`–`.127`), D (`/24`), C (`/16`), B (`/8`), A (`/0`). Longest matching prefix wins; 64 patterns in `/26`. |
| 3 | ARP target `.65`, initial broadcast MAC `ff:ff:ff:ff:ff:ff`, then gateway MAC for data; packet IP destination `203.0.113.20`. For `.90`, resolve `.90` and use its MAC; IP destination `.90`. |
| 4 | Direct `2001:db8:5::99`; off-link `fe80::1` on `lan0`. ND uses ICMPv6. Link-local address context is link-specific. Address prefix alone does not establish the on-link route. |
| 5 | 45 TTL; four links (source→R1→R2→R3→receiver); original IP endpoints remain in the stated no-NAT path; ordinary Layer-2 switch does not decrement IP TTL. |
| 6 | Outgoing `10.2.0.11:52000` → `203.0.113.40:443` becomes `192.0.2.8:41011` → same remote. Return remote → `192.0.2.8:41011` becomes remote → `10.2.0.11:52000` if allowed and mapping valid. No UDP outcome can be inferred from these TCP records alone. |
| 7 | 500 ports per address, total 1000, 190 remain, 81% occupied. Real devices differ in mapping reuse, reservations, protocol/state limits, external pools and other factors. |
| 8 | Example hypotheses: wrong/unreachable next hop (inspect approved route/neighbor evidence), policy or translator state issue (request authorized redacted egress/filtering evidence), remote service or transport path issue (request appropriate bounded diagnostic/service evidence in later labs). Cannot conclude a specific firewall block, NAT failure, remote outage or actual packet arrival solely from the note. Avoid changes until a cause is supported and authorized. |

For any error, record the misconception and retry with new numbers or a different synthetic topology. Correct answers should include assumptions and limitations, not only selected routes.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| A default gateway is the final destination of all traffic. | It is a next hop when the applicable default route wins; local/specific routes can take precedence. |
| The IP destination is replaced by the gateway address whenever traffic leaves the LAN. | Ordinary forwarding preserves the packet's destination IP; the link destination identifies the next hop. Translation is a separate mechanism. |
| A remote server's MAC is needed to send a packet across the Internet. | The sender needs a relevant local next-hop link address on Ethernet, not the remote server's MAC. |
| All hosts with the same IP prefix can definitely communicate. | Prefix match does not establish actual on-link configuration, link reachability, policy or endpoint availability. |
| A router always takes the route listed first. | In the simplified applicable-table model, it selects the longest matching prefix. |
| A lower metric on `/0` always defeats `/24`. | Prefix specificity comes first in the ordinary installed destination-based forwarding model; metrics and policy have their own context. |
| Default route means `0.0.0.0` is a server address. | `/0` is a wildcard prefix in a route, not an ordinary endpoint. |
| ARP looks up a hostname or discovers every router. | It resolves a local next-hop network address to a link-layer address in this IPv4 Ethernet context. |
| The switch MAC table and the ARP cache are the same table. | One maps MAC to forwarding ports; the other associates neighbor IP with link address/state. |
| IPv6 uses ARP and broadcast exactly like IPv4. | IPv6 uses ICMPv6 Neighbor Discovery and multicast for ordinary initial address resolution. |
| IPv6 address autoconfiguration alone proves a prefix is on-link. | On-link information and address assignment are distinct. |
| Every router performs NAT. | Routing does not require translation. |
| NAT always changes port numbers. | Basic NAT changes IP addresses; NAPT can also translate ports. Port preservation is possible. |
| NAT is a firewall or encryption mechanism. | Translation and filtering are different; NAT does not provide cryptographic protection or application authorization. |
| One public IP always supports exactly 65,536 connections. | Capacity depends on usable port pools, mapping behavior, protocols, remote endpoints, state and implementation. |
| A return path must follow the same physical route. | Routing is independently determined; a stateful translation design must still preserve necessary return translation. |
| DNS success or a route-table entry proves application availability. | They are limited observations. Transport, TLS, policy and service behavior require separate evidence. |
| A timed-out connection proves the firewall dropped it. | Multiple causes can produce a timeout. Establish evidence before assigning a root cause. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. Define a route, next hop, outgoing interface and default gateway. How do they differ?
2. For `192.168.1.10/24` with default via `.1`, predict the next hop for `.20` and `203.0.113.10` under ordinary connected/default routes.
3. Given routes `10.0.0.0/8`, `10.1.0.0/16` and `/0`, select the route for `10.1.2.3` and explain why.
4. How do an Ethernet destination MAC and IP destination differ for off-link traffic?
5. Explain ARP request/reply and the neighbor cache. How is it different from a switch forwarding database?
6. What protocol replaces ARP for IPv6, and how can IPv6 discover its default router?
7. What changes at ordinary routed hops without NAT? Which fields remain the same in the lesson's example?
8. Why does a forward route not guarantee a response?
9. Compare basic NAT and NAPT. Why do some networks use address sharing?
10. Trace `192.168.1.10:51000` to `198.51.100.5:40001` when communicating with `203.0.113.10:443`, then reverse the mapping for returning TCP traffic.
11. Can NAT replace a firewall, TLS or application authentication? Explain.
12. If an authorized route-table display shows a default route and an application times out, what has been established and what is still unknown?

### 15.2 Answer cues

| Question | Essential answer |
|---|---|
| 1 | Forwarding information; immediate IP-level target; local egress interface; next-hop router of an applicable gateway-based default route. |
| 2 | Direct `.20`; via `.1` for documentation destination. |
| 3 | `/16`, the longest matching prefix. |
| 4 | MAC targets next hop on local Ethernet; IP targets the destination in ordinary forwarding. |
| 5 | Resolve neighbor IP to link address; usable cached mappings can avoid a request; bridge database maps MAC to egress port(s). |
| 6 | ND using ICMPv6; RAs/default-router information or configured route. |
| 7 | Per-hop framing, TTL/Hop Limit, IPv4 checksum as needed; no-NAT IP endpoints remain. |
| 8 | Independent return routes, policy, service, translation and other delivery conditions matter. |
| 9 | Address translation versus address/transport identifier translation; sharing limited external IPv4 addresses is one common motivation. |
| 10 | Outgoing source changes to `.5:40001`, remote unchanged; permitted return destination changes from `.5:40001` to `.10:51000`. |
| 11 | No; translation does not itself provide security policy, encryption, peer authentication or app permissions. |
| 12 | Reported default exists in the inspected context. Neighbor reachability, upstream forwarding, NAT, policy, transport and application health remain unverified. |

### 15.3 Lesson mastery gate

Suggested self-assessment: at least 10 of 12 complete correct answers; retry each missed concept with a different example. This is a proposed lesson checkpoint, not a replacement for the module's assessment or project acceptance criteria. Regardless of numerical score, independently demonstrate each of the following:

- [ ] Draw a LAN, switch, gateway and remote network without confusing their roles.
- [ ] Calculate connected prefix membership and distinguish direct and routed delivery.
- [ ] Read an ordinary routing table and choose the longest matching prefix, including `/0` and `/32`.
- [ ] Identify the next-hop IP, local MAC target and packet IP destination in both paths.
- [ ] Explain IPv4 ARP and IPv6 ND and distinguish their caches from switching tables.
- [ ] Explain IPv6 default-router discovery and the importance of explicit on-link information.
- [ ] Trace link-frame changes and TTL/Hop Limit across multiple routers; explain independent return routing.
- [ ] Trace outgoing and returning NAPT records for two clients and distinguish translation from firewall policy.
- [ ] Complete the guided and independent tasks, including capacity arithmetic, with correct assumptions and honest evidence labels.
- [ ] Diagnose a supplied failure by separating observation, hypotheses, unknowns and authorized next steps.

Remediation: revisit lesson 05 and sections 3–5 for prefix errors; lessons 02–04 and sections 6–8 for frame and next-hop errors; sections 9–10 for translation errors; sections 11–12 for diagnostic and evidence errors. Complete the L07 journal before advancing. Optional local inspection being unavailable does not prevent the paper-based theory checkpoint; it does not waive live evidence requirements of later labs. Never report mastery simply because you read the lesson.

## 16. Summary and next learning boundary

A network route selects a forwarding action for a destination. In an ordinary Ethernet LAN, an on-link destination is its own next-hop IP; an off-link destination may be forwarded to a gateway. The applicable default route is a fallback, and the longest matching prefix is preferred in the simple destination-based model. IPv4 ARP and IPv6 Neighbor Discovery provide link-layer address resolution for the selected neighbor where needed. A remote server's MAC is not required at the originating Ethernet link.

Routers forward IP packets across links and update lifetime fields. NAT is a separate translation operation. Traditional NAPT may change a source address and transport port on outbound packets, track mappings and reverse the translation for permitted returning traffic. Routing can work without NAT. Neither translation nor a successful route lookup proves security or application availability.

Finish L07 in `learning-notes.md`: include both next-hop diagrams, the route-selection worksheet, the two-direction NAT trace, a corrected misconception and your closed-notes mastery answer.

**Next theoretical lesson:** `08-dhcp-and-network-configuration.md`. It explains how hosts can obtain IP addresses, prefixes, router and resolver information, lease lifecycle, and IPv6 configuration differences. Do not change leases, gateway settings or other network configuration in this lesson. Dynamic routing protocol implementation, route editing, NAT setup, firewall administration, active packet capture and cloud network deployment remain later topics.
