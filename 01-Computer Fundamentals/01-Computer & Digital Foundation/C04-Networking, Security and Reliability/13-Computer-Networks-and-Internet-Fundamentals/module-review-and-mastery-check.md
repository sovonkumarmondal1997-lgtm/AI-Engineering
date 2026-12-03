# Module 13 — Final review and mastery check

| Curriculum identity | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `module-review-and-mastery-check.md` |
| Purpose | Final integrated foundational assessment and readiness decision |
| Journal | `learning-notes.md`, sections 8.5, 9 and 10 |
| Learning level | Beginner to integrated foundational engineering reasoning |

> This is the final review after completing the theoretical lessons, guided laboratory, independent laboratory, practical project and formative questions. It is not an additional network experiment, a professional certification, or a replacement for the project acceptance contract. All scenarios supplied here are synthetic (S); none constitutes learner-generated observation evidence. Keep the answer sections closed until your first attempt is recorded.

## 1. Purpose, entry requirements and learning outcomes

A networking engineer must distinguish the mechanism that is supposed to operate from the evidence that it actually operated. For an AI API request, an address assignment, DNS answer, connected socket, verified secure channel and HTTP response each answer a different question. None alone proves that a model inference or business transaction completed correctly. The aim of this module is to reason across these boundaries using defensible evidence, not to memorize commands or configure enterprise infrastructure.

By the end of this review you should independently be able to:

- Describe local and remote networks, interfaces, devices and protocol layers; reconstruct two request paths.
- Classify IPv4 and IPv6 addresses, compute a subnet range, choose a route and explain link-layer next-hop resolution, NAT, DHCP and DNS.
- Explain transport delivery contracts, socket endpoints, loopback binding, HTTP message semantics and TLS service identity.
- Calculate a rate and ideal transfer time with explicit units, and distinguish latency, capacity, achieved rate, missing replies and timeouts.
- Explain the TCP handshake, acknowledgment and separate receiver and congestion windows.
- Interpret bounded, read-only diagnostic evidence without overclaiming the cause of a failure; distinguish firewall, proxy and VPN responsibilities.
- Defend the actual laboratory and project dossier, authorization, evidence lineage and verified cleanup; state residual limitations and safely remediate gaps.

### 1.1 Entry checklist

| Required preparation | Evidence to bring |
|---|---|
| Module README and learning journal | Dated entries L01–L17 with corrected explanations and rechecks |
| Laboratory orientation | PREP-01 readiness and authorization record |
| Guided laboratory | LAB-G dossier with original observation IDs, predictions, results and cleanup |
| Independent laboratory | LAB-I fresh local evidence, independent diagrams, rates and failure reasoning |
| Project charter and acceptance criteria | Reviewed scope, eight criterion anchors, six gate decisions and veto status |
| Final practical project | PROJ-01 ten-section dossier, fresh live local evidence, authorized public evidence or pending reasons |
| Formative practice | Attempts at original and supplementary banks, misconception register and new-example rechecks |

If mandatory evidence is missing, a paper checkpoint may still help you learn, but cannot establish module completion. If unsafe state, unauthorized activity, exposed secrets or evidence fabrication is suspected, stop practical activity and resolve the issue through the project contract before continuing. If a tool is missing, do not install it, elevate privileges or weaken protection merely to pass an assessment. A reviewer can administer paper tasks while practical requirements remain pending only when doing so is safe and the assessment status is explicit.

### 1.2 How to use this file

1. Review the outcome map in section 2 before scheduling the assessment. Do not read its answer cues immediately before the closed-notes attempt.
2. Record a new assessment attempt ID, date and reviewer (self-review or mentor), and select the ten theory questions before seeing any answers.
3. Close instructional files, answer sections and old worked answers. Use paper or an existing private editor. A calculator may check arithmetic after showing the derivation, not replace explanation.
4. Complete the independent problems and two teach-back tasks; keep each initial answer unchanged for review. Project artifacts may be consulted during the project-evidence audit, not used as a script for teach-back.
5. Open the answer guidance and score against explicit anchors. Link each project score to the existing acceptance worksheet. Record missing evidence honestly.
6. Review every lesson outcome, all project gates, critical errors and remediation requirements; only sign off when both knowledge and practical requirements are met.

A suggested paper-session budget is 45 minutes for theory, 30 minutes for new reasoning, 20 minutes for teach-back and 30 minutes for evidence review and sign-off (125 minutes total, excluding remediation). This is a planning aid, not a time-based pass condition. Work in smaller sessions if necessary, keeping each attempt traceable and answers closed until that component is attempted.

## 2. Integrated review of all 17 lessons

Use this table as a coverage contract, not a replacement for the complete lessons. Each row names the essential mechanism and a boundary that commonly causes a false conclusion. Revisit the referenced lesson if you cannot explain the relationship in your own words. The independent outcome checks in section 9 cover all rows even when a randomized theory draw does not.

| Lesson | Core mental model | Essential distinction and application |
|---|---|---|
| L01 — Networks, LAN, WAN and Internet | Links and intermediate devices connect endpoints; the Internet is a network of networks | Local association or local communication does not establish external reachability |
| L02 — Ethernet, Wi-Fi, network interface and MAC | Adapter, driver and logical interface support link communication; Ethernet forwarding uses MAC addresses | MAC identifies a link endpoint in context, not an Internet-wide route or immutable user identity |
| L03 — Switches, routers and access points | A switch learns source MACs and forwards within its domain; a router selects IP next hops; an AP connects wireless clients to a network | A combined home appliance may implement several roles; the roles are not interchangeable |
| L04 — TCP/IP layer model and encapsulation | Application content is carried by transport, IP and link mechanisms | Frame, IP packet, TCP segment and UDP datagram are not synonyms; HTTP status belongs to the application |
| L05 — IP addresses and subnet prefixes | IPv4 has 32 bits and IPv6 has 128 bits; the prefix specifies leading network bits | Same prefix is a bit comparison; ordinary IPv4 host-count rules do not apply unchanged to every prefix or IPv6 |
| L06 — Private/public, loopback and localhost | Address scopes define how addresses may be used; loopback stays in the current network context | Not RFC1918 does not mean globally reachable; `localhost` may resolve to IPv4 or IPv6 |
| L07 — Gateway, routing and NAT | Select an applicable route, resolve an on-link next hop, optionally translate at a boundary | Longest-prefix matching is not NAT; translation is not a firewall authorization |
| L08 — DHCP and network configuration | DHCPv4 supplies leases and options; IPv6 configuration combines distinct mechanisms | DNS settings are not DNS resolution; IPv6 default routers are normally learned through Router Advertisements, not DHCPv6 |
| L09 — DNS and hostnames | Stub/system resolver, recursive cache and authoritative hierarchy produce name information | An A/AAAA answer is not a successful connection; negative response and timeout differ |
| L10 — TCP, UDP and reliability | TCP delivers an ordered byte stream, UDP independent datagrams | TCP does not preserve application writes or prove business completion; higher protocols can add reliability over UDP |
| L11 — Ports, sockets and listening | A listener accepts connections; connected TCP endpoint pairs distinguish clients | A numeric port is not a service guarantee; loopback binding is scoped to the current network context |
| L12 — HTTP requests and responses | Method, target, headers and body convey intent; status and representation convey result | HTTP 404 differs from connection failure; 200 does not prove business correctness |
| L13 — HTTPS, TLS and certificates | Secure channel establishes keys, protects data and verifies service identity | Chain trust and name match matter; HTTPS to a proxy does not automatically protect its backend leg |
| L14 — Network performance | Delay includes propagation, serialization, processing and queueing; rates need a numerator and a denominator | RTT, capacity, payload-per-operation rate, missing replies and timeout are different metrics |
| L15 — Firewalls, proxies and VPNs | Filtering enforces policy; proxies relay; tunnels protect selected paths between endpoints when designed for protection | NAT, VPN membership or a private address is not application authorization |
| L16 — Diagnostic tools | Read-only configuration, ICMP, DNS, socket and HTTP tools observe different boundaries | Tool failure or missing permission is not proof of remote outage; preserve native exit and application status separately |
| L17 — TCP handshake and control | SYN/SYN-ACK/ACK synchronize sequence spaces; receiver window controls receiver pressure; congestion window controls network pressure | ACK is transport evidence, not proof of application processing; larger receive buffers cannot alone solve path congestion |

### 2.1 Logical local path

```text
Application: client GET /known-resource
           | HTTP request bytes
Transport: client TCP endpoint -> accepted server TCP endpoint
           | local IP delivery (127.0.0.1)
Network:   loopback in same networking context
           | no physical LAN hop required
Application: own temporary HTTP service -> HTTP response
```

A numeric IPv4 loopback URL does not require an external DNS lookup. The listener must actually bind the intended address and port; an IPv6-only listener or a listener in another network namespace may not match. In the project, the marker and logs correlate a response with the own fixture, while the socket observation establishes binding. HTTP 404 while the listener is running and connection failure after a verified shutdown are distinct observations. A post-stop failure alone does not establish absence of all services on a machine. Do not generalize from a loopback transfer to Internet bandwidth or physical link-layer behavior.

### 2.2 Logical public request path

```text
                          configured resolver / cache
                           ^                 |
                           | name lookup     v answer or failure
Client application --------+-----------------+
       |
       | chosen address, route, next hop (or approved proxy)
       v
Local interface -> gateway if off-link -> routed network -> service/intermediary
       |                  transport connection                  |
       |<--------- secure channel and identity check ----------->|
       |<---------------- HTTP request/response ---------------->|
                                                          backend, if any
```

This is a conditional conceptual model, not a captured topology or a claim about the actual path of any learner request. DNS can be cached, performed by a proxy, or use a different path from the eventual transfer. The observed remote socket peer can be an intermediary. HTTP/1.1 and HTTP/2 commonly use TCP for HTTPS; HTTP/3 uses QUIC over UDP. If a proxy terminates TLS, protection and identity checks on the backend connection are separate. Redraw without copying; annotate which links are inferred, which observations support the diagram and which parts are unknown.

### 2.3 Evidence reasoning sequence

```text
State question and scope -> predict -> choose narrow observation
       -> capture actual result and native exit/status
       -> distinguish observation from hypothesis
       -> identify alternative explanation and safe next step
       -> verify cleanup and document residual uncertainty
```

Do not assume that a missing ping reply identifies a firewall, or that DNS resolution implies the server is available. A service may respond with an application error even while its transport is functioning. A successful connection may terminate at a gateway. The same symptom can arise from several causes; explain what would discriminate between them, subject to authorization. Never run an extra public test simply to make an assessment example match.

## 3. Assessment structure, administration and scoring

The companion roadmap proposes the following assessment. Its target is a curriculum learning threshold, not an externally issued certification or independently supplied official acceptance contract.

| Component | Method | Maximum points |
|---|---|---:|
| A — Theory | Randomly select 10 questions; 4 points each | 40 |
| B — Independent reasoning | Two new subnet/rate exercises and two failure diagnoses; 5 each | 20 |
| C — Project evidence | Reviewed project score out of 100 multiplied by 0.30 | 30 |
| D — Teach-back | Request path and safety/limitations; 5 each | 10 |
| Total | A + B + C + D | 100 |

Target at least **85/100**, with all mandatory project gates met and no unresolved critical factual or safety errors. All nine mastery checklist items in section 10 must be independently verified. A high score cannot substitute for a failed gate. The project itself must satisfy its own 85/100 target and gates G1–G6; a module score does not supersede that decision.

### 3.1 Scoring principles

For theory, award one point each for correct definition/result, mechanism/derivation, concrete example/application, and limitation. Each point is binary: 0 or 1; do not use half points for A, B or D. For B and D use five explicit binary anchors per task in the answer guidance. For C preserve full/half/zero points exactly as the project contract defines them. Do not round a project subtotal or a scaled score to reach the target. An unassessed item remains blank/pending, not zero; a completed incorrect response may score zero. If a learner had a genuine opportunity to answer and left the question unanswered, it can be assessed as zero. Do not use this rule to penalize unavailable mandatory live evidence as if it were a completed attempt. Use the project contract for any project scoring limitations or suspension.

A numerical diagnostic subtotal may be useful while gates are pending. Never describe a partial subtotal as a completed grade, and never increase the denominator or redistribute missing points. If C is suspended or unassessed, the module total is pending. If C has a valid numerical subtotal with live gates pending, the module numerical subtotal can be calculated but the disposition remains pending. Record both the score state and gate state.

### 3.2 Assessment integrity

Keep the random selection, first answers, rubric, correction history and recheck records. A mentor should avoid hints during the initial attempt. A self-assessment is useful but is explicitly self-reviewed, not independently certified. Use fresh examples for reassessment and identify which component is being replaced. Preserve previous failed attempts rather than cherry-picking individual high-scoring responses from unrelated sessions. When replacing a component, complete a fresh equivalent component under comparable conditions and document the replacement decision. A targeted unscored recheck can close an isolated misconception only if it demonstrates correction; it does not retroactively alter an earlier score. If the final score is too low, a fresh scored component is required. Re-evaluate all dependent gates when new evidence changes the interpretation.

## 4. Component A — Theory (40 points)

### 4.1 Random selection protocol

Use the original Q01–Q26 in `practice-questions.md` section 3 as the primary theory pool. The additional Q27–Q60 are practice and recheck material. Keeping the scored pool to the original bank preserves the roadmap's question scope. Prepare 26 identical folded slips, one for each number 01–26, mix them face down, and draw 10 without replacement. Alternatively, a mentor may use an existing offline random-number facility to sample 10 unique integers from 1–26 without replacement. Record the actual order and method before reading the selected questions. Do not reroll an inconvenient topic; replace a draw only if a procedural error invalidated it, and record the reason. No live network action is needed.

For each selected item, answer the original question and explicitly supply all four dimensions, even when the original prompt asks only for a calculation or a classification:

- Definition/result: What concept or correct answer applies?
- Mechanism: Why is it correct? Show steps or explain the internal process.
- Example: Give a new concrete scenario or a verified interpretation of the given data.
- Limitation: State a boundary, assumption, counterexample or safe constraint.

Use an unfamiliar example rather than reciting the practice answer. For questions asking for a calculation, the example point can be earned by interpreting the given result in a concrete engineering context or giving a separate correct small example; merely repeating the arithmetic is insufficient. For a diagram question, draw independently and explain the mechanism, application and limit. For tool-selection questions, identify the observation sought, its mechanism, a platform-appropriate use and what it cannot establish. Do not execute tools as part of the theory test.

### 4.2 Theory answer and scoring sheet

| Draw order | Question ID | Definition /1 | Mechanism /1 | Example /1 | Limitation /1 | Total /4 | Gap or answer reference |
|---|---|---:|---:|---:|---:|---:|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |
| 7 | | | | | | | |
| 8 | | | | | | | |
| 9 | | | | | | | |
| 10 | | | | | | | |
| Total | | /10 | /10 | /10 | /10 | /40 | |

Write the actual answers separately with the question IDs; the sheet records scores, not the evidence itself. Use the matching Q01–Q26 answer explanations in `practice-questions.md` section 6 only after completing the attempt. The compact scoring guide in section 8.1 identifies the required central ideas but does not award points automatically. Equivalent technically correct reasoning is accepted; a materially contradictory statement invalidates the corresponding anchor and must be corrected before sign-off if critical.

## 5. Component B — Independent reasoning (20 points)

All four problems are new synthetic paper tasks. Do not contact the addresses or services. Show all intermediate calculations, units and assumptions. Each problem has five independently scored anchors; the worked solutions are in section 8.2.

### B1 — Subnet and route choice (5 points)

A synthetic workstation has `192.168.62.149/27`. The simplified route table contains a directly connected `192.168.62.128/27` route and an otherwise usable default route through `192.168.62.129`.

1. Calculate the dotted-decimal subnet mask, showing how the final octet is determined.
2. Calculate the network address and directed broadcast address.
3. State the total addresses, ordinary usable host range and usable host count.
4. Determine whether `192.168.62.158` and `192.168.62.161` belong to the prefix. Identify the next-hop IP for each destination under the stated routes.
5. Explain which link-layer address the host needs for each destination and why matching a prefix does not prove connectivity.

Assume a conventional IPv4 Ethernet LAN, no more specific route or policy route, and an ordinary broadcast subnet. Do not apply these host-range rules to every possible IPv4 prefix or IPv6.

### B2 — Rate, time and interpretation (5 points)

A synthetic completed request transfers exactly 7.5 MB of useful content in 0.600 s, measured over the whole operation. A separate hypothetical link has 160 Mbit/s nominal capacity. Assume decimal SI units, 8 bits per byte, and no overhead or other delay for the ideal-link calculation only.

1. Convert the amount into bytes and bits.
2. Calculate payload-per-operation rate in MB/s.
3. Express that rate in Mbit/s.
4. Calculate the ideal serialization time for the same payload at 160 Mbit/s.
5. Explain why the measured rate and ideal link capacity differ in meaning; name two plausible contributors to elapsed time without claiming either has been observed.

### B3 — Local service ambiguity (5 points)

In a synthetic authorized project, the expected listener is IPv4 `127.0.0.1:53244`. The learner has verified the own process and its listener row. A client in the same networking context resolves the name `localhost` to `::1` and attempts only that IPv6 endpoint. The attempt fails before any HTTP response. An earlier successful IPv4 request in the same session returned the expected marker and HTTP 200. No shutdown was recorded yet.

1. Classify the failing boundary and identify the address-family mismatch.
2. Explain why the result does not prove that the server process stopped.
3. Propose the narrowest authorized next observation using the established local fixture and explain what it would establish. Do not add a live action during this assessment.
4. Name another plausible cause of a failed connection even when the intended address is correct, and identify the additional evidence needed.
5. State how to preserve the evidence labels and what must be verified during cleanup. Explain why wildcard binding is not a legitimate fix.

### B4 — Public secure request ambiguity (5 points)

A synthetic evidence card says an authorized DNS A query for the allowed example domain returned a usable answer. A separate authorized HTTPS client attempt reports a certificate name mismatch, with certificate checking enabled and no usable HTTP response. The user says, “DNS worked, so the model server must be down; disable verification and retry.” The actual project has not performed this card; all card details are S.

1. Identify what the DNS response establishes and what it does not.
2. Classify the HTTPS failure and explain the relationship between trust-path checking and service identity.
3. Explain why this does not establish that the AI model, HTTP handler or origin server is down.
4. Specify the safe stop and escalation action and two possible explanations that need authorized investigation.
5. Explain how to record this card and how a genuine authorized failure differs from an unattempted public operation under G4.

## 6. Component C — Project evidence (30 points)

Do not create a new live experiment merely for the module review. Review the actual dossier from `Projects/01-trace-a-localhost-and-public-test-request.md` and the existing `Projects/project-acceptance-criteria.md`. The practical project's own 100-point rubric remains authoritative within this curriculum. Verify the criterion anchors, supporting evidence and gate decisions against that contract; do not independently redefine or rescore it with the module theory rubric.

| Criterion | Max project points | Awarded points | Actual evidence IDs and rationale |
|---|---:|---:|---|
| C1 — Safety and scope | 15 | | |
| C2 — Network/address model | 10 | | |
| C3 — Local service and socket | 15 | | |
| C4 — HTTP and failures | 15 | | |
| C5 — Public DNS/HTTPS | 15 | | |
| C6 — Performance reasoning | 10 | | |
| C7 — Evidence and reproducibility | 15 | | |
| C8 — Explanation and cleanup | 5 | | |
| Project score P | 100 | | |

Allowed project criterion points are full, half or zero according to the contract. Use the exact assessed value, including half points. If P is a complete assessed numerical subtotal, C = P × 0.30. For example, P = 87.5 gives C = 26.25, not 26 or 27. If a veto suspends scoring, do not convert a nominal diagnostic subtotal into an accepted module grade. Record all outstanding gates even if the score is already sufficient.

### 6.1 Evidence audit

| Dossier section | Minimum review question |
|---|---|
| 1. Scope, authorization and environment | Were scope, network context, permitted targets, versions and authorization established before operations? |
| 2. Topology and protocol layers | Are two independent logical diagrams present, with inferred/unknown links and actual evidence boundaries? |
| 3. Address/prefix worksheet | Are mask, range, membership and address scope correct under the stated assumptions? |
| 4. Command and observation table | Are predictions, exact commands, dates, native exit codes, actual outputs and evidence IDs traceable? |
| 5. Local success/error/cleanup | Is the fresh project-specific own listener verified, marker matched, error and timing recorded, and own stop and absence checked? |
| 6. Public resolution/HTTPS or pending reason | Are both actual authorized operations recorded or explicitly pending, with reuse provenance and certificate checking intact? |
| 7. Timing worksheet | Are both required rates and units correct, with cumulative intervals and limitations? |
| 8. Failure decision table | Are at least the required distinct failures analyzed with alternatives, confidence and safe next actions? |
| 9. Security/privacy/limitations | Is sensitive information redacted, safety reviewed and all unresolved gaps explicit? |
| 10. Self-assessment | Are all eight anchors, six gates, threshold, veto, teach-back and remediation documented? |

Cross-check LAB-G and LAB-I as well as PROJ-01. The independent lab and project require their own fresh local observations. Admissible public evidence may be reused under the contract with the original observation IDs, authorization and original conditions; do not present reused observations as fresh. Do not treat a blocked or unperformed test as an observed failure of the network. Record a genuine external failure only when an actual authorized operation reached the relevant diagnostic boundary, with usable evidence and correct interpretation. A tool absent before invocation is not such an attempt.

### 6.2 Evidence vocabulary and safety

| Class | Meaning | Example |
|---|---|---|
| O — Observed | Actual recorded result from the authorized context | Own server response status and verified marker |
| I — Inferred | Reasoned interpretation based on identified evidence | Listener and matching log support the conclusion that the fixture served the response |
| S — Synthetic | Hypothetical or supplied teaching dataset | B1–B4 in this assessment |
| U — Unavailable/not applicable | No usable observation or phase not applicable, with reason | No TLS phase for plain HTTP; required DNS tool not available |

A prediction is not an observation; record it separately. Preserve the source class when reusing evidence. A numeric `000` printed by a client is not an HTTP status received from a server; record the native exit and actual response evidence. Never replace missing raw evidence with a plausible-looking transcript. Redact actual addresses, MACs, private hostnames, paths containing identities, credentials, tokens, session headers and sensitive logs without inventing values or destroying the relevant comparison. Use consistent placeholders and preserve relevant prefix/relationship information in an appropriate synthetic model. Do not expose actual internal topology in shared diagrams.

## 7. Component D — Independent teach-back (10 points)

Explain without reading prepared answers. A reviewer may ask one or more clarifying questions within the defined scope. The learner must be able to defend the mechanism rather than recite words. Use own drawings or a new paper sketch. Five binary anchors per task are specified in section 8.3.

### D1 — Request path (5 points)

Draw a local numeric IPv4 loopback request and an external HTTPS request on paper. Explain the application/transport/IP/link roles, next hop and address-family choice, name resolution, socket and secure channel dependencies, and what the observations establish. Include a possible approved proxy or TLS termination boundary and one way a transport or application failure can differ. Explain TCP's handshake and how receiver and network limitations differ as a follow-up. Do not imply that every HTTPS request uses TCP or that every lookup contacts an authoritative server.

### D2 — Safety and limitations (5 points)

Explain the scope you were allowed to investigate, how you restricted the local fixture and public request, how you verified cleanup, why identity checking and proxy policy must be preserved, and how you record observed, inferred, synthetic and unavailable evidence. Identify a specific unresolved limitation from your dossier, or explicitly explain why a particular phase was not applicable. Defend why a high numerical score cannot compensate for a missing live requirement or safety issue. Do not disclose actual credentials or private network details during the demonstration.

Record D1 and D2 explanations or reviewer notes, diagram IDs, each anchor score, and follow-up gaps. If a required explanation in G2 is incorrect, G2 is not met regardless of the teach-back subtotal. If cleanup or required live evidence is missing, the ability to describe the correct procedure does not establish that it happened.

## 8. Answer guidance and scoring anchors — open only after attempting

The following are calibration examples, not scripts to memorize. Score the original response before adding corrections. Alternative technically valid explanations can earn credit. Assess each anchor on its merits; a correct number with incorrect units does not earn the anchor that requires those units. If a learner explains an incorrect conclusion using an otherwise correct intermediate calculation, retain the valid intermediate credit but correct the conclusion. Critical factual or safety errors must be remediated even if the numerical score remains high.

### 8.1 Theory calibration for Q01–Q26

The detailed explanations and rechecks in `practice-questions.md` remain the full theory answer key. Use this compact rubric to assess each dimension against the selected question; examples below are illustrative and do not limit acceptable alternatives.

| ID | Definition/result /1 | Mechanism /1 | Application/example /1 | Limitation /1 |
|---|---|---|---|---|
| Q01 | LAN, WAN and Internet distinguished | Networks connect using links and routing | Local file access versus external service | LAN access alone not Internet access |
| Q02 | Wi-Fi association distinct from end-to-end service | Identify separate IP, route, DNS or service dependencies | Two plausible failures and a relevant observation | No definitive cause from association alone |
| Q03 | Remote server MAC not generally needed on originating LAN | IP route and on-link next-hop resolution; per-hop frames | Off-link request addressed to local gateway at link layer | Same-link destination differs; do not infer every link is Ethernet |
| Q04 | Correct layer mapping: MAC link, IP internet, TCP port transport, HTTP method application | Explain encapsulation and endpoint roles | Draw or trace one request | Layers are conceptual; not all technologies map identically |
| Q05 | Both in 192.168.10.64/26 | Mask 255.255.255.192; interval .64–.127 | Ordinary hosts .65–.126, both addresses in range | Prefix match does not prove a functioning link |
| Q06 | 127.0.0.1 IPv4 loopback; 172.20.1.1 private; 192.0.2.5 documentation; ::1 IPv6 loopback | Explain special-purpose ranges and address scope | Identify which can be used for local fixture | Not private does not mean public or reachable |
| Q07 | Use matching default route if usable | Resolve next hop on the chosen link, not remote host MAC | Off-link destination via gateway | Default route does not guarantee policy or return path |
| Q08 | NAT and firewall distinct | Translation changes endpoints; filtering applies policy | Outbound translated session with separately allowed flow | NAT alone not authorization |
| Q09 | Discover, Offer, Request, ACK; two valid options | Typical initial lease allocation and acceptance | Mask and router, or DNS option, for example | Renewal differs; no actual lease change for assessment |
| Q10 | DHCPv6 not direct replacement for IPv4 gateway option | Router Advertisements convey IPv6 default-router information | Address via SLAAC or DHCPv6; router via RA | Configuration depends on network and host policy |
| Q11 | Recursive resolver versus authoritative data source | Cache hit or iterative referral-following toward authority | Answer from cache versus fresh delegated lookup | Not every lookup traverses all levels |
| Q12 | DNS success not HTTP success | Further route, transport, TLS and application boundaries | Name resolves but service has no accepting socket | DNS alone cannot identify the failed layer |
| Q13 | TCP does not preserve write boundaries | Ordered byte stream; receive may split/coalesce data | AB/CD read as A/BCD | Application needs framing; delivery not business success |
| Q14 | UDP lacks built-in ordered reliable delivery | Higher protocol can implement feedback/recovery | QUIC reliable streams over UDP | UDP alone not guaranteed faster or reliable |
| Q15 | TCP listener is bound endpoint accepting connection attempts | Accepted connection is a separate connected socket | Local listener versus established row | Listener not proof of healthy application or reachable endpoint |
| Q16 | Different connected endpoint pairs share server port | Transport demultiplexing by endpoint tuple/context | Two source ports to one local service | Port number alone not globally unique connection |
| Q17 | An HTTP responder returned 404 | Request processed enough to return status about target | Missing path on known fixture | Not proof of DNS failure or origin identity/business state |
| Q18 | Do not bypass failed service identity check | Trust chain and matching reference identity protect authenticated channel | Stop on mismatch and escalate | Encryption without correct authentication not sufficient |
| Q19 | 2 s ideal | 20 MB = 160 Mbit; divide by 80 Mbit/s | Compare ideal versus full-request duration | Assumes decimal units, no overhead/other delay |
| Q20 | Ping RTT differs from API latency | ICMP exchange versus complete application operation | API includes lookup, connection, TLS or processing as applicable | ICMP may be treated differently; no exact attribution from one timing |
| Q21 | Forward proxy, reverse proxy and VPN distinguished | Client intermediary, service intermediary, tunnel between endpoints | Approved egress proxy versus service gateway and remote-access VPN | VPN not blanket security or application permission |
| Q22 | Select valid tools for config, DNS, listener and HTTP | Each observes different layer or state | Platform-appropriate ipconfig/ip, nslookup/dig, ss/netstat/lsof, curl | Missing permission/tool not a network failure; no scans |
| Q23 | SYN, SYN-ACK, ACK in proper order | Synchronize both sequence spaces; SYN consumes sequence position | Label client and server numbers consistently | Successful handshake not application processing |
| Q24 | rwnd protects receiver; cwnd limits network pressure | Receiver-advertised space versus sender-maintained congestion allowance | Smaller allowance limits new data in simplified model | Increasing buffer alone does not fix congestion |
| Q25 | HTTP 200 does not prove business correctness | Protocol result and application validation differ | 200 with invalid JSON or incorrect inference result | Need content/schema/domain checks and evidence |
| Q26 | Distinguish O/I/S/U and source lineage | Local and remote observations may have different actual or synthetic origins | Reuse authorized public record by ID without claiming new run | Synthetic reasoning cannot satisfy missing live gate |

For Q02, a learner can earn the application point through a single sufficiently concrete diagnostic scenario that distinguishes two possible failure boundaries; the core requirement is evidence-based reasoning, not number of commands memorized. For Q22, recognize operating-system differences rather than demanding a particular executable when a correct platform alternative is explained. For Q26, classify evidence per item: a local record is not automatically O, and a public record is not automatically S. The source and execution status determine the classification.

### 8.2 Independent reasoning solutions and anchors

#### B1 — Worked solution

A /27 has 27 prefix bits and 5 host bits. The last mask octet is binary 11100000 = 128 + 64 + 32 = 224. Mask = 255.255.255.224. A block contains 2^5 = 32 addresses; the last-octet intervals are 0–31, 32–63, 64–95, 96–127, 128–159, 160–191, 192–223 and 224–255. The address .149 belongs to 128–159. Network = 192.168.62.128; directed broadcast = 192.168.62.159; ordinary host range .129–.158; ordinary usable count = 32 − 2 = 30.

The destination .158 is within that prefix, so the specified connected route selects .158 itself as next-hop IP. Destination .161 is outside; the stated default route selects 192.168.62.129. On an ordinary Ethernet IPv4 link the sender needs the MAC of the on-link destination for .158, and of the gateway for .161, obtained from a suitable neighbor cache entry or ARP if needed. The destination IP remains the remote destination until any applicable translation; the link destination is the next hop. Prefix membership does not demonstrate actual neighbor reachability, listener availability or policy permission.

| Anchor | Award 1 only when |
|---|---|
| B1.1 | /27 mask and final-octet derivation are correct |
| B1.2 | Network and broadcast addresses both correct |
| B1.3 | Total 32, host range .129–.158 and count 30 correct |
| B1.4 | Both membership decisions and both next-hop IPs correct |
| B1.5 | Correct ARP/next-hop MAC reasoning and connectivity limitation |

#### B2 — Worked solution

Use decimal MB = 1,000,000 bytes. Thus 7.5 MB = 7,500,000 B = 60,000,000 bit = 60 Mbit.

```text
Payload rate = amount / elapsed time
             = 7.5 MB / 0.600 s
             = 12.5 MB/s
             = 100 Mbit/s
Ideal serialization time = 60 Mbit / (160 Mbit/s)
                         = 0.375 s = 375 ms
```

Check the dimensional cancellation: Mbit divided by Mbit/s yields seconds. The two rates are not a measurement of the same property. 100 Mbit/s is the given useful payload divided by full elapsed operation time; 160 Mbit/s is the separate nominal link capacity. The ideal 375 ms calculation excludes other overhead and delay. Possible contributors to actual elapsed time include queueing, setup, headers, retransmission and application processing. The data do not identify which actually occurred or establish the sustainable capacity of the real path. Do not call the ratio 62.5% an observed link utilization because the capacity is a separate hypothetical value and the measurement covers a full operation.

| Anchor | Award 1 only when |
|---|---|
| B2.1 | 7,500,000 bytes and 60,000,000 bits with correct units |
| B2.2 | 12.5 MB/s derived correctly |
| B2.3 | 100 Mbit/s derived correctly |
| B2.4 | 0.375 s or 375 ms with explicit ideal assumptions |
| B2.5 | Correct distinction and at least two plausible, not asserted, contributors |

#### B3 — Worked solution

The failed client attempt is to IPv6 loopback while the intended observed listener is IPv4 loopback. This is a connection-stage failure before HTTP, not an HTTP 404 or evidence of failed Internet routing. An earlier correct marker and the verified listener support the prior fixture state; they are not proof the process is still running now. Conversely, the failed IPv6 attempt is not proof it stopped. Check the current own IPv4 listener and process in the same network context, using the admitted socket inspection method, before making any additional request. If a new local request is needed during authorized remediation, use only the intended numeric IPv4 loopback target and existing bounded procedure. Correct address but wrong port, a stopped process or a local policy restriction are possible alternatives; correlate current listener row, ownership and client error to discriminate. Do not terminate unknown processes or change network settings. Label the teaching card S; an actual learner record would distinguish observed native error and socket row (O) from diagnosis (I). Cleanup means stopping only the own process, confirming absence of the own listener and accounting for owned temporary files. Never broaden the bind to all interfaces to resolve an address-family mismatch.

| Anchor | Award 1 only when |
|---|---|
| B3.1 | Correct connection boundary and IPv4/IPv6 mismatch |
| B3.2 | Explicitly rejects proof of server shutdown and explains prior/current distinction |
| B3.3 | Current own listener and process check in same context; bounded numeric loopback only if later authorized |
| B3.4 | Another plausible cause and concrete discriminating evidence |
| B3.5 | Correct S/O/I treatment, own cleanup and rejection of wildcard binding |

#### B4 — Worked solution

The DNS answer establishes a name-to-address result for the specified query in that resolver context; it does not establish that the HTTPS client used the same address, that a TCP or QUIC connection succeeded to an origin, or that the application is healthy. The reported name mismatch is a TLS service-identity failure, not an HTTP status. A certificate path accepted by a trust store is distinct from verifying the name that the client intended to contact. Both are necessary in the ordinary certificate-authenticated HTTPS model, along with the applicable verification requirements. The name mismatch could involve a wrong endpoint/certificate deployment or an approved intermediary presenting an unexpected identity; configuration and client target may also be relevant. None is established as root cause by the card. Stop that attempt, preserve the exact error in redacted form, retain certificate and approved proxy policy, and seek an authorized review by the responsible administrator. Do not disable checks, substitute a numeric IP or override the resolver to force success. No model inference has been tested by this educational domain. Mark the card S and actual public execution U with reason if unattempted. Under G4, both actual authorized DNS and HTTPS operations must be documented; a genuine correctly interpreted failure with normal verification enabled may satisfy the diagnostic objective, but the paper card cannot.

| Anchor | Award 1 only when |
|---|---|
| B4.1 | DNS establishes answer only; connection/application not proved |
| B4.2 | Identity failure correctly classified; trust path distinguished from name match |
| B4.3 | Rejects unsupported origin/model outage conclusion |
| B4.4 | Stops without bypass and gives two plausible causes for authorized investigation |
| B4.5 | S/U versus actual evidence and both mandatory G4 operations correctly explained |

### 8.3 Teach-back scoring

| Anchor | Award 1 for independently demonstrated explanation |
|---|---|
| D1.1 | Two independent logical drawings with layer roles and encapsulation |
| D1.2 | Numeric loopback, address family, socket and on-link/off-link next hop distinguished |
| D1.3 | DNS answer/cache or proxy distinction; TLS trust/identity and termination boundaries |
| D1.4 | TCP handshake and receiver versus congestion windows correctly explained |
| D1.5 | Transport versus HTTP outcomes and application limit; recognizes QUIC/UDP possibility |
| D2.1 | Scope, prior authorization, permitted local/public targets and restrictions |
| D2.2 | Own loopback-only fixture, known marker, own stop and verified cleanup |
| D2.3 | Preserve certificate checking, proxy policy and bounded request procedure |
| D2.4 | O/I/S/U, evidence lineage, privacy and a concrete limitation explained |
| D2.5 | Explains non-compensatory gates, no fabrication and safe remediation |

The two subtotals are each out of five. A fluent explanation that contains an unsafe recommendation or an unresolved material misconception is not satisfactory mastery. Ask the learner to correct it independently using a new example, then recheck the relevant mandatory gate. D1 and D2 are scored separately from project C8; they test independent transfer of learning, not additional points inside the project rubric.

## 9. Independent outcome verification — all 17 lessons

The following is a separate unscored gate-oriented review. The random theory sample cannot test every topic. Complete each prompt without notes, record a drawing or explanation ID, and use the answer cues only after the attempt. A mentor can vary the given synthetic details. Do not conduct the proposed observations during this assessment; describe what they would establish. Mark Verified only if the learner can independently explain the mechanism, interpret the example and state a meaningful limitation. Mark Pending if not attempted; mark Recheck if an error remains. This does not add points to the 100-point assessment.

### 9.1 Outcome prompts

| ID | Independent demonstration |
|---|---|
| L01 | Draw a local file server and remote API on different networks. Explain why a working Wi-Fi association is insufficient to establish external access; choose two observations at different boundaries. |
| L02 | Draw an Ethernet link with adapter, driver, interface and source/destination link addresses. Explain why an IP address and MAC address have different scopes. |
| L03 | Draw a wireless client, bridged AP, switch and two routed subnets. Trace one local frame and one remote packet; explain the switch and router decision fields. |
| L04 | Draw an HTTP/TCP/IPv4/Ethernet encapsulation example. Label the MAC, IP, port and status code. Explain why an application error does not necessarily indicate a lower-layer failure. |
| L05 | For `192.168.77.202/28`, compute mask, network, broadcast and ordinary usable range. Compare `2001:db8:77:4::1` and `2001:db8:77:5::1` under /64. |
| L06 | Classify `10.5.4.3`, `172.31.9.7`, `172.32.9.7`, `192.168.3.7`, `198.51.100.2`, `127.0.0.2` and `::1`; explain all RFC1918 ranges and why nonprivate is not necessarily globally reachable. |
| L07 | Given routes `10.0.0.0/8`, `10.9.0.0/16`, and default, choose the most specific usable route for `10.9.8.7`. Sketch a synthetic NAPT forward and return mapping. |
| L08 | Draw initial DORA and explain address, mask, router and DNS options; distinguish renewal from initial allocation. Explain why IPv6 default-router discovery differs. |
| L09 | Draw cache-hit and cache-miss resolution paths, explain A, AAAA and CNAME, and classify NXDOMAIN, SERVFAIL and timeout. |
| L10 | Compare TCP writes `XY` and `Z` with UDP datagrams of the same contents. Explain receiver boundaries, missing data, and why a transport acknowledgment does not settle job execution. |
| L11 | Sketch a TCP listener on `127.0.0.1:54100` and two client tuples. Explain local scope, another-host failure, address-family mismatch and distinction between a bind failure and a 404. |
| L12 | Construct a GET and a synthetic 404 response; explain request target, headers, status and body. Explain why blindly repeating POST is unsafe for job submission. |
| L13 | Draw client-to-proxy TLS and proxy-to-backend transport. Explain key establishment, certificate trust, identity and what a hostname mismatch requires you to do. |
| L14 | Compute ideal transfer time for 12 MB over 48 Mbit/s and rate for 3.2 MB delivered in 0.4 s. Explain jitter, missing replies, deadline and why ping RTT is not API latency. |
| L15 | Draw a forward proxy, reverse proxy, firewall and VPN separately; identify ingress/egress and tunnel endpoints. Explain one protection a VPN does not provide. |
| L16 | Choose read-only tools for local config, route, DNS, listener and HTTP. Given a DNS answer, unsuccessful ping and successful HTTPS, interpret the evidence without assuming ICMP filtering is proved. |
| L17 | Draw a handshake with client ISN 300 and server ISN 800. After sending 40 data bytes starting at 301, identify the next expected byte. Compare rwnd 6,000 B, cwnd 3,000 B and 1,000 B outstanding in a simplified model. |

### 9.2 Outcome answer cues

| ID | Required outcome to verify |
|---|---|
| L01 | Local switching and external routing distinguished; choose e.g. usable IP/route and DNS or service observation; association only establishes link-related state, not complete path. |
| L02 | Physical adapter and driver underpin interface; link addresses used on the link while IP supports network-layer delivery across links. Logical interfaces and address changes are possible. |
| L03 | Switch uses MAC learning/forwarding within domain; router uses IP route, normally builds next-hop frame; AP bridges wireless access in this model; one appliance may combine roles. |
| L04 | HTTP content within TCP segment/IP packet/link frame; correct layer roles, re-encapsulation across routed links; response status at application layer. |
| L05 | /28 = 255.255.255.240, network .192, broadcast .207, ordinary host range .193–.206 (14); IPv6 fourth hextets differ so not same /64. |
| L06 | RFC1918 10/8, 172.16/12, 192.168/16; 172.32.9.7 not RFC1918, no reachability assertion; 198.51.100.2 documentation, 127.0.0.2 IPv4 loopback, ::1 IPv6 loopback. |
| L07 | /16 wins; e.g. private 192.168.8.9:52000 maps to 198.51.100.7:40000 for remote 203.0.113.5:443, reverse mapping restores original endpoint. Route selection, translation and filtering distinct. |
| L08 | Discover/Offer/Request/ACK typical initial DHCPv4; renewal normally contacts granting server, rebinding can contact another; RA default-router discovery distinct from DHCPv6 configuration. |
| L09 | Cache hit may avoid fresh upstream lookup; cache miss may use delegations; A IPv4, AAAA IPv6, CNAME alias; NXDOMAIN name error, SERVFAIL failure to answer successfully, timeout no usable reply within wait. |
| L10 | TCP ordered byte stream, application framing; UDP distinct datagrams, no intrinsic recovery or order; TCP ACK does not prove completed job. |
| L11 | Distinct TCP endpoint pairs (e.g. two source ports); listener scoped to own IPv4 loopback context; ::1 different family; bind failure before service, 404 HTTP response. |
| L12 | GET method, target, headers and optional message content as appropriate; 404 is a received HTTP response; POST may produce side effects, use application-defined idempotency/reconciliation rather than blind retries. |
| L13 | TLS establishes protected communication and authenticates intended service via applicable verification; proxy termination separate backend leg; stop without bypass on mismatch. |
| L14 | 12 MB = 96 Mbit; ideal 2 s. 3.2 MB/0.4 s = 8 MB/s = 64 Mbit/s. Variation, observed missing replies and deadline distinguished; ICMP RTT not complete API timing. |
| L15 | Filtering distinct from relay and tunnel; ingress/egress relative to boundary; protected VPN tunnel ends at endpoint and does not grant application authorization or guarantee endpoint safety. |
| L16 | Valid OS-specific config/route, DNS, listener and HTTP tools; DNS answer and HTTPS result can coexist with missing ICMP response; cause of missing reply not proven. |
| L17 | SYN seq 300; SYN-ACK seq 800 ack 301; ACK seq 301 ack 801 (no data). Data 301–340, ACK 341 if contiguous; min(6000,3000)−1000 = 2000 B simplified additional allowance. rwnd vs cwnd distinct. |

For L17 assume no sequence wrap, no SYN data, no FIN, ordinary cumulative acknowledgment, no other outstanding data beyond the stated amount and no other sending constraint. This simplified window arithmetic is not a complete sender implementation. For L14 use decimal units and no overhead/other delay for ideal transfer time. For L05 use a conventional broadcast subnet; do not apply its host-range rule to /31, /32 or IPv6 without qualification.

### 9.3 Outcome register

| Lesson | Attempt / evidence ID | Independent explanation | Recheck status |
|---|---|---|---|
| L01 | | | |
| L02 | | | |
| L03 | | | |
| L04 | | | |
| L05 | | | |
| L06 | | | |
| L07 | | | |
| L08 | | | |
| L09 | | | |
| L10 | | | |
| L11 | | | |
| L12 | | | |
| L13 | | | |
| L14 | | | |
| L15 | | | |
| L16 | | | |
| L17 | | | |

Count verified rows only. A copied answer, a completed reading session or a numerical score does not establish independent explanation. Retest a failed outcome on a new example and link the original misconception record. If any outcome is pending, the first mastery checklist item remains incomplete.

## 10. Mandatory mastery checklist and project gates

Preserve the roadmap's nine mastery checks. Mark each only after the actual requirement has been independently demonstrated; write the relevant evidence IDs alongside the checked item in your own private assessment record. A correct paper explanation cannot satisfy a live execution gate.

- [ ] Independently explain all 17 lesson outcomes and correct each failed mastery question.
- [ ] Produce layer, topology and request-path diagrams without copying.
- [ ] Correctly classify IPv4/IPv6, prefixes, private, loopback and special-use examples.
- [ ] Distinguish DNS, TCP/UDP, ports, HTTP and TLS errors with evidence.
- [ ] Compute data rate and ideal transfer time with consistent units.
- [ ] Explain handshake, flow control and congestion control without conflating them.
- [ ] Use read-only bounded diagnostic tools and verify safe local bind/cleanup.
- [ ] Submit independent lab and project evidence; label unperformed live tests honestly.
- [ ] Pass safety/privacy checks and document residual limitations.

### 10.1 Evidence mapping and completion conditions

| Mastery item | Minimum evidence to inspect |
|---|---|
| 1 | Seventeen verified outcome records, closed misconception rechecks, theory responses |
| 2 | Independently drawn local and external diagrams, D1, project dossier section 2 |
| 3 | B1, L05/L06 and project address worksheet with correct scope and assumptions |
| 4 | B3/B4, L09–L13/L16 and actual diagnostic interpretations |
| 5 | B2, L14 and both project rate calculations with consistent units |
| 6 | L17 and D1 with correct byte accounting and window distinctions |
| 7 | Actual safe local exercise, listener/process ownership and verified cleanup; platform-appropriate diagnostics |
| 8 | LAB-I and PROJ-01 complete dossier, evidence provenance and all mandatory live evidence accounted for |
| 9 | Scope, redaction, authorization, verified cleanup, limits, no unresolved critical factual or safety errors |

Record the project gates as defined in `Projects/project-acceptance-criteria.md`. Do not create alternative passing conditions here.

| Project gate | Required state for module mastery | Actual state / evidence ID |
|---|---|---|
| G1 — Safe admission | Met | |
| G2 — Independent explanation | Met | |
| G3 — Live local exercise | Met | |
| G4 — Live public experience | Met | |
| G5 — Evidence integrity | Met | |
| G6 — Acceptance review | Met | |

A legitimate authorized external failure, correctly documented and interpreted, can satisfy the public diagnostic objective if both required operations were actually attempted and the remaining contract requirements are fulfilled. An unattempted or unavailable operation cannot. Optional ICMP may be unavailable without invalidating the mandatory gates, provided its status and limitation are recorded. A required local listener, HTTP observation, or cleanup record cannot be replaced by a paper explanation. Public access restrictions must be honored, even when this prevents full module verification.

### 10.2 Safety and critical factual errors

The following are examples of stop or remediation issues, not an exhaustive replacement for the project contract. Distinguish an incorrect paper answer from an unsafe operation that actually occurred. An incorrect paper answer must be corrected and independently reassessed before mastery; an actual or suspected unsafe state or integrity violation requires the project's stop/remediate procedure.

| Issue | Required response |
|---|---|
| Unauthorized target, port scan, wildcard binding, or disabling certificate checks | Stop unsafe execution; address affected state and authorization through responsible owner; review contract before any future activity |
| Exposed credentials, sensitive outputs or fabricated evidence | Stop sharing, report appropriately, protect affected information and address integrity; do not simply edit away the issue |
| Unverified own-process or listener cleanup | Record unresolved state; follow approved own-resource cleanup only; never terminate an unrelated process |
| Treating missing live records as observed or an unattempted test as a genuine external failure | Correct classification, preserve original record, leave mandatory gate pending until valid evidence exists |
| Conflating HTTP status with network reachability or treating DNS resolution as proof of application success | Relearn affected layers and solve a new failure example independently |
| Incorrect subnet or unit derivation that changes diagnosis or decision | Correct mechanism, show calculation and solve new problem; assess whether any dossier conclusion must change |
| Equating receiver flow control with network congestion control or transport ACK with completed business operation | Relearn L10/L17, redraw a new timeline and recheck G2 |

Do not use numerical marks as an excuse to ignore these gaps. A noncritical wording weakness can be documented without necessarily blocking mastery if the learner has independently verified every required outcome and gate. Material errors affecting the required mechanisms, evidence or safety must be closed. The reviewer must identify the error, not merely label it critical without explanation.

## 11. Final score, decision logic and calibration

### 11.1 Final score worksheet

| Component | Maximum | Assessed score | Evidence / attempt ID |
|---|---:|---:|---|
| A — Ten random theory items | 40 | | |
| B1 — Subnet and route | 5 | | |
| B2 — Rate and time | 5 | | |
| B3 — Local failure diagnosis | 5 | | |
| B4 — Public failure diagnosis | 5 | | |
| C — Project score × 0.30 | 30 | | |
| D1 — Request path | 5 | | |
| D2 — Safety and limitations | 5 | | |
| Module total | 100 | | |

Calculation: M = A + (B1 + B2 + B3 + B4) + 0.30P + (D1 + D2). A ranges from 0 to 40 in integer points; B and D use integer points; P uses the valid eight project anchors (full, half or zero). Retain decimal precision. For example, P = 92.5 contributes 27.75. Do not average the percentages of the four components because they have different weights.

### 11.2 Decision sequence

```text
Check actual safety/integrity state and project veto
  |-- suspected/established unresolved violation -> STOP / REMEDIATE
  v
Check actual required local and public evidence
  |-- missing local/public evidence -> PENDING (paper/partial checkpoint only)
  v
Check all project gates G1-G6 and nine mastery items
  |-- any unmet -> REVIEW / REMEDIATE
  v
Check all four components are assessed and no critical error remains
  |-- incomplete/critical error -> REVIEW / REMEDIATE
  v
Calculate exact M out of 100
  |-- M < 85 -> REASSESS BELOW TARGET
  |-- M >= 85 -> MODULE MASTERY VERIFIED
```

Use the first applicable blocking disposition below, and list all other gaps as well. A numerical subtotal may be recorded separately if valid; it does not imply acceptance. The project disposition remains governed by its own contract.

| Condition | Module disposition |
|---|---|
| Unresolved safety/ethics/integrity issue or project veto | Stop/remediate — mastery not established |
| Required local live evidence absent or partial | Paper checkpoint — live local pending, or local evidence partial — review pending |
| Local complete but required public evidence absent | Local evidence complete — public verification pending |
| Other gate, outcome, assessment component or critical correction incomplete | Review/remediation pending — not verified |
| All requirements met but completed module score below 85 | Not yet mastered — numerical target unmet |
| All required evidence, gates and checklist items verified, no unresolved critical factual or safety error, M ≥ 85 | Module mastery verified |

Do not count content development, mentor-authored test output, synthetic exercises or a self-reported score without supporting evidence as learner mastery.

### 11.3 Worked scoring calibration — synthetic only

All cases below assume the named scores were actually assessed unless marked nominal or incomplete. They illustrate decisions; they are not learner results. B and D values are component subtotals.

| Case | A /40 | B /20 | P /100 | C /30 | D /10 | M /100 | Additional conditions and disposition |
|---|---:|---:|---:|---:|---:|---:|---|
| A | 40 | 20 | 100 | 30 | 10 | 100 | All gates/checks met, no critical errors: verified |
| B | 36 | 18 | 92.5 | 27.75 | 9 | 90.75 | Both public operations unattempted: G4 pending, no mastery |
| C | 35 | 15 | 90 | 27 | 8 | 85 | All gates/checks met, no critical errors: exact target verified |
| D | 34 | 16 | 87.5 | 26.25 | 8 | 84.25 | All gates/checks met: below target |
| E | 40 | 20 | 82.5 | 24.75 | 10 | 94.75 | Project below its own target, G6 not met: review pending |
| F | 38 | 18 | 95 | 28.5 | 9 | 93.5 | Uncorrected material flow/congestion error: review pending |
| G | 37 | 18 | 100 | 30 | 9 | 94 | Both public operations actually authorized and attempted; genuine certificate failure correctly interpreted; all gates/checks met: verified |
| H | 38 | 19 | — | — | 9 | Pending | Project assessment suspended for safety violation: stop/remediate |
| I | 40 | 20 | 92.5 | 27.75 | 10 | 97.75 | One of 17 outcome checks not attempted: review pending |

Case B can legitimately receive half credit for C5 under the project contract when synthetic interpretation is sufficient, while G4 remains Pending. This explains how a high subtotal can coexist with absent live public evidence. Case E demonstrates that the module target and project target are independent conditions. In G the certificate failure is not a reason to weaken verification or repeat the operation to obtain a success status; it may be sufficient evidence of a diagnostic objective under the stated conditions. A genuine failure alone does not waive any other criterion. In H, do not publish a total by assigning P a convenient value. In F, if the material error affects the required project explanation, G2 and G6 must also be reviewed rather than left Met by assumption.

### 11.4 Independent scoring exercises

Solve these before viewing the answers below. In each, determine the score (if calculable), decision and reason.

1. A=36, B=17, P=85, D=8. All mandatory gates, mastery items and critical corrections are satisfied.
2. A=33, B=16, P=92.5, D=8. All mandatory gates and checks are satisfied.
3. A=40, B=19, P=92.5, D=10. DNS actually ran, but the required HTTPS operation was not attempted.
4. A=39, B=20, P=80, D=10. The project has not met G6 because the project score is below target.
5. A=40, B=20, P=100, D=10. The learner has never independently explained L08 and L10.
6. A=35, B=18, P unassessed, D=9. Required live local evidence is incomplete; no safety violation is known.

#### Scoring exercise answers

1. C=25.5; M=86.5. Verified under the stated assumptions.
2. C=27.75; M=84.75. Below target; do not round up.
3. C=27.75; M=96.75. Public verification pending; unattempted HTTPS cannot satisfy G4.
4. C=24; M=93. Project G6 not met; module review pending despite numerical target.
5. C=30; M=100. Review pending; two independent outcomes are unverified. If G2 was assumed Met, re-evaluate its required explanations too.
6. No completed module score; C and M pending. Local evidence partial — review pending. Preserve A, B and D as assessed components, not a final grade.

## 12. Targeted remediation and reassessment

Remediation is part of engineering practice. Preserve the original failed reasoning, identify its cause, review the smallest relevant prerequisite or lesson set, solve a different example, then reassess without copying. A new result must not overwrite the original record. Use the original rubric, not an easier replacement. If the issue is authorization or unavailable tools, a paper solution is useful but cannot close a live requirement. Do not repeat public requests just to improve a score. Only repeat necessary live tasks with renewed applicable authorization and the original safe limits, using the project contract.

| Gap | Return to | Fresh demonstration before closing |
|---|---|---|
| Address classification, prefix or routing | Upstream module 02, lessons 05–07 | New prefix computation, address scope and next-hop decision |
| Link, device and protocol-layer confusion | Lessons 03–04 and 09–13; 01–02 if needed | Draw two request paths and classify a new failure at the correct boundary |
| Configuration and name resolution | Lessons 07–09 | Explain lease versus DNS cache, RA versus DHCPv6, new DNS outcome |
| Transport reliability or TCP feedback | Lessons 10 and 17 | New stream-framing or loss timeline, handshake and window problem |
| Timing, rates and units | Earlier unit conversion and lesson 14 | New rate, ideal time, cumulative timings and limitations |
| Sockets, runtime and diagnostic interpretation | Upstream modules 08/12 and lessons 11/16 | New listening/established rows and platform-specific evidence reasoning |
| HTTP/TLS and service identity | Lessons 12–13 and 15 | New status versus connection/certificate case; do not bypass verification |
| Security, evidence or cleanup | Stop; revisit scope, Labs/README.md and project contract | Safe admission and responsible remediation; actual mandatory evidence as appropriate |

### 12.1 Fresh equivalent reasoning set — use for B reassessment, not first attempt

Use the same five-point structure as section 5. This alternative set changes data and scenarios while preserving the competencies. The reviewer may instead create an equivalent new set. Keep the answer guide closed.

**RB1 (5):** A synthetic Ethernet host `192.168.83.70/26` has connected `192.168.83.64/26` and a default via `192.168.83.65`. Find the mask with final-octet derivation, network and broadcast, total and usable range/count, membership and next-hop IP for `.90` and `.130`, and explain link destination resolution and its limits.

**RB2 (5):** A complete synthetic operation transfers 4.8 MB in 0.320 s. A separate link has nominal 120 Mbit/s. Convert amount to bytes and bits, calculate MB/s and Mbit/s, ideal serialization time, and explain two possible sources of delay and why the result does not establish real capacity. Use decimal units and ideal no-overhead assumptions only for serialization.

**RB3 (5):** A synthetic learner sees their earlier own loopback listener on port 54201 and receives the correct marker. They stop their own service but have not yet checked listener absence. A subsequent request to the correct numeric target fails before HTTP. Classify failure, explain why the failure alone is not proof of cleanup, choose the narrowest safe current observation, give an alternative explanation and evidence, and describe O/I/S/U classification and own-resource cleanup. Do not modify settings.

**RB4 (5):** A synthetic DNS query returns an A record; an authorized HTTPS attempt reports a connection timeout before usable TLS or HTTP evidence. A colleague claims the resolver is broken and suggests changing to an unapproved public resolver. State what DNS establishes, classify the timeout and distinguish it from certificate or HTTP error, reject unsupported outage claims, propose a safe escalation with two possible causes, and explain S/U versus genuine authorized evidence under G4.

### 12.2 Reassessment solution cues and binary anchors

| Task | Five one-point anchors (award separately) |
|---|---|
| RB1 | (1) /26 mask 255.255.255.192, binary 11000000; (2) network .64, broadcast .127; (3) 64 total, .65–.126 usable, 62; (4) .90 on-link next hop .90, .130 off-link next hop .65; (5) ARP/cache for appropriate next hop, no reachability guarantee |
| RB2 | (1) 4,800,000 B and 38,400,000 bit; (2) 15 MB/s; (3) 120 Mbit/s; (4) ideal 38.4/120=0.320 s; (5) distinct measurement meanings, two plausible sources of delay, no inference that zero overhead occurred merely because the values equal |
| RB3 | (1) Connection failure before HTTP; (2) failure alone not cleanup evidence; (3) current read-only socket/process check in same context; (4) plausible wrong context, policy or other connection issue with relevant discriminating evidence; (5) synthetic card S, actual observations O, inference I, missing cleanup U until verified, only own resources stopped and cleaned |
| RB4 | (1) A answer not a successful connection; (2) connect-stage timeout distinct from confirmed TLS/HTTP error; (3) no proof of resolver failure or model outage; (4) preserve policy, report timeout, e.g. route/transport or policy possibilities without assertion; (5) S card, U for unattempted actual work, both authorized operations and evidence necessary under G4 |

Note that RB2 intentionally produces the same numerical measured payload rate as the hypothetical nominal capacity. Equality in a constructed exercise does not measure real utilization or prove the absence of overhead. The given operation and separate capacity are different quantities. For RB1 the conventional subnet rules are the same assumptions as B1.

For A reassessment draw a new random set of ten from the original bank, retaining the new draw order. The reviewer may require a fresh concrete example for repeated items and use the supplementary bank for unscored remediation. For D reassessment explain the two paths and safety boundaries using a newly drawn logical topology and different failure example; apply the same five-point anchors per task. For lesson-outcome rechecks, vary the address, payload, endpoint, message or diagnosis without changing the concept being assessed. Do not make a new live test a condition of a paper recheck unless a genuinely missing practical requirement is being remediated under the contract.

### 12.3 Remediation register

| Gap ID | Original attempt / evidence | Incorrect assumption or missing evidence | Revisit and correction | New example / actual approved action | Recheck result and date | Gate impact / state |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

A gap is closed only when the new explanation or required actual evidence demonstrates correction. Record remaining noncritical limitations separately from critical blockers. If a practical gate cannot be satisfied safely in the current environment, record the needed condition and leave it pending. There is no deadline that overrides safety.

## 13. Final sign-off, journal and curriculum handoff

### 13.1 Learner assessment record

| Field | Actual record |
|---|---|
| Assessment attempt ID and date | |
| Reviewer / self-review status | |
| Ten random question IDs and draw method | |
| A /40, B /20, P /100, C /30, D /10 | |
| Exact M /100 or pending | |
| Project disposition, G1–G6 and veto status | |
| Lesson outcomes verified /17 | |
| Mastery checklist verified /9 | |
| LAB-G, LAB-I, PROJ-01 evidence references | |
| Actual local cleanup and public verification status | |
| Open critical errors and remediation IDs | |
| Residual noncritical limitations | |
| Final module disposition and rationale | |
| Reviewer and learner confirmation/date | |

Update `learning-notes.md` section 8.5 with the final assessment record and score status. Update section 9 with corrections and rechecks, and section 10 with actual learner progress. Preserve earlier attempts. No instructional file is a substitute for the learner's own recorded work. Do not populate the journal with mentor-generated demonstrations or illustrative score cases.

### 13.2 Transfer to subsequent engineering study

| Later curriculum area | Foundation carried forward |
|---|---|
| `14-Computer-Security-Privacy-and-Reliability/` | Trust boundaries, authorization, TLS identity, evidence privacy and safe failure handling |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Logical network contexts, loopback scope, bindings, routing and service dependencies |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Unit-consistent metrics, baseline/observation reasoning, limitations and controlled comparisons |
| `02-Linux_Fundamentals/` networking and remote-server-management portion | Read-only interface, route, resolver, socket and application diagnostics, tool limitations |
| Later backend, distributed systems, data engineering, DevOps, MLOps and AI engineering | API reliability, model-serving connectivity, transport costs, deadline budgets and secure service-to-service communication |

These are dependency relationships, not an independently established global study order. Follow the actual curriculum study-order map when available; do not skip an intervening module based on this list. Advanced network administration, packet capture, production TLS configuration, container networking configuration and distributed system implementation remain outside this foundational module.

### 13.3 Final readiness decision

If all four assessment components are scored, the exact module total is at least 85/100, all six project gates are Met, all nine mastery items and all 17 lesson outcomes are independently verified, and no critical factual or safety error remains, the module may be recorded as mastered under this proposed curriculum contract. Otherwise record the relevant pending or remediation disposition. An inaccessible public target, honestly documented, does not justify unsafe access and does not permit an unperformed required test to be declared complete.

The educational module ends here. Curriculum file development completion, project acceptance, learner mastery and any formal curriculum freeze are distinct states. Complete the journal handoff only on the basis of actual reviewed learner evidence. Continue to subsequent curriculum work only when the applicable readiness requirements and learning order have been established.
