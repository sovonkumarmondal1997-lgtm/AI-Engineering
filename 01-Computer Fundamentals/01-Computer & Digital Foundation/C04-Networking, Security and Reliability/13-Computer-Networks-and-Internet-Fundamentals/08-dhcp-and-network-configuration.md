# 08 — DHCP and Network Configuration

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `08-dhcp-and-network-configuration.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** When a laptop joins a network, how does it obtain the IP address, subnet information, default gateway and DNS configuration needed to communicate, and how can an engineer recognize incomplete or incorrect configuration?

**Study method:** Predict → draw → calculate → interpret → explain → verify. Use entry L08 in `learning-notes.md`. Every address, lease, clock time, message sequence, configuration and incident in this lesson is synthetic (S) unless explicitly recorded by you as observed. The optional inspection is read-only. Do not initiate lease release or renewal, reconnect an interface for testing, change settings, send diagnostic traffic to example addresses, install software, or operate a DHCP server. No elevated privileges, paid account or public request is needed.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, you should be able to:

- Explain why a working Ethernet link or Wi-Fi association does not guarantee usable IP configuration.
- Identify the responsibilities of a DHCP client, server, lease pool and relay.
- Reconstruct the normal initial DHCPv4 discovery, offer, request and acknowledgment exchange (DORA).
- Interpret address, subnet mask, router, DNS server and lease duration fields individually.
- Calculate ordinary lease renewal, rebinding and expiration times from stated assumptions.
- Distinguish dynamic allocation, DHCP reservations and manually configured addresses.
- Explain why lease renewal does not necessarily change an IP address and why not all exchanges follow DORA.
- Distinguish IPv6 Router Advertisements (RA), Stateless Address Autoconfiguration (SLAAC), and DHCPv6.
- Identify evidence of incomplete configuration without incorrectly assigning a root cause.
- Inspect existing configuration safely and record unknown or unavailable fields honestly.

### 1.1 Prerequisite check

| Earlier learning | Knowledge needed here |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary numbers, address lengths, elapsed time and unit conversions. |
| Lessons 01–04 | Nodes, links, NICs, MAC addresses, switches, routers and TCP/IP layering. |
| Lesson 05 | IPv4/IPv6 notation, subnet masks, prefix membership. |
| Lesson 06 | Private addresses, link-local addresses and loopback. |
| Lesson 07 | Connected routes, default gateways and next-hop resolution. |

Before continuing, answer: (1) Is `192.168.10.53` inside `192.168.10.0/24`? (2) What does a default gateway do? (3) Can an associated Wi-Fi interface still lack a usable IP address?

**Answer cues:** (1) Yes, because the first 24 bits match. (2) It is a next hop used when an applicable default route is selected. (3) Yes. Association is a link-layer event, not proof of complete IP configuration. If any answer is uncertain, revisit the corresponding lesson. No programming or prior DHCP administration is required.

## 2. The network configuration problem

### 2.1 From link connectivity to usable communication

Imagine opening a laptop at home. It can detect an access point and associate successfully, yet a website may still be unavailable. Association establishes a way of exchanging local link-layer traffic, not all the information required by higher layers.

For ordinary IPv4 communication, a host needs suitable addressing and routing information. For a typical application that uses hostnames, it also needs a usable name-resolution mechanism. These are separate requirements.

```text
Physical or wireless link available
                |
                v
Suitable IP address and prefix configured
                |
                v
Applicable route and next-hop information available
                |
                v
Name resolution available when a name is needed
                |
                v
Transport, security and application exchanges
```

This is a dependency illustration, not a strict execution timeline. Some local services work without a default route or DNS; some applications use cached names, numeric addresses or proxies. The existence of a configuration field does not prove that its referenced service responds.

A technician could enter all necessary settings manually. But if hundreds of computers join and leave, manual assignments become expensive to coordinate. Two hosts may accidentally use the same address, devices may retain obsolete gateway settings, and a resolver change may require touching every workstation.

DHCP (Dynamic Host Configuration Protocol) addresses this configuration-management problem by allowing participating hosts to obtain parameters from network infrastructure. DHCP does not itself forward application packets, translate addresses, resolve names or guarantee Internet access.

### 2.2 What each configuration field enables

| Field | Question it answers | Example (S) | Consequence if missing or incorrect |
|---|---|---|---|
| IPv4 address | Which local IP identity is configured? | `192.168.10.25` | The intended IPv4 communication may not work. |
| Subnet mask / prefix | Which address range is considered directly connected in the simple subnet model? | `255.255.255.0` (`/24`) | On-link and off-link decisions may be wrong. |
| Router option | Which router(s) can be used as gateways? | `192.168.10.1` | Ordinary off-link traffic may fail if no other applicable route exists. |
| DNS server option | Which resolver address(es) can the client use? | `192.168.10.53` | Name resolution may fail unless another mechanism is available. |
| Lease duration | How long may this dynamic assignment be used before it must be extended or cease? | 8 hours | An expired lease must not be treated as a continuing allocation. |
| DHCP server identifier | Which server participates in the assignment? | `192.168.10.2` | Useful for interpreting a DHCP exchange; not itself the default router or DNS resolver. |

The table is a simple IPv4 case. DHCP can supply other options, and the host may have multiple interfaces, routes, addresses and resolver policies. The operating system combines settings according to its own configuration and applicable policy. A manual override or another configuration source may affect the final state.

### 2.3 Three separate services

| Component | Purpose | Example question |
|---|---|---|
| DHCP | Supplies network configuration. | What address and resolver should I use? |
| DNS | Resolves names and returns DNS information. | What address records exist for this hostname? |
| Router | Forwards IP packets between networks. | Which next hop should carry this packet? |

These functions can coexist in one home router appliance, but they are not the same function. A DHCP server can be working while the router has no upstream connectivity. DNS can be working even when a particular web application is unavailable.

## 3. DHCPv4 architecture and allocation

### 3.1 Client, server, pool and lease

A **DHCP client** is software associated with a host's networking configuration. It requests parameters and applies accepted settings through the operating system. A **DHCP server** manages configuration and allocation policy for one or more networks. A **pool** is the set of addresses made available for allocation under that policy. A **lease** records a time-bounded permission to use a dynamically assigned address.

```text
            Local IPv4 subnet (synthetic)

  Laptop A          Laptop B           DHCP server
  DHCP client       DHCP client        Address allocation policy
      |                 |                     |
      +-----------------+---------------------+
                   Ethernet switch / AP
                                              
  Default gateway .1  -------- other networks
  DNS resolver .53    -------- name-resolution service
```

A server commonly maintains records of allocated addresses, client identifiers and expiry times. The actual implementation may be distributed or redundant. A lease is not proof of device ownership or user authentication. DHCP client identifiers may differ from MAC addresses; devices may also have randomized or changing link identifiers. Do not use a MAC address as a guaranteed permanent identity.

### 3.2 Worked pool calculation

Suppose an authorized network designer has defined the following hypothetical pool. You are not configuring it.

- Subnet: `192.168.10.0/24`.
- Ordinary host range: `.1` to `.254`.
- Dynamic allocation pool: `192.168.10.100` through `192.168.10.199`, inclusive.
- Router `.1`, server `.2` and resolver `.53` are outside the pool.

Number of pool addresses = last value − first value + 1 = 199 − 100 + 1 = **100**.

If 68 addresses are leased and 7 additional addresses are unavailable, and those two sets do not overlap, then 100 − 68 − 7 = **25 addresses** remain potentially available. Actual allocation depends on server state and policy. An address that looks unused in a client snapshot is not necessarily available. Never assign one yourself based on this arithmetic.

This pool is a separate illustration, not the allocation pool for the `.25` lease used later. The subnet has 256 total addresses and 254 ordinary host addresses, but the administrator may choose a smaller pool. The subnet size is not the pool size.

### 3.3 How DHCP communicates before a host has an address

DHCPv4 is an application-layer configuration protocol carried over UDP and IPv4. UDP will be studied in lesson 10. The normal server port is 67 and client port is 68; ports are transport-layer identifiers, not physical connectors. On an ordinary IPv4 Ethernet-like network, a new client without an assigned address can initially use source `0.0.0.0` and destination `255.255.255.255` for a broadcast discovery. It can already send local link-layer frames.

The limited IPv4 broadcast is local to the relevant network; a normal router does not simply forward it across the Internet. Responses can use broadcast or unicast depending on the client's state, flags, and delivery conditions. A DHCP relay changes the path used to reach a server elsewhere (section 5). This explains why DHCP can bootstrap IP configuration without first requiring an ordinary usable IPv4 address or DNS lookup.

Do not confuse the use of `0.0.0.0` as a source during initial configuration with a server's wildcard bind address from lesson 06. The context determines the meaning.

## 4. Initial IPv4 allocation — DORA

DORA is a mnemonic for the usual four-message initial acquisition sequence: **Discover, Offer, Request, Acknowledge**. It is a useful starting model, not a promise that every DHCP exchange has exactly four messages or four observed packets.

### 4.1 Message timeline

```text
Client (no usable lease)                     DHCP server
        |                                         |
        |------ DHCPDISCOVER -------------------->|  Find server(s)
        |<----- DHCPOFFER ------------------------|  Propose address/options
        |------ DHCPREQUEST --------------------->|  Select offer/request
        |<----- DHCPACK --------------------------|  Confirm allocation
        |                                         |
        |  Check applicable configuration,       |
        |  then use accepted settings            |
```

Arrows show logical message direction, not universal packet destinations or a measured network capture.

**Discover:** The client seeks available DHCP service. It may ask for configuration options or suggest a previously used address. A server may not respond if it has no suitable address or policy disallows allocation.

**Offer:** A server proposes an address and associated options. More than one server may respond in a network. A client selects an offer according to its implementation. An offer alone is not the completed assignment.

**Request:** In the usual initial selecting state, the client communicates its chosen server and requested address, typically broadcasting so other offering servers can recognize that their offers were not selected. The same DHCPREQUEST message type is used in other states too, including renewal; its interpretation depends on context.

**Acknowledgment:** The selected server confirms the allocation and configuration using DHCPACK. The client records the accepted lease and applies usable settings, including any required address-conflict checks. Receiving an ACK is not a test of the gateway, DNS, TLS or an application service.

A DHCPNAK can tell a client its requested address/configuration is not acceptable in the relevant state. A client that detects an address conflict can decline the address using DHCPDECLINE and attempt configuration again. A timeout is not a NAK; one is absence of a usable response within a waiting interval and the other is a protocol message. Retries, reboots, previously known addresses and policy can produce different sequences.

### 4.2 Worked DORA trace

All fields below are invented. Use them only on paper.

| Step | Client's knowledge | Server action | State of assignment |
|---|---|---|---|
| Discover | Knows its local interface and requests settings | Looks for a suitable allocation | No accepted lease yet |
| Offer | Receives proposal for `192.168.10.25` | Proposes address, mask, router, DNS and duration | Offered, not yet confirmed |
| Request | Selects proposal and asks for `.25` | Evaluates selected request | Requested |
| ACK | Receives confirmed settings | Records allocation | Confirmed, subject to client checks |

The DHCPv4 transaction identifier helps correlate messages belonging to an exchange. You do not need to memorize byte layouts. If two servers offer addresses, the client does not ordinarily combine half of one offer with half of another into an arbitrary assignment.

### 4.3 Why this design is useful and what it cannot guarantee

An initial exchange allows the server to coordinate configuration instead of every device choosing an address independently. It also allows the client to choose among responses. The trade-off is dependence on correctly functioning network infrastructure and allocation policy. DHCP responses can be delayed or absent, and networks must protect against unauthorized configuration sources. Do not attempt to reproduce such a security incident by starting a DHCP server or injecting messages.

## 5. DHCP relays and configuration options

### 5.1 A server can be outside the client's subnet

In an enterprise network, one centrally managed DHCP service may support many subnets. A **relay agent** on the local network can forward DHCP requests and responses between the client subnet and the server. In classic DHCPv4 relay operation, information such as the relay's gateway IP address field helps the server determine the client subnet and choose appropriate allocation policy.

```text
Subnet A                         Other network
+------------------+             +----------------+
| Client           |             | DHCP server    |
| DHCPDISCOVER     |             | pools for A/B  |
+--------+---------+             +--------+-------+
         |                                |
         +--- local broadcast ---> Relay--+ forwarded message
         <--- local delivery ----- Relay<-+ server response
```

The relay is often a router or a routing-capable device, but the forwarding of DHCP messages is a special configured role. It is not ordinary IP forwarding of the client's limited broadcast. The relay is not necessarily the allocating server. A relay fault, upstream policy or routing problem can affect DHCP even when the local link works.

### 5.2 Common options

DHCPv4 uses extensible options to convey parameters. Examples include subnet mask (option 1), router addresses (3), DNS server addresses (6), lease duration (51), server identifier (54), renewal time (58), and rebinding time (59). These identifiers are recognition vocabulary, not a memorization requirement. The IP assignment itself is represented in DHCP message fields; not every setting is an option of the same kind.

A router option may contain multiple router addresses. DNS options may contain multiple resolvers. The host can also receive routing options, which can change the effective route configuration. In this lesson's simple model, assume one router, one resolver, and no extra policy routes unless stated otherwise.

## 6. Worked configuration — the eight-hour lease

Use the roadmap's example exactly:

```text
Synthetic DHCPv4 assignment (S)
IPv4 address     : 192.168.10.25
Prefix           : /24
Subnet mask      : 255.255.255.0
Default gateway  : 192.168.10.1
DNS resolver     : 192.168.10.53
Lease duration   : 8 hours
```

### 6.1 Verify the subnet

From lesson 05, `/24` means 24 network-prefix bits and 8 remaining bits. The mask is `255.255.255.0`.

```text
Address:   11000000.10101000.00001010.00011001
Mask:      11111111.11111111.11111111.00000000
AND:       11000000.10101000.00001010.00000000
           192      168      10       0
```

Network: `192.168.10.0/24`. Total addresses: 2^8 = 256. Ordinary broadcast: `192.168.10.255`. Ordinary host range: `.1` to `.254`. Both gateway `.1` and DNS resolver `.53` fall within this subnet, as does client `.25`. They are distinct addresses in this example. Membership does not prove those services are reachable or configured correctly.

### 6.2 Interpret a request after DHCP configuration

Suppose a program needs to contact a hypothetical service on another subnet. It may first use its configured resolver to obtain an IP address for a hostname (lesson 09). If that resolver is `.53`, the ordinary connected route can support local delivery to it. For a hypothetical remote numeric address `203.0.113.10`, the connected `/24` does not match. With a suitable default route installed, the host chooses `.1` as the next hop and uses link-layer address resolution as learned in lesson 07.

```text
Client .25 -- local link --> Resolver .53 (name resolution, when needed)
Client .25 -- local link --> Router .1 --> remote network (IP forwarding)
```

The remote address is documentation-only; never send a request to it for this exercise. A successful DHCP exchange provides configuration, not proof that the next-hop router forwards, the resolver answers, the remote service accepts connections, or the application performs correctly.

### 6.3 Change one field on paper

| Synthetic change | Expected consequence under simple assumptions |
|---|---|
| Remove default route, keep correct local address and prefix | Local IP communication may continue; destinations requiring the missing route may be unreachable. |
| Remove DNS resolver configuration, retain correct route | Numeric-IP communication may remain possible; ordinary uncached name resolution may fail if no other resolution mechanism exists. |
| Use `/26` instead of `/24` | `.25` and `.1` remain in `.0–.63`, as does `.53`, but `.100` would no longer be treated as directly connected by this prefix. |
| Replace gateway with an unresponsive router | Off-link traffic using that next hop may fail despite a valid address and working link. |
| Replace DNS resolver with an unavailable one | Name queries may time out or fail; the gateway can still be usable. |

These are predictions, not measurements. A numeric-IP HTTPS request may still fail certificate identity validation or virtual-host routing. Numeric access is not a general workaround for DNS failures; do not disable identity verification or bypass policy.

## 7. Lease renewal, rebinding and expiration

### 7.1 Why leases expire

Devices join, leave and move. A time-bounded lease enables an allocation service to reclaim addresses after they are no longer allocated. It also provides opportunities to distribute updated settings. Short leases allow more frequent reallocation opportunities but increase renewal demand and sensitivity to configuration-service outages. Long leases reduce renewal frequency but can keep addresses occupied longer. Lease choice depends on churn, availability, address capacity and operational policy.

### 7.2 Three important times

- **T1 (renewal):** The client normally begins trying to extend its lease with the server that issued it. In the usual DHCPv4 renewing state, DHCPREQUEST is sent by unicast to that server.
- **T2 (rebinding):** If renewal has not succeeded by T2, the client tries to extend the lease through any suitable DHCP server, normally broadcasting DHCPREQUEST in the rebinding state.
- **Expiration:** If the lease is not extended by its expiry, the client must stop using the expired leased address and obtain valid configuration before resuming its ordinary use.

The standard default DHCPv4 timer fractions are T1 = 0.5 × lease duration and T2 = 0.875 × lease duration when the server does not provide different values. Actual timing may vary, and the client can retry. The server can supply timers. These default fractions are not a rule for all DHCPv6 exchanges or all operating-system displays.

### 7.3 Worked lease timeline

Assume an eight-hour lease whose effective start is 09:00 and whose renewal/rebinding timers use the default fractions. Ignore timing jitter, clock changes and message transit time in the calculation.

- Duration = 8 × 60 = 480 minutes = 28,800 seconds.
- T1 = 480 × 0.5 = 240 minutes = 4 hours after start → **13:00**.
- T2 = 480 × 0.875 = 420 minutes = 7 hours after start → **16:00**.
- Expiration = 480 minutes after start → **17:00**.
- Remaining time from T2 to expiry = 60 minutes.

```text
09:00              13:00            16:00       17:00
  |------------------|----------------|-----------|
Start                T1               T2          Expiry
     normal use          renew tries     rebind tries
     (no early failure)                  if no ACK
```

If an acceptable renewal is received earlier, later timers are calculated for the renewed lease. Assume, for example, a renewed eight-hour lease effectively begins at 13:00: T1 becomes 17:00, T2 20:00 and expiry 21:00. The same IP address can remain in use. These times illustrate elapsed-time calculations, not exact packet timestamps from an OS. A real client may display obtained and expiry times, but a display does not reveal every timer or exchange.

### 7.4 Failure and recovery cases

| Case | What may happen | What you cannot conclude automatically |
|---|---|---|
| Server temporarily unavailable before T1 | Existing valid configuration can remain usable if the rest of the network works. | Every connected client immediately loses networking. |
| No successful renewal before T2 | Client proceeds toward rebinding. | The original server is definitely offline; a path or policy problem could exist. |
| Lease expires without extension | Client ceases using the expired lease; recovery requires valid configuration. | All address families and loopback services are necessarily unavailable. |
| Client restarts with remembered address | A confirmation/request path may be used rather than fresh DORA. | A four-message exchange must always appear. |
| Client moves to another subnet | Previously suitable configuration may be inappropriate; client/network behavior determines reconfiguration. | The same lease is portable across unrelated networks. |

DHCPRELEASE is a protocol message used when a client relinquishes a lease; it is not required as a lesson activity. Do not manually release, renew or cycle an interface. Those operations can disrupt connectivity, including remote sessions. Existing lease state should be observed rather than manipulated.

## 8. Dynamic, reserved and manual configuration

### 8.1 Compare the approaches

| Approach | Mechanism | Advantages | Trade-offs |
|---|---|---|---|
| Dynamic DHCP allocation | Server selects from an available pool under lease policy. | Centralized options, efficient reuse, simple onboarding. | Requires reachable DHCP infrastructure for acquisition and extension; addresses can change. |
| DHCP reservation | Server policy consistently associates an intended address with a recognized client identifier. | Predictable address with centralized settings. | Depends on identifier stability, server policy and DHCP service; mismanaged reservations can conflict. |
| Manual static configuration | Administrator sets address, prefix, route and related settings on host. | Can function without DHCP for that configuration; predictable if managed properly. | Manual coordination, conflict risk, stale settings and operational effort. |

A reservation is commonly implemented by server-specific administration and can still use DHCP lease exchange. It is not the same as manually setting a static IP on the host. The protocol also describes allocation modes; products may use differing terminology for fixed or permanent assignments.

### 8.2 Engineering example

A company has temporary developer laptops and long-lived internal inference endpoints. It may use dynamic configuration for laptops and managed address reservations or other stable service-address mechanisms for long-lived workloads. A service name, load balancer or managed private endpoint may be preferable to making applications depend on a machine's individual IP. Address stability alone is not application availability.

Consider a manually configured `.120` inside an active DHCP pool that also assigns `.120` to a laptop. An address conflict can cause unpredictable reachability. This is why address management matters. The correct operational response is to report and coordinate with an authorized administrator, not pick another apparently unused address or change your settings as an experiment.

### 8.3 What happens without successful IPv4 DHCP?

Depending on the OS, interface policy and existing state, a host may retain a still-valid lease, have no suitable IPv4 address, or configure an IPv4 link-local address in `169.254.0.0/16` (often called APIPA on Windows). The link-local mechanism selects from the usable part of that range and performs conflict checks. Link-local addresses are intended for communication on the local link, not normal routed Internet communication.

Seeing such an address can be a clue of missing ordinary IPv4 configuration in a DHCP-managed environment. It is not definitive proof of a DHCP server outage: intentional link-local configuration, local client issues, link problems, relay failures, allocation exhaustion or network policy are alternatives. IPv6 and loopback can have independent working paths. Do not force a fallback to observe it.

## 9. IPv6 configuration — Router Advertisements and SLAAC

### 9.1 Why IPv6 is not simply DHCPv4 with larger addresses

IPv6 has its own address architecture and Neighbor Discovery mechanisms. An interface can possess several IPv6 addresses at once, including a link-local address and one or more addresses used for wider communication. Different configuration mechanisms may operate together.

**Router Advertisements (RA)** are ICMPv6 Neighbor Discovery messages from routers. A host can use information in these advertisements to learn about routers and prefixes on a link. A router can advertise a nonzero router lifetime to indicate availability as a default router; a zero router lifetime means it is not offering itself as a default router through that advertisement. Other information in the same advertisement may remain useful.

**Stateless Address Autoconfiguration (SLAAC)** allows hosts to form IPv6 addresses from suitable advertised prefix information and locally generated interface identifiers, without requiring a DHCPv6 server to assign each address. The host uses Duplicate Address Detection (DAD) where applicable before normal use. DAD helps detect duplicate addresses on the link; it does not provide authentication or guarantee that no future conflict is possible.

### 9.2 A simplified timeline

```text
IPv6 host                           Local IPv6 router
    |                                      |
    |  Form link-local address; DAD         |
    |                                      |
    |--- Router Solicitation (optional) -->|
    |<-- Router Advertisement -------------|
    |    Prefix information, router lifetime|
    |                                      |
    |  Form eligible SLAAC address; DAD     |
    |  Learn default router if advertised  |
    |  Learn DNS settings if supplied      |
```

Routers also send unsolicited advertisements; a solicitation is not mandatory for every exchange. The sequence is simplified; address validation, router discovery and other configuration can overlap. The advertised prefix's Autonomous flag indicates whether it can be used for autonomous address formation under the applicable SLAAC rules. The On-link flag serves a different purpose. A prefix suitable for address formation does not by itself guarantee on-link reachability of every matching address.

### 9.3 Worked IPv6 example

Assume the following synthetic advertisement and resulting host configuration. The global-style prefix is reserved for documentation, not for deployment.

| Item | Example (S) | Interpretation |
|---|---|---|
| Advertised prefix | `2001:db8:10:1::/64` | First four 16-bit groups form the 64-bit prefix. |
| Autonomous flag | Set | Eligible for SLAAC in this example. |
| On-link flag | Set | Prefix advertised as on-link for its valid lifetime. |
| Router source | `fe80::1` | Link-local router address, associated with this interface. |
| Router lifetime | 1,800 seconds | Router may remain in default-router list for 30 minutes absent a refresh or other changes. |
| Formed address | `2001:db8:10:1::25` | Illustrative host address, not an actual generation algorithm. |
| Optional DNS setting | `2001:db8:10:1::53` | Illustrative resolver advertised via an RA DNS option. |

A 1,800-second router lifetime equals 30 minutes. This lifetime is distinct from the preferred and valid lifetimes associated with an address or prefix. A host can refresh router information when it receives a suitable new advertisement. If router information expires while a valid address remains, local IPv6 communication may still work but destinations requiring that default router may be unreachable, absent other routes.

A preferred address can normally be selected for new communication; when its preferred lifetime ends, it becomes deprecated, while it may remain valid for existing use until its valid lifetime ends. Exact selection rules and interface identifiers are beyond this lesson. SLAAC does not require embedding the device's MAC address in the resulting IPv6 address. Modern implementations can use other identifier-generation approaches.

## 10. DHCPv6 — complementary IPv6 configuration

### 10.1 Stateful and information-only operation

DHCPv6 can provide addresses and other configuration, and can also delegate prefixes to suitable clients such as routers. Prefix delegation is awareness only here. In a stateful address assignment, the server maintains allocation state. In information-only operation, the client obtains additional settings without requesting a DHCPv6 address lease. An IPv6 host may use SLAAC for its address and DHCPv6 for additional information, depending on network and host policy.

The normal initial four-message DHCPv6 address acquisition is:

```text
IPv6 client                         DHCPv6 server
    |--- Solicit ----------------------->|
    |<-- Advertise ----------------------|
    |--- Request ----------------------->|
    |<-- Reply --------------------------|
```

DHCPv6 uses UDP ports 546 (client) and 547 (server/relay). Initial server discovery can use link-scoped multicast to DHCPv6 servers and relays rather than IPv4-style broadcast. Information-request/Reply and optional Rapid Commit exchanges are examples of different message sequences. DHCPv6 also has renewal and rebinding mechanisms; do not apply the DHCPv4 timer fractions universally to them.

### 10.2 Keep address, router and DNS sources separate

| Function | DHCPv4 in ordinary managed IPv4 | IPv6 automatic configuration |
|---|---|---|
| Local address | DHCPv4 allocation | SLAAC and/or DHCPv6, or other configuration |
| Prefix and on-link information | Subnet mask and connected routes | RA prefix information and other routing configuration; address assignment alone is not on-link proof |
| Default router | Commonly DHCPv4 router option | Neighbor Discovery Router Advertisements (or separately configured routes) |
| DNS resolver | Commonly DHCPv4 DNS options | RA DNS options, DHCPv6 options or another configuration source |
| Local link discovery | ARP for IPv4 link-address resolution | IPv6 Neighbor Discovery |

The key distinction is that the ordinary DHCPv6 address exchange does not replace IPv6 default-router discovery. The IPv6 host can have a valid DHCPv6 address but no usable default router. Conversely, a host can use SLAAC, RA default-router information and RA DNS options without needing a DHCPv6 address allocation.

Router Advertisements can indicate managed-address and other-configuration availability using flags commonly called M and O. The Autonomous and On-link flags belong to prefix information. Do not treat M/O flags as universal commands that force every operating system to behave identically, or assume they disable SLAAC by themselves. Host policies and implementations differ. Advanced flag handling, prefix delegation, privacy address algorithms and enterprise IPv6 configuration are deferred.

## 11. Troubleshooting, security and engineering applications

### 11.1 Diagnose one boundary at a time

Start by identifying the interface and address family involved. Then distinguish configuration from actual reachability. Record each observation before selecting a hypothesis. Never modify network settings simply to see whether a problem disappears.

| Synthetic observation | Plausible explanations | Safe next step | Unsupported conclusion |
|---|---|---|---|
| Wi-Fi associated, no usable IPv4 configuration visible | DHCP acquisition pending, client policy, allocation failure | Inspect existing address and DHCP status | Internet provider is down |
| IPv4 link-local address only | No ordinary IPv4 lease, deliberate link-local setup | Check whether DHCP is expected; note other address families | DHCP server definitely failed |
| Valid-looking address, no default route | Missing router option, route policy, intentionally isolated subnet | Inspect applicable routing information | All local communication is impossible |
| Address and gateway visible, resolver field missing | Resolver setup incomplete or supplied elsewhere | Inspect existing resolver settings if available | All numeric-IP connections must fail |
| Lease nearing expiry | Ordinary timer progression, renewal not yet visible | Record current state and seek existing authorized evidence if needed | Client has already lost its lease |
| IPv6 address visible, no IPv6 default route | RA missing/expired, deliberate policy, different routing context | Inspect existing IPv6 route information | DHCPv6 address allocation failed |
| DHCP server and gateway addresses differ | Separate services on separate devices | Identify each field's role | Configuration is wrong because they differ |

A good diagnosis might read: “The supplied snapshot shows an IPv4 link-local address and no ordinary IPv4 default route on interface A. This is consistent with incomplete IPv4 provisioning. It does not identify whether the client, relay, server or policy is responsible. Existing status evidence should be reviewed by the authorized operator.”

### 11.2 Security and privacy

DHCP configuration is security-sensitive because incorrect address, router or resolver information can disrupt communication or influence where subsequent traffic goes. A configuration response is not evidence that the network or its application endpoints are trusted. Managed environments may use switch and access-network controls to restrict untrusted DHCP traffic and IPv6 Router Advertisements. These controls are awareness topics only; do not configure or test them in this module.

Do not share raw configuration reports. They may contain internal domains, adapter identifiers, hostnames, addresses, DHCP server details and topology. Do not enter credentials or change DNS servers to diagnose a problem. Never create an unauthorized DHCP server or send forged discovery or advertisement messages.

### 11.3 Industry relevance

| Engineering situation | Why configuration matters |
|---|---|
| Developer workstation onboarding | The device needs suitable addressing, routing and resolver policy before downloading dependencies or accessing services. |
| Virtual machine provisioning | A virtual NIC may obtain configuration from managed network infrastructure. Provider behavior varies; not all platforms expose a conventional DHCP exchange to the guest. |
| Data engineering worker | Access to a remote database or object store depends on valid routes and name resolution as well as application credentials. |
| Distributed ML training | Workers may need to reach coordination and data endpoints; valid address assignments are necessary for many deployments but do not guarantee collective communication. |
| Model-serving incident | Separate incomplete network configuration from TLS, transport or inference-service failures before restarting a model process. |
| Enterprise platform operations | Centralized assignment reduces manual configuration drift; address capacity and service availability still need monitoring and governance. |

The production lesson is to observe the actual effective configuration in the correct host or network namespace. Do not infer a VM's or container's configuration from the host alone. DHCP is one piece of provisioning, not a substitute for secure network architecture or application health monitoring.

## 12. Guided practical activity — reconstruct a lease and inspect configuration

**Purpose:** Draw DORA, explain a synthetic lease, calculate renewal milestones and recognize configuration fields on an authorized device without changing them. This is a lesson activity, not the module's guided lab or final project.

**Tools:** Paper or an existing text editor; optionally the built-in network settings UI or ordinary terminal on your own authorized machine. No network traffic generation, administrator access, new software, hardware or cloud resources. If local inspection is not authorized or tooling is unavailable, complete the synthetic exercise and mark live inspection unavailable (U). Never represent paper examples as live output.

### 12.1 Part A — predict, draw and calculate

1. Write the four initial DHCPv4 message names in order from memory. Mark which participant sends each and what it achieves.
2. Copy the synthetic eight-hour lease from section 6. Identify the address, subnet, gateway, resolver and duration.
3. Predict the relevant route for local `.53` and off-link `203.0.113.10` under the assumptions of section 6. No requests are sent.
4. Calculate T1, T2 and expiry for an effective lease start at 09:00 with default timers.
5. Draw a second diagram showing IPv6 SLAAC, RA default-router discovery and optional DHCPv6 information provision. Identify which component provides default-router information.
6. Explain one possible result of a missing gateway and one possible result of missing DNS information, without asserting every connection will fail.

Check against sections 4, 6, 7 and 10 only after completing the predictions.

### 12.2 Part B — optional read-only local configuration inspection

Choose only the instructions for your environment. Run commands in a normal, non-elevated terminal on an authorized computer; do not use `sudo` or administrator elevation. Read only the relevant interface. Do not paste full outputs into chat, a public repository or shared notes. If any command is unavailable, do not install it. Use the existing settings UI or mark the field unknown.

**Windows (PowerShell or Command Prompt):**

```powershell
ipconfig /all
```

Privately look for the adapter being used, whether DHCP is enabled, IPv4 address, subnet mask, default gateway, DNS servers and, where present, lease obtained/expiry and DHCP server fields. DHCP enabled is a configuration setting, not conclusive evidence of a successful lease. Fields may be absent depending on the adapter and configuration. Do not use any release, renewal, registration or cache-flushing option.

**Linux:**

```bash
ip addr show
ip route show
ip -6 route show
```

These display interface address and route information. If already available on a system using systemd-resolved, the following also displays resolver configuration:

```bash
resolvectl status
```

If the system uses another resolver or network manager, use the existing UI if appropriate or mark resolver/source information unknown. The `dynamic` flag, `valid_lft` or a route protocol label is a useful clue, not complete DHCP transaction or timer evidence. Address lifetimes are not always DHCP lease lifetimes. A stub resolver address may identify a local resolver rather than the upstream DNS server. Do not invoke setter subcommands.

**macOS:** Open System Settings → Network → the current service → Details → TCP/IP (labels vary by release). Read the configuration mode, IP address, subnet information and router where displayed; view DNS settings if available. Do not edit fields, click Renew DHCP Lease, or apply changes. Exit the settings view without modifying anything. Lease timer details may not be exposed here; mark them unknown rather than guessing.

No command in this exercise is intended to actively contact a test endpoint or trigger a DHCP transaction. Normal background network activity of the machine can continue independently. Do not claim no network traffic occurred merely because these instructions are read-only.

### 12.3 Record a redacted evidence table

Use the following structure in `learning-notes.md`, entry L08. Values in the second column are sample labels, not observed results.

| Field | Example of redacted recording (S) | Your observation / evidence class |
|---|---|---|
| Environment and interface | Linux, interface A | |
| Configuration mode | DHCP indicated / manual / unknown | |
| IPv4 address scope and prefix | Private IPv4, `/24` | |
| Default route | Present / not visible / unknown | |
| Resolver configuration | Present / not visible / unknown | |
| Lease duration | 8 hours in a synthetic example | |
| IPv6 address scope | Link-local present | |
| IPv6 default route | Present / not visible / unknown | |
| Remaining uncertainty | Actual lease exchange not observed | |

Evidence labels: O = directly observed; I = inferred from stated evidence; S = synthetic; U = unavailable or unknown. If supplied evidence is used, identify it as supplied rather than personally observed. Keep actual device identifiers, internal names, precise addresses, MACs and user paths out of shared notes. Record only the field or classification needed. A missing field in a particular display is not proof the operating system lacks that configuration. Note whether you inspected an active interface, virtual adapter or an uncertain context.

### 12.4 Part C — interpret a supplied synthetic snapshot

```text
SYNTHETIC SNAPSHOT — not command output
Interface: A, link associated
IPv4: 192.168.10.25/24
Default IPv4 route: not present in supplied table
DNS: 192.168.10.53
IPv6: not shown
Lease expiry: unknown
```

Answer: Is the DNS address inside the local subnet? What is the likely effect of no default route? Is DHCP failure established? Is IPv6 absent?

**Expected reasoning:** `.53` is within the `/24`. Under ordinary connected-route assumptions, it may be reachable without a default route. Off-link traffic requiring a default route may fail, but other specific routes could exist. The snapshot does not establish DHCP failure or absence of IPv6; both require further evidence. Mark the supplied snapshot S and your deductions as reasoning based on S, not O.

Close the read-only view. No cleanup of system settings or network services is needed because none were created or changed by this activity. If you saved private notes, retain only intended redacted information. Record the activity status and whether optional inspection was performed, unavailable or deferred.

## 13. Independent practice

Attempt all eight tasks before reading the answer guide. All addresses and scenarios are synthetic and must not be used as live targets.

### Exercise 1 — Reconstruct DORA

A client has no accepted lease. Two servers offer different addresses. Write the normal initial four-message sequence, its logical direction, and the point at which an assignment is confirmed. Explain whether the first offer alone establishes a lease the client may use.

### Exercise 2 — Interpret the configuration

A client receives `192.168.20.42/26`, router `192.168.20.1`, DNS `192.168.20.60`. Compute the network address, mask, ordinary broadcast and host range. Are the router and resolver in the same prefix? Does that establish successful communication?

### Exercise 3 — Lease timing

A twelve-hour lease effectively begins at 06:00. Assume default DHCPv4 timers and no renewal succeeds. Find T1, T2, expiration and remaining time between T2 and expiration. Explain what would change if an acceptable new twelve-hour lease effectively began at T1.

### Exercise 4 — Pool capacity

A pool includes `.50` through `.149`, inclusive, in a `/24` network. There are 81 leased addresses and 4 unavailable addresses not counted among those leases. Compute the total pool and remaining potential allocations. Why is this not proof that a new client will obtain an address?

### Exercise 5 — Diagnose two missing fields

Client A has an ordinary address and connected route but no applicable off-link route. Client B has an applicable default route but no visible DNS resolver configuration. For each, describe a possible working operation, possible failing operation, and an uncertainty. Do not propose changing settings.

### Exercise 6 — Relay reasoning

A client in subnet A and the DHCP server in subnet B communicate through a configured relay. Draw the message path. Explain why ordinary routers do not forward the initial limited broadcast as regular Internet traffic and why a relay is not necessarily the allocating server.

### Exercise 7 — IPv6 configuration

Host X has a SLAAC address and a valid RA default-router entry. Host Y has a DHCPv6-assigned address, but no RA default-router entry or other off-link route. Which host has configuration supporting ordinary off-link routing under these assumptions? Explain what supplies DNS information and why actual reachability is unproven.

### Exercise 8 — Evidence and configuration policy

An administrator wants a stable address for an internal service and centrally managed settings for 200 temporary client devices. Compare a reservation, manual static configuration and dynamic DHCP for these roles. A client screenshot shows only an IPv4 link-local address. List two plausible explanations and one safe next observation. State the limitations of your conclusion.

### Answer guide

1. Discover (client to server(s)), Offer (server(s) to client), Request (client selection/request), ACK (selected server confirmation). The offer is preliminary, and usable configuration is subject to client checks. Message retransmissions and other state transitions can differ.
2. `/26` gives mask `255.255.255.192`, blocks of 64 addresses. `.42` belongs to `.0–.63`; network `.0`, broadcast `.63`, ordinary hosts `.1–.62`. Router `.1` and resolver `.60` match the prefix. Correct membership alone does not prove either service works.
3. T1 = 6 hours → 12:00; T2 = 10.5 hours → 16:30; expiry = 18:00. Remaining 1.5 hours. A new twelve-hour lease starting at 12:00 gives T1 18:00, T2 22:30, expiry 00:00 the following day, under the same timer assumptions. A successful renewal need not change the address.
4. 149 − 50 + 1 = 100; 100 − 81 − 4 = 15 potentially available addresses. Client eligibility, allocation policy, server/relay reachability and actual state still matter.
5. A may reach local peers but fail off-link delivery. B may reach a numeric destination but fail ordinary uncached hostname resolution. A might have a separate interface or address family; B might use cached or alternate resolution. Neither case proves an upstream outage.
6. Client → local broadcast → relay → server; server → relay → client. Relay operation is specifically configured to carry DHCP information between subnets. It is separate from normal limited-broadcast routing and from address allocation policy.
7. X has the stated default-router information, whereas Y lacks the needed off-link route. Either may obtain DNS settings through RA DNS options, DHCPv6 or another configuration source. A usable route and address do not prove the next hop or remote service responds.
8. Dynamic leases suit temporary clients; a reservation can provide stable managed configuration for a service if supported, while manual configuration requires careful coordination and independent updating. Other stable endpoints may be preferable. Link-local could reflect failed ordinary acquisition or deliberate configuration; client/relay/server/policy problems are alternatives. Inspect current DHCP mode and route state read-only; do not assign an address or renew the lease. A screenshot is limited evidence.

## 14. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| Wi-Fi connected means IP is ready. | Link association and IP configuration are separate. |
| DHCP gives Internet access. | It supplies configuration that may enable communication; it is not an availability test. |
| DHCP and DNS are the same. | One configures; the other resolves names and supplies DNS information. |
| DHCP server must be the default gateway. | They are distinct roles, sometimes colocated. |
| A subnet's entire host range must belong to the DHCP pool. | Allocation policy may use only part of it. |
| A lease means a device owns an address forever. | Dynamic use is time-bounded and policy-dependent. |
| An offer is a confirmed assignment. | Initial confirmation follows the selected request and ACK. |
| All four DHCP messages are always broadcasts. | Delivery depends on state, flags, and relay behavior. |
| Every DHCP exchange follows DORA. | Renewal, rebinding, reboot and other cases differ. |
| DHCP renewal always changes the address. | A valid lease can be extended for the same address. |
| T1 and T2 always use the default fractions. | Server-supplied timers can differ; DHCPv6 is separate. |
| Missing gateway means no local traffic can work. | Connected or other applicable routes may still support traffic. |
| Missing DNS means no network communication is possible. | Numeric-IP and other resolution paths may remain usable. |
| A link-local IPv4 address proves server failure. | It is a clue, not a root-cause finding. |
| DHCP reservation is identical to manual static configuration. | A reservation is server policy; manual configuration is set on the host. |
| IPv6 uses the same DORA messages as IPv4. | Its normal exchange is Solicit/Advertise/Request/Reply. |
| DHCPv6 supplies the ordinary IPv6 default gateway. | RA default-router discovery is a separate mechanism. |
| Every SLAAC address embeds a MAC address. | Interface identifiers can be generated in other ways. |
| A read-only configuration display reveals every exchange. | It provides a snapshot, not a packet history or proven service reachability. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. Why can a device have link connectivity but no usable IP configuration?
2. Define client, server, pool and lease, and distinguish their roles.
3. How can a new DHCPv4 client seek configuration without an assigned ordinary IPv4 address?
4. Draw DORA with correct directions and explain the offer/ACK distinction.
5. What do the IPv4 address, subnet mask, router and DNS options enable?
6. For an eight-hour lease with default timers, when do T1 and T2 occur relative to its start?
7. Distinguish renewal, rebinding and expiration; can the same address be retained?
8. What is a DHCP relay, and why might a network use one?
9. Distinguish a reservation, dynamic lease and manual static configuration.
10. Explain SLAAC, RA and DHCPv6, including the source of IPv6 default-router information.
11. Does missing DNS necessarily prevent numeric-IP access? Why might HTTPS still fail when using a numeric IP?
12. What can you conclude from an IPv4 link-local address and missing ordinary default route, and what remains unknown?

### 15.2 Answer cues and scoring

Score each answer 0 (incorrect/missing), 1 (partially correct), or 2 (accurate explanation with appropriate limitation), for a maximum of 24. Suggested lesson target: at least 21/24 plus all mastery checkpoints. This is a lesson-level formative target, not the module's final acceptance contract.

1. Link-layer communication does not establish address/route/resolver configuration. 2. Requester, allocator, eligible address set, time-bounded dynamic permission. 3. Initial local broadcast using UDP and special IPv4 addresses; no ordinary assigned address required. 4. Discover/Offer/Request/ACK, client/server alternating; ACK confirms, offer proposes. 5. Local identity, prefix/connected route, next-hop route, resolver information; fields do not establish live service. 6. 4 and 7 hours. 7. Original-server extension, rebinding with suitable server, stop using expired assignment; renewal can preserve address. 8. Configured forwarding between client link and remote DHCP service. 9. Dynamic assignment, server-side predictable assignment policy, host-side manual configuration. 10. Autonomous formation, router/prefix information, server-provided IPv6 configuration; RA default-router discovery. 11. Numeric routes may remain; HTTPS identity or virtual-host handling can still fail. 12. Incomplete ordinary IPv4 configuration is plausible; client, server, relay, policy and other address-family status remain uncertain.

### 15.3 Mastery checklist

- [ ] Explain why link connectivity and network configuration differ.
- [ ] Draw and narrate the initial DHCPv4 exchange without notes.
- [ ] Interpret the roadmap's eight-hour lease and each configuration field.
- [ ] Independently calculate subnet membership and T1/T2/expiry.
- [ ] Explain relay, renewal, rebinding and lease expiration without treating them as identical exchanges.
- [ ] Distinguish dynamic allocation, reservation and manual static configuration.
- [ ] Draw IPv6 RA/SLAAC/DHCPv6 responsibilities and correctly identify the default-router source.
- [ ] Diagnose at least two supplied incomplete configuration scenarios with alternative explanations.
- [ ] Complete the guided paper exercise and label optional local inspection truthfully, without making network changes.
- [ ] Record L08 explanations, diagram, predictions, evidence labels, misconceptions, corrections and remaining gaps.

If you cannot explain a checkpoint, review its corresponding section and answer a new example before advancing. Revisit lessons 05–07 if prefix, address scope or next-hop reasoning is unclear. If local inspection is blocked, document the limitation and retain the paper evidence; actual later laboratory requirements remain distinct. Do not mark a hypothetical observation as an executed test.

## 16. Summary and next learning boundary

DHCPv4 supplies network configuration through a client/server protocol. The normal initial exchange is Discover → Offer → Request → ACK, while existing leases can be renewed or rebound using different message flows. A dynamic address may remain the same across renewals. Address, subnet, route and DNS settings solve separate problems, and a valid lease is not proof of Internet access.

IPv6 configuration differs: Router Advertisements supply router and prefix information, SLAAC can form addresses, and DHCPv6 can provide addresses or other settings. Default-router discovery belongs to the RA mechanism rather than the ordinary DHCPv6 address exchange. These distinctions matter when investigating incomplete provisioning in workstations, VMs and AI workloads.

**Next scheduled lesson:** `09-dns-resolution-and-hostnames.md`. You will study how applications and resolvers turn hostnames into address information, how delegation and caching work, and why a successful lookup does not establish application reachability. Detailed DHCP server deployment, lease manipulation, packet capture, RA configuration, address management systems and production administration remain deferred.
