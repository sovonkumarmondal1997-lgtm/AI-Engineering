# 02 — Ethernet, Wi-Fi, Network Interface and MAC Address

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `02-ethernet-wifi-network-interface-and-mac-address.md` |

**Lesson level:** Beginner to integrated foundational understanding.

**Central question:** How does a computer put data onto a local wired or wireless network, how does it identify the intended local receiver, and why does a working network interface not necessarily mean the Internet is reachable?

**Study method:** Read, predict, draw, explain, inspect safely, practise independently and record corrections in entry L02 of `learning-notes.md`. All topology diagrams, MAC addresses, numerical examples and diagnostic outputs in this lesson are synthetic illustrations unless explicitly identified as your own observations. No configuration changes or public requests are needed.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, you should be able to:

- Identify Ethernet and Wi-Fi as different local networking technologies and explain their media and access rules.
- Distinguish a physical network adapter, a network interface exposed to software and a virtual network interface.
- Explain how data moves between an application, the operating system, a network driver, an interface and a local link.
- Explain a link-layer frame and identify the purpose of source and destination MAC addresses, payload and error detection.
- Read a common 48-bit MAC address in hexadecimal and distinguish individual/unicast, group/multicast and broadcast destinations.
- Explain the difference between a factory-assigned address and an address currently used by an interface, including local assignment and Wi-Fi address randomization.
- Trace the source and destination link addresses for a direct local Ethernet delivery and a first routed hop.
- Distinguish administrative state, link state, Wi-Fi association, usable IP configuration and application availability.
- Inspect an authorized workstation using existing read-only settings or commands, interpret the limited evidence and protect private identifiers.
- Apply this model to VM adapters, container bridges, workstation connectivity and AI engineering troubleshooting.

### 1.1 Prerequisite check

| Prior topic | Knowledge needed |
|---|---|
| Lesson 01 — `01-networks-lan-wan-and-internet.md` | Node, endpoint, link, protocol, local versus remote communication, LAN and Internet. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, hexadecimal notation and basic unit conversion. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Device interfaces, adapters and their connection to the computer system. |
| Earlier OS and terminal lessons | An operating system manages hardware and software resources; read-only inspection commands can be run safely if the environment permits. |

Answer without notes: What does a network link connect? How many bits are in a byte? What is the decimal value of hexadecimal `0A`? Does Wi-Fi connectivity guarantee that a remote website is available?

**Readiness answers:** A link connects participating network interfaces or points of attachment; one byte contains eight bits; `0A` equals 10; Wi-Fi alone does not establish Internet or service availability. Revisit the corresponding earlier topic if any answer is unclear. Terminal usage is conditional: the paper exercises remain accessible without command-line experience.

## 2. Local links: the first step of network communication

In lesson 01, we drew computers connected by links and intermediate devices. We now examine the boundary between a computer and one such link.

A **transmission medium** is the physical means through which signals travel. A copper cable carries electrical signals; optical fiber carries light; a wireless link carries electromagnetic signals through space. A **link** is a communication relationship supported by a medium and associated communication rules. A single medium may support several communicating devices.

```text
Wired local communication (illustrative)

Computer A                                   Computer B
+----------+                                 +----------+
| OS + NIC |==== cable ==== [LAN switch] ====| NIC + OS |
+----------+                                 +----------+

Wireless local access (illustrative)

Laptop with Wi-Fi NIC       radio        Access point       wired LAN
+------------------+       ))  ((       +------------+     =========>
| OS + Wi-Fi NIC   | ~~~~~~~~~~~~~~~~~~ | Wi-Fi / LAN|
+------------------+                    +------------+
```

NIC means network interface controller/card or adapter in common usage. The examples assume suitable media, compatible equipment and network configuration. The arrows and waves represent communication paths, not measured signals. A wireless access point (AP) provides wireless access to a network; a switch is an intermediate device for local forwarding. Their details belong to lesson 03.

### 2.1 Physical and logical connectivity are not identical

Physical connectivity means that the media and devices provide the necessary underlying connection. Logical connectivity also depends on protocol state, configuration and permissions. For example, plugging in an Ethernet cable does not ensure that the interface is enabled or that access policy permits traffic. A Wi-Fi radio can receive signals from a network even when the client is not associated with it.

The immediate engineering question is therefore not merely, "Is the cable plugged in?" It is, "What connection state has actually been established, and what does that state allow us to conclude?"

## 3. Ethernet: wired local networking

**Ethernet** is a family of network technologies standardized within IEEE 802.3. It specifies aspects of how data is communicated over compatible wired links, including link-level framing and physical transmission. Copper twisted-pair cables are familiar in offices and homes; optical fiber is common in longer or higher-capacity links. Ethernet is not the name of one cable, connector or fixed speed.

An Ethernet interface communicates with a compatible link partner, commonly a switch port. In typical modern switched full-duplex Ethernet, a point-to-point link can carry traffic in both directions simultaneously. Both sides must support a compatible physical mode. Many copper Ethernet links negotiate operating parameters automatically; other media and implementations can establish them differently. A negotiated speed is a property of that link, not a measurement of Internet speed.

### 3.1 How a wired Ethernet link becomes usable

Consider an enabled laptop Ethernet interface and a working switch port.

1. The interface hardware and driver initialize and expose a network interface to the operating system.
2. The physical link partners establish communication over a compatible cable or fiber; they may negotiate speed and other parameters as appropriate.
3. The driver reports physical/operational information to the OS. A link indicator light, where present, provides device-specific status information.
4. The interface can participate in Ethernet frame exchange when the link and applicable policies permit it.
5. Higher-layer configuration and service access remain separate requirements.

A simplified status sequence is:

```text
Adapter available -> enabled -> physical link established
                  -> permitted link traffic -> higher-layer setup
```

This is a reasoning sequence, not a universal state machine. For example, network admission controls can restrict data traffic even with physical carrier present. IP configuration may already exist while the physical link is disconnected.

### 3.2 Shared historical Ethernet versus modern switched Ethernet

In older shared, half-duplex Ethernet, devices competed for a shared transmission medium. Classic Ethernet used **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection) to manage simultaneous transmissions. Typical modern switched full-duplex Ethernet does not use that collision-detection procedure for its full-duplex links. Do not infer that every Ethernet network has collisions merely because the technology historically supported shared media.

For this module, remember that a dedicated full-duplex link and a shared transmission medium have different capacity and contention properties. Detailed link timing, encoding, cable categories, optical transceivers and switch configuration are deferred.

### 3.3 Why Ethernet is useful

A wired connection can provide predictable link characteristics and avoid many radio-interference problems. It is frequently used between servers, network devices and workstations where cabling is practical. Wired links can still fail through hardware, damaged media, incompatible modes, overloaded equipment or configuration and policy errors.

## 4. Wi-Fi: wireless local networking

**Wi-Fi** is the familiar name for interoperable wireless LAN technology based on the IEEE 802.11 family. It uses radio communication rather than a cable between a wireless client and its access point in ordinary infrastructure mode.

A laptop with Wi-Fi contains a radio-capable adapter. An access point communicates with wireless stations and usually connects them to a broader local network. The AP might be built into a home router or might be a separate enterprise device. Wi-Fi also has other operating modes; this lesson uses the common client/AP arrangement.

### 4.1 Discovering and joining a network

An **SSID** (Service Set Identifier) is the network name used in a Wi-Fi network. It is not proof of ownership or legitimacy: different networks can advertise the same name. A **BSSID** (Basic Service Set Identifier) identifies a particular basic service set; in a typical infrastructure network it is associated with an AP's wireless interface or logical access point. One SSID can be offered by multiple APs.

A simplified connection sequence is:

```text
Client radio available
        |
        v
Discover a suitable network/AP
        |
        v
802.11 joining and association procedures
        |
        v
Applicable authentication, key establishment and admission
        |
        v
Permitted local data communication
        |
        v
Usable IP configuration and higher-layer communication
```

The diagram is conceptual: discovery, authentication, association and security procedures can have different ordering or overlapping steps depending on the network and security protocol. Association establishes a wireless link relationship; it is not the same as obtaining an IP address, authenticating to an application, or reaching the Internet. Do not use this simplified diagram as an exact packet trace.

Wi-Fi settings may report connected, disconnected, signal quality, security type or a nominal link rate. The presence of an SSID in the list of nearby networks alone does not establish association. Strong signal alone does not establish good throughput or service availability.

### 4.2 How devices share the radio medium

Many devices can use the same wireless channel. Their transmissions must be coordinated to limit interference and conflicting use of airtime. A foundational Wi-Fi mechanism is **CSMA/CA** (Carrier Sense Multiple Access with Collision Avoidance).

In a simplified contention-based exchange, a station listens before transmission, waits according to protocol rules and uses a randomized backoff when required. The recipient may acknowledge a successfully received unicast data frame. Missing acknowledgments can cause local retransmissions. This reduces collisions but does not eliminate them. Ordinary broadcast/multicast transmissions do not use the same per-recipient acknowledgment behavior as ordinary unicast frames. Actual wireless behavior can include scheduled transmissions, aggregation and other modern mechanisms; do not assume every Wi-Fi frame uses the exact simplified sequence.

```text
Synthetic shared-channel timeline (not to scale)

Time ---------------------------------------------------------->
Client A:    wait     [ transmit A ]          wait
Client B:    wait ................. backoff ... [ transmit B ]
AP:                       acknowledgment              acknowledgment
```

A radio link may be affected by distance, obstructions, competing transmissions, interference and congestion. A strong signal can coexist with a busy channel. A Wi-Fi link rate reflects an operating mode or estimate, not the guaranteed rate at which an application can transfer useful bytes.

### 4.3 Ethernet and Wi-Fi compared

| Dimension | Typical switched Ethernet | Typical infrastructure Wi-Fi |
|---|---|---|
| Medium | Copper or fiber | Radio |
| Immediate connection | Compatible link partner, commonly a switch | Wireless access point |
| Access to medium | Dedicated full-duplex link is common | Shared airtime with coordination |
| Link establishment | Physical signaling; negotiation where applicable | Discovery, joining, association and applicable security/admission |
| Mobility | Usually constrained by cable or physical port | Can move within coverage and may roam between APs |
| Common difficulties | Cable, port, transceiver, driver, incompatible link modes | Signal, interference, contention, admission, authentication |
| Performance | Link rate is not application throughput | Link rate is not application throughput |
| Security | Physical access alone is not authorization; protection depends on policy | Wireless protection and admission depend on configured security; association alone is insufficient |

Neither is universally faster, safer or more reliable in every environment. A home Wi-Fi link can outperform an old wired link, and a modern wired server network can offer capacity far beyond ordinary client Wi-Fi. Compare actual requirements and evidence, not technology names alone.

## 5. Network interfaces and network adapters

A **network interface** is a communication boundary exposed by a system for sending and receiving network data. A **network adapter** is a hardware or software-supported device that provides such a boundary. The terminology overlaps in practice, but the distinction helps when debugging virtual systems.

A physical NIC may be integrated into the motherboard, installed as an expansion card or attached through USB. It need not be a removable card. A laptop can contain both an Ethernet adapter and a Wi-Fi adapter; each can expose one or more interfaces depending on the system and driver. An interface name is an OS-level label, not necessarily the device's physical model or permanent identity.

### 5.1 From application to medium

```text
+----------------------+
| Application process  |  wants to exchange data
+----------+-----------+
           |
+----------v-----------+
| OS networking stack  |  higher-layer processing / interface selection
+----------+-----------+
           |
+----------v-----------+
| Driver / queues      |  coordinate data exchange with adapter
+----------+-----------+
           |
+----------v-----------+
| NIC / firmware       |  link framing and media-related work as implemented
+----------+-----------+
           |
      cable / radio           -> link partner
```

This diagram shows responsibilities, not a fixed division of every operation. Networking functions may run in the OS, driver, firmware or hardware. Many adapters accelerate selected processing tasks. Some interface implementations have no dedicated physical NIC at their boundary. A receive path reverses the general direction of data flow.

**Transmit intuition:** The operating system selects an outgoing interface and supplies data for transmission. The software/hardware cooperates to form and send the relevant link representation. Buffers or queues hold pending work. The adapter and associated physical layer transmit signals appropriate to the medium.

**Receive intuition:** An adapter or software interface receives data, performs applicable link checks and passes accepted data to the networking stack. The stack continues processing it for the appropriate higher-layer recipient. Frame errors may cause drops or retries depending on the link technology. A successful local delivery is not proof the receiving application has processed the data.

A network driver is software that enables the OS to operate an adapter. A driver problem may prevent link reporting or data exchange even when the hardware is present. Driver installation and configuration are not required for this lesson.

## 6. Link-layer frames

A **frame** is a structured unit of communication at the link layer. It is different from an application message or an IP packet, although a frame may carry an IP packet as its payload.

Consider an Ethernet frame carrying data between two interfaces. The receiver needs a way to recognize the intended recipient, identify the source, interpret the carried data and detect certain transmission errors. A schematic representation is:

```text
Illustrative Ethernet data frame (not to scale)

+-------------+------------+----------------+-------------+----------+
| Destination | Source MAC | Type or length | Payload     | FCS      |
| MAC         |            | information    | (+ padding) |          |
+-------------+------------+----------------+-------------+----------+
      Who?         From?        Interpret       Data          Check
```

- **Destination MAC:** identifies the intended receiving interface or group within the relevant link-layer domain.
- **Source MAC:** identifies the sending link-layer interface for that Ethernet frame.
- **Type or length information:** supports interpretation of the carried data according to the Ethernet format.
- **Payload:** the data carried by the frame; padding may be necessary in some Ethernet frames.
- **Frame Check Sequence (FCS):** contains an error-detection value calculated over the applicable frame fields. Ethernet uses a cyclic redundancy check (CRC) for this purpose.

A receiver can detect many accidental changes by calculating and comparing the check value. Detection does not guarantee that every possible corruption is detected, repair damaged data, authenticate a sender or provide cryptographic integrity. An ordinary Ethernet receiver discards a frame whose check fails. Wi-Fi can additionally recover from some local delivery failures using link acknowledgments and retries. Neither mechanism establishes an end-to-end application outcome.

The simplified diagram omits physical synchronization details, optional fields and exact field sizes. Wi-Fi frames have a different format: depending on frame type and direction they can carry additional address and control information to represent the radio transmitter, receiver and distribution-system roles. Do not apply the two-address Ethernet diagram literally to every Wi-Fi frame. Detailed frame formats and radio engineering are beyond this lesson.

### 6.1 Frame versus packet versus message

```text
An application produces data
              |
              v
Higher-layer networking prepares data (for example, an IP packet)
              |
              v
Link representation carries data across a local link/domain
```

An application message may span multiple network units, and frame boundaries do not generally correspond to application message boundaries. Lesson 04 will explain the TCP/IP layers and encapsulation explicitly. For now, identify the frame as the unit relevant to local Ethernet or Wi-Fi delivery.

## 7. MAC addresses: identifying local link-layer recipients

**MAC** stands for Media Access Control. In Ethernet and Wi-Fi, a MAC address is commonly a 48-bit link-layer address used to identify an interface or a group of interfaces. The address currently used may be assigned by hardware, software or network administration, subject to applicable rules. Not every network interface uses a 48-bit Ethernet-style address: loopback and some tunnel interfaces have different properties.

MAC addresses make it possible to distinguish multiple participating interfaces on a local link-layer network. They do not describe an Internet-wide route or inherently identify an individual person.

### 7.1 Reading hexadecimal notation

Use this invented, locally administered individual address throughout the lesson:

```text
02:00:00:00:00:01
```

It has six groups of two hexadecimal digits. Each group represents one octet (eight bits). The colons are separators for human readability; they are not additional address bytes. Some tools display the same value with hyphens or another supported formatting convention.

```text
Hexadecimal:  02       00       00       00       00       01
Binary:       00000010 00000000 00000000 00000000 00000000 00000001
              8 bits   8 bits   8 bits   8 bits   8 bits   8 bits
```

**Worked example 1 — Address length:**

- One hexadecimal digit represents four bits.
- Two hexadecimal digits represent eight bits, or one byte.
- Twelve hexadecimal digits represent 48 bits, or six bytes.
- Therefore, a common Ethernet/Wi-Fi MAC address occupies six bytes, excluding display separators.

**Worked example 2 — Address conversion:**

`3A` in hexadecimal means `3 × 16 + 10 = 58` in decimal. Its binary form is `00111010`. This describes the numerical value of one octet, not the speed or location of an adapter.

The raw number of possible 48-bit patterns is `2^48 = 281,474,976,710,656`. This is a count of bit patterns, not the number of universally assignable unique devices. Some patterns have special meanings, group-address rules or allocation constraints, and locally administered addresses may be reused in separate networks.

### 7.2 Individual, multicast and broadcast delivery

A **unicast** destination identifies one intended link-layer recipient. A **multicast** destination identifies a group, and a **broadcast** destination addresses all participating recipients within the relevant broadcast domain, subject to forwarding and filtering rules.

```text
Synthetic local domain: A, B and C

Unicast to B:      A ---> B               C not intended
Multicast group:  A ---> B and C         if B and C belong to the group
Broadcast:        A ---> all other participating interfaces in domain
```

A switch or wireless system may forward or filter traffic differently based on state and policy; these arrows express destination semantics, not a guaranteed physical observation or receipt by every interface. A broadcast is not a message to all devices on the Internet.

The all-ones address `FF:FF:FF:FF:FF:FF` is the standard Ethernet broadcast address. A unicast address identifies an individual destination rather than a group. Group addresses are used as destinations, not ordinary Ethernet source addresses.

### 7.3 Two low-order bits of the first octet

This is useful foundational interpretation, not an address-allocation exercise. In conventional displayed binary notation (most significant bit on the left), the two least significant bits of the first octet encode individual/group and universal/local administration properties.

```text
Bit position:  7 6 5 4 3 2 1 0
02 in binary:  0 0 0 0 0 0 1 0
                           | |
                           | +-- I/G = 0 (individual)
                           +---- U/L = 1 (local administration bit)
```

The bit labels refer to numeric bit positions, not the order in which a particular medium transmits bits. For individual addresses, a cleared U/L bit denotes universal administration; a set bit indicates the local-address space, which may also contain structured assignment categories. The I/G bit distinguishes individual from group destinations; broadcast is a special group destination.

| First octet or complete example | I/G bit | Interpretation |
|---|---:|---|
| `02:00:00:00:00:01` | 0 | Locally administered individual address |
| First octet `00` | 0 | Individual with universal administration bit value; does not by itself prove a valid allocation |
| First octet `01` | 1 | Group destination bit value |
| `FF:FF:FF:FF:FF:FF` | 1 | Special all-ones broadcast destination |

Use locally administered synthetic individual addresses for paper examples only. Do not assign them to a live adapter. Never assume that a locally administered address proves randomization; it can also arise from a virtual adapter, manual assignment or another policy.

### 7.4 Factory-assigned and currently used addresses

Many physical Ethernet or Wi-Fi adapters have a manufacturer-assigned address. Universal address allocation is designed to avoid duplicate globally administered addresses when allocations are followed. IEEE allocation schemes are not all a fixed 24-bit manufacturer prefix plus a 24-bit device identifier. You do not need to memorize allocation block sizes for this module.

The address used for communication can differ from the factory-assigned one. Virtual machines often use software-assigned MAC addresses. Operating systems may use private or randomized Wi-Fi addresses to reduce tracking by network observers. Policies can be stable per network, rotate over time or differ by platform and configuration.

A MAC address should therefore not be treated as a permanent hardware serial number, proof of ownership, a user identifier, a credential or strong authentication evidence. Two interfaces using the same individual address in the same relevant forwarding domain may cause ambiguous delivery or unstable forwarding. The same locally assigned value in isolated domains need not create that conflict. Do not try to reproduce a duplicate-address incident on a real network.

## 8. Local delivery and the relationship between MAC and IP

### 8.1 Same local Ethernet domain

Assume A and B are on the same permitted Ethernet LAN and A already knows the intended next-hop MAC address. This diagram deliberately omits the process that discovers that address.

```text
A (MAC A) -------- [LAN switch] -------- B (MAC B)

A = 02:00:00:00:00:01
B = 02:00:00:00:00:02

Frame from A to B:
  Source MAC      = 02:00:00:00:00:01
  Destination MAC = 02:00:00:00:00:02
  Payload         = higher-layer data
```

A sends a frame addressed to B. The switch forwards according to the relevant link-layer information and forwarding state. B may accept and process the frame. The switch does not ordinarily become the source or destination MAC of a frame merely by forwarding it within the same Ethernet domain. A reply from B to A reverses the source and destination roles in this simple example.

### 8.2 A remote service needs a next hop

An **IP address** is a network-layer address used in IP communication. A **next hop** is the immediate adjacent destination selected for forwarding toward the ultimate IP destination. A router connects IP networks and makes forwarding decisions. Assume a conventional routed path with Ethernet on both shown sides, valid routing and address information, no NAT or tunnel, and a server directly attached to the second LAN.

```text
LAN 1                         LAN 2
A ---------- R(left) | R(right) ---------- Server S
MAC A        MAC R1    MAC R2               MAC S

A to R1 frame                 R2 to S frame
src=A, dst=R1                 src=R2, dst=S
IP destination=S              IP destination=S
```

| Interface | Synthetic MAC |
|---|---|
| A | `02:00:00:00:00:01` |
| Router LAN 1 | `02:00:00:00:00:11` |
| Router LAN 2 | `02:00:00:00:00:12` |
| Server S | `02:00:00:00:00:21` |

A sends the first Ethernet frame to R1, not to S's remote MAC address. The router processes the incoming link representation and forwards the IP packet with a new outgoing link representation. Under the stated assumptions, the destination IP remains S's address, while the link source and destination change. Other IP header fields can change during forwarding. On a non-Ethernet hop, the link representation may not contain Ethernet-style MAC addresses at all. NAT, tunneling and bridging can change the apparent path; their details belong to later lessons.

An ordinary IP application on a remote host does not receive the original LAN's MAC as part of normal routed IP delivery. Software could separately include an identifier in application data, and local intermediaries can observe addresses. Do not infer anonymity from normal routing behavior.

### 8.3 Why both address types are useful

| Property | MAC address in ordinary Ethernet/Wi-Fi | IP address |
|---|---|---|
| Layer | Link layer | Internet/network layer |
| Purpose | Local delivery within a relevant link-layer domain | Addressing and forwarding across IP networks |
| Common length | 48 bits | IPv4: 32 bits; IPv6: 128 bits |
| Typical notation | `02:00:00:00:00:01` | Dotted decimal or IPv6 hexadecimal notation |
| Assignment | Hardware allocation, local software/policy or other mechanisms | Manual or automatic network-layer configuration |
| Across a router | Incoming link framing is typically replaced | IP destination ordinarily continues toward remote destination, subject to translation or other mechanisms |
| Identity | Not a reliable user identity | Not a reliable user identity |

To prepare an Ethernet frame for a local IPv4 next hop, systems commonly use ARP (Address Resolution Protocol) to determine the corresponding link address when needed. IPv6 uses Neighbor Discovery rather than ARP. This lesson assumes the necessary mapping is available and does not run discovery commands; lesson 07 develops the next-hop mechanism.

## 9. Physical and virtual interfaces

A **virtual network interface** is a network interface provided through software or virtualization mechanisms. It may act like an Ethernet adapter to its operating system even without an exclusive physical cable. A physical NIC can provide underlying connectivity for many virtual interfaces.

### 9.1 Virtual machine example

```text
Physical host
+------------------------------------------------------------+
| VM A                  VM B                                 |
| Guest OS              Guest OS                             |
| Virtual NIC A         Virtual NIC B                        |
|      |                     |                               |
|      +-------- virtual switch / forwarding --------+       |
|                                                    |       |
|                                    physical NIC (optional) |
+----------------------------------------------------|-------+
                                                     |
                                               external LAN
```

This is one possible arrangement, not a mandatory design. Virtual NICs can have distinct locally or universally administered MAC addresses according to platform rules. Traffic between VMs may remain within the host. An external path may depend on the physical adapter, virtual switching, policy, routing and configuration. A guest reporting an enabled or connected interface does not prove that the external path works.

### 9.2 Container networking preview

A common Linux container networking model uses paired virtual Ethernet interfaces and a software bridge. One end belongs to the container's network environment and the other end connects to host-side networking. Other container implementations and network drivers use different models.

```text
Container network environment          Host network environment
+------------------------+            +------------------------+
| Application + OS stack |            | Software bridge         |
| Virtual interface A    |<-- pair -->| Virtual interface B    |
+------------------------+            | Optional external path |
                                      +------------------------+
```

Containers generally share the host kernel in a common Linux container model; the diagram's stack is the container's network view, not a separate guest OS kernel. No installation or container execution is required. Virtualization and network configuration are covered later. Loopback is another logical interface that supports same-host (or same-network-namespace) communication without a physical link; do not assume it has a conventional Ethernet MAC address.

### 9.3 Why this matters for AI systems

If a model-serving VM cannot reach a data service, possible issues include a missing or disconnected virtual NIC, incorrect virtual network attachment, policy restrictions or higher-layer failures. A physical host can have a healthy uplink while a guest's virtual attachment is unusable. Conversely, local VM-to-VM traffic may work even with an unavailable external uplink. The adapter's reported state is one piece of evidence, not a diagnosis of the entire cloud service.

## 10. Link state, errors and evidence-based troubleshooting

### 10.1 Separate the different meanings of "connected"

| State or observation | What it establishes at most | What it does not prove |
|---|---|---|
| Adapter visible to OS | OS exposes a device/interface | The interface is enabled or functioning fully |
| Administratively enabled | Software intends interface to be usable | Carrier, association or traffic permission |
| Wired carrier present | Physical signaling is reported by the interface/driver | Correct IP configuration or permitted traffic |
| Wi-Fi associated | Client has established a relationship with an AP | All security/admission steps or Internet access |
| Data link operational | OS reports link usable under its state model | Every destination is reachable |
| Usable IP configuration | Relevant address and network configuration exist for an intended path | Successful DNS, transport, TLS or service operation |
| Application response | An application-layer component responded to a particular request | All other network paths or business operations work |

Operating systems expose these states differently. Some virtual interfaces legitimately report an unknown operational state even when usable. Interpret the interface type, driver and OS terminology together. IP configuration is "usable" relative to a particular intended destination and policy; the presence of any address alone is not enough.

### 10.2 Common link errors and counter interpretation

- **Carrier loss:** a physical link stops reporting a working signal. A cable, port, transceiver, peer power state or adapter problem is plausible. A virtual interface may use software-defined carrier semantics instead.
- **Frame errors:** checks or hardware counters indicate detected problems in received or transmitted units. They can suggest media or hardware faults but counter names and coverage vary.
- **Dropped data:** software or hardware may discard data because of queue limits, resource constraints or policy. Drops do not automatically mean damaged frames or wireless interference.
- **Retransmissions:** some wireless link deliveries are attempted again because an acknowledgment was not received. This does not identify the root cause by itself; transport protocols can also retransmit for other reasons.
- **Link flapping:** repeated changes between usable and unusable link states. It is a symptom; it may be related to media, power, driver, peer behavior or configuration.

Counters may be cumulative since initialization or another reset, may wrap or reset, and may refer to different layers. A zero counter does not prove an absence of errors not counted by that interface. A large historical value alone does not prove a current fault. For this lesson, reason about supplied counter values; do not generate network traffic to force errors.

**Worked example 3 — Counter delta (synthetic):** Assume a hypothetical tool defines a cumulative received-error counter and reports 12 at time A and 15 at time B. The same interface and counter definition are used, with no reset or wrap.

`Change = 15 - 12 = 3 recorded errors during the interval.`

If the same tool separately defines its received-frame counter as including every received frame counted in the error numerator, and that counter rose by 1,000, then the illustrative error fraction is `3 / 1000 = 0.003 = 0.3%`. Do not compute this ratio for an actual OS counter without checking that its denominator and numerator refer to compatible populations. These values are not measured, and the fraction is not the end-to-end packet-loss rate.

### 10.3 Link rate versus useful transfer rate

**Worked example 4 — Ideal link transfer time:** Assume an illustrative Ethernet link can transmit at a constant 100 Mbit/s in one direction, and consider 1 MB of payload (decimal units, ignoring every other delay and overhead).

- `1 MB = 1,000,000 bytes = 8,000,000 bits = 8 Mbit`.
- Ideal payload-only time = `8 Mbit / 100 Mbit/s = 0.08 s = 80 ms`.

This is a lower-bound model under the assumptions, not a real file-transfer prediction. Frames, protocol headers, contention, waiting, retransmissions and application processing can add time. Lesson 14 will formalize latency, bandwidth, throughput and loss. Do not perform a bandwidth test in this lesson.

### 10.4 Diagnostic decision table

| Synthetic symptom | Plausible explanations | Safe next observation | Avoid concluding |
|---|---|---|---|
| Ethernet adapter visible but reports disconnected | Cable absent, peer link unavailable, driver or physical link issue | Read local adapter/link status; visually inspect existing equipment without moving or unplugging it | ISP outage |
| Wi-Fi network visible but not associated | Client not joined, policy or security requirements, radio conditions | View current connection state only | Internet is down |
| Wi-Fi associated but no usable IP configuration for target | Address configuration not completed, policy, other configuration problem | View address-configuration status privately; defer detailed DHCP/IP investigation | Radio definitely failed or DHCP server definitely broken |
| Link up and remote website reported unavailable | Routing, DNS, transport, TLS, policy or application issue | Record reported link state and supplied failure symptom separately | Link state proves the website is healthy |
| Guest vNIC up but external service unavailable | Virtual forwarding, network attachment, host uplink, IP or policy issue | Inspect authorized guest interface status only | Physical NIC is faulty |
| Error counter increased | Possible media/hardware fault or other counter-specific condition | Compare same counter definition and observation interval | Exact root cause or packet-loss percentage |

Use the following discipline: observation → hypothesis → least-invasive next observation → revised confidence. Do not change settings merely to force a preferred diagnosis. If evidence is unavailable, record that fact.

## 11. Guided practical activity — Inspect and reason about a local interface

**Purpose:** Identify a physical or virtual interface, observe a reported state, recognize address notation privately and trace a local frame on paper. This is not the formal module lab.

**Tools:** Paper or private notes; existing read-only OS settings or a normal terminal on an authorized workstation. No programming, downloads, administrator access, cloud resources or external network requests are necessary.

### 11.1 Safety and evidence rules

- Use only your own authorized environment and obey organizational policy. If in a managed environment, obtain permission before inspection or use the paper alternative.
- Do not enable or disable adapters, join or forget Wi-Fi networks, change private-address options, unplug cables, alter routes, renew leases, modify firewall settings or install drivers.
- Do not capture packets, scan nearby systems, send test traffic, log into network infrastructure or investigate other devices. Do not run commands against remote hosts.
- Do not copy real MAC addresses, IP addresses, SSIDs, BSSIDs, hostnames, user paths, organizational identifiers or unrelated adapter details into shared notes. Use labels such as `interface-A` and invented MAC examples. Do not share raw screenshots or command dumps.
- If a tool is missing, output is restricted or permissions are required, stop that step. Do not elevate privileges or install replacements. Record unavailable (U) and use the fallback below.

### 11.2 Step 1 — predict the interface model

On paper, draw a computer containing an application, OS and an adapter. Label a wired or wireless medium and a link partner. If your device is a VM, draw a virtual interface and a possible host-side path separately. Mark the actual topology as unknown unless evidence supports it.

Write a prediction: "If a selected interface reports connected, I expect evidence of a local link state. I do not expect proof that a remote service works."

### 11.3 Step 2 — select one existing observation method

Choose your own OS only; do not run commands intended for another OS.

| Environment | Read-only observation method | What to look for |
|---|---|---|
| Windows PowerShell | `Get-NetAdapter` (if the built-in NetAdapter module is available) | Interface label, reported Status, LinkSpeed; MAC column may be present, keep private |
| Linux shell | `ip link show` (if iproute2 is installed) | Interface label, flags, reported operational state, link type and address where applicable |
| macOS | Existing System Settings → Network or Wi-Fi; inspect current service details without changing anything | Connection status and, if displayed, hardware/private address information; UI labels vary by version |
| Other/restricted system | Existing read-only network settings, or supplied synthetic observations | Interface type/state, with unsupported fields marked unavailable |

On Windows, a narrowed display can be requested in PowerShell:

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
```

The command selects display properties and does not change the adapter. If the cmdlet is unavailable or denied, use existing read-only settings instead. A visible interface name can itself contain private identifiers: keep it out of shared records.

On Linux, if available:

```bash
ip link show
```

Interpret `UP` within the flags as administrative intent, not guaranteed operational readiness. `LOWER_UP` indicates a lower-layer-up report from the driver; `state UP`, `DOWN` or `UNKNOWN` describes reported operational state. A physical adapter and a virtual interface can have different operational semantics. `link/ether` commonly precedes an Ethernet-style address; do not assume every interface shows this. Do not use any `ip link set` command. Use existing network settings if the tool is missing.

On macOS, do not change any settings. The current connection's status and hardware/private address details may appear in different panels and vary by OS release. If you cannot determine which address is currently used, record unknown rather than equating the hardware address with a private address. No terminal command is required on macOS.

### 11.4 Step 3 — record only task-relevant evidence

Choose one interface you are authorized to inspect. Privately note its displayed type if known, reported link state, whether an Ethernet-style address is visible and the displayed link rate if present. If the interface type or physical/virtual distinction is not evident, mark it unknown. Never infer it solely from the first octet of a MAC address or from the interface name.

Use this blank table in L02 of `learning-notes.md`:

| Field | Your sanitized entry |
|---|---|
| Date/time and OS (no machine name) | |
| Tool or settings page | |
| Interface label (invented) | |
| Physical/virtual/unknown and basis | |
| Reported administrative state, if shown | |
| Reported operational/link state, if shown | |
| Wi-Fi association status, if applicable | |
| MAC format visible? yes/no/unknown (no value) | |
| Reported link rate, if available | |
| What the observation establishes | |
| What it does not establish | |
| Evidence class and remaining uncertainty | |

Evidence legend: O = directly observed by you; I = inferred from evidence; S = synthetic illustration; U = unavailable or unverified. A value copied from the following fallback table remains S. If you observe only a UI label, your O evidence is that the label was displayed, not that every underlying physical state was independently measured.

### 11.5 Step 4 — paper trace

Use A = `02:00:00:00:00:01`, B = `02:00:00:00:00:02` and R1 = `02:00:00:00:00:11`. In a hypothetical permitted LAN, draw A and B through a switch, and R1 as a router interface on the same LAN.

1. Label A's outgoing frame when its target is directly reachable B.
2. Label B's reply frame to A.
3. Label A's first frame toward a remote server when R1 is the selected next hop.
4. Explain why A uses R1's address rather than the remote server's MAC in step 3.
5. State one assumption necessary for this trace (e.g., A already knows the correct next-hop address and forwarding is permitted).

**Expected paper answer:** A→B uses source A/destination B; B→A uses source B/destination A; A→remote via R1 uses source A/destination R1 for the first Ethernet frame. The remote IP destination is a separate field in the carried IP packet. These are paper expectations, not observations of frames.

### 11.6 Fallback if real inspection is unavailable

Use these supplied synthetic records, which are not transcripts of actual commands:

| Interface | Type | Administrative state | Link/association state | IP information |
|---|---|---|---|---|
| A | Physical Ethernet | Enabled | Carrier absent | Unknown |
| B | Physical Wi-Fi | Enabled | Associated | No usable IP configuration for intended remote destination |
| C | Virtual Ethernet | Enabled | Reported up | Unknown |

For A, physical link unavailability is reported; exact cause unknown. For B, association and IP configuration are distinct; investigate the supplied configuration symptom conceptually without asserting a DHCP root cause. For C, external reachability is unverified. Use S for all three records and U for unperformed live inspection. An actual inspection remains pending if unavailable. This paper checkpoint supports theory but is not a substitute for later required module lab evidence.

### 11.7 Completion and cleanup

Stop after recording the selected observation and paper trace. Close any settings panels if desired. If you used only the methods above, no intentional network settings were changed and no test service was started. Record what you actually did, whether any step was unavailable, and any remaining uncertainty. Do not claim an untouched machine based solely on assumptions.

## 12. Engineering applications and trade-offs

| Application | How today's concepts matter | Engineering consideration |
|---|---|---|
| Developer workstation | Distinguish local adapter issues from API errors | Observe link state and avoid changing unrelated settings |
| Backend services | Interfaces connect a host to its service network | Local link readiness is only one prerequisite to service availability |
| Cloud VM | A guest sees a virtual network adapter | Attachment, permissions and host networking can fail independently |
| Container-based deployment | Virtual interfaces and software forwarding connect workloads | Identify the workload's network context rather than assuming host and container are identical |
| Data engineering | Data transfers depend on underlying network paths | Nominal interface rate does not equal useful data-transfer speed |
| MLOps/model serving | Requests and model artifacts move across physical/virtual network paths | Diagnose the boundary that actually failed before blaming a model or GPU |
| Enterprise operations | MAC addresses may appear in local logs or admission systems | Treat them as limited identifiers, protect privacy and use stronger identity mechanisms where required |

A practical engineering habit is to distinguish the layer at which a symptom was observed from the layer at which it originated. An AI client reporting an error may depend on its physical or virtual interface, but it may also have an entirely separate authentication or application problem. Do not replace evidence with a familiar explanation.

## 13. Independent practice

Attempt each task without reading the answer guide. Use invented identifiers only. Record your reasoning and remaining gaps in L02.

1. **Interface model:** Draw a laptop with an Ethernet adapter and a Wi-Fi adapter. Show the OS and the medium for each. Explain why the presence of two adapters does not prove two active links.
2. **Technology selection:** An office workstation has a suitable wired connection available; a portable device needs mobility. Compare Ethernet and Wi-Fi for these two cases, including at least one caveat for each.
3. **Address arithmetic:** Convert `3A` to decimal and binary; calculate the length in bits and bytes of `02:00:00:00:00:09`. Determine its I/G and U/L bit values.
4. **Local and remote delivery:** Draw a host X, local host Y and a router connected to one Ethernet LAN, then a remote host Z on a second Ethernet LAN. Give synthetic individual MAC addresses to all five interfaces (two belong to the router). Trace the two frames on the routed path and the first local frame to Y.
5. **Link-state diagnosis:** The OS reports Wi-Fi associated, but there is no usable IP configuration for a remote service. Identify two distinct observations, two plausible explanations for the configuration issue and one safe next observation. Explain why radio failure is not established.
6. **Counter reasoning:** A hypothetical received-error counter rises from 30 to 37 without reset or wrap. Compute the change. Is that sufficient to establish a packet-loss rate or root cause?
7. **Virtual-interface reasoning:** A VM reports its virtual NIC up. The host's physical adapter is also up. Give two reasons the VM may still fail to reach a remote API. Draw the unverified parts of the path with dashed lines.
8. **Performance calculation:** A hypothetical constant 200 Mbit/s one-way link transfers 5 MB of payload, ignoring overhead and all other delays. Calculate the ideal payload-only transmission time. Explain why it is not a prediction of actual Wi-Fi download time.

### 13.1 Answer guide

1. Two adapters may exist while one or both links are unavailable or disabled. An Ethernet adapter connects through wired media; a Wi-Fi adapter uses radio. The OS exposes interfaces and manages communication with drivers.
2. Wired access can avoid radio contention and suit a fixed workstation but depends on cable, compatible hardware and policy. Wi-Fi supports mobility but shares radio airtime and depends on coverage, security and interference. Actual performance depends on the particular environment.
3. `3A = 3 × 16 + 10 = 58 = 00111010` in binary. Six octets = 48 bits = six bytes. `02` has I/G = 0 and U/L = 1, so the example is a locally administered individual address.
4. Example: X=`02:00:00:00:00:01`; Y=`02:00:00:00:00:02`; router-left=`02:00:00:00:00:11`; router-right=`02:00:00:00:00:12`; Z=`02:00:00:00:00:21`. Local frame X→Y: X/Y. Routed frames: X/router-left, then router-right/Z. Assume ordinary routing, correct next-hop mapping, permitted forwarding and no translation or tunneling. The IP destination remains Z under these assumptions.
5. Association is reported and usable IP configuration is absent. Possible reasons include incomplete automatic configuration or an incorrect/missing configuration or access-policy restriction. Read current configuration status privately without modification. The observed association does not establish full radio health, but absence of usable IP does not prove a radio failure.
6. `37 − 30 = 7` recorded errors. No rate denominator or verified cause is supplied; link counter errors are not automatically end-to-end packet loss.
7. Virtual network attachment, policy, addressing, routing, DNS or API availability could fail even when both adapter states report up. A VM's interface view is not proof of end-to-end connectivity.
8. `5 MB × 8 = 40 Mbit`; `40 / 200 = 0.2 s = 200 ms`. This is an idealized payload-only value; real transfer time depends on overhead, contention, retries, processing and other path limitations.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| Ethernet means Internet access. | Ethernet is a link technology; Internet reachability requires additional network and policy conditions. |
| Wi-Fi is the Internet. | Wi-Fi commonly provides local wireless access. The broader Internet may be unavailable. |
| A visible Wi-Fi name means I am connected. | Discovery is not association or authorization. |
| An enabled interface has a working physical link. | Administrative state and reported operational/link state differ. |
| A NIC must be a removable hardware card. | It may be integrated or external; virtual adapters can be software-provided. |
| Every interface has a conventional MAC address. | Some interface types, including loopback, have different link properties. |
| Every MAC is immutable and unique forever. | Current addresses can be locally assigned or randomized; duplicates and scoped reuse can occur. |
| A local MAC always identifies a specific manufacturer or person. | Address assignment and identity are different; locally assigned values may not identify a manufacturer at all. |
| A remote server needs the sender's original LAN MAC. | Normal routed forwarding uses a link representation appropriate to each hop. |
| A switch changes source MAC to its own for every forwarded frame. | Ordinary bridging forwards link frames without replacing both endpoint MAC addresses as a router would at a routed boundary. |
| Broadcast reaches the entire Internet. | Broadcast scope is local to the relevant link-layer domain and subject to policy. |
| CRC proves a frame is authentic. | CRC detects many accidental errors; it does not cryptographically authenticate a sender. |
| Link speed equals download speed. | It is not end-to-end application throughput. |
| An increased drop counter proves a damaged cable. | Drops may have several causes; counter meaning and other evidence must be checked. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. What is Ethernet, and how does its common modern link arrangement differ from infrastructure Wi-Fi?
2. What does a network interface do, and how is it different from a physical adapter?
3. Draw the conceptual data path from an application through the OS and NIC to the medium.
4. What is a link-layer frame? Explain source MAC, destination MAC, payload and FCS.
5. Why is a Wi-Fi frame not always identical to the two-address Ethernet example?
6. Explain why a 48-bit MAC address occupies six bytes; classify `02:00:00:00:00:01`.
7. Distinguish unicast, multicast and broadcast, including broadcast scope.
8. Why is a MAC address not a dependable stable user identity?
9. Which destination MAC does a host normally use on the first Ethernet hop toward a remote IP server? Why?
10. A Wi-Fi adapter is associated but has no usable IP configuration for the intended service. What is known and what remains unknown?
11. Why can a virtual NIC report up without external connectivity?
12. An interface reports a high link rate and zero recorded errors. Why is that insufficient to conclude an AI API is healthy?

### 15.2 Assessment answer cues

1. IEEE 802.3 family of wired networking; modern switched full-duplex Ethernet typically has dedicated links, while ordinary Wi-Fi uses coordinated shared radio airtime under IEEE 802.11.
2. An interface is the system's communication boundary; a physical adapter provides hardware support, whereas a virtual interface can be software-provided.
3. Application → OS networking stack → driver/queues → adapter/link mechanisms → medium; allocation of work depends on implementation.
4. Structured link data unit; destination identifies intended recipient/group, source identifies sender in the Ethernet example, payload carries data, FCS detects many accidental errors.
5. Wi-Fi framing can include different address roles and control fields for radio delivery and distribution; Ethernet's schematic is not a universal format.
6. Six groups × eight bits = 48 bits = six bytes; first octet `02` gives individual/local administration.
7. One intended recipient, group recipient set, all recipients within relevant broadcast domain subject to policy, respectively.
8. Current MAC may differ from factory assignment; local assignment, virtualization and privacy randomization make stable identity assumptions unsafe.
9. The local next-hop router interface's MAC (assuming conventional Ethernet delivery and known mapping), not the remote server's MAC.
10. Association is reported; usable IP configuration is absent. The exact cause, Internet path and service health are not established.
11. Guest link state may be virtual; forwarding, host path, network configuration and policy remain separate.
12. Both are local interface observations with limited scope; remote DNS, routing, transport, TLS, authorization and service processing can still fail.

### 15.3 Mastery checklist

- [ ] I can explain the local transmission medium, network interface and link partner without confusing Wi-Fi with the Internet.
- [ ] I can distinguish modern switched Ethernet from the common shared wireless access model and state one implementation caveat.
- [ ] I can draw and explain physical and virtual adapter paths and identify what remains unknown.
- [ ] I can explain link frames, FCS limitations and why Ethernet and Wi-Fi frame layouts differ.
- [ ] I can read a 48-bit MAC address, convert one octet and classify individual versus group and local assignment.
- [ ] I can explain private/randomized MAC addresses without assuming a permanent user identity.
- [ ] I can correctly label source/destination MAC addresses for direct Ethernet delivery and for a first routed hop.
- [ ] I can distinguish administrative state, carrier/association, IP configuration and service availability.
- [ ] I can reason about link errors and nominal link rate without asserting an unsupported root cause.
- [ ] I have completed an authorized read-only interface observation, or clearly recorded the blocked requirement and completed the paper alternative.
- [ ] I have independently answered the assessment questions and corrected misconceptions in L02 without exposing private data.

**Self-assessment:** Aim to explain all questions accurately in your own words. For each missed answer, identify the relevant section, write a corrected explanation and answer a different example without notes. Record theory and live-observation status separately. Do not claim that live work was completed if it was blocked. This lesson checkpoint does not override the module-level project or mastery criteria.

## 16. Summary and next learning boundary

Ethernet and Wi-Fi provide local communication through different physical media and access mechanisms. An operating system interacts with physical or virtual adapters through network interfaces. Link-layer frames carry data with information needed for local delivery; MAC addresses commonly identify individual or group recipients in Ethernet and Wi-Fi. Current MAC values can be locally assigned or randomized and must not be equated with immutable identity. A router typically creates a new link representation for an outgoing hop rather than sending the original Ethernet frame unchanged across an IP network.

Most importantly, link state is a limited observation. An enabled interface, a physical carrier, wireless association, usable IP configuration and application availability are separate conditions. Interpret the evidence before attempting a diagnosis.

Update entry L02 in `learning-notes.md` with your own diagram, calculation, observations or fallback classification, corrected misconceptions and mastery answers. The next lesson, `03-switches-routers-and-access-points.md`, will explain how these devices make different forwarding decisions. IP addressing and subnetting, full encapsulation, address discovery, routing, Wi-Fi security configuration, packet capture and advanced network performance analysis remain outside the scope of this lesson. Do not change any network settings to prepare for the next lesson.
