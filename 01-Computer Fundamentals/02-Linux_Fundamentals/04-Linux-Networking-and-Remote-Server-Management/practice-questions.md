# Practice Questions — Linux Networking and Remote Server Management

**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/` (Stage 1) · **Module:** `04-Linux-Networking-and-Remote-Server-Management/` · **File:** `practice-questions.md` · **Purpose:** formative knowledge and engineering practice.

## 1. Purpose and how to study

This bank consolidates the 37 technical lessons, eight practical laboratories and three integrated projects into progressive independent questions. It complements [learning notes](learning-notes.md), the [command cheat sheet](command-cheat-sheet.md) and the [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md); it is not a solution key to the [mastery assessment](mastery-assessment.md). Questions marked R01–R47 preserve the roadmap's original formative questions. N01–N48 expand coverage, and X01–X08 are integrated engineering problems. Stable identifiers allow you to track repeat attempts even when the questions appear in a different order from the original roadmap. Lesson numbers refer to original filenames, not scheduled generation numbers.

**Prerequisites.** Reuse the Stage 0 computer systems, networking, operating systems, security and number representation foundations. In Stage 1, reuse Module 00 admission and evidence practices; Module 01 shell quoting, status, paths and processes; Module 02 permissions, backups, services and logs; and Module 03 structured text, jq and integrity tools. Begin a question after its referenced lessons, not before. Do not use this file to re-teach entire upstream modules. Where earlier understanding is weak, revisit the original topic before proceeding to advanced variations.

**Learning outcomes.** Explain how a request moves through name resolution, routing, link-layer delivery, transport, trust and application semantics; select appropriate bounded diagnostic commands; compute subnet membership and network measurements; verify secure SSH access, transfers and remote sessions; evaluate configuration and firewall change safety; interpret scoped packet and service evidence; and defend conclusions with independently verified observations. Advanced here means integrated foundational engineering reasoning, not advanced routing protocols, production fleet administration, PKI design, orchestration or real model training.

### 1.1 Attempt sequence

1. Read only the question and its lesson identifiers. Close notes, command cheat sheet, Internet and AI assistance for the first attempt. Write the answer, calculations or diagram in your own words. Do not execute commands recalled from memory yet.
2. Mark every assumption and identify the observable result that would support or weaken your hypothesis. For command questions, write the command family, syntax, prerequisites, expected output/status and one limitation. For a numerical question, show unit conversions, arithmetic and assumptions, not just the final number.
3. After saving your attempt, open the answer checkpoints in section 6. Verify the details against the corresponding lesson and installed manual. A checkpoint is a minimum reasoning target, not an exhaustive implementation solution or a graded rubric. Explain any mistake and record corrections separately.
4. If you choose an actual exercise, first use the relevant admitted lab's setup, fixture, limits and cleanup. Confirm scope, installed implementation, exact arguments and prerequisites. If the question is explicitly paper-only, do not generate real traffic to reproduce it. For a simulated scenario, reason from the supplied invented observations without altering a real environment.
5. Create a fresh equivalent variation for each attempted question, changing the paper numbers, approved synthetic values or already-admitted fixture context without relaxing safety. Repeat after roughly a day and a week if useful. Preserve first-attempt and revised records. No new mandatory time limit, numerical pass score or mastery gate is introduced by this formative bank.

### 1.2 Difficulty and response expectations

| Level | Focus | Expected response |
|---|---|---|
| Beginner (B) | Recall, terminology and mechanism | Correct definition, relationship, example and limitation |
| Intermediate (I) | Command selection, output interpretation and calculations | Explicit inputs, reasoning, units, command/observation and independent check |
| Advanced (A) | Multi-layer diagnosis, security and operational decisions | Hypotheses, alternative explanations, authorized minimal tests, expected/actual distinction, stop conditions and recovery |
| Integrated (X) | Cross-subcategory engineering applications (within advanced scope) | Diagram or decision table, scope, evidence plan, failure branches, trade-offs and independent verification |

All questions are formative. Conceptual completion never automatically passes an actual lab, project or module gate. Use the [mastery assessment](mastery-assessment.md) for its separate closed-notes 80% knowledge threshold and practical G0–G9 conditions, and the [project acceptance criteria](Projects/project-acceptance-criteria.md) for the proposed per-project 80/100 rubric, mandatory gates and safety vetoes.

## 2. Safe practice and evidence contract

All scenario addresses, port numbers, output rows, timing values and log entries supplied below are illustrative or hypothetical unless explicitly identified as a fixture contract. A private-looking IP address does not establish permission. Documentation addresses are paper-only, not probe targets. Variable names such as `$BASE`, `$PORT`, `$SSH_CONFIG`, `$LOCALPORT`, `$SERVERPORT` refer to independently verified values from the relevant admitted laboratory; never use guessed values. The command snippets in checkpoints are reference templates, not a script or instructions to execute everything.

| Environment | Admission and permissible scope |
|---|---|
| Tier A | Ordinary non-root Linux account; fresh private workspace; read-only observations and owned loopback synthetic services. Verify namespace, listener and actual port before requests. |
| Tier B | Authorized isolated private VMs, no bridge to real LAN, no public ingress or port forwarding from outside. Verified client/server identity, dedicated test account, still-authorized SSH credential and independently confirmed host key. |
| Tier C | Only disposable isolated VM with separately approved privilege, specific backups/snapshot, independent console and verified existing access; one approved change at a time, independent positive/negative verification and restore. |
| Paper/simulated | No active operation; supplied arithmetic, output or scenario is not actual evidence. Use this path if practical scope or tools are unavailable and mark the live gate pending. |

Use the [module README](README.md) and [Labs guide](Labs/README.md) for actual setup. The example lab topology is client 192.168.56.10/24, server .20 and separately admitted negative-test peer .30 on a private isolated switch; these are illustrative until independently verified. For remote exercises preserve the independently pinned server host identity and still-authorized key. Lab 04 revokes its temporary key. The baseline SSH profile clears forwarding; use the separately approved forwarding profile for Lab 06 with strict host trust, no agent forwarding, no connection sharing and the local-only bind. Remote/dynamic forwarding remains awareness only. `ssh -F` changes config loading; preserve approved mandatory administrator policies. Never relax certificate or host verification to pass a test.

### 2.1 Resource and recovery boundaries

| Activity | Existing instructional constraint |
|---|---|
| Active network requests/probes | One at a time; maximum 10 per scenario; only approved endpoint(s); no scans or arbitrary external requests |
| HTTP | Connection 2 s, normal transfer 4 s, controlled response limit 4 KiB; at most one additional reviewed safe GET retry; use original fixture's bounded output |
| Synthetic artifacts | Shared CSV 13 bytes, recovery binary at most 4 MiB; project-specific CSV differs; no real model weights or dataset |
| Transfer | Reviewed rsync target 512 KiB/s, normal deadline 30 s plus termination grace; verify receiver state after timeout |
| Tunnel and job | Foreground tunnel 120 s plus termination grace; original synthetic workload five four-second steps |
| Logs | Scoped approved unit/run/time window, at most 30 selected records and 16 KiB synthetic processing input where specified |
| Packet capture | Authorized interface and flow only; at most 12 packets, 96-byte snaplen, 10 s wall cap; no raw capture submission |
| Performance | One approved stream, five-second TCP target 5 Mbit/s or UDP target 2 Mbit/s; no learner traffic-control mutation |

These caps are not universal guarantees of resource safety. Respect stricter task-specific limits, platform compatibility and permissions. A local timeout does not prove a remote process stopped. Never probe unknown peers, disable security checks, add public listeners, change real resolver/network configuration, reset firewalls, terminate unrelated processes, or upload real credentials or sensitive payloads. No GPU, paid API or production infrastructure is required. Use instructor-prepared failure conditions or paper alternatives rather than deliberately weakening systems.

Record each attempt with date/UTC, question ID, scope/fixture provenance, tool/version, hypothesis, command template or calculation, expected result, actual observation (if any), status, interpretation, uncertainty, correction, cleanup and next action. Use approved sanitized labels in shared evidence: no real hostnames, usernames, secrets, full logs, raw packets or private topology. Keep previous valid artifacts and first-attempt records intact. Stop and escalate if ownership, scope, trust, baseline access or recovery cannot be established. Do not present a simulated row as an observation.

### 2.2 Reusable fixture reference (not new services)

The original shared mock runs only on an owned loopback endpoint with an ephemeral port. Its `/health` is 200 with status ok and a string request ID; `/unready` is 200 degraded; `/unauthorized` 401; `/limited` 429; `/error` 500; `/missing` 404; `/broken` 200 invalid JSON. `/echo` supports the documented query and small synthetic JSON cases; `/artifact` returns `id,value\n1,5\n` (13 bytes, including newlines). It does not implement real credentials, quota enforcement, model inference, billing or Range support. The original fixed UDP echo fixture returns `lab-udp\n` (8 bytes including newline). The instrumented lesson 35 fixture is separate and provides request-specific events; the shared mock suppresses request logging. Project 03's supplementary fixture provides 403 and multiple-document responses. Project 02 has its own two-row CSV and binary version contract. Reuse those exact definitions rather than silently changing them. The questions below include invented data in addition to these documented fixture contracts.

## 3. Beginner — foundational concepts and terminology

### 3.1 SC01 — Network interfaces, routing, DNS and configuration

**R01.** Why can two VMs have the same 127.0.0.1?

*Lesson references:* 01, 33.

**R03.** How many addresses in an IPv6 /64?

*Lesson references:* 01.

**R04.** `ip link` UP but request times out; what can you infer?

*Lesson references:* 02.

**R05.** Why can getent and dig disagree?

*Lesson references:* 03, 07.

**R06.** What does NXDOMAIN mean vs SERVFAIL?

*Lesson references:* 07.

**R08.** Ping failed but HTTPS succeeds; contradiction?

*Lesson references:* 04.

**R10.** Persistent profile vs active interface?

*Lesson references:* 29.

**N01.** Draw a Linux workstation with a physical NIC, a virtual NIC and a loopback interface. Define MAC address, IP address, prefix, interface and network namespace. Can an interface hold both an IPv4 and an IPv6 address?

*Lesson references:* 01, 02.

**N02.** Match `/etc/hosts`, `/etc/nsswitch.conf`, `/etc/resolv.conf`, a DNS A record, a DNS AAAA record and a NetworkManager connection profile to their responsibilities. Why might a file be generated rather than authoritative configuration?

*Lesson references:* 03, 07, 29.

### 3.2 SC02 — Sockets, ports and connectivity testing

**R11.** TCP LISTEN vs ESTAB vs UDP UNCONN?

*Lesson references:* 08.

**R12.** Why can socket ownership be missing in ss?

*Lesson references:* 08, 09.

**R13.** Why isn't UDP zero-I/O success proof of reachability?

*Lesson references:* 10.

**R14.** 0.0.0.0 listener vs 127.0.0.1?

*Lesson references:* 08.

**N07.** Define listening socket, local port, peer address, process ID and address family. Why might one port number be used by both TCP and UDP? Can the same numeric port exist in two network namespaces?

*Lesson references:* 08, 09.

**N08.** Compare a TCP connect probe and a UDP echo request. In an owned lab, what exact payload must the original Lab 02 UDP fixture return, and what is missing from a send-only test?

*Lesson references:* 10.

### 3.3 SC03 — HTTP, HTTPS, downloads, TLS and proxies

**R15.** HTTP GET vs POST vs HEAD?

*Lesson references:* 11.

**R16.** Curl exit 0, HTTP 404?

*Lesson references:* 11.

**R21.** TLS handshake but unknown issuer?

*Lesson references:* 15.

**R22.** Is SNI server identity proof?

*Lesson references:* 15.

**R32.** Why checksum after transfer?

*Lesson references:* 14, 22, 23.

**N13.** Differentiate URL scheme, hostname, port, path, query, request header, request body, HTTP status and response body. Explain why a value containing a space and ampersand needs encoding as well as shell quoting.

*Lesson references:* 11, 12.

**N14.** Define connection timeout, transfer deadline, retry, checksum, certificate trust anchor and proxy. For each give one reason it matters when fetching a synthetic dataset.

*Lesson references:* 13, 14, 15, 16.

### 3.4 SC04 — SSH authentication, configuration and remote execution

**R24.** Host key vs user key?

*Lesson references:* 17.

**R25.** known_hosts vs authorized_keys?

*Lesson references:* 17, 20.

**R27.** Passphrase vs SSH agent?

*Lesson references:* 18.

**N19.** Sketch SSH server host key verification followed by user public-key authentication. Which private keys stay with which owner? What information can be shared for authorization and what must be protected?

*Lesson references:* 17, 18, 20.

**N20.** Define Host alias, HostName, User, Port, IdentityFile, ProxyJump and ConnectTimeout. Explain why a jump host or alias is not authorization to reach any other system.

*Lesson references:* 19, 27.

### 3.5 SC05 — Secure transfers, tunneling and remote sessions

**R30.** Modern scp default protocol?

*Lesson references:* 22.

**R35.** Can tmux survive server reboot?

*Lesson references:* 26.

**N25.** Compare SCP, SFTP and rsync over SSH for a single small artifact, interactive file management and repeated synchronization. Which ones require independent content verification?

*Lesson references:* 22, 23.

**N26.** Draw local, remote and dynamic SSH forwarding at a conceptual level and distinguish each from a persistent terminal session. Which forwarding mode is actually used in the module's practical tunnel exercise?

*Lesson references:* 24, 25, 26.

### 3.6 SC06 — Firewalls and remote access hardening

**R36.** Why console before firewall change?

*Lesson references:* 37.

**R37.** Firewall rule applies, does app auth pass?

*Lesson references:* 28, 37.

**N31.** Define firewall, default policy, allow rule, deny/drop, direction and connection tracking. Distinguish UFW, firewalld and nftables at an introductory level. Why should you identify the active manager before changing anything?

*Lesson references:* 28.

**N32.** Explain least privilege, configuration backup, snapshot, independent recovery console, key rotation and precise revocation. Why is removing a key from an agent different from revoking it on a server?

*Lesson references:* 36, 37.

### 3.7 SC07 — Network capture, performance and namespaces

**R38.** Why limit capture snaplen/time/count?

*Lesson references:* 30.

**R43.** Network namespace sufficient security?

*Lesson references:* 33.

**N37.** Define capture interface, capture filter, snapshot length, capture count, capture timestamp and capture drop. Explain why even a short capture can contain sensitive information and why capture drops differ from network packet loss.

*Lesson references:* 30, 31.

**N38.** Distinguish latency, RTT, goodput, throughput, target bitrate, retransmission, UDP jitter and network namespace. Which are observed measurements, configuration targets or mechanisms?

*Lesson references:* 31, 32, 33.

### 3.8 SC08 — API and remote service health diagnostics

**R44.** HTTP 200 + malformed JSON?

*Lesson references:* 34.

**R45.** Valid JSON + degraded status?

*Lesson references:* 34.

**R47.** If you have only conceptual fallback, may you mark practical pass?

*Lesson references:* 34, 35.

**N43.** State the original synthetic API minimum health contract. Define transport success, HTTP status and semantic validity, and distinguish a mock 401 or 429 from real authorization or quota enforcement.

*Lesson references:* 34.

**N44.** Define process, listener, service-manager unit, readiness, liveness, request ID, event timestamp and log correlation. Why can an active unit be associated with an unhealthy API?

*Lesson references:* 35.

## 4. Intermediate — command syntax, output interpretation and mathematics

### 4.1 SC01 — Network interfaces, routing, DNS and configuration

**R02.** Calculate `192.168.56.70/26`.

*Lesson references:* 01.

**R07.** /24 and /27 in same table match destination, which route?

*Lesson references:* 05.

**R09.** Middle traceroute hop nonresponsive, later responds; why?

*Lesson references:* 06.

**N03.** Paper calculation: for 192.168.56.203/27, derive mask, host bits, network, broadcast, conventional usable range and address count. Is .222 on-link under this prefix? What about .223? Distinguish prefix membership from usable host addressing.

*Lesson references:* 01, 05.

**N04.** Synthetic table in one selected routing table: `192.168.56.0/24 dev lab0`; `192.168.56.128/25 via 192.168.56.1 dev lab0`; `default via 192.168.56.254 dev lab0`. For .40, .190 and 198.51.100.7, predict route and next hop. Which neighbor should be resolved for the second destination? Do not send probes to documentation addresses.

*Lesson references:* 02, 05.

### 4.2 SC02 — Sockets, ports and connectivity testing

**N09.** Interpret invented observations: `LISTEN 0 128 127.0.0.1:43125 0.0.0.0:*` with no process column; `ESTAB 0 0 127.0.0.1:43125 127.0.0.1:50312`. What is locally established, what is unknown, and which commands could establish ownership in the authorized namespace?

*Lesson references:* 08, 09.

**N10.** Write a bounded Netcat command template to connect once to the owned ephemeral TCP port recorded in `$PORT` on loopback. How would you distinguish a successful handshake, connection failure and a timeout? Explain why this is not a port scan.

*Lesson references:* 10, 08.

### 4.3 SC03 — HTTP, HTTPS, downloads, TLS and proxies

**R17.** `q=a b&c` encoded how?

*Lesson references:* 12.

**R19.** Difference between connect and total time?

*Lesson references:* 13.

**R23.** How can proxy alter diagnosis?

*Lesson references:* 16.

**N15.** Compose one safe GET to the original loopback `/echo` fixture with query value `x y+z&k` using `$BASE` as the verified base. Show how to capture transport exit and HTTP code separately in a fresh private directory without exposing headers or tokens.

*Lesson references:* 11, 12, 13.

**N16.** Paper timing: one fresh HTTPS request reports lookup 0.014 s, connect 0.039 s, appconnect 0.089 s, starttransfer 0.149 s, total 0.173 s. Compute adjacent intervals in ms and state the total. Are these exact DNS, wire RTT and model compute times?

*Lesson references:* 13, 31.

### 4.4 SC04 — SSH authentication, configuration and remote execution

**R28.** `ssh ... 'echo "$HOME"'` which HOME?

*Lesson references:* 21.

**R29.** Remote command exit 7 vs SSH status 255?

*Lesson references:* 21, 27.

**N21.** You have an admitted baseline profile stored as `$SSH_CONFIG`. Provide an inspection command and a bounded fixed remote-command test using alias `lab-baseline`. What is the distinction between configuration inspection and fresh authentication? How do you avoid reusing a revoked key?

*Lesson references:* 19, 20, 27.

**N22.** Paper shell exercise: local HOME is `/home/client-demo`, remote HOME is `/home/server-demo`. Compare `ssh lab-baseline 'printf "%s\\n" "$HOME"'` with `ssh lab-baseline "echo $HOME"`. Explain which shell expands the variable and why arbitrary external data must not be interpolated into a remote command string.

*Lesson references:* 21.

### 4.5 SC05 — Secure transfers, tunneling and remote sessions

**R31.** rsync source `payload/` vs `payload`?

*Lesson references:* 23.

**R33.** `-L` two loopbacks mean what?

*Lesson references:* 24.

**R34.** `ExitOnForwardFailure` does it check destination every time?

*Lesson references:* 24.

**N27.** Paper calculation: 3 MiB binary artifact at a useful rate of 384 KiB/s. Convert to bytes and decimal Mbit/s, calculate ideal duration. If 768 KiB is independently confirmed reusable and the rest is literal data, estimate remaining ideal transfer time. Why is this not a guaranteed recovery time?

*Lesson references:* 22, 23, 31.

**N28.** Construct a conceptual local-only forwarding command template for approved alias `lab-server`, using the verified variables `$SSH_CONFIG`, `$LOCALPORT`, `$SERVERPORT`. Explain what `-N`, `-T`, and `ExitOnForwardFailure` mean. What happens if the baseline profile clears forwarding?

*Lesson references:* 24, 19.

### 4.6 SC06 — Firewalls and remote access hardening

**N33.** For an admitted disposable VM, write a paper access matrix with client A, negative peer B and server-local observer for a private test service before, during and after a single source-scoped firewall change. The original baseline denies A and B but permits server-local health, while the approved change permits only A. Include independent management access in every phase.

*Lesson references:* 28, 37.

**N34.** A daemon configuration syntax test passes, but a new connection using the intended replacement key fails. The old trusted management connection is still open. Explain why syntax success is insufficient and whether the next change or old-key revocation should proceed.

*Lesson references:* 36, 37.

### 4.7 SC07 — Network capture, performance and namespaces

**R39.** 100 MB at 40 Mbit/s ideal duration?

*Lesson references:* 31, 23.

**R40.** 97/100 delivered, loss?

*Lesson references:* 31.

**R41.** TCP retransmission definitely congestion?

*Lesson references:* 31.

**R42.** iperf3 vs real artifact transfer?

*Lesson references:* 32.

**N39.** Paper observations: RTT samples 8, 11, 13, 16 ms; 46 of 50 hypothetical packets delivered; 1,800,000 application bytes received in 4 s. Compute mean RTT, range, loss percentage and useful decimal throughput. For ten classic pcap records at snaplen 64, calculate the theoretical file-size bound. These are not instructions to generate the packet counts.

*Lesson references:* 31, 30.

**N40.** Three synthetic five-second TCP receiver reports show 4.1, 4.3 and 4.2 Mbit/s at the 5 Mbit/s target; three matched comparison reports show 3.8, 4.0 and 3.9. Compute the two means and relative percentage change. Is the observed difference proof of congestion?

*Lesson references:* 32, 31.

### 4.8 SC08 — API and remote service health diagnostics

**R46.** Log timestamp matches but request ID different?

*Lesson references:* 35.

**N45.** Classify these invented current-request pairs under the original contract: curl 0 / 200 / `{"status":"ok","request_id":"q-7"}`; curl 0 / 200 / `{"status":"ok","request_id":false}`; curl 0 / 204 / empty body; curl 28 / 200 / a complete-looking healthy body. Explain why the last pair fails even if jq succeeds.

*Lesson references:* 34, 11, 12.

**N46.** Synthetic events, same run and UTC date: client `10:00:02 id=r-20 HTTP=500`; server `10:00:02 id=r-21 HTTP=500`; server `10:00:03 id=r-20 HTTP=200`; server `10:00:04 id=r-20 HTTP=500`. Assume a reviewed time window of 10:00:01–10:00:05 inclusive. Which record is the candidate match? What else is needed to establish correlation?

*Lesson references:* 35.

## 5. Advanced — independent engineering reasoning

### 5.1 SC01 — Network interfaces, routing, DNS and configuration

**N05.** A simulated client has a saved profile for one subnet and an active address in another. NSS returns a local override; an approved direct DNS response is NXDOMAIN with exit 0; ping returns a permission error. Write a minimal diagnostic plan and distinguish the three uncertainties. Do not alter the resolver, connection or capabilities.

*Lesson references:* 03, 04, 06, 07, 29.

**N06.** On paper compare IPv4 /31 point-to-point, /32 host route and IPv6 /127 point-to-point prefixes. For 2001:db8:56:1::a/64, decide membership of 2001:db8:56:1::ff and 2001:db8:56:2::a. Explain why this cannot establish link reachability.

*Lesson references:* 01, 05, 07.

### 5.2 SC02 — Sockets, ports and connectivity testing

**N11.** An owned mock fails to bind because its requested port is already occupied. The owner is unknown. Design an experiment that demonstrates a conflict without harming the existing process, and a verification step that proves your own fixture was removed afterward.

*Lesson references:* 08, 09, 10.

**N12.** Two namespace-scoped snapshots each show a listener on 127.0.0.1:44001. A client in namespace A cannot access namespace B by using that address. Diagram the situation and propose one approved observation before changing anything.

*Lesson references:* 08, 10, 33.

### 5.3 SC03 — HTTP, HTTPS, downloads, TLS and proxies

**R18.** Retry a failed POST?

*Lesson references:* 13.

**R20.** Why is resume potentially unsafe?

*Lesson references:* 14, 23.

**N17.** A private HTTPS download has the correct byte count but a different trusted SHA-256; a colleague suggests disabling TLS verification and retrying a changed remote file with resume. What should happen to the partial file, expected manifest, prior valid version and diagnosis?

*Lesson references:* 14, 15, 16.

**N18.** Three illustrative outcomes: direct loopback with private lab CA succeeds; expected proxy path returns 403; wrong-host TLS check returns curl 60. Which tests are admissible and which conclusions are unjustified? Propose an escalation record that does not print proxy URLs.

*Lesson references:* 13, 15, 16.

### 5.4 SC04 — SSH authentication, configuration and remote execution

**R26.** What to do with new unexpected host key?

*Lesson references:* 17, 27.

**N23.** A fresh connection unexpectedly prompts for a host key different from your pinned record. Another administrator says a server was rebuilt, and an old multiplexed connection still works. Design a safe trust re-establishment process and an independent negative authentication test.

*Lesson references:* 17, 18, 20, 27.

**N24.** A temporary key was revoked in Lab 04, but a later project is using an agent with several identities. The session authenticates. What evidence is required before attributing success to the intended new key? How should credential revocation be verified without removing unrelated authorizations?

*Lesson references:* 18, 19, 20, 27, 36.

### 5.5 SC05 — Secure transfers, tunneling and remote sessions

**N29.** A source version was changed after an interrupted rsync transfer. The receiver retains a partial file, the earlier published version is intact, and an unreviewed command adds `--delete`. Design a safe decision on restart versus recovery and specify the acceptance evidence before publication.

*Lesson references:* 23, 22.

**N30.** A remote session with the expected name is visible, but the server boot identity differs from the launch record. The last progress line is step 3 of 5. The learner plans to start the job again immediately. What state must be established first, and what constitutes verified completion?

*Lesson references:* 26.

### 5.6 SC06 — Firewalls and remote access hardening

**N35.** A synthetic firewall evaluation shows the restored rule no longer permits client A, but both the local health request and A's request fail because the service was stopped. The reviewer marked restoration passed. Identify the invalid inference, required re-test and safe cleanup order.

*Lesson references:* 37, 28.

**N36.** A colleague proposes simultaneously disabling password login, removing an old key and changing firewall policy on a remote machine without console access. Draft a change-control refusal and an alternative sequence limited to the disposable lab; identify the evidence needed at each gate.

*Lesson references:* 36, 17, 20, 37.

### 5.7 SC07 — Network capture, performance and namespaces

**N41.** A capture shows repeated TCP sequence ranges and reports capture drops. An iperf3 TCP run reports 4.6 Mbit/s, while a separate UDP run reports loss at a 2 Mbit/s target. Design a bounded comparison plan without treating the two protocols as equivalent or modifying qdisc.

*Lesson references:* 30, 31, 32.

**N42.** An application runs in a container namespace; host `ss` does not show its expected loopback listener. A teammate suggests host networking and full privileges to simplify diagnosis. Describe a namespace-specific investigation and why that change is disproportionate.

*Lesson references:* 33, 30.

### 5.8 SC08 — API and remote service health diagnostics

**N47.** An automated health probe overwrites `last-good.json` before checking curl status. A timed-out response leaves a partial body that another script accepts from an earlier successful request. Specify the controller invariants and required negative tests, without writing the complete project implementation.

*Lesson references:* 34, 35.

**N48.** SSH to an approved private server succeeds. A service-manager query returns inactive; an owned mock in a separate ordinary-user process still answers healthy on loopback. A client expects an unrelated private service. Write a diagnostic runbook outline that distinguishes the two services and states when to stop/escalate.

*Lesson references:* 35, 34, 27.

### 5.9 Integrated engineering problems

Write an independent design or decision record for each. The cases are paper scenarios; actual implementation may only take place under the corresponding lab/project admission. The answer checkpoints are review criteria, not complete working solutions.

**X01.** Architecture case: a local synthetic API is healthy, but a private workstation resolves a different address for the intended name. Draw a request path through resolver, route, neighbor, transport, TLS, HTTP and response validation. Give a minimal decision sequence, with stop conditions and the evidence needed before blaming DNS.

*Lesson references:* 01, 03, 05, 08, 15, 34.

**X02.** Security case: team must onboard a dedicated test account for remote development and allow a notebook through a private tunnel while preserving existing management access. Produce a paper trust-boundary diagram, authorization checklist and positive/negative verification plan covering key lifecycle and firewall restrictions.

*Lesson references:* 17, 18, 19, 20, 24, 36, 37.

**X03.** Artifact case: a data-engineering team needs two immutable synthetic versions with a same-size changed CSV and a stable binary. Plan how to demonstrate initial transfer, unchanged replay, changed-version selection, controlled interruption and publication. Identify what evidence distinguishes byte reuse from file selection.

*Lesson references:* 14, 22, 23, 31.

**X04.** Operations case: a remote synthetic job was disconnected, then the status dashboard reports a slower response and a stale success artifact. Propose independent observations to decide whether a job still runs, whether the API responds and whether performance changed. Show which evidence would be insufficient.

*Lesson references:* 13, 26, 31, 35.

**X05.** Measurement case: a proposed firewall change is followed by a timeout and a request to capture all traffic for ten minutes. Write an alternative authorized investigation and stop/rollback plan; identify when evidence must remain pending.

*Lesson references:* 28, 30, 31, 32, 37.

**X06.** Service case: an AI application receives 429 on an approved synthetic endpoint, then a TLS hostname error and a final HTTP 200 with degraded JSON on three separate attempts. Construct a decision table of observations, next safe actions and unknowns; distinguish real billing, authentication and inference behavior from fixture semantics.

*Lesson references:* 11, 13, 15, 16, 34, 35.

**X07.** Environment case: a learner is using WSL or a restricted container with no direct DNS tools, raw ICMP permission, SSH server or systemd manager. Design a useful learning path that covers available local observations and documents the missing live gates without circumventing platform restrictions.

*Lesson references:* 02, 04, 07, 09, 27, 33, 35.

**X08.** Independent defense case: a submission shows attractive diagrams and complete checkboxes, but the reviewer finds no raw exit codes, no approved scope record, no independent source manifest and no restoration evidence. Design a fair remediation and replay plan that preserves original attempts and avoids exposing credentials.

*Lesson references:* 20, 23, 34, 35, 37.

---

## 6. Answer checkpoints — open only after your independent attempt

These formative checkpoints address the questions above, not the separately graded mastery paper or project submissions. Compare reasoning rather than exact wording. A different safe, correct command or diagnosis can satisfy a question. For a practical task, the checklist describes expected evidence; it is not an observed result. For an integrated problem, it identifies necessary design properties rather than supplying executable solutions. Check the exact tool version and admitted environment before using any syntax example. If you disagree with a checkpoint, state the reason and verify against the relevant lesson and installed documentation. The arithmetic in this section is theoretical.

### 6.1 Beginner checkpoints

**R01.** Each network namespace has loopback; it is local to that stack.

**R03.** 2^64 addresses. IPv6 has no IPv4-style broadcast or universal subtract-two host rule; this is address-space size, not a promise that every address is usable.

**R04.** The UP flag indicates administrative state, not carrier or end-to-end health. Inspect addresses, route, neighbor, binding, policy and application evidence before assigning a cause.

**R05.** Different lookup mechanisms/config/cache; NSS may use files.

**R06.** NXDOMAIN is a DNS response indicating the queried name does not exist in the answering context; SERVFAIL indicates failure to complete the query. A timeout is absence of a usable response, not proof of NXDOMAIN. NOERROR with no requested RRset is different again.

**R08.** No; ICMP policy/reachability differs from TCP/TLS/HTTP.

**R10.** Desired saved config vs kernel/current device state.

**N01.** Label the interface as the connection point, MAC as link-layer addressing where relevant, IP as network-layer addressing, prefix as network membership and namespace as the isolated network context. Multiple addresses and both families may coexist. A virtual device need not correspond one-to-one to a physical NIC.

**N02.** Hosts maps local names; NSS selects lookup sources; resolv.conf describes resolver settings and may be managed; A and AAAA map names to IPv4 and IPv6 addresses respectively; a profile describes intended network configuration. Identify the actual manager before editing; runtime and persisted state are separate.

**R11.** TCP LISTEN denotes a listening socket, ESTAB an established connection, UDP UNCONN a socket without a connected peer. UDP can also be connected without a TCP handshake. None proves readiness.

**R12.** Permission/namespace/race; no proof process absent.

**R13.** No connection handshake; need app acknowledgement.

**R14.** Wildcard vs namespace loopback; exposure depends on policy/NAT.

**N07.** Sockets have protocol, address family and endpoint context. A listener is ready to accept TCP connections; a UDP socket handles datagrams without a TCP handshake. Ports are scoped by protocol, address and namespace, so reuse across protocols or namespaces is possible. Process identity needs independent corroboration; reuse options can complicate ownership.

**N08.** TCP connect checks the handshake, not application semantics. UDP echo requires the expected source, response deadline and exact eight bytes `lab-udp\n` (newline included), not just client exit success. Do not change the fixed fixture payload without a reviewed paired variant.

**R15.** GET retrieves a representation; HEAD requests the corresponding response metadata without response content; POST requests processing of submitted content. GET/HEAD are defined as safe and idempotent, POST is not generally so. Actual application effects and policy must still be checked.

**R16.** Default transport success with HTTP error; verify status explicitly.

**R21.** Handshake completion is not proof of trusted identity. Verify the approved certificate chain and hostname; use strict verification and the approved private lab trust anchor. Do not bypass verification.

**R22.** No. SNI tells the server the requested service name. Validate the certificate identity against the expected name and trust chain separately.

**R32.** Compare SHA-256 against a trusted source digest and verify the complete expected file inventory, not merely transfer success. A digest alone cannot establish origin or authorization.

**N13.** Scheme selects protocol; host/port identify intended endpoint; path/query carry target and parameters; headers metadata; bodies content; status is protocol outcome. Shell quoting protects the argument from shell parsing, URL encoding preserves reserved characters within a query value. They are different operations.

**N14.** Timeouts bound different phases; retry is a new attempt with possible effects; checksum tests content against a trusted reference; trust anchor enables peer verification; proxy changes route/resolution/policy. Bound retries, verify full bytes before publishing, maintain trust and do not disclose proxy credentials.

**R24.** Server identity vs user authentication proof.

**R25.** Client's host trust record vs server's user public-key authorization.

**R27.** Encrypt key at rest vs usable signing identity in memory; forwarding risk.

**N19.** Client independently trusts server host identity; server retains host private key. User retains private signing key; only approved public authorization is placed on server. Verify fingerprints via approved channel; private keys, passphrases and agent sockets are protected. Even public key comments/fingerprints may reveal environment details; redact submitted evidence.

**N20.** Alias selects config, HostName actual host, User remote account, Port SSH endpoint, IdentityFile chosen key material, ProxyJump approved intermediary, ConnectTimeout connection/initial handshake bound. Trust and permission apply to every hop and intended target; no jump host is a blanket bypass.

**R30.** OpenSSH scp uses SFTP by default from version 9.0. Older implementations and explicit legacy options differ; inspect the actual version and compatibility, rather than enabling legacy mode indiscriminately.

**R35.** Not normally; need durable checkpoint/recovery mechanism.

**N25.** SCP suits straightforward copy; SFTP supports interactive or batch file operations; rsync compares and synchronizes file sets and may reuse data. All need independently verified source identity, destination scope, trusted digest and complete file-set checks. Confirm implementations and remote tool availability.

**N26.** Local forwarding listens on the client and reaches a destination from the server side; remote forwarding listens on the server side and reaches a destination via the client; dynamic forwarding provides a local SOCKS proxy. Only approved loopback local forwarding is practiced here; remote/dynamic modes are conceptual. tmux manages terminal sessions, not network forwarding or application authentication.

**R36.** Recover from remote lockout; verify independent traffic and restore.

**R37.** Different controls; positive/negative application and network tests.

**N31.** Firewall controls network traffic according to policy and context. Direction/source/destination/protocol/port and connection state matter. UFW and firewalld manage rules; nftables is a ruleset framework that may underlie managers. Competing managers or mismatched effective rules can invalidate changes. Use one approved active manager, inspect first; no host changes.

**N32.** Least privilege limits permissions; backup/snapshot and console enable recoverable change; rotation introduces and verifies replacement, revocation removes the old authorization precisely. Agent removal changes available local signing identities, not the server's authorization. Preserve baseline and approved bootstrap access.

**R38.** Reduce resource/privacy risk, not guarantee zero sensitive payload.

**R43.** No; capabilities/mounts/kernel/other controls matter.

**N37.** Interface/context decides what can be observed; filter restricts records; snaplen limits captured bytes; count/deadline bound observation; timestamp relates to capture time. Payload/header data may be sensitive even truncated. Capture drops indicate capture mechanism loss or reported counters in its context, not necessarily end-to-end traffic loss. No raw captures in portfolio evidence.

**N38.** Latency describes delay, RTT round-trip delay, throughput measured rate, goodput useful payload rate, bitrate target configured pacing, retransmission repeated sending, jitter variation metric with method-dependent meaning; namespace isolates network resources. Values require direction, interval and units; targets are not measurements. Namespace isolation alone is not container security.

**R44.** A received HTTP 200 with malformed JSON does not meet the app contract even if the current transport completed. Check curl status, exact HTTP status and complete JSON parsing independently.

**R45.** Not ready under fixture contract.

**R47.** No. Record conceptual completion separately from the blocked/pending live requirement; avoid fabricated evidence or unnecessary privilege escalation.

**N43.** Successful current curl transfer, exactly HTTP 200, exactly one JSON object, status string ok, request_id string type. Evaluate each independently. Mock status codes illustrate categories, not real credentials, quota, billing, model correctness or service capacity. Correlation adds a stricter identifier requirement.

**N44.** Manager state is not application semantics. Process may be running but bound elsewhere, still initializing or unable to meet contract. Listener visibility depends on context. Request ID and timestamp help match events, not prove causation. Use scoped client and server observations and controlled recovery.

### 6.2 Intermediate checkpoints

**R02.** Six host bits; 64 addresses; mask 255.255.255.192; network 192.168.56.64; broadcast 192.168.56.127; conventional host range .65–.126 (62). Work out the block size and verify membership.

**R07.** Within the applicable selected table, choose the longer matching /27. Policy routing, route type and other selection rules matter; check the actual lookup with ip route get.

**R09.** Probe replies can be filtered/rate-limited; not conclusive forwarding loss.

**N03.** Mask 255.255.255.224, 5 host bits, 32 addresses; network .192, broadcast .223, conventional hosts .193–.222 (30). Both .222 and .223 belong to the prefix; .223 is its conventional broadcast, not an ordinary unicast host. Membership alone does not establish reachability.

**N04.** .40 uses connected /24 and resolves the destination as its neighbor; .190 uses the more specific /25 and resolves gateway .1; documentation address uses default via .254 under the supplied assumptions. Compare actual route lookup in an admitted case; a route is not packet delivery proof. All rows are paper-only.

**N09.** The listener binds IPv4 loopback, with an established local connection in the supplied rows. Process metadata may be hidden or absent due to timing or permissions. Use scoped `ss -ltnp`, permitted lsof and owned PID inspection; do not kill or escalate. Port numbers are illustrative, not approved targets. Neither row establishes healthy HTTP.

**N10.** For the reviewed OpenBSD nc implementation, `timeout -k 1s 4s nc -z -w 2 127.0.0.1 "$PORT"`; validate the actual port and variant first. Capture status and bounded stderr separately, compare against a known owned listener and its stopped state. Deadline status is not proof of firewall action. One approved endpoint only.

**R17.** For an admitted loopback fixture, use `curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -G --data-urlencode 'q=a b&c' "$BASE/echo"` after reviewing scope and options. Quoting prevents shell splitting and the ampersand from acting as a shell operator; encoding protects the query value. Verify decoded response.

**R19.** Both are cumulative elapsed milestones in seconds from transfer start, not independent stages to add. Subtract ordered milestones for intervals in a suitable single-transfer case; reused connections and redirects complicate attribution.

**R23.** Different path/resolution/policy; inspect authorized settings without bypass.

**N15.** Use a quoted argument `--data-urlencode 'q=x y+z&k'` with `-G`, curl `-q --noproxy '*' --connect-timeout 2 --max-time 4` and output to a new private body file with `-w '%{http_code}'`. Save `$?` immediately or use an explicit conditional; validate the decoded query and HTTP status. No actual proxy override outside admitted loopback; no secrets or redirects. Use known small fixture, enforce body cap per lab.

**N16.** 14, 25, 50, 60 and 24 ms respectively; total 173 ms. These are differences of cumulative timing milestones under simplified single-request conditions. They are not isolated DNS wire latency, network RTT or model inference time; caches, scheduling, TLS and application work can contribute.

**R28.** Remote shell; local single quotes preserve expression.

**R29.** When a remote command actually executes and returns 7, ssh normally reports 7. SSH errors conventionally return 255, but a remote command may also return 255; use scoped diagnostics and separate remote evidence.

**N21.** Use `ssh -F "$SSH_CONFIG" -G lab-baseline` to inspect reviewed effective settings, then `timeout --foreground -k 2s 60s ssh -F "$SSH_CONFIG" -T lab-baseline 'id -un'` only after scope/credential admission. Require a still-authorized identity, strict host pin and no unintended multiplexing/agent fallback. -F changes config loading; preserve mandatory administrative policy. Redact identity output; verify status and remote observation separately.

**N22.** Single outer quotes defer expansion to remote shell, yielding remote home; double outer quotes expand HOME locally before ssh, so remote echo gets the client path in this simple example. SSH passes a command string for remote shell parsing, not a safely preserved general argv; prefer fixed commands and reviewed structured inputs. Illustrative snippets, not admitted commands.

**R31.** With a preexisting destination directory, `payload/` normally copies the source contents into it, while `payload` includes the source directory itself. Review exact source and destination using a dry run; do not add destructive deletion.

**R33.** Client listener and destination reached by server; distinct namespaces/hosts.

**R34.** No. ExitOnForwardFailure concerns setup of requested forwarding listeners, not the success of each later connection to the ultimate target. Independently test the destination and application.

**N27.** 3 MiB = 3,145,728 bytes; 384 KiB/s = 393,216 B/s = 3.145728 Mbit/s; ideal full time 8 s. Remaining 2,304 KiB gives 6 s. Matching blocks are not necessarily a contiguous offset; actual pacing, checksums, protocol and storage add overhead. This is a paper calculation, not measured recovery.

**N28.** For the separately approved forwarding profile, `timeout --foreground -k 2s 120s ssh -F "$SSH_CONFIG" -N -T -o ExitOnForwardFailure=yes -L "127.0.0.1:$LOCALPORT:127.0.0.1:$SERVERPORT" lab-server`. -N requests no remote command, -T no tty. Verify actual local listener and remote service; setup success does not guarantee destination success. The baseline profile with ClearAllForwardings yes cannot serve this purpose. Keep strict trust and application auth; no public bind.

**N33.** Expected A deny/allow/deny; B deny/deny/deny; server-local healthy throughout; management fresh authorized access works throughout. These are predicted outcomes, not measured evidence. Keep test service healthy and same port/context while probing; verify active manager and rule scope, independently test actual outcomes and restore baseline before stopping fixture.

**N34.** Syntax only checks parsing/selected validation, not effective policy or successful access. Stop further change/revocation, preserve existing access and independent console, inspect effective settings, authorized key and relevant logs in scoped context. Restore reviewed baseline if necessary, verify fresh authorized connection and controlled negative case; do not close recovery session prematurely.

**R39.** 100 MB = 100,000,000 bytes; ideal seconds = 100,000,000 × 8 / 40,000,000 = 20. This is a paper-only larger-file calculation, not an authorized transfer. Real overhead, disk and variable goodput change the duration.

**R40.** 3 lost out of 100 transmitted = 3% in this supplied sample; do not perform 100 active probes. State direction, sample size and what counts as delivered.

**R41.** No. Repeated sequence ranges may be consistent with retransmission, but loss, reordering, capture vantage, duplicate observations and offload effects matter. Corroborate with endpoint and measurement evidence.

**R42.** Test stream vs app, disk, protocol, CPU and other factors.

**N39.** Mean 12 ms; range 8 ms; loss 4/50 = 8%; throughput 3.6 Mbit/s; classic pcap bound 24 + 10 × (16 + 64) = 824 bytes, assuming full snaplen each record. This bound does not describe pcapng or filesystem allocation. State direction/conditions and sample limits.

**N40.** Baseline mean 4.2; comparison 3.9 Mbit/s; relative change (3.9 − 4.2)/4.2 × 100 ≈ −7.14%. These are supplied data, not measured values. No causal claim from means alone; check matched direction, protocol, pacing, workload, endpoints, sample variation, CPU and other evidence. Never add learner-executed impairment.

**R46.** Not same request proof; correlate IDs/time/clock.

**N45.** First meets minimum; second fails request_id type; third fails exact HTTP status and object contract; fourth fails current transfer regardless of body appearance. Check actual current artifacts in fresh private staging and keep known-good records separate. No status or parser check may override failed current transport.

**N46.** The last event is the only listed candidate matching ID, HTTP status and window. Confirm run/source provenance, time zone and clock uncertainty, exact identifier uniqueness, actual endpoint and event category; ambiguity/missing records must be reported. A matched record is not root-cause proof. Never combine unrelated runs because timestamps look similar.

### 6.3 Advanced checkpoints

**N05.** Separate saved versus active device state, compare installed manager read-only inventory with ip addresses and route lookup, compare NSS source policy with direct query response code, and mark ICMP blocked rather than loss. Check intended endpoint with one allowed transport test only if admitted. No resolver/profile changes, broad probes or privilege escalation; escalate inconsistent configuration to its owner.

**N06.** /31 has two addresses usable as point-to-point endpoints under that convention; /32 one address. IPv6 /127 contains two addresses and may be used for point-to-point links. For /64 the first 64 bits must match; first candidate is in-prefix, second is not. Policy, routes, link scope and peer/service state are independent. These addresses are documentation-only.

**N11.** Do not terminate the unknown process. Choose a new private ephemeral port; use a separately owned holder and attempt a bounded second bind there. Record EADDRINUSE or equivalent, verify the original holder remains healthy, then terminate only tracked owned processes. Inspect listener disappearance for your exact port and namespace, not unrelated sockets.

**N12.** Draw two distinct loopback stacks and sockets. A request to A's loopback never selects B's listener merely because the port matches. Inspect current namespace identity and owned listener in the intended context; use an existing authorized connectivity path if available. Do not bridge or publish ports to solve a conceptual exercise.

**R18.** Not automatically; uncertain completion/duplicate effect; service-specific idempotency.

**R20.** Source may change, partial prefix may mismatch, Range/protocol support varies.

**N17.** Reject publication, preserve prior valid version, retain only scoped private evidence, compare expected source version and digest through approved provenance; investigate trust and path without disabling verification. Resume only with supported protocol and verified stable source/partial data. Use one reviewed recovery or a clean restart; verify exact complete bytes. No global trust change.

**N18.** Scope differs: direct loopback bypass only in authorized fixture; organizational proxy path requires its policy and owner. 403 is a refusal, not proof of why; 60 a certificate validation failure, not an HTTP response. Preserve verification and report approved hostname label, phase/status and redacted proxy variable presence. Do not bypass policy or expose credentials.

**R26.** Stop and independently verify reason/fingerprint, authorized replacement only.

**N23.** Stop new access; verify rebuild and fingerprint through an independent authorized console/owner, not the offered key alone. Record approved targeted replacement, preserve old evidence, validate config and use fresh non-multiplexed connection with correct pinned host identity. Test authorized replacement and a dedicated unauthorized credential only within lab, preserve baseline. No blanket known_hosts deletion or relaxed strict checking.

**N24.** Review selected key, effective config, agent and multiplexing behavior; use a fresh strict profile with only the intended authorized identity and controlled fallback disabled. Confirm exact public-key authorization, fresh positive and old-key rejection, preserve independent recovery and bootstrap access. Remove only the approved old entry after replacement verified; agent removal alone does not revoke remote authorization.

**N29.** Stop and preserve valid version. Re-establish immutable source and trusted manifest; do not reuse uncertain partial data as if it belongs to the new version. Choose new private staging and approved restart or reviewed recovery, inspect actual receiver quiescence. Dry-run exact paths without deletion; bound transfer, compare exact inventory/metadata and SHA-256, publish only verified set via approved exclusive-writer procedure. Record observed reuse only with actual stats; no destructive sync.

**N30.** Do not assume session name is unique across server/socket/boot instances. Verify host, boot, owned private socket, session/pane identity and run ID, process and durable output/status, check for an active duplicate or stale evidence. On uncertain state stop/escalate; only use approved restart/checkpoint policy after verification. Completion requires final expected records, actual workload exit and integrity, not session existence. tmux does not survive reboot by itself.

**N35.** A's failure may simply be missing listener; restored enforcement is unverified. Restore or restart only the owned approved test fixture under the authorized procedure, verify server-local health first, test A and B from admitted peers and independently verify management access and effective policy. Once restored behavior is established, stop owned fixture and verify cleanup. Missing authorized peer is pending, not a pass.

**N36.** Refuse mutation without disposable isolated VM, approved authority, backup/snapshot, console and working baseline. Separately review one change, validate effective settings, independently test fresh authorized and rejected access, maintain recovery, revert on failure. Verify replacement before precise old-key revocation. Repeat for separately approved firewall change; restore baseline and confirm independent access. Do not present a generic production hardening recipe.

**N41.** Separate TCP retransmission from UDP loss and capture drops; record capture point, filter, direction, timing and offload limits. Use only admitted isolated endpoints, one stream, matched protocol/direction, capped five-second tests and bounded capture (12 packets, 96-byte snaplen, 10 s) where authorized. Compare repeat trials within same protocol, not TCP against UDP as a causal experiment. Use read-only qdisc observation and instructor-provided/simulated impairment evidence only.

**N42.** Host observation is not exhaustive of container namespaces. Identify actual namespace and inspect the intended owned process/socket through an approved existing context; distinguish container loopback, private interface and published endpoint. Verify intended communication path and scope; no host networking, capability expansion, unapproved namespace entry or exposure simply to diagnose. Escalate missing permission or tools.

**N47.** Use fresh per-attempt private staging and refuse existing attempt paths; record current transfer status, HTTP code, complete JSON stream, exact predicate and provenance separately. Only publish verified output after all gates pass using reviewed no-overwrite/exclusive-writer behavior. Test timeout/partial, non-200, degraded, malformed, wrong type, multi-doc and stale-path rejection; independently verify previous known-good digest. Keep credentials and raw logs private.

**N48.** Establish authorized endpoint and expected service identity, namespace, unit, PID, listener and client path. Healthy mock is not evidence for the unrelated service; inactive unit is manager-specific, not proof all processes absent. Collect bounded scoped logs and correlation only for intended service, compare server-local and authorized client observations, no blind restart or config change. Escalate conflicting ownership/authorization and independently verify recovery if approved.

### 6.4 Integrated problem review checkpoints

**X01.** Reviewer checks separate scope, system versus direct DNS and expected name, actual route/namespace and intended listener, strict TLS identity, transfer/HTTP/semantic gates. A discrepancy suggests a naming issue but does not establish root cause without corroboration. No arbitrary resolver mutation, proxy bypass or public testing. Explicit unknowns and recovery verification required.

**X02.** Reviewer checks independent host trust and user key, least privilege, separate approved baseline/forwarding profiles, client-only bind and remote loopback destination, independent app auth, recovery console and reviewed narrow policy only in disposable VM, positive/negative peer and credential checks, replacement-before-revoke, restore and cleanup. No public bind, agent forwarding or broad access. This checkpoint is not a complete configuration.

**X03.** Reviewer checks separate immutable sources and trusted manifest, bounded verified SSH or admitted local fallback, dry-run plus actual replay, stats showing selected files and actual matched/literal bytes when claimed, stable-source/receiver checks before recovery, full inventory/metadata and SHA-256, reject corrupted/extra/unsafe paths and preserve prior version. Do not provide final scripts or count local fallback as remote mastery.

**X04.** Separate verified session/server/run identity, actual process/progress/exit and expected output, fresh bounded API result, matched timing conditions and scope. Stale success and session name alone insufficient. Avoid duplicate launch, correlate only scoped logs and preserve prior good data, no model-performance claim from mock measurements. Independently verify cleanup and any recovery.

**X05.** Reviewer checks recovery admission and healthy service, effective active rules and independent positive/negative flows, narrow interface/filter/snaplen/count/time and authorized data handling, no broad capture. Capped iperf only where separately approved and relevant; no qdisc mutations. Restore and verify access, mark blocked live conditions pending, do not infer congestion from a timeout.

**X06.** Reviewer checks per-attempt provenance, transfer versus HTTP versus semantic gate, no repeated blind retries or disabled trust, approved quota/policy escalation for 429 category, exact hostname/CA review for TLS, app state review for degraded, no invented real credentials or provider metrics. Preserve attempt history; no averaged health status.

**X07.** Reviewer checks actual namespace/manager/tool/version inventory, local read-only and owned loopback tests where supported, simulated DNS/SSH/service-manager reasoning clearly labeled, no escalation, host edits or installation just to force pass. Map pending live requirements to approved isolated VM later; separate conceptual completion from practical mastery.

**X08.** Reviewer checks classify missing vs failed vs safety veto, preserve original attempt, request minimal sanitized provenance and actual observations, independently recompute trusted digest, repeat approved positive/negative tests and restoration checks with console where needed. Missing evidence cannot be filled with expected values; do not publish real logs or keys. Apply existing project/module gates, not a new score.

## 7. Lesson and practical coverage index

The following links preserve the original module order. If a referenced file is not present in your checkout, obtain the original curriculum file before marking the corresponding prerequisite complete. A valid curriculum path is not evidence that the file is present or mastered. Use the numbered question IDs to locate the relevant practice; do not infer a lesson's entire content from a title.

| Original lesson | Formative question IDs |
|---|---|

| [01-network-interfaces-ip-addresses-subnets-and-loopback.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | R01, R03, N01, R02, N03, N06, X01 |
| [02-ip-addr-link-route-and-neighbor.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | R04, N01, N04, X07 |
| [03-hostname-hosts-resolv-conf-and-nss-resolution.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | R05, N02, N05, X01 |
| [04-ping-and-icmp-connectivity-limitations.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | R08, N05, X07 |
| [05-ip-route-get-default-gateway-and-routing-diagnosis.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | R07, N03, N04, N06, X01 |
| [06-traceroute-tracepath-and-mtr.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | R09, N05 |
| [07-getent-hosts-dig-host-and-nslookup.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | R05, R06, N02, N05, N06, X07 |
| [29-networkmanager-nmcli-and-network-configuration-awareness.md](SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | R10, N02, N05 |
| [08-ss-listening-sockets-connections-and-port-inspection.md](SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | R11, R12, R14, N07, N09, N10, N11, N12, X01 |
| [09-lsof-network-sockets-and-process-ownership.md](SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | R12, N07, N09, N11, X07 |
| [10-netcat-nc-tcp-udp-and-local-port-testing.md](SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | R13, N08, N10, N11, N12 |
| [11-curl-http-methods-headers-and-response-codes.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | R15, R16, N13, N15, N45, X06 |
| [12-curl-query-parameters-json-body-and-file-downloads.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md) | N13, R17, N15, N45 |
| [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | N14, R19, N15, N16, R18, N18, X04, X06 |
| [14-wget-downloads-resume-and-integrity-verification.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/14-wget-downloads-resume-and-integrity-verification.md) | R32, N14, R20, N17, X03 |
| [15-http-https-tls-certificates-and-openssl-s-client.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md) | R21, R22, N14, N17, N18, X01, X06 |
| [16-proxy-environment-variables-and-no-proxy.md](SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md) | N14, R23, N17, N18, X06 |
| [17-ssh-client-server-host-keys-and-known-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | R24, R25, N19, R26, N23, N36, X02 |
| [18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | R27, N19, N23, N24, X02 |
| [19-ssh-config-host-aliases-identities-and-jump-hosts.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | N20, N21, N28, N24, X02 |
| [20-ssh-copy-id-authorized-keys-and-access-verification.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | R25, N19, N21, N23, N24, N36, X02, X08 |
| [21-remote-command-execution-and-quoting.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | R28, R29, N22 |
| [27-ssh-connectivity-authentication-and-verbose-debugging.md](SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | N20, R29, N21, R26, N23, N24, N48, X07 |
| [22-scp-and-sftp-secure-file-transfer.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md) | R32, R30, N25, N27, N29, X03 |
| [23-rsync-over-ssh-incremental-transfer-and-resume.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md) | R32, N25, R31, N27, R39, R20, N29, X03, X08 |
| [24-ssh-local-port-forwarding-and-remote-jupyter-access.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | N26, R33, R34, N28, X02 |
| [25-ssh-remote-and-dynamic-forwarding-awareness.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | N26 |
| [26-remote-tmux-and-long-running-training-jobs.md](SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | R35, N26, N30, X04 |
| [28-firewall-basics-ufw-firewalld-and-nftables-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | R37, N31, N33, N35, X05 |
| [36-secure-server-access-hardening-and-key-rotation-awareness.md](SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | N32, N34, N24, N36, X02 |
| [37-basic-firewall-rule-configuration-and-verification.md](SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | R36, R37, N32, N33, N34, N35, N36, X02, X05, X08 |
| [30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md](SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | R38, N37, N39, N41, N42, X05 |
| [31-tcp-retransmissions-latency-throughput-and-packet-loss.md](SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | N37, N38, N16, N27, R39, R40, R41, N39, N40, N41, X03, X04, X05 |
| [32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md](SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | N38, R42, N40, N41, X05 |
| [33-network-namespaces-and-container-networking-awareness.md](SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | R01, R43, N38, N12, N42, X07 |
| [34-api-endpoint-health-checks-with-curl-and-jq.md](SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | R44, R45, R47, N43, N45, N47, N48, X01, X06, X08 |
| [35-remote-service-health-checks-and-log-collection.md](SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | R47, N44, R46, N46, N47, N48, X04, X06, X07, X08 |

### 7.1 Laboratory and project reuse

| Original practical file | Practice focus / representative questions |
|---|---|
| [01-interface-route-and-dns-diagnosis.md](Labs/01-interface-route-and-dns-diagnosis.md) | R02, N03–N06, X01 |
| [02-localhost-port-and-http-endpoint-testing.md](Labs/02-localhost-port-and-http-endpoint-testing.md) | R11–R14, N07–N12 |
| [03-http-status-headers-timing-and-tls-inspection.md](Labs/03-http-status-headers-timing-and-tls-inspection.md) | R15–R23, N13–N18 |
| [04-ssh-key-and-host-verification-in-local-vms.md](Labs/04-ssh-key-and-host-verification-in-local-vms.md) | R24–R29, N19–N24 |
| [05-scp-sftp-and-rsync-transfer-with-checksum-verification.md](Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | R30–R32, N25, N27, N29, X03 |
| [06-ssh-tunnel-to-private-local-demo-service.md](Labs/06-ssh-tunnel-to-private-local-demo-service.md) | R33–R34, N28, X02 |
| [07-remote-session-reconnection-and-job-recovery.md](Labs/07-remote-session-reconnection-and-job-recovery.md) | R35, N30, X04 |
| [08-controlled-network-latency-and-packet-capture-lab.md](Labs/08-controlled-network-latency-and-packet-capture-lab.md) | R38–R43, N37–N42, X05 |
| [01-secure-remote-linux-engineering-workstation.md](Projects/01-secure-remote-linux-engineering-workstation.md) | N21, N23–N24, N28, N31–N36, X02 |
| [02-resumable-dataset-and-model-artifact-transfer-workflow.md](Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md) | N25, N27, N29, X03 |
| [03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md](Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | N43–N48, X01, X06, X08 |

The [Projects guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md) retain the three independent implementation specifications, 37 mandatory project gates and 48 test scenarios. Do not substitute the questions here for practical replay. The eight laboratory files retain their own 88 gates; the [module mastery assessment](mastery-assessment.md) retains G0–G9, independent practical subcriteria and the proposed closed-notes threshold. No new grade or assessment weight is imposed here.

## 8. Personal practice register and targeted revision

Use qualitative statuses: not attempted, attempted independently, corrected with notes, conceptually understood, actual practice pending/blocked, actual practice independently verified (only with linked admitted evidence), or needs remediation. You may understand a concept while its practical requirement is blocked. Save separate dated attempts rather than overwriting your original work. For each failed or uncertain question, identify the gap (terminology, conceptual model, arithmetic, command syntax, output interpretation, implementation, authorization/safety, evidence or operational judgment), revisit the exact lesson, explain the correction in your own words, and create a fresh equivalent variant. Review the original attempt and the new one with a mentor where possible. Reuse the lesson/lab records in [learning notes](learning-notes.md) instead of creating conflicting mastery records.

### 8.1 Reusable individual attempt template

| Field | Personal entry |
|---|---|
| Question ID / attempt / UTC | |
| Original independent answer or diagram | |
| Hypothesis, assumptions and competing explanation | |
| Calculation, units or command selection | |
| Authorized context and version (if actual) | |
| Expected result and verification method | |
| Actual result, status, or paper-only label | |
| Evidence reference / interpretation limits | |
| Checkpoint comparison / gap / correction | |
| Stop condition, cleanup and restoration if applicable | |
| Fresh variation / reviewer / status | |

### 8.2 Blank question register

Do not populate any cell from the expected answer as if it were observed. All entries begin unassessed.

| Question | Level | First attempt / date | Revision / variation | Evidence / status |
|---|---|---|---|---|

| R01 | Beginner | | | |
| R03 | Beginner | | | |
| R04 | Beginner | | | |
| R05 | Beginner | | | |
| R06 | Beginner | | | |
| R08 | Beginner | | | |
| R10 | Beginner | | | |
| N01 | Beginner | | | |
| N02 | Beginner | | | |
| R11 | Beginner | | | |
| R12 | Beginner | | | |
| R13 | Beginner | | | |
| R14 | Beginner | | | |
| N07 | Beginner | | | |
| N08 | Beginner | | | |
| R15 | Beginner | | | |
| R16 | Beginner | | | |
| R21 | Beginner | | | |
| R22 | Beginner | | | |
| R32 | Beginner | | | |
| N13 | Beginner | | | |
| N14 | Beginner | | | |
| R24 | Beginner | | | |
| R25 | Beginner | | | |
| R27 | Beginner | | | |
| N19 | Beginner | | | |
| N20 | Beginner | | | |
| R30 | Beginner | | | |
| R35 | Beginner | | | |
| N25 | Beginner | | | |
| N26 | Beginner | | | |
| R36 | Beginner | | | |
| R37 | Beginner | | | |
| N31 | Beginner | | | |
| N32 | Beginner | | | |
| R38 | Beginner | | | |
| R43 | Beginner | | | |
| N37 | Beginner | | | |
| N38 | Beginner | | | |
| R44 | Beginner | | | |
| R45 | Beginner | | | |
| R47 | Beginner | | | |
| N43 | Beginner | | | |
| N44 | Beginner | | | |
| R02 | Intermediate | | | |
| R07 | Intermediate | | | |
| R09 | Intermediate | | | |
| N03 | Intermediate | | | |
| N04 | Intermediate | | | |
| N09 | Intermediate | | | |
| N10 | Intermediate | | | |
| R17 | Intermediate | | | |
| R19 | Intermediate | | | |
| R23 | Intermediate | | | |
| N15 | Intermediate | | | |
| N16 | Intermediate | | | |
| R28 | Intermediate | | | |
| R29 | Intermediate | | | |
| N21 | Intermediate | | | |
| N22 | Intermediate | | | |
| R31 | Intermediate | | | |
| R33 | Intermediate | | | |
| R34 | Intermediate | | | |
| N27 | Intermediate | | | |
| N28 | Intermediate | | | |
| N33 | Intermediate | | | |
| N34 | Intermediate | | | |
| R39 | Intermediate | | | |
| R40 | Intermediate | | | |
| R41 | Intermediate | | | |
| R42 | Intermediate | | | |
| N39 | Intermediate | | | |
| N40 | Intermediate | | | |
| R46 | Intermediate | | | |
| N45 | Intermediate | | | |
| N46 | Intermediate | | | |
| N05 | Advanced | | | |
| N06 | Advanced | | | |
| N11 | Advanced | | | |
| N12 | Advanced | | | |
| R18 | Advanced | | | |
| R20 | Advanced | | | |
| N17 | Advanced | | | |
| N18 | Advanced | | | |
| R26 | Advanced | | | |
| N23 | Advanced | | | |
| N24 | Advanced | | | |
| N29 | Advanced | | | |
| N30 | Advanced | | | |
| N35 | Advanced | | | |
| N36 | Advanced | | | |
| N41 | Advanced | | | |
| N42 | Advanced | | | |
| N47 | Advanced | | | |
| N48 | Advanced | | | |
| X01 | Integrated | | | |
| X02 | Integrated | | | |
| X03 | Integrated | | | |
| X04 | Integrated | | | |
| X05 | Integrated | | | |
| X06 | Integrated | | | |
| X07 | Integrated | | | |
| X08 | Integrated | | | |

### 8.3 Completion and handoff

A useful formative completion means each question has an independent attempt, a reviewed explanation, a corrected or independently confirmed answer and an equivalent fresh variation. This is a revision target, not a numerical pass criterion. Mark unresolved tool/scope constraints honestly. Review recurring gaps using the [command recall drills](command-recall-and-troubleshooting-drills.md), repeat authorized labs as needed and attempt the separate [mastery assessment](mastery-assessment.md) under its specified conditions. Full progression to `05-Linux-Performance-Monitoring-and-Troubleshooting/` requires the existing module admission, practical, project, safety and reviewer conditions. Conceptual study may continue separately with mentor approval, but it does not establish complete module mastery. No complete independent project or formal assessment solution is supplied by this question bank.
