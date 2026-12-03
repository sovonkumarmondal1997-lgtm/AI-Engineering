# Module 13 — Computer Networks and Internet Fundamentals: Practice Questions

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `practice-questions.md` |

**Assessment type:** Formative, closed-notes practice followed by correction and independent reassessment.

**Learning level:** Beginner to integrated foundational understanding. This question bank assesses networking foundations, not advanced network administration or professional certification.

**Study position:** After the guided laboratory, independent laboratory and final practical project; before `module-review-and-mastery-check.md`. Consult the project acceptance contract when assessing actual project evidence. This file does not alter the project rubric or award a final module grade.

**Question structure:** 26 roadmap questions (Q01–Q26, original order) followed by 34 supplementary questions (Q27–Q60, two for each theoretical lesson). The answer explanations are separated from the questions. All diagnostic outputs, addresses, packet timelines and numerical cases supplied here are synthetic (S). No command execution or network traffic is necessary to answer this question bank.

## 1. Learning objectives and readiness

After independently attempting and correcting this bank, you should be able to:

- Explain the roles of network interfaces, switches, access points, routers and the Internet without confusing link and application connectivity.
- Trace the TCP/IP layers and distinguish hop-local addressing from transport and application semantics.
- Classify IPv4 and IPv6 addresses, calculate ordinary subnet boundaries, and reason about route selection, NAT and DHCP.
- Explain DNS, TCP and UDP, ports, sockets, HTTP, HTTPS and TLS with accurate delivery and security limitations.
- Calculate useful payload rates, ideal transfer duration, simple delay intervals, packet loss, and simplified TCP sequence and window quantities.
- Select appropriate diagnostic tools and interpret output without inventing observations or root causes.
- Explain firewall, proxy and VPN boundaries and distinguish safe investigation from unauthorized configuration or probing.
- Correlate the local and public request paths, classify evidence truthfully and identify limitations that must remain unresolved.
- Apply the same concepts to the availability, security, performance and reliability of AI inference services without contacting a real AI API.

### 1.1 Before attempting

Complete the theoretical lessons and account for the laboratory and project work. If required live evidence is blocked, retain its pending status; you may still complete paper-based practice. Review `learning-notes.md` to locate gaps only before starting the closed-notes attempt. Then close the lesson files and answer key. Have paper or a private text editor and a basic calculator available. No administrator rights, internet access, additional tools, paid service or programming is required.

### 1.2 How to answer

For a concept question, state what it is, explain the mechanism, give a relevant example and state a limitation. For calculations, state assumptions, show the formula and substitution, retain units, round only the final result and check whether it is plausible. For diagrams, label endpoints, layer identifiers, arrow direction and any inferred component. For diagnosis, distinguish the observation from a hypothesis, identify the earliest demonstrated or failed boundary, suggest one safe next observation, and state what cannot be concluded. For comparisons, explain both sides rather than simply naming them.

A question may ask for a shorter answer than the full explanation in the answer key. Your initial closed-notes response should still make the reasoning clear. Equivalent accurate explanations are acceptable. Do not memorize the exact wording.

## 2. Closed-notes workflow and safety

1. Attempt Q01–Q26 without opening the answers. Record an answer, confidence and any assumptions for every question; use `not yet known` rather than inventing a result.
2. Attempt Q27–Q60 in lesson order. Draw diagrams and show your calculations on paper. For tool questions, select the command conceptually rather than executing it.
3. Only after the attempt, compare each answer with sections 6 and 7. Identify the mechanism you understood and the first error or missing limitation.
4. Classify each answer using the formative anchors in section 8. Correct the explanation in your own words. Reattempt the new-example prompt without consulting the key.
5. Record the missed question ID and lesson ID, your incorrect assumption, corrected explanation, evidence label and reassessment result in the existing learning journal.
6. If a gap involves authorization, certificate checking, listener exposure, privacy or evidence fabrication, stop any affected practical activity and revisit the safety contract before any new execution.
7. Proceed to the final module review only after addressing the practice gaps; keep mandatory live requirements and project acceptance gates separate.

### 2.1 Non-negotiable boundaries

This is a paper-only question bank. Do not run the illustrated commands against real systems, probe an address, scan ports, perform packet capture, start a service, renew a lease, change routes, disable firewalls or certificates, modify a VPN/proxy, use public resolvers or make external requests for these questions. The earlier laboratory and project files define the only admitted practical scope, subject to authorization. Illustrative domain names, documentation IP addresses and private addresses are not permission to connect. Never include real credentials, tokens, full internal topology, personal device identifiers or unredacted output in shared study notes.

Use evidence labels per statement: O = directly observed through an actual authorized method; I = inference with a stated basis; S = synthetic data or hypothetical example; U = unavailable, unperformed or not applicable with reason. Every case in this question bank is S. If your reasoning derives an implication from S, mark it as a synthetic-model inference, not a live observation. An actual closed-notes assessment result can be recorded as your learning observation, but does not turn the sample network data into O. Do not copy model answers as proof of independent understanding.

### 2.2 Suggested study sessions

The following is a flexible practice plan, not a new prerequisite or formal exam time limit.

| Session | Focus | Questions |
|---|---|---|
| A | Original formative baseline | Q01–Q26 |
| B | Networks, link layer, addressing and configuration | Q27–Q42 |
| C | Name resolution, transport, application and security | Q43–Q52 |
| D | Performance, policy, tooling and TCP feedback | Q53–Q60 |
| E | Answer comparison, correction and new-example recheck | All missed IDs |

## 3. Question bank A — Original roadmap questions (Q01–Q26)

Complete these first, without consulting the answer explanations. The lesson tags indicate where to return for remediation, not a hint about the correct response. The original question wording and numbering are retained.

### Q01 — Concept (L01)

How do LAN, WAN and Internet relate?

### Q02 — Diagnosis (L01 L02 L07 L09 L11 L13)

Wi-Fi is connected; why might a website fail?

### Q03 — Mechanism (L02 L03 L07)

Does a router forward using the remote server's MAC?

### Q04 — Classification (L04)

Label MAC, IP, TCP port and HTTP method by layer.

### Q05 — Calculation (L05)

Are `192.168.10.70/26` and `.100/26` in the same subnet?

### Q06 — Classification (L06)

Classify `127.0.0.1`, `172.20.1.1`, `192.0.2.5`, `::1`.

### Q07 — Mechanism (L07)

What happens if an off-link destination matches only the default route?

### Q08 — Comparison (L07 L15)

Is NAT a firewall?

### Q09 — Mechanism (L08)

List DHCPv4 DORA and two configuration options.

### Q10 — Comparison (L08)

Does DHCPv6 simply replace the IPv4 default gateway mechanism?

### Q11 — Mechanism (L09)

What is the difference between recursive and authoritative DNS?

### Q12 — Diagnosis (L09 L10 L11 L12 L13 L15)

Why might DNS work but HTTP fail?

### Q13 — Mechanism (L10)

Does TCP preserve individual write boundaries?

### Q14 — Comparison (L10)

Does UDP mean no reliability is possible?

### Q15 — Definition (L11)

What is a listening socket?

### Q16 — Mechanism (L11)

Why can two clients use one server port?

### Q17 — Diagnosis (L12)

What does 404 establish?

### Q18 — Safety (L13)

Why should a TLS identity error not be bypassed?

### Q19 — Calculation (L14)

Calculate ideal transfer time for 20 MB over 80 Mbit/s.

### Q20 — Diagnosis (L14 L16)

Does ping RTT equal API latency?

### Q21 — Comparison (L15)

Distinguish forward proxy, reverse proxy and VPN.

### Q22 — Tool selection (L16)

Choose tools for local config, DNS, TCP listeners and HTTP.

### Q23 — Diagram (L17)

Draw SYN, SYN-ACK and ACK.

### Q24 — Comparison (L17)

Distinguish receiver window and congestion window.

### Q25 — Diagnosis (L12)

Is a 200 response proof a business task is correct?

### Q26 — Evidence (L04 L16 LAB-G LAB-I PROJ-01)

Why must local and public traces use different evidence labels?

## 4. Question bank B — Supplementary lesson-specific questions (Q27–Q60)

Attempt the two questions per lesson without consulting the answer key. For every scenario, state the assumed network model and distinguish what the supplied information can establish from what it cannot establish. These are additional formative items, not replacements for the original roadmap questions.

### L01 — `01-networks-lan-wan-and-internet.md`

#### Q27 — Diagram

Draw a workstation, an Ethernet switch, a local file server, a gateway router, an ISP network and a remote inference service. Which request stays on the LAN and which requires routing? Explain why a packet-switched link can be shared.

#### Q28 — Scenario

A synthetic edge link can transmit 100 Mbit/s. Three applications offer 45, 35 and 40 Mbit/s for a sustained interval. Calculate the excess offered load and explain possible effects.

### L02 — `02-ethernet-wifi-network-interface-and-mac-address.md`

#### Q29 — Calculation

A synthetic Ethernet address is 02:00:00:00:00:0A. How many bits does it contain? Convert the final octet to decimal and binary. Interpret the two low-order bits of the first octet.

#### Q30 — Diagnosis

A synthetic interface is administratively up, Wi-Fi associated, but has no usable IP configuration. Describe the role of adapter, driver and interface, and give the next safe observation.

### L03 — `03-switches-routers-and-access-points.md`

#### Q31 — Mechanism

A learning switch starts with an empty table in one broadcast domain. A is on port 1, B on port 2, C on port 3. A sends a unicast frame to B, then B replies to A. Trace table learning and outgoing ports.

#### Q32 — Diagram

In a synthetic Ethernet LAN, A=192.168.4.10/24, gateway=192.168.4.1, remote B=192.168.5.20/24. The router has another interface on 192.168.5.0/24. Label the IP and MAC roles across both links without NAT. Where would a bridged AP fit?

### L04 — `04-tcp-ip-layer-model-and-data-encapsulation.md`

#### Q33 — Calculation

A synthetic IPv4/TCP payload of 1200 B has a 20 B TCP header, a 20 B IPv4 header, a 14 B Ethernet header and 4 B FCS. Exclude preamble, inter-frame gap, options and padding. Calculate the frame size and payload fraction.

#### Q34 — Diagram

Draw encapsulation and decapsulation for an HTTP request over TCP over IPv4 over Ethernet, showing application message, TCP segment, IP packet and link frame. Which layers does an ordinary forwarding router mainly inspect?

### L05 — `05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md`

#### Q35 — Calculation

For synthetic address 192.168.44.173/27, find the mask, network, directed broadcast, total addresses, ordinary usable range and count. Is 192.168.44.193 in the same prefix?

#### Q36 — Classification

Expand 2001:db8:12:34::a into eight hextets. Under an explicitly on-link /64 prefix, do 2001:db8:12:34::a and 2001:db8:12:35::b share the same prefix? Explain the prefix rule.

### L06 — `06-private-public-ip-addresses-loopback-and-localhost.md`

#### Q37 — Safety

Classify 10.8.1.2, 100.64.1.2, 169.254.2.3, 203.0.113.8, 0.0.0.0 and ::1. Explain why the term public cannot be defined simply as not RFC1918.

#### Q38 — Diagnosis

An authorized fixture listens only on 127.0.0.1:8765. A client in the same networking context tries a name that resolves to ::1 and reports connection failure. Is the server necessarily stopped? What is the safe next check?

### L07 — `07-default-gateway-routing-and-nat.md`

#### Q39 — Calculation

Given usable routes 10.0.0.0/8 via A, 10.20.0.0/16 via B, 10.20.4.0/24 via C, and default via D, choose the next hop for 10.20.4.9, 10.20.9.1, 10.99.0.2 and 203.0.113.9.

#### Q40 — Mechanism

A synthetic NAPT device maps TCP 192.168.7.20:51002 → 198.51.100.9:40002 toward 203.0.113.40:443. Show the outgoing and incoming endpoint pairs and explain what the translator needs for return delivery.

### L08 — `08-dhcp-and-network-configuration.md`

#### Q41 — Calculation

A hypothetical DHCPv4 lease begins at 09:00 and lasts 12 hours. Assume default T1=50% and T2=87.5%, no successful renewal, no server-supplied overrides. Calculate T1, T2 and expiry; distinguish renewing and rebinding.

#### Q42 — Comparison

A DHCPv4 pool is 192.168.9.100 through .149 inclusive, with five distinct unavailable addresses inside it. How many remain available if all others are free? Compare a reservation and a manually assigned static address.

### L09 — `09-dns-resolution-and-hostnames.md`

#### Q43 — Calculation

A synthetic recursive resolver cached api.example. A 192.0.2.25 with TTL 240 s at t=0. At t=75 s, what remaining TTL is expected under simple countdown? At t=250 s, can it normally reuse the unexpired entry? Compare A, AAAA and CNAME.

#### Q44 — Diagnosis

Classify four synthetic DNS outcomes: NXDOMAIN; NOERROR with no requested A record; SERVFAIL; no usable response before timeout. What does each establish?

### L10 — `10-tcp-udp-connections-and-reliability.md`

#### Q45 — Mechanism

TCP writes contain 'AB' and 'CD'. A receiver reads 'A' then 'BCD'. UDP sends datagrams 'AB' and 'CD', and the receiver gets only 'CD'. Compare message boundaries and delivery contracts.

#### Q46 — Scenario

An inference job submission reaches the server over TCP, but the client times out before receiving a response. Should the client assume the job was never created? Explain an appropriate reliability design.

### L11 — `11-ports-sockets-and-listening-services.md`

#### Q47 — Calculation

A server listens on 127.0.0.1:8765. Two TCP clients use source ports 54001 and 54002. Write server-side established four-tuples. Convert 8765 to hexadecimal; how many values fit in a 16-bit port field?

#### Q48 — Diagnosis

Read these synthetic socket rows: LISTEN 127.0.0.1:8765; ESTAB 127.0.0.1:8765 127.0.0.1:54001; LISTEN 0.0.0.0:9000. Identify each role and which entry is unacceptable for the controlled fixture.

### L12 — `12-http-requests-responses-and-status-codes.md`

#### Q49 — Mechanism

For synthetic URL https://api.example:8443/v1/jobs?limit=2#view, identify scheme, host, port, path, query and fragment. Write the ordinary origin-form HTTP/1.1 GET request target. Is the fragment sent as part of that target?

#### Q50 — Diagnosis

A synthetic client receives 200 with invalid JSON, 401 on another request, 429 on a third and 503 on a fourth. Interpret each. Distinguish a safe method from an idempotent one.

### L13 — `13-https-tls-certificates-and-encryption-in-transit.md`

#### Q51 — Mechanism

A certificate chain validates against an approved trust anchor, but the certificate identity matches other.example rather than intended api.example. Explain what fails, and list confidentiality, integrity and authentication separately.

#### Q52 — Diagram

A reverse proxy terminates client HTTPS and opens a separate verified TLS connection to a backend. Draw the two protected segments and identify who can access plaintext. Compare with pass-through.

### L14 — `14-latency-bandwidth-throughput-packet-loss-and-timeouts.md`

#### Q53 — Calculation

A synthetic transfer delivers 12 MB of useful payload in 3 s. A path's nominal bottleneck capacity is 100 Mbit/s. Calculate payload byte rate, bit rate, fraction of nominal capacity, and ideal transfer time. Assume decimal units.

#### Q54 — Calculation

A completed synthetic curl HTTPS operation reports name lookup 0.025 s, connect 0.075 s, appconnect 0.125 s, starttransfer 0.325 s, total 0.425 s, 2500 B. Assume a fresh single direct TCP+TLS connection, no redirects. Calculate successive intervals and total payload rate; what is not established?

### L15 — `15-firewalls-proxies-and-vpn-awareness.md`

#### Q55 — Policy

A synthetic stateful egress rule permits new TCP connections from an authorized client to a specified HTTPS service and their matching return traffic; other new inbound connections are denied. Classify an authorized outbound SYN, matching return SYN-ACK and unrelated inbound SYN.

#### Q56 — Calculation

A hypothetical VPN tunnel adds 80 bytes of encapsulation overhead to each 1200-byte inner packet. Calculate outer size and inner-byte fraction. A route table has 10.50.0.0/16 via VPN and default via normal gateway; classify 10.50.3.2 and 203.0.113.11.

### L16 — `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md`

#### Q57 — Tool interpretation

Synthetic output: ip addr shows 192.168.20.50/24; ip route shows default via 192.168.20.1; ping reports 'Operation not permitted' before sending; ss -ltn shows 127.0.0.1:8765. Identify four valid observations, then say what cannot be concluded. In a separate synthetic completed ping test, four requests were sent, three replies arrived within the wait limit, and reply RTTs were 2, 4 and 6 ms. Calculate the missing-reply percentage and mean observed RTT.

#### Q58 — Diagnosis

Four synthetic curl results without --fail: HTTP 404 exit 0; HTTP field 000 exit 7; HTTP field 000 exit 28; HTTP field 000 exit 60. Interpret each and choose one safe evidence-based next step.

### L17 — `17-tcp-handshake-flow-control-and-congestion-control-intuition.md`

#### Q59 — Calculation

A TCP client sends SYN seq=700, server responds SYN+ACK seq=3000. No data in handshake. Give both ACK numbers, then the cumulative ACK after receiving client bytes 701–1000 inclusive. If bytes 1001–1100 are missing but 1101–1200 arrive and are buffered, what is the cumulative ACK before and after filling the gap?

#### Q60 — Calculation

A sender has rwnd=24,000 B, cwnd=16,000 B, and 6,000 B outstanding. Find its simplified remaining new-data allowance. If congestion feedback reduces cwnd to 4,000 B before any ACK, what is the new allowance? Explain slow start and congestion avoidance.

## 5. Coverage and answer-recording worksheet

Use the map after the initial attempt to locate gaps. It does not prescribe a new study order. A question can reinforce more than one lesson. Every lesson has two dedicated supplementary items in addition to its baseline and cross-topic coverage.

| Lesson | File | Original question IDs | Supplementary IDs |
|---|---|---|---|

| L01 | `01-networks-lan-wan-and-internet.md` | Q01, Q02 | Q27, Q28 |

| L02 | `02-ethernet-wifi-network-interface-and-mac-address.md` | Q02, Q03 | Q29, Q30 |

| L03 | `03-switches-routers-and-access-points.md` | Q03 | Q31, Q32 |

| L04 | `04-tcp-ip-layer-model-and-data-encapsulation.md` | Q04, Q26 | Q33, Q34 |

| L05 | `05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md` | Q05 | Q35, Q36 |

| L06 | `06-private-public-ip-addresses-loopback-and-localhost.md` | Q06 | Q37, Q38 |

| L07 | `07-default-gateway-routing-and-nat.md` | Q02, Q03, Q07, Q08 | Q39, Q40 |

| L08 | `08-dhcp-and-network-configuration.md` | Q09, Q10 | Q41, Q42 |

| L09 | `09-dns-resolution-and-hostnames.md` | Q02, Q11, Q12 | Q43, Q44 |

| L10 | `10-tcp-udp-connections-and-reliability.md` | Q12, Q13, Q14 | Q45, Q46 |

| L11 | `11-ports-sockets-and-listening-services.md` | Q02, Q12, Q15, Q16 | Q47, Q48 |

| L12 | `12-http-requests-responses-and-status-codes.md` | Q12, Q17, Q25 | Q49, Q50 |

| L13 | `13-https-tls-certificates-and-encryption-in-transit.md` | Q02, Q12, Q18 | Q51, Q52 |

| L14 | `14-latency-bandwidth-throughput-packet-loss-and-timeouts.md` | Q19, Q20 | Q53, Q54 |

| L15 | `15-firewalls-proxies-and-vpn-awareness.md` | Q08, Q12, Q21 | Q55, Q56 |

| L16 | `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md` | Q20, Q22, Q26 | Q57, Q58 |

| L17 | `17-tcp-handshake-flow-control-and-congestion-control-intuition.md` | Q23, Q24 | Q59, Q60 |


Copy this small worksheet into your private learning notes for each missed or uncertain question. Do not create mandatory extra curriculum files.

```text
Question ID:
Lesson/activity ID(s):
Attempt date / attempt number:
My closed-notes answer:
Confidence before checking: low / medium / high
Assumptions / calculation steps / diagram:
Evidence classification (S for supplied scenario; I only with stated basis):
What I missed or could not explain:
Corrected mechanism in my own words:
New-example recheck and result:
Remaining gap / next lesson to revisit:
```

---

**STOP — ANSWER KEY BEGINS BELOW.** Complete the closed-notes attempt before reading further. Use the explanations for correction, not as answers to copy into the assessment record.

## 6. Answer explanations A — Original roadmap questions

For each item, the core explanation expands the roadmap cue. The example shows how the concept applies, the limitation prevents an overclaim, and the new-example prompt provides an independent retest after correction.

### A01 — Q01 (L01)

**Core explanation:** LANs connect nearby devices within a local administrative environment; WANs connect geographically separated networks; the Internet interconnects independently operated networks. The Web is an application system that uses Internet protocols, not another name for the Internet.

**Worked example or reasoning:** A laptop on a campus LAN reaches a remote inference service through routers and provider networks. Email and DNS can also use the Internet without being Web pages.

**Limitation / common mistake:** Distance alone does not uniquely classify every network, and a working LAN does not establish external access.

**New-example recheck:** Draw two offices connected by a provider network; identify the Web client and server separately.

### A02 — Q02 (L01 L02 L07 L09 L11 L13)

**Core explanation:** Wi-Fi association is evidence about local wireless access. A browser still needs usable IP configuration, a route, name resolution if needed, permitted traffic, a reachable service, valid TLS for HTTPS, and an appropriate HTTP response.

**Worked example or reasoning:** A connected laptop may have no usable default route. Inspect the authorized local configuration and route table; if a route is present, that does not itself prove successful delivery.

**Limitation / common mistake:** Do not infer the failure is DNS, the access point, or the remote server without evidence. A proxy can change the path.

**New-example recheck:** Given association and DNS success but a certificate failure, name the last demonstrated boundary.

### A03 — Q03 (L02 L03 L07)

**Core explanation:** The router uses destination IP and routing information to choose the next hop. On an Ethernet link, the frame is addressed to the next-hop interface, using ARP for IPv4 or Neighbor Discovery for IPv6 as applicable.

**Worked example or reasoning:** An off-link request retains the intended destination IP in an ordinary non-translating path, while the first Ethernet frame targets the gateway MAC. Each subsequent Ethernet hop uses its own local link addresses.

```text
Host A -- Ethernet frame to R1 --> [R1 | router | R2] -- frame to Host B --> Host B
         IP destination = B                           IP destination = B
         link destination = R1                        link destination = B
```

**Limitation / common mistake:** Not every link uses Ethernet MAC addresses; NAT can change IP addresses or ports. The origin does not need a distant server's MAC.

**New-example recheck:** Draw two Ethernet networks separated by a router; label both frames.

### A04 — Q04 (L04)

**Core explanation:** MAC belongs to the link layer; IP address to the Internet layer; TCP port to transport; HTTP method to application. Each identifies or describes a different part of communication.

**Worked example or reasoning:** An HTTP GET is represented as application data carried by TCP; IP identifies the destination and Ethernet provides local delivery. At a router the link frame is replaced for the next hop.

**Limitation / common mistake:** This is the four-layer teaching model. Real protocols and encapsulation need not fit a simple one-to-one nesting; HTTPS and QUIC have additional mechanisms.

**New-example recheck:** Label UDP port, IPv6 address, Ethernet destination and HTTP status by layer.

### A05 — Q05 (L05)

**Core explanation:** Both addresses are in 192.168.10.64/26. The mask is 255.255.255.192; 32−26=6 host bits; the block size is 2^6=64. The last-octet blocks are 0–63, 64–127, 128–191 and 192–255. Both 70 and 100 lie in 64–127.

**Worked example or reasoning:** Network=.64, directed broadcast=.127, ordinary host interval=.65–.126. There are 64 total addresses and 62 conventional usable host addresses in this example.

**Limitation / common mistake:** Same prefix is not proof of reachability: actual link scope, routes and policy still matter. Do not apply the two-address subtraction to /31 or /32 blindly.

**New-example recheck:** Repeat for .130/26 and .190/26; state the prefix and ordinary host interval.

### A06 — Q06 (L06)

**Core explanation:** 127.0.0.1 is IPv4 loopback; 172.20.1.1 is within the RFC-defined private IPv4 block 172.16.0.0/12; 192.0.2.5 is an IPv4 documentation address; ::1 is IPv6 loopback.

**Worked example or reasoning:** A listener bound to 127.0.0.1 is a local IPv4 endpoint. A documentation address is used for a diagram, not for a live test.

**Limitation / common mistake:** Private does not mean loopback or inherently secure. A special-purpose address is not necessarily public simply because it is outside the three private blocks.

**New-example recheck:** Classify 10.2.3.4, 198.51.100.7, 169.254.4.2 and 2001:db8::1.

### A07 — Q07 (L07)

**Core explanation:** A default route matches all destinations in its address family but loses to a more-specific matching usable route in the simple routing model. If it is selected for an off-link destination, the system sends toward the configured next hop using the appropriate outgoing interface.

**Worked example or reasoning:** For a synthetic LAN 192.168.1.0/24 and default via 192.168.1.1, destination 203.0.113.10 uses that next hop if no more-specific route applies. Resolve the gateway link address, not the remote host's.

**Limitation / common mistake:** A default route alone does not prove that the next hop works. Policy routing and unusable or missing routes may alter the result.

**New-example recheck:** Given 10.0.0.0/8 and default routes, choose the route for 10.7.2.5 and a documentation destination.

### A08 — Q08 (L07 L15)

**Core explanation:** NAT translates network-layer addresses and, in NAPT, transport identifiers. A firewall applies traffic policy, possibly using connection state. They are separate functions even when one appliance performs both.

**Worked example or reasoning:** A synthetic translator maps private source 192.168.1.10:51000 to 198.51.100.5:40001; a separate policy decides whether the flow is allowed.

**Limitation / common mistake:** NAT does not itself guarantee access control, identity, encryption or permitted inbound reachability. Routing does not require NAT.

**New-example recheck:** Explain why a routed private cloud workload may need filtering even with no NAT.

### A09 — Q09 (L08)

**Core explanation:** DHCPv4 initial dynamic allocation is commonly summarized as Discover, Offer, Request, Acknowledge. A client seeks configuration, receives an offer, requests the chosen allocation, and receives confirmation. Options may include subnet mask, router and DNS servers.

**Worked example or reasoning:** A leased IPv4 address with /24 mask and gateway/DNS settings allows a client to begin forming relevant routing and resolution decisions.

**Limitation / common mistake:** DORA describes a common initial exchange, not every renewal. A received lease does not prove external service availability.

**New-example recheck:** Draw DORA, then distinguish renewal from initial discovery.

### A10 — Q10 (L08)

**Core explanation:** IPv6 default-router discovery normally uses Router Advertisements from Neighbor Discovery. DHCPv6 may provide addresses and other configuration; SLAAC may form addresses using advertised prefixes. DNS settings can also be learned through advertised DNS options or DHCPv6.

**Worked example or reasoning:** A host may possess an IPv6 address but have no usable default router because the relevant router advertisement or route is absent.

**Limitation / common mistake:** Do not map every IPv4 DHCP option directly onto DHCPv6. Other configured routes may exist; address presence alone does not prove a usable path.

**New-example recheck:** Explain a host with SLAAC address, DNS information and no usable default route.

### A11 — Q11 (L09)

**Core explanation:** A recursive resolver obtains an answer on the client's behalf, possibly using a cached result or queries to other servers. An authoritative server serves information for zones it is responsible for, including records or referrals where appropriate.

**Worked example or reasoning:** With a cold cache, a resolver can follow root and TLD referrals toward an authoritative server, then return an answer. A later request can use a valid cache entry.

**Limitation / common mistake:** One server can implement multiple roles. A cache hit need not contact authoritative infrastructure for every query.

**New-example recheck:** Draw a cold lookup and a warm lookup; label who follows referrals.

### A12 — Q12 (L09 L10 L11 L12 L13 L15)

**Core explanation:** DNS resolution supplies name-related records, not proof that an endpoint is reachable or working. Routing, network policy, transport connection, TLS and application behavior remain separate.

**Worked example or reasoning:** A valid A record followed by curl exit 7 indicates that a connection could not be established for that operation, not that the DNS answer alone proves the server process is down.

**Limitation / common mistake:** A direct DNS query may not match the application's resolver context; an approved proxy can resolve the target itself.

**New-example recheck:** Explain why a DNS answer and a later HTTP 503 can both be correct.

### A13 — Q13 (L10)

**Core explanation:** TCP offers an ordered byte stream, not application-message boundaries. The sender's write calls can be split or combined during transmission and reading. The application must define framing.

**Worked example or reasoning:** Writing AB and then CD might be read as A and BCD, or ABCD together. A delimiter or length prefix can delimit application messages.

**Limitation / common mistake:** A successful read is not necessarily a whole logical message; ordering and reliability do not imply business transaction completion.

**New-example recheck:** Describe a safe parsing approach for two length-prefixed synthetic messages without writing code.

### A14 — Q14 (L10)

**Core explanation:** UDP carries datagrams and does not intrinsically ensure ordered, duplicate-free or reliable delivery. Applications and protocols above UDP can implement recovery, ordering and congestion control when appropriate.

**Worked example or reasoning:** QUIC uses UDP while providing reliable ordered streams; a real-time application may instead prefer freshness to retransmitting stale updates.

**Limitation / common mistake:** UDP is not automatically faster, and adding reliability has costs. QUIC stream ordering is not a global ordering across all streams.

**New-example recheck:** Compare an inference-response stream with time-sensitive telemetry where a newer sample supersedes an old one.

### A15 — Q15 (L11)

**Core explanation:** A TCP listening socket is an OS-managed local communication endpoint waiting for incoming connection attempts. An accepted connection has its own endpoint pair and connection state, separate from the listener.

**Worked example or reasoning:** A service bound to 127.0.0.1:8765 can listen while a client connects from 127.0.0.1:53001. The accepted socket can exchange bytes; the listener can continue accepting connections.

**Limitation / common mistake:** A LISTEN entry does not establish correct application logic, identity, or availability from other network contexts.

**New-example recheck:** Draw a listener and two accepted sockets; include the local and peer endpoints.

### A16 — Q16 (L11)

**Core explanation:** Within a TCP networking context, established connections are distinguished by the local IP, local port, remote IP and remote port. With transport protocol included this is often called a five-tuple.

**Worked example or reasoning:** Clients at 127.0.0.1:53001 and :53002 connect to 127.0.0.1:8765. Both share the server endpoint but their client endpoints differ.

**Limitation / common mistake:** Port number alone is not a connection identifier; different network namespaces, families and binding rules can also matter.

**New-example recheck:** Give two valid distinct tuples for clients of the same synthetic server port.

### A17 — Q17 (L12)

**Core explanation:** HTTP 404 means an HTTP component returned a response indicating it could not find the requested representation of the target resource or was unwilling to disclose that one exists.

**Worked example or reasoning:** A controlled local static-file service returns 200 for an existing file and 404 for a missing path. Both responses can arrive with curl exit 0 when HTTP status alone is not treated as a transfer error.

**Limitation / common mistake:** A 404 does not prove the origin server handled the request; intermediaries can respond. It is not evidence that no TCP connection existed.

**New-example recheck:** Compare HTTP 404 with curl exit 7 and no HTTP response in the admitted local fixture.

### A18 — Q18 (L13)

**Core explanation:** TLS identity verification checks that the peer's presented identity matches the intended service, in addition to trust and applicable certificate checks. A mismatch means the expected secure identity has not been established.

**Worked example or reasoning:** If the intended name is api.example and a trusted certificate is only valid for other.example, stop the operation and record the mismatch. Investigate through the authorized owner.

**Limitation / common mistake:** Do not bypass certificate checks, alter trust stores, send credentials, or assume that a mismatch proves an attack; configuration errors are possible.

**New-example recheck:** Explain why encryption to the wrong peer does not satisfy the original trust requirement.

### A19 — Q19 (L14)

**Core explanation:** Using decimal units, 20 MB = 20,000,000 bytes = 160,000,000 bits = 160 Mbit. At an ideal constant 80 Mbit/s, duration = 160/80 = 2 s.

**Worked example or reasoning:** The result is a theoretical serialization/transfer lower bound for the stated simplified bottleneck, not a measured API operation.

**Limitation / common mistake:** Protocol overhead, setup, propagation, loss, rate changes, processing and queueing can add time. MiB is different from MB.

**New-example recheck:** Calculate ideal transfer time for 45 MB at 120 Mbit/s.

### A20 — Q20 (L14 L16)

**Core explanation:** Ping measures the elapsed time for ICMP echo request/reply samples. An API operation may also involve name lookup, transport setup, TLS, server queueing, application processing and response transfer.

**Worked example or reasoning:** An ICMP RTT of 8 ms and API total time of 600 ms are compatible. The difference does not automatically equal model execution time.

**Limitation / common mistake:** ICMP and application packets can encounter different policies, peers or routes; a blocked ping does not establish API unavailability.

**New-example recheck:** List three non-ICMP contributions to an HTTPS inference request's total duration.

### A21 — Q21 (L15)

**Core explanation:** A forward proxy acts for clients when communicating outward; a reverse proxy represents services to clients and may route requests to backends; a VPN creates a logical tunnel between endpoints, often with confidentiality and integrity protection.

**Worked example or reasoning:** A company client uses an approved egress proxy; the public service has a reverse proxy; a remote employee accesses a private network through a VPN. These may coexist.

**Limitation / common mistake:** A VPN does not grant universal access or guarantee end-to-end application encryption; a proxy need not terminate TLS; NAT and firewalling are separate roles.

**New-example recheck:** Draw all three with labels for tunnel/proxy endpoints and where TLS terminates if specified.

### A22 — Q22 (L16)

**Core explanation:** Use ipconfig on Windows or ip addr show on Linux for local addressing; nslookup or dig for a direct DNS query; ss -ltn on Linux or netstat -ano on Windows for socket inspection; curl (curl.exe in Windows PowerShell where needed) for an HTTP transfer. Select only installed platform-appropriate tools.

**Worked example or reasoning:** The question 'is my own server listening on the expected address and port?' calls for a local listener inspection, not ping or a public query.

**Limitation / common mistake:** Every tool has a narrower scope than the entire request path. A missing command or permission error is a tool/environment limitation, not proof of network failure.

**New-example recheck:** Choose a read-only tool and one conclusion it cannot establish for each of the four evidence types.

### A23 — Q23 (L17)

**Core explanation:** For illustrative initial sequence numbers x=100 and y=500: client sends SYN seq=100; server sends SYN+ACK seq=500 ack=101; client sends ACK seq=101 ack=501. SYN consumes one sequence number; a pure ACK does not.

**Worked example or reasoning:** The connection can then carry bytes beginning at 101 in the client-to-server direction and 501 in the reverse direction, under the stated no-data-handshake model.

```text
Client                                        Server
  | ---- SYN, seq=100 ----------------------> |
  | <--- SYN+ACK, seq=500, ack=101 ----------- |
  | ---- ACK, seq=101, ack=501 -------------> |
  |          established byte streams         |
```

**Limitation / common mistake:** A successful curl connect timing is not a capture of these packet contents. Actual initial values are not fixed, and TCP may use additional mechanisms.

**New-example recheck:** Draw the exchange with x=900 and y=2300; calculate both acknowledgment values.

### A24 — Q24 (L17)

**Core explanation:** The receiver-advertised window (rwnd) communicates receiver-side acceptance space; the congestion window (cwnd) is sender-maintained state limiting outstanding data based on network congestion feedback. In a simplified steady model, the smaller window constrains outstanding bytes.

**Worked example or reasoning:** If rwnd=12,000 B and cwnd=8,000 B, the idealized outstanding bound is 8,000 B. With 3,000 B outstanding, at most 5,000 B additional new data fits the bound.

**Limitation / common mistake:** This arithmetic omits other sender constraints and actual recovery behavior. Neither window is a measured bandwidth value.

**New-example recheck:** Repeat for rwnd=6,000 B, cwnd=10,000 B, and 2,000 B outstanding.

### A25 — Q25 (L12)

**Core explanation:** HTTP 200 is a success response under HTTP semantics for that request. It is not proof that the requested business objective or AI-generated content is correct.

**Worked example or reasoning:** A synthetic inference endpoint returns a valid JSON response with a mistaken classification. The client received HTTP success, but the prediction must still be validated against the application's contract and ground truth where available.

**Limitation / common mistake:** A proxy may supply the response; a status alone does not establish correct payload, authorization or durable task completion.

**New-example recheck:** Explain the difference between transport success, HTTP success, schema success and task correctness.

### A26 — Q26 (L04 L16 LAB-G LAB-I PROJ-01)

**Core explanation:** Evidence labels describe how a claim is supported, not merely where a trace occurs. O is directly observed; I is inferred from evidence or a model; S is supplied synthetic data; U is unavailable or unperformed. Local and public observations can both be O when actually made; unobserved intermediate hops remain I or U.

**Worked example or reasoning:** An own-socket LISTEN line and a received public status may each be O; a drawn gateway NAT event not captured is I only if justified, otherwise a hypothetical S model or U fact.

**Limitation / common mistake:** Do not classify a complete diagram as observed just because a request succeeded. Reused O evidence retains its original ID and environment; S never becomes O.

**New-example recheck:** Classify a genuine client status, a predicted router hop, a provided sample TLS error and an unperformed DNS query.

## 7. Answer explanations B — Supplementary questions

Compare your own calculation, diagram or diagnosis with the stated assumptions. The examples do not prove real topology or practical execution. Use the new-example prompts only after correcting the original attempt.

### A27 — Q27 (L01)

**Core explanation:** A LAN is the local network; a router forwards IP traffic between networks. Draw workstation → switch → local file server for same-link delivery, and workstation → switch → gateway → ISP → remote service for an off-link request. Packets from several flows share the outgoing link, often waiting in a queue.

**Worked example or reasoning:** If a link is busy, another flow can experience delay even when no device has failed. Packet switching does not allocate a permanent dedicated circuit for each flow.

```text
Workstation --- Switch --- Local file server
                   |
                Gateway --- ISP network --- Remote inference service
```

**Limitation / common mistake:** The drawing assumes both local hosts share an on-link prefix, and no proxy redirects the request. It is a logical model, not a measured path.

**New-example recheck:** Redraw with a second LAN connected by a router and explain the intermediate network's role.

### A28 — Q28 (L01)

**Core explanation:** Offered load=45+35+40=120 Mbit/s. Under the simplified single-link model, excess=120−100=20 Mbit/s. Packet traffic shares a finite forwarding resource; queues may build, senders may adapt and packets may be dropped when buffers or policy limits are reached.

**Worked example or reasoning:** At the stated excess for 0.5 s, the idealized extra queued data would be 10 Mbit=1.25 MB if nothing adapts or is dropped.

**Limitation / common mistake:** Offered load is not achieved throughput; exact queue behavior needs buffer, scheduling and transport information. Do not treat the numbers as measured.

**New-example recheck:** Repeat with 60, 25 and 30 Mbit/s on a 100 Mbit/s link.

### A29 — Q29 (L02)

**Core explanation:** Six octets × 8 = 48 bits. Hex 0A=10 decimal=00001010 binary. First octet 02=00000010: least significant bit (individual/group)=0, next bit (universal/local)=1, so it is an individual, locally administered address in this model.

**Worked example or reasoning:** The local bit is consistent with locally assigned addresses, including virtual or randomized addresses. It does not identify a hardware vendor here.

**Limitation / common mistake:** A MAC can be changed or randomized and is not proof of device identity. Do not use a real device address in shared evidence.

**New-example recheck:** Interpret synthetic 06:00:00:00:00:1F and convert the last octet.

### A30 — Q30 (L02)

**Core explanation:** The adapter is the physical or virtual networking component, the driver connects device behavior to the OS, and the interface is the OS-visible endpoint for communication. Administrative and association states do not supply an IP address or route by themselves.

**Worked example or reasoning:** Inspect the already available configuration using approved read-only settings or the matching local command. Examine address, prefix, and whether DHCP is expected, without forcing a renewal.

**Limitation / common mistake:** No address does not identify the failed DHCP stage; do not change settings, reconnect or disable controls merely to prove a hypothesis.

**New-example recheck:** Explain a case where a virtual interface exists but is not connected to the intended network.

### A31 — Q31 (L03)

**Core explanation:** First frame: learn A→1 from the source, then flood unknown destination B on eligible ports 2 and 3 (not 1). Reply: learn B→2 from the source, and forward known destination A only to port 1. Table now has A→1 and B→2.

**Worked example or reasoning:** A subsequent A-to-B frame uses port 2 if entries remain valid. This improves delivery efficiency compared with repeated flooding.

**Limitation / common mistake:** Assumes no additional VLAN, port isolation, link failure or other policy. Learning is not authentication; it does not establish device ownership.

**New-example recheck:** Start empty with C sending to A, then A replying; predict learned entries and ports.

### A32 — Q32 (L03)

**Core explanation:** Draw A → switch/AP bridge → router interface R1 — router interface R2 → switch → B. First frame has source MAC A and destination MAC R1; second frame has source MAC R2 and destination MAC B. Both IP packets retain source A IP and destination B IP under the no-NAT assumption; the router decrements TTL.

**Worked example or reasoning:** An AP commonly bridges associated wireless clients into a LAN; it does not automatically become the IP routing decision maker. A home gateway may combine these functions physically.

```text
Ethernet LAN 1                    Ethernet LAN 2
A -- [switch/AP bridge] -- R1 | R2 -- [switch] -- B
Frame: A MAC -> R1 MAC            Frame: R2 MAC -> B MAC
IP: A IP -> B IP                  IP: A IP -> B IP
```

**Limitation / common mistake:** This model ignores the detailed 802.11 address fields, ARP exchanges, VLANs and packet transformations. No remote MAC lookup is required on A's original link.

**New-example recheck:** Use three labeled LANs and two routers; describe link addresses at each Ethernet hop.

### A33 — Q33 (L04)

**Core explanation:** TCP segment=1220 B; IP packet=1240 B; Ethernet frame=1240+14+4=1258 B. Payload fraction=1200/1258×100≈95.39%; overhead=58 B, or approximately 4.61% of the counted frame.

**Worked example or reasoning:** If useful payload increases while fixed overhead stays unchanged, the fraction usually rises. This matters for repeated small messages.

**Limitation / common mistake:** The simplified count excludes physical-layer overhead, VLAN tags, retransmission, TLS and other headers; it is not a measured wire rate.

**New-example recheck:** Repeat for a 600 B payload under the same assumptions.

### A34 — Q34 (L04)

**Core explanation:** Sender model: application bytes → TCP header + bytes → IP header + segment → Ethernet header + packet + FCS. Router removes the incoming link frame, processes IP forwarding information, constructs a new outgoing link frame. Receiver processes the corresponding layers upward.

**Worked example or reasoning:** Transport ports select endpoints; IP guides routing; Ethernet addresses provide hop-local delivery; HTTP method expresses application intent.

```text
Application        HTTP message bytes
                         |
Transport          [TCP header | bytes]
                         |
Internet           [IPv4 header | TCP segment]
                         |
Link               [Ethernet header | IP packet | FCS]
                         |
                   outgoing local link
```

**Limitation / common mistake:** One request can span many segments or packets; security devices or proxies may inspect more layers, and TLS changes visibility.

**New-example recheck:** Draw a UDP datagram carrying a DNS query under the same simple IPv4/Ethernet assumptions.

### A35 — Q35 (L05)

**Core explanation:** Host bits=5; block size=32; mask=255.255.255.224. Last-octet block 160–191 contains 173. Network=.160, directed broadcast=.191, usable .161–.190, total 32, conventional usable 30. .193 is in .192/27, not the same prefix.

**Worked example or reasoning:** Binary check: 173=10101101; 224=11100000; bitwise AND=10100000=160. Mask preserves prefix bits.

**Limitation / common mistake:** This is an ordinary IPv4 subnet model, not a /31 point-to-point or /32 host route; actual assignment and reachability depend on configuration.

**New-example recheck:** Repeat with 192.168.44.206/28 and compare .213.

### A36 — Q36 (L05)

**Core explanation:** Expansion=2001:0db8:0012:0034:0000:0000:0000:000a. A /64 matches the first four 16-bit hextets. Fourth hextets 0034 and 0035 differ; addresses do not share the same /64.

**Worked example or reasoning:** There are 64 remaining address bits in this /64; do not import the IPv4 broadcast-address rule. IPv6 uses multicast rather than IPv4-style broadcast.

**Limitation / common mistake:** A matching IPv6 prefix does not by itself prove on-link status; the question explicitly assumes it. Documentation addresses are for examples only.

**New-example recheck:** Compare 2001:db8:aa:bb::1 and 2001:db8:aa:bb::fe under /64, and expand one.

### A37 — Q37 (L06)

**Core explanation:** 10.8.1.2 is private-use IPv4; 100.64.1.2 is shared address space; 169.254.2.3 is IPv4 link-local; 203.0.113.8 is documentation; 0.0.0.0 is an unspecified/special IPv4 address, often a wildcard in bind context; ::1 is IPv6 loopback.

**Worked example or reasoning:** Private, link-local, documentation and shared address ranges have different intended scopes. The unspecified/wildcard bind address is not a normal remote service target.

**Limitation / common mistake:** Do not infer global reachability solely from classification, and do not transmit to documentation targets. Binding 0.0.0.0 is not safe for this lab.

**New-example recheck:** Classify 192.168.5.4, 172.31.2.1, 198.51.100.1 and 127.0.0.8.

### A38 — Q38 (L06)

**Core explanation:** No. IPv4 and IPv6 loopback are different address families. A service bound only to IPv4 loopback need not accept a connection to IPv6 loopback. Verify the own listener's exact address, port and context; compare using the admitted literal IPv4 address when permitted by the lab.

**Worked example or reasoning:** A VM or container has its own loopback context unless networking is explicitly shared. A host's localhost need not address a guest's service.

**Limitation / common mistake:** Do not rebind to all interfaces, publish a port or alter DNS to make the exercise pass. The error alone does not establish the root cause.

**New-example recheck:** Explain an analogous case with a client running inside a different network namespace.

### A39 — Q39 (L07)

**Core explanation:** Choose C (/24), B (/16), A (/8), D (/0) respectively. First identify all matching routes, then choose the most specific prefix under the simplified single-table assumption.

**Worked example or reasoning:** For 10.20.4.9, /8, /16, /24 and /0 match; /24 has the greatest number of matching fixed bits. It is not selected merely because C is physically closer.

**Limitation / common mistake:** Policy routing, metrics among equivalent routes, route usability and next-hop resolution are not represented; a selected route does not establish delivery.

**New-example recheck:** Choose for 10.20.4.200, 10.21.0.1 and 198.51.100.8 using the same routes.

### A40 — Q40 (L07)

**Core explanation:** Before translation: source 192.168.7.20:51002, destination 203.0.113.40:443. Outside: source 198.51.100.9:40002, destination unchanged. Reply outside: source 203.0.113.40:443, destination 198.51.100.9:40002. Matching translation state maps destination back to 192.168.7.20:51002.

**Worked example or reasoning:** The device maintains enough mapping context (including protocol and other implementation-specific keys) to associate return traffic with the inside endpoint. Routing and filtering still apply.

**Limitation / common mistake:** The mapping is fictional and not universal NAT behavior; no claim about public addresses, actual NAT presence or inbound permission follows.

**New-example recheck:** Repeat with inside port 52001 and translated port 41003; label the four stages.

### A41 — Q41 (L08)

**Core explanation:** T1=6 h after start=15:00; T2=10.5 h after start=19:30; expiry=21:00. Renewal normally attempts to extend the lease with its original server; rebinding seeks an available server if renewal has not succeeded. At expiry the address may no longer be used under that lease.

**Worked example or reasoning:** A renewal success can establish a new lease and timeline. Address conflict or policy may affect allocation.

**Limitation / common mistake:** These are default illustrative timer values; servers can provide different times and real clients can have implementation-specific behavior. Do not release or renew a real lease for this paper question.

**New-example recheck:** Repeat with a lease at 08:00 lasting 16 hours under the same assumptions.

### A42 — Q42 (L08)

**Core explanation:** Pool size=149−100+1=50; subtract five unavailable=45. A DHCP reservation is server-side allocation policy that associates a client identity with an intended address; manual static configuration is applied directly on the host.

**Worked example or reasoning:** A lease-based reservation can still rely on DHCP delivery. Manually choosing an address overlapping an active pool can create conflicts.

**Limitation / common mistake:** No actual server configuration or assignment is implied. Lease state, exclusions, reservations and conflict detection can reduce real availability.

**New-example recheck:** Repeat for .40–.79 with six unavailable addresses.

### A43 — Q43 (L09)

**Core explanation:** Remaining TTL=240−75=165 s. At 250 s the entry is past its original TTL; ordinary fresh-cache reuse is no longer valid. A maps a name to IPv4; AAAA to IPv6; CNAME provides an alias to another name whose relevant address record may need resolution.

**Worked example or reasoning:** The resolver may obtain new records after expiry; alias records and address records can have separate lifetimes.

**Limitation / common mistake:** Some resolvers have special stale-answer behavior or refresh early; do not infer current live values or guarantee global change propagation. The example name and IP are synthetic.

**New-example recheck:** Repeat with TTL 360 s at t=140 and t=400.

### A44 — Q44 (L09)

**Core explanation:** NXDOMAIN is a DNS response reporting nonexistence of the queried name under the responding resolution context. NOERROR with no requested data can indicate a name exists without that requested record type (assuming a completed negative response, not a referral). SERVFAIL indicates a server could not complete processing. Timeout is absence of usable response within the waiting bound.

**Worked example or reasoning:** A direct DNS diagnostic can help differentiate a reported negative answer from a missing response. Record the queried name, type, resolver context and result separately.

**Limitation / common mistake:** These outcomes do not prove the same result in every resolver/application context, and none alone proves HTTP service status. Do not switch resolvers or retry outside authorization.

**New-example recheck:** Given a valid AAAA response and no A data, describe what is known and what remains unknown.

### A45 — Q45 (L10)

**Core explanation:** TCP's application-visible ordered byte stream remains ABCD; write boundaries are not preserved. UDP preserves datagram boundaries for delivered datagrams, but 'AB' can be lost and 'CD' can arrive without it. UDP does not supply reliable recovery by itself.

**Worked example or reasoning:** Use framing for TCP application messages and explicit application-level semantics if using datagrams for job updates. QUIC provides streams above UDP.

**Limitation / common mistake:** These are hypothetical observations. A UDP receive buffer can truncate datagrams depending on API; TCP can fail before delivering all bytes. Neither contract establishes business processing.

**New-example recheck:** Explain TCP reads 'XY', 'Z' for writes 'X' and 'YZ' and why that does not violate TCP.

### A46 — Q46 (L10)

**Core explanation:** No. Transport delivery, application receipt and business-side effects differ. The server may have committed the job before the response was lost. Application-level idempotency or a durable job identifier can make duplicate handling and status checks explicit if the service implements that contract.

**Worked example or reasoning:** A client uses an existing documented idempotency key and queries the job state through an authorized API operation rather than assuming failure means no effect.

**Limitation / common mistake:** Do not automatically retry POST or promise exactly-once behavior from TCP. No paid or external API calls are part of this question.

**New-example recheck:** Explain the same uncertainty for a completed payment-like synthetic write without contacting any service.

### A47 — Q47 (L11)

**Core explanation:** Tuples (local IP, local port, peer IP, peer port) are (127.0.0.1,8765,127.0.0.1,54001) and (...,54002) with identical first three fields. 8765=0x223D; 16 bits give 2^16=65,536 values (0–65535).

**Worked example or reasoning:** The listener has a local endpoint and waiting state; the accepted sockets have distinct peers. The port field includes 0, which is special and not an ordinary assigned service port.

**Limitation / common mistake:** Actual ephemeral ranges depend on OS policy and availability; field capacity is not the number of usable simultaneous connections.

**New-example recheck:** Convert 8443 to hex and form tuples for two distinct client ports.

### A48 — Q48 (L11)

**Core explanation:** First row is a loopback-only TCP listener; second is an established local connection with the peer port 54001; third is an IPv4 wildcard listener. The wildcard row would violate the lab's required bind if it belonged to your fixture.

**Worked example or reasoning:** A wildcard generally accepts connections to appropriate local IPv4 addresses subject to OS and policy, unlike the specified loopback bind. Verify ownership before attributing any row to your process.

**Limitation / common mistake:** Do not kill an unrelated process, infer external reachability from a wildcard alone, or treat a socket-table snapshot as proof of service health.

**New-example recheck:** Explain what an IPv6-only listener on [::1]:8765 establishes for an IPv4 client.

### A49 — Q49 (L12)

**Core explanation:** Scheme=https; host=api.example; port=8443; path=/v1/jobs; query=limit=2; fragment=view. Ordinary origin-form target=/v1/jobs?limit=2. Fragment is processed client-side and not sent in the HTTP request target. The request line is GET /v1/jobs?limit=2 HTTP/1.1; appropriate Host field includes api.example:8443.

**Worked example or reasoning:** A GET requests a representation; HTTPS supplies the protected connection. HTTP request methods and URI components have different roles.

**Limitation / common mistake:** Other request-target forms exist for proxies and CONNECT; no actual request is authorized by this synthetic example.

**New-example recheck:** Parse https://service.example:9443/items?page=3#section and form its origin-form target.

### A50 — Q50 (L12)

**Core explanation:** 200 indicates HTTP success but application parsing may fail; 401 indicates missing or invalid authentication credentials for the target; 429 signals too many requests; 503 signals current service unavailability. Safety concerns intended read-only semantics; idempotence means repeating identical requests has the same intended effect as one. GET is safe and idempotent; PUT is idempotent but not safe by its semantics; POST is not generally idempotent.

**Worked example or reasoning:** A client should honor service-specific contracts and applicable retry guidance, including Retry-After when present. Validate schema independently of HTTP status.

**Limitation / common mistake:** A response can originate at an intermediary; none of these alone establishes the upstream root cause. Do not attempt credential changes, repeated requests or rate-limit workarounds.

**New-example recheck:** Explain a synthetic 403 versus a 404 and why neither proves the exact backend state.

### A51 — Q51 (L13)

**Core explanation:** Trust-path verification and service-identity verification are separate checks. A chain to an accepted root does not establish the intended name. Confidentiality limits unauthorized plaintext reading, integrity detects protected-data modification, and authentication establishes the peer identity according to the configured trust model.

**Worked example or reasoning:** A TLS session might otherwise encrypt traffic, yet the intended server identity is not established. Stop and record the error; escalate through the approved owner.

**Limitation / common mistake:** Do not bypass verification or install a new trust anchor. The mismatch is not proof of malicious interception or of every possible certificate defect.

**New-example recheck:** Explain the opposite case: correct identity but expired or untrusted certificate.

### A52 — Q52 (L13)

**Core explanation:** Client ← TLS session 1 → reverse proxy ← TLS session 2 → backend. Each session has its own keys; under the stated verified-TLS model the client verifies the proxy service identity and the proxy verifies the backend service identity. A terminating proxy decrypts and can inspect or modify application plaintext; the backend receives its own protected session. In pass-through, the intermediary forwards protected transport traffic without terminating the application TLS session.

**Worked example or reasoning:** Two encrypted links are not a single end-to-end TLS channel between client and backend. Authorization, logging and data handling at termination matter for AI prompts.

```text
Client  <====== verified TLS 1 ======> Reverse proxy
                                          plaintext at termination
                  Backend <===== verified TLS 2 =====> proxy

Pass-through alternative:
Client  <============ one TLS session =============> Backend
                          forwarding proxy (no TLS termination)
```

**Limitation / common mistake:** This model assumes termination and re-encryption as stated; do not infer that a real proxy terminates TLS from its presence alone.

**New-example recheck:** Draw a client-to-backend TLS pass-through architecture and name the peer the client verifies.

### A53 — Q53 (L14)

**Core explanation:** Byte rate=12/3=4 MB/s. Bit rate=4×8=32 Mbit/s. Ratio=32/100=32%. Ideal serialization time=12×8/100=0.96 s. Units are MB=10^6 B and Mbit=10^6 bits.

**Worked example or reasoning:** Measured payload-per-operation rate is a useful comparison if measurement boundaries match. Nominal capacity is not a promised application transfer rate.

**Limitation / common mistake:** The ratio is not physical link utilization: protocol overhead, setup, processing and sharing may contribute; no cause can be determined from these numbers alone.

**New-example recheck:** Repeat for 18 MB in 4 s on a nominal 120 Mbit/s path.

### A54 — Q54 (L14)

**Core explanation:** Intervals: initial lookup field 25 ms; connect−lookup=50 ms; appconnect−connect=50 ms; first byte−appconnect=200 ms; total−first byte=100 ms. Byte rate=2500/0.425≈5882.35 B/s; bit rate≈0.04706 Mbit/s.

**Worked example or reasoning:** The wait after secure setup includes request preparation/transmission, server-side work and return-path effects. The total covers the whole operation.

**Limitation / common mistake:** The subtraction is an approximate phase interpretation under explicit assumptions, not pure DNS time, pure handshake RTT, or model inference time. Reuse, proxies, multiplexing and redirects change interpretation.

**New-example recheck:** Repeat with cumulative 0.010, 0.030, 0.070, 0.170, 0.200 s and payload 1000 B.

### A55 — Q55 (L15)

**Core explanation:** Under the stated model, allow the outbound SYN; allow its matching return SYN-ACK as state-related traffic; deny an unrelated new inbound SYN. Stateful filtering tracks flow context instead of evaluating each packet solely as an independent header match.

**Worked example or reasoning:** A stateless policy would need explicit matching return-direction rules. Neither a policy permit nor NAT proves that the service accepts the request.

**Limitation / common mistake:** This is an abstract rule set, not a real firewall configuration; actual connection state, rule order and other controls can differ. Do not change policies or probe inbound ports.

**New-example recheck:** Given a policy allowing only a different destination port, explain how the first decision changes.

### A56 — Q56 (L15)

**Core explanation:** Outer size=1280 B. Inner fraction=1200/1280×100=93.75%. Overhead fraction of outer=6.25%. Destination 10.50.3.2 matches /16 and uses VPN; documentation destination uses default if no more-specific route applies.

**Worked example or reasoning:** Split routing directs selected prefixes into a tunnel while other traffic follows another permitted route. Protection applies between the configured tunnel endpoints.

**Limitation / common mistake:** Actual tunnel overhead varies, and the inner packet contains its own headers; the fraction is not application goodput. Do not change VPN routes or test documentation targets.

**New-example recheck:** Repeat with 1000 B inner, 60 B overhead and a /24 route for 10.50.3.0.

### A57 — Q57 (L16)

**Core explanation:** Address and prefix appear configured; a default route is recorded; ping was blocked at command execution and yields no usable packet-loss measurement; a loopback TCP listener appears at the stated endpoint at inspection time. Each is a separate tool result. In the separate completed sample, missing replies = 4−3=1; missing-reply percentage = 1/4×100=25%; mean RTT among the three replies = (2+4+6)/3=4 ms.

**Worked example or reasoning:** A safe next action, if admitted, is to correlate the own listener's ownership and a bounded local HTTP request. The configured route and listener are different evidence types.

**Limitation / common mistake:** Do not claim actual gateway reachability, failed Internet connectivity, zero/100% packet loss, correct service identity or response health from the first four rows alone. The separate 25% sample is a missing-echo-reply observation, not a general IP packet-loss estimate or proof of where a packet was lost.

**New-example recheck:** Repeat with a missing ip utility and a Windows netstat LISTENING row; classify the tool limitation.

### A58 — Q58 (L16)

**Core explanation:** 404/0: HTTP response completed at transfer level; verify expected resource/path within scope. 000/7: connection establishment failed; inspect exact endpoint and own listener or escalate if public. 000/28: timeout; examine available timing/error detail and the deadline. 000/60: peer certificate verification failed; stop and report. 000 is a curl reporting placeholder, not an HTTP status.

**Worked example or reasoning:** Separate command exit status from HTTP status and distinguish failure classes rather than forcing a single root-cause label.

**Limitation / common mistake:** Never disable TLS, proxy policy or firewall, retry without authorization, or claim that a timeout proves congestion. Exit 7 does not prove a remote server is stopped.

**New-example recheck:** Classify synthetic exit 6/no response and a 503/0 response.

### A59 — Q59 (L17)

**Core explanation:** Server SYN+ACK ack=701; client final ACK ack=3001, seq=701. First data length=300 B and next expected=1001. Out-of-order later data leaves cumulative ACK=1001. After missing 100 B arrives and all bytes through 1200 are contiguous, ACK=1201.

**Worked example or reasoning:** Sequence numbers index byte positions in the stream; SYN consumes one position, a pure ACK consumes none. Selective acknowledgments may describe buffered data without changing the cumulative next-expected value.

```text
After handshake, client bytes 701..1000 received -> next expected 1001
Missing 1001..1100; buffered 1101..1200          -> ACK remains 1001
Gap filled; contiguous bytes now through 1200   -> ACK advances to 1201
```

**Limitation / common mistake:** Assumes no wraparound, no data-bearing handshake, and buffering as stated. A real implementation can delay ACKs or use different loss recovery signals.

**New-example recheck:** Use initial client 900, server 4000 and data 901–950, with 951–1000 missing and 1001–1050 buffered.

### A60 — Q60 (L17)

**Core explanation:** Initial bound=min(24000,16000)=16000 B; remaining=max(0,16000−6000)=10000 B. After cwnd reduction, bound=4000 B; remaining=max(0,4000−6000)=0 B. Outstanding data can temporarily exceed a newly reduced congestion allowance. Classic slow start increases sending allowance relatively rapidly; congestion avoidance increases more cautiously as feedback arrives.

**Worked example or reasoning:** The receiver window protects receiver space, whereas congestion control adapts sending pressure. When ACKs advance or windows change, sending allowance can change.

**Limitation / common mistake:** This is a simplified byte-count model, not an implementation schedule or a universal exact doubling rule. Actual algorithms, recovery, pacing and receiver-window semantics impose additional constraints.

**New-example recheck:** Repeat with rwnd=9000 B, cwnd=12000 B and 3500 B outstanding; then cwnd drops to 3000 B.

## 8. Formative self-review and targeted remediation

### 8.1 Diagnostic scoring anchors

This optional practice tally is designed to identify gaps, not to assign the official module or project score. For each answer mark each of the four dimensions satisfied (1) or not yet satisfied (0). Award a point only when you independently demonstrated that dimension; a copied answer, guessed numerical result or uncorrected unsafe assertion is not an independently demonstrated answer.

| Dimension | One point requires | Zero-point indicator |
|---|---|---|
| Concept or correct result | Correct term, classification, conclusion or numerical answer | Missing, wrong, unsupported or mislabeled answer |
| Mechanism or derivation | A logically correct explanation, relevant calculation steps or diagram arrows | Memorized label without mechanism, incorrect units or unjustified inference |
| Example or application | A concrete example, correct interpretation of supplied data, or relevant application | Irrelevant example, invented observation, or result unrelated to the question |
| Limitation or safe boundary | A material caveat, assumption, evidence boundary or authorized next step | Claims stronger than evidence, unsafe action or no relevant limitation |

For example, a learner says that HTTP 404 is a server error because the server must be down. The status identifies an HTTP response, but the explanation wrongly equates an application-level response with connection failure. It does not merit full credit. Correct the distinction, compare the status and exit code, and state that an intermediary can respond. Use a different synthetic missing-resource case to recheck the concept.

Each item has a maximum of four diagnostic points. Q01–Q26 total at most 104; Q27–Q60 total at most 136; all 60 total at most 240. If you choose to calculate a descriptive practice percentage, use earned points / 240 × 100, treating unattempted items as not yet demonstrated and recording their status explicitly. For an attempted-subset percentage, use 4 × the number attempted and label the denominator; do not compare it directly with a complete bank percentage. No minimum percentage is imposed by this question bank. A practice percentage cannot satisfy the later 85/100 module threshold or replace the project rubric. Correct all material gaps regardless of total.

**Example (synthetic self-assessment):** 88 of 104 baseline points and 116 of 136 supplementary points yield 204/240 = 85%. This illustrates arithmetic only. It does not mean the learner passed the module; required independent mastery, practical evidence, safety and formal assessment remain separate.

### 8.2 Classify and correct missed answers

| Gap type | Diagnostic indicator | Remediation path |
|---|---|---|
| Addressing, conversion or prefixes | Confuses subnet membership, address scope or bits with bytes | Upstream number systems and representation; L05–L07 |
| Local versus routed delivery | Treats remote MAC as first-hop destination or Wi-Fi as Internet | L01–L04 and L07 |
| Configuration and name resolution | Treats DHCP, DNS and route selection as one operation | L08–L09 |
| Transport, sockets and application | Equates TCP ACK with application completion or 404 with missing listener | L10–L12 and L16–L17; upstream OS/runtime concepts |
| TLS, controls and trust | Suggests bypassing identity checks or assumes NAT/VPN replaces authorization | Stop affected work; revisit scope, L06, L13, L15 and laboratory admission |
| Performance | Equates RTT with inference latency or payload rate with capacity | L14; upstream units and measurement concepts; L17 for windows |
| Diagnostic interpretation | Treats unavailable tool, timeout or policy failure as measured packet loss | L16, guided and independent lab reasoning |
| Evidence and reproducibility | Labels S as O, copies a result, omits provenance or invents an intermediary | L04, L16, learning journal, Labs and project acceptance contract |

When correcting, explain why the initial answer was incorrect, not just what the accepted answer is. If you were uncertain but guessed correctly, treat the mechanism as a gap until you can reproduce it without notes. When a question has multiple lesson tags, revisit the earliest missing prerequisite first.

### 8.3 Selected numerical recheck cues

The recheck prompts in sections 6–7 are deliberately new examples. Attempt them independently before consulting the short numerical checks below. These selected cues do not replace the explanatory part of each recheck. For conceptual rechecks, apply the same mechanism and limitation anchors to the changed scenario; do not simply repeat a memorized answer.

| Recheck | Numerical or logical check |
|---|---|
| A05 | .130 and .190 share 192.168.10.128/26; ordinary hosts .129–.190 |
| A19 | 45 × 8 / 120 = 3 s, ideal decimal-unit result |
| A23 | SYN seq 900; SYN+ACK seq 2300, ack 901; final ACK seq 901, ack 2301 |
| A24 | min(6000,10000) − 2000 = 4000 B |
| A28 | Offered 115 Mbit/s; excess 15 Mbit/s |
| A29 | 06 indicates individual, locally administered; 1F = 31 = 00011111 |
| A31 | Learn C→3 and flood ports 1,2; learn A→1 on reply and forward to 3 |
| A33 | 658 B frame, 600/658 ≈ 91.19% useful payload |
| A35 | .206/28 is .192–.207; mask .240; hosts .193–.206; .213 is outside |
| A36 | Same /64; 2001:0db8:00aa:00bb:0000:0000:0000:0001 |
| A39 | C, A, D, respectively |
| A41 | T1=16:00; T2=22:00; expiry=00:00 next day |
| A42 | 40 addresses minus 6 = 34 |
| A43 | 220 s remaining at t=140; expired at t=400 |
| A47 | 8443 = 0x20FB; distinct client endpoints distinguish tuples |
| A53 | 4.5 MB/s; 36 Mbit/s; 30% of nominal 120; ideal 1.2 s |
| A54 | Intervals 10,20,40,100,30 ms; 5000 B/s = 0.04 Mbit/s |
| A56 | 1060 B outer; inner fraction ≈94.34%; 10.50.3.2 uses VPN; documentation destination default under stated routes |
| A59 | ACKs 901 and 4001; after first bytes 951; gap retains 951; filled gap advances to 1051 |
| A60 | min(9000,12000)−3500=5500 B; after cwnd drop remaining allowance 0 B |

## 9. Integrated mastery rehearsal and journal handoff

Do this short teach-back without consulting the explanations. It is not a separate numbered bank or a substitute for the final module review. Draw both a local IPv4 loopback request path and a hypothetical external HTTPS path. Label the application, transport and Internet boundaries; add local link-layer and routing roles only where applicable. State which observations would support a listener, a successful HTTP response, a missing resource, a DNS failure and a certificate error. Explain the difference between the receiver window and congestion window and why a completed response time does not isolate model inference time. Finally, explain what the evidence cannot establish and what actions would be outside the permitted investigation scope.

Use the original project contract for actual learner evidence. The project rubric retains eight criteria, 100 points, full/half/zero credit and the suggested 85/100 target. All six project gates still apply: G1 safe admission, G2 independent explanation, G3 actual local exercise and verified cleanup, G4 authorized live public DNS and HTTPS experience, G5 evidence integrity and reproducibility, G6 score and final acceptance review. A genuine authorized external failure may be admissible if properly documented and interpreted under the contract; an unperformed public test remains pending. Never generate a new public request solely because a paper question mentions one.

### 9.1 Readiness checklist

- [ ] I attempted all 26 original questions and all 34 supplementary questions independently before opening their answers.
- [ ] I can explain the outcomes of all 17 lessons using my own examples.
- [ ] I can draw the two logical request paths and distinguish observed from inferred details.
- [ ] I can solve ordinary subnet, route-selection, transfer-rate, timing and TCP window examples with consistent units.
- [ ] I can distinguish link, DNS, TCP, TLS, HTTP and application outcome evidence.
- [ ] I can explain why tool failure or timeout does not automatically prove network or service failure.
- [ ] I can explain receiver flow control, congestion control and retransmission without conflating them.
- [ ] I recorded missed items, corrected the underlying misconception and attempted a new example independently.
- [ ] I have accounted for guided and independent laboratory work and the project; I have not invented or relabeled practical evidence.
- [ ] I have identified any unresolved safety, cleanup, authorization, live verification or prerequisite gaps and retained their true status.

### 9.2 Record the formative attempt

Use the `practice-questions.md` row in the assessment notes of `learning-notes.md`. Record the attempt date, number of original and supplementary items attempted, evidence/result, lesson IDs requiring remediation and reassessment outcomes. If maintaining a numerical diagnostic tally, keep it explicitly labeled formative. Do not overwrite the project assessment record or enter a final module grade here. Keep only privacy-preserving evidence and corrected reasoning.

The next file, `module-review-and-mastery-check.md`, provides the module-wide final assessment. The roadmap proposes 40 points for theory (10 randomly selected questions, four points each), 20 for independent reasoning (two new subnet/rate exercises and two failure diagnoses, five points each), 30 for project evidence (valid project rubric score × 0.30), and 10 for teach-back (two five-point explanations). The proposed target is at least 85/100 with all mandatory project gates and no critical factual or safety errors. This is a preview of the existing assessment plan, not a new scoring contract. The final review must use fresh reasoning examples, evaluate independent understanding and retain any unresolved live evidence or safety limitations. Do not claim mastery merely because this bank is complete.
