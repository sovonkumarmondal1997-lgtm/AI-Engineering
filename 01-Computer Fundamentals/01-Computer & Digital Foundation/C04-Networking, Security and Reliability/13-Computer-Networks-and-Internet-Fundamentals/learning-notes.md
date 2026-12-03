# 13 — Computer Networks and Internet Fundamentals: Learning Notes

## 1. Purpose and location

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| Current file | `learning-notes.md` |

This is your private, ongoing learning journal. Start it after the module `README.md` and maintain it throughout the 17 lessons, guided laboratory, independent laboratory, project and final review. Its purpose is to help you explain concepts in your own words, verify predictions, correct misconceptions, and demonstrate progress with honest evidence.

This is **not** a second textbook, a completed answer key, a lab manual or a replacement for the module's assessment files. All blank fields are for your own work. No exercise, practical run, review or mastery is marked completed in advance. Worked records are explicitly synthetic and must never be submitted as your actual results.

## 2. Initialize your learning journal

Fill this section in privately. Do not include personal identifiers or machine-specific identifiers.

| Field | Your entry |
|---|---|
| Study start date | Pending |
| Timezone | Pending |
| Learning objective in your own words | Pending |
| Operating system and shell (if known) | Pending |
| Private workspace available? | Pending |
| Tools already available (name/version only, if known) | Pending |
| Authorized local environment available? | Pending |
| Public exercise permission | Not yet established |
| Prerequisites to revisit | Pending |

### 2.1 Readiness check

Answer first without notes. Use the module README to check your reasoning. If theory readiness is incomplete, revisit the relevant prerequisite. Command-based work requires its own readiness and authorization checks.

| Readiness task | My answer or evidence | Gap / next step |
|---|---|---|
| Explain client and server roles. | | |
| Explain what an OS process is. | | |
| State bits per byte and explain binary place value using `1010`. | | |
| Explain an interface as a boundary. | | |
| Open an ordinary terminal and identify the working directory without recording personal paths. | | |
| Run an authorized read-only command and interpret its output. | | |
| Explain how to stop your own foreground process and save redacted evidence. Demonstrate only in an approved context. | | |

Theory readiness: Pending. Practical readiness: Pending. No elevated privileges, new installations or public requests are needed to initialize this journal.

## 3. How to study and record a lesson

1. **Predict:** Before reading, write what you think the mechanism does or how an example will behave. Mark uncertainty rather than guessing confidently.
2. **Learn:** Read the corresponding lesson; identify its key terms, mechanism, purpose and boundaries. Avoid copying paragraphs.
3. **Explain:** Close the lesson and reconstruct the idea in your own words. Draw a simple diagram or show a calculation where relevant.
4. **Practise:** Complete the permitted guided activity, then attempt a different independent example. A paper exercise is sufficient when the lesson does not require execution.
5. **Verify:** Compare your prediction with the actual evidence or worked solution. Write what the result establishes and what it does not establish.
6. **Correct:** Record each meaningful misunderstanding in the misconception register, explain the correction and recheck with a new example.
7. **Assess:** Answer the mastery prompt without notes. If you cannot explain the mechanism and limits independently, keep the gap open.

Aim for a concise entry, typically a few sentences plus one sketch or worksheet. Expand only when needed for a difficult topic. Record additional attempts under the same lesson with new dates instead of replacing prior mistakes. The suggested time budget in the README is adjustable by mastery.

### 3.1 Evidence labels

| Label | Meaning | Example |
|---|---|---|
| O — Observed | Directly recorded from your authorized environment or an actual assessment you performed. State the method and exact scope. | Your own fixture listener is listed at a loopback endpoint. |
| I — Inferred | A conclusion or hypothesis derived from evidence and reasoning, not directly measured. | A missing listener is a possible explanation for a connection failure. |
| S — Synthetic | An invented example, expected result, paper scenario or supplied simulated evidence used for practice. | An illustrative 404 response and exit code. |
| U — Unavailable | Evidence could not be obtained, was not attempted, or is not applicable. State which and why. | Public access not authorized; no request made. |

For a mixed record, label each statement separately (e.g., O for a tool result and I for the interpretation). A supplied real diagnostic record must be identified as supplied, not personally observed. Reused evidence retains its origin and label; add `reused` and its original entry ID. A prediction is not an observation. A synthetic calculation can be correct without being a live measurement. No output is expected to be identical on every platform.

### 3.2 Record status and confidence separately

Use `Not started`, `In progress`, `Needs remediation`, `Blocked/pending evidence`, or `Ready for mastery review`. These are journal tracking labels, not substitutes for the final assessment. Record confidence as low, medium or high and explain why. High confidence is not proof; missing practical evidence remains missing even if you understand the theory.

## 4. Privacy and practical safety

Keep the journal in a private writable notes area, separate from the synthetic fixture directory. Do not put it in a public repository or a directory served by a local web server. No actual credentials, tokens, passwords, cookie values, personal paths, device names, MAC addresses, real assigned IP addresses, internal hostnames or unrelated diagnostic details belong in this journal. Explicit loopback addresses and invented documentation examples are acceptable. Before sharing, review text, diagrams, command arguments, output snippets and any screenshots for identifying details. Preserve only the minimum evidence necessary to explain the result; never paste a complete diagnostic dump.

Use placeholders consistently: `local-interface-A`, `gateway-present`, `[redacted-address]`, `[redacted-hostname]`. If removing a field affects interpretation, note that limitation. Do not copy raw logs into the journal and redact them later. Keep any authorized necessary raw evidence separately under the applicable access and retention rules, not in a publicly shared file.

Follow the original lab scope: authorized workstation, read-only inspection, explicit IPv4 loopback binding for your own temporary synthetic fixture, no unrelated files or processes, no scanning or packet capture, no configuration changes, no new tools or paid services. Stop if permission, safe bind verification or tooling is missing. Never bypass certificate checks or required proxy/egress rules. The public activity is conditional and limited to the roadmap's approved example-domain request and DNS lookup; do not contact other endpoints or repeatedly retry. Never change settings to obtain a preferred result. Stop only your own process and record cleanup. Use the lab instructions for the actual platform-specific commands and bounds; this journal does not authorize an additional test.

## 5. Reusable entry templates

### 5.1 Lesson or activity journal entry

Use this template once per theory file and each practical activity. The indexed sections below already provide the required places to start. For a revisit, keep the original entry and add a dated copy of the relevant fields.

```text
Entry ID:
Lesson/path:
Date and environment (redacted):
Status:
Concept in my own words (what, why, mechanism, use):
Diagram or worked example (show reasoning and assumptions):
Prediction and observed result (if applicable; keep separate):
Evidence type: O / I / S / U (per statement if mixed)
What the evidence establishes / does not establish:
Confusion or incorrect assumption:
Correction and source ID:
Mastery answer and remaining gap:
Confidence and reason:
Next safe step / reassessment date:
```

The `Correction and source ID` field is a blank learner field for a correction and, if needed, its identifier in your separate reference record. Keep the supporting reference details outside this educational file; do not paste research URLs, quotations or verification logs here. If no reference identifier is available, record that fact rather than inventing one. If no misconception has yet been identified, write `none identified yet` instead of declaring the topic error-free.

### 5.2 Practical observation record

Use one record per meaningful observation. Record the tool version where relevant, the native exit status immediately after the command (if available), and the protocol result separately. Use the OS-appropriate syntax given in the lab. Do not record secrets or identifiers in commands. Redaction must not turn a command into something you execute literally.

| Field | Your entry |
|---|---|
| Observation ID and parent activity ID | |
| Date, time and timezone | |
| OS, shell, tool/version (redacted) | |
| Authorization and scope | |
| Command or procedure (redacted) | |
| Predicted result and why | |
| Actual result / response status (minimum necessary) | |
| Native exit status (or unavailable / N/A) | |
| Evidence label and origin (new / reused / supplied) | |
| Interpretation and alternative explanation | |
| Confidence and reason | |
| Next safe step or blocked reason | |
| Cleanup status (if applicable) | |

If you cannot use a tool, record `U`, the reason and what alternative learning activity was completed. If you use a browser in place of curl, do not claim curl timing or exit-code evidence. Tool availability is separate from network availability.

### 5.3 Calculation record

Record: question → given values and units → formula → substitution → unit conversion → result → sanity check → limitations. Label worked values as S unless they come from an actual authorized measurement (then record the observation ID and use I for a derived estimate). Do not silently treat MB and MiB as equivalent.

**Worked example (S, invented):** 6 MB of useful data takes 3 s. Average useful-data rate = 6 MB / 3 s = 2 MB/s = 16 Mbit/s, using decimal units and eight bits per byte. Check: 2 MB/s × 3 s = 6 MB. This does not establish the link's rated capacity, loss rate or the cause of any delay. Independent task: calculate the rate for a different transfer size and duration before checking your answer.

## 6. Theory lesson journal — 17 entries

Complete the following entries in the original lesson order. The prompts are memory cues, not additional curriculum requirements. Do not complete a later lesson merely because its journal entry is visible. Record the full answer in the corresponding entry and use the misconception register for longer corrections.


### 01. `01-networks-lan-wan-and-internet.md`

**Entry ID:** L01 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw a local printer path and a remote web-service path. Label endpoints, links and intermediate systems.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do LAN, WAN, Internet and Web differ? What can remain usable during an Internet outage?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 02. `02-ethernet-wifi-network-interface-and-mac-address.md`

**Entry ID:** L02 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Sketch physical and virtual NICs, Ethernet/Wi-Fi links and a local frame. Use invented identifiers only.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do link association, MAC addresses and IP configuration differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 03. `03-switches-routers-and-access-points.md`

**Entry ID:** L03 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw two hosts through a switch, a wireless host through an access point, and a router joining two networks.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — Which role forwards by local link address, which by destination IP, and which provides wireless access?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 04. `04-tcp-ip-layer-model-and-data-encapsulation.md`

**Entry ID:** L04 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Sketch conceptual nested application, transport, IP and link data; show receiver processing.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — Which layer handles each identifier? Why need an application message not correspond to one packet?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 05. `05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md`

**Entry ID:** L05 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Work a new IPv4 /24 or /26 prefix exercise and an IPv6 /64 comparison; show the steps.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do address length, prefix length and subnet membership differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 06. `06-private-public-ip-addresses-loopback-and-localhost.md`

**Entry ID:** L06 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Classify synthetic private, loopback, documentation and other example addresses; sketch local-only service binding.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — Why are localhost, explicit IPv4 loopback and wildcard binding not interchangeable?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 07. `07-default-gateway-routing-and-nat.md`

**Entry ID:** L07 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw on-link and off-link delivery; use a paper routing-table example and a synthetic NAT mapping.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do next-hop selection, link-address resolution, NAT and firewall policy differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 08. `08-dhcp-and-network-configuration.md`

**Entry ID:** L08 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw DHCPv4 initial acquisition and annotate a synthetic lease; contrast IPv6 configuration conceptually.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — What do address/prefix, router and resolver information enable? How does IPv6 learn a default router?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 09. `09-dns-resolution-and-hostnames.md`

**Entry ID:** L09 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw a cache-hit and cache-miss name lookup; distinguish lookup outcome from connection outcome.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — What is the difference between a recursive resolver and an authoritative server, and between a timeout and NXDOMAIN?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 10. `10-tcp-udp-connections-and-reliability.md`

**Entry ID:** L10 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw a TCP byte-stream example and a UDP datagram example with a missing piece of data.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — Which guarantees are supplied by transport and which remain the application’s responsibility?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 11. `11-ports-sockets-and-listening-services.md`

**Entry ID:** L11 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Sketch a loopback listener and two client connections with different synthetic client ports.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do a port, socket, listener and established connection differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 12. `12-http-requests-responses-and-status-codes.md`

**Entry ID:** L12 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Sketch a GET and response; compare a synthetic 200 and 404 with a connection failure.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — What does each HTTP response establish, and what is still unknown?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 13. `13-https-tls-certificates-and-encryption-in-transit.md`

**Entry ID:** L13 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Annotate a conceptual HTTPS path with TLS endpoints, identity checks and possible termination at a proxy.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — What does TLS protect in transit? Why must certificate errors not be bypassed?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 14. `14-latency-bandwidth-throughput-packet-loss-and-timeouts.md`

**Entry ID:** L14 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Solve two new rate/time problems with explicit decimal or binary units. Label assumptions and timing boundaries.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do latency, bandwidth, throughput, loss and timeouts differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 15. `15-firewalls-proxies-and-vpn-awareness.md`

**Entry ID:** L15 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw firewall, forward proxy, reverse proxy and VPN roles in separate diagrams. Mark trust boundaries.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — What does each control do, and what does it not guarantee?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 16. `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md`

**Entry ID:** L16 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Build a tool-selection table for local configuration, name lookup, ICMP, listeners and HTTP; use the lab matrix for actual commands.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — How do tool availability, exit status, protocol results and network symptoms differ?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


### 17. `17-tcp-handshake-flow-control-and-congestion-control-intuition.md`

**Entry ID:** L17 · **Date/environment (redacted):** Pending · **Status:** Not started

- Concept in my own words (what, why, mechanism, use):
- Diagram or worked example — Draw the TCP handshake using invented sequence numbers; compare receiver-window and congestion-window scenarios.
- Prediction and observed result (if applicable; distinguish expected from actual):
- Evidence type (O / I / S / U) and what it establishes / does not establish:
- Confusion or incorrect assumption:
- Correction and source ID (if applicable):
- Mastery prompt — Why are flow control and congestion control different? What does an ACK not prove?
- My closed-notes mastery answer and remaining gap:
- Confidence, next safe step and reassessment date:


## 7. Worked journal examples — synthetic only

These short examples demonstrate the recording method. They are not answers you have produced and must not count as learner evidence.

### 7.1 Concept and misconception example (S)

| Field | Illustrative entry |
|---|---|
| Lesson | `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md` |
| Concept | A ping test and an HTTP request observe different protocol behavior. |
| Initial prediction | If ICMP receives no reply, a web service must be down. |
| Synthetic scenario | ICMP receives no reply; a verified HTTPS request receives an HTTP response. |
| Evidence label | S for both invented outcomes; no test performed. |
| Corrected reasoning | ICMP can be filtered or unanswered while HTTPS works. The HTTP response establishes a response from some HTTP component, not the exact origin's availability or business correctness. |
| What remains unknown | Why ICMP received no reply; actual path, policy and responding component. |
| Reassessment | Explain the reverse scenario: an ICMP reply is received but an HTTP request fails. |

This example does not authorize a public ping or additional HTTPS request. Use a paper scenario for the reassessment.

### 7.2 Diagram and inference example (S)

```text
Conceptual local request — synthetic, same network namespace

Client process --> OS loopback path --> Temporary server process
Client process <-- HTTP response    <-- Temporary server process

No physical LAN hop is required for this explicit loopback path.
```

If a real learner later observes a successful loopback HTTP response, that response is O; the internal packet progression drawn from the protocol model is I unless directly observed by an authorized method. Packet capture is outside this module's scope. Do not present this diagram as a measured trace.

### 7.3 Response status and tool exit example (S)

| Synthetic case | HTTP response | curl exit status | Reasoning |
|---|---|---|---|
| Local fixture returns expected marker | 200 | 0 | HTTP transfer reported success; check body separately. |
| Missing fixture file, without curl HTTP-error failure option | 404 | 0 | HTTP error status and successful transfer can coexist. |
| Own fixture stopped, connection refused | No HTTP response | 7 | In this scenario, connection establishment failed. |

All three rows are invented. Actual status, exit code and symptoms depend on the installed tool, options and environment. A stopped listener does not guarantee a specific error under every policy. The displayed curl status `000`, if encountered, means no HTTP status was received; it is not an HTTP server status. Record actual output rather than replacing it with these values.

## 8. Laboratory and project journal

Before practical work, read the applicable lab and project README and project acceptance criteria, in the order established in the module roadmap. The records below complement, not replace, the detailed lab and project instructions. Make one observation record for each step actually undertaken; use U for blocked or not applicable steps. Do not execute a new test solely to fill a blank.

### 8.1 Admission and preparation

- Activity ID: PREP-01; files: `Labs/README.md`, `Projects/README.md`, `Projects/project-acceptance-criteria.md`.
- Date/environment (redacted):
- Concept in my own words (why authorization, minimum evidence, safe bind and cleanup matter):
- Diagram or worked example (scope boundary on paper):
- Prediction and observed readiness result, evidence type:
- Confusion, correction and source ID:
- Mastery answer and remaining gap:

| Admission requirement | Result / reason |
|---|---|
| Authorized workstation and private workspace | Pending |
| Same host/network namespace for local server and client | Pending |
| Existing supported tools or authorized alternative | Pending |
| New synthetic-only fixture folder and separate notes area | Pending |
| Public permission and approved egress policy established | Pending |
| Know how to stop own foreground process and confirm cleanup | Pending |
| Reviewed lab scope and project acceptance before execution | Pending |

### 8.2 Guided laboratory

**Activity ID:** LAB-G · **Path:** `Labs/01-trace-a-localhost-and-public-test-request-guided-lab.md`

- Date/environment (redacted), status and authorization:
- Concept in my own words and purpose of both traces:
- Diagram or worked example (local and remote paths with O/I/S/U labels):
- Prediction, actual result and evidence types (see observation records):
- Confusion, correction and source ID:
- Mastery answer and remaining gap:

| Planned observation | Prediction | Actual / evidence ID | Label / limitation |
|---|---|---|---|
| Local interface and route configuration (redacted) | | | |
| Bounded loopback ICMP, if permitted | | | |
| Synthetic fixture setup and own loopback listener verification | | | |
| Local request and expected-marker comparison | | | |
| Missing-resource response and native exit status | | | |
| Local timing fields, where supported | | | |
| Own process stop, listener cleanup and permitted stopped-listener check | | | |
| Approved public DNS lookup (conditional) | | | |
| Approved bounded HTTPS attempt (conditional) | | | |
| Final cleanup | | | |

Record a separate observation using §5.2 for each item actually attempted. If the port is unexpectedly owned by another process, do not probe it. Public access not attempted is pending, not a successful live test. Compare the results against the lab requirements, not the synthetic example above.

### 8.3 Independent laboratory

**Activity ID:** LAB-I · **Path:** `Labs/02-independent-practice-and-evidence.md`

- Date/environment (redacted), status and authorization:
- Concept in my own words and reasoning without copying LAB-G:
- New fixture and permitted alternate port (record only safe synthetic details):
- Diagram or worked example (two paths, two rate calculations):
- Predictions recorded before execution:
- Observations (at least six meaningful entries, including explicit blocked/not-applicable labels when relevant):
- Three failure interpretations with alternatives and confidence:
- Confusion, correction and source ID:
- Mastery answer and remaining gap:
- Cleanup evidence and next safe step:

| Observation ID | Predicted | Actual / evidence type | Alternative explanation / confidence |
|---|---|---|---|
| LAB-I-01 | | | |
| LAB-I-02 | | | |
| LAB-I-03 | | | |
| LAB-I-04 | | | |
| LAB-I-05 | | | |
| LAB-I-06 | | | |

Reused public evidence must retain its original LAB-G observation ID and be marked reused, not independently obtained. A fresh public run requires separate authorization under the lab limits. Do not create public failure traffic. Use synthetic failure cases for reasoning. Add more rows if needed; six entries are not a substitute for the lab's required deliverables.

### 8.4 Practical project

**Activity ID:** PROJ-01 · **Path:** `Projects/01-trace-a-localhost-and-public-test-request.md`

- Date/environment (redacted), status and authorization:
- Problem and concept in my own words:
- Diagram or worked example:
- Prediction, actual results and evidence types:
- Confusion, correction and source ID:
- Mastery answer and remaining gap:

Maintain a concise evidence index for the network request investigation dossier. The dossier itself and its detailed scoring belong to the project, not this journal.

| Dossier section | Evidence ID / status | Gap or next step |
|---|---|---|
| Scope, authorization and environment | | |
| Topology and protocol layers | | |
| Address/prefix worksheet | | |
| Command and observation table | | |
| Local success, error and cleanup | | |
| Public resolution/HTTPS or pending reason | | |
| Timing worksheet | | |
| Failure decision table | | |
| Privacy, safety and limitations | | |
| Self-assessment against acceptance criteria | | |

### 8.5 Formative and final assessment notes

| Original file | Date / attempt | Evidence / result | Gap / reassessment |
|---|---|---|---|
| `practice-questions.md` | | | |
| `module-review-and-mastery-check.md` | | | |

Record only assessment outcomes and corrections here. Use new closed-notes examples for rechecks. The roadmap's proposed 85/100 targets and mandatory gates are assessed in the appropriate project and mastery documents. A filled-in journal does not award points, establish live execution or grant mastery. An unattempted required public exercise remains pending even if paper reasoning is correct.

## 9. Misconception and remediation register

Add a row each time verification reveals a meaningful incorrect assumption. Preserve the initial explanation, explain the corrected mechanism, and retest with a different example. A correction is closed only after you can independently explain why the original reasoning was wrong. Do not erase an unresolved gap to make progress look better.

| ID | Lesson/activity | Initial assumption | Evidence or counterexample (label) | Correction / source ID if applicable | New mastery test / result | Status |
|---|---|---|---|---|---|---|
| EX-S (illustrative only) | L16 | Ping failure means server down | S: HTTPS responds while ICMP does not | ICMP and HTTP evidence have distinct scope; filtering is one possible explanation | Explain why ping success does not prove HTTP availability; not yet attempted | Example only |
| M01 | | | | | | Open when filled |

For remediation, return to earlier concepts as appropriate: address reasoning → number representation and lessons 05–07; layer and connectivity reasoning → lessons 03–04 and 09–13; measurement → units and lesson 14; sockets and tools → OS/runtime prerequisites and lessons 11/16; safety issues → stop activity and revisit lab admission before execution. This is a routing aid, not a mandatory new study order.

## 10. Progress, glossary and handoff

### 10.1 Progress snapshot

Update after every lesson or practical review. Count only entries with the stated evidence and independently verified understanding. A blocked attempt is not a passed attempt.

| Progress item | Current learner status |
|---|---|
| Theory entries with independent mastery answers | 0 / 17 (initial journal) |
| Guided laboratory | Not started |
| Independent laboratory | Not started |
| Project dossier | Not started |
| Required live public evidence | Pending |
| Open misconceptions | Not yet assessed |
| Formative questions | Not started |
| Final mastery assessment | Not started |

Use the 17 individual entries as the detailed tracker. Recalculate the numerator from actual verified entries after each review. No learner assessment has been performed in this initial template.

### 10.2 Personal glossary

Record only terms you can explain. Add a contrast or example rather than copying definitions.

| Term | My own definition | Example or contrast | Lesson ID | Recheck needed? |
|---|---|---|---|---|
| | | | | |

### 10.3 End-of-module self-review

- [ ] I have one dated entry per theory lesson and each practical activity, including blocked entries where appropriate.
- [ ] I can redraw the local and remote request paths and distinguish observations from inferences.
- [ ] My calculations include units and checks.
- [ ] My practical evidence distinguishes predictions, actual results, hypothetical examples and unavailable results.
- [ ] I can explain at least three distinct failure classes and what remains unknown.
- [ ] I corrected and independently reassessed misconceptions; remaining gaps are explicit.
- [ ] I reviewed evidence for sensitive information and recorded actual cleanup.
- [ ] I completed or explicitly marked pending each required lab and project gate, without substituting synthetic evidence for live work.
- [ ] I completed the separate module mastery assessment before claiming mastery.

**Remaining gaps / unresolved requirements:**

**Concepts to carry into computer security, virtualization, performance engineering and Linux networking:**

**Next authorized learning step:** Study `01-networks-lan-wan-and-internet.md` after theory readiness is established and its educational content is available. Follow the module's original learning order. Keep this journal editable for your own learning entries; changes to the approved instructional template are separate from filling in your observations.

