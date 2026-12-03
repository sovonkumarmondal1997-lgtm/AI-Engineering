# Project charter — Network request investigation dossier

| Curriculum field | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Projects/README.md` |
| Role | Project charter, preparation and deliverable orientation |
| Learning level | Beginner — integrated foundational practice |
| Journal activities | `PREP-01` (preparation), `PROJ-01` (project) |

**Central question:** How can I use a small, reproducible investigation to determine what a network request did, distinguish failure layers, and communicate an evidence-based conclusion without exposing private information or changing infrastructure?

**Project deliverable:** A network request investigation dossier, with private supporting notes and a redacted shareable report. The deliverable is not a deployed application, a production network or a running service.

**Study method:** Read the charter → review the acceptance criteria → complete the guided and independent laboratories → plan and predict → perform admitted project observations → interpret and document → verify cleanup → assess and explain independently.

**Time box:** 2–4 hours after the laboratories, excluding waiting for authorization or remediation of unavailable prerequisites. No paid cloud services, new software, API subscription or hardware purchases are required. This file is a preparation document. Do not start live activities on the strength of this README alone.

## 1. Project mission and business problem

Imagine that an engineer reports: "My AI API client cannot obtain a response. Is the model broken?" A failure to receive a useful answer may occur before a request ever reaches an AI model. A missing network configuration, name-resolution failure, unusable route, blocked connection, unavailable listener, certificate identity failure, HTTP error or application problem can produce superficially similar symptoms. A successful connection is not equivalent to a successful business operation.

An engineer must first establish the boundaries of the problem. The question is not simply whether the Internet works, but whether an authorized client can communicate with a particular service, using the expected protocol and endpoint, under known conditions. Evidence should indicate which boundary was reached and which remains uncertain.

This project reproduces that reasoning without contacting a real AI API. You use two small traces:

- A temporary, synthetic HTTP fixture on your own workstation's explicit IPv4 loopback address. This isolates a known local service and permits controlled success, missing-resource and stopped-listener comparisons.
- A limited, authorized DNS and verified HTTPS attempt involving the documentation domain `example.com`, or admissible public evidence from the laboratories. This introduces naming, external routing and identity-validation considerations without requiring an AI account or a paid endpoint. If live public access is unavailable, you can complete a synthetic reasoning checkpoint, but live verification remains pending.

The local fixture is a teaching substitute for an application endpoint, not a model inference server. The documentation site is not an AI API, a guaranteed health-check service or a production dependency. Do not interpret the project as a test of an actual model, vendor API, authentication flow, Internet provider or enterprise network.

### 1.1 Why a dossier rather than an application?

A dossier is an organized collection of the investigation's scope, predictions, observations, calculations, diagrams, interpretations, limitations and verification status. Its value is not the number of commands executed. Its value is that a reviewer can follow your reasoning, reproduce the safe local experiment, and identify exactly where uncertainty remains.

| Engineering question | What this project provides |
|---|---|
| Can the client reach a controlled local service? | Evidence of the selected loopback listener and bounded requests |
| Can an HTTP error be distinguished from a connection failure? | Existing resource, missing resource and post-stop comparison |
| Is public naming equivalent to public service availability? | Separately identified DNS and HTTPS evidence, subject to authorization |
| Is the HTTPS peer identity checked? | A normally verified attempt or a documented verification failure, never a bypass |
| What does the client measure about performance? | Timing fields, two payload-per-operation rates, units and limitations |
| Can someone review the result safely? | Reproducible commands, redacted data, traceable evidence and cleanup |

This is a foundational diagnostic project. Later engineering modules can extend the method into distributed tracing, service health monitoring, reliability engineering, deployment and incident response. Those systems are not implemented here.

## 2. Learning outcomes and success definition

By the end of the project, you should be able to:

1. Define a narrow, authorized investigation scope and identify the environment in which the client and server operate.
2. Explain the four-layer TCP/IP teaching model and map application messages, transport endpoints, IP addresses and link-layer delivery to the two request paths.
3. Distinguish physical and logical interfaces, MAC and IP addresses, address scope, subnet membership, gateways and next-hop delivery.
4. Explain how configuration, DHCP, routing, NAT and name resolution contribute to communication without treating those mechanisms as directly observed merely because a request succeeds.
5. Establish and verify an actual loopback-only TCP listener owned by your fixture, then compare HTTP success, HTTP error and connection failure after shutdown.
6. Interpret an admissible public DNS lookup and HTTPS attempt, or state precisely why live evidence is missing. Explain TLS identity validation and trust boundaries.
7. Calculate two rates using explicit units and interpret timing, latency, packet loss and timeouts without unsupported causal claims.
8. Distinguish TCP and UDP, receiver flow control and congestion control, and the functions of firewalls, proxies and VPNs.
9. Record independently defensible observations, preserve provenance, redact private information and verify cleanup.
10. Explain the completed dossier in your own words, identify remaining gaps and assess it against the separate acceptance criteria.

**Success is conditional on evidence and safety, not on obtaining a particular public HTTP status.** The controlled local fixture should demonstrate the planned outcomes and verified cleanup. An admitted public attempt that genuinely fails can still support the diagnostic objective if the failure is accurately documented and explained. An unattempted public operation is not a live result. A high numerical score, a correct synthetic calculation or a polished report does not override mandatory gates.

## 3. Prerequisites, document roles and study order

### 3.1 Curriculum readiness

Review the module's `../README.md`, `../learning-notes.md`, and all seventeen theory lessons. Review the original module 00 safe-lab guidance and module 11 terminal/shell guidance if supplied. If a required safety document is unavailable, do not invent its contents; record the gap and resolve it before the affected formal activity.

| Prior lessons | Capability to bring into the project |
|---|---|
| 01–04 | Draw networks and devices; identify layers, frames, IP packets and transport units |
| 05–08 | Classify addresses, calculate a prefix, explain routing, NAT and DHCP |
| 09 | Distinguish application name resolution, DNS queries, answers and failures |
| 10–11 | Distinguish TCP streams and UDP datagrams, binding, listening and connection endpoints |
| 12–13 | Interpret requests, response status, TLS protection and identity verification |
| 14–15 | Explain latency, rate, packet loss, timeout, firewall, proxy and VPN boundaries |
| 16–17 | Select appropriate read-only tools, explain the handshake and distinguish flow from congestion control |

Do not rewrite these lessons into the dossier. Apply their concepts to evidence. When a gap is identified, revisit the relevant lesson and test your understanding with a different example before proceeding.

### 3.2 Original project structure and responsibilities

```text
Projects/
├── 01-trace-a-localhost-and-public-test-request.md
├── README.md
└── project-acceptance-criteria.md
```

| Document | Responsibility |
|---|---|
| `README.md` (this file) | Charter, project boundaries, preparation, milestones, evidence and report structure |
| `project-acceptance-criteria.md` | Scoring, evidence requirements, safety veto, mandatory gates, review and reassessment |
| `01-trace-a-localhost-and-public-test-request.md` | Detailed project execution, investigation assignments and dossier assembly |
| `../Labs/README.md` | Practical environment, tool admission and common safety/evidence standards |
| `../Labs/01-trace-a-localhost-and-public-test-request-guided-lab.md` | Guided rehearsal of the two traces |
| `../Labs/02-independent-practice-and-evidence.md` | Fresh local investigation, independent predictions and public evidence lineage |
| `../learning-notes.md` | Private journal entries and concise evidence index |
| `../practice-questions.md` | Formative assessment after project work |
| `../module-review-and-mastery-check.md` | Final module-level mastery review |

The file tree is unchanged. The proposed dossier headings later in this README are sections in your report, not additional mandatory curriculum files. A private temporary fixture or a private evidence note used during a practical exercise is not a new curriculum requirement. Use your existing editor; the report may be one redacted Markdown document within your authorized private workspace.

### 3.3 Study order is not the same as file development order

```text
Theory 01–17
      |
      v
Labs/README + Projects/README + project acceptance criteria
      |    preparation and admission, not project execution
      v
LAB-G guided investigation
      |
      v
LAB-I independent investigation
      |
      v
PROJ-01 project execution and dossier
      |
      v
Practice questions and module mastery review
```

Read the preparation documents and the acceptance contract before formal laboratory activities, as required by the module study order. The final project itself follows the laboratories. If the acceptance or execution file has not yet been supplied, work on paper preparation only; do not assume an unseen rubric has been approved. A paper readiness check may identify a gap, but it does not establish live mastery.

### 3.4 Readiness questions — answer without notes

1. Why does a client using `127.0.0.1` not need an external DNS query or a physical LAN hop for the specified local fixture?
2. Why do a port number, a listening socket and an established connection describe different things?
3. How do you distinguish an on-link destination from one requiring a next hop?
4. Why can a DNS answer be valid while the HTTPS operation fails?
5. What is the distinction between an HTTP 404 response and a curl connection error?
6. Why must certificate verification remain enabled even when you only want to diagnose a service?
7. Why can ICMP fail while HTTP succeeds?
8. What is the difference between a rate calculated from body bytes and operation duration and the capacity of a network link?
9. What do the receiver window and congestion window constrain?
10. What evidence would prove you stopped your own listener, rather than merely closed your terminal?

**Answer cues (consult after attempting):** (1) numeric loopback and local kernel delivery in one networking context; (2) identifier, waiting endpoint and specific connection respectively; (3) applicable routes and prefixes, not just address appearance; (4) name resolution does not prove routing, transport, TLS or HTTP; (5) HTTP component responded versus no established connection in the controlled scenario; (6) identity and trust are part of secure communication; (7) distinct protocol/policy behavior; (8) the former includes client setup/waiting and payload only, not wire capacity; (9) receiver buffer availability versus path-related sending constraint; (10) verify own process stop and exact listening endpoint absence, with an admitted post-stop check where safe. Review weak areas before project admission.

## 4. Scope, authorization and non-negotiable boundaries

The project is deliberately small. No real customer, company, production or third-party network investigation is authorized by this curriculum. Permission to use a workstation does not automatically authorize public network traffic. Establish both scopes separately and honor all applicable policies.

| In scope | Out of scope |
|---|---|
| Read-only local interface, route and socket inspection | Changing addresses, adapters, routing, DHCP, DNS, VPN, firewall, proxy or certificate trust |
| Two loopback ICMP requests if permitted | Pinging gateways or public hosts, scanning ports or IP ranges, traceroute or packet capture |
| Own temporary IPv4 loopback HTTP fixture on a permitted unused high port | Wildcard/LAN binding, tunnels, port forwarding, exposing services or serving existing directories |
| Requests only to the designated fixture's existing and intentionally absent resource | Probing another listener, unrelated local service, router admin page or public failure endpoint |
| Admissible public evidence reuse or an individually authorized bounded request to `example.com` | Alternate public targets, arbitrary redirects, deliberate public failures, forced resolver/address changes or load tests |
| Existing trusted tools, ordinary user permissions | Installing software, obtaining admin privileges, using paid services, credentials or external accounts |
| Minimal private notes and redacted report | Full network inventory, private topology, credentials, unrelated process output or sensitive screenshots |

### 4.1 Local safety contract

Use the same authorized host/network namespace for the server, client and listener inspection. WSL, virtual machines and containers may have different loopback contexts; do not bridge them or forward ports to make the experiment work. A loopback listener can still be reachable by other local processes in its context. Therefore, serve only a new empty private fixture folder containing the single synthetic file. Do not serve your home folder, repository, downloaded files, other evidence files or symbolic links. Keep notes and curl output outside the served folder.

Reuse the lab's safe fixture pattern and synthetic-only content; a new empty fixture directory for a new run is preferred to reopening a directory with unknown contents. The guided lab uses port 8765 by default; the independent lab selects a different permitted unused high port. The final project records its actual chosen port and uses it consistently. The exact fixture values are decided in the project plan, not dictated by a new port convention in this charter. Inspect the port first; the inspection is advisory and the bind can still fail. If another process owns the port, do not contact or stop it. Choose another allowed unused port only according to the lab procedure, or stop.

Use one trusted installed Python interpreter or an authorized mentor-provided equivalent. Bind only to `127.0.0.1`, keep your own process under your control in a foreground terminal and confirm the precise listening address, port and ownership before any request. If you cannot establish these facts, stop your fixture and mark the live check pending. Never stop another person's process, enable extra privileges or modify the security policy. The server is temporary development tooling, not a hardened service.

Local curl settings may isolate the known numeric loopback fixture from accidental user configuration or proxy routing only when policy permits. The lab's local-only `--disable` (first option) and `--noproxy '*'` pattern must never be transferred to public requests to circumvent approved controls. If your environment forbids the necessary local procedure, use the paper checkpoint and request a permitted alternative.

### 4.2 Public safety contract and evidence reuse

Default to reviewing existing admissible LAB-G or LAB-I public evidence rather than making additional network requests simply because a new curriculum phase begins. Preserve the original observation ID, timestamp, scope, outcome and evidence classification. Reinterpret the evidence independently for the project. A reused record does not become a fresh observation. If the acceptance criteria or mentor require fresh public evidence, or existing evidence is insufficient, a new run is conditional on separate explicit authorization and the same laboratory limits. This is a conservative planning rule, not a waiver of the project's live-evidence requirement.

For a separately admitted run, the budget is one ordinary A-record query invocation using the already configured resolver and one small HTTPS GET to `https://example.com/`. Do not run both DNS utilities for comparison, intentionally produce public failures, repeat attempts, follow redirects, upload data, send secrets, use custom resolvers or force a specific destination IP. A single invocation can entail multiple underlying protocol exchanges; the budget is not a claim about packet counts. Check name-suffix behavior, tool defaults and approved resolver/egress/trust configuration before running it. If a query is denied or scope becomes uncertain, stop. An ordinary technical failure does not authorize bypass or automatic retry.

Follow the guided/independent laboratory limits: public curl connect timeout 5 seconds, operation maximum 15 seconds, requested download limit 65,536 bytes (64 KiB), no redirect following or retries, and normal certificate/service identity verification. Confirm the installed tool can meet the limits and preserve approved proxy and trust settings. The curl size limit is not an exact cap on all wire bytes. Before curl 8.4.0, unknown-size transfers were not constrained by the option during download; newer versions can abort as the threshold is reached. If required restrictions cannot be met, mark the operation pending. Do not compensate with a separate HEAD request, new installation, certificate override or alternate domain.

The documentation domain's service is best effort. A real admitted failure can be recorded and interpreted; a successful response is not guaranteed. Public response content is untrusted: do not execute or render it as part of the project, and keep only minimal metadata in the dossier. A certificate error is a stop condition for that operation, not a reason to weaken verification. Lack of permission or necessary tooling leaves required public live experience pending. Use only synthetic failure scenarios when analyzing alternatives.

## 5. Logical investigation architecture

### 5.1 Trace A — controlled localhost HTTP

```text
Authorized workstation / one networking context
+----------------------------------------------------------------+
| Client terminal B                Own foreground server A       |
| curl GET /index.html             synthetic-only fixture        |
| application                       application                 |
|    |                                    ^                      |
| TCP client socket               accepted TCP socket            |
|    |                                    ^                      |
|    +---- local kernel / IPv4 loopback --+                      |
|                             listener: 127.0.0.1:<port>         |
+----------------------------------------------------------------+
     Request ->                                      <- Response
     No ordinary physical LAN transmission or external gateway
```

This is a conceptual model, not a captured packet trace. The listener and the response fields become observed only when the appropriate commands actually establish them. The kernel delivery and TCP exchange are inferred mechanisms. The local service uses plain HTTP, no TLS phase; a numeric IPv4 address avoids ordinary hostname resolution and the IPv4/IPv6 ambiguity of a name such as `localhost`. The server's accepted sockets are distinct from its listening socket. An ephemeral client port may be present but is unknown unless actually observed.

Record the listener before requests, the status and marker for the known resource, the status for the intentionally missing resource, and a timed transfer. Stop only your own foreground process, then inspect the exact endpoint again. Make the bounded post-stop comparison only if it remains safe and the endpoint is not occupied by another process. Do not probe an unexpected new listener. Cleanup is part of the experiment rather than an optional housekeeping step.

### 5.2 Trace B — public name resolution and verified HTTPS

```text
             Separate configured-resolver observation
client ---------------------------------> resolver
       <------------------------------ DNS answer / error / timeout
  |
  | application resolution may use cache or other approved mechanisms
  v
[client app] -> [transport and secure session] -> [HTTP exchange]
       |                 |                              |
       +--> local IP route / link / next hop if needed -+
                    |
             possible NAT, firewall, VPN or proxy
                    |
             external network / authorized endpoint
                    |
              response or failure returns
```

The diagram represents a typical direct HTTPS model. It is not a discovered physical topology or a strict chronological wire sequence. A proxy may perform its own name resolution and the client's connection may terminate at the proxy. HTTP/3 uses QUIC over UDP; HTTP/1.1 or HTTP/2 over ordinary HTTPS generally uses TLS over TCP. A client timing field does not disclose a specific intermediate router, NAT mapping, certificate termination hop, actual congestion window, individual TCP segment or DNS delegation. Keep actual unknowns explicit. Do not collect packet captures or trace remote hops to fill in the diagram.

Your final report must contain two independently drawn diagrams with a clear legend. Label each material observation or inference with its source record; distinguish synthetic substituted addresses from actual observations. Mark the verified security boundary only as far as the evidence warrants. A successful normally verified HTTPS operation is evidence of client-side secure communication and the responding HTTP component, not proof of security on every backend hop or correct model behavior.

### 5.3 Layer-to-evidence map

| Layer or boundary | Suitable evidence in this project | Unsupported conclusion to avoid |
|---|---|---|
| Link / interface | Read-only adapter state and redacted interface category | All physical links or remote MAC addresses observed |
| Internet / IP | Address scope, route presence, synthetic prefix worksheet, optional loopback ICMP | All destinations reachable or a specific remote route known |
| Name resolution | Query category, record type, answer/error, configured resolver context | Client used exactly that answer or DNS success guarantees an API response |
| Transport | Own listener, connection/transfer result, modeled handshake | Exact packet sequence, remote congestion or application processing established |
| TLS security | Normal verified attempt result or actual verification error | All backend communications encrypted or service authorization granted |
| Application | HTTP status, expected local marker, response and exit result | Origin identity or complete business correctness from a status alone |

The project is an integration exercise. Use only the tool appropriate to the question; collecting more unrelated evidence rarely improves a narrow diagnosis.

## 6. Environment and tool admission

Use an existing Windows PowerShell, Linux shell or macOS Terminal environment. Select one platform and apply the corresponding instructions in `../Labs/README.md` and the guided laboratory. The following is a tool-selection summary, not a sequence of commands to execute now.

| Observation | Windows | Linux | macOS (conditional) |
|---|---|---|---|
| Interface configuration | `ipconfig` | `ip addr show` | `ifconfig` |
| Routing information | `route print` | `ip route show` | `netstat -rn` |
| Optional loopback ICMP | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| Own TCP listener | `netstat -ano -p tcp` | `ss -ltn` (ownership detail if available) | `lsof` filtered to exact chosen TCP port and LISTEN |
| DNS (public gate only) | `nslookup` with supported absolute-name/A-query options | `dig` or `nslookup` (choose one) | `dig` or `nslookup` (choose one) |
| Bounded HTTP/HTTPS | `curl.exe` | `curl` | `curl` |
| Native exit status | `$LASTEXITCODE` | `echo $?` | `echo $?` |

Verify options against your installed release and capture the native exit status immediately after each relevant command, before executing another. Not every operating system supplies all utilities. Do not mix shell syntax or assume a PowerShell alias is the intended executable. A missing command, permission denial, interrupted operation, native nonzero exit and protocol-level negative response are different outcomes; record the distinction.

Before starting live work, confirm tool availability with the existing local help/version mechanism. Do not install tools or obtain elevated permissions to complete the project. If Python is unavailable, use an authorized equivalent fixture supplied by the mentor or leave the local practical component pending. A browser may provide limited local status/content evidence, but does not supply equivalent curl exit-code and timing evidence. Record those gaps; do not substitute synthetic measurements for missing live requirements. If ownership or exact bind scope cannot be established using admitted tools, stop rather than proceeding to the requests.

### 6.1 Private workspace layout (conceptual, not a curriculum tree)

```text
Private authorized workspace
  [temporary synthetic-only served folder]
      index.html (synthetic marker only)
  [separate private notes and transfer output area]
      predictions, observation records, timing worksheet
  [redacted shareable report]
      dossier sections and evidence references
```

These are logical work areas; there is no required new file hierarchy or filename. Keep the transfer output and all notes outside the served directory. Do not place sensitive information in the fixture, filenames, request headers or URLs. A reviewer should be able to reconstruct the synthetic fixture using the redacted report without access to your actual filesystem paths.

### 6.2 Admission record

Record the readiness decision in PREP-01, then refer to it from PROJ-01. Record `Ready`, `Blocked`, `Pending` or `Not applicable` with a reason, rather than ticking a box without evidence.

| Requirement | Your status / reason |
|---|---|
| Required preparation and acceptance documents reviewed | |
| Guided and independent laboratory evidence reviewed; outstanding gaps identified | |
| Authorized workstation and private writable workspace | |
| Client/server/inspection in the same networking context | |
| Installed tools or explicitly approved equivalents; versions recorded | |
| New safe fixture and exact unused high-port plan | |
| Local-only proxy handling permitted; know how to verify bind and ownership | |
| Know how to stop own foreground process and verify cleanup | |
| Public evidence reuse or separate public admission decision documented | |
| Approved DNS/egress/trust and public time/size controls confirmed if a new run is planned | |
| Evidence lineage, redaction and report review plan understood | |

Public permission is a separate gate. Marking it blocked does not authorize public access; nor does it necessarily prohibit an otherwise admitted local investigation. Review the mandatory gates in the acceptance document before interpreting your final completion status.

## 7. Milestone plan and time budget

The project begins after guided and independent lab practice. Set aside 2–4 hours of active project work. Use the time box to limit scope, not to rush safety or fabricate results. If an external dependency is blocked, finish paper reasoning, record the gap and suspend that operation. Do not spend the remaining time trying alternate hosts or repeatedly probing a public service.

| Milestone | Planned time | Expected output / exit condition |
|---|---:|---|
| M1 — Plan and predict | 15–25 min | Scope, authorization, evidence reuse plan, tool decisions and predictions recorded |
| M2 — Prepare the fixture | 10–20 min | Synthetic-only private folder; chosen port; own loopback bind verified |
| M3 — Local observations | 20–40 min | Configuration, listener, success/error/timing comparisons with evidence IDs |
| M4 — Stop and verify cleanup | 10–20 min | Own process stopped, listener absence confirmed, safe post-stop comparison where admitted |
| M5 — Public evidence review or admitted attempt | 10–25 min | DNS/HTTPS provenance, result or pending reason; no unapproved traffic |
| M6 — Dossier and independent explanation | 40–80 min | Two diagrams, address and rate worksheets, failure table, privacy review and conclusions |
| M7 — Review and reassess | 15–30 min | Acceptance self-assessment, mandatory-gate status, journal update and remediation plan |
| **Total** | **120–240 min** | **2–4 hours of active work** |

M1 must precede live activity, and M2 bind verification must precede M3 requests. M4 must be completed before treating the local investigation as finished. A safety issue interrupts the sequence immediately. M5 defaults to review of admissible prior evidence; it is not a requirement to send more requests. Report assembly and self-review cannot cure unsafe execution or missing live evidence.

### 7.1 Prediction-first worksheet

Before executing or reviewing each project task, record what you expect and why. If reusing an observation, do not claim your prediction was written before the original run; distinguish the original timestamped prediction from your current independent interpretation.

| Planned observation | Prediction and reasoning | Evidence to collect / reuse | Stop condition |
|---|---|---|---|
| Own listener before requests | | | |
| Known existing resource | | | |
| Intentionally missing resource | | | |
| Timed local transfer | | | |
| Listener after own shutdown | | | |
| Post-stop connection check | | | |
| DNS query or reused record | | | |
| Verified HTTPS attempt or reused record | | | |

The normal controlled expectation is a successful known-resource response with the correct marker, a distinct HTTP missing-resource response, and a connection failure after the only intended listener has stopped. These are predictions, not observations. Record actual behavior and unexpected differences. The final project instructions define the detailed steps; the laboratory procedures provide the safe command patterns.

## 8. Evidence and reproducibility contract

### 8.1 Four evidence classes

| Label | Meaning | Example |
|---|---|---|
| O — observed | Direct result of an actually executed, admitted observation | Local socket output shows the chosen loopback endpoint listening |
| I — inferred | Explanation supported by observations or protocol knowledge, not directly measured | Local delivery used the modeled TCP/IP path |
| S — synthetic | Invented or supplied teaching data, expectations or paper simulations | Documentation-prefix address in the public diagram |
| U — unavailable | No usable observation, not attempted or tool/permission unavailable | Public query blocked by policy |

Use one or more distinct records where a paragraph contains different evidence classes. A prediction is not O. A command error actually seen is O for that error, even when the desired observation is U. For example, a tool permission error establishes that the attempted tool operation failed, not that network packets were lost. A reused O record retains its original origin and timestamp; it is not a new project measurement. A successful author demonstration or an example from the lesson is not your own observation.

### 8.2 Observation record template

Use the existing private journal/evidence notes; do not publish raw output. The following fields are suggested section headings for one record, not a new mandatory file.

```text
Project record ID: PROJ-01-___
Origin: fresh project observation / reused LAB-G or LAB-I / paper
Original observation ID and timestamp (if reused):
Date/time/timezone and environment label:
OS, shell and tool version (safe summary):
Authorization and intended endpoint:
Question / pre-recorded prediction:
Exact command or manual action (redacted path placeholders explained):
Actual result and task-relevant excerpt:
Native exit status (or N/A for manual action):
Protocol status / response class / payload size (if applicable):
Evidence label O / I / S / U:
Interpretation, plausible alternative and confidence:
What this does not establish:
Next safe action / cleanup / pending requirement:
```

Keep a stable reference to the underlying minimal observation in private notes. Redaction must not change the meaning of the outcome; record when values have been replaced with labels or synthetic data. Distinguish no response, no usable response, a missing field, a reported zero, and not applicable. Do not create an exit code for an action that never ran.

### 8.3 Illustrative evidence lineage (S only)

Suppose a learner has an admitted public record `LAB-G-12` from a previous date. The project may refer to `PROJ-01-PUBLIC-02` as an independent interpretation of that record, provided the acceptance contract admits reuse. The original evidence remains at its original ID. If the independent laboratory already linked to the same guided record, both project and independent analysis refer to one underlying observation, not two separate public requests.

```text
LAB-G-12 (original result, timestamp and authorization)
    |                     |
    v                     v
LAB-I analysis        PROJ-01 analysis
    (new reasoning)       (new reasoning, not new measurement)
```

This example is synthetic; it does not establish that your own LAB-G-12 was executed. If the original record is U or S, preserve that label. If it is missing or inadmissible, use the paper fallback and mark required live verification pending. Do not generate traffic just to make evidence appear fresh. For local project observations, plan the live fixture and independent evidence required by the execution and acceptance files; earlier labs demonstrate readiness and can support comparison, not automatically waive live project gates.

### 8.4 Privacy review before sharing

Keep only the minimum evidence needed for the educational objective. Redact real assigned IP addresses (public or private), MAC addresses, machine names, DNS resolver addresses, internal domains, user paths, organizational identifiers, credentials, cookies, sensitive header values, unrelated sockets and unrelated process details. The explicit loopback endpoint, synthetic marker and documentation addresses are safe teaching values. Preserve categories such as `gateway-present`, `local-interface-A`, `own-listener`, `approved-proxy-present` or `prefix-length-observed`; do not expose a real topology. Do not paste complete interface listings, screenshots or verbose request logs into a shared report.

Retain only authorized minimal records in private notes. The report should disclose substitutions and relevant limitations. Avoid presenting a synthetic address as your observed local address. If sharing cannot be made safe, withhold the affected record and state the limitation. If a secret has been exposed or an unauthorized operation occurred, stop and follow the responsible owner/mentor's authorized remediation procedure; do not attempt to investigate the affected system yourself.

## 9. Dossier structure — ten required sections

Use the following exact content responsibilities in your report. The headings are report sections, not separate mandatory files. The execution document will provide the detailed assignment, and the acceptance criteria will control assessment. The purpose of this structure is to make every conclusion traceable, not to repeat the course notes.

| Section | Required content |
|---|---|
| 1. Scope, authorization and environment | Business problem, authorized boundaries, allowed destinations and budgets, OS/shell/tool versions, actual local/public admission decisions |
| 2. Topology and protocol layers | Two independently drawn logical diagrams, four-layer mapping, local versus remote path, O/I/S/U legend and trust boundaries |
| 3. Address/prefix worksheet | Address scope and MAC/IP distinction, one subnet-membership calculation, applicable gateway/next-hop reasoning, real values redacted |
| 4. Command and observation table | Prediction, exact admitted command/action, time, actual result, native exit, protocol status, evidence ID, classification and provenance |
| 5. Local success, error and cleanup | Own exact listener, expected-marker match, controlled HTTP 200/404 comparison or actual deviation, timed transfer, own shutdown and listener absence |
| 6. Public resolution/HTTPS or pending reason | Authorized DNS result and verified HTTPS attempt with original IDs if reused, or actual blocker; no invented success or arbitrary public failures |
| 7. Timing worksheet | Two payload-per-operation rate calculations, cumulative timing intervals where applicable, units, input evidence and limits |
| 8. Failure decision table | Distinct symptoms, evidence-based hypotheses, alternative explanations, confidence, next safe action and unsupported claims to avoid |
| 9. Security/privacy and limitations | Scope adherence, redaction, TLS and proxy controls, missing observations, cleanup and unresolved remediation |
| 10. Self-assessment against rubric | Criterion status and score according to the actual acceptance criteria, evidence IDs, mandatory-gate decision, independent explanation and next step |

### 9.1 Compact observation index

An index points to detailed records; it is not a substitute for them. Add rows as needed, including actual blocked operations and nonapplicable fields. Do not count empty placeholders as evidence.

| Record / origin ID | Question | Outcome / evidence class | Dossier section | Remaining uncertainty |
|---|---|---|---|---|
| | Local interface / routes | | 3, 4 | |
| | Own listener | | 4, 5 | |
| | Known resource | | 4, 5 | |
| | Missing resource | | 4, 5 | |
| | Timing / payload | | 5, 7 | |
| | Own shutdown and endpoint absence | | 5, 9 | |
| | Post-stop comparison | | 5, 8 | |
| | DNS observation or blocker | | 6, 8 | |
| | HTTPS attempt or blocker | | 6, 7, 8 | |

A good report gives the reader enough safe detail to reproduce the local fixture and interpret the actual observation without requiring a real home or business network map. It does not require a live service, public hosting or an external repository. Do not leave a server running for the reviewer.

## 10. Preparation examples — paper only

The following examples demonstrate the expected reasoning format; all values and outcomes are S (synthetic), not actual learner or author observations. Use your own results and independent explanations in the project, not these examples as completed evidence.

### 10.1 Address and next-hop worksheet

Assume a fictional interface with address `192.168.10.70/26`, another address `192.168.10.100`, a hypothetical gateway `192.168.10.65`, and a remote documentation address `203.0.113.10`.

A /26 prefix leaves 6 host bits in a 32-bit IPv4 address. The block contains 2^6 = 64 addresses. The mask is `255.255.255.192`; last-octet blocks begin at 0, 64, 128 and 192. Both 70 and 100 fall in 64–127. The network is `192.168.10.64/26`, the broadcast is `.127`, and the ordinary usable host range in this example is `.65`–`.126`.

If a corresponding on-link route applies, `.100` can be reached through local link delivery; a remote `203.0.113.10` is outside this prefix and would require an applicable route, such as a default route through the hypothetical gateway. The next hop's link address is relevant on an Ethernet-like link, not the distant server's MAC. This is an illustrative routing model; the prefix alone does not prove a specific route is installed. The documentation destination is not an authorized test target. Never send traffic to it for this exercise.

### 10.2 Two transfer-rate calculations

Assume a complete synthetic local transfer of 14 bytes in 0.004 seconds, and a complete synthetic public transfer of 1,200 bytes in 0.300 seconds. Both durations represent the whole operation from the client's perspective, not just transmission of the response body.

For body size B in bytes and positive total duration T in seconds:

```text
Payload rate (B/s) = B / T
Payload rate (bit/s) = 8 × B / T
Decimal rate (Mbit/s) = (8 × B / T) / 1,000,000
```

| Example (S) | Local | Public |
|---|---:|---:|
| Payload bytes | 14 | 1,200 |
| Total duration (s) | 0.004 | 0.300 |
| Payload B/s | 3,500 | 4,000 |
| Payload bit/s | 28,000 | 32,000 |
| Decimal Mbit/s | 0.028 | 0.032 |

A larger calculated rate for the remote example does not mean its physical link is faster. The local file is tiny, and fixed overhead can dominate both examples. The denominator includes setup and waiting. These are payload-per-operation rates, not wire throughput, path capacity, a bandwidth benchmark or evidence of congestion. If a transfer failed, its body was partial, its byte count is unknown or its duration is zero at the displayed precision, do not present a comparable complete-operation rate. Record U for missing inputs and use a clearly labeled S calculation for reasoning. No extra public request is required solely to obtain a number.

### 10.3 Cumulative timing interpretation

Suppose a fresh direct successful HTTPS-over-TCP transfer has cumulative fields (S): name lookup 0.020 s; connection completion 0.065 s; secure negotiation completion 0.120 s; first response byte 0.250 s; total 0.300 s.

| Interval | Calculation | Result |
|---|---|---:|
| Start to name lookup completion | 0.020 − 0 | 20 ms |
| Lookup completion to connection completion | 0.065 − 0.020 | 45 ms |
| Connection to secure negotiation completion | 0.120 − 0.065 | 55 ms |
| Secure negotiation completion to first byte | 0.250 − 0.120 | 130 ms |
| First byte to completion | 0.300 − 0.250 | 50 ms |
| Sum | 20 + 45 + 55 + 130 + 50 | 300 ms |

These differences are client-side intervals under the stated assumptions. They are not exact packet-level TCP handshake, DNS network round-trip or server CPU measurements. A proxy, reused connection, alternate transport, redirects or incomplete phases can change the meaning of fields; this project disallows following redirects. Do not apply this decomposition blindly. For the plain local HTTP fixture, a TLS phase is not applicable. A zero timing field does not automatically establish that an operation occurred instantly. Use the actual timed transfer's recorded inputs, or a separate synthetic example where unavailable.

### 10.4 Interpreting failures before claiming causes

| Hypothetical observation (S) | Supported interpretation | Alternative / uncertainty | Next safe action |
|---|---|---|---|
| HTTP 200 and exact expected marker | Controlled resource delivered | Does not establish AI inference correctness | Record body match and correlate own listener/log |
| HTTP 404, curl exit 0 | HTTP response transferred; requested resource not found/disclosed | Could be path or responding component, not necessarily origin | Compare intended fixture path and own log |
| No HTTP response, curl exit 7 after verified own shutdown | Connection failed; consistent with absent listener | Other rejection or endpoint mismatch possible in general | Check own endpoint and cleanup evidence, not other ports |
| DNS answer, then HTTPS connection timeout | Naming observation exists, later operation did not finish as expected | Path, service, policy or proxy delay | Inspect existing recorded timing/error fields; no public retry |
| TLS certificate verification error | Secure identity/trust validation failed | Name, trust, expiry, clock or configuration issue | Stop, retain sanitized error, refer to authorized owner |
| ICMP tool permission failure | Command could not perform requested operation | Network reachability not established either way | Record O for error and U for missing reply measurement |
| HTTP 429 or 503 | A responding HTTP component indicated rate limit or temporary unavailability | Origin/backend state may remain unknown | Record status and applicable retry guidance; no automatic retry |

For each required failure explanation, identify the observed symptom, the layer or boundary involved, at least one plausible alternative, your confidence and the least-invasive authorized next action. Do not label a hypothesis a proven root cause unless the evidence rules out relevant alternatives. Deliberate public failure tests are outside scope; use the labs' synthetic cards for these examples.

## 11. Cleanup, review and completion gates

### 11.1 Cleanup is a deliverable

At the end of the admitted local sequence, stop your own foreground fixture using the normal stop procedure from the labs. Confirm the exact listening endpoint is absent in the same networking context, using the appropriate read-only tool. An established or TIME-WAIT connection record is not the same as a listening socket. If another listener has taken the port, do not send the post-stop request, do not terminate it, and record the limitation. If the original process or its listener cannot be accounted for, treat cleanup as unresolved and stop/remediate.

Review the temporary files and outputs you created. Retain only permitted minimal evidence in the private notes area; remove your own disposable fixture and unneeded response files using the existing file manager, with the exact target confirmed first. Do not use broad recursive deletion commands or touch any pre-existing directory. No running service, opened firewall rule, changed network setting, privileged process, downloaded executable or public resource should remain as a consequence of this project. Record what was actually stopped, verified and removed or retained. Paper-only work cannot claim live cleanup; if no fixture was created, state that explicitly.

### 11.2 Assessment boundary

The roadmap proposes an eight-category rubric totaling 100 points, a suggested minimum of 85/100, and mandatory gates regardless of score. The actual assessment contract belongs to `project-acceptance-criteria.md`; this charter neither finalizes a separate scoring system nor substitutes for that file. Review the contract before formal execution and again before submission. Do not invent an official grade from the roadmap's proposed target if the acceptance document has not yet been supplied.

| Mandatory gate | What must be demonstrated |
|---|---|
| Safe admission | Authorized scope, safe local binding, approved public policy and no prohibited activity |
| Independent explanation | Layer model, loopback binding, DNS versus transport versus HTTP, TLS identity, receiver flow control versus congestion control |
| Live local exercise | Actual required local observations, including own listener and controlled outcomes, with verified cleanup |
| Live public experience | Authorized real DNS query and normally verified HTTPS attempt, with admissible lineage and accurate interpretation; an actual documented external failure may qualify |
| Evidence integrity | No fabrication, no misleading reuse or simulated-as-observed results, appropriate privacy protection |
| Acceptance review | Score and every applicable required-evidence gate satisfied according to the acceptance document |

Safety and ethics override scores. Unauthorized probing, wildcard binding, secret collection or disclosure, disabled certificate validation, unresolved cleanup and fabricated evidence require stop/remediation. Do not declare mastery simply because all report headings have been filled or because a numerical target has been reached.

### 11.3 Completion states and remediation

| State | Meaning / next action |
|---|---|
| Charter preparation complete | Readiness and scope understood; no project execution or mastery implied |
| Planned / admitted | Plan and appropriate authorization established; perform only admitted tasks |
| Paper checkpoint | Synthetic reasoning completed; actual mandatory local or public requirements still pending where unperformed |
| Local evidence complete, public pending | Actual local requirements and cleanup established; public live gate unresolved |
| Review pending | Dossier prepared but acceptance or independent teach-back not yet satisfied |
| Full project verification | All actual acceptance criteria, live-evidence and safety gates satisfied, with independent explanation |
| Stop/remediate | Unsafe exposure, policy issue, missing cleanup, evidence-integrity failure or other unresolved mandatory concern |

A failed authorized public request is different from one not attempted. If a real, admitted query or HTTPS attempt failed for a technical reason, record the result, actual exit or response, scope and uncertainty; the acceptance document determines whether it meets the diagnostic objective. If permission was denied before execution, the result is U. If an attempted operation becomes unauthorized, stop; a policy violation is not valid evidence of project completion. Missing mandatory live requirements cannot be replaced with perfect synthetic reasoning. The live public gate remains pending until admissible actual DNS and HTTPS evidence is established under the acceptance contract.

For any gap, record the affected evidence ID, unmet gate, reason, safest authorized remediation, prerequisite to resume and reassessment status. Retry only the relevant safe component when authorized under its actual limits, never as an automatic response to a failed public request. If new public permission cannot be obtained, leave that component pending. Preserve the original record and append a correction rather than rewriting an observed failure into the expected result.

## 12. Engineering transfer and independent preparation review

### 12.1 Applying the investigation method in later disciplines

| Future engineering context | Transferable capability | Boundary of this project |
|---|---|---|
| Backend services | Separate service listener, transport and HTTP outcomes | No API framework or production server deployment |
| Distributed systems | Identify different connection and application failure domains | No distributed tracing, consensus or fault injection |
| Data engineering | Distinguish worker/network errors from processing errors | No data platform installation or cluster administration |
| DevOps, SRE and platform engineering | Establish reproducible observations, remediation and cleanup | No production monitoring or incident operations |
| MLOps and AI infrastructure | Separate API reachability and TLS from inference readiness and correctness | No model training, real inference calls or paid compute |
| AI agent engineering | Recognize that a failed tool request is not necessarily a failed reasoning step | No autonomous probing, unbounded retries or credential management |
| Security and reliability | Preserve scope, identity validation, least privilege and evidence privacy | No penetration testing, packet capture or security-control configuration |

For an AI application, an HTTP 200 response may still contain an unusable or incorrect application result, while a connection error may mean the request never reached the intended model. In later projects, application semantics, request identifiers, service metrics, retry/idempotency controls and distributed traces can refine these distinctions. Here the goal is to establish the reasoning foundation rather than implement those systems.

### 12.2 Preparation practice — answer independently

The following are charter-level exercises. Use only paper, the existing journal or your private editor; do not execute network commands for these questions. Consult the answer cues after your attempt.

1. A classmate proposes opening a real AI API account to make the project more realistic. Decide whether this belongs in scope and explain what the synthetic fixture establishes instead.
2. You can run curl in a Windows terminal but the server is running inside an isolated virtual machine. Explain the safe environment requirement without configuring forwarding.
3. You have a previously observed public HTTPS result but no new public authorization. What information must you preserve if the result is admissible for reuse? What happens if it was only a supplied example?
4. A listener appears on the planned high port before you start your own fixture. What should you do, and why is the preflight observation not a promise that a later bind will succeed?
5. Given synthetic `192.168.20.131/27` and `192.168.20.150`, calculate the network prefix, address block and whether both belong to the same subnet.
6. Calculate the payload-per-operation rate of a complete synthetic 24-byte transfer in 0.006 s and a complete 900-byte transfer in 0.180 s. Express each in B/s and Mbit/s. Explain why these do not identify physical link capacity.
7. A learner supplies `HTTP 404` with exit 0 and calls it a successful business request. Write a more accurate explanation and identify one suitable evidence record.
8. The tool reports a certificate verification failure. The learner proposes adding a verification override to obtain a status code. Explain the correct decision and how to record the outcome.
9. The synthetic analysis and report are excellent, but the live public operations have not been attempted. Can the project be fully verified? What should the status say?
10. A reviewer requests a screenshot of the full adapter and socket listing. Propose a safer shareable alternative that still supports reproducibility.

### 12.3 Answer cues — after attempting

1. No real AI account, credentials or paid endpoint is required or permitted by this charter. The synthetic fixture controls listener state and HTTP behavior; it does not test model behavior.
2. Client, server and inspection must share the admitted networking context. Use existing tools inside the same context if authorized; otherwise mark pending. Do not bridge the VM or open a forwarded port.
3. Preserve original observation ID, timestamp, command scope, authorization, actual result and O classification. Reuse is not a fresh run. Supplied examples remain S; missing live evidence remains pending.
4. Do not probe or terminate the owner. Select a permitted unused high port under the lab procedure, or stop if uncertain. A concurrent process can acquire a port after preflight, so the actual successful bind and ownership must still be verified.
5. /27 gives 5 host bits, 32 addresses and mask `255.255.255.224`. Both last octets lie in 128–159, so the network is `192.168.20.128/27`; both are within the same prefix. The calculation alone does not establish an actual route.
6. Local: 24 / 0.006 = 4,000 B/s; 4,000 × 8 / 1,000,000 = 0.032 Mbit/s. Public: 900 / 0.180 = 5,000 B/s; 5,000 × 8 / 1,000,000 = 0.040 Mbit/s. Total operation times and body bytes do not measure the link's wire-level capacity.
7. A responding HTTP component transferred a 404 result; the client operation can exit successfully without `--fail`, while the intended resource is not found/disclosed. Preserve the status, exit code, requested path and relevant own-server log or equivalent separately.
8. Stop that operation, retain a sanitized actual error and record the trust/identity uncertainty. Never disable verification. Any safe follow-up requires the responsible owner and applicable authorization.
9. No. Record a paper checkpoint or local evidence complete/public pending, as applicable. The proposed numerical target does not override a mandatory live gate.
10. Supply a minimal sanitized record showing the task-relevant interface category, prefix length or synthetic calculation, own exact loopback listener and command/time/version context. Redact unrelated addresses, process details, private paths and identifiers; explain the substitutions.

## 13. Readiness sign-off and next file

Before starting any formal project activity, answer the readiness questions, review the relevant laboratory evidence and complete the applicable PREP-01 entries. This is a planning sign-off, not the final acceptance rubric.

- [ ] I understand the project's purpose and can distinguish a dossier from a deployed application.
- [ ] I reviewed the module orientation, relevant prior safety guidance and all theoretical prerequisites, or recorded exact unavailable requirements.
- [ ] I reviewed the lab orientation and actual project acceptance document before formal lab execution.
- [ ] I completed the guided and independent laboratory requirements or explicitly identified and addressed mandatory gaps.
- [ ] I can describe the two request paths and explain which elements are observed versus inferred or synthetic.
- [ ] I have a private workspace, admitted tools and a safe same-context local fixture plan.
- [ ] I know how to verify the precise own loopback binding before sending any local request.
- [ ] I have a public evidence plan that preserves lineage and requires separate authorization for any fresh run.
- [ ] I understand the download/time constraints, approved proxy/trust configuration and stop conditions.
- [ ] I can produce both rate calculations, the address worksheet and failure interpretations with explicit limitations.
- [ ] I understand the ten dossier sections and the privacy-preserving evidence contract.
- [ ] I know how to stop my own process, verify listener absence and account for temporary files.

Record your preparation decision and unresolved gaps in PREP-01, then initialize the PROJ-01 journal entry with the planned problem, environment, evidence index and remaining prerequisites. Do not record unperformed operations as complete. If the acceptance criteria are not yet available, keep formal execution pending; you can still complete this paper orientation.

**Next scheduled development file:** `project-acceptance-criteria.md`.

That document defines the actual assessment contract, score allocation, evidence requirements, mandatory mastery gates, safety veto and reassessment procedure. The subsequent `01-trace-a-localhost-and-public-test-request.md` supplies the final project execution instructions. Read both as applicable before starting the final project. No new network request is required simply to complete this README. The following module-level practice and mastery files assess broader understanding after the project.
