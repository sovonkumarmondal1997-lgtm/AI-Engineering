# 03 — Switches, Routers and Access Points

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `03-switches-routers-and-access-points.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** When a computer sends information, how do intermediate network devices decide where to send it next, and what changes when the intended recipient belongs to another network?

**Study method:** Predict → draw → trace → explain → practise independently → correct misconceptions. Record your reasoning in L03 of `learning-notes.md`. All addresses, device tables, paths and results in this lesson are synthetic teaching examples. This lesson requires paper or an existing text editor only. It is not a network configuration exercise.

## 1. Learning objectives and prerequisite readiness

After completing this lesson, you should be able to:

- Distinguish a Layer-2 switch, a bridge, an IP router and a wireless access point (AP) by their functions rather than appearance.
- Explain how a learning switch associates source MAC addresses with ingress ports and uses destination MAC addresses for forwarding.
- Predict known unicast, unknown unicast, broadcast and same-port filtering in a simple switched network.
- Explain why forwarding databases age and why a learned MAC-to-port entry is not an authentication record.
- Explain how a router uses a destination IP address and route information to choose an outgoing interface and next hop.
- Distinguish local delivery, routed delivery, a next hop and a default gateway.
- Trace source and destination MAC addresses and IP addresses across two Ethernet networks without confusing routing with address translation.
- Explain how a wireless AP connects associated clients to a wired network in a common bridged deployment.
- Recognize an integrated home router and a multilayer switch as devices that perform several roles.
- Diagnose hypothetical link, switching, wireless and routing failures using evidence and explicitly stated assumptions.
- Apply these mental models to enterprise networks, virtual networking, cloud subnets and AI infrastructure.

### 1.1 Readiness check

| Upstream material | Knowledge you need |
|---|---|
| `01-networks-lan-wan-and-internet.md` | Hosts, nodes, LAN, WAN, links, packet switching, Internet versus Web. |
| `02-ethernet-wifi-network-interface-and-mac-address.md` | Frames, MAC addresses, network interfaces, Ethernet, Wi-Fi association, physical and logical links. |
| Earlier computer fundamentals | Binary and hexadecimal notation, bytes, hardware/software distinctions. |

Before proceeding, answer four questions without looking at the answers:

1. What is a network interface?
2. What does a destination MAC address identify in a normal Ethernet frame?
3. Does Wi-Fi association prove Internet access?
4. Is the Internet the same as the Web?

**Answer cues:** An interface is a point of attachment to a network exposed by hardware or software. A destination MAC identifies the intended local link-layer recipient or group. Wi-Fi association alone does not prove IP reachability or Internet access. The Web is an application system using the Internet; the Internet is the underlying interconnection of networks.

No subnetting expertise is required. The examples introduce IP addresses and prefixes as labels; lesson 05 develops their mathematics. Lesson 04 develops the formal layer model and encapsulation; lesson 07 develops routing, gateway and NAT reasoning. Do not attempt to configure networking equipment as part of this lesson.

## 2. Why intermediate networking devices exist

Imagine two computers, A and B. Their applications want to communicate. With an appropriate direct link and compatible configuration, they may exchange data without an intermediate device.

```text
Computer A                       Computer B
[interface A] ---- local link ---- [interface B]
```

Now imagine an office with twenty computers, printers, servers and mobile devices. Dedicated direct links between every pair of computers are rarely practical. Instead, intermediate devices provide shared connectivity and make decisions about forwarding traffic.

```text
Computer A ----+
Computer B ----+---- [Switch] ---- Server
Computer D ----+
```

This is a simplified wired star topology: devices attach to a central switch. If a different building or network must be reached, routers may join the separate IP networks. If a laptop needs wireless access, an AP provides a wireless attachment point.

### 2.1 Physical boxes versus logical roles

The three primary roles answer different questions:

| Role | Main question it answers |
|---|---|
| Layer-2 switch | Which eligible local port should carry this frame? |
| IP router | Which outgoing interface and next hop should carry this IP packet? |
| Wireless access point | How can wireless stations participate in the network? |

A **bridge** joins link-layer segments into a bridged network. An Ethernet switch is commonly a multiport bridge. A **multilayer switch** can also perform IP routing. A consumer Wi-Fi router often combines a router, Ethernet switch and wireless AP. Therefore, identify the operation, not merely the label printed on a device.

### 2.2 Scale intuition — a worked calculation

Suppose five hosts require a separate direct cable between every unordered pair in an imaginary full mesh, with no intermediate device.

```text
Number of links = n × (n - 1) / 2
                 = 5 × 4 / 2
                 = 10 links
```

Why divide by two? Counting four other hosts for each of five hosts counts each link twice. With a simple central star, five host-to-switch links are sufficient for attachment to that switch. A six-port or larger device would also leave room for an uplink, if one is needed. A star introduces dependence on its central switch; redundancy is a later engineering consideration. This calculation is a topology comparison, not a guarantee of throughput, reliability or required commercial equipment.

## 3. Layer-2 switches and bridges

A typical Ethernet Layer-2 switch accepts frames from its attached links and forwards them to appropriate ports within the bridged network. Here, Layer 2 means the local data-link function. The formal model follows in lesson 04.

### 3.1 What is a switch port?

A switch port is an interface through which the device receives and transmits network traffic. It can be a physical Ethernet interface or a logical interface in a virtual switching implementation. Do not confuse this meaning of port with a TCP or UDP port number, which is introduced in lesson 11.

```text
Host A ---- p1 [           ] p2 ---- Host B
               [  Switch S ]
Host D ---- p3 [           ] p4 ---- Uplink (optional)
```

When a frame enters p1, p1 is the ingress port for that frame. When it leaves p2, p2 is its egress port. The same port can be ingress for one frame and egress for another.

A bridge can connect more than one link segment into a common logical Layer-2 network. It need not have only two ports. In everyday usage, switches often have many ports and dedicated forwarding hardware; software bridges can perform equivalent forwarding functions inside an operating system or hypervisor. These are implementation differences, not fundamentally different addressing principles.

### 3.2 What is a forwarding database?

A forwarding database (FDB), often called a MAC address table, holds associations between MAC addresses and forwarding ports within a particular Layer-2 forwarding context.

Example, for one simple bridged network:

| Learned MAC address | Port |
|---|---|
| `02:00:00:00:00:0A` | p1 |
| `02:00:00:00:00:0B` | p2 |
| `02:00:00:00:00:0D` | p3 |

These are illustrative locally administered unicast addresses. The table means that the switch has learned where to forward frames for those addresses under the assumed topology. It does not contain users' names, passwords, application sessions or a complete Internet route.

A port can lead to many addresses if a second switch or a bridged AP is connected behind it. The table is not necessarily one entry per physical cable. A switch's own management address, if configured, is separate from the addresses learned for forwarding user traffic.

### 3.3 How the switch learns and forwards internally

For a basic learning bridge with all relevant ports enabled, a received valid frame is processed approximately as follows:

1. Identify the ingress port and the Layer-2 forwarding context.
2. Inspect the frame's source and destination MAC addresses.
3. For an eligible individual source address, learn or refresh the source-MAC-to-ingress-port association.
4. Classify the destination address and look it up if it is an individual destination.
5. Select the eligible egress port or ports according to the forwarding rules and policy.
6. Schedule the frame for transmission, subject to port availability, buffering, contention and other controls.

The key rule is **learn from the source; forward using the destination.** The source provides evidence of where the sender's traffic entered. The destination tells the switch which recipient the frame is intended to reach. Receiving a frame destined to an unknown address does not by itself teach the switch where that destination lives.

Many hardware switches implement these operations in specialized forwarding circuitry; software switches may perform the lookups in host software or offload them. No knowledge of hardware table designs is required here.

### 3.4 Four forwarding cases

Assume ordinary data forwarding in one loop-free bridged network, no special filtering, no port isolation, and no mirroring.

| Frame destination | What the switch ordinarily does |
|---|---|
| Known individual/unicast address on another eligible port | Forwards towards that port. |
| Unknown individual/unicast address | Replicates the frame towards other eligible ports in the relevant Layer-2 domain. This is unknown-unicast flooding. |
| Ethernet broadcast `FF:FF:FF:FF:FF:FF` | Replicates to other eligible ports in that broadcast domain. |
| Known individual/unicast address on the ingress port itself | Ordinarily filters it rather than sending it back on the same port. |

Multicast is a separate category: group delivery may be flooded or constrained using group forwarding information and policy. This lesson does not model those algorithms.

The word *eligible* matters. Real equipment may restrict forwarding because of port state, logical segmentation, security controls or explicit configuration. A frame with a known destination may be dropped if that destination is not reachable through an eligible egress. The basic model is not a promise that every switch always behaves identically.

Flooding is a forwarding action, not an address type. An unknown unicast frame retains its unicast destination. Flooding it does not convert its destination to broadcast. Other receiving hosts normally do not deliver such a frame to an ordinary application as their own traffic.

### 3.5 Dynamic learning, ageing and movement

A switch's learned associations can change. A host may move, a virtual machine may migrate, a device may use a different MAC address, or a link may fail. Dynamic entries are generally refreshed by eligible source traffic and expire or are removed according to implementation and configuration. Static entries and policy-controlled learning are possible.

Example: if address A was learned at p1 and the switch subsequently receives eligible frames with source A at p4, it may update A's association to p4. This observation alone cannot distinguish legitimate movement from a misconfiguration or spoofing. Exact ageing times, movement policies and failure handling are implementation-specific.

### 3.6 Broadcast domains and loops

A broadcast domain is the logical Layer-2 area in which ordinary link broadcasts can be propagated under the applicable forwarding policy. A VLAN (virtual local area network) can separate logical Layer-2 domains on shared switching hardware. An IP subnet is instead an address-prefix concept; in simple designs one subnet is associated with one VLAN, but the two terms are not synonyms.

A normal IP router does not bridge ordinary Ethernet broadcasts between its routed interfaces. It may support explicit relays or special forwarding features, but that is outside this lesson.

Redundant Layer-2 links can create forwarding loops if not controlled. Copies of flooded frames can circulate, consuming bandwidth and destabilizing MAC learning. Loop-prevention mechanisms such as Spanning Tree exist. Do not create or test actual loops; their configuration is deferred to advanced networking.

### 3.7 Switch versus hub awareness

A traditional repeater hub repeats signals across its ports without a destination-based forwarding lookup. A learning switch makes frame forwarding decisions. Most contemporary wired switched links operate full-duplex, but this does not eliminate output queue congestion, drops or physical transmission problems. A switch is not an encryption or access-authorization mechanism merely because it normally directs known unicast frames to one port.

## 4. Worked switch-forwarding trace

Use the following isolated hypothetical network throughout this section.

```text
A (MAC A) ---- p1 +---------+ p2 ---- B (MAC B)
                  | Switch S|
D (MAC D) ---- p3 +---------+
```

| Host | Synthetic MAC |
|---|---|
| A | `02:00:00:00:00:0A` |
| B | `02:00:00:00:00:0B` |
| D | `02:00:00:00:00:0D` |

Assumptions: all three ports are eligible, the FDB starts empty, frames are valid, no entries expire during the sequence, and the sending hosts already know the relevant destination MAC addresses. Address resolution is deliberately omitted so the learning algorithm can be studied in isolation.

### Step 1 — A sends an individual frame to B

```text
A ---> p1 [ S ] p2 ---> B (intended recipient)
            |
            p3 ---> D (copy; destination is still B)
```

S learns A at p1. B is not in the FDB, so S floods to p2 and p3. The frame remains addressed to B. D is not thereby added to the FDB; no frame with source D has arrived.

FDB after step 1: `A → p1`.

### Step 2 — B replies to A

```text
A <--- p1 [ S ] p2 <--- B
            |
            p3 (no copy in this model)
```

S learns B at p2. A is already known at p1, so the return frame is sent there.

FDB after step 2: `A → p1, B → p2`.

### Step 3 — D sends to B

S learns D at p3 and looks up B. The frame goes to p2 only.

FDB after step 3: `A → p1, B → p2, D → p3`.

### Step 4 — A sends to B again

S refreshes A's association. B is known at p2, so only p2 receives an outgoing copy.

### Step 5 — B sends a broadcast frame

S refreshes B at p2 and sends a copy to p1 and p3. This is broadcast delivery, even though every host's individual MAC is already learned.

| Step | Ingress | Source | Destination | Egress ports | FDB afterwards |
|---|---|---|---|---|---|
| 1 | p1 | A | B | p2, p3 | A:p1 |
| 2 | p2 | B | A | p1 | A:p1, B:p2 |
| 3 | p3 | D | B | p2 | A:p1, B:p2, D:p3 |
| 4 | p1 | A | B | p2 | A:p1, B:p2, D:p3 |
| 5 | p2 | B | Broadcast | p1, p3 | A:p1, B:p2, D:p3 |

### 4.1 Worked calculation — outgoing copies

In step 1, two outgoing copies are transmitted by S. In step 4, one outgoing copy is transmitted by S. For a synthetic frame of 1,000 bytes counted at the same frame boundary, the respective amounts across all outgoing switch ports are 2,000 bytes and 1,000 bytes. The sender still transmits only one original frame on its own link in each step. The count excludes other frames, physical overhead, queueing, retransmissions and time. It is not a measurement of actual switch performance.

### 4.2 Extension — two addresses behind one port

Suppose p3 leads to another switch, which connects D and E. S can learn both D and E at p3. If S receives a valid frame from D towards E on p3, and E is already learned there, S normally filters the frame instead of sending it back through p3. The downstream switch is responsible for delivering it within its own local topology. This is one reason an FDB entry is a next forwarding direction, not a map of the entire physical path.

## 5. Routers — connecting IP networks

An IP router forwards packets between IP networks according to its forwarding information and applicable policy. Unlike the basic Layer-2 switch, its key lookup is based on the destination IP address.

### 5.1 A first look at IP addresses and subnets

An IP address is a network-layer address. A subnet prefix describes a range of addresses sharing leading bits. For this lesson only, treat `192.168.10.0/24` and `192.168.20.0/24` as two different address groups. A `/24` prefix means the leading 24 bits of an IPv4 address specify that range. Lesson 05 explains how to calculate membership and special addresses.

```text
LAN X: 192.168.10.0/24      LAN Y: 192.168.20.0/24

A ---- Switch X ---- [ R ] ---- Switch Y ---- C
                      X Y
```

Router R has a logical interface in each of these networks. The interface on X has an IP address appropriate to X; the interface on Y has an IP address appropriate to Y. A router can have many logical interfaces, including virtual ones, and these need not correspond one-to-one with physical ports.

### 5.2 Route, next hop and default gateway

- **Route:** Information used to forward packets for an IP destination or prefix, commonly including an outgoing interface and, when needed, a next-hop IP address.
- **Next hop:** The next IP node to which a packet should be delivered at the current forwarding step. On a directly connected network, it can be the final destination itself.
- **Default route:** A fallback route used when no more specific applicable route is selected. In IPv4, its conventional prefix notation is `0.0.0.0/0`.
- **Default gateway:** The router used as the next hop for a host's default route in a common configuration. A host can have multiple or no default routes; an on-link destination generally does not need the default gateway.

A gateway is not necessarily an Internet service. A router can connect two completely offline private networks.

### 5.3 How a router forwards a packet internally

For an ordinary unicast IP packet being routed between Ethernet interfaces, with no NAT or tunnel, the simplified sequence is:

1. Receive a frame on an interface and process its link-layer envelope.
2. Determine whether the IP packet is for local delivery to the router or should be forwarded.
3. Validate forwarding conditions, including the packet's lifetime field and applicable policy.
4. Select an applicable route using the destination IP address. Ordinary destination-based forwarding prefers the most specific matching prefix; other policy and tie-breaking rules may apply.
5. Determine the outgoing interface and next-hop IP address.
6. Determine the link-layer address needed for the next-hop delivery, if the link uses such addressing.
7. Forward with the appropriate outgoing link framing and IP forwarding updates, or drop/report a failure when forwarding cannot proceed.

For IPv4, ordinary forwarding decrements the Time to Live (TTL) and updates the IPv4 header checksum accordingly. IPv6 has a Hop Limit instead and no equivalent base-header checksum. These lifetime mechanisms prevent indefinitely circulating routed packets. A packet cannot be forwarded normally when its remaining lifetime is exhausted. Details follow in the addressing and routing lessons.

The router may maintain routes based on directly attached networks, administrator-provided configuration or routing protocols. The control plane is concerned with establishing forwarding information; the data plane applies it to traffic. At this level, distinguish the two tasks without learning routing protocols or configuring them.

### 5.4 A sample route table

Assume R has two directly attached networks and an optional uplink. The following is a synthetic, simplified view of forwarding information, not output from a specific OS or router.

| Destination prefix | Next hop | Outgoing interface |
|---|---|---|
| `192.168.10.0/24` | Directly connected | X |
| `192.168.20.0/24` | Directly connected | Y |
| `192.168.30.0/24` | `192.168.99.2` | U |
| `192.168.99.0/24` | Directly connected | U |
| `0.0.0.0/0` | `192.168.99.1` | U |

Assume U has address `192.168.99.10/24`, the two next-hop addresses are reachable there, and all routes are installed and eligible.

| Packet destination | Selected route | Decision |
|---|---|---|
| `192.168.20.30` | `192.168.20.0/24` | Send via Y directly toward the destination. |
| `192.168.30.40` | `192.168.30.0/24` | Send via U toward `192.168.99.2`. |
| `203.0.113.50` | `0.0.0.0/0` | Send via U toward `192.168.99.1`. |

The last IP is a documentation example, not an endpoint to contact. A selected route indicates the next forwarding decision; it does not prove the next hop or final service is reachable. If no applicable route exists, forwarding cannot proceed by this normal mechanism; a drop and possibly an error response may result. Even if a route is present, policy, neighbor resolution, link state or downstream failures can prevent successful delivery.

### 5.5 Two different tables, two different questions

| Feature | Switch FDB | Router forwarding information |
|---|---|---|
| Primary lookup in this lesson | Destination MAC | Destination IP/prefix |
| Association | MAC → forwarding port/context | Prefix → outgoing interface/next hop |
| Learning or population | Often passive source MAC learning | Directly connected, static or dynamically determined routes |
| Ordinary miss behavior | Unknown unicast may flood within the domain | Less specific matching route may be used; otherwise cannot forward |
| Scope | Bridged local network | Between IP networks |

There is also a **neighbor table/cache** in IP-capable hosts and routers. On Ethernet, it associates a next-hop IP address with the relevant link-layer address. IPv4 commonly uses ARP (Address Resolution Protocol), while IPv6 uses Neighbor Discovery. These tables are not substitutes for the switch FDB or the routing table. ARP and Neighbor Discovery mechanisms will be developed further in lesson 07.

## 6. Wireless access points

A wireless access point provides a point of attachment for wireless stations (clients) in an infrastructure Wi-Fi network. In a common standalone bridged setup, it connects wireless clients to a wired LAN.

```text
Laptop W   ))))
                )) [ Wireless AP ] ---- Ethernet ---- [Switch] ---- Server B
Phone P    ))))
```

`))))` represents a wireless link. It is not an Ethernet cable. A client uses Wi-Fi procedures to associate with the AP and satisfy the configured wireless access requirements. The AP then participates in forwarding data between the wireless side and the appropriate network attachment, subject to policy.

### 6.1 The internal role of an AP

In the simple bridged architecture:

1. A station sends a Wi-Fi frame using the appropriate wireless link rules.
2. The AP receives and processes it, including applicable wireless protection and link-layer handling.
3. For eligible bridged traffic, the AP forwards the carried data towards its wired or other network attachment using the corresponding link framing.
4. Downstream wired switches make ordinary forwarding decisions.
5. Return traffic is processed by the AP and delivered over the wireless link when permitted.

Ethernet and Wi-Fi have different frame formats; a Wi-Fi data frame may carry additional addressing fields. Do not copy a two-address Ethernet drawing as a literal Wi-Fi header. For this lesson, the important point is that a common AP can bridge traffic between different link technologies without necessarily routing IP packets or translating addresses.

Some enterprise APs tunnel client traffic to a controller, some use wireless backhaul, and some integrate routing or other services. These are alternative implementations. The simple bridged AP diagram is an explicit assumption, not a description of every AP.

### 6.2 What an AP does not guarantee

An associated client might lack usable IP configuration, the AP's uplink may be unavailable, a policy may isolate clients, or a destination service may be down. Signal strength and association status do not establish end-to-end service health. A wireless access password is not permission to access all applications on the network.

### 6.3 AP, router and extender differences

An AP provides wireless access; a router connects IP networks. A wireless repeater or mesh node may extend wireless coverage using a wireless backhaul, and devices can combine these roles. A single SSID (network name) does not by itself establish a single IP subnet or a particular bridging architecture. Hardware selection, roaming and radio planning belong to later topics.

## 7. Integrated home router and multilayer devices

A typical consumer home networking box sold as a Wi-Fi router can contain several logical functions:

```text
                 One physical device (illustrative)
        +---------------------------------------------+
Phone ))| Wireless AP ----+                           |
        |                 |                           |
PC -----| LAN switch -----+---- LAN IP interface      |
        |                              |              |
        |                         IP router           |
        |                              |              |
        |                         WAN interface       |
        +------------------------------|--------------+
                                       |
                                upstream network
```

A LAN-side frame from PC to another local host may be switched or bridged without traversing the IP routing function. An IP packet to a remote network may traverse the routing function. A home box may additionally provide DHCP, DNS forwarding, NAT and firewall policy. Each is a distinct function, not an inherent consequence of switching or routing. A modem or optical network terminal can also be integrated or separate, depending on the service.

A Layer-3 or multilayer switch may switch local frames and route packets across IP subnets on the same physical chassis. A cloud virtual router or software bridge can perform similar logical functions without a dedicated physical box assigned to the user. Identify the forwarding role at each boundary.

| Question | Correct reasoning |
|---|---|
| Is a device with antennas always a router? | No; it may be an AP, extender or integrated device. |
| Does every switch route IP traffic? | No; a basic Layer-2 switch does not. Multilayer devices can. |
| Must routers translate IP addresses? | No. Ordinary IP forwarding and NAT are distinct. |
| Does a router require the public Internet? | No. It can join private networks. |

## 8. Integrated worked example — same-network and cross-network paths

This is the main exercise for lesson 03. All addresses are invented. No networking commands or real network traffic are required.

```text
                         LAN X: 192.168.10.0/24

 A (wired) ---- p1 +----------+ p3 ---- AP )))) W (wireless)
                   | Switch X |
 B (wired) ---- p2 +----------+ p4 ---- R:X
                                        |
                                    [Router R]
                                        |
                                       R:Y
                                        |
                                   [Switch Y] ---- C (wired)

                         LAN Y: 192.168.20.0/24
```

| Interface | IP address | MAC label | Example MAC |
|---|---|---|---|
| A | `192.168.10.10/24` | MA | `02:00:00:00:10:0A` |
| B | `192.168.10.20/24` | MB | `02:00:00:00:10:0B` |
| W | `192.168.10.40/24` | MW | `02:00:00:00:10:0D` |
| R:X | `192.168.10.1/24` | MRX | `02:00:00:00:10:01` |
| R:Y | `192.168.20.1/24` | MRY | `02:00:00:00:20:01` |
| C | `192.168.20.30/24` | MC | `02:00:00:00:20:0C` |

Assumptions: one bridged domain per LAN, W uses the AP's ordinary bridged wireless access, no client isolation, correct endpoint configurations and routes, no NAT/tunnel, no filtering or loss, and required neighbor and FDB entries already known. A, B and W have R:X as their default gateway; C uses R:Y. The AP's management and radio MAC addresses are omitted because the Ethernet trace does not require them. Every IP packet discussed here is ordinary IPv4 unicast data traffic, not a control message.

### 8.1 Scenario A — A sends to B in the same subnet

A determines that B is directly reachable on its local IP network under the assumed configuration. It uses MB for local Ethernet delivery (obtained earlier through address resolution or another valid mechanism).

```text
A -- Ethernet frame (MA → MB) --> Switch X --> B
         carried IP packet: 192.168.10.10 → 192.168.10.20
```

Switch X uses MB to choose p2. R is not a forwarding hop in this scenario. The packet does not need to travel through the ISP or public Internet. If the FDB were initially empty, a copy might be flooded toward R:X; that would not make R the intended recipient or an IP forwarding hop.

### 8.2 Scenario B — A sends to C in another subnet

A uses its route information to select R:X as next hop. A needs the MAC address MRX, not MC, to send across LAN X. The final IP destination remains C.

```text
LAN X: A -- [MA → MRX] --> Switch X --> R:X
           IP: 192.168.10.10 → 192.168.20.30

R: receives LAN X frame, performs IP forwarding decision
   chooses directly attached LAN Y; updates IPv4 TTL/checksum

LAN Y: R:Y -- [MRY → MC] --> Switch Y --> C
             IP: 192.168.10.10 → 192.168.20.30
```

| Observation point | Ethernet source | Ethernet destination | IP source | IP destination |
|---|---|---|---|---|
| A to Switch X | MA | MRX | `192.168.10.10` | `192.168.20.30` |
| Switch X to R:X | MA | MRX | `192.168.10.10` | `192.168.20.30` |
| R:Y to Switch Y | MRY | MC | `192.168.10.10` | `192.168.20.30` |
| Switch Y to C | MRY | MC | `192.168.10.10` | `192.168.20.30` |

The ordinary switches do not replace the endpoint source/destination MAC fields in this simple Ethernet scenario. R constructs the outgoing link-layer envelope for LAN Y. The source/destination IP addresses are unchanged because we explicitly assume no address translation. The IP header is not entirely unchanged: TTL and its IPv4 checksum are updated by routing.

### 8.3 Return traffic from C to A

C independently chooses R:Y as its next hop. It uses MC → MRY on LAN Y. R chooses X and forwards with MRX → MA on LAN X. The IP source is now C and the IP destination is A. There is no general guarantee that forward and reverse paths in larger networks are identical; this is the result for our two-subnet topology.

### 8.4 Scenario C — W sends to B

W is attached to the same logical LAN as B in this particular design. W sends over the Wi-Fi link to the AP. The AP bridges eligible traffic onto Ethernet. Switch X uses MB to choose p2. A conventional bridged deployment can retain the client's logical MAC identity on the wired side; the wireless header is not identical to the Ethernet header.

```text
W )))) AP ---- Switch X ---- B
       wireless / wired       same logical LAN
```

The IP routing function is not required for this local delivery under the assumptions. If W belonged to a separate routed guest subnet instead, a routing and policy decision would be required. If client isolation were enabled, a local delivery could be denied despite association.

### 8.5 Worked lifetime example

Assume A sends an IPv4 packet with TTL 64. Switch X forwards it locally; its TTL remains 64. R performs one ordinary forwarding hop, so in this simplified example the outgoing packet has TTL 63. Switch Y does not reduce it merely by bridging the frame.

```text
Initial TTL:                   64
After one ordinary IP hop:     63
After the following L2 switch: 63
```

This is a hypothetical header calculation, not an observed packet capture. TTL is not a count of Ethernet cables or switch ports, and exact initial TTL values depend on the sender. Lesson 04 develops the headers and lesson 07 develops routing further.

## 9. Engineering considerations and trade-offs

### 9.1 Choosing the appropriate role

| Requirement | Appropriate logical role | Important limitation |
|---|---|---|
| Connect more wired hosts in an existing LAN | Layer-2 switch | Does not automatically create usable IP configurations. |
| Join two distinct IP subnets | Router or multilayer switching function | Routes and policy must permit delivery, including any necessary return path. |
| Provide wireless client attachment | AP | Coverage, interference, authentication and uplink matter. |
| Keep groups in separate local forwarding domains | Segmented switching, with appropriate routed boundaries if interconnection is required | Segmentation does not replace application authorization. |

### 9.2 Performance intuition

A switch has finite internal forwarding capacity and finite output capacity. A router has finite forwarding and queueing resources. An AP must share radio airtime among eligible transmissions. Having more ports or more antennas does not alone guarantee greater application throughput.

Suppose two hosts each offer 80 Mbit/s of traffic towards a single 100 Mbit/s outgoing Ethernet link, ignoring overhead and assuming sustained simultaneous demand. Total offered load is 160 Mbit/s; the link can serve at most 100 Mbit/s under this idealized model. The excess offered load is 60 Mbit/s. If the demand persists, finite buffers may fill, delays may increase or traffic may be dropped; congestion control and traffic policy may alter the demand. This is arithmetic illustrating a bottleneck, not an observed benchmark or a promise about individual flows. Lesson 14 develops performance measurement.

### 9.3 Reliability and security

A central switch, router or AP can be a failure domain. Redundancy may reduce some single-device failures but introduces coordination complexity. Network boundaries can help enforce access policy, but a route or a MAC table entry is not a proof of authorization. Encryption, identity, firewall policy, monitoring and application controls address different risks. Do not redesign a network solely because a hypothetical path fails.

## 10. Evidence-based troubleshooting foundations

Use the method: **scope the symptom → identify the last independently confirmed boundary → list plausible hypotheses → select the least invasive permitted observation → update the hypothesis.** Never confuse a plausible explanation with a verified root cause.

| Synthetic symptom | Plausible causes | Safe next observation or question | What is not established |
|---|---|---|---|
| A has no link indication | Adapter, cable, port state, disabled interface | Inspect own device's status using existing read-only settings, if authorized | Switch is broken |
| A reaches B but not C | Route/gateway, policy, next-hop reachability, remote service, return path | Compare known local success with a supplied route/configuration record | Internet is entirely unavailable |
| W associates but cannot access B | IP configuration, client isolation, AP uplink, server policy | Examine supplied wireless and IP configuration evidence | AP radio has failed |
| W fails but wired A reaches the same service | Wireless access/association, AP path, different policy or client configuration | Compare the two hypothetical paths and their assumptions | All wired infrastructure is healthy |
| MAC table has several entries on p3 | Downstream bridge, AP or shared logical attachment | Compare authorized topology and supplied FDB record | An intrusion or duplicate MAC has occurred |
| Known local peer is unreachable | Destination host, link, local isolation, stale entries, higher-layer issue | Check scope, compare known valid configuration and supplied symptoms | The FDB must be wrong |

A switch port LED, a Wi-Fi icon, a route entry, an AP association list and a service response answer different questions. None alone proves full application health. A client may not have direct visibility into intermediate infrastructure. If switch/router administrative evidence is unavailable, record it as unavailable rather than attempting access or inventing a table.

Do not unplug cables, change Wi-Fi settings, restart equipment, introduce loops, scan networks, open router management pages or log into an administrator interface to perform this lesson. Actual command-line observations are developed in later authorized laboratories.

## 11. Industry applications

| Engineering environment | How the lesson applies |
|---|---|
| Office and home networks | Distinguish wired LAN access, wireless access and routed upstream connectivity. |
| Data centers | Ethernet switches carry local and fabric traffic; routed boundaries determine paths between IP networks. Specialized data-center fabrics are later material. |
| Cloud computing | Virtual networks use logical attachments, IP prefixes and route policies. A cloud subnet should not be assumed to behave exactly like a physical Ethernet broadcast domain. |
| Container and VM platforms | A virtual interface may connect to a software bridge or routed network. Host networking implementations and policies determine actual reachability. |
| Backend and distributed systems | A service may be healthy on a local network but unreachable from another network due to routing or access boundaries. |
| AI and MLOps | Model-serving endpoints, data pipelines and inference clients depend on correct connectivity between workloads. A network problem is not automatically a model problem. |
| Enterprise wireless access | AP availability, client association, uplink and network policy must be evaluated separately. |

Example: an AI engineer has a workstation, a private model server and a data storage service in another subnet. They should draw the client-to-model and model-to-storage paths separately. Local workstation connectivity cannot establish that the model server can reach its data service. The networking team may own the routes; the ML team may own service health. Evidence and ownership help avoid arbitrary configuration changes.

## 12. Guided practical activity — trace a synthetic network on paper

**Purpose:** Practise both device-role selection and frame/packet reasoning without touching live infrastructure.

**Tools:** Paper and pen or an existing plain-text editor. No network access, router login, installations, elevated privileges, external accounts or equipment purchases required.

**Safety:** Use the synthetic addresses from section 8 only as written labels. Do not attempt to contact them. Do not record real IP/MAC addresses, device identifiers, SSIDs or organization topology. If you optionally observe your own computer's existing connection-status screen, keep it read-only and record only a generic label such as `wired link reported active`. No live observation is needed to complete this paper exercise.

### Part A — build the diagram

1. Draw A and B connected to Switch X.
2. Add AP and wireless W, and connect AP to Switch X.
3. Add R:X and R:Y, Switch Y and C. Draw a boundary separating LAN X and LAN Y at the router.
4. Label Ethernet links, wireless link, switch port numbers and router interfaces.
5. Write the IP and MAC labels from section 8 beside their corresponding interfaces.

**Expected result:** A diagram with two distinct IP networks, a wireless access path and a routed boundary. No IP routing function is placed inside the simple Switch X or standalone AP.

### Part B — simulate source learning

Use an empty table for Switch X with four eligible ports: p1=A, p2=B, p3=AP, p4=R:X. Use synthetic Ethernet frames already constructed with known intended destination MACs. Do not simulate actual ARP traffic here.

| Event | Frame source | Frame destination | Ingress |
|---|---|---|---|
| 1 | MA | MB | p1 |
| 2 | MB | MA | p2 |
| 3 | MW | MA | p3 |
| 4 | MA | MRX | p1 |
| 5 | MRX | MA | p4 |
| 6 | MA | MRX | p1 |

For each event, predict which FDB entry changes, whether the destination is known, and the egress ports. Record the resulting FDB after each event.

**Expected result under the stated model:** event 1 floods p2,p3,p4; event 2 goes to p1; event 3 goes to p1; event 4 floods p2,p3,p4 because MRX has not yet appeared as source; event 5 goes to p1; event 6 goes to p4. Final FDB: MA:p1, MB:p2, MW:p3, MRX:p4. No aging or policy changes are assumed. Treat these as simulated results, not network observations.

### Part C — trace the destination

For A → B and A → C, draw arrows and write the source and destination Ethernet MAC labels and IP addresses on each Ethernet link. Repeat for C → A. Explain which function makes each decision and why the remote destination MAC is not used for the first Ethernet hop in the routed case. Use section 8 to check your work only after predicting.

### Part D — investigate a hypothetical failure

Suppose the supplied scenario says A and B communicate normally, W has associated, and A cannot reach C's application. List at least three distinct hypotheses. For each, write what evidence would support it, what would contradict it, and what remains unknown. Do not diagnose a faulty router merely from these symptoms.

**Evidence for learning-notes.md (L03):** your diagrams, table, forwarding explanation, hypotheses and one corrected misconception. Label synthetic inputs and outcomes **S**; label any actual permitted read-only observation **O**, a conclusion drawn from evidence **I**, and missing evidence **U**. A paper simulation is not a live infrastructure test.

## 13. Independent practice

Complete these without looking at the worked solutions. The exercises use new synthetic situations; none requires executing commands or touching network devices.

### Exercise 1 — role recognition

An office needs to connect three wired desktops, add wireless laptop access and connect its LAN to another department's IP network. Name the three logical roles and draw their connections. Explain whether three separate physical boxes are mandatory.

### Exercise 2 — learning switch trace

A switch has p1=A, p2=B, p3=C, p4=D, all eligible in one domain. The FDB starts empty. Trace C→B, B→C, D→A, A→D, C→A. Show egress ports and the table after every frame. Assume known destination MACs at hosts and no expiry.

### Exercise 3 — unknown unicast versus broadcast

A frame addressed to B is flooded on a switch with an empty FDB. Later a broadcast frame is sent. Explain what is similar in outgoing replication and what is different in destination addressing and receiver semantics.

### Exercise 4 — same ingress filtering

A switch has A:p1, B:p1, C:p2. A frame enters p1 from A to B. Predict the normal forwarding action. Explain why A and B may both be learned on p1.

### Exercise 5 — subnet boundary and return path

Two wired LANs use prefixes `10.10.1.0/24` and `10.10.2.0/24`. Host P is `10.10.1.5`, host Q is `10.10.2.9`; router interfaces are `10.10.1.1` and `10.10.2.1`. Assign synthetic MAC labels, not real addresses. Draw P→Q and Q→P and annotate the IP endpoints and link recipients. State whether NAT is required simply because the subnets differ.

### Exercise 6 — route selection and no route

A router has `10.0.0.0/8` via interface A and `10.2.0.0/16` via interface B, with both routes eligible and no default route. Under ordinary destination-based longest-prefix selection, choose the route for `10.2.3.4` and `10.5.3.4`. What about `192.0.2.5`? You only need to compare the leading whole octets here; full prefix arithmetic is in lesson 05.

### Exercise 7 — capacity arithmetic

Seven hosts require full pairwise direct physical links in a hypothetical mesh. Compare the link count with a seven-host central star. Then suppose three hosts each offer 40 Mbit/s to one 100 Mbit/s output link. Calculate total and excess offered load. Name two reasons this calculation is not a measured benchmark.

### Exercise 8 — evidence and device roles

A supplied scenario says a laptop is associated to its AP, its wired coworker can use a local application, and the laptop cannot. Give four plausible hypotheses and a safe next evidence request. Explain why the symptom does not identify the router as the cause.

### 13.1 Worked answer guide

1. Connect desktops to a switch; attach AP for wireless access; use a routing function for the different IP network. Logical roles may be combined in one device or separated. Correct IP configuration and access policy are still needed.
2. C→B floods p1,p2,p4; table C:p3. B→C forwards p3; add B:p2. D→A floods p1,p2,p3; add D:p4. A→D forwards p4; add A:p1. C→A forwards p1; refresh C:p3. Final table A:p1, B:p2, C:p3, D:p4.
3. Both can result in copies to multiple eligible ports, but unknown unicast retains the single individual destination. Broadcast is addressed to all participants in the applicable Ethernet broadcast domain. Neither implies every application processes the payload.
4. Normally filter: B is reachable via the ingress port itself. A and B may sit behind a downstream bridge connected to p1. Special forwarding modes can differ.
5. Use MP, MQ, MR1, MR2. P→Q: on LAN 1 MP→MR1; on LAN 2 MR2→MQ. IP source P and destination Q throughout ordinary routing without NAT. Q→P reverses the IP endpoints; LAN 2 MQ→MR2, LAN 1 MR1→MP. NAT is not necessary merely to join distinct prefixes; valid routes and policy are necessary.
6. `10.2.3.4` uses the /16 route via B; `10.5.3.4` uses /8 via A. The documentation address `192.0.2.5` has no matching route, so cannot be forwarded in this simplified table. Do not contact it.
7. Full mesh = 7×6/2 = 21 links; star = 7 host links. Offered load = 3×40 = 120 Mbit/s; excess = 20 Mbit/s. These are assumed rates, ignoring overhead, traffic dynamics, queueing and actual measurements.
8. Possible hypotheses: missing usable IP configuration, AP uplink problem, client isolation, different access policy, client software error. Request a redacted authorized client configuration or supplied AP/uplink status. Wired success is evidence for that wired path only; the two clients may have different logical boundaries and access controls.

If a solution differs from your prediction, write the mistaken assumption and rerun the reasoning with different host labels or port numbers.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| A switch learns where the destination MAC lives by receiving a frame addressed to it. | Ordinary passive learning uses the source MAC and ingress port. |
| Unknown unicast flooding changes the frame destination to broadcast. | Replication and destination address are separate concepts. |
| A switch sends every frame to all ports. | Known unicast typically uses the selected port; flooding is conditional and scoped. |
| A MAC address table is a permanent directory of authenticated devices. | Dynamic forwarding information changes and is not identity authentication. |
| Every switch port corresponds to exactly one learned address. | Downstream bridges may make many addresses reachable through one port. |
| The remote destination's MAC is needed at the sender on another IP network. | For ordinary routed Ethernet delivery, the sender needs the selected local next-hop MAC. |
| Routers forward by final destination MAC. | Ordinary IP routing chooses a next hop based on destination IP information. |
| Switching changes IP addresses. | Normal Layer-2 forwarding does not perform IP address translation. |
| Routing and NAT are the same. | Routing selects a forwarding path; NAT is a separate translation function. |
| VLAN and IP subnet are identical. | One defines a link-layer domain, the other an IP address range. They often align by design. |
| Wireless access requires an Internet router. | An AP can provide wireless attachment to a local network without Internet access. |
| Strong Wi-Fi signal proves an application works. | Link quality and application availability are different observations. |
| Every device has exactly one role. | Consumer routers and multilayer switches can combine roles. |
| A route table proves delivery. | It indicates a forwarding decision, not successful end-to-end communication. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

Answer in your own words; draw diagrams where requested. Suggested formative scoring: one point for an accurate answer, one for an explanation or appropriate example. Total 24 points; a suggested checkpoint is 20/24 with every critical distinction correct. This is lesson-level practice, not the official module completion contract.

1. Define a Layer-2 switch and a bridge. How do their roles relate?
2. Distinguish ingress from egress, and explain what kind of port is meant here.
3. What information does a learning switch obtain from a valid incoming source MAC?
4. How does a normal switch handle an unknown individual destination in our model?
5. Explain why unknown unicast flooding and Ethernet broadcast are not identical.
6. Why do dynamic forwarding entries need to age or change?
7. Define next hop and default gateway and explain how they relate.
8. Compare a switch FDB, a router's route information and an IP neighbor cache.
9. Draw two subnets joined by a router. Trace an ordinary Ethernet-routed packet and its link and IP endpoint labels on each side.
10. Explain how an ordinary bridged AP connects a wireless station to a wired server, including why Wi-Fi and Ethernet frame headers should not be assumed identical.
11. Draw an integrated home router as at least three logical functions. Explain why a local frame may not need IP routing.
12. A local request succeeds while a remote application fails. Give three competing hypotheses and describe what the first observation establishes and what it does not establish.

**Answer criteria:**

| Question | Expected key points |
|---|---|
| 1–2 | Local frame forwarding, bridge/multiport switch relationship; incoming vs outgoing network interface. |
| 3–4 | Source MAC→ingress association; eligible-port flooding excluding ingress in the ordinary model. |
| 5–6 | Individual vs group broadcast destination semantics; refresh, expiry and topology changes. |
| 7–8 | Next IP node, default-route fallback; three tables have distinct lookup purposes. |
| 9 | Correct router boundary; next-hop MAC per Ethernet link; final IP endpoints unchanged in ordinary no-NAT case. |
| 10 | Wireless association and eligible bridge forwarding; distinct media framing. |
| 11 | AP, switch, router functions; optional additional functions are distinct. |
| 12 | Evidence-limited local success; routing/policy/remote service or other plausible causes; no unsupported root cause. |

### 15.2 Mastery checklist

- [ ] I can draw two wired hosts through a switch, one wireless host through an AP, and a second subnet through a router without copying a diagram.
- [ ] I can explain switching, bridging, routing and wireless attachment by function rather than physical appearance.
- [ ] I can predict a new switch-learning sequence, including FDB updates, unknown unicast, broadcast and same-port filtering.
- [ ] I can distinguish a forwarding table from a route table and a neighbor cache.
- [ ] I can explain a default gateway and identify when it is not needed.
- [ ] I can correctly annotate both directions of a simple two-subnet Ethernet/IP trace.
- [ ] I can explain why ordinary routing does not require NAT and why the remote destination MAC is not used for the first routed hop.
- [ ] I can explain wireless association versus actual service availability and why integrated devices can perform multiple roles.
- [ ] I can solve the topology and offered-load calculations with correct units and assumptions.
- [ ] I can distinguish a symptom, a hypothesis and verified evidence without performing unsafe network changes.
- [ ] I have completed L03 in `learning-notes.md` with at least one original diagram, a forwarding trace and a correction/reassessment entry.

Critical distinctions are source learning versus destination forwarding, MAC versus IP selection, ordinary forwarding versus NAT, and wireless association versus application availability. If any remains unclear, repeat the relevant exercise before treating this lesson as mastered.

### 15.3 Remediation routing

- If frame forwarding is unclear, revisit lesson 02's MAC and frame concepts, then repeat sections 3–4 with a fresh table.
- If the routed trace is incorrect, redraw the boundary in section 8 and identify the next hop before choosing the local destination MAC. Do not jump ahead to advanced routing configuration.
- If AP and router roles are confused, redraw the integrated box in section 7 as separate functions.
- If a diagnosis claims more than the evidence shows, repeat the table in section 10 and list an alternative hypothesis.
- If mathematical reasoning fails, revisit basic arithmetic and unit concepts. Reassess on a new example.

## 16. Summary and next learning boundary

A network path may contain multiple devices, but the device roles remain distinguishable. A learning Layer-2 switch associates an eligible source MAC with a port and makes local forwarding decisions using the destination MAC. A router uses IP destination information to select a next forwarding step across networks, with appropriate outgoing link-layer framing. A wireless AP provides station attachment and often bridges wireless and wired network traffic. Physical devices can combine these functions.

Remember the distinction between a forwarding decision and successful delivery. Correct switching, routing or association alone does not prove an application is healthy. The learner's next job is to separate the responsibilities of the link, Internet, transport and application layers and understand encapsulation.

**Next theoretical lesson:** `04-tcp-ip-layer-model-and-data-encapsulation.md`.

Detailed subnet arithmetic, ARP/Neighbor Discovery, route selection, NAT, network configuration, command-based diagnostics, wireless administration, routing protocols, production network designs and packet captures are deferred to their designated lessons or downstream curriculum. Complete L03 and the closed-notes assessment before advancing according to the module learning sequence.
